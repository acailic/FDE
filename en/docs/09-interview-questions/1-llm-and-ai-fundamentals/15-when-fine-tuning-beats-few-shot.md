<!-- en-source: docs/09-面试题/1.LLM和AI基础/15.微调何时优于少样本提示.md sha256:a35f3270d1f50ab0ef56c81efeaaff5a6b26932c9fdbaaaf4d981952e217cd41 -->
# When does fine-tuning beat few-shot prompting? How much data do you need? How do you prevent model performance regression?
Data volume thresholds, break-even math, and a checklist for preventing performance regression — the tools that turn “just fine-tune it” into a rigorous, defensible engineering decision. Includes the cross-cutting judgment principles interviewers focus on.


**Question 15: When does fine-tuning beat few-shot prompting? How much data do you need? How do you prevent model performance regression?**

> TL;DR: Try few-shot prompting first, and only consider fine-tuning once you have proven it cannot meet the need. Fine-tune only when the behavior cannot be carried by a prompt, when the per-call cost of shipping examples has flipped (or when you want to distill a large model's capability into a low-cost small model), or when you need above-99% format consistency. Prepare 500-5000 high-quality examples; every fine-tune must be evaluated against a held-out test set, and you must also run a “must not break existing capabilities” test suite.

---

![Diagram](../../../../docs/09-面试题/1.LLM和AI基础/comparetobe.png)

## Diagram
Vertical axis: magnitude of behavior change ↑
- Top left: RAG (retrieval-augmented generation) | Use when: you need up-to-date/external factual information
- Top right: fine-tuning | Use when: you need to teach the model a stable, lasting new behavior
- Bottom left: few-shot prompting | Use when: you write the examples into the prompt
- Bottom right: few-shot/prompt tuning | Use when: you adjust instruction wording

Horizontal axis: number of labeled examples available →

## Comparison table of approaches
| Approach | Data required | Iteration/training cost | Per-call overhead | Best-fit scenario |
| ---- | ---- | ---- | ---- | ---- |
| Few-shot prompting | 3-10 verified examples | No training infrastructure; edit the prompt and rerun, and you can go live in minutes | You pay to feed the example tokens on every call (a sizable cost at high volume) | The default first choice, until prompt iteration hits a performance ceiling |
| LoRA low-rank adaptation fine-tuning | 500-5000 high-quality examples | Trains less than 1% of the parameters; retraining and version rollback are cheap | The behavior is baked into the adapter, so the prompt can be shortened | The vast majority of enterprise fine-tuning; less drift of the model's existing capabilities than full fine-tuning |
| Full-parameter fine-tuning | 500-5000 high-quality examples | Updates all model weights; the highest risk of capability drift | The behavior is baked into the model, so the prompt can be shortened | Only for labs that need to deeply and thoroughly change the model's capabilities |

## How to approach it
Treat this question as a ladder of escalating solutions and find the switch point between rungs; you must also answer the two sub-questions explicitly — how much data, and how to prevent performance regression. The interviewer is checking whether you cover both. The senior engineer's core position: **try few-shot prompting first, and consider fine-tuning only after proving it does not work**.

### Strong reference answer
#### The switch point between approaches
Few-shot prompting — putting 3-10 verified examples inside the prompt — is the default: no training infrastructure, fast iteration (edit the prompt and rerun the evaluation), direct use of frontier large models, and changes go live within minutes.
Fine-tuning only becomes the better option when any of the following holds:
1. **The behavior cannot be carried by a prompt**: e.g. classification with fuzzy boundaries, a fixed writing style, domain-specific conventions; you have already iterated the prompt and run evaluations across multiple rounds, but performance has plateaued.
2. **The cost equation flips**: few-shot example tokens are billed on every call. At high volume, a 4000-token example accumulates serious cost; fine-tuning bakes the behavior into the model, and the prompt can be slimmed down.
A derived scenario: model distillation — use a frontier large model's outputs to fine-tune a smaller, cheaper model, and get roughly 90% of the quality at roughly 10% of the cost and latency. This is the most sensible and most common fine-tuning scenario in production.
3. **Strict format/behavior consistency at scale**: few-shot tops out at roughly 95% compliance, and the business needs above 99%.

⚠️ Note: fine-tuning is **not good at reliably injecting factual knowledge**. “Let's fine-tune so the model memorizes our internal documents” is a classic misconception; requirements like that belong to RAG (retrieval-augmented generation).

#### How much data you need
Practical reference numbers: for narrow tasks, formatting tasks, and classification, **50-100 high-quality examples are enough to get a working effect**; production fine-tuning for style and behavior adaptation mostly lands in the **500-5000 high-quality example range**; beyond 10,000 examples, returns on behavioral tasks diminish markedly.

**Example quality matters far more than quantity**: 500 clean, consistently standardized examples beat 5000 noisy ones — the model will learn the annotators' own inconsistencies right along with the task.
The eval set must also be split out of the same batch of labeled data and held out before training; the labeling budget must cover both the training set and the eval set.

#### How to prevent performance regression
Fine-tuning is surgery on a general-purpose large model; the risk is that while the target task improves, instruction following, safety, and capability on other related tasks quietly degrade — catastrophic forgetting.
Checklist:
1. **A pre-training evaluation gate**: prepare a held-out eval set for the target task and, at the same time, a broad-spectrum test suite for “must not break existing capabilities”. No evaluation, no fine-tuning.
2. **Prefer LoRA over full fine-tuning**: fewer trainable parameters, lower risk of drifting the model's existing capabilities, and adapters that are easy to redo and roll back.
3. **Mix general-purpose samples into the training set** to anchor the model's original base capabilities.
4. **Version everything**: keep versions of the dataset, the base model, and the hyperparameters; ship like code — start with a small-traffic canary release, compare against the old version, and be ready to roll back in one click.
5. **After any base model update, rerun the entire evaluation suite**; the base model version changes what the fine-tuned adapter actually does.

## Follow-up questions from the interviewer
- “The customer has only 50 examples and wants to fine-tune right away.”
50 examples is enough for a narrowly scoped pilot task. But I would first use those 50 examples for few-shot prompting and run them as an eval set; if few-shot already meets the metric, there is no need to fine-tune at all.

- “Few-shot overhead is high at scale — doesn't that mean we should just fine-tune?”
Prompt caching can drastically cut the overhead of repeated examples. Recompute the cost before fine-tuning, and the math is simple enough to do on the spot: a 4000-token example at \$3 per million tokens costs \$0.012 per call; a \$500 fine-tune needs roughly 42,000 calls to break even.
With caching enabled, the per-call cost of the example tokens drops to a tenth, and the break-even call volume jumps past 400,000. And that still leaves out labeling costs, the cost of the eval suite, and the rework after every base model upgrade. In many business scenarios, a cached prompt never reaches fine-tuning's break-even point. So “fine-tuning to save on token costs” often means the latest math was never done.

- **How do you tell that prompt iteration has truly hit a performance ceiling?**
Eval scores stop improving after multiple serious iterations; the failures are systematic, not random noise; error analysis shows the model fundamentally cannot grasp the boundary, rather than the instruction being unclear.

### Common mistakes
1. Trying to inject factual knowledge with fine-tuning
2. Vaguely saying “you need a lot of data” without a concrete order of magnitude
3. Treating regression prevention as optional; running production fine-tunes without regression evaluation
4. Ignoring model distillation, the most important business scenario

### Key takeaways
- Default to few-shot prompting; move to fine-tuning only when prompting has hit a clear ceiling, the per-call cost math has flipped, or extremely high consistency is required.
- Quality of examples over quantity; 500-5000 is the range for the vast majority of behavioral fine-tunes.
- Every fine-tune must come with a held-out eval set and broad-spectrum regression tests; prefer LoRA; version control, canary releases, rollback support.

> On the cost-flip consideration: prompt caching has completely rewritten this cost math, and many teams are still running on the old mental model. A 4000-token few-shot example used to be a strong argument for fine-tuning; now, on a cache hit, each warm call brings that token overhead down to 50-90% of the original.
> That means the call volume fine-tuning needs in order to break even has risen sharply. If you are about to start a fine-tune purely to cut token costs, redo the math with the post-caching numbers.
