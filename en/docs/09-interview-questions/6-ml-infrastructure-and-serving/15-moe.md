<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/15.moe.md sha256:656d6acb49b12288c4a90bab535b2b4ba051129b3a8b316e6339c7af6f44c4b0 -->
# How do you handle expert load balancing in MoE models? What happens if 90% of tokens get routed to 10% of the experts?


> TL;DR: Routing imbalance is self-reinforcing (hot experts receive more gradients, and the router steers away from the cold experts even harder); in synchronous training, step time is set by the most heavily loaded GPU. So load balancing has to be enforced actively — you cannot count on it to balance itself.
> Training-phase fixes: auxiliary load-balancing losses, capacity factors, or bias-based balancing (DeepSeek-V3 style);
> Serving-phase fixes: routing weights are already fixed, so you need replicas for hot experts and online rebalancing.

## How to approach it
Answer the hypothetical scenario first, because it exposes the underlying mechanics: routing imbalance is self-amplifying, and it directly determines step time — it is not merely an efficiency problem. Then cover the fixes in two blocks: **at training time (loss functions, capacity limits)** and **at serving time (replicas, rebalancing)**; the two call for completely different approaches. If a candidate conflates the two, chances are they have read only the Switch Transformer paper.

```mermaid
flowchart LR
    A[tokens] --> B["router (top-k)"]
    B -->|90%| C["hot experts (10% of all experts)"]
    B -->|10%| D["cold experts (90% of all experts, idle)"]
    C & D --> E[all-to-all dispatch]
    E --> F[step finishes at<br>slowest = hottest GPU<br>step end time is set by the slowest/most-loaded GPU]
```

Under a 90/10 skewed distribution the utilization histogram is extremely lopsided: a small number of hot experts carry far more load than the uniform-assignment baseline, while the vast majority of experts sit nearly idle.
```mermaid
bar
    title Expert load distribution
    x-axis hot 10% | cold 90% (nearly idle)
    y-axis load
    bar hot expert 1 high
    bar hot expert 2 fairly high
    bar remaining experts near 0
    line uniform-assignment baseline
```
> Note: step time is set by the most heavily loaded GPU; most of the rest of the GPU fleet sits idle waiting.

