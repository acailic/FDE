<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/README.md sha256:99a09a600e9ce9472243eea0973ef46e053eaa126dc88fbc9ade6586a622e535 -->
# 11 · Backend development first principles

This directory explains the "rules of backend development" from first principles: it is not bound to any one language or framework. First it builds **mental models that transfer across tech stacks**, and only then talks about how to write Express / Spring / FastAPI / Rails.

For: people who **can't do backend yet, or can only write CRUD inside one framework and can't read what a production-grade backend is doing**. After reading it you should be able to judge on your own: where requests enter, where they are validated, who owns the business logic, how data is stored, how errors are exposed, how to scale, how to stay secure, and how to go live.

> Source: video transcripts in `待整理的后端开发课程/` (the backend first principles series). **Lessons 01–31 have all been organized into complete Chinese notes** (about 7900 lines).

## Relationship to other tracks in this knowledge base

| Track | Relationship |
|------|------|
| [09 Coding and engineering craft](../09-coding-and-engineering-craft/README.md) | Testability, caching, concurrency and other "craft"; this track covers the full landscape of backend system rules |
| [04 Production system design](../04-production-system-design/README.md) | Production patterns like rate limiting, circuit breaking, backpressure; this track lays the HTTP/layering/queue groundwork first |
| [07 Data and SQL](../07-data-and-sql-engineering/README.md) | Deeper SQL/pipelines; this track first explains why databases exist and the ORM/transaction intuition |
| [08 AI security and privacy](../08-ai-security-privacy-and-governance/README.md) | Enterprise SSO/JWT and the like; this track's lessons 08/20 cover generic authentication and injection defense first |
| [05 Skill building](../../05-skill-building/README.md) | A remediation map for beginners; this track works as the main textbook for "backend rules" |

## Lesson index

### A. Getting started and how to learn (01–04)

| # | File | In one sentence |
|---|------|--------|
| 01 | [01-后端第一性原理路线图.md](./01-backend-first-principles-roadmap.md) | Backend is far more than CRUD; the whole learning map and its priorities |
| 02 | [02-真正后端工程师的学习路径.md](./02-real-backend-engineer-learning-path.md) | Stories and philosophy first, then implementation, then language deep dives |
| 03 | [03-什么是后端如何工作为何需要.md](./03-what-is-a-backend-how-and-why.md) | How a request jumps from the browser to a process in the cloud |
| 04 | [04-第一性原理学习后端的收益.md](./04-benefits-of-first-principles-backend-learning.md) | Why you don't panic when switching languages or entering an unfamiliar codebase |

### B. Requests entering the system (05–11)

| # | File | In one sentence |
|---|------|--------|
| 05 | [05-HTTP协议详解.md](./05-http-protocol-explained.md) | The stateless language: methods, headers, status codes, CORS, caching |
| 06 | [06-路由Routing.md](./06-routing.md) | URL + method → handler; versioning and grouping |
| 07 | [07-序列化与反序列化.md](./07-serialization-and-deserialization.md) | Bytes ↔ in-memory objects; the JSON vs binary trade-off |
| 08 | [08-认证与鉴权.md](./08-authentication-and-authorization.md) | Who you are / what you may do; sessions and JWT |
| 09 | [09-校验与转换Validation.md](./09-validation-and-transformation.md) | Server-side validation is the real security gate; conversion and sanitization |
| 10 | [10-Handler服务仓储中间件与请求上下文.md](./10-handlers-services-repositories-middleware-context.md) | Layer responsibilities, middleware chains, request-scoped state |
| 11 | [11-REST-API设计与CRUD.md](./11-rest-api-design-and-crud.md) | Resource orientation, CRUD mapping, pagination, filtering, versioning |

### C. Data, speed and asynchrony (12–15)

| # | File | In one sentence |
|---|------|--------|
| 12 | [12-数据库基础.md](./12-database-fundamentals.md) | Persistence, ACID/CAP, indexes, transactions, ORMs, migrations |
| 13 | [13-缓存Caching.md](./13-caching.md) | Store a subset in a faster place; strategy and invalidation matter more than "using Redis" |
| 14 | [14-后台任务与队列.md](./14-background-tasks-and-queues.md) | Stepping out of the request-response loop; retries, idempotency, priorities |
| 15 | [15-Elasticsearch全文检索.md](./15-elasticsearch-full-text-search.md) | Inverted indexes and BM25; why `LIKE` can't keep up |

