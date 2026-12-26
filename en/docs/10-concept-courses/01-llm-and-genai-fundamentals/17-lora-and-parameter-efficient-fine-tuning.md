<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/17-LoRA与参数高效微调.md sha256:06d6b7c2badc08cab8027ca4aa69c715cf9150fda52dea3ce4bd351cd197b5fa -->
# LoRA and parameter-efficient fine-tuning

One-sentence intuition: don't retrain the full hundred-billion-scale weights every time — use low-rank adapters to capture the task-specific increment, making fine-tuning cheaper, pluggable, and able to serve many tenants side by side.

## Intuition

**PEFT (Parameter-Efficient Fine-Tuning)** freezes the body of the large model and trains only a small set of added parameters. **LoRA (Low-Rank Adaptation)** is the flagship: for a given weight matrix \(W\), learn \(\Delta W = BA\), where \(B,A\) are low-rank (rank \(r \ll\) the original dimensions); at inference time it can be merged back into \(W\) or kept as a plugin.

Why it works (intuition): task shifts usually live in a low-dimensional subspace; full fine-tuning is both expensive and good at destroying general capability (catastrophic forgetting).

| Method | Idea | Notes |
|------|------|------|
| Full fine-tuning | Update all parameters | Highest ceiling, expensive, hard to keep many versions |
| Adapter | Insert small bottleneck layers | Slightly increases depth |
| Prefix / Prompt tuning | Tune soft prompts | Extremely light, limited capability |
| **LoRA / QLoRA** | Low-rank bypass | The most used in the ecosystem |
| QLoRA | Quantized base + LoRA | Trainable even on consumer VRAM |

```mermaid
flowchart LR
  X[Input] --> W[Frozen W]
  X --> A[A matrix]
  A --> B[B matrix]
  W --> Y[Output]
  B --> Y
```

## Worked example (numbers/scenarios)

**Scenario: brand support tone**  
Base model 7B, LoRA rank=16, target modules the q/v projections. Data: 20,000 high-quality conversations. Result: tone hits the bar, facts still come through RAG — exactly "fine-tune the behavior, retrieve the knowledge".

**Scenario: multi-tenant**  
Ten customers, ten LoRAs, one base, hot-swappable adapters. Note: when inference batches mix tenants, the engine has to support adapter switching, or you split into separate serving pools.

**Scenario: QLoRA**  
Training 7B–13B-class models on one 24GB card is feasible (depending on sequence length and batch). The price: somewhat slower training, and quantization and learning rate must be chosen carefully.

Failure example: using LoRA to "memorize" the product price list — the moment a price changes, it all breaks. Use RAG.

## Trade-offs interviewers ask about

1. **LoRA vs. full fine-tuning**  
   - LoRA: cost, many versions, rollback.  
   - Full: consider it for very large distribution shifts or when research is chasing SOTA.

2. **Is bigger rank always better?**  
   - Too large approaches full fine-tuning's cost and overfits easily; too small underfits. Sweep 8/16/32 on a validation set.

3. **Merge vs. not merge**  
   - Merged: zero extra structure at inference.  
   - Unmerged: flexible with many adapters.

4. **Is alignment still needed after fine-tuning?**  
   - Domain data can bring out harmful patterns; run a safety regression.

## How FDEs use this in the field

- Prove that prompt/RAG is not enough first, then request the fine-tuning budget and data hours.  
- Data card: provenance, license, PII, eval isolation.  
- Releases: adapter version + base version + prompt version, bound as a triple.  
- Rollback: detaching an adapter in one click beats rolling back full weights.  
- Measuring success: task metrics, general-capability spot checks, and safety probes — all three.

### Practical training notes

- Learning rates are usually above the full fine-tuning rule-of-thumb range; the sweep must be redone.  
- Regularization and early stopping to prevent rote recitation.  
- The instruction format must match the chat template used at inference.  
- For long-text tasks, watch for a mismatch between the training max length and inference.  
- Evaluate "forgetting": keep a small general-capability set aside.

### DPO and RLHF

LoRA can also be trained in the DPO/PPO stages, cutting the cost of alignment training. Enterprise self-alignment mostly starts from "SFT-LoRA", then evaluates whether to add a preference stage.

## Related notes in this knowledge base

- Concepts: [12. Fine-tuning vs RAG vs prompt](./12-fine-tuning-vs-rag-vs-prompt.md), [18. DPO direct preference optimization](./18-dpo-direct-preference-optimization.md), [13. RLHF alignment](./13-rlhf-alignment.md)  
- Interview questions: [15. When fine-tuning beats few-shot prompting](../../09-interview-questions/1-llm-and-ai-fundamentals/15-when-fine-tuning-beats-few-shot.md), [11. Choosing between prompt, RAG, and fine-tuning](../../09-interview-questions/1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md)

## Going deeper: an anti-forgetting eval suite

Run on every release:
- the in-domain task set;
- 50 general instructions;
- 50 safety-refusal items;
- 50 format/tool-calling items.

In-domain goes up but safety collapses — launching is forbidden.

## Recap

LoRA makes fine-tuning affordable and pluggable. It is good at behavior and format, bad at being a price database. Data governance and the triple version binding are the marks of a professional operation.

## Supplement: LoRA hyperparameter starting points (rescan needed)

| Item | Common starting point |
|----|----------|
| rank | 8–16 |
| alpha | Same order of magnitude as rank |
| dropout | 0.05–0.1 |
| Target modules | q/v or q/k/v/o |
| Learning rate | Probe a range above the full fine-tuning level |

Starting points are not optima; sweeping hyperparameters without a validation set = releasing on gut feeling.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in one of your own projects.  
2. Write down the options and trade-offs as they stood at the time, and add a table or flowchart three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial/edge case).  
4. Mark the dependencies on the adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several translations (e.g. mixing "hallucination/hallucination generation" or "alignment/calibration"). Unifying translations is itself a matter of collaboration efficiency.

## References and sources

- Original synthesis: an enterprise multi-tenant and data-governance perspective.  
- Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*, 2021.  
- Dettmers et al., *QLoRA*, 2023.  
- Hugging Face PEFT documentation; the cloud providers' "custom model" fine-tuning guides.
