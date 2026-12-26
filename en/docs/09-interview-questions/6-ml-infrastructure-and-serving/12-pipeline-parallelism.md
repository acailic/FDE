<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/12.流水线并行.md sha256:d7b58b3a809f5b4774f46aa81a197b61bed6c551303b5542e8806a355a70c6e5 -->
# 12 Pipeline parallelism: does it run over the cross-node scale-out network, or only inside a single node? Map tensor parallelism (TP), pipeline parallelism (PP), and data parallelism (DP) onto the cluster's network topology.

> TL;DR (one-sentence summary): yes — pipeline parallelism **deliberately uses the cross-node scale-out network**, because it transfers only small point-to-point activation tensors at pipeline stage boundaries. This allocation logic follows from the traffic profiles of the three kinds: tensor parallelism does an all-reduce at every layer, so it must stay inside the NVLink domain (degree ≤8); pipeline parallelism and data parallelism both use the backend cluster network (PP because its traffic volume is tiny; DP because its all-reduce communication can overlap with the backward computation).

### How to approach it
Answer the literal question first: yes, pipeline parallelism intentionally runs over the cross-node scale-out network; then score points with the principle: **every parallelism strategy has its own traffic profile (traffic size × communication frequency × latency sensitivity)**, and we assign it to the cheapest network that can carry it. Also get the terminology straight — the distinction between the “scale-out network” and the “data-center front-end network” is itself part of what this question tests.

### Strong reference answer
First define the terms: a GPU cluster contains three completely different network domains:
1. **The scale-up domain**: NVLink/NVSwitch inside a single node (or an NVL72 whole rack), roughly 900 GB/s per GPU;
2. **Scale-out (the cross-node / backend compute network)**: InfiniBand or RoCE RDMA, connecting different nodes for training communication; the typical configuration gives each GPU its own 400 Gb/s (equivalent to 50 GB/s) NIC, optimized for rack-level traffic;
3. **The front-end data-center network**: ordinary Ethernet, used for storage, checkpoint resume, and cluster management. Training collective communication must **never run on the front-end Ethernet**; the real decision is the NVLink domain vs the backend RDMA network.

```mermaid
flowchart LR
    subgraph BackendFabric["Backend network (per-GPU NIC ≈50GB/s)"]
        PP["PP send/receive<br/>about 100MB at stage boundaries<br/>point-to-point, low volume, latency-insensitive"]
        DP["DP gradient all-reduce<br/>about 2 bytes/parameter<br/>can overlap with backward compute to hide latency"]
    end
    subgraph Node["Single node (scale-up domain: NVLink ≈900GB/s)"]
        TP["TP all-reduce at every layer<br/>local communication, latency cannot be hidden"]
    end
```

Now the traffic profile of each of the three kinds of parallelism:
- ✅ **Tensor parallelism (TP): NVLink only**
Tensor parallelism all-reduces activation tensors at every layer, for every micro-batch, in both the forward and backward passes; the total communication is enormous and sits on the critical path, with no compute available to hide the communication latency. Only the scale-up domain can carry this load.
The bandwidth gap from NVLink (~900 GB/s) down to the NIC (~50 GB/s) is **18×**; TP's all-reduce is on the critical path with no way to hide the latency, so this 18× gap lands directly on per-step training time. A concrete example: a TP all-reduce that takes 1ms over NVLink jumps to roughly 18ms if the TP group crosses nodes.
If a model has 80 layers and this happens for every micro-batch in forward + backward, the gap decides whether training runs normally or the GPUs spend most of their time waiting on the network.
So the TP degree is usually ≤8 (the NVL72 rack is the exception: it enlarges the scale-up domain and supports a larger TP, but the underlying principle is unchanged).

- ✅ **Pipeline parallelism (PP): over the cross-node scale-out network, and that is the right call**
PP only sends activation tensors point-to-point at the boundaries of adjacent stages. The traffic volume is moderate: for example, with sequence length 4k, hidden dimension 8k, BF16 precision, one micro-batch's activation tensor is about 64MB; that is roughly 1.3ms on a 400Gb/s NIC, and it naturally overlaps with the compute pipeline.
Pipeline parallelism was designed for cross-node use from the start; it is the parallelism dimension with the **highest tolerance for constrained bandwidth and latency**.

