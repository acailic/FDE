<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/8.TP-DP-PP.md sha256:1189e7464159e52ff074f1ff82a0bb7495613b583f568da476500cf314f00590 -->
# Compare data parallelism, tensor parallelism, and pipeline parallelism: when do you use each, and how do they combine into 3D parallelism?


**TL;DR**: organize the comparison around what each strategy communicates and how often:
- Data parallelism (DP): one gradient all-reduce per step (can overlap with compute, scales to thousands of cards)
- Tensor parallelism (TP): activation all-reduces inside every layer (heavy communication sitting on the critical path, so it generally stays within the NVLink domain, parallelism 2~8)
- Pipeline parallelism (PP): activations transferred only at pipeline stage boundaries (low communication cost, insensitive to network latency, but it produces pipeline bubbles)
Frontier large-model training combines the three, following these communication constraints, into **3D parallelism**.

## How to approach it
Do not recite definitions in isolation. Organize the comparison around two dimensions: **what is being split**, and **what gets communicated (communication volume, communication frequency, latency sensitivity)**.
The communication dimension determines how the three parallelisms map onto real hardware; it is how interviewers tell apart someone who only read the Megatron paper from someone who has actually run this training stack.

## A high-scoring answer
### Data parallelism (DP, Data Parallelism)
Each GPU holds a full copy of the model; each process handles a different batch of data, and every step ends in a gradient all-reduce.
**Communication**: one all-reduce over all gradients per step (about 2 bytes per parameter in BF16), which can overlap with the backward-pass computation.
✅ When to use: the default first choice whenever the model fits in one GPU's memory; scales to thousands of processes; its sharded variants (ZeRO / FSDP) break past the “model fits on one card” memory limit.

### Tensor parallelism (TP, Tensor Parallelism)
Megatron-style: split the weight matrix of each GEMM within a layer across multiple GPUs (column-split first, then row-split, so every MLP block and every attention block incurs one all-reduce each).
**Communication**: activation all-reduces in every layer, for every microbatch, in both the forward and backward passes.
The communication volume is very large and sits on the critical path of the computation, so the latency cannot be hidden. TP therefore generally runs inside one machine's NVLink (about 900GB/s) and almost never crosses an InfiniBand network.
✅ When to use: a single layer, or the whole model, is too big for one card; or you want to cut per-card compute latency; typical parallelism 2~8, matching the size of the NVLink GPU domain.

### Pipeline parallelism (PP, Pipeline Parallelism)
Split by model depth: consecutive layers form a pipeline stage placed on different nodes; microbatches flow through the stages one after another like an assembly line.
**Communication**: point-to-point activation transfers only at stage boundaries; moderate data volume, highly latency-tolerant.
Its cost is not bandwidth but the **pipeline bubble**: while the pipeline fills and drains, some stages' GPUs sit idle.
Bubble overhead, approximately:
> Relative to effective compute time: $\text{overhead} \approx \dfrac{\text{stages}-1}{\text{microbatches}}$
> Relative to total wall-clock time: $\text{overhead} \approx \dfrac{\text{stages}-1}{\text{microbatches}+\text{stages}-1}$

Hence you need many microbatches in flight; 1F1B scheduling and interleaved virtual stages cut the bubble overhead further.

## Diagram of the parallelism nesting (Mermaid)
```mermaid
flowchart TD
    subgraph DP["DP: across machines' interconnect fabric (overlap-friendly all-reduce)"]
        subgraph PP["PP: across nodes (point-to-point activation transfers)"]
            subgraph TP["TP: inside one NVLink machine (all-reduce within each layer)"]
                GPU0[GPU 0]
                GPU1[GPU 1]
                GPUdots[...]
                GPU7[GPU 7]
                GPU0 --- GPU1 --- GPUdots --- GPU7
            end
        end
    end
```

## 3D parallelism
3D parallelism combines the three in the order their communication constraints dictate:
**TP innermost (inside an 8-card NVLink island), PP across nodes (cheap point-to-point traffic over the cluster network), DP outermost (also across the cluster network, with gradient all-reduces that overlap the backward computation)**.
A Llama 405B-scale example: TP=8, PP=16, DP set by the remaining cards, e.g. $8\times16\times16=2048$ GPUs.

**The decision process**
1. Model fits in one card's memory: plain DP only
2. It does not: try FSDP first (the simplest); if FSDP's communication or memory behavior is poor, move up to TP (at most 8)
3. Memory still short, or DP parallelism already maxed out: stack PP on top
4. Finally set the microbatch count to keep bubble overhead within ~10%

This decision logic becomes far more convincing when you verify it against real model sizes. One rule of thumb: **the training state takes 16 bytes per parameter**, enough to estimate memory upfront.
> Example: Llama-70B on 64 H100s (80GB):
> $70\mathrm{B} \times 16\mathrm{byte}=1120\mathrm{GB}$ of parameters, gradients, and optimizer states in total; sharded across 64 cards with FSDP that is about 17.5GB per card, leaving plenty of room for activations — plain FSDP fits comfortably, no complex layout needed.

