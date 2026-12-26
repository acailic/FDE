<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/3.线程束分化.md sha256:34818dfe5a19e579d5a53eadf7d4edc9b010e36d7065f7fc7ef02086c072c682 -->
# What is warp divergence, and why does it hurt performance?


> **TL;DR**
Within a single 32-thread warp, if the branch outcomes are not uniform, the hardware must execute both branch paths serially while masking off the inactive lanes. A two-way branch split can cut throughput in half at most; in a 32-way split performance falls to 1/32 of the original. The optimization is to keep the branch outcomes uniform across all threads in a warp (rearrange the data, use predicated execution for cheap branches); high-frequency interview trap: **a warp-aligned predicate such as `threadIdx.x < 64` causes no divergence at all**.

## How to approach it
Define it at the hardware level (SIMT execution, mask-based serialization), quantify the worst case, then make the boundary condition clear: **divergence only happens within a single warp**.
The interviewer will almost certainly follow up on `if (threadIdx.x < 64)`, so be ready.

## Strong answer
A warp contains 32 threads executing in SIMT lockstep: the same instruction is issued to all 32 lanes.
When a branch statement sends threads of the same warp down different paths, the hardware cannot issue two different instructions at once, so it executes serially: it runs the if branch first with the else-bound lanes masked off, then the else branch with the if-bound lanes masked off. Both paths consume instruction issue slots, so the masked-off lanes are effectively doing wasted work.
A two-way branch split costs at most half the throughput; in the extreme case, a 32-way branch like `threadIdx.x % 32` executes each lane separately, and performance falls to 1/32 of peak.

```mermaid
flowchart TD
    A[Warp: 32 lanes execute if(cond)] --> B{Do the lane outcomes agree?}
    B -->|Agree: all true or all false| C[Single path executes, full throughput]
    B -->|"Mixed outcomes within one warp"| D["if branch first (else lanes masked)<br/>then else branch (if lanes masked)<br/>up to 2x slower"]
```

---
## The key boundary: divergence only happens within a warp
If warp0 takes the if branch and warp1 takes the else branch, there is **no performance loss at all**, because warps are scheduled independently.
So in a 1D thread block, `if (threadIdx.x < 64)` does not diverge (provided blockDim.x is a multiple of 32): warp0 and warp1 take one branch, warp2 and beyond take the other.
This alignment property only holds when the block width is a multiple of 32, because warps are carved out of the linear thread index `x + y * blockDim.x`.
Counterexample: in a 48-wide block, warp1 contains threads 32~47 of row 0 plus threads 0~15 of row 1; there, `threadIdx.x < 32` diverges within that warp.
And `if (threadIdx.x % 2 == 0)` is the worst way to write it.
Data-dependent branches (`if (x[i] > 0)`) diverge as soon as the 32 elements in one warp evaluate mixed — very common in sparse data, ray tracing, and tokenizer code.

Counting instruction issue slots for one concrete warp lets you compute the overhead exactly instead of describing it vaguely:
Suppose `if (x[i] > 0)` splits a warp into 20 lanes true and 12 lanes false, with 10 instructions in the if branch and 6 in the else branch.
The warp issues all 16 instructions serially: first the 10 if instructions (12 lanes masked), then the 6 else instructions (20 lanes masked).
Useful work = 20×10 + 12×6 = 272 lane-instructions; total issued-instruction work = 32×16 = 512, an efficiency of 53%.
The Nsight metric "average active threads per warp" follows the same accounting: 272 ÷ 16 = 17, i.e. only 17 of the 32 lanes active on average; divide by 32 to get the efficiency ratio.
The same arithmetic explains why sorting the data first is an optimization: bucket the elements that satisfy the condition separately from those that do not, every warp's outcomes become uniform at 100% lane efficiency, and only the single warp straddling the boundary diverges.
Each boundary produces one partially diverged warp instead of every warp mixing branch outcomes — the core reason **rearranging the data beats rewriting the code**.

