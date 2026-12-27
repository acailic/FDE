<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/20-后端安全.md sha256:f663aa7bfac340ab3512ee56814ae9bb6e9740bfd2b134e9d2b56826a874bffb -->
# 20. Backend Security

## One-sentence intuition

Attackers do not care which framework you use; they care about “where the developer made an assumption” — almost every vulnerability comes from treating user input as trusted data, or treating data as executable code.

## Questions this lesson answers

- The security domain is vast (browser/network/OS/application): which parts must a backend engineer hold at minimum?
- What is the common root cause of injection attacks? How do you defend against SQL / NoSQL / command injection?
- Why can passwords be neither plaintext nor fast-hash-only? What are salts, slow hashes, and cost factors?
- What are the pitfalls of Session / Cookie / JWT? How do you layer rate limiting?
- Why do authorization vulnerabilities like BOLA / BFLA still blow up “after login succeeds”?
- How do XSS, CSRF, misconfiguration, and “defense in depth” get put into practice?

---

## Core concepts in detail

### 1. Goal: build a paranoid mindset, not memorize a list of vulnerabilities

Security is a huge field: browser security, network security (TLS), **server OS security**, and **application code security**. This lesson focuses on backend engineering practice; the goal is not “ship every cool trick tomorrow”, but:

> **With every line of code you write, keep security in the back of your mind.**  
> There is no “absolutely secure” application; technology changes and vulnerabilities will keep appearing — but you must do your best.

Do not memorize abstract lists; learn to **think like an attacker**: where did the developer make assumptions?

Common dangerous assumptions:

- User input is clean
- Users are who they claim to be
- Requests definitely come from “our frontend”
- Nobody will open the Network panel and tweak parameters

Under deadline pressure, “thinking only about the happy path” is normal; attackers specialize in poking at the edges, changing inputs, and challenging every assumption. The mental model should be universal across languages: Go / Python / Node / Rust are all the same — every time you write code, ask: **what could go wrong security-wise?**

---

### 2. Injection attacks in general: language boundaries + confusing “code vs data”

A backend speaks several “languages” at once:

- To the DB → **SQL**
- To browser static assets → HTML/CSS/JS
- To the OS → **Shell** / system calls

Each language has its own syntax and special characters (quotes, semicolons, comment markers, the `$` operator…). When **user input crosses from one language context into another**, special characters can turn into “commands” — this is the root cause of injection.

In one sentence: **something that should have been data is treated as executable code (or the reverse).**

Overall defensive principles:

- User input must **always be data**, never something executable
- Use APIs that **separate structure (code) from data**: parameterized queries, passing a parameter array to a process, and so on
- **Never** mix user input into control syntax via string concatenation / templates
- Whenever you are assembling a string that “will be interpreted by another system” and it contains user input → **stop and look for a parameterized alternative** (there almost always is one)

---

### 3. SQL injection (deep dive)

#### 3.1 Happy path vs attack

Login: email + password → the server queries the database. If **string concatenation** stuffs the user input into:

```sql
SELECT * FROM users WHERE email = '<user input>'
```

an attacker fills the email field with something like:

```text
' OR '1'='1' --
```

After concatenation the logic becomes `email = '' OR '1'='1'` (always true), and `--` comments out the trailing extra quote → **all users are returned**. Production tables also hold sensitive fields such as hashed passwords, addresses, and phone numbers.

Worse: after closing the quote, append `'; DROP TABLE users; --` → an attempt to drop the table. Modern drivers usually forbid “multiple statements” by default, but old drivers / misconfiguration can still get hit. An attacker can also use `UNION` to dump the database, read files, or even execute OS commands under certain configurations — the attack surface is enormous, which is why SQL injection has remained extremely dangerous for decades.

Examples of special meaning in SQL: single quotes delimit strings, semicolons separate statements, `--` starts a line comment, and keywords such as `OR`/`DROP`.

#### 3.2 Mitigation 1: parameterized queries / prepared statements (preferred)

Do not concatenate. Send the **query template** and the **runtime data** to the database separately, for example with placeholders `$1` / `?`, passing the user input at execution time.

The database treats the slot contents **purely as data (a string)**; a malicious quote can no longer “close” the statement — the whole attack payload is just a garbage email address that matches no rows and cannot rewrite the command.

