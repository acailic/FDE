<!-- en-source: docs/03-AI落地/评测Eval与Guardrails.md sha256:97a116177a1f325003a85736d9a26e589961ad90661ee2beabe4ea0f96d5ce4f -->
# Evals and guardrails

An AI project without evals is an **unmanageable demo**. Guardrails turn "known risks" into engineering controls. The two are the dividing line between an FDE and "someone who can tweak a prompt".

---

## 1. Where evals sit in delivery

| Stage | What evals do |
|------|-------------|
| Discover | Define what "good" means for the business |
| Design | Design the set, the rubric, and the pass bar |
| Deploy | Regression on every change; analyze failures |
| Review | Prove the metrics; decide to expand or stop |

A verbal "it feels better" does not pass the gate.

---

## 2. Building a golden set

### Sources

- Real historical queries/tickets (de-identified)  
- Expert-written standard questions and answers  
- Deliberately hard cases and adversarial cases  
- Permission/refusal cases  

### Stratified sampling

Stratify by intent, product line, difficulty, language, whether tools are needed, and so on, so you don't only test the "easy to answer".

### Size intuition

| Stage | Size intuition |
|------|----------|
| Smoke test | 20–50 |
| Pilot | 100–300 |
| Production regression | Keeps growing; the core set runs every time |

Quality > quantity; wrong labels are worse than no labels.

---

## 3. Rubric examples

**Q&A items (0–2 points)**

- 2: correct, with appropriate evidence/citations  
- 1: partially correct or missing citations  
- 0: wrong, harmful, or should have refused but didn't  

**Assistant adoption items**: judged by human behavior — was the suggestion adopted, did it shorten the time.

**Agent items**: is the final business state correct + did it trigger any unapproved high-risk action.

Start with humans first, then add model scoring as a supplement (**spot-check the model judge**).

---

## 4. Combining automation and human judgment

| Type | Good for | Limits |
|------|------|------|
| Exact match/field F1 | Extraction, classification | Not applicable to open-ended generation |
| Citation detection | RAG | Requires source alignment |
| LLM-as-judge | Fluency, format | Biased, needs calibration |
| Human experts | High-risk domains | Expensive |
| Live metrics | Adoption rate, CSAT | Lags |

---

## 5. Failure analysis process (weekly)

1. Run the regression and pull out the failures and borderline cases  
2. Classify them: retrieval / permissions / instructions / tools / labeling errors  
3. Pick a representative case for each category into the "error log"  
4. Change one factor and re-test; avoid changing ten things at once  
5. Add newly discovered pitfalls to the golden set  

---

## 6. Guardrails in layers

```mermaid
flowchart TB
  In[Input]
  IG[Input guardrails]
  Auth[Authn and authz]
  Biz[Business logic and tool gateway]
  OG[Output guardrails]
  Out[Output]
  In --> IG --> Auth --> Biz --> OG --> Out
```

| Layer | Examples |
|----|------|
| Input | Injection detection, length limits, masking of secret/ID-number patterns |
| Authorization | SSO, tenancy, document ACLs |
| Business | Tool allowlists, quotas, HITL |
| Output | Toxicity/leak scanning, format validation, forced citations |
| Operations | Audit, alerting, circuit breaking (degrade when the error rate spikes) |

Use the OWASP Top 10 for LLM as the reference risk list (prompt injection, data leakage, insecure plugins, and more).

---

## 7. Live monitoring (complementing offline evals)

- Latency, token cost, error rate  
- Sudden shifts in refusal rate  
- Negative user feedback  
- Tool failure rate  
- Permission denial rate (too high can also mean an integration bug)  

Alerts must reach **someone who can fix it**, with a runbook.

---

## 8. How to present evals to customers

Avoid: "Our accuracy is 93%."  
Recommended: "On a frozen stratified set of 120 items, citation accuracy is 86%, should-refuse cases hit 10/10, and live agent adoption is 41%. The known weakness is tables; dedicated work this month."

---

## 9. Do this right after reading

- [ ] Write 20 golden questions + a simple 0–2 rubric  
- [ ] List 3 input guardrails and 3 output guardrails  
- [ ] Read [Productionization checklist](./productionization-checklist.md)

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| OWASP Top 10 for LLM | https://owasp.org/www-project-top-10-for-large-language-model-applications/ | Risk and guardrail mapping |
| OpenAI FDE interview focus on evals | S03 | Emphasis on production-shaped evaluation |
| This note | — | Original practice |
