<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/2.梳理gpu的存储层次.md sha256:0c9643c70c53d1d22da1cf541868e60ef2de22a4b184693289a2672375033614 -->
# Walk me through the GPU memory hierarchy: registers, shared memory, L2 cache, HBM. Where does data live at each level, and why?


> **In one line**: registers, shared memory, L2 cache, and HBM trade capacity against access speed, with latencies ranging from roughly 1 cycle to 600 cycles. High-performance kernels are fast because they preload data into these smaller, faster levels, and every byte read out of HBM gets reused many times (tiled matmul and FlashAttention both follow this idea). H100 BF16 compute is about 1000 TFLOPS, but HBM bandwidth is only about 3.35 TB/s — if every operand had to be read from global memory, the compute units would starve waiting for data.

## How to approach it
List the levels quickly, then focus on the two that decide performance: shared memory and HBM, with approximate numbers attached. NVIDIA interviewers have heard countless candidates say “registers are fast, global memory is slow”; what sets you apart is knowing roughly how fast each level is, and what data you would place at which level in a real kernel (say, tiled matmul).

## Strong reference answer
From fastest to slowest, using a modern datacenter GPU (H100 class) as the example; all values are approximate:

| Level | Scope | Capacity | Latency | Notes |
| ---- | ---- | ---- | ---- | ---- |
| Registers | Private per thread | Up to 64K 32-bit registers per SM | ~1 cycle | Allocated and managed by the compiler |
| Shared memory (same SRAM as L1) | Per thread block | Up to 228 KB per SM | ~20–30 cycles | Programmer-managed; a scratchpad |
| L2 cache | Shared across the whole GPU | ~50 MB | ~200 cycles | Shared by all SMs |
| HBM (global memory) | Shared across the whole GPU | 80 GB | ~400–600 cycles | ~3.35 TB/s bandwidth on H100 |

```mermaid
flowchart LR
    A[Registers<br>~1 cycle / per thread] --> B[Shared/L1 cache<br>~20–30 cycles / per block]
    B --> C[L2 cache<br>~200 cycles / whole GPU]
    C --> D[HBM<br>~400–600 cycles / 3.35 TB/s]
    A -.-> D
    note[Register spills land in local memory, which is HBM underneath]
```

Two more special memory spaces:
- Constant memory: small, cached, optimized for broadcast reads; suited to cases where every thread reads the same value.
- Local memory: a trap concept. Register-spilled data lives here; despite the name “local”, the backing store is device memory (HBM); accesses may hit the L1/L2 caches, and on a miss they go straight to HBM.

Why this hierarchy matters: H100 BF16 compute is about 1000 TFLOPS, but HBM bandwidth is only about 3.35 TB/s. If every operand were read from HBM, effective throughput would land in the hundreds of GFLOPS — several orders of magnitude below the chip's peak. The core idea of high-performance kernels is to preload data into shared memory and registers so that every byte fetched from HBM gets reused again and again.

Divide the two key numbers above and the whole optimization logic falls out: 1000 TFLOPS against 3.35 TB/s means that to keep the compute units fed, a kernel needs **about 300 floating-point operations for every 1 byte read from HBM**.
Check a BF16 vector add against that bar: each element costs two reads and one write — 6 bytes of data movement for 1 flop, an arithmetic intensity of only 0.17. At 3.35 TB/s bandwidth its ceiling is 0.56 TFLOPS, just 0.06% of the chip's peak. No amount of scheduling optimization changes that, because the operation has zero data reuse.
This is the roofline model, and it also explains operator fusion: fusing an elementwise op into the matmul that produces its inputs adds almost no compute and saves a round trip to HBM for every element.

The classic example is **tiled matmul**: each thread block loads one tile of matrix A and one tile of matrix B from HBM into shared memory once; after a thread sync, every thread can read those two tiles repeatedly — dozens of times — from the shared-memory scratchpad and accumulate results in registers. Each reuse of the same data costs an order of magnitude less (tens of cycles instead of hundreds).
FlashAttention applies exactly the same idea to attention: it never writes the full attention matrix out to HBM, computing in shared-memory tiles instead — which is why FlashAttention is faster despite a higher total FLOPS count (the backward pass recomputes).

