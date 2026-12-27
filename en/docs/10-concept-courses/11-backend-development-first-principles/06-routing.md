<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/06-路由Routing.md sha256:4d125904617996fe3dc6def6dfa7d54a947890c2fef136ec370c004afa7d8a22 -->
# 06 · Routing

One-line intuition: the HTTP method answers "what to do to the resource (what / intent)", routing answers "where to do it (where)" — combined they form a key that maps to a server-side handler; path parameters, query parameters, nesting, versioning and catch-all routes are all ways of stating the "address" precisely.

## What problem this lesson solves

- Assuming the semantics of HTTP methods are already understood, explain **how routing maps a URL to server-side logic**.
- Cover: static/dynamic routes, path vs query parameters, nested routes, versioning and deprecation, catch-all.
- Build the ability to locate the "routing layer" when reading any backend repo (independent of the language; `:id` and the like are industry conventions).

## Core concepts explained

### The method is what, routing is where

- **The method (GET/POST/...)**: the intent — fetch, add, change, delete.
- **The route (URL path)**: the address — which resource to act on.

Example: `GET /users` → "fetch" + "the collection of users" → the server returns an array of users.

The server maps **method + path** to a handler (with its business logic, DB operations and more), which then returns the data.

One-line definition: **Routing = mapping a URL (and its method) to server-side logic.**

```mermaid
flowchart LR
  M[HTTP Method<br/>intent what] --> K[combined key]
  P[URL Path<br/>address where] --> K
  K --> H[Handler / business logic]
  H --> R[Response]
```

### Same path, different method = different route keys

Example (typical in demo repos):

- `GET /api/books` → list/read
- `POST /api/books` → create  

The path string is the same, but the methods differ → **two independent mappings** that don't conflict. The server looks at the method first, then the path (or equivalently matches the "method+path" pair).

### Static routes

The path has **no variable segments**; the whole string is fixed.

Example: `/api/books`  

The same string always matches, and it usually returns the same shape of data → hence a static route.

### Dynamic routes and path parameters

Example: `GET /api/users/123`  

- The `123` is a user ID; the purpose is fetching a single user's details by ID.
- The server **extracts** that segment from the path, queries the database and returns.

How servers write the match (a common cross-language convention):

```text
GET /api/users/:id
```

