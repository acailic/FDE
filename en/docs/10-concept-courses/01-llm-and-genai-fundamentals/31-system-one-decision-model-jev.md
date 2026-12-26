<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/31-System-One决策模型Jev.md sha256:2d5a4753ce4344c167461294811bbb54f437c318f940e50511134eec5b55ecc8 -->
# The System One decision model (Jev)

One-sentence intuition: **pull "classification / routing / scoring / allow-or-block" out of the generative LLM** — use a dedicated model that returns **typed decisions + calibrated probabilities**, instead of having the big model write a paragraph and parsing it with regex.

---

## Intuition

Many steps in an enterprise pipeline are not "writing prose" but **decisions**: which queue a ticket goes into, whether to trigger a refund approval, whether an answer is faithful to the retrieved context, whether to escalate to the flagship model. If you call a generative LLM for all of them, you hit several pitfalls at once:

1. **Unstable structure**: occasional invalid JSON / invented labels  
2. **Unusable confidence**: the model saying "I'm very sure" is not aligned with the true accuracy rate  
3. **Excessive latency and cost**: paying for second-scale generation on something that can be done in 70–500ms  

The **System One decision model** (Jev, in product lines such as TypeSafe, is the representative implementation) does exactly this job: it takes a piece of `state` (text, a structured object, or an array) plus bounded questions (choice / score / noul, etc.) and returns in a single forward pass an **answer locked to the type you declared**, together with **calibrated probabilities and confidence**. TypeSafe borrows the Kahneman metaphor: System One = fast, bounded, intuitive decisions; System Two = slow, open-ended reasoning and long-form generation (handed to frontier LLMs).

| Dimension | Generative LLM | System One decision model |
|------|------------|---------------------|
| Output | token stream / free text | choice / score / yes-no probability |
| Invalid output | possible | type-locked, structural error rate approaches 0 |
| Latency scale | seconds are common | about 70–500ms (published product figures) |
| Confidence | uncalibrated by default | calibrated for decisions (e.g., RLCD) |
| Good at | writing, reasoning, code | routing, classification, judging, gating |

**Three common primitives (using a Jev-style API as an example):**

| Primitive | What you give | What you get back | Typical uses |
|------|----------|------------|----------|
| `choice` | ≤255 labels + descriptions | the chosen key + a probability per class + confidence | ticket routing, intent classification |
| `score` | rubric descriptions with 2–10 levels | a score + a probability per level | quality scoring, risk tiers |
| `noul` | a yes/no instruction | a calibrated probability in [0,1] | guardrail gating, escalate or not |

> Note: type-locking ≠ "always right." It guarantees you **never get a label you didn't declare**; it does not guarantee the label is the right one. Accuracy still depends on evaluation and thresholds; confidence is used to **abstain / escalate to a human / escalate to the big model**.

```mermaid
flowchart LR
  S[state ticket/answer/context] --> D[System One]
  Q[questions: choice/score/noul] --> D
  D --> A[typed answers]
  A -->|high confidence| Auto[auto-execute]
  A -->|low confidence| HitL[human or LLM]
```

---

## Worked example

### 1) Customer-support ticket routing (choice)

```json
{
  "state": { "ticket": "I was charged the annual fee twice, and I can't open the invoice" },
  "questions": {
    "queue": {
      "type": "choice",
      "instructions": "Which queue should the ticket go into?",
      "criteria": {
        "billing": "payments, charges, invoices",
        "technical": "product failures, can't open",
        "abuse": "harassment/fraud",
        "sales": "pricing inquiries, plan upgrades"
      }
    }
  }
}
```

The return looks like `answers.queue.choice = "billing"`, with a probability per class and confidence. The code goes straight to `switch` — **zero parsing**. If confidence < 0.55, hand it to a human, or call the LLM again to read the full conversation.

### 2) RAG answer gating (noul + score)

- `faithful` (noul): "Is the answer supported by the retrieved snippets?"  
- `quality` (score): score "actionability" 1–5 against the rubric  
- Auto-reply only when `faithful.noul ≥ 0.8` and `quality.score ≥ 3`; otherwise decline to answer or retrieve again.

This is sturdier than "ask the LLM to grade itself and emit JSON": the structure can't break, and thresholds can be pinned and versioned.

### 3) Model routing (decision model vs. cascade)

