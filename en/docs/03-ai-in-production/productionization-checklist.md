<!-- en-source: docs/03-AI落地/生产化清单.md sha256:39e101a3d085253259fbb8eccdc2d20d12616e45f57989acab795711581ed34f -->
# Productionization checklist

When turning a pilot into an operable system, use this checklist for engineering readiness and the Go/No-Go.  
Compare: [Production go-live checklist](../08-toolbox-and-checklists/production-go-live-checklist.md) (ticked in the meeting), [change management](../05-skill-building/change-management-and-training-design.md), [evals](./eval-and-guardrails.md).

---

## 0. How to use this checklist

1. Engineering ticks every item off in advance, with links to evidence  
2. The meeting only covers red items and decisions  
3. "Conditionally approved" must have an owner and a due date  

---

## 1. Reliability

- [ ] Timeouts, retries, and degradation paths defined (retrieval only / hand off to a human / read-only)  
- [ ] Idempotency and deduplication (webhooks, tool write operations)  
- [ ] Dependency health checks (model APIs, vector stores, internal APIs)  
- [ ] Rate limits and quotas (per tenant/user)  
- [ ] Rollback plan (config, prompts, and index versions can be reverted)  
- [ ] A rollback or degradation drilled at least once (record the time)  
- [ ] Single points of dependency documented (if there is no HA, say so honestly)  

**Evidence**: architecture diagrams, drill notes, config repo tags.

---

## 2. Observability and operations

- [ ] Structured logs (request_id, user, summary of the tool trace)  
- [ ] Tracing (for key cross-service calls)  
- [ ] Dashboards: latency, cost, errors, adoption rate/task completion rate  
- [ ] Alerts routed to a real on-call person (not a dead mailbox)  
- [ ] Runbook: at least 5 common failures  
- [ ] Feedback entry points (thumbs-down/reports) feed the backlog and evals  
- [ ] The customer side knows the on-call and escalation path  

---

## 3. Security and compliance

- [ ] SSO/identity integration complete  
- [ ] Document/row-level permissions enforced at the retrieval and tool layers  
- [ ] Secrets: KMS/secret manager, no hardcoding, never in Git history  
- [ ] PII: masking, retention periods, access control  
- [ ] Residency and outbound paths comply with the contract  
- [ ] Audit: who asked what, which tools were called, who approved  
- [ ] Prompt injection and privilege escalation red-team cases pass  
- [ ] Model vendor/subprocessor terms reviewed  
- [ ] Caching never crosses users/tenants  

See [SSO](../05-skill-building/enterprise-sso-and-permission-model.md) and [networking in plain language](../05-skill-building/plain-language-enterprise-network-and-private-connectivity.md) for details.

---

## 4. Cost and latency

- [ ] Per-request cost estimate and budget alerts  
- [ ] Model tiering (simple queries go to a small model/cache)  
- [ ] Caps on retrieval top-k and context length  
- [ ] A caching strategy that puts safety first  
- [ ] SLA: P95 latency measured in the target environment (not a laptop)  
- [ ] Peak traffic assumptions and rate-limit behavior visible to users  

---

## 5. Quality and evaluation

- [ ] Golden set and pass bar frozen  
- [ ] Regression on every release; failures can block  
- [ ] Known weaknesses written down (e.g. poor at tables)  
- [ ] High-risk paths have HITL  

See [evals](./eval-and-guardrails.md) and [the dual eval loop](./llm-eval-double-loop.md).

---

## 6. Change management (engineering side)

- [ ] Prompts/orchestration versioned  
- [ ] Index rebuild process documented  
- [ ] High-risk tool switches require review  
- [ ] Eval regression is a merge gate  
- [ ] Change window and communication plan ready  

---

## 7. Users and handoff

- [ ] Training done; recordings/quick references available  
- [ ] Customer-side product/technical owners named  
- [ ] Support channels and escalation path  
- [ ] Known limitations visible to users (honest UX)  
- [ ] Day 2: who is on call, who changes prompts, who approves tools  

See [change management and training](../05-skill-building/change-management-and-training-design.md).

---

## 8. Go/No-Go meeting agenda (45 minutes)

| Minutes | Content |
|------|------|
| 10 | Metrics vs baseline |
| 10 | Open risks and security conclusions |
| 10 | Operational readiness (observability/on-call/runbook) |
| 10 | Decision: go-live / conditional / delay |
| 5 | External communication plan |

The output must be a **written decision**, not "everyone feels good about it".

---

## 9. The 14 days after go-live

| Action | Frequency |
|------|------|
| Failure case review | Daily (first week) |
| Cost and latency curves | Reviewed daily, summarized weekly |
| User interviews | At least 5 users |
| Decide expand/stop/adjust | Day 14 review |

Then move into [Review](../02-delivery-methodology/discover-design-deploy-review.md).

---

## 10. Do this right after reading

- [ ] Copy this checklist to the project wiki and paste evidence links on every item  
- [ ] Flag the top 5 red items and their owners  
- [ ] Book the Go/No-Go meeting and send out the materials in advance  

## 11. Going deeper with the concept courses (optional)

The checklist leans toward "gates"; for mechanism details see [10 Concept courses · Production system design](../10-concept-courses/04-production-system-design/README.md) and [MLOps](../10-concept-courses/05-mlops-and-lifecycle/README.md):

| Checklist concern | Concept course |
|------------|--------|
| POC→production gap | [01 From POC to production](../10-concept-courses/04-production-system-design/01-from-poc-to-production.md) |
| Cost | [02 AI cost and unit economics](../10-concept-courses/04-production-system-design/02-ai-cost-and-unit-economics.md) |
| Observability / latency | [06](../10-concept-courses/04-production-system-design/06-ai-system-observability.md) · [07](../10-concept-courses/04-production-system-design/07-latency-optimization.md) |
| Self-hosting / air-gapped | [08 VPC and air-gapped deployment](../10-concept-courses/04-production-system-design/08-vpc-and-air-gapped-deployment.md) |
| Drift / monitoring / CI gates | [05 The MLOps track](../10-concept-courses/05-mlops-and-lifecycle/README.md) |

## References and sources

This note is an original extension; the security items align with OWASP LLM (S23) and public FDE "production-shaped" requirements (S03).
