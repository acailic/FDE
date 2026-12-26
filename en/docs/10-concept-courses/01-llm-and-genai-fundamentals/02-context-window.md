<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/02-上下文窗口.md sha256:456964cf6299661ed1518fbf00c2ae931919fdc200c8b2067cb4ae25021cf9f0 -->
# Context window

One-line intuition: the context window is the model's token budget for what it can "see in one forward pass"; exceeding it does not make the model a little dumber — the input gets truncated, rejected, or silently loses information.

## Intuition

**The context window** is the token limit the model can process in a single inference, typically including: the system prompt, tool/function schemas, retrieved chunks, conversation history, the current user input, and (for billing) the budget for the output it is about to generate.

Intuitively, treat it as **finite working memory**:

- Not an unlimited chat log;  
- Not "everything the model learned in training";  
- It is **what is explicitly placed into the sequence for this one request**.

Long windows (128k, 200k+) make "it doesn't fit" less frequent, but bring new problems: attention dilution, positional bias (lost in the middle), and prefill latency and cost rising roughly linearly with input.

```mermaid
flowchart TB
  subgraph WIN["context budget for a single request"]
    S[System / safety policy]
    T[Tool schemas]
    R[RAG / attachments]
    H[Conversation history]
    U[Current user message]
    O[Reserved output max_tokens]
  end
  S --> SUM[total used ≤ window]
  T --> SUM
  R --> SUM
  H --> SUM
  U --> SUM
  O --> SUM
```

**"Seeing" is not "using well"**: a window that is big enough only guarantees the content physically fits into the sequence; whether it actually gets cited correctly depends on prompt structure, retrieval quality, and position arrangement.

## Worked example (numbers/scenarios)

**Budget table (illustrative, window = 32k)**

| Slot | Tokens allocated | Notes |
|------|------------|------|
| System + safety | 1.5k | Stable prefix, cache-friendly |
| Tool definitions | 2.0k | Bloats quickly as tools multiply |
| RAG top-k | 12k | The biggest variable |
| History summary / last N turns | 8k | Needs a rolling policy |
| Current question | 1k | |
| Output reserve | 2k | Often forgotten |
| **Total** | **26.5k** | Headroom left for spikes |

**Scenario: a customer-service bot that "suddenly forgets the order number"**  
The logs show the history was truncated from the head, and the earliest order-number message was dropped. The root cause is not a broken model — it is a **FIFO truncation strategy with the wrong priorities**. The right fix: structured state (the order number) goes into a system-side "state block", and the history keeps only the most recent turns.

**Scenario: long PDF Q&A**  
Stuffing a 200-page PDF whole into a 128k window: TTFT goes from the 1-second range to several or even ten-plus seconds, and the answer can still miss chapters in the middle. Retrieval + citation is the sturdier choice, not "we have a long window, so stuff it all in".

## Trade-offs interviewers ask about

1. **A bigger window vs better retrieval**  
   - Bigger window: simple to implement, suited to reading short documents in full.  
   - RAG: scales to libraries of millions of words, but has its own retrieval failure modes. Most enterprise knowledge bases still lean on retrieval first, with long context as a supplement.

2. **Truncation strategy: drop the oldest vs drop the middle vs summarize**  
   - Drop the oldest: simple to implement; constraints and IDs get lost easily.  
   - Summarize: saves tokens; key numbers can get lost.  
   - Externalized state (DB / session object): higher engineering cost, but the most stable in production.

3. **Should the output reserve be deducted from the window?**  
   - Yes. A lot of "generation cuts off halfway" is `input + max_tokens > limit`.

4. **Do long-context models replace RAG?**  
   - Often overstated in product narratives. The FDE answer: they are complementary — hot data / short documents can go into the window whole; cold data / large libraries still go through retrieval; and you monitor for "lost in the middle"-type errors.

## How FDEs use this in the field

- Put a **context budget table** into the design doc; numbers beat slogans.  
- Do it for the key models first: a token-usage comparison plus a TTFT comparison over the same business trace.  
- Give key entities (user IDs, ticket numbers, permission roles) their own "state channel"; do not rely on the model's memory.  
- Over-window alerts: reject or degrade at the gateway layer instead of letting the vendor truncate silently.  
- In demos, proactively show the latency and accuracy comparison of "stuff it full vs retrieve" to manage customer expectations.

## Related notes in this knowledge base

- Concepts: [01-Tokenization and tokens](../../../../docs/10-概念课程/01-LLM与GenAI基础/01-Tokenization与Token.md), [16-KV-Cache](../../../../docs/10-概念课程/01-LLM与GenAI基础/16-KV-Cache.md), [22-inference-time compute](../../../../docs/10-概念课程/01-LLM与GenAI基础/22-推理时计算Inference-Time-Compute.md)  
- Interview questions: [1. What is a context window](../../09-interview-questions/1-llm-and-ai-fundamentals/1-what-is-a-context-window.md), [12. Exceeding the context window](../../09-interview-questions/1-llm-and-ai-fundamentals/12-exceeding-the-context-window.md), [16. Context assembly in a RAG system](../../09-interview-questions/1-llm-and-ai-fundamentals/16-rag-context-assembly.md)


## Going deeper: budget governance and long-context misconceptions

### Position arrangement in practice
Even when the window is big enough, the model's ability to follow instructions in the middle of the sequence can weaken. Practical arrangement advice:
- Put **hard constraints** (safety, permissions, output contract) in the system area and keep them short;
- Format **retrieved evidence** as lists / numbered items instead of long prose;
- For the **current task**, restate the success criteria once more near the end of the user message;
- For **history**, keep structured state first and verbatim wording second.

### The danger of "silent truncation"
Some stacks truncate the earliest content when the limit is exceeded, without raising an error. The symptom is the setup getting forgotten sporadically. Protections:
- Pre-check tokens at the gateway;
- Return an explicit error code to the application layer on overflow;
- Let the application layer decide whether to summarize, refuse to answer, or switch to a bigger-window model.

### Window strategy in multi-tenant setups
When one assistant serves multiple customers, the system prompts may differ. Do not assume that sharing a 128k window means every customer's manual can stay resident; load per tenant, and meter prefix-cache isolation.

### Eval set design
Long-context evals should include at least three types:
1. Needle: insert facts at random positions, then ask about them;
2. Multi-hop: the answer needs evidence from two places;
3. Distractor resistance: lots of irrelevant clauses mixed in.

A demo that only shows "it fits" is not enough to support a purchasing decision.

### Interaction with the output reserve
When `max_output_tokens` is too large, even a window that "looks big" may not fit the complete input. The product should expose "about N tokens of input remaining" rather than "you can keep typing".

## Recap

The window is working memory, not permanent memory. In delivery, manage the hard window, the effective window, and the output reserve together; externalizing state beats betting on very long context. Only by designing it in concert with RAG, KV cache, and truncation policy can you avoid "sporadic amnesia"-type incidents.

## References and sources

- Original synthesis: emphasizes the budget table, truncation priorities, and "seeing is not using well".  
- Liu et al., *Lost in the Middle*, 2023.  
- The official context length / max output notes in each model's model card.  
- Anthropic / OpenAI / Google public blogs and API documentation on long context (latest version is authoritative).
