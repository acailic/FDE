<!-- en-source: docs/10-概念课程/07-数据与SQL工程/13-去重与LSH.md sha256:e08b81cac1b61eaccf28df08a46bb05658957114147219f0e581943288a71067 -->
# Deduplication and LSH

One-line intuition: exact deduplication relies on stable keys and set operations; massive "nearly the same" duplicates call for similarity and approximations like LSH — define what counts as "the same record" first, then pick the algorithm.

## Intuition

Failed deduplication is a common upstream cause of data quality problems and AI hallucinations: five near-duplicate chunks of the same policy all get retrieved, and the model stitches together a contradictory answer.

Layers:

| Layer | Problem | Tools |
|------|------|------|
| Exact duplicates | identical byte-for-byte or after normalization | hashing, `DISTINCT`, unique constraints |
| Key-level duplicates | multiple rows under one business key | `ROW_NUMBER` to keep the latest, MERGE |
| Near duplicates | tweaked titles, OCR differences | similarity, MinHash/LSH, embeddings |
| Entity resolution | one customer under many names | rules + pairwise models, master data |

**LSH (Locality-Sensitive Hashing)**: makes similar items land in the same bucket with high probability, so candidate pairs can be found in sub-quadratic time. The classic combination: documents → shingles → MinHash signatures → LSH buckets → exact similarity (Jaccard/cosine, etc.) computed within each bucket.

```mermaid
flowchart LR
  D[Document] --> N[Normalization]
  N --> H{Type}
  H -->|exact| E[Hash dedup]
  H -->|near-duplicate| M[MinHash+LSH]
  H -->|semantic| V[Embedding ANN]
  E --> K[Retention policy]
  M --> K
  V --> K
```

Division of labor with vector ANN: LSH/MinHash targets literal near-duplicates; embeddings target semantic closeness. Enterprise corpora usually want both: literal deduplication first to cut the noise, then semantic retrieval.

## Worked example (numbers/scenarios)

**Scenario A: loading a knowledge base**

1. Strip HTML navigation, collapse whitespace, normalize Unicode  
2. Compute SHA256 over the body → exact collisions get dropped outright  
3. MinHash estimates Jaccard > 0.9 → flag as near-duplicate; keep the "latest authoritative source" by human review or by policy  
4. Chunk and embed the rest  

**Scenario B: exact deduplication in an event stream**

Kafka at-least-once → write with a unique constraint on `event_id`; within a window, a Bloom filter guards against hot duplicates (watch for false positives).

**Scenario C: customer master data**

"Zhang San / Zhang San with a stray space / +86 phone numbers" — rule-based normalization plus pairwise matching. This is not purely LSH, but it belongs to the deduplication family; the FDE must pull in the master-data owner rather than let the pipeline "guess a merge" with no audit trail.

| Method | Complexity intuition | Risk |
|------|------------|------|
| All-pairs similarity | O(n²) | unusable at millions of records |
| LSH candidates | near-linear to sub-quadratic | badly tuned parameters miss pairs or over-generate them |
| ANN embeddings | near-linear | semantic false friends, version drift |

**Number sense**: comparing 1 million documents pairwise ≈ 5×10¹¹ pairs; only when LSH compares each document against a few dozen in-bucket candidates does it become engineering-feasible.

## Trade-offs interviewers ask about

1. **Why not do all deduplication with embeddings?**  
   - They are expensive, tied to the model version, and for copies that changed a few words not necessarily more reliable than MinHash.  
   - Layering literal and semantic matching is more robust.

2. **Can a Bloom filter be treated as the truth?**  
   - It can decide "definitely not present"; "possibly present" needs confirmation against the source. Never make it the only ledger.

3. **Which record does deduplication keep?**  
   - Policy first: latest, authoritative source, longest, human-designated. The algorithm does not do politics.

4. **Jaccard vs cosine?**  
   - Set-shaped shingles use Jaccard; vector spaces use cosine/dot product. Never mix metric thresholds.

## How FDEs use this in the field

1. On arrival, sample and measure the duplication rate: report one number for exact and one for near duplicates.  
2. Define "same document" rules and a retention policy for the AI corpus, and write them into the runbook.  
3. Keep the pipeline idempotent: reruns of the deduplicated result table converge.  
4. Evaluate: deduplication that is too strict kills legitimate similar clauses (the false-kill rate must be measured).  
5. Talking point: "Define sameness first, then talk hashing."

## Related notes in this knowledge base

- Same track: [SQL window functions](./01-sql-window-functions.md), [data quality and validation](./02-data-quality-and-validation.md), [idempotent data pipelines](./03-idempotent-data-pipeline.md), [Spark internals and performance](./11-spark-internals-and-performance.md)  
- Retrieval: [ANN approximate nearest neighbors](../02-retrieval-and-agents/06-ann-approximate-nearest-neighbor.md), [chunking strategy](../02-retrieval-and-agents/04-chunking-strategies.md)  
- Foundation: [Data engineering foundations course](../../05-skill-building/data-engineering-foundations-course.md)

## Going deeper: parameters, evaluation, and master data

### MinHash/LSH parameter intuition
Signature length ↑ → steadier but costlier estimates; band and row settings govern candidate recall. Build precision-recall curves on a labeled near-duplicate set — no deciding on gut feel.

### Normalization checklist
Lowercasing, full-width vs half-width forms, removing template headers and footers, stripping tracking parameters from URLs, code-block hashing policy — normalization sets the ceiling on what counts as an "exact duplicate".

### Ordering versus chunking
Deduplicate at document level first, then chunk; the other way around, near-duplicate chunks explode and pollute the index.

### Master data politics
Merging customer entities must be reversible and auditable; automatic "merges" inside the pipeline can create compliance and customer-support disasters.

### Recap
Deduplication is policy + statistics + evaluation. LSH is only a mass candidate generator, not the final truth.

## Quick checklist and a one-week rollout

### 60-second self-check on arrival
-  Are success criteria measurable and alertable?
- On failure, can it block downstream or degrade instead of staying silent?
- Do key objects have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Do security and privacy controls ship in the same iteration as the feature, rather than as stickers at go-live?

### Suggested one-week rhythm
| Day | Action |
|----|------|
| D1 | Map the current state and the blast radius; name the authoritative sources/identities/boundaries |
| D2 | Set minimal acceptance numbers and counterexamples (should-fail cases) |
| D3 | Land the minimal control or a pipeline slice |
| D4 | Validate with real-scale data/red-team samples |
| D5 | Write the runbook, customer communication points, and residual risks |

### The 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally rollback/gates. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (repeated for emphasis)
- Only a happy-path demo, no negative tests  
- Retries/automation amplifying the incident (missing idempotency or a kill switch)  
- Treating the prompt/the document as the only enforcement point  
- Metrics that cannot be computed or that nobody watches  
- Cost, quality, and security split into three mutually contradictory voices  

### The handoff line to upstream and downstream
"The exit from this concept note is gates you can write into an SOW and operating instructions you can stand on-call with; the next note keeps filling in adjacent capabilities."

## References and sources

- Original synthesis: exact/near-duplicate/entity-level deduplication and LSH as used in AI corpus governance (this note).  
- The classic MinHash / LSH ideas (implementation libraries and parameters follow the project).  
- The ANN and chunking notes in this knowledge base.  
- Reminder: deduplication is product policy plus algorithms; drop either side and it fails.
