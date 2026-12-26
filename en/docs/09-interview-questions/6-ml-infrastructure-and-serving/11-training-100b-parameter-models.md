<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/11.训练千亿参数模型方案.md sha256:1b1f32dbebb7f877cf7d44acaa49a4c8f7d3d7d34be127fccec07f293da15879 -->
# Question: We need to train a 100-billion-parameter model that cannot fit in a single GPU's memory. Design the data-parallel and model-parallel scheme.

**One-sentence summary (TL;DR): first compute the memory budget: 100B parameters, Adam optimizer states at 16 bytes/parameter, 1.6TB in total — already more than an entire 8-GPU node's memory, so the model state must be sharded across nodes. The overall scheme: tensor parallelism TP=8 within a node (on NVLink), pipeline parallelism PP across nodes to split the optimizer states into 64 pieces; wrap data parallelism DP around the outside to raise throughput, paired with ZeRO-1; then enable activation recomputation; finally analyze the pipeline bubble and communication overhead, so the scheme actually runs fast enough instead of merely fitting the model.**

## Design approach
Do the memory-footprint calculation on the whiteboard first, then lay out the technical options. The hard constraint of memory size determines the whole design, and what the interview tests is exactly whether you demonstrate that causal chain.
Pin down three premises first: the hardware (assume 80GB H100s, 8 GPUs per node, NVLink inside a node, InfiniBand between nodes), the target sequence length and batch size, and whether the binding constraint is wall-clock time or GPU count.

## Strong answer
### Step 1: Memory budget calculation
With a mixed-precision Adam optimizer, the optimizer states cost roughly 16 bytes per parameter. For 100B parameters the total state is 1.6TB, activations not yet included. Converted into GPU memory: 1.6TB ÷ 80GB — storing the optimizer states alone takes the memory of 20 GPUs, with no room reserved for activations and not a single token trained yet. This calculation is the foundation of everything that follows; once you do it, a vague “we need a parallel scheme” becomes the inevitable choice under a hard constraint.
A GPU has 80GB, a node has 640GB in total. Even using the entire 8-GPU node, 1.6TB of optimizer states does not fit (1.6TB > 640GB); **sharding the model state across nodes is mandatory, not optional**. Activations take additional memory: hidden dimension about 12k, roughly 80 layers, sequence length 4k — even with a very small micro-batch, per-GPU activation memory reaches tens of GB if you do nothing about it.

### Step 2: Sharding the model state
Three parallelism techniques that can be combined:
- **Tensor parallelism TP=8, within a node**: the weights are BF16, 200GB in total; split eight ways that is 25GB per GPU. The all-reduce that tensor parallelism needs at every layer runs over NVLink at 900GB/s, so the communication cost is manageable.
- **Pipeline parallelism PP=8, across nodes**: each pipeline stage holds 1/8 of the layers, further reducing per-GPU weight memory (down to about 3GB); more importantly, the optimizer states are split by `TP × PP = 64`, and 1.6TB ÷ 64 = 25GB per GPU. The model state now fits, with memory left over for activations.
- **Data parallelism, on the remaining dimension, to raise throughput**: 1024 GPUs in total, `DP = 1024 ÷ (8 × 8) = 16`. On the data-parallel dimension, ZeRO-1 also shards the FP32 optimizer states, saving more memory; in steady state ZeRO-1 adds almost no communication traffic, so the overhead is low.

```mermaid
flowchart TD
    A["100B parameters<br/>16 B/parameter = 1.6 TB<br/>optimizer states"] --> B["TP=8 (NVLink within a node)<br/>weights 200 GB / 8 = 25 GB/GPU"]
    B --> C["PP=8 (across nodes)<br/>optimizer states / (TP×PP=64) = 25 GB/GPU"]
    C --> D["DP=16 + ZeRO-1<br/>raise throughput + shard FP32 optimizer states"]
    D --> E["Activation recomputation<br/>micro-batch size set by throughput"]
```

Turn on **activation recomputation**: keep only the activation tensors at stage boundaries and recompute the intermediate activations in the backward pass, at the cost of roughly 30% extra compute; the micro-batch size is then no longer capped by OOM and is decided by throughput requirements.

#### State summary table, step by step
| Stage | Memory required | Per-GPU footprint after this step |
| ---- | ---- | ---- |
| 100B parameters, Adam states at 16 B/parameter | 1.6TB total (> 640GB per node) | Does not fit |
| TP=8 within a node | BF16 weights 200GB /8 | 25GB/GPU (weights) |
| PP=8 across nodes | 1.6TB optimizer states / (TP×PP=64) | 25GB/GPU (optimizer states) |
| DP=16 + ZeRO-1 | FP32 optimizer states sharded across 16 DP ranks | Fits in memory, space reserved for activations |

