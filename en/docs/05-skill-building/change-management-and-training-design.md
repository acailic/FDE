<!-- en-source: docs/05-能力补强/变更管理与培训设计.md sha256:9a7093c85e2b0f4151b350675ab5676f61028a500ade163a576789a725a8a8c1 -->
# Advanced change management and training design

Even after the technical gates pass, **adoption** can still fail: the system runs, but nobody uses it, or it makes people slower, or misuse causes an incident. This note turns change management into an executable design, not a "go-live announcement."

Connects with: [POC to production](../02-delivery-methodology/poc-to-production.md), [Customer communication](../02-delivery-methodology/customer-communication-and-resistance-handling.md), [Productizing solutions](./solution-productization.md).

---

## 1. What change really is

You are asking users to change their habits. Resistance usually comes from:

- One more entry point / one more step  
- Fear of making mistakes, being blamed, or the AI "black box"  
- Metrics that conflict between the old and new processes  
- Gray areas in the old process (transparency exposes them the moment the AI arrives)  
- Scar tissue from "yet another digital project that fizzled out"  

An FDE manages **behavior change and organizational conditions**, not a feature list.

---

## 2. The change design canvas (fill it in at kickoff)

| Block | Question | Output |
|----|------|------|
| Audience segmentation | Who are the daily users / occasional users / veto holders? | Segment list with headcounts |
| Value proposition | What does each person gain, and stop losing? | One sentence per role |
| Workflow embedding | Does it appear inside the original system? | UX decision (sidebar vs new site) |
| Incentives and metrics | Does it conflict with KPIs? | Alignment record with managers |
| Capability building | What skills are needed? | Training outline |
| Support | Who answers questions in the first two weeks? | On-call schedule and channels |
| Feedback | How do errors feed system improvement? | Escalation → eval path |
| Success narrative | What story do we tell after four weeks? | Metrics + user quotes |

**Going live without filling in the canvas** ≈ gambling on luck.

---

## 3. Audience segments and differentiated communication

| Segment | What they care about | What you provide |
|------|----------|--------|
| Frontline daily users | Less hassle, fewer scoldings | Embedded in their existing tools, a clear escalation path |
| First-line managers | Team output and error rates | Dashboards, sampling criteria |
| Sponsors | The narrative and ROI | Weekly report metrics, options with risks |
| IT/security | Stability and compliance | Data flows, permissions, rollback |
| Veto holders | Risk and accountability | Written boundaries, HITL, audit trails |

The same feature set can be framed differently for each audience, but the **facts must be consistent** (especially capability boundaries).

---

## 4. Training design (good enough is enough)

### Structure of a 30–45 minute onboarding session

| Minutes | Content | Purpose |
|------|------|------|
| 5 | What it solves / doesn't solve | Set expectations |
| 10 | Live demo of the main path | Establish "this works" |
| 5 | **Deliberately demo a failure and how to escalate** | Build trust (key) |
| 15 | Hands-on: 2 real tickets | Muscle memory |
| 5 | Support channels and how assessment works | Reduce anxiety |
| 5 | Q&A | Close it out |

### Materials kit (minimum viable)

- A one-page cheat sheet (screenshot + three steps)  
- A 3-minute screen recording (rewatchable)  
- FAQ: including "what to do when the AI is wrong" and "what not to ask"  
- Admin runbook: kill switch, rollback, contacts  

### Training anti-patterns

- Only pitching how strong the model is, never the boundaries  
- Demoing only happy paths, never failures  
- No support channel after training, so questions vanish into private WeChat messages  

---

## 5. Running the adoption curve (14 days after go-live)

| Day | Action | Output |
|----|------|------|
| 0 | Go live; kick off champion users; announce the boundaries | Champion roster |
| 1–3 | Daily Q&A; collect the first 20 friction points | Friction board |
| 4–7 | Fix the top friction; publish a changelog | Visible improvement |
| 8–14 | Watch the funnel; interview non-adopters | Input for the continue/stop decision |
| 14 | Review: expand / stop / change | Written conclusion |

### Funnel metrics (suggested)

`invitation → first use → main task completed same day → weekly retention → suggestion adoption rate / task completion rate → voluntarily reported issues`

DAU alone isn't enough; an FDE cares more about **whether tasks get completed, whether suggestions get adopted, and whether error rates drop**.

---

## 6. Living with resistance

| Symptom | Likely cause | Action |
|------|----------|------|
| Signs up but never uses it | Entry point too far away, no perceived value, no trust | Embed back into the original workbench; find the real pain; have champions lead |
| Bad reviews after use | Slow, wrong, hard to use | Weekly retros on failure cases; refresher training |
| Pretends to comply but doesn't | Metrics conflict | Work with managers to change KPIs, or stop the project |
| Super users hoard it | Knowledge hasn't spread | Rotate champions; document; record screencasts |
| "I'll stick with the old way" | The old way has gray areas | Don't pass moral judgment; first make the safe path usable |
| One incident gets blown up | Communication gap | Honest announcement, root cause, corrective actions |

---

## 7. Suggested communication cadence

| Audience | Cadence | Content |
|------|------|------|
| Frontline channel | Daily (first week) | Tips, known issues, fixes |
| Business managers | Every two weeks | Metrics and friction |
| Sponsors | Milestones / weekly | Option-style decisions, not a pile of logs |
| IT/security | Per change | Change description and rollback |

Templates: [weekly report](../08-toolbox-and-checklists/weekly-report-template.md), [executive weekly report WES](../templates/executive-weekly-report-wes.md).

---

## 8. Handoff to productizing the solution

Every successful pilot should leave behind at least:

1. A problem statement template  
2. A reference architecture and non-goals  
3. Seed eval sets  
4. Training materials (the kit in this note)  
5. Gate checklists  
6. Known limitations and applicability boundaries  

This is the "field → replicable package" flywheel. See [Productizing solutions](./solution-productization.md) for details.

---

## 9. A synthetic mini-example: first week of a support-agent assistant launch

- Day 0: enabled for two teams only; explicit that it "never auto-sends externally"  
- Day 1: discovered the entry point was buried three menus deep → Day 2: embedded it in the ticket sidebar  
- Day 3: an expired campaign page caused wrong suggestions → added effective-time filtering + an announcement  
- Day 7: adoption rate 22%→38%; training added on "how to give one-click negative feedback"  
- Day 14: decided to expand to a third team; still no full automation  

The narrative for the sponsor: metrics + friction fixes + an explicit list of what we still won't do.

---

## 10. Do this right after reading

- [ ] Fill in the change canvas for a current or mock project  
- [ ] Write a one-page cheat sheet + a "failure demo" script  
- [ ] Design the 14-day funnel fields (even if you start with a spreadsheet)  
- [ ] Name 3 champion users and book 15 minutes of daily Q&A with them for the first week  

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| This repo's POC to production / Customer communication | `docs/02` | Connects with |
| This note | — | Original expansion |