ORMs parameterize by default; when you hand-write SQL, drivers also encourage parameterization. **The only common failure**: deliberately concatenating a raw string.

The validation layer should have stopped a non-email format in the first place; even if validation is weak, parameterization remains the last line of defense.

#### 3.3 Mitigation 2: least privilege for the DB account

The account the application uses to connect to the DB should mostly have only **DML** (SELECT/INSERT/UPDATE/DELETE); do not hand out arbitrary **DDL** (DROP/ALTER TABLE) privileges — even if injection succeeds, dropping a table outright becomes hard.

#### 3.4 NoSQL is not immune

MongoDB and the like use JSON-like query objects; if user-supplied JSON is used **directly** as the query, an attacker can inject operators such as `$ne` / `$gt` / `$exists`. Here too, “the structure is controlled by the user”. (The course quips: if you have already picked the wrong data model, security is often not the only worry — but stay alert regardless.)

---

### 4. Command injection

The target switches from the DB to the **operating system**.

Example: a user uploads an image, the backend calls a CLI such as `ffmpeg`, and the **user-supplied output filename** is concatenated into a shell command:

```text
ffmpeg ... -o <user input>
```

If the input is `; rm -rf /`, or pipes, `&` background jobs, and so on → whatever follows the semicolon becomes a new command, with consequences ranging from deleting the root directory to planting malware. Different shells (bash/zsh/fish) have different special characters, and a skilled attacker will study how to escape them.

**The fix (isomorphic to SQL parameterization)**: use the API the language provides, **pass the command and the arguments separately**, hand the arguments straight to the process, and **never route them through the shell interpreter**. That way the user string is just argv data, not code.

---

### 5. Authentication security and password storage

#### 5.1 Buy an auth service if you can (practical advice)

Production-grade authentication goes far beyond “JWT validation + cookies”: stateful sessions, multi-device revocation, OAuth social login, merging an email-password account with a Google login, permission models… Doing it yourself takes weeks and tends to cut corners on security or UX. Vendors like Clerk have dedicated security teams. When the budget allows, prefer the hosted option; consider building your own only once the user base is enormous and the bills get too high. Even with a hosted service, you still need to understand the principles and integrate securely.

#### 5.2 The evolution of password storage

| Approach | Problems |
|------|------|
| **Plaintext** | One breach of the DB leaks everything; employees/DBAs can see it; users commonly reuse passwords across sites → credential stuffing account takeover |
| **Fast hash only (MD5/SHA256)** | Irreversible, but **rainbow tables** match common passwords; GPUs compute enormous numbers of hashes per second → **offline brute force** remains feasible |
| **Hash + per-user random salt (Salt)** | The salt must be cryptographically secure random; the same password hashes differently → rainbow tables stop working |
| **Slow hash + cost factor (bcrypt / scrypt / Argon2id)** | Deliberately slow to compute; a few tens to a few hundred extra ms per legitimate login is acceptable; the attacker drops from “billions/second” to “a few/second” → cracking goes from days to centuries |

Industry practice: **bcrypt** has long been the default; newer standards lean toward **Argon2id**. Do not store passwords with MD5/SHA256 (they suit file integrity and similar uses).

At login: fetch the salt and hash → run the same slow hash on the input → compare.

Recommended reading direction: guides along the lines of the Lucia Auth documentation on secure authentication practice (mentioned in the course; the library itself has pivoted to guidance).

#### 5.3 Sessions

After a successful login the server usually:

1. Generates a cryptographically secure random **Session ID** on the order of **128–256 bit** (unguessable, otherwise session hijacking)
2. Stores the session (Redis or the main DB) plus metadata: userId, creation time, expiry, IP, User-Agent, and so on
3. Puts the Session ID into a **Cookie**, which subsequent requests automatically carry back → the server looks it up to identify the user

#### 5.4 Key cookie flags

| Flag | What it does |
|------|------|
| **HttpOnly** | JS cannot read the cookie → mitigates XSS stealing the session/JWT |
| **Secure** | Sent only over HTTPS → stops cookies being stolen in plaintext on public Wi-Fi / by a man-in-the-middle |
| **SameSite** | `Strict` / `Lax` / `None` (`None` requires Secure). Restricts cookies on cross-site requests → greatly mitigates CSRF |