## Optimizations (in the order I try them)
1. Restructure the data so outcomes are uniform within each warp (sort/bucket by branch outcome before the kernel runs; sorting is a one-time O(n log n) cost that every later round of computation benefits from)
2. Rewrite cheap branches as branchless code (predicate with min/max and ternary expressions; the compiler does this automatically for short branches, because executing both sides is cheaper than serial divergence)
3. If the branch logic is heavy, split the branches into separate kernel launches

Extra background: starting with the Volta architecture, threads have independent program counters (independent thread scheduling), which fixed the deadlock problems of older generations and supports finer-grained branch convergence; **but the throughput cost of divergence is unchanged — a warp can still issue only one instruction at a time**.

Engineering note (ML infrastructure angle): this is also why GPUs excel at dense linear algebra but perform poorly on branch-heavy preprocessing; tokenization and other irregular-control-flow logic either runs on the CPU or is batched very carefully.

## Follow-up questions interviewers commonly ask
- Q: Does `if (threadIdx.x < 32) { ... }` diverge?
A: Not with a 1D thread block, or whenever blockDim.x is a multiple of 32. It happens to split warp0 from the rest — a warp-aligned predicate with no divergence. In a 48-wide 2D block it does diverge, because one warp spans two rows. This is a classic screening question.
- Q: How do you detect divergence in a real kernel?
A: Nsight Compute — look at the "branch efficiency" and "average active threads per warp" metrics; when active threads drop below 80%, start hunting for divergence.
- Q: If both the if and else sides are a single instruction, does it still need optimizing?
A: Usually not. The compiler automatically predicates short branches at low cost; optimize only long, hot, actually-diverging branch paths.
- Q: Does this problem exist on other hardware too?
A: Yes. Every SIMD/SIMT architecture has it (AMD's wavefront is 32/64 threads, CPU vector predicated execution); whenever lane outcomes disagree, you pay the price.

## Common misconceptions
- Misconception: any `if` in a kernel is bad.
Correction: a uniform branch (all 32 lanes take the same outcome) costs almost nothing; blanket claims like “eliminate all branches” show you have never done performance profiling.
- Misconception: missing the warp-alignment detail and believing `threadIdx.x < 64` diverges.
Correction: this is exactly the point interviewers use to screen candidates.
- Misconception: Volta's independent thread scheduling completely solved divergence.
Correction: it solved the correctness deadlock problem (deadlock scenarios with intra-warp locks); it did **not** remove the performance cost of serialized execution.
- Misconception: reordering the code fixes divergence.
Correction: if every warp still contains both branch outcomes internally, moving code around does nothing; **rearranging the data is the fix that gets to the root**.

## Key takeaways
- Divergence serializes execution only within a single warp; branch decisions that differ across warps cost nothing.
- Warp-aligned predicates (boundaries at multiples of 32) do not diverge; data-dependent branches diverge easily.
- The optimization that actually works is rearranging the data so threads within a warp take the same branch, not merely moving branch code around.

> High-frequency screening question: does `if (threadIdx.x < 32)` diverge? Answer: no — it is warp-aligned; while `if (threadIdx.x % 2 == 0)` is the worst case. Missing this detail costs you points on this question. Do not vaguely say “avoid all branches” — a branch where all lanes agree costs almost nothing. And do not claim Volta's independent thread scheduling eliminated divergence: it solved the deadlock correctness problem, and the serialized performance cost remains.


The answer in one sentence: a warp issues the same instruction to 32 threads; if a branch splits the warp's threads, the hardware executes both paths serially. The core optimization is organizing the data so threads in the same warp take the same branch. Being able to cite the number 32 shows you understand the hardware underneath.

---
### Terminology reference (handy for the interview)
|English|Chinese|
| ---- | ---- |
|warp|warp|
|lane|lane|
|SIMT|single instruction, multiple threads|
|divergence / warp divergence|divergence / warp divergence|
|predicate|predicate (predicated execution)|
|mask|mask; masking off lanes|
|throughput|throughput|
|wavefront|AMD's wavefront (equivalent to NVIDIA's warp)|
|Nsight Compute|NVIDIA profiling tool|
|Volta|Volta architecture (GPU architecture)|
