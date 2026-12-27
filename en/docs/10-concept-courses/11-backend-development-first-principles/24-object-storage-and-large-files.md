<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/24-对象存储与大文件.md sha256:b6934ba5151b933b8d602e0bc5c734abbaef79af553d69ea3e7598d8f4588d2e -->
# 24 · Object storage and large files

One-sentence intuition: user files are **not** "just another JSON field" — don't stuff them onto the app server's local disk; use **object storage** in exchange for unlimited capacity and high durability, use **presigned URLs + a two-phase flow (pending→ready)** so the bytes never pass through your server, and only for small files consider streaming them through the backend.

## What this lesson addresses

- When product says "users need to upload avatars/videos", why does the intuition of "store on the local disk + record the path in the DB" always blow up in production?
- What are block storage / file storage / object storage each suited for? What does object storage give up, and what does it get in return?
- What exactly is an object? Why are "folders" an illusion? How should keys be designed?
- Metadata plane vs data plane, erasure coding, "11 nines", durability ≠ backup — what do these terms mean for backend work?
- How do files get into a bucket: **through the server** vs **presigned direct upload**? Why is presigned POST + policy recommended?
- After the browser uploads directly, how does the DB find out? How do you clean up half-finished uploads? What should you watch out for with CORS?

(Multipart uploads of large files, Range, download CDNs and other details are covered in lesson 25; this lesson lays the foundation of object storage and upload architecture.)

---

## Core concepts in detail

### 1. The product scenario and the naive approach

You already have auth, a DB, and Handler/Service/Repository. New requirement: users upload files (think avatars first).

**The naive intuition**:

1. The browser POSTs the file to you with **FormData**;  
2. You save it to the server's **local file system** (ext4 or the like);  
3. You write the path to the DB, and next time read the file back by that path.

In local development this often "seems to work". Production tears it apart at every step.

---

### 2. How the naive approach fails across the board

#### Problem 1: the disk is ephemeral

Containers / Kubernetes / most PaaS: the container restarts or redeploys → the local disk is wiped. A single OOM restart can make every user file on that instance evaporate.

Mounting a **Persistent Volume** eases the "ephemeral" part, but it does not stop the problems below.

#### Problem 2: horizontal scaling and statelessness

Three instances + an LB: the upload lands on instance 1's local disk; two minutes later the read request round-robins to instance 3 → **404**. The more instances you run, the lower the odds of hitting "the machine that has the file" (about 1/N).  
This breaks the core of horizontal scaling: **statelessness** — an instance should not hold state that other instances don't have. (Echoes lesson 22.)

#### Problem 3: disks can only grow vertically

For traffic you can add instances; for disks you can usually only make **the same disk bigger**, often with downtime and a hard ceiling. User files, meanwhile, are among the fastest-growing data there is (deletions far fewer than uploads) → a vertically grown disk hits the wall fast.

#### Problem 4: durability

A single disk fails → the only copy is gone.  
- **Availability**: can you access the data right now (wait a while, repair things, and it may come back);  
- **Durability**: whether the data still exists somewhere in the world.

A durability failure cannot be recovered by "waiting a bit longer". The industry answer is multi-copy engineering such as **replication** — not something your Todo app should shoulder on its own.

#### Problem 5: downloads through the server

A 50MB file over a user's 2Mbps mobile connection ≈ several minutes of downloading; the whole time, one goroutine / event-loop worker does nothing but **copy bytes slowly**. A server is not a CDN: expensive, slow, limited concurrent connections, and it eats I/O capacity that could be serving the API.

#### Problem 6: no transaction between the file and the DB row

- Write to disk first, DB write fails → **orphan file** (costs money, no way to reach it);  
- Write to DB first, disk write fails → **the DB has a path, the disk has no file** → 404/500.  

The two sides cannot commit atomically. The problem remains with object storage too, but the "record intent first, verify later, clean up in the background" pattern handles it much better.

**The wrong assumption**: a file is "a local asset owned by the application". In reality files have a completely different access pattern and cost curve, and need systems like **object storage**.

---

### 3. Three kinds of storage