Sensitive credentials: **do not put them in localStorage** (any XSS can read them).

#### 5.5 JWT / stateless authentication

Structure: Header.Payload.Signature. The payload carries claims (`sub`, `iat`, custom ones like name/admin); it is signed with the server-side secret. Tampering with the payload makes signature verification fail.

Note: the payload is only **Base64**, **not encryption** → do not put sensitive information in it.

| Advantages | Drawbacks |
|------|------|
| The server need not store sessions; easy to scale horizontally | **Immediate revocation is hard** (if the DB leaks, kicking a stolen account off all devices in one click is difficult) |
| | Community mitigations: blacklists; **short-lived access + refresh tokens**; refresh tokens can be revoked server-side |

Storage: localStorage is easily hit by XSS; HttpOnly cookies are more robust — which brings you back to the cookie approach. The course's advice: **when you have no strong scaling requirements, prefer stateful sessions**; with multiple instances, **store sessions in Redis**. If you use JWT: short expiry, refresh tokens, HttpOnly cookies.

#### 5.6 Login rate limiting (multiple layers)

Without rate limiting → mass password trials every second (credential stuffing) or the service gets knocked over.

Auth endpoints should be **stricter**; business endpoints can be relatively loose. Recommended layers:

1. **Per IP**: e.g. 10 requests/minute (blocks simple scripts; shared egress IPs / proxy pools cause false positives or can be bypassed)
2. **Per account**: e.g. lock after 5 failures within 15 minutes (blocks IP rotation against a single account; does not stop “one password sprayed across many accounts”)
3. **Global**: a system-wide cap on failed logins → trigger alerts, block IPs, add CAPTCHAs, and so on

Goals: stop credential stuffing from succeeding + stop traffic from overwhelming the system.

---

### 6. Authorization vulnerabilities: passing login ≠ access to all data

**Authentication** = who you are (which row in users).  
**Authorization** = what you are allowed to do.

A common false sense of security: the route layer passes `requireAuth` plus coarse-grained roles/permissions → the service layer queries the DB directly by `id=5`, **without checking whether that object belongs to the current user** → change the ID and read someone else's bills/invoices.

#### 6.1 BOLA (Broken Object Level Authorization)

Object-level authorization is missing. The fix: add an ownership condition at the **actual point of access** (repository/query), for example:

```sql
WHERE id = $1 AND user_id = $contextUserId
```

Do it for SELECT/UPDATE/DELETE/INSERT — wherever an object is touched.

**403 vs 404**: fetching the object first, then judging ownership and returning **403**, confirms to the attacker that “this ID exists” → convenient for enumeration followed by social engineering. Better: one “id + ownership” query returns no row → always **404**, making “does not exist” and “exists but not yours” indistinguishable.

#### 6.2 BFLA (Broken Function Level Authorization)

Function level: e.g. `/admin/invoices` relies only on “keeping the URL secret” — **security through obscurity**. Any logged-in user who guesses the URL can pull the invoices of the whole site. The fix: the server must enforce **admin/role/permission** checks; hiding links is not enough.

Other practices: test authorization scenarios automatically (to prevent regressions); write **audit logs** for sensitive admin endpoints and authorization failures, and alert on probing behavior.

---

### 7. XSS (cross-site scripting)

The attacker manages to execute their JS **in the victim's browser, in your site's context** → they can read sensitive data on the page, call APIs impersonating the user, steal non-HttpOnly credentials, redirect to phishing pages, and tamper with the page.

**Stored XSS example**: a comment's Markdown→HTML conversion is stored in the database unsanitized and injected into the DOM via `innerHTML`; a malicious `<script>` is executed by every viewer. The name of React's `dangerouslySetInnerHTML` is itself a warning.

The types also include Reflected XSS and DOM-based XSS. The root cause remains: **user content is treated as code in an HTML/JS context**.

Defenses:

1. **Sanitize/escape (first and foremost)**: process user HTML before storing and before output
2. **CSP (Content-Security-Policy)**: restrict script origins, forbid inline scripts, and so on — this is the **last layer of defense in depth**, not a replacement for sanitization
3. Use HttpOnly for sessions, lowering the value of what XSS can steal

---

