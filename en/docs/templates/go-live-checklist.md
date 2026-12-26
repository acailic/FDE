<!-- en-source: docs/templates/Go-Live检查表.md sha256:fcf104cd1a750bd650a02e4152e054a0441e4acf0ff33390e67c7885a5f6331c -->
# Go-Live checklist (fill-in version)

> Check items off in the meeting; for the details see [Productionization checklist](../03-ai-in-production/productionization-checklist.md) and [Production go-live checklist](../08-toolbox-and-checklists/production-go-live-checklist.md).

- **Project:**  
- **Target go-live window:**  
- **On-call / escalation path:**  
- **Meeting date:**  

---

## Reliability and operations

| Item | Pass? | Evidence link | Notes |
|----|-------|----------|------|
| Degradation path | | | |
| Rollback drill (with timing) | | | |
| Monitoring alerts → human | | | |
| Runbook ≥5 entries | | | |
| Rate limiting and quotas | | | |

---

## Security and compliance

| Item | Pass? | Evidence link | Notes |
|----|-------|----------|------|
| SSO / identity | | | |
| ACL enforcement (retrieval + tools) | | | |
| Secret management | | | |
| PII / residency / egress | | | |
| Audit logs | | | |
| Red-team / injection cases | | | |

---

## Quality

| Item | Pass? | Evidence link | Notes |
|----|-------|----------|------|
| Eval pass threshold | | | |
| Known limitations visible to users | | | |
| High-risk HITL | | | |

---

## Adoption and support

| Item | Pass? | Evidence link | Notes |
|----|-------|----------|------|
| Training completed | | | |
| Support channel | | | |
| Customer Owner named | | | |
| Communication talking points | | | |

---

## Open conditions (required for a conditional Go)

| Condition | Owner | Due | If not done |
|------|-------|------|----------|
| | | | Rollback / rate limiting / delay |

---

## Final decision

- [ ] Go  
- [ ] Conditional Go  
- [ ] No-Go  

**Decision maker:**  
**Record link:**  
**Day-14 post-launch Review booked:**  