[1](https://github.com/VanGong1999/FDE/blob/main/docs/09-面试题/06-ML基础设施与Serving/1.jpeg)

## A strong reference answer
### Consequences of the 90/10 skew scenario
Experts are sharded across different GPUs (expert parallelism), and tokens are dispatched over all-to-all communication to the GPUs hosting the corresponding experts. If 90% of tokens flow to 10% of the experts, three layers of problems appear at once:
1. **System level**: the GPUs hosting hot experts receive roughly 9x their fair share of tokens; synchronous training must wait for the slowest card to finish, leaving the other 90% of GPU capacity spinning idle.
    A quick example to make this concrete: 8 experts spread evenly across 8 GPUs. With balanced load, each card processes 10% of the tokens and step time is set accordingly. Under a 90/10 skew, 2 hot experts each carry 45% of the traffic, so the hot GPUs do 4.5x the compute of the balanced case. Because execution is synchronous, **the whole training round takes 4.5x as long as the balanced case**. We buy hardware expecting MoE to deliver 8x the throughput of a dense model, but we only get 8/4.5 ≈ 1.8x — the hardware bill is unchanged, while the usable compute shrinks dramatically (simplified arithmetic, but the underlying mechanism is accurate).
    This **huge gap between theoretical and usable compute** is where MoE burns the most money. Load balancing is therefore not a nice-to-have optimization but a hard requirement at the budget level.
2. **Model level**: hot experts receive almost all of the gradient signal and keep getting better; cold experts barely get updated and keep getting worse. The router learns to avoid those poorly performing cold experts, routing concentrates further on a handful of experts, and a **rich-get-richer positive feedback spiral** forms. Balance has to be imposed actively — you cannot count on routing to even out by itself.
3. **Quality level**: if capacity limits are enabled, overflow tokens are dropped outright; the worse the routing skew, the more tokens get dropped, and model quality takes a direct hit.

---
### Training-phase toolbox
- **Auxiliary load-balancing loss (Switch / GShard approach)**: penalizes the product of each expert's token fraction and the router's average probability, pushing the router to spread tokens evenly. The weight coefficient matters: set it too high and the router ignores the semantic content of tokens and forces an even split; in practice the coefficient is small, around 1e-2.
- **Router z-loss**: keeps router logits from blowing up and stabilizes the softmax output, indirectly maintaining balanced routing.
- **Capacity factor**: each expert accepts at most `capacity factor × total tokens / number of experts` tokens per batch (typically 1.0–1.25 for training, higher values for inference/evaluation). Tokens beyond capacity are either dropped outright (the residual connection preserves that information) or routed to the token's second-choice expert. This mechanism bounds worst-case step time to the design envelope, at the cost of the quality loss from dropped tokens.
- **Alternative routing schemes (avoiding skew at the source)**
  - Expert-choice routing: experts pick the top tokens they will process, which is naturally balanced; the drawback is that some tokens may end up unprocessed.
  - Auxiliary-loss-free balancing: maintain an online-adjustable bias term per expert (the DeepSeek-V3 approach), which does not pollute the main training objective.

---
### Serving-phase toolbox
At inference time there is no loss function to steer routing, and the routing weights are frozen; real production traffic is skewed and shifts over time (domain drift makes different experts hot at different hours). So the levers become **placement strategies**:
- Replicate hot experts across GPUs, and pack multiple cold experts onto the same GPU;
- Periodically rearrange expert placement based on live routing statistics (DeepSeek's EPLB is a public reference implementation);
- Overlap all-to-all communication with compute to hide it;
- Treat per-expert token counts as a first-class production metric: **expert load skew is to MoE serving what cache hit rate is to a CDN**.

One more point: all-to-all communication is the other half of MoE's performance pain. It is latency-sensitive, highly prone to incast (many-to-one traffic congestion), and depends on high-speed interconnect across the cluster; dense models never put this much pressure on the network.

## Follow-up questions interviewers often ask
1. > If the auxiliary loss hurts the main task, why not just remove it?
    Answer: With no balancing constraint at all, routing always collapses onto a few experts. The modern mainstream approach is **bias-based balancing**, which leaves the main gradients untouched — not dropping the balancing mechanism altogether.
2. > Capacity factor 1.0 vs 2.0 — how do you choose?
    Answer: The trade-off is [dropped-token rate & model quality] vs [padding overhead in extra compute, all-to-all traffic, and worst-case latency]; production inference generally runs a higher capacity factor to avoid dropping tokens under real traffic.
3. > What is the fundamental difference between inference-time and training-time balancing?
    Answer: At training time you are **shaping the router itself**; at inference time you can only adjust expert placement. With routing frozen and traffic skewed, the only options are replicas and online rebalancing; the effective throughput you end up with depends on how well you can predict expert access hotness.
4. > What does expert parallelism imply for network design?
    Answer: Every MoE layer performs cross-node all-to-all communication — a latency-sensitive, congestion-prone pattern. Dedicated high-speed interconnect and communication/compute overlap stop being optional and become hard requirements.

## Common wrong answers
- Treating it purely as a modeling problem and mentioning only the auxiliary loss, without ever noting that step time is set by the hottest GPU — this is fundamentally a systems problem, and the system-level consequences are the point of the question;
- Not knowing that tokens get dropped once capacity limits are hit, and not realizing that load imbalance hurts model quality as well as throughput;
- Claiming the auxiliary loss also fixes inference-side balance: it cannot — routing is frozen at inference, so the only levers are placement and expert replicas;
- Never mentioning all-to-all communication. If your answer does not include this communication pattern, the interviewer will conclude you have never traced where MoE time actually goes.

## Key takeaways
1. Load imbalance is both a **quality bug** and a **throughput bug**: capacity limits drop overflow tokens, and synchronous step time is set by the most heavily loaded GPU.
2. At training time the levers reshape routing itself: auxiliary losses, capacity factors, or gradient-neutral bias balancing like DeepSeek-V3; at serving time the levers adjust deployment: hot-expert replicas and rebalancing driven by live statistics.
3. All-to-all communication is the other half of MoE's performance challenge: high latency and easy congestion. With expert parallelism, dedicated high-speed interconnect and communication/compute overlap are mandatory.


One more thing worth spelling out: the padding overhead a capacity factor introduces. Lowering the capacity factor to 1.0 bounds worst-case step time, but every expert's buffer is preallocated and padded to full capacity, **no matter how many tokens actually arrive**. Even a cold, idle expert still costs you all-to-all traffic and extra compute for that padding.
That is why grouped-GEMM MoE kernels that support ragged batches (no padding) are a genuine throughput win in their own right, independent of the routing-balancing approach.
