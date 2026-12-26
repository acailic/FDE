<!-- en-source: docs/09-面试题/10.客户面手艺/8.失败的项目.md sha256:502ad559af1e0bfa57893f39a706c0fa430277f7f6c018f61501b5ff33dee692 -->
# 08 Tell me about a failed project. Whose fault was it?


> One-sentence summary: “Whose fault was it” is a trap question. Give an objective, complete causal chain, objectively acknowledge the relevant influence of the other people involved, proactively own the share of responsibility that was yours, and describe the behavior change you made afterward — one that has since produced results. Do not cast a villain, and do not perform deliberate self-flagellation either.

## How to approach it
The “whose fault was it” framing is a deliberately designed snare. If you blame the customer, the interview fails on the spot (the original text notes that answering “the customer is dumb” means instant elimination). But the opposite extreme fails just as badly: in a failure caused by many parties, claiming it was 100% your own problem reads as either insincere or deliberately performed humility. The core skill being tested here is **objective attribution**: lay out the whole causal chain clearly, describe the complete set of causes, proactively own your share of it in the first person, and show what adjustments you made. Pick a real failure: a canceled project, one nobody used, a target missed; do not pick a pseudo-failure that is nominally called a failure but was actually a success.

## Strong reference answer
> We spent four months building a demand-forecasting tool, but the planners on the customer's side never adopted it. Two months after go-live, the project quietly died.
>
> Whose fault was it? I will not single out one culprit; I will lay out the whole causal chain objectively. The customer's project sponsor overstated how ready their internal team was; the planners were excluded from the requirements conversations from the very beginning and saw the tool as a threat. On our company's side, we were understaffed for driving the change through to adoption. But the share that was mine — the part I need to own — is this: I saw the risk signals early and did not act. In week three, two planners told me outright that they would keep working in spreadsheets. I did record it, and I raised it in the weekly project meeting, but I kept pushing development forward anyway, because writing code was the work I knew and was good at. To be frank: I treated user-adoption risk as somebody else's job. With warning signals that strong, I should have paused development and convened a working session with the planners, even if that conversation would have been awkward, even if it was “not my job.”
>
> That failure changed how I work: I now treat “will anyone actually use this product” as an engineering requirement equal in weight to latency targets. Before every formal development effort since, I require that we name a real end user as the project's champion. That rule has already helped us catch adoption risk early twice, in time to fix it. One of those projects is now a flagship implementation for the customer — that is what the failure bought us.

“Whose fault was it” is a trap: there are two kinds of wrong answers and only one narrow right path:

|Answer|Interpretation|
| ---- | ---- |
|“It was all my fault”|For a failure with many contributors, this reads as under-thought or as performed humility. If it truly came down to a single decision of yours, say so plainly.|
|“The customer's data was bad”|This is blame-shifting, even when the statement itself is true.|
|“The org restructuring wrecked the project”|This merely describes a change in circumstances, not anyone's decisions.|
|“This part was my responsibility, for these specific reasons, and the context was...”|The only answer that survives the interviewer's follow-ups.|

**What matters is precision of phrasing.** “We missed the target” is only background; “I accepted that scope without checking the data, because I didn't want to slow the collaboration down” describes a decision you made — that is the phrasing an interviewer will credit.

Choosing which failure to tell is half the preparation work. Before you organize a single sentence, it must satisfy four screening criteria:
1. **Multiple parties involved**: a failure caused entirely by you shows no attribution skill; one caused entirely by others shows no ownership. You need a case where several parties' entanglement produced the failure.
2. **Real cost**: the project was canceled, shelved, written off — you can state the size of the loss plainly, without dodging.
3. **Your behavioral responsibility**: what went wrong must be **a decision you made**, not a circumstance you passively endured. “I was too junior at the time to push back” describes the company's state; “I raised one objection and then let it drop” describes you. Only the latter yields a lesson.
4. **Enough time has passed, and the change has shown results**: the behavior adjustment you made needs at least one later instance proving it took effect. Otherwise it is a resolution, not a real change.
For the forecasting-tool case, when the interviewer follows up with “what conditions would have had to hold for the project to succeed?”, you can have a ready-made answer: name the planners as project champions before formal development starts; verify the team readiness the sponsor claimed against observable behavior (did the planners attend the working sessions?); track user adoption as a weekly metric from the project's first week. Note: every one of these can be verified within the project's first month. A reusable methodology is a checklist you could hand straight to a stranger. That is exactly what the interviewer is testing whether you can produce.

### Questions the interviewer may ask next
- “On the customer's side, what exactly was their responsibility?” The interviewer is probing whether your objective account comes from genuine honesty or from performed magnanimity. You can state calmly and objectively that the sponsor overstated the team's readiness, without emotion. Objectively assessing others' responsibility is expected; resentment is not.
- “In week three, why didn't you escalate harder?” Do not dodge. Answer: I mistakenly believed that having raised it once, the issue was handled. That is a mature, honest answer.
- “How did you close the project out with the customer?” Show that you closed it out professionally: a retrospective with the sponsor, reusable assets preserved, no going dark halfway through.
- “What conditions would have had to hold for the project to succeed?” This tests whether you distilled a reusable methodology, rather than leaving only a traumatic memory.

### Common mistakes
- Expressing “the customer just can't understand it” in any form. Even a tactful tone that lets disdain for the customer's internal affairs show through is disqualifying.
- A fake failure (“we failed... we just never anticipated the project would be this successful”) makes the interviewer think you are playing games.
- Vague, blanket collective responsibility (“we all could have done better”) with no first-person statement. The interviewer wants to hear what “I” did.
- A lesson learned with no matching behavior change. “I learned communication is important” compared against: one specific rule you strictly enforce today, plus an instance where that rule proved itself.

---
## Editor's note
“Whose fault was it” is itself a trap question. Objectively assessing the influence of others is legitimate, but if even a trace of resentment or contempt toward the customer shows through, the interview fails — even when the sponsor genuinely did overstate readiness. The mark of an authentic answer: the lesson comes with a **behavior change**, plus an instance of that change producing results once implemented, not an empty “I learned communication is important.” The interviewer will very likely ask: “What conditions would have had to hold for the project to succeed?” That question tests whether you distilled a reusable methodology, rather than merely leaving behind a story of failure.

### Discussion

> Landing the ending on a behavior change is the right instinct, but the interviewer will also watch for this: is the responsibility you own a problem that only you were positioned to catch at the time? “I should have escalated the user-adoption risk in week three” is more convincing than “I should have communicated better,” because the former is a concrete lever that was in your hands; the latter is boilerplate that fits every failure story.
