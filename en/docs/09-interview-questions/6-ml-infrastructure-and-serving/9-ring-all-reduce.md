<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/9.Ring-All-Reduce.md sha256:3272f3fdc69ce9e085e8a7f2502aa6e9d78d172d07ed2ec3322f7344bfecb812 -->
# Ring All-Reduce: how it works, plus a derivation of its communication cost
> Interview question: explain how ring all-reduce works and derive its communication cost


**TL;DR**:
Ring all-reduce has two phases: **scatter-reduce** + **all-gather**; each phase takes $N-1$ iterations. The data buffer is split into chunks of size $K/N$. Each GPU transfers a total of $2(N-1)K/N \approx 2K$ bytes, a figure almost independent of the total GPU count $N$.
This **bandwidth term barely grows with the number of GPUs**, which is exactly why data parallelism scales efficiently; the weak spot is the **latency term $2(N-1)\cdot\alpha$, which grows linearly with the GPU count**, so for small messages NCCL switches to tree algorithms instead.

---
## How to approach it
First walk both phases end to end on a small GPU cluster (small N), then derive the data transfer volume of a single GPU and state the core conclusion: **the number of bytes each GPU moves is almost independent of cluster size** — that is the fundamental reason data parallelism scales. Finally add the latency-term analysis, because knowing **when ring all-reduce is not the right choice** is the key to scoring high on this interview question.

## High-scoring model answer
The all-reduce requirement: every GPU starts out holding its own K bytes of gradient data; in the end **every GPU must hold the elementwise sum of all GPUs' gradients**.
Ring all-reduce arranges the $N$ GPUs into a logical ring and splits the whole buffer of size $K$ into $N$ chunks.

### Diagram (Mermaid)
```mermaid
flowchart LR
    GPU0 -->|chunk| GPU1
    GPU1 -->|chunk| GPU2
    GPU2 -->|chunk| GPU3
    GPU3 -->|chunk| GPU0
```

> Caption: GPU0 → GPU1 → GPU2 → GPU3 → GPU0 forms the logical ring; each step passes one chunk along the ring

---
### Stage 1: scatter-reduce ($N-1$ steps in total)
In each step, **every GPU simultaneously sends one chunk to its right-hand neighbor, receives one chunk from its left-hand neighbor, and adds the received chunk into the corresponding local position**.
Chunks travel around the ring, continuously accumulating partial sums; after $N-1$ steps, **each GPU holds the fully reduced sum for exactly one chunk**.
Take $N=4$ as an example: GPU0 ends up holding the global sum of chunk 1, GPU1 the global sum of chunk 2, and so on.

The accumulation can be understood qualitatively, but it is best to trace it by hand once. Below is a simulation table of scatter-reduce on 4 GPUs: each cell shows how many GPUs' data that chunk has already aggregated.

|  | chunk 0 | chunk 1 | chunk 2 | chunk 3 |
| ---- | ---- | ---- | ---- | ---- |
| GPU0 (after 3 steps) | 1 | 4 | 3 | 2 |
| GPU1 (after 3 steps) | 2 | 1 | 4 | 3 |
| GPU2 (after 3 steps) | 3 | 2 | 1 | 4 |
| GPU3 (after 3 steps) | 4 | 3 | 2 | 1 |

The bolded diagonal is the result of stage 1: **each GPU owns exactly one chunk whose global reduction is complete; every chunk completes its entire accumulation on exactly one GPU**. The principle: a chunk travels a full loop around the ring, collecting a new gradient contribution at every hop; the originating GPU brings its own copy, so after $N-1$ hops all $N$ contributions are collected.
You can derive this table by hand on a whiteboard; once you understand it, there is no need to memorize the formula $2(N-1)K/N$.

### Stage 2: all-gather ($N-1$ steps in total)
The fully summed chunks keep circulating around the ring the same way, **but this phase no longer does any addition — it only forwards data**; after another $N-1$ steps, all GPUs have collected all $N$ fully reduced chunks.

### Deriving the cost
In each step, every GPU sends (and simultaneously receives) one chunk of size $K/N$; there are $2(N-1)$ steps in total (scatter-reduce $N-1$ + all-gather $N-1$):
```
Total bytes sent by one GPU = 2(N-1) · K / N
For large N, ≈ 2K

Total communication time ≈ 2(N-1)/N · K/B + 2(N-1)·α
B = link bandwidth, α = latency of one communication startup (per-step latency)
```

Two key points:
1. The bandwidth term barely changes with N: scaling from 8 to 512 cards, the data volume each GPU must transfer stays almost the same; and every link is fully loaded at every step — there are no hot links. $2(N-1)K/N$ is also the theoretical lower bound on per-GPU traffic across all all-reduce algorithms, so the ring algorithm is **bandwidth-optimal**.
2. The latency term grows linearly with N: $2(N-1)$ serialized steps in total. For large gradient buffers the latency term matters little; but when transmitting small messages on a large cluster, or over high-latency cross-datacenter links, the latency term becomes the bottleneck. That is why NCCL also implements tree and other algorithms, choosing automatically based on message size and topology. Doubly binary trees achieve $O(\log N)$ latency while keeping nearly full bandwidth.

