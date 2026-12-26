<!-- en-source: docs/09-面试题/1.LLM和AI基础/9.什么是LLM幻觉.md sha256:ddcef87b5f0e7e3bb331bfbf6af5fd127155fdcf4cce0c7b2e3b60d489ec83e6 -->
# Why do LLMs hallucinate?
Every **FDE** runs into this question from an angry customer. The interviewer wants a mechanistic explanation — **hallucination is the model's default behavior, not a bug** — plus a talking track for reassuring the customer and keeping the situation from escalating.





## 09 Why do LLMs hallucinate?


> **In short: hallucination is the training objective working as designed**. The model's goal is to produce plausible-sounding continuations of text, not verified objective facts; meanwhile RLHF (reinforcement learning from human feedback) rewards confident, assured output. Hallucination cannot be eliminated by prompts alone — it can only be managed with engineering: grounding, citations, letting the model honestly say “I don't know”, and evaluating for factual consistency.

### How to approach it
❌ Wrong move: do not defend the model with “the model gets confused sometimes, the next version will fix it” — the customer will take that as a promise you cannot keep.
✅ Right approach: start from the underlying mechanism. A mechanism can be scoped and quantified; a subjective “the model gets confused” cannot.
Answer structure:
1. How the training objective works
2. How that objective produces confident fabrication
3. The factors that amplify hallucination
4. The engineering implications for deployment

Anthropic interviews also have a customer-scenario variant: “a customer says Claude is hallucinating — walk through your full handling process”. You need to master both versions: the technical explanation and the customer communication.

#### Strong reference answer
Hallucination is the inevitable result of the model's training objective. The model was trained to generate **contextually appropriate, statistically plausible continuations**, not verified true statements. Inside the model there is no database query and no “ground-truth judge”. When it answers, it is simply generating the most probable text sequence.
When the training data fully contains a fact, fluency equals truth; when no corresponding fact exists, this fluency-seeking machine outputs fabricated content that nonetheless reads smoothly.

```mermaid
flowchart TD
    A[User query] --> B[Is the fact sufficiently present in the training / retrieval context?]
    B -->|Yes| C[Output an answer grounded in the fact]
    B -->|No| D[Confidently fabricate content]
    B -->|Source material retrieved, but the model is unfaithful to it| D
```
> Reading the flowchart: “confident fabrication” has two paths into it.
> Path one: retrieval returned nothing relevant at all;
> path two: reference material was retrieved, but the model's output is unfaithful to it.
> Which is exactly why RAG can only lower the hallucination rate, never eradicate it.

You can watch the model fabricate token by token: ask it for case law and it generates party names, a “v.”, docket numbers, years — each token prediction follows one criterion only: **does this token read plausibly here?** Every step individually fulfills the training objective, yet the assembled citation can be entirely fictional.
Hallucination is not a low-confidence output slipping past a filter; it is **the model solving a different task than the user expects, and solving it well**.

### Factors that amplify hallucination
- **Knowledge gaps, plus no built-in instinct for “I don't know”**
Pretraining never teaches the model to tell apart “I have seen this content thousands of times” from “I stitched this together from nearby text patterns” — the output looks virtually identical in both cases.

- **Post-training alignment rewards a confident, assured tone**
RLHF optimizes human preference, and people prefer fluent, complete, assured answers over hedging. Training actively rewards answers that sound certain. Kalai et al., 2025, “Why Language Models Hallucinate”, points out that the scoring logic of many benchmarks also encourages models to guess rather than say they don't know.

- **Leading prompts that presuppose the premise**
Ask it to “summarize the 2022 Smith v. Acme ruling” and, even if the case does not exist at all, the prompt has presupposed that it does — so the model fabricates along that premise.

- **Long, mutually conflicting context**
When retrieved passages contradict each other, or the key fact is buried in the middle of a very long text, the model falls back on its own prior knowledge and starts fabricating.

- **Precise details are the most fragile**
Citations, URLs, numbers, and names are high-precision content, and “roughly plausible” is completely wrong here. Fabricated case law and fake references are the canonical examples of this kind of hallucination.

### Deployment lessons (say this in the interview)
> Hallucination cannot be eliminated by prompts; it has to be constrained by engineering:
1. Ground the model's output in retrieved source material and force citations
2. Limit what the model is allowed to assert
3. Explicitly allow the model to answer “I don't know”
4. Build an eval set from the business's own corpus that specifically measures factual consistency between output and source material.

Customer-facing talking track: the model is not lying — it generates fluent text. Our job is to draw the boundary and control how far “fluent” may drift from “objectively true”.

