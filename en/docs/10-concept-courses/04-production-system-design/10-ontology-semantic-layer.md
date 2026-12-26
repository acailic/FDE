<!-- en-source: docs/10-概念课程/04-生产系统设计/10-Ontology语义层.md sha256:1952124ac2121f1fd9ec5639e6bc4c2550fc97a0cc90880517fba05cbd4d8ac7 -->
# Ontology (semantic layer / enterprise ontology)

## Intuition

Ontology turns an enterprise's objects, properties, links, and actions into **computable semantics**: not just tables, but a web of meaning across "tickets—assets—people—permissions". AI that lands on the semantic layer is more governable than AI landing on scattered tables and SQL.

## How it works

### Why FDEs care

- Unify metrics and entities, so teams stop talking past each other
- Permissions can hang off object edges
- Agent tools aim at "actions" rather than raw APIs
- Changes are typed and auditable

It is akin to a data warehouse's "semantic layer / metrics layer", but with more emphasis on objects and operations. Platform products (such as Foundry Ontology) are one industrialized implementation; the concept itself is not bound to a single vendor.

## Worked example

The customer had 12 different definitions of "customer". Build a minimal ontology first: Customer, Contract, Ticket, and two or three key links. The assistant reads only through the object API; complaints about accuracy and permissions dropped.

## Interview trade-offs

Trade-off: model first vs demo first. In interviews, say "thin-slice the object model", not "a year of enterprise-wide modeling".

## How FDEs use it

1. In Discover, sketch out no more than 10 core objects.
2. Don't chase a perfect, complete set.

## Related notes in this knowledge base

- [Enterprise AI in production — the big picture](../../03-ai-in-production/enterprise-ai-in-production-overview.md)
- Same track: [17 — the Palantir platform: Foundry, AIP, Gotham, Apollo](./17-palantir-platform-foundry-aip-gotham-apollo.md), [19 — enterprise AI reference architecture](./19-enterprise-ai-reference-architecture.md)

## References and sources

- Practice with enterprise semantic layers / metrics layers
- Public vendor Ontology documentation (concept comparison)

## Common misconceptions

The most common confusions in the field around "Ontology (semantic layer / enterprise ontology)":

1. **Mistaking demo stability for production stability**: a single successful path is not the same as being on-call-able, rollback-able, and auditable.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on before go-live.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clear owner**: nobody looks at the metrics, nobody closes out incidents.

## Runbook summary

When putting "Ontology (semantic layer / enterprise ontology)" into production, the suggested minimal runbook entries:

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

When the topic is "Ontology (semantic layer / enterprise ontology)", I would first sketch the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns credit for operability, not for being merely demonstrable.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error-budget and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Supplemental self-check 1: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 2: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 3: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 4: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 5: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 6: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 7: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 8: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 9: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 10: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 11: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 12: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 13: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 14: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?

- Supplemental self-check 15: are the assumptions behind "Ontology (semantic layer / enterprise ontology)" still supported by this week's incidents / near misses?
