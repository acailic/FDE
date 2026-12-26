<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/1.cuda执行模型如何映射硬件.md sha256:81f779e6413d03f6b05a5cdaa8b1b67a3d35830bfc5aeb3139fe664353e2b4ed -->
# Explain how the CUDA execution model maps to hardware: grid, thread block, warp, streaming multiprocessor (SM)

**One-sentence summary**
In software, a grid is made up of thread blocks and a thread block is made up of threads; in hardware, each GPU SM executes warps of 32 threads in SIMT (single-instruction, multiple-thread) fashion (one instruction is issued per warp; and starting with the Volta architecture, each thread also has its own program counter). The hardware scheduler pins a thread block to a single SM; when a warp stalls on a memory access, the scheduler can switch among up to 64 resident warps, hiding memory latency of hundreds of cycles. That is why a GPU needs tens of thousands of active threads at once rather than a small number of fast ones.

---
## How to approach it
Answer in two parts: first the software hierarchy (grid, block, thread), then how each layer maps onto hardware (GPU, SM, warp). What the interviewer is really testing is whether you understand that a GPU hides latency mainly through massive parallelism, while a CPU relies on large caches and branch prediction (GPUs have caches too, of course, but what actually fills the stalls from cache misses is warp switching). Say this explicitly — it is the core of the whole explanation.

## Strong reference answer
When you launch a kernel, you specify a grid of thread blocks, each block containing at most 1024 threads. That is the software view.
In hardware, a GPU is made up of many **streaming multiprocessors (SMs)** (the H100 SXM version has 132 SMs; the PCIe version has 114). The hardware scheduler assigns every thread block to **exactly one SM**, and the block stays pinned to that SM until it finishes executing.
Inside an SM, the thread block is split into warps of exactly 32 threads each; **the warp is the real unit of execution**: in every available cycle the warp scheduler issues one instruction in SIMT mode to all 32 lanes of the warp.

### Correspondence diagram (Mermaid)
```mermaid
flowchart LR
    subgraph Software model
        G[Grid] --> B0[Block 0]
        G --> B1[Block 1]
        G --> BN[Block N]
        B0 --> T[Up to 1024 threads]
    end
    subgraph Hardware mapping
        GPU[GPU: 132 SMs in total] --> SM1[SM]
        GPU --> SM2[SM]
        GPU --> SM3[SM]
        SM3 --> W[Up to 64 resident warps<br/>each warp = 32 threads]
    end
    %% Edge: the scheduler binds blocks to SMs
    B0 -.->|the scheduler binds a block to one SM| SM3
```

There are two critical design conclusions:
1. **Thread blocks must be independent of each other**: there is no reliable way to synchronize across blocks; only threads within the same block can synchronize through `__syncthreads()` and shared memory. This independence is what lets the same binary scale seamlessly: it runs on a laptop GPU with 20 SMs just as well as on a data-center GPU with 132 SMs — the scheduler simply distributes the blocks over whichever SMs the current GPU has available.

2. **Latency hiding**: a global memory load takes hundreds of clock cycles. A CPU hides that latency with large caches and out-of-order execution; an SM does it through **oversubscription**.
An SM can hold up to 64 resident warps at once (A100/H100 allow up to 2048 resident threads per SM; consumer Ampere and Ada architectures cap out at 48 warps). As soon as one warp stalls on a memory access, the scheduler can switch, at zero cost, to another ready warp and run it.
That is why a GPU runs far more threads than it has physical compute cores: an H100 typically needs on the order of a hundred thousand active threads at once to keep its SMs busy. This is also the root cause of **occupancy, register pressure, and branch divergence** being performance hot spots — all of them limit how many warps the scheduler has to choose from.

Register pressure is the most intuitive way into “occupancy”:
an SM has 65536 32-bit general-purpose registers and a resident-thread cap of 2048.
If a kernel uses 64 registers per thread: `65536 / 64 = 1024` threads, which is 32 warps. The scheduler is left with only half the “chips” it needs for hiding latency — before a single instruction has even executed.
If you optimize down to 32 registers per thread, all 2048 threads fit, which is the full 64 warps.
None of these numbers are written in your source code; the compiler decides them, and you can inspect them with the `-Xptxas -v` flag.
This also explains a real scenario: **adding just 3 local variables makes the kernel slower** — this performance problem really exists.
At the same time, higher occupancy is not always better: sometimes a kernel with high register usage and no register spilling at 32 warps actually outperforms a version at 64 warps that spills frequently to local memory.

