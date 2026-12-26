<!-- en-source: docs/02-交付方法论/POC到生产.md sha256:5ae7a084515bbb5ced8e0877ef8dd4caf208f9ea9b265df02363fa471bc06aa8 -->
# From POC to production

Many AI projects die as "an impressive demo, production perpetually out of reach". One of the FDE's core delivery skills is turning **PoC → Pilot → Production** into a staircase with exit criteria, not a slogan.

---

## 1. The three stages defined

| Stage | Purpose | Data/users | What success looks like |
|------|------|-----------|----------|
| **PoC** | Technical feasibility | Anonymized/sampled data is fine; few users is fine | "This technical path works under the constraints" |
| **Pilot** | Business feasibility | Real data and a subset of real users | "Meaningful improvement over baseline on the metrics, and operationally runnable" |
| **Production** | Sustainable operation | Full permissions, observability, on-call, SLA | "Can be handed off, rolled back, scaled up, or replicated" |

**PoC success ≠ opening it to everyone.** Write that down explicitly, so the marketing narrative doesn't hijack the roadmap.

---

## 2. Gates on the staircase

```mermaid
flowchart TD
  PoC[PoC]
  Gate1{Gate 1: technical and security path OK}
  Pilot[Pilot]
  Gate2{Gate 2: metrics and operations OK}
  Prod[Production]
  PoC --> Gate1
  Gate1 -->|yes| Pilot
  Gate1 -->|no| Stop1[stop or change approach]
  Pilot --> Gate2
  Gate2 -->|yes| Prod
  Gate2 -->|no| Stop2[shrink scope / stop / redesign]
```

### Gate 1 (PoC → Pilot): suggested conditions

- [ ] The critical path runs under the **target network and data-residency** constraints (not just on a laptop)
- [ ] A draft permission model passes a first security review
- [ ] A preliminary eval (even 20–50 items) shows the system is above random
- [ ] The biggest risks and mitigations are known
- [ ] The pilot scope is written down (users × content × time)

### Gate 2 (Pilot → Production): suggested conditions

- [ ] Agreed metrics met, or a written "conditional go-live" decision
- [ ] Observability, alerting, rollback, and audit in place
- [ ] Runbook + training done; a customer-side owner named
- [ ] The cost model is acceptable
- [ ] Support and change processes are clear

Acceptance forms: [POC acceptance checklist](../08-toolbox-and-checklists/poc-acceptance-checklist.md), [go-live checklist](../08-toolbox-and-checklists/production-go-live-checklist.md)

---

## 3. Designing the pilot slice (the most important product decision)

A good pilot is **narrow, real, measurable, and narratable**.

| Dimension | Bad | Good |
|------|----|----|
| Users | The whole company | One team of 10–30 people |
| Content | The entire knowledge base | One product line's documents |
| Automation | Fully automatic and customer-facing right away | Assist first / shadow mode |
| Time | "We'll see when it's done" | A 4-week timebox |
| Metrics | "People think it's good" | Adoption rate, handling time, error rate |

---

## 4. Data and permissions: production's hidden main line

Ask from day one:

1. Can data leave the domain? Is private deployment / a VPC needed?
2. Where does identity come from (SSO)? How does authorization map down to the document level?
3. Do prompts and logs capture PII? How long are they retained?
4. Could tool calling write to systems beyond its authority?
5. Who is allowed to see the audit records?

**Do not** get the pilot through on an "all-powerful admin account" — that keeps gate 2 permanently out of reach.

---

## 5. Change management and training

A technical launch is only half. Plan:

| Action | Notes |
|------|------|
| Change briefing | What changes in users' workflow, and what doesn't |
| Training | A 30-minute getting-started session + practice tickets |
| Support channel | Daily Q&A during week one |
| Incentives | Aligned with performance reviews; avoid "yet another system" |
| Feedback loop | One-click error reporting feeds the eval set |

---

## 6. Handoff

An FDE is not permanent outsourced R&D. A handoff package minimally includes:

- Architecture diagram and data flow
- Ownership of environments and secrets
- Runbook / incident drill records
- The eval set and how to run regressions on it
- Known limitations and roadmap suggestions
- On-call and escalation paths

If the customer cannot take over, the production responsibility model has to be escalated in the Review (keep supporting alongside them / shrink the scope / productize).

---

## 7. Common failure modes

| Failure | Symptom | Mitigation |
|------|------|------|
| Demo hijacking | Leadership wants everyone onboard next week | Write the gates down |
| Permanent PoC | The environment stays a special case forever | Gate 1 enforces the "target environment" |
| No owner | It stops when you leave | Name a customer owner |
| Metric drift | "What counts as success" keeps changing | Freeze the pilot metrics |
| Shadow IT | Going around security | Bring security in early; offer alternatives |

More in [Anti-patterns and pitfalls](./anti-patterns-and-pitfalls.md).

---

## 8. One-page "pilot slice" template

```text
User group:
Scenario/content scope:
Timebox:
Success metrics (frozen):
Non-goals:
Link to gate 1 evidence:
Link to gate 2 evidence:
Customer owner:
If it fails: the default action — stop / change / shrink
```

Copy it to the wiki; a pilot without frozen metrics does not, by default, count as a Pilot.

---

## 9. Low-cost POC discipline (can be practiced)

> Supplemented from the ideas of a public hands-on tutorial ([Juice Shop AI assistant demo](https://www.youtube.com/watch?v=miHREcaScRY)). Suits career changers building "a demonstrable narrow POC"; not a production blueprint.

| Discipline | Practice |
|------|------|
| Language decoupling | The main site can be Node; the AI assistant just exposes `/ask` with Python + FastAPI |
| Write guardrails first | Answer only within the product/pricing domain; refuse predictions, internal feedback, controversial topics — cheaper and safer |
| Treat RAG as the main difficulty | Document collection, permissions, the vector store, semantic matching (cider ↔ apple juice) often take more time than "tuning the model" |
| Docker Compose for local acceptance | Frontend/backend/assistant/vector store start with one command; a human reviews the Compose file before production (AI-written IaC is error-prone) |
| Secrets and cost | `.env` + gitignore; record the dollar cost of a single POC run (at tutorial scale it can stay under a dollar) |
| AI-assisted coding | Use Copilot/Claude heavily, but **review line by line**; the FDE is accountable for correctness |

The full exercise checklist is in [Take-home and demos §10](../04-interviews/take-home-and-demo.md); RAG details in [RAG practice essentials](../03-ai-in-production/rag-practice-essentials.md).

---

## 10. Do this right after reading

- [ ] Write 5 conditions each for gates 1/2 of a fictional project
- [ ] Define a pilot slice on one page
- [ ] If starting from zero: build a weekend-scale `/ask` + RAG + Docker mini POC per §9
- [ ] Read [Customer communication and resistance handling](./customer-communication-and-resistance-handling.md)
- [ ] Open the [POC acceptance checklist](../08-toolbox-and-checklists/poc-acceptance-checklist.md) and tick through it

## References and sources

| Source | Link | Used in this piece |
|------|------|----------|
| This piece | — | Original delivery practice |
| YouTube — Juice Shop FDE in practice | https://www.youtube.com/watch?v=miHREcaScRY | §9 low-cost POC discipline |
| discover–pilot–production | [sources.md](../../../references/sources.md) S01/S03 | Comparison |
