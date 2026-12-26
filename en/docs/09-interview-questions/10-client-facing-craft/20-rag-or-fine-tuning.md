<!-- en-source: docs/09-面试题/10.客户面手艺/20.rag和微调选择.md sha256:b8bb7724ac6d9149ebd793ee48941234f993a5f710ad569d837a091af112f78e -->
### Title
The client insists on fine-tuning even though RAG is clearly the better fit for their use case, and the client won't budge. If you are the trusted advisor or the vendor, what do you do?

This is the classic trusted-advisor dilemma: going along with whatever the client wants and stubbornly digging in both fail. The sound sequence is to first understand what the client really wants, give your advice in writing, then run a comparison test and let the results decide.

> TL;DR (in one sentence): neither just take the order and build whatever was asked, nor be the stubborn engineer. First find out why the client wants fine-tuning, give sincere advice in language the client understands, then propose a two-week comparative evaluation where the client holds the golden set and the results decide. If the client still insists, leave a written record, build what they asked for to a high standard, and keep a low-cost escape hatch for switching to the retrieval approach.

---
### How to approach it
This scenario tests the judgment dilemma frontline engineers run into every day: you are paid for closing the deal, but your value lies in telling the truth. Both extremes are wrong:

The vendor approach (the client wants fine-tuning, so sell them fine-tuning): you end up shipping a system that performs badly, with your name attached to a failed project;

The stubborn-engineer approach (I refuse to build the wrong thing): you lose the client's trust, and even if you are later proven right, the opportunity is gone.

The sequence that scores: find out the underlying reason the client wants this approach → give sincere, well-grounded advice in language they can understand → propose a comparative validation experiment → if the client still overrules your advice, execute transparently while lowering the cost of putting things right if the approach fails.

#### Strong answer example
“First, I would get curious about what is really behind the client's insistence on fine-tuning. When a client says ‘we want to fine-tune,’ there is always a deeper need underneath, and that need changes how I respond. I would ask: ‘Help me understand — what is the most important goal fine-tuning is supposed to achieve for you? Do you want the model to precisely understand the specialized terminology of your industry? Do you not want business data going into prompts? Or is it a board mandate, or a competitor case, that got you considering this?’

The common real reasons: an executive heard that fine-tuning means ‘the model understands our company’; or there is a belief that fine-tuning better protects data security (usually wrong — fine-tuning embeds the data into the model weights, where it is hard to audit or delete afterward); or last year's consultant recommended fine-tuning.

Next, I give one piece of honest advice, clearly, using only language the client can follow: ‘For your goal — answering accurately from internal policy documents — fine-tuning is not the right tool. If I went along with your idea without telling you the truth, I would be failing my duty as an advisor, for three reasons: your documents are updated every week, while a fine-tuned model is frozen at what it knew at training time and then needs constant retraining; a RAG setup reads the updated documents the same day. Fine-tuning learns writing style, not factual content: it can imitate your company's tone, but it will still make up answers, with no cited sources, so the errors are hard to catch. And fine-tuning iterates more slowly at higher cost — one iteration takes weeks, RAG takes days.’

Then, the way to break the deadlock: don't argue — design a comparison experiment. I would say: ‘Here is my proposal: you hold the golden set — 100 real business questions — and score blind. Within the same budget cycle, we build a RAG system and a fine-tuned version side by side in two weeks, and score both systems against each other. Whichever performs better wins. The decision rests on measured results, not on my opinion versus yours.’

In practice, for fact-lookup tasks, RAG tends to win this kind of comparative evaluation; and once clients see the results with their own eyes, they accept that conclusion far more easily than through argument alone.

And if the client still insists on fine-tuning? I cooperate transparently, without passive resistance: I politely put my advice and reasoning on record in writing — not to assign blame, just to preserve the decision trail; then I build the fine-tuned system to the best standard I can, while quietly preparing the safety net: keep the evaluation framework and keep measuring how the system performs; design the document-ingestion architecture up front, so that in month three, when the documents drift from what the model knows and problems appear, we can switch to the retrieval approach at low cost. Even if your technical judgment is right, it means nothing if the project fails; having verifiable evidence plus a remediation plan ready is the correct way for a trusted advisor to ‘concede the argument.’

