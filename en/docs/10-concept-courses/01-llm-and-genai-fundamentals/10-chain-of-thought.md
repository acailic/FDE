<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/10-思维链CoT.md sha256:022717f47885e957aacac864d83339153d4306efbf0901358c4d0cd1ed59934f -->
# Chain-of-Thought (CoT)

One-line intuition: CoT has the model write "checkable intermediate reasoning" before giving a conclusion — it often raises multi-step reasoning accuracy, but it also exposes the process and adds tokens and latency.

## Intuition

**Chain-of-Thought (CoT)** means prompting the model to produce intermediate reasoning steps instead of jumping straight to the answer. Classic triggers: "think step by step", "let's think step by step"; more reliable is a **structured step template** (list what is known first, then the formulas, then compute, then check units).

Why it works (intuition): multi-step problems need working memory; writing the steps out amounts to an external scratchpad inside the context, reducing one-step jump errors. This also connects to "inference-time compute": spend more generated tokens to buy higher accuracy.

The spectrum of variants:

| Variant | Key point |
|------|------|
| Zero-shot CoT | One sentence elicits the steps |
| Few-shot CoT | Demonstrate examples with steps |
| Self-Consistency | Multiple reasoning samples, then vote |
| Least-to-Most | Split the problem into subproblems |
| Hidden / summarized CoT | Reason internally, show only the conclusion outside (products often need this) |

```mermaid
flowchart LR
  Q[question] --> R[step-by-step reasoning tokens]
  R --> A[final answer]
  Q --> SC[multi-sample CoT]
  SC --> V[vote / judge]
  V --> A2[a steadier answer]
```

Note: steps that **look like reasoning** are not the same as logically correct; a fluent wrong step is a high-risk failure mode. Critical business logic needs recomputation, tools, or symbolic execution.

## Worked example (numbers / scenarios)

**Scenario: rebate calculation**  
Policy: 10% back on 1,000 or more, members add 5%, shipping does not count.  
Without CoT: the model often misses "shipping excluded".  
With a checklist CoT: separate the merchandise amount from shipping first, then compute — the error rate drops (confirm against your own golden set).

**Cost**: on average 300–800 extra reasoning tokens are generated. At high QPS the cost and latency are significant. CoT can be switched off for "easy questions" — see the dedicated note on routers.

**Scenario: whether end users see the process**  
In B2C, showing long reasoning can leak strategy or look untrustworthy; run CoT internally and give a short external answer + citations. In regulated industries, be even more careful about process text landing in logs.

**Self-Consistency, illustrated**: sample 5 reasoning paths at T=0.7 and pick the answer by majority vote; math scores often tick up, but cost ×5. Fits offline jobs or high-value transactions, not every chat turn.

## Trade-offs interviewers ask about

1. **Is CoT always better?**  
   - No. Classification, extraction, and short factual QA may see no gain, or even get noisier. Switch it per task.

2. **Expose the process or hide it**  
   - Exposed: explainable and debuggable.  
   - Hidden: safety and experience. Use "conclusion + verifiable evidence" instead of a screen full of inner monologue.

3. **CoT vs tool calling**  
   - For arithmetic, library lookups, and compilation, prefer tools; CoT handles planning and orchestration.

4. **Relation to fine-tuning**  
   - You can fine-tune on step-annotated data to "reason better quietly"; still guard against learning a fake step-writing style.

## How FDEs use this in the field

- Split the eval set into "needs reasoning / doesn't need reasoning" and report scores separately.  
- High-value pipelines: CoT + validators (formulas, units, thresholds).  
- Latency-sensitive pipelines: answer directly by default; trigger a "slow thinking" second call only for hard cases.  
- Log policy: encrypt or truncate reasoning fields to satisfy compliance.  
- Be careful about showing ugly or wrong intermediate steps in demos — it shakes customer trust.

### Practicalities of writing good CoT prompts

- Require **numbered steps** and a separate final line `ANSWER:`.  
- Require assumptions to be listed explicitly; if the assumptions are insufficient, ask rather than compute anyway.  
- For table problems, require copying the key cells first and then computing, to reduce transcription errors.  
- Ban empty filler steps like "because I am an AI".

### Failure modes

- **Rationalization**: the conclusion comes first, the steps are invented afterward. Low temperature + tools can mitigate.  
- **Steps run long and out of control**: cap the number of steps, or stage it (plan / execute / check as three calls).  
- **Language-switching chaos**: fix the language strategy for steps and answers.

## Related notes in this knowledge base

- Concept notes: [09-Prompt Engineering](./09-prompt-engineering.md), [22-Inference-time compute](./22-inference-time-compute.md), [11-Why LLMs hallucinate](./11-why-llms-hallucinate.md)  
- Interview questions: [2. What happens when a large language model generates a reply](../../09-interview-questions/1-llm-and-ai-fundamentals/2-what-happens-when-an-llm-responds.md), [14. Hallucination mitigation approaches](../../09-interview-questions/1-llm-and-ai-fundamentals/14-hallucination-mitigation.md)

## Going deeper: when process supervision is worth it

If the steps can be verified automatically (arithmetic, compilation, rules), prefer tools and process-reward ideas; if only humans can check them, keep process display restrained. In enterprise customer service, "conclusion + cited evidence" beats a screen full of inner monologue in most cases.

### With o1-class products
The vendor may hide the raw thinking or give only a summary. When integrating, confirm: what lands in the logs, what counts for billing, and whether thinking can be turned off to save money.

## Recap

CoT is one form of inference-time compute: it can trade for accuracy, but also for risk and cost. A per-task switch, validators, and a display strategy — the trio decides whether it is worth turning on.

## Supplement: a CoT evaluation protocol

For every reasoning question:
1. record whether CoT was used;
2. record output tokens;
3. record whether the final answer was correct;
4. spot-check whether the steps agree with the conclusion (to catch rationalization).

Report "accuracy per thousand tokens", not accuracy alone — only then do you see the cost-effectiveness.

| Pattern | Fits | Watch out for |
|------|------|------|
| Short checklist | Business-rule questions | an overlong checklist eats the window |
| Long free-form CoT | Competition math | cost and leakage |
| Hidden thinking | External-facing products | log compliance |


> Reading tip: read this note alongside its neighboring concept notes; when discussing in the field, sketch a table before sinking into the details.

## References and sources

- Original synthesis: when to switch CoT on and off, cost, and display strategy.  
- Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*, 2022.  
- Wang et al., *Self-Consistency Improves Chain of Thought Reasoning*, 2022.  
- Blog posts and technical reports for later o1-class "inference-time compute" products (the concept carries over; implementations differ).
