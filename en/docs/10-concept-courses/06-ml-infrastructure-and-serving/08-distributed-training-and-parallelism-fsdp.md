<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/08-分布式训练与并行FSDP.md sha256:fe078c75f98ffe99ac593d970262fe8f76d309714e913f3e14d469c36829cb41 -->
# Distributed training and parallelism: FSDP

One-sentence intuition: when the model or the data is too big for one card to hold or to finish, split the compute across cards — data parallelism replicates the model and each copy works a different batch; tensor/pipeline parallelism splits the model; FSDP turns sharding into an evolved form of data parallelism that saves more memory.

## Intuition

The common parallelism dimensions:

| Strategy | What it splits | Typical use |
|------|--------|----------|
| DP (data parallel) | Data batches | The model fits on one card |
| DDP | One model copy per card + gradient sync | Standard multi-card |
| FSDP / ZeRO | Sharded parameters/gradients/optimizer states | A large model whose full optimizer state doesn't fit on one card |
| TP (tensor parallel) | Matrices within a layer | Huge layers; low latency favors fast intra-host interconnect |
| PP (pipeline parallel) | Stages across layers | Extremely deep/huge models |
| Hybrid | A combination of the above | Production-scale large training |

The idea behind **FSDP (Fully Sharded Data Parallel)** (close kin of the ZeRO family): each card holds only a shard of the parameters, all-gathers on demand before the forward/backward pass, then frees/re-shards after use — a large drop in per-card memory, at the price of more communication.

```mermaid
flowchart TB
  subgraph Rank0
    P0[Parameter shard 0]
  end
  subgraph Rank1
    P1[Parameter shard 1]
  end
  P0 -->|all-gather| F[Full layer, temporary]
  P1 --> F
  F --> C[Compute]
  C -->|reduce-scatter| P0
  C --> P1
```

Most FDE delivery is **inference**; you still need to understand training parallelism because clients want fine-tuning/domain adaptation, need GPU-hour estimates, and want a sanity check on whether a vendor's training plan is sound.

## Worked example (numbers/scenarios)

**Scenario A: 7B LoRA fine-tuning**

A single card or light DP is often enough; no need for complex TP. Priorities: data quality, evals, and a properly licensed base model.

**Scenario B: full-parameter 13B/70B**

| Option | Memory pressure | Engineering complexity |
|------|----------|------------|
| Full parameters on one card | Possible OOM | Low |
| DDP | Each card still holds the full model | Medium |
| FSDP | Drops significantly | Medium-high (configuration, ckpt) |
| FSDP + offline/CPU offload | Saves more, runs slower | High |

**Scenario C: communicating the budget**

The client asks "why 8×A100". Structure of the answer: parameters+optimizer+activations+batch → per-card requirements once FSDP is chosen → multiplied by data throughput time. Avoid just throwing out "the model is big".

## Trade-offs interviewers ask about

1. **FSDP vs pure TP**  
   - FSDP helps scaling and memory; TP is friendlier to single-step latency and huge matrices, but it needs good NVLink/topology.

2. **Full-parameter fine-tuning vs LoRA**  
   - Enterprises usually go LoRA: it saves memory and reduces catastrophic-forgetting risk; full parameters demand stronger parallelism and more data.

3. **Sharding harder to save memory vs a communication explosion**  
   - The finer the sharding, the chattier the communication. Profile first; don't blindly enable the most aggressive ZeRO stage.

4. **Self-built multi-node vs managed training**  
   - Managed is faster; self-built gives control and residency. Weigh data classification and team capability.

## How FDEs use this in the field

- **Ask the goal first**: is an adapter enough? Don't default to full-parameter distributed training.  
- **Checklist**: global batch, learning-rate scaling, mixed precision, gradient accumulation, resumable checkpoints, seeds.  
- **Environment**: multi-node wants homogeneous GPUs, networking (IB/RoCE), and the same image; see [GCP](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md).  
- **Artifacts**: after training, register in [model registry](../05-mlops-and-lifecycle/02-model-registry-and-promotion.md); don't write straight to production.  
- **Cost**: put GPU hours into the unit economics so fine-tuning doesn't play the budget to death.

## Related notes in this knowledge base

- Same track: [01 GPU memory](./01-gpu-memory-and-vram.md), [09 GPU architecture](./09-gpu-architecture-and-execution-model.md)  
- LLM: [LoRA and parameter-efficient fine-tuning](../01-llm-and-genai-fundamentals/17-lora-and-parameter-efficient-fine-tuning.md), [Catastrophic forgetting](../03-evaluation-and-ml-fundamentals/15-catastrophic-forgetting.md)  
- MLOps: [model CI-CD](../05-mlops-and-lifecycle/03-model-ci-cd.md)  
- Production: [AI cost and unit economics](../04-production-system-design/02-ai-cost-and-unit-economics.md)

## Recap

Distributed training is the art of trading memory against communication; FSDP makes "bigger models / bigger states" trainable across cards. FDEs use it to build sound plans and budgets, not to default to the flashiest parallelism. The next note builds intuition for the GPU execution model.


## Going deeper: five questions FDEs ask vendors

1. Full parameters or LoRA? Why?  
2. How are the global batch and the step count set? Is overfitting monitored?  
3. Which parallelism was used? Has communication become the bottleneck?  
4. What is the checkpoint frequency, and has failure recovery been drilled?  
5. How do artifacts pass the eval gate and enter the registry?  

An unanswerable "we trained it distributed across nodes" is just a cost center.

### Field checklist
- [ ] Does the task really need multiple nodes
- [ ] Mixed-precision/gradient-accumulation configuration recorded
- [ ] Data legality and residency
- [ ] Training budget capped
- [ ] The output bundle goes through promotion, not straight to production

### Common misconceptions
Going straight to full-parameter FSDP without trying LoRA first; heterogeneous multi-node setups; no evals, just watching the loss curve.


## Commonly confused points

- FSDP ≈ sharded data parallelism; it is not a guarantee of "faster" — more often it is "fits more".  
- With poor networking, FSDP can be a worse deal than LoRA on a single card with a smaller model.  
- DeepSpeed ZeRO and FSDP share the same family of ideas but differ in engineering APIs.

## 60-second interview answer

When the optimizer state doesn't fit on one card, use FSDP/ZeRO to shard parameters and states, trading communication for memory. In enterprise delivery I first argue whether LoRA is enough, then discuss full-parameter multi-node — and I require checkpoints, evals, and a budget cap.

## References and sources

- Original synthesis: a DP/TP/PP/FSDP comparison and LoRA-first field decisions.  
- Public PyTorch FSDP / ZeRO documentation and papers (concept level).  
- This knowledge base's notes on LoRA, cost, and registration.  
- Specific APIs change with framework versions; defer to the current documentation.
