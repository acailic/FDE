<!-- en-source: docs/10-概念课程/02-检索与Agent/README.md sha256:e28a96ff457f682853a2110295e36e85672180c0a33fb2792c15adb7d97b8a77 -->
# 02 · Retrieval and Agent concept course

This directory is an **original concept course written in Chinese** for FDEs (Forward Deployed Engineer): it turns retrieval augmentation, vector and hybrid search, agents/tools/guardrails, and several interoperability and payment protocols into short notes that work for interviews, for explaining on site, and for cross-reading against this knowledge base's implementation notes.

> Writing principles: one-sentence intuition → explanation → worked example → interview trade-offs → field usage → links in this knowledge base → references and sources. Body text is never copied from external paid sites.

---

## How this pairs with the implementation notes

| Read the concept first (this directory) | Then the implementation note (recommended) |
|--------------------|------------------|
| RAG / chunking / hybrid / reranking / permissions | [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md) |
| Agents / tools / HITL / trajectories | [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md) |
| Multi-agent / orchestration failure modes | [Google ADK and multi-agent orchestration](../../03-ai-in-production/google-adk-and-multi-agent-orchestration.md) |
| Guardrails / evaluation | [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md), [The LLM evaluation double loop](../../03-ai-in-production/llm-eval-double-loop.md) |
| Choosing the form | [Architecture decision tree](../../03-ai-in-production/architecture-decision-tree.md) |
| Go-live checklist | [Productionization checklist](../../03-ai-in-production/productionization-checklist.md) |

Matching interview questions: see [`docs/09-面试题/2.RAG和Agent系统/`](../../09-interview-questions/README.md#_2-rag-and-agent-systems) (pipelines, chunking, hybrid retrieval, guardrails, permission-aware RAG, and more); foundation questions are still under [`1.LLM和AI基础/`](../../09-interview-questions/README.md#_1-llm-and-ai-fundamentals).

---

## Note index (32)

### Retrieval and knowledge augmentation

| # | File | In one sentence |
|---|------|--------|
| 01 | [RAG retrieval-augmented generation](./01-rag-retrieval-augmented-generation.md) | Retrieve evidence first, then let the model speak |
| 02 | [Vector databases](./02-vector-databases.md) | Semantic closeness becomes distance closeness |
| 03 | [Hybrid search (Hybrid Search)](./03-hybrid-search.md) | Keywords match identifiers, vectors understand meaning |
| 04 | [Chunking strategies](./04-chunking-strategies.md) | The retrieval atom is the chunk, not the file |
| 05 | [Reranking and two-stage retrieval](./05-rerank-and-two-stage-retrieval.md) | Cast a wide net first, then pick with care |
| 06 | [ANN approximate nearest neighbors](./06-ann-approximate-nearest-neighbor.md) | Trade controlled approximation for millisecond recall |
| 12 | [TF-IDF and BM25](./12-tf-idf-and-bm25.md) | Sparse retrieval is still half the game |
| 18 | [Permission-aware RAG](./18-permission-aware-rag.md) | Trim the visible world first, then retrieve |
| 21 | [GraphRAG and contextual retrieval](./21-graphrag-and-contextual-retrieval.md) | Use structure and context to complement paragraph similarity |
| 22 | [Query rewriting, expansion, and HyDE](./22-query-rewriting-expansion-and-hyde.md) | Rewrite the question into a retrievable form first |
| 24 | [Embedding versions and drift](./24-embedding-versions-and-drift.md) | Changing the coordinate system forces a rebuild |
| 25 | [Index freshness and staleness windows](./25-index-freshness-and-staleness-window.md) | An index has a "visual range" in SLA terms |
| 27 | [ColBERT late-interaction retrieval](./27-colbert-late-interaction-retrieval.md) | The middle path of token-level late interaction |
| 30 | [Text-to-SQL](./30-text-to-sql.md) | Ask for data in natural language, execute controlled SQL |
| 31 | [Document parsing and extraction](./31-document-parsing-and-extraction.md) | Dirty first mile, dirty whole chain |

### Agents, tools, and governance

| # | File | In one sentence |
|---|------|--------|
| 07 | [AI agents and tool use](./07-ai-agents-and-tool-use.md) | Do things within bounds, not just talk |
| 08 | [Tools and function calling](./08-tools-and-function-calling.md) | The model picks the function, the system keeps it safe |
| 09 | [Multi-agent orchestration](./09-multi-agent-orchestration.md) | One more role, one more failure mode |
| 10 | [Guardrails](./10-guardrails.md) | Hard gates, not polite prompts |
| 11 | [Agent memory](./11-agent-memory.md) | Layered memory; the source of truth stays in the business system |
| 13 | [FDE agent context window management](./13-fde-agent-context-window-management.md) | The window is a scarce attention budget |
| 15 | [Agent vs workflow vs single call](./15-agent-vs-workflow-vs-single-call.md) | Choose the form by determinism and risk |
| 16 | [The ReAct loop](./16-react-loop.md) | The reason–act–observe loop |
| 17 | [Agent trajectory evaluation](./17-agent-trajectory-eval.md) | Even a right answer can violate the process |
| 19 | [Context failure modes](./19-context-failure-modes.md) | Having context ≠ using it well |
| 20 | [Bounded autonomy and human-in-the-loop](./20-bounded-autonomy-and-hitl.md) | Run inside the fence; a human nods for high risk |
| 23 | [Agent frameworks and failure modes](./23-agent-frameworks-and-failure-modes.md) | Frameworks speed up building — and crashing |
| 32 | [Agent harness open-source practices compared](./32-agent-harness-open-source-comparison.md) | Pi/Hermes/OpenClaw comparison table; diagrams scattered across 07/08/09/11/13/16/23 |

### Protocols and interoperability

| # | File | In one sentence |
|---|------|--------|
| 14 | [The Model Context Protocol (MCP)](./14-mcp-model-context-protocol.md) | The standard plug for tools and resources |
| 26 | [A2A agent interoperability](./26-a2a-agent-interoperability.md) | Delegation and trust across boundaries |
| 28 | [The AG-UI protocol](./28-ag-ui-protocol.md) | Agent event streams into the front end |
| 29 | [The AP2 agent payments protocol](./29-ap2-agent-payments-protocol.md) | Payments and authorization run on a dedicated track |

---

## Suggested learning order

1. **Retrieval trunk**: 01 → 04 → 02 → 03 → 05 → 12 → 18 → 25  
2. **Agent trunk**: 15 → 07 → 08 → 16 → 20 → 10 → 17  
3. **Advanced retrieval**: 22 → 21 → 06 → 24 → 27 → 31 → 30  
4. **Protocols**: 14 → 26 → 28 → 29; orchestration and frameworks: 09 → 23; memory and window: 11 → 13 → 19  
5. **Harness open-source comparison**: read the master table in 32 first, then go topic by topic through 07/08/09/11/13/16/23, which carry the diagrams  

---

## Maintenance notes

- File names follow `NN-中文短标题.md` (two-digit numbering)  
- When adding a note, update the tables in this README at the same time  
- Where content conflicts with `docs/03-AI落地/`, **the implementation details in 03 are authoritative**; this directory leans conceptual, focused on trade-offs
