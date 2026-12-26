<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/5.占用率权衡寄存器和共享内存.md sha256:2ce5d192f28c8733456a4f7608dc3efa10f7dbd8d07fede10fb188ab9178ed15 -->
# What is occupancy? When choosing a block size, how do you trade it off against register and shared-memory use?


**TL;DR:**
occupancy = the number of warps resident on one streaming multiprocessor (SM) ÷ the hardware maximum (64 warps / 2048 threads per SM).
It is determined by whichever of registers, shared memory, or the block-count limit hits its ceiling first.
Occupancy is only a means to **latency hiding**, not the end goal: a register-heavy GEMM kernel at 25% occupancy often outperforms the same kernel force-fitted up to 75% occupancy. So analyze the pipeline stall reasons first, then tune.

---
## How to approach it
Define occupancy precisely first and list the three classes of resources that limit it; then show deeper understanding: occupancy is only a means for hiding latency, not the goal.
Naming the scenarios where **lower occupancy is actually faster** is what separates your answer from the textbook one and shows engineering experience.

## The strong answer in full
Occupancy is the number of active warps on a single SM divided by the hardware cap (on recent data-center GPUs, 64 warps, i.e. 2048 threads).
Occupancy matters because GPU SMs rely on warps to hide latency. When one warp stalls on an HBM load (say, 400 cycles of latency), the scheduler switches to another warp. With too few resident warps, the SM sits idle during warp stalls and wastes compute.

Three classes of resources jointly limit how many thread blocks can fit on one SM; **the bottleneck resource sets the ceiling — take the minimum**:
- **Registers**: an SM has 64K 32-bit registers. At 32 registers per thread, 2048 threads fit (100% occupancy); at 128 registers per thread, only 512 threads fit (25% occupancy).
- **Shared memory**: depending on the configuration, roughly 100~228KB of shared memory per SM. If a block requests 48KB of shared memory, only 2~4 blocks can be resident at once.
- **Per-SM thread/block hard limits**: fixed hardware ceilings (2048 threads, at most 32 blocks). This is why tiny 32-thread blocks can never reach full occupancy: 32 blocks × 32 threads = 1024 threads, hard-capped at 50%.

```mermaid
flowchart TD
    A[Kernel resource requests] --> B[Registers per thread<br/>64K registers per SM]
    A --> C[Shared memory per block<br/>~228KB shared memory per SM]
    A --> D[Hardware block/thread limits<br/>max 32 blocks, 2048 threads]
    B --> E[Take the minimum = achievable occupancy]
    C --> E
    D --> E
    E --> F[Enough warps to hide the stalls?<br/>higher occupancy ≠ always faster]
```

> Rule of thumb: **the weakest resource sets the ceiling** — take the minimum. You should be able to do this arithmetic on the spot.
Example: a kernel compiles to 96 registers per thread, launches 256-thread blocks, and each block uses 32KB of shared memory.
- Register cap: 65536 ÷ 96 = 682 threads, which fits only 2 full 256-thread blocks, 512 threads in total
- Shared-memory cap: 228 ÷ 32 = 7 blocks
- Hard thread cap: 2048 ÷ 256 = 8 blocks
The minimum of the three is the register limit: only 2 blocks fit, 512 resident threads, 25% occupancy. Shared memory and the thread cap are left with slack and never bind.
The key conclusion: this kernel's occupancy is constrained purely by register pressure. Cutting shared memory or changing the block size will not raise occupancy.
The question profiling must answer becomes: can these 16 warps cover this kernel's stalls? Or, without causing register spills, is cutting register usage worthwhile?
Only by locating the **bottleneck resource** — rather than staring at the occupancy percentage — do the numbers turn into tuning decisions.

### Choosing the block size
Block size is always a multiple of 32 (a partial warp wastes compute lanes); in practice the default is usually 128~256 threads.
The advantage of this range: each block has enough warps for efficient synchronization, while blocks stay small enough that the scheduler can fit several on one SM, so the SM's compute does not sit idle while one block runs to completion.
Huge 1024-thread blocks are usually a bad choice: blocks that each consume a huge amount of resources make wave quantization poor.

