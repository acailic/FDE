<!-- en-source: docs/02-交付方法论/Discover-Design-Deploy-Review.md sha256:c88eb753e6676619123f6d4a7b85e201514a81f294c144a499ec67265e5a76c8 -->
# Discover → Design → Deploy → Review

This piece is the **backbone** of FDE field work. Every methodology article after it hangs off these four stages. The goal: you can state each stage's **entry criteria, actions, exit criteria, and deliverables**, and avoid stage-skipping (the most common failure is Deploying before Discover is done).

---

## 1. Overview

```mermaid
flowchart LR
  D1[Discover]
  D2[Design]
  D3[Deploy]
  R[Review]
  D1 --> D2 --> D3 --> R
  R -.->|new scope or next scenario| D1
```

| Stage | In one sentence | Core questions |
|------|--------|----------|
| Discover | Find out the truth | Who hurts? What are they measured on? What are the constraints? |
| Design | Turn it into an executable plan | What to do, what not to do, how to prove success? |
| Deploy | Build and launch within the constraints | Are permissions, data, integrations, training, and observability all in place? |
| Review | Learning and leverage | Did it work? Why? What can be reused or fed back into the product? |

AI projects are especially prone to pretending Design is done before Deploy — **without an eval plan, Design is not done**.

---

## 2. Discover

### Entry criteria

- A sponsor, or at least one business champion
- Access to real users or frontline operators (not just IT relaying it)

### Key actions

1. **Stakeholder map**: who funds, who uses, who can veto (security/legal/IT), who maintains
2. **The current workflow**: time spent, tools, exceptions, cost of failure
3. **The data and permissions reality**: where it lives, whether it can leave the domain, quality, freshness
4. **An observable definition of success**: if you could pick only one metric, what would it be?
5. **Non-goals**: state clearly "what we are not solving this time"

### Exit deliverables

- Discovery notes (problem statement, users, metrics, constraints, risks, open questions)
- An initial scope hypothesis (to be confirmed in Design)

Template: [Discovery interview outline](../08-toolbox-and-checklists/discovery-interview-outline.md)

### Exit checklist

