<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/22-扩展与性能续-水平扩展.md sha256:162baeeafbd4e1ae06ec75b15a79fc23628c0b48e950c47760d30413e1ce16a5 -->
# 22 · Scaling and performance continued: horizontal scaling

One-sentence intuition: the precondition for horizontal scaling's “add machines” is **statelessness** — no instance should ever exclusively own sessions, files, or a local database; state goes into Redis / object storage / managed databases that every instance can reach, and then load balancing, read replicas, CDNs, and async tasks lift throughput and perceived latency together.

## What this lesson sets out to solve

- After lesson 21 covered horizontal scaling, why does **statelessness** deserve its own discussion? How exactly do sessions and files stored on the local machine blow up?
- How does a **load balancer** pick instances? What do round robin, weighting, least connections, and health checks each solve?
- Horizontal scaling at the application layer is relatively easy — why is the **database** hard? What do read replicas, replication lag, and sharding each do?
- How do **CDNs / edge computing** fight geographic latency and DDoS? What belongs at the edge, and what must go back to origin?
- Which class of scaling problem do **async processing, microservices, and Serverless** each solve? When should you not adopt them?
- Taken together, what **mental models** should engineers take away from the two lessons (measure first, prefer simplicity, scale for the real problem)?

---

## Core concepts in detail

### 1. Statelessness: the key to horizontal scaling

Horizontal scaling = several **equally sized** machines running **the same code**, with traffic distributed across the instances. This only holds when instances **hold no exclusive data**.

- **Stateful**: one instance's memory/local disk holds sessions, files, or caches the others cannot see → requests landing on another instance return 401, 404, or bizarre errors.
- **Stateless**: delete/restart any instance and the remaining ones should behave no differently; anything that needs persistence lives in **external storage every instance can access**.

The course repeats: compared with vertical scaling (just add CPU/memory from a console), horizontal scaling must be **planned from the very start of the stack** — it affects code, infrastructure, and the whole chain.

#### Typical failures and the stateless way

| Scenario | Wrong way | Stateless way |
|------|----------|------------|
| Login sessions | Instance A keeps the session in process memory; the next request lands on B → 401 | Sessions are written to **Redis** or other shared storage, verifiable by every instance |
| File uploads | Instance A writes to its local SSD; the next read lands on C → not found | Uploads go to shared blob storage such as **S3 / R2 / self-hosted object storage** |
| Database | SQLite with the DB file on local disk | A centralized database such as **Postgres / RDS** |

Rule of thumb: when scaling horizontally, **no piece of information may live inside a single instance** — not in-memory structures, not local files, not a local database.

---

### 2. Load balancer (LB)

Without an LB, multiple instances are nearly unusable: clients do not know which machine to hit, and there is no single entry point making decisions.

**Basic shape**: user → Internet → **LB** → multiple instances; requests are forwarded by the LB and responses return to the client over the same HTTP connection. The key is “which algorithm picks the instance”.

#### Common algorithms

1. **Round Robin**  
   A → B → C → A…  
   Suits: requests of roughly equal cost and identical instance sizes. Simple and effective.

2. **Weighted Round Robin**  
   Bigger machines (e.g. 8GB/4 cores) get higher weights and receive more requests. Still blind to “how expensive is this particular request”.

3. **Least Connections**  
   Looks at the current **active connection count** (a connection counts as active while HTTP awaits a response) and gives new requests to the least busy instance.  
   Intuition: expensive requests (outbound API calls, big table writes, multi-index updates) hold connections for a long time → that machine takes on less new work; light requests finish quickly → once its connections drop back to zero it keeps accepting. Smarter than blind round robin.

4. **Weighted Least Connections**  
   Layer capacity weights on top of LC.

5. **Least response time / resource-based**  
   Favors instances that respond faster, or whose CPU/memory is more idle.

HTTP/2 and HTTP/3 differ in connection-reuse details, but the intuition of “in progress = connection busy” still holds.

#### Health checks

