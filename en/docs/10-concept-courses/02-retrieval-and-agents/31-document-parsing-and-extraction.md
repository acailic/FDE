<!-- en-source: docs/10-概念课程/02-检索与Agent/31-文档解析与抽取.md sha256:32ddb6e56b7f64c0bd34a7fc8cc48de286d10db5f21e9b490367c7d9156be1f7 -->
# 31 · Document parsing and extraction

## One-sentence intuition

**If you can't get to a clean text layer, everything downstream — vectors and agents alike — is garbage in, garbage out** — parsing is RAG's first mile.

---

## Intuition

Enterprise corpora are full of scanned PDFs, complex layouts, nested tables, headers and footers, text inside images, email attachments, slide decks. Parsing turns documents into structured text/chunks; extraction pulls out field-level information (amounts, dates, parties). The two are usually chained together in one pipeline, but their KPIs differ.

```mermaid
flowchart LR
  Raw[Raw documents] --> Detect[Type/language/scanned detection]
  Detect --> OCR[OCR/layout analysis]
  OCR --> Struct[Headings/paragraphs/tables/figures]
  Struct --> Clean[Strip header/footer noise]
  Clean --> Chunk[Chunk and index]
  Struct --> Ext[Field extraction]
  Ext --> Sys[Business systems]
```

| Challenge | Symptom | Countermeasure |
|------|------|------|
| Scanned documents | Garbled text, columns out of order | Layout model + manual spot checks |
| Tables | Misaligned cells | Preserve table structure / convert to CSV text |
| Multi-column layout | Wrong reading order | Reading-order model |
| Headers and footers | Pollute every chunk | Template-based removal |
| Text inside images | Missing information | OCR or multimodal |
| Encrypted/corrupted files | Pipeline failures | Quarantine zone and dead-letter queue |

Parse quality should be measured with **field-level/structure-level metrics**, not "it spits out text and that's good enough."

---

## Worked example

**RAG case**: a two-column contract PDF; a wrong reading order attaches Party A's obligations to Party B's section. Once retrieval hits, the model names the opposite responsible party.  
**Fix**: reading-order correction on the layout + chunking that turns clauses into objects + spot checks.

**Extraction case**: invoice field extraction feeding expense control. Metrics: field F1, zero tolerance for errors on key fields (amounts, tax IDs), a manual review queue.

**Pipeline SLA**: parse failure rate, average time per page, share of manual fallbacks. Linked to index freshness: a parsing backlog = stale retrieval.

---

## Trade-offs interviewers ask about

**Q: Can a multimodal model reading PDFs directly replace parsing and indexing?**  
A: Fine for small-scale interactive reading; large-scale retrieval still needs an indexable text layer and a cost-controlled pipeline.

**Q: Open-source or commercial parsing?**  
A: Blind-test tables and scans on the customer's sample set; total cost includes manual correction.

**Q: LLM or rules for extraction?**  
A: Rules/templates for stable layouts; LLM + validation for the long tail; dual channels for key fields.

| Trade-off | Fast and rough | Slow and accurate |
|------|--------|--------|
| POC | common | — |
| Production contracts/finance | dangerous | necessary |

---

## How FDEs use this in the field

Ask for the sample file pack in your first week on site (including the 20 "dirtiest" files). Accept the parsing POC and the generation POC separately, so passable generation can't mask terrible parsing.

Spell out in the scope which file types are supported and which types are explicitly not supported, to prevent scope creep.

---

## Related notes in this knowledge base

- Same directory: `04-切块策略Chunking`, `01-RAG检索增强生成`, `25-索引新鲜度与陈旧窗口`, `30-Text-to-SQL`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

---

## Sample set composition

- 5 standard digital PDFs  
- 5 scanned documents  
- 5 complex tables  
- 5 slide decks/emails  
- 5 files the customer thinks are simple but that are actually dirty  

Annotate each file with the expected heading tree and 3 key fields. Run a tender-style comparison of parsing vendors.

## The contract with chunking

Chunking can only be stable once the parse output schema is stable. Version the interface between the two, so a parsing upgrade can't silently change the reading order and dirty the whole corpus.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. Which three metrics gate the go-live?  
4. How does it intertwine with permissions, cost, and latency?  

Write the answers into a decision memo — that is closer to an FDE's daily work than merely bookmarking the article.

---

## Quick recap

The core of this note compresses into three sentences, ready to deploy on the spot in interviews or customer conversations:

1. **The essence of the problem**: what failure does this topic solve.  
2. **The default play**: what you usually do first in enterprise settings.  
3. **The escalation signal**: which metric or bad case triggers a heavier design.  

Using the tables and examples above, rewrite these three sentences in the language of your customer's industry; if you can't, the concept hasn't been internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Is it clear who owns what and where the data/tool boundaries are  
- Is there a regression-runnable evaluation or assertions  
- Are the trade-offs on latency, cost, and permissions explicit  
- Is there failure fallback/degradation and auditing  
- Is the terminology consistent with adjacent notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "read every note, yet go blank the moment you open your mouth on site."

---

## References and sources

- Original synthesis: responsibilities, metrics, and pipelines of enterprise document parsing and extraction (this note)  
- Documentation of open-source and commercial OCR / layout-analysis engines (tested during selection)  
- The corpus governance views in this knowledge base's RAG in practice: the essentials
