<!-- en-source: docs/10-概念课程/04-生产系统设计/06-AI系统可观测性.md sha256:52ea30675af4b44705a0ee026b1a3c6c749aa8b642f1ddf84d812c85739dc35c -->
# AI system observability

## Intuition

Without traces, a probabilistic system cannot debug yesterday's errors. The three pillars of observability: **logs, metrics, traces**; AI adds: prompt/model/retrieval versions, tool trajectories, tokens, judge scores, user feedback.

## Explanation

### The minimal set

| Signal | Purpose |
|------|------|
| trace_id | Ties retrieval → model → tools together |
| Version labels | Attribution |
| Latency percentiles | TTFT/total time |
| Cost | token/$ |
| Quality proxies | Feedback/escalations/judge sampling |
| Safety | Refusals, PII red-line hits |

Privacy: sanitize logs, store by residency, set retention periods. Debug "the instance that was recorded"; do not fantasize about reproducing failures at will.

## Worked example

Complaint: "it answered wrong yesterday". Using the request_id we pull back the retrieved chunks and the prompt version, and find the index was half-updated. Fix the release order and add the index version to span attributes.

## Interview trade-offs

In interviews: make the point that OpenTelemetry alone is not enough — you also need eval sampling and prompt versions.

## How FDEs use it

1. Land the production checklist on a concrete backend.
2. The weekly error log comes from traces.
3. Co-create with the customer "what can and cannot be looked at".

## Links in this knowledge base

- [AI system design course: production](../../03-ai-in-production/ai-system-design-course-production.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- Same track: [07-Latency optimization](./07-latency-optimization.md), [20-SLO-SLI and error budgets](./20-slo-sli-and-error-budgets.md)

## References and sources

- OpenTelemetry semantic conventions
- Capabilities common to LLM observability products (building your own also works)

## Common points of confusion

Around "AI system observability", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "AI system observability" into practice, the recommended minimal runbook entries:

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

Asked about "AI system observability", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 13: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?

- Extra self-check 14: Are the assumptions about "AI system observability" still supported by this week's incidents/near misses?
