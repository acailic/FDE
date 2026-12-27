<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/01-后端第一性原理路线图.md sha256:e62ca6c8c1c5c1361ebcee4e6dc93200b5a0e5e0c595e1bfbd5f3c4488004ebf -->
# 01 · Backend first-principles roadmap

One-line intuition: the backend is far more than CRUD APIs — it is building reliable, scalable, fault-tolerant and maintainable systems out of language-agnostic basic building blocks; this lesson gives you a complete map of what to learn first, what to learn later, and how the concepts fit together.

## What problem this lesson solves

- The backend is a huge domain with thousands of resources online; you **don't know what to learn, how to prioritize, or when the concepts start forming a whole**.
- Many people start from university, a bootcamp, or a single language framework (Express, Spring Boot, Rails) and grope their way forward by trial, error and help from others — it **takes years to grasp the principles**.
- If you only know one language ecosystem, your **underlying systems knowledge doesn't transfer** when you switch stacks (say, Rails → Go), leaving blind spots.
- This lesson gives a video roadmap that starts **from first principles**: first a high-level understanding, then layer by layer into protocols, routing, serialization, authentication... all the way to DevOps.

## Core concepts explained

### What backend engineering actually is

Course definition: backend engineering means building **reliable, scalable, fault-tolerant, maintainable** codebases and **efficient systems** — far more than a pile of CRUD APIs.

### Why learn from first principles (the two core pain points)

1. **Plenty of resources but no big picture**: you don't know when or how the concepts fit together, and the learning stretch drags out to years.
2. **Starting from a language/framework perspective**: you see problems through the lens of one ecosystem, which leaves blind spots; switching languages without understanding the underlying systems leaves you little that transfers.

The answer: organize the material around **fundamental concepts** (drawn from books and open-source practice), not tied to any one framework.

### Roadmap overview (the topics the course covers)

The list below follows the order the course presents; later lessons will expand each one in turn.

#### 1. High-level understanding: how a request reaches the backend

- How a request issued by the browser passes through hops such as the network and firewalls, gets routed to a backend running remotely (say, on AWS), and a response comes back.
- Builds a vivid picture of how client ↔ server communicate.

#### 2. The HTTP protocol

- The role of HTTP and what raw messages look like.
- **Header types**: request headers, representation headers, general headers, security headers.
- **HTTP methods**: GET / POST / PUT / DELETE and more — when to use them, their semantics and principles.
- **The CORS flow**: simple requests vs preflight requests; what the browser → server → browser round trip looks like.
- **Response structure** and **status codes**: when to return which class of code, and the codes you'll actually use.
- **HTTP caching**: ETag, `max-age` and more.
- The differences between **HTTP/1.1 vs HTTP/2 vs HTTP/3**.
- **Content negotiation**, **persistent connections**.
- **Compression**: gzip / deflate / Brotli (BR) and the common choices.
- **Security**: SSL / TLS / HTTPS.

#### 3. Routing

- How a URL maps to server-side logic; how routing relates to HTTP methods.
- Components: path parameters, query parameters.
- Route types: static, dynamic, nested, hierarchical, catch-all / wildcard, and regex routes.
- Several ways to do **API versioning**; how to **deprecate** gracefully; industry practice.
- **Route grouping**: helps with versioning, permissions and shared middleware.
- Protecting routes and optimizing route-matching performance.

#### 4. Serialization / deserialization

- Encoding data into the wire format before sending; decoding it back into the language's native structures on arrival.
- Why it's needed: interoperability standards.
- Formats: text (JSON / XML) vs binary (Protocol Buffers and more); performance differences and how to choose.
- How different languages implement it; a deep dive into JSON: structure, types (string / number / boolean / array / object), nesting and collections.
- Deserializing into Python dicts, Go structs, JS objects and more.
- Common mistakes: missing or extra fields, null, dates and time zones.
- Custom serialization; error handling (invalid data, conversion failures, unknown fields).
- Security: injection risks; **validating before deserializing**; JSON Schema.
- Performance: compression, dropping unused fields; the readability/performance trade-off between text and binary.

#### 5. Authentication / authorization

