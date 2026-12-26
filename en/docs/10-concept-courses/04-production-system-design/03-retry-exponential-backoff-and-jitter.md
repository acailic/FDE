<!-- en-source: docs/10-概念课程/04-生产系统设计/03-重试指数退避与抖动.md sha256:298147524f51f94f6b689e74bea776c5c952c14d22795d8e611eb185a2ff7807 -->
# Retries, exponential backoff, and jitter

## Intuition

Network and rate-limit failures are often transient. **Retries** raise the odds of success; unbounded retries amplify an incident into an avalanche. **Exponential backoff** lengthens the intervals; **jitter** breaks up lockstep retries.

## Explanation

### Rules

- Only retry automatically requests that are idempotent or safe to read
- Set a maximum attempt count and an overall deadline
- For 429/503, respect Retry-After
- Most 4xx business errors are not retried
- Full jitter: `sleep = random(0, base * 2^attempt)`

LLM calls: distinguish timeouts (the answer may already have been generated) from clear failures; pair them with idempotency keys.

## Worked example

A batch of 2k requests hit 429s; retrying in lockstep → the 429s kept coming. It recovered after switching to sharding + full-jitter backoff + a client-side token bucket.

## Interview trade-offs

In an interview you should be able to sketch "synchronous retries vs a queue smoothing the peaks". Trade-off: success rate vs tail latency.

## How FDEs use it

1. A unified retry middleware in the SDK.
2. Show the retry rate on the dashboard; alert when it spikes.
3. Review it together with idempotency and rate limiting.

## Links in this knowledge base

- Same track: [04-Idempotency](./04-idempotency.md), [05-Rate limiting](./05-rate-limiting.md), [09-Circuit breaking and backpressure](./09-circuit-breaking-and-backpressure.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## References and sources

- AWS Architecture Blog: exponential backoff and jitter
- How individual APIs handle rate-limit error codes

## Common points of confusion

Around "retries, exponential backoff, and jitter", the confusions most often seen in the field:

1. **Mistaking demo stability for production stability**: a one-time successful path is not the same as something you can keep on call, roll back, and audit.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, keys, and networking are not stickers you paste on right before launch.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics cannot be sustained.
5. **No clear owner**: nobody watches the metrics, nobody closes out incidents.

## Runbook summary

When putting "retries, exponential backoff, and jitter" into practice, the recommended minimal runbook entries:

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

Asked about "retries, exponential backoff, and jitter", I first draw the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns points for operability, not for a demo that can only be performed once.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and provider failover defined?
- Are the deployment model and data residency written down clearly?
- Are there an error budget and release freeze rules?
- Can you locate which hop broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Extra self-check 1: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 2: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 3: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 4: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 5: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 6: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 7: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 8: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 9: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 10: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 11: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 12: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 13: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 14: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?

- Extra self-check 15: Are the assumptions about "retries, exponential backoff, and jitter" still supported by this week's incidents/near misses?
