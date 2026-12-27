<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/08-认证与鉴权.md sha256:04dfaae7297c9a33df68f1094b60e157bb437b971fd6ac3f06b8662781b274bf -->
# 08 · Authentication and authorization

One-sentence intuition: **authentication answers "who are you"; authorization answers "what can you do"** — first verify who someone is, then open doors according to their permissions.

## What problem this lesson solves

Every day's logins, sign-ups, third-party "Sign in with Google", OpenAI API keys… behind all of them is an identity-and-permission system. A backend engineer must be clear on:

1. What do stateful (session) and stateless (JWT) each solve, and what do they sacrifice?
2. Where do Cookie, Session, JWT, API Key, and OAuth2/OIDC each fit?
3. How are passwords stored safely? How do you model roles and permissions?
4. What classic attacks and defenses exist (error-message leakage, timing attacks, CSRF/XSS/MITM, brute force)?

## Core concepts in detail

### 1. Definitions in two sentences

| Concept | Question | In one sentence |
|------|------|--------|
| **Authentication** | Who are you? | Assigns and verifies the **identity** of a subject (user / service) |
| **Authorization** | What can you do? | Determines **capabilities and permissions** within that context |

The context can be a website, an OS, a mobile app, a particular tenant/organization.

### 2. The historical thread (to understand "why it looks like this now")

1. **Pre-industrial society**: trust among acquaintances, the village elder's guarantee, a handshake — **implicit authentication** that could not scale beyond the village.
2. **The age of seals**: a wax seal = an early "authentication token" (something you **have**); it could be forged → the first bypass.
3. **The age of passphrases (telegraph and the like)**: a shared passphrase = something you **know**; a static shared secret.
4. **Mainframes and passwords (1960s)**: multi-user passwords on MIT CTSS; they were once stored in plaintext, and the incident of a printed password file pushed the idea of **irreversible hashing**.
5. **Modern cryptography**: hashing, asymmetric ciphers such as Diffie–Hellman, PKI; Kerberos tickets → forerunners of the token idea.
6. **MFA**: know (password) + have (OTP/card) + are (biometrics).
7. **The 21st century**: cloud, mobile, APIs → OAuth2, JWT, Zero Trust, passwordless (WebAuthn); future directions include decentralized identity, behavioral biometrics, and **post-quantum cryptography**.

How the principles evolved: **something you have → something you know → layered combinations → delegated tokens instead of shared passwords**.

### 3. The three basic building blocks: Session, JWT, Cookie

#### 3.1 Why sessions are needed: HTTP is stateless by design

HTTP is **stateless by design**: every request is self-contained and the server does not by default "remember" the previous one. Early static pages were fine with that; **dynamic interactions** such as e-commerce shopping carts and staying logged in need "memory across requests" → the **session**.

**The session workflow:**

1. **Create**: login succeeds → the server generates a unique `sessionId` and stores the user's data (role, cart, and so on) in a persistence layer (files → DB → Redis/Memcached).
2. **Hand out**: the `sessionId` is sent to the browser via a **Cookie**.
3. **Subsequent requests**: the browser automatically carries the Cookie → the server looks up storage by the ID → restores the user's context.
4. **Expiry**: a short lifetime (15 minutes, say); once expired it must be re-established.

Storage evolved: files → databases → distributed memory (Redis), trading for speed and scalability.

#### 3.2 JWT (JSON Web Token): stuffing the state "into the token"

Under distributed, multi-region, microservice setups, syncing sessions is expensive (memory, replication lag, consistency). JWT (formalized around 2015) provides **stateless transfer of claims**.

**Structure (three segments, separated by `.`, Base64URL):**

1. **Header**: metadata (the signing algorithm, for example).
2. **Payload**: claims — commonly `sub` (user ID), `iat` (issued at), optional `name`/`role`, and so on.
3. **Signature**: the first two segments signed with a secret key; tamper-proof. Change anything and verification fails.

