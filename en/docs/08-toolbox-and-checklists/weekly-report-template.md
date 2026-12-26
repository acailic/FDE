<!-- en-source: docs/08-工具箱与清单/周报模板.md sha256:ddb2c4fab6cbd412c8563e7bfb180a1b8b9adef5d6a889340949b2506adc5451 -->
# Weekly report template

Fill-in version: [templates/weekly-report.md](../templates/weekly-report.md).  
For the executive version, also use: [templates/executive-weekly-report-wes.md](../templates/executive-weekly-report-wes.md).  
For the principles, see [Customer communication and resistance handling](../02-delivery-methodology/customer-communication-and-resistance-handling.md).

---

## 1. What a weekly report is for

It is not a diary. It should:

1. Prove progress with **metrics and artifacts**  
2. Turn risks into **actionable asks** (who, by when, doing what)  
3. Drive decisions (expand scope / stop / ask for resources)  

Different recipients get different levels of detail: the frontline channel reads it for friction and tips; the sponsor reads it for metrics and decisions.

---

## 2. Structure (default for external reports)

| Section | What to write | Good example | Bad example |
|----|--------|--------|--------|
| 1. Metrics | Relative to a baseline | Adoption rate 22%→38% | "User feedback is good" |
| 2. Artifacts | Clickable links | Eval v3 report, PR, one-page design | "We held a lot of meetings" |
| 3. Risks and asks | Who must do what by when | Security's Zhang San to approve VPC exception ticket #12 by Friday | "Some network issues" |
| 4. Next week's focus | ≤3 items | Finish the permission penetration test | A wish list of 12 items |
| 5. Decisions needed | Write "none" if there are none | Turn on semi-automatic mode for low-risk templates? Options A/B | Buried in a paragraph |

---

## 3. Length and cadence

- Default is **half a page to one page**; link attachments separately  
- In the first two weeks of a pilot, short dailies + the weekly report are fine; once stable, biweekly works too  
- A red light must be escalated that same week — don't wait for "weekly report day"  

---

## 4. Anti-patterns

| Anti-pattern | Why it's harmful | Fix |
|--------|----------|------|
| Activity with no artifacts | Nothing can be accepted | Every progress item gets a link |
| Hiding red lights | Decision-makers are ambushed | Put the risks section first |
| Overlong, with no decisions | Wastes the sponsor's time | A separate section for decisions needed |
| Metric drift | Weeks cannot be compared | Freeze the pilot metrics |
| Blame-shifting tone | Destroys trust | Write systemic causes and options |

---

## 5. Example (abbreviated)

```text
Metrics: agent adoption rate 31% (target 30%); permission use case 10/10 Pass.
Artifacts: effective-time filtering is live in retrieval; training quick reference v2.
Risks: the campaign page still has 2 sources with no updated_at — the content team's Wang Wu must backfill the metadata by Wednesday.
Next week: roll out to the second team; run the regression set.
Decision: none.
```

---

## 6. Do this right after reading

- [ ] Use the template to write a weekly report for a mock project  
- [ ] Check whether it says "held meetings" with no links  

## References and sources

This document is an original expansion of the template guide.
