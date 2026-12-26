<!-- en-source: docs/09-面试题/10.客户面手艺/18.专业术语进度同步.md sha256:39487a7153ef6a870e6fb7d38b2650d65646ff8700ebe0d7c11731e6ce660a5d -->
# Here is a jargon-heavy engineer's progress update.
Rewrite it as an email to the steering committee.

This is a field test of a core Forward Deployed Engineer skill: the facts stay the same, but the altitude rises. What executives actually read is a four-line framework — and there is one translation mistake here that will directly destroy trust.

### 17 Here is a jargon-heavy engineer's progress update. Rewrite it as an email to the steering committee.


**One-line takeaway: translate up; information must not be lost. Use this framework: headline status, business impact, the actions we are taking, the support we need, next

sync time; bad news goes in the first sentence, stated in full, and engineering detail converted into decision requests.

Fatal error: softening or hiding bad news.**

---
## How to approach it
At its core this question is a change of reporting altitude packaged as a rewrite task. The source text you are handed looks something like this:
> “The migration is blocked — the ingestion DAG is erroring on schema drift pushed by the upstream Oracle change data capture; the retriever keeps flapping; and after we swapped the reranking model, p95 on the retrieval path regressed. ETA unknown.”

What is being tested: can you complete the translation without losing information? Executives do not need simplified shallow facts; they need **the same facts, in the decision-maker's version**: impact, plan, timeline, and what they need to do. The most fatal mistake in the translation is softening bad news.

## A strong answer
State your rewriting principles first, then do the rewrite.

The framework formula: **headline status → business impact → what we are doing → what support we need → next update**


No jargon, no hidden doubts, nothing buried at the end.

> “Here is the version I would send:
>
> **Subject: Claims AI pilot — status yellow, fix underway, one decision needed by Friday**
> **Summary: the pilot is one week behind plan. The on-site demo on the 28th is unaffected; what is at risk is the full-data milestone. The recovery plan is below, and we need one decision from the committee.**
> **What happened: the claims database (a system on your side, managed by your IT team) changed the format of the data it pushes, and our data loads failed. Separately, a quality upgrade we shipped improved answer quality but slowed response times; this week we are tuning to bring speed back to target.**
> **Business impact: the question-answering feature analysts use is up and the answers are accurate. The “all 2024 claims data” milestone moves from May 12 to May 19.**
> **What we are doing: the team is building a guardrail that detects format changes automatically so loads stop breaking (done Wednesday); the speed tuning lands Friday, validated against the eval set.**
>
> **Where we need you: 30 minutes this week with the Oracle DBA team to align on the change-notification process. This decides whether this problem recurs every month or is fixed for good. Please have the project owner name a point of contact by Friday.**
> **Next update: end of day Thursday; sooner if anything changes.**

### Three translation choices worth spelling out for the interviewer
1. I put the status level and the timeline impact first, because the steering committee's real question is: **are we still in control?**
2. Bad news disclosed in full — “one week behind” sits in the first line, not buried in the fourth paragraph.
3. Engineering detail converted into a decision request: the steering committee is a decision-making body; an update that asks for nothing wastes their meeting time.

On handling the blame question: the schema change came from their system, so I describe it neutrally as “a system on your side,” with no emotion. Deliberately hiding it would cost us a legitimate delay argument; pointed blame would damage the relationship.

---

| Engineer's original | The version the committee reads |
| ---- | ---- |
| “Refactoring the ingestion DAG for idempotency” | “Nightly loads can now be rerun safely — if something breaks, no more manual data cleanup” |
| “p95 latency down from 4.2 seconds to 900 milliseconds” | “Branch employees now get search results almost instantly instead of waiting 4 seconds” |
| “Waiting on their infrastructure team to grant IAM permissions” | “One permission approval is needed this week, or the March delivery milestone slips. Owner: their infrastructure lead” |
| “Added an eval suite with 200 golden test cases” | “We can now measure quality before release instead of discovering problems from user complaints” |
| “Researching vector database options” | Delete. Not something the committee needs to track |

Two rules cover the vast majority of the conversions:
Lead with the business outcome, not with what you changed.
Give every blocker a named owner and a deadline. A blocker with no owner is just a complaint.

If you have just switched reporting altitude and worry that you have never written this kind of steering-committee email: you have almost certainly written the reverse version — you only need to run the logic backward. Every engineer has done “translating down”: breaking a manager's vague request (“make it faster”) into actionable tickets. This job is the same skill, used in reverse.
The test of whether you own this skill: can you state the impact before the cause? Rehearse on your real experience — an incident you debugged can be written as:
> “Settlement was down for 40 minutes, delaying roughly \$12,000 in orders, but no orders were lost; root cause fixed, a guardrail added so it cannot happen again.”

If you can write that sentence about work you have actually handled, you can write this committee email. The hard part was never vocabulary — it is restraining the engineer's instinct to open with the technical mechanics you find interesting, instead of the business consequence the reader is most worried about. The four-line framework is just scaffolding for flipping that order, until it becomes a habit.

## Follow-up questions the interviewer will ask next
- “The sponsor replies to everyone: why are we only hearing about this now?”
Answer the second-order question: progress updates must never produce a sudden shock; hold the rhythm of a one-page weekly brief, and escalate yellow-level risks early as trends, not as sudden bombshells.
- “Now summarize this update out loud in 30 seconds.”
Headline status, impact, ask. The interviewer is checking whether you own the skill without depending on a fixed template.
- “What if the engineer's original said [ETA unknown]?”
Do not forward that uncertainty as is. Rewrite it: “the recovery plan is finalized Wednesday, at which point I will commit to a delivery date” — put a deadline on producing the date itself.

## Common mistakes
1. Dumbing it down instead of translating up. Executives are not stupid; “the DAG is erroring” becomes impact and plan — it is not simply deleted.
2. Hiding or softening bad news (e.g. the delay above passed off as a “minor slip”). Once discovered, every future status marked green gets questioned.
3. No ask. The committee exists to clear obstacles for you; not using that escalation channel is a wasted resource.
4. Keeping “ETA unknown.” As an engineering fact, “time unknown” is honest; as communication, it is a failure.


**The “where we need you” section is the part most engineers leave out — and it is exactly what decides whether you are the person driving the project or merely someone who reports to the committee. A steering committee is a decision-making body: an update with no ask slowly trains them to treat your emails as FYI-only messages, skimmed and moved past. Every progress update should ask them for exactly one decision.**
