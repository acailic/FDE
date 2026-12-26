<!-- en-source: docs/05-能力补强/GCP云架构与基础设施.md sha256:4638808477221e43f95d3edd747085d7f1287b34b1474d03837831ef2744d6e1 -->
# GCP cloud architecture and infrastructure

> Compiled and expanded from the Awesome FDE course, Phase 2. Uses **GCP** as the default lens (customers may be on AWS/Azure/hybrid; the concepts transfer).  
> FDEs are often dropped into complex cloud projects: they don't just write code — they also architect the **Landing Zone** the code lands in.

Related: [Enterprise networking in plain language](./plain-language-enterprise-network-and-private-connectivity.md), [SSO](./enterprise-sso-and-permission-model.md), [Air-gapped deployments](./air-gap-and-tactical-edge-deployment.md).

---

## 1. What an FDE actually does on GCP

| Work | Description |
|------|------|
| Read the existing projects and network | Shared VPC, firewall rules, existing interconnects |
| Design the topology for AI in production | Applications, data, model inference paths |
| Reproducible environments with IaC | Terraform brings up the minimum set a pilot needs |
| Security and compliance modules | IAM, VPC SC, logging, secrets |
| Cost and quotas | GPU/BigQuery slots, budget alerts |

You are not a replacement for the customer's cloud team; you **translate AI delivery requirements into architectures and tickets they can approve**.

---

## 2. Networking and security (VPC)

| Topic | The judgment call you need to make |
|------|----------------|
| Global / Shared VPC | How multiple teams share a network boundary |
| Interconnect / Cloud VPN | How a data center connects to GCP; lead times are often measured in weeks |
| IAP | Zero-trust access to internal apps without a traditional VPN |
| Private GKE | Control plane/nodes with no public IPs |
| Fixed egress | Customer firewall allowlist scenarios |

Before **promising a demo**, confirm whether the network tickets become the critical path. Details in [Networking in plain language](./plain-language-enterprise-network-and-private-connectivity.md).

---

## 3. Kubernetes (GKE)

| Topic | The FDE judgment call |
|------|----------|
| Autopilot vs Standard | Operational convenience or fine-grained control |
| Workload Identity | K8s SA → IAM SA; avoids JSON keys scattered around |
| Private Cluster | Satisfies strict exposure-surface requirements |
| Resource quotas | Don't let agent/inference workloads overwhelm the nodes |

For many pilots, **Cloud Run** is a better fit than jumping straight to GKE — pick whichever is "enough".

---

## 4. Data and events (GCP)

| Component | Typical use |
|------|----------|
| BigQuery | Analytics warehouse; partitioning vs clustering to control cost |
| Cloud Storage | Raw landing zone, model artifacts, eval sets |
| Pub/Sub | Real-time glue, async agent tasks |
| Cloud Run / Functions | Lightweight APIs, webhooks, parsers |
| Secret Manager / KMS | Secrets and encryption |

BigQuery performance starting point: https://cloud.google.com/bigquery/docs/best-practices-performance-overview  

---

## 5. Preventing data exfiltration: VPC Service Controls

Common in finance/government: draw a security perimeter around Google-managed services to stop data from flowing to unauthorized projects.

FDE actions:

1. Ask whether VPC SC is already enabled  
2. Whether new projects/APIs need a perimeter bridge  
3. Before promising a feature, write "can we call API X" down as a dependency  

Overview: https://cloud.google.com/vpc-service-controls/docs/overview  

---

## 6. Infrastructure as Code (Terraform)

Automate the "FDE environment": GKE or Cloud Run, BigQuery datasets, IAM, secrets, logging sinks.

| Level | What it looks like |
|------|------|
| Weak | Console clicking only; environments not reproducible |
| Medium | Has Terraform; variables documented clearly |
| Strong | Modular + plan/apply workflow + teardown drills |

**Minimum bar**: a new teammate can follow the docs and bring up the same skeleton in a test project.

---

## 7. Common compositions for AI on GCP (illustrative)

```text
User --IAP/SSO--> Cloud Run (orchestration)
                    -->|retrieval| Vertex/Agent Search or a self-built vector store
                    -->|warehouse| BigQuery (read-only views)
                    -->|model| dedicated endpoint or controlled egress
                    -->|logs| Cloud Logging + audit
```

Specific product names evolve with the Gemini Enterprise / Vertex branding — trust the customer's tenant console. For the agent toolchain see the [ADK note](../03-ai-in-production/google-adk-and-multi-agent-orchestration.md).

---

## 8. Two-week micro-path (if you have cloud fundamentals)

| Day | Action |
|----|------|
| 1–2 | Create a project, enable APIs, set up billing alerts |
| 3–4 | Cloud Run Hello World + Secret Manager |
| 5–6 | BigQuery dataset + partitioned table example |
| 7–8 | Manage the resources above with Terraform |
| 9–10 | Go deeper on private networking or IAP (pick one) |
| 11–14 | Write a one-page "customer Landing Zone checklist" |

---

## 9. Anti-patterns

- Ignoring quotas and discovering on demo day that there are no GPUs  
- Service account keys committed to Git  
- Exploratory experiments in the production project  
- Promising "we'll wire up all the Google APIs" before confirming VPC SC  
- Running the smallest demo on the biggest cluster  

---

## 10. Recommended resources

| Resource | Link |
|------|------|
| Architecture Framework | https://cloud.google.com/architecture/framework |
| GKE Networking | https://cloud.google.com/kubernetes-engine/docs/concepts/network-overview |
| Terraform Google Provider | https://registry.terraform.io/providers/hashicorp/google/latest/docs |
| Skills Boost Data Engineer | https://www.cloudskillsboost.google/paths/16 |
| VPC SC overview | https://cloud.google.com/vpc-service-controls/docs/overview |
| SRE Workbook | https://sre.google/workbook/table-of-contents/ |

---

## 11. Do this right after reading

- [ ] List 5 GCP components your target customers are likely to use  
- [ ] Write 10 Landing Zone review questions (network/IAM/SC/quotas)  
- [ ] Use Terraform or an equivalent IaC tool to bring up a minimal, disposable environment  

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| Awesome FDE — Phase 2 | Compiled notes | Chinese expansion |
| GCP docs in the table above | — | Further reading |
