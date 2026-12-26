<!-- en-source: docs/10-概念课程/02-检索与Agent/18-权限感知RAG.md sha256:70d12e5085b71adfbdcb4ac420825d4424100d0f5da56ffc1396c3d7db6b970c -->
# 18 · Permission-aware RAG

## One-line intuition

**Trim the visible world first, then retrieve** — permissions are part of the retrieval system, not a polite request inside the prompt.

---

## Intuition

Enterprise knowledge bases have never been plaintext for everyone. A RAG that ignores ACLs becomes "a clever leak engine." Permission-aware RAG requires: user identity → the set of visible documents → retrieve/rerank/generate only over that set; and auditing that can answer "why did this piece of evidence appear in this answer."

Common enforcement points:

| Enforcement point | Approach | Strength |
|--------|------|------|
| Pre-filtering | Index metadata `acl_tags` / row-level security | Strong (recommended)  
| Partitioning / multiple stores | Physical isolation by tenant | Strong |
| Post-filtering | Search first, then remove what is unauthorized | Weak (easily empty / easily leaky) |
| Prompt constraint | "Don't cite content you're not allowed to see" | **Extremely weak; forbidden as the only control** |

```mermaid
flowchart LR
  U[User identity] --> P[Policy engine]
  P --> V[Visible set]
  V --> R[Retrieval]
  R --> G[Generation]
  G --> A[Audit: evidence and policy version]
```

Also watch for "indirect leakage": even when the document itself is invisible, summary memory, a colleague's pastes, or fragments in logs can still leak it. On the generation side, grade output sensitivity; on the tool side, forbid a service account from reading the whole world and then letting the model "judge for itself what it may say."

---

## Worked example

**Scenario**: a group knowledge base with subsidiaries A/B isolated, plus an "HR-only" space.

| User | Query | Expected |
|------|------|------|
| Employee of A | Travel standards | Only A's policies match |
| Employee of A | B's salary bands | Empty result or a refusal; no chunks enter the context |
| HR | A salary policy | Can retrieve the HR space |
| Administrator | Anything | Still audited, not silent omnipotence |

**Test cases must be automated**: probing questions + checking the responses and the **retrieval logs** for forbidden `doc_id`s. Looking only at the final natural language is not enough — the model may "not know," but the logs already pulled the document.

**Document-level vs paragraph-level ACL**: when parts of the same file are confidential, tag at the chunk level, or split the document.

---

## Trade-offs interviewers ask about

**Q: What if vector-store filtering isn't fine-grained enough?**  
A: Sync into a search engine that supports row-level security, or expand the list of allowed `doc_id`s with the policy engine before retrieval (mind performance when the list gets large).

**Q: Can the cache leak across permissions?**  
A: Yes. The semantic cache key must incorporate the user's permission context, or you cache only the fully public area.

**Q: How do you control cited source links?**  
A: The link itself must be authenticated too; never hand a permanently public URL to a user without permission.

| Trade-off | Fast to build | Strong security |
|------|--------|--------|
| Post-filtering | Yes | No |
| Pre-filtering / isolation | Heavy engineering | Yes |
| Service account | Convenient | Dangerous |

---

## How FDEs use this in the field

Security-review gate: no go-live without a "permission test set." The FDE writes 20 penetration cases together with the security colleagues. On the architecture diagram, the permission component and the retrieval arrows must be visible.

The contract and the scope must state: who provides the permission model (IAM/AD/in-house), the latency budget, and the audit retention period.

---

## Related notes in this knowledge base

- Same directory: `01-RAG检索增强生成`, `10-Guardrails护栏`, `02-向量数据库`  
- [RAG practice essentials](../../03-ai-in-production/rag-practice-essentials.md), [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)  
- Interview: `13.rag搜索准确性.md`

---

## Pass identity downstream

Right: `user token → the retrieval service impersonates the user → search only the visible set`  
Wrong: `a service account searches everything → the prompt says "don't tell anyone"`

The latter can still leak in logs, caches, and debug dumps.

## Multi-tenancy

Physical isolation (one index per tenant) is simple and blunt; logical isolation (shared index + strong filtering) saves cost but demands strong testing. Finance and healthcare lean toward the former more often.

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency constrain one another?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking the article.

---

## Quick-reference recap

The core of this note compresses into three sentences you can pull out on the spot in an interview or a customer conversation:

1. **The nature of the problem**: what failure this topic is meant to solve.  
2. **The default approach**: what you usually do first in an enterprise setting.  
3. **The escalation signal**: which metric or bad case makes you reach for a heavier design.  

Using the tables and examples above, rewrite these three sentences in the language of your customer's industry; if you can't, the concept isn't internalized yet — go back to the "Worked example" section and redo the role-play.

## Implementation checklist

- Are the owner and the data/tool boundaries written down clearly  
- Is there a regression-capable eval or assertion  
- Are the trade-offs among latency, cost, and permissions explicit  
- Is there failure fallback and auditing  
- Is the terminology consistent with neighboring notes in this knowledge base  

Finish the checklist before moving on to the next concept — avoid "read every note, then freeze the moment you need to speak in the field."

---

## References and sources

- Original synthesis: the control points and testing of permission-aware RAG (this note)  
- Classic practice in enterprise search and ACLs  
- The guardrails and evaluation notes in this knowledge base
