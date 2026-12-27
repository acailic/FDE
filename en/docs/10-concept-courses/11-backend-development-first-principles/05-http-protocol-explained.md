<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/05-HTTP协议详解.md sha256:12ec15e53a6b7e300fde2e53cb876b5ff416f8ddc92c6fb1843bb90f6acfe0f9 -->
# 05 · The HTTP protocol in detail

One-line intuition: HTTP is the most common "application-layer language" browsers and servers use to exchange data — stateless, initiated by the client; methods express intent, headers act as remote-control metadata, status codes standardize the outcome, and CORS/caching/negotiation/compression extend its powers; HTTPS is just the same semantics wrapped in TLS encryption.

## What problem this lesson solves

- The backend has too many topics; this lesson only takes the **HTTP that roughly 90% of codebases actually use**.
- Make clear: statelessness and the client-server model, message structure, why headers exist and how they are classified, method semantics and idempotency, the CORS simple/preflight flows, status codes, caching headers, content negotiation and compression, persistent connections, large files (multipart / chunked), and how deep into SSL/TLS/HTTPS you actually need to go.
- The principle: **understand the mechanism (what) first, then discuss how to write it in a given language (how)**; demos can use a server in any language plus a packet-capture tool (such as Burp Suite).

## Core concepts explained

### What HTTP is and why this lesson focuses on it

HTTP is the main medium through which browsers and servers **send/receive data**. Other protocols exist, but HTTP is the most widely used, so learn it first.

### The two core ideas

#### 1. Statelessness

- The server **does not remember** past interactions.
- Every request must carry everything needed to process it (headers, URL, method, auth information and more).
- After the response, the server forgets the request; the next one is treated as a brand-new, unrelated event.

**Benefits**:

- **Simple**: the server doesn't store sessions — less resource use and less complexity.
- **Easy to scale**: requests can be spread across machines with no need for "the one machine that remembers the session".
- **Crash-friendly**: no session state to recover.

**Reality**: businesses usually need continuity (logins, shopping carts), so Cookie / Session / Token and friends are layered on top of statelessness — covered later in the auth lesson.

#### 2. The client-server model

- The **client** (a browser or an app) **initiates** requests, providing the URL, headers and more.
- The **server** hosts resources (websites, APIs and more), waits for requests, processes them and returns pages, data, errors or all sorts of content.
- HTTP: **communication is always initiated by the client** to get a response from the server.

For this series you can treat **HTTP and HTTPS as interchangeable**: HTTPS is more secure HTTP, with the same principles plus encryption and certificates (TLS and more), which leans toward network engineering; the application-layer semantics are identical.

### A quick word on the transport layer (as much as you need)

- A connection must be established before sending and receiving; HTTP relies on reliable transport, which on the internet usually means **TCP** (more reliable than UDP).
- HTTP does **not require** the layer below to be connection-oriented, but it does require reliability and minimal message loss.
- In the OSI model, day-to-day backend work mostly lives in **layer 7, the application layer**; knowing the TCP handshake and TLS details exists is enough — don't fall into the networking rabbit hole.
- Remember: **the client and server establish a network connection and then exchange messages** — that is enough for this lesson.

### How the HTTP versions evolved

| Version | Key points |
|------|------|
| HTTP/1.0 | A new connection per request; high cost to open/close connections |
| HTTP/1.1 | **Persistent connections**; multiple requests over one TCP connection; chunked transfer, better caching |
| HTTP/2 | **Multiplexing**; binary framing; HPACK header compression; **Server Push** |
| HTTP/3 | Built on **QUIC** (running over UDP); faster connection setup, lower latency, better loss handling; multiplexing that improves on HTTP/2's head-of-line blocking |

For everyday purposes: once the connection is established, messages flow; the versions evolve on performance and transport details.

### HTTP messages

- **Request messages**: sent by the client.
- **Response messages**: returned by the server.

**Rough structure of a request**:

1. The method
2. The resource URL (path)
3. The HTTP version (say, 1.1, still very common)
4. Header fields (such as Host)
5. A blank line (marks the end of the headers)
6. An optional **body** (the data to send to the server)

**Rough structure of a response**:

1. The HTTP version
2. The **status code** + reason phrase (such as `200 OK`)
3. Response headers
4. A blank line
5. An optional response body

### Why headers are needed (the parcel analogy)

Headers are **key-value metadata**. Why not stuff it into the URL or the body?

