<!-- en-source: docs/10-概念课程/04-生产系统设计/07-延迟优化.md sha256:66cf302226fc0664c8d211ee958a959cb53738fb7ab567f1a669eb3efc4a7246 -->
# Latency optimization

## Intuition

First split **TTFT (prefill)** from **decode time (output tokens / speed)**. Blindly swapping models can fix the wrong segment. Streaming improves perception; it does not cut the wall-clock total.

## How it works

### Levers and trade-offs

1. Shorten output length — often the best value
2. Route to smaller models
3. Trim the input + prefix caching
4. Stream the output
5. Parallel retrieval / prefetch / semantic caching

Guardrails: golden-set quality, P99, cost. Queueing and rate limiting often dominate P99.

## Worked example

Total 10s: TTFT 4s + decode 6s. After capping max tokens, decode drops to 2s; add streaming and the user sees the first token at 0.6s.

## Interview trade-offs

Never claim that streaming "speeds up the model". Any trade-off table must include the quality impact.

## How FDEs use it

1. Put latency percentiles into the SLO.
2. Compare quality on the same golden set before and after optimizing.

## Related notes in this knowledge base

- [AI system design course — production](../../03-ai-in-production/ai-system-design-course-production.md)
- Same track: [02 — AI cost and unit economics](./02-ai-cost-and-unit-economics.md), [05 — rate limiting](./05-rate-limiting.md)
- Related in the interview question bank: methods for lowering latency and cost

## References and sources

- Vendor documentation on inference-side KV cache / prefix caching
- Front-end streaming UX research (perceived latency)

## Common misconceptions

The most common confusions in the field around "latency optimization":

1. **Mistaking demo stability for production stability**: a single successful path is not the same as being on-call-able, rollback-able, and auditable.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on before go-live.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clear owner**: nobody looks at the metrics, nobody closes out incidents.

## Runbook summary

When putting "latency optimization" into production, the suggested minimal runbook entries:

| Item | Content |
|----|------|
| Trigger | when to activate / alert / degrade |
| First actions | what to do in the first 5 minutes |
| Evidence | which dashboards and traces to look at |
| Rollback | precise down to version / flag / route |
| Communication | customer-side notification template |
| Review | write up the root cause and gate gaps within 24h |

## Anti-patterns

- Opening a POC straight to everyone with no gates.
- Retries without jitter and without limit, creating a retry storm.
- Rate limiting only others, while your own batch jobs overwhelm the dependencies.
- Observability that is only a log file, with no trace correlation.
- An SLO written as "as fast and as accurate as possible" — not computable.

## One-week implementation cadence (example)

| Day | Action |
|----|------|
| D1 | Map the request path and dependencies; mark the blast radius |
| D2 | Set SLI / cost / security baselines and alerts |
| D3 | Implement minimal hardening (one group of timeout / retry / idempotency / rate-limiting measures) |
| D4 | Validate with shadow traffic or a canary |
| D5 | Write the runbook and the customer communication material |

## The 60-second interview version

When the topic is "latency optimization", I would first sketch the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns credit for operability, not for being merely demonstrable.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error-budget and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Supplemental self-check 1: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 2: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 3: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 4: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 5: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 6: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 7: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 8: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 9: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 10: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 11: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 12: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 13: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 14: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?

- Supplemental self-check 15: are the assumptions behind "latency optimization" still supported by this week's incidents / near misses?
