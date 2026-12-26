<!-- en-source: docs/09-面试题/1.LLM和AI基础/13.rag搜索准确性.md sha256:bce63ed20cacf3447228bd36f7ffd53cd118939578b0145123fbc6816a4dc275 -->
# Why does vector search return “relevant but wrong” results? How do you fix it?
Cosine similarity measures **topical closeness**, not result correctness. Behind most RAG accuracy problems sits a failure-mode taxonomy and a hybrid-search-plus-reranker solution stack, and interviewers expect you to command both fluently.



> **13 Why does vector search return “relevant but wrong” results? How do you fix it?**

>
> **In one sentence: embeddings measure topical similarity, not answer relevance — so “relevant but wrong” is the system running exactly as designed. The solution is to add the missing signals: hybrid search (BM25+vector search) for exact terms; metadata filters for version and geography; then a cross-encoder reranker for negation and attribute mismatches.**

## How to approach it
Open with one crisp sentence on the root cause (embeddings measure topical similarity, not answer relevance), then list the concrete failure modes and match each one to its fix.
This question comes up constantly in interviews at retrieval-focused companies; it separates candidates who have actually debugged a RAG system from candidates who have only watched tutorials.

### Strong reference answer
**Root cause**: an embedding model compresses each passage into a single vector, optimized so that topically similar texts sit close together in vector space. “Relevant but wrong” is the system doing exactly what its design objective says. Example: for the query “What is our 2024 parental-leave policy?”, the vectors will score the 2021 policy passage, sick-leave passages, and the Canadian employee handbook as highly similar — even though the user is in the US. Cosine similarity has no concept of “correct, current, applicable”; it only judges distance in vector space.

**Recurring failure modes**
- **Exact-match blind spot**: embedding models handle identifiers poorly: part numbers, error codes, personal names, internal abbreviations. Query “Error AX-413” and the vectors return a pile of generic text about errors; keyword search hits the target precisely.
- **Attribute confusion**: the entity is right, but the attribute/version is wrong: 2021 vs 2024 policy, v2 vs v3 document, US terms vs EU terms.
- **Negation and direction are indistinguishable**: “customers who churned” and “customers who renewed” produce almost identical embeddings.
- **Domain jargon mismatch**: out-of-the-box embedding models have never seen your internal product names, so they can only cluster on the generic words around them.

> How to diagnose: look at the failure symptom first, then apply the matching fix

```mermaid
flowchart TD
    A{Wrong retrieval results?} --> B{Missing ID/code?}
    B -->|Yes| C[Hybrid search: BM25+vector, RRF result fusion]
    A --> D{Wrong version/date/geography?}
    D -->|Yes| E[Metadata filtering: hard WHERE conditions]
    A --> F{Negation flipped, attributes swapped?}
    F -->|Yes| G[Cross-encoder reranking over the top 50 candidates]
    A --> H{Abbreviation or pronoun ambiguity?}
    H -->|Yes| I[Query rewriting]
    A --> J{Heavy internal proprietary terminology}
    J -->|Yes| K[Fine-tune the embedding model, consider this last]
```

## Deployment priority: the fix stack in go-live order
1. **Hybrid search**: run BM25 keyword search and vector search together and fuse the two result sets (reciprocal rank fusion, RRF, is the industry standard). Keyword search catches exact identifiers; vector search handles paraphrase. This is the production default and the highest-ROI fix.
2. **Metadata filtering**: version, date, geography, and product are hard filter conditions — do not hope the similarity algorithm tells them apart on its own. The 2021-vs-2024 policy problem belongs to a WHERE filter clause, not to embeddings.
3. **Reranking**: a cross-encoder reads the query and the candidate document together (no separate encoding) and re-scores the top ~50 candidates. It catches negation and attribute mismatches that bi-encoder embeddings cannot see. Costs about 50-200 ms and buys a large precision gain.
4. **Query rewriting**: expand abbreviations, resolve pronouns from conversation history, generate multiple keyword variants, then send it all to retrieval.
5. **Fine-tuning the embedding model**: the last resort, for heavy internal proprietary terminology; it needs labeled [query-document] pair data, and every model update forces re-embedding of the entire corpus. Try a reranker first — fine-tuning embeddings carries a heavy operational cost.

> **The fallback meta-strategy**: build a retrieval eval set of 50-100 real queries with the relevant passages labeled; track Recall@k continuously. Every change must be quantified by metrics, not by gut feeling.

### Interviewer follow-ups
- **Why can a reranker catch what the embedding model misses?**
A bi-encoder compresses each of the two texts into its own vector independently and only then compares similarity; a cross-encoder lets the query and the document interact at the token level through attention, so details like negation words and version numbers are not flattened away in advance.
Take the 2024-policy example: in a bi-encoder, “2024” is just one token among many, compressed and merged into the whole-text vector, and its angle is nearly indistinguishable from the 2021 version's vector — no threshold can tell them apart.
In a cross-encoder, the query's “2024” and the document's “2021” sit in the same attention pass, the tokens perceive each other directly, and the model sees the contradiction outright.
> The core difference: a bi-encoder **compresses first, compares later**; a cross-encoder **interacts first, compresses later**. Every failure mode above traces back to this architectural difference.

- **When is fine-tuning the embeddings actually warranted?**
Large-scale domain terminology mismatch; the eval set keeps reporting large numbers of the same class of error; you have labeled query-document training pairs on hand; and you accept the operational overhead of “re-embedding the entire corpus.”

- **How do you set k and the chunk size?**
Tune them experimentally against a retrieval eval set; there is no universal value.

### Common wrong answers
1. Swapping in a “better embedding model” as the only fix; a stronger embedding model still cannot do exact matching, and it still does not solve version filtering.
2. Not knowing terms like hybrid search and reranker; in interviews after 2025 this is a clear deduction.
3. Trying to solve version and date confusion with similarity instead of hard metadata filters.
4. Not evaluating the retrieval stage separately, lumping it together with LLM generation; conflating retrieval with generation is the classic RAG debugging mistake.

## Key takeaways
1. Cosine similarity measures **topical closeness**, not result correctness; the fix is to add the signals embeddings lack, not simply to swap in a better embedding model.
2. Hybrid search + metadata filters handle identifiers and versions; cross-encoder reranking handles negation and flipped attributes.
3. **Always test the retrieval stage separately with an eval set and watch Recall@k — do not judge only the final LLM output.**

> One important addition: the fix stack itself is correct, but the diagnostic order matters as much as the deployment order.
> Before wiring in the reranker, confirm the correct passage already appears among the top 50 candidates.
> If Recall@50 is itself poor, no reranker can save you. A reranker can only improve precision **on top of an adequate candidate set**; it cannot conjure passages that hybrid search never retrieved in the first place.
