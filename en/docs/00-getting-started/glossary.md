<!-- en-source: docs/00-导读/术语表.md sha256:a8db0bf135f473261ae4782f3577df6a99da04c07ed83a72404de73bfdd23808 -->
# Glossary

This table is the repository's shared vocabulary. When a term first appears in body text, the recommended form is "Chinese (English)"; after that, you can use the English abbreviation directly.

## Roles and organizations

| Term | Meaning |
|------|------|
| **FDE** | Forward Deployed Engineer. Goes deep into the customer's environment, turns product/model capabilities into a running business solution, and drives it to go-live. |
| **FDSE** | Forward Deployed Software Engineer, a title used at Palantir and similar companies; leans toward software engineering depth. |
| **Applied AI Engineer** | An equivalent role at Anthropic and similar companies; emphasizes safety, evals, and reliable deployment. |
| **SWE** | Software Engineer, the product development engineer; usually not embedded at customers long term. |
| **SE** | Solutions Engineer / Sales Engineer, pre-sales solutions; leans toward winning deals and POC demos. |
| **SA** | Solutions Architect, the solutions architect; leans toward architecture and integration design. |
| **PM** | Product Manager. |
| **Stakeholder** | Sponsors, business users, IT, security, legal, and so on. |
| **Champion** | The key supporter inside the customer who drives the project forward. |

## Delivery and methodology

| Term | Meaning |
|------|------|
| **Discover** | Discovery: find out who is hurting, which metrics they are measured on, and what the constraints and data reality are. |
| **Design** | Design: scope, architecture, success criteria, risks, and the pilot plan. |
| **Deploy** | Deploy: implementation, integration, permissions, go-live, and training. |
| **Review** | Review: effectiveness, feeding lessons back into the product, and turning what worked into a reusable pattern. |
| **POC / PoC** | Proof of Concept: proves that it is "technically feasible." |
| **Pilot** | Pilot: a small-scale validation on real users / real data that it is "useful for the business." |
| **MVP** | Minimum Viable Product. |
| **Decomposition** | Problem decomposition (also the name of an interview round): users and outcomes first, then subproblems and hard points. |
| **Rollout** | The plan for a phased go-live rollout. |
| **Runbook** | The operations / incident response manual. |
| **Handoff** | Handing over to the customer's IT team or an internal product team. |

## AI / LLM technology

| Term | Meaning |
|------|------|
| **LLM** | Large Language Model. |
| **Prompt** | The prompt; includes system prompts, user prompts, tool instructions, and more. |
| **Token** | The basic unit of model billing and context. |
| **Context window** | The context window, the upper limit on how much information fits into a single pass. |
| **Hallucination** | The model generates content that sounds plausible but is false. |
| **RAG** | Retrieval-Augmented Generation. |
| **Embedding** | An embedding vector, used for semantic retrieval. |
| **Chunking** | The document chunking strategy. |
| **Rerank** | Reranking, to improve retrieval precision. |
| **Agent** | A system that can plan and call tools to complete multi-step tasks. |
| **Tool calling / Function calling** | The model initiates structured tool calls. |
| **MCP** | Model Context Protocol, an open protocol ecosystem for connecting models to tools and data sources. |
| **Fine-tuning** | Updating model weights with domain data (higher cost and responsibility). |
| **Eval** | Evaluation: measuring how good a system is with datasets and rubrics. |
| **Golden set** | A set of high-quality labeled eval samples. |
| **Rubric** | The scoring rubric: the criteria for human or automatic scoring. |
| **Guardrails** | Input/output filtering, policies, permissions, and safety constraints. |
| **HITL** | Human-in-the-loop. |
| **Grounding** | Anchoring answers in retrieved evidence. |
| **Latency / Cost** | Latency and cost, the key production constraints. |

## Data and security

| Term | Meaning |
|------|------|
| **PII** | Personally Identifiable Information. |
| **RBAC / ABAC** | Role-based / attribute-based access control. |
| **SSO** | Single Sign-On. |
| **Data residency** | Data must stay in a given region / environment. |
| **VPC / Private link** | Private network access, a common enterprise requirement. |
| **Audit log** | The audit log. |

## Interview-related

| Term | Meaning |
|------|------|
| **Recruiter screen** | The initial recruiter screening. |
| **Technical screen** | The initial technical screen (online coding or a phone call). |
| **Onsite / Loop** | An onsite visit or a series of consecutive interview rounds. |
| **Take-home** | The project assignment you take home. |
| **Learning round** | Understanding and extending an unfamiliar codebase within a time limit. |
| **Re-engineering** | The refactoring / re-engineering round: improving an existing implementation. |
| **STAR** | Situation-Task-Action-Result, the behavioral interview narrative structure. |
| **Hiring manager** | The hiring manager round. |
| **C.A.S.E.** | Clarify → Architect → Solve(Delta) → Evaluate, the four steps of a case interview. |

## Awesome FDE / strategy and compliance additions

| Term | Meaning |
|------|------|
| **The Delta** | The engineering gap between what the product does out of the box and the customer's mission success (common in the Palantir context). |
| **Productized Consulting** | Solving the customer's unique problems with code that can eventually flow back into the core product. |
| **Embedded Engineering** | Holding the customer's credentials, joining the customer's collaboration channels, and delivering directly to the customer's production. |
| **Last-Mile Integration** | Connecting modern SaaS/AI to legacy, poorly documented enterprise systems. |
| **Air-Gap / Tactical Edge** | Zero or intermittent network connectivity; requires local repositories and offline weights. |
| **VPC SC** | VPC Service Controls, the cloud service perimeter that prevents data exfiltration. |
| **Hardening** | The hardening from "runs on my machine" to meeting SOC2/HIPAA and the like. |
| **Shadow IT** | Unapproved tools/libraries that often hide "the cleanest, most useful data." |
| **System of Record (SoR)** | The authoritative data source for a class of information. |
| **ADK** | Agent Development Kit, Google's open-source multi-agent framework. |
| **A2A** | The Agent2Agent protocol, for discovery and collaboration between agents. |
| **Grounding** | Connecting an LLM to ground-truth data (RAG/search) so answers are citable. |
| **Pairwise Evaluation** | A judge model compares two outputs and gives its reasoning (evolved from the original AutoSxS idea). |
| **Faithfulness** | The degree to which an answer draws only on the retrieved context (an inverse hallucination score). |
| **SOW / MSA** | Statement of Work / Master Service Agreement. |
| **Cost of Inaction** | A quantified argument for what every day without deployment costs. |
| **UAT** | User acceptance testing. |
| **Day 2 Operations** | Monitoring, retraining, and the Run Team after the FDE leaves. |
| **ATO / STIG / CMMC / FedRAMP** | Government and defense certification/hardening acronyms; see the air-gapped note. |
| **MECE / BLUF** | Mutually exclusive, collectively exhaustive; bottom line up front. |
| **Medallion** | The Bronze/Silver/Gold data layering. |

## How to use this table

1. Hit an English acronym in the body text → check this table first, then open the dedicated note  
2. Before an interview: copy "Interview-related + Delta/Eval/HITL" onto a 1-page cheat sheet  
3. Writing client documents: prefer business language, and attach the English term in parentheses once  

**Don't confuse the near-synonyms:** PoC ≠ Pilot ≠ Production; SE ≠ FDE; a hallucination is not unauthorized access.

---

## References and sources

This article contains original terminology curation, merged with a Chinese-language rendering of the Awesome FDE Glossary; see [sources.md](../../../references/sources.md) and the [Awesome overview](../../../docs/07-外文精读/08-Awesome-FDE课程体系总览.md) for details.
