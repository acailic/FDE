<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/09-GPU架构与执行模型.md sha256:2d03e2b0f930587a53ebd4110a0bd70d03b9a929dad6842c9c7fbb8ca271e7aa -->
# GPU architecture and execution model

One-sentence intuition: a GPU uses oceans of small cores to slam "the same operator" into big blocks of data — keeping it fed takes coalesced memory access, high occupancy, and the right precision/tensor cores; when it can't be fed, even the priciest card is just an expensive fan.

## Intuition

Unlike a CPU's "a few complex cores + deep caches + low-latency branching", a GPU is built for **throughput**:

| Concept | Intuition |
|------|------|
| SM / compute unit | Clusters of many parallel processors |
| Warp/wave (e.g. 32 threads) | A group of threads executing in lockstep; divergence hurts performance |
| Occupancy | Enough resident warps to hide latency |
| HBM memory | High bandwidth; high latency relative to registers |
| Tensor Core | Accelerator units built for matrix multiply-accumulate (mixed precision) |
| Kernel | The function dispatched to the GPU in one launch |

The core of an LLM is repeated **matrix multiplication** and attention. Performance usually bottlenecks on:

1. **Compute limits** (FLOPS);  
2. **Bandwidth limits** (moving weights/KV from HBM);  
3. **Launch/synchronization overhead** (kernels chopped too fine).

The decode phase of inference is often **memory-bound**: each step moves the big weights to produce only a few tokens. That is why quantization, operator fusion, continuous batching, and KV paging all attack bandwidth and utilization, rather than just "buying more FLOPS".

```mermaid
flowchart LR
  HBM[HBM weights/KV] -->|bandwidth| L2
  L2 --> RF[Registers/shared memory]
  RF --> TC[Tensor Core compute]
  TC --> OUT[Activations/logits]
```

## Worked example (numbers/scenarios)

**Scenario A: why adding cards doesn't scale QPS linearly**

When decoding is bound by weight bandwidth, replicating to two cards the naive way can let communication or copying overhead eat the gains. Pick the right parallelism strategy (replicas to scale throughput vs tensor parallelism to split the model).

**Scenario B: low utilization on short requests**

A single short prompt: kernel launches and warm-up take a large share, and the GPU utilization curve stays "low and spiky". Continuous batching stacks multiple requests into the same iteration, raising effective occupancy.

**Scenario C: precision and tensor cores**

FP16/BF16/FP8 go through tensor cores; pure-INT paths depend on kernel support. Blind FP32 inference is slow and memory-hungry. Accept against the same eval suite to avoid numerical surprises.

## Trade-offs interviewers ask about

1. **A stronger single card vs more cards**  
   - One card saves engineering; scale and HA need multiple cards. Check whether the bottleneck is memory, compute, or QPS.

2. **Chasing theoretical FLOPS vs measured tokens/s**  
   - Marketing FLOPS are often unreachable. Contracts and capacity go by measured numbers.

3. **Fused kernels / compilation optimizations vs debuggability**  
   - Compiled is fast, but when it breaks, it is hard to trace. Lock versions in production and canary.

4. **MIG partitioning vs whole cards**  
   - MIG isolates tenants; it may lower the maximum model size. See the noisy-neighbor note.

## How FDEs use this in the field

- **Debugging mantra**: look at utilization, memory, and whether it is memory-bound before guessing the model is "broken".  
- **Selection conversations**: explain "bandwidth-bound decoding" to procurement so they don't just compare TFLOPS.  
- **Observability**: `SM utilization`, HBM bandwidth, power draw, clock throttling (thermal/power limits).  
- **Environment**: lock the driver/CUDA/engine version matrix down hard.  
- **Cloud links**: for GPU machine types and regional quotas see [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md).

## Related notes in this knowledge base

- Same track: [01 GPU memory](./01-gpu-memory-and-vram.md), [02 quantization](./02-quantization.md), [05 continuous batching](./05-continuous-batching.md), [08 FSDP](./08-distributed-training-and-parallelism-fsdp.md)  
- Production: [Latency optimization](../04-production-system-design/07-latency-optimization.md), [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)  
- In production: [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## Recap

Understanding the GPU execution model is about seeing through "why optimization A beats spending money on more cards". FDEs use the language of bottlenecks for selection and debugging. The next note closes out multi-tenancy: noisy neighbors and the KV fair share.


## Going deeper: reading the graphs (utilization)

- **Low utilization + high latency**: possibly queuing, CPU preprocessing, or requests chopped too fine;  
- **High utilization + low throughput**: possibly compute/bandwidth already maxed out — needs quantization/batching/bigger cards;  
- **High memory + low utilization**: possibly KV hoarding, low concurrency, or fragmentation.  

### Field checklist
- [ ] You can state whether the current bottleneck is compute or bandwidth
- [ ] Driver/CUDA/engine version matrix locked
- [ ] Thermal throttling/power limits under monitoring
- [ ] Capacity planning uses measured tokens/s
- [ ] Procurement comparisons include memory bandwidth, not just TFLOPS

### Common misconceptions
FLOPS-only thinking; ignoring that decoding is memory-bound; inferring inference QPS from training benchmarks.


## Commonly confused points

- CUDA Cores and Tensor Cores excel at different precision paths.  
- High occupancy is not the only goal; wrong tiling can also be "fully occupied yet slow".  
- CPU preprocessing and data loading can make the GPU look idle when it isn't.

## 60-second interview answer

GPUs are designed for throughput and LLM decoding is usually bandwidth-bound, so quantization, batching, and fused kernels often beat chasing TFLOPS. When debugging, look at utilization, bandwidth, memory, and queues, then decide whether to add cards or change the Serving setup.


## Mapping to the Serving knobs

| Bottleneck intuition | Knobs to try first |
|----------|----------|
| Bandwidth / weight movement | Quantization; larger batches to reuse weights |
| KV memory | Paging; length limits; KV quantization |
| Queues | More replicas; rate limiting; degradation |
| Small-request overhead | Continuous batching |

Translate the architecture language into tunable parameters, and decisions can actually be pushed through in meetings.

## References and sources

- Original synthesis: throughput-oriented architecture, memory-bound decoding, and field debugging mantras.  
- Public NVIDIA GPU architecture white papers and general training material.  
- Industry practice in inference performance analysis (profilers, utilization curves).  
- This knowledge base's notes on memory, quantization, and latency.
