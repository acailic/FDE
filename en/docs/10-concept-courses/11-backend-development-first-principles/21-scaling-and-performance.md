<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/21-扩展与性能.md sha256:637ed841b0222eea0bf4997b233abb2a14a65e0949a4f9092c318fb994b6d44b -->
# 21. Scaling & Performance

## One-sentence intuition

When users say “slow” they almost always mean latency; averages will fool you — look at P50/P90/P99, measure to find the bottleneck first, then talk about caching, indexes, and scaling; a system cannot run at 100% utilization and still be expected to stay stable.

## Questions this lesson answers

- How do you define “fast” with numbers? Why are averages nearly useless in performance contexts?
- How do you read P50 / P90 / P99? Why do engineers grind on tail latency?
- How do throughput and latency interact? Why does the utilization curve worsen exponentially?
- Why does “add a cache / add machines first” so often waste a whole week?
- What are the key points of N+1, index costs, connection pools, cache invalidation, and vertical vs horizontal scaling?

---

## Core concepts in detail

### 1. Latency: the “slowness” users actually feel

User clicks a button → browser sends the request → the service processes it (often querying the DB, calling external APIs) → JSON comes back → rendering. The total time of that whole stretch is **latency**. When people say “your app is so slow”, they mean latency — whether or not they know the word.

#### 1.1 Latency is not a single number

Same endpoint: one request 50ms (cache hit / machine idle), another 200ms (DB query / the machine already has 50 concurrent requests). Real traffic cannot be precisely predicted on a whiteboard.

If you only report the average: `(50+200)/2 = 125ms` — **it conveys almost nothing about the distribution**. In performance contexts, the average is often **misleading or even useless**; variance is what matters.

#### 1.2 Why averages are dangerous (an extreme example)

1000 requests averaging 100ms could actually be: 99% &lt; 50ms while 1% takes **5 seconds**. That 1% is real, suffering users. Scaled up to 1 million requests per day → **10,000 of them** wait 5 seconds; the average can still “look fine”, while the tail-end hell stays invisible.

#### 1.3 Percentiles: P50 / P90 / P99

| Metric | How to read it (the intuition the course stresses) |
|------|------------------------|
| **P50** | The latency magnitude half of users experience (the median feel) |
| **P90** | About **10%** of users hit this latency (100−90) |
| **P99** | About **1%** of users hit this latency; equivalently, 99% of users are faster |

Backends usually watch **P95/P99**: the tail often corresponds to the most complex business paths (payments, heavy queries, external services, waiting on webhooks). These users are often **high-value customers** (people placing orders vs people just browsing). P50/P90/P99 will come up again and again in performance/scaling discussions — learn the jargon first.

---

### 2. Throughput

- **Latency**: how long a single request takes from send to response  
- **Throughput**: how many requests can be handled per unit of time (RPS / RPM)

They are related but counterintuitive: at low load latency looks lovely (e.g. 10 RPS → 150ms); push to 1000 RPS and latency may spike to 2s. To answer “can we survive Black Friday / an email blast / getting on a podcast”, you must look at throughput and latency **at the same time**.

As load rises: latency degrades slowly at first, then past some point **degrades sharply** — related to utilization in the next section.

---

### 3. Utilization and the latency curve

**Utilization** = the fraction of system capacity currently in use. 0% is idle; 100% is saturated and on the verge of collapse.

#### The ice cream shop / highway analogy

- **Low utilization**: nobody in the shop → you get your order immediately (low latency)
- **High utilization**: the clerk still takes 2 minutes per ice cream, but you wait in a long line (the service rate is unchanged; **queuing** makes the perceived latency explode)
- **Highway at 50%**: free flow; **80%** changing lanes gets hard; **90%** alternating between moving and jammed; **100%** completely locked up

Backends are the same: CPU/memory utilization rises → requests queue up → waits grow. Intuition says latency rises **linearly** with utilization; in reality, near saturation it usually **worsens exponentially**.

#### Lessons for production

- **You cannot** expect stable behavior at 100% utilization  
- You need **headroom**: production commonly runs at **around 60–80%**, keeping ~20% to absorb traffic spikes  
- Real traffic is **bursty**, not a metronome: averaging 40%, one burst can saturate you instantly — with no buffer, you collapse

---

### 4. Bottlenecks: measure first, don't guess

“The system is slow” = some specific component somewhere is dragging things down. In practice, people often skip the diagnosis and apply the “standard answer” directly: add a cache, upgrade Postgres, add machines horizontally — sometimes you get lucky, but more often you **spend a week treating the wrong disease** while the real culprit remains.

#### A story from the course

`GET /products/:id` got slow → instinct blamed the database → a week spent adding Redis → still slow → then fine-grained timing revealed:

- DB ~10ms, cache ~5ms  
- The real killer: synchronously writing remote logs (Elasticsearch etc.) **blocking** the whole request for ~**500ms**