| Type | Interface intuition | Characteristics | Typical uses |
|------|----------|------|----------|
| **Block storage** | Read/write fixed-size blocks by block number (e.g. 512B/4KB) | Extremely low latency (microseconds); **attached to one machine at a time** | The layer under Postgres/MySQL etc. (e.g. EBS) |
| **File storage** | POSIX: directories, paths, permissions, seek, locks, atomic rename | Feature-rich, but **hard to coordinate across machines** and hard to scale out infinitely | Traditional single-machine / limited sharing scenarios |
| **Object storage** | Minimal: **Put / Get / Delete / List** (by name) | Gives up in-place edits, real folders, locks, etc. in exchange for **near-unlimited horizontal scaling** and durability | User uploads, static assets, backups, etc. |

The philosophy of object storage: to scale to "planetary scale", the interface must be minimal, which eliminates an entire class of distributed coordination problems.

---

### 4. The trade-offs of object storage

**What you give up**:

- No in-place edits/appends; changing one byte in the middle of 1GB = download the whole object → edit it → re-upload to replace it;  
- No real directories;  
- No cheap rename (= copy to a new key + delete the old, billed by size);  
- No OS-style file locks;  
- Latency is **milliseconds to tens of milliseconds** (every call is HTTP over the network), not microseconds.

**What you get**:

- No mutable shared state → a huge class of distributed-systems problems disappears;  
- No directory tree to lock or rebalance;  
- Every operation is self-contained → any frontend node worldwide can serve it → **horizontal scaling with almost no upper bound**;  
- Near-unlimited capacity, no DIY disk expansion;  
- A durability promise (like the **11 nines** S3 advertises);  
- Any client that can speak HTTP connects directly (browsers, players, apps).

In distributed systems, "unlimited scale usually means giving up mutability first" — object storage is one of the cleanest examples.

---

### 5. What an object is

An object typically consists of:

1. **Key** (a string) — the complete identity;  
2. **Value** — the blob of bytes;  
3. **Metadata** — system-side (size, Last-Modified, Content-Type, ETag) plus optional **user metadata** (e.g. `uploaded-by=userId`);  
4. It lives in a **bucket**; bucket name + key usually must be globally unique on the platform.

It is more accurate to call it an **object** than a file — that keeps you from expecting a file system's full semantics.

#### "Folders" are an illusion

`uploads/2026/cat.png` in the console looks like two levels of folders, but it is really just **one key string**; `/` is only a character. With List + delimiter, the server does a **group-by** on the prefix "split at the delimiter" and fakes folders in `CommonPrefixes`.

Consequences:

- "Moving a folder" = copying and deleting thousands of objects one by one — slow and expensive;  
- True empty folders cannot exist (some people fake the UI with 0-byte objects whose key ends in `/`).

---

### 6. Three rules for key design

1. **Never use the user's original file name as the key**  
   - Collisions: two people upload `resume.pdf` → one PUT **silently overwrites** the other (PUT semantics are whole-object replacement);  
   - Path traversal: `../` and friends can escape the prefix you thought you had;  
   - Weird characters: emoji, RTL text, null bytes and the like blow up downstream systems.  
   → **Generate the key yourself** (random); store the original file name in the DB and/or user metadata, and use it only for display at download time.

2. **Put the high-entropy part first**  
   Indexes are usually partitioned by key prefix. If every key starts with `date/hour/...`, writes within the same hour all slam the same partition → **hot partitions**, 503 SlowDown.  
   → Put a UUID / hash prefix and the like at the front; `user/tenant/uuid` beats `2026/04/21/file`. At small scale you may get away without it, but the correct approach costs almost nothing.

3. **Let the key carry ownership (optional but practical)**  
   `tenantId/userId/objectId` → authorization can start as a string/prefix comparison, credentials can be narrowed to a given prefix, and you save a DB lookup.

---

### 7. Under the hood: data plane vs metadata plane

When you PUT 100MB: the request hits a stateless frontend node → auth (verify the signature) → it splits into two problems:

