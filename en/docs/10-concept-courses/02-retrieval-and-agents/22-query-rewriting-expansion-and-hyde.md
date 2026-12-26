<!-- en-source: docs/10-概念课程/02-检索与Agent/22-查询改写扩展与HyDE.md sha256:20985fc09bd98525fbf041172545a4dbb57e28ba5925607f6f41164a891aff54 -->
# 22 · Query rewriting, expansion, and HyDE

## One-sentence intuition

**How users ask is often not what you should search with** — first rewrite the question into a "search-engine-friendly" shape, and when necessary hypothesize an answer and chase its similarity.

---

## Intuition

Query-side optimization matters as much as index-side optimization. Common techniques:

| Technique | How it works | What it solves |
|-----------|--------------|----------------|
| Rewriting | Fix colloquialisms, complete entities, split into multiple questions | Unclear intent |
| Expansion | Synonyms and abbreviations expanded | Lexical mismatch |
| Multi-query | Generate K variants, search each, then fuse | Single-phrasing bias |
| HyDE | Have the model write a "hypothetical answer passage" first, then embed that passage for vector search | Question and documents differ greatly in style |
| Ask-back | Ask the user first when slots are missing | When hard guessing would hurt |

```mermaid
flowchart LR
  U[user query] --> W[rewrite/expand]
  W --> H{HyDE?}
  H -->|no| R[multi-route retrieval]
  H -->|yes| D[hypothetical document]
  D --> R
  R --> F[fusion]
  F --> RR[rerank]
```

Risks: rewrites drift from the original intent; HyDE hallucinates proper nouns that do not exist and drags retrieval off course; multi-query amplifies latency. Keep "the original query always on one route" as the anchor.

---

## Worked example

**Original query**: "that chip thing from last time — what did we end up deciding?"  
**Rewritten**: "the company's latest policy on GPU/accelerator chip procurement and export compliance (2025-2026)"  
**Multi-query**: three routes — compliance policy / procurement list / penalty rules  

**HyDE example**: for "how to reduce RAG latency", first generate a hypothetical passage in technical-notes style, then search the internal wiki — more effective when the wiki is written expository while the user is colloquial.

**Eval**: hit@5 before and after rewriting; manual sampling to see whether rewrites skew the meaning. Set `rewrite_confidence`; skip HyDE when it is low.

---

## Trade-offs interviewers ask about

**Q: Does HyDE worsen hallucination?**  
A: The hypothetical text never goes directly to the user; it is only a retrieval probe. Generation should still be grounded in real chunks. But a probe that is itself skewed drags recall down.

**Q: Multi-query every time?**  
A: Route it: short exact strings are not rewritten; only colloquial long questions get expanded.

**Q: Which comes first, this or reranking?**  
A: Rewriting/multi-query before recall; reranking after recall.

| Trade-off | No rewriting | Heavy rewriting + HyDE |
|-----------|--------------|------------------------|
| Latency | Low | High |
| Colloquial questions | Weak | Strong |
| Exact strings | Stable | May get rewritten into something worse |

---

## How FDEs use this in the field

In the POC, run a switch comparison: off / rewrite / rewrite+HyDE. Use the customer's real colloquial logs, not standard phrasings invented by engineers.

Add a circuit breaker in production: if the rewrite service times out, search directly with the original query.

---

## Related notes in this knowledge base

- Same directory: `03-混合检索Hybrid-Search`, `05-重排与两阶段检索`, `01-RAG检索增强生成`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview: `13.rag搜索准确性.md`

---

## Routing rules example

| Signal | Action |
|--------|--------|
| Matches a strong numbering pattern | No rewriting; boost keywords |
| Colloquial and > 20 characters | Rewrite + multi-query |
| Rare domain terms | Expand the synonym dictionary |
| Low rewrite confidence | Fall back to the original query |

## HyDE guardrails

The hypothetical text must never be shown to the user as the answer; enforce a length limit; detect fabricated internal document names, and if fabrication is found, degrade to plain rewriting.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you do not build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three metrics gate the go-live?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to FDE daily life than just bookmarking the article.

---

## Quick-reference summary

The core of this note compresses into three sentences, ready to call up on the spot in interviews or customer conversations:

1. **The problem**: what failure does this topic address.  
2. **The default play**: what enterprise scenarios usually do first.  
3. **The escalation signal**: which metric or bad case triggers a heavier solution.  

Using the tables and examples above, rewrite these three sentences in your customer's industry language; if you cannot, the concept has not been internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Is the owner and the data/tool boundary written down  
- Is there a regression-capable eval or assertion  
- Are the trade-offs on latency, cost, and permissions explicit  
- Is there failure degradation and auditing  
- Is the terminology consistent with adjacent notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "having read every note, then freezing the moment you open your mouth in the field".

---

## References and sources

- Original synthesis: a query-side optimization toolbox and its risks (this note)  
- The original HyDE paper (Hypothetical Document Embeddings)  
- Public practice of query rewriting in conversational search
