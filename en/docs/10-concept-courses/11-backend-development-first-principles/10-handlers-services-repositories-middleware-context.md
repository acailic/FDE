<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/10-Handler服务仓储中间件与请求上下文.md sha256:be185928bcd2b08360cc2541128d43a84ee5109218ea8770ff590a74377dae7e -->
# 10 · Handlers, services, repositories, middleware, and the request context

One-sentence intuition: after an HTTP request enters the server it passes through the **middleware chain → routing → Handler (fetch data / validate) → Service (do the work) → Repository (touch the database)**; along the whole way you can put request-specific shared state into the **Request Context**, and pass timeout/cancellation signals downstream with it.

## What problem this lesson solves

The previous lessons followed the request from the outside in: HTTP, routing, serialization, authentication, validation. This lesson assembles **the inside of the server** into one complete map:

1. What does the request lifecycle look like inside the server?
2. What do Handler / Service / Repository each do, and why split them?
3. What is middleware, what is `next`, and why is **ordering** fatal?
4. What coupling problem does the Request Context solve? How are timeouts and cancellation used?

> Note: the three-layer split is a **maintainability design pattern**, not a hard language rule; a small script can put everything in one function, but production-grade code almost always layers.

## Core concepts in detail

### 1. The request lifecycle inside the server

The client sends a request → the OS hands the connection arriving at some port (3000/4000…) to your process → **the entrance**.

From there until the response is written, the inside roughly goes through:

```
Entrance
  → (optional) global middleware (CORS, logging, rate limiting…)
  → route matching (/users, /users/:id …)
  → (optional) route-level middleware (authentication, permissions…)
  → Handler / Controller
       → binding/deserialization → validation and transformation
       → calls the Service
            → (optional) calls the Repository / external APIs / sends mail…
       ← gets the result back
  → the Handler decides the status code and response body
  → (optional) trailing middleware (compression, global error handling)
  → the response goes back to the client
```

The earlier lessons covered the external "client ↔ server" lifecycle; this lesson fills in the segment **inside the walls**.

### 2. Handler / Controller responsibilities

Routing maps the request to a pre-registered function — the **Handler** (some ecosystems call it the Controller).

At runtime it is usually injected with:

- **Request**: read the method, path, query, headers, body…
- **Response**: write the status code, headers, body…

(The exact API differs across Go / Express / Python frameworks; the pattern is the same.)

#### Typical Handler steps (the production-grade ideal path)

1. **Pull out the data**  
   - GET → the query (and path params)  
   - POST/PUT/PATCH → the body (DELETE depends on convention)  

2. **Deserialize / bind**  
   - JSON → local types (Go structs, Python dicts/classes, Rust structs…).  
   - Node often does this further upstream with a `json body parser` middleware, so by the Handler it is already an object.  
   - Binding failure → **400**, stop.

3. **Validate and transform** (lesson 9)  
   - Requiredness, types, semantics, defaults (if `sort` is not passed, default to `date`).  
   - Advice: design query parameters as **optional** wherever possible + server-side defaults (lesson 11 will stress this).

4. **Call the Service**  
   - Pass in the already-clean data + the authentication context (userId, permissions, and so on).

5. **Write the response back**  
   - Success: 200 / 201 / 204 and so on.  
   - Client error: 4xx; server error: 5xx.  
   - **The Controller decides the HTTP semantics**, not the Service.

The mantra: **the Controller controls what data comes in and out and the HTTP shape; the real "doing" happens in the Service.**

### 3. Service responsibilities

A Service should as far as possible be **HTTP-independent**: ordinary data in, ordinary data / domain results out. At a glance it should not reveal "this exists only for some REST endpoint".

What it may do:

- orchestrate several Repository calls and merge the results;
- send email and push notifications, call third-party APIs;
- pure business rules (touching no database at all is fine, for example sending mail only).

What it must not do:

- worry about Response status codes and headers;
- repeat HTTP binding/validation deep inside (that belongs at the boundary).

### 4. Repository responsibilities

**A single responsibility: build and run data access, return the results.**

- receives the fields needed for filtering, sorting, inserting;
- assembles queries / calls the ORM;
- returns the DB results.

Design advice:

- "List all books" and "get one book by ID" → **two methods**, not one method with optional parameters that sometimes returns an array and sometimes a single object.
- The Service orchestrates the repos; each repo keeps to "one thing at a time".

The three-layer isolation in summary:

| Layer | What it governs |
|----|--------|
| Handler | Input/output formats, HTTP, validation and transformation |
| Service | Business processing and orchestration |
| Repository | Database reads and writes |

### 5. Middleware

#### 5.1 What it is

Functions sandwiched between the lifecycle's "edges": between the entrance and routing, between routing and the Handler, between the Handler and the final response… you can hang them at all of these points.

Middleware is like a Handler in that it can touch the Request/Response, but it gets one extra thing: **`next`**:

- Calling `next` → hands execution to the **next** processing context (the next middleware, the route, or the Handler);
- Not calling `next` and writing the response directly → **short-circuits**, and the downstream Handlers never run at all (saves resources; commonly used for failed authentication and rate limiting).

Middleware is **optional**: things work without it; with it you handle cross-cutting concerns.

#### 5.2 Why it is needed (instead of just calling functions in every Handler)

A backend has hundreds or thousands of endpoints, one Handler each. Logging, CORS, authentication, rate limiting, compression, body parsing… if every Handler copies them or calls them manually → redundancy and missed cases.

Middleware = running this cross-cutting logic **once, uniformly** at fixed positions in the lifecycle, like "extracting repeated code into a function", except the framework calls the chain automatically.

