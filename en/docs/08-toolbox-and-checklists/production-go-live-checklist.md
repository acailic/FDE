<!-- en-source: docs/08-工具箱与清单/生产Go-Live清单.md sha256:88a75c8dce5a546254588260c74328a41bb31748080e894dae9da29316ab8f9c -->
# Production go-live checklist

For **Pilot → Production**. Fill-in version: [templates/go-live-checklist.md](../../../docs/templates/Go-Live检查表.md).  
For detailed engineering items, see the [Productionization checklist](../03-ai-in-production/productionization-checklist.md); for change and training, see [Change management](../05-skill-building/change-management-and-training-design.md).

---

## 1. Summary gate (for the meeting)

### Reliability and operations

- [ ] Degradation and rollback have been rehearsed (note the time and the result)  
- [ ] Dashboards and alerts point to a real on-call person  
- [ ] The runbook has been handed to the customer and can be opened  

### Security

- [ ] SSO/ACL enforcement verified (including cross-user use cases)  
- [ ] Secrets and PII policies ready  
- [ ] Audit logs queryable  

### Quality

- [ ] Eval regression passes the bar (report link attached)  
- [ ] Known limitations visible to users (UI or docs)  

### Adoption

- [ ] Training complete, materials available  
- [ ] Support channels and escalation paths clear  
- [ ] Customer-side owner named  

### Decision

- [ ] Go / Conditional Go / No-Go recorded in writing  

---

## 2. How to write an effective "conditional Go"

```text
Condition: complete X
Owner: Y
At the latest: date
Not done by the deadline: automatic downgrade to No-Go / stay at Pilot
```

A condition with no deadline = permanent gray-zone production.

---

## 3. Go-live day and the 72 hours after

| Time | Action |
|------|------|
| Go-live day | Release inside the change window; verify the main path; announce the boundaries |
| 24h | Watch error rate/cost/negative feedback; hotfix or roll back |
| 72h | Short review: was the gate misjudged; fill the gaps in the runbook |

---

## 4. Division of labor with the productionization checklist

| Document | Purpose |
|------|------|
| This go-live checklist | Ticked in the gate meeting; keeps the decision on record |
| [Productionization checklist](../03-ai-in-production/productionization-checklist.md) | Engineering details (observability, cost, guardrails, etc.) |

Suggestion: have the engineering side tick the details off in advance; the meeting only reviews the summary and red lights.

---

## 5. Red-light wording for the meeting

| Red light | What to say |
|------|----------|
| Eval misses the bar | "Recommend No-Go or a narrower scope; forcing it through will destroy trust" |
| Rollback not rehearsed | "Conditional Go: finish the drill within 48h, otherwise it automatically reverts" |
| Owner not named | "No customer owner, no production support" |
| Security approval pending | "Stay at Pilot; run the minimal provisioning checklist in parallel" |

---

## 6. Do this right after reading

- [ ] Copy the fill-in version and mark your project's current red lights  
- [ ] Write a "rollback drill" plan (even if only on a fake environment)  
- [ ] Pre-draft an expiry line for a conditional Go  

## References and sources

This document is an original expansion of the checklist.