### D. Running reliably (16–19)

| # | File | In one sentence |
|---|------|--------|
| 16 | [16-错误处理.md](./16-error-handling.md) | fail-fast / graceful degradation; global handlers and friendly errors |
| 17 | [17-配置管理.md](./17-configuration-management.md) | Externalize environment and secrets; feature flags and multi-environment |
| 18 | [18-日志监控与可观测性.md](./18-logging-monitoring-and-observability.md) | logs / metrics / traces; structured logging and alerting |
| 19 | [19-优雅停机Graceful-Shutdown.md](./19-graceful-shutdown.md) | Signal → stop accepting → drain in-flight → close resources |

### E. Security and performance (20–22)

| # | File | In one sentence |
|---|------|--------|
| 20 | [20-后端安全.md](./20-backend-security.md) | Injection, parameterization, password hashing, defense in depth |
| 21 | [21-扩展与性能.md](./21-scaling-and-performance.md) | Percentile latency, throughput, utilization curves, N+1, indexes |
| 22 | [22-扩展与性能续-水平扩展.md](./22-scaling-and-performance-horizontal-scaling.md) | Horizontal scaling, statelessness, load balancing and session stickiness |

### F. Concurrency, storage and real time (23–26)

| # | File | In one sentence |
|---|------|--------|
| 23 | [23-并发与并行.md](./23-concurrency-and-parallelism.md) | I/O eats concurrency, CPU eats parallelism; threads / event loops / race conditions |
| 24 | [24-对象存储与大文件.md](./24-object-storage-and-large-files.md) | Why files don't go on the app disk; S3 intuition and presigned URLs |
| 25 | [25-大文件分片与Multipart上传.md](./25-large-file-chunking-and-multipart-upload.md) | The single-PUT size cap; chunking, resumable uploads and final assembly |
| 26 | [26-实时后端系统.md](./26-realtime-backend-systems.md) | Polling / SSE / WebSocket / pub-sub |

### G. Quality, contracts and go-live (27–31)

| # | File | In one sentence |
|---|------|--------|
| 27 | [27-测试与代码质量.md](./27-testing-and-code-quality.md) | A bad test is worse than none; the pyramid and maintainable assertions |
| 28 | [28-十二要素应用12-Factor.md](./28-twelve-factor-app.md) | Config into the environment, logs to stdout, stateless processes |
| 29 | [29-OpenAPI标准.md](./29-openapi-standard.md) | Routes/code/docs unified; contracts and API-first |
| 30 | [30-Webhooks.md](./30-webhooks.md) | The other side's server calls you back; signature verification, retries, idempotency |
| 31 | [31-后端工程师的DevOps.md](./31-devops-for-backend-engineers.md) | localhost → the public internet; CI/CD, containers, releases and reliability |

## Suggested reading order

1. **Build the map**: 01 → 02 → 03 → 04  
2. **The life of one request**: 05 → 06 → 07 → 08 → 09 → 10 → 11  
3. **Data and asynchrony**: 12 → 13 → 14 → 15  
4. **Go-live essentials**: 16 → 17 → 18 → 19 → 20 → 21 → 22  
5. **Advanced capabilities**: 23 → 24 → 25 → 26  
6. **Quality and delivery**: 27 → 28 → 29 → 30 → 31  

Beginners can first skim the [Programming catch-up map for total beginners](../../05-skill-building/beginner-programming-catch-up-map.md), then start at lesson 01 of this track.

## How to read one note

1. **One-sentence intuition** — grab the core metaphor  
2. **What problem this lesson solves** — the learning goals  
3. **Core concepts in detail** — mechanisms and rules (the main point)  
4. **Backend rules and best practices (checklist)** — audit your codebase against it  
5. **Common pitfalls and anti-patterns** — step in fewer holes  
6. **Relationship to neighboring lessons** — string it into a system  
7. **References and sources** — back to the original transcript paths  

## Source material progress

| Item | Explanation |
|----|------|
| Source directory | [`待整理的后端开发课程/`](../../../../待整理的后端开发课程) |
| Organized so far | **All of lessons 1–31** (notes 01–31) |
| Language | Original Chinese synthesis, not a verbatim translation of English subtitles |

## Related entry points

- Concept course master index: [../README.md](../README.md)  
- Coding craft: [../09-编码与工程手艺/README.md](../09-coding-and-engineering-craft/README.md)  
- Production systems: [../04-生产系统设计/README.md](../04-production-system-design/README.md)