After an instance goes down, if round robin still hits it → some users get 502/503, a terrible experience.

The approach: the LB periodically (e.g. every second) sends a **lightweight probe** to each instance (commonly expecting **200**). On failure the instance is **removed** (blacklisted), and user traffic only hits healthy machines; probing continues, and the instance is added back once it recovers.

Health checks themselves should be extremely light and add no load.

---

### 3. Database scaling: the stateful component

Once the application layer externalizes its state, adding machines scales throughput near-linearly; the **database** remains hard to scale: data must stay consistent, and it cannot be freely copied several ways each taking writes, the way app servers can.

The industry's two common moves: **read replicas** and **sharding**.

#### 3.1 Read replicas

- **Primary**: the only write entry point (INSERT/UPDATE/DELETE).  
- **Replica**: serves reads only (SELECT); its data is copied from the primary.

Typical benefits:

1. **Offloading**: in SaaS, reads often account for 70%+; the primary drops from carrying 100% to mainly carrying writes (about 30%).  
2. **Lower latency**: replicas placed in regions near users (India, China, Japan, etc.), paired with same-region backends for close-by reads.

**The biggest cost: consistency and replication lag**

Physical distance cannot be eliminated: after a write to a US-East primary, an India replica may need ~200ms to catch up. In an SPA, “save succeeds → immediately GET again” hitting a lagging replica shows the old name — far more dangerous in payment/invoice scenarios.

Common mitigations (all trade-offs):

- For an entity just written, force reads to the **primary** for a short while;  
- Track average replication lag and have reads **wait until caught up** before returning;  
- Have the frontend deliberately delay its refresh (e.g. 300ms).

Managed databases (RDS, Cloud SQL, etc.) often offer regional replicas at the click of a button, with the vendor carrying the underlying consistency machinery; engineers still need to **understand the trade-offs** to configure them correctly in the console.

#### 3.2 Sharding / partitioning

Once a single table reaches billions of rows, even with indexes, queries and single-machine resources may not hold up. Sharding = **physically splitting** the data across multiple databases/instances by a **shard key**.

Example: an orders table split by **order date** — the first half of the year on instance 1, the second half on instance 2; or one shard per month. The backend computes “which shard holds the data” before sending SQL.

It relieves both at once:

- **Query latency** (fewer rows per shard);  
- **Throughput** (multiple instances taking requests in parallel).

Hard parts: choosing the right shard key, cross-shard queries/transactions, rebalancing — you must understand the concepts, and building it yourself fails easily.

#### 3.3 Practical advice and the distributed-DB trend

- **Do not casually build your own** replication, sharding, and backup machinery; unless you are going deep as a DBA.  
- In practice: pick Neon / PlanetScale / CockroachDB / Yugabyte / RDS etc., plug in a connection string; configure backup frequency, replica regions, and sharding strategy in the console.  
- New trend: managed **distributed databases** that handle sharding, replication, and distributed transactions for you — you still need to understand the concepts to configure and debug them.

---

### 4. CDN: fighting the speed of light and geographic distance

Light travels through fiber at about 200,000 km/s. A Tokyo ↔ US-East Virginia round trip is about 20,000 km → a **pure network RTT floor of about 100ms**; add routing, deserialization, DB, and outbound calls and you easily reach 500–800ms. A CDN caches content at **PoPs / edges** near the user, and RTT can drop from ~100ms to single-digit milliseconds.

**Benefits**:

1. **Latency**: static assets hit a nearby node.  
2. **Offloading origin**: traffic is spread across global nodes and the origin needs less scaling.  
3. **Security**: e.g. Cloudflare sitting in front of the origin can absorb/identify DDoS, avoiding “scaling horizontally into bankruptcy” or the whole site being knocked offline.

**Content commonly put on a CDN**: JS/CSS/HTML bundles, images, video, fonts; you can also cache **rarely changing APIs** (product catalogs and the like), paired with **purge / tag-based invalidation**.

---

### 5. Edge computing

