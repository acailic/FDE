<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/06-PagedAttention.md sha256:bf2f58c7fb0fc1cbdf8a0806579d6d067424f3ab1c76e840188c2592c46702bb -->
# PagedAttention

One-sentence intuition: page the KV cache the way an operating system manages virtual memory — allocate physical blocks on demand, and say goodbye to the enormous waste of reserving a full maximum-length stretch of memory for every request.

## Intuition

Autoregressive decoding caches Key/Value for every token. Traditional implementations often **pre-allocate** contiguous KV slots based on `max_seq_len`: a request that actually generates only 50 tokens still reserves for 4k → memory fragmentation and waste, and concurrency can't climb.

**PagedAttention** (the idea popularized by vLLM and others) cuts the KV into fixed-size **pages/blocks** and uses a block table to map logical positions → physical blocks. The effect resembles OS paging:

| Problem | Contiguous pre-allocation | Paged KV |
|------|------------|---------|
| Short requests | lots of reserved waste | grows block by block |
| Concurrency | hits the ceiling quickly | more live sequences |
| Shared prefixes | hard | block-level sharing possible (implementation-dependent) |
| Complexity | low | block table and scheduling get more complex |

```mermaid
flowchart TB
  subgraph Logical[Logical sequence]
    T0[Token0-15]
    T1[Token16-31]
    T2[Token32-40]
  end
  subgraph Physical[Physical KV block pool]
    B1[Block#7]
    B2[Block#2]
    B3[Block#9]
  end
  T0 --> B1
  T1 --> B2
  T2 --> B3
```

Note: PagedAttention solves **KV layout and reuse**; it does not increase the context window for free — the window is still limited by the model and the configuration. It is a "partner" of continuous batching: dynamic entry and exit need elastic memory.

## Worked example (numbers/scenarios)

**Scenario A: concurrency from 4 to 16**

Same card, same model, `max_model_len=4096`. With pre-allocation, 4 long reservations fill the card; after paging, lots of short chats occupy only a few blocks each, and concurrency climbs past ten (illustrative). Acceptance looks at: OOM rate, active sequences, P95.

**Scenario B: prefix sharing**

For large volumes of requests sharing the same system prompt + tool schema, block-level sharing of the prefix KV (if prefix caching is on) lowers TTFT and memory. Note: **sharing prefixes that contain user data across tenants is forbidden**; the cache key must include tenant and permissions.

**Scenario C: fragmentation and large blocks**

Extreme mixes of long and short can still fragment the block pool. Operations: monitor "KV pool utilization vs request count"; when needed, cap `max_model_len` or isolate the long-document queue.

## Trade-offs interviewers ask about

1. **Paging vs bigger-memory cards**  
   - Paging raises utilization; it cannot replace a hardware upgrade when "the model is just too big".

2. **Block size too large vs too small**  
   - Too large wastes space inside blocks; too small grows the block table and the overhead. Usually keep the engine default unless measurements say otherwise.

3. **Prefix cache on vs off**  
   - On: cuts cost; off: simpler to implement, less crosstalk risk. Default to caution in multi-tenant setups.

4. **Stacking with KV quantization**  
   - Saves further memory; quality gates follow the quantization note on the same track.

## How FDEs use this in the field

- **Explaining to customers**: use the "don't book each person a whole table sized for the maximum party" analogy to explain why the same card reaches higher concurrency.  
- **Security**: the multi-tenant prefix-caching policy goes into the design review.  
- **Tuning**: fix the product's maximum context first, then mine the paging dividend; avoid unbounded over-long inputs.  
- **Observability**: KV bytes in use, block hit rate (if available), requests rejected due to memory.  
- **Linkage**: write it into capacity planning together with [01 memory](./01-gpu-memory-and-vram.md) and [05 continuous batching](./05-continuous-batching.md).

## Related notes in this knowledge base

- Same track: [04 serving](./04-inference-serving-vllm-tgi.md), [05 continuous batching](./05-continuous-batching.md), [01 GPU memory](./01-gpu-memory-and-vram.md)  
- LLM: [KV cache](../01-llm-and-genai-fundamentals/16-kv-cache.md), [prompt caching and semantic caching](../01-llm-and-genai-fundamentals/28-prompt-cache-and-semantic-cache.md)  
- Production: [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)

## Recap

PagedAttention turns KV from "reserving a whole stretch" into "renting block by block" — the memory cornerstone of modern high-throughput serving. The next note covers how speculative decoding uses a small model to speed up a big one.


## Going deeper: the relation to the "context window" narrative

Sales saying "supports 128k" ≠ you can run 128k on the target card at acceptable concurrency. Paging raises **utilization**; it does not automatically provide free long-context compute and memory. Capacity planning still uses: effective concurrency × effective length × KV unit price.

### Prefix cache safety rules

- Cache key: `tenant + user_scope + prompt_hash + model_version`  
- Sharing user-document prefixes across tenants is forbidden  
- Permission changes must be able to invalidate the affected keys  

### Field checklist

- [ ] max_model_len matches the product
- [ ] KV pool utilization monitored
- [ ] Multi-tenant prefix policy reviewed
- [ ] OOM / rejection causes distinguishable (KV shortage vs other)
- [ ] Joint tuning records with continuous batching parameters

### Common misconceptions

Believing paging removes the need for length limits; enabling global prefix caching with no tenant key; judging production concurrency from idle-load memory.


## Common confusion points

- Paging is **KV memory management**, not a product-name game where the attention algorithm swaps in a new formula.  
- The OS paging analogy helps intuition, but the real thing lives in the GPU block pool and block table.  
- Prefix sharing is a bonus; when security is involved, default to caution.

## Interview 60 seconds

Traditionally reserving KV by max_len is hugely wasteful; PagedAttention splits the KV into blocks mapped on demand, raising concurrency together with continuous batching. For planning, still size memory by effective length × concurrency, and review the multi-tenant prefix cache keys.


## Capacity formula (spoken version)

"How many people can be served at once ≈ how many blocks the KV pool can rent out / the average number of blocks each person occupies". Paging makes the denominator closer to the real length instead of being inflated by max_len.

## References and sources

- Original synthesis: the paging analogy, multi-tenant prefix risks, and capacity planning.  
- Kwon et al., the vLLM / PagedAttention paper and public blogs (concept level).  
- General knowledge of OS virtual memory paging.  
- The KV cache and cost notes in this knowledge base.
