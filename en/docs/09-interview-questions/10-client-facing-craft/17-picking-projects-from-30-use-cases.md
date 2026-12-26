<!-- en-source: docs/09-面试题/10.客户面手艺/17.三十个应用场景挑落地项目.md sha256:57aa68e955a980c7382fc8dbe1abe1896204038a80924d19546e8acd2acf7180 -->
# A customer brings 30 AI use cases. Design the workshop that picks the first one to implement.

The first use case you land decides the trajectory of the entire customer relationship. Pick one that looks impressive but is doomed to fail, and there will be no second project. Below is the **value × feasibility × data readiness** workshop a senior Forward Deployed Engineer (FDE) would actually run, broken down hour by hour.



---
### 16 Question: A customer brings 30 AI use cases. Design the workshop that picks the first one to implement.


One-line summary: the first implementation project decides the trajectory of this customer relationship. We run a **value × feasibility × data readiness** scoring workshop with the customer doing the scoring. The scoring is multiplicative — if data readiness scores 0, the total goes straight to zero no matter how high the business value; the other 29 scenarios are not rejected, they are sequenced for later.

---
## How to approach it
What is really at stake: **the first implementation project decides the trajectory of this customer relationship**. Deliver something visible and usable within 8 weeks and the customer moves ahead with the next 3 scenarios; spend 6 months on a flashy project the CEO loves that is doomed to fail, and there is no further business. The interviewer wants to see three things:
1. A scoring framework that actually works: value × feasibility × data readiness
2. A facilitation approach that handles the human politics: telling the owners of 28 scenarios “not yet” without turning them into opponents
3. Understanding that the workshop's preconditions (who attends, data prepared in advance) matter more than the agenda itself

## Strong reference answer
“Before the workshop, two pieces of preparation.
First, the attendee list is half the outcome: I invite the business owners who actually feel the pain, the people who know the data systems, and the budget holder or their authorized delegate. If only the innovation team attends, the list that comes out will never get funded.
Second, pre-work: every scenario gets a one-page template to fill in — who suffers this pain, how often it occurs, which systems hold the data. That way the workshop's time goes to scoring, not to re-introducing scenarios.

The workshop itself is a half day in three parts:

Part 1: Calibrate the scoring scale (45 minutes)

I open with cases of AI projects that succeeded and failed — 2-3 real post-mortem stories — then introduce our three scoring dimensions:
- Business value: convertible into dollars or hours saved, with a named owner actively driving the project
- Technical feasibility: is this a scenario that only needs 85% accuracy with human review — low difficulty — or one that demands 99.9% accuracy, fully unattended, a frontier exploration project?
- Data readiness: does the data already exist? Can we get it this quarter? Is it clean enough? This is the dimension customers most easily overestimate.
This calibration step exists precisely to keep everyone in the room from handing a perfect 5 to every project.

Part 2: Scoring together (90 minutes)

We lay out all 30 scenarios and score them in groups, 1–5 per dimension, **with the customer holding the pen**. The ranking decision belongs to the customer; I only hold the line on scoring standards.

My job is to drop the piercing questions at the right moments: who owns this data? Have you actually laid eyes on it? When humans do this today, roughly how often are they right?

The three dimension scores multiply into the final score, and a candidate shortlist falls out naturally. Multiplying is the sound arithmetic, because if any dimension is 0 the whole project is not viable: a project with business value 5 but unobtainable data scores 0, not 7.

Part 3: Deep-dive on the top three (60 minutes)

For each candidate project: what do we deliver in 8 weeks? What are the success metrics? Who is the end user? What would make this project fail?

I steer the room toward a first implementation project with these traits: it saves real money or hours, the results are visible to leadership, human review is allowed, the data can be in hand within two weeks, and there is a proactive project owner.

Finally I lock the consensus: scenario 7 becomes the first implementation project; on Monday we start the two-week data validation. The rest of the list is not discarded — it is sequenced. Scenarios 12 and 3 go in the next batch, to be re-scored once we have learned from the first project.”

That final step — **deferred sequencing, not rejection** — is what keeps the owners of the other 28 scenarios willing to collaborate instead of turning into resistance.

Scoring by multiplication instead of addition is the core of this design. Explain the reason to everyone in the room:



| Use case | Value | Feasibility | Data readiness | Score |
|---|---|---|---|---|
| Auto-drafting claim summaries | 5 | 4 | 4 | 80 |
| Predicting customer churn from call audio | 5 | 3 | 0 (call audio not retained) | 0 |
| Routing tickets by intent | 3 | 5 | 4 | 60 |
| Fully automating refunds | 4 | 1 (needs 99.9% unattended operation) | 3 | 12 |

> The second row is exactly the point. Scored additively it totals 8 out of 15 — a decent-looking candidate; multiplied it scores 0 — data that does not exist does not materialize just because everyone is enthusiastic.
> Customers almost always overestimate data readiness, which is why I calibrate the scale and let the customer hold the pen. Show both calculations side by side and the gap is stark:
> Additively the four projects score 13, 8, 12, 8 — so churn prediction from call audio at 8 ties with full refund automation and is not far behind ticket routing, and anyone in the room scoring additively will think it still has a chance of making the cut.
> Multiplied: 80, 0, 60, 12 — churn prediction lands dead last, which is its true position — the 0 on data wipes out its very high business value.
> The two scoring rules do not just change the ranking — **on whether a project is implementable at all, they reach opposite conclusions**. Multiplication is the sound logic, the same way a chain is only as strong as its weakest link: a project must be valuable, buildable, and backed by available data all at once; no single strong dimension can compensate for a missing one. Showing both results side by side makes that logic land — instead of me unilaterally vetoing a project someone in the room loves.

## Follow-up questions interviewers often ask
- [Question] What if the CEO's pet project ranks 12th?
  How to answer: don't veto it outright. Let the framework deliver the verdict, with the CEO's delegate confirming the score in a public setting. Make it a follow-on project with explicit unlock conditions: “once the contract documents are digitized, we start this one.”

- [Question] What if everyone scores their own scenario a perfect 5/5/5?
  How to answer: this is exactly what the scale calibration and my verification questions are for. Scores must be bound to evidence, e.g.: “a 5 on data means you can put a sample in my hands this week — can you do that?”

- [Question] What if all 30 scenarios score as unviable?
  How to answer: say so honestly, then propose building the data foundations first to make the 3 most promising scenarios viable. Be a trusted advisor, not a salesperson chasing a signature.

## Common mistakes
- Scoring on business value alone and ignoring data readiness — the vast majority of enterprise AI projects die at the data readiness step
- The FDE personally picking the winning project: if the customer does not buy the ranking, the plan gets overturned at the review meeting
- A workshop with no pre-work and the wrong attendees: the list it produces will never be adopted by the decision maker
- Telling the owners of the 28 losing scenarios “no” instead of “deferred” — that is 28 opponents created for your own implementation work

---
> Additional note: multiplicative scoring is a great tool, but the harder part of facilitation is the **data readiness dimension** — customers habitually overestimate it. Set a verification question that converts claims into checkable evidence: “a 5 on data means you can hand me a sample file this week — can you?” If the project owner cannot produce material to back the high score, the score defaults down to 2 instead of going straight in at 5.
