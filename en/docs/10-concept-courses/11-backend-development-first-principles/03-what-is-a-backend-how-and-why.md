<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/03-什么是后端如何工作为何需要.md sha256:890ad15c10d50ae1155cebd6448fe2cdffe9e9a419aeabc2d765f527d905314f -->
# 03 · What a backend is, how it works, and why we need one

One-line intuition: a backend is a server listening for requests on an open port and serving data/content to clients; a request passes through DNS → public IP → firewall → reverse proxy → application process; we need one because **centralizing data, persisting it and orchestrating actions** requires a machine that "owns the global state" — the browser sandbox cannot be a real backend.

## What problem this lesson solves

- Give the **traditional definition** of a backend and add the full picture of "how a request physically hops its way to the application".
- Use Instagram's "you like a post → a friend gets notified" to explain why backends exist.
- Contrast it with how the front end works and answer "why not put everything (including the database connection) in the front end?" — four hard limits: security, CORS, database connections, computing power.

## Core concepts explained

### What is a backend

Traditional definition: a computer listening for requests on some **open port**, for example:

- HTTP
- WebSocket
- gRPC
- or other protocols

Common ports: `80` (HTTP), `443` (HTTPS), reachable from the internet. A client or another front end connects to it and **sends or receives data** depending on the request type.

Why it's called a **server**: it **serves** content, for example:

- Static files: images, JS, HTML
- Dynamic data: JSON and more
- And it receives data uploaded by clients

That is a fair definition, but the course asks you to also see **how the components cooperate along the physical path**.

### How a request reaches the backend — the complete hops

Demo scenario: the backend is deployed on **AWS EC2**; the browser visits a subdomain (say, `backend-demo...`) and the Network panel shows the request/response.

#### Hop 1: the domain name and DNS

- The browser first sees a **domain / subdomain**.
- DNS resolves it with different record types:
  - **A records**: point to an IP
  - **CNAME**: points to another domain/subdomain
- Example: the A record for the subdomain `backend-demo` points to a public IP — the one from the EC2 instance.

#### Hop 2: the firewall (security group) before the cloud host

- Traffic reaches AWS's firewall (security group) before it gets to EC2.
- The security group decides **which ports are open to the public internet**.
- Typical: SSH (for ops logins), **80 HTTP**, **443 HTTPS**.
- If 80/443 aren't allowed through, the request is stopped at the firewall and **never reaches the application**.

#### Hop 3: the reverse proxy (Nginx and the like)

- A reverse proxy is a server that **sits in front of the other servers**, centralizing redirects and configuration so every application doesn't have to change its own config.
- Common configuration points:
  - Listen on 80 and redirect to 443 (HTTPS); automatic certificates via **Certbot** and the like (the demo details can wait).
  - `server_name` binds the subdomain; traffic for that domain is **forwarded to the application port on the same machine** (say, Node on `localhost:3001`).

#### Hop 4: process management and the actual application

- Processes are managed with **pm2** and the like: the front-end and back-end processes can run side by side on the same instance.
- Inside the instance, `curl localhost:3001/users` returns the same data as from the public internet — showing that as far as the instance is concerned the application runs locally, and it is exposed externally through Nginx plus the domain.

#### Path summary

```mermaid
sequenceDiagram
  participant B as Browser
  participant DNS as DNS
  participant FW as Firewall/security group
  participant NG as Nginx reverse proxy
  participant APP as Application localhost:3001

  B->>DNS: resolve the subdomain
  DNS-->>B: return the EC2 public IP
  B->>FW: hit 80/443
  FW->>NG: let through into the instance
  NG->>APP: forward by server_name
  APP-->>NG: respond with JSON etc.
  NG-->>B: return to the client
```

In words: **browser → DNS → AWS (through the firewall) → EC2 → Nginx → the application port on localhost**.

In local development, the response you see at `localhost:3000/users` is essentially the same as production's "traffic landing on the machine's port" — only the public-internet and DNS hops are missing.

### Why we need backends

#### The like-and-notify example

You like a post on Instagram → a friend receives a notification. What happens in between?

1. The app sends a request to the server.
2. The server parses out who made the like (the user ID).
3. It **persists** the like (usually written to the database).
4. It looks up the post's author and triggers the notification.
5. The friend's device receives the notification.

Key point: your app only cares about "your profile and who you follow"; your friend's device only receives "notifications addressed to them". But orchestrating these actions requires one **centralized machine** that holds the **state and data of all users**.

#### Condensed into one word: data

