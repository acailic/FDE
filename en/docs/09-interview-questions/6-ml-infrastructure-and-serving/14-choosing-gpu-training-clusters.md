<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/14.gpu训练集群选择.md sha256:ca65262cbb6a4e69b46be406cd80ba07cecd097670b075619613f44d67ecca4e -->
# 14 For a GPU training cluster, how do you choose between InfiniBand and RoCE?

**One-sentence summary:**
Both support 400Gb/s RDMA, so this is not a choice decided by line rate; the core differences are packet-loss behavior, tuning effort, and the background of your ops team.
For a **dedicated training cluster** with no senior network engineering team, choose InfiniBand: it is natively lossless, has SHARP in-switch reduction built in, and runs NCCL stably out of the box.
Choose RoCE when any of the following holds: you already have a mature Ethernet ops team, you are at hyperscale where vendor diversity is a priority, or the fabric is a multi-purpose shared architecture.

## How to analyze it
The core insight: both aim at the same goal (building a near-lossless RDMA network for NCCL); they just take different implementation routes. The selection criterion is **operational maturity and ecosystem**, not raw bandwidth. Give a clear recommendation plus the conditions under which you would switch; this question has no room for the vague, useless answer “either works”. You can cite Meta's practice: at 24k GPU scale, Meta trained Llama 3 on both networks at the same time — a very persuasive data point.

> Flowchart:
> Starting decision: is it a **dedicated training cluster?**
> ✅Yes → next question: is there a mature Ethernet/SONiC team?
> &nbsp;&nbsp;&nbsp;&nbsp;❌No → choose InfiniBand (lossless, SHARP support) → runs NCCL stably out of the box
> &nbsp;&nbsp;&nbsp;&nbsp;✅Yes / hyperscale cluster → choose RoCE v2 (PFC + ECN/DCQCN) → heavy tuning burden, with PFC storm and incast (many-to-one congestion) risk
> ❌No (multi-purpose fabric) → choose RoCE v2 directly (PFC + ECN/DCQCN) → heavy tuning burden, with PFC storm and incast (many-to-one congestion) risk

```mermaid
flowchart TD
    A["Dedicated training cluster?<br/>Is it a dedicated training cluster?"]
    A -->|yes| B["Strong Ethernet/SONiC team?<br/>Is there a strong Ethernet/SONiC team?"]
    A -->|no (multi-purpose fabric)| C["RoCE v2 (PFC + ECN/DCQCN)<br/>heavy tuning burden, PFC storms, incast congestion"]
    B -->|no| D["InfiniBand (lossless, SHARP)<br/>natively lossless, SHARP support"]
    D --> E["healthy NCCL out of box<br/>NCCL runs stably out of the box"]
    B -->|yes, or hyperscale: team in place / hyperscale cluster| C
```

## A strong interview answer
Both support RDMA, both reach 400Gb/s on a single port, and with proper configuration both run NCCL very well.
The differences:

InfiniBand is a dedicated network designed for HPC/AI: credit-based link-level flow control, **lossless by nature**; latency of about 1–2 microseconds; routing handled centrally by the subnet manager; plus network-native enhancements, the most notable being SHARP. SHARP performs reduction computation inside the switch itself, cutting all-reduce communication traffic by roughly half. For training, it is nearly plug-and-play.
The cost: a single-vendor ecosystem (NVIDIA/Mellanox), with pricing and supply lead times bundled together; it is a separate network your network team most likely does not know, and it requires dedicated InfiniBand ops skills.

RoCE v2 is **RDMA running over standard Ethernet**. Its advantage is cost and operations: commodity merchant silicon, multiple vendors to choose from, and it reuses your existing Ethernet tooling and ops team.
But the pain point: RDMA demands losslessness while Ethernet was natively designed to allow packet loss; so RoCE leans on PFC and ECN/DCQCN to simulate “near-lossless”, and at large scale the tuning is extremely hard.
Its classic failure modes are well known: PFC storms and head-of-line blocking — one congested port freezes all same-priority traffic across the network; congestion-control parameters that work at 1k GPUs break when you scale to 8k; and incast congestion from MoE models' heavy all-to-all traffic is a prominent problem.
It is of course entirely viable: Meta ran two 24k GPU Llama clusters, one on RoCE and one on InfiniBand, deliberately as a controlled comparison; every major hyperscaler is now building giant RoCE fabrics (and Ultra Ethernet is tackling the same problem head-on), but the price of admission is professional network engineers tuning and maintaining it continuously.

