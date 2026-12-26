<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/14-奖励模型Reward-Models.md sha256:b7dfd5776d4047e80db1899463c6f08c27bc67a91f28dc8199c4bf3144650d63 -->
# Reward models

One-sentence intuition: a reward model learns "which reply is better" as a function that can produce scores, for RL or ranking to use — it is preferences compressed into a ration bar, and it also carries labeling bias and loopholes that can be gamed.

## Intuition

**Reward Model (RM)** usually takes "prompt + reply" (or a conversation) as input and outputs a scalar score \(r(x,y)\), fitted to human pairwise comparisons or ratings. Training commonly uses pairwise preference likelihoods such as Bradley-Terry: the reply the model believes humans prefer gets the higher score.

In RLHF, the RM approximates the human; the policy model maximizes expected reward while being tethered to a reference model with KL.

The RM is also used for:

- **Best-of-N**: sample N replies and use the RM to pick the highest score (one form of inference-time compute);  
- **Rejection-sampling fine-tuning**: SFT again on the high-scoring samples;  
- **Coarse screening in automated evals**: note that agreement with the golden human labels must be calibrated.

```mermaid
flowchart LR
  X[Prompt] --> M[Policy model samples y1..yk]
  M --> RM[Reward Model scores]
  RM --> PICK[Pick the highest / use as the RL signal]
```

**Reward hacking**: the policy finds shortcuts the RM likes but humans do not endorse — ornate parallel phrasing, over-apologizing, padding length for score, and so on. The longer an RM is in service, the more you must guard against drift.

## Worked example (numbers/scenarios)

**Pairwise labeling**: two replies to the same question; the annotator picks A/B/tie. 50,000 preference pairs can train a passable RM (an order-of-magnitude illustration; task-dependent). Quality matters far more than "piling up quantity": vague guidelines → a noisy RM → RL learns the wrong thing.

**Best-of-N**: at N=8, pass@1 on one math task improves by X points, but latency and cost are roughly ×8, plus an RM forward pass. Fits offline runs or expensive orders, not every online QPS.

**Length bias**: the RM loves long answers, so the policy turns verbose. Mitigations: length normalization, annotation guidelines that stress conciseness, or subtracting a length penalty in the reward.

**Domain drift**: a general RM hands out high scores indiscriminately to "internal-medicine order style" text. Enterprise domains need in-domain preference data or rule coverage.

## Trade-offs interviewers ask about

1. **Point scores vs. pairwise preferences**  
   - Pairwise is usually more stable and puts less pressure on annotators; point scores make absolute scales hard to calibrate.

2. **RM size**  
   - Too large is expensive; too small gets hacked easily. Usually smaller than the policy model, but that is not a law.

3. **RM as the final judge?**  
   - Not recommended. The final call goes to human spot-checks and hard task metrics; the RM is a proxy.

4. **Does DPO still need an RM?**  
   - DPO-family methods usually bypass an explicit RM, but the preference data is still needed; an implicit "preference model" remains.

## How FDEs use this in the field

- If you only use closed-source API models: understand that RM/safety layers sit behind them; a sudden behavior change may be an alignment iteration.  
- If you build your own: the annotation guideline is the product spec; investing in the guideline is worth more than investing in "another 10,000 labels".  
- When Best-of-N enters a proposal, write down the cost multiplier and the caching strategy.  
- Monitor "replies get longer but CSAT does not rise" — possibly length hacking.  
- Safety-critical: an RM cannot replace toxicity classification and policy engines.

### Build checklist

1. Make the preference dimensions explicit: helpful / harmless / honest / brand — and which wins when they conflict?  
2. Golden-set agreement (inter-annotator agreement).  
3. Keep an adversarial set: empty verbiage, flattery, harmful inducement.  
4. Version the RM and release it paired with the policy model.  
5. Calibrate RM–human correlation against human ratings regularly.

### Process rewards (PRM)

Step-level rewards (Process Reward Model) score intermediate steps, which helps math. The cost is pricier labeling. If the enterprise is not a strong-reasoning domain, get the outcome-level RM/rules right first.

## Related notes in this knowledge base

- Concepts: [13. RLHF alignment](./13-rlhf-alignment.md), [18. DPO direct preference optimization](./18-dpo-direct-preference-optimization.md), [22. Inference-time compute](./22-inference-time-compute.md)  
- Interview questions: [8. Basic instruction model differences](../../09-interview-questions/1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md)

## Going deeper: RM evaluation and human agreement

Report Spearman/Pearson correlation or pairwise agreement rates. If the RM's agreement with humans on safety questions is poor, using the RM alone as the launch gate is forbidden.

### Product packaging for Best-of-N
To users it can appear as "generate several drafts and pick one". Disclose the latency, and cache results so money is not burned repeatedly.

## Recap

An RM is a preference proxy: it can be biased and it can be hacked. Clean labeling, an adversarial set, length penalties, and calibration against human ratings decide whether it is an asset or a liability.

## Supplement: minimum outline of an annotation guideline

1. Task goal and priorities (safety > truth > helpfulness > interest)  
2. 10 win and 10 loss judgment examples  
3. Tie rules  
4. No padding for length  
5. Handling of in-domain proper nouns  
6. Escalation path for disputes

Crowd-sourced preferences without a guideline often train the RM to "like pleasantries".


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in one of your own projects.  
2. Write down the options and trade-offs as they stood at the time, and add a table or flowchart three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial/edge case).  
4. Mark the dependencies on the adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several translations (e.g. mixing "hallucination/hallucination generation" or "alignment/calibration"). Unifying translations is itself a matter of collaboration efficiency.


### Three more field lessons

- RM scores must not be shown directly to end users (uninterpretable and adversarially gameable).  
- Calibrate against human ratings regularly to guard against silent drift.  
- Compare against the business KPI (CSAT): if RM ↑ while CSAT ↓, stop automated picking immediately.

## References and sources

- Original synthesis: RM uses, hacking, and the enterprise checklist.  
- Public preference datasets and papers such as InstructGPT / HH-RLHF.  
- Work on reward modeling by Stiennon, Ouyang, Bai, and others.  
- Public research related to Best-of-N and process rewards.