- Why it's needed; stateful vs stateless.
- Basic Auth, Bearer Token, Session, JWT, Cookie.
- OAuth, OpenID Connect; API keys; multi-factor authentication (MFA).
- Salting, hashing and other cryptographic measures.
- Access control: ACL, RBAC, ReBAC and more.
- Security practices: cookie security, defense against CSRF / XSS / MITM; audit logs (authentication/authorization events, failed logins, privilege escalations, access to sensitive resources).
- Vague error messages to prevent information leaks; consistent responses across failure modes; rate limiting and account lockout.
- **Defending against timing attacks**: for example, "username does not exist" and "wrong password" take different amounts of time, which can be used to infer whether credentials are valid.

#### 6. Validation / transformation

- **Syntactic validation**: whether an email, phone number or date format is valid.
- **Semantic validation**: a birthday can't be in the future; age between 1–120.
- **Type validation**: whether something is a string / int / array / object.
- Client-side vs **server-side validation**: the client improves UX; the server is the real security boundary (the gate into business logic).
- **Fail fast**: return early and cut wasted processing; keep validation rules as consistent as possible between front end and back end.
- **Transformation**: query/path parameters are all strings, so IDs need converting to numbers; align date formats.
- **Normalization**: lowercase emails, strip whitespace, add country codes to phone numbers.
- **Sanitization**: defending against SQL injection and more.
- Complex logic: field relationships (password matches confirmation), conditional validation (only require a partner's name when married), chained validation.
- Errors: meaningful messages; aggregate several errors at once; deliberately vague wording for sensitive cases (say, "invalid credentials" rather than "wrong password").
- Failed transformations (invalid JSON, failed date parsing) must be handled gracefully; the performance trade-offs of validation and returning early.

#### 7. Middleware

- What it is, when to use it, and its role in the request lifecycle (pre-request / post-response).
- **Chained execution**: run one after another and call `next` until the final Handler.
- **Order is critical** — example: logging → authentication → validation → route handling → error handling.
- Early exits and short-circuits (such as 404).
- Common middleware: security headers (`X-Content-Type-Options`, HSTS, CSP), CORS, CSRF protection, rate limiting, reused authentication, logging/observability, uniform error formatting, compression, parsing JSON/forms/files (including multipart).
- Keep them lightweight; the right order affects both performance and security.

#### 8. Request context

- Metadata scoped to the request, passed through middleware, controllers and services; **valid only for that request**.
- Lifecycle: holds state for the duration of the request and shares it across layers without hard coupling.
- Components: HTTP method / URL / headers / query / body; session and user info (usually injected by auth middleware); trace / request IDs; custom per-request data (cached results, permission check results).
- Use cases: authentication, rate limiting, tracing, logging.
- Timeouts and cancellation signals; keep it lightweight, clean up after the request ends to prevent leaks; avoid passing everything through context, which couples layers.

#### 9. Handler / Controller / Service and CRUD

- Division of responsibilities from an MVC perspective; use middleware to lighten the load.
- Centralized error handling; consistent formats for success and error responses.
- Mapping CRUD to HTTP methods: POST to create (usually 201 / 400); GET for lists or a single resource; PUT/PATCH to update; DELETE to delete.
- Pagination, search, sorting, filtering; strict validation, consistent formats, payload limits, masking sensitive fields, error handling, authorization.

#### 10. RESTful architecture and best practices

- Design around resources; respect HTTP semantics.
- Filtering and pagination practices.
- Versioning: URI / header / query / media type.
- Design with an OpenAPI mindset; content negotiation; meaningful error messages; client-side caching with ETag and friends; optimizing large requests/responses.

#### 11. Databases

- Relational vs non-relational; when to use which.
- Theory: ACID, CAP.
- Queries and joins; schemas and indexes; query optimization, caching, connection pooling.
- Integrity: constraints, transactions, concurrency; ORM trade-offs; migrations.

#### 12. The business logic layer (BLL)

- Layering the request lifecycle: validation/routing/middleware/handlers lean toward the **presentation layer**; in the middle sits the **business logic layer**; below that the **data access layer (DAL)**.
- Principles: separation of concerns, single responsibility, open/closed, dependency inversion.
- Components: services, domain models (User/Order), business rules and business validation.
- How errors propagate correctly from the service up to the presentation layer.

#### 13. Caching

- Why it's needed; how it differs from database persistence.
- Types: in-memory, browser, database caches; client side vs server side.
- Strategies: Cache-aside, Write-through, Write-behind/back, Read-through.
- Eviction: LRU, LFU, TTL, FIFO; invalidation: manual, TTL, event-driven.
- Tiers: L1 in-memory, L2 distributed; tiering (hot data in the small, fast L1, cold data in the large, slow L2).
- Web: caching static assets and API response headers; pushing DB-side query results into Redis; optimizing the hit/miss ratio.

#### 14. Transactional emails

- Use cases; structure: subject, preheader text, header, body, CTA, footer; personalization with dynamic parameters.

#### 15. Task queuing / scheduling

- Use cases: sending emails, processing images, third-party APIs/payments/webhooks, heavy computation, bulk cleanup (when a user clicks "delete all my data" it should run asynchronously and not block the request).
- Scheduling: backups, periodic notifications, syncs, clearing logs/caches.
- Components: Producer, Queue, Consumer, Broker, Backend; dependency chains and parent/child tasks; waiting on task groups to finish concurrently; retries; priorities and rate limiting (payments before notifications).

#### 16. Elasticsearch

- Why use it; inverted indexes, TF-IDF, segments, shards.
- Use cases: typeahead, log analysis, full-text search.
- Indexing and querying; relevance; text vs keyword, analyzers, boosting, pagination.
- Advanced: filters, aggregations, fuzzy queries; Kibana; explicit mapping definitions, shard counts, bulk indexing, avoiding wildcard abuse.

#### 17. Error handling

- Types: syntax, runtime and logic errors.
- Strategies: fail-safe / fail-fast, graceful degradation, prevention.
- Practices: catch early, never swallow errors, custom error types, fail gracefully, log messages and stack traces.
- Global error handling; user-friendly, actionable feedback; monitoring (Sentry, ELK); email/Slack alerts.

#### 18. Config management

- Flexibility: environment-specific settings decoupled from application logic.
- Use cases: multiple environments, securely managing keys/certificates, feature flags.
- Types: static (DB credentials, API endpoints), dynamic (feature flags, rate limits), sensitive configuration.
- Sources: `.env` / JSON / YAML; environment variables vs command-line flags vs static files.

#### 19. Logging / monitoring / observability

- Logging vs tracing vs monitoring vs observability.
- Log types: system, application, access, security; levels: debug / info / warn / error / fatal.
- Structured vs unstructured; centralization, rotation and retention, keeping context, **never logging passwords/API keys**.
- Monitoring: infrastructure, APM, availability; Prometheus, Grafana; thresholds and avoiding alert fatigue.
- The three pillars of observability: Logs, Metrics, Traces; compliance and security.

#### 20. Graceful shutdown

- Scenarios: restarts, scaling down in the cloud, microservices, long-running tasks.
- Signals: SIGTERM / SIGINT / SIGHUP and more.
- Steps: catch the signal → stop accepting new requests → finish in-flight requests → close external resources (DB, files) → exit the process.

#### 21. Security

- Attack surface: SQLi, NoSQLi, XSS, CSRF, broken authentication, insecure deserialization and more.
- Design principles: least privilege, defense in depth, secure failure defaults, separation of duties, Security by Design.
- Input validation and sanitization, rate limiting, CSP, CORS, SameSite cookies, event monitoring.

#### 22. Scaling / performance

- Metrics: response time, resource utilization, bottleneck identification.
- DB: avoiding N+1 queries, correct joins, appropriate lazy loading, indexes, batch processing.
- Preventing leaks: closing file handles/connections, cleaning up long-running tasks; trimming payloads and compressing.
- Testing and profiling; clarity and maintainability first, avoid premature optimization; modularity; degrade gracefully under load; move non-critical work to background queues.

#### 23. Concurrency / parallelism

- Concurrency helps with I/O-bound work; parallelism helps with CPU-bound work.

#### 24. Object storage and large files

- Such as S3; chunking, streaming; multipart uploads.

#### 25. Real-time backends

- WebSocket, Server-Sent Events, Pub/Sub.

#### 26. Testing and code quality

- Unit, integration, E2E, functional, regression, performance, load/stress, UAT and security testing.
- TDD; CI/CD automation; linting/formatting; cyclomatic complexity, maintainability index and more.

#### 27. The 12-Factor App

#### 28. The OpenAPI standard

- Why to follow it; documentation, automation, ecosystem (Swagger, Codegen, Postman); the Swagger → OpenAPI history and versions.
- Document structure: metadata, paths, parameters, schemas, components, security, responses.
- OpenAPI 3.0 / 3.1; avoiding duplication, adhering to the standard.
- **API-First**: write the spec before implementing.

#### 29. Webhooks

- Use cases: notifications, third-party integrations.
- APIs (client polling) vs webhooks (server push).
- Components: URL, event triggers, payloads, HTTP method, response handling.
- Practices: signature verification, HTTPS, fast responses, retries, logging; testing with ngrok or similar; Stripe / GitHub / Slack / Discord and more.

#### 30. DevOps concepts backend engineers need

- CI / CD / Continuous Deployment.
- IaC, configuration management, version control.
- Docker, Kubernetes, CI/CD pipelines.
- Horizontal vs vertical scaling; blue-green, rolling and other deployment strategies.

### Learning-path mind map (how the concepts connect)

```mermaid
flowchart TB
  A[High level: how a request reaches the server] --> B[HTTP protocol]
  B --> C[Routing]
  C --> D[Serialization/deserialization]
  D --> E[Authentication & authorization]
  E --> F[Validation & transformation]
  F --> G[Middleware + request context]
  G --> H[Handler / CRUD / REST]
  H --> I[Databases + BLL]
  I --> J[Caching / queues / search / email]
  J --> K[Errors / config / observability / graceful shutdown]
  K --> L[Security / performance / concurrency / real time]
  L --> M[Testing / 12-Factor / OpenAPI / Webhooks / DevOps]
```

## Backend rules and best practices (checklist)

- [ ] Aim for "reliable, scalable, fault-tolerant, maintainable" rather than "knowing how to write a few CRUD endpoints".
- [ ] Learn **cross-language concepts** first, then pick a language/framework to implement in, so a single ecosystem doesn't hold you hostage.
- [ ] Follow the roadmap HTTP → routing → data in and out → security → layering → data and caching → operations, going **deeper in order** instead of jumping around at random.
- [ ] For every topic, ask: what problem does it solve? Which hop in the request chain does it sit at? How does it behave when it fails?
- [ ] What transfers across languages is **the problems and principles** (auth, validation, middleware ordering), not memorized APIs of a particular library.
- [ ] Include the security topics (CORS, auth error messages, timing attacks, validating before deserializing) in your mental model from day one.
- [ ] Memorize the middleware and layering order as a rule: logging → authentication → validation → business logic → error handling.

## Common pitfalls and anti-patterns

- **Learning only framework tutorials**: you can call Express/Spring APIs but don't understand HTTP/CORS/idempotency, so production problems leave you blind.
- **Seeing everything through a language lens**: switching stacks means starting from zero.
- **Hoarding resources with no route**: hundreds of saved bookmarks but no concept map.
- **Getting stuck on low-level networking details too early** (later lessons will repeat this warning): the application layer is enough to start; don't fall into the TCP/TLS rabbit hole right away.
- **Treating CRUD as the whole backend**: ignoring queues, caching, observability, graceful shutdown and defense in depth.

## Relation to the previous and next lessons

- **This lesson**: the map and motivation for the whole series, without going deep into any single implementation.
- **Next lesson (02)**: the three-stage learning path of a real backend engineer (story/philosophy → implementation → production projects) and expectation setting.
- **After that**: starting from "what is a backend", each topic unfolds in the order listed here (HTTP, routing, serialization...).

## References and sources

- Original course subtitles: `待整理的后端开发课程/1. 1. Roadmap for backend from first principles.md`

