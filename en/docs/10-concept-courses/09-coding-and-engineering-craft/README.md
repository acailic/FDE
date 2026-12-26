<!-- en-source: docs/10-概念课程/09-编码与工程手艺/README.md sha256:c0c2ba6c62f05392d6b161cbeb1fa7d316ee123ce8c031e7cfd4b6a71d1ca144 -->
# 09 · Coding and engineering craft

This directory holds **original concept notes (in Chinese)**: the craft that keeps coming up in FDE coding rounds and field engineering, written as "intuition → examples → trade-offs → usage". It complements `docs/09-面试题` and `docs/04-面试通关/编码与Learning轮.md` — this course builds muscle memory, while the interview questions drill the spoken structure.

> Seven-part structure: one-sentence intuition → explanation → worked example → interview trade-offs → field usage → links in this knowledge base → references and sources.

## Note index (10)

| # | File | One-liner |
|---|------|--------|
| 01 | [01-dirty-data-parsing.md](./01-dirty-data-parsing.md) | Bad rows are the norm; you need a quarantine zone and versioned replay |
| 02 | [02-testability-and-dependency-injection.md](./02-testability-and-dependency-injection.md) | Lock uncertainty inside adapters so use cases can regression-test |
| 03 | [03-streaming-and-backpressure.md](./03-streaming-and-backpressure.md) | Streaming improves perceived latency; backpressure keeps things bounded |
| 04 | [04-two-pointers-and-sliding-window.md](./04-two-pointers-and-sliding-window.md) | Invariant-driven linear scanning |
| 05 | [05-heaps-and-top-k.md](./05-heaps-and-top-k.md) | If you only need the top K, don't sort everything |
| 06 | [06-graph-traversal-and-topological-sort.md](./06-graph-traversal-and-topological-sort.md) | Connectivity, shortest hop counts, and dependency order |
| 07 | [07-caching-and-eviction.md](./07-caching-and-eviction.md) | Hit rate answers to correctness and invalidation |
| 08 | [08-concurrency-and-gil.md](./08-concurrency-and-gil.md) | Split CPU vs I/O first, then choose threads, processes, or async |
| 09 | [09-numerical-stability.md](./09-numerical-stability.md) | Stabilize softmax/logsumexp, keep NaN away |
| 10 | [10-big-o-complexity-that-really-matters.md](./10-big-o-complexity-that-really-matters.md) | Decide by the order of magnitude that blows up first at scale |

## Suggested reading order

1. **Field engineering**: 01 → 02 → 03 → 08  
2. **Coding-round core**: 04 → 05 → 06 → 07  
3. **Capstone**: 09 → 10  

## Other documents in this knowledge base

- Interview coding: [Coding and Learning round](../../04-interviews/coding-and-learning-rounds.md), [Codebase Learning drill](../../04-interviews/codebase-learning-drill.md)  
- Production crossover: [Circuit breaking and backpressure](../04-production-system-design/09-circuit-breaking-and-backpressure.md), [Rate limiting](../04-production-system-design/05-rate-limiting.md)  
- Retrieval crossover: [Document parsing and extraction](../02-retrieval-and-agents/31-document-parsing-and-extraction.md)  
- Master index: [../README.md](../../../../docs/10-概念课程/README.md)
