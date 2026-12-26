<!-- en-source: docs/10-概念课程/04-生产系统设计/04-幂等Idempotency.md sha256:be32d32130b8a0f498ff6ac03461555d28004f2d2d54a0252dc1059ed2df411e -->
# Idempotency

## Intuition

Idempotency: running the same request once or several times has the same effect. Payments, ticket creation, a "send email" tool — without idempotency, retries create duplicate mishaps.

## Explanation

### How to do it

| Layer | Means |
|------|------|
| API | Idempotency-Key + a server-side dedup table |
| Messages | Dedup keys / effectively-once processing |
| DB | upsert, unique constraints |
| Agent tools | Business keys to block duplicates |

At minimum keep: the key, the request hash, the response, the expiry.

Note: HTTP GET should be safe; POST is not idempotent by default and needs explicit design.

## Worked example

An agent may retry "create change ticket". The tool side enforces a unique constraint on `client_request_id`; a duplicate call returns the same ticket_id.

## Interview trade-offs

Trade-off: dedup storage and complexity vs business losses from duplicates. In interviews, use the payment/ticket example.

## How FDEs use it

1. Inventory every "tool with side effects" and mark whether it is idempotent.
2. The retry middleware requires callers to pass a key.

## Links in this knowledge base

- Same track: [03-Retries, exponential backoff, and jitter](./03-retry-exponential-backoff-and-jitter.md), [15-Message queues and PubSub](./15-message-queues-and-pubsub.md), [12-REST API design for integrations](./12-rest-api-design-for-integrations.md)

## References and sources

- Stripe's idempotency practice (a common industry reference)
- The reality of exactly-once in enterprise integration: mostly at-least-once + idempotency

## Common points of confusion

Around "idempotency", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "idempotency" into practice, the recommended minimal runbook entries:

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

Asked about "idempotency", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 13: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 14: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?

- Extra self-check 15: Are the assumptions about "idempotency" still supported by this week's incidents/near misses?