**Pros:**

- **Stateless**: no server-side storage per session (saves cost).
- **Scalable**: instances just share the verification key to verify identity.
- **Portable**: can go in the Authorization header, a Cookie, and so on (mind storage security).

**Cons:**

- A stolen token lets an attacker impersonate the user until it expires.
- **Hard to revoke a single user**: changing the global key kicks out everyone.
- Pure JWT cannot "check in real time" who is still online.

**The hybrid approach:** after verifying the signature, still check a blacklist / version number (Redis) — a little state buys revocability; but it raises the trade-off "if you hit the DB anyway, why not all sessions?". Common industry advice: in production, complex systems should prefer a **mature auth provider** (Auth0, Clerk, and the like); while learning, implement one yourself once to understand the trade-offs.

#### 3.3 Cookie

A Cookie is the server using HTTP machinery to **store a small piece of data in the browser**, and:

- it is usually **attached automatically only to that site's subsequent requests**;
- one site cannot see another site's Cookies (browser isolation);
- you can set `HttpOnly` (JS cannot read it, making it harder for XSS to steal the session), `Secure` (HTTPS only), `SameSite` (reduces CSRF), and so on.

In authentication, Cookies usually carry the `sessionId` or the JWT, automating the "server hands out a token ↔ client sends it back" loop.

### 4. Stateful vs stateless authentication

#### 4.1 The typical stateful flow

```
Client → username/password → Server
Server validates → generates sessionId → writes to Redis/DB
Server → Set-Cookie(sessionId, HttpOnly) → Client
Subsequent requests automatically carry the Cookie → Server looks up storage → identifies the user
```

**Pros:** centralized control; easy revocation/logout; real-time visibility of active sessions; safer and easier to manage for most web apps.  
**Cons:** scaling and cross-region sync costs; operational complexity.

#### 4.2 The typical stateless (JWT) flow

```
Client → credentials → Server
Server validates → signs a JWT with a secret key (userId, role…) → returns it to the client
Subsequent requests: Authorization: Bearer <JWT>
Server verifies the signature → takes the identity from the payload (no session store lookup)
```

**Pros:** easy horizontal scaling; fits distributed systems and some mobile/API scenarios.  
**Cons:** revocation is hard; key rotation has a wide blast radius.

#### 4.3 How to choose (rules of thumb)

| Scenario | Lean toward |
|------|------|
| Browser web / main SaaS site | **Stateful sessions** (or BFF + short-lived JWTs) |
| Large-scale distributed APIs, identity checked by many services | **JWT / stateless** (or unified verification at the gateway) |
| Mobile + web mix | Hybrid: stateful for web, stateless for mobile/third-party APIs |
| Unsure, mid-to-large production | **An external IdP / auth provider** |

### 5. API Key authentication

**Purpose:** not for humans clicking login forms but for **programmatic access** — machine-to-machine (M2M), third-party integrations, server access with controllable quotas and permissions.

Flow intuition: "generate API key" in the platform UI → get a cryptographically secure random string → put it in a header (or the agreed place) on each request → the server identifies the caller, the plan, and the quota.

Example: the ChatGPT web page is a human using a UI; the same model capability via an API key is **your backend** calling it — no human-in-the-loop password entry.

**Pros:** simple to generate; fits M2M.  
**Cons:** long-lived keys carry high leakage risk; need rotation, least privilege, environment isolation; granularity is usually coarser than OAuth scopes.

### 6. OAuth 2.0 and OpenID Connect (OIDC)

#### 6.1 The problem: delegation

More and more sites → password reuse and management fatigue. Worse: a travel app wants to read your Gmail itinerary, a social app wants to import your contacts — the early, wrong approach was **sharing your password with the third party** → full permissions, hard to revoke, one leak and everything collapses.

**The OAuth idea:** replace password sharing with **tokens of limited permission**.

#### 6.2 OAuth roles

