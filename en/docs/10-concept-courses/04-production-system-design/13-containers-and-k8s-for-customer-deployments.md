<!-- en-source: docs/10-概念课程/04-生产系统设计/13-客户部署的容器与K8s.md sha256:f3ac512665cafc29b9d8cf5fbb827fcf6436a6c28454eac4968f1c895c9c99c1 -->
# Customer deployments: containers and Kubernetes

## Intuition

Deliverables are often container images + Helm/manifests + sample configuration. Kubernetes provides scheduling, rolling updates, probes, and secret mounting; the differences between customer clusters are where risk plays out.

## Explanation

### FDE concerns

| Item | Why |
|----|--------|
| Resource requests/limits | Avoid noisy neighbors |
| Probes | Readiness must not pass while a heavy model is still loading |
| Configuration and secrets | Keep them external; never bake them into the image |
| Image registry | Reachable by the customer; signing and scanning |
| Rolling updates/rollbacks | Aligned with model versions |

GPU nodes, device plugins, storage classes — always ask about them in the site survey.

## Worked example

Model loading takes 3 minutes; a readiness probe that keeps failing within seconds causes a kill loop. Switch to staged readiness after startup plus a pre-warmed pool.

## Interview trade-offs

The trade-off: Kubernetes with its heavy operations burden vs a single-machine docker compose pilot. Choose based on what the customer's platform team can handle.

## How FDEs use it

1. Provide the “minimal viable manifests”.
2. Include a resource table and upgrade steps in the documentation.

## Related notes in this knowledge base

- [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md)
- [Air-gapped and tactical edge deployment](../../05-skill-building/air-gap-and-tactical-edge-deployment.md)
- Same track: [18-deployment models SaaS / BYOC / On-Prem / air-gapped](./18-deployment-models-saas-byoc-onprem-air-gapped.md)

## References and sources

- Kubernetes official documentation: Deployments, Probes
- Image signing / SBOM trends

## Common misconceptions

Around “customer deployments: containers and Kubernetes”, the most common confusions in the field:

1. **Treating demo stability as production stability**: a single successful path does not mean it can be on-call, rolled back, and audited.
2. **Optimizing only the average**: while P50 looks great, P99 and the error budget may already be burned through.
3. **Deferring security controls**: permissions, residency, secrets, and networking are not stickers you slap on right before go-live.
4. **Splitting cost and quality into two separate conversations**: “better” without unit economics is not sustainable.
5. **No clear owner**: nobody reads the metrics, nobody closes the incidents.

## Runbook summary

When putting “customer deployments: containers and Kubernetes” into production, these are the recommended minimal runbook entries:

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

When the topic is “customer deployments: containers and Kubernetes”, I first draw the request path and the blast radius, then discuss the control measures and the observable evidence, and finish with rollback and unit economics. An FDE scores points for operability, not for demos alone.

## Quick checklist

- Are success and failure measurable and alertable?
- Is there an explicit policy for timeouts, retries, idempotency, and rate limiting?
- Are the trace/metrics/log trio and version labels in place?
- Are degradation and vendor failover defined?
- Are the deployment model and data residency written out clearly?
- Are there error-budget and release-freeze rules?
- Can you pinpoint which hop broke within 5 minutes?
- Are the customer-side owner and the escalation path named?

- Additional self-check 1: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 2: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 3: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 4: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 5: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 6: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 7: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 8: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 9: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 10: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 11: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 12: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 13: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 14: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?

- Additional self-check 15: Are the assumptions behind “customer deployments: containers and Kubernetes” still supported by this week's incidents / near misses?
