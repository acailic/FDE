<!-- en-source: docs/09-面试题/10.客户面手艺/1.第一周做了什么.md sha256:ab426eb7961598f98c2405846f24771a7bc4ed554f8d550068d80ab4458b0e9c -->
# Tell me about the most ambiguous, ill-defined project you ever owned end to end. What did you do in your first week?

This is one of the most frequently asked FDE behavioral interview questions — and the follow-up “what did you do in your first week” is where most candidates fall apart. The answer framework below proves you can take over a tangled situation and bring order to it.

---
### One-line summary (TL;DR)
Pick a project whose **goal itself was never clearly defined**. Treat the first week as a discovery pass: interview the front-line people carrying the pain, profile the real data, and write a one-page memo that becomes the requirements spec nobody handed you. Close with quantified results and honest reflection.

## How to approach it
This is a classic must-ask FDE question, because the job itself is about facing ambiguity: you arrive at the customer, receive a broad directive (for example, “make AI able to handle claims processing”), and get no requirements document at all. The interviewer is checking two things:
1. Whether you have ever owned an ill-defined task end to end (not the “my lead handed me a vaguely written ticket” kind);
2. Whether you have a repeatable method for turning a fog of uncertainty into an executable plan.

Pick a story where the **goal itself was unclear**, not merely one where the implementation was hard.

The answer has 5 parts:
1. Why the project was ambiguous (no requirements document, conflicting stakeholders, unknown data situation)
2. What you did first
3. How you defined “the criteria for being done”
4. Final results with numbers
5. What you would improve

## Strong reference answer example
**The first-week description is what separates candidates.** Strong candidates speak in the first person and describe a specific set of discovery actions:

> “In my first week I didn't write code. I did three things.
> First, I interviewed the five front-line people who felt the business pain directly, instead of only looking at the project sponsor's slides. I went to the analysts who actually do the work and asked each one: ‘What does a good week look like for you? What one thing can blow everything up?’
> Second, I got access to the real business data and spent two days profiling it. Because more often than a bad architecture, it is data that doesn't match expectations that kills a delivery plan.
> Third, I wrote a one-page memo: the business problem as I understood it, the minimum usable version (one that real people would actually use) we could deliver in two weeks, and **an explicit list of what I was not going to do**. I sent the document to the sponsor and asked him to mark it up. That memo ended up becoming the requirements spec — I wrote the requirements document nobody had given me.”

Then present the results:
> “We delivered this slimmed-down version in three weeks. It cut report preparation from two days to two hours. That delivery earned us internal trust and opened the door to a much larger build.”

The closing self-reflection has to be honest:
> “I surfaced the stakeholder conflict between the operations team and the compliance team too late. Today I would force that conversation in week one instead of waiting until week four.”

The first-week description decides whether the answer succeeds, and the interviewer will almost certainly follow up with: **what exactly did you do in your first week?**

| Days | What you do | What it proves |
| ---- | ---- | ---- |
| Day 1-2 | Talk to the front-line people who currently do this work, not just the project sponsor | You dig into the real workflow instead of staying with a pretty vision |
| Day 2-3 | Get the real business data, not the sample data they prepared in advance | Sample data is always cleaner than real business data |
| Day 3-4 | Write down what you **will not** do | Scoping is achieved through exclusions |
| Day 5 | Deliver a minimal version that runs end to end | Run through every edge case before committing major resources |

If a candidate describes the first week as reading documentation and setting up a development environment, that only shows onboarding, **not end-to-end ownership of a project**.

Career changers often feel they have no story about an ambiguous project because they never faced external customers. Think again: the core of ambiguity is an **undefined goal**, and undefined goals are everywhere.
- A software engineer receives the requirement “make the dashboard faster”, with no definition of “how fast is fast enough”, no clarity about which dashboard, and three teams holding three different understandings of that dashboard. When he proactively tracks down who is actually complaining behind that requirement, he is owning an ambiguous project.
- A data analyst is asked “why is churn rising”, but churn isn't even instrumented as a metric. That is an ambiguous project.
- A support engineer is told “find a way to reduce ticket volume”. That is also an ambiguous project.

What is being tested is not the scenario but **whether you had to define the project's completion criteria yourself**, and whether you can produce the verifiable documents you created.
The counter-example that kills a story outright: a clearly written requirements ticket where only the technical implementation was hard. **Technical difficulty and goal ambiguity are two different things**, and the interviewer will spot the switch instantly.

## Follow-up questions the interviewer will dig into
- “How did you confirm the narrowed scope was the right one?”
  How to answer: talk through the trade-off between value and feasibility, and validate with the users.
- “What if the project sponsor disagreed with your memo?”
  How to answer: that is exactly what the memo is for — editing a document is cheap; editing code after the fact is expensive.
- “Who else was involved in the project?”
  Keep the first-person ownership perspective while crediting specific people by name; a vague “we” throughout makes it look like you are inflating your share of the work.
- The Palantir-style stress probe: shuffle the story (“what if you simply could not get this data?”) to see whether your method survives change.
  Strong answer: re-run your entire working method under the new assumption instead of clinging to the old plan.
  Example: “The data profiling stage on day three would surface the problem. I would update the memo to state what was blocking the goal and what could be delivered first with the resources on hand, refresh the timeline, and sync the sponsor proactively instead of waiting for someone else to tell him.”
  A memorized script collapses under this kind of disruption; a working method that is genuinely sound can take in new conditions. That is the entire point of the follow-up.

## Common mistakes
1. Picking a story that was merely **hard** rather than goal-ambiguous; a hard technical problem belongs to a different interview question.
2. Saying “I jumped straight into development” in week one. Jumping to a solution before the problem is defined is the most typical decomposition failure, and interviewers probe for exactly this.
3. No artifacts. A strong answer has verifiable outputs: a memo, an evaluation dataset, a prioritized to-do list.
4. An ending with no quantified metrics and no lessons learned. “The project went well” is not acceptable; say it the way the example does: “from two days down to two hours”, along with your reflection.

The answers most likely to be eliminated on the spot open with: **“I jumped straight into development.”** Rushing to a solution before the problem is defined is precisely the thinking gap the interviewer is looking for. Palantir interviewers especially like to shuffle your story midway (what if the data can't be obtained) to judge whether your method can absorb change or whether it is a rehearsed script. Make sure your story has verifiable artifacts (a memo, an evaluation dataset, a to-do list); saying “the project went smoothly” with no numbers shows you cannot defend what the project actually contained.

---
### Discussion

> One part of this framework is under-explained: the strongest answers proactively name **one stakeholder you deliberately did not interview in the first week, and why**. Deciding whose pain matters most is itself proof of ability. Anyone can list 5 interviews; choosing those 5 people and skipping the loud but irrelevant VP is what shows judgment.

> Agreed, and the same applies to the data analysis step. “I spent two days working the data” is weak; the better line is “I prioritized verifying the one core field the entire model depended on and found that 30% of its values were empty.” Being specific about what you checked first is the key.
