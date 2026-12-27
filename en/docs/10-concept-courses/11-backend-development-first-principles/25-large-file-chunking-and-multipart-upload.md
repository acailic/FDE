<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/25-大文件分片与Multipart上传.md sha256:61ce938ec5bd484b19c03b5fcec9fb5ea07fb0f0cf64413168e0b295d7fa33ae -->
# 25 · Large-file chunking and Multipart upload

Intuition in one sentence: for anything over a few hundred MB, stop gambling on "one PUT" — object storage has a **5GB per-request limit**, a dropped connection means starting over, and a single TCP connection cannot saturate the link. Use **Multipart (create → upload parts in parallel → complete) + presigned URLs**, plus an **abandoned-part lifecycle rule** and the right **download / Range / CDN** strategy.

## What problem does this lesson solve

- Why does a "single PUT" leak from every side in the large-file scenario? (hard cap, no resume, throughput, experience)
- What does each of Multipart's three API calls (plus abort) do? Can parts run out of order, in parallel, be retried individually?
- Why is there a cap of **at most 10,000 parts**? How is the part size computed dynamically? Why is roughly 16–64MB recommended?
- Why can a Multipart object's **ETag not be treated as an MD5**? How do you verify integrity?
- Why does a half-finished Multipart **silently cost money**? How do you configure the lifecycle rule?
- What does the full browser + presigned-URL large-file architecture look like? How do you resume an interrupted upload?
- Why must downloads never be relayed through the application server? How do presigned GETs clash with CDN caching? What do Range / HLS solve?

---

## Core concepts in detail

### 1. Why a single PUT is not enough: four independent reasons

The small/medium-file flow from lesson 24 stops being enough for "big videos, CAD files, database dumps, aerial wedding footage". A single PUT has at least four classes of problems:

#### Reason 1: the hard 5GB cap

A single upload request cannot exceed about **5GB** — that is a limit of the **object storage API**, not something your backend can just decide. If the product accepts larger files, the architecture must move to Multipart (or an equivalent).

#### Reason 2: all-or-nothing

The Wi-Fi cuts out at 4.8GB / 5GB → the upload is cancelled, **cannot be resumed**, and starts from 0 next time. Uploads over consumer/mobile networks routinely take 20–30 minutes; one hiccup along the way breaks the user.

#### Reason 3: a single connection cannot get the throughput

A single TCP connection (the one under HTTP) often cannot fill the link: window/RTT limits, and extreme sensitivity to packet loss (the congestion window collapses and has to climb back up). You may have 200–500Mbps while a single-stream upload is stuck at about 30Mbps.

The fix is at the network layer: **multiple connections in parallel**, each with its own congestion window, so one stuck connection does not affect the others — download managers (IDM etc.) accelerating with multiple connections work the same way; the physical bandwidth did not change.

#### Reason 4: poor experience

Progress is coarse, pausing is hard, and closing the tab or losing the network is nearly a death sentence.

→ The answer: **Multipart Upload**.

---

### 2. Multipart: three calls (plus Abort)

The protocol's core is only three steps:

#### Step 1: Create Multipart Upload

Tell the storage: bucket, key, Content-Type, etc. → it returns an **Upload ID**.  
Intuition: like Git's **staging** — the parts pile up in the staging area, and **there is no real object at the key yet**; a GET on the key at this point → **404**. Nothing is "committed" until the final Complete.

#### Step 2: Upload Part (once per part)

Send the Upload ID, the **Part Number**, and the bytes.  
Key properties:

- each one is an **independent HTTP request** → they can run **in parallel** and arrive **out of order** (part 7 can arrive before part 2);  
- a failure can **retry that part alone** without affecting the other parts;  
- success returns an **ETag** — you must save it; Complete needs it.

#### Step 3: Complete Multipart Upload

