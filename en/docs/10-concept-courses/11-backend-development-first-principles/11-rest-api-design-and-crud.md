<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/11-REST-API设计与CRUD.md sha256:2ff558650efdec8ab9a43bd2a86d5c78b50a7c74c624e22c0b517b9e057f55cc -->
# 11 · REST API design and CRUD

One-sentence intuition: first **design the API into stable, consistent, guessable resource interfaces**, then write code — the core of REST is transferring **resources** with uniform HTTP semantics, not inventing a private protocol for every action.

## What problem this lesson solves

Backends spend a large share of their time on API design. Even with the REST "standard", beginners still agonize over:

- singular or plural paths? `PUT` or `PATCH`?
- which method for non-CRUD "custom actions"?
- how to paginate, filter, and sort lists? how to version?
- how to keep success/failure responses consistent? is OpenAPI worth it?

This lesson goes from the historical constraints to executable rules, building **a reusable design checklist**, so you and your callers guess less and meet less.

## Core concepts in detail

### 1. History and where REST came from

- **Around 1990**: Tim Berners-Lee drives the WWW forward, bringing URIs, HTTP, HTML, and early browsers and servers.
- **The scaling crisis**: users explode and the original architecture strains.
- **Roy Fielding (from around 1993)** proposes constraints to improve scalability; later, together with Berners-Lee and others, drives **HTTP/1.1**; his 2000 doctoral dissertation formally names **REST (Representational State Transfer)**.

#### The six REST constraints (at a high level)

