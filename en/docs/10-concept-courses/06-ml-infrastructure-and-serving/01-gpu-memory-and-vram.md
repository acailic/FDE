<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/01-GPU显存与VRAM.md sha256:b73ac806b78c3f9f40ad532cc330d028aae47a6febca353f285f9930f2d97551 -->
# GPU memory and VRAM

One-sentence intuition: compute marketing quotes FLOPS, but whether a model runs at all is decided by VRAM first — weights, activations, the KV cache and fragmentation all compete for this "fast desktop".

## Intuition

**VRAM** is the high-bandwidth memory on the GPU board. LLM inference eats up four main blocks:

| Consumer | Meaning | Rough-sizing intuition |
|------|------|----------|
| Weights | The parameters themselves | parameter count × bytes/parameter (FP16 ≈ 2B) |
| Activations | Intermediate forward-pass tensors | scales with batch, sequence length and hidden size |
| KV cache | K/V of already-generated tokens | layers × heads × dims × sequence × precision × batch |
| Framework overhead | Fragmentation, workspace, CUDA context | usually reserve 1–3GB+ |

For illustration: a 7B model at FP16 is ~14GB in weights alone; add long-context KV and a single 24GB card can end up as "the model fits, one concurrent request and it OOMs".

```mermaid
flowchart LR
  subgraph VRAM
    W[Weights]
    A[Activations]
    K[KV Cache]
    O[Overhead/Fragmentation]
  end
  Req[Request concurrency and length] --> K
  Req --> A
  Model[Model size and precision] --> W
```

Related levers: quantization shrinks the weights (see [02](./02-quantization.md)); PagedAttention cuts KV waste (see [06](./06-paged-attention.md)); continuous batching raises utilization but pushes up concurrent memory (see [05](./05-continuous-batching.md)).

## Worked example (numbers/scenarios)

**Scenario A: sizing "does it fit on 1×A10 24GB"**

| Configuration | Weights approx. | Headroom for KV/concurrency | Verdict |
|------|--------|----------------|------|
| 7B FP16 | ~14GB | ~8–9GB | feasible with short context and low concurrency |
| 7B INT8 | ~7GB | more comfortable | higher concurrency on the same card |
| 13B FP16 | ~26GB | negative | needs a bigger card or quantization / multiple cards |
| 70B FP16 | ~140GB | — | multi-card tensor parallelism or aggressive quantization |

The numbers are order-of-magnitude illustrations; go by measured `nvidia-smi` / framework logs.

**Scenario B: OOM troubleshooting order**

1. Check whether the weights fit at all (single-card / multi-card placement map);  
2. Lower `max_model_len`, concurrency, and `gpu_memory_utilization`;  
3. Switch KV precision (FP16→FP8/INT8, if supported);  
4. Check for fragmentation: mixed long/short workloads causing allocation failures.

**Scenario C: training vs inference**

Training also needs gradients and optimizer states (Adam can reach several times the parameter count), so the same 7B is far more memory-hungry in training than in inference. Most FDE pilots are inference; don't estimate serving cards with training numbers.

## Trade-offs interviewers ask about

1. **Bigger cards vs more small cards in parallel**  
   - Big cards are simple; multi-card adds communication and engineering. For latency-sensitive work, minimizing cross-card traffic comes first.

2. **Reserved memory vs squeezing utilization**  
   - Squeezing gives high throughput but OOMs at spikes. In production set a utilization cap (e.g. 0.85–0.92).

3. **Longer context vs more concurrency**  
   - The two compete for KV. The product must settle the SLA first: long documents or high QPS.

4. **Uniform card fleet vs heterogeneous**  
   - Uniform fleets are easy to operate; heterogeneous ones save money but complicate scheduling (see [10 noisy neighbors](./10-noisy-neighbor-and-kv-fair-share.md)).

## How FDEs use this in the field

- **Project kickoff**: build a memory budget table from "target context × target concurrency × model" before talking procurement.  
- **Acceptance**: load-test on the **customer's target hardware**; never make promises from a laptop GPU.  
- **Observability**: export memory high-water marks, OOM counts, and KV usage; feed them into the cost dashboard.  
- **Cloud side**: for GPU quotas and regions see [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md).  
- **Checklist**: the peak-load and SLA items of the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md).

## Related notes in this knowledge base

- Same track: [02 quantization](./02-quantization.md), [05 continuous batching](./05-continuous-batching.md), [06 PagedAttention](./06-paged-attention.md), [09 GPU architecture](./09-gpu-architecture-and-execution-model.md)  
- LLM: [KV cache](../01-llm-and-genai-fundamentals/16-kv-cache.md), [Context window](../01-llm-and-genai-fundamentals/02-context-window.md)  
- Production: [Latency optimization](../04-production-system-design/07-latency-optimization.md), [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)

## Recap

VRAM is the hard constraint of serving. An FDE should first be able to compute weights and KV before talking throughput optimization. The next note uses quantization to bring the weight bytes down.


## Going deeper: rough KV sizing (for teaching)

Approximation: `KV ≈ 2 * layers * kv_heads * head_dim * seq_len * batch * bytes_per_elem` (covering both K and V).  
GQA/MQA shrink `kv_heads`. Long-context products must put KV into the capacity table, not just divide "model GB".

### Fragmentation and utilization

When contiguous allocation fails, `nvidia-smi` may still show "free memory left" — that is fragmentation. Paged KV (PagedAttention) mitigates this kind of waste.

### Field checklist

- [ ] Memory budget table for target context × concurrency
- [ ] OOM load test on the customer's target card model
- [ ] `gpu_memory_utilization` leaves a safety margin
- [ ] Training vs inference numbers not mixed up
- [ ] Memory high-water marks fed into the dashboard

### Common misconceptions

Sizing cards by parameter count alone; promising data-center throughput on consumer cards; ignoring the extra overhead of multi-card communication.


## Common confusion points

- **Memory usage ≠ utilization**: full occupancy can be idle waiting; low utilization can still be close to OOM (KV reservations).  
- **Parameter-count GB** covers only the weights; product commitments must add KV.  
- **Total memory across multiple cards** cannot simply be added up and handed to a single request (the parallelism scheme matters too).

## One-week rollout cadence (capacity)

| Day | Action |
|----|------|
| D1 | Lock in model precision and target window |
| D2 | Rough-size weights + KV, pick the card model |
| D3 | Smoke-test loading in the customer environment |
| D4 | Step-load concurrency until the OOM boundary |
| D5 | Write the budget table and alert thresholds |

## References and sources

- Original synthesis: the four memory consumers of inference and the sizing table.  
- General knowledge of NVIDIA memory/CUDA; memory log fields of the various inference frameworks.  
- The KV cache and cost notes in this knowledge base.  
- GB figures in the tables are teaching illustrations; go by measured values at launch.