First use System One to estimate complexity: simple extraction → a mini model; multi-hop reasoning → frontier. Public examples even include a dedicated model-route interface. This complements this track's note on model routing and cascading: **the router itself doesn't have to be a generative model**.

**Order-of-magnitude intuition (published product figures; in interviews, speak in orders of magnitude rather than reciting exact numbers):** decision calls are usually sub-second; relative to full LLM generation they can be tens to over a hundred times faster; when billing is by input tokens, output is often not billed or billed very little — well suited to high-QPS gating.

---

## Trade-offs interviewers ask about

**Q: Isn't this just a classifier? Why is it a concept of its own?**  
A: A traditional classifier requires you to train your own label space; System One targets **bounded questions declared at runtime**, can run multiple questions in parallel in a single request, and emphasizes **calibrated probabilities that can feed a policy**. In the interview, make clear that what it solves is "the decision primitive inside enterprise pipelines," not yet another LLM chat API.

**Q: How does it compare to constrained decoding / JSON mode?**  
A: Constrained decoding guarantees the structure; it can still pick the wrong class, and its confidence is uncalibrated. System One bundles "types + calibration + low latency" into a decision interface. Complex writing still goes to LLM + constrained decoding.

**Q: When must you still use an LLM?**  
A: Open-ended writing, multi-step tool planning, long-form reasoning that cites the text. A decision model **will not** write your email or code for you.

**Q: What happens if calibration breaks?**  
A: Thresholds stop working: what should be blocked gets through, and everything that could run automatically goes to humans. So **pin the model version** (e.g., `jev-1.x.x`); when you switch versions, rerun the golden set and the threshold sweep.

| Trade-off | LLM for all classification | System One |
|------|----------------|------------|
| Structural reliability | medium | high |
| Latency/cost | high | low |
| Open-ended generation | strong | none |
| Operations | lots of schema repair | threshold and version governance |

---

## How FDEs use this in the field

1. **Decompose the pipeline**: list the "decision points" and the "generation points"; for decision points, prefer System One / small classifiers / rules.  
2. **Write the policy before wiring the model**: `if confidence < τ → human`; calibrate τ against a golden set instead of guessing.  
3. **Pin the version**: don't chase `latest` in production; treat a version change as a model release and canary it.  
4. **The boundary with agents**: inside an agent loop, every step's tool selection can itself be a decision call, reducing "freestyle tool picks that go wrong."  
5. **Customer messaging**: emphasize "zero structural hallucination, auditable thresholds" — closer to what procurement and risk teams care about than bragging about leaderboard scores.

### Anti-patterns

- Using a decision model to write long-form summaries  
- No abstention threshold, auto-executing on low confidence as if it were high certainty  
- Label criteria written so they overlap that the probabilities blur together  
- Marketing "type-locking" as "can't be wrong"

---

## Related notes in this knowledge base

- Concepts: [08 Constrained Decoding](./08-constrained-decoding.md), [27 Model routing and cascading](./27-model-routing-and-cascading.md), [30 Structured output and schema validation](./30-structured-output-and-schema-validation.md), [12 Fine-tuning vs RAG vs Prompt](./12-fine-tuning-vs-rag-vs-prompt.md)  
- Evaluation: [Calibration and uncertainty](../03-evaluation-and-ml-fundamentals/07-calibration-and-uncertainty.md), [Precision, recall, and F1](../03-evaluation-and-ml-fundamentals/02-precision-recall-f1.md)  
- Interview questions: [18. How JSON breaks](../../09-interview-questions/1-llm-and-ai-fundamentals/18-json-breakage-issues.md), [10. Choosing classifier precision and recall](../../09-interview-questions/1-llm-and-ai-fundamentals/10-classifier-precision-vs-recall.md), [11. Prompt vs RAG vs fine-tuning](../../09-interview-questions/1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md)

---

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| TypeSafe / Jev: Decision models | https://www.jevtypesafeai.com/decision-model | the System One definition and the comparison table |
| Jev classifier / API | https://jevtypesafeai.com/docs | the choice/score/noul primitives |
| Kahneman *Thinking, Fast and Slow* | Published book | the System 1/2 metaphor (not implementation details) |
| This note | — | Original synthesis: how an FDE splits decision points from generation points in the field |
