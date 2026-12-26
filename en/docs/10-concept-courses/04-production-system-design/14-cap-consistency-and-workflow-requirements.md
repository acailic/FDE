<!-- en-source: docs/10-概念课程/04-生产系统设计/14-一致性CAP与工作流需求.md sha256:7fa7500621dc5c93472f1bd44f1ec6c8b1e9bb61e7efc9c4bc1d37da53af79e5 -->
# Consistency, CAP, and workflow requirements

## Intuition

Distributed systems bring **CAP**: during failures you trade consistency against availability (for as long as a partition exists). Business workflows often need things to “look right” — inventory, approval states, tool side effects — which calls for explicit consistency levels and compensation.

## Explanation

### Mapping

| Requirement | Strategy |
|------|------|
| Strongly consistent bookkeeping | Single leader / transactions / serialization |
| Reads that can tolerate delay | Eventual consistency + versions |
| Long transactions | Saga / outbox / compensation |
| Multi-step agents | State machine + idempotency |

Do not let an LLM “improvise” cross-system writes with no compensation left behind.

## Worked example

Two steps — “lock the asset → write the maintenance ticket” — and the second one fails. Use an orchestration state machine to compensate by unlocking; the user sees a clear intermediate state.

## Interview trade-offs

In interviews: explaining CAP intuition is good; landing it on workflow compensation is better.

## How FDEs use it

1. List every side-effecting step and its compensation.
2. Read models can be cached; be careful with write models.

## Related notes in this knowledge base

- Same track: [04-idempotency](./04-idempotency.md), [15-message queues and Pub/Sub](./15-message-queues-and-pubsub.md), [19-enterprise AI reference architecture](./19-enterprise-ai-reference-architecture.md)

## References and sources

- Brewer's CAP; PACELC for extra intuition
- Saga pattern literature

## Common misconceptions

Around “consistency, CAP, and workflow requirements”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “consistency, CAP, and workflow requirements” into production, these are the recommended minimal runbook entries:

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

When the topic is “consistency, CAP, and workflow requirements”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “consistency, CAP, and workflow requirements” still supported by this week's incidents / near misses?
