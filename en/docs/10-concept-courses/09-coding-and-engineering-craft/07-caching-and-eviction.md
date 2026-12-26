<!-- en-source: docs/10-概念课程/09-编码与工程手艺/07-缓存与淘汰.md sha256:d461efd92d4ad9549ab6b28a765723387e36771cf06eb12d29acad67164bb150 -->
# 07 · Caching and eviction

One-sentence intuition: caching trades space for time; without **an eviction policy and invalidation correctness**, a cache is just "an accelerator that lies".

## Intuition

**Cache**: putting the results of expensive computations close at hand (memory, CDN, prompt cache).  
**Eviction**: when capacity fills up, who gets kicked — LRU / LFU / FIFO / TTL / random, etc.  
**Invalidation**: when the source data changes, how do you guarantee readers see the new value (or a clearly bounded stale window).

The coding-interview classic is **LRU**: `O(1)` get/put, a hash table + doubly linked list (or the built-in `OrderedDict` approach).

```mermaid
flowchart LR
  Req[Request] --> Hit{Hit?}
  Hit -->|yes| Ret[Return and refresh recency]
  Hit -->|no| Load[Load from source]
  Load --> Ins[Write to cache]
  Ins --> Evict{Over capacity?}
  Evict -->|yes| Policy[Evict by policy]
  Evict -->|no| Done[Return]
```

Key metrics: hit rate, expiry rate, stale reads, fill latency, cache stampede.

## Worked example (numbers/scenarios)

**Scenario A: hand-written LRU**

Capacity 2: `put 1; put 2; get 1; put 3` → evicts 2; `get 2` misses.  
The linked list maintains the recency order, the hash map points to nodes. Detail: updating an existing key must move it to the front.

**Scenario B: embedding cache**

The same chunk text gets embedded over and over. Key = `model_version + hash(text)`. Switching models means switching namespaces (see the embedding drift note). Eviction uses LRU + TTL; raising the hit rate from 20% to 70% cuts costs significantly.

**Scenario C: semantic cache**

When a user's question vector is close to a cached one, reuse the answer — it saves money but risks amplifying wrong answers. You need: a similarity threshold, tenant isolation, invalidation, and auditing. More "product" than plain LRU.

**Scenario D: cache stampede**

A hot key expires and 1k requests punch through to the LLM at once. Remedies: singleflight, soft expiry + asynchronous refresh, probabilistic early expiration.

## Trade-offs interviewers ask about

1. **LRU vs LFU**  
   - LRU: the common implementation, but weaker than LFU against "one-pass scan pollution".  
   - LFU: needs an aging policy, or historical hot entries squat forever.  
   - Scan workloads (one full pass in a single run) destroy LRU — add "scan resistance" or segmented caching.

2. **TTL vs event-driven invalidation**  
   - TTL is simple and has a stale window.  
   - Event-driven invalidation is precise but needs reliable messaging and a subscription surface.  
   - Permission-type caches lean toward short TTL + active invalidation.

3. **Correctness vs hit rate**  
   - Finance/permissions: prefer a lower hit rate.  
   - Recommendation copy: a short stale window is acceptable.

4. **Local cache vs distributed**  
   - Local is fast but inconsistent; distributed consistency costs more.  
   - LRU on multiple instances each tells its own story — "seeing the old prompt" after a config change is the classic incident.

## How FDEs use this in the field

- **Coding round**: state the structural invariants clearly; show get/put are both O(1).  
- **Design reviews**: for every cache, write down "key, value, TTL, eviction, invalidation, tenant dimension, penetration protection".  
- **Model/prompt changes**: the version goes into the key; never rely on manually clearing caches.  
- **Demo failure point**: a wrong answer got cached — during the rescue, bypass the cache first, then hunt the root cause (see the client-facing demo rescue note).

## Related notes in this knowledge base

- Same track: [Heaps and Top-K](./05-heaps-and-top-k.md), [Streaming and backpressure](./03-streaming-and-backpressure.md)  
- LLM: [Prompt caching and semantic caching](../01-llm-and-genai-fundamentals/28-prompt-cache-and-semantic-cache.md)  
- Retrieval: [Embedding versions and drift](../02-retrieval-and-agents/24-embedding-versions-and-drift.md), [Index freshness and stale windows](../02-retrieval-and-agents/25-index-freshness-and-staleness-window.md)  
- Production: [Idempotency](../04-production-system-design/04-idempotency.md)

## Going deeper: LRU implementation essentials and production variants

### O(1) LRU components

| Component | Role |
|------|------|
| `dict[key→node]` | Lookup |
| Doubly linked list | Head = newest, tail = oldest (state the convention explicitly) |
| Capacity counter | Pop the tail when over capacity |

### Variants

- **LRU-K / segmented LRU**: Redis and others use more scan-resistant policies.  
- **W-TinyLFU**: approaches the best achievable hit rate, heavy to implement — knowing of it is enough.  
- **Write-through / write-back**: different consistency on the write path; LLM result caches are mostly write-around.

### Key design mistakes

- Key without `tenant_id` → data crosses tenants (a security incident).  
- Key without model/prompt version → silent quality regression.  
- Key carrying the full original text gets too large → hash it and have a collision policy.

### Penetration / breakdown / avalanche (the three-part verbal version)

- Penetration: queries for keys that don't exist hit the source → Bloom filter / short-TTL empty values.  
- Breakdown: a hot key expires → singleflight.  
- Avalanche: many keys expiring at the same moment → TTL jitter.

## Recap

Cache questions test data structures; cache engineering tests invalidation and isolation. An FDE needs both: write LRU in the interview, write "versioned keys + stale windows" in the field. The next note moves to concurrency and the GIL, which come up constantly in Python fieldwork.

## One-week rollout rhythm (caching focus)

| Day | Action |
|----|------|
| D1 | List every cache key with its tenant/version dimensions |
| D2 | Define TTLs, eviction, and invalidation events |
| D3 | Add singleflight and empty-value protection; emit hit-rate metrics |
| D4 | Failure drill: bypass and double-delete after a bad write |
| D5 | Write the runbook: cache-clearing commands and their owners |

The day before a customer demo, deliberately run a "wrong answer gets cached" drill to confirm the rescue script and the cache-bypass switch work (see the client-facing demo rescue note).

## References and sources

- Original synthesis: LRU/eviction/invalidation and AI cache key design (this note)  
- The classic LRU Cache problem and the operating-system page-replacement idea  
- This knowledge base's notes on prompt/semantic caching and embedding versions
