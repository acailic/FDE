<!-- en-source: docs/09-面试题/10.客户面手艺/13.解决幻觉.md sha256:7be06a031200c2c424ff58a35d03be40395ada94c274c9ba5c51bf1b0d23e5fd -->
# Role-play scenario: a CTO tells you, “We tried GPT last year and it hallucinated all over our data — AI is simply unusable.” Respond.
This is the most common objection in enterprise AI, and arguing back is the fastest way to blow it. The winning sequence is: acknowledge the experience with empathy → diagnose the root cause → reframe → de-risk. Reference wording below.

## 13 Role-play scenario: a CTO tells you, “We tried GPT last year and it hallucinated all over our data — AI is simply unusable.” Respond.


Key point in one line: don't argue. Run this sequence: first acknowledge their experience, then locate the failure the way you would triage an incident (“GPT hallucinated” almost always means a raw model with no retrieval augmentation and no evaluation), shift the conversation from “is the model good” to “an engineered system”, and finally design a cheap, falsifiable test that the customer grades.

---
## How to approach it
The objection is half technical, half emotional. This CTO spent budget on the earlier experiment and staked personal credibility on it, and at the same time he is testing whether you will respect that experience. Push back with “models are far stronger now” and you fail: it denies a problem he genuinely hit and merely defends the technology instead of solving his business problem.
The strong sequence is: **acknowledge the feeling → locate the problem → reframe → de-risk**. Locating the problem is the step that shows the most engineering depth, because “GPT hallucinated” is only a symptom with five or six distinct root causes behind it; a good Forward Deployed Engineer treats it like a production incident postmortem.

### Strong reference answer
First, genuinely acknowledge what he went through: “Given the results you saw, that conclusion is entirely reasonable. Honestly, a lot of teams hit exactly the same thing in their early attempts at AI. Before we discuss the conclusion, may I ask about the details of that experiment? Because behind ‘the model hallucinated’ there is usually a specific, findable cause.”

Then diagnose like an engineer, firing off 3-4 precise questions: “What kinds of questions was the model asked to answer? Was it connected to your own data, or running only on the model's pretrained general knowledge? Was it a raw model, or did you build retrieval over your documents? Do you remember any typical wrong-answer examples? And how did you measure quality back then — was there a dedicated test set, or did people just try questions ad hoc?”

Nine times out of ten, the situation is: a raw ChatGPT model (or a thin wrapper), no retrieval augmentation over enterprise data, no evaluation system, and a verdict based on scattered impressions. Naming that common pattern — without a trace of condescension — is the key trust-building step:

“So the model was answering questions about your products from pretrained general knowledge; it never actually read your internal documents. All it could do was generate answers that looked plausible. This isn't ‘AI is useless’ — the system simply never had the material it needed to answer from.”

Reframe from talking about “the model” to talking about “systems engineering”: “Here is the shift: instead of treating it as an all-knowing oracle we ask questions of, we build it as engineering: every answer must be grounded in passages retrieved from your documents and carry citations; when retrieval finds nothing, the model explicitly says ‘I don't know’. And there is the piece almost everyone skips on a first attempt: an evaluation dataset of a few hundred real business questions with reference answers, so quality becomes a quantified metric instead of a feeling.”

Propose a low-risk next step — simple and falsifiable: “My proposal is deliberately cheap and can be stopped at any time: pick the 100 most common real questions in your business. We build a retrieval-augmented system over your documents and evaluate it together on those 100 questions, with the reference answers held by your team. If it misses the bar you set, the whole project ends in two weeks and you still walk away with a conclusion. If it clears the bar, we go deeper. Could your team put together those 100 questions this week?”

Behind that one sentence there are usually four distinct root causes, each needing different wording:

| The real root cause behind the “hallucination” | The tell | What you can say |
| ---- | ---- | ---- |
| No retrieval at all, just a raw model | “We asked it questions about internal policies” | The model never read your data; answers with no source material behind them cannot be used to judge a retrieval-augmented approach |
| Retrieval misses | Right topic, but the answer is wrong or thin | The problem is in the retrieval stage; retrieval problems can be fixed on their own and measured on their own |
| Correct context retrieved, but the model ignores it | The answer cites the document yet contradicts it | A generation-stage problem: add citation checks, tighten chunking, run faithfulness checks |
| Faithfully reproducing an outdated document | Confidently citing an old policy version | That is not a model failure at all — the source material was out of date |

Before defending anything, establish which one it is. The triage question is simple: **what did you ask the model, and what did it answer?**

## Follow-up questions the interviewer will most likely ask
1. The CTO fires back: “So this system will never hallucinate?” — the honesty trap.
> “Not eliminated entirely, but hallucinations become rarer and detectable. The whole system grounds answers in retrieval, carries citations, and is measured by evaluation; irreversible, high-risk flows keep human review. The design goal is that wrong answers are cheap and easy to catch, not impossible to make.”

2. “Suppose the setup they built back then was actually well engineered, and the project still failed — how do you handle that?”
> Take the situation seriously, ask for the evaluation dataset, and troubleshoot it as a genuine engineering problem. Curiosity matters more than memorized scripts.

3. The CEO is in the room too — summarize the whole plan in 30 seconds
> Hit the essentials: a quantified pilot, reference answers held by them, and an explicit stop condition.

---
## Common mistakes
- Arguing before the problem is diagnosed, or reaching for lines like “the new models are far stronger”; defending the technology instead of reviewing why the original attempt failed.
- Letting even a hint of “you did it wrong” show. The postmortem should point out that **the approach the whole industry used in 2023 was itself incomplete**, not blame the CTO.
- Promising zero hallucinations to win the deal. That breaks basic honesty, and a CTO who has been burned knows perfectly well it isn't realistic.
- Leaving the conversation without a concrete, falsifiable next step, an owner, and a deadline.

> If they ask, “So this system will never hallucinate?”, don't blurt out “absolutely never” to win the customer. The honest answer: hallucinations become rarer and monitorable; answers carry citations and measurable evaluation, and high-risk irreversible steps keep a human gate. A CTO who has been burned will trust that candor far more than a “zero hallucinations” promise.


The diagnostic questions are fine, but watch the tone when you deliver the conclusion. “The model answered from pretrained knowledge and never saw your documents” should be framed as **the approach everyone used in 2023 being itself incomplete**, not as “you built it wrong”. The facts don't change, but which framing you pick decides whether the CTO stands with you or keeps resisting.


One more thing: **don't rush to say “the new models are much stronger” before the problem is clearly diagnosed** — it only defends the technology, implying they were merely unlucky with timing. The de-risking close must be falsifiable, with judgment handed to them: they pick the 100 questions, they hold the reference answers, they set the bar. The core: the pilot is cheap and can be stopped at any time.
