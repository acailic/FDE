<!-- en-source: docs/10-概念课程/02-检索与Agent/01-RAG检索增强生成.md sha256:4a4f011374af341feb96e1e01244b46fb5751dc898e623835abe3a971b92f5db -->
# 01 · RAG (Retrieval-Augmented Generation)

## Intuition in one sentence

**Check the evidence first, then let the model speak** — turning "it can talk" into "it talks with evidence to back it up."

---

## Intuition

A large language model's parameters carry the world knowledge from its training run, but for **private enterprise documents, the latest policies, ticket details** it usually neither knows the answer nor should invent it from memory. The RAG recipe is plain:

1. Split the knowledge base into retrievable chunks and build an index  
2. When a user asks a question, first retrieve the most relevant evidence chunks  
3. Pack the evidence together with the question into the prompt and require the model to **answer only from the evidence** (and cite it)  
4. When evidence is insufficient, abstain or ask a clarifying question instead of "confidently making things up"

```mermaid
flowchart LR
  Q[User question] --> A[Auth / query rewriting]
  A --> R[Retrieve]
  R --> RR[Optional rerank]
  RR --> C[Assemble context]
  C --> G[Generate + cite]
  G --> V[Validate / guardrails]
```

RAG is **not** "the name of a vector database product," nor is it "just add embeddings and ship." It is an end-to-end pipeline: corpus governance → chunking → embedding/keyword indexing → retrieval and filtering → assembly → generation → evaluation and guardrails. A weak link anywhere shows up as "answers that miss the question, permission leaks, citations that don't match."

The division of labor with fine-tuning fits in one line:

| Tool | Good at | Not good at |
|------|---------|-------------|
| Prompt | Format, roles, a few examples | Pouring in massive private knowledge |
| RAG | Dynamic, auditable factual grounding | Changing the model's "speaking style" itself |
| Fine-tuning | Stable style, domain vocabulary, structured output | Frequently changing fact bases (expensive) |

The default path in enterprise settings is often: **RAG carries the facts; fine-tuning/prompts carry style and format**.

---

## Worked example

**Scenario**: a support assistant answers "How long is the return window?"

| Step | Action | Example |
|------|--------|---------|
| Corpus | Load "After-sales Policy v3.2" | `doc_id=POL-RET-032` |
| Chunking | Split by clause, with metadata | `section=3.1, updated_at=2026-03-01, acl=public` |
| Retrieval | Hybrid search top-20 → rerank top-5 | Hits the "7 calendar days from receipt" clause |
| Assembly | System prompt: answer only from evidence; list citation numbers | Chunks `[1][2]` |
| Generation | "Per Section 3.1 of After-sales Policy v3.2, standard items are 7 days..." | With a clickable link back to the source |
| Failure | If retrieval is empty or scores are too low | "No explicit clause found in the current policy; recommend escalating to a human" |

**Baseline comparison** (no RAG): the model might answer "14 days" — that is a generic e-commerce figure, a hallucination with nothing to do with your company's policy.

**A rough sense of cost**: suppose each question retrieves 5 chunks × 400 tokens ≈ 2,000 tokens of context; add the system prompt and the question and the input is roughly 3k–6k tokens. Compared with "stuffing the whole manual into the window," this is both cheaper and more controllable.

---

## Trade-offs interviewers ask about

**Q: Why not just stuff the documents into a very long context?**  
A: Long context has limits, costs more, and needle-in-a-haystack performance is unreliable; enterprise documents keep growing and changing versions. RAG uses retrieval as a **dynamic attention budget**: only the currently relevant evidence goes in.

**Q: Does RAG still hallucinate?**  
A: Yes. Common sources: the wrong thing was retrieved and treated as fact; multiple evidence chunks conflict; the model ignores the evidence and improvises. Mitigations: mandatory citations, abstaining when evidence is insufficient, reranking, permission filtering, consistency checks between the answer and its citations.