| | **Data plane** | **Metadata plane** |
|--|--------------------------|--------------------------------|
| Responsibility | Store the bytes and keep them alive | Remember "bucket+key → shard locations, size, ETag, type..." |
| Characteristics | Huge volume, relatively simple operations | Small volume, extremely many operations, must be **strongly consistent and very fast** |

Storing exabyte-scale data on disks is an old problem; maintaining a **strongly consistent ordered index** over a massive number of keys worldwide, with millisecond single lookups, is the hard engineering.

**Strong vs eventual consistency (intuition)**: strong = a read right after a successful write must see it; eventual = a read after a write may 404 briefly. S3 historically had eventual consistency for List/reads; since **2020-12** it offers strong **read-after-write** — old advice like "sleep/retry after upload" is obsolete.

#### Erasure coding and "11 nines"

Naive durability = three replicas ≈ 200% extra storage. Too expensive at scale.  
**Erasure coding (e.g. Reed-Solomon)**: for example 14 data shards + 6 parity shards → 20 shards spread across multiple failure domains; **any 14 shards** can restore the object. Overhead ≈ 1.43×, it tolerates more simultaneous failures — trading CPU for disk money.

"11 nines" ≈ with 10 million objects stored, statistically about 1 object lost every 10,000 years — it comes from shard math, not magic.

**Durability ≠ backup**:

- A disk fails: the system will save you;  
- You (or a bug, or stolen credentials) **delete the wrong prefix / overwrite**: the system carries out the deletion / stores the bad version **just as durably**.  

