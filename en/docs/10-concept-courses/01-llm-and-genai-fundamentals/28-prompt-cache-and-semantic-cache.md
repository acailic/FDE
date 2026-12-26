<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/28-Prompt缓存与语义缓存.md sha256:23c1c1e16ad629628426a045dea3fce01f332e29f178aba9ae4fd0b69c1e7942 -->
# Prompt cache and semantic cache

One-sentence intuition: there are two kinds of cache — reusing "the computed result/billing for the same prefix" is prompt caching; reusing "answers to similar questions" is semantic caching. The former is infrastructure, the latter is product strategy, and misusing either produces wrong answers.

## Intuition

**Prompt caching (prompt cache / prefix cache)**  
For stable long prefixes (system prompt, tool schemas, large documents), reuse the KV or vendor-side prefix state to cut TTFT and input pricing. The hit condition is usually strict: **the prefix must match byte for byte** (or hash by chunk).

**Semantic caching**  
Turn the query into an embedding, and on a near-neighbor hit return the old answer or old intermediate result directly. The hit is fuzzy — it saves an entire generation but carries the risk of **reusing a wrong answer**.

```mermaid
flowchart TB
  Q[Request] --> SC{Semantic cache hit?}
  SC -->|yes and policy allows| Ret[Return cached answer]
  SC -->|no| PC[Model call with prefix]
  PC --> PCH{Prefix cache hit?}
  PCH -->|yes| Fast[Faster prefill]
  PCH -->|no| Full[Full prefill]
  Fast --> Gen[Decode]
  Full --> Gen
  Gen --> Store[Write to semantic cache per policy]
```

| Dimension | Prompt cache | Semantic cache |
|------|-------------|----------|
| Key | exact prefix | vector approximation |
| Wrong-answer risk | low (still computed live) | high (may reuse an old answer) |
| Main benefit | TTFT / input fees | whole-request cost and latency |
| Invalidation | prefix changes | TTL, knowledge updates, intent tiering |

## Worked example (numbers/scenarios)

**Prompt cache**  
System prompt + tool definitions = 4k tokens, 100 calls per minute. On a hit the input price is billed at the vendor's discount and TTFT drops from 2.5s → 0.8s (illustrative). A developer stuffs "today's date" at the very front of the system prefix → **a full miss every single day**. Volatile fields belong in the suffix.

**Semantic cache**  
"Can I return within a few days?" and "What's the return window?" should hit.  
"Can I return my order ORD-1?" and "ORD-2" must **not** hit just because the phrasing looks similar — strip/include entities in the key, or disable semantic caching for entity-bearing queries.

**Tiered policy**

1. Entity-free FAQ → semantic cache on;  
2. Contains account/order → disabled, or cache only the "policy paragraphs";  
3. Post-generation validation fails → don't write to the cache;  
4. Knowledge base update → drop the affected keys by document version.

## Trade-offs interviewers ask about

1. **Can semantic caching alone let you skip the LLM?**  
   - For part of the FAQ traffic, yes; personalized and high-risk requests, no.

2. **Nudge the threshold up to save more money?**  
   - Savings and wrong answers are positively correlated; set thresholds per intent.

3. **Does prompt caching leak across tenants?**  
   - Ask the vendor about isolation; be careful with self-built shared prefixes.

4. **What about HTTP / CDN caching?**  
   - They stack, but don't share carelessly when authorization headers or user state differ.

## How FDEs use this in the field

- Prompt structure: **stable long prefix first, volatile parts last**.  
- Observability: prefix hit rate, semantic hit rate, user negative-feedback rate after hits.  
- Run schema/safety checks before writing to the cache.  
- Versions: `prompt_ver`, `index_ver` go into the cache key.  
- Customer communication: keep the two caches straight to avoid the vague "we cache, so it's cheap" story.

### Implementation details

- Changing the embedding model = empty the semantic cache.  
- Multilingual: similarity thresholds may need per-language tuning.  
- Streaming first packet: a semantic hit can return instantly; statistically, don't fold it into one undifferentiated average with model TTFT.  
- Negative caching: briefly cache "unknown" answers to absorb bursts; keep the TTL short.

### Anti-patterns

- One global similarity threshold.  
- Caching full-text answers containing PII into a shared Redis with no encryption.  
- Stuffing usernames into the prefix.  
- Not invalidating after a knowledge update.

## Related notes in this knowledge base

- Concepts: [16-kv-cache](./16-kv-cache.md), [03-embeddings-and-vector-representations](./03-embeddings-and-vector-representations.md), [09-prompt-engineering](./09-prompt-engineering.md), [27-model-routing-and-cascading](./27-model-routing-and-cascading.md)  
- Interview questions: [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [1. What is a context window](../../09-interview-questions/1-llm-and-ai-fundamentals/1-what-is-a-context-window.md)

## Going deeper: key design template

```text
semantic_key = hash(intent, locale, index_ver, normalized_question)
# if an entity is detected → bypass the semantic cache
prefix_key = hash(tenant, prompt_ver, tools_ver, stable_prefix_bytes)
```

Putting versions in the key beats writing "remember to clear the cache" ops memos.

## Recap

Prefix caching saves prefill; semantic caching saves the whole generation. The former demands exactness, the latter controls risk. Per-intent policy and versioned keys are the core.

## Supplement: caching and compliance

A semantic cache may end up storing answers that contain PII. Requirements:
- encryption;
- TTL;
- tenant isolation;
- invalidation linked to users' right to deletion.

The token fees you save won't cover one privacy incident.


> Reading tip: read this note alongside the adjacent concept notes; in field discussions, draw the table first before sinking into details.

## References and sources

- Original synthesis: exact prefix vs the risk boundary of semantic approximation.  
- The cloud vendors' official Prompt Caching documentation.  
- Open-source semantic caching middleware designs and engineering blogs.  
- Inference literature on the KV cache / prefix sharing.
