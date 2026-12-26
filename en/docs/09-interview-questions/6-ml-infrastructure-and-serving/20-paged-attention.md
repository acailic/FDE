<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/20.pagedAttention.md sha256:45887a6c8fc9b68bb187a87a5d340cd63c3b59b31f96ad176e1a02c1d0bcdf90 -->
# How does PagedAttention in vLLM work, and what problem does it actually solve?


> **TL;DR**
> In serving frameworks before vLLM, each request was pre-allocated one contiguous memory block sized to `max_seq_len` to hold its KV cache. As a result only about 20%~40% of the KV cache held real data; the rest was pure memory fragmentation. Wasted KV cache space translates directly into a smaller runnable batch size and lower throughput.
> PagedAttention applies the operating system's virtual-memory idea to the KV cache: fixed-size blocks (16 tokens per block by default), a block table maintained per sequence, memory allocated on demand. Memory waste drops to within a few percent, and copy-on-write prefix sharing is supported; the price is a gather kernel that runs about 20% slower, but the gains from the larger batch far outweigh that overhead.

---

## How to approach it
Define the problem precisely first, then explain the mechanism:
Before vLLM, most of the KV cache was wasted on memory fragmentation; and wasted KV memory = smaller batch size = lower throughput.
Its core mechanism in one sentence: **implement virtual memory for the KV cache**.
The depth lies in what it delivers: near-zero memory waste, copy-on-write prefix sharing, and its costs (indirect addressing, a custom CUDA kernel).

---


```mermaid
flowchart LR
    A[Sequence A block table] --> B[Physical block 0]
    A --> C[Physical block 3]
    D[Sequence B block table] --> C
    D --> E[Physical block 5]
    C --> F["Shared prefix (refcount, copy-on-write)"]
```

---

## A strong answer
### The problem itself
The KV cache grows token by token, but when a request arrives we do not know how long its sequence will eventually be.
Serving frameworks from before PagedAttention (the FasterTransformer era, Orca and the like) allocated each request a **contiguous block of memory reserved upfront at the maximum sequence length max_seq_len**.
This creates three kinds of waste:
1. **Internal fragmentation**: you reserved space for 2048 tokens but only generated 180 in the end, leaving the rest idle;
2. **Pre-allocation waste**: memory held in advance for tokens that have not been generated yet;
3. **External fragmentation**: once contiguous blocks of varying sizes are allocated and freed, many unusable memory gaps remain.

For a concrete example: reserve a 2048-token block, generate only 180 tokens, and over its entire lifetime only 8.8% of that memory holds valid data — the other 91.2% sits idle and wasted.

Scaled across all concurrent requests: the vLLM paper measured that in these traditional schemes only about 20%~40% of the KV cache holds real KV data.

Paged allocation changes that: generating the same 180 tokens now wastes at most the last partially-filled 16-token block. Waste per sequence is under 9%, and in aggregate only a few percent. Memory is **handed out block by block as tokens are generated**, instead of being pinned upfront to a ceiling that is rarely reached.

Decode-phase throughput scales linearly with batch size until memory runs out. Recovering the 60%~80% of KV memory that used to be wasted supports a larger batch size, hence higher throughput. That is the fundamental reason behind the commonly cited 2~4x throughput gain.

### How it works: reusing the virtual-memory idea
Split the KV cache into **fixed-size blocks** (vLLM stores 16 tokens per block by default).
A sequence's cache consists of several **non-contiguous physical blocks**, with the mapping recorded in a **block table** unique to that sequence, exactly like an operating system's page table.

A new block is allocated only once the current block is full; when a sequence finishes, its blocks return immediately to the memory pool and are reused as uniform fixed-size units.
- Internal fragmentation shrinks to at most one wasted block (about 16 tokens) per sequence — only a few percent overall in practice;
- On-demand allocation eliminates pre-allocation waste;
- A uniform fixed block size eliminates external fragmentation at the root.