The backend's job compresses to:

- Fetching data
- Receiving data
- Persisting data
- And every other data-related action

### How the front end works (for contrast)

A Next.js front end demo on the same EC2 instance:

1. The browser first fetches the **HTML document**.
2. It then requests JS, CSS, fonts, images and more, each separately.
3. DNS / firewall / Nginx are similar, but traffic is forwarded to another port (say, `3000`).
4. Once the HTML arrives: CSS paints the styling; JS **hydrates** the event listeners — only then do interactions like button clicks work.

### Why backend logic can't live in the front end

| Dimension | Backend (server runtime) | Front end (browser runtime) |
|------|----------------------|----------------------|
| Where the code runs | The request reaches the server, is **processed on the server**, and the result comes back | The server sends you the code, which **executes in the browser on your machine** |
| Environment | Can access the file system, environment variables, native drivers and more | A **sandbox**: isolated from the OS, processes and file system |

The browser can only reach a limited set: the DOM, some Browser APIs (localStorage, cookies), and external APIs that comply with its policies.

#### Reason 1: security

- The browser restricts things on purpose, and strictly.
- A backend often needs to write logs, read environment variables, access the file system — the browser forbids all of that.
- The browser pulls code from remote machines and executes it on the user's machine; without isolation, a malicious page could read local files and ship them out — hence the sandbox and the policies.

#### Reason 2: calling external APIs is restricted (a preview of CORS)

- **CORS (Cross-Origin Resource Sharing)**: the browser's security policy that restricts a page's JS from freely calling APIs "from a different origin than the current page".
- Same-origin calls are allowed by default; cross-origin calls need the right HTTP headers from the server (covered in detail in the later HTTP lesson).
- A backend constantly connects to many third-party services; on the browser side "needing CORS everywhere" is a real handicap, and you don't control every external API.

#### Reason 3: databases

- Servers have native drivers (such as `pg` for Postgres, the MongoDB driver) that efficiently handle sockets, binary data and **persistent connections**.
- The backend uses a **connection pool**: connections are reused instead of being opened and closed per request; otherwise high QPS would crush the database.
- Browsers are a poor fit for holding persistent connections to the DB; even if they could, **every user opening their own connections** would swamp the DB, and connection pooling and efficient querying would be hard.

#### Reason 4: computing power

- Front-end devices come in all shapes: phones, old computers, even single-core machines with tiny memory.
- Heavy business logic on the client means jank and crashes.
- A centralized backend can add CPU/memory as needed and carries the load uniformly.

Conclusion: squeezing backend logic into the front end — even when it is barely technically feasible — is usually a bad idea.

## Backend rules and best practices (checklist)

- [ ] Memorize the request chain: DNS → IP → firewall ports → reverse proxy → application process.
- [ ] In production, make sure **80/443** (plus whatever ops needs) are opened correctly, and understand that the security group is the first gate.
- [ ] Terminate TLS and route by domain with a reverse proxy instead of exposing every Node/Go process raw to the internet (standard practice).
- [ ] The core reason a backend exists is **centralized data and state**, not "one more place that writes JSON".
- [ ] Never assume "the front end can connect to the database too, so we don't need a backend" — security, connection pooling, CORS and computing power will all prove you wrong.
- [ ] Local `localhost` debugging and production's "traffic landing on the machine's port" are the same shape; the difference is the public-internet hops.

## Common pitfalls and anti-patterns

- **Knowing only "backend = writing APIs"**: without DNS/firewalls/reverse proxies, troubleshooting stops at blaming the application code.
- **Security group doesn't allow 80/443**: the app "is clearly running" but everything from the internet is down.
- **Shipping business secrets and DB credentials inside the front-end bundle**: the same as publishing them to every visitor.
- **Every browser connecting straight to the database**: connection counts and security both blow up.
- **Ignoring same-origin/CORS**: when front end and back end deploy on separate ports or domains, "works locally, errors in the browser" — and the framework gets blamed.

## Relation to the previous and next lessons

- **Previous lesson (02)**: the learning path and expectations; this lesson starts building a real feel for "what a backend is".
- **Next lesson (04)**: why learn the backend from first principles — the concrete benefits for debugging, crossing languages, choosing tools and employability.
- **Later (05 HTTP)**: CORS headers, messages, status codes and more in depth — this lesson only previews CORS.

## References and sources

- Original course subtitles: `待整理的后端开发课程/3.   Skip navigation Sriniously     Create   Avatar image 3. What is a Backend, how do they work and why do we need them?.md`
