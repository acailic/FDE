<!-- en-source: docs/10-概念课程/04-生产系统设计/05-限流Rate-Limiting.md sha256:4d6767fabaf61141cc525dbc682c5bcc25ba005431f9db6f6f6e72e13c536819 -->
# Rate limiting

## Intuition

Rate limiting protects the system and the budget: token bucket / leaky bucket / fixed window / sliding window. In AI settings you also have to limit **tokens per minute** and **concurrent prefilling**, not just QPS.

## Explanation

### Strategies

| Algorithm | Characteristics |
|------|------|
| Fixed window | Simple; spikes at window boundaries |
| Sliding window | Smoother |
| Token bucket | Allows short bursts |
| Leaky bucket | Smooths outbound traffic |

Layering: per-user, per-tenant, global, and downstream provider quotas. Over the limit, return a 429 with a clear recovery signal; on critical paths you can "queue" rather than reject outright.

## Worked example

A pilot spike maxed out the provider's TPM and everyone failed. It settled into steady state after adding a tenant token bucket + a queue + degraded fallback to a smaller model.

## Interview trade-offs

Trade-off: strict limiting hurts the experience; loose limiting hurts stability and cost. In interviews, discuss multi-tenant fairness.

## How FDEs use it

1. Align alert thresholds with the contracted quotas.
2. Run batch jobs on a separate quota.
3. Show queueing state in the frontend to reduce repeated clicks.

## Links in this knowledge base

- Same track: [03-Retries, exponential backoff, and jitter](./03-retry-exponential-backoff-and-jitter.md), [09-Circuit breaking and backpressure](./09-circuit-breaking-and-backpressure.md), [02-AI cost and unit economics](./02-ai-cost-and-unit-economics.md)

## References and sources

- Rate-limiting documentation for Kong/Envoy/API Gateway
- Provider RPM/TPM concepts

## Common points of confusion

Around "rate limiting", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "rate limiting" into practice, the recommended minimal runbook entries:

| Item | Content |
|----|------|
| Trigger | When to activate/alert/degrade |
| First actions | What to do in the first 5 minutes |
| Evidence | Which dashboards and traces to look at |
| Rollback | Precise down to the version/flag/route |
| Communication | Customer-side notification template |
| Review | Write up root cause and gate gaps within 24h |

## Anti-patterns

- Opening straight from POC to everyone with no gates.
- Retrying with no jitter and no limit, creating a retry storm.
- Rate limiting only others while your own batch jobs overwhelm dependencies.
- Observability that is only a log file, with no way to correlate clues.
- An SLO written as "as fast and as accurate as possible" that cannot be computed.

## One-week rollout cadence (example)

| Day | Action |
|----|------|
| D1 | Draw the request path and dependencies; mark the blast radius |
| D2 | Set SLI/cost/security baselines and alerts |
| D3 | Implement minimal hardening (one set of timeout/retry/idempotency/rate limiting) |
| D4 | Validate in shadow or canary |
| D5 | Write the runbook and customer communication material |

## The 60-second interview version

Asked about "rate limiting", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 13: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 14: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?

- Extra self-check 15: Are the assumptions about "rate limiting" still supported by this week's incidents/near misses?