#### 5.3 Order matters enormously

Requests flow one way: `M1 → M2 → … → Handler → …`.  
If the error-handling middleware sits in the middle, it cannot catch errors thrown by Handlers **after** it.

**A commonly recommended order (adjustable per project, but be deliberate about it):**

1. **CORS** (identify/mark allowed origins early; end early what should not pass)
2. **Security headers** (CSP and the like)
3. **Logging / monitoring** (assign a requestId and start recording as early as possible)
4. **Rate limiting** (stop hammering, return **429**)
5. **Body parsing / size limits**
6. **Authentication** (on failure short-circuit with **401**; on success write into the context)
7. **Authorization / permissions** (on failure **403**)
8. **Routing → Handler → Service → Repository**
9. **Compression** (gzip and the like for large JSON; browsers can decompress)
10. **Global error handling (last)** → uniform structured errors (message / code), distinguishing 4xx from 5xx

#### 5.4 Typical middleware examples

| Middleware | What it does |
|--------|--------|
| **CORS** | Reads the Origin; if it is an allowed frontend domain, writes the cross-origin-allowing response headers and calls `next`; otherwise writes no allowing headers and the browser blocks it |
| **Security headers** | Adds security-related headers to every response |
| **Authentication** | Takes the Session/JWT from the Cookie/headers; on failure immediately 401; on success writes userId/role into the **Request Context** and calls `next` |
| **Rate limiting** | Counts per IP (or user); over the limit returns 429 |
| **Logging** | Records the method, path, query, duration, status, requestId… |
| **Compression** | Compresses the outbound body |
| **Validation / binding** | Can also be pushed down into middleware, cutting Handler boilerplate |
| **Global error** | Catches any unhandled error on the chain and turns it into a stable JSON error response |

### 6. The Request Context

#### 6.1 The concept

**Shared state scoped to this one HTTP request** (usually key-value). Every middleware and Handler of that request can read/write it, and it is discarded when the request ends.

The purpose:

- avoid hard-passing `userId` down layer by layer as function arguments (too-tight coupling);
- while also avoiding global variables (concurrent requests would cross wires).

#### 6.2 Classic uses

1. **Authentication results**  
   After verifying the token, the auth middleware writes `userId`, `role`, and the permission list.  
   When a Handler creates a book: **take the userId from the context and write it into the DB** — **never** trust the `userId` in the client's body (a malicious user can forge someone else's ID).

2. **Request ID / tracing**  
   The entrance generates a UUID and writes it into the context and the logs; services pass it along as `X-Request-ID` → during incident triage you can thread together the whole call chain.

3. **Timeouts, cancellation, deadlines**  
   Put the cancellation signal / deadline into the context and pass it to downstream DB queries and HTTP clients.  
   The client disconnects or times out → downstream should stop, avoiding **infinite hangs** that fill up connections and threads.

> Go's `context.Context` and the extended `req` fields in many Node/Python frameworks are different implementations of the same idea.

### 7. Stringing it together end to end (the create-a-book example)

1. The request enters → CORS/logging/rate limiting pass.  
2. The auth middleware verifies the JWT/Session → the context receives `userId=42, role=user`.  
3. Routing lands on the `POST /books` Handler.  
4. Bind the JSON → validate title/author → apply transformation defaults.  
5. The Service creates the book → the Repository INSERTs (`user_id` comes from the context, not the body).  
6. The Handler returns **201** + the new book's JSON.  
7. If something throws along the way → the final error middleware turns it into a structured 4xx/5xx.

## Backend rules and best practices (checklist)

- [ ] Draw out this project's middleware order and write it into the team spec.
- [ ] Keep HTTP details in the Handler; the Service must be unit-testable and not depend on the Request object.
- [ ] Each Repository method has one return shape; orchestration lives in the Service.
- [ ] Authentication failure short-circuits with 401; authorization failure 403; rate limiting 429.
- [ ] Take identity and tenant IDs from the context/session, never from mutable client input.
- [ ] Every request has a requestId; logs must carry it.
- [ ] Outbound calls and DB queries respect context cancellation/timeouts.
- [ ] Global error handling sits at the end of the chain; production responses never leak stack traces.
- [ ] Query parameters optional + server-side defaults, sparing the client.

## Common pitfalls and anti-patterns

| Anti-pattern | Problem | Correction |
|--------|------|------|
| God Handler (all logic written in the route) | Hard to test, hard to reuse | Layer it |
| `res.status(500)` inside the Service | HTTP leaking into the domain layer | Return an error type; the Handler maps it |
| Error middleware in the middle of the chain | Later errors go uncought | Put it last |
| Trusting Body.userId without authentication | IDOR / privilege escalation | The authenticated identity in the context |
| Arbitrary middleware order | CORS/auth/logging behave strangely | Order explicitly and review it |
| Ignoring cancellation signals | Avalanche, connection exhaustion | Thread the deadline through downstream |
| Storing "the current user" in a global | Concurrent requests cross wires | A per-request context |

## Relation to the previous and next lessons

- **Before: routing, serialization, authentication, validation** — mapping to matching, binding, the auth middleware, and the validation step in this lesson's lifecycle.
- **After: REST API design (lesson 11)** — route shapes, status codes, and pagination parameters are implemented by the Handler; layering keeps design and implementation clear.
- **Throughout: the Request Context** — connects lesson 8's RBAC with lesson 11's protected-resource operations.

## References and sources

- Source subtitles: `待整理的后端开发课程/10.md` (Handler/Service/Repository, middleware and next, ordering, CORS/authentication/rate limiting/logging/error handling, the Request Context, cancellation and deadlines)
