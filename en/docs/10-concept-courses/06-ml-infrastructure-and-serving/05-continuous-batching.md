<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/05-连续批处理Continuous-Batching.md sha256:c1dc7b713e51d5b1eaf2d5ad80ad793a8a20e45e2317b10b821a36fcd45115fd -->
# Continuous batching

One-sentence intuition: don't wait for a whole batch to start together and finish together — at each decode step, whoever is done hops off and whoever is new cuts in, so the GPU never sits idle in the sun while "short requests wait for long ones".

## Intuition

Static batching: gather B requests, then run; the longest sequence decides how long everyone waits, and short requests waste compute in the tail.

**Continuous batching (continuous / in-flight batching)**: maintains the "current set of active sequences" at the token-step (iteration) level. When one finishes with EOS → its slot is immediately freed for the next request in the queue. It fits autoregression well: every step computes the next token together, but the lifecycles differ.

```mermaid
sequenceDiagram
  participant Q as Queue
  participant S as Scheduler
  participant G as GPU iteration
  Q->>S: new requests A/B
  S->>G: iteration 1: A,B
  G-->>S: A not done, B done
  S->>Q: pull C
  S->>G: iteration 2: A,C
```

The gains are mainly in **throughput (tokens/s, QPS)** and GPU utilization; for per-request latency: queuing may get shorter, but under high load it can also jitter because iterations are shared — measure it with SLAs.

It usually comes bundled with **PagedAttention**: dynamic entry and exit need flexible KV memory management for continuous batching to squeeze out its gains.

## Worked example (numbers/scenarios)

**Scenario A: mixed long and short requests**

| Strategy | Behavior | Throughput |
|------|------|------|
| Static batch=8 | short requests wait for 2k long generations to finish | low |
| Continuous batching max=8 | short requests finish first and free their slots | clearly higher |
| Unbounded concurrency | memory fills up, OOM / jitter | unusable |

**Scenario B: parameter knobs**

- `max_num_seqs`: cap on concurrent sequences;  
- `max_num_batched_tokens`: token budget per step;  
- timeouts and fair queuing: keep giant requests from hogging everything (see [10](./10-noisy-neighbor-and-kv-fair-share.md)).

The load-test set must mix short classification, medium chat, and long summarization — otherwise the numbers lie.

**Scenario C: the streaming experience**

Under continuous batching, TTFT is still affected by the queue and prefill. On the product side: acknowledge "received" first and stream tokens out; on the engineering side: prefill/decode disaggregated scheduling (if the engine supports it) to reduce interference.

## Trade-offs interviewers ask about

1. **Higher concurrency vs steadier P99**  
   - Concurrency raises throughput, but P99 can degrade. Set caps from the error budget.

2. **Continuous batching vs one model copy per request**  
   - Copies isolate well but utilize poorly; a shared engine utilizes well but needs fairness.

3. **Batching by request count vs batching by token budget**  
   - A token budget controls memory and iteration time better; most modern engines support it.

4. **Stacking with speculative decoding**  
   - It stacks, but scheduling gets more complex; stabilize continuous batching first, then turn on speculation (see [07](./07-speculative-decoding.md)).

## How FDEs use this in the field

- **Commitments**: external SLOs use P95/P99; don't demo with idle-load tokens/s.  
- **Configuration**: set hard caps from memory and target context; write them into Helm values.  
- **Observability**: queue wait, active sequence count, iteration time, generated length per request.  
- **Incidents**: for latency spikes, first check whether over-long requests are hogging capacity — add length limits and tenant quotas.  
- **Checklist**: peak-traffic assumptions and rate-limiting behavior visible to users (productionization checklist).

## Related notes in this knowledge base

- Same track: [04 serving](./04-inference-serving-vllm-tgi.md), [06 PagedAttention](./06-paged-attention.md), [10 noisy neighbors](./10-noisy-neighbor-and-kv-fair-share.md)  
- LLM: [Autoregressive decoding](../01-llm-and-genai-fundamentals/26-autoregressive-decoding.md), [KV cache](../01-llm-and-genai-fundamentals/16-kv-cache.md)  
- Production: [Latency optimization](../04-production-system-design/07-latency-optimization.md), [rate limiting](../04-production-system-design/05-rate-limiting.md)

## Recap

Continuous batching keeps the GPU busy under dynamic request load. FDEs must manage both the throughput knobs and fairness, avoiding "a pretty average while big customers drag small requests to death". The next note looks at how KV paging reduces memory waste.


## Going deeper: prefill and decode

- **Prefill**: consumes the full prompt, compute-intensive, generates the first token;  
- **Decode**: generates step by step, usually bandwidth-bound.  

Long prefill requests block other requests' iterations in the same batch — some engines do chunked prefill or disaggregated scheduling. If field P95 TTFT is bad, first check whether over-long prefills are dragging it down.

### Field checklist

- [ ] Max concurrency / per-step token budget grounded in data
- [ ] Load-test set with mixed long/short lengths
- [ ] Over-long requests isolated or degraded
- [ ] Queue-wait metrics wired into alerts
- [ ] SLOs judged on P95/P99, not just the average

### Common misconceptions

Raising concurrency without bounds; optimizing throughput while ignoring tail latency; mixing batch jobs and online chat in one pool with no priorities.


## Common confusion points

- Continuous batching is **not** simply a bigger static batch — the key is iteration-level scheduling.  
- As throughput rises, P99 can get worse — report the two together.  
- In casual speech it sometimes gets mixed up with "dynamic batching"; in an interview it's enough to be clear about iteration-level.

## Interview 60 seconds

Static batching is dragged down by the longest sequence; continuous batching frees slots for finished sequences at every step, raising GPU utilization. I would set concurrency caps with load tests mixing long and short requests, and pair them with a fair queue so long requests don't starve short ones.


## The product experience

With streaming output, users perceive TTFT plus a steady pace afterwards. Continuous batching improves system throughput; if the queue grows, TTFT can still get worse. Product and capacity must be set together: a maximum queue, or fail fast.

## References and sources

- Original synthesis: static vs continuous batching and mixed-workload load testing.  
- Public descriptions of iteration-level scheduling in Orca / vLLM and similar systems (concept level).  
- The autoregression, KV, and rate limiting notes in this knowledge base.  
- Parameter names vary by engine; go by the docs of the chosen version.