- ✅ **Data parallelism (DP): over the cross-node scale-out network**
DP's gradient all-reduce moves a lot of traffic (about 2 bytes per parameter per step), but it runs **only once per step** and can overlap with the backward-pass computation. It needs aggregate bandwidth, not ultra-low latency; a rack-optimized fat-tree network matches exactly that need, and topology-aware NCCL places the reduction rings within the same rack channel to avoid stealing bandwidth from the core switches.

> The classic deployment (Megatron style, 1024 GPUs): TP=8 (NVLink within a node), PP=16 (across nodes, one stage per node), DP=8 (over the backend network); the scheduler places the nodes of the same pipeline close together, and DP reduction rings align to rack channels.
> If the xAI interviewer asks where each collective physically travels: TP's all-reduce goes over NVSwitch; PP's send/receive goes over the NIC (ideally reachable in one hop); DP's all-reduce goes over the NIC and may cross multiple network tiers.

> A one-sentence summary you can recite directly: **tensor parallelism stays on in-node NVLink; pipeline parallelism and data parallelism go over the cross-node backend scale-out network. PP because its traffic is small, DP because its communication can be hidden behind compute.**

---
### Follow-up questions interviewers will most likely ask
1. “Why not the reverse — DP on in-node NVLink and PP across nodes?”
The allocation priority is ordered by **latency sensitivity**: tensor parallelism has the highest priority and must have the NVLink scale-up domain to itself, shared with no other communication. Once TP takes the NVLink domain, PP and DP can only run on the backend network; swapping PP and DP makes relatively little difference, so the real core of this question is TP.

2. “If PP stages are placed on opposite sides of an oversubscribed core switch, what goes wrong?”
The send/receive packets at stage boundaries get queued and blocked behind other tenants' traffic; the stall keeps propagating down the pipeline, forming **bubbles**. The fix is topology-aware, pinned placement of the job, not simply swapping in bigger NICs.

3. **Where does expert parallelism (EP/MoE) all-to-all communication go?**
Over the cross-node backend scale-out network; unlike PP, MoE's all-to-all is latency-sensitive and prone to traffic convergence (incast) — MoE is the workload that really stresses backend network design.

4. “Why does every GPU get its own dedicated NIC?”
So each GPU's DP/PP traffic can go straight onto the network, without multiple GPUs contending for a single NIC; GPUDirect RDMA lets the NIC and HBM transfer directly, bypassing host memory.

---
### Common wrong answers
- Assumption on autopilot: “pipeline parallelism should stay local, that is faster” — exactly backwards; PP is the parallelism dimension most tolerant of the network, and this mistake is so typical an interviewer spots it at a glance.
- Not telling the backend RDMA network apart from the front-end Ethernet, and claiming training traffic runs on the same Ethernet that stores checkpoints.
- Comparing only total bytes and ignoring frequency and overlapability: PP has the fewest total bytes; DP's traffic is heavy but it can be hidden; TP's traffic is heavy and **cannot be hidden at all**. Communication frequency and overlapability are what actually decide the network allocation.
- Missing the quantified numbers: NVLink ~900GB/s vs NIC ~50GB/s — the 18× bandwidth gap is the foundation of the entire argument; without that number it is subjective assertion, not rigorous reasoning.

---
### Key takeaways
1. TP must run on NVLink; PP and DP go over the backend RDMA scale-out network and **never on the front-end Ethernet**.
2. PP is the parallelism dimension most tolerant of the network (a few point-to-point sends) — the opposite of many people's intuition.
3. NVLink's bandwidth is 18× the NIC's; that is the core basis of this allocation logic, and you must mention that number in the interview.

> The NVL72 point — “the exception that proves the rule” — is worth digging into: once the scale-up domain grows to 72 GPUs, the TP cap is no longer 8; you can run TP and EP over the whole-rack NVLink domain. The underlying principle is unchanged; only the hardware form factor changed. If you answer “TP is always ≤8”, that view is stuck in the pre-Blackwell-rack era.
