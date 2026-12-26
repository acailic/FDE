<!-- en-source: docs/10-概念课程/04-生产系统设计/18-部署模型SaaS-BYOC-OnPrem-气隙.md sha256:6c5179ace3b4949019c67ac7fb33512f0e696f876f52ba64683c46c4e0560383 -->
# Deployment models: SaaS / BYOC / On-Prem / air-gapped

## Intuition

The deployment model determines data residency, responsibility boundaries, iteration speed, and cost. **SaaS** is the fastest; **BYOC** runs the compute in the customer's cloud account; **On-Prem** sits in the customer's data center; **air-gapped** is the strongest isolation and the heaviest.

## Explanation

### Comparison

| Model | Speed | Control | Typical price |
|------|------|------|----------|
| SaaS | High | Low | Compliance negotiations |
| BYOC | Medium | Medium-high | Joint operations |
| On-Prem | Low | High | Hardware and patching |
| Air-gapped | Very low | Very high | Delivery and accreditation |

One product can ship in several models; the contract must state responsibilities and the upgrade path explicitly.

## Worked example

The customer refuses the public internet: start with BYOC over private connectivity; if even the data plane may not leave the domain, evaluate On-Prem next; for disconnected network segments, go air-gapped. Sell the staircase in stages rather than jumping to the extreme in one step.

## Interview trade-offs

In interviews, ask about the constraints before choosing a model. A trade-off table beats the slogan “we support everything”.

## How FDEs use it

1. Fill in the deployment questionnaire during discovery.
2. The cost model changes with the deployment model.

## Related notes in this knowledge base

- [Air-gapped and tactical edge deployment](../../05-skill-building/air-gap-and-tactical-edge-deployment.md)
- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- Same track: [08-VPC and air-gapped deployments](./08-vpc-and-air-gapped-deployment.md), [13-containers and Kubernetes for customer deployments](./13-containers-and-k8s-for-customer-deployments.md)

## References and sources

- The industry's common BYOC whitepaper concepts
- The cloud shared-responsibility model

## Common misconceptions

Around “deployment models: SaaS / BYOC / On-Prem / air-gapped”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “deployment models: SaaS / BYOC / On-Prem / air-gapped” into production, these are the recommended minimal runbook entries:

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

When the topic is “deployment models: SaaS / BYOC / On-Prem / air-gapped”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “deployment models: SaaS / BYOC / On-Prem / air-gapped” still supported by this week's incidents / near misses?
