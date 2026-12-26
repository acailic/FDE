<!-- en-source: docs/09-面试题/2.RAG和Agent系统/9.行业术语导致检索失败.md sha256:86646162292aab728e58aab6f98d3de9251c8744f238b3b8fdb930cd26b60884 -->
# The customer's internal jargon is breaking retrieval. Fine-tune the embedding model, add a reranker, or rewrite the query?
Three viable fixes, one decision framework. The interviewer grades how you order the options (prefer the cheapest, most reversible one first) and whether you can articulate each option's cost in data, time and operational burden.



> **Question 09: The customer's internal jargon is breaking retrieval. Fine-tune the embedding model, add a reranker, or rewrite the query?**


> **In short: don't pick a favorite — climb the ladder from lowest cost to highest. First make sure BM25 is already in the system, then query rewriting with a glossary, then a reranker; only turn to embedding-model fine-tuning as a last resort when evaluations show jargon queries are still failing.**

## How to approach it
Don't pick a favorite; present a cost-graded ladder plus a diagnostic for judging which rung the problem lives on. First localize the fault: is the jargon problem on the **query side** (the user types “TPS report” while the indexed documents say “transaction processing summary”), on the **document side** (the embedding model maps internal acronyms to meaningless noise), or both? Pulling 20 failing queries for analysis usually locates it.

## Strong reference answer
```mermaid
flowchart TD
    A[Jargon breaking retrieval] --> B[Level 0: add BM25 hybrid retrieval]
    B --> C{Does recall on jargon queries meet the bar?}
    C -->|No| D[Level 1: query rewriting + glossary]
    D --> E{Does recall on jargon queries meet the bar?}
    E -->|recall passable, precision poor| F[Level 2: cross-encoder reranker]
    F --> G{Does recall on jargon queries meet the bar?}
    G -->|semantic gap remains| H[Level 3: fine-tune the embedding model]
    C -->|Yes| I[Stop, the fix works]
    E -->|Yes| I
    G -->|Yes| I
    H --> I
```

**Level 0: get BM25 into the system, no exceptions.**
Jargon and acronyms are exactly what lexical retrieval handles natively; if your system is vectors-only, hybrid retrieval may solve most of the problem within a day. Lead with this step — that is how a senior engineer thinks.

**Level 1: query rewriting / query expansion.** The cheapest semantic fix: an LLM pre-pass expands acronyms against a curated glossary (expanding “TPS” to “transaction processing summary”), generates 2-3 paraphrased variants, or decomposes complex compound questions; then run retrieval over all variants and fuse the results with RRF.
Cost: one extra LLM call (about 100-300 ms), negligible; **no training data needed**, shippable in days, and easy to roll back. A 200-entry glossary curated with the customer's domain experts is often the highest-ROI artifact of the entire project.
The document-side companion: context enrichment at indexing time — add a summary at the head of each chunk and spell out the acronym's full form at the start of the chunk.

The glossary is the heart of this step, and a real sample makes it vivid. “A 200-entry glossary” sounds like a lot of work, but in practice every entry is produced by one conversation with a domain expert. Here are 5 entries in real business format:
```
TPS     → transaction processing summary
P45     → employee offboarding process (not the UK tax form)
red route → tier-1 escalation path (Ops-team jargon; never appears in document titles)
Falcon → internal codename for the vendor payment system
comp check → Sales context: rate competitiveness comparison | HR context: compensation review
```

Every line came out of one conversation with a domain expert. The last two entries alone show why this file cannot be handed to an LLM to generate: “Falcon” has no business meaning outside the company, and “comp check” has two meanings depending on the department's context, so the rewrite step has to detect which workspace the user is in and expand accordingly.
An example of query-time rewriting logic: “why is my Falcon batch job stuck?”.
> ⚠️ Maintenance warning: when the sales team renames a business process, a stale glossary starts rewriting queries wrongly. So the glossary needs a designated owner and a periodic review cadence, or it will quietly corrupt retrieval.

**Level 2: the reranker.**
A cross-encoder reranker scores relevance finely with full attention over the query-document pair. But it has one critical limitation: **a reranker can only reorder the candidate set the upstream stage already recalled.** If the correct document containing the jargon never made it into the candidate set, the reranker cannot rescue it at all.
When it applies: `recall@50` is decent but `precision@5` is poor. Off-the-shelf models (Cohere Rerank, BGE reranker) can ship within days; even fine-tuning the reranker on a few thousand labeled samples still costs less than embedding-model fine-tuning.

**Level 3: fine-tune the embedding model.** The most expensive, final fix.
Train with contrastive learning on (query, relevant chunk) pairs — usually 1,000-10,000 pairs, extractable from click logs, eval annotation data, or LLM-generated synthetic data. The training goal: teach the model that “the P45 process” means the customer's employee offboarding process.
Cost: weeks, not days; produces a separate model artifact; every corpus update or model version change forces re-embedding the entire document set; risks regressing ordinary queries; and adds an ML-ops burden on the customer's side.
**Enable this only when Levels 0-2 have hit a ceiling on returns and the eval report keeps showing semantic-gap failures. At the same time, keep a set of ordinary-query test cases in place to watch for regressions.**

### Let the data decide
Prepare a standard eval set and split the queries into two groups: “jargon-heavy” and “ordinary”. Measure `recall@10` after each level of the ladder. When the jargon-query metrics and the ordinary-query metrics roughly align, stop climbing.

## Questions the interviewer may ask next
1. **Where do the fine-tuning pairs come from?**
> Mined hard negatives matter more than positives; generating synthetic queries per chunk with an LLM works remarkably well in practice.
2. **How is the glossary maintained?**
> The customer must name a maintenance owner; a stale glossary silently destroys retrieval quality.
3. **What if the latency budget rules out query rewriting?**
> Cache the expanded queries and move the enhancement to the document side, so the query path gains no added latency.

## Common mistakes
1. Jumping straight to embedding fine-tuning — it exposes that you never assessed the actual operational cost.
2. Not understanding the reranker's limitation: it cannot recall documents the upstream stage never surfaced.
3. Skipping the validation step of BM25 hybrid retrieval.
4. Attaching no evaluation to any step of the optimization, turning a clear ladder diagnosis into blind guess-and-check.

## Key takeaways
- Order fixes by cost and reversibility; the very cheap glossary + query rewriting combination often closes most of the jargon gap in a single afternoon.
- A reranker can only rerank what was already recalled; if the correct document never entered the candidate set, it is helpless.
- Embedding fine-tuning comes last: weeks of work, and every corpus or model change triggers a full re-embedding of all documents.

> **Editor's note**
> Embedding fine-tuning sounds impressively technical, but it is often the worst choice. It is the most expensive and the hardest to roll back; every corpus or model change lands a full re-embedding migration on the customer. Many people skip the low-cost options — a query-time glossary, acronym and synonym expansion — which often fill most of the jargon retrieval gap in a single afternoon. Reaching for the low-cost fix first shows you are thinking about the customer's operational burden, not just collecting flashy keywords for your resume.


> The glossary approach carries one maintenance landmine that often detonates only months later: acronym collisions. For example, “TPS” means transaction processing summary in Finance and something entirely different in Ops. A flat, global expansion glossary outputs both meanings at once and pollutes everyone's retrieval. Once the glossary reaches a few hundred entries, the expansion logic needs to be scoped by the query's department and source — far more work than the “one afternoon” estimate suggests.