### Table: how per-GPU bytes transferred ($2(N-1)K/N$) change as the GPU count N grows
| GPUs N | Bytes moved per GPU | Notes |
| ---- | ---- | ---- |
| 4 | 1.5K | $2\cdot(3/4)\cdot K$ |
| 8 | 1.75K | $2\cdot(7/8)\cdot K$ |
| 64 | ≈1.969K | $2\cdot(63/64)\cdot K$ |
| 512 | ≈1.996K | $2\cdot(511/512)\cdot K$, ≈2K |

> A calculation the interview loves to test: a 7B-parameter model in BF16 has a total size of $K=14\ \text{GB}$. Training on 8 cards, each GPU sends $2\cdot(7/8)\cdot14 \approx 24.5\ \text{GB}$.
> Over NVLink at an effective bandwidth of about 400 GB/s, that takes about 60ms; over a single 400Gb/s (equivalently 50GB/s) NIC, about 500ms.
> This is why all-reduce communication should be overlapped with the backward-pass computation (PyTorch DDP's bucketed gradient strategy), and why training nodes end up with what looks like a lot of NICs.

---
## Follow-up questions interviewers ask next
- **Q: Why split into small chunks at all? Can't you just pass the whole buffer around the ring?**
The naive ring scheme (sending the full K bytes at every hop) costs each GPU $(N-1)\cdot K$; the parameter-server scheme also makes some single node receive $(N-1)\cdot K$ of data. Neither keeps all links fully loaded at all times. **Chunking pipelines the communication**, so every link carries useful data at every step.

- **Q: When does NCCL not choose the ring algorithm?**
Small-message scenarios (latency-bound; tree algorithms preferred); and topologies that support SHARP / in-switch InfiniBand reduction, where the switch performs the addition inside the network hardware, halving the communication traffic outright.

- **Q: How is communication overlapped with compute?**
Gradients are bucketed (for example, PyTorch DDP uses 25MB buckets by default); as soon as a layer's backward-pass computation finishes, that bucket's all-reduce launches immediately. In normal steady-state training, the vast majority of communication cost is hidden behind the backward computation.
If step time gets longer after scaling up, the communication-compute overlap has broken down; diagnose with NCCL trace logs, not just nvidia-smi.

- **Q: What does a standalone all-gather (as used in FSDP) cost?**
A standalone all-gather moves $(N-1)K/N$ per GPU, only half of the all-reduce; FSDP runs an all-gather in both the forward and backward pass, and pairs it with reduce-scatter, so FSDP's overall communication cost is about 3K versus DP's 2K.

## Common mistakes
1. Only memorizing the formula $2(N-1)K/N$ without being able to explain the derivation. The interviewer asks about the two phases separately precisely to filter out candidates who only memorized the formula.
2. Dropping the latency term entirely, then being unable to answer when asked “why does NCCL need tree algorithms at all?”.
3. Claiming ring all-reduce's communication overhead is effectively free because it can overlap with compute. Overlap only hides the cost; once communication time exceeds backward-pass time it becomes the bottleneck, and that crossover point is exactly where large-scale scaling breaks down.
4. Computing bytes directly from the parameter count, forgetting the precision multiplier: BF16 is 2 bytes per parameter, FP32 is 4 — these questions demand high numerical precision and it is very easy to be off by 2x.

## Key takeaways
1. Per-GPU communication volume: $\boldsymbol{2(N-1)K/N \approx 2K}$, almost independent of the GPU count — the fundamental reason data parallelism scales.
2. Latency term: $\boldsymbol{2(N-1)\cdot\alpha}$, growing linearly with the GPU count; for small messages NCCL switches to tree algorithms precisely to solve this.
3. Always convert the cost into bytes, not parameter counts; and always overlap the all-reduce with the backward-pass computation as much as possible, or performance will degrade as you add cards.

When the interviewer asks you to walk through the two phases precisely, step by step, it is precisely to filter out candidates who memorized the formula $2(N-1)K/N$ but cannot articulate the derivation.
If you ignore the latency term entirely, you will have no answer when asked “why does NCCL also provide tree algorithms?” — and that question is what separates the top candidates.

Another computational trap worth watching: calculating from the **parameter count** instead of converting to bytes; BF16 is 2 bytes per parameter, and forgetting to multiply by that 2 makes the final result off by exactly a factor of 2. These questions demand high numerical accuracy — one wrong step skews the whole result.


One bus-bandwidth trap worth spelling out: the 400GB/s quoted for an 8-card NVLink ring is the **bidirectional bus bandwidth of a single GPU**, not the rate of one unidirectional link; the ring algorithm uses both transfer directions at once.
Many people compute with the unidirectional link bandwidth and get a time 2x too conservative; the overly large result is at least safe from a caution standpoint, but the underlying understanding is wrong, and the overlap analysis goes wrong with it.
