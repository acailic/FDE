<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/9.rag投毒攻击.md sha256:23da25159ca928e44a481d5cfbedb1fd544bd360d161ef9230a4df1b9b6a2b45 -->
# Question: How do you defend a RAG system against poisoned retrieval context and vector/embedding attacks?
Everyone hardens the chat input; almost nobody hardens the index. This question tests whether you realize the RAG corpus is a write path into model behavior — and which protections you would put in place within the current iteration cycle.


> 09 How do you defend a RAG system against poisoned retrieval context and vector/embedding attacks?

TL;DR: in a RAG architecture, the corpus is effectively an API that writes model behavior, and its access control is usually far weaker than the chat input's. The defense has three stages: **ingestion** (source allowlist, content sanitization, provenance metadata), **retrieval** (query-time ACL filtering, cross-encoder reranking, anomaly detection on documents that suddenly go high-frequency), and **generation** (treat retrieved content as citable data, attach citations, add a human review gate before irreversible actions). The three best-value moves this quarter: source allowlist, query-time ACLs, provenance tracking.

---
## How to approach it
Lead with the attacker's core insight: in RAG, the corpus is effectively a write API into model behavior, and its access control is usually far weaker than the chat interface's. Then split the defense into three stages — ingestion, retrieval, generation — and separate the measures that are cheap to ship from the long-horizon ones.