| Constraint | Meaning |
|------|------|
| **Client–Server** | UI is separated from data/business; each evolves independently |
| **Uniform Interface** | One uniform way to interact (resource identification, manipulation through representations, self-describing messages, HATEOAS, and so on) |
| **Layered System** | Layering; load balancers/proxies can be inserted without breaking the core |
| **Cache** | Responses must declare whether they are cacheable |
| **Stateless** | Each request carries everything needed to process it (no contradiction with lesson 8's sessions compensating for "application state": the protocol layer stays stateless) |
| **Code-On-Demand (optional)** | Such as serving JS that temporarily extends the client |

### 2. Unpacking the name "REST"

- **Representational**: a resource is presented through some **representation** — JSON (today's API mainstream), XML, HTML… the same "user" resource can serve JSON to API clients and HTML to browsers.
- **State**: the resource's current attributes/conditions (the items in a cart, their quantities, the total price).
- **Transfer**: **moving** these representations between client and server through HTTP methods.

Put together: an architectural style that, under the constraints, transfers resource representations through a uniform interface → what we call REST APIs today.

### 3. URL structure and path design rules

The generic URL parts: `scheme` (http/https) → `authority/domain` → `path` (levels separated by `/`) → `query` → `fragment` (a frontend anchor, rarely used by APIs).

**The API shape common in industry:**

```text
https://api.example.com/v1/books
https://api.example.com/v1/books/{id}
```

The rules:

1. **Resource names are plural nouns**: `/books` not `/book`; fetching one is still `/books/{id}` (a member of the collection) — do not switch to the singular.
2. **`/` expresses hierarchy**: collection → member → sub-resource/action.
3. **Lowercase**; spaces become **hyphens `-`**; avoid spaces, underscores, and arbitrary casing (they trip you up across environments).
4. **Slugs** (human-readable identifiers): the book title `Harry Potter` → `harry-potter`.
5. Production commonly uses the `api.` subdomain + a path version `v1` (see below).

### 4. Idempotency and HTTP methods

**Idempotent**: executing the same operation once or N times leaves the server with **the same side effects** (the concern is "the side effects your request causes", not "whether someone else changed the data meanwhile").

| Method | Typical use | Idempotent? |
|------|----------|----------|
| **GET** | Reading | Yes (no side effects) |
| **PUT** | **Replacing** a resource with a full representation | Yes |
| **PATCH** | **Partially** updating fields | Yes (replaying the same payload converges on the same final state) |
| **DELETE** | Deleting | Yes (after the first delete, further deletes usually 404, but the state "the resource does not exist" is unchanged) |
| **POST** | Creating; or open-ended **custom actions** | **No** (each call may create a new one) |

Additions:

- **HEAD**: headers only; **OPTIONS**: CORS preflight and the like.
- **PUT vs PATCH**: public APIs should honor the semantics as much as possible — full replacement with PUT, partial fields with PATCH. Modern SPA/JSON APIs **use PATCH more often**. Mixing them internally does limited harm; externally it builds wrong assumptions into integrators.
- **Non-CRUD actions** (sending mail, archiving, cloning): by convention **POST** serves as the open-ended method, for example `POST /organizations/{id}/archive`.

### 5. The resource-oriented design process (design the interface first, then write code)

1. Start from **wireframes / user stories / requirements** and find the nouns → **resources** (rule of thumb: the nouns in a requirement are mostly resources).  
   Example: a project-management SaaS → organizations, projects, tasks, tags, users…
2. (Usually) build the **DB schema** first, then return to the API (DB details come in the next lesson; this lesson can assume the tables exist).
3. For each resource, list the actions: CRUD + business-specific custom actions.
4. Use Insomnia/Postman/**OpenAPI** to **design only the interface** (paths, methods, bodies, responses) without first sinking into any one language's implementation.
5. Then move on to Handler/Service/Repository coding (lesson 10).

The end-to-end consumption chain, for intuition: user ↔ frontend ↔ **your API** ↔ DB. Only by seeing clearly how the user touches the data can you make the API good to use.

### 6. The CRUD mapping template (using organizations as the example)

Assume the resource fields: `id, name, status, description, createdAt, updatedAt` (the last three are usually server-generated — **do not** let clients freely write authoritative ids/timestamps).

| Operation | Method | Path | Success status code | Success body, intuitively |
|------|------|------|------------|------------|
| List | GET | `/organizations` | **200** | The pagination envelope (see below) |
| Create | POST | `/organizations` | **201** | The full resource as created |
| Get one | GET | `/organizations/{id}` | **200** | The single resource |
| Partial update | PATCH | `/organizations/{id}` | **200** | The resource after the update |
| Delete | DELETE | `/organizations/{id}` | **204** | **An empty body** |
| Custom action | POST | `/organizations/{id}/archive` | **200** (or depending on the result) | The resource after the action, and so on |

Key points:

- **The same path** can be distinguished by method: `GET /organizations` lists vs `POST /organizations` creates.
- GET / PATCH / DELETE on a single resource share **the same path shape**; the method tells them apart.
- **POST is not always 201**: a custom action that does not "create a new resource" can be 200; a **clone** that does create a new entity can be 201.
- JSON field names should uniformly be **camelCase** (`organizationId`, `createdAt`).
- Keep **naming and structure consistent across resources** (always `description`, never `desc` here and something else there) — consistency is the mark of a good backend.

### 7. List APIs: pagination, filtering, sorting

If a list dumps the whole table at once → serialization gets expensive, the network slows, the UI stutters. Use **pagination**.

#### 7.1 The pagination response envelope (the course's example shape)

```json
{
  "data": [ /* the current page's resource array */ ],
  "total": 50,
  "page": 1,
  "totalPages": 5
}
```

- `data`: this page's data  
- `total`: the total number of matching rows (independent of this page's size, so the UI can say "item 10 of 50")  
- `page`: the current page  
- `totalPages`: the total number of pages (infinite scroll can stop when "page === totalPages")

#### 7.2 Query parameters

| Parameter | Meaning | Suggested default (sane defaults) |
|------|------|------------------------------|
| `limit` | Rows per page | Say 10 or 20; also set an upper bound against abuse |
| `page` | Page number | **1** |
| `sortBy` | The sort field | Say `createdAt` |
| `sortOrder` | `asc` / `desc` | **desc** (newest first) |
| Filter fields | Such as `status=active`, `name=...` | Absent = no filtering |

**Do not 400 when parameters are missing** — the server fills in defaults; the experience is far better than forcing the client to send everything every time.

Filtering example: `?status=archived` returns only archived organizations; multiple filters can combine.

**The 404 rule (important):**

- `GET /organizations/{id}` not found → **404**.  
- `GET /organizations?status=nope` returning empty → **200 + `data: []`**, not 404.  
  Because a list asks a "collection query", not "one entity that must exist".

### 8. Custom actions vs forcing PATCH

Example: archiving an organization does not just flip `status` — it cascades through projects/tasks and sends notifications… On the surface it looks like changing a field; in substance it is a **domain action**.

Recommended:

```text
POST /organizations/{id}/archive
POST /projects/{id}/clone
```

A clear hierarchy: collection → member → action name. A clone may return **201** (the new project); archive returns **200** + the updated entity.

### 9. Versioning

The common approach: path prefixes `/v1/...`, `/v2/...` (header-based versioning also exists).

The purpose: with breaking changes, old clients can keep hitting v1 while new clients migrate to v2. Reserving a version slot from day one costs less than force-switching paths after launch.

### 10. OpenAPI / Swagger awareness

Maintain **OpenAPI (Swagger)** from the design stage:

- interactive documentation and a playground;
- a frontend–backend contract;
- less "reading source code or poking around blind";
- it can be wired into validation/code generation.

**What distinguishes a good backend:** whether OpenAPI is maintained continuously and consistently, rather than documented after the fact.

### 11. Consistent responses and errors

Success:

- A stable structure (lists always use the same envelope; single resources keep field naming stable).
- Status codes match the semantics of the table above.

Failure (echoing lessons 9 and 10):

- Validation failure → 4xx + aggregated error information (redacted).  
- Unauthenticated → 401; no permission → 403; rate-limited → 429; a genuine failure → 500 (no stack trace).  
- Error bodies should use stable fields: such as `code`, `message` (so the frontend can map the wording).

### 12. "Sane defaults" and readability at design time

- When creating an organization, if no `status` was passed, the server can default to `active` (business-sensible).  
- POST only requires the **genuinely necessary** fields; the rest get safe defaults.  
- **Avoid abbreviations** (`description`, not `desc`) — the context you had while writing the API is context integrators do not have.  
- Routes, query, body, and responses are all **globally consistent** with one another.

## Backend rules and best practices (checklist)

- [ ] Design the interface first (OpenAPI/Insomnia), then code.  
- [ ] Plural-noun resources; `/resources/{id}`; custom actions as `POST .../{id}/action`.  
- [ ] Align CRUD with HTTP method/status-code semantics (memorize the 201/204/404 rules).  
- [ ] Lists: pagination + a default sort + optional filters; an empty list is 200.  
- [ ] Query parameters all optional + sane defaults; `limit` has an upper bound.  
- [ ] JSON camelCase; field naming consistent across resources.  
- [ ] Path versions `/v1`; breaking changes go to a new version.  
- [ ] Maintain the OpenAPI; examples match real behavior.  
- [ ] The team agrees on one success/error response shape.  
- [ ] id/createdAt/updatedAt are under the server's control.

## Common pitfalls and anti-patterns

| Anti-pattern | Why it is bad | Correction |
|--------|--------|------|
| `/book/1` singular paths | Breaks collection semantics and consistency | Always plural |
| Using GET for deletes/updates | Caches/crawlers trigger them by accident | Write operations only with write methods |
| List APIs returning 404 for empty results | The frontend cannot tell "no data" from "wrong address" | 200 + `[]` |
| A hundred thousand rows in one unpaged response | Performance and UX collapse together | limit/page |
| Forcing clients to pass page/limit every time | Heavy friction | Server-side defaults |
| Abbreviations everywhere, renamed fields | Integrators guess constantly | Consistent, readable |
| Writing code before thinking about paths | Lots of rework, style drift | A design session comes first |
| Treating every POST as 201 | Wrong semantics for custom actions | Choose by whether a resource was created |

## Relation to the previous and next lessons

- **Before: HTTP methods and status codes** — this lesson nails them onto resources and CRUD.  
- **Before: serialization (lesson 7)** — the representation (JSON) is REST's representation.  
- **Before: validation (lesson 9)** — page/limit/sort/filter/body all need validating.  
- **Before: layering (lesson 10)** — the Handler implements routing and status codes; the Service implements actions such as archive/clone.  
- **After: the database schema** — the course's next topic; the resource tables back this lesson's API.

## References and sources

- Source subtitles: `待整理的后端开发课程/11.md` (REST history and constraints, URL rules, idempotency and methods, resource identification, the CRUD demo, pagination/filtering/sorting, custom actions, consistency and sane defaults, Swagger/OpenAPI)
