<!-- en-source: docs/08-工具箱与清单/POC验收表.md sha256:38d0b7f6825531a9607dba170e35d3b6f8abe163f2cbac1d8c13946b28c433e2 -->
# POC acceptance checklist

Gate for **PoC → Pilot**. Fill-in version: [templates/poc-acceptance-checklist.md](../templates/poc-acceptance-form.md).  
For the theory, see [From POC to production](../02-delivery-methodology/poc-to-production.md).

---

## 1. Why you need an acceptance checklist

Without a gate, demo applause gets taken as "ready to roll out". The acceptance checklist turns "technically feasible" and "viable as a business pilot" into **checkable evidence** and leaves a written Go/No-Go record.

---

## 2. Minimum checklist items

| ID | Item | Pass criteria | Evidence example |
|----|----|----------|----------|
| P1 | Problem statement confirmed | Confirmed by sponsor email/minutes | Link |
| P2 | Target environment path | Not just a laptop; network/residency feasible | One-page topology |
| P3 | Security pre-review | Data-flow and permission sketches reviewed | Review minutes |
| P4 | Initial Eval | Reaches the agreed bar on the frozen set, or honestly reports a miss | Benchmark report |
| P5 | Pilot scope | Users × content × timebox in writing | One-page scope |
| P6 | Risks and mitigations | Top 3 have owners | Risk table |
| P7 | Owner | Named contact on the customer side | Name and role |
| P8 | Go/No-Go | Decision in writing | Decision memo |

If it hasn't passed, you may not claim "ready to roll out to everyone / to production".

---

## 3. How to run the Go/No-Go meeting (30 minutes)

1. Review the evidence item by item (15) — no link counts as Fail  
2. Discuss whether red-light items get a "conditional pass" (10)  
3. Record the decision and the condition deadlines (5)  

A conditional pass must state clearly what the condition is, who owns it and by when — otherwise there is effectively no gate.

---

## 4. Common pushback and how to answer

| Claim | Response |
|------|------|
| "Leadership saw the demo and loved it" | Demo ≠ P4 Eval; add the frozen set |
| "The environment will definitely be ready next week" | If P2 hasn't passed, stay at PoC; don't enter the Pilot |
| "Security is too slow" | Escalate to the sponsor; hand over the minimal provisioning checklist |
| "Launch first, write the docs later" | The gate exists precisely to prevent this; written No-Go or a narrower scope |

---

## 5. Do this right after reading

- [ ] Copy the fill-in version and run through it for your mock project  
- [ ] Mark the items with missing evidence in red and write a deadline for closing each gap  

## References and sources

This document is an original expansion of the checklist.
