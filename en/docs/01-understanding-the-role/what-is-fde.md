<!-- en-source: docs/01-角色认知/什么是FDE.md sha256:d6b00968aac04706601a19ee6954d20275ec247e389c0c9bad36dbb9602a9de2 -->
# What is an FDE

**FDE (Forward Deployed Engineer)** is a role that works "on-site with the customer (or deeply embedded in the customer's team), using engineering to turn product and model capabilities into business outcomes that actually run."

In the AI era, typical FDE work is not "hooking a chatbot up to the company website" but: understand the real workflow and constraints → design a solution that can be evaluated → implement it within the customer's data and permission systems → feed field learnings back into the product.

The value of an FDE lies in helping customers articulate their own problems; in many cases, what the customer initially asks for is not the problem they ultimately need solved. FDE traits: stay close, understand thoroughly, and dare to push back on the customer. A customer says “build me a chatbot”; an ordinary vendor goes off and builds a chatbot, while a good FDE first asks “what problem are you trying to solve” — and may then discover that what the customer actually wants is a system that processes expense reports automatically, not a chatbot at all.

---

## 1. One-sentence and three-sentence definitions

**One sentence**: an FDE is a full-stack problem solver on the customer's side — writing code, defining the problem, and owning the go-live outcome.

**Three sentences**:

1. **Outcomes, not tickets**: success is measured by business metrics (turnaround time, accuracy, cost, adoption), not by "the API integration works."
2. **Innovating within constraints**: data sovereignty, compliance, legacy systems, and organizational politics are all part of the problem.
3. **Translating in both directions**: turning the customer's language into a technical solution, and technical limitations into options the customer can decide on.

---

## 2. A typical day (composite portrait)

The following is a composite schedule for an "on-site / semi-embedded" engagement, to build intuition (for how companies differ, see [the company landscape](./company-map-and-role-differences.md)):

| Time | What you might be doing |
|------|----------------|
| Morning | Align on this week's success criteria with the customer's business owner; review last night's eval and error logs |
| Late morning | Adjust retrieval strategy or the permission middleware; work through SSO / network allowlists with the customer's IT |
| Lunch | Quick sync with internal product colleagues: platform capabilities the field needs |
| Afternoon | Usability observation sessions with Workshop users; catching wrong prompt or process assumptions |
| Evening | Write a decision memo (scope changes, risks, next steps); prepare tomorrow's demo |

**You rarely spend a whole week writing a single internal ticket**; you keep switching between "code, meetings, docs, evals."

---

## 3. What an FDE does and does not do

### Does

- Problem definition and scope control under vague requirements
- Data exploration, integration, and the design of permission and security boundaries
- Engineering and change management across POC → pilot → production
- Evals, monitoring, cost and latency governance
- User training, runbooks, handoff
- Distilling reusable patterns back into the product / solutions library

### Usually does not (or should not be the main job)

- Pure presales slide decks and commercial negotiation (can support an SE, but not replace one)
- Spending the long term only on platform infrastructure unrelated to customers (that is core SWE work)
- A "strategic consulting report pipeline" with no engineering behind it
- Verbal guarantees about metrics that cannot be verified

---

## 4. Comparison with related roles

| Dimension | FDE | SWE (product development) | SE (presales) | SA (architect) | Consultant |
|------|-----|-----------------|------------|--------------|-----------------|
| Primary arena | Customer environment + product feedback | The product codebase | The sales cycle | Architecture and integration blueprints | Advice and change |
| Success criteria | Customer outcomes + reusability | Product metrics / stability | Won deals / technical endorsement | The architecture gets adopted | Reports and workshops |
| Code depth | Medium-high; must deliver independently | High | Low–medium (demos) | Medium (mostly design) | Low–medium |
| Customer time | Very high | Low | High (presales) | Medium | High |
| Ambiguous problems | A core skill | Yes, absorbed by PMs | Yes, but skewed toward pitching solutions | Yes | Yes |
| Relationship to the product | Strong feedback loop | You are the product | Indirect | Indirect | Weak |

**For career changers**: when a strong backend engineer moves to FDE, the gap is usually in "customer discovery, scope control, evals, and driving the organization," not in "whether you can write a service."

---

## 5. What makes an AI-FDE different

Compared with a classic "platform / data FDE," an AI-FDE additionally needs to:

1. **Manage uncertainty**: models will be wrong; the system must be testable, degradable, and auditable
2. **Build an eval culture**: without a golden set, no claims that "it works well"
3. **Watch safety and misuse**: prompt injection, data leakage, unauthorized tool calls
4. **Watch cost and latency**: token and retrieval costs can kill the ROI outright
5. **Design the human-in-the-loop flow**: which steps must be HITL

For details, see [AI in production](../03-ai-in-production/enterprise-ai-in-production-overview.md).

---

## 6. How your value is measured (you will be asked after joining)

- **Business**: shorter cycle times, accuracy, human minutes, revenue / risk metrics
- **Adoption**: weekly active users, task completion rate, CSAT
- **Engineering**: incident rate, number of P1s, permission holes, unit cost
- **Leverage**: whether the work distilled into a replicable solution; whether it influenced the product roadmap

For interviews, prepare at least **one** story with quantified results (see [behavioral interviews and STAR](../04-interviews/behavioral-interview-star-question-bank.md)).