- [ ] You can state in one sentence "for whom, and what measurable problem is being solved"
- [ ] You know one top technical risk and one top organizational risk
- [ ] The sponsor endorses the problem statement (even if the solution isn't settled)

---

## 3. Design

### Entry criteria

- The Discover exit checklist passed
- The data has been sampled, or you know it equivalently well

### Key actions

1. **Solution options** (at least 2): include a "no LLM" option
2. **Architecture sketch**: data flow, permissions, human-in-the-loop, graceful degradation on failure
3. **Eval design**: where the golden set comes from, what the rubric is
4. **Pilot slice**: user group × document/process subset × timebox
5. **Cost and latency budget**
6. **Security and compliance review checklist**

Decision aid: [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md)

### Exit deliverables

- A one-page design / short design doc
- POC/Pilot acceptance criteria (checkable)
- A risk register and mitigations

Template: [POC acceptance checklist](../08-toolbox-and-checklists/poc-acceptance-checklist.md)

### Exit checklist

- [ ] Success criteria are measurable and tied to business metrics
- [ ] Clear non-goals and a timebox exist
- [ ] Security/IT have seen the permission model and data flow (at least informed)

---

## 4. Deploy

### Entry criteria

- The Design acceptance criteria are confirmed in writing
- Environments, secrets, and network paths are working, or there is a clear blocker escalation

### Key actions

1. Implementation and integration (iterative, but every iteration is demoable)
2. The eval loop: change → run the eval → look at failure cases
3. Permissions, audit, logging, alerting
4. User training and a runbook
5. Phased rollout (shadow mode → suggestion mode → automatic mode, etc.)
6. Handoff plan (who is on call?)

Checklists: [Production go-live checklist](../08-toolbox-and-checklists/production-go-live-checklist.md), [Productionization checklist](../03-ai-in-production/productionization-checklist.md)

### Exit deliverables

- A running system in a production or pilot environment
- Observability dashboards and on-call notes
- User enablement materials

### Exit checklist

- [ ] The written acceptance bar is met, or there is an explicit "below the bar but not expanding scope" decision
- [ ] The rollback path works
- [ ] At least one person on the customer side can complete the main-path workflow on their own

---

## 5. Review

### Entry criteria

- The pilot or production system has run for an agreed window (e.g. 2–4 weeks)

### Key actions

1. Metrics comparison: quantity and quality (including failure-case sampling)
2. User interviews: adoption blockers
3. Tech debt and cost review
4. **Pattern extraction**: what can go into the solutions library?
5. **Product feedback**: what is the platform missing?
6. Decide: expand / hold / stop / change direction

### Exit deliverables

- A review document (with data)
- The updated playbook
- A briefing for product/leadership

### Exit checklist

- [ ] There is input for "the next round of Discover", or the project is explicitly closed
- [ ] The knowledge does not live only in your personal notebook

---

## 6. Stage rhythm and overlap

In reality the stages overlap, but obey these rules:

- **Allowed**: filling in Discover details while early Deploy is already running
- **Forbidden**: skipping the eval to celebrate a demo; skipping security with "we'll just build it first"
- **Timeboxes**: Discover 1–2 weeks and a narrow Pilot 2–6 weeks are the common order of magnitude (varies with enterprise procurement and data readiness)

---

## 7. Example: fitting "AI customer support" into DDDR

| Stage | Example |
|------|------|
| Discover | Is the real pain "first response" or "first-contact resolution"? Can the ticketing system write back? |
| Design | Build "knowledge base retrieval + agent assist" first rather than fully automatic replies; define 50 golden Q&A pairs |
| Deploy | Shadow mode suggests replies; agents adopt with one click; record the adoption rate |
| Review | Adoption rate 35% → analyze the rejection reasons; expand the categories or stop automatic sending |

---

## 8. Six-stage comparison (Discover → Scale)

> Supplemented from the public talk [the FDE six-stage workflow](https://www.youtube.com/watch?v=7jbyXygn9h0). It maps one-to-one onto the four stages in this piece, handy for telling it in interviews and as a weekly-report section.

| Six stages | Maps to DDDR | Key skill reminder |
|--------|-----------|--------------|
| **Discover** | Discover | Business understanding + technical judgment; customers stating their needs is usually not the bottleneck |
| **Design** | Design | Be explicit about do / don't; infrastructure, data, security, failure modes |
| **Build** | Deploy (implementation) | RAG, eval, dirty APIs / no APIs; production reliability matters more than the demo |
| **Deploy** | Deploy (go-live) | On-prem / cloud, compliance, cultural resistance; secure, reliable, scalable |
| **Prove** | Review | Turn results into money / risk / time; ROI is the key to building trust |
| **Scale** | Review → next round of Discover | Replicate to adjacent departments; monitor drift and cost; patterns flow back into the product |

**Insurance company example (same video, usable as Decomposition material):** the customer believes slow claims are a "platform problem" → discovery reveals it is actually manual document review before claims → Design builds "read the documents + cross-check the policy + structured summary" and does **not** make claim decisions automatically → Prove tells the story in "hours → minutes" and dollar figures.

For a low-cost end-to-end exercise (an e-commerce chat assistant + RAG + Docker), see [Take-home and demos §10](../04-interviews/take-home-and-demo.md).

---

## 9. Do this right after reading

- [ ] Write the four stages' exit checklists from memory
- [ ] Pick one of your past projects and mark which stage it actually stopped at
- [ ] Re-mark the same project with the six-stage table and see whether the gap sits in Prove / Scale
- [ ] Read [Requirement discovery and problem decomposition](./discovery-and-problem-decomposition.md) closely

## References and sources

| Source | Link | Used in this piece |
|------|------|----------|
| This piece | — | Original delivery framework |
| YouTube — the FDE six-stage workflow | https://www.youtube.com/watch?v=7jbyXygn9h0 | §8 six-stage comparison |
| Industry discover–pilot–production | [sources.md](../../../references/sources.md) S01/S04 | Comparison |
