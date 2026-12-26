<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/26-自回归解码.md sha256:d78908ca728e63fdc7ee3768a57c5f61bbb159a5ece49d21c723d00a832be2bb -->
# Autoregressive decoding

One-sentence intuition: an LLM only ever commits to the next token at a time — it splits "writing an article" into hundreds of conditional predictions; parallelism speeds up prefill, but the main path of open-ended generation is still serial decoding.

## Intuition

**Autoregressive Decoding** means sequence generation follows:

\[
P(x_1,\ldots,x_T)=\prod_{t=1}^{T} P(x_t\mid x_{<t})
\]

Every new token depends on the prefix generated so far (and the input conditions). This explains:

- why output length almost linearly determines decoding time;  
- why an early wrong pick compounds ("wrong on top of wrong");  
- why the KV cache is critical;  
- why constrained decoding has to mask step by step.

The stages, once more:

| Stage | Parallelism | What the user perceives |
|------|--------|----------|
| Prefill | High (consumes the input) | TTFT |
| Decode | Serial, step by step | Speed of subsequent tokens |

**Speculative decoding**: a small model drafts several tokens, the large model verifies them in one pass — trading parallel verification for throughput; mathematically it still aligns with the large model's distribution (under the standard algorithm).

```mermaid
flowchart LR
  Pref[Prefill input] --> T0[sample x1]
  T0 --> T1[sample x2 | x1]
  T1 --> T2[sample x3 | x1:2]
  T2 --> More[...]
```

Non-autoregressive / diffusion language models are research and, partly, product directions, but today's mainstream text LLM APIs are still the autoregressive family.

## Worked example (numbers/scenarios)

**The ledger**: 60 token/s, and you need 600 tokens → about 10s of decoding, excluding TTFT. If the prompt demands an "exhaustive long essay", the latency budget blows up first. Mitigations: length limits, outlines, structured short fields.

**Error propagation**: pick the wrong entity name at token 5 and the next 500 tokens all revolve around the wrong name. Mitigations: look entities up with tools, low temperature, staged generation ("slots first, prose later").

**Streaming output**: doesn't reduce total compute, but lowers **perceived waiting**; a fast first packet plus a steady token rate feels better. Caveat: if downstream needs complete JSON, don't write it into the database mid-stream.

**Stop conditions**: `stop`, eos, max length, interruption on external validation failure. Poorly designed stopping → nonsense continuations or an exploding bill.

## Trade-offs interviewers ask about

1. **Can a whole sentence be generated fully in parallel?**  
   - Standard AR cannot; there is non-AR research, with quality/compatibility as separate questions. Speculative decoding is the practical compromise that only "looks parallel".

2. **What about beam search?**  
   - It keeps several hypotheses in parallel, still scales with length, and is rarely used for chat.

3. **How does temperature relate to AR?**  
   - It shapes each step's distribution; it doesn't change the AR structure.

4. **How does batching speed things up?**  
   - Continuous batching raises hardware utilization; it doesn't remove a single sequence's step-by-step dependency.

## How FDEs use this in the field

- Frame every latency discussion as "output tokens / speed + TTFT" estimates.  
- Design product copy and `max_tokens` jointly.  
- When you need strong structure: tool calling or constrained decoding, not parsing after long prose.  
- Streaming + cancel: when the user hits stop, the billed generation must abort.  
- Educate customers: if the stronger model is slower, total duration may get worse — look end to end.

### With agent multi-turn

Every tool return triggers a fresh prefill/decode. A slow agent is often **turns × AR**, not a single model that isn't big enough. Control the number of tool turns and the size of observations.

### Numerical stability and determinism

Greedy decoding is near-deterministic in most implementations, but bit-level identity across hardware is not fully guaranteed. Financial reconciliation should use business-level idempotency, not token-level bit-exactness.

### Compared with diffusion

Image diffusion denoises iteratively over many steps; text AR extends the sequence over many steps. Both are "multi-step", with different dependency graphs. Multimodal systems may stack the two.

## Related notes in this knowledge base

- Concepts: [07-temperature-top-p-and-sampling](./07-temperature-top-p-and-sampling.md), [08-constrained-decoding](./08-constrained-decoding.md), [16-kv-cache](./16-kv-cache.md), [04-transformer-intuition](./04-transformer-intuition.md)  
- Interview questions: [2. What happens when a large language model generates a reply](../../09-interview-questions/1-llm-and-ai-fundamentals/2-what-happens-when-an-llm-responds.md), [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [5. Explain temperature and top-p](../../09-interview-questions/1-llm-and-ai-fundamentals/5-temperature-and-top-p-explained.md)

## Going deeper: cancellation and billing

When the user hits stop, you should at the same time:
- cancel server-side generation;
- stop the billing meter from extending (per the vendor's rules);
- save the part already generated (if the product needs it).

Ignoring cancellation is a frequent cause of billing incidents.

## Recap

Autoregression explains the serial cost and error propagation. Length limits, streaming, constraints and tools are how the application layer coexists with the paradigm.

## Supplement: productizing output length

Offer "short/medium/long" in the UI and map it to `max_tokens` and prompt clauses. Handing the length choice to the user is often cheaper and more satisfying than having the backend guess.


## Practice exercise (optional)

1. Using this note's concepts, find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flow diagram three people can understand.  
3. Give that decision point 5 regression test cases (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and check it against your gaps.

## Glossary (this note)

Collect the terms that appear for the first time in this note into the team vocabulary list, so the same concept doesn't circulate under several names (mixing "hallucination / hallucination generation" or "alignment / calibration"). Terminology consistency is itself a collaboration-efficiency problem.

## References and sources

- Original synthesis: the latency ledger and error propagation.  
- The classic LM autoregressive factorization and modern surveys of LLM inference.  
- Papers on Speculative Decoding (Leviathan, Chen, et al.).  
- Public documentation on continuous batching in inference engines.
