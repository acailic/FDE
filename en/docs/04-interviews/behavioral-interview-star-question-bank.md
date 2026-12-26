<!-- en-source: docs/04-面试通关/行为面STAR题库.md sha256:c0465c931d4a18887de811d2f4dbf0edccfd92c10082cf8d912f9c344f1a6b78 -->
# Behavioral interview STAR question bank

The behavioral interview verifies **whether you have actually delivered results amid ambiguity, conflict, and failure**. Use STAR, but the FDE version stresses **judgment, pushback, metrics, and learning**.

---

## 1. STAR-FDE, upgraded

| Letter | What to write | The FDE addition |
|------|--------|----------|
| S | Situation | The customer/users, the constraints, the politics |
| T | Task | The boundary of your responsibility |
| A | Action | The key decisions **you** made (pushback included) |
| R | Result | Numbers; if it failed, the learning and what came next |

Add one more letter, **L (Learning)**: what pattern/documentation/product feedback you left behind.

Length: **2–3 minutes** per story; be ready for follow-ups that dig in for 10 minutes.

---

## 2. The 8 story types you must prepare

At least one per type (different angles on the same project are fine):

1. **Ownership**: you carried something end to end when nobody else owned it  
2. **Ambiguous requirements**: how you defined the problem and the success criteria  
3. **Conflict and pushback**: saying no to an unrealistic request while keeping the relationship  
4. **A failed deployment**: the production incident, the rollback, the communication  
5. **Driving across teams**: how you got the gate open when IT/security/the business blocked it  
6. **User adoption**: from "it runs" to "people actually use it"  
7. **Trade-offs**: speed vs quality vs safety  
8. **Teaching / leverage**: documentation, mentoring, reuse  

---

## 3. Question bank (in the interviewer's voice)

### Motivation and fit

- Why FDE instead of pure SWE?  
- Describe your most "forward-deployed" experience.  
- How do you feel about travel and living on-site?  

### Conflict and communication

- You disagree with a customer or colleague and you believe you are right — what then?  
- Sales or leadership over-commits. What do you do?  
- How do you explain technical risk to a non-technical executive?  

### Failure and resilience

- Tell me about a project that failed or fell short.  
- What was your role in a production incident?  
- What about when you receive harsh negative feedback?  

### Execution and judgment

- The deadline is impossible — how do you re-scope?  
- You have to move forward without enough data — how?  
- The hardest debugging you have ever done?  

### AI-specific

- How do you prove an AI feature is "good enough to ship"?  
- Have you handled a business risk caused by hallucinations?  
- When do you choose not to use GenAI?  

---

## 4. The story card template

```text
Title:
Type: ownership / pushback / failure / …
S:
T:
A (3 bullets, one of them a hard call):
R (numbers):
L (retrospective):
One sentence transferable to FDE:
```

---

## 5. A worked example (condensed)

**Question**: tell me about a time you pushed back on a requirement.  

**S**: the business demanded a fully automated outbound email assistant, live in two weeks.  
**T**: I owned the technical approach and the risk.  
**A**: wrote a one-page decision memo — fully automated vs agent-confirmed; showed the cost of a wrong send; proposed shadow mode + an acceptance-rate metric; pulled security into the review.  
**R**: shipped in confirmation mode; 38% acceptance after four weeks, zero incidents; low-risk templates went automatic only two months later.  
**L**: turned it into a "HITL for high-risk write operations" checklist item on the team's list.  

---

## 6. Delivery tips

- Favor "I" over "we" — don't blur where your responsibility starts  
- Conclusion first, details after  
- Credit others' contributions without dissolving your own decisions  
- In failure stories, don't shift blame; talk about the systemic fix  
- Don't rehearse until it sounds scripted; speak from the card keywords  

---

## 7. Do this right after reading

- [ ] Fill out story cards for all 8 types  
- [ ] Record each card once and cut the filler  
- [ ] Run follow-up drills on the "failure" and "pushback" cards  

## References and sources

| Source | Link | Use in this page |
|------|------|----------|
| Exponent / community behavioral-interview themes | S01, S05 | Survey of question types |
| STAR-FDE and the question bank | — | Original synthesis |
