<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/30-Webhooks.md sha256:ef1dad5c1645dabf5d9d7260f1dbca8bf330a358af43cf49103b62edb15cced2 -->
# 30 · Webhooks

One-sentence intuition: a webhook is "the other side's server actively POSTs back to you when an event happens" — the direction of communication is reversed; you no longer poll, but you must handle signature verification, timeouts, retries and idempotency yourself.

## What problem this lesson solves

Up to this lesson the default model has been: **the client initiates the connection, and the server responds**. In the real-time systems lesson the server could "push" data to the client, but the precondition still held: the client establishes the connection first, and only then can the server write onto that connection.

A webhook breaks a different layer of assumption:

- not browser ↔ server, but **service ↔ service** (two backends)
- **no human and no long-lived browser connection** involved
- the event happens in the other side's system (e.g. a Stripe payment succeeds), and your system must reliably learn about it

Typical pain points (using the paid task board as an example):

1. The user pays through Stripe; success happens in **Stripe's system**, not on your side
2. You can't rely on "the browser gets the success page and then tells the backend" — a flaky user network, a closed tab, or a crashed machine all lose the signal; and a client-side signal can be forged, so it **cannot be the source of truth for a payment**
3. If you poll: latency (half the interval), lots of empty requests, and the other side will rate-limit you → an even slower signal

This lesson answers:

- What is a webhook? How does it differ from an API call and from real-time push?
- What does one delivery look like? What about timeouts and success criteria?
- How do you prove "this really came from the provider"? How do you defend against replay and forgery?
- How do you stay idempotent under at-least-once delivery? What if the order scrambles?
- How does the receiver survive spikes? When you're the provider, how do you send webhooks with the outbox pattern?
- When should you use webhooks, and when should you not use them to "sync a whole dataset"?

---

## Core concepts in detail

### 1. A webhook is an API call in reverse (the server calls you back)

**Definition**: after an event happens, a service sends an ordinary **HTTP POST** (often with a JSON body) to the URL you registered in advance, pushing the event data to you.

| Role | Meaning |
|------|------|
| **Provider / Sender** | The side where the event actually happens (Stripe, GitHub...) |
| **Consumer / Receiver** | You: expose an endpoint, receive the POST |
| **Endpoint** | The URL you register and listen on |
| **Event** | A predefined event type (payment succeeded, `push`, task moved...) |
| **Delivery** | **One** attempt to get that event to the endpoint; **the same event can have multiple deliveries** |
| **Subscription** | The registration: URL + which event types you care about (often a secret too) |

Historical intuition (nice to know): in 2007 Jeff Lindsay proposed a web primitive akin to a Unix pipe — "when the event happens, push the output" — called webhooks (user-defined HTTP POST callbacks). Two years later Google built PubSubHubbub for blog subscriptions. Each provider's docs vary slightly in terminology, but the structure in the table above is universal.

**Compared with "client-initiated" calls**:

| | Plain API | Webhook |
|--|----------|---------|
| Who initiates | You call them | **They call you** |
| Timing | You ask when you need it | **They tell you when the event happens** |
| Typical uses | Check status, place an order | Payment results, CI triggers, unlocking a plan |

**How it differs from the real-time systems lesson**:

| | Real time (WS / SSE / long polling) | Webhook |
|--|---------------------------|---------|
| Participants | Browser/client ↔ your server | **Backend ↔ backend** |
| Connection | The client connects first, then gets pushed to | No resident browser stream; the sender finishes and stops |
| Reliability requirement | Experience latency | **Business truth** (money, permissions) — cannot be lost, cannot trust the client |

A webhook itself is nothing fancy: it's just a POST. The hard parts are around it: signature verification, timeouts, retries, idempotency, ordering, SSRF.

---

### 2. Why not poll? (push vs pull)

The brute-force approach: after payment, call Stripe yourself every second to "check the status".

The problems:

1. **Latency**: a 1s polling interval → an average latency of about 0.5s (the same formula as the real-time lesson)
2. **Waste**: while pending, every request is thrown away
3. **Load on the provider**: if tens of thousands of merchants each poll every second → thousands to tens of thousands of RPS at the provider → **harsh rate limiting** → you can only lengthen the interval (say 60s) → an average latency of about 30s

The right direction: **flip the direction of communication** — trust the provider to tell you proactively once the result is final. That is the webhook.

---

### 3. Anatomy of one delivery (GitHub as the example)

A typical request contains:

- a `POST` to the URL you registered
- `Content-Type: application/json`
- an event-type header (e.g. `X-GitHub-Event`)
- a **delivery ID** header (e.g. `X-GitHub-Delivery`) — the key to idempotency
- a **signature** header (e.g. `X-Hub-Signature-256`)
- body: the event JSON

**Success criteria** (from the provider's point of view):

1. **Status code**: usually **2xx** (200 / 202 and the like) counts as success; 3xx / 4xx / 5xx count as failure
2. **Time window**: you must return within the deadline. Examples: GitHub ~10s, Shopify ~5s, Slack / Microsoft Graph ~3s — **always read each provider's docs**

Providers usually keep "recent deliveries": the request headers, the payload, and your response, to make debugging easier.

**Typical handler skeleton**:

1. Read the **raw body (bytes)**
2. **Verify the signature**
3. Record the delivery ID (in the same transaction as the business side effects)
4. Return 2xx as fast as you can
5. Hand the heavy work to a background worker (see below)

Local development: your laptop sits behind a home router, so **the public internet can't reach localhost**. Use a tunnel such as **ngrok / Cloudflare Tunnel**: a temporary HTTPS URL → forwarded to your local port; then register that URL as the webhook.

**Multiple providers**: give each provider its own path, e.g. `/hooks/github`, `/hooks/stripe`; **do not** share a single `/hooks/callback`. Reason: header formats, signature algorithms, retry policies and handshakes all differ, so the handlers must be separate.

---

### 4. The handshake, and why it's needed

Some providers "prove you're alive" before actually pushing events:

| Provider | Rough handshake behavior |
|--------|----------------|
| Microsoft Graph | Makes you echo back the validation token verbatim (plaintext) |
| Discord | ping → you reply pong |
| Amazon SNS | A subscription confirmation message + you must visit the confirmation URL |

**Why this step exists**: without a handshake, an attacker could register the **victim's URL** with the provider and subscribe to a flood of events → turning the provider into a DDoS cannon aimed at the victim. The handshake proves "you control that URL".

---

### 5. The trust problem: a POST on a public URL can't be trusted

Webhook URLs are often guessable (`/hooks`, `/webhooks`, `/callback`). An attacker forges a "payment succeeded" JSON → a plan unlocked for free.

**HTTPS is not enough**: HTTPS guards against **eavesdropping/tampering in transit**; it does not prove "who wrote this body". You must prove: **the data comes from the provider under a shared-secret/public-key scheme**.

#### Five common ways to prove it

| # | Approach | Explanation |
|---|------|------|
| 1 | Stuff a secret into the URL | Weak: URLs end up in logs (local machine, CloudWatch, ES...) and leak easily |
| 2 | IP allowlist | The firewall only admits the egress IPs the provider publishes; better, but **not enough on its own** |
| 3 | mTLS | The provider issues a client certificate |
| 4 | **HMAC signature** (the mainstream, about 65–80%) | A shared secret; sign the body (or an agreed string) and put it in a header |
| 5 | Public-key signature | The provider signs with its private key, you verify with the public key (e.g. Discord) |

This lesson focuses on #4: **HMAC (Hash-based Message Authentication Code)**, usually HMAC-SHA256.

The flow, intuitively:

1. The provider computes a fingerprint over the agreed content with the shared secret → puts it in a header
2. You recompute it over the **same byte sequence** you received, with the same secret
3. **Compare the two signatures in constant time**; process only on a match

#### What gets signed varies by provider

| Provider / spec | What is signed (illustrative) |
|-------------|------------------|
| GitHub | body only |
| Stripe | `timestamp.body` (the timestamp goes into the signature → replay protection) |
| Standard Webhooks | `id.timestamp.body` |
| Twilio | full URL + sorted form fields (SHA-1) and so on |

**Always check the docs**; don't assume "everyone signs just the body".

#### The raw-body trap (extremely common)

The signature is computed over the **exact bytes**. If Express or the like first parses with `json()` and then re-encodes with `JSON.stringify` before verifying: different whitespace/key order → different bytes → the HMAC never matches.

**Iron rule: read the raw bytes first → verify the signature → then parse. Never parse → re-encode → verify.**

#### Replay and timestamps

An attacker captures one legitimate delivery, then an hour later POSTs the same packet again (or fires it 1000 times): the signature is still genuine → verification passes.

Countermeasure: fold the **timestamp into the signed content** (as Stripe does); the library side rejects requests that are too old (about 5 minutes in Stripe's example). Tampering with the timestamp breaks the signature.

#### Constant-time comparison

Plain `==`: returns early at the first differing byte → the timing leaks → an attacker can guess the signature byte by byte.

Use your language's constant-time comparison:

- Go: `hmac.Equal`
- Node: `crypto.timingSafeEqual`
- Python: `hmac.compare_digest`

---

### 6. Provider-side danger: SSRF

When you register a URL, the provider POSTs to it **from inside its own private network**. An attacker can register a URL pointing at a cloud metadata service (e.g. `169.254.169.254`) or an internal admin address → **server-side request forgery (SSRF)**: steal credentials, hit the internal network.

Checking the URL "only at registration" isn't enough: DNS can resolve to a public address first and be switched to an internal one later, or a 302 can hop to the internal network.

Proper provider-side defenses (learn them for when you send webhooks yourself):

1. Resolve DNS yourself **before every send**, checking it against a fixed private-address blocklist
2. **Never follow HTTP redirects** (3xx)
3. Treat only **2xx** as success (which also explains why anything non-2xx fails in the webhook ecosystem)
4. Where possible, egress from an isolated network through an **egress proxy** (Stripe has open-sourced ideas of this kind, such as Smokescreen)

---

### 7. At-least-once, idempotency and ordering

#### Why it's always "at least once", never "exactly once"

You finished processing and returned 200, but the response is lost to a network/LB restart → the provider counts it as a failure → **redelivers with the same payload**. You already made the side effects, yet you receive the same event again.

The docs usually say **at least once**: guaranteed to arrive at least once, **possibly multiple times**; **exactly once is unattainable in this model** (the ACK itself can get lost).

#### How to be idempotent

The provider gives a stable **delivery / event ID** (GitHub: `X-GitHub-Delivery`; Stripe: the event id in the body; Standard Webhooks: the webhook id). **Across retries of the same event, that ID does not change.**

The practice:

1. Keep a table of processed delivery IDs with a **unique constraint**
2. **Put the insert of the delivery ID and the business side effects in the same DB transaction**

| Wrong ordering | Consequence |
|----------|------|
| Do the work first, record the ID after, crash in between | On retry you think it wasn't done → **duplicate side effects** |
| Record the ID first, the work fails after | On retry you think it was done → **permanently skipped work** |
| Both together in one transaction | Either both succeed or both roll back → safe |

**Idempotent**: however many times the same request is called, the observable effect happens only once (guaranteed by how the handler is designed).

#### The ordering problem (the Stripe 2017 case, as intuition)

For the same object: `created` first, then `deleted`. The `created` retry is delayed by a failed deployment; `deleted` succeeds first. You receive the delete before the create → a dirty "deleted object" row can be left in your database.

Stripe's docs say it plainly: **events are not guaranteed to be ordered**; second-level timestamps can't order things either when they collide within one second.

Countermeasures:

1. **Treat the webhook as a signal, not the truth**: on receipt, call the provider's API to pull the **current state** before deciding (one extra API call, but order-independent)
2. Give objects a `version` / `updated_at` and apply only updates that are "newer than local" (in the same transaction)
3. Buffer and wait for earlier events — hard to predict; use sparingly
4. A few providers sell "strict ordering" — for an extra fee

---

### 8. Retries, backoff and the "thin receiver"

On failure (non-2xx, timeout, no response) → the provider retries on **its own schedule**:

| Provider | Retry behavior, intuitively |
|--------|----------|
| Stripe | Exponential backoff for up to about 3 days; if it still fails, the endpoint is disabled and you are notified by email |
| Svix (webhooks as a service) | immediately → 5s → 5min → 30min → 2h → 5h → 10h... |
| GitHub | **no retries by default**; you redeliver manually or script API calls to fetch failures and re-send them |

A short timeout window (3–10s) + retries piling up + spikes like start-of-month billing renewals or marketing tools with millions of receipts → if the handler does everything synchronously — verify signature + update several tables + call external APIs — timeouts are almost guaranteed → **more retries → avalanche**.

**The ideal receive path (thin handler)**:

1. Read the body  
2. Verify the signature  
3. Persist the delivery / enqueue it  
4. **Return 2xx immediately**  
5. **Stop** — the business side effects happen asynchronously via a **queue + background worker** (echoing the task queue lesson)

---

### 9. Being the provider yourself: outbox + dispatcher

Scenario: the task board's `task.moved`; a customer registers a URL, and you send the event.

**The naive approach**: in the move handler, call `http.Post` on the customer's URL directly — three traps:

1. The customer is slow or down → **your API latency gets dragged down with it**
2. The database is updated but the process dies before the webhook is sent → **state without notification**
3. Send the webhook first, the DB write fails → **you told the customer it happened when it didn't**

**The outbox pattern** (a table in the same database — the WAL idea applied to events):

1. In one transaction: `UPDATE tasks` + `INSERT into outbox` (the full event)  
2. Commit  
3. A separate dispatcher / worker reads the outbox and delivers asynchronously  

Dispatcher essentials:

- sign with the endpoint secret (as in Standard Webhooks: `id.timestamp.body`)
- POST, with a common timeout of about **10s**
- record every attempt (status code, first 2KB of the response, time)
- success → delivered; failure → schedule the next attempt with **exponential backoff + jitter**; respect the other side's `Retry-After`
- failures in a row past a threshold → mark exhausted; you can disable the endpoint and notify its owner
- **one queue per endpoint**: one customer's bad URL doesn't jam everyone else
- **before every send**, run SSRF protection (not just at registration)

Exponential backoff: the intervals stretch (5s → 5min → 15min → 1h...).  
**Jitter**: add random seconds on top, so a thousand customers don't all fire in the same second.

Building a webhook delivery system is heavy (security + retries + edge cases) → many companies outsource this piece to **Webhook-as-a-Service** offerings like **Svix**.

---

### 10. When to use webhooks, and when not to

**A good fit (as notifications)**:

- an event happens → send a chat notification, trigger CI, unlock a paid plan — "side-effect signals" like these

**Misuse (as the main sync pipeline)**:

Using webhooks to **mirror** users/organizations/roles from an auth provider like Clerk into your local database in full, to cut latency: you alone have to absorb timeouts, replays, out-of-order events... the replica goes dirty easily.

**A sturdier sync approach** (webhooks still usable, but with a different role):

The provider has an **ordered event log** (written in its own transactions, with no distributed-delivery ordering problem):

1. **Non-urgent**: a scheduled worker pulls `/events`, continuing from the last `last_event_id`  
2. **Near real time**: subscribe to a webhook for "new entries in the log" — treat it as a **wake-up signal**, then pull the log from `last_event_id` to catch up  

The webhook handles "something happened"; the **ordered log + cursor** handles "the data is correct".

---

## Backend rules and best practices (checklist)

- [ ] Critical signals like payments/permissions: **trust only the server-side webhook (or a server-side call to the provider's API)**, never the browser callback
- [ ] A separate URL and handler per provider (`/hooks/stripe` ≠ `/hooks/github`)
- [ ] Read the docs: timeout seconds, the retry table, the signed-string format, handshake requirements, whether retries are automatic
- [ ] Verify signatures: shared HMAC or public key; **raw body — verify before parse**
- [ ] Anti-replay: check the timestamp inside the signature / the window (e.g. 5 minutes)
- [ ] Compare signatures with a **constant-time** API
- [ ] HTTPS is necessary but not sufficient; pair it with a secret + signature verification (± IP allowlist)
- [ ] Assume **at-least-once**: be idempotent by delivery/event ID; ID and side effects **in the same transaction**
- [ ] Don't assume ordering; treat the provider's API or a version field as the authority for critical state
- [ ] Keep the receiver extremely thin: verify → persist/enqueue → 2xx; heavy work async
- [ ] Use a tunnel for local debugging (ngrok / Cloudflare Tunnel)
- [ ] When you send webhooks: outbox in the same transaction; the dispatcher signs, sets timeouts, backs off + jitter, resolves DNS for SSRF on every send, one queue per endpoint
- [ ] Syncing replicas: prefer **event log + cursor**; the webhook only wakes you up

---

## Common pitfalls and anti-patterns

| Pitfall / anti-pattern | Why it's bad |
|-------------|--------|
| Polling payment status as the main approach | Latency, waste, rate limiting |
| Treating the client's "payment succeeded" as the truth | Unreliable + forgeable |
| Sharing one `/hooks/callback` | Signature/retry differences get tangled together |
| Parsing JSON and re-stringifying before verifying the signature | The bytes don't match; everything fails |
| Comparing signatures with plain string `==` | A timing side channel |
| Doing the full business logic inside the timeout window | Triggers a retry avalanche |
| Skipping idempotency | Duplicate unlocks, duplicate charges |
| Side effects before recording the ID (or the reverse), without a transaction | Duplicates or skipped processing |
| Building a replica while blindly trusting payload order | Ghost rows / dirty data |
| Force-syncing a whole database via webhooks | Edge cases explode; use log + cursor instead |
| Sending webhooks synchronously on the request path | A slow customer drags you down; a crash loses deliveries or lies about them |
| Checking for SSRF only at registration, never at send time | DNS rebinding bypasses it |
| Following the 3xx redirects of customer URLs | A classic SSRF entry point |
| Relying on GitHub to retry automatically | GitHub doesn't retry by default; you build your own catch-up delivery |

---

## Relationship to neighboring lessons

| Lesson | Relationship |
|----|------|
| **Real-time backend systems** | Also "push"; real time has the client connect first, then push; a webhook is **backend↔backend** with no browser stream |
| **HTTP / security** | Signatures, HMAC, constant-time comparison, the HTTPS boundary |
| **Background tasks and queues** | Thin handler + worker; outbox delivery |
| **Databases / transactions** | Delivery ID and side effects in one transaction; the outbox and the business write in one transaction |
| **Twelve-factor / DevOps** | Local tunnels, public entry points; production inbound and egress security |
| **Next lesson, DevOps** | Tunnels are only for development; after go-live it's real public endpoints, TLS, deployment and retry load |

---

## References and sources

- Source transcript: `待整理的后端开发课程/30.md`
- Lesson topics: webhooks (reverse API calls, signature verification, retries, idempotency, the outbox, sync misuse)
- Related standards / product intuitions: GitHub / Stripe / Shopify / Slack / Discord / SNS / Standard Webhooks / Svix; the Clerk event log sync pattern
`)