A traditional CDN = almost no computing; it serves static assets by filename.  
**Edge computing** = running a bit of logic on the edge node before responding.

Classic use cases:

- **Auth up front**: an invalid session gets a 401 from the Tokyo edge in 2–3ms, with no wasted transpacific trip; the origin only receives legitimate traffic.  
- **Region/language customization**: returning content matched to the edge location and the browser language.

**You cannot move everything to the edge**: edges often run on ISP partner nodes with limited RAM/CPU (on the order of 1GB/1 core); Worker-style runtimes have further restrictions (file system, TCP, etc.). Example: Cloudflare Workers use V8 Isolates. The edge suits auth, routing, and light customization; it **cannot replace** a full origin.

The word “edge”: early on it meant CDN nodes at the network's edge; now “edge computing” specifically means running computation on those nodes — easy to confuse, watch the context.

---

### 6. Asynchronous processing: lowering perceived latency

Not every operation must show the user the final state of the world the instant they click.

Example: inviting a teammate → validation + writing the invites table takes ~100ms; calling the email API synchronously adds another 200–300ms → the user stares and waits for ~400ms. Instead: return 200 immediately after the DB write and drop the email task into a queue such as **Redis / RabbitMQ / Kafka**, where a **Worker** sends it asynchronously. Perceived latency goes from 400ms → ~100ms.

Typical tasks suited to async (users do not expect to see results the next millisecond):

- Sending email, in-app/push notifications;  
- Video transcoding, thumbnails, subtitles;  
- Large account deletions (deleting millions of rows across multiple tables can drag on for seconds to tens of seconds).

Workers can live in the same process as the API or be deployed separately so they scale horizontally on their own. Spotting “what can go to a queue” is a performance lever available early — no need to wait until you pass 10,000 users.

