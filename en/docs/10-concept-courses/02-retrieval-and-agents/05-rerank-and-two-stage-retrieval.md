<!-- en-source: docs/10-概念课程/02-检索与Agent/05-重排与两阶段检索.md sha256:e62cab8a915947d2755b9c561b14fd52a086f0198608de61753881215add7dfb -->
# 05 · Rerank and two-stage retrieval

## Intuition in one sentence

**Cast a wide net first, then pick carefully** — cheap, fast retrieval answers "is it there?"; the pricier rerank answers "who comes first?"

---

## Intuition

Information retrieval has used a two-stage architecture for a long time; RAG simply wires it in front of the LLM:

1. **Stage 1 · Retrieval**: use ANN, BM25, or hybrid search to fetch top-N (commonly 50–100) from a corpus of 100k to 100M entries  
2. **Stage 2 · Rerank**: use a more interactive model to score and rank those N items, sending only the top-k (commonly 3–8) into the prompt  

Key constraint: **reranking cannot resurrect a document that was never retrieved**. If the truly relevant item never entered N in the first place, no cross-encoder can help. So "not enough recall" goes back to hybrid search, chunking, and rewriting; "the relevant item sits at rank 30" is when reranking comes first.

```mermaid
flowchart LR
  Corpus[Corpus] --> S1[Retrieve top-N]
  S1 --> S2[Rerank top-k]
  S2 --> Asm[Assemble context]
  Asm --> Gen[Generate]
```

| Rerank method | Mechanism | Latency/cost | Fits |
|---------------|-----------|--------------|------|
| Cross-encoder | Jointly encodes the query and document with interaction | Medium | The default first choice |
| Dedicated rerank APIs | Hosted cross-encoders | Medium, billed per item | When you need to ship fast |
| LLM as judge | Prompt the model to score / pick the top | High | Complex relevance definitions |
| Business-rule fusion | Freshness, channel, clicks | Low | Strong business priors |

Production must design **timeout fallback**: when the 100ms rerank budget runs out, return the fused-score ordering and log `rerank_skipped`. The whole chain returning a 504 because of reranking damages customer trust far more than "ranking is slightly worse."

---

## Worked example

**Scenario**: banking policy Q&A. Hybrid retrieval with N=80; human annotation shows the truly relevant items usually land at ranks 12–45.

| Metric | Top-5 without rerank | Top-5 with cross-encoder rerank | Notes |
|--------|----------------------|---------------------------------|-------|
| Hit@5 | 0.61 | 0.84 | Order gets corrected |
| Business answer accuracy | 0.66 | 0.82 | Cleaner context |
| P95 increase | — | +90~150ms | At N=80 |
| Empty-result rate | Same as left | Same as left | Reranking doesn't change empty recall |

**Sample LLM-rerank prompt (illustrative)**: given the question and 20 candidates, require a JSON list of ids in ranked order as the only output; rewriting the text is forbidden. N should be ≤20, or cost and latency spin out of control.

**Negative example**: raising N to 500 "for more accuracy" pushes rerank P95 to 1.2s, and users think the system is down. The right move is improving stage-one quality, not inflating N without limit.

**And diversity**: multi-query rewriting produces near-duplicate chunks; deduplicate by `doc_id` + fingerprint both before and after reranking, so the top-5 isn't really five ways of cutting the same paragraph.

---

## Trade-offs interviewers ask about

**Q: When can you skip reranking?**  
A: When the top-k business metric is already met and latency is tight. Reranking is an optimization, not a religious ritual.

**Q: Cross-encoder vs. LLM judge?**  
A: For most enterprise document Q&A, a small/medium reranker suffices. An LLM judge fits cases where "the relevance definition is highly business-specific" (e.g. must be the same jurisdiction, same product generation) and N is small.

**Q: Should reranking see permissions?**  
A: Permissions should be filtered before retrieval. The rerank stage should never see documents the user lacks permission for; don't fantasize about using reranking to "rank away" sensitive documents either.

**Q: How do you prove reranking is worth it?**  
A: Offline comparison of nDCG/MRR/business accuracy, plus online A/B on P95 and the rate of users asking follow-up questions.

| Trade-off | Light | Heavy |
|-----------|-------|-------|
| N | 20–40 | 100+ |
| Model | Small reranker | LLM judge |
| Fallback | Required | Required |
| Dedup | Simple doc_id | Fingerprint + title normalization |

---

## How FDEs use this in the field

In the architecture review, draw "retrieval service / rerank service / generation service" as three boxes with clear SLAs: e.g. retrieval 80ms, rerank 120ms, streaming generation TTFT 1.5s. Make explicit that the fallback switches are controlled from the config center, not by code changes.

Talking point for the business side: the extra ~0.1 second buys fewer "looks right, actually isn't" paragraphs going into the model, and therefore fewer confidently wrong citations.

Suggested acceptance package:

- Offline comparison table with and without rerank  
- Timeout fallback drill records  
- 20 top-k samples each, before and after rerank (for humans to look at)  

---

## Related notes in this knowledge base

- Same folder: `03-混合检索Hybrid-Search`, `06-ANN近似最近邻`, `22-查询改写扩展与HyDE`, `27-ColBERT晚交互检索`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview: `13.rag搜索准确性.md`

---

## Engineering the rerank service

- **Batching**: one query scores N candidates in a batch, cutting HTTP overhead  
- **Caching**: short-TTL cache of rerank results for high-frequency queries (mind the permission key)  
- **Model hot standby**: if the primary reranker fails, switch to the fused score instead of a 500  
- **Feature fusion**: you can add "freshness" and "business weight" into the final score — don't trust the model alone  

## Handoff to generation

For the order items enter the context after reranking: most relevant first, or a stable sort by citation number, with the prompt explaining how to read it when the numbering doesn't imply relevance. Unify the team convention — one person sorting by score and another by time makes evaluations jittery.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three go-live gate metrics?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to an FDE's daily work than merely bookmarking the article.

---

## References and sources

- Original synthesis: the boundary of responsibilities in two-stage retrieval for RAG, its metrics, and fallbacks (this note)  
- The classic use of cross-encoder reranking in passage retrieval (MS MARCO context)  
- Managed Rerank APIs and open-source reranker model cards (consult when selecting)
