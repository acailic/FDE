<!-- en-source: docs/09-面试题/06-ML基础设施与Serving/7.GPU-payload.md sha256:f6e53b1ba3c0cb71f64cac48dc157931a5e54a9a704efa9739116d976b7368da -->
# Have you worked on ML GPU workloads?


> TL;DR: Answer order: **scope of work → scale → tech stack**, then tell one optimization story with quantified data; proactively and honestly mark the edges of what you know, because the interviewer will dig one level deeper right where you stop. What the interviewer remembers is the story (symptom, diagnostic method, fix, quantified result); inflating project scale is the fastest way to crash under follow-up questions.

## How to approach it
This question is a fork: your answer decides what the interviewer asks next. They will dig one level deeper exactly where you stop.
So fix your answer structure as: **scope of work → scale + hardware → tech stack → an optimization story with numbers**, and proactively, honestly mark the ceiling of your abilities. Never inflate.
In this interview the question that most easily punctures bluffing is: **which GPUs did you use, and how did you do performance profiling?**

```mermaid
flowchart LR
    A[Scope of work<br>training / inference / both] --> B[Scale + hardware<br>model size, GPU type/count]
    B --> C[Tech stack<br>FSDP, vLLM, Slurm, profiling tools]
    C --> D[One story<br>symptom → diagnosis → fix → measured result]
    D --> E[Honestly mark your limits<br>the interviewer digs deeper from there]
```

---

## A strong answer
A strong answer runs about 90 seconds and covers four points:
1.  **Scope of work**: training, inference, or both, and what you owned.
    ✅ “I owned the inference serving pipeline end to end” and “I just submitted training jobs to a shared cluster” read completely differently; either experience is fine — vagueness is what kills you.
2.  **Scale and hardware**: model size, GPU type, GPU count, single node or distributed.
    ✅ Example: “fine-tuning 7B~13B models on an 8x A100-80GB machine, serving inference in production on L4s” — very concrete; the interviewer calibrates the depth of the rest of the conversation against it.
3.  **Tech stack**: name the components you actually used.
    For example: PyTorch + FSDP / DeepSpeed; vLLM and TensorRT-LLM on the inference side; hand-written Triton kernels; Slurm or K8s for scheduling; Weights & Biases for experiment tracking.
    Naming the orchestration and profiling tools matters as much as naming the frameworks.
4.  **One story with quantified data**: the part that leaves the deepest impression. Fixed structure: **symptom → diagnostic method → fix → quantified result**
    > Example: our fine-tuning job looked GPU-bound, but Nsight Systems showed the GPU was waiting on the data loader for 40% of the training step time; we moved tokenization to offline preprocessing, sample throughput went from about 180 samples/s to 310 samples/s, and training time dropped from 11 hours to 6.
    > The emphasis belongs on the **diagnostic method** — that detail is what proves you actually did the work hands-on.

If your project experience is limited, say so plainly and put the weight on **single-GPU depth** instead of stacking up GPU counts:
> “I haven't done multi-node distributed training, but I've done complete single-machine GPU work: memory profiling, mixed-precision tuning, iterating on batch size to work through OOM; alongside that I studied X to understand the common failure modes in multi-node setups.”
Companies like CoreWeave and Together AI hire on one criterion: the candidate knows precisely where their real abilities end; if the inflated project experience falls apart after two rounds of follow-ups, it is an immediate reject.

If the interviewer invites you to add more, you can tell one more pitfall/incident story: an OOM investigation, a loss-turning-NaN debugging session, a CUDA version mismatch that took down serving across a whole cluster. These frontline scars are the seniority this question is really probing for.

---

## What interviewers dig into next
- "Which tools do you profile with, and what problems did you find?"
  Have real tools ready (Nsight Systems / Nsight Compute, the PyTorch Profiler, nvidia-smi, dmon), paired with real findings; “we looked at GPU utilization” means you only scratched the surface.
- "What is your GPU memory budget, and what is the memory spent on?"
  Training: model parameters, gradients, optimizer states, activations;
  Inference: model weights + the KV cache.
  Being able to break down memory usage is a strong plus. Take a 13B model with a mixed-precision Adam optimizer: BF16 parameters 26GB, BF16 gradients 26GB, FP32 master weights 52GB, Adam's two FP32 momentum terms 104GB — 208GB in total, the well-known **roughly 16 bytes per parameter**, activations not included.
  That one passage answers three follow-ups at once: why a 13B model does not fit on an 80GB card without sharding; what ZeRO/FSDP are actually sharding (mostly optimizer states); and why inference with the same model needs only 26GB of weights plus the KV cache.
  If you volunteer the memory breakdown for your own project, the interviewer stops pressing on project scale and switches to a deep discussion of the engineering with you.
- "Why this hardware?"
  Explain in terms of cost, availability, and memory requirements — for example: “we picked A100-80GB because a 13B model with Adam optimizer states does not fit a 40GB card without sharding.” That shows you made the sizing decision, rather than using whatever cards you were handed.
- "What incidents have you handled?"
  The interviewer wants frontline troubleshooting stories; prefer cases where you found the root cause over “we just restarted it and it went away” stories.

## Common mistakes
- **Inflating scale**: claiming distributed training experience when you simply ran a model across two cards with `device_map="auto"` — the interview basically ends there. These follow-ups exist precisely to screen out that case.
- **Listing frameworks with no field story**: reciting a pile of tool names without a complete “symptom → fix → numbers” story is no different from keyword-stuffing a resume.
- **No numbers anywhere**: throughput, memory, cost, training time — GPU engineering is quantified by nature; without any numbers it sounds like hearsay.
- **Ignoring cost**: senior engineers bring up cost unprompted — “this training run costs about 2000 dollars of compute, so we validated the approach on a 1B model first.” One sentence marks you as the person who owned the project, not just a user.

## Key takeaways
1.  Fixed answer structure: scope of work → scale → tech stack → quantified story; the case with data is the core of the answer.
2.  Proactively mark the ceiling of your abilities; the interviewer will keep digging right past the boundary you mark.
3.  Volunteer compute cost and your diagnostic methods; these two are the simplest way to tell “the person who owned the project” from “someone who just used the tools”.

> Key addition: in this track's interviews, the question that most easily exposes bluffing is "which GPUs did you use, and how did you profile?".
> If you claim distributed training experience but actually just ran `device_map="auto"` on two cards, the conversation ends quickly.
> What makes the story convincing is the **diagnostic method**, not the fix itself.
> Saying "Nsight Systems showed the GPU waiting on the data loader 40% of the time" proves you actually analyzed it; reciting tool names alone reads like resume keyword stuffing.
> Bringing in the cost arithmetic yourself (“this run is about 2000 dollars, so we validated on a 1B model first”) is the simplest way to make the interviewer see you as the project owner rather than a tool user.



> In these interviews, the cleanest signal of real depth is **breaking down the memory budget unprompted**.
> Anyone can say “we hit OOM”; but a candidate who can say parameters, gradients, optimizer states, activations — and that it is Adam's states that keep a 13B model off a 40GB card — has demonstrably run and profiled real jobs.
> The interviewer will dig deeper wherever you stop, so put your real limits after the quantified results, not before them.
