<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/17.保障持续数周的训练任务稳定运行.md sha256:3073aad7a77dcf7093edf9523e942dadff059d28680fc310e0ff936797e80761 -->
# How do you keep a multi-week training job running stably through hardware failures and stragglers?


> **TL;DR**: At 16000-GPU scale, a synchronous training job hits a failure every few hours. So design the system treating failures as the normal case, not the exception. The plan has three pillars:
> 1. High-frequency asynchronous sharded checkpointing to cut the amount of completed training work that gets lost (the Young/Daly formula gives an optimal interval of about $\sqrt{2 \times \text{MTBF} \times \text{checkpoint overhead}}$, typically around 15–20 minutes);
> 2. Automated failure detection, hot spare nodes, and the NCCL watchdog timeout to shorten downtime;
> 3. Evicting stragglers and rolling back on loss anomalies so performance never degrades silently.
> Track **goodput (productive training time / total wall-clock time)** as the metric, targeting 90%–95%.

## How to approach it
Start with the failure math: it reframes the problem from “how do we handle errors” to “design as if a failure lands every few hours”. Then come the three pillars: reducing lost training work (checkpointing), shortening downtime (automated detection and restart), and preventing silent degradation (stragglers and silent data corruption, SDC). Real measured numbers from published large-scale training runs make the plan far more convincing.

```mermaid
flowchart LR
    A["Training job (16k GPU)"] --> B{Failure or straggler?}
    B -->|Failure/hang| C[NCCL watchdog / heartbeat check]
    C --> D[Flag the bad rank]
    D --> E[Replace with hot spare, node pre-boot check]
    E --> F[Load checkpoint, resume training]
    F --> A
    B -->|Loss anomaly / SDC| G[Roll back to a known-good checkpoint<br>Blacklist the bad node]
    G --> F
    A --> H[Async sharded checkpoint<br>about every 20 minutes]
    H --> A
```

---

## A strong reference answer
Cluster scale determines the failure rate, so it is worth running the failure math — the result is usually more sobering than intuition.
A single GPU with a 2-year MTBF sounds reliable; but run 16000 of them at once:
$16000 \div (2 \times 365) \approx 22$ GPU failures per day — **the GPUs alone** fail roughly once every 65 minutes, before counting HBM errors, NICs, optical transceivers (a frequent failure point), and storage problems.
Meta's published Llama 3 numbers: 466 interruptions over 54 days (about 8.6 per day, 78% hardware-related). That is actually better than a GPU-only estimate — their real MTBF is higher, and guardrails intercepted some of the failures. But the order of magnitude is clear: at this scale, some component is always broken. A system that treats failure as the exceptional case spends most of its time unavailable.

A synchronous training job is one giant single-point-of-failure chain: any rank dying stalls everyone. So the design goal is not “zero failures” but **a short MTTR and minimal loss of already-completed training work**.

Checkpointing is the core tool. The classic Young/Daly approximation: optimal checkpoint interval $\approx \sqrt{2 \times \text{MTBF} \times \text{checkpoint overhead}}$.
Example: cluster-wide MTBF of 3 hours and a 1-minute checkpoint gives an optimal interval of about 19 minutes — far more frequent than intuition would pick.
That makes lowering checkpoint overhead a core engineering goal in its own right: use **asynchronous sharded checkpoints** — each process snapshots its own parameter shard to local NVMe in seconds (training continues immediately), and a background process replicates the data to object storage.
The checkpoint must include optimizer state, the LR scheduler, RNG state, and the most commonly forgotten item, the **dataloader position**; otherwise every restart silently re-trains a slice of recent data.
Cost estimate: at 1 minute per checkpoint every 20 minutes, 16000 GPUs make that overhead expensive; keeping the total cost of checkpointing + restarts + re-training within 5% of wall-clock time is a reasonable, acceptable target.

