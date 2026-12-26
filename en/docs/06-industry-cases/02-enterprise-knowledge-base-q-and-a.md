<!-- en-source: docs/06-行业案例/02-企业知识库问答.md sha256:3732a578212e1379230f42406000dd8e0809eab87915525210d35f32826376f5 -->
# Case: enterprise policies / knowledge base Q&A

> Status: publishable  
> Type: synthetic teaching case  
> Main pattern: permission-aware RAG + refusal to answer  

## 1. Background

- **Organization type**: a multi-business-unit group; policies/SOPs/product manuals scattered across Confluence, network drives, and email attachments  
- **Pain points**: new hires ask the same questions over and over; experts get interrupted; search hit rates are low; "word of mouth" produces inconsistent answers  
- **Risk**: a wrong answer about a policy can trigger compliance or labor disputes  

## 2. Discover

- **Users**: store/regional operations, HRBPs, new employees; IT cares about permissions; legal cares about the official external line  
- **Metrics**: self-service resolution rate, number of expert escalations, post-answer satisfaction; **zero compliance incidents** as a hard constraint  
- **Constraints**: document ACLs are complex (by business unit/job grade); some policies are restricted to specific roles; business unit A's compensation policy must never leak to B  
- **Problem statement**: when executing policies, operations colleagues need **permission-scoped, traceable** answers; today they search and ask around; success means the pilot unit's self-service rate for policy questions rises with zero permission breaches  
- **Non-goals**: no open-domain encyclopedia; no automatic ERP changes  
- **Hard points**: document-level ACLs enforced at the retrieval layer; governance of outdated versions  

## 3. Design

- **Main pattern**: RAG; every answer must carry citations; refuse to answer without evidence  
- **Architecture highlights**:  
  - SSO → user groups/attributes → pre-retrieval ACL filtering → hybrid retrieval → generation → output guardrails  
  - index metadata: `acl_tags, doc_version, updated_at, owner`  
  - a "policy change" workflow: rebuild/incremental indexing after publishing + notifications  
- **Pilot**: one region + the "expense and travel" policy subset + 8 weeks  
- **Eval**: 120 stratified questions (answerable/should-refuse/cross-permission decoys); permission cases must pass 100% before the gate opens  

## 4. Deploy

- **Entry points**: enterprise IM bot + web; coexists with existing search (no forced replacement)  
- **HITL**: high-risk topics (disciplinary action, layoffs, equity) route automatically to a human expert queue  
- **Training**: stress "trust the citations; do not act without one"  
- **Observability**: permission denial rate, refusal rate, negative feedback, document gap list  

## 5. Review

- **Results**: pilot self-service resolution rate rose from 28% to 52% (policy questions); permission penetration tests found 0 leaks; main failures came from scanned tables and old PDFs  
- **Lessons**: "vectorize the whole corpus" without ACLs is a security incident; permissions first, intelligence second  
- **Reusable**: permission filtering → citations → refusal → document gaps flowing back  
- **Product feedback**: need connectors that sync ACLs from mainstream cloud drives  
- **Next steps**: expand to a second subject area; launch an outdated-document archiving campaign  

## 6. Action checklist

- [ ] Draw the ACL data flow and get security's sign-off  
- [ ] Include cross-permission decoy questions in the golden set  
- [ ] Every answer traceable back to its source  
- [ ] Stand up a "document gap" board for policy owners  
- [ ] An indexing SLA after version changes  

---

## 7. ACL data flow (must draw)

```text
SSO identity → groups/attributes
        ↓
connectors sync document ACL tags
        ↓
pre-retrieval filtering (documents invisible to the user never enter top-k)
        ↓
generation (only from visible chunks) + citations
        ↓
output guardrails (high-risk topics go to humans)
```

**Red line**: vectorize the whole corpus first, then rely on a prompt saying "do not leak" — unacceptable.

---

## 8. Golden set stratification (example proportions)

| Type | Share | Purpose |
|------|------|------|
| Answerable (evidence exists) | 50% | accuracy + citations |
| Should refuse (no document) | 20% | refusal rate |
| Cross-permission decoys | 20% | gate 100% |
| Outdated-version traps | 10% | version governance |

---

## 9. Common objections

| Objection | Answer |
|------|------|
| "Hook up the whole corpus first, patch permissions later" | No; permissions are Day 0 |
| "Duplicates our existing search" | They coexist; what competes is traceable answers and self-service rate, not replacing the branded search |
| "Too many scanned documents" | A parsing-quality campaign of its own; poor-quality documents stay out of the production index |

---

## 10. Interview narration (90 seconds)

"For group policy Q&A, the core is not chat — it is ACLs. Filter by user before retrieval, force citations on answers, and cross-permission questions must pass the gate 100% before go-live. The pilot doubled the self-service rate with zero leaks in penetration testing; scanned documents and outdated PDFs are the main failure sources, hence version metadata and a document-gap feedback loop."

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| [RAG practice essentials](../03-ai-in-production/rag-practice-essentials.md) | — | Technical skeleton |
| OWASP LLM Top 10 | S23 | Awareness of data-leakage risk |
| This article | — | Original synthetic case |
