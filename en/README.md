<!-- en-source: README.md sha256:dc60b74051b987b30683547932b8e55f0a2dc7af8961efe331e022bc457b1714 -->
# The FDE knowledge base: getting AI actually delivered to the business

**English** · [简体中文](../)

An English-language learning and hands-on knowledge base for **FDE (Forward Deployed Engineer)** — the English edition of a Chinese-language knowledge base.

It does not just cover models and demos; it spans the complete path of an AI project from problem discovery, solution design, and POC, through productionization, to customer adoption:

> **Understand the business → model and decompose → deliver the AI system → verify the results → keep the customer using it**

[Read online (Chinese site)](https://vangong1999.github.io/FDE/) · [The four-week career-change path](./docs/00-getting-started/learning-path-career-changers.md) · [Interview question bank](./docs/09-interview-questions/README.md) · [Contributing guide (Chinese)](../CONTRIBUTING.md)

On [**X @huahua11022**](https://x.com/huahua11022) I share cutting-edge AI news, AI agent development, and AI Infra practice, and talk about open source projects and enterprise AI-in-production cases. Follow along!

If you are moving from backend / full-stack work into FDE, Applied AI, Solutions Engineer, or AI Architect roles, this repository can serve as a learning path, delivery handbook, and interview training ground.

## Why it is worth bookmarking

- **From role to outcomes**: what sets an FDE apart from an SWE, SE, or SA, and how to turn technical ability into customer outcomes.
- **From demo to production**: covering Discover → Design → Deploy → Review, RAG, agents, evals, guardrails, permissions, observability, and go-live.
- **From knowledge to drills**: interview questions, decomposition, system design, customer simulations, take-homes, and behavioral interview training.
- **From data to decisions**: the official Palantir Ontology documentation and the Ontology series, for understanding the enterprise semantic layer, business actions, and decision loops.
- **Ready to reuse**: templates for discovery interviews, problem statements, technical scope, POC acceptance, weekly reports, go-live checklists, and decision memos.

## Start here

| Your goal | Recommended entry point | What you get |
| --- | --- | --- |
| Backend / full-stack to FDE | [Career-change learning path](./docs/00-getting-started/learning-path-career-changers.md) | Role understanding, a capability map, and a four-week study order |
| Building AI engineering fundamentals from zero | [Beginner path](./docs/00-getting-started/learning-path-beginners.md) | A remedial map of programming, data, model, and system basics |
| Already running customer projects | [Delivery methodology](./docs/02-delivery-methodology/discover-design-deploy-review.md) | The delivery rhythm and checkpoints from discovery to go-live |
| Preparing for FDE / FDSE interviews | [The interview landscape](./docs/04-interviews/interview-overview-and-company-comparison.md) | Company differences, system design, decomposition rounds, and behavioral interviews |
| Filling AI concept gaps fast | [Concept courses](./docs/10-concept-courses/README.md) | LLM, RAG, agents, MLOps, serving, security, and the client-facing side |
| Learning Palantir Ontology | [Ontology documentation](../docs/14-Palantir-Ontology官方文档/README.md) | A Chinese-language index, glossary, and offline reading entry to the official documentation |

## The four-week core path

```text
Week 1  Role and problem awareness  →  what an FDE is, how to understand the customer and the business
Week 2  Delivery methodology        →  Discover → Design → Deploy → Review
Week 3  AI systems in production    →  RAG / agents / evals / permissions / productionization
Week 4  Interviews and field drills →  system design / decomposition / customer simulation / templates
```

For the advanced stage, keep going with [industry cases](./docs/06-industry-cases/README.md), [close readings of English sources](../docs/07-外文精读/README.md), [skill reinforcement](./docs/05-skill-building/README.md), and [course recording notes](../docs/11-从AIFDE到AgenticAI架构师/README.md).

## Content map

### Core reading

1. [Introduction and learning paths](./docs/00-getting-started/how-to-use-this-repo.md)
2. [Understanding the FDE role](./docs/01-understanding-the-role/what-is-fde.md)
3. [Delivery methodology](./docs/02-delivery-methodology/discover-design-deploy-review.md)
4. [Enterprise AI in production](./docs/03-ai-in-production/enterprise-ai-in-production-overview.md)
5. [Passing the FDE interview](./docs/04-interviews/interview-overview-and-company-comparison.md)

### Technology and engineering

- [Skill reinforcement](./docs/05-skill-building/README.md): data engineering, cloud architecture, networking, permissions, and solution productization
- [Industry cases](./docs/06-industry-cases/README.md): customer support, knowledge bases, developer copilots, contract review, and process agents
- [Close readings of English sources](../docs/07-外文精读/README.md): FDE, Applied AI, LLM security, and industry practice
- [Toolbox and templates](./docs/08-toolbox-and-checklists/README.md): turning methodology into executable checklists
- [Concept courses](./docs/10-concept-courses/README.md): 200+ original Chinese-language lessons on AI engineering and client-facing work

### Interviews, courses, and special topics

- [Interview question bank](./docs/09-interview-questions/README.md): LLM, RAG, agents, production systems, serving, security, and the client-facing side
- [From AI FDE to Agentic AI architect](../docs/11-从AIFDE到AgenticAI架构师/README.md): course recording notes and hands-on notes
- [Understanding FDE series](../docs/12-读懂FDE系列/README.md): themed articles from role value to customer delivery
- [Understanding Ontology series](../docs/13-读懂Ontology系列/README.md): from a data center to a decision center
- [Official Palantir Ontology documentation](../docs/14-Palantir-Ontology官方文档/README.md): a Chinese-language index, glossary, and offline docs

## Templates you can take as-is

- [Discovery interview notes](./docs/templates/discovery-interview-notes.md)
- [Problem statement](./docs/templates/problem-statement.md)
- [Technical scope PRD](./docs/templates/tech-scope-prd.md)
- [POC acceptance form](./docs/templates/poc-acceptance-form.md)
- [Go-live checklist](./docs/templates/go-live-checklist.md)
- [Weekly report](./docs/templates/weekly-report.md)
- [Executive weekly report (WES)](./docs/templates/executive-weekly-report-wes.md)
- [Decision memo](./docs/templates/decision-memo.md)
- [Site survey](./docs/templates/site-survey.md)

## Using this together with the other knowledge bases

If you want to go deeper on model inference or agents, pair this with the author's two specialty knowledge bases:

- [AI inference engineering](https://github.com/VanGong1999/ai-inference): GPUs, GPU memory, serving, batching, KV cache, vLLM, performance and cost
- [AI agent knowledge base](https://github.com/VanGong1999/llm-agents-interview): agent interviews, system design, tool calling, multi-agent, and guardrails

## Reading locally and site development

The lesson bodies are Markdown and read fine directly on GitHub. The `web/` directory in the repository is the dashboard front end of the online site, with a document index and a knowledge graph.

```bash
git clone https://github.com/VanGong1999/FDE.git
cd FDE/web
npm install
npm run dev
```

Production build:

```bash
npm run build
```

If you only want to read the content, just open [the online site](https://vangong1999.github.io/FDE/) — no dependencies needed.

The English edition is not on that site yet: read it on GitHub under `en/`, or serve the repository root (for example `python3 -m http.server 3000`) and open `en/` — it is a docsify page with its own sidebar.

## How to contribute

Contributions are welcome: add cases, fix links, improve templates, add interview questions, or propose better learning paths. Before starting, read [CONTRIBUTING.md](../CONTRIBUTING.md) and in particular:

- Put new content in the matching topic directory and update the index or `_sidebar.md` in sync
- Turn external material into original synthesis, close readings, or loose translation — never wholesale copying
- Cite outside views and material under [References and sources](../references/sources.md) at the end of the article
- In the PR description, state what problem the content solves and how readers can verify it

If this repository saved you some detours, a Star is appreciated; if you want to keep organizing it in your own learning or team knowledge base, fork it and submit improvements.

## Copyright and citation

- Original content in this repository is under the [MIT License](https://github.com/VanGong1999/FDE/blob/main/LICENSE).
- Close readings of English sources, WeChat official account articles, and official documentation remain the property of their authors or original publishers; keep the original attribution when citing.
- The [Understanding FDE series](../docs/12-读懂FDE系列/README.md) and the [Understanding Ontology series](../docs/13-读懂Ontology系列/README.md) are offline archives of original articles from the WeChat official account "AI Office Worker Xiao Yi" (AI打工人小伊); see each article for its author, date, and source.
- Sources for the whole repository are in [references/sources.md](../references/sources.md).

## Feedback and discussion

Corrections, suggestions, and new topics are welcome via [GitHub Issues](https://github.com/VanGong1999/FDE/issues), and you can swap career-change, interview, and AI delivery experiences in [Discussions](https://github.com/VanGong1999/FDE/discussions).

## Project status

This is an open knowledge base that keeps evolving. Content will keep iterating along with the FDE role, AI engineering practice, and enterprise implementation experience; Star to follow updates, and fork to build your own learning branch.