Other common “thought it was the DB” cases are really: JSON/XML serialization, **large response bodies causing network transfer time**, and so on.

**The rule: never guess, always measure. (Measure first, then optimize.)**

---

### 5. Profiling and distributed tracing

#### Profiling

Sampling at runtime: which functions eat the time. The output can be shown as a **flame graph**: width = more time consumed, stacks piled upward. The first time you look at one you are often surprised: **the bottleneck is not in the business logic you assumed**, but in JSON serialization or an external API call inside a loop.

Limitation: CPU profilers are insensitive to **I/O-bound** work (DB, files, external HTTP, queue waits); typical SaaS performance problems are mostly I/O — it is CPU-heavy work (images/ML) that really benefits from a profiler.

#### Distributed tracing

Timestamps along a request across components: how long entering the handler, querying the DB, calling external APIs each take. Example: business code 2ms, DB 800ms → go optimize the query. Part of observability (see lesson 18), and a sharp tool for locating latency.

---

### 6. Common database performance problems

It makes sense that the DB is often the bottleneck: disk-backed persistence, concurrent consistency, complex queries — but pick the low-hanging fruit first.

#### 6.1 The N+1 query problem

The pattern: query N rows first, then in a loop query the related data once more for each → **1+N** queries.

A frontend analogy: a list of 20 blog posts plus 20 loop iterations to fetch authors = 21 HTTP calls; 1000 posts → 1001 calls. Each query carries network, parsing, planning, and execution overhead; even at 5ms each, 1000 of them = 5s of spinner.

**The backend is the worst-hit area** (as far as the DB is concerned, the app is the “frontend”). ORM code looks like an ordinary `for` loop while hammering the DB with SQL behind the scenes:

```text
posts = db.select.posts...
for post in posts:
    author = db.select.author where id = post.author_id  # N times
```

The fix: batching / joins / the ORM's `select_related` / `prefetch_related` / `includes` / `join` and friends → e.g. **2 queries** (posts + authors), decoupled from the list length. During development, turn on the ORM SQL log and confirm there is no hidden N+1.

#### 6.2 Indexes

No index ≈ a library without a catalog: finding books by author means a **sequential / full table scan**. An index (commonly a **B-Tree**) keeps an ordered copy of column values plus pointers to rows, so `author_id` can be located directly.

On a million rows: a full scan might take seconds; with an index, tens to a hundred milliseconds (order-of-magnitude illustration).

**Indexes are not free:**

1. **They take space** (growing with the table)  
2. **Every INSERT/UPDATE/DELETE must maintain the indexes** → too many indexes significantly slow writes

Strategy:

- Primary keys usually already have an index (e.g. Postgres)  
- Obviously high-frequency conditions (e.g. `author_id`) can be added at table creation  
- For columns you are unsure about: confirm hot queries with monitoring/tracing before adding  
- **Avoid**: indexing every column  

Going deeper:

- **Composite index (user_id, created_at)**: order matters; it can serve “both columns” or “only the left prefix user_id”; usually it **cannot** serve only the right column `created_at`  
- **Covering index**: every column the query needs is in the index, so no trip back to the table; the index is larger, which is a trade-off  
- Use **`EXPLAIN ANALYZE`**: see whether it is a Seq Scan and which index is used; after adding an index, run it again and compare whether it became an Index Scan

#### 6.3 Connection pooling

Every new DB connection requires: TCP three-way handshake, authentication, encryption negotiation, session state, memory allocated on the DB side… expensive. If every request opens a connection and closes it → a latency tax + easily exhausting the Postgres connection limit (often in the hundreds) → the DB collapses at peak.

**Pooling**: keep a set of idle connections; borrow → query → return, reusing the connections.

| Type | Meaning | Risk |
|------|------|------|
| **In-app pool (Internal)** | A pool built into the driver | When scaling horizontally to many instances, instance count × pool size can **exceed the DB max_connections** (e.g. 3×150 &gt; 300) |
| **External pool (External)** | e.g. **PgBouncer** pooling centrally | Multiple instances share one pool limit; peaks are more controllable |

When production has autoscaling, an external pool is more often needed.

---

### 7. Caching and performance

After queries, indexes, and pools are all optimized and the DB is still slow → caching: put the results of expensive operations into Redis and friends; on a hit, they return in the tens of ms.

#### Invalidation — one of the two hard problems

The famous line: the two hard problems in programming are naming and cache invalidation. Once data changes, every layer — CDN/browser/reverse proxy/application cache — has to be aligned.

Two main strategies:

1. **Time-based (TTL)**: e.g. expire after 5–10 minutes; the difficulty is picking the “optimal TTL” (too short means a low hit rate, too long means stale data)  
2. **Event-based**: when updating a user profile, actively delete/invalidate the cache; accurate, but every write path must remember — miss one and you get stale reads

