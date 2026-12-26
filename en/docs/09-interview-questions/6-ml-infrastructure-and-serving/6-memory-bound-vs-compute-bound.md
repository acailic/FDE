<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/6.内存受限和计算受限.md sha256:159a78cf1d444464e88123c396a7f5eefecf2174cb50dedcf180aa567aa0236d -->
# How do you tell whether a kernel is **memory-bound** or **compute-bound**?

**TL;DR**:
Compute the kernel's **arithmetic intensity (FLOPs per byte of HBM traffic)** and compare it against the hardware's ridge point. For H100 dense BF16 the ridge point is roughly 295 FLOPs/byte (989 TFLOPS dense BF16 ÷ 3.35 TB/s).
Arithmetic intensity below that → memory-bound; above it → compute-bound.
If DRAM and SM utilization are both low at the same time, you are in a third state: **latency-bound**, where the roofline model no longer applies.

---
## How to approach it
Use both the **theoretical approach (the roofline model: arithmetic intensity vs the hardware's compute-to-bandwidth ratio)** and the **measured approach (performance counter probes)**.
The theoretical model tells you **how high you could go**; the performance probes tell you **what is actually happening**.
Then apply it to the typical kernels in machine learning; LLM decode is the example these companies' interviewers care about most.

## A high-scoring answer
Start from the hardware's balance point.
An H100 SXM card delivers about 989 TFLOPS of dense BF16 compute (“dense”; datasheets often also quote 2x that as the sparse figure), with HBM bandwidth around 3.35 TB/s.
Ridge point = 989e12 ÷ 3.35e12 ≈ **295 FLOPs/byte**.
If a kernel's arithmetic intensity (FLOPs completed per byte of HBM traffic) is below ~295, the hardware's construction caps it below peak compute forever — **memory-bound**; above 295, it is **compute-bound**.
(For FP32 running on CUDA cores the ridge point is far lower, about 20; precision is critical to this classification.)

![ridgepoint](../../../../docs/09-面试题/06-ML基础设施与Serving/ridgepoint.png)

```mermaid
flowchart LR
    A["Elementwise scaling<br/>arithmetic intensity AI ~0.25"] --> C["Memory-bound<br/>left of the ridge point"]
    B["LLM decode with batch=1<br/>AI ~1–2"] --> C
    D["Large GEMM 8192³<br/>AI ~2700"] --> E["Compute-bound<br/>right of the ridge point"]
    C --> F["Ridge point 295 FLOPs/byte<br/>(H100 BF16)"]
    note[Increase batch / fuse kernels<br/>move right toward the ridge point]
    C -.-> note
```

> Drawn on a roofline chart with logarithmic axes: every memory-bound kernel sits on the bandwidth-ceiling slope to the left of the ridge point; only large GEMMs reach the flat compute ceiling:
```mermaid
xychart-beta
    title "Roofline (H100 BF16)"
    x-axis "Arithmetic intensity FLOPs/byte (log axis)" [0.25, 1, 295, 2700]
    y-axis "Throughput TFLOP/s"
    line "Roofline ceiling" [0.25, 1, 295, 295]
    point "scale ~0.25" [0.25, 0.25]
    point "decode ~1–2" [1, 1]
    point "GEMM ~2700" [2700, 295]
    text "Memory-bound region" --> x=1, y=0.5
    text "Compute-bound region" --> x=500, y=290
    text "ridge point ≈295" --> x=295, y=295
```

Next, compute arithmetic intensity for the kernel by hand. A few classic examples worth memorizing:
- **Elementwise ops (scalar scaling y = a * x in BF16)**: 1 FLOP per 4 bytes moved (one read, one write), intensity ≈0.25.
  Two-input vector addition reads two arrays: 1 FLOP per 6 bytes, intensity ≈0.17.
  Even GELU, whose tanh approximation does about 10 FLOPs per element, only reaches ~2.5.
  Ops like these are essentially all memory-bound; the only fix is kernel fusion, so several ops touch memory just once.
- **Large GEMM (M=N=K=8192)**: $2\cdot8192^3$ FLOPs of total compute, $3\cdot8192^2\cdot2$ bytes of total traffic, intensity ≈2700.
  Typically compute-bound — which is why training jobs often post high MFU.
- **LLM decode at batch=1**: every generated token reads all the weights (plus the KV cache), roughly 2 FLOPs per 1–2 bytes of weights read, intensity ≈1–2.
  Two orders of magnitude below the ridge point: memory-bound. tokens/s ≈ memory bandwidth ÷ total model bytes.
  Growing the batch raises arithmetic intensity roughly linearly; you need batches in the hundreds before decode's intensity approaches the ridge point — the core economics behind serving large models online.

The decode line can go further and predict token throughput, turning the roofline into a prediction tool:
a 30B-parameter BF16 model has 60 GB of weights in total, fits on one 80GB H100, and leaves the rest for the KV cache; at batch=1 every generated token streams all the weights.
Theoretical ceiling = bandwidth ÷ total bytes = 3.35 TB/s ÷ 60 GB ≈ **56 tokens/s** (KV traffic and overheads not yet included; the arithmetic has been checked).
70B BF16 weights are 140GB, which does not fit one card — shard across cards first before predicting.
If you measure 45 tokens/s in practice, you are already at 80% of the physical ceiling; no amount of kernel hacking will double it, and only shrinking the weights can: FP8 weights halve the denominator and roughly double throughput; INT4 theoretically doubles it again.
Estimating a serving baseline from datasheet numbers first and then explaining the gap between measured and theoretical is exactly the ability interviewers want to see; it is also the fastest way to sanity-check a vendor's throughput claims in a customer meeting.

Then verify with measurements in Nsight Compute: check SM throughput and DRAM throughput as percentages of peak in the “Speed-of-Light” panel.
- DRAM utilization 80–90% and low SM utilization → memory-bound
- High SM utilization and low DRAM utilization → compute-bound
- Both low → neither: **latency-bound** (occupancy too low, branch divergence, synchronization stalls); the roofline model no longer applies, and many people stumble here.
At the coarser granularity of a training job, the corresponding metric is MFU: effective FLOPs achieved ÷ peak FLOPs; 40–50% MFU is already a very good level for large-scale training jobs.

Each bottleneck calls for a completely different set of optimizations:
- Memory-bound: kernel fusion, shared-memory tiling, better memory-access coalescing, smaller data types (FP8/INT8, which directly raise effective bandwidth)
- Compute-bound: make good use of Tensor Cores, lower precision; or accept that you are near optimal and stop tuning
- Latency-bound: fix SM occupancy first, then branch divergence

## Follow-up questions interviewers often ask
1. “FlashAttention does more FLOPs, so why is it faster?”
Attention is memory-bound while reading and writing the N×N matrices to HBM; FlashAttention spends extra recomputation (which is cheap) to avoid large volumes of expensive HBM traffic, pushing arithmetic intensity higher up the roofline. Left of the ridge point, **recomputation beats repeated memory reads and writes**.

2. “Quantizing weights to FP8 doubles decode speed, but switching to INT4 does not reach 4x — why?”
Small batches are bandwidth-bound, so halving the weight bytes ≈ 2x the speed; beyond that, dequantization overhead, KV cache traffic, and the quality of the kernel itself all eat the theoretical gain.

3. “DRAM and SM utilization are both only 40% — what should I do?”
Latency-bound. Check the actual SM occupancy and what is blocking; it may also be a launch bottleneck (many very small kernels launched in quick succession), fixable with CUDA Graphs or kernel fusion.

4. “How does the conclusion change on a B200 or the next generation of cards?”
Peak compute and peak bandwidth both change — just recompute the ridge point; **this analysis method is universal, only the specific numbers change**.

## Common misconceptions
- Jumping straight to “run the profiler” without a theoretical estimate first. Most kernels can be classified on scratch paper, and that scratch-paper derivation is exactly what the interviewer wants to see.
- Using `nvidia-smi`'s GPU utilization as evidence of being compute-bound. That metric only says some kernel is resident on the GPU, **not that the ALUs are busy the whole time**; 100% GPU utilization can coexist with blocking waits throughout.
- Missing the third state: latency-bound. Then grinding on bandwidth for a latency-bound kernel, entirely the wrong direction.
- A Tensor Core workload where the ridge point is computed from FP32 peak compute — up to ~15x off, flipping the conclusion outright.

## Key takeaways
- The H100 BF16 dense ridge point is roughly **295 FLOPs/byte**; below it memory-bound, above it compute-bound.
- Decode at small batch has an arithmetic intensity of only 1~2, two orders of magnitude below the ridge point; growing the batch is the single most important lever — the whole performance logic of LLM serving in one sentence.
- When DRAM and SM utilization are both low you are latency-bound, and tuning bandwidth is a no-op; fix occupancy first.

---


The third state is the one most people overlook: when DRAM and SM utilization are both low, the system is **latency-bound**, where the roofline model does not even apply — so "go optimize bandwidth" heads in the wrong direction.

Treating the GPU utilization read from `nvidia-smi` as evidence of **compute-bound** is a classic mistake: the metric only means a kernel is already resident on the GPU, **not that the ALUs are computing at full tilt**. Also, for Tensor Core workloads, computing the ridge point from the FP32 theoretical peak skews the result by about 15x and flips the conclusion entirely.


> A practical addition: the roofline is generally drawn for a **single kernel**; one training step contains dozens of kernels with very different arithmetic intensities. MFU at the step level is a weighted blend. A 45% MFU training step can hide one badly memory-bound kernel dragging down a pile of compute-bound ones.
> **Judge the roofline per kernel; judge MFU per step.**


> One refinement of the ridge point: the roofline assumes you can saturate peak bandwidth; but even with perfect coalescing, real DRAM efficiency usually tops out at 80–85%.
> So in practice a kernel's effective ridge point is closer to 250 FLOPs/byte than to 295.
> Comparing measured arithmetic intensity against the textbook theoretical ridge point can make you think a memory-bound kernel still has headroom when it is actually at the ceiling.

> One more point: arithmetic intensity itself shifts with cache hits. The roofline counts **bytes of HBM traffic**.
> If a kernel's working set fits entirely in the 50MB L2 cache, its **effective arithmetic intensity** is far higher than what you would estimate from the code.
> The DRAM throughput counter is what tells you which bottleneck region the kernel is actually in.
