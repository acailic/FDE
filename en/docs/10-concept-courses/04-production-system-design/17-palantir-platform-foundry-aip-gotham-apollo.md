<!-- en-source: docs/10-概念课程/04-生产系统设计/17-Palantir平台Foundry-AIP-Gotham-Apollo.md sha256:a41942e869b78e31406c81276af6d8707a2edab82bbfdd3d5603863d287cb394 -->
# Palantir platform: Foundry / AIP / Gotham / Apollo

## Intuition

The platform jigsaw that keeps coming up in interviews and in the field (public-information level): **Foundry** leans toward the enterprise data operating system and Ontology; **AIP** layers AI capability on top of it; **Gotham** leans toward government/defense mission analysis; **Apollo** leans toward a continuous-delivery/MLOps-style deployment control plane. Understand where each responsibility ends; avoid stacking buzzwords.

## Explanation

### Conceptual division of labor (for teaching)

| Name | Mental handle |
|------|----------|
| Foundry | Data + semantics + application building |
| AIP | Human-machine workflows and model access |
| Gotham | Mission-oriented analysis and decision support |
| Apollo | Releases, configuration, environment promotion |

The FDE's value: threading objects, permissions, actions, and evaluations end to end under the customer's constraints, not reciting the marketing page. As for the concrete menu, the product of the day is authoritative.

## Worked example

Narrating the architecture: data lands in Foundry objects → permission boundary → the AIP assistant creates tickets only through object actions → Apollo manages configuration promotion. Emphasize the audit trail.

## Interview trade-offs

Never treat the four names as four interchangeable boxes. The trade-off: platform-native capability vs external customization.

## How FDEs use it

1. Speak in the customer's real object model.
2. For security and releases, ask Apollo/environment-policy kinds of questions.

## Related notes in this knowledge base

- [Enterprise AI in production: the big picture](../../03-ai-in-production/enterprise-ai-in-production-overview.md)
- Same track: [10-Ontology semantic layer](./10-ontology-semantic-layer.md), [19-enterprise AI reference architecture](./19-enterprise-ai-reference-architecture.md)
- [What is an FDE](../../01-understanding-the-role/what-is-fde.md)

## References and sources

- Palantir's public product pages and investor/technology blogs (for facts, official sources prevail)
- This knowledge base is only a concept map and contains no unpublished implementation details

## Common misconceptions

Around “Palantir platform: Foundry / AIP / Gotham / Apollo”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “Palantir platform: Foundry / AIP / Gotham / Apollo” into production, these are the recommended minimal runbook entries:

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

When the topic is “Palantir platform: Foundry / AIP / Gotham / Apollo”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “Palantir platform: Foundry / AIP / Gotham / Apollo” still supported by this week's incidents / near misses?
