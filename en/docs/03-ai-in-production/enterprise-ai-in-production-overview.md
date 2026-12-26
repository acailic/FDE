<!-- en-source: docs/03-AI落地/企业AI落地全景.md sha256:d48e9c4af26cbae90e42943cef52a2cc53ec4060a5cfc080479910e1f1328324 -->
# Enterprise AI in production overview

For readers who already have backend/full-stack experience: treat "adding an LLM" as a **constrained system design problem**, not a model beauty contest. This note answers: what to build, what not to build, and where to make the first cut.

---

## 1. The real goals of enterprise AI in production

Enterprises are not buying "something that chats"; they are buying improvement under constraints:

- Efficiency (duration, throughput)
- Quality (errors, consistency)
- Experience (waiting time, accessibility)
- Risk (compliance, fraud, security)
- Cost (labor, software, model bills)

An FDE must be able to map a use case to one of the categories above and define a **measurable metric**.

---

## 2. Use case map (by pattern)

| Pattern | Examples | Typical risks |
|------|------|----------|
| Retrieval Q&A / Copilot | Policies, products, code assistants | Stale knowledge, permission bypass |
| Document understanding | Contract, invoice, resume information extraction | Structuring errors, legal liability |
| Generation and rewriting | Emails, report drafts | Brand risk, leaks |
| Classification and routing | Ticket dispatch, risk tiering | Bias, drift |
| Agent workflows | Multi-step tool calling that completes tasks | Unauthorized actions, irreversible actions |
| Voice/multimodal | Quality inspection, field inspection | Privacy, environmental noise |

The same customer often wants several patterns at once — **a pilot picks exactly one primary pattern**.

---

## 3. When not to use an LLM (say no first)

Prefer rules, search, traditional ML, RPA, or improving the process itself when:

1. The problem already has stable rules and structured input (an LLM is overkill)
2. The computation must be strictly reproducible (pricing, settlement) — an LLM can help explain, but it must not keep the books
3. Errors are extremely costly, HITL is not possible, and a reliable eval cannot be built in the short term
4. The data cannot legally be used and there is no self-hosting path
5. The real bottleneck is organizational wrangling, not a cognitive task
6. The latency/cost budget is fundamentally incompatible with a generative approach

"Don't use an LLM" earns points in interviews and in the field alike — it shows judgment.

---

## 4. Layered production architecture (conceptual)

```mermaid
flowchart TB
  User[Users and business systems]
  Orch[Orchestration and workflows]
  Guard[Guardrails and permissions]
  RAG[Retrieval and tools]
  LLM[Model layer]
  Obs[Evals and observability]
  User --> Orch
  Orch --> Guard
  Guard --> RAG
  Guard --> LLM
  RAG --> LLM
  Orch --> Obs
  LLM --> Obs
```

| Layer | What you need to decide |
|----|----------------|
| Experience | Embed in the existing UI or a new entry point; assistant vs automated |
| Orchestration | Sync/async; state machine vs free-form agent |
| Guardrails | Input/output policies, permissions, refusals |
| Knowledge/tools | RAG, APIs, DB; whether write operations are allowed |
| Model | External API / self-hosted; division of labor between the main model and small models |
| Operations | Evals, logs, feedback, cost |

---

## 5. Decision order (recommended default sequence)

1. Is the **process and its metrics** clear?  
2. Are **permissions and data** solvable?  
3. Can **prompt + tools/RAG** get to usable?  
4. Do you need **workflow constraints** (less agent freedom)?  
5. Do you really need **fine-tuning**? (usually much later)  
6. Do you need **multi-agent**? (consider this last)

Decision details: [Architecture decision tree](./architecture-decision-tree.md)

---

## 6. Where to make the first cut (a two-week pilot recipe)

1. One user role + one task type  
2. One subset of knowledge or one set of tools  
3. A golden set of 50–200 items (including should-refuse cases)  
4. Human-in-the-loop on by default  
5. Measure adoption rate/time saved, not just a "model score"  
6. 30 minutes a day reviewing failure cases  

---

## 7. A common language with customer IT

Prepare a one-page explanation in "non-ML language":

- Where data flows in and out  
- Whether prompts and documents are persisted  
- How identity reaches the retrieval layer  
- Degraded behavior on failure (retrieval only / hand off to a human)  
- Vendors and subcontractors (model providers)  

---

## 8. Do this right after reading

- [ ] List 3 businesses you know well: build / don't build / build later
- [ ] For the "build" one, write the metrics and the non-goals
- [ ] Read [RAG practice essentials](./rag-practice-essentials.md) or [the decision tree](./architecture-decision-tree.md)

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| OpenAI / Anthropic documentation practice | S20, S21 | Production practice comparison |
| OWASP LLM Top 10 | S23 | Risk awareness |
| This note | — | Original overview |
