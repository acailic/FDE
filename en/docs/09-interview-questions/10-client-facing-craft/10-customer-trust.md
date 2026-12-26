<!-- en-source: docs/09-面试题/10.客户面手艺/10.客户信任.md sha256:09db2d9156ffb8b40326bec517358d3fd6356ec8ee3f63334a468c6441ae8120 -->
# Question: tell the story of how you turned a skeptical stakeholder into a project champion
Every delivery runs into skeptics, and everyone's stock answer is “I showed them the data, and they came around.” But a strong answer opens by stating: **their skepticism was entirely reasonable in the first place**.

---
## Summary (TL;DR)
Start by **steel-manning the skepticism**: a skeptic in a real delivery is not short on information — they have been burned before and got hurt. Win them over with action rather than persuasion: give them an early veto, deliver a useful result that sits outside the original scope, be radically transparent; and end by showing the champion's concrete behavior, such as defending your project in a meeting you are not in.

### How to approach it
Every enterprise delivery has skeptics, and a Forward Deployed Engineer (FDE) cannot route around them, because skeptics usually hold resources you need: data access, the operations team, political support up the chain. What the interviewer tests is whether you treat skepticism as an obstacle or as **valid information**. The signature move of a strong answer is **steel-manning the other side's concerns**: before trying to persuade anyone, you first show that you understand why the skepticism is rational. Pick a story where the conversion produced a tangible result, and where the champion did what a champion does — defended you in meetings you missed, pushed the rollout to expand, staked their own reputation on the project.

### A strong reference answer example
> “At a logistics customer, the head of data engineering openly resisted our delivery. At the kickoff meeting, in front of his team, he said: I give this project six months, tops.
>
> Step one, find the root of the skepticism instead of rebutting it. I booked a 30-minute one-on-one and opened with: ‘You've seen plenty of vendors come and go — what exactly went wrong with the last one?’
> It turned out the previous vendor had built features on his data pipelines, demoed the product to the executives, and walked away, leaving his team to maintain an unmaintainable system. His skepticism wasn't aimed at us; it was a rational defense formed after being burned. That realization completely changed my approach: what I had to prove was not “our technology works” but **“we won't shift the blame, and we won't leave you a mess to clean up”**.
>
> So I won him over with action instead of persuading him with talk, and did three things within six weeks.
> First, I gave him veto power early. He reviewed the architecture before it was finalized, I revised it based on his comments, and the document openly credited his suggestions.
> Second, I made his most painful headache my first deliverable. His team was drowning in a manual reconciliation task — related to our project but outside the contract. I spent two days writing a small tool that removed the pain, not counted in the project scope and not billed, purely to solve a real nuisance.
> Third, radical transparency: all the code we wrote lived in his repository and used his continuous integration pipeline, and the documentation followed his team's standards exactly. That way, even if we pulled out midway, it would be hard to leave a mess behind — and we confirmed in advance who would own operations after we left.
>
> The turning point came in week seven: at a steering meeting, an executive proposed cutting the operations handoff phase. **He was the one who stood up to defend it: no — this step is what makes the project last in production.**
> When the project wrapped up, he was the internal sponsor behind the expansion and renewal.
> The lesson I took away: skeptics build trust by watching **your actions**, not your product demo. A successfully converted skeptic is worth three people who supported the project from day one, because everyone knows how hard that conversion was to earn.
>
> Demos don't convince skeptics. What moves them is what they see with their own eyes. The conversion follows a fixed arc:”

|Stage|What moves them|
| ---- | ---- |
|Find the root of the skepticism|The skepticism usually comes from a previous bad vendor, not from you. Go ask what happened|
|Find their core metric|The measure of their personal performance|
|Offer a tiny, verifiable commitment|Small enough that failure costs little|
|Let them verify it themselves|With their own data, their own queries, their own criteria — not your demo|
|Give them the credit|The champion feels the result came from their own idea|

The last row is the one most interviewees miss, yet it is the step that actually creates a champion. A person willing to go to bat for your system must stand to gain from the project's success.

If you moved into the Forward Deployed Engineer (FDE) role and have no external customer stories yet, don't fabricate one. Skeptic scenarios are everywhere inside a company, interviewers fully accept internal examples, and the underlying logic is identical.
For example: the last production incident had the SRE up at night on call for a month, so he won't approve your deployment; the database administrator refuses to open the warehouse because an analyst once ran full-table scans on the primary at noon; the platform team ignores your migration request because the previous three “quick migrations” all turned into incidents on their side.
The core of these stories is the **story structure**, not whether the word “customer” appears: someone controls a resource you need, their resistance has a concrete history behind it that you must excavate, and you win them over by changing what they actually believe about you, not by arguing. Tell the story along this framework — surface the concern, deliver an out-of-scope result, be completely transparent, and land on a clear closing outcome — and the answer scores high.
**The story you cannot use: overpowering the skeptic by escalating to their boss until the resistance disappears.** A story about going around the person and pressuring them from above is a pitfall answer even when it ends well.

### Follow-up questions interviewers commonly ask
- “What if they stay hostile the whole time?”
  Have a fallback: keep delivering results, keep communicating; make sure the relationship never blocks the customer's goals; only as a last resort, escalate to the project sponsor armed with objective facts.
- “Wouldn't that out-of-scope little tool cause scope creep?”
  Explain your judgment: capped at two days of effort, high return on investment, cleared with your direct manager.
- “How do you find the people who harbor real doubts, early?”
  At the kickoff, watch for the ones who say nothing, and ask them privately what evidence they would need to see. Silence only means you need to ask — it doesn't mean doubt.

### Common mistakes
1. “I showed them better data and they were convinced”: a skeptic in a real delivery isn't missing information — they've been hurt before.
2. The main tactic is skipping the skeptic and going straight to their boss. It works once and permanently destroys trust; interviewers deduct points the moment they see this answer.
3. No champion behavior at the end. “Our relationship got better afterwards” is not a champion; **defending your project unprompted in a meeting you are not in, is.**
4. Letting contempt for the skeptic leak into the telling. The core logic is: their skepticism is reasonable in itself.

---
## Editor's note
A real skeptic in a delivery is not short on information — they have been burned and hurt before. That is why the answer “I showed them better data and persuaded them” misses what this question is testing. A skeptic is moved by **evidence of your actions**, not by your product. If your main tactic is skipping the skeptic and going to their boss, interviewers react strongly against it — it works in the short term but permanently damages the foundation of the partnership. The ending of your story must show the champion's concrete action, ideally defending the project in a meeting you missed; “our relationship got better afterwards” does not count as a successful conversion.




> Delivering out-of-scope work does work, but the answer should acknowledge its real risk: doing free work for one skeptic makes other stakeholders think you play favorites, and it sets a precedent for extra work later. A strong answer states that the two days of effort were cleared with your direct manager and strictly capped, showing this was deliberate judgment rather than a habit of buying approval with free labor.
