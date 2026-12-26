<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/README.md sha256:cd95fd5d0ad15511e043d605f5bdb6417673e596e18ab1ed68ad96b698698e4c -->
# 05 · MLOps and the lifecycle

A concept track on MLOps for FDEs: from drift monitoring, model registry and promotion, CI/CD, monitoring, and feature governance, to vendor model changes and eval gates. Original content written in Chinese, emphasizing on-call readiness, rollback, and auditability; read alongside `docs/03-AI落地`, `docs/04-生产系统设计`, and `docs/03-评测与ML基础`.

## How to read it

1. **Where the problems come from**: read **01 drift** and **04 monitoring** first — how things break in production.  
2. **How change stays controlled**: **02 registry and promotion** → **03 model CI/CD** → **07 eval gates**.  
3. **The data side**: **05 feature stores** (prevents training-serving skew).  
4. **External shocks**: **06 model versioning and migration** (the vendor generation-change playbook).

## Topic index

| # | File | In one line |
|---|------|--------|
| 01 | [Data drift and concept drift](./01-data-drift-and-concept-drift.md) | did the distribution change, or the rule |
| 02 | [Model registry and promotion](./02-model-registry-and-promotion.md) | registration and controlled release |
| 03 | [Model CI/CD](./03-model-ci-cd.md) | intelligent changes go through the pipeline |
| 04 | [Model monitoring](./04-model-monitoring.md) | system + data + quality, three layers |
| 05 | [Feature stores](./05-feature-stores.md) | one set of feature definitions serving training and inference |
| 06 | [Model versioning and migration](./06-model-versioning-and-migration.md) | vendor generation changes with gates |
| 07 | [Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md) | red light means no launch |

## Other documents in this knowledge base

- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md)
- [LLM eval double loop](../../03-ai-in-production/llm-eval-double-loop.md)
- [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md)
- [04-Production system design](../04-production-system-design/README.md)
- [03-Evaluation and ML fundamentals](../03-evaluation-and-ml-fundamentals/README.md)
