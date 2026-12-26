<!-- en-source: docs/templates/技术范围PRD.md sha256:ad1dbe39c5bc09e73b768d343951e5082408e895c5b5560a87a9c74bbd19b1b8 -->
# Technical scope document: [feature name]

> The engineering scope for the team, plus an externally shareable "what we do / don't do".  
> Companion to the [Problem statement](./problem-statement.md); the problem statement leans business, this document leans implementation boundaries.

---

## Metadata

| Field | Fill in |
|------|------|
| Project / feature name | |
| Version | |
| Author | |
| Reviewers (security / platform / customer engineering) | |
| Status | Draft / Reviewed / Frozen |

---

## 1. Goals and users

Enable **[user group]** to accomplish **[action]** via **[technical path]**.

- Link to the related problem statement:  
- Primary pattern (RAG / Agent / HITL / workflow):  

---

## 2. Definition of success (Eval)

Success is not "it runs" — it has to be measurable:

| Dimension | Metric | Pass line | Measurement method |
|------|------|--------|----------|
| Quality | | | Golden set n= |
| Latency | P95 end-to-end | | Target environment |
| Security | Unauthorized-access / leakage cases | 0 Fail | Red-team set |
| Adoption | | | Pilot period |

Known weaknesses (write them out honestly before go-live):

---

## 3. Architecture summary

```text
[user entry] → [identity] → [orchestration] → [retrieval/tools] → [model] → [guardrails] → [write-back]
```

- Key components and Owners:  
- Data residency and egress:  
- Secrets and secret management:  

---

## 4. Phased deployment

| Phase | Scope | Users | Exit criteria |
|------|------|------|----------|
| Phase 0 shadow | | | |
| Phase 1 MVP | | | |
| Phase 2 expansion | | | |

---

## 5. Explicitly out of scope

-  
-  
- (Example: legacy host integration deferred; open-domain chit-chat; automatic outbound sends)

---

## 6. Dependencies and assumptions

| Dependency | Owner | Consequence if delayed |
|------|-------|--------------|
| | | |

Assumptions (falsifiable):

---

## 7. Risks and open questions

| ID | Risk / question | Mitigation | Status |
|----|-----------|------|------|
| | | | |

---

## 8. Change control

- Changes to prompts / index / tool toggles require: Eval regression + who approves  
- After this document is Frozen, scope changes go through the [Decision memo](./decision-memo.md)  

---

## 9. Sign-off

| Role | Name | Date |
|------|------|------|
| FDE Lead | | |
| Customer technical Owner | | |
| Security (if needed) | | |