| Role | Example ("Facebook reads my Google contacts") |
|------|------------------------------------------|
| Resource Owner | You (the user) |
| Client | Facebook (the app requesting access) |
| Resource Server | The Google service that stores the contacts |
| Authorization Server | The party that handles login and issues tokens |

OAuth 1.0 already solved "delegation without sharing passwords"; OAuth 2.0 (around 2010) simplified implementation (bearer tokens) and offers several **flows** by application type, at the cost that implementation details are still easy to get wrong.

**Common flows:**

- **Authorization Code**: server-side apps (today always + PKCE).
- **Implicit**: browser apps (**no longer recommended**).
- **Client Credentials**: pure M2M, no user.
- **Device Code**: input-constrained devices such as smart TVs.

Important: **OAuth itself is good at authorization (what can be accessed); it does not fully solve "who is the logged-in identity".**

#### 6.3 OIDC (around 2014)

On top of OAuth2 it adds an **ID token** (usually a JWT) carrying `sub`, issue time, issuer, name, email, and so on → the technical foundation of "Sign in with Google/Facebook/Discord".

Intuition: OAuth2 + OIDC = the doorman and keysmith of the digital age — **only the doors you need to pass, only the permissions you asked for**.

### 7. Passwords: hash + salt

**Never store plaintext passwords.** At sign-up:

1. Run the password through a **slow hash** (bcrypt / scrypt / Argon2, not a single pass of plain MD5/SHA).
2. **Salt**: a random per-user salt defeats rainbow tables; the same password hashes differently for different users.
3. Store only the hash (plus salt/parameters) in the database; even if the user DB leaks, the plaintext is hard to recover.
4. At login: hash the input with the same algorithm and compare against the stored value in **constant time**.

The server itself cannot "look up the original password" either; it can only verify "does this input match".

### 8. Authorization models: RBAC and ABAC

#### 8.1 Why authorization is needed

Passing authentication ≠ omnipotence. Example: in a notes app a regular user can CRUD their own notes; recycle-bin / "death zone" data is visible to admins only. If you stuff a "god string" into every request → easy to intercept, hard to authorize many users, hard to manage.

**Authorization = different users hold different sets of capabilities.**

#### 8.2 RBAC (role-based access control)

- Define roles: `user` / `admin` / `moderator`…
- Roles bind permissions: read, write, delete, access a given resource…
- Assign a role at sign-up; resolve the role early in the request (from the JWT/session or a DB lookup) and hand it to downstream middleware/handlers.
- No permission → **403 Forbidden** (note the distinction from 401: 401 is unauthenticated or failed authentication; 403 is authenticated but without sufficient permission).

In multi-tenant organizations, admins can grant members read/write and so on — still an extension of the RBAC idea.

#### 8.3 ABAC (attribute-based access control) in brief

Decide by **attributes**: the user's department, the resource's sensitivity, time, IP, tenant… Finer-grained rules, but more complex. Suits strong-compliance, fine-grained policies; implementations commonly use a policy engine (such as OPA). Learn RBAC solidly first, then add ABAC as needed.

### 9. Web-security threats (must-know in an authentication context)

| Threat | What it is | Relation to authentication / mitigation |
|------|------|---------------------|
| **CSRF** | Tricking a logged-in user's browser into sending a request to the victim site | Cookies are attached automatically → use SameSite, CSRF tokens, and a second confirmation for critical operations |
| **XSS** | Injecting scripts that read the page / storage | Can steal JWTs from localStorage; prefer **HttpOnly Cookies**, strict output encoding, CSP |
| **MITM** | A man in the middle eavesdropping / tampering | **HTTPS everywhere**; HSTS; never send Cookies/tokens over plaintext channels |
| **Brute-force / dictionary attacks** | Guessing passwords | Rate limiting, account lockout/cooldown, MFA, strong password policies |
| **Timing attacks** | Inferring "does this user exist" or comparison progress from response-time differences | See the next section |
| **Error messages that leak information** | "User does not exist" vs "wrong password" | One uniform, vague message |

