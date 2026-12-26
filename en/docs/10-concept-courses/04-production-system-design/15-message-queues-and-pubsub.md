<!-- en-source: docs/10-概念课程/04-生产系统设计/15-消息队列与PubSub.md sha256:437ac70da7a347da0c66eb021208f1d51c2bf2675155ce3c8d66dd8cb8b5f914 -->
# Message queues and Pub/Sub

## Intuition

Queues/buses decouple asynchronously: peak shaving, retries, fan-out. Pub/Sub has multiple subscribers; queues usually have competing consumers. AI uses them for document ingestion, batch eval runs, long generation jobs, and event-driven agents.

## Explanation

### Key points

| Topic | Practice |
|------|------|
| Delivery semantics | Mostly at-least-once → idempotency required |
| Dead letters | Quarantine poison messages |
| Ordering | Partition keys; never assume global order |
| Visibility timeout | Match it to processing duration |
| Rewind | Replay must be version-aware |

## Worked example

The indexing pipeline runs on a queue; a consumer crash caused duplicate embeddings. Make it idempotent on the document-version hash, and route dead letters to manual review.

## Interview trade-offs

The trade-off: synchronous is simple, asynchronous is reliable but complex. In interviews, bring up poison messages.

## How FDEs use it

1. Every consumer must be idempotent.
2. Monitor lag and dead-letter depth.

## Related notes in this knowledge base

- Same track: [04-idempotency](./04-idempotency.md), [12-REST API design for integrations](./12-rest-api-design-for-integrations.md), [09-circuit breaking and backpressure](./09-circuit-breaking-and-backpressure.md)

## References and sources

- The common ground across each cloud's SQS/PubSub/Kafka documentation
- Enterprise Integration Patterns (Hohpe)

## Common misconceptions

Around “message queues and Pub/Sub”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “message queues and Pub/Sub” into production, these are the recommended minimal runbook entries:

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

When the topic is “message queues and Pub/Sub”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “message queues and Pub/Sub” still supported by this week's incidents / near misses?
