<!-- en-source: docs/10-概念课程/04-生产系统设计/19-企业AI参考架构.md sha256:537e058a07251bebfdbc4cda0e14ccacb855dec3be5b41ac9f24d89117dc9187 -->
# Enterprise AI reference architecture

## Intuition

A reference architecture is a layered map: experience layer, orchestration/agents, model gateway, retrieval and data, semantics/permissions, observability and evaluation, platform and security. Use it to align the discussion, not as a mandate to rebuild everything.

## Explanation

### Layers

1. Channels and experience
2. Orchestration and tools
3. Model routing/gateway
4. RAG/features/feature store
5. Semantics and permissions
6. Data platform
7. Observability, evaluation, human review
8. Deployment and secrets

Cross-cutting: identity, audit, cost, SLA.

## Worked example

Workshop whiteboard: draw the existing IdP and data residency first, then place the gateway and retrieval, and only then talk about model brands. Never start the architecture from a model name.

## Interview trade-offs

Trade-off: platform reuse vs. project-specific builds. In an interview, be able to sketch the board and point out the risk spots.

## How FDEs use this

1. Tailor the reference diagram to every project.
2. Cross-check it against the productionization checklist.

## Related notes in this knowledge base

- [The full landscape of enterprise AI in production](../../03-ai-in-production/enterprise-ai-in-production-overview.md)
- [Architecture decision tree](../../03-ai-in-production/architecture-decision-tree.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- Same track: [01 From POC to production](./01-from-poc-to-production.md), [06 AI system observability](./06-ai-system-observability.md)

## References and sources

- Cloud vendors' enterprise AI reference architecture diagrams (for comparison)
- The production chapters of the courses in this knowledge base

## Common misconceptions

The most common confusions around the "enterprise AI reference architecture" in the field:

1. **Mistaking demo stability for production stability**: one successful path does not mean you can keep it staffed on call, roll it back, and audit it.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Security controls deferred**: permissions, residency, secrets and networking are not stickers to slap on before go-live.
4. **Cost and quality split into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clearly named owner**: nobody looks at the metrics, nobody closes the incidents.

## Runbook summary

When implementing the "enterprise AI reference architecture", the recommended minimal Runbook entries:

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

Asked about the "enterprise AI reference architecture", I first sketch the request path and blast radius, then discuss the controls and observable evidence, and close with rollback and unit economics. An FDE's points come from operability, not from demoing alone.

## Quick-reference checklist

- Are success and failure measurable and alertable?
- Is there a clear policy for timeouts, retries, idempotency and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error budgets and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and escalation path named?

- Additional self-check 1: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 2: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 3: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 4: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 5: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 6: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 7: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 8: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 9: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 10: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 11: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 12: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 13: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?

- Additional self-check 14: Are the assumptions behind the "enterprise AI reference architecture" still supported by this week's incidents/near misses?