The same hierarchy produces the performance failure modes interviewers love to probe:
- Too many registers per thread → fewer warps resident per SM (occupancy drops), or spills into local memory backed by HBM;
- Shared memory has 32 banks, and conflicting accesses serialize what should be parallel reads;
- Uncoalesced global memory reads waste most of each memory transaction's bandwidth.

Here is the four-level hierarchy summarized again by speed and scope (H100 class, approximate values):

| Level | Latency | Bandwidth | Scope |
| ---- | ---- | ---- | ---- |
| Registers | ~1 cycle | not specified | per thread |
| L1 / shared memory | ~20–30 cycles | aggregate bandwidth can reach TB/s; a programmer-controlled scratchpad | per block |
| L2 cache | ~200 cycles | not specified | whole GPU |
| HBM (global memory) | ~400–600 cycles | ~3.35 TB/s | whole GPU |

## Follow-up questions interviewers often ask
- “I added a small per-thread array and my kernel got slower. Why?”
  Most likely the compiler could not keep the dynamically indexed array in registers, so the data spilled to local memory; every access now adds memory traffic, and on a cache miss it goes straight to HBM.
- “When would you use constant memory?”
  When every thread reads exactly the same value (convolution filter coefficients, scalar hyperparameters, etc.); its broadcast cache can serve an entire warp in one go.
- “Where does the KV cache live during LLM inference?”
  In HBM. That is exactly why decoding is **memory-bandwidth-bound**: every generated token keeps re-reading weights and the KV cache from HBM.
- What changed with Hopper?
  The unified L1/shared memory is larger (up to 228 KB); a TMA unit was added that asynchronously bulk-copies global memory data into shared memory; and thread-block clusters let blocks on neighboring SMs access each other's shared memory.

## Common misconceptions
- Conclusions without numbers: saying only “shared memory is faster than global memory” without “shared memory is tens of cycles, HBM is hundreds, and shared memory's aggregate bandwidth reaches TB/s” just sounds like rote memorization.
- Assuming local memory is fast: the name “local” misleads easily; register spilling is a classic silent performance killer, and you can inspect local-memory traffic with `-Xptxas -v` or the Nsight tools.
- Treating shared memory as a transparent cache: shared memory is programmer-managed; unless your code (or the library kernel underneath) explicitly writes data into it, nothing lands there automatically.
- Reciting the hierarchy without connecting it to real kernels: at minimum, walk through the logic of tiled matmul; if you can also mention FlashAttention tiling attention in shared memory, you show you understand the link between the hardware and the ML workloads big labs actually run.

## Key takeaways
1. Remember the approximate latencies — 1 cycle / tens of cycles / hundreds of cycles — plus the key number, ~3.35 TB/s for H100 HBM; the numbers themselves are the answer.
2. The essence of high performance: reuse every byte read out of HBM as many times as possible; tiled matmul and FlashAttention both get there by staging data in shared memory.
3. Local memory is HBM underneath; register spilling is a silent performance killer, and `-Xptxas -v` or Nsight will localize it.

> **Editor's note**: Local memory is a trap term — it sounds private and fast, but the backing store is HBM. If adding a small per-thread array makes your kernel slower, it is almost always register spilling; check with `-Xptxas -v` or Nsight. Do not describe shared memory as a transparent cache: it is managed manually by the programmer, and data never lands there automatically. A strong answer does not just list cycle counts — it ties the hardware architecture to the actual workload, walks through the data reuse logic of tiled matmul, and ideally mentions FlashAttention's shared-memory tiling idea.


One more thing worth adding about Hopper's TMA — it changed how data gets preloaded: hardware descriptors asynchronously bulk-copy data from global memory into shared memory, and the transfer consumes no registers and no warp issue slots. That is what lets warp-specialized pipelines (some warps copying, some warps computing) hide HBM's long latency, without the enormous register pressure double-buffering imposed under the old approach.
