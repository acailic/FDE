<!-- en-source: docs/10-概念课程/04-生产系统设计/09-熔断与背压.md sha256:3f34e2ba930baee7f348b431ab6695a75bfdc54781be673e72fc78a09e53b82f -->
# Circuit breaking and backpressure

## Intuition

**Circuit breaking**: when a downstream is sick, fail fast instead of dragging the thread pool down with it. **Backpressure**: make the upstream slow down (queue length, rejection, smaller window) rather than buffering without bound until OOM.

## How it works

### Patterns

| Pattern | Behavior |
|------|------|
| Circuit breaker | closed / half-open / open |
| Bulkhead isolation | separate pools and connections |
| Backpressure | block / drop / degrade |
| Timeout | mandatory, otherwise things hang half-dead |

For AI: when the model provider is flapping, trip the circuit → cached answers / rule-based replies / a smaller model, instead of queueing without end.

## Worked example

The retrieval cluster's P99 spiked while generation still waited synchronously. Added a 300ms timeout + a circuit breaker + an "answer only from citations, refuse otherwise" degradation policy, and the error budget survived.

## Interview trade-offs

Trade-off: failing fast hurts the success rate but preserves overall availability. Tie it to error budgets in interviews.

## How FDEs use it

1. Timeout + circuit breaking on by default for every outbound dependency.
2. Rate-limit half-open probes.

## Related notes in this knowledge base

- Same track: [03 — retries with exponential backoff and jitter](./03-retry-exponential-backoff-and-jitter.md), [16 — degradation and vendor failover](./16-degradation-and-vendor-failover.md), [20 — SLO, SLI and error budgets](./20-slo-sli-and-error-budgets.md)

## References and sources

- The ideas behind Netflix Hystrix / resilience4j
- Backpressure concepts from Reactive Streams

## Common misconceptions

The most common confusions in the field around "circuit breaking and backpressure":

1. **Mistaking demo stability for production stability**: a single successful path is not the same as being on-call-able, rollback-able, and auditable.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on before go-live.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clear owner**: nobody looks at the metrics, nobody closes out incidents.

## Runbook summary

When putting "circuit breaking and backpressure" into production, the suggested minimal runbook entries:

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

When the topic is "circuit breaking and backpressure", I would first sketch the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns credit for operability, not for being merely demonstrable.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error-budget and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Supplemental self-check 1: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 2: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 3: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 4: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 5: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 6: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 7: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 8: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 9: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 10: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 11: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 12: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 13: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 14: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?

- Supplemental self-check 15: are the assumptions behind "circuit breaking and backpressure" still supported by this week's incidents / near misses?