A few secondary factors that affect real procurement:
rail-optimized topology and adaptive routing capability (both fabrics support them, but maturity differs across switch vendors), observability and telemetry (for pinpointing slow collectives), multi-tenant isolation (something cloud providers like CoreWeave weigh heavily), and whether your collective traffic profile actually benefits from SHARP's in-switch reduction.

My recommendation:
For a dedicated training cluster without a large network engineering staff, prefer InfiniBand. What you are buying is certainty — the fastest way to get NCCL running stably; compared with the cost of the GPUs in the cluster, the network premium is actually small (the network is roughly 10–15% of total cluster cost; when the network fails, the remaining 85% of the GPUs sit idle).
Switch to RoCE if any of the following holds:
you already have a mature Ethernet/SONiC ops team; you are at hyperscale where vendor diversity and supply-chain stability are the top requirements; the cluster is multi-purpose (carrying training, storage, and general east-west traffic at once); or your procurement rules cannot accept single-vendor lock-in risk.
Meta and the major public clouds are exactly in this situation, which is why in reality both options are deployed at scale.

### Selection comparison table
| Dimension | InfiniBand | RoCE |
| ---- | ---- | ---- |
| Flow control | Credit-based, link-level flow control | PFC (pause frames) |
| Losslessness | Natively lossless architecture | Pseudo-lossless via PFC+ECN/DCQCN |
| In-switch reduction | SHARP, halves all-reduce traffic | None |
| Tuning effort | Low; NCCL stable out of the box | High; PFC storms and incast congestion, parameters tend to break as scale grows |
| Cost | Single-vendor pricing, constrained supply lead times | Commodity merchant silicon, cheaper |
| Vendor lock-in | NVIDIA/Mellanox only | Multiple vendors available |

## Follow-up questions interviewers will most likely ask
- **“What exactly goes wrong with a poorly tuned RoCE network?”**
  PFC pause frames propagating hop by hop upstream (PFC storms), head-of-line blocking, DCQCN misconfiguration causing packet loss (NCCL timeouts, retransmission avalanches) or chronically low bandwidth utilization; the visible symptom is jittery training step times and slow steps that are hard to reproduce.
- **“Why does packet loss hurt RDMA far more than TCP?”**
  Traditional RDMA uses go-back-N retransmission: lose one packet and the entire sliding window has to be retransmitted; throughput falls off a cliff instead of easing down like TCP. Newer NICs support selective retransmission, which improves things, but compared with TCP, RDMA remains extremely sensitive to loss.
- **“What is a rail-optimized topology?”**
  Each node's i-th NIC connects to the i-th leaf switch. That way every GPU ring in NCCL crosses exactly one leaf switch and never touches a spine switch. Both fabrics can use this topology; and very often the topology design itself buys you more than the IB-vs-RoCE choice does.
- **“Is the choice different for inference clusters?”**
  Mostly the requirements loosen: inference traffic is mainly north-south traffic and KV cache movement, with no collectives at the scale of tens of thousands of GPUs; ordinary standard Ethernet is usually enough, and a high-performance RDMA network is only needed when prefill/decode are deployed separately from the KV cache.

## Common wrong answers
1. Arguing from bandwidth that “InfiniBand is faster”: at 400Gb/s per port the two are bandwidth-equal; the real differences are packet-loss behavior, tail latency, and operational complexity.
2. Giving a fence-sitting neutral answer: this question tests your engineering judgment — you must give a clear choice tied to the scenario.
3. Claiming you know RoCE but being unable to explain PFC/ECN/DCQCN: the interviewer will spot immediately that you do not.
4. Analyzing network limits up front, then assuming an infinitely fast, cost-free network when computing capacity and the parallelism scheme later: the interviewer will watch whether your logic stays self-consistent.

## Key takeaways
- At 400Gb/s ports the two are bandwidth-equal; the real decision axes are packet-loss behavior, tail latency, and operational burden.
- InfiniBand is natively lossless with SHARP in-switch reduction built in; RoCE simulates losslessness with PFC+ECN/DCQCN, and tuning at scale is the hard part.
- Dedicated training clusters default to InfiniBand; with a mature Ethernet team, a priority on supply-chain vendor diversity, or a multi-purpose shared network, choose RoCE — which is exactly why Meta has both in production.

---

> One more factor that rarely gets mentioned but matters a great deal in real procurement:
> SHARP's in-switch reduction **only takes effect on the collective operators that support it (all-reduce, broadcast)**.
> If your workload is heavy MoE with communication dominated by all-to-all, SHARP brings almost no benefit.
> When your traffic is mostly all-to-all rather than all-reduce, the focus of the IB-vs-RoCE choice shifts:
> it becomes a question of whose adaptive routing and congestion control are better, because that is the key to carrying incast many-to-one congestion traffic.
