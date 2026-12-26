<!-- en-source: docs/10-概念课程/02-检索与Agent/21-GraphRAG与Contextual-Retrieval.md sha256:d31c666d2354ed0e74cc50a8405f7e3806227d367ea6e69b36091fea3f2be641 -->
# 21 · GraphRAG and Contextual Retrieval

## One-sentence intuition

**When "passage similarity" is not enough, feed entity relations and chunk-level context into retrieval** — fight fragmentation with structure.

---

## Intuition

Once standard vector RAG has chopped the world into chunks, multi-hop questions ("what is the compliance status of A's supplier?") and the "chunk missing its subject" problem surface. Two advanced routes come up often:

**GraphRAG-style**: extract entities and relations from the corpus into a graph; at retrieval time, expand a subgraph along the relations, then generate. Fits knowledge domains with strong entities and strong relations.

**Contextual Retrieval-style**: before indexing, have a model generate "a context statement situating each chunk within its document", then embed; this alleviates the retrieval failures caused by chunk isolation.

| Route | Core increment | Cost | Signal to use it |
|-------|----------------|------|------------------|
| Basic RAG | chunk vectors/BM25 | Low | single-hop factual QA |
| Contextual | chunk context prefixes | Medium (preprocessing) | chunks missing subjects, name confusion |
| GraphRAG | entity-relation reasoning | High (build + maintain) | multi-hop, relation-dense |

```mermaid
flowchart TB
  Doc[document] --> Chunk[chunking]
  Chunk --> Ctx[optional: contextualized rewrite]
  Chunk --> KG[optional: extract to graph]
  Ctx --> Index[index]
  KG --> Graph[graph retrieval]
  Index --> Ret[retrieval fusion]
  Graph --> Ret
  Ret --> Gen[generate]
```

Do not bring in a graph on day one for the resume keywords. Use bad cases first to prove whether what is missing is relations or chunk context.

---

## Worked example

**Contextual example**: chunk text: "this rate adjusts to 0.8% starting next quarter". After contextualization: "Section 2 of the Merchant Payment Agreement v4, the settlement rate for online channels... this rate...". The hit rate rises when searching "online settlement rate".

**Graph example**: ask "is the vendor supplying Project Northstar on the penalty list". Path: project → contract → vendor entity → penalty-list node. Pure vector search may only find the project intro or the list itself, with nothing connecting them.

**Cost**: graph extraction has errors and needs governance and versioning; contextualization adds one more model preprocessing pass and storage per chunk.

---

## Trade-offs interviewers ask about

**Q: Does GraphRAG replace vectors?**  
A: Usually it augments them. Leaf text may still need vectors/keywords.

**Q: What if extraction gets it wrong?**  
A: Human-review edges of critical types; keep links back to the sources; declare uncertainty at generation time.

**Q: How do you estimate ROI?**  
A: Count the share of multi-hop questions in the eval set; if < 10%, max out hybrid + contextualization first.

| Trade-off | Basic + hybrid | +Contextual | +Graph |
|-----------|----------------|-------------|--------|
| Engineering effort | Baseline | +1 | +3 |
| Multi-hop | Weak | Weak-medium | Strong |
| Ops | Low | Medium | High |

---

## How FDEs use this in the field

Show the customer two concrete bad questions: one missing its subject, one multi-hop. If contextualization can fix it, do not promise a big graph project.

If you adopt a graph, give "entity governance" its own workflow and owner; otherwise in six months a rotting graph is scarier than a keyword index.

---

## Related notes in this knowledge base

- Same directory: `01-RAG检索增强生成`, `04-切块策略Chunking`, `22-查询改写扩展与HyDE`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)

---

## Minimum graph governance set

- Entity type table and naming conventions  
- Edge-type whitelist  
- Extraction versions and a human-proofreading queue  
- A decommissioning process for retired entities  
- Links from the graph back to the source text  

GraphRAG without governance is a technical-debt bomb that goes off in year two.

## Contextual preprocessing batch runs

Offline batch jobs generate a context prefix per chunk, write it into `contextualized_text`, then embed. When a source document changes, recompute the affected chunks and fold that into the freshness pipeline.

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

- Original synthesis: when to escalate to Contextual / GraphRAG (this note)  
- Public technical reports such as Microsoft GraphRAG (conceptual reference)  
- Public engineering articles such as Anthropic's Contextual Retrieval (conceptual reference)
