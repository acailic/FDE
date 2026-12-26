<!-- en-source: docs/10-概念课程/04-生产系统设计/01-从POC到生产.md sha256:c3455225b6fa0350e24c27d81a693f207501f57351b3e7ff5aa39e5f793ce72f -->
# From POC to production

## Intuition

A POC proves "possible"; a pilot proves "there is business value"; production proves "it can be operated". The death path is expanding scope without end after a demo succeeds, with no gates and no owner.

## Explanation

### The three stages

| Stage | Purpose | What success looks like |
|------|------|----------|
| PoC | Technical path | Runs end to end under constraints |
| Pilot | Business viability | Metrics improve versus baseline and it can be operated |
| Production | Sustainable | Can be handed off, rolled back, scaled/replicated |

Example gates: a safe path, a minimal eval, scope in writing, a cost model, a runbook, monitoring.

Anti-patterns: using a live demo for executives in place of acceptance; a "big switchover" with no rollback.

## Worked example

Week 2 PoC: 50 questions answerable on redacted data. Gate not passed: missing permission model. In week 4 we add an ABAC sketch and 80 golden examples and enter a two-week pilot. Pilot adoption +12%, but no audit logs → no full rollout; close the observability gap first.

## Interview trade-offs

Interviews emphasize exit criteria and "what not to do". Trade-off: slow is fast — rework from skipped gates costs more.

## How FDEs use it

1. Write the stair-step plan into the SOW.
2. Check off against the gates every week.
3. Cross-check with the delivery doc of the same name; this note leans conceptual — it is the talking track.

## Links in this knowledge base

- [POC to production](../../02-delivery-methodology/poc-to-production.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [Discover-Design-Deploy-Review](../../02-delivery-methodology/discover-design-deploy-review.md)
- Same track: [11-Walking-Skeleton thin slice](./11-walking-skeleton-thin-slice.md), [20-SLO-SLI and error budgets](./20-slo-sli-and-error-budgets.md)

## References and sources

- Classic delivery-stage models and this knowledge base's hands-on notes
- SRE and progressive-release thinking from the product world

## Common points of confusion

Around "from POC to production", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "from POC to production" into practice, the recommended minimal runbook entries:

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

Asked about "from POC to production", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 13: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?

- Extra self-check 14: Are the assumptions about "from POC to production" still supported by this week's incidents/near misses?