Think of shipping a parcel: the recipient's address and phone number are written on the **outside**, not sealed inside the box — the carrier needs to read that metadata along the way and shouldn't keep reopening the box. HTTP headers work the same way, with even broader uses.

#### Header categories

**1. Request headers** — client → server, describing the request itself and the client's capabilities:

- `User-Agent`: browser / Postman / app and more
- `Authorization`: such as a Bearer token
- `Accept`: the content type expected (JSON / text / HTML...)

They help the server understand the environment, preferences and capabilities.

**2. General headers** — usable in both requests and responses, describing the message itself:

- `Date`
- Cache-related: `Cache-Control: no-cache` / `max-age` and more
- `Connection: keep-alive` / `close`

**3. Representation headers** — describing the representation of the body:

- `Content-Type`: the media type (JSON / HTML...)
- `Content-Length`: the size in bytes
- `Content-Encoding`: gzip / deflate and more
- `ETag`: a unique identifier for the resource, mostly used for caching

**4. Security headers** — constraining browser behavior and hardening security:

- **HSTS (Strict-Transport-Security)**: HTTPS only, protecting against protocol downgrade
- **CSP (Content-Security-Policy)**: restricting script sources to mitigate XSS
- **X-Frame-Options**: preventing embedding in iframes (clickjacking)
- **X-Content-Type-Options**: forbidding MIME sniffing
- **HttpOnly / Secure** and the like for cookies

#### The two ideas behind headers

1. **Extensibility**: adding custom headers can change behavior without changing the protocol itself (security hardening, `X-Custom-*`, content negotiation and more).
2. **Remote control**: the client uses headers to state preferences/instructions that shape how the server processes the request:
   - `Accept` negotiates the format
   - `Cache-Control` / `Expires` steer caching
   - `Authorization` affects access control

### HTTP methods — expressing intent

Methods define what the client wants to do with the server's resources, giving the exchange **clear semantics**:

| Method | Intent | Key points |
|------|------|------|
| GET | Fetch data | **Should not** modify server state |
| POST | Create / submit | Usually has a body |
| PATCH | Partial update | Selective modification; usually has a body |
| PUT | Full replacement | The body should **replace the whole** original resource |
| DELETE | Delete a resource | Self-explanatory from the name |
| OPTIONS | Ask about capabilities | Mostly used for CORS preflight (developers rarely send it directly) |

Rule of thumb: unless there is a clear "replace the whole resource" requirement, **prefer PATCH instead of abusing PUT** (the industry often misuses PUT).

### Idempotent vs non-idempotent

- **Idempotent**: calling the same request many times has, in effect, the same outcome.
  - Usually **GET, PUT, DELETE** are treated as idempotent  
    - GET: fetching several more times shouldn't change the data  
    - PUT: repeatedly replacing with the same new content ends in the same state  
    - DELETE: after one deletion the resource is gone, and deleting again still ends at "not there"
- **Non-idempotent**: usually **POST** — each creation can produce a new resource (say, two notes created in a row), so the outcome differs.

### OPTIONS and the CORS workflow

Recap: the **Same-Origin Policy** — by default, it restricts a web page from sending requests to a **different origin**.  
**CORS** is the browser-enforced mechanism that lets the server declare "who may access it cross-origin, and how". Without CORS approval, the browser blocks the cross-origin response.

An example of different origins: a front end at `example.com` calling `api.another-example.com`.

Cross-origin traffic comes mainly in two flavors:

#### A. Simple requests

Typical: the method is **GET / POST / HEAD** and the headers and Content-Type are "simple" enough.

Flow outline:

1. The browser automatically adds the `Origin` header.
2. The server checks the `Origin` against its CORS policy.
3. If allowed, the response carries `Access-Control-Allow-Origin` (the specific origin or `*`).
4. The browser verifies: if the origin matches or is `*`, it hands the response to the front-end JS; otherwise it **blocks** it and reports a CORS error (even though the server actually processed the request — a common pitfall).

#### B. Preflight requests

The browser first sends **OPTIONS** to ask about capabilities, then sends the real request.

Conditions that trigger a preflight (given it is already cross-origin, meeting **any one** suffices):

1. The method is not GET/POST/HEAD (say, PUT or DELETE)
2. It carries "non-simple" headers (such as `Authorization`, custom headers)
3. The `Content-Type` is not a simple type (anything other than `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`) — **`application/json` triggers a preflight**

