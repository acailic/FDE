<!-- en-source: docs/10-概念课程/02-检索与Agent/24-Embedding版本与漂移.md sha256:53b480219f0b8efb5fa6f230b0edc2c8bdd6f52a2828cee3ea559686d9e2fb60 -->
# 24 · Embedding versions and drift

## One-sentence intuition

**The vector space can change its coordinate system** — the moment the model changes version, the old index and new queries no longer share the same set of "meanings"; without a rebuild, the system quietly gets dumber.

---

## Intuition

An embedding model decides how text maps into a vector space. Switching models, a same-vendor upgrade of dimensions/training data, even a change in normalization all cause **representation drift**: old vectors and new query vectors become incomparable, or comparable but degraded.

Sources of drift:

| Source | Example | Consequence |
|--------|---------|-------------|
| Model switch | vendor A → B, or open-source | Full re-embedding required |
| Silent upgrade | hosted API backend changed | Recall drops for no visible reason |
| Preprocessing change | tokenization, lowercasing, HTML stripping | Partial drift |
| Domain shift | corpus topics change drastically | The old space no longer fits new terms |
| Mixed-language strategy change | translate-then-embed vs embed directly | Ranking distribution shifts |

```mermaid
flowchart LR
  Ver[embed_model + version] --> Build[build index]
  Build --> Pin[version pinning]
  Pin --> Mon[monitor recall and score distribution]
  Mon -->|drift alert| Rebuild[rebuild / blue-green switch]
```

Engineering discipline: write `embedding_model`, `embedding_version`, `dim`, `metric` into the index metadata; validate consistency on the query path; forbid silently mixing "new model querying an old index" (unless an alignment layer has been built — rare in enterprises).

---

## Worked example

**Incident postmortem (typical)**: a hosted embedding was not pinned; after the vendor upgraded, internal hit@5 fell from 0.86 to 0.71, and the business thought the "LLM got dumber". The root cause was in retrieval.

**Response**:

1. Immediately pin back to the old version, or switch to the old index read-only  
2. Re-embed everything with the new model into a new collection  
3. Blue-green the traffic once the eval-set regression passes  
4. Watch whether the score-distribution histogram shifts as a whole  

**Cost feel**: 1 million chunks x the new model's price — a rebuild can run from several hundred to several thousand dollars, plus compute time; put it in a change window, not a late-night hot fix.

**Compatibility tricks (limited)**: even when dimensions match and the vendor claims compatibility, still sample-eval; do not skip regression because of a "drop-in replacement" claim.

---

## Trade-offs interviewers ask about

**Q: Can old and new vectors share one store?**  
A: Default no. Different spaces make nearest neighbors meaningless. Separate collections or a full rebuild.

**Q: How do you monitor drift?**  
A: A fixed probe query set run daily for hit/score distributions; alerts on embedding-model version-change events; the business-side empty-result rate.

**Q: Is fine-tuning the embedding worth it?**  
A: Consider it when domain vocabulary is extreme and the baseline is not enough; versioning and a rebuild pipeline must be ready first.

| Trade-off | Chasing new models | Pinning versions |
|-----------|--------------------|------------------|
| Effect ceiling | Possibly higher | Stable |
| Ops | Frequent rebuilds | Peace of mind |
| Risk | Silent regressions | Missing improvements |

---

## How FDEs use this in the field

Put the embedding version into change management and the go-live checklist. Turn off "auto-upgrade" together with the customer's cloud account. State the model id and date in the POC report.

Hand over a rebuild runbook: who triggers it, how long it takes, how to roll back, the eval bar.

---

## Related notes in this knowledge base

- Same directory: `02-向量数据库`, `06-ANN近似最近邻`, `25-索引新鲜度与陈旧窗口`, `01-RAG检索增强生成`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Interview: `6.什么是embedding语义搜索.md`  
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

---

## Change calendar

| Action | Requirement |
|--------|-------------|
| Switch embeddings | Dual index + evals + blue-green |
| Change preprocessing | Treat as a model switch; rebuild a sample |
| Vendor maintenance notice | Into change review; raise probe frequency |

## Probe set

A fixed set of 200 queries, run daily for hit@5 and average score. A ticket opens automatically when a threshold is broken. Detect drift before your users do.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you do not build this capability, what is the failure mode?  
2. What components does a minimal viable implementation need?  
3. Which three metrics gate the go-live?  
4. How does it interact with permissions, cost, and latency?  

Writing the answers into a decision memo is closer to FDE daily life than just bookmarking the article.

---

## References and sources

- Original synthesis: embedding version pinning and drift monitoring (this note)  
- Version and compatibility notes of the managed embedding APIs  
- The change-control ideas in this knowledge base's productionization checklist
