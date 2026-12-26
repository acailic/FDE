<!-- en-source: docs/10-概念课程/02-检索与Agent/04-切块策略Chunking.md sha256:b8ea2e4103030c9578f08e267f4d98360a7d20a4972bdf9219f7085861326e44 -->
# 04 · Chunking strategies

## Intuition in one sentence

**The atom of retrieval is the chunk, not the file** — cut at the wrong boundaries and you hand the model a pile of mangled evidence, then ask it to rule on the case.

---

## Intuition

Chunking determines three critical things: **retrieval granularity**, **evidence completeness**, and **index and window cost**. The user asks a business question, but the system matches chunks; at generation time it cites chunks too. So "the PDF has 200 pages" doesn't matter — what matters is what kind of retrievable atoms those 200 pages become.

A comparison of common strategies:

| Strategy | Fits corpus | Strength | Risk |
|----------|-------------|----------|------|
| Fixed length + overlap | Quick starts, weakly structured corpus | Simple to implement | Cuts through tables, clauses, code |
| By heading/paragraph structure | Manuals, policies, wikis | Natural boundaries | Depends on parsing quality |
| By semantic boundary | Long, messy documents | More coherent topics | Complex to tune and implement |
| By business object | Contract clauses, tickets, FAQs, APIs | Often the best results | Requires understanding the domain structure |
| Parent-child / multi-granularity | Need precise locating and wide context | Fine-grained recall; generation reads the parent chunk | More complex pipeline |

Bind metadata to every chunk: `doc_id, section_path, page, acl_tags, updated_at, version, source_uri`. Permissions, freshness, and citation trace-back all hang off the chunk, not off "one vector for the whole file."

```mermaid
flowchart LR
  Doc[Source documents] --> Parse[Parse and clean]
  Parse --> Chunk[Chunk]
  Chunk --> Meta[Attach metadata]
  Meta --> Index[Embedding / keyword index]
  Index --> Eval[Regression on the eval set]
```

Overlap reduces missed recalls where "the answer falls across the cutting seam," at the cost of extra storage and duplicate hits. Tables, ordered lists, and code blocks should be kept **whole wherever possible**, or first converted into "one readable line per record" before splitting. Scans and complex layouts must go through document parsing first (see note 31), otherwise chunking just amplifies OCR errors.

The chunking strategy itself must be **versioned**: `chunk_strategy=struct-v3`. Changing the strategy = changing the index: it must be rebuilt and regression-tested on the eval set — never quietly change the knife in production.

---

## Worked example

**Scenario A: employee handbook PDF (well-structured)**  
Split by "part / chapter / article"; target chunk length about 200–600 Chinese characters; `section_path=attendance-management/Article 12`; write the clause title at the head of the chunk so chunks don't lack their subject.

**Scenario B: price lists and rate tables**  
Never cut across with fixed tokens. One table per chunk, or objectify into "one rate per row"; append the column names to the text: `channel=online; rate=0.6%`. Otherwise retrieval hits half a row of numbers and the model reads out the wrong rate.

**Scenario C: support tickets**  
Aggregate by ticket ID; keep the "symptom / cause / handling / outcome" fields inside the chunk. A pure 500-character cut splits the outcome into the next chunk, so "only the symptom gets retrieved."

**Scenario D: API references**  
Take the endpoint as the atom: path, method, parameters, examples, and error codes in the same chunk. The error-code table can be split at a second level, but it must carry the parent endpoint metadata.

**Comparison experiment (put it in the POC)**:

| Approach | recall@5 | Clickable-citation rate | Indexed chunk count |
|----------|----------|-------------------------|---------------------|
| Fixed 512+50 overlap | 0.71 | 0.62 | 1.0× |
| By heading structure | 0.83 | 0.88 | 0.9× |
| Clause objectification | 0.89 | 0.93 | 1.1× |

The numbers are illustrative: the point is to **run this table on the customer's corpus**, not to memorize rules of thumb from the internet.

---

## Trade-offs interviewers ask about

**Q: How big should a chunk actually be?**  
A: There is no universal number. For Chinese policy documents, start around a 256–512 Chinese-character equivalent length, but semantic completeness comes first. Too big and noise enters the window; too small and context and subject go missing.

**Q: Should we adopt semantic chunking / late chunking?**  
A: Not until the baseline (structure-based splitting + metadata) runs stable and its evaluation is done. Upgrade only when bad cases prove it's a "boundary problem."

**Q: Multiple vectors per chunk or one?**  
A: One vector per chunk by default. Multiple representations (title vector + body vector) are an optimization, needing extra storage and fusion logic.

**Q: Does changing chunking require downtime?**  
A: Best practice is a blue-green index: build a new collection with the new strategy, evaluate, then switch traffic; keep the old index around as a rollback window.

| Trade-off | Small chunks | Large chunks |
|-----------|--------------|--------------|
| Location precision | High | Low |
| Evidence completeness | Easily missing context | More complete |
| Window efficiency | Can pack multiple chunks | One chunk eats the budget |
| Index size | More chunks | Fewer chunks |

---

## How FDEs use this in the field

For the on-site workshop pick three real customer document types: (1) well-structured policies, (2) table-heavy documents, (3) tickets/emails. Show the retrieval difference between "fixed cutting that slices through tables" and "object-style cutting" live, and let the business vote.

Deliverables to write into the project scope:

- Chunking strategy spec (including table/image/header-footer rules)  
- `chunk_strategy` versioning and rebuild runbook  
- Interface contract with the parsing pipeline (a parse failure must not silently chunk garbage text)  
- Eval set annotated with "which section the expected citation should land in"  

A common dispute: engineering says "we split at 500 characters, that's RAG done," the business says "wrong clause answers mean the model is bad." The FDE must be able to point at the root cause: the chunking boundaries.

---

## Related notes in this knowledge base

- Same folder: `01-RAG检索增强生成`, `21-GraphRAG与Contextual-Retrieval`, `31-文档解析与抽取`, `25-索引新鲜度与陈旧窗口`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md), the "chunking" section  
- Interview: `16.rag系统上下文组装.md`

---

## Chunking and the citation experience

When users click a citation they expect to land on "the right section," not page 1 of the PDF. So chunk metadata must map back to:

- Page number / anchor / heading path  
- Source URI and version  
- Character offsets for highlighting (if available)  

A frontend that shows "Section 3.2 · Return window" builds more trust than a bare `chunk_9182`.

## Multi-granularity strategy sketch

| Layer | Granularity | Use |
|-------|-------------|-----|
| Child chunk | Sentence/short paragraph | Precise retrieval |
| Parent chunk | Section/clause | Context fed to the LLM |
| Document summary | Whole-document level | Routing and filtering |

Implement single granularity first; add parent-child only when the evaluation falls short. Avoid building a three-layer index in week one that nobody maintains.

---

## References and sources

- Original synthesis: choosing chunking strategies by enterprise document type, and versioned rebuilds (this note)  
- Public engineering practice such as parent-child indexing / Contextual Retrieval (further reading)  
- In this knowledge base: [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
