<!-- en-source: docs/09-面试题/10.客户面手艺/15.准确率.md sha256:3982ef752bac0047bb4c6777a5808016a7bd36cde8de0f8f642c85c132734024 -->
# An executive asks you point-blank: “Can it be 100% accurate?” You have to answer without lying and without losing this deal.

Answer “yes” and you fail the integrity test; say “no” outright and you lose the business. The right response is a three-part answer that turns this question into a reason to buy. Here is the script.

**One-line summary**: Say “no” honestly in one clean sentence, then reframe what the executive actually cares about — risk, not accuracy. Close by turning the impossible requirement into an accuracy-mapping workshop: which decisions can accept a reviewed draft, and which must have a human sign-off.

## How to approach it
This is a pure “calibrated honesty” test in the FDE process, and both ends of the answer spectrum are black and white: replying “yes, basically no problem” loses you integrity points (and plants the seed of a major incident after go-live), while bluntly saying “no, large language models are probabilistic” shows no business sense — you merely tell the executive the requirement cannot be met, without offering an alternative.
The right move is a **no that comes with a plan**: say “no” honestly in one clean sentence, then immediately pivot the conversation to the thing the executive actually cares about — risk, not accuracy.

## A strong answer script
A three-part script:
**Part 1: Say no candidly — clean, decisive, unambiguous**
“No. If anyone tells you it can be done, don't keep talking to them. No system that reads and writes language can reach 100% accuracy — and neither can the manual process this system is meant to replace.”

**Part 2: Reframe, and surface the real need**
“But let's keep talking about this. I don't think what you actually need is 100% accuracy — what you need is **that an error can never cause a loss**.
Your team's current manual process is not 100% accurate either; you have built review, escalation, and audit mechanisms precisely so that a mistake is caught before it turns into a financial loss. Our system is designed on the same principle, and I would argue it is easier to audit than your current process: every output carries its sources, verifiable in seconds; when the system lacks confidence or cannot find supporting evidence, it says ‘I don't know’ and hands off to a human instead of guessing wildly; any irreversible action, money movement, or outbound content keeps a human approval step; and we build an eval set from your real business cases and monitor accuracy continuously, so ‘how accurate is it?’ shows up on a dashboard instead of resting on my judgment.”

> Chart notes
> X-axis: effort and cost; Y-axis: accuracy
> The blue curve shows accuracy rising with investment, but it never reaches the dashed 100% line.
> The routine 80% band: low cost, fast, reviewable.
> The final sliver of improvement: cost climbs without bound for a minuscule gain.
> So the question is not how high this curve can climb, but: which decisions can be executed directly on this system's output without human review?

**Part 3: Turn the accuracy question into a scoping workshop**
“So here is what I'd like to work through with your team: in this business process, which decisions can accept a reviewed draft, and which must have a human signature no matter what?
That inventory — not a promise of 100% accuracy — is the foundation for launching this system safely. For a business scenario like yours, this system typically matches a senior analyst on the routine 80% of the work, so your people can focus on the remaining 20%, the high-value, high-risk part.”

That last sentence is crucial: you turn an impossible hard requirement into a solution-design discussion and keep the deal moving forward.
Many candidates mention this **accuracy-mapping workshop**; very few produce tangible output from it. Show the deliverable: split the customer's own business process into a two-column list.

| Decision in the business process | Can it accept a reviewed draft? | Outcome in the solution design |
| ---- | ---- | ---- |
| Assembling claim summaries for adjusters | Yes — the adjuster reads them anyway | Auto-generated, human-reviewed, no hard blocking gate |
| Suggesting a claim category | Yes — one click to change | Auto-suggested, cheap human correction |
| Flagging potentially fraudulent claims | Yes — routed to investigators | High-recall flags, humans make the call |
| Approving claim payments over \$10,000 | No — money leaves the company | Mandatory human sign-off gate, always enforced |
| Denying a claim | No — a regulated adverse action | A human makes the decision; the model only assists |

Filling in this table together with the customer is the real deliverable of the conversation.
It replaces the unanswerable question “how accurate is it?” with an actionable one: **which scenarios can run straight through without review?**
Every row's decision ownership belongs to the customer, not to your promises. Once the executive has personally sorted their business process into these two columns, they stop fixating on 100% accuracy and start designing a safe launch — which is exactly what this three-part script is built to achieve.

## Follow-up questions the interviewer may ask next
- The executive keeps pushing: “Our regulators allow zero errors.”
Don't cave; get concrete: “Let's look at what the regulations actually require. What they almost certainly require is a **controlled process with an audit trail**, not zero errors. Your current manual process makes mistakes too, and it still passes compliance. We will build the system to that control standard.”
(One more thing: bring in their compliance team early, and treat the compliance people as allies, not obstacles.)

- “What accuracy can you commit to?”
Don't blurt out a number: “We will run a two-week evaluation on your own data, tested against your golden answers. Only then can I give you an accuracy figure that can go into the contract and that I will stand behind.”

- “In which scenarios would you insist on keeping human review, with no way to remove it?”
Have clear lines ready: irreversible actions, regulated recommendations, and during rollout, every piece of customer-facing content that has not been reviewed.

## Common misconceptions
1. A vague compromise: “Well, it can get infinitely close to 100%…”
Sounds like a yes, but it will later be judged a lie.
2. A lecture: spending five minutes explaining probabilistic token sampling. The executive's question is about risk at its core — answer the risk question, not the underlying technology.
3. Dismissing the question (e.g. “that's not how AI works at all”): this is an excellent question — the fact that the executive asks it is itself a buying signal. Take it seriously.
4. Forgetting the close: step three, converting the conversation into an accuracy-mapping workshop, is what separates honesty that stalls the negotiation from honesty that moves the deal forward.

> Additional note
Pivoting to risk is the right move. But be ready for what this executive is really asking: **if the system makes a mistake, will I get fired?**
Sometimes the real need behind “can it be 100%” is **personal risk**, not system accuracy.
To name that layer, you can say: “I understand that what you are really worried about is whether a wrong output comes back on you. Let me walk you through how we make sure this kind of failure never happens silently.” Framed this way, the deal is easier to close.
