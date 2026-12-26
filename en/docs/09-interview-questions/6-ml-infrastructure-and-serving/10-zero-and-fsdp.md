<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/10.ZeRo和FSDP.md sha256:a4b78f30c467a2ecae49a4f27f2d772fa16b1d5c1354547dfac475b96e6dbbe8 -->
# **What exactly do ZeRO and FSDP shard? How much GPU memory does each stage save? And where does gradient checkpointing fit in?**

---
## TL;DR (one-sentence summary)
With mixed-precision Adam, each parameter costs 16 bytes (2 bytes BF16 weights + 2 bytes BF16 gradients + 4+4+4 bytes FP32 master weights / first moment / second variance). ZeRO/FSDP shard these tensors step by step, in priority order of "big memory saving, small communication cost":
- Stage1: shard the optimizer states (almost no communication overhead)
- Stage2: additionally shard the gradients (communication about 2K)
- Stage3: additionally shard the parameters (communication about 3K, memory scales nearly linearly)
Gradient checkpointing is a separate optimization aimed at **activations**: it trades roughly 30% extra recomputation for memory savings.

## How to approach it
First understand the memory breakdown of mixed-precision Adam training: the classic “16 bytes per parameter”. Once that foundation is clear, ZeRO's three stages are essentially: **sharding each group of tensors in turn, ordered by the “memory saved / communication cost” ratio**. You also need to know each stage's communication overhead — a point many candidates miss but interviewers weigh heavily.

## Complete reference answer
Under plain data parallelism (Plain DP), every GPU stores the full set of mixed-precision Adam tensors for every parameter:
- BF16 weights: 2 bytes
- BF16 gradients: 2 bytes
- FP32 master weights: 4 bytes
- FP32 Adam first moment: 4 bytes
- FP32 Adam second variance: 4 bytes
> Total: **16 bytes per parameter** (activations are extra and not included)

So a 7B model already needs about 112GB of training state per GPU before you even count activations — over the memory limit of an 80GB H100. Across N data-parallel GPUs, all this duplicated storage is pure memory waste. ZeRO (DeepSpeed) / FSDP (PyTorch) eliminate the redundancy with tiered sharding:
- **Stage 1: shard the optimizer states (the 12-byte FP32 portion)**
  Per-GPU memory becomes $4 + 12/N$ bytes/parameter. Communication stays the same as plain DP (gradients are still all-reduced — implemented underneath as reduce-scatter — and the optimizer update runs locally on the shards)
- **Stage 2: additionally shard the gradients**
  Per-GPU memory becomes $2 + 14/N$ bytes/parameter. Per-step communication is still about 2K bytes, on par with DP; gradients are no longer globally all-reduced but reduce-scattered to the GPU that owns them.
- **Stage3 / full FSDP: additionally shard the parameters**
  Per-GPU memory becomes $16/N$ bytes/parameter. In the forward pass, each layer's weights must be all-gathered on the fly; in the backward pass the weights are gathered again (or kept) and gradients are reduce-scattered. Total communication ≈3K versus DP's 2K — 1.5× the communication cost, in exchange for memory that scales nearly linearly. FSDP uses prefetching to overlap the all-gather with compute; over NVLink and other high-speed interconnects the communication cost is mostly hidden, but on slow interconnects it is clearly visible, and if the model is not that large, Stage2 may actually work better.

```mermaid
flowchart TD
    A[Plain DP: every GPU stores 16 bytes/parameter] --> B[Stage1: shard optimizer states<br/>$4 + 12/N$ bytes, almost no extra communication]
    B --> C[Stage2: add sharded gradients<br/>$2 + 14/N$ bytes, communication ≈2K]
    C --> D[Stage3 / FSDP: add sharded parameters<br/>$16/N$ bytes, communication ≈3K]
    D --> E[Gradient checkpointing: an independent axis, optimizing activation memory]
```

### Stage-by-stage comparison
| ZeRO stage | What is sharded | Bytes per parameter | Communication overhead |
| ---- | ---- | ---- | ---- |
| Baseline / DP | No sharding (each GPU keeps a full copy) | 16 | ~2K (all-reduce) |
| Stage 1 | Optimizer states | $4 + 12/N$ | Same as DP |
| Stage 2 | + Gradients | $2 + 14/N$ | ~2K (reduce-scatter) |
| Stage3 / FSDP | + Parameters | $16/N$ | ~3K (1.5× DP) |

A concrete example: a 7B model, Adam optimizer, training on 8 GPUs. Under plain DP that is 112GB per GPU (it does not fit in memory); with full sharding on, the training state is only about 14GB per GPU. So fine-tuning a 7B model on an 8×A100 node, memory is no longer the bottleneck.

Gradient checkpointing targets another chunk of memory: **activations**. Activation memory scales with batch × sequence length × network depth, and ZeRO does not touch activations at all.
The idea: instead of keeping every layer's activations for the backward pass, store a checkpoint every k layers and recompute the intermediate activations during backward. Memory falls roughly with the checkpoint interval (the classic $\sqrt L$ scheme keeps only $O(\sqrt L)$ layers of activations); the cost is about 30% extra compute (most networks need one extra forward pass). Gradient checkpointing composes with FSDP and is the standard remedy when sequence length / batch size get large enough to OOM: compute is relatively cheap, HBM memory is expensive. Same idea as FlashAttention: trade FLOPs for memory.