Since everyday front end/back end traffic is largely JSON APIs → **most requests will preflight**.

Typical contents of the preflight OPTIONS:

- `Origin`
- `Access-Control-Request-Method`: whether the real method is allowed
- `Access-Control-Request-Headers`: whether the needed headers are allowed
- **No business body**

A successful server response is usually **204 No Content**, carrying:

- `Access-Control-Allow-Origin`
- `Access-Control-Allow-Methods`
- `Access-Control-Allow-Headers`
- `Access-Control-Max-Age`: how long the preflight result may be cached (fewer repeated OPTIONS)

Once the browser ticks all the boxes, it sends the original request.

```mermaid
sequenceDiagram
  participant JS as Front-end JS
  participant Br as Browser
  participant S as API server

  Note over JS,S: cross-origin + preflight needed (e.g. PUT + JSON)
  JS->>Br: initiate PUT
  Br->>S: OPTIONS preflight
  S-->>Br: 204 + Allow-* headers
  Br->>S: the real PUT + body
  S-->>Br: business response + CORS headers
  Br-->>JS: hand it to JS
```

**Same-origin detail**: even on the same host, a **different port** (say, `localhost:5173` vs `localhost:3000`) counts as a different origin in the browser.

Demo tooling: intercept HTTP with Burp Suite or similar and watch a simple request get blocked once `Access-Control-Allow-Origin` is removed, plus the full OPTIONS → PUT preflight chain.

### Response status codes

**Why they exist**: they standardize how the outcome is expressed, so clients don't have to guess success or failure from the shape of the body; a consistent contract across services in any language.

Three digits, classified by the first one:

| Class | Meaning |
|----|------|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

#### 1xx (good to know)

- **100 Continue**: for large uploads you can send the headers first and the body after the server agrees.
- **101 Switching Protocols**: such as upgrading to WebSocket.

#### 2xx (the common ones)

- **200 OK**: success; returns the resource or completes the action (the typical successful GET).
- **201 Created**: a new resource was created (the typical successful POST).
- **204 No Content**: success with no body (preflight OPTIONS; sometimes DELETE).

#### 3xx (the common ones)

- **301 Moved Permanently**: moved to a new URL for good; clients should use the new address from then on (say, `/user` → `/person` while keeping compatibility).
- **302 Found (temporary redirect)**: go elsewhere for now, **keep using the original URL afterwards** (say, a short-lived campaign page).
- **304 Not Modified**: the resource hasn't changed, use the cache (paired with conditional GETs / ETag).

#### 4xx (the ones you see most in backend work)