#### Local vs distributed vs tiered

- **Local cache** (in-process map): extremely fast (a few ms), but with multiple instances → **inconsistent**  
- **Distributed** (Redis/Memcached/Valkey): shared across instances, but adds one network hop (possibly tens of ms)  
- **Tiered**: the hottest data locally + Redis upstream

#### Patterns

| Pattern | Behavior | Trade-off |
|------|------|------|
| **Cache-Aside (lazy loading)** | Read: cache first, then DB, backfill; write: update DB and delete the cache | Most common, intuitive |
| **Write-Through** | On write, update DB and cache together | Fewer misses; slower writes |
| **Write-Behind** | Write to the cache and return immediately, flush to the DB asynchronously | Fast writes; DB failures cause inconsistency |

#### Cache Hit Rate

A 90% hit rate = 90% of requests never touch the DB. Too low (e.g. 20%) means the strategy/capacity/access patterns are wrong. What affects the hit rate: TTL, cache capacity, and whether you understand your users' access patterns.

---

### 8. Vertical scaling vs horizontal scaling

Traffic grows → one machine's resources are no longer enough → two basic routes:

#### Vertical scaling (scale up)

Move to a bigger machine: more CPU cores, RAM, disk/SSD, a faster network card.

- **Advantages**: the architecture barely changes; no code changes needed for distribution; simple to operate; sometimes “one big machine” is cheaper than “two half-size ones” and saves the cost of multi-machine coordination  
- **Drawbacks**: a **hardware ceiling**; a **single point of failure** (one machine down takes the whole site down); hard to do **multi-region** proximity access  

#### Horizontal scaling (scale out)

Add more mid-size instances serving together.

- **Advantages (in theory)**: throughput scales near-linearly; you can keep adding machines; when one dies, the others take over; multi-region + LB nearby routing cuts latency  
- **Drawbacks: complexity** — you need load balancing and its algorithms, session/state synchronization, conflict decisions during network partitions, how to remove a dead instance and drain its work back… distributed systems usually mean **trading one class of problems for another**, not eliminating problems  

The choice depends on which class of problem you would rather deal with.

---

### 9. Other performance practices (roadmap points)

- **Batch** large data operations to ease DB pressure  
- **Avoid leaks**: close file handles and DB connections; clean up after long-running tasks  
- **Reduce network overhead**: shrink payloads, compress  
- **Performance testing and profiling**  
- **Write clear, maintainable code first and avoid premature optimization**; modularity makes local optimization easier  
- Under overload, **degrade gracefully** instead of collapsing the whole site  
- **Offload** non-critical paths (sending email, writing logs) **to queues/background jobs**, reserving resources for the critical path (echoes lesson 18's synchronous logging trap)

---

## Checklist

- [ ] Look at P50/P90/P99, not just average latency  
- [ ] Understand how throughput and latency relate under load  
- [ ] Leave utilization headroom in production (around 60–80%) to absorb bursts  
- [ ] When things get slow, instrument/trace/flame-graph first, then change the architecture  
- [ ] Eliminate N+1; use EXPLAIN ANALYZE to guide indexing  
- [ ] Be restrained with indexes; understand composite index order and write amplification  
- [ ] Connection pools: in multi-instance scenarios, evaluate external pools like PgBouncer  
- [ ] Caching: be explicit about TTL/event invalidation and hit rate; choose patterns carefully  
- [ ] Scaling: fully understand vertical limits and single points of failure before going horizontal with an LB  
- [ ] Make non-critical I/O asynchronous; degrade under overload  

## Common pitfalls

1. The average latency “looks great” while P99 users are on the verge of quitting.  
2. Adding features while utilization is maxed out.  
3. Guessing it's the DB → blindly adding a cache; the real culprit is synchronous logging / large payloads.  
4. ORM queries in a loop causing N+1.  
5. Indexing every column → writes slow down.  
6. Per-instance internal pools × autoscaling = blowing past the DB max_connections.  
7. Adding a cache but never invalidating it → stale data.  
8. Premature micro-optimization turning the code unmaintainable.  

## Relation to neighboring lessons

- **Before**: lesson 14 on caching strategies; lesson 15 on offloading to queues; lesson 17 on configuration such as pool sizes; lesson 18 on metrics/traces — the tools for this lesson's “measuring”.  
- **After**: lesson 22 on concurrency/parallelism (I/O vs CPU); lesson 23 on large files and object storage; lesson 29 on horizontal/vertical scaling and deployment strategies, revisited from the DevOps perspective.

## References and sources

- Source subtitles: `待整理的后端开发课程/21.md` (latency and percentiles, throughput, the utilization curve, measurement, N+1, indexes, connection pools, caching, vertical/horizontal scaling, etc.)
- Roadmap: response time, resource utilization, bottlenecks, N+1, indexes, batching, leaks, compression, clarity before optimization, graceful degradation, background offloading