> The same cluster running the 405B model:
> Total training state $6480\mathrm{GB}$; across 64 cards, states alone need 101GB per card — over the card's capacity, activations not even counted; TP+PP only redistributes those 6480GB, it does not reduce the total, and 64 cards hold at most 5120GB — it simply does not fit.
> So the plan is completely different:
> At least 81 cards are needed just to hold the training state; with 128 cards each gets 50.6GB, finally leaving room for activations; or compress the state with an 8-bit optimizer or CPU offloading; then choose the layout: intra-island TP + cross-node PP, the mainstream arrangement for 405B-class models.

Interview point: “which parallelism to choose” is not a matter of taste — you can compute it before ever touching the cluster; being able to walk through this arithmetic is what shows you have not just memorized layouts.

One more line: MoE's expert parallelism (All-to-All routing) and context parallelism for long sequences are the 4th and 5th dimensions of parallelism in modern frameworks.

## Comparison table
| Strategy | What is split | Communication volume | Communication frequency | Typical parallelism | Where it runs |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Data parallelism DP | Splits the batch; the model is fully replicated | Gradient all-reduce, about 2 bytes/parameter | Once per step (overlappable) | Thousands | Across machines' high-speed interconnect |
| Tensor parallelism TP | Splits each GEMM's weight matrix | Activation all-reduce, heavy | Every layer, every microbatch, forward + backward | 2~8 | Inside one machine's NVLink |
| Pipeline parallelism PP | Splits by model depth into stages | Activations at stage boundaries, point-to-point | Only at stage boundaries | Matches the node count | Across nodes |

## Follow-up questions interviewers ask
- Q: Why does TP stay inside NVLink while DP can cross the network?
  A: Look at "communication frequency + whether it can overlap", not just byte counts. TP does an activation all-reduce on the critical path every layer, with no way to hide the latency; DP synchronizes gradients once per step, and that traffic can hide behind the backward-pass computation.
- Q: With 8 pipeline stages and 32 microbatches, what is the bubble overhead?
  A: Relative to effective compute: $(8-1)/32 \approx 22\%$; as a share of total wall-clock time idle: $7/(32+8-1)\approx18\%$. That is with naive scheduling, which is why you raise the microbatch count, or use interleaved virtual stages, to shrink the bubble.
- Q: Why not just use FSDP everywhere?
  A: Past a certain scale, per-card shards get so small that all-gather latency dominates; and the activations of huge layers still blow up memory. From roughly a few hundred cards and 100B parameters up, hybrid sharding / TP+PP works better.
- Q: Which one for inference?
  A: Mainly TP (sometimes PP added for very large models); DP just adds replicas to scale throughput. Inference targets latency and KV-cache memory and needs no gradient synchronization — different from training.

## Common mistakes
1. Reciting the definitions correctly but failing on **when to use which** — which is what the question actually asks. The shortest decision chain: fits on one card → DP; a single layer too big → TP; model too deep, across nodes → PP.
2. Ignoring communication frequency: comparing only bytes transferred and concluding PP is expensive; on the wire, PP is actually the cheapest of the three to communicate.
3. Believing PP saves compute: PP only saves memory; it introduces bubble overhead; its value is enabling bigger models and bigger batches, and thus higher throughput.
4. Not mentioning that the three can be combined: frontier training is all 3D parallelism (4D with MoE); treating the three as mutually exclusive options is pre-2019 thinking.

## Key takeaways
Ordered by communication characteristics:
DP: one synchronization per step, overlappable;
TP: synchronization every layer, latency cannot be hidden;
PP: communication only at stage boundaries, low cost.

TP must stay inside the NVLink domain (parallelism 2~8); PP and DP are the two dimensions that span the cluster network.
The nesting order of 3D parallelism: **TP nested inside PP, PP nested inside DP**; the layout is dictated by the hardware constraints each collective communication can tolerate.

---


The classic question separating candidates who "read the Megatron paper" from those who "actually ran it": **why does TP run on NVLink while DP can cross the network?**
The heart of the answer: **communication frequency × whether it can overlap**. TP's per-layer activation all-reduce sits on the critical path; DP's gradient all-reduce happens once per step and can hide behind the backward computation.
Many candidates look only at bytes transferred and conclude pipeline parallelism is expensive; on the wire, PP is in fact the cheapest of the three. Treating the three parallelisms as mutually exclusive options instead of composing them into 3D parallelism (4D with MoE) marks your knowledge as out of date.


This communication-first framework slightly underestimates the importance of sequence parallelism: once sequence length passes roughly 16k, activation memory and the all-reduces inside attention become the bottleneck, and TP and SP are often used together in the same NVLink domain. The tidy three-dimensional picture of "TP inside PP, PP inside DP" gains a fourth dimension, one that competes for the network resources cluster scaling relies on.