---
Next comes the point where interviewers really separate candidates: **higher occupancy does not necessarily run faster**.
Occupancy's value lies only in hiding latency; once you already have enough warps to cover the current stall pattern, more warps add no benefit and can even slow things down.
More resident threads contend for the same L1/L2 caches, aggravating cache thrashing.
Meanwhile, registers are the fastest storage on the chip. A kernel that keeps a 64-element accumulation tile in registers, even at 25% occupancy, usually outperforms the same kernel forced to 64 registers per thread and pushed up to 75% occupancy.
The reason: instruction-level parallelism (ILP) within a single thread also hides latency (Volkov's classic result, and the design idea behind CUTLASS matrix multiplication: use registers fully, keep occupancy moderate).
Forcing register usage down with `-maxrregcount` or `__launch_bounds__` can backfire: the extra variables spill to local memory (i.e. HBM), and things get slower instead.

### The practical tuning workflow
**Profile first, then tune.** Nsight Compute tells you the actual occupancy and, more importantly, why the warps stall: memory latency, data dependencies, or an instruction-issue bottleneck.
- If the kernel is memory-latency-bound and occupancy is low: reduce register/shared-memory cost or shrink the block size.
- If the kernel already saturates bandwidth or compute: occupancy is not the knob you should be turning at all.
Get an initial reference value from the occupancy calculator (or `cudaOccupancyMaxPotentialBlockSize`), then sweep block sizes; in experience, testing 128, 256, and 512 is cheap.

---
## Follow-up questions interviewers ask next
1. Your kernel's occupancy is only 30% — is something wrong?
> Worry only when profiling shows **latency-type stalls**. A register-heavy, compute-bound GEMM can reach peak compute at 30% occupancy. Look at the stall reasons before touching anything.

2. What happens if I force each thread to use fewer registers?
> Occupancy rises; but past what the compiler can absorb, the extra variables spill to local memory — you are effectively trading fast registers for slow HBM, usually a net loss in performance.

3. 32 is the warp size — why are 32-thread blocks often bad?
> Each SM has a block-count cap that limits total threads, and every block adds scheduling overhead. A multiple of 32 ≠ use 32.

4. How does shared-memory tiling relate to occupancy?
> A bigger tile means each HBM byte gets reused more times — higher arithmetic intensity; the price is that each block takes more shared memory, so fewer blocks can be resident on the SM.
> At bottom it is a trade-off between **arithmetic intensity** and **latency-hiding capability**, and the optimum is usually found by sweeping, not computed directly from a formula.

## Common mistakes
- Treating “maximize occupancy” as the tuning goal. NVIDIA interviewers keep a low-occupancy counterexample ready precisely to catch candidates who fall into this trap.
- Not remembering the hardware numbers (64K registers, 2048 threads per SM) and speaking only in generalities. This question is an arithmetic problem — you must be able to compute it.
- Ignoring register spills: recommending `-maxrregcount` without mentioning that it can spill to local memory is a deduction.
- Treating a fixed block size as gospel: answering “we always use 256” with no mention of profiling or sweeping. 256 is a good default, but treating it as iron law means you are tuning by superstition.

## Key takeaways
1. Occupancy = the minimum of the three resource ceilings; memorize the two hardware parameters: 64K registers and 2048 threads/SM.
2. Occupancy exists only to hide latency; past “enough warps”, more occupancy hurts performance through cache pressure.
3. Register-rich, low-occupancy GEMM kernels (CUTLASS, the Volkov approach) are deliberate design, not a bug. Check the stall reasons before tuning.


> NVIDIA interviewers keep a low-occupancy counterexample ready for anyone who opens with “you should maximize occupancy”. A register-heavy GEMM can reach peak FLOPS at 25% occupancy, because instruction-level parallelism hides latency too (the Volkov result behind CUTLASS's design). Recommending `-maxrregcount` without mentioning that it can spill to HBM local memory is a clear deduction. Treating 256 as gospel rather than a profile-validated default means you are tuning by superstition.


Also worth adding, **the tail effect**: a pit that is independent of occupancy.
If your grid has 140 blocks in total and the GPU can run at most 132 blocks at once, the last wave runs only 8 blocks — 8 SMs working while the other 124 wait idle. You pay a full block-execution's worth of time for 6% of the workload.
For short kernels, sizing the grid to a whole multiple of the resident-block count (wave alignment) often pays more than a few extra percentage points of occupancy.