The attention kernel is reimplemented: instead of assuming the KV data is contiguous in memory, it gathers K and V through the block table. That purpose-built custom kernel is **PagedAttention**.

The page-table idea also brings two extra dividends:
1. **Sharing**: identical prefixes (a 1000-token system prompt shared by hundreds of users, few-shot preambles, the common prefix branches in beam search / parallel sampling) can map to the same physical blocks, with reference counting; **copy-on-write** kicks in when a branch is about to be modified. This prefix caching saves both memory and the repeated prefill computation.
2. **Scheduling flexibility**: blocks are all the same size, so under memory pressure the scheduler can preempt a sequence, swap its blocks to CPU memory, or recompute them later; this enables **continuous batching**, letting the GPU safely run close to full memory utilization.

### The cost (no free lunch)
Indirect addressing through the block table adds complexity and overhead to the kernel: the original paper measured the attention kernel itself running about 20% slower than the contiguous-layout version; but the benefit of the larger batch far exceeds that loss.
Also, every new attention variant needs its own paged implementation, which is a real engineering burden.
Block size is itself a trade-off: smaller blocks mean less fragmentation, but a bigger block table and higher gather-addressing overhead.

TensorRT-LLM, SGLang, and virtually every mainstream inference framework now use paged KV caches. It is already the industry standard; saying so in an interview shows you know the current state of the art.

---

## What interviewers probe next
- **“Why does the memory saved turn directly into throughput, rather than just headroom?”**
The decode phase is **memory-bandwidth-bound**; tokens/s ≈ batch size × per-step generation speed, and the batch size ceiling is the KV cache capacity. Memory utilization and throughput are metrics on the same axis.

- **“How is this different from just setting a smaller max length?”**
Sequence length cannot be predicted in advance; guess short and you overflow mid-generation, and must either kill the request or reallocate memory on the fly. Paging needs no length prediction at all.

- **“What is the radix-tree/prefix caching built on top of it?”**
SGLang-style radix trees over blocks extend prefix sharing **across different requests at different times**, not just requests concurrent at the same moment; the payoff is large for agent workloads (repeatedly sending a conversation prefix that keeps growing).

- **“When does PagedAttention bring almost no benefit?”**
Tasks with fixed, known-in-advance lengths (batch embedding, benchmarks with fixed input lengths): contiguous pre-allocation has little fragmentation to begin with in these scenarios; the benefit scales with the variance in sequence lengths.

---

## Common mistakes
- Reciting only “it is like virtual memory” without saying clearly which resource was actually being wasted. The crux of this question is the 60~80% fragmentation rate, and how that fragmentation hurts throughput.
- Believing PagedAttention makes the attention math itself faster. The kernel is actually slightly slower; the system speeds up because it can run a bigger batch. If you cannot articulate that causal chain, you have missed the point.
- Not understanding copy-on-write prefix sharing — the highest-value feature for real chat and agent traffic.
- In 2026, still describing it as a vLLM-exclusive trick: it is now standard industry practice; vendors differentiate in the layers above (schedulers, memory disaggregation, cache policies).

---

## Key takeaways
1. The core problem it solves is fragmentation: 60%~80% of KV memory used to be wasted; the KV memory saved converts directly into larger batches and higher throughput.
2. The attention kernel itself gets slightly slower (overhead from the page-table gather); the system speeds up because the batch grows. Get this causality backwards and the answer is wrong.
3. Copy-on-write prefix sharing is the most important feature for real conversation and agent workloads; radix trees / prefix caching extend that capability to requests across time.

You can add why the block size is exactly 16: smaller blocks reduce internal fragmentation, but the PagedAttention kernel needs to gather K/V block by block. Too small a block means more indirect addressing, which lowers the memory-access efficiency of the attention kernel itself. 16 is the tuned sweet spot; in long-context, high-throughput deployment configurations people raise the block size to 32 to cut the gather overhead, at the cost of slightly more fragmentation waste.
