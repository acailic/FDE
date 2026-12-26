<!-- en-source: docs/10-概念课程/09-编码与工程手艺/05-堆与Top-K.md sha256:7b923860e317bb09b975d6daecdfd433146e39360b97252851a4d013e50f93ea -->
# 05 · Heaps and Top-K

One-line intuition: when you want the "top K" rather than a full sort, use a heap (priority queue) to get the answer in roughly O(n log K) — it saves time, and above all saves the memory of "materializing everything just to sort it".

## Intuition

**Heap**: a nearly complete binary tree satisfying the heap property (a parent outranks its children). The usual binary heap supports `push`/`pop` in about O(log n) and reading the top in O(1).  
**Top-K**: take the largest or smallest K of n elements; or the K most frequent.

Key choices:

| Need | Structure | Complexity intuition |
|------|------|------------|
| Full sort | quicksort and friends | O(n log n) |
| Top-K largest | a **min-heap** of size K | O(n log K) |
| Top-K smallest | a **max-heap** of size K | O(n log K) |
| Dynamic streaming Top-K | the same, maintained while reading | memory O(K) |
| Tiny K or partitionable | Quickselect | O(n) on average |

Memory trick: for the largest K, the heap holds "the current bar" — use a min-heap; the top is the weakest of the K strongest, and a newcomer squeezes in only if it is bigger.

```mermaid
flowchart TB
  X[new element] --> C{better than heap top?}
  C -->|no| Drop[drop]
  C -->|yes| Push[push into heap]
  Push --> Size{size > K?}
  Size -->|yes| Pop[pop the top]
  Size -->|no| Keep[keep]
```

## Worked example (numbers/scenarios)

**Scenario A: Top-K high-frequency words**

Count word frequencies, then take the top K. Hash counting is O(n), then push the unique words into a size-K heap → O(u log K).  
The interview classic is "Top K Frequent Elements"; field analogies: Top-K error codes, Top-K slow queries.

**Scenario B: multi-way merge**

Merge K sorted log streams by time: put each stream's current head in the heap, pop the smallest, then push that stream's next entry — O(N log K).  
An FDE staple when merging exports from multiple regions.

**Scenario C: an online "20 slowest requests"**

A dashboard doesn't need to keep every latency. Use a size-20 min-heap (holding the largest 20) or a purpose-built structure; note: this approximates a "current window" and must be combined with a time window (heap + expiry policy, or per-minute buckets).

**Scenario D: RAG rerank truncation**

Recall 200; the reranking model is expensive. Take a Top-50 on cheap scores first, then rerank precisely — that first truncation is Top-K thinking; K is back-derived from the latency budget.

## Trade-offs interviewers ask about

1. **Heap vs Quickselect**  
   - Quickselect is faster on average but unstable, worst case O(n²); when you need deterministic latency, a heap is more controllable.  
   - When you need "ordered Top-K", heap pops give you the order; after select you would still have to sort the K.

2. **Heap vs ordered tree / SortedSet**  
   - Need to delete arbitrary middle elements or update by key: a tree or a "lazy-deletion heap".  
   - Pure Top-K: a binary heap is the simplest.

3. **Mixing up max-heap and min-heap**  
   - Hand-trace 5 numbers before writing; this is a high-frequency slip of the tongue.

4. **K ≥ n**  
   - Just take everything; don't force the heap.

## How FDEs use this in the field

- **Coding round**: first say clearly "largest or smallest K", then pick the heap type; edges: K=1, K=n, empty input.  
- **Observability**: Top-K errors and Top-K tenants by consumption are the entry point for debugging.  
- **Cost control**: truncating candidates before reranking/LLM calls needs a stated K and a reason (latency/cost).  
- **Trap**: global Top-K hides long-tail tenants — you often need "per-tenant Top-K" or stratified sampling.

## Related notes in this knowledge base

- Same track: [04 Two pointers and sliding windows](./04-two-pointers-and-sliding-window.md), [07 Caching and eviction](./07-caching-and-eviction.md), [10 Big-O: complexity that really matters](./10-big-o-complexity-that-really-matters.md)  
- Retrieval: [Reranking and two-stage retrieval](../02-retrieval-and-agents/05-rerank-and-two-stage-retrieval.md)  
- Interviews: [Coding and Learning rounds](../../04-interviews/coding-and-learning-rounds.md)

## Going deeper: implementation details and variants

### Language differences

- Python: `heapq` is a min-heap; for a max-heap, store negated values or customize with tuples.  
- Don't assume in an interview that a "ready-made Top-K API" exists and skip the principles.

### A frequency heap with updates

When element frequencies change, mutating values inside the heap in the `(freq, item)` pair is costly. Common approaches:

- lazy updates: when popping, discard entries whose frequency is stale  
- or bucket sort (small frequency range, O(n))  

For frequency Top-K with `freq ≤ n`, bucket sort is often cleaner than a heap.

### The complexity comparison to recite

"n=1e7, K=20: a full sort is on the order of n log n comparisons; a heap is about n log 20. The difference is constants and memory locality, but that order-of-magnitude story is enough for an interview; add benchmarks for production."

### And the median

Two heaps (a max-heap + a min-heap) maintain a dynamic median — an advanced heap combination; know it exists, you will rarely have to hand-write it in the field.

## Recap

Top-K is "sorting that is good enough". Heaps let you protect memory and tail latency in streaming and massive-scale settings. The next note hands "dependency graphs / task ordering" to graph traversal and topological sorting.

## Spoken scripts for practice questions (3 questions)

### Top-K by frequency

"First count with a hash in O(n), then maintain the current Top-K with a size-K min-heap, for O(n + u log K) overall. If the frequency range is ≤ n, bucket sort in O(n) also works. Edges: K=1, all identical, empty input."

### The K-th largest in a data stream

"Maintain a size-K min-heap; when a new number arrives and is larger, replace the top. Space O(K), fits streaming."

### Merging K sorted lists

"Put each stream's current head node in the heap (value, stream number, index); pop the smallest and push its successor, O(N log K)."

Walk each of these three scripts on a whiteboard with 5 numbers; it holds up better than memorizing complexities alone.

## References and sources

- Original synthesis: Top-K choices, multi-way merging, and FDE observability truncation (this note)  
- Classic heap and Top-K problem types (public problem statements)  
- This knowledge base's reranking and coding-round documents
