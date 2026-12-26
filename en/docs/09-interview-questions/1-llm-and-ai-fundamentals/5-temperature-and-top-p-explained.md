<!-- en-source: docs/09-面试题/1.LLM和AI基础/5.解释temperature和top-p.md sha256:8d0ee23213d323120298c82794518d9cfd50b1f2ac19ce30ce01e16141345413 -->
# Temperature and Top-p explained (complete translation, unabridged, with diagram and tables)
---
## 05 Explaining temperature and top-p. In enterprise workflows, when would you set temperature to 0?


> **TL;DR**
> Temperature rescales the next-token probability distribution (0 means greedy argmax; higher values flatten the distribution); top-p keeps the smallest set of tokens whose cumulative probability exceeds p. Use temperature=0 for information extraction, structured output, tool calling, and evaluation tasks; but be clear that it only reduces variance — it does not eliminate hallucination.

### How to approach it
Define both parameters clearly, state the defaults used in real engineering, then answer the core question: which enterprise workflows need deterministic output and which need diversity. Proactively flag the common misconception (temperature=0 does not mean “no hallucinations”).

### Strong reference answer
At every step the model outputs a probability distribution over the next token. **Temperature** rescales that distribution before sampling: low temperature sharpens it toward the highest-probability token; high temperature flattens it, giving low-probability tokens more of a chance to be picked. At temperature=0 the argmax is taken every time — greedy decoding.
temperature=0 is not a “truth switch”: it repeats the same guess, and repeating a guess does not make it correct.

**top-p (nucleus sampling)** instead truncates the probability distribution, keeping only the smallest set of tokens whose cumulative probability exceeds p (say 0.9), then samples within that set; it dynamically adjusts the number of candidate tokens based on the model's own confidence. The two parameters interact, so the standard practice is to tune one and leave the other at its default.

> **DIAGRAM**

flowchart LR
    subgraph DIAGRAM
        A[Logits<br/>log-odds] --> B[Temperature scale<br/>temperature scaling]
        
        B -- temp = 0 --> C[Argmax / greedy<br/>max probability / greedy decoding]
        C --> E[Next token<br/>next token]

        B -- temp > 0 --> D[Top-p / top-k prune<br/>top-p / top-k pruning]
        D --> F[Sample from survivors<br/>sample from the remaining candidates]
        F --> E
    end

> Logits → Temperature scale
> Branch 1: temp = 0 → Argmax / greedy → Next token
> Branch 2: temp > 0 → Top-p / top-k prune → Sample from survivors → Next token

To build intuition for both parameters, use numbers. Suppose at temperature=1 the model's next-token probability distribution over 4 candidate tokens is 0.60, 0.25, 0.10, 0.05. After temperature scaling, the probabilities become the table below:

| Temperature | Token A | Token B | Token C | Token D | Effect |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 0.5 | 0.83 | 0.14 | 0.02 | 0.01 | Distribution sharpens: the top token dominates absolutely |
| 1.0 | 0.60 | 0.25 | 0.10 | 0.05 | The model's raw distribution |
| 2.0 | 0.43 | 0.28 | 0.17 | 0.12 | Distribution flattens: low-probability tokens get a real chance |
| 0 | 1.00 | 0 | 0 | 0 | Greedy decoding: Token A is always chosen |

Using the same distribution: top-p=0.9 keeps Tokens A, B, and C (cumulative 0.60 → 0.85 → 0.95, crossing 0.9 at the third token) and never samples D.
Here you can see top-p's advantage over fixed top-k: when the model is confident and a single token already holds 0.95, top-p keeps only that token; if the distribution spreads across 40 plausible candidate tokens, it keeps all 40. The candidate set adapts to the model's own confidence — which is why top-p, rather than top-k, is the better default sampling parameter today.

#### Scenarios where I set temperature to 0 (or near 0) in enterprise workflows:
- **Information extraction and classification**: extracting fields from invoices, routing tickets, tagging clauses. These require the same input to produce the same output.
- **Structured output**: JSON for downstream systems — sampling randomness breaks format contracts.
- **Tool/function calling**: generating call arguments, which must be stable and reproducible.
- **Evaluation and debugging**: reproducibility lets you measure model regression accurately; running evals at high temperature injects noise that gets misread as a quality change.

Scenarios suited to temperature > 0: marketing copy variants, brainstorming, synthetic data generation (diversity needed), and conversation — slight variation makes dialogue feel more natural.
Reference values: deterministic tasks 0-0.3; general conversation about 0.7; creative generation 1.0 and up.

Two notes that signal seniority:
First, temperature=0 reduces variance, not the error rate. If the model is confidently wrong, the result is wrong at any temperature, because hallucination is a factual-grounding problem, not a sampling problem.
Second, even in production, temperature=0 does not deliver absolute determinism: batched inference services and floating-point non-determinism still occasionally flip tokens. So do not promise customers bit-for-bit identical output; promising “low variance plus eval-verified quality” is the better framing.

---
### Follow-up questions the interviewer might ask
- “The customer set temperature=0 and still sees hallucinations — how do you explain that?”
  Sampling parameters control output variance; factual correctness is controlled by retrieval-augmented generation (RAG), citations, better prompts, and validation mechanisms.
- “In which scenarios is temperature=0 actually harmful?”
  Tasks that need diversity; also, greedy decoding on long free-form generation tends to produce repetitive, degenerate text.
- “How do you choose the temperature?”
  By experiment: build a small eval set and sweep the parameter; do not blindly copy the 0.7 folk value.

### Common mistakes
- Explaining the mechanism superficially (only “temperature = creativity”) with no distribution-level account. That is good enough for customers, but it reads as shallow understanding in an AI lab interview.
- Claiming temperature=0 guarantees determinism, or guarantees factual accuracy. Both are wrong, and interviewers specifically watch for this trap.
- Tuning temperature and top-p at the same time without saying they interact.
- Not tying choices to evaluation: picking sampling parameters by feel instead of by metrics — the mindset trap FDE interviews specifically screen for.

### Key takeaways
- temperature=0 is greedy argmax; it reduces variance, not errors, and it cannot solve hallucination.
- Tune temperature or top-p, one at a time, leaving the other at default, because the two interact.
- Greedy decoding suits extraction, JSON structured output, tool calling, and evaluation tasks; tasks that need diversity want temperature>0.

**Editor's note**

What marks a senior engineer is raising **serving-side non-determinism** before the interviewer asks: temperature=0 means greedy decoding, which **does not mean bit-for-bit identical output** — batching and floating-point arithmetic introduce differences. Promising a customer reproducible output and then watching individual tokens change in the live production environment is a real production incident that has happened. Externally, phrase it as low-variance output with quality verified by evaluation, and **never give a 100% reproducibility guarantee**.

Greedy decoding masks a class of failures: when generating long free-form output, temperature 0 can drive the model into a loop, degrading into endless repetition of the same passage. The reason is that argmax has no mechanism for escaping a high-probability local trap.

The problem does not surface for information extraction or JSON structured output. But some teams set temperature to 0 globally “to be safe”, watch long-form generation quality get worse, and never connect the root cause to the sampling strategy change.