- `:id` (or the framework's equivalent syntax) means "any string in this segment, captured under the name `id`".
- Note: even though it looks like a number, in the path it is **always treated as a string first**; if the business needs a number, convert at the validation/transformation layer (see the later validation lesson).

Readability: `GET /api/users/123` ≈ "fetch the user whose ID is 123" — that is the semantic value of REST-style paths.

#### Terminology: path / route parameter

- **Path parameter** / **Route parameter**: a dynamic segment right after a `/`, part of the path itself (such as `:id`).

### Query parameters

Example: `GET /api/search?query=some+value`

- When matching to a handler, the server mainly uses **method + path** (`/api/search`).
- The `key=value` after the `?` is the **query string**, whose entries are called **query parameters**.

#### Why the query exists (especially for GET)

- POST/PUT and friends can carry complex data in a **body**.
- In REST, **GET usually has no body**; stuffing "search term, pagination, sorting" into the path (say, `/api/search/somevalue`) is technically possible but:
  - hard to maintain
  - weakens the semantic clarity of REST paths  

So the query carries **key-value metadata**: filtering, sorting, pagination and more.

#### A pagination example (the typical use)

- `GET /api/books` → the first page by default, say 20 per page; the response contains `data` plus metadata (`total`, `currentPage`, `totalPages`, `limit`...).
- The next page: `GET /api/books?page=2` (you can also add `limit`, `sort`, `order=asc|desc`, filter fields and more).

The client uses the response metadata to build the follow-up queries.

### Nested routes

Not a brand-new "type" but a common REST practice of **nesting path after path** to express relationships between resources.

Example: `GET /api/users/123/posts/456`

The semantics, layer by layer:

| Stopping the path at | Rough meaning |
|----------|----------|
| `/api/users` | The list of users |
| `/api/users/123` | The user with ID=123 |
| `/api/users/123/posts` | All of that user's posts |
| `/api/users/123/posts/456` | The post with ID=456 belonging to that user |

Each level goes deeper, and **method + full path** maps to a different handler and a different response. Almost every API of medium complexity and up uses this.

### Route versioning and deprecation

Example:

- `GET /api/v1/products` → fields like `id, name, price`
- `GET /api/v2/products` → fields like `id, title, price`

**Why version**:

- The response shape changes for a new client (say, a later React Native app), requiring **breaking changes**.
- Changing the original route's shape outright breaks every old client.
- Spinning up `/api/new-products` communicates the intent less clearly than **v1/v2**.

**The workflow**:

1. Ship v2, keep v1.
2. Tell the front end that v1 is **deprecated**, and migrate to v2 within the window.
3. Once stable, retire v1 and, if needed, promote v2 to the default.

That way, adding a new structure / breaking changes still leaves clients a migration window.

(The roadmap lesson also mentions Header / Query / Media Type versioning; this lesson's demo focuses on **v1/v2 in the URI path**.)

### Catch-all / wildcard routes

When a request lands on an **unregistered** path (say, only v1/v2 are implemented but the request is `/api/v3/products`):

- The common move: after all concrete routes, register **`/*` or an equivalent catch-all**.
- Unmatched requests fall through to that handler, which returns a friendly "route does not exist" style message (paired with a **404**) instead of a default empty/cryptic response.

Ordering matters: **register concrete routes first and the catch-all last**, or it will swallow legitimate routes.

### What this lesson covers and what it leaves out (against the roadmap)

This lesson covers the essentials for getting started: static/dynamic, path/query, nesting, URI versioning and the deprecation intuition, catch-all.

Still on the roadmap but not detailed in this lesson's subtitles (later REST/practice lessons can fill it in): regex routes, route grouping and shared middleware, route-matching performance optimization, Header/Media Type versioning and more — master this lesson's concepts first and you can already read the routing layer of most repos.

## Backend rules and best practices (checklist)

- [ ] When designing an API, spell out both: **method (intent) + path (resource address)**.
- [ ] Use static paths for collections (`/books`); use path parameters for single resources (`/books/:id`).
- [ ] Put GET's filtering/pagination/sorting in the **query**, not crammed into a semantically muddy path.
- [ ] Use nesting to express ownership, but avoid URLs so deep they're unusable (in practice the depth of resources is a real trade-off).
- [ ] Handle breaking changes with versioning + a deprecation window, not by silently changing the v1 response shape.
- [ ] Register the catch-all last, with a uniformly friendly 404.
- [ ] Remember path parameters are strings; convert to numbers at the validation layer.

## Common pitfalls and anti-patterns

- **Matching only on the path and ignoring the method**, or the reverse — POST and GET bleed into each other.
- **Putting the search term in the path**: `/search/foo bar` is hard to encode and hard to give meaning.
- **Breaking field changes without versioning**: mobile and old web clients blow up simultaneously.
- **Catch-all registered first**: every request turns into a 404.
- **Ordering conflicts between dynamic and static segments** (say, `/users/new` vs `/users/:id`): with the wrong match order, `new` is treated as an id — an advanced route-ordering problem; watch the declaration order in your framework.

## Relation to the previous and next lessons

- **Previous lesson (05)**: HTTP methods, status codes, CORS and more — this lesson joins "method" and "path" into the complete route key.
- **Next lesson (in the series)**: serialization/deserialization — once the handler has the route and body, how bytes and structured data convert back and forth.
- **Later**: REST best practices, middleware attached to route groups, OpenAPI describing paths and more will all loop back to this chapter's concepts.

## References and sources

- Original course subtitles: `待整理的后端开发课程/6.routing.md`
