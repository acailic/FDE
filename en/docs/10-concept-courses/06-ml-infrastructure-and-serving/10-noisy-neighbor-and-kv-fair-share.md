<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/10-吵闹邻居与KV公平份额.md sha256:1a96ba852d265aa77c77de11e032feba14c1f1abf6aace2899a2e7eba9e0d969 -->
# Noisy neighbors and the KV fair share

One-sentence intuition: on a shared GPU, one "super-long, super-slow, super-greedy" tenant can drag everyone down — use queues, quotas, and KV memory shares to cage the noisy neighbor.

## Intuition

**Noisy neighbor**: when tenants share resources, one side's burst usage causes latency/failures for another side, even when the overall averages "look fine".

In LLM Serving, the contention points include:

| Resource | How it gets noisy | Consequence |
|------|----------|------|
| KV / memory | Huge contexts and high concurrency fill up the block pool | Others OOM or queueing explodes |
| Per-iteration compute | Huge batches / long generations | Others' TTFT/TPOT degrade |
| Queues | Flooding with no priorities | Interactive traffic starves behind batch jobs |
| Prefix cache | Giant prefixes occupy the cache | Hit rates drop for everyone else |

**KV fair share**: set a maximum KV budget (or `max_num_seqs`, max concurrent tokens) that a tenant/route class may consume; queue or reject beyond the limit instead of letting whoever arrived first eat it all.

```mermaid
flowchart TD
  R[Request] --> A{Tenant quota}
  A -->|within limit| B{Global KV pool}
  A -->|over limit| Q[Tenant queue / 429]
  B -->|blocks free| S[Enter continuous batching]
  B -->|no blocks| Q2[Global queue or rejection]
  S --> M[Schedule by priority]
```

Fairness is not "everyone equally slow" — it is **isolating the blast radius**: when batch reports blow up, support conversations still meet their SLO.

## Worked example (numbers/scenarios)

**Scenario A: two teams on an internal platform**

| Tenant | Pattern | Unmanaged | Managed |
|------|------|--------|--------|
| Chat | Short, streaming | P95 3s | P95 1.2s |
| Nightly summaries | Long, high concurrency | Drags chat down | Capped at 30% of KV, nighttime window |

**Scenario B: a quota design sketch**

```text
tenant_A:
  max_concurrent_seqs: 16
  max_input_tokens: 8k
  max_output_tokens: 1k
  kv_budget_fraction: 0.4
  priority: high
tenant_B:
  max_concurrent_seqs: 8
  max_input_tokens: 32k
  kv_budget_fraction: 0.3
  priority: bulk
reserve_system: 0.3   # burst and high-priority
```

Return a clear error code and a "retry hint" when the limit is exceeded, so clients don't spin into a retry storm.

**Scenario C: coordinating with the gateway**

Hard caps inside the engine prevent OOM; the gateway handles per-API-key QPS, daily budgets, and a \$ cap. You need both layers; see the rate-limiting note.

## Trade-offs interviewers ask about

1. **Hard isolation (separate cards/MIG/replicas) vs soft isolation (quotas)**  
   - Hard isolation is stable and expensive; soft isolation is cheap and can leak. Key customers can go hard, the long tail soft.

2. **Reject vs queue forever**  
   - Rejection protects the SLO; queueing needs timeouts and a visible position. Avoid unbounded queues.

3. **Global fairness vs paid priority**  
   - Commercially, priority is allowed; technically you still need a guaranteed minimum share to prevent starvation.

4. **Fair by request count vs fair by tokens**  
   - LLMs should cost by **token/KV**; counting requests lets long documents game the system.

## How FDEs use this in the field

- **Design reviews**: for multi-tenancy you must answer "who can eat up all the KV?" and "where do big customers' batch jobs go?".  
- **Defaults**: global length limits and global concurrency limits first; then fine-tune per tenant.  
- **Drills**: send oversized requests from a load-test account and see whether they drag down the canary tenant.  
- **Observability**: per-tenant queueing, rejections, KV usage, P95; alerts routed by tenant.  
- **Contracts**: spell out overages and priority; check them against the rate-limiting and quota items in [Productionization checklist](../../03-ai-in-production/productionization-checklist.md).  
- **Infrastructure**: for node pools and quotas see [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md).

## Related notes in this knowledge base

- Same track: [05 continuous batching](./05-continuous-batching.md), [06 PagedAttention](./06-paged-attention.md), [04 Serving](./04-inference-serving-vllm-tgi.md), [01 GPU memory](./01-gpu-memory-and-vram.md)  
- Production: [rate limiting](../04-production-system-design/05-rate-limiting.md), [Circuit breaking and backpressure](../04-production-system-design/09-circuit-breaking-and-backpressure.md), [SLO-SLI and error budgets](../04-production-system-design/20-slo-sli-and-error-budgets.md)  
- MLOps: [Model monitoring](../05-mlops-and-lifecycle/04-model-monitoring.md)

## Recap

In multi-tenant Serving, fairness and blast radius decide the game, not just peak tokens/s. FDEs use KV/concurrency quotas, priorities, and hard-isolation options so noisy neighbors cannot shout the system down. This track closes here and loops with the MLOps track's monitoring and gates.


## Going deeper: priorities and preventing starvation

High priority cannot take 100%: leave bulk a minimum share or a nighttime window, or batch jobs never finish and the system gets blown up through side doors. Classic QoS: the three tenant classes `guaranteed / burstable / best-effort` map to different KV fractions and concurrency.

### Rejection response contract
```json
{"error":"tenant_kv_quota_exceeded","retry_after_ms":2000,"hint":"reduce max_tokens or later"}
```
Clients back off according to the contract; retries without jitter are forbidden.

### Field checklist
- [ ] Global length/concurrency limits on by default
- [ ] Per-tenant KV/concurrency quotas
- [ ] An isolation policy for chat vs batch
- [ ] Noisy-neighbor drills done
- [ ] Rate limiting at both the gateway and the engine
- [ ] Per-tenant metrics and alerts

### Common misconceptions
Rate limiting by QPS only, not by tokens; unbounded queues; a multi-tenant shared prefix cache with no keys; relying on "everyone behaves".

## References and sources

- Original synthesis: noisy points in LLM scenarios, KV shares, and two-layer gateway/engine rate limiting.  
- General systems thinking on multi-tenancy and QoS.  
- Public documentation on inference engine scheduling/limits (concept level).  
- This knowledge base's notes on rate limiting, backpressure, SLOs, and memory.
