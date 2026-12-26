<!-- en-source: docs/03-AI落地/架构决策树.md sha256:75f84decf518d7dd2f5a5092eb23d3f5db7926b28bf41e08ee46918be6013a72 -->
# Architecture decision tree

When a customer says "we want to add AI", use this decision tree to converge on a path such as **prompt-only / RAG / workflow tools / agent / fine-tuning**. The goal is a **choice you can explain**, not the one right answer.

---

## 1. The main decision tree

```mermaid
flowchart TD
  Start[Is the task mainly cognitive/language?]
  Start -->|No| NonLLM[Rules/RPA/traditional ML/process improvement]
  Start -->|Yes| Data{Needs external proprietary knowledge or real-time system state?}
  Data -->|No| Prompt[Prompt-only or classification/extraction]
  Data -->|Yes| Type{Static document knowledge vs system actions?}
  Type -->|Documents| RAG[RAG]
  Type -->|Actions| Write{Needs write operations or multiple steps?}
  Write -->|One-shot read-only tool| Tool[Prompt+Tool]
  Write -->|Multi-step or write| Risk{High-risk and irreversible?}
  Risk -->|Yes| WF[Fixed workflow+HITL]
  Risk -->|No| Agt[Constrained agent]
  RAG --> Quality{Prompt+RAG not enough and the pattern stable?}
  Quality -->|Yes| FT[Consider fine-tuning or a specialized model]
  Quality -->|No| Stay[Optimize retrieval and evals]
```

---

## 2. Option comparison table

| Option | Pros | Costs/risks | Typical signals |
|------|------|-----------|----------|
| No LLM | Controllable, cheap | Poor flexibility | Strong rules, structured input |
| Prompt-only | Fast | Prone to hallucination, no proprietary knowledge | Rewriting, classification, format conversion |
| RAG | Updatable knowledge, citable | Retrieval/permissions complexity | Policies, documents, wikis |
| Prompt + tools | Real data | Integration and permissions | Look up orders, check inventory |
| Fixed workflow | Controllable, auditable | Limited flexibility | The enterprise default |
| Autonomous agent | Flexible | Hard to control, hard to test | Exploration, few tools, reversible |
| Fine-tuning | Stable style/format/domain | Expensive, heavy data and governance | Massive labeled data, stable tasks |
| Self-hosted deployment | Residency and control | Ops and hardware costs | Strict compliance |

---

## 3. Detailed rules

### Choose RAG when...

- Answers must come from internal enterprise documents  
- Documents change and the knowledge must stay updatable  
- Citations and auditability are required  

### Choose tools when...

- The source of truth lives in business systems (not PDFs)  
- Actions are needed (create a ticket, change status)  

### Choose fine-tuning when... (later)

- You have exhausted prompt/RAG/workflow options  
- You have a stable input/output distribution and enough clean labels  
- You have continuous evaluation and rollback in place  
- Privacy is clear: whether the training data may be used  

### Choose self-hosting when...

- The contract requires data residency or forbids third-party models  
- Or latency/availability must be under your own control  

Many "we need self-hosting" demands actually pass review with just **RAG + a gateway + log controls** — clarify the requirement first.

---

## 4. Combined architecture (the common end state)

```text
User → workflow orchestration → (routing)
  ├─ Simple intent: small model / rules
  ├─ Knowledge question: RAG
  └─ Transactional question: tools + HITL
       ↓
     Output guardrails → write back to business systems
```

Drawing this kind of diagram in an interview comes across as more senior than "we would build an agent".

---

## 5. Exercises (choose on your own before reading the hint)

**Exercise 1**: support wants to change a user's plan automatically.  
Hint: high-risk write → workflow + HITL; start with read-only recommendations.

**Exercise 2**: Q&A over the HR handbook, updated quarterly.  
Hint: RAG; filter permissions by employee type.

**Exercise 3**: extract fields from invoice PDFs into an ERP.  
Hint: document understanding/extraction; validation rules for key fields; a chat agent is not necessarily needed.

**Exercise 4**: the company wants "the model to remember all of our past style".  
Hint: start with a style example library + prompts; fine-tuning comes later; mind data governance.

**Exercise 5**: open-domain chat for employee emotional support.  
Hint: strong guardrails and crisis referral; evaluate whether this should be built at all; extremely high privacy stakes.

---

## 6. One-page decision record template

```text
Use case:
Primary pattern:
Alternatives:
Why chosen (constraints/metrics/risks):
Why not the others:
Pilot slice:
Eval pass bar:
Review date:
```

---

## 7. Deterministic first, LLM for judgment

> Supplemented from the public OpenAI FDE supply chain demo narrative ([interview](https://www.youtube.com/watch?v=cBD7_R-Cizg)): tariff shock → orchestrate queries and simulations → **constraint tables (e.g. dual suppliers, lead times) are validated deterministically**, and the model only handles the parts that need nuanced judgment.

When choosing, ask one more question:

| Constraints that must hold 100% of the time | → rules / simulators / validators (do not trust the model's own judgment) |
| Parts that need trade-offs and narrative | → LLM + forced "show reasoning/evidence first" |
| How data gets to the model | → usually needs a light translation layer between "raw data ↔ business logic" (metrics/ontology/APIs), not just an MCP connector |

This matches "high-risk goes to workflow + HITL" in the main decision tree, except that "deterministic guardrails" is written up as a first-class citizen. The capability direction to bet on long term (same interview): the metadata/ontology translation layer — it saves FDE integration time and democratizes data access; be cautious in the short term about fragmented toolchains that "only do orchestration, or only labeling, or only guardrails" (enterprises want a single closed loop of accountability).

---

## 8. Do this right after reading

- [ ] Walk your target use case through the main decision tree  
- [ ] Write down your reasons for "not choosing an agent / not choosing fine-tuning"  
- [ ] List 3 constraints for this use case that "must hold deterministically"  
- [ ] If preparing for interviews: practice the one-page decision record until you can deliver it in 3 minutes  

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Main body of this note | — | Original decision framework |
| S03 / S05 | sources.md | Interview comparison of RAG vs fine-tuning and more |
| YouTube — OpenAI FDE interview | https://www.youtube.com/watch?v=cBD7_R-Cizg | §7 deterministic first / translation layer |
