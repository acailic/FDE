<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/07-Temperature-Top-p与采样.md sha256:54a938e597427cb3f00e36722a8fff48b31d9aeab1a4663f40ec905b02d25251 -->
# Temperature, Top-p, and sampling

One-line intuition: the model first produces a probability distribution over the vocabulary; Temperature and Top-p decide whether you pick your next chopstick-full from this dish "more adventurously or more conservatively".

## Intuition

Each autoregressive step produces **logits**, which softmax turns into a probability distribution \(P(w)\). The decoding strategy decides how you draw the next token:

| Strategy | What it does | Typical use |
|------|--------|----------|
| Greedy | Takes the argmax every step | Extraction, classification, stable fields |
| Temperature | Scales logits by \(T\) before softmax | Tuning "smoothing / sharpness" |
| Top-k | Keeps only the k highest-probability tokens, then renormalizes | Truncating the long tail |
| **Top-p (nucleus)** | Keeps the smallest set whose cumulative probability reaches p | Adaptive truncation of the long tail |
| Beam search | Keeps multiple candidate sequences | Traditional MT; rarely used in chat |

**Temperature**:

- \(T \to 0\): the distribution gets sharper, approaching greedy; repetition risk↑, creativity↓.  
- \(T = 1\): keeps the model's original distribution (relatively speaking).  
- \(T > 1\): flatter; diversity↑, nonsense and off-topic risk↑.

**Top-p**: accumulate probabilities from highest to lowest until the mass reaches p (e.g. 0.9), dropping the long tail of "weird words". It adapts better than fixed top-k to steps where the distribution is sometimes very sharp and sometimes very flat.

The two are often combined: temperature scaling first, then nucleus truncation. Defaults differ across vendors — **never assume defaults are consistent across APIs**.

```mermaid
flowchart LR
  L[logits] --> T[÷ Temperature]
  T --> SM[softmax]
  SM --> P[Top-p / Top-k truncation]
  P --> S[sample token]
```

## Worked example (numbers / scenarios)

**Scenario A: invoice field extraction**  
For stable JSON: `temperature=0` (or extremely low) + a strong schema / constrained decoding. At \(T=0.9\), the same invoice can come out with two different date formats, and downstream parsing jitters.

**Scenario B: pick one of three marketing copy variants**  
\(T=0.8\)–\(1.0\), `n=3` candidates, rerank with rules or a small model. Here diversity is a feature, not a defect.

**Scenario C: customer-service scripts**  
A medium temperature (e.g. 0.3–0.5) avoids mechanical repetition, but tool parameter fields should still run cold, or go through a separate structured call.

**Comparison experiment (illustrative)**: the same prompt run 50 times:

| Configuration | Share of unique answers | Format violations | Subjective freshness |
|------|--------------|----------|------------|
| T=0 | ~95%+ | low | low |
| T=0.7, p=0.9 | medium | medium | medium |
| T=1.2, p=1.0 | low | high | high but unstable |

Production wants "task metrics", not "looking smart".

## Trade-offs interviewers ask about

1. **Is T=0 fully deterministic?**  
   - Mostly more stable, but implementation-level floating point, parallelism, rare races, or a vendor that isn't strictly greedy can still produce extremely rare differences. Critical paths need idempotency keys and result caching.

2. **Top-p or Temperature — which to tune first?**  
   - First decide whether the task needs diversity. For stability, lower T and consider constrained decoding; for creativity, sweep T and p alternately against a fixed eval set.

3. **Why is beam search rarely used in chat?**  
   - It's expensive, biased toward safe boilerplate, and conflicts with chat's diversity goals; structured generation is also gradually being replaced by constrained decoding / JSON mode.

4. **Does high T make the model "smarter"?**  
   - No. T doesn't add knowledge; it only changes sampling entropy. Hard problems call for a better model, tools, RAG, or inference-time compute — not more heat.

## How FDEs use this in the field

- Configure **per task via routing**: extraction / tool calling runs cold; brainstorming runs hot.  
- Log the sampling parameters into observability fields so you can reproduce occasional online "gibberish".  
- During the PoC, compare with the same random seed (if the API supports it) to avoid verbal disputes.  
- Align with product managers: when a stability SLA comes first, diversity is a controlled switch, not the default.  
- Document where every default comes from (vendor default vs our override).

### Frequency and presence penalties

Some APIs offer `frequency_penalty` / `presence_penalty` to suppress repetition. They are orthogonal to T/p: for a repetition loop ("yes yes yes"), try a light penalty first, then consider changing the prompt. Over-penalizing hurts proper-noun reproduction — be careful with legal and medical text.

### Working with max_tokens and stop

However wild the sampling, generation still stops at `stop` or the length cap. A common field bug: very high temperature + a huge `max_tokens` + weak stop conditions = a cost spike. Keep these aligned: stop words, structured termination, and a gateway-level output cap.

## Related notes in this knowledge base

- Concept notes: [08-Constrained Decoding](./08-constrained-decoding.md), [26-Autoregressive decoding](./26-autoregressive-decoding.md), [30-Structured output and schema validation](./30-structured-output-and-schema-validation.md)  
- Interview questions: [5. Explain temperature and top-p](../../09-interview-questions/1-llm-and-ai-fundamentals/5-temperature-and-top-p-explained.md), [18. JSON breaking-mode problems](../../09-interview-questions/1-llm-and-ai-fundamentals/18-json-breakage-issues.md)

## Going deeper: controlling variables in A/B tests

When comparing sampling parameters, fix:
- the model version and seed (if available);
- prompts and tool definitions;
- the eval set;
- the temperature sweep step size (e.g. 0/0.3/0.7).

Move one knob at a time. The business side's "feel" can be recorded, but it doesn't enter release gates.

### Safe sampling
Some stacks force a lower temperature for sensitive categories or switch to a safety model. The T=1.0 you set at the application layer may be overridden — when troubleshooting, read the full response metadata.

## Recap

The sampling knobs change the shape of the distribution and its diversity; they do not add knowledge. Routing parameters by task and letting evals speak is what separates the professional from the amateur.

## Supplement: parameter preset templates

| Scenario | temperature | top_p | Notes |
|------|-------------|-------|------|
| Field extraction | 0–0.2 | 1 or 0.9 | pair with a schema |
| Customer-service replies | 0.3–0.5 | 0.9 | a light penalty helps prevent repetition |
| Creative copy | 0.8–1.0 | 0.9–1.0 | multiple candidates, reranked |
| Code generation | 0.1–0.4 | 0.9 | unit tests rule |
| Math problems | 0–0.3 | 0.9 | or route to a tool |

Templates are only a starting point; calibrate them against a golden set. One global temperature for the entire site is forbidden.

## References and sources

- Original synthesis: task-oriented trade-offs in sampling parameters.  
- Holtzman et al., *The Curious Case of Neural Text Degeneration* (nucleus sampling), 2020.  
- Each vendor's Chat Completions / Messages API parameter documentation.  
- Discussions in public evals of how decoding affects math / code tasks.
