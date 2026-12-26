<!-- en-source: docs/01-角色认知/FDE人设使命与技术栈.md sha256:f9d6192eb31d2fbebcf99c296b7d14aba12e316e4564c136f09ba664291fee29 -->
# The FDE persona, mission, and the modern tech stack

> Adapted and expanded from Awesome FDE's "Persona & Mission / Modern Stack". Complements [What is an FDE](./what-is-fde.md).

---

## 1. The mission in one sentence

The FDE is the bridge between HQ's "perfect code" and the customer's "messy reality". Standard software fails when it hits broken schemas, air-gapped server rooms, and political resistance; the FDE doesn't just fix bugs — they design solutions, manage stakeholders, write the **glue code** that makes the contract real, and send reusable patterns back into the product.

The **Delta** in the Palantir sense: out-of-the-box product capability ↔ the customer's mission success — the stretch in between has to be engineered shut by someone, and that someone is you.

---

## 2. SWE vs FDE (side by side)

| Dimension | SWE | FDE |
|------|-----|-----|
| Users | Masses of anonymous users | High-stakes stakeholders (CTO/CEO/command chain/business VPs) |
| Environment | Controlled, homogeneous cloud | Hostile, legacy, air-gapped, or hybrid |
| Goal | Scale and stability | Speed to value and problem-solving |
| Success yardstick | Product metrics, SLAs | Customer outcomes + reusability |
| Code focus | Roughly 90% features | Roughly 50% integration glue + 50% policy alignment |
| Ambiguous requirements | Usually absorbed by a PM | You are one of the absorbers |
| Politics and procurement | Little day-to-day exposure | Common daily fare |

The traditional SWE builds for a **persona**; the FDE builds for a **mission**.

---

## 3. Role switching over a day (composite)

| Time | Hat | Example |
|------|------|------|
| Morning standup | Diplomat | Align on this week's success criteria and risks |
| Late morning | Integration engineer | Fix ACLs, wire up the ticketing API |
| Afternoon | Applied AI | Tune retrieval, add failing cases to the golden set |
| End of day | Consultant | Write a decision memo: full automation vs HITL |

Frequent switching is the norm; use written artifacts to reduce context loss.

---

## 4. The modern FDE tech stack (a map)

You don't need to master all of it, but you should know which piece is missing in the field and who to call / what to learn to fill it.

| Layer | Common tools | The level you need to reach |
|----|----------|----------------|
| Languages | Python (data/AI), Go/TS (services), SQL | Can deliver glue and eval scripts on your own |
| Data | dbt, DuckDB, Spark, in-warehouse SQL | Can profile data, has modeling intuition, can diagnose slow queries |
| Cloud/IaC | Terraform, Helm, AWS/GCP/Azure | Can read and modify a Landing Zone, not just click through the console |
| AI | RAG, tool calling, evals, guardrails | See [03 - AI in production](../03-ai-in-production/enterprise-ai-in-production-overview.md) |
| Identity & security | SSO, RBAC/ACL, secrets, audit | See [SSO deep dive](../05-skill-building/enterprise-sso-and-permission-model.md) |
| Observability | Prometheus/Grafana/Loki; cloud Trace/Logging | Can pinpoint which step is slow and which class of error it is |
| Edge/air-gapped | K3s, local inference, offline images | As needed; see [air-gapped deep dive](../05-skill-building/air-gap-and-tactical-edge-deployment.md) |

### Principles for choosing a stack

1. **The customer's stack first**, not the stack you know best  
2. **Good enough ships**; talk about the perfect platform after the demo  
3. **Secrets and permissions follow production rules from day one**, to avoid pilot debt  

Deeper courses: [data engineering foundations](../05-skill-building/data-engineering-foundations-course.md), [GCP architecture](../05-skill-building/gcp-cloud-architecture-and-infrastructure.md), [Snowflake/Databricks](../05-skill-building/snowflake-and-databricks-in-the-field.md).

---

## 5. What the glue actually glues

Common Delta work:

- Proprietary file formats → standard Parquet/JSON  
- Legacy SQL / ticketing systems ↔ new AI services  
- Enterprise SSO / document ACLs → retrieval filtering  
- No labels → co-building a golden set and HITL  
- Demo environments → the customer's target network and data residency  

The better the glue, the more it should be **made configurable / productized** rather than hand-written as if-else forever. See [productizing solutions](../05-skill-building/solution-productization.md).

---

## 6. Mental models at a glance

