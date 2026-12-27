<!-- en-source: docs/10-概念课程/README.md sha256:30daf7903ff7d531d458a0b7fba2f928b46dc0965d6f4d94780991dddcb7faf7 -->
# Concept courses master index

This directory holds the **original Chinese-language concept courses** shared by FDE interview preparation and field work: track by track, they build intuition, worked examples, and trade-offs, then return to the interview questions to practice spoken delivery.

## Relationship to `docs/09-面试题`

| | Concept courses (this directory) | Interview questions (`docs/09-面试题`) |
|--|------------------|---------------------------|
| Goal | Build intuition, decision frameworks, field usage | Practice answer structure and speaking rhythm |
| How to read | First understand "why / when to choose" | Then practice "how to say it in 60 seconds" |
| Output | Concept cards ready for customer conversations | Standard answers ready for the interview |

**In one sentence: concept courses teach intuition, interview questions drill spoken delivery.** The two tracks overlap heavily in topics (context windows, RAG, rate limiting, coding questions, and more) — use these courses as your foundation, then go to the matching question numbers in `09-面试题` and practice out loud. For behavioral and customer scenarios, see also `docs/04-面试通关` (customer simulations, Decomposition, STAR).

## The eleven tracks

| # | Track | README |
|---|------|--------|
| 01 | LLM and GenAI fundamentals | [01-LLM and GenAI fundamentals/README.md](./01-llm-and-genai-fundamentals/README.md) |
| 02 | Retrieval and agents | [02-Retrieval and agents/README.md](./02-retrieval-and-agents/README.md) |
| 03 | Evaluation and ML fundamentals | [03-Evaluation and ML fundamentals/README.md](./03-evaluation-and-ml-fundamentals/README.md) |
| 04 | Production system design | [04-Production system design/README.md](./04-production-system-design/README.md) |
| 05 | MLOps and the lifecycle | [05-MLOps and the lifecycle/README.md](./05-mlops-and-lifecycle/README.md) |
| 06 | ML infrastructure and serving | [06-ML infrastructure and serving/README.md](./06-ml-infrastructure-and-serving/README.md) |
| 07 | Data and SQL engineering | [07-Data and SQL engineering/README.md](./07-data-and-sql-engineering/README.md) |
| 08 | AI safety, privacy, and governance | [08-AI safety, privacy, and governance/README.md](./08-ai-security-privacy-and-governance/README.md) |
| 09 | Coding and engineering craft | [09-Coding and engineering craft/README.md](./09-coding-and-engineering-craft/README.md) |
| 10 | Client-facing craft | [10-Client-facing craft/README.md](./10-client-facing-craft/README.md) |
| 11 | First principles of backend development | [11-First principles of backend development/README.md](./11-backend-development-first-principles/README.md) |

## Suggested learning path (at a glance)

1. **Generative foundations**: 01 → (when you need retrieval) 02  
2. **Can it go live**: 03 evaluation → 04 production → 05 MLOps  
3. **It runs, and the cost math works**: 06 serving ↔ 04 cost/rate limiting  
4. **Getting data in**: 07; **not blowing up the enterprise**: 08  
5. **Coding rounds and field engineering**: 09  
6. **Client site and behavioral interviews**: 10 (paired with `docs/02-交付方法论`)  
7. **No backend / catching up on backend fundamentals**: 11 (HTTP → layering → DB → queues → security → performance)

## Writing conventions

Each track follows a seven-part structure: **one-sentence intuition → explanation → worked example → interview trade-offs → field usage → related notes in this knowledge base → sources**. Original Chinese content, with an emphasis on FDE trade-offs; it does not copy the body text of external paid sites.

## Related entry points

- Interview questions overview: [`docs/09-面试题`](../09-interview-questions/README.md)  
- Delivery methodology: [`docs/02-交付方法论`](../../../docs/02-交付方法论/)  
- Interview success (customer simulations / Decomposition): [`docs/04-面试通关`](../../../docs/04-面试通关/)  
- Public concept map cross-reference: [`docs/07-外文精读/10-FDEInterviews公开站点地图.md`](../../../docs/07-外文精读/10-FDEInterviews公开站点地图.md)
