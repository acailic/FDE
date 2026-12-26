<!-- en-source: docs/10-概念课程/04-生产系统设计/16-降级与供应商故障转移.md sha256:1713d37c8da2a354e64b5c97bde00b1fb8e1ac30732f6d5209bd06de16061e22 -->
# Degradation and vendor failover

## Intuition

Vendors will wobble. Degradation means “less capability but still usable”; failover means “take another route”. Define the degradation the business can accept first, then wire it up.

## Explanation

### Strategy tree

1. Cache / last known good answer
2. Smaller model / rules
3. Retrieval only, no generation
4. Queuing and expectation management
5. Multi-vendor failover (when data residency allows)
6. Human takeover

Failover caveats: prompts that are not compatible, differing output schemas, cost and compliance. Drill it regularly.

## Worked example

The primary model has a regional outage: switch to the backup automatically; if schema validation fails, fall back to rule-based templates; mark “degraded mode” on the dashboard.

## Interview trade-offs

The trade-off: multi-vendor cost and complexity vs single-vendor risk. An air-gapped deployment may have no failover at all, only local degradation.

## How FDEs use it

1. Write it into incident drills.
2. Pre-stage the customer communication template.

## Related notes in this knowledge base

- Same track: [09-circuit breaking and backpressure](./09-circuit-breaking-and-backpressure.md), [02-AI cost and unit economics](./02-ai-cost-and-unit-economics.md), [18-deployment models SaaS / BYOC / On-Prem / air-gapped](./18-deployment-models-saas-byoc-onprem-air-gapped.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## References and sources

- Multi-region / multi-vendor engineering practice
- Chaos engineering thinking (small-step drills)

## Common misconceptions

Around “degradation and vendor failover”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “degradation and vendor failover” into production, these are the recommended minimal runbook entries:

| Item | Content |
|----|------|
| Trigger condition | When to activate / alert / degrade |
| First action | What to do in the first 5 minutes |
| Evidence | Which dashboards and traces to look at |
| Rollback | Down to the exact version / flag / route |
| Communication | Customer-side notification template |
| Review | Within 24h, write up the root cause and the quality-gate gaps |

## Anti-patterns

- Opening the POC to everyone with no gate in between.
- Retries without jitter and without limits, manufacturing a retry storm.
- Rate-limiting only others while your own batch jobs pound the dependencies.
- Observability that is only a log file, with no way to correlate clues.
- SLOs written as “as fast and as accurate as possible” — not computable.

## One-week rollout rhythm (example)

| Day | Action |
|----|------|
| D1 | Draw the request path and dependencies; mark the blast radius |
| D2 | Set SLI / cost / security baselines and alerts |
| D3 | Implement minimal hardening (one set of timeout / retry / idempotency / rate limiting) |
| D4 | Validate with shadow or canary |
| D5 | Write the runbook and customer communication material |

## The 60-second interview version

When the topic is “degradation and vendor failover”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “degradation and vendor failover” still supported by this week's incidents / near misses?