| Model | In one sentence |
|------|--------|
| Delta | Find the gap before stacking models |
| Gates | PoC ≠ Pilot ≠ Production |
| Eval | No eval set, no claim of "it works" |
| Day 2 | After you leave, who runs it and who fixes it? |
| 80/20 | Punch through one measurable slice first |

---

## 7. Self-introduction template (30 seconds / 90 seconds)

**30 seconds:**  
"I'm an engineer who owns customer outcomes. The most recent one: under [constraint], I closed the [Delta gap] with a [working system], moving [metric] from A to B."

**The 90-second version adds:** how you found the gap → what you pushed back on → how you proved it worked → who operates it after you leave.

Avoid: a bare list of technology buzzwords; avoid "I can do anything".

---

## 8. Capability radar (self-rating 1–5)

| Axis | Score | This month's strengthening action |
|----|-----|--------------|
| Integration/glue | | |
| Data/SQL | | |
| AI (RAG/evals/guardrails) | | |
| Identity & networking | | |
| Consulting communication / written decisions | | |
| Adoption & change | | |

For any axis below 3: follow the link to the matching `05` / `02` / `03` deep-dive note and produce one page of output, instead of reading yet another piece.

---

## 9. The product-strategy extension (not a GTM satellite)

> Added after a close read of [the talk on the origins of the FDE at Palantir](https://www.youtube.com/watch?v=1OMHGsUZiqA). Public accounts often quote: "This is not a role, it is a **product strategy**" — judge an FDE by whether, as an **extension of the product team**, they can spot opportunities and distill generalizable capabilities.

A classic metaphor that circulates in the Palantir context: eat paint in the field, pull reusable product out of it. Early-stage companies especially should not treat FDEs as mere go-to-market headcount; the **product leverage** is what wins customers sustainably. Read alongside [productizing solutions](../05-skill-building/solution-productization.md).

The counterexample of building products in isolation, never embedded with the customer (the Phoenix-class lesson): perfect in the lab, falls apart the moment it touches real dirty data — the gap is usually that no one sat down with the customer to build it together.

---

## 10. The team that wants to say yes, and the cult of outcomes

> Added from [SPC's FDE panel](https://www.youtube.com/watch?v=hWuoH-ODDNc) and [Cognition's talk on deployment engineering](https://www.youtube.com/watch?v=RVxym6mmIns).

### Traits that keep coming up on the hiring side

| Trait | How they put it on stage (paraphrased) |
|------|------------------|
| Relentless pursuit of value | If users don't use it, tear it up and redo it; love function over form |
| Wanting to say yes | RAMP: the FDE team wants to win the customer; many engineers default to saying no to protect their roadmap — both are honorable, but they are different jobs |
| Former founders / care about revenue | Not just building cool things — they also care whether the business case holds |
| Super generalists + humble when needed | Nominal: scrappy and curious, and they value rotation between FDE ↔ core product |
| T-shaped | Cognition: breadth (people/business/process) plus a deep spike; business sense can be learned, being the technical expert in the room is hard to teach |
| Great vs good | Good: can map the product and solve customer problems; great: relentlessly asks "why solve this problem, and can it flow back to benefit everyone" |

### Writing code is only about 20%

From Cognition's perspective: once models plus context engineering are good enough, **writing the code itself is largely solved**; the real leverage is in testing, reviewing, deploying, maintaining, and pointing agents at the highest-leverage work (rather than undirected token maxing). This doesn't contradict this piece's "roughly 50% glue + 50% policy alignment" — both are saying: **delivering value ≠ lines typed**.

---

## 11. Do this right after reading

- [ ] Use the SWE vs FDE table to compare your own work mix last week  
- [ ] List the three biggest gaps between the stack you know best and your target employer's / customer's stack  
- [ ] Write your own mission-flavored one-liner self-introduction (including the Delta)  
- [ ] Fill in the capability radar and pick this month's lowest axis  
- [ ] Answer in one sentence: did any field insight from last week become a product or configuration requirement?  
- [ ] Ask yourself: did last week have a moment of falling in love with form over function?  

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| Awesome FDE — Persona & Mission | Compiled into the repo | Chinese-language expansion |
| Palantir Dev vs Delta | https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87 | The Delta comparison |
| YouTube — the origins of the FDE at Palantir | https://www.youtube.com/watch?v=1OMHGsUZiqA | §9 product strategy |
| YouTube — SPC FDE panel | https://www.youtube.com/watch?v=hWuoH-ODDNc | §10 hiring traits |
| YouTube — Cognition on deployment engineering | https://www.youtube.com/watch?v=RVxym6mmIns | §10 T-shaped / share of coding |
| This article §7–8 | — | Original extension |
