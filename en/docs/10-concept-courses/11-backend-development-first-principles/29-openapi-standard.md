<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/29-OpenAPI标准.md sha256:2e91fe567cce5442f91ebb0dfb7e8bdb8ffc6b8e92303408dcff8fa5da19868c -->
# 29. The OpenAPI standard (OpenAPI / Swagger)

## One-sentence intuition

Functions in the same process have signatures, and the compiler errors out the moment you break one; HTTP calls across a network by default have **no signature** — OpenAPI gives remote calls a **machine-executable contract**, so that documentation, clients, servers, validation and mocks all share one source of truth.

## Questions this lesson answers

- Why does API knowledge usually live scattered across three places — "backend handler / frontend fetch / docs"? What happens when they fall out of sync?
- Why is a changed signature inside a process caught at compile time, while across HTTP it only bites at runtime?
- What do OpenAPI / OAS / OAD / OAI / Swagger each refer to? Stop conflating them.
- What core blocks does a description file contain (info, servers, paths, parameters, requestBody, responses, schema)?
- Code-first vs design-first? How does the design-first pipeline run (lint → mock → generate client/server → test against the contract)?

---

## Core concepts in detail

### 1. The knowledge lives in three places

Take the task board's `POST /api/move` as an example: the body contains `task_id`, `to`, and `actor`; success returns 200, client errors return 400/404, server errors return 500/502...

That **same knowledge** usually has three copies:

1. **The backend handler** — the code that actually reads the body and writes status codes;
2. **The frontend** — the call sites in `fetch` / Axios (it knows the URL and the fields);
3. **The documentation** — if anyone maintains a spec at all.

The problem is **keeping three copies of the truth in sync**. Example: a colleague renames the field `to` to the more intuitive `column`, updates the backend and the frontend, and **forgets to update the docs**. Weeks later a newcomer integrates against the docs and still sends `to` → validation fails. The docs claim to be the truth but have already gone stale.

Note: this mostly happens **across a network boundary**. Within one backend process, when a function signature changes, every call site blows up at **compile time** (a renamed field, or a type changing from string to int). HTTP remote calls by default have **no signature**, so mismatches are usually only discovered **at runtime** — unless you introduce the mechanism this lesson covers.

### 2. Goal: a "signature" for remote calls too

Freeze the following into **one programmable document** (not free-form Markdown):

- which routes exist;
- what query / path / header / cookie / body each expects, down to field types;
- what the various responses look like.

This specification is called **OpenAPI**. The description is usually a single **JSON or YAML** file that lists the endpoints and describes each endpoint's inputs, outputs and behavior, thereby **enforcing the contract across the network**.

### 3. A brief history and motivation

Around 2010, Wordnik (about 6 engineers) wanted multilingual client SDKs plus documentation for its customers. Tony Tam and others drove the effort. The one-line motivation: **we write code faster than we write documentation**.

The idea: the server **describes itself** in JSON; then other programs read that file to do different things — render human-readable docs, generate clients in various languages, and so on. A structured format is easy to parse, search and generate; plain text is hard to make equally programmable.

Key points of the evolution:

- The team called it **Swagger**, and later open-sourced it; Swagger 2.0 (around 2014) drove adoption;
- After SmartBear acquired it, the spec was donated to the **Linux Foundation** (Google, Microsoft, IBM, PayPal and others were early members);
- In January 2016 it was renamed **OpenAPI** (OpenAPI 2.0 ≡ Swagger 2.0 in content);
- By the time the course was recorded the spec had reached **3.2.0**, but much of the ecosystem still centers on **3.1** — stating the version in your file matters.

### 4. Four easily confused names

| Name | What it is |
|------|--------|
| **OpenAPI Specification (OAS)** | The rule set: which fields exist and what they mean |
| **OpenAPI Description (OAD)** | **Your file** (often `openapi.json` / `openapi.yaml`), which must conform to the OAS |
| **OpenAPI Initiative (OAI)** | The organization that publishes and maintains the spec (part of the Linux Foundation) |
| **Swagger** | The old name; today it mostly means **tools**. "A Swagger file" usually = the OAD; "Swagger UI" = the interactive rendering tool |

JSON and YAML are interchangeable; YAML is a superset of JSON and supports comments, so in practice YAML is more common.

Three points of the spec's own positioning (the course stresses them):