Failure detection and restart must be fully automated. With a failure every few hours in a two-month job, human babysitting is unrealistic. You need:
- NCCL watchdog timeout: turns a hung process into a quickly localizable failure (hangs are worse than crashes — 16000 GPUs all spin in place while the dashboard reads 100% utilization);
- Per-rank heartbeats and per-step timing telemetry: pinpoint exactly which process is at fault;
- Health-checked hot spare nodes: the scheduler swaps in a replacement and relaunches the job without queueing for resources;
- A pre-admission health check (GEMM + NCCL connectivity test) before a node rejoins the cluster: flaky nodes tend to fail again and again.

### Stragglers and silent data corruption (SDC)
Some nodes have not crashed but have already degraded: frequency throttling, HBM cell errors triggering ECC retries, NICs flapping and renegotiating down to lower speeds. In synchronous training the slowest rank sets the pace: one rank 5% slow makes all 16000 GPUs 5% slow.
Detection: track the per-rank compute-time distribution (a compute straggler shows up as one rank's kernel times stretching, with every other process waiting in collectives), and evict decisively once identified.

Then there is silent data corruption: a tiny fraction of GPUs return wrong results without raising any error, showing up as unexplained loss spikes or NaNs.
Defenses: loss-anomaly detection with automatic rollback to a verified-good checkpoint; periodic deterministic replay verification on a reference batch; blacklist nodes that fail repeatedly.

Also account for the recovery-time tail: the restart path includes scheduling latency, NCCL re-initialization at scale (minutes if done naively), checkpoint loading, and pipeline warm-up. Teams optimize this chain specifically (cached topology, parallel checkpoint reads), because with a failure a day, **restart latency** is a core determinant of goodput.

## Follow-up questions interviewers are likely to ask
- **Why synchronous training + restart rather than asynchronous/elastic training?**
  At frontier model scale, asynchronous SGD makes convergence very hard to control; the industry standard is synchronous training with cheap checkpoints and fast restarts; in some setups, elasticity is introduced at the data-parallel (DP) group granularity.

- **Where do checkpoints live, and how fast is the read/write path?**
  Write to local NVMe first (done in seconds), then replicate asynchronously to object storage. The full state of a 100B-parameter model is about 1.6 TB — synchronously pushing that to S3-style object storage every 20 minutes is a non-starter.

- **How do you tell a network straggler from a compute straggler?**
  Break down time by rank: a compute straggler shows up as a single rank with long kernel times; a network problem shows up as all ranks stuck waiting in collectives, with network counters (retransmits, PFC pauses) pinpointing the bad link.

- **How do you define the goodput metric?**
  Productive training time ÷ total wall-clock time; target ≥90%–95%. It folds checkpoint overhead, re-training, and restart latency into one number leadership can track.

## Common wrong answers
1. Saying only “save checkpoints periodically” with no interval math and no mention of checkpoint overhead; the Young/Daly trade-off is the heart of this question.
2. Forgetting to save dataloader state and RNG state, which makes post-restart training unreproducible and quietly shifts the data distribution.
3. Treating hangs like ordinary crashes, with no NCCL timeout and no per-rank localization: one bad NIC can leave 16k GPUs spinning for hours before anyone notices.
4. No automation story: at once-a-day failure rates, if restart depends on an on-call human, your real MTTR is “how fast can a person wake up” — frontier-lab interviewers weigh this heavily.

## Key takeaways
- The design goal is **a short MTTR and minimal lost training work**, not eliminating failures; Meta observed 466 interruptions over 54 days at 16k-GPU scale, about 78% hardware-caused.
- The Young/Daly formula sets checkpoint frequency; only by driving checkpoint overhead down (async, sharded, local NVMe) can you afford that frequency.
- Hangs are nastier than crashes: NCCL watchdog timeouts plus per-step timing telemetry are what turn a full-utilization-looking spin into a quickly localizable failure.

The Young/Daly interval assumes checkpoint cost is just the write, but at very large cluster scale the real cost often comes from the restart rather than the save: re-initializing NCCL across thousands of ranks, scheduler resource allocation, and pipeline warm-up dominate.

Example: a checkpoint write takes 30 seconds, but a restart takes 10 minutes. In that regime the true cost of one failure is the restart time; the optimization focus should be caching topology and hot spares to cut restart time, not chasing faster writes.