Here is a concrete mapping example, a 4096×4096 matrix operation:
launch grid: `128 × 128` thread blocks, each block `32 × 32` threads; each block computes one tile of the output matrix, gets scheduled and pinned to some SM, and runs as 32 warps; the scheduler interleaves thousands of blocks across the whole GPU.

## Follow-up questions interviewers often ask
- **Why is a warp 32 threads?**
It is the bit width of hardware SIMT. A block's thread count should be a multiple of 32; otherwise an incomplete warp contains dead lanes, and you still pay the cost for those nonexistent threads.
- **Can Block 5 wait for Block 3?**
No. Any code that depends on execution order between blocks deadlocks; an ordinary kernel that wants a global sync has no option but to end the kernel (cooperative groups are strictly limited and count as a special case).
- **When is a GPU slower than a CPU?**
Workloads with very low parallelism, branch-heavy code, pointer-chasing serial code, or cases where the bottleneck is PCIe data transfer. If you cannot sustain tens of thousands of active threads, the SMs sit idle; then the CPU's higher clock speed and large caches win.
- **What happens if my block needs more registers in total than the SM's register limit?**
Fewer blocks can stay resident, SM occupancy drops, latency hiding gets worse; the compiler may also spill register data to local memory.

## Common misconceptions
1. Treating a GPU thread like a CPU thread (heavyweight, independently scheduled). **The warp is the scheduling unit**; analyze branch divergence or memory coalescing with a single-thread mindset and you will get it wrong.
2. Believing a block maps onto “CUDA cores”. A block maps onto an SM; the CUDA cores vendors advertise are just ALU compute lanes, not independent processors.
3. Not knowing that blocks cannot synchronize with each other. Interviewers often use this one to tell apart engineers who have really debugged kernels from people who have only seen slides.
4. Never mentioning latency hiding. If your explanation covers the hierarchy from start to finish but never says that warp switching hides memory stalls, you have only traced the org chart, not explained the purpose of the design.

## Key takeaways
- Grid/Block/Thread are **software abstractions**; GPU/SM/Warp are **hardware entities**; blocks binding to SMs and warps acting as the scheduling unit are the keys to performance.
- A GPU achieves latency hiding through warp oversubscription (this matters more than caches), which is the fundamental reason occupancy and register pressure matter.
- Blocks are independent of each other by design; assuming blocks can synchronize with each other is the classic deadlock scenario and a high-frequency interview point.

The key point interviewers use to separate people who have really debugged kernels from people who have only seen slides: blocks cannot synchronize with one another; assuming blocks execute in some order causes deadlock. An ordinary kernel that wants a global sync has no option but to end the kernel (cooperative launch is a restricted special case). If your explanation never mentions warp switching hiding latency, you have only described the org chart, not the design's purpose. Also steer clear of the classic mistake that “a block maps to a CUDA core”: a block maps to an SM; a CUDA core is just an ALU compute lane, not an independent processor.

Latency hiding has another half: instruction-level parallelism within a single thread. So “a small number of fast threads” is an incomplete story. Within the same warp, several independent memory loads can be issued before their results are used (memory-level parallelism), which hides latency too. That is exactly the conclusion of Volkov's paper, and it explains why some kernels with low occupancy and heavy register usage still run very well.

One more number to make latency hiding concrete: a global memory load takes roughly 400–600 cycles, while a warp scheduler can issue at most one instruction per cycle. Each scheduler therefore needs roughly that same number of independent instructions / active warps to cover the wait for one memory miss. That is why the “small number of fast threads” route does not work — the arithmetic does not add up.

A corollary worth remembering on the side: an SM has 4 warp schedulers. So the metric to watch is **warps per scheduler**, not total warps per SM. For example, a 128-thread block (4 warps) lands exactly one warp on each of the 4 schedulers — usually far too few to hide any latency.