### 8. CSRF (cross-site request forgery) — briefly

It exploits the browser's habit of **attaching cookies automatically**: after a user logs into bank.com and then visits evil.com, the malicious page sends requests to bank.com with the cookie attached.

The course's view: on a modern stack with **SameSite=Lax/Strict** (browsers mostly default to Lax now) plus sensible CORS, CSRF risk drops sharply; legacy systems still deserve attention. Classic measures such as CSRF tokens remain available.

---

### 9. Security misconfigurations and other issues

- **Secrets committed to Git**: even after deleting the file, the history still has it → **rotate immediately**; keep secrets in env / Vault / Parameter Store
- **Debug logging in production**: stack traces, SQL, and sensitive fields end up in production logs; once logs leak, it amounts to handing over the blueprints. Use info or another appropriate level in production
- **Security response headers**: CSP, `X-Frame-Options` (against iframe clickjacking), and so on; modern frameworks often ship one-line security middleware

---

### 10. Defense in depth and security design principles (tying it together)

Every vulnerability is about **boundaries**: data crossing systems, privilege levels, languages, markup languages. Each time data crosses a boundary, ask three questions:

1. Where does the data cross the boundary?
2. What assumptions am I making about the data?
3. What happens if the assumption is wrong?

**No single layer of defense is perfect** → layer them:

1. **Input validation** (as early and as strict as possible at the entrance)
2. **Parameterized operations** (DB / OS / files)
3. **Authorization at the point of access** (object level)
4. **Security headers and policies** (CSP, CORS, cookie flags) — shrink the blast radius after a breach
5. **Monitoring and audit logs** — alert on suspicious access

The principles map to the roadmap: **least privilege, defense in depth, fail secure, separation of duties, Security by Design**.

Further learning (recommended by the course):

- **PortSwigger Web Security Academy** (free labs)
- **OWASP Top 10** and the **OWASP Cheat Sheets** (topics such as authentication and sessions)

---

## Checklist

- [ ] All user input: validate + sanitize; never treat it as code across a boundary
- [ ] Parameterize SQL/NoSQL; no concatenated queries; least privilege for the DB account
- [ ] Calling the OS/CLIs: command and arguments separated, no shell concatenation
- [ ] Passwords: salt + Argon2id/bcrypt; no plaintext, no fast hashes
- [ ] Cookies: HttpOnly + Secure + SameSite; be careful with localStorage
- [ ] Multi-layer login rate limiting; strict authorization on admin endpoints (anti-BFLA)
- [ ] Object access carries an ownership condition (anti-BOLA); authorization failures must not leak 403s for enumeration
- [ ] XSS: sanitization first, CSP as backup
- [ ] No secrets in the repository; correct log levels in production; security header middleware enabled
- [ ] Sensitive operations and authorization failures are audited

## Common pitfalls

1. “We use an ORM, so there is no injection” — raw SQL / wrong APIs are still possible.
2. “NoSQL has no SQL injection” — operator injection exists.
3. Passwords stored with SHA256 + no salt / fast hash → GPUs crack right through.
4. JWT in localStorage; or an overly long expiry that cannot be revoked.
5. Authorization only at the gateway; the data layer does not filter by user_id.
6. Relying on a hidden `/admin` URL for “secrecy”.
7. A secret once committed to Git: deleting the file but never rotating it.
8. Debug in production: SQL and stack traces become intelligence.

## Relation to neighboring lessons

- **Before**: lesson 8 on authentication and authorization basics; lesson 9 on validation and sanitization; lesson 17 on secrets and configuration; lesson 18 on security/audit logging.
- **After**: lesson 21 on performance optimization, which must not come at the cost of turning off security checks; lesson 25 on testing, which should cover authorization regressions; lesson 26 on the twelve-factor methodology, which emphasizes configuration and secrets; lesson 29 on DevOps, which touches secret injection and security baselines.

## References and sources

- Source subtitles: `待整理的后端开发课程/20.md` (full text: injection, parameterization, command injection, passwords, sessions/JWT, rate limiting, BOLA/BFLA, XSS/CSRF, misconfiguration, defense in depth, OWASP/PortSwigger)
- Roadmap: SQL/XSS/CSRF, least privilege, defense in depth, validation, rate limiting, CSP, monitoring
