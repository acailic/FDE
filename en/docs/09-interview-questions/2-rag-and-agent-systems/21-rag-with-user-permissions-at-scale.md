<!-- en-source: docs/09-面试题/2.RAG和Agent系统/21.千万级带用户权限rag.md sha256:016157d94122bf52b3c413f5ebaff85345c77dea376736c50dcee5685ebffd66 -->
# Design a RAG system that serves tens of millions of documents with per-user access control: users must never see data they are not authorized to access
This is Glean's signature system design interview question. There are two big traps: **post-filtering** exhausts the Top-K candidate pool, and data leakage through the generated answer. The optimal architecture is **filtering by permission at retrieval time**; below is how to implement it at scale.



> **20 Design a RAG system that serves tens of millions of documents with per-user access control: users must never see data they are not authorized to access**

>
> **One-sentence summary (TL;DR):**
> Enforce authorization at the retrieval stage: inject ACL filters into both retrieval legs, BM25 and ANN, so that forbidden chunks can never enter the context. Keep permission sync independent of content sync, cache permission sets with a short TTL, and pair that with event-driven invalidation; add a second post-retrieval check, and add permission validation evals to the CI pipeline.

## How to approach it
State the security invariant first and treat it as absolute: **authorization must happen at the retrieval stage, before any text reaches the LLM**. Once an unauthorized chunk enters the context, the LLM will paraphrase it; at that point there is no difference between “the answer leaked confidential content” and “a security breach”.
Map out the permission system: how many data sources are there? Do they share a single IdP? How fast must a permission revocation take effect?

### Strong reference answer
```mermaid
flowchart LR
    A[User query] --> B[Resolve user group memberships]
    B --> C[ACL filter built into the retrieval stage]
    C --> D[BM25 retrieval leg]
    C --> E[ANN retrieval leg]
    D & E --> F[Post-retrieval ACL re-check]
    F --> G[Generate answer]
```

#### Document ingestion stage
ACLs are first-class metadata. Every document — and every chunk produced by splitting that document — carries an access control list (the users/groups allowed to access it), normalized across multiple data sources and mapped to the IdP (Okta or AD).
Run two sync loops: **content sync**, and a **faster permission sync**. ACL changes (revocations above all) are security-critical, so the target latency is minutes, not a nightly full crawler sync.

#### Query path: filter inside retrieval, not after it
At query time, first resolve the user's group memberships into that user's permission set, **then push the ACL filter down into both retrieval legs (BM25 and ANN; modern engines such as Vespa, Elasticsearch and Qdrant all support filtered HNSW)**.

Call out the anti-pattern explicitly: **retrieve the Top 50 first, then post-filter**. That design has two fatal flaws:
1. For a permission-restricted user, the Top-50 candidates may filter down to empty — **recall collapse**;
2. The ranking scores themselves can leak the existence of documents the user cannot access.

A concrete recall collapse example: a contractor can access only 2% of the corpus. With post-filtering, of the Top-50 retrieved results only `50 × 0.02 = 1` chunk is expected to be readable. The model has to answer — or refuse — based on that single chunk. Hundreds of documents he is not allowed to read sit in the index, yet the system shows no outward sign of failure.
This failure is very hard to spot: executives with broad permissions get great answers while restricted ordinary users get poor results, so the only feedback you hear is “it works for my boss but not for me”, and nobody files it as an authorization architecture bug.

**Filter inside retrieval**, and the same Top-50 candidate pool is drawn only from the documents that user is allowed to read. Every user gets their 50 candidates from their own slice of the corpus.
**Group expansion** is the key scaling trick. A user typically belongs to 10 to 1000 groups. Tag the chunk index with group IDs and filter on the user's set of groups at query time, instead of maintaining a user list on every chunk.

#### Hard sub-problem: permission resolution latency vs permission freshness
Resolving nested AD groups in real time on every query is too slow; caching the user-to-group mapping for hours makes revocations ineffective.
The industry-standard compromise: **cache the user-to-group mapping with a short TTL (about 5 to 15 minutes) and, where the IdP supports it, use event-driven cache invalidation**. Agree explicitly with the security team on a permission revocation SLO and write it down. For example: “a permission revocation takes effect within ≤ 15 minutes” — that is a contract the security team will test you against.

#### Defense in depth
Add a redundant **post-retrieval check**: before assembling the prompt, cheaply re-verify each chunk's ACL against the user's permissions, catching holes caused by a stale index.
**Never share retrieval results or generated-answer caches across users** unless the cache key carries the full permission set. A shared semantic cache is a classic leakage path.
Keep audit logs recording which chunks were served to which user; they double as a forensic tool for reconstructing incidents.
Add red-team evaluation: build a permission golden set in which user A asks a question that can only be answered by a document he is not allowed to see, and the system must refuse to answer. Run this suite in the CI pipeline like any other eval. A permission regression is a Severity-1 incident, not a mere quality issue.

#### Key points for deploying at scale
10 million documents split into roughly 50 to 100 million chunks. At that scale, filtered ANN retrieval is a mature, proven approach. The bottleneck is usually not the vector math but **normalizing ACLs across 40 heterogeneous data sources**, plus keeping the group expansion data fresh.

### Questions the interviewer often asks next
> Q: For aggregate questions such as “how many unfulfilled orders are there?”, what if the user can only see a subset of the data?
> A: **Compute the statistics only within the user-visible subset, and say so in the answer. Never return a global total.**

> Q: Can document existence leak through phrasing like “I found some content you can't see”?
> A: It can. So the system must behave as if those documents simply do not exist.

> Q: What about the LLM provider being able to see the entire context?
> A: Draw a separate trust boundary: the provider processes the per-request context under DPA/ZDR terms. **User authorization is our responsibility, not the LLM provider's.**

### Common mistakes
1. Post-filtering
2. Constraining at the prompt level (“tell the model not to leak”) — this answer is an automatic fail
3. Ignoring caches as a leakage path
4. No permission revocation SLO
5. Designing no permission evaluation at all, then discovering the security flaw during the customer's penetration test

### Key takeaways
- Filter on ACLs inside retrieval; **never post-filter, never rely on a prompt to keep the model quiet**
- Run a high-cadence permission sync independent of content sync, and document the permission revocation SLO
- Treat a permission-logic regression as a Severity-1 incident, and gate the CI pipeline with canary evals

---

> Group expansion is an effective scaling tool, but **deny rules** are the genuinely hard part. Many enterprise ACL models have explicit deny rules, and a deny rule takes precedence over permissions granted through groups (for example: you belong to this group, but are explicitly excluded from this folder).
> An index that filters only on “the user's set of groups” cannot express that logic unless per-document deny rules are materialized.
> If the source system uses deny rules, you must resolve them at ingestion time into the **effective set of allowed access**; otherwise the filter will silently return content beyond the user's permissions.