What you need: turn on **Versioning**; replicate important data **across accounts** to a second bucket (so that when credentials are stolen, the copies don't share the same fate).

#### The metadata plane and the ban on List

Think of the metadata as a giant distributed ordered KV store / B-Tree, partitioned by key range → which is also bound up with hot partitions and the difficulty of rename.  
**List** = a range scan over a distributed ordered index, far more expensive than a point lookup by key.

**Iron rule: do not List the bucket in the request path to answer "which files does this user have".**  
The DB is the index of "which files exist"; the bucket only stores bytes. Get/Head by key.

You can know an object's size instantly because the size lives in the metadata — no disk scan needed.

---

### 8. Conditional writes

For a long time: concurrent PUTs to the same key — whoever arrives last wins, and the loser **never knows**.  
In recent years S3 and others support conditional headers:

- **If-None-Match: \***: create only if the key does **not** exist; if it exists → **412 Precondition Failed** (guards against silent overwrites / duplicate-key bugs);  
- **If-Match: &lt;ETag&gt;**: replace only if the current content is still the version I read → optimistic concurrency / compare-and-swap.

This is a distributed coordination primitive, and it has spawned moves like "building a WAL on top of S3". Note: **S3-compatible** ≠ necessarily supports conditional writes (some vendors don't) — check the docs before go-live.

---

### 9. Two upload architectures

#### A. Through your server (acceptable for small files)

Browser → your API → you upload to the bucket. You can scan the file, compute hashes, reuse your existing auth middleware, and skip the CORS hassle. Fits avatars, small CSVs, documents within a few MB.

**The buffering trap**: reading the whole multipart body into memory by default → 100MB × 20 concurrent uploads = easily blows up container memory. Hard to reproduce locally (small files, fast network, plenty of RAM).

**The right way**:

- **Stream**: read chunks from the request body and hand them to the S3 SDK as you go; memory ≈ one buffer;  
- **Body size limit**: cut the request off when exceeded (to fend off a surprise 4GB upload).

Even with streaming you are still bound by LB idle timeouts, Nginx `client_max_body_size` (413), Serverless/API Gateway payload hard caps and more → **large files should not take this road**.

#### B. Presigned URLs (the recommended production default)

The bytes **never pass through** your server; the browser uploads straight into a private bucket.

**Presigned URL**: an ordinary URL + query parameters (algorithm, Access Key Id, time, expiry seconds, headers to override, HMAC signature, etc.). The server signs "method + bucket + key + expiry..." with its secret; the bucket side recomputes and compares. Change the key/method, or let it expire → 403. The secret key never reaches the browser, but the browser gains **short-lived, single-key, single-operation** capability.

#### The hole in presigned PUT: size

The signature usually covers method/bucket/key but **not how large the body is** → an "avatar URL" can be used to pour in 5GB.

**The fix: presigned POST + Policy**  
Sign a small JSON policy and return the URL + form fields. The policy can enforce:

- **content-length-range** (minimum to maximum, enforced on the storage side);  
- A Content-Type prefix such as `image/`;  
- The key must start with a given tenant/user prefix.  

Violate it → the storage refuses (e.g. entity too large), and the data never lands in the bucket.  
Client-side cautions: in FormData, **append the file field last**; do not hand-write the Content-Type — let the browser set the multipart boundary.

---

### 10. The two-phase flow: letting the DB know about the direct upload

When the browser uploads directly, the server never sees the bytes — how do you update "this user has this file"?

1. **Init**: the client asks to upload → the backend authorizes → **generate the key up front** → insert a **pending** row in the DB (record the expected size/type, etc.) → return the presigned POST (or URL).  
2. The browser uploads straight to the bucket.  
3. **Complete**: the client calls back with the upload id → the backend runs a **Head Object** against the bucket (lightweight metadata) to verify existence, size, type → the DB moves **pending → completed/ready**.

**Cleanup**: some uploads get abandoned (tab closed, network dropped, upload finished but complete never called). On the bucket you can set lifecycle deletion on the pending prefix; a background job scans expired pending rows and marks them expired — so the DB's and the bucket's two versions of the truth don't drift apart.

The DB = the source of truth for "which files exist"; the bucket = the source of truth for "the bytes".

---

### 11. CORS

The browser uploads to the bucket cross-origin → you must configure bucket CORS: allow the frontend Origin and PUT/POST, and **ExposeHeaders must include ETag** (the frontend needs to read the ETag when completing a multipart upload; see lesson 25 for details).  
curl/Postman succeeds while the browser fails → check CORS first.

---

## Backend rules and best practices (Checklist)

- [ ] User files go to object storage by default, not the app instance's local disk.  
- [ ] Keys are self-generated with the high-entropy part first; original names live in the DB; never use a user file name as the key.  
- [ ] The request path lists files from the DB; List-the-bucket-as-a-business-query is forbidden.  
- [ ] Durability comes from the vendor plus your own versioning/cross-account replication; never treat "11 nines" as a backup.  
- [ ] Small files that do go through the server: streaming + a size limit, mandatory.  
- [ ] Large files / regular production uploads: presigned; prefer **POST+Policy (with content-length-range)** and use bare presigned PUT with care.  
- [ ] Two-phase: pending first, then Head verification, then ready; abandoned uploads get cleaned up.  
- [ ] Buckets are private; CORS configured properly (including exposing ETag).  
- [ ] Before depending on conditional writes, confirm the vendor truly supports them.

---

## Common pitfalls and anti-patterns

1. Storing user files on a production container's local disk → a restart or instance swap loses them all or 404s.  
2. Local disks across multiple instances break statelessness.  
3. Buffering whole files into memory, causing OOM.  
4. Using user file names as keys → silent overwrites.  
5. Timestamp prefixes causing hot partitions.  
6. Listing the bucket every time the user opens "my files".  
7. Believing durability can rescue "deleted the wrong prefix".  
8. Presigned PUT with no size policy → abused as a free cloud drive until it bursts.  
9. Direct upload succeeded but no complete call / no cleanup → DB and bucket disagree, and you pay for dead storage.  
10. Ignoring CORS / not exposing ETag → the browser-side completion flow fails.

---

## How this relates to the previous and next lessons

- **Before (lessons 21–22)**: horizontal scaling requires files to live outside the instance; this lesson supplies the object storage answer.  
- **Before (lesson 23)**: pushing large files through the server ties up a worker for a long time — the same logic as I/O-bound work and don't block the event loop.  
- **Before (lesson 14)**: cleaning up abandoned uploads, later transcoding, and similar jobs use queues.  
- **After (lesson 25)**: the 5GB limit per PUT, Multipart, resumable uploads, downloads and Range, billing.

---

## References and sources

- Original course subtitles: `待整理的后端开发课程/24.md`
