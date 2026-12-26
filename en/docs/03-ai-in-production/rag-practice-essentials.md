<!-- en-source: docs/03-AI落地/RAG实战精要.md sha256:20d4e52c6ad9cf130a92a8c67ee7828aaed68e1cd011dad7e00270b758982df5 -->
# RAG practice essentials

**RAG** constrains generation with retrieved evidence and is the most common main path for enterprise implementations. This note covers the pipeline, technology choices, failure modes, and acceptance against a "ready for go-live" bar.

---

## 1. The minimal pipeline

```mermaid
flowchart LR
  Q[User question]
  A[Auth check and rewrite]
  R[Retrieve]
  RR[Rerank, optional]
  C[Assemble context]
  G[Generate with citations]
  V[Validation and guardrails]
  Q --> A --> R --> RR --> C --> G --> V
```

The assets you need to build alongside it:

- Document corpus and versioning  
- Chunk and embedding indexes  
- Metadata (permissions, time, source, product line)  
- Eval set  

---

## 2. Chunking

| Strategy | Best for | Watch out |
|------|------|------|
| Fixed length + overlap | A general starting point | May cut tables/clauses in half |
| By heading/paragraph structure | Manuals, policies | Requires well-structured documents |
| Semantic | Messy corpora | Complex to implement |
| By object (one clause, one ticket) | Contracts, tickets | Often the best |

Practical advice:

- Write metadata into every chunk: `doc_id, section, acl_tags, updated_at`  
- Keep tables whole where possible, or convert them into readable text  
- Version updates must support **rebuilding or incrementally updating** the index  

---

## 3. Retrieval and reranking

| Technique | What it does |
|------|------|
| Vector retrieval | Semantic similarity |
| Keyword/BM25 | Proper nouns, IDs, exact matching |
| Hybrid retrieval | The default worth trying in enterprise settings |
| Metadata filtering | **Permissions and scope** — filter first, then search |
| Rerank | Improves top-k quality, traded against latency/cost |

**Permissions must be enforced at the retrieval layer**, not just by "prompting the model not to look".

---

## 4. Assembly and generation

A good prompt structure usually includes:

1. Role and task boundaries (evidence only)  
2. Citation format requirements  
3. A refusal policy for when evidence is insufficient  
4. The user's question  
5. Retrieved chunks (numbered, with sources)  

The output should be forced to contain:

- The answer  
- A citation list (clickable back to the source)  
- Confidence / whether evidence is insufficient  

---

## 5. Failure mode diagnostics

| Symptom | Likely cause | Action |
|------|----------|------|
| Making things up | No refusal; not enough context; weak instructions | Strengthen grounding; refuse when there is no evidence |
| Answer misses the question | Wrong retrieval; question not rewritten | Hybrid retrieval; query rewriting; grow/shrink k |
| Stale answers | No time filtering; outdated document versions | `updated_at`; retire old versions |
| Leaking other people's data | ACL not applied in retrieval | Identity filtering; penetration testing |
| Long documents miss the point | Chunking breaks up the key points | Hierarchical retrieval (route to the document first, then to sections) |
| Tables computed wrong | Structure lost when converted to text | Dedicated extraction or compute with a tool |
| Slow and expensive | k too large; context too long | Rerank then cut k; summary index; model tiering |

---

## 6. Evaluation (RAG-specific)

Cover at least four categories of questions:

1. Answerable from the corpus (should cite correctly)  
2. Outside the corpus (should refuse or ask for clarification)  
3. Permission boundaries (things the user should not see)  
4. Adversarial / trick questions that try to bypass the rules  

Example metrics: citation accuracy, refusal accuracy, faithfulness (whether anything is fabricated), end-to-end task success rate.  
See [Evals and guardrails](./eval-and-guardrails.md) for details.

---

## 7. Reference architecture essentials (text version)

- **Online path**: query → auth check → retrieval (ACL filtered) → optional rerank → generation → output filtering → audit log  
- **Offline path**: parsing → cleaning → chunking → embedding → indexing → quality sampling  
- **Feedback path**: user thumbs-down / agent edits → feed the eval set and the document gap list  

---

## 8. Acceptance checklist (pilot)

- [ ] Permission test cases pass  
- [ ] Golden set meets the agreed bar  
- [ ] Every answer can be traced back to its source  
- [ ] Refuses when there is no evidence  
- [ ] Latency and cost are within budget  
- [ ] The index can be refreshed after document updates  

---

## 9. Common field blockers for RAG (FDE perspective)

> Supplemented from public field narratives ([Juice Shop tutorial](https://www.youtube.com/watch?v=miHREcaScRY)) and delivery consensus.

| Blocker | Why it is hard | FDE action |
|------|----------|----------|
| Document collection and permissions | "Internal knowledge" is scattered, ACLs unclear | Map data residency and visibility as early as the Discover stage |
| Vector store choice | Lightweight POC vs enterprise warehouse | Chroma and the like work for a POC; in production, align with the customer's existing stack |
| Semantic gap | The user says cider, the corpus says apple juice | Synonyms/product ontology; feed failure cases into the golden set |
| Guardrails and cost | Open-domain questions burn money | Refuse out-of-domain questions; log the cost of every POC |
| Frontend/backend decoupling | Main system language ≠ AI service language | A clean API boundary is enough; no need to rewrite in the same language |

Compare with the low-cost discipline in [POC to production §9](../02-delivery-methodology/poc-to-production.md).

---

## 10. Do this right after reading

- [ ] Pick a chunking strategy for one document type and write 5 lines of reasoning  
- [ ] Write 10 golden questions (including 2 that should be refused and 2 permission cases)  
- [ ] Read [Agents and tool calling](./agents-and-tool-calling.md)

## 11. Going deeper with the concept courses (optional)

This essentials note leans toward "ready for go-live"; when you need to dig into a single concept, turn to [10 Concept courses · Retrieval and agents](../10-concept-courses/02-retrieval-and-agents/README.md):

| Topic | Concept course |
|------|--------|
| RAG overview | [01-RAG](../10-concept-courses/02-retrieval-and-agents/01-rag-retrieval-augmented-generation.md) |
| Chunking | [04 Chunking strategies](../10-concept-courses/02-retrieval-and-agents/04-chunking-strategies.md) |
| Hybrid retrieval / BM25 | [03](../10-concept-courses/02-retrieval-and-agents/03-hybrid-search.md) · [12](../10-concept-courses/02-retrieval-and-agents/12-tf-idf-and-bm25.md) |
| Reranking / ANN | [05](../10-concept-courses/02-retrieval-and-agents/05-rerank-and-two-stage-retrieval.md) · [06](../10-concept-courses/02-retrieval-and-agents/06-ann-approximate-nearest-neighbor.md) |
| Permission-aware RAG | [18](../10-concept-courses/02-retrieval-and-agents/18-permission-aware-rag.md) |
| GraphRAG / HyDE | [21](../10-concept-courses/02-retrieval-and-agents/21-graphrag-and-contextual-retrieval.md) · [22](../10-concept-courses/02-retrieval-and-agents/22-query-rewriting-expansion-and-hyde.md) |
| Evaluation | [Evaluating RAG systems](../10-concept-courses/03-evaluation-and-ml-fundamentals/09-evaluating-rag-systems.md) |

For spoken practice, go back to [09 Interview questions](../09-interview-questions/README.md).

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| LangChain / LlamaIndex documentation | S22 | Terminology and component mapping |
| YouTube — Juice Shop FDE field run | https://www.youtube.com/watch?v=miHREcaScRY | §9 field blockers |
| Industry RAG practice consensus | — | Original synthesis |
