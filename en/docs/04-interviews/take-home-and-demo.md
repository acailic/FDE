<!-- en-source: docs/04-面试通关/Take-home与演示.md sha256:01c5a24ebe010b20fe91c58bce807c4e7de4010471adcdbb2279164f21b186c2 -->
# Take-home and demo

Some AI companies (OpenAI FDE among them, per public reports) screen candidates with a **take-home plus a recorded or live presentation**. Scoring tends to favor "production shape" over showing off.

Related: [OpenAI digest](../../../docs/07-外文精读/04-OpenAI-FDE面试指南.md), [evaluations](../03-ai-in-production/eval-and-guardrails.md), [the beginner project week](../05-skill-building/beginner-programming-catch-up-map.md) — week 4 works as a starting point.

---

## 1. What they are looking for

| Dimension | Strong | Weak |
|------|----|----|
| Problem definition | README states the users and the goal clearly | Code only, no context |
| Feature completeness | The main path runs | A pile of half-finished pieces |
| Eval | A test set and an interpretation of the results | "I think it's fine" |
| Safety boundary | Permissions/keys/data explained | Plaintext keys, no boundary |
| Cost and latency | Measured or estimated | Ignored |
| Rollout | A phased plan | "straight to production" |
| Demo | Presented as if to a customer | Shown off as if to programmers |
| Defending decisions | Can name the rejected alternatives | "because the tutorial did it this way" |

---

## 2. Recommended project shapes (pick one and go deep)

1. **A document-QA RAG with permissions explained** (local folder or demo ACL)  
2. **A small agent with HITL** (draft tickets, submit after confirmation)  
3. **An eval tool**: run regressions on a task and produce a failure report  

Better small and complete than big and hollow. Bonus points: deliberately show a refusal/failure plus how you caught it.

---

## 3. Suggested README outline

```text
# Project name
## Users and problem
## Non-goals
## Quick start
## Architecture (including permission points)
## Eval (how to run it, scores, known failures)
## Safety and data boundary
## Cost and latency
## Rollout recommendation
## Demo script time codes
```

---

## 4. Deliverables checklist

- [ ] Runs within 5 minutes (a container or one-shot script is better)  
- [ ] `.env.example`, no real keys; `.gitignore` correct  
- [ ] A short architecture note (1 page)  
- [ ] Eval: data path + metric + known failures  
- [ ] Safety and limitations section  
- [ ] Cost/latency notes (even if just an estimate table)  
- [ ] Rollout: shadow → pilot → expand  
- [ ] Demo script + a privately pre-recorded version  

---

## 5. Demo script (5–8 minutes)

| Segment | Length | Content |
|----|------|------|
| 1 | 30s | Scenario and users |
| 2 | 30s | Constraints (data, risk) |
| 3 | 2–3min | The successful main path (operating it, not reading code aloud) |
| 4 | 1min | **Deliberate failure/refusal** |
| 5 | 1min | Eval results |
| 6 | 1min | If it goes live: next steps and risks |
| 7 | 30s | The question asking for the feedback you want |

Assume the audience is the **customer's technical lead**, not competition judges.

---

## 6. Recording and live presentation

- Resolution, microphone, enlarged fonts  
- Windows opened in advance; notifications off  
- Rehearse the failure path at least twice  
- Control the length; if you run over, cut feature demos first, never the eval  
- The deep dive will press on every decision — keep a list of "rejected alternatives" on hand  

---

## 7. Timebox (a ~5-hour assignment)

| Hours | Focus |
|------|------|
| 0–0.5 | Problem statement and non-goals |
| 0.5–2.5 | Main path |
| 2.5–3.5 | Eval + failure cases |
| 3.5–4.5 | Safety, README, rollout |
| 4.5–5 | Rehearse the demo |

If you run over, cut features — **never the eval or the README**.

If you have more time (a weekend project): add a permissions demo with users A/B, and add simple observability logging.

---

## 8. Common failures and self-checks

| Failure | Self-check |
|------|------|
| Only runs on your laptop | Follow the README on another machine |
| Keys committed to Git | Search for keys with `git log -p`; rotate them |
| Only cherry-picked happy cases | Fix a failure case into the demo script |
| No license / pasted code of unclear origin | Note dependencies and licenses |
| Metrics without definitions | State what n is and what the rubric is |

---

## 9. High-frequency defense questions (prepare 30-second answers)

1. Why not fine-tune?  
2. How are permissions enforced?  
3. How do you know there are no hallucinations?  
4. What happens to cost at 10x the traffic?  
5. The customer says full automation next week — what do you say?  

---

## 10. Weekend-level end-to-end exercise: adding an AI assistant to an e-commerce site

> Adapted from the public tutorial [Juice Shop + AI assistant](https://www.youtube.com/watch?v=miHREcaScRY) (Abhishek). Use an open-source store such as OWASP Juice Shop; the goal is a **demoable FDE lifecycle**, not a production solution.

### Suggested scope (against the scoring table)

| Item | Do | Deliberately skip (non-goals) |
|----|----|--------------------|
| Requirements | Answerable: prices/stock/reviews; not answerable: future prices, internal feedback | Fully automated ordering/refunds |
| Implementation | Python + FastAPI `/ask` + guardrails | Rewriting the whole e-commerce backend |
| RAG | Product docs → embeddings → Chroma (or similar) | Fine-tuning from the start |
| Frontend | A small bottom-right widget calling the API | Pixel-perfect redesign |
| Deployment | A local Docker Compose stack | Multi-cluster K8s from day one |
| Proof | README + 3 success cases + 1 refusal case + cost records | "feels pretty accurate" |

### Lifecycle checklist (doubles as a take-home README outline)

1. Requirements gathering (1–2 day boxes)  
2. Model/tool selection (routing can save cost)  
3. Assistant implementation + guardrails  
4. RAG (usually the hardest)  
5. Frontend integration  
6. Local acceptance with Docker  
7. Observability hook reserved (designing the log fields is enough)  
8. Handoff documentation  

**Reminder:** FDE ≠ full-stack showing off; language-agnostic and API-decoupled is enough. Put the story of moving keys into Vault/Secret Manager in the README under "next steps in production".

---

## 11. Do this right after reading

- [ ] Pick a project shape and open a repo  
- [ ] **Write the** README problem statement **before** writing code  
- [ ] Record a private demo and self-score it against the table at the top  
- [ ] Optional: build a sub-dollar-cost RAG assistant per §10  

## References and sources

| Source | Link | How this page uses it |
|------|------|----------|
| The Forward Deployed — OpenAI | https://www.theforwarddeployed.io/interviews/openai | Scoring dimensions |
| YouTube — Juice Shop FDE in practice | https://www.youtube.com/watch?v=miHREcaScRY | §10 end-to-end exercise |
| This page | — | Original extension |
