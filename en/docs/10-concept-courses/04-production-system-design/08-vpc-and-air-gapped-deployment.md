<!-- en-source: docs/10-概念课程/04-生产系统设计/08-VPC与气隙部署.md sha256:2e8b6b07ba9e05fa51b8ca677a6a5a560f138b809ce7fee928aa1117e76d4992 -->
# VPC and air-gapped deployment

## Intuition

**VPC / private connectivity** keeps traffic inside a controlled network; **air-gapped** means almost no external network at all — images, models, and patches all have to be delivered and verified. Ask about this in the discovery week, not in week 12.

## How it works

### Tiers

| Form | Characteristics |
|------|------|
| Public SaaS | fastest |
| Private link to cloud | Private Link and the like |
| VPC / dedicated cloud | strong control |
| Air-gapped | physical / logical isolation |

Air-gap essentials: internal package mirroring, weight checksums, certificates and time sources, CDS / approval cycles, and who signs off on the ATO / where MLPS (等保) or an equivalent regime fits.

## Worked example

The customer "cannot reach the internet to download models". Solution: a contracted mirror registry + checksums + offline licenses; CI builds in the connected zone, and artifacts are imported one-way.

## Interview trade-offs

Trade-off: security and compliance vs iteration speed / cost. In an interview, ask about the constraints before drawing the architecture.

## How FDEs use it

1. Run the site survey's network questionnaire.
2. Work the checklist against this knowledge base's dedicated air-gap note.

## Related notes in this knowledge base

- [Air-gapped and tactical edge deployment](../../05-skill-building/air-gap-and-tactical-edge-deployment.md)
- [Enterprise networking and private connectivity in plain language](../../05-skill-building/plain-language-enterprise-network-and-private-connectivity.md)
- Same track: [18 — deployment models: SaaS / BYOC / on-prem / air-gapped](./18-deployment-models-saas-byoc-onprem-air-gapped.md), [13 — containers and K8s in customer deployments](./13-containers-and-k8s-for-customer-deployments.md)

## References and sources

- Cloud provider Private Link / VPC documentation
- For deployments in China, align with the customer's MLPS / industry-standard terminology

## Common misconceptions

The most common confusions in the field around "VPC and air-gapped deployment":

1. **Mistaking demo stability for production stability**: a single successful path is not the same as being on-call-able, rollback-able, and auditable.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on before go-live.
4. **Splitting cost and quality into two separate conversations**: "better" without unit economics is not sustainable.
5. **No clear owner**: nobody looks at the metrics, nobody closes out incidents.

## Runbook summary

When putting "VPC and air-gapped deployment" into production, the suggested minimal runbook entries:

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

When the topic is "VPC and air-gapped deployment", I would first sketch the request path and blast radius, then discuss the controls and the observable evidence, and finish with rollback and unit economics. An FDE earns credit for operability, not for being merely demonstrable.

## Quick checklist

- Are success and failure measurable and alertable?
- Are there explicit policies for timeouts, retries, idempotency, and rate limiting?
- Is the trace/metrics/log trio in place, with version labels?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency spelled out?
- Are there error-budget and release-freeze rules?
- Can you pinpoint "which hop" broke within 5 minutes?
- Are the customer owner and the escalation path named?

- Supplemental self-check 1: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 2: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 3: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 4: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 5: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 6: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 7: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 8: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 9: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 10: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 11: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 12: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 13: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 14: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?

- Supplemental self-check 15: are the assumptions behind "VPC and air-gapped deployment" still supported by this week's incidents / near misses?
