<!-- en-source: docs/04-面试通关/面试全景与公司对照.md sha256:e4380c66aaf41d5c6e97d0020cadf356190a7b07ee67c6f2f49af90a457fea18 -->
# Interview overview and company comparison

The FDE interview is not the standard backend LeetCode pipeline; it is a combination of **engineering skill × decomposition × customer judgment × (often) AI productionization**. This page helps you allocate prep time by target company.

> Rounds vary by team and by year — **the recruiter's email is the source of truth**. What follows is a composite picture from public reporting and community information (roughly 2025–2026).

---

## 1. The general picture

```mermaid
flowchart LR
  R[Recruiter]
  T[Technical or take-home]
  L[Multi-round loop]
  H[Hiring Manager]
  R --> T --> L --> H
```

| Round type | What it tests | What you must show |
|----------|--------|----------|
| Recruiter | Motivation, appetite for the front line, communication | A clear story: why FDE |
| Coding | Practical engineering | Correct, readable, communicative |
| Decomposition | Decomposing ambiguous problems | Users / metrics / hard points / next steps |
| Learning | An unfamiliar codebase | Becoming useful fast |
| System / LLM Design | The solution | Constraints, evals, rollout |
| Take-home | The artifact + a demo | Production-grade completeness |
| Behavioral | Ownership and conflict | STAR + results |
| HM / Values | Fit | Honesty, mission, judgment |

---

## 2. Company comparison table

| Dimension | Palantir FDSE | OpenAI FDE | Anthropic Applied AI | Platform vendors (e.g. Databricks) | Domestic (China) applied-AI delivery |
|------|---------------|------------|----------------------|-------------------------|------------------|
| Coding intensity | High | Medium (applied-leaning) | Medium | Medium-high | Medium (deep project questioning) |
| Decomposition | Critical | Important | Important | Medium | Shows up as project follow-up questions |
| Take-home | Rarely the main line | Common | Possible | Team-dependent | Common assignments / case studies |
| LLM deep-dives | Team-dependent | Very deep | Very deep (safety/evals) | Platform + AI | Implementation and private deployment |
| Learning round | Common | Rarely reported | Rarely reported | Team-dependent | Rare |
| Behavioral / values | High | High | Very high | High | High (stability and customer focus) |

Close-reading notes on the sources are at the end of this page; the detailed pages:

- [Interview practice drill system](./interview-practice-drill-system.md) (hands-on drills: the coding / take-home / decomposition exercise sets + an AI interviewer)
- [Decomposition](./decomposition-interview.md)
- [LLM system design](./tech-solution-and-llm-system-design.md)  
- [Coding and Learning](./coding-and-learning-rounds.md)  
- [Take-home](./take-home-and-demo.md)  
- [STAR](./behavioral-interview-star-question-bank.md)  

---

## 3. Palantir-oriented prep weights (example)

| Time share | Content |
|----------|------|
| 30% | Spoken decomposition (timed, resilient to interruptions) |
| 30% | Practical coding (including graphs / data manipulation, SQL) |
| 20% | Learning: 1h to read an unfamiliar library and extend it |
| 20% | Behavioral and motivation |

---

## 4. OpenAI-oriented prep weights (example)

| Time share | Content |
|----------|------|
| 35% | A take-home-grade project: evals + safety + cost + rollout + demo |
| 25% | Deep-dive Q&A on RAG / agents / evals |
| 20% | Solution design (customer scenario) |
| 20% | Behavioral and why FDE |

---

## 5. Anthropic-oriented prep weights (example)

| Time share | Content |
|----------|------|
| 30% | LLM system design (safety, HITL, auditability) |
| 25% | Evals and failure-analysis stories |
| 20% | Coding (solid is enough) |
| 25% | Values, pushback, mission alignment |

---

## 6. The recruiter call: the standard question bank

Prepare a 90-second version of:

1. Self-introduction (background → customer/results experience → why FDE)  
2. Why this company (the product + the forward-deployed model + your fit)  
3. Whether you can travel / be on-site  
4. Salary range (per your own strategy)  
5. A preview of the deep dive into your latest project (leave a hook)  

---

## 7. Common reasons candidates are rejected (composite of public views)

- Piling up features right away, without defining users and metrics  
- Demo thinking: no evals, no permissions, no cost  
- Unable to push back, only able to say yes  
- Poor communication while coding, or unable to read other people's code  
- Motivation is "just wanting to touch models" rather than delivering outcomes  

---

## 8. Do this right after reading

- [ ] Pick 1 primary target type and allocate next week's time per the tables above  
- [ ] Write a 90-second self-introduction and record it  
- [ ] Move on to [The Decomposition interview](./decomposition-interview.md)

## References and sources

| Source | Link | Use in this page |
|------|------|----------|
| Exponent FDE 2026 Guide | https://www.tryexponent.com/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde | Multi-company overview |
| The Forward Deployed — Palantir | https://www.theforwarddeployed.io/interviews/palantir | Close-reading notes on the rounds |
| The Forward Deployed — OpenAI | https://www.theforwarddeployed.io/interviews/openai | Take-home / deep-dive notes |
| Reddit — Anthropic FDE | https://www.reddit.com/r/OfferEngineering/comments/1uc8ocr/anthropic_forward_deployed_engineer_fde_interview/ | Applied AI emphasis |