**Q: Should you switch on hybrid search, reranking, and GraphRAG all at once?**  
A: Build the minimal closed loop plus an eval set first. If recall falls short, add hybrid/rewriting; if ranking is unstable, add reranking; if multi-hop relations matter, consider a knowledge graph. The deeper the stack, the higher the ops and evaluation cost.

**Q: How does this relate to agents?**  
A: RAG is one capability — "reading knowledge"; an agent may also plan over multiple steps, call tools, and write to systems. Many products are "RAG embedded in a workflow" — no need to jump straight to a fully autonomous agent.

| Dimension | Lean | Heavy |
|-----------|------|-------|
| Latency | Single-path vector top-k | Hybrid + rerank + multi-query |
| Cost | Small model + short context | Large model + long evidence pack |
| Correctness | Citations + abstention | Add a verification agent / manual sampling |
| Permissions | Metadata pre-filtering | Row-level ACL + audit logs |

---

## How FDEs use this in the field

In your first week on site, draw RAG for the customer in their own language as "look it up in the manual, then answer," and align on four assets:

1. **Corpus and versions**: who maintains it, update frequency, how superseded documents are retired  
2. **Chunks and index**: chunk size, overlap, embedding model and version number  
3. **Metadata**: permission tags, product line, time, source URL  
4. **Eval set**: at least 50–100 real questions plus expected citations / key answer points  

Don't judge a POC by "feels like it answers correctly." Look at:

- Accuracy with citations / abstention rate  
- Permission cases (documents the user must not see must never appear)  
- P95 latency and per-query token cost  
- Index freshness (how soon after a policy update it becomes searchable)

Common failures: permissions enforced only in the prompt; chunking that cuts through tables and leaves clauses mangled; no "insufficient evidence" strategy, so the model fabricates.

---

## Related notes in this knowledge base

- Delivery overview: [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md)  
- Going deeper in this folder: `02-向量数据库`, `03-混合检索Hybrid-Search`, `04-切块策略Chunking`, `05-重排与两阶段检索`, `18-权限感知RAG`  
- Interview cross-reference: `docs/09-面试题/1.LLM和AI基础/13.rag搜索准确性.md`, `16.rag系统上下文组装.md`  
- Selection cross-reference: `11.prompt-rag微调选择.md`

---

## Metrics and acceptance criteria

Pin down at least this set of numbers before go-live, so you never rely on "feels fine":

| Metric | Meaning | A sense of starting targets |
|--------|---------|-----------------------------|
| Accuracy with citations | The answer is right and citations trace back to the source | Set by the business; needs a baseline |
| Abstention accuracy | Abstains when it should, and doesn't abstain wildly when it shouldn't | Read alongside false rejections |
| Permission leak-through | Number of times a forbidden document enters the context | **Must be 0** |
| P95 end-to-end latency | Includes retrieval + generation | Write it into the SLA |
| Cost per query | Input/output token charges | Write it into capacity planning |

The eval set should "look like real users": colloquial phrasing, missing subjects, ID numbers, permission boundaries. Standard phrasing invented by engineers overestimates performance.

## Evolution roadmap (avoid swallowing it all at once)

1. **M0**: single-path retrieval + mandatory citations + abstention + permission pre-filtering  
2. **M1**: hybrid search + basic query rewriting  
3. **M2**: reranking + freshness SLA  
4. **M3**: let bad cases decide between Contextual / knowledge graph / late interaction  

Regression-test every step against the same eval set, to prevent "adding a component and losing points."

---

## References and sources

- Original synthesis: the minimal RAG loop and acceptance criteria for FDE delivery (this note)  
- Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (the original RAG paradigm)  
- RAG tutorials from cloud vendors / open-source frameworks (as implementation references; for concepts, this knowledge base is authoritative)  
- In this knowledge base: [Enterprise AI in production overview](../../03-ai-in-production/enterprise-ai-in-production-overview.md), [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