---

## 7. Mini case: the same request, how different roles react

**The customer says**: "We want to build a contract review AI."

| Role | First reaction |
|------|----------|
| Pure SWE | "Which model? How do we handle the queue?" |
| SE | "Book a demo first, and put together competitor comparison slides." |
| FDE | "Who reviews the contracts? What does a missed review cost? What is the current SOP? Can the data leave the domain? Which slice can prove value within a week?" |

The FDE breaks "contract review" into verifiable sub-problems (clause extraction? risk classification? comparison against templates?) and starts with a **narrow but real** pilot.

---

## 8. When an organization actually "needs" an FDE (not as a fad)

> Added from a close reading of the [FDE 101 talk](https://www.youtube.com/watch?v=KwhgfwOSToQ) (Kevin; Anthropic Applied AI / formerly Palantir, Rippling). It complements the "individual career change" perspective above — this section asks whether the **company should build this team at all**.

Customers often buy **outcomes**, not a platform manual. If the product is deeply technical and the buyer is not, throwing software over the wall and letting the customer self-teach means the tax of training and self-building will strangle adoption.

| | Technical buyer | Non-technical buyer |
|--|----------|------------|
| **Technical product** (requires development / integration) | DevRel / docs are often enough | **Classic FDE territory** |
| **Configurable SaaS** | — | Traditional sales + implementation is usually enough |

Build an FDE team seriously **only** when you must sell a technically complex product to a non-technical buyer. Side paths: for technical go-to-market use DevRel; for standard SaaS use SLG.

**FDE ≠ dev shop:** sustainable FDE work assembles on top of **shared platform primitives**, never writing from scratch for each customer; otherwise maintenance eats the gross margin. One more question before building the team: do we have (or are we willing to invest in) a platform?

**Where changes belong:** what is unique to that one customer → the customer's side; what can be abstracted repeatedly → flows back into the product. One-line portrait: someone you would hire as an SWE and also trust to stand in front of the customer.

In the AI era many products have become agentic and highly customizable, and customers find it harder to understand "what exactly are you selling" — this raises the demand for embedded delivery, but it still does not mean everyone should hire FDEs.

---

## 9. Why stronger models make the FDE more important, not less

> Added from the [South Park Commons FDE panel](https://www.youtube.com/watch?v=hWuoH-ODDNc) (RAMP / Nominal / Dataland / OpenAI) and the [Sierra agent engineering talk](https://www.youtube.com/watch?v=Byv311hdoHE).

Stronger models do not automatically convert into enterprise value. The mechanisms that keep coming up in public discussions:

| Mechanism | Meaning |
|------|------|
| Heterogeneous problems | B2B "jobs to be done" come in orders of magnitude more shapes than standard SaaS; labor capital far exceeds software capital |
| The unlock is use-case understanding | Once models are good enough, the bottleneck becomes "understanding the workflow like an insider + embedding frontier models into it" |
| Falling pipeline costs | Strong coding models shorten glue-code time, so FDEs can take on harder problems closer to the business value chain |
| Blurring role boundaries | Once code gets cheaper, product engineering, agent engineering, and customer engineering converge on "owning customer outcomes" |

**One sentence**: models solve "can it be written"; the FDE solves "what should be written, writing it until it works within the constraints, and being able to prove it."

Sierra speaker Natalie Mirror puts it sharply: **"the FDE does not exist"** — the title is used to describe so many things that it has almost lost a unified definition; but **the one continuity is: owning customer outcomes**. Her closing line: "Forward deployed engineering is dead. Long live forward deployed engineering." — the term can die; the responsibility model lives on.

Another interesting question to ask yourself: **"which vintage of FDE are you?"** (like a wine vintage) — DevOps, data integration, ontology modeling, decision write-back, customer enablement... the main work differs by era, and the total workload tends to **grow** as platforms mature, not disappear. For the historical context, see [the company landscape, §11](./company-map-and-role-differences.md).

---

## 10. Do this right after reading

- [ ] Write a 200-word definition of the FDE in your own words
- [ ] List the episode from your past projects that was "most like FDE work"
- [ ] Use the §8 matrix to judge whether your target employer is really in the "non-technical buyer × technical product" quadrant
- [ ] Explain in one sentence: now that models are stronger, where the "unlock" still is for the customers you serve
- [ ] Keep reading [Company map and role differences](./company-map-and-role-differences.md)

## References and sources

| Source | Link | How this article uses it |
|------|------|----------|
| Exponent FDE Interview Guide 2026 | https://www.tryexponent.com/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde | Survey of role positioning and company context |
| Palantir Careers | https://www.palantir.com/careers/ | Cross-check against Palantir's public Forward Deployed positioning |
| YouTube — FDE 101 (Kevin) | https://www.youtube.com/watch?v=KwhgfwOSToQ | §8 when you need one / platform primitives |
| YouTube — SPC FDE panel | https://www.youtube.com/watch?v=hWuoH-ODDNc | §9 stronger models make FDEs more important |
| YouTube — Sierra / Natalie Mirror | https://www.youtube.com/watch?v=Byv311hdoHE | §9 "the FDE does not exist" and the continuity of responsibility |
| The rest of this article | — | Original synthesis |
