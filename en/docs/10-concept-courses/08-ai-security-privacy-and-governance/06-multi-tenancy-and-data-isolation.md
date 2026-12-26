<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/06-多租户与数据隔离.md sha256:0e13484b73e1df281e5ae34d92b0ea4ed87a289a4bfa953ca22d9e10074bf15e -->
# Multi-tenancy and data isolation

One-sentence intuition: multi-tenancy saves cost and leaks neighbors' data — isolation must hold simultaneously on four fronts: identity, data, compute, and operations.

## Intuition

**Multi-tenancy**: one set of software serves multiple tenants (companies / business units) while guaranteeing that resources and data are isolated between tenants per the contract. The isolation spectrum:

| Level | Form | Isolation strength | Cost |
|------|------|----------|------|
| Share everything, rely on row-level | One database, `tenant_id` | Depends on application correctness | Low |
| Shared compute, separate storage | Separate schemas / buckets | Medium | Medium |
| Separate runtime | Cluster / project per tenant | High | High |
| Separate deployment | Dedicated instance | Highest | Highest |

AI-specific blow-up points:

1. Vector indexes shared across tenants without filters → semantic retrieval leaks across tenants  
2. Prompt-cache keys without the tenant → cache cross-contamination  
3. Fine-tuning / memory not split by tenant → knowledge cross-contamination  
4. Ops roles with superuser privileges and no circuit breaker  

```mermaid
flowchart TD
  Req[Request] --> Auth[Authentication]
  Auth --> Ten[Resolve tenant]
  Ten --> ACL[Authorization + data filter]
  ACL --> Idx[Tenant-scoped index]
  Idx --> Gen[Generation]
```

## Worked example (numbers and scenarios)

**Scenario A: a SaaS knowledge-base assistant**

Wrong: one global vector collection, with only the prompt saying "answer only for this tenant". An attacker or a bug crosses tenants instantly. Right: partition the index or enforce a metadata filter `tenant_id=` that cannot be bypassed at the storage layer; test that "cross-tenant queries always return empty".

**Scenario B: business-unit-level isolation**

Within one tenant, business units are isolated again: the ABAC attribute `bu=HR`. Multi-tenancy plus row-level stacked together — the test matrix must cover it.

**Scenario C: noisy neighbors**

Tenant A's batch jobs fill the GPU queue and tenant B's latency explodes. You need quotas, rate limiting, and priorities — isolation includes performance isolation.

| Control plane | Checks |
|--------|--------|
| Identity | JWT / session carries the tenant; guard against header forgery |
| Storage | Bucket policies / DB schemas / keys split by tenant |
| Retrieval | Enforced filters + negative tests |
| Cache | Keys include the tenant and the permission version |
| Operations | break-glass auditing |

## Trade-offs interviewers ask about

1. **Is row-level enough?**  
   - Depends on the threat: regulated customers often demand stronger isolation or dedicated instances.  

2. **Are dedicated instances always better?**  
   - Strong security story, high cost and version drift. Match with tiered offerings.  

3. **Prompt isolation?**  
   - Necessary but insufficient; hard isolation on the data plane comes first.  

4. **How does it relate to VPC / air-gapping?**  
   - The deployment model sets the ceiling on default isolation; see the production deployment note.  

## How FDEs use this in the field

1. On arrival, pin down: SaaS shared or dedicated; the exact wording of the contract's isolation clauses.  
2. Write "cross-tenant leak" negative tests into CI / acceptance.  
3. Tag caches, memory, eval sets, and logs with the tenant.  
4. Ops break-glass process and auditing.  
5. Talking point: "Isolation is an architectural property, not a prompt adjective."

## Related notes in this knowledge base

- Same track: [10-RBAC-ABAC and Agent runtime identity](./10-rbac-abac-and-agent-runtime-identity.md), [11-Data residency and sovereignty](./11-data-residency-and-sovereignty.md), [01-Prompt injection and defense](./01-prompt-injection-and-defense.md), [12-IAM and least privilege](./12-iam-and-least-privilege.md)  
- Capability: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md)  
- Deployment: [04-Production system design/18-Deployment models SaaS-BYOC-OnPrem-air-gapped](../04-production-system-design/18-deployment-models-saas-byoc-onprem-air-gapped.md)  
- Permissioned RAG: [02-Retrieval and Agents/18-Permission-aware RAG](../02-retrieval-and-agents/18-permission-aware-rag.md)

## Going deeper: the test matrix and the operations plane

### Negative test matrix
| Operation | Expectation |
|------|------|
| Tenant A's token reads B's index | Empty / 403 |
| Cache key missing the tenant | Deployment blocked |
| Admin cross-tenant support | Audit + ticket number |

### Configuration is isolation
Feature flags, prompt templates, and model routing are configured per tenant, preventing "change the global, affect everyone".

### Backup and restore
In restore drills, never pull tenant A's backup into tenant B's environment.

### Pricing and isolation tiers
Shared / dedicated pool / dedicated instance map to different contracts — confirm with engineering before sales promises.

### Recap
Cross-tenant leakage is a SEV1; back it up with negative tests and operations-plane design.

## Quick checklist and a one-week rollout

### 60-second self-check when you arrive
- Are success criteria measurable and alertable?
- On failure, can you block downstream or degrade instead of failing silently?
- Do key artifacts have a clear owner and a version?
- Is there a demonstrable rollback / rerun path?
- Are security and privacy controls shipped in the same iteration as the feature, rather than stickers at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the authoritative sources / identity / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Implement the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer talking points, and open risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally rollback / gating. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (stressed again)
- Only happy-path demos, no negative tests  
- Retries / automation amplifying incidents (missing idempotency or a kill switch)  
- Treating prompts / documents as the only enforcement point  
- Metrics that cannot be computed or that nobody watches  
- Cost, quality, and security as three mutually contradictory voices  

### Handoff line to upstream and downstream
"The exit from this concept note is a gate that can be written into an SOW and an operations manual someone can go on call with; the next note continues to fill in adjacent capabilities."

## References and sources

- Original synthesis: The multi-tenant isolation spectrum and AI cross-tenant risks (this note).  
- In this knowledge base: [Enterprise SSO and permission models](../../05-skill-building/enterprise-sso-and-permission-model.md).  
- Common SaaS isolation patterns (shared / pooled / bridged).  
- Reminder: negative tests (cases that must fail) matter more than the happy path.
