<!-- en-source: docs/05-能力补强/README.md sha256:89acf4dfff4d499196172491002cd0e790f9c1eaa0c71207e92f22dfcf6aab8b -->
# 05 Skill building

Catch-up material for career changers, and the deep end. **Do not use this directory as a replacement for** [the 01–04 core must-reads](../00-getting-started/how-to-use-this-repo.md); pick topics by gap.

---

## 1. Backend/full-stack → FDE: what to catch up on first

| Gap | Why it matters | Documents |
|------|----------|------|
| Problem decomposition and client communication | The first skill in interviews and in the field | [02](../02-delivery-methodology/discovery-and-problem-decomposition.md), [Decomposition](../04-interviews/decomposition-interview.md) |
| Evals and failure analysis | Demo vs production | [Evals](../03-ai-in-production/eval-and-guardrails.md) |
| Permissions and enterprise integration | Passing security gates | [Enterprise SSO and the permission model](./enterprise-sso-and-permission-model.md) |
| SQL / data platforms | Platform-style customers and employers | [Data engineering foundations](./data-engineering-foundations-course.md), [Snowflake and Databricks](./snowflake-and-databricks-in-the-field.md), [GCP architecture](./gcp-cloud-architecture-and-infrastructure.md) |
| Air-gapped / tightly regulated | Defense and offline field sites | [Air-gapped and tactical edge](./air-gap-and-tactical-edge-deployment.md) |
| Networking and on-prem residency | On-prem negotiations | [Enterprise networking and private connectivity in plain language](./plain-language-enterprise-network-and-private-connectivity.md) |
| Adoption and training | Not idling after go-live | [Change management and training design](./change-management-and-training-design.md) |
| Replicable delivery | Promotion and leverage | [Solution productization](./solution-productization.md) |
| Demos and written decisions | Driving decisions to a close | [Client communication](../02-delivery-methodology/customer-communication-and-resistance-handling.md), [consulting mindset](../02-delivery-methodology/consulting-mindset-and-soft-skills-stack.md) |

---

## 2. Security and identity (quick view)

You should be able to explain with a diagram: SSO → token validation → retrieval/tool ACLs → audit.  
Practice: build "user A/B document isolation" in a demo. Going deeper: [Enterprise SSO and the permission model](./enterprise-sso-and-permission-model.md).

---

## 3. Entry point for beginners

[Programming catch-up map for total beginners](./beginner-programming-catch-up-map.md) → [the career-changer path](../00-getting-started/learning-path-career-changers.md).

---

## 4. Deep-end documents (Phase 2)

| Document | Contents |
|------|------|
| [Snowflake and Databricks in the field](./snowflake-and-databricks-in-the-field.md) | Field tasks on lakehouses/warehouses and a two-week micro-path |
| [Enterprise SSO and the permission model](./enterprise-sso-and-permission-model.md) | Authentication and authorization, ACLs, communicating with security |
| [Enterprise networking and private connectivity in plain language](./plain-language-enterprise-network-and-private-connectivity.md) | Residency, VPCs, on-prem decisions |
| [Change management and training design](./change-management-and-training-design.md) | Adoption curves, training, resistance |
| [Air-gapped and tactical edge deployment](./air-gap-and-tactical-edge-deployment.md) | Offline/defense/tightly regulated enclaves |
| [Data engineering foundations course](./data-engineering-foundations-course.md) | SQL, Medallion, quality circuit breakers |
| [GCP cloud architecture and infrastructure](./gcp-cloud-architecture-and-infrastructure.md) | VPC, GKE, BigQuery, Terraform, VPC SC |
| [Solution productization](./solution-productization.md) | From project to replicable package |

---

## 5. Suggested order of electives

1. SSO/permissions (nearly all AI delivery)  
2. Change management (nearly every go-live)  
3. Data engineering foundations → then the target platform (Snowflake/Databricks or GCP)  
4. Networking in plain language / air-gapped (per customer constraints)  
5. Productization (after one successful pilot)  

## References and sources

This note is an original index; for the Awesome FDE material behind the deep-end topics, see the sources at the end of each dedicated note.
