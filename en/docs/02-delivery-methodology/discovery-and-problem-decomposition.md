<!-- en-source: docs/02-交付方法论/需求发现与问题拆解.md sha256:81f2d9b800614fae48308ec947a28bce1b61e205a49ad2d4da65db9eaec7db05 -->
# Requirement discovery and problem decomposition

An FDE's day usually starts with a dangerous sentence: "We want to build AI + ___". This note teaches you to break that sentence into **verifiable problems**, and it is isomorphic to [Decomposition](../04-interviews/decomposition-interview.md) in the interview — the interview only rings true because you actually do this in the field.

---

## 1. Principles

1. **Users and outcomes first, features and models later**
2. **Sub-problems are components of the problem, not "phases of running the project"**
3. **State your assumptions out loud and invite refutation**
4. **Find the hard point** (the piece that, if done wrong, collapses the outcome)
5. **Give a falsifiable next step first**, then talk big architecture

---

## 2. The discovery interview: what to ask

The full outline is in [Discovery interview outline](../08-toolbox-and-checklists/discovery-interview-outline.md). The core six questions:

| # | How to ask it | What you are digging for |
|---|------|------------|
| 1 | Who does this today, and how, step by step? | The real workflow |
| 2 | What counts as done well? Who watches you on which numbers? | Metrics and accountability |
| 3 | What was the most recent failure? What did it cost? | Risks and edge cases |
| 4 | Where is the data? Who can touch it? Can it leave the network? | Constraints |
| 5 | Why now? Why us? | Motivation and politics |
| 6 | If you could only improve 20%, which would you pick? | Priorities |

**Follow-up phrasings**: "Can you walk me through a real case?" "If the system gives a wrong answer, what happens to whom?"

---

## 3. The problem statement template

Fill it in completely before discussing solutions:

```text
[user] in [scenario] needs [outcome],
done today via [current approach]; the main problem is [pain point],
on success [metric] goes from A to B,
constraints include [data/security/time/organization],
and this engagement's non-goals are [].
```

Example:

```text
[first-line legal] in [supplier contract first review] needs [high-risk clauses that deviate from the template flagged],
done today via [manual reading]; the main problem is [backlog and missed flags],
on success [average first-review time per person] goes from 45min to 20min and [missed high-risk detections] stays no worse than baseline,
constraints include [contracts stay in-domain, auditability required],
and this engagement's non-goals are [auto-rewriting contracts, negotiation advice].
```

---

## 4. The decomposition method (the field version of Decomposition)

For the problem statement, break out **3-5 sub-problems** (components of the problem):

Wrong decomposition (phases): "collect data first → then train → then launch"  
Right decomposition (components): "clause deviations are poorly defined", "template versions are a mess", "no labels for the high-risk categories", "how reviewed results get written back into the system"

Then mark the **hard point**: for example, "no labels for the high-risk categories" → without labels you cannot eval → the pilot is doomed.

Finally, give a **concrete next step**: "This week, label the high-risk sentences in 30 contracts with 2 lawyers to produce a v0 rubric and golden set."

---

## 5. Stakeholders and conflicts

| Role | Typical ask | Your strategy |
|------|----------|----------|
| Business sponsor | Results fast, a story they can tell externally | Time-boxed pilot + demonstrable metrics |
| Frontline users | Fewer disruptions, embedded in existing tools | Observe for a day; build an assistant, not a new system |
| IT | Stability, standards, fewer openings | Show data flows and the permission map early |
| Security/legal | Zero-risk hallucinations | Data classification, HITL, audit trails, written boundaries |
| Procurement | Contracts and pricing | Separate POC terms from production terms |

When asks conflict, write a **decision memo**: options, pros and cons, recommendation, who needs to decide — see [customer communication](./customer-communication-and-resistance-handling.md).

---

## 6. ROI and success metrics

Avoid vanity metrics ("how many questions were answered"). Prefer:

| Type | Examples |
|------|------|
| Efficiency | Processing time per person, wait time |
| Quality | Error rate, rework rate, agreement rate with experts |
| Risk | Missed detections, compliance incidents |
| Adoption | Weekly active users, suggestion acceptance rate |
| Cost | Cost per inference, cost per human minute |

ROI narrative structure: **baseline → pilot delta → annualization assumptions → key risk assumptions**. State the assumptions explicitly so they don't get treated as commitments.

---

## 7. Example dialogue (excerpt)

> Customer: We want to build an enterprise knowledge base bot.  
> FDE: Who would use it daily? Who do they ask now? What does a wrong answer cost?  
> Customer: New hires ask the veterans; mostly it wastes time, and wrong answers usually get caught.  
> FDE: Then the hard points are probably "stale knowledge" and "can't find the right person", not "can't chat". Could we pick one department and one category of questions (say, expense claims) and test the "assistant suggestion acceptance rate" for two weeks?  
> Customer: Sure.  
> FDE: Good — then the non-goal is company-wide open-domain automatic answering. I'll send you the problem statement to confirm.

---

## 8. Three questions before building, and "if a day solves it, solve it in a day"

> Close-reading supplement from [the Palantir FDE origin talk](https://www.youtube.com/watch?v=1OMHGsUZiqA) (the transferable parts of four field stories). Complements the six discovery questions above; leans toward "calibration before you build".

Before sketching the big BI system or the big agent, align on:

1. **What are you trying to accomplish?** (the core goal)  
2. **What happens once the solution exists?** (downstream actions and ownership)  
3. **How does the customer solve it today?** (the current path)

Customers usually describe the **solution** ("I want a dashboard with 14 metrics"); the FDE digs for the **problem** ("which vehicles do I check for lateness first on Monday morning"). In the public story, 47 pages of requirements converged into a scheduling Slack reminder — delivered in hours.

**If the problem can be closed in a day: build it, deliver it, wrap it up.** Don't inflate it for a "product strategy narrative". Solve small → win trust → earn access to the real problems.

---

## 9. Actions over words: signals from field observation

The most valuable intelligence is rarely in a survey. **The person on-site gets the truth.** Repeated actions, copy-paste across tools, the exasperated "I have to do it this way" — all opportunity signals. A good opener: "What is the most annoying part of your morning?"

The public story: a data colleague resisted Parquet purely out of the habit of double-clicking CSVs; once the field picture was clear, a viewer was built, the migration passed the same week, and the pipeline dropped from roughly 17 hours to roughly 2. Lesson: behind the resistance may be a tooling gap, not "stubborn users".

### Language / ontology (nouns and verbs)

When the same entity is called customers / clients / billing entities / org IDs, the integration will blow up. The FDE maps out: which words are overloaded, where the system boundaries and irreplaceable systems of record (SoR) sit, and what words people use to describe the problem. **Defining the terms often defines the narrative that follows** (isomorphic to the data "semantic layer"; see [the domain-scoped data analysis assistant](../06-industry-cases/06-scoped-data-analysis-assistant.md)).

---

## 10. Checklist

- [ ] The problem statement is confirmed in writing
- [ ] 3-5 sub-problems and the hard point are marked
- [ ] Metrics and a baseline exist (or a baseline is measurable this week)
- [ ] Non-goals are clear
- [ ] The next step is a concrete, falsifiable action
- [ ] Calibrated with the three questions from §8; what could be solved in a day did not become a quarter-long project
- [ ] At least one real observation session done (or the equivalent over a screen-shared workflow)

## References and sources

| Source | Link | Use in this note |
|------|------|----------|
| The Forward Deployed — Decomposition | https://www.theforwarddeployed.io/rounds/decomposition | Close-reading points: the five decomposition steps and their field isomorphism |
| YouTube — The origin of the FDE at Palantir | https://www.youtube.com/watch?v=1OMHGsUZiqA | §8-9 the three questions, observation, ontology |
| This note's interviews and templates | — | Original |
