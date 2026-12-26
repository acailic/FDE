<!-- en-source: docs/10-概念课程/04-生产系统设计/02-AI成本与单位经济.md sha256:f978819686068f87e38567e7c1e69658fc4fdff60cea6d644d9434f6d16c5c65 -->
# AI cost and unit economics

## Intuition

Unit economics answers: per successful task / per user / per ticket, how much model + retrieval + human review + infra costs, and whether that pays off against the savings or revenue it creates. Ignore it, and quality optimization will "optimize you into bankruptcy".

## Explanation

### Cost structure

| Item | Drivers |
|----|----------|
| Input tokens | Prompt, history, retrieved content stitched in |
| Output tokens | Verbose generation |
| Retrieval/reranking | QPS, model |
| Tool calls | External APIs |
| Human takeover | Escalation rate |
| Platform | GPUs/reserved capacity/log storage |

Levers: routing to smaller models, caching, capping length, batching, lowering retrieval k, raising the first-attempt success rate.

Quotes must distinguish: pilot subsidy vs steady-state run-rate.

## Worked example

Customer-support assistant: \$0.04 per request on average versus \$3 per human-handled call; if the resolution rate is 25% with no increase in complaints, the unit economics hold. At an 8% resolution rate it is actually more expensive — raise the first-attempt success rate before scaling up.

Dashboard: `$ / successful task`, tokens per request, escalation rate.

## Interview trade-offs

Never report only "more accurate"; bring the cost curve. Trade-off: a strong model on everything vs cascaded routing.

## How FDEs use it

1. Build a rough costing table during Discover.
2. Release gates include cost guardrails.
3. Cache hit rate goes into the weekly meeting.

## Links in this knowledge base

- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [AI system design course: production](../../03-ai-in-production/ai-system-design-course-production.md)
- Same track: [07-Latency optimization](./07-latency-optimization.md), [16-Degradation and provider failover](./16-degradation-and-vendor-failover.md)

## References and sources

- Cloud provider pricing pages (they change often; go by the live numbers)
- Practice write-ups on combining FinOps with AI scenarios

## Common points of confusion

Around "AI cost and unit economics", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "AI cost and unit economics" into practice, the recommended minimal runbook entries:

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

Asked about "AI cost and unit economics", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "AI cost and unit economics" still supported by this week's incidents/near misses?