Choose the comparison dimensions from the client's point of view — metrics they genuinely care about and can directly feel, not the metrics we engineers care about.”

|  | Fine-tuning | RAG |
| ---- | ---- | ---- |
| Time to first usable answers | Weeks: data preparation, training, evaluation | Days |
| When documents change | Retraining required | Updates take effect immediately |
| Can it cite sources? | No | Yes — and auditors need it |
| Cost profile | High upfront investment, low cost per call | Moderate upfront investment, retrieval runs on every call |
| Does it solve hallucination? | No (many people wrongly assume it does) | Grounding in facts plus citations keeps hallucination in check |
| Better at | Formatting, writing style, proprietary terminology | Factual content that changes and needs verification |


It is this last row, honestly stated, that makes every comparison above credible: fine-tuning is not wrong in itself — it just is not the right tool for knowledge-base tasks. Say that up front, and you are no longer a vendor pushing a product.





The comparative evaluation is what actually dissolves the deadlock — and the point is to understand why it persuades the client, not just to know that it wins: what makes it work is psychological, not technical.

When you argue with the client, they instinctively defend their position — conceding would mean admitting to their own team that they were wrong; every argument you add raises the psychological cost of backing down.

A blind comparative evaluation removes that face-saving pressure entirely: the client is not losing to a vendor — they ran an experiment and read its results. They can report to their board with composure: “We tested both approaches rigorously, and the data settled it.”

Having the client hold the golden set is exactly what enables that reframing. It also surfaces early the pitfalls the fine-tuning approach would most likely hit later: without it, the fine-tuned system would only fall over publicly in a production launch in month three, after document updates left its knowledge stale, and the project would be disgraced; now that risk is exposed in week two inside a controlled evaluation, at low cost and with contained blast radius.

So the comparative evaluation is not just a way to prove your technical point — it gives the client a graceful way to change their mind without losing face. Whether you can offer that off-ramp is the difference between “being right” and “people being willing to listen to you”; only the latter keeps the client relationship alive.

#### Follow-up questions interviewers often ask

- “Putting it in writing — isn't that protecting yourself at the client's expense?”
No — this is **decision hygiene**: it preserves the decision logic so later results can be checked against it; we can frame it as: **“documenting every option we evaluated.”**

- “What if the real reason underneath is that the CEO has already promised the board a proprietary in-house model?”
Then go solve that problem: fine-tuning to control output style combined with RAG for facts is a perfectly viable hybrid that can satisfy everyone. An organizational mandate is a constraint, not something to be argued away.

- “When is the client's instinct right, and fine-tuning actually the correct choice?”
Know the cases where fine-tuning genuinely fits: high-volume, stable, fixed-scope tasks (classification, information extraction); tight latency and cost budgets where a fine-tuned small model makes sense; and cases that need a consistent writing style and output format. Naming these use cases yourself is what proves your earlier “fine-tuning doesn't fit” was about their current business situation, not stubbornness.


### Common misconceptions
- Capitulating easily and going along with everything. This is exactly the order-taker the interviewer is screening out.
- Piling up jargon to win the argument instead of speaking in language the other side understands (yelling “catastrophic forgetting!” at a VP who has no idea what you mean).
- Letting it turn into a battle of opinions when a two-week comparative test is entirely feasible. A proper evaluation is the **FDE's** most reliable communication tool.
- Delivering half-heartedly, with a grudge, after your recommendation is overruled. You can object and put it in writing, but once the decision is made, you deliver it in full, at quality.


The comparative evaluation is an elegant communication move here, but for the evaluation to be fair one precondition must hold: **the client holds the golden set, and scoring is blind**.
If you build both systems and you do the scoring, all you have really done is win an argument — that is not an experiment, and the client knows it. The core value of this setup is that the evaluation results are not interpreted at your discretion.
