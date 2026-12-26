<!-- en-source: docs/01-角色认知/能力模型与成长路径.md sha256:98d5f48a1e0e526ec06226716cf7ef2653a9e319143d6cb46c15ff665dcb9479 -->
# Capability model and growth path

The FDE's capability is not "knows everything", but the combination punch of the **technology × customer × product** triangle under project pressure. This piece gives you a self-assessable model and milestones from Junior → Senior.

---

## 1. The capability triangle

```mermaid
flowchart LR
  Tech[Technical delivery]
  Cust[Customer and organization]
  Prod[Product and leverage]
  Tech --- Cust
  Cust --- Prod
  Prod --- Tech
```

| Vertex | What it covers | Common starting point for backend career changers |
|------|------|------------------|
| Technical delivery | Integration, data, RAG/agents, evaluation, observability, security | Usually the strongest |
| Customer and organization | Discovery, alignment, pushback, training, politics, and change | Usually the weakest |
| Product and leverage | Abstracting for reuse, feeding the roadmap, solution productization | Medium, leaning weak |

**Promotion usually stalls on the customer and leverage sides, not on learning yet another framework.**

---

## 2. Leveled behavioral descriptions (use for self-assessment)

### L1 — Can execute (Junior / new career changer)

- Completes modules independently within a defined scope (connectors, retrieval pipelines, simple UI, eval scripts)
- Can write weekly reports and risks, but the scope is set by others
- Can demo to users, but is not yet good at facilitating discovery workshops
- Knows about hallucination and permission risks and can execute guardrails from a checklist

### L2 — Can own a pilot (Mid)

- Runs a narrow Discover → Pilot scenario end to end on their own
- Can converge ambiguous requirements into testable success criteria
- Can design HITL, permission models, and basic evals
- Can work with the customer's IT to push SSO/network/data issues to closure
- Holds a review after failures instead of just patching with overtime

### L3 — Can own complex customer scenarios end to end (Senior)

- Scope and priority control across multiple stakeholders
- Production-grade reliability, cost, and compliance plans
- Distills one-off projects into replicable playbooks / product requirements
- Mentors 1–2 juniors or coordinates across functions
- Writes clear decision memos between "commercial commitments" and "engineering reality"

### L4 — Can define the methodology and a line of business (Staff+ / field lead)

- Multi-account models, hiring and coaching, escalation paths for major risks
- Influences the company's product strategy and packaging
- One of the final arbiters on the outward-facing technical brand and on hard calls

---

## 3. Skill checklist (for the radar chart)

Score each item 1–5 (1 = heard of it, 3 = can deliver independently, 5 = can teach it and set the standard):

### Technical

- [ ] Backend APIs / integrations / async jobs
- [ ] SQL and data profiling
- [ ] Frontend or internal tools (can build an adequate operations console)
- [ ] The full RAG chain
- [ ] Agents / tool calling and permission brokering
- [ ] Eval design and analysis
- [ ] Observability, logs, traces, alerts
- [ ] Security: secrets, PII, prompt injection, audit

### Customer

- [ ] Interviews and workshop facilitation
- [ ] Success metrics and ROI narratives
- [ ] Conflict and scope control
- [ ] Training and change management
- [ ] Written decisions (memos, risk registers)

### Product leverage

- [ ] Spotting reusable patterns
- [ ] Writing up product gaps and field workarounds clearly
- [ ] Solution documentation and templating

---

## 4. A 90-day growth script (new FDE / new career changer)

| Phase | Goal | Concrete actions |
|------|------|----------|
| Day 1–30 | Become useful | Master the internal platform and one historical case; complete small but real tasks; shadow interviews |
| Day 31–60 | Own a sub-scope | Take responsibility for a piece of the pilot (e.g. retrieval quality or permissions); stand up a first version of the golden set |
| Day 61–90 | Visible results | Drive one measurable improvement; write a review; file one piece of product feedback |

In interviews, you can **map** past experience onto this 90-day language.

---

## 5. Backend → FDE: what to strengthen, in priority order

| Priority | What to strengthen | How to practice |
|--------|--------|--------|
| P0 | Decomposition and success criteria | 2 Decomposition drills per week; in projects, write a one-pager of "who / metric / constraint" first |
| P0 | Evals and failure analysis | Add 20 golden-set cases to the demo |
| P1 | Customer communication and pushback | Rehearse scripts from [customer communication](../02-delivery-methodology/customer-communication-and-resistance-handling.md) |
| P1 | Permissions and enterprise integration | Understand SSO/RBAC; draw a permission diagram in a project |
| P2 | The data stack (per target company) | Snowflake/Databricks basics |
| P2 | Pre-sales-grade demo skills | Explain the value in 5 minutes, no technical showing off |

See [05 capability building](../../../docs/05-能力补强/README.md) for details.

---

## 6. Anti-patterns: fake growth

- Chasing new model releases while ignoring evals and adoption rates
- Using overtime to cover up scoping mistakes
- Keeping all knowledge in one person's head instead of writing runbooks
- Treating the customer as a "requirements printer" instead of a partner

---

## 7. Voices from the field: the capability spectrum and rotation

> Added from [the SPC FDE panel](https://www.youtube.com/watch?v=hWuoH-ODDNc).

| Signal | Meaning |
|------|------|
| The full spectrum is hard to hire | Strong SWE + keeping up with frontier models + enterprise integration + customer success + navigating organizational politics — a training ground for "function founders" |
| FDE ↔ product rotation | Nominal: product engineers fly to the field, discover it "sucks", come back and fix it; FDEs with conviction pull their features back into the product themselves — the organization should not be permanently split |
| Diverse outcome-oriented backgrounds | OpenAI's telling includes backgrounds in consulting, Palantir, and former founders; the common thread is **that users are actually using it, regardless of what the answer looks like** |
| A few high-leverage domain experts | Experts in chip verification / life sciences and the like write good tasks and evals, and generalist FDEs learn from them |

Self-assess against this: are you missing the "depth" or the "customer half"? Which side you fix determines your next 90-day script.

---

## 8. Do this right after reading

- [ ] Score the skill checklist and circle the 3 lowest items
- [ ] Set up one 2-week micro-drill for each of those 3
- [ ] If you have long done only field work or only product: plan a small "rotation-style" project (an embed or a flow-back)
- [ ] Read [who fits and who doesn't](./who-fits-and-who-doesnt.md)

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| Exponent / community FDE portraits | S01, S05 | Survey of capability emphases |
| YouTube — SPC FDE panel | https://www.youtube.com/watch?v=hWuoH-ODDNc | §7 the full spectrum and rotation |
| This article's model and milestones | — | Original |
