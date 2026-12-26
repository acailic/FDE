<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/18.ML基础设施经验.md sha256:2cefe510caa4115fc6d787825e20bdddbead1d3e006452c665b57ef8afe02830 -->
# 18 What experience do you have with machine learning infrastructure (including distributed GPU clusters)?


**Key point in one line:**

Open by giving an honest, bounded ceiling of your real experience (for example: managed at most 64 GPUs on Slurm, owned an inference serving platform, never operated a 10k-GPU-scale cluster); then walk the stack layer by layer, marking each layer as **built and owned / used / understand the concepts**; close with one war story structured as: symptom → diagnostic tools → root cause → fix → quantified result.
Stating your limits honestly raises your credibility; inflated experience unravels quickly under follow-up questions.

**How to approach it**

Treat this question as a briefing you lead, not a quiz you passively sit through. The interviewer is assessing two dimensions: how large a cluster you have touched, and which layers of the stack you **owned** versus merely used. Follow-up questions will drill into whatever you describe most fluently.

So the answer should first draw your capability boundary, then walk the stack layer by layer, and finish with an operations war story backed by real numbers.

**Strong example answer**
Open with one sentence that sets the scope and the tone for everything after it:

> I have run distributed training on up to 64 GPUs on Slurm and owned the inference serving platform end to end; I have not operated a 10k-GPU-scale cluster.

Saying your scale ceiling candidly is a plus, not a weakness. Interviewers at companies like CoreWeave and xAI meet plenty of candidates every week who inflate their experience and unravel after one follow-up.


Then walk the stack layer by layer, being explicit about each one: **owned / used / understand the concepts**
- **Hardware/interconnect**: GPU models, interconnect choices (NVLink-only nodes vs IB/RoCE-based clusters), storage. Even just saying “our cluster is 8-GPU nodes on 100G Ethernet, which is why all our jobs run within a single node” shows you understand the logic of cluster interconnect.
- **Scheduling**: Slurm (partitions, coscheduling, preemption, fair share) or Kubernetes (device plugins, node pools, Volcano/Kueue job queues). How GPU resources get allocated and how contention is handled; if you built quota or priority policies, that counts as owned.
- **Training stack**: DDP/FSDP/DeepSpeed, checkpointing conventions, experiment tracking, failure detection and restart.
- **Serving stack**: vLLM/TensorRT-LLM/Triton, autoscaling triggers, your latency SLOs.
- **Observability and cost**: the metrics you actually monitor; on the training side MFU and step time; on the serving side TTFT, throughput, queue wait, GPU utilization, and cluster cost per GPU-hour. Being fluent on cost marks you as more senior.

Finally, tell one war story with a fixed structure: **symptom → diagnostic tools → root cause → fix → quantified result**
> A multi-node job ran 40% slower than expected; NCCL_DEBUG logs showed the collectives had fallen back to TCP over the management network because the IB devices were not exposed inside the container; after fixing the container's device mounts, scaling efficiency landed within 8% of linear.

A story like that beats any list of tools — you cannot fabricate it from reading documentation alone.

If the scale you have actually touched is small, lean on depth instead:
> I have only run single-node jobs, but I can explain exactly where GPU memory goes, and why we chose an FSDP-style sharding strategy when a single node ran out of memory.

Then talk about your understanding of typical large-cluster failure modes (stragglers, network congestion, checkpoint overhead). Labs hire for growth potential and honesty, not inflated breadth.


| Statement | What makes it credible |
| ---- | ---- |
| “I have used GPUs” | Very weak — almost everyone has run something on a single card |
| “I have trained on multiple nodes” | Which parallelism scheme you used, and why you chose it |
| “We hit a scaling bottleneck” | Where the bottleneck was: interconnect bandwidth, memory, stragglers, data loading |
| “I have debugged a hung job” | What it had to do with NCCL, and how you localized it |
| “I understand the cost model” | The utilization you actually achieved, not the theoretical peak |
| “One thing I would not do again” | The strongest possible close |

The last row of the table is the honest answer that sets you apart. Anyone can recite theoretical peak FLOPS; the numbers that reflect real operational experience are the model FLOP utilization you actually sustained, and the reason it could not go higher.

**Follow-up questions interviewers are likely to ask**
- “What is cluster utilization, and what drives it?”
Probes whether you think like a cluster owner: queue depth, idle GPUs, fragmentation from multi-GPU jobs, preemption behavior. Bring one specific inefficiency you observed and fixed.
- “A job dies at 2 a.m. — what do you do?”
How the failure gets detected, what mechanism or who restarts the job, and which intermediate state is lost. If you only say “the job auto-restarts from a checkpoint,” the interviewer will keep digging: how old was the checkpoint? Who absorbs the loss from this failure?


- “Slurm or K8s — why did your team pick what it picked?”
Any coherent rationale works; answering “not sure, that was the setup when I inherited it” marks you as a cluster user (which is fine, but then do not claim you built and ran the platform).
- “If your budget doubled, how would you rework the cluster?”
Tests whether you understood the original design's constraints or just used the system as given.

**Common misconceptions**

1. **Inflating scale**: claiming distributed training that was really single-node, or cluster management that was really job submission. Follow-up questions exist precisely to expose this kind of inflation, and the interview usually ends right there.
2. **Listing tools with no ownership and no war story**: just naming Slurm, K8s, vLLM, and Ray proves exposure, not capability.
3. **No quantified numbers**: GPU count, job size, utilization, queue wait, serving SLOs. Infrastructure people quantify by habit; an answer with no numbers is the most visible tell.
4. **Hiding gaps and bluffing**: “I have not used IB networking, but based on my experience with X, I know which metrics matter most to monitor” is far better than faking knowledge and bluffing your way through PFC tuning.

**Key takeaways**

1. State your scale ceiling up front; it frames every later question, and naming it candidly reads as maturity, not weakness.
2. Walk the stack layer by layer, explicitly marked: owned / used / understand the concepts; a bare tool list proves exposure, not capability.
3. Prepare one war story with quantified numbers (symptom, diagnostic tools, root cause, fix, result figures); it beats any tool list because it cannot be fabricated from documentation.

One small delivery trick that makes you sound senior: when you state your ceiling, beyond quoting the number, mention which failure modes you would watch first at the next tier of scale.

> “I have run 64 GPUs and never used an IB-based multi-node cluster, but the first monitoring I would add in that environment is the dispersion of per-process collective completion times.”

Said that way, a candid gap in your experience becomes proof that you understand the next tier of complexity — which is exactly what interviewers are probing for with their follow-ups.