(Echoes lesson 14's background tasks.)

---

### 7. Microservices vs monolith

**Monolith**: one deployable unit — auth, orders, payments, notifications etc. in one repo and one process (horizontal scaling means many copies of that same process). Development, testing, refactoring, and deployment are all simple.

**Microservices**: split into several independently deployable services. The course stresses: it is primarily about **scaling the team/organization**, not a “silver bullet for performance”. A monolith can scale horizontally too.

| Motivation | Explanation |
|------|------|
| Deployment decoupling | On a large team, payments wants to ship while notifications are not ready → a monolith couples them together |
| Independent scaling | Payments is CPU-hungry, notifications are light → split apart, you can scale only payments |
| Technology stack | Markdown rendering wants the Node ecosystem, image processing wants Go/Rust → separate services |

**The cost**: in-process calls become **HTTP/gRPC network calls** (latency, timeouts, retries); debugging requires cross-service logs and **distributed tracing**; multiple databases bring consistency and replication lag.

**When it is worth it**: large teams (the course's scale: hundreds of developers or more), clear boundaries, explicit needs for independent scaling or heterogeneous technologies. When complexity outweighs the advantages, the default is **not** to adopt microservices.

---

### 8. Serverless

Traditional: **buy up front** a VM (fixed CPU/memory/disk) and manage the OS, processes, DNS yourself; you are either under-provisioned (collapse at peaks) or over-provisioned (paying for nothing). Autoscaling helps, but there remains:

- Booting the OS + pulling code can take seconds to minutes — too slow for a burst window;  
- The maximum instance count is hard to set;  
- It is **reactive** (e.g. scaling only after memory passes 70%), not predictive;  
- There is still a **minimum always-on cost**.

**Serverless**: you only deal with **functions + triggering events**; the platform spins up an execution environment when the request arrives and bills by actual execution time. Typical: API Gateway routing → function.

**Main pitfalls**:

1. **Cold starts**: the latency of the first invocation / first after idle; mitigations include warming, Firecracker, and V8 Isolates (Workers claims millisecond level), but fully matching an always-on server remains out of reach.  
2. **Execution time limits** (e.g. Lambda at about 15 minutes).  
3. **Statelessness**: long-lived connections, connection pools, WebSockets, etc. must be redesigned.

**Better suited**: occasional heavy jobs (transcoding, thumbnails), pipelines triggered by queues/uploads/DB changes.  
**Less suited**: extremely latency-sensitive paths (payments), long-lived connections, and strong dependence on a resident DB connection pool without a Serverless-friendly DB.

Serverless is one tool in the toolbox, not a universal replacement for servers.

---

### 9. Mental models from the two lessons combined

1. **The problem comes before the solution**: use observability (logs/metrics/tracing — Prometheus+Grafana or New Relic etc.) to measure the bottleneck first, then cache, index, scale.  
2. **Prefer simplicity**: an index beats a blind Redis; a large monolith scaled vertically/horizontally beats premature microservices/K8s; complexity is a cost.  
3. **Scale with headroom for the current size**: do not build for a million users on day one; let measurement drive growth.  
4. **Observability is the exception**: production-grade observability should exist from day one — do not wait until you pass 10,000 users.  
5. **Performance is a continuous mindset**: handle failures gracefully and diagnose quickly, rather than trying to predict everything.

---

## Backend rules and best practices (checklist)

- [ ] Before deciding to scale horizontally: are sessions, files, caches, and the DB all externalized and shared?  
- [ ] Does the LB algorithm match the traffic shape (uniform light requests vs mixed light and heavy)? Are health checks configured?  
- [ ] Read-heavy: evaluate read replicas; do read-right-after-write paths avoid replication lag?  
- [ ] Huge tables: is sharding really needed, or are indexes/archiving/managed distributed DBs enough?  
- [ ] Do static and quasi-static content go through a CDN? Is the origin left naked against DDoS?  
- [ ] Does the edge hold only light logic (auth/routing/localization), without pretending to be a full backend?  
- [ ] Are email sending, transcoding, large deletions, etc. offloaded to queues?  
- [ ] Microservices: is there a hard reason (large team / independent scaling / heterogeneous stack)? Have the networking and tracing costs been counted?  
- [ ] Serverless: are cold starts and time limits accepted? Does the workload match event-driven/occasional heavy jobs?  
- [ ] Before any optimization: do you already have measured numbers for latency/errors/bottlenecks?

---

## Common pitfalls and anti-patterns

1. Multiple instances still writing sessions/files to local memory or disk → intermittent 401/404.  
2. No LB, or a dead node still receiving round-robin traffic → some users see persistent 5xx.  
3. Read replicas enabled but “write then immediately read from the replica” → ghost stale data.  
4. Adopting sharding/microservices/K8s without measuring the bottleneck → premature optimization + an operations hell.  
5. Treating the edge as an all-powerful backend → hitting resource and runtime limits.  
6. Hard-waiting in the request's critical path on email/transcoding that could be async.  
7. Splitting into microservices to “look modern”, while a small team carries the distributed complexity.  
8. All-in Serverless while demanding bank-grade latency stability and long-lived connections.  
9. Autoscaling with no instance ceiling → one attack or big sale explodes the day's bill.  
10. Only copying big-tech blog-post solutions instead of measuring your own system's real bottlenecks.

---

## Relation to neighboring lessons

- **Before (lesson 21)**: latency percentiles, throughput, utilization, bottleneck measurement, caching, an introduction to vertical vs horizontal scaling; this lesson continues with the details of putting horizontal scaling in place.  
- **Before (lessons 13–14, 18)**: caching, queues, observability — this lesson ties them together again in the “scaling” context.  
- **After (lesson 23)**: concurrency and parallelism — how one machine handles multiple requests at once, complementing horizontal multi-machine scaling.  
- **After (lessons 24–25)**: object storage and large files — the full solution to this lesson's “files must be externalized”.  
- **After (lessons 26, 29)**: the twelve-factor methodology and DevOps will run into statelessness, deployment, and scaling again.

---

## References and sources

- Original course subtitles: `待整理的后端开发课程/22.md`
