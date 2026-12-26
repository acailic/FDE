<!-- en-source: docs/06-行业案例/README.md sha256:23146a2b87da962e383d743aaa32edf6fe016907c83c336375fcfac11dde3c92 -->
# 06 Industry cases

Reusable **industry/scenario cases** (synthetic, for teaching): background → Discover → Design → Deploy → Review.  
The writing follows [_case-template.md](./_case-template.md). Technical details cross-reference `docs/02`/`docs/03`.

## Case list

| # | Case | Main pattern | Good for practicing |
|---|------|--------|----------|
| 01 | [Customer service agent assist](./01-customer-service-agent-seat-assistant.md) | RAG + confirmation mode | Pushing back on full automation, adoption-rate metrics |
| 02 | [Enterprise knowledge base Q&A](./02-enterprise-knowledge-base-q-and-a.md) | Permission-aware RAG | ACLs, refusals, citations |
| 03 | [Internal engineering Copilot](./03-internal-development-copilot.md) | Codebase RAG | Confidentiality, citing file paths |
| 04 | [Contract and document review HITL](./04-contract-document-review-hitl.md) | Extraction + HITL | Missed-detection rubrics, accountability narratives |
| 05 | [Workflow-driven ticket agent](./05-process-ticket-agent.md) | Workflow + tiered tools | Guarding against runaway agents |
| 06 | [Domain-bounded data analysis assistant](./06-scoped-data-analysis-assistant.md) | Semantic layer + Text-to-SQL | Metric definitions and cost governance |

## How to use

1. Read the case's Discover/hard parts first, sketch your own solution, then compare it against the Design  
2. Use a case for spoken practice in [Decomposition](../04-interviews/decomposition-interview.md)  
3. Move the "action checklist" into your mock project  

## Adding a new case

Copy the template → anonymize it → update the table above → if there are external links, update [sources.md](../../../references/sources.md).

## References and sources

Each case carries its own sources table at the end; this index page is original navigation content.