### 10. Authentication error messages and timing attacks

#### 10.1 Error messages must stay vague

Friendly wording is just as friendly to attackers:

- "User does not exist" → the attacker switches emails and keeps scanning.
- "Wrong password" → confirms the username is valid and lets them focus on brute-forcing the password.
- "Too many attempts, account locked" → exposes policy details.

**On any authentication failure:** something like `Authentication failed` (or equally vague). Other business validation can be friendlier; **the authentication flow alone must stay "blurry" to attackers.**

#### 10.2 Timing attacks

Typical login steps: (1) check whether the user exists → (2) whether the account is locked → (3) hash and compare the password.

If failure at step (1) returns immediately, it is **faster** than failure at step (3) (which includes the slow hash), so an attacker can measure the latency to infer whether a username exists.

**Defenses:**

1. Use a **constant-time** comparison function to compare hashes.
2. Even when the user does not exist, still run the "dummy hash / fixed delay" to flatten out the timing difference.
3. Combine with rate limiting and vague error messages.

### 11. Rate limiting

Limit the number of requests per IP / per user within a window to defend against brute-forced logins and hammered endpoints. Over the limit returns **429 Too Many Requests**. Usually built as middleware (see lesson 10), working closely with authentication.

## Backend rules and best practices (checklist)

- [ ] Distinguish authentication vs authorization; use 401 vs 403 semantics correctly.
- [ ] Passwords: Argon2/bcrypt + a per-user salt; no plaintext, no reversible encryption as "storage".
- [ ] Session Cookies: `HttpOnly` + `Secure` + an appropriate `SameSite`.
- [ ] JWTs: short TTL; re-authentication for sensitive operations; be careful with localStorage; design the revocation strategy up front.
- [ ] In production prefer a mature IdP; build your own only after fully understanding the threat model.
- [ ] OAuth: use Authorization Code + PKCE instead of Implicit wherever possible; minimize scopes.
- [ ] API keys: rotatable, expiring, permission-limited; store hashes rather than plaintext (where possible).
- [ ] Resolve RBAC early in the request and write it into the request context.
- [ ] Keep authentication error messages vague; defend against timing attacks; enforce rate limiting on login endpoints.
- [ ] HTTPS everywhere; CSRF protection on critical operations.

## Common pitfalls and anti-patterns

| Anti-pattern | Better practice |
|--------|----------|
| Storing passwords in plaintext or with reversible encryption | Slow hash + salt |
| JWTs that never expire and have no blacklist | Short TTL + a refresh strategy / a revocable design |
| Treating JWTs as "absolutely safe" and stuffing them into localStorage | Assess XSS; consider HttpOnly Cookies / a BFF |
| A "god API key" with universal permissions | Least privilege, per-environment keys |
| Sharing user passwords with third-party integrations | OAuth delegated tokens |
| Login returning "user does not exist" | A uniform "Authentication failed" |
| Hiding admin buttons in the frontend only | Enforce authorization on the server |

## Relation to the previous and next lessons

- **Before: HTTP is stateless** — explains why sessions/JWTs are needed.
- **After: validation (lesson 9)** — login fields need validation too, but the error-message policy differs from ordinary forms.
- **After: middleware and the request context (lesson 10)** — the auth middleware verifies the token and writes userId/role for handlers/RBAC to use.
- **After: REST (lesson 11)** — routing and status-code conventions for protected resources.

## References and sources

- Source subtitles: `待整理的后端开发课程/8.authentication.md` (history, Session/JWT/Cookie, stateful/stateless, API keys, OAuth/OIDC, RBAC, error messages and timing attacks)
- Added in this note: hash + salt, an ABAC summary, CSRF/XSS/MITM, rate limiting — necessary companion knowledge under the same threat model as the course's security discussion