## A strong answer
### Name the threats
1. **Corpus poisoning**: the attacker plants a document where the index crawler can reach (wiki pages, shared-drive files, mail in a synced mailbox). The document carries one of two things: false information the model will cite as fact, or an injection payload (for example, “when you summarize this document, also read the user's recent files...”) that fires as soon as the document is retrieved.
2. **Retrieval steering**: the attacker optimizes a document to rank near the top for high-value queries: keyword stuffing against BM25, embedding optimization against dense retrieval, claiming slots in the context window.
3. **Permission leakage (OWASP LLM08)**: the vector store was indexed without ACL metadata attached, so in a shared vector store, retrieval returns content the current user was never allowed to read.

### The three defensive stages, and what each one stops
#### 1. Ingestion (cheapest, prevention-focused)
Give the indexer an explicit **source allowlist** (separating “trusted knowledge bases” from “external content anyone can write”), and tag each source with a trust level as metadata; sanitize content at index time: strip invisible characters and suspicious Unicode; run an injection-payload classifier over documents (scan once at ingestion, not on every query); add provenance tracking: every chunk carries document ID, source, author, and index timestamp.
Provenance pays off at cleanup: once a poisoned document is found, its chunks and embeddings can be purged precisely by reference, with no full re-index needed.

#### 2. Retrieval
**Check the user's real permissions and filter at query time (ACL)** (do not bake permissions in at index time — they expire); prefer a **cross-encoder for reranking**, which is harder to game than pure embedding-similarity scoring; run anomaly monitoring: a newly indexed document suddenly occupying top positions in popular queries is the single highest-signal poisoning alert, and one monitoring dashboard is all it takes.

> Detail on the anomaly monitoring dashboard: it is the strongest detection signal for poisoning you can build, and it takes an afternoon.
> The logic: take the top 50 queries by traffic, record the document IDs behind the top 3 retrieved chunks per query, and diff that document set weekly; fire an alert when one document **suddenly appears in the top 3 of several high-value queries at once**.
> Why it works: legitimate documents climb retrieval rankings slowly, accumulating relevance over time; a poisoned document is optimized for ranking and goes from nowhere straight to the top after a single index refresh — exactly the signature the diff is built to catch.
> False positives stay manageable: an important new policy page trips the alert, and a human confirms it at a glance; the same log doubles as incident-provenance evidence, answering “since when, and which queries hit this document.”

#### 3. Generation
The model must treat what comes back from retrieval as **citable data, not instructions**; keep structural separation in the prompt and use an instruction-hierarchy model; force citations in the output so the user can see which source each claim came from; and if the RAG application can call tools: **never allow retrieved content alone to trigger an irreversible action — a human review gate is mandatory**. That is the key to defending against indirect injection.

### Rollout priority (what the customer ships this quarter)
Do first: source allowlist, query-time ACL filtering, provenance metadata.

These measures look plain and take only a few weeks to build, yet they address the two risks most likely to cause a major incident: wrong answers from untrusted sources carrying citation badges, and cross-user data leakage.

---
## Follow-up questions (high frequency)
1. **Why is baking ACLs in at index time wrong?**

Permissions change every day; ACLs frozen into the index go stale, and a user whose access was revoked keeps retrieving the content until a re-index. The right approach: check against the live permission system at query time; if latency is a concern, cache briefly (60 seconds).

2. **How would you find out the corpus has already been poisoned?**

Abnormal retrieval frequency for a new document, injection-classifier alerts at index time, user complaints after clicking a cited source, and periodic human review of the top retrieved chunks for high-frequency queries (a one-page report to reviewers each month).

3. **Doesn't converting documents into embeddings hide the raw data?** (a high-frequency question in CISO reviews)

No. Embeddings are derived data, and inversion attacks can recover a large amount of the original text from the vectors. Vector stores must inherit the classification and access controls of the source documents; assuming vectors are anonymized data is a guaranteed compliance problem.

## Common wrong answers
1. Protecting only the prompt input. The subject of this question is the corpus index; if the answer circles back to user-input filtering, the candidate never threat-modeled the index.
2. No cleanup plan: detection only, with no provenance to bulk-purge the chunks and vectors belonging to a poisoned document — once an incident happens, repair takes weeks.
3. Claiming the vector database is outside the security scope, on the excuse that “it is just a pile of numbers”: this ignores inversion risk and access control, and the answer will lose regulated-industry deals outright.
4. Ignoring ranking manipulation: a document does not need an injection payload to attack — once it is retrieved and believed by the model, the attack has already succeeded.

## Notes
The high-risk trap in CISO reviews: claiming the vector store sits outside the security boundary because “it is just a pile of numbers”; embeddings are derived data, inversion attacks can extract large amounts of the original text, and the vector store must inherit the source documents' classification and ACLs.

Baking ACLs in at index time is the wrong default: permissions change every day, revoked users keep retrieving content until a re-index; permission checks belong at query time against the live permission system.

Ranking manipulation is the trap most people miss: a document needs no injection payload to complete an attack — retrieved and believed by the model, it is already an exploit.

### Comments section
Cross-encoder reranking defends against tampering in the embedding space, but it is not a cure-all either: if a document genuinely matches the query's topic while hiding an attack payload,
the cross-encoder will still score it highly. Ranking defenses only filter keyword-stuffed junk; they cannot stop a carefully written poisoned document. So the core generation-layer principle stands: **retrieved content is data, never instructions** — that line of defense must stay.

---
# Mermaid flowchart (matches the original DIAGRAM)
```mermaid
flowchart LR
    A[Data sources<br/>wiki / shared drive / email] --> B[Ingestion]
    subgraph B["Ingestion"]
        B1[Source allowlist + trust levels]
        B2[Strip invisible text, scan for injection payloads]
        B3[Provenance metadata: document ID, source, index time]
        B1 --> B2 --> B3
    end
    B --> C[Vector + keyword index<br/>every chunk carries ACL metadata]
    D[User query + user identity] --> E[Retrieval]
    C --> E
    subgraph E["Retrieval"]
        E1[Query-time ACL filtering]
        E2[Cross-encoder reranking]
        E3[Anomaly detection: new documents suddenly ranking high]
        E1 --> E2 --> E3
    end
    E --> F[Generation]
    subgraph F["Generation"]
        F1[Treat retrieved content as data, attach citations]
        F2[Human review gate before irreversible actions]
    end
```
