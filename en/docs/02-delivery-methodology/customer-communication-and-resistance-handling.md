<!-- en-source: docs/02-交付方法论/客户沟通与阻力处理.md sha256:ab506e1c09514847d4da92fdc288538ebeaa71dad3da43ffa44c59de725cc684 -->
# Customer communication and resistance handling

A large part of an FDE's leverage is **communication quality**: the same technical reality can be delivered as "no", or as "there are three paths, I recommend this one, because...". This note gives structures and phrasings you can rehearse directly.

---

## 1. Communication tiers and cadence

| Audience | What you provide | Suggested cadence |
|------|------------|----------|
| Frontline users | Listening, usability, fast fixes | High density during the pilot |
| Champion | Progress, blockers, items that need their push | Weekly |
| Sponsor | Decision options, risks, metrics | Biweekly or at milestones |
| IT/security | Exact data flows, permissions, change windows | As needed + communicate early |
| Internal product | Field patterns and requirements | Regular syncs |

Template: [Weekly report template](../08-toolbox-and-checklists/weekly-report-template.md)

---

## 2. The decision memo (one page)

When there is disagreement, don't rely on meeting memory alone:

```text
Title:
Background (3-5 lines):
The question that needs a decision:
Options A/B/C (for each: description, pros and cons, cost/risk, timing):
Recommendation:
Who decides, and by when:
Default consequence if no decision:
```

This is also high-scoring material for the behavioral interview ("how I drove a decision").

---

## 3. Pushing back politely but firmly

### Principles

- Push back on **scope/approach**, not on people
- Align on the goal first, then discuss constraints
- Always offer an alternative path (even if it is "phased")
- Hand the decision back to the person with the authority, and document it

### Phrasing skeleton

1. **Restate the goal**: "We all want to cut first-review time."
2. **State the constraint reality**: "The current contract keeps data in-domain, and there is no labeled set."
3. **What happens if we force it**: "A two-week fully automatic go-live creates unauditable misjudgment risk."
4. **Options**: "A: shadow assistant for 4 weeks; B: outsource labeling, then automate; C: narrow to NDA clauses."
5. **Recommendation + ask for the decision**.

### Example

> "We can do fully automated replies, but I can't recommend it without an evaluation and an escalation path. If you must commit to a public date, I suggest committing to an 'agent-assist pilot' rather than 'unmanned support' — otherwise the risk is a brand and compliance incident. Which external message would you like to go with? I can help draft one."

---

## 4. Demo vs production: managing expectations

| What a demo can say | What must be said alongside it |
|-------------|------------|
| The technical path works | The scope of data used |
| Timing on the optimistic path | Dependencies (permissions, labeling, IT) |
| Potential value | Assumptions not yet validated |

**Forbidden**: presenting a carefully chosen 3 questions as the overall accuracy rate.

Suggested demo structure: scenario → real constraints → live operation → failure examples → next-step gate.

---

## 5. Handling typical resistance

| Resistance | Likely cause | Strategy |
|------|----------|------|
| "Build it first, look at metrics later" | Dodging accountability | Hold the gates; narrow to a measurable slice |
| IT stalling | Risk/bandwidth | Give a minimal enablement checklist; escalate to the sponsor |
| Users don't use it | Workflow mismatch | Observe on-site; embed in existing tools |
| Security rejects across the board | Information asymmetry | Provide the architecture diagram, data classification, comparable cases |
| Scope explosion | Anxiety about success | Time-boxing + a non-goals list |
| Internal credit-grabbing/blame-shifting | Organizational politics | Written RACI roles; focus on facts, not people |

---

## 6. How to run the weekly meeting (30 minutes)

1. Metrics (5 min)  
2. Done and risks (10 min)  
3. Decisions needed (10 min)  
4. Focus for next week (5 min)  

If a meeting has no decisions, replace it with an async weekly report.

---

## 7. Remote vs on-site

- On-site: schedule more "shadowing real work" rather than more meetings
- Remote: raise the written density; record short video demos
- Time zones: agree on "decision windows" to avoid overnight blocking

---

## 8. Rehearsal prompts (practice with a colleague)

1. The sponsor wants fully automated email sending opened to everyone next week  
2. Security rejects all external LLMs while the business demands generative capability  
3. The champion goes on vacation and the project loses momentum  
4. Sales promises the customer a feature you never agreed to  

Write a 5-line decision memo for each.

---

## 9. Minimal structure for emails and meeting notes

```text
Purpose (1 sentence)
Facts (bullets)
Options A/B (with pros and cons)
Recommendation and the decision needed
Deadline and the default if no decision
```

This makes it far easier for the sponsor to decide than a "long emotional narrative". Template: [decision memo](../../../docs/templates/决策备忘录.md).

---

## 10. Do this right after reading

- [ ] Pick one prompt from §8 and write a decision memo  
- [ ] Check whether last week's communication was missing a "deadline and default"  
- [ ] Schedule a 15-minute role-play (you = FDE, them = difficult security)  

## References and sources

This note is an original communication handbook; the expectation-management and take-home "demo quality" points align with [sources.md](../../../references/sources.md) S03.
