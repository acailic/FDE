<!-- en-source: docs/10-概念课程/04-生产系统设计/20-SLO-SLI与错误预算.md sha256:52edadbf595e4fa753a857ad4702c409b8bc920f71ead58d57d8c24b4c3ee7d9 -->
# SLO / SLI and error budgets

## Intuition

**SLI** is the metric; **SLO** is the target; the **error budget** is the allowance of imperfection. Budget exhausted → stop releases / add stability; budget healthy → you can take risks and iterate. Turn reliability into a negotiable product.

## Explanation

### AI example

| SLI | Example SLO |
|-----|--------|
| Availability | 99.9% successful responses |
| Latency | P95 < 3s |
| Quality proxy | Escalation rate < 5% |
| Faithfulness sampling | Weekly sampled pass rate |

Quality SLIs are hard; use a proxy combined with offline regression. An error budget meeting is more useful than finger-pointing.

## Worked example

The latency budget burned out within one week: freeze big prompt changes, scale out and cut back output first. Resume experiments once the budget recovers.

## Interview trade-offs

Avoid an SLO that cannot be measured. Trade-off: a stricter SLO = higher cost.

## How FDEs use this

1. Sign 1–3 SLOs together with the customer.
2. Write the budget policy into the release rules.

## Related notes in this knowledge base

- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- Same track: [06 AI system observability](./06-ai-system-observability.md), [07 Latency optimization](./07-latency-optimization.md), [01 From POC to production](./01-from-poc-to-production.md)

## References and sources

- Google SRE Book: SLO/Error Budgets
- Reliability discussions applied to ML/LLMs

## Common misconceptions

The most common confusions around "SLO / SLI and error budgets" in the field:

1. **Mistaking demo stability for production stability**: one successful path does not mean you can keep it staffed on call, roll it back, and audit it.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Security controls deferred**: permissions, residency, secrets and networking are not stickers to slap on before go-live.
4. **Cost and quality split into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clearly named owner**: nobody looks at the metrics, nobody closes the incidents.

## Runbook summary

When implementing "SLO / SLI and error budgets", the recommended minimal Runbook entries:

| Item | Content |
|----|------|
| Trigger condition | When to activate/alert/degrade |
| First action | What to do in the first 5 minutes |
| Evidence | Which dashboards and traces to look at |
| Rollback | Down to the version/flag/route |
| Communication | Customer-side notification template |
| Review | Write up the root cause and gating gaps within 24h |

## Anti-patterns

- Opening the POC straight to everyone with no gate.
- Retries with no jitter and no limit, creating a retry storm.
- Rate-limiting only others while your own batch jobs overwhelm the dependencies.
- Observability limited to a log file, with no trace correlation.
- An SLO written as "as fast and as accurate as possible", which cannot be computed.

## One-week implementation cadence (example)

| Day | Action |
|----|------|
| D1 | Draw the request path and dependencies; mark the blast radius |
| D2 | Set SLI/cost/security baselines and alerts |
| D3 | Implement minimal hardening (one set from timeout/retry/idempotency/rate limiting) |
| D4 | Shadow or canary validation |
| D5 | Write the Runbook and the customer communication material |

## The 60-second interview version

Asked about "SLO / SLI and error budgets", I first sketch the request path and blast radius, then discuss the controls and observable evidence, and close with rollback and unit economics. An FDE's points come from operability, not from demoing alone.

## Quick-reference checklist

- Are success and failure measurable and alertable?
- Is there a clear policy for timeouts, retries, idempotency and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error budgets and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and escalation path named?

- Additional self-check 1: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 2: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 3: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 4: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 5: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 6: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 7: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 8: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 9: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 10: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 11: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 12: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 13: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 14: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?

- Additional self-check 15: Are the assumptions behind "SLO / SLI and error budgets" still supported by this week's incidents/near misses?
