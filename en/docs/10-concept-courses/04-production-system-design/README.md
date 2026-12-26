<!-- en-source: docs/10-概念课程/04-生产系统设计/README.md sha256:3b89da4f08e6c0d2148cb41c84be6b8bd047332906f18ccf9e8286eb99bd5180 -->
# 04 · Production system design

A productionization concept track for FDEs: turning an AI system that can be demoed into a live system that is observable, rate-limitable, degradable, auditable, and one whose unit economics work. Original Chinese content, emphasizing trade-offs and field actions; read it alongside `docs/02`, `docs/03` and `docs/05`.

## How to read this

1. Read **01 From POC to production**, **19 Enterprise AI reference architecture**, **18 Deployment models** first — to set the map.
2. Hardening techniques as one group: **03 Retries**, **04 Idempotency**, **05 Rate limiting**, **09 Circuit breaking and backpressure**, **16 Degradation and failover**.
3. Operations as one group: **06 Observability**, **07 Latency**, **02 Cost**, **20 SLO/error budgets**.
4. Integration and delivery: **11 Walking Skeleton**, **12 REST**, **13 Containers and Kubernetes**, **15 Message queues**, **14 CAP and workflows**.
5. Platform context: **08 VPC and air-gapped**, **10 Ontology**, **17 The Palantir platform**.

## Topic index

| # | File | In one line |
|---|------|--------|
| 01 | [From POC to production](./01-from-poc-to-production.md) | Staircase gates and exit criteria |
| 02 | [AI cost and unit economics](./02-ai-cost-and-unit-economics.md) | Unit cost and the gross-margin story |
| 03 | [Retries, exponential backoff and jitter](./03-retry-exponential-backoff-and-jitter.md) | Retry failures without an avalanche |
| 04 | [Idempotency](./04-idempotency.md) | Duplicate requests can be replayed safely |
| 05 | [Rate limiting](./05-rate-limiting.md) | Protect yourself and your downstream |
| 06 | [AI system observability](./06-ai-system-observability.md) | trace/metrics/log and prompt versions |
| 07 | [Latency optimization](./07-latency-optimization.md) | TTFT/decoding and perceived-latency optimization |
| 08 | [VPC and air-gapped deployment](./08-vpc-and-air-gapped-deployment.md) | Network boundaries and offline delivery |
| 09 | [Circuit breaking and backpressure](./09-circuit-breaking-and-backpressure.md) | Fail fast and propagate the pressure |
| 10 | [The Ontology semantic layer](./10-ontology-semantic-layer.md) | Enterprise objects and semantic alignment |
| 11 | [Walking skeleton, thin slice](./11-walking-skeleton-thin-slice.md) | End-to-end vertical slice first |
| 12 | [REST API design for integration](./12-rest-api-design-for-integrations.md) | External contracts and evolution |
| 13 | [Containers and Kubernetes for customer deployments](./13-containers-and-k8s-for-customer-deployments.md) | Deliverables and the operations surface |
| 14 | [Consistency, CAP and workflow requirements](./14-cap-consistency-and-workflow-requirements.md) | Consistency and business processes |
| 15 | [Message queues and pub/sub](./15-message-queues-and-pubsub.md) | Async decoupling and reliable delivery |
| 16 | [Degradation and vendor failover](./16-degradation-and-vendor-failover.md) | Still available when a vendor goes down |
| 17 | [The Palantir platform: Foundry, AIP, Gotham, Apollo](./17-palantir-platform-foundry-aip-gotham-apollo.md) | The platform puzzle and responsibilities |
| 18 | [Deployment models: SaaS, BYOC, on-prem, air-gapped](./18-deployment-models-saas-byoc-onprem-air-gapped.md) | Choosing a deployment shape |
| 19 | [Enterprise AI reference architecture](./19-enterprise-ai-reference-architecture.md) | The layered reference diagram |
| 20 | [SLO, SLI and error budgets](./20-slo-sli-and-error-budgets.md) | Productizing reliability |

## Related documents in this knowledge base

- [From POC to production](../../02-delivery-methodology/poc-to-production.md)
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [The AI system design course: the production chapters](../../03-ai-in-production/ai-system-design-course-production.md)
- [Air-gapped and tactical edge deployment](../../05-skill-building/air-gap-and-tactical-edge-deployment.md)
- [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md)
- [Enterprise networking and private connectivity in plain language](../../05-skill-building/plain-language-enterprise-network-and-private-connectivity.md)
