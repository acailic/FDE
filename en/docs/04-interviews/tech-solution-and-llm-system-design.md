<!-- en-source: docs/04-面试通关/技术方案与LLM系统设计.md sha256:b8b8780b5c3e33b43c4b07d6c376902b20e42fc6f80eafb2dbc42b5d170be360 -->
# Technical solutions and LLM system design

This round tests: designing a system that is **deployable, evaluable, and operable** under customer constraints. The structure of your answer matters more than stacking buzzwords.

---

## 1. The standard answer structure (15–20 minutes)

| Time | Section | Content |
|------|------|------|
| 2 min | Clarify | Users, target metric, the cost of errors, data residency, whether HITL is possible |
| 3 min | Scope | What's in / what's out; the pilot slice |
| 5 min | Architecture | Component diagram: experience, orchestration, retrieval/tools, model, guardrails, observability |
| 3 min | Key design | Permissions, evals, graceful degradation, cost and latency |
| 2 min | Rollout | Shadow → assist → automatic; gates |
| 2 min | Risks and evolution | Top risks; when to fine-tune / expand |

Mantra: "Under assumption X I pick Y; if the assumption is wrong I switch to Z."

---

## 2. What you must draw on the whiteboard

```text
[user/business system] → [gateway auth] → [orchestration]
                      ↓
          [guardrails] [RAG/tools]
                      ↓
                   [model]
                      ↓
          [output guardrails/write-back]
                      ↓
          [logging · Eval · alerting]
```

Call out the **ACL enforcement point** and the **HITL point**.

---

## 3. High-frequency questions and how to answer them

### A. Enterprise knowledge-base assistant

- Clarify: who asks, the cost of a wrong answer, the document permission model  
- Main path: RAG + citations + refusal to answer  
- Hard points: ACLs, stale documents  
- Evals: a layered golden set + permission test cases  
- Rollout: a single-department assistant  

### B. Automated customer-support replies

- Default to arguing against "fully automated and customer-facing on day one"  
- Agent assistant / shadow mode  
- Write-back to the ticketing system; escalation paths  
- Metrics: suggestion acceptance rate, first-contact resolution rate, harmful-advice rate  

### C. Contract review

- Break down clause types; accountability stays with humans  
- Extraction + rules/reference templates + HITL  
- Data never leaves the domain  
- Evals: missed detections vs false positives, traded off by risk  

### D. SQL/analytics agent

- Confine to a subject domain; read-only replica  
- Enforce explanations and permissions  
- Approval for high-risk queries  
- Measure accuracy against golden questions  

### E. Multi-step transaction agent (refunds / plan changes)

- Fixed workflows first  
- Tiered tools + HITL  
- Audit trail  
- Red-team: prompt injection that tricks it into moving money  

### F. RAG vs fine-tuning

Walk the [Architecture decision tree](../03-ai-in-production/architecture-decision-tree.md): exhaust RAG/tools first; fine-tuning demands data, governance, and a rollback story.

### G. The "is it live?" question

Answer: an offline golden-set pass bar + online acceptance/error rates + operational readiness (observability, on-call, rollback) + a written gate.

---

## 4. Worked example: high-risk clause assistant for legal contracts (outline)

**Clarify**: lawyers do first review; missed detections are costly; contracts never leave the domain; HITL is possible.  

**Scope**: only NDAs/confidentiality and indemnification; no automatic rewriting for outbound sending.  

**Architecture**: local/private model or private link → parse the PDF → chunk the clauses → retrieve templates and past annotations → the model flags suspected high-risk clauses with citations → a lawyer confirms, and it writes back to the CLM.  

**Evals**: 200 labeled passages; missed-detection rate takes priority; a weekly error notebook.  

**Rollout**: shadow labeling → suggestions in the lawyer's inbox → then discuss widening the clause types.  

**Risks**: badly parsed tables, template versions, lawyer distrust → win adoption with explainable citations and speed.  

---

## 5. Lines that earn points (use them naturally)

- "The cost of an error sets the level of automation."  
- "Permissions are enforced at the retrieval layer, not in the prompt."  
- "No accuracy number without a frozen test set."  
- "Cost and P95 latency go into the design."  
- "What is reusable is the pattern, not this customer's if-else."  

---

## 6. Lines that lose points

- "Let's just get something up with an agent framework first."  
- "Accuracy is about 95%." (no eval set, no definition)  
- "We'll bolt security on later."  
- "Fine-tuning is definitely better."  

---

## 7. How to practice

1. One question a day, 15 minutes on the clock; talking it through without writing is fine  
2. Draw the architecture yourself, photograph it, and review which layer is missing  
3. Have a peer press you with follow-ups: permissions? evals? cost? failure?  

## References and sources

| Source | Link | Use in this page |
|------|------|----------|
| OpenAI / Anthropic interview emphasis | S03, S05 | Question types and grading intuition |
| Answer structure and worked example | — | Original |