1. **Language-agnostic** — it describes behavior and I/O, without binding to Go/Node/Python...  
2. **Usable by humans and machines alike** — interactive docs for people; programs parse it to generate code / run validation;  
3. **No need to read source code, dig through stale docs, or scrub the Network panel** — one description is enough to understand the API.

### 5. What one file unlocks

| Use | Explanation |
|------|------|
| **Documentation** | Read-only docs, or try-it-out UIs like Swagger UI / Scalar / Redoc (attach a token, send real requests) |
| **Client generation** | Generate SDKs in various languages from the description, so you hand-write fewer fields and branches |
| **Server scaffolding / interfaces** | Less hand-written boilerplate and less drift |
| **Request validation** | A gateway or framework validates query/path/body against the schema automatically |
| **Mocks / tests / gateways** | The same source of truth drives multiple pipelines |

The course's verdict: one of the **highest value-for-effort** things you can add to a codebase — frontend, backend and infrastructure all benefit.

### 6. Structure of the description file (intuition via the board API)

#### 6.1 The minimal valid file

At the root you need:

- `openapi`: the **OAS version** you follow (e.g. 3.1.x);
- `info`: at least `title` plus the **API's own version** (the product/backend version — a different thing from the OAS version; it can echo your route-versioning strategy);
- plus at least one of `paths` / `components` / `webhooks`.

Often added on top: `servers` (a list of base URLs for the API), `security` (the authentication scheme), `tags` (grouping).

#### 6.2 servers

A list: local `http://localhost:8080`, staging, production... Write the base URL once; the paths below it are relative only.

#### 6.3 paths

A map: the keys are paths (they must start with `/`), and the values are **path items** — one entry per HTTP method on that address (GET/POST/PUT/PATCH/DELETE...).

Dynamic segments use curly braces: `/api/tasks/{id}` (a path parameter).

#### 6.4 Operations (one per method)

Common fields:

- `summary` / `description` (Markdown allowed);
- `tags`: grouping at render time (e.g. everything task-related);
- **`operationId`**: globally unique; **write it in function-name style** (e.g. `getBoard`) — it becomes the real function name in generated code;
- `parameters` / `requestBody` / `responses`.

#### 6.5 Parameters vs requestBody

**Parameters** can appear in:

| `in` | Meaning |
|------|------|
| `path` | Path parameters (**must be required**, otherwise no stable URL can be built) |
| `query` | The query string (e.g. the polling `since` sequence number) |
| `header` | e.g. `Last-Event-ID` for SSE reconnects |
| `cookie` | Cookies |

Each entry has `name`, `in`, `required`, and a `schema` for the value.

**requestBody**: the payload of POST/PUT/PATCH and friends; use `content` to map **media type → schema**:

- `application/json` is the most common;
- `multipart/form-data` for uploads;
- `application/x-www-form-urlencoded` for classic forms.

The board's `move` example: JSON with required `task_id` and `to`; `actor` is optional, and when absent the server treats it as `guest` — **behavior written into the contract, no need to dig through the handler**.

#### 6.6 Responses and the schema object

List the possible outcomes by status code (keys must be quoted, e.g. `"200"`); each entry has a `description` and usually `content` plus a schema.

For `move` you could list: 200 returning the event; 400/404 error bodies; 502 meaning the move succeeded but **publishing to the bus failed**; and so on.

**Schemas** describe data structures — `type` (string/number/integer/boolean/array/object/null), object properties, string min/max/pattern/enum, numeric ranges, array `items`, and so on. They combine into nearly any shape; security schemes describe authentication separately.

Practical tip: you don't need to memorize every OAS feature — modern libraries (e.g. ts-rest, FastAPI) let you express "path + input + responses" with the types/annotations you already know, then generate the file.

### 7. Code-first vs design-first (contract-first)

The contract is the ground truth shared by the server and the client → so who writes it first?

| Route | Approach |
|------|------|
| **Code-first** | Implement the handler first; then **derive** the OpenAPI file from annotations/comments/types |
| **Design-first** | **Write the description first**; then implement the backend, client, mocks and tests — the contract is the source |

The Swagger team went code-first early on because they already had running services; later they came to see contract-first as the more sensible approach. The course's experience: existing systems often go code-first to backfill docs/SDKs, while **new projects are almost always contract-first** — frontend and backend can work **in parallel** (the contract has already pinned down the behavior). It is especially smooth in the age of agent collaboration: align on the contract first, then spin up two agents, one writing the server and one the frontend.

Code-first variants:

- scan handler comments to generate the JSON;
- or **write the contract in code** with Zod + ts-rest and then run `generate openapi.json` (the contract still exists explicitly in code, which drifts less than comments alone);
- FastAPI: generates and serves OpenAPI natively from handler annotations.

### 8. The design-first pipeline (five stages)

Using the real-time board, which has no OpenAPI yet, as an example (small projects are well suited to setting the rules design-first):

1. **Lint**: Spectral and friends check against OAS rules for missing descriptions, missing `operationId`, responses without schemas, and so on — the same idea as ESLint.  
2. **Mock**: Prism and friends read the spec and start a fake server from its **examples** — the frontend can develop against the mock while the backend writes the real handler at the same time.  
3. **Client generation**: e.g. OpenAPI TypeScript + openapi-fetch → paths/fields/types enter the compiler; a misspelled field turns red at compile time.  
4. **Server surface**: e.g. oapi-codegen → a Go **interface**; the handler must satisfy the interface. Contract changed, implementation didn't keep up → **compile failure**.  
5. **Docs UI**: feed the same file to Swagger UI / Redoc / Scalar (the course prefers Scalar's modern UI).

On top of that, verify the service really conforms to the file:

- **Schemathesis** and friends: generate valid/invalid requests from the schema and hit the real server, checking whether the responses stick to the contract;
- or diff two versions of the file as a breaking-change check.

The whole chain: **one source-of-truth file** → lint, mock, client, server interface, docs, contract tests.

### 9. Industry standard and beyond

GitHub, Stripe and others publish their OpenAPI publicly (files can reach hundreds of thousands of lines) — "OpenAPI is the standard for APIs" means the industry has settled on it as the way to describe backends. Gateway validation, SDK generation, and giving AI agents **descriptions of callable tools** are all modern uses of the same file.

### 10. In one sentence

Inside a process the compiler guards the signatures; across the network the **OpenAPI description** turns paths, inputs, outputs, types and authentication into a machine-readable contract, from which clients, server interfaces, mocks, tests and docs are generated — collapsing knowledge that drifted across three places into **one**.

---

## Checklist

- [ ] Can narrate the three scattered copies of knowledge and the incident chain of "updating both ends but forgetting the docs"
- [ ] Can contrast in-process signatures vs HTTP having none
- [ ] Can tell OAS / OAD / OAI / Swagger apart (file vs UI)
- [ ] Can write the minimal file's fields from memory and distinguish the "OAS version" from the "API version"
- [ ] Can write servers, paths, curly-brace path parameters, and a function-name-style `operationId`
- [ ] Can tell a parameter's `in` from the requestBody's media types
- [ ] Can list multiple status-code responses plus schemas for one operation
- [ ] Can explain code-first vs design-first, and the five-stage design-first pipeline
- [ ] Knows which tools can contract-test the "real server ↔ file" pair

## Common pitfalls

| Pitfall | Explanation |
|----|------|
| Treating a Markdown doc as the single source of truth | It enforces no behavior and goes stale first |
| Renaming a field in only the backend or only the frontend | Third parties / newcomers integrating against the old docs break immediately |
| Confusing Swagger UI with the spec itself | Tools are swappable; the contract file is the standard |
| Omitting or mangling `operationId` | Disastrous, colliding function names in generated code |
| Marking a path parameter optional | The URL shape becomes unstable |
| Generating docs but never testing the server against them | The file and the implementation drift silently |
| Forcing pure hand-written YAML onto a large legacy system | Code-first / ts-rest and friends can lower the friction, but you still need a single source of truth |

## Relationship to neighboring lessons

- **Before**: routing and REST/CRUD, validation, serialization, error codes, authentication; the real-time board supplied concrete paths (`move`, SSE/`Last-Event-ID`, polling `since`); the testing lesson's mock/contract ideas get elevated into an industry-standard file here.
- **This lesson**: the contract and the single source of truth for docs, across the network.
- **After**: Webhooks, DevOps and the rest keep running into "how outward-facing APIs get discovered and integrated"; big companies publishing OpenAPI is the same pattern at scale.

## References and sources

- Course transcript: `待整理的后端开发课程/29.md`
- [OpenAPI Specification](https://www.openapis.org/) / OpenAPI Initiative
- Tools mentioned: Swagger UI, Scalar, Redoc, Spectral, Prism, openapi-typescript, oapi-codegen, Schemathesis, ts-rest, FastAPI