- **400 Bad Request**: the data is invalid / the format is wrong (a string where a number was expected) — the client should fix the request.
- **401 Unauthorized**: authentication is required but not provided, or the credentials are invalid/expired (say, missing JWT) — usually triggers a re-login.
- **403 Forbidden**: the request is understood but authorization is refused — possible **even when logged in** (say, A deleting B's resource).
- **404 Not Found**: wrong URL or the resource was deleted — the most famous one.
- **405 Method Not Allowed**: the resource doesn't accept this method (common when the front end gets the method wrong).
- **409 Conflict**: a conflict (say, a unique-constraint violation on a folder name).
- **429 Too Many Requests**: rate limited (say, at most 60 per second).

#### 5xx

- **500 Internal Server Error**: an unexpected exception; **never leak internal details to the client**.
- **501 Not Implemented**: the feature/method isn't supported yet, may be in the future.
- **502 Bad Gateway**: acting as a proxy/load balancer, the upstream returned an invalid response (usually produced by Nginx and friends).
- **503 Service Unavailable**: overloaded or under maintenance, try again later.
- **504 Gateway Timeout**: the upstream didn't respond within the timeout.

Mastering the above covers roughly 95% of situations.

### HTTP caching

Purpose: reuse copies of responses that haven't changed → faster loads, less bandwidth, less server load.

Key response headers:

- `Cache-Control: max-age=10`: cache for at most 10 seconds
- `ETag`: a fingerprint of the resource (often a hash of the content)
- `Last-Modified`: the last modification time

When re-requesting, the client can attach conditional headers:

- `If-None-Match`: checked against the ETag
- `If-Modified-Since`: checked against the modification time  

Semantics: if the ETag still matches and nothing changed since that time → the server answers **304** and the client uses its local cache; if it changed → **200** + a new body + a new ETag.

Production note: the server must maintain ETags correctly; forgetting to update one leaves clients on a stale cache indefinitely. Modern front ends also often use client-side caching strategies like **React Query**, which is more controllable in many scenarios; HTTP caching still has value for simple cases.

### Content negotiation

The client and server agree on the "best representation".

Three common kinds:

1. **Media type**: `Accept: application/json` / XML / HTML...
2. **Language**: `Accept-Language: en` / `es`...
3. **Encoding (compression)**: `Accept-Encoding: gzip, deflate, br, zstd`...

The server returns the matching format/language according to the preferences; it can fall back when there's no perfect match.

### HTTP compression

Large JSON payloads and the like can be compressed server-side with gzip or similar; the response carries `Content-Encoding: gzip` and the browser decompresses automatically.

Scale of the demo: the same ~11,000 records came to a few MB compressed and could balloon to tens of MB with compression off — a huge difference in bandwidth and experience. gzip is the common choice; deflate, Brotli (BR) and more also exist.

### Persistent connections and keep-alive

- HTTP/1.0: by default a connection per request, and opening TCP connections is expensive.
- HTTP/1.1: **persistent connections by default**, multiple requests over one connection.
- `Connection: keep-alive` keeps it explicitly; it can carry timeout / max.
- `Connection: close`: close after the response (the 1.0 default; still possible to force in 1.1).

The defaults are fine most of the time; application code rarely touches this.

### Large requests / large responses

#### Multipart (uploading large files)

- `Content-Type: multipart/form-data; boundary=...`
- Binary parts are transferred separately; the **boundary** delimits each part.
- Fits payloads like images and audio/video that are large relative to JSON.

#### Chunked / streaming delivery

- Such as `Content-Type: text/event-stream` + `Connection: keep-alive`
- The server keeps pushing chunks and the client stitches them together; fits streaming large text downloads.

### SSL, TLS and HTTPS (as deep as the application layer needs)

- **SSL**: the early encryption protocol; outdated and with known vulnerabilities.
- **TLS**: the modern replacement; encrypts data in transit, authenticates the server with certificates, protects against eavesdropping and tampering; prefer a recent version (TLS 1.3-era and the like).
- **HTTPS**: the security capability provided by HTTP + TLS (historically also called SSL).

For application-layer backend work: understanding that "sensitive data travels over HTTPS/TLS" is enough; the details belong to the networking domain.

## Backend rules and best practices (checklist)

- [ ] Make every request self-contained; when you need a "logged-in state" use Cookie/Session/Token — don't expect raw HTTP to remember users.
- [ ] Keep methods semantic: GET is read-only; create with POST+201; prefer PATCH for partial updates; PUT only for full replacement.
- [ ] Idempotency: design operations that may be safely retried as idempotent (be extra careful with writes and anything payment-related).
- [ ] Return CORS headers correctly on cross-origin APIs; expect OPTIONS for JSON, `Authorization`, PUT and DELETE.
- [ ] Use status codes correctly: 400 validation failure, 401 unauthenticated, 403 unauthorized, 404 not found, 409 conflict, 429 rate limited; keep 5xx leaks minimal.
- [ ] Caching: set `Cache-Control` / ETag properly; update the ETag whenever a resource changes.
- [ ] Compress large responses; use multipart for large uploads; stream when necessary.
- [ ] Serve public production APIs over HTTPS.

## Common pitfalls and anti-patterns

- **Using PUT for partial updates** or GET for deletes/modifications — it breaks the semantics and the assumptions of caches and middleware.
- **CORS: the server "actually returned 200" but the browser still errors** — `Access-Control-Allow-Origin` and friends are missing; the problem is the browser's policy, not "the API didn't run".
- **Debugging only the business route when the preflight fails**: OPTIONS isn't implemented, or Allow-Headers is missing `Authorization`/`Content-Type`.
- **Confusing 401/403**: not logged in vs not authorized.
- **Returning the stack trace to the front end on 500**: an information leak.
- **Forgetting to update the ETag**: clients read stale data for a long time.
- **Treating different localhost ports as same-origin**: CORS bites every front-end/back-end split setup.

## Relation to the previous and next lessons

- **Previous lesson (04)**: why learn from first principles; this lesson is the first hard-core protocol on the map.
- **Next lesson (06)**: routing — the method is "what to do (what)", routing is "where to do it (where)".
- **Later**: serialization, authentication and more build on HTTP messages, headers and status codes.

## References and sources

- Original course subtitles: `待整理的后端开发课程/5.http.md`