## Decision criteria
- The model fits in DP memory: use plain DP
- The memory bottleneck comes mostly from optimizer states (the vast majority of cases): prefer Stage1/Stage2, at almost no communication cost
- Even the parameters themselves do not fit: use full FSDP / Stage3
- Activations are the memory bottleneck: gradient checkpointing; for very long sequences add sequence parallelism
- Cluster interconnect bandwidth cannot support Stage3's full communication: use hybrid sharding HSDP (shard within a node, replicate across nodes)

## Follow-up questions interviewers often ask
1. **Why does Stage1 have almost no communication overhead?**
Optimizer states are read and written only during the optimizer update, and the update itself is a local operation; sharding them adds no communication between iterations. Of the 16 bytes, 12 can be sharded at zero communication cost — so whenever you can use Stage1, turn it on.

2. **FSDP and tensor parallelism (TP) both shard parameters — what is the difference?**
FSDP temporarily gathers full layers and completes the computation locally (a memory optimization technique); TP splits a layer apart so multiple GPUs jointly compute parts of it, synchronizing activations throughout (a division of the computation). Their communication patterns and latency characteristics are completely different.

3. **When is CPU offloading a good fit?**
ZeRO-Offload / Infinity put the optimizer states (or parameters) into host memory / NVMe. Good for fine-tuning (each step takes a long time); in pretraining, PCIe bandwidth becomes the bottleneck and caps your speed.

4. **How do you fine-tune a 70B model on an 8×80GB node?**
First do the memory arithmetic: full Adam state is $70B \times 16 = 1120\mathrm{GB}$; even split evenly across 8 GPUs that is 140GB per GPU, far over the 80GB limit.
Solution: cut the optimizer-state cost — use LoRA/QLoRA (frozen base weights, 4-bit quantization) or a lightweight optimizer, plus gradient checkpointing.
QLoRA's memory win can be explained quantitatively: the base model at 4-bit quantization totals 35GB; the trainable adapters are only about 1% of all parameters, and that part gets full Adam, costing $0.7B\times16≈11\mathrm{GB}$, for about 46GB of total training state — far below the node's 640GB of total memory; versus 1120GB for full fine-tuning, that is a 24× reduction in memory.
The core logic: **the 16 bytes of Adam memory per parameter apply only to trainable parameters; reducing how many parameters you train works better than merely sharding them**. In the interview, do the byte accounting first, then propose the solution.

## Common misconceptions
- Reciting Stage1/2/3 from memory but unable to explain the underlying memory byte accounting
- Claiming ZeRO-3's communication is the same as DP's: it is actually 1.5× DP, and on slow Ethernet interconnects it clearly drags down per-step time
- Confusing FSDP with tensor parallelism TP (both get called “splitting the model”, but they are fundamentally different)
- Ignoring activation memory: you compute the parameter sharding down to the byte, yet cannot explain why long-context fine-tuning still OOMs after sharding

## Key takeaways
1. The 16-bytes-per-parameter memory breakdown makes the three ZeRO stages logically clear: shard the parts with the largest memory footprint and the lowest communication cost first
2. Stage1 has almost no communication overhead; Stage3 pays 1.5× DP's communication in exchange for memory that scales nearly linearly
3. ZeRO does not touch activations at all; gradient checkpointing is an independent tool that trades about 30% recomputation for activation memory

> This follow-up — **“how do you fine-tune a 70B model on an 8×80GB node”** — is really testing whether you do the memory byte accounting first and only then throw out a solution: full Adam's training state is 70B × 16 = 1120GB; even sharded, each GPU still gets 140GB, so at that point your only option is LoRA/QLoRA plus gradient checkpointing.
> Saying ZeRO-3's communication is “the same as plain data parallel DP” is wrong: it is about 1.5× DP, and on slow interconnects like Ethernet that gap shows up clearly in per-step time.
> A very typical blind spot: forgetting that activations themselves take memory. Even if you shard the 16 bytes of per-parameter state beautifully, you still cannot explain why long-context fine-tuning still runs out of memory (OOM).

> Stage3 has an easy-to-miss trap: the all-gather buffers themselves also occupy memory. While FSDP computes the current layer, it prefetches the next layer's weights, so at any moment memory holds two layers' gathered parameters plus the sharded parameters. If the model has oversized layers (a huge Embedding layer or a wide MLP, say), even when steady-state sharded memory is fine, the transient gathering can OOM. The fix is to wrap the big layers into their own smaller FSDP units.

> Sharding granularity is where many people trip: too coarse (a whole Transformer block as one FSDP unit) and each all-gather moves a huge amount of data that compute cannot hide; too fine (every linear layer as its own unit) and all-gather launch overhead explodes. The right granularity is usually one Transformer block, which is also the natural boundary for gradient checkpointing.
