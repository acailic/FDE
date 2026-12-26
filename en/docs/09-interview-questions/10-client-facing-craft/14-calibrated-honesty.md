<!-- en-source: docs/09-面试题/10.客户面手艺/14.校准式诚信.md sha256:3982ef752bac0047bb4c6777a5808016a7bd36cde8de0f8f642c85c132734024 -->
# An executive asks you point-blank: “Can it be 100% accurate?” You must answer without lying and without losing the deal.

Answer “yes” and you fail the integrity test; say flatly “no” and you lose the business. The right move is a three-part answer that turns the question into a reason to buy. Here is that script.

**One-line summary**: say “no” honestly in one clean sentence, then reinterpret what the executive actually cares about — risk, not accuracy. Close by turning the impossible requirement into an accuracy-mapping workshop: which decisions can run on reviewed drafts, and which need a human sign-off.

## How to approach it
This is the pure “calibrated honesty” test in the FDE process, and both extremes fail outright: answering “yes, basically fine” costs you integrity points (and plants the seed of a major post-launch incident), while a blunt “no, large language models are probabilistic” lacks business sense — you told the executive the requirement can't be met without offering an alternative.
The right move is a **no that comes with a plan**: one clean, honest sentence of “no”, then immediately turn the conversation to what the executive actually cares about — risk, not accuracy.

## A strong answer script
The three-part script:
**Part 1: Say no honestly — clean, immediate, unambiguous**
“No — and if anyone tells you it can, stop talking to them. No system that reads or writes language reaches 100% accuracy, and the manual process this system replaces doesn't hit 100% either.”

**Part 2: Reinterpret — find the real need**
“But let's keep talking about this, because I don't think what you actually need is 100% accuracy. What you need is **for mistakes to never cost you anything**.
Your manual process today doesn't hit 100% accuracy either; you have already built review, escalation, and audit mechanisms that make sure mistakes are caught before they turn into financial losses. Our system is designed around the same idea, and I'd argue it is easier to audit than your current process: every output carries its sources and can be verified in seconds; when the system lacks confidence or can't find supporting evidence, it says ‘I don't know’ on its own and hands off to a human instead of guessing; every irreversible action, money movement, and outbound communication keeps a human approval step; and we build a test set from your real business cases and monitor accuracy continuously, so ‘how accurate is it’ shows up directly on a dashboard instead of resting on my opinion.”

> Chart note
> X axis: effort and cost; Y axis: accuracy
> The blue curve shows accuracy rising with investment but never reaching the dashed 100% line.
> The normal 80% range: low cost, fast, reviewable.
> The final small improvement band: cost rises without bound for a tiny gain.
> So the question is not how high the curve can climb, but: which decisions can execute directly on this system's output without human review.

**Part 3: Turn the accuracy question into a scope workshop**
“So here is what I want to work through with your team: in this workflow, which decisions can run on a reviewed draft, and which must have a human sign-off no matter what?
That inventory — not a promise of 100% accuracy — is the foundation for launching this system safely. For a business scenario like yours, this system typically matches a senior analyst on 80% of the routine work, and your people can focus on the remaining 20%: the high-value, high-risk cases.”

That closing line is crucial: you turned an unmeetable hard requirement into a solution-design working session and kept the deal moving forward.
Many candidates mention the **accuracy-mapping workshop** in passing; very few show its output. Show the artifact: the customer's own workflow split into a two-column inventory.

|Decision in the workflow|Can it run on a reviewed draft?|The resulting design|
| ---- | ---- | ---- |
|Assembling claim summaries for adjusters|Yes — the adjuster reads them anyway|Auto-generated, human-reviewed, no hard blocking gate|
|Suggesting the claim category|Yes — one click to change|Auto-suggested, cheap human correction|
|Flagging suspected fraud|Yes — routed to investigators|High-recall flagging, humans adjudicate|
|Approving claim payments over \$10,000|No — money leaves the company|Mandatory human sign-off gate, always enforced|
|Denying a claim|No — a regulated adverse action|A human makes the decision; the model only assists|

Filling this table in together with the customer is the real deliverable of the conversation.
It replaces the unanswerable question “how accurate is it?” with an actionable one: **which scenarios can execute without review?**
Every row puts decision ownership with the customer instead of a promise from you. Once the executive has personally sorted their own workflow into those two columns, they stop fixating on 100% accuracy and start designing a safe launch — which is exactly what the three-part script is built to achieve.

## Follow-up questions the interviewer may ask
- The executive keeps pushing: “Our regulator doesn't allow any errors.”
Don't cave; get specific: “Let's look at what the regulation actually requires. It almost certainly requires **a controlled process with an audit trail**, not zero errors. Your manual process makes mistakes today and still passes compliance. We will build the system to that control standard.”
(Add: bring their compliance team in early, and treat compliance as an ally rather than an obstacle.)

- “What accuracy can you commit to?”
Don't quote a number off the cuff: “We will run a two-week evaluation on your own data, tested against your reference answers, and only then can I give you an accuracy number that can go into the contract with me standing behind it.”

- “In which scenarios would you insist on keeping human review and refuse to remove it?”
Have a clear bottom line: irreversible actions, regulated advice, and — during rollout — everything customer-facing that hasn't been reviewed.

## Common misconceptions
1. A vague compromise: “Well, it can get infinitely close to 100%...”
Sounds like a yes, and it will later be judged as a lie.
2. A long lecture: five minutes on probabilistic token sampling. The executive's question is essentially about risk; answer in terms of risk, not with the underlying technology.
3. Dismissing the question (for example, “that's not how AI works at all”): this is a very good question; the executive raising it is itself a signal of intent to buy, and it deserves to be taken seriously.
4. Forgetting the close: step three — turning the conversation into the accuracy-mapping workshop — is what separates the honesty that stalls a negotiation from the honesty that closes a deal.

> Additional note
Pivoting to risk is the right instinct, but be prepared: what the executive is really asking is: **if the system makes a mistake, will I get fired?**
Sometimes the real need behind “can it be 100%” is **personal risk**, not system accuracy.
Name that layer directly: “I understand what you really care about is whether you'll be held accountable if an output is wrong. Let me walk you through how we make sure this kind of failure never happens silently.” Framed that way, the deal is easier to close.
