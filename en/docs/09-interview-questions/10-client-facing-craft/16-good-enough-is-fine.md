<!-- en-source: docs/09-面试题/10.客户面手艺/16.差不多就行.md sha256:43868a6c8aece1b0115fceb3e4f18c012f7a5e92f20d4a25fecdb386e6d3a413 -->
# Your customer says the pilot just needs to be “good enough.”
Define the success metrics with them on the spot.

When success criteria stay vague, the pilot sinks into an endless tug-of-war over “one more month.” The facilitation script below turns “good enough is fine” into quantified metrics, baseline values, and a decision date that the customer endorses.


Your customer says the pilot just needs to be “good enough” — define the success metrics with them on the spot.


**One-line summary: facilitate, don't dictate.**
Turn “works well” into observable business performance; align the metrics with the evidence the project sponsor will need to sign off on scale-up; build a three-tier metric system of [quality metrics / operational metrics / adoption metrics] and capture baseline numbers this week; have the customer co-own the kill criteria and the final decision date.

---

## How to approach it
“Good enough is fine” is the most dangerous sentence in a pilot scoping conversation. When success criteria are never quantified, the pilot cannot truly succeed — it slowly drags into a “extend one more month” stalemate, and a skeptic's offhand subjective impression outweighs your concrete results. What the interviewer wants to see is that you **facilitate the conversation rather than dictate metrics**: distill the metrics from the customer's own words, bind them to baseline data and decision points, and — most important — get the customer to endorse the numbers. Strong candidates are also fluent in the standard metric framework for AI pilots.

### How to structure the strong answer
Organize it as a structured conversation in four steps:
1. Turn “works well” into observable performance
> Help us make “works well” concrete: three months from now, if the pilot has succeeded, what will you see differently? What shows up in your operations review that isn't there today? Who gives what feedback?
Keep asking until you get countable outcomes: “support no longer escalates simple tickets,” “our team no longer spends every Friday assembling reports.”

2. Align the metrics with the final scale-up decision, not just demo quality
> When this pilot ends, someone (most likely the CFO) decides whether to go to full production. What evidence does that person need in hand to sign off? We design the pilot around exactly that evidence.
This reframes the metrics from a technical validation exercise into the ammunition the project owner uses to win resources and report upward — which is what earns deep customer cooperation.

3. Build the three-tier metric framework, and insist on capturing baselines first
> For systems like this I usually recommend one core metric per tier:
> - **Quality metric**: accuracy computed on a 100-item golden-answer dataset assembled by the customer's team — you judge whether the outputs are right, not us;
> - **Operational metrics**: business-value numbers, such as ticket self-service resolution rate, handling time per ticket, and hours saved per analyst;
> - **Adoption metric**: weekly active usage by the customer's team — a system with high accuracy that nobody bothers to open is, at its core, a failure.
> And before go-live, we confirm one thing: where do these metrics stand today? If we don't capture the current process's baseline this week, then in week 8, when the results arrive, we have nothing to compare them against.

Proactively adding backstop constraint metrics (escalation rate, error severity, customer satisfaction no lower than today) also reads as professional: you are not only watching the upside — you put safety risk into the scorecard yourself.

4. Set the success bar, the kill line, and a firm decision date up front
> Let's agree on two lines: a success bar (keep going) and a kill line (stop the project). I would rather say now that if the metrics fall below X we stop, than haggle about it in week 8. Let's put the final go-live/kill review on the calendar today, in week 9, with the project owner invited.
Volunteering kill criteria is a key step in building trust, and a scoring point interviewers weigh especially heavily.

Close by reading the numbers back:
> So let's align: accuracy ≥ 85% on your 100-item test set, ticket self-service resolution on the three pilot scenarios up from 0 to 20%, team weekly usage ≥ 60%, customer satisfaction no lower than baseline, final decision on March 14. I'll turn this into a one-page confirmation document — besides you, who else needs to sign it?

### The table, translated
| What they usually say | The problem the phrase hides | The quantified metric to replace it with |
| ---- | ---- | ---- |
| “It just needs to work well” | Nobody agrees on what “works well” means | Task success rate on a set of real business cases |
| “Faster than today” | A baseline was never captured | Median handling time, measured before development starts |
| “Highly accurate” | What error cost do you take on in exchange for that accuracy | Precision in decision scenarios with a high tolerance for error cost |
| “The team will love it” | Adoption assumed rather than designed for | Weekly active users among the people this workflow covers |
| “It has to support scale” | Nobody has measured the actual business volume | Cost per resolved case at real business volume |

---


The left column is what people say to you out loud. The right column must be pinned down in writing before the first line of code is written. Without these, a pilot can be neither a pass nor a failure — it just slides into an endless argument.


A negative example makes the importance of baseline data easy to see: “measure the baseline this week” sounds like mere process, but you only feel its value when the pilot ends. Picture the week-8 review with no baseline: your system's median ticket handling time is 4 minutes and everyone thinks that's decent — until a skeptic says “we used to do it manually in 3 minutes.” Now the pilot suddenly looks worse, and you cannot verify the claim, because no raw numbers were recorded up front. The meeting ends with the two sides talking past each other, and the sponsor picks “extend one more month” to backfill a baseline that should have been measured in week 0.
Measure it early instead:
> Handling time used to be 6.2 minutes, now it's 4.0 — down 35% on the pilot scenarios. Here is the weekly trend chart.
Two pilots: one sails into full production, the other sinks into indefinite delay. The only difference is one day spent capturing baselines before development started.
That is why “what are these metrics today?” is not optional script — it directly decides whether the pilot can be judged a success at all.

### Follow-up questions and how to answer them
- The customer proposes a “nice-looking but useless metric” (e.g. total number of questions asked)
Redirect gently: rising usage alone is not a business outcome — it may mean users can't figure out the system and keep retrying. We need to read it alongside a business-outcome metric.
- The customer demands a 99% accuracy bar
Negotiate against the baseline: what is the human accuracy today? With the same judging criteria, our target is simply to beat the humans.
- In week 6 you can already tell the business metrics will most likely miss the target
Surface it early, investigate the root cause openly, and invoke the kill framework we agreed on in advance — these rules exist precisely for this situation.

---

## Common pitfalls
- Dictating metrics instead of distilling them from the customer's needs: numbers the customer endorses survive internal politics; metrics a vendor imposes unilaterally die easily.
- Skipping the baseline entirely: the most common way pilots blow up — week 8 arrives with the results and no reference point.
- Watching only the quality metric, with no business or adoption metrics: 95% accuracy that nobody uses is a failed pilot.
- Dodging kill criteria: a pilot that never agreed on “when do we stop” cannot produce a convincing success verdict even when it works.

## Additional note
Kill criteria are the step the overwhelming majority of candidates miss, and volunteering them carries real weight:
**Only a pilot that agreed in advance on “what counts as failure” can produce a credible “success” verdict at the end.**
Without a kill line, even dazzling results get challenged over and over, because nobody ever aligned up front on the definition of success. This is not excessive caution — it is what makes your project's results withstand scrutiny.
