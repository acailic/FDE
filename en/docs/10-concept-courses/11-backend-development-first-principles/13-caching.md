<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/13-缓存Caching.md sha256:a28efe72af15c32eb967ddd3983307384acc4140e462720f3449cbb1819478cc -->
# 13. Caching

## One-sentence intuition

Caching = putting "a subset of the hot data" somewhere "faster and cheaper to reach", avoiding repeated heavy computation or repeated hits on slow storage — trading memory for latency, and trading expiration and eviction for freshness that stays correct.

## Questions this lesson answers

- What is caching actually optimizing: time, compute, or both?
- Which layer does each of client / server / database / CDN / DNS / CPU L1·L2 belong to?
- How do you choose among Cache-Aside, Write-Through, Write-Behind, and Read-Through?
- Which facet of "memory can't fit everything" and "data going stale" do LRU / LFU / TTL each solve?
- Why is invalidation hard? How is Redis used in day-to-day backend work?

---

## Core concepts in detail

### 1. Definition: one plain-language sentence + one technical sentence

**Plain language**: reduce the **time** and **effort** needed to complete some piece of work.

**Technical**: based on access frequency, recency, the probability of being needed again and so on, place **a subset of the primary data** in a location that is **faster to access and cheaper to reach**.

Caching is one of the core levers of high-performance systems — especially where latency is counted in milliseconds or even microseconds.

### 2. Three intuition examples: when do you reach for a cache?

#### Google Search

Ranking the index and sorting massive numbers of web pages is extremely expensive. A query like "today's weather" gets searched millions of times a day — recomputing it in full every time would blow up latency and load.

The approach: a distributed **in-memory cache** stores query results; check the cache first:

- **Cache hit**: return directly  
- **Cache miss**: run the full computation → write to the cache → return  

#### Netflix + CDN

A movie exists in multiple resolutions (1080p/720p…), and users worldwide want low buffering. The origin servers sit in one region; **edge** nodes around the world cache a **subset** of the content (decided by regional popularity / ML) and serve playback from nearby.

Key point: **you cannot cram the entire catalog into every edge** — caches are expensive and small; you cache "what this region is most likely to watch".

#### Twitter/X trending topics

Analyzing tweets worldwide in real time is extremely expensive. Trending topics don't shift drastically every second → compute them once every few minutes, put the results into an **in-memory store like Redis**, and let read requests feed on the cache.

#### The pattern, summarized

Two high-frequency triggers for caching:

1. **Expensive computation** (repeating it costs a lot)  
2. **Heavy data movement** (transferring large amounts of data over and over)  

### 3. The three cache layers backend work sees most

The course roughly divides everyday caches into:

| Layer | Examples | What you're doing |
|------|------|------------|
| **Network** | CDN, DNS caches | Fewer cross-ocean trips, fewer repeated resolutions |
| **Hardware** | CPU L1/L2/L3, RAM | Understanding "why memory is fast" |
| **Software** | Redis, Memcached, in-app maps | Caches your business code reads and writes directly |

Software caches still rest on hardware (RAM); they're called "software" because you interact through libraries/protocols.

### 4. The network layer: CDN and DNS

#### CDN (Content Delivery Network)

- Content is cached on edge nodes (Edge / PoP) **geographically close to users**  
- **PoP (Point of Presence)** = a handful of edge data centers in a region  
- Flow intuition: browser → CDN DNS routes the request to the nearest PoP → the edge checks its local cache  
  - Hit: serve the content directly  
  - Miss: pull from the Origin → cache it → then return  
- **TTL (Time To Live)**: how long content is kept; once expired, the next request is forced back to the origin for a refresh  

Static assets (JS/CSS/images/videos) and edge networks like Vercel all belong to this class.

#### DNS caching

The resolution chain from domain name to IP is long (your machine → recursive resolver → root → TLD → authoritative server). **Multiple layers of caching** avoid "recursing all the way to the bottom" every time:

1. OS DNS cache  
2. Browser DNS cache  
3. Recursive-resolver caches at the ISP / public DNS (Google, Cloudflare)  
4. (Some) caching on the authoritative side too  

DNS is the textbook case of "caching rescuing performance".

### 5. The hardware layer: L1 / L2 / L3 and "why Redis is fast"

Next to the CPU sit several levels of cache:

- **L1**: smallest and fastest, private to each core  
- **L2**: a bit bigger and slower  
- **L3**: bigger still, often shared across cores  
- Beyond that: **RAM (main memory)** → **disk**  

Sequential array traversal is fast partly because hardware **prefetch** loads neighboring blocks into L1/L2.

**RAM (Random Access Memory)**:

- Accessed directly by address via electrical signals → nearly direction-independent, far faster than mechanical disk seeks  
- **Limited capacity and volatile (wiped on power loss)**  
- The speed is bought with "non-persistence + small capacity"  

**Redis / Memcached** and the like:

- The working set lives in **RAM** → reads and writes are extremely fast  
- Persistence relies on mechanisms like background flushes to disk / snapshots (a restarted process can recover from disk, but the hot path still goes through memory)  
- Form factor: **in-memory KV NoSQL** — simple key-value, without the strong schema of a relational database  

The cloud counterpart: managed in-memory caches like **AWS ElastiCache**.

### 6. Client-side vs server-side vs DB caching

Seen through "who holds the copy":

| Location | Examples | Characteristics |
|------|------|------|
| **Client** | Browser Cache-Control, local app storage, Service Worker | Closest to the user, zero server load; hard to invalidate uniformly, easily stale |
| **Server / middle tier** | Redis, in-process LRU, CDN | Shared across users; you control TTL/invalidation |
| **Database side** | Postgres shared_buffers, query result caches, materialized views | Transparent to the application; tuning is DBA territory; no substitute for business-level caching strategy |

When backend engineers say "add a cache" in daily work, they mostly mean **server-side Redis plus an explicit read/write policy**; client-side and DB-internal caches are worth knowing about, but their policies differ.

### 7. The four read/write policies (must-know)

The course focused on the first two; the other two are common variants of the same family — master them together.

#### Cache-Aside (lazy) — the course's "lazy cache"

```
Read: check cache → hit returns → miss reads DB → write to cache → return
Write: usually write the DB first, then delete the cache (or update it) — each team sets its own convention
```

- **Lazy**: filled only when someone actually requests it, no predictive warm-up  
- The most common, simple to implement  
- Risk: after a write, if you only update the DB and forget to delete the cache → **stale reads**  

#### Write-Through

```
Write: "write DB + write cache" complete together within the same request
Read: prefer reading the cache (usually already fresh data)
```

- The cache is almost always fresh  
- Every write pays a double-write cost → the write path slows down  

#### Write-Behind / Write-Back — not expanded on in the course, but common in production

```
Write: write the cache first and return immediately; flush to the DB asynchronously in batches
```

- Writes are extremely fast and can be coalesced  
- **High risk**: a crash can lose data not yet flushed; suits workloads that tolerate loss or have solid WAL/retry mechanisms  

#### Read-Through

```
Read: the application only talks to the cache; on miss, the cache layer itself loads from the DB and backfills
```

- Difference from Cache-Aside: **the loading logic lives inside the cache/library wrapper**, and the application gets thinner  
- Often paired with Write-Through as "the cache as the facade"  

| Policy | Reads | Writes | When it fits |
|------|----|----|----------|
| Cache-Aside | Application handles misses | Application handles invalidation | The default first choice |
| Write-Through | Cache stays fresh | Synchronous double-write | Strongly consistent reads, few writes |
| Write-Behind | Fast | Asynchronous flush to DB | Write throughput first, risk acceptable |
| Read-Through | Cache does the loading | Depends on the pairing | When you want loading logic pushed down |

### 8. Eviction and expiration: LRU / LFU / TTL

Memory cannot hold "the entire truth" — a cache is always a **subset**. When full, you must **evict**:

| Policy | Meaning | Intuition |
|------|------|------|
| **noeviction** | Writes error out when full | Generally, don't make this the default |
| **LRU** Least Recently Used | Kick out whatever went unaccessed longest | "Nobody has looked at it recently" |
| **LFU** Least Frequently Used | Kick out whatever was accessed the fewest times | "Almost nobody ever looks at it" |
| **TTL** | Keys expire automatically when their time is up | "After this window, stop trusting it" |

TTL is both an expiration policy and can take part in eviction decisions (e.g. evicting soon-to-expire keys first, implementation-dependent).

**Invalidation** is a famously hard problem:

- A user updates their profile → the corresponding cache key must be deleted/updated, or reads return the old profile  
- TTL is the "lazy safety net": worst case the entry expires naturally after N minutes  
- Active invalidation is more immediate, but key design must be clear (by userId, by query hash, etc.)  

Rule of thumb: **read-heavy, write-light, slowly changing** → a good fit for caching (product details, celebrity homepages, weather, trending topics).

### 9. L1 / L2 in application-land terms

Hardware has L1/L2; application people also speak of **multi-tier caching**:

| Tier | Common implementation | Characteristics |
|------|----------|------|
| **L1** | In-process (local maps, Caffeine, language-level LRU) | Fastest, no network; each instance holds its own copy → consistency is hard |
| **L2** | Redis / Memcached cluster | Shared across instances; one extra network hop |

The typical path: check L1 → on miss try L2 → on miss hit the DB. The CDN relative to the origin can likewise be seen as "an outer L".

### 10. The four essential Redis use cases on the backend

#### (1) DB query result caching

Heavy JOINs + aggregations hammered by dashboards — cache the result with a one-hour TTL; delete the key manually on the write path. Offloads the DB and cuts API latency. During e-commerce mega-sales, product details/prices are commonly cached.

#### (2) Session storage

After login, the session token lives in Redis: validating it per request is far faster than hitting the relational DB, and it offloads the DB too.

#### (3) External API response caching

Data like weather that doesn't change by the second: cache for 1 hour to avoid blowing through third-party quotas/bills.

#### (4) Rate-limit counters

Middleware reads `X-Forwarded-For` (or equivalent) → increments per IP + time window in Redis → over the limit returns **429 Too Many Requests**.  
Doing rate limiting with Postgres: one DB hit per request, and you lose on both latency and load — which is why rate limiting almost always uses an in-memory store.

### 11. How this connects to lesson 12

| Database (disk) | Cache (memory) |
|----------------|--------------|
| Large capacity, cheap, persistent | Small capacity, expensive, fast, volatile |
| Truth and constraints | Performance and experience |
| You can't "replace" the DB with a cache | You can't cram the whole DB into the cache |

---

## Checklist

- [ ] Can define caching in one sentence (subset + a faster location)  
- [ ] Can tell Hit / Miss apart  
- [ ] Can give one example per layer: CDN, DNS, Redis, CPU L1/L2  
- [ ] Can sketch the read/write flow of Cache-Aside and Write-Through  
- [ ] Know the pros and cons of Write-Behind / Read-Through  
- [ ] Can explain LRU vs LFU vs TTL  
- [ ] Know why invalidation is hard, and the "delete key + TTL" one-two punch  
- [ ] Can describe the L1 (local) / L2 (Redis) multi-tier structure  
- [ ] Can list Redis's four backend uses (queries, sessions, external calls, rate limiting)  

## Common pitfalls

1. **Caching everything** → costs explode, and the hit rate may not even be high  
2. **Writing the DB without invalidating the cache** → stale data for a long time  
3. **No TTL and no eviction** → memory fills up; or noeviction fails writes outright  
4. **Treating the cache as the truth** → logic breaks after restarts/evictions; the application must be able to fall back to the source  
5. **Cache penetration**: deliberately querying non-existent keys to hammer the DB → needs null-value caching / Bloom filters etc. (advanced)  
6. **Hot keys**: a single key hammered flat → local L1 or key splitting  
7. **Rate-limit counters in a relational DB** → latency and connection pool both take a beating  
8. **TTL too long**: the business has changed but users still see old prices  

## Lessons before and after

| Direction | Content |
|------|------|
| **Before · Lesson 12, Databases** | The DB is truth and capacity; this lesson uses memory to speed up the "hot subset" |
| **After · Lesson 14, Queues** | Expensive computations can asynchronously warm the cache (e.g. computing trending topics on a schedule) |
| **After · Lesson 15, ES** | Search results can be cached too; but the index itself is another kind of "read-optimized structure" |
| **After · Lesson 16, Errors** | Redis going down calls for degradation (fall back to the DB / turn off non-critical features) — graceful degradation |

## References and sources

- Course subtitles: `待整理的后端开发课程/13.md` (Caching)  
- Policies the course names explicitly: Lazy/Cache-Aside, Write-Through; eviction: noeviction, LRU, LFU, TTL  
- Added to align with industry practice: Write-Behind, Read-Through, application-side L1/L2, client/server/DB cache layering  