### Step 3: Optimize for speed, not just for fitting the model
Pipeline bubble: with PP=8, the bubble fraction is about `7/m`, where m is the number of micro-batches in flight in the pipeline. So we set m≥64, combined with 1F1B (1-forward-1-backward) or interleaved virtual stages, pushing the bubble fraction below 10%.
Communication audit, item by item:
1. TP's all-reduce: large volume, but it runs over NVLink with ample bandwidth;
2. PP sending and receiving activation tensors at stage boundaries: one micro-batch's boundary tensor is ≈ sequence length × hidden dimension × 2 bytes ≈ 4k ×12k ×2 ≈100MB, point-to-point, can overlap with compute, and behaves well over InfiniBand;
3. DP's gradient reduce-scatter / all-reduce: about 2 bytes per parameter shard, can overlap with the backward computation.
Say this proactively in the interview: you must verify the DP all-reduce's communication time and confirm it hides within the backward-pass compute time.

### Step 4: Fallback options
Pure FSDP (no TP, no PP) also fits the model at this scale and is simpler to operate; its weakness: if the network bandwidth cannot hide the per-layer all-gather communication behind compute, or full-layer activations put too much pressure on memory, FSDP's efficiency drops.
My preferred scheme: on an IB network, default to 3D parallelism (TP+PP+DP); if the team is short-handed and ops resources are limited, fall back to FSDP/HSDP. Also name the mature industry implementations — Megatron-LM, DeepSpeed, Megatron+NeMo — rather than hand-rolling one from scratch.

Additional points:
Global batch size and learning-rate scaling affect model quality and constrain the data-parallel degree; you must design a checkpoint-and-resume strategy, because a 1024-GPU training run is certain to hit node failures; and before the real large experiment, validate the whole parallel layout at 1/10 scale.

## Follow-up questions interviewers will most likely ask
1. **Why does tensor parallelism TP stay inside a node instead of crossing nodes?**
TP's per-layer activations all-reduce on the critical path; NVLink offers about 900GB/s while a single IB NIC has only about 50GB/s — a gap of nearly 18× — and communication like that is very hard to hide behind compute.

2. **What if I only give you 256 GPUs?**
The memory arithmetic is unchanged; only the DP degree shrinks. Throughput falls roughly linearly and the memory sharding scheme barely changes. This answer shows the scheme is constraint-driven, not a memorized fixed recipe.

3. **What changes if the sequence length becomes 32k?**
Activations and attention become the memory bottleneck; you need sequence parallelism / context parallelism plus a more aggressive activation recomputation strategy, and the original memory arithmetic assumptions no longer hold.

4. **How do you determine the micro-batch size?**
First pick the largest micro-batch that fits in memory after activation recomputation; then tune the number of in-flight micro-batches m, trading off pipeline bubble overhead against all-reduce communication-bucket efficiency; this parameter is tuned by measurement, not derived purely from formulas.

## Common mistakes
- Listing buzzwords right away without computing the memory budget: opening with “use ZeRO-3+Megatron” and no memory math behind it is the answer most likely to be rejected;
- Forgetting the optimizer states (Adam adds 12 bytes/parameter of FP32 moments and variance) and assuming the model “more or less fits” — the error can reach 8×;
- Stopping once the memory sharding is designed, without considering pipeline bubbles, communication overhead, or failure recovery, as if a running training job could never break;
- Proposing cross-node TP shows the candidate has never traced what each collective actually costs on the physical network.

## Key takeaways
1. Compute the memory budget first, then talk technique names: the 1.6TB of optimizer states forces cross-node sharding — the source constraint of the entire scheme;
2. The standard layout: TP=8 over NVLink within a node, PP splits across nodes, and DP+ZeRO-1 on the outermost layer;
3. A complete answer must include: the pipeline bubble calculation, an analysis of each collective's communication cost, and a failure-recovery plan.

---

When you introduce pipeline interleaving, the bubble formula has to be recomputed: with v virtual pipeline stages, the bubble fraction is approximately $\boldsymbol{(PP-1)/(m \times v)}$. But every additional virtual stage adds one more point-to-point communication; you are trading more traffic across the network boundary for a smaller pipeline bubble. For example, with PP=8 and v=4, each micro-batch's communication traffic quadruples; that is usually acceptable over InfiniBand, but you cannot assume the interleaved scheme is free — evaluate the communication cost up front.