Submit the Upload ID + **the ordered (partNumber, ETag) list**.  
The storage assembles the parts into one object. The pleasant surprise: even for a final 50GB, Complete is fast — it is mostly a **metadata operation**: it records "this object consists of these parts in this order"; it does not physically stitch the 50GB into a new file and write it again (echoing lesson 24's metadata plane vs data plane).

#### The fourth call: Abort Multipart Upload

Explicitly cancel an unfinished multipart and drop the staged parts (see "abandoned uploads" below).

---

### 3. Part size and the 10,000-part cap

The hard cap: **at most 10,000 parts**.

Fix each part at 5MB → a maximum of about **5MB × 10000 = 50GB**. Try to upload 60GB with 5MB parts and it fails on part 10001 — the first 50GB already uploaded, an **extremely expensive failure**.

**The right approach**: compute the part size **dynamically** from the file size so the part count stays ≤ 10000 (roughly the `ceil(fileSize / 10000)` magnitude), without splitting small files into nearly ten thousand parts either.

Practical intuition for the formula:

- set a default floor such as **16MB or 32MB**;  
- then compute "the minimum part size needed to stay under 10,000 parts";  
- take the **larger** of the two.  

The course's personal habit: a 16–32MB floor → covers up to roughly 160–320GB with little agonizing over the formula.

**Why isn't a bigger part always better?**  
Part size = **retry granularity**. Fail a 500MB part and you re-upload 500MB; failing a 16–32MB part is cheap. The sweet spot is about **16–64MB**.

---

### 4. The ETag trap

An ordinary single PUT: the ETag is often the content's **MD5**. Many people hash locally and compare against the ETag for integrity — reasonable for a single PUT.

**A Multipart object's ETag is not the whole-file MD5**; it looks like "the combination of the parts' MD5s + `-` + the part count" (you commonly see one ending in something like `-42`). Using "whole-file MD5 == ETag" produces false failures.

End-to-end integrity should:

- use the storage's **Checksum** capability (modern AWS SDKs can compute CRC32C / SHA256 and more, and can request whole-object verification); or  
- have the client compute a **SHA-256**, write it into user metadata, and let a **background job** verify it after upload — which also gives you deduplication along the way.

---

### 5. Abandoned Multiparts: invisible but billed the whole time

Scenario: about 300 parts × 32MB ≈ 10GB staged, the user closes the tab, and it is **neither Completed nor Aborted**.

The result:

- those 10GB **still occupy storage and are billed monthly**;  
- **a bucket listing / the console's object list does not show them** — because the real object does not exist yet;  
- they only become visible through APIs/CLIs like "list incomplete multiparts" (course demo: the console shows one object, while the CLI lists several incomplete uploads with hundreds of MB of parts).

**The production iron rule**: every bucket gets a lifecycle rule from day one — for example, **abort incomplete Multiparts after 7 days**. Seven days is a common default balance; it costs almost nothing and plugs the billing leak permanently.

---

### 6. Presigned URLs + Multipart: the full production architecture

The typical path for a large file uploaded from the browser:

1. Browser → `POST /uploads/init` (filename, size, type).  
2. Backend: authenticate → compute the part size → **Create Multipart Upload** → insert **pending** into the DB → generate presigned URLs for each part → return `uploadId`, `partSize`, and the part URLs.  
3. The browser sends **N parallel PUTs** to the bucket (sweet spot about **4–6**; too many contend for local bandwidth).  
4. Browser → `POST /uploads/complete` with the uploadId + `[{partNumber, ETag}, …]`.  
5. Backend calls **Complete Multipart** → **Head Object** to verify size/type etc. → DB pending → completed/ready → optionally publish `file.uploaded` to a queue (auditing, transcoding, WebSocket notification to the UI).

#### Four implementation points

1. **Do not presign 10,000 URLs at once** (the init response becomes a multi-MB JSON blob) → sign in batches on demand, say 100 at a time.  
2. A concurrency of **4–6** is right.  
3. The browser's `File.slice` yields lazy Blobs → memory holds about **partSize × concurrency**, not the whole file.  
4. The bucket's CORS must **expose ETag**, otherwise JS cannot read the response header and cannot Complete.

#### Resumable uploads (almost free)

After a refresh the client asks: "is there an upload in progress for this file?" → the backend checks pending → `ListParts(uploadId)` sees which parts the bucket already has → issues new presigned URLs only for the **missing parts** → resumes from part 341 or wherever, instead of from 0.

#### Demo-scale intuition

A 2GB file → roughly 16MB × 125 parts, concurrency 5: in the grid gray = waiting, blue = in flight, green = done; progress is estimated steadily from "the number of finished parts"; the network panel shows about 125 PUTs straight to the bucket's domain, with one final Complete hitting your API.

---

### 7. Downloads: never proxy through your server

Downloads usually far outnumber uploads. If a handler calls `GetObject` and then copies the bytes into the Response:

- the goroutine/event loop is occupied for the whole download;  
- the cloud provider bills by **bandwidth/egress**, so traffic passing through your machine = paying more;  
- it is slower than a CDN (the CDN's global nodes vs your few regions).

Principle: users should fetch files **directly from the bucket or the CDN**; never use the application as the relay.

#### Pattern 1: public content / private bucket + CDN

Site static assets, public product images, etc.: the bucket can be public, or better — **the bucket private, readable only by the CDN**; long Cache-Control + **content-addressed keys** (key = content hash) → when the content changes the URL changes, which makes caching the simplest. Usually the cheapest and the fastest.

#### Pattern 2: presigned GET — the clash with caching

The flow resembles the presigned PUT: after authenticating, the backend issues a short-lived (say 5–15 minutes) presigned GET.

The problem: the URL contains a timestamp and a signature → **the same file gets a different URL every time** → the CDN sees different resources → **hit rate ≈ 0**, and you pay full egress with the CDN hanging there for nothing.

Mitigations:

- **The cheap way**: align expiry, e.g. sign "valid until the top of the hour / the next hour", so users within the same hour get the same URL and the CDN can cache (trading away a little expiry precision);  
- **The proper way**: use the CDN's own signed URLs / **signed cookies**, with authentication done at the edge and the CDN free to cache fully. When a video session pulls hundreds to thousands of segments, you especially should not go back to origin to sign each one.

#### Range requests: 206 / Content-Range / 416

The client says: I only want bytes 1_000_000–3_000_000.  
The server: **206 Partial Content** + `Content-Range` (these bytes, the total length). An illegal range → **416 Range Not Satisfiable**.

This is **HTTP semantics**, natively supported by object storage. It unlocks:

- **video seeking**: compute an offset Range instead of downloading the first 30 minutes;  
- **resumable downloads**: continue from the byte where it broke off;  
- **parallel downloads**: multiple connections each pull a different Range (download-manager acceleration).

A Range can also read just the file header (like the PNG magic number) for type detection, saving bandwidth.

#### Segmented streaming: HLS / DASH

Progressive download with Range has a ceiling: it is still **one version** of the file. Netflix/YouTube and the like switch bitrate by connection speed → **adaptive bitrate**: transcode into multiple qualities → cut into seconds-long segments → a **manifest**; the player fetches the manifest first, then picks higher/lower-quality segments based on download speed.

For object storage: **every segment and the manifest are ordinary objects**; the hard part is the **transcoding pipeline and queue workers**, not "how to store it". If video is only a supporting act in the product → use hosted services like Mux or Bunny; if streaming is the core → building your own pipeline is what pays off.

---

### 8. Money: storage, request counts, egress

Roughly three kinds of bills:

1. **Storage**: GB·months;  
2. **Request counts**: writes/deletes usually cost an order of magnitude more than reads;  
3. **Egress**: data leaving the cloud provider — the killer for download-heavy products.

This is also why pitches like Cloudflare R2's "**egress is free**" hit so hard. Prices change often; check the official pricing page before architecture decisions.

---

### 9. The combined quick-recall list with lesson 24 (large-file edition)

Object storage gives up in-place mutability in exchange for capacity and durability; generate your own keys with high entropy up front; settle metadata at write time; the DB indexes "which files exist", the bucket stores bytes; small files may stream through the server with a size limit; large files go from the browser via presigned URLs (POST + policy preferred); two phases of pending + Head verification; large files use Multipart with dynamic part sizes; never trust a Multipart ETag as an MD5; every bucket gets an abort-incomplete-multipart lifecycle; downloads go through presigned GETs / the CDN, never through the app; Range for seeking / resume / parallel downloads; video uses HLS/DASH segments.

---

## Backend rules and best practices (checklist)

- [ ] The product accepts >5GB or large files over weak networks → default to Multipart; do not gamble on a single PUT.  
- [ ] Compute the part size dynamically from the file, respecting the 10,000-part cap; floor of about 16–32MB, sweet spot about 16–64MB.  
- [ ] Save every part's ETag; submit them in order at Complete.  
- [ ] Integrity: the Checksum feature or your own SHA-256 + background verification; **do not** treat the Multipart ETag as the whole-file MD5.  
- [ ] Lifecycle on every bucket: **automatically Abort incomplete Multiparts** (e.g. after 7 days).  
- [ ] Browser: init → parallel parts (4–6) → complete; presign in batches; CORS exposes ETag.  
- [ ] Support resume: ListParts + sign only the missing parts.  
- [ ] Downloads must never proxy through the app; public assets get CDN + content addressing; for private assets mind presigned URLs vs the CDN caching strategy.  
- [ ] Need seeking / resume / accelerated downloads → use Range (206).  
- [ ] For a streaming product, decide deliberately: hosted transcoding vs your own HLS/DASH pipeline.  
- [ ] In architecture reviews, see clearly which of storage / requests / egress will blow up first.

---

## Common pitfalls and anti-patterns

1. Fixed 5MB parts for huge files → hit the 10,000-part cap, wasting the traffic already sent.  
2. A single PUT for GB-scale files → weak networks mean starting over.  
3. Using the Multipart ETag for MD5 verification → false corruption reports.  
4. No Abort lifecycle → staged parts silently bill every month.  
5. Presigning tens of thousands of URLs at once → an oversized init response.  
6. Browser concurrency set too high → local bandwidth contention, less stability.  
7. CORS does not expose ETag → cannot Complete.  
8. Downloads through your own server → workers saturated + a doubled bandwidth bill.  
9. A unique URL on every presigned GET → the CDN never hits.  
10. Treating "object storage will store it" as "it does video adaptivity for you" — the transcoding pipeline still has to be yours or a hosted service's.

---

## Relation to the neighboring lessons

- **Before (lesson 24)**: object storage basics, presigned URLs, two-phase pending, CORS; this lesson focuses on large-file Multipart and the download side.  
- **Before (lessons 22–23)**: files must live outside the process for statelessness; large files even more so must not clog a single worker/event loop.  
- **Before (lesson 14)**: transcoding, auditing, and notifications after Complete go through a queue.  
- **Parallel file**: if this directory still holds a placeholder `25-测试与代码质量.md`, it corresponds to a later course topic and coexists with this file without replacing it.

---

## References and sources

- Original course subtitles: `待整理的后端开发课程/25.md`