## Incident handling on site (a real business scenario)
When hallucination becomes an escalated customer complaint, the explanation has to become an actionable process — and laying out that process is what demonstrates real deployment experience.

Go into the meeting with the customer's real worst-case failure, not a defense of the model. Run the core triage: **did the correct fact appear in the context the model saw?**
1. If the context never contained the correct information: a retrieval/data-ingestion failure — optimize the retrieval and data import pipeline.
2. If the context contained the correct information and the model still answered wrong: an output faithfulness failure. Remedies: forced citations, tighter grounding constraints, and letting the model refuse to answer.

Do not promise verbally that “it will get better”; give a quantified metric: measure the hallucination rate on 100 of the customer's real queries and report that metric on every release. Leave the meeting with **numbers and a risk boundary — never an empty promise of zero hallucinations**.

### High-frequency follow-up questions
1. Q: Does setting temperature to 0 solve hallucination?
> A: No. Temperature 0 only removes sampling randomness; the model will still deterministically produce the wrong answer from a wrong prior — fabricating firmly and with full confidence.

2. Q: Does RAG fully solve hallucination?
> A: RAG only lowers the rate, it cannot eradicate it. You still get “the reference material was retrieved but the model rewrote and distorted it”: a faithfulness failure.

3. Q: How do you measure the hallucination rate?
> A: Build an eval set from real business queries, use a calibrated LLM judge to score factual consistency between output and source material, and keep tracking the metric across versions.

|Common misconception|The correct framing|
| ---- | ---- |
|“The model is lying / getting confused”|The model only generates fluent continuations, with no intent to deceive — it is the training objective at work|
|“Prompt tuning can eliminate hallucination”|Prompting mitigates only so much; you need retrieval, citations, evaluation, and permission to decline|
|“RAG kills hallucination completely”|RAG reduces it, but faithfulness failures — retrieved material distorted — still occur|
|“Bigger models don't hallucinate”|Larger models hallucinate differently, but it never fully disappears|

### High-frequency interview traps
1. ❌ Anthropomorphizing: “the model gets confused”, “the model misremembered”. Avoid anthropomorphism; talk about training objectives and token prediction.
2. ❌ Promising zero hallucinations — the interviewer will deduct points on the spot. In production, assume the hallucination rate is greater than 0.
3. ❌ Missing the link between RLHF and confident output — the point that separates memorized answers from real mechanistic understanding.
4. ❌ Theory only, no deployment plan. In an FDE interview, the answer has to land on: **so in production, what we do is …**

### Actual production steps
1. Analyze the customer's real failure samples; do not deliver vague defenses of the model's abilities.
2. Triage: did the correct fact reach the model's context?
    - No: fix the retrieval and document ingestion pipeline
    - Yes: tighten grounding, force citations, and permit “I don't know” outputs
3. Quantitatively evaluate factual consistency on the customer's real business query set, and keep reporting the metric across releases.
4. Communicate a risk boundary and quantitative data; refuse open-ended verbal promises like “it will stop failing”.

### Key takeaways
1. Hallucination is what the training objective produces when it runs as designed (the pursuit of fluent continuation); it is expected behavior, **not a bug**.
2. RLHF rewards a confident, assured tone, which is why fabricated content reads fluent and assured rather than hedged.
3. We can only bound hallucination, never eradicate it. Tools: grounding facts with retrieval, forced citations, letting the model say it doesn't know, and ongoing factual-consistency evaluation; always assume some residual hallucination rate.

> Editor's addition:
> The point that separates a memorized answer from deep understanding is the link between RLHF and output confidence. Post-training alignment rewards human preference, and people prefer assured, fluent answers, so fabricated content tends to be stated flatly rather than hedged.
> Interview trap follow-up: “so doesn't RAG take care of hallucination?” Prepare the “faithfulness failure” point in advance: even when the source document is retrieved, the model can still alter and distort it.

---
### Comments


The RLHF-confident-output link implies an observable phenomenon: **how you phrase the question changes the hallucination rate**.
> Phrasing A: “What was the ruling in the 2019 Acme antitrust decision?” (presupposes the decision exists — very likely to trigger fabrication)
> Phrasing B: “Does a 2019 Acme antitrust decision exist? If so, what was the ruling?” (gives the model a legitimate path to answer “it does not exist”)

Changing only the prompt — retrieval untouched — changes the hallucination rate.


This also means the eval set must include adversarial samples with false presuppositions. If every question in the eval set has an objectively existing answer, you will never measure **the model's tendency to fabricate when the premise itself is false** — and it is exactly this scenario that produces streams of fake case law and fake citations in production.
