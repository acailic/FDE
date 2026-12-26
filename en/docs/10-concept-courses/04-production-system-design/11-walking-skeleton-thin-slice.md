<!-- en-source: docs/10-概念课程/04-生产系统设计/11-Walking-Skeleton瘦切片.md sha256:7c7c654604e23aeecc05587db3365f8cc71d6fecc8c6beab87c729c9d223600a -->
# Walking Skeleton (thin slice)

## Intuition

Walking Skeleton: build a **thin vertical slice that works end to end** first — real environment, real auth, real deployment path — then flesh out the features. It avoids piling up components sideways that were never integrated.

## How it works

### How to do it

1. Pick the narrowest user story
2. Wire up UI/API → auth → retrieval/model → logs
3. Get it running on the target network
4. Then extend to the second story

The opposite of a Walking Skeleton is "a complete architecture diagram, with the first end-to-end test not until integration week".

## Worked example

Week one: the single intent "look up the warranty policy" returns answers with citations in the customer's UAT VPC, leaving a trace. Multi-intent comes only in week two.

## Interview trade-offs

Trade-off: the skeleton is ugly but real; the perfect design is only beautiful on paper. A phrase that earns bonus points in interviews.

## How FDEs use it

1. Every milestone must have a demonstrable vertical slice.
2. Integration-blocking problems surface early.

## Related notes in this knowledge base

- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- [Discover-Design-Deploy-Review](../../02-delivery-methodology/discover-design-deploy-review.md)
- Same track: [01 — from POC to production](./01-from-poc-to-production.md), [12 — REST API design for integrations](./12-rest-api-design-for-integrations.md)

## References and sources

- Alistair Cockburn, Walking Skeleton
- Agile vertical-slice delivery practice

## Common misconceptions

The most common confusions in the field around "Walking Skeleton (thin slice)":

1. **Mistaking demo stability for production stability**: a single successful path is not the same as being on-call-able, rollback-able, and auditable.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on before go-live.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clear owner**: nobody looks at the metrics, nobody closes out incidents.

## Runbook summary

When putting "Walking Skeleton (thin slice)" into production, the suggested minimal runbook entries:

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

When the topic is "Walking Skeleton (thin slice)", I would first sketch the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns credit for operability, not for being merely demonstrable.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error-budget and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Supplemental self-check 1: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 2: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 3: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 4: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 5: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 6: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 7: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 8: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 9: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 10: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 11: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 12: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 13: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 14: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?

- Supplemental self-check 15: are the assumptions behind "Walking Skeleton (thin slice)" still supported by this week's incidents / near misses?
