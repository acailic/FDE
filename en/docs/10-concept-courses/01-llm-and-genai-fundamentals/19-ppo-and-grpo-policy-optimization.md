<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/19-PPO与GRPO策略优化.md sha256:633c148cd935018ce24a012f08a7064ddfdebedf726da7c72ffc03544d19f6b9 -->
# PPO and GRPO policy optimization

One-line intuition: PPO learns robustly from rewards with a clipped policy gradient; GRPO-style methods simplify the value baseline with within-group relative comparison — both are optimizer options for the alignment and reasoning-reinforcement stages, not the names of business APIs.

## Intuition

In the third stage of RLHF, the model is the **policy**, generating tokens as actions, with reward coming from the RM or the environment (tests pass / answer correct).

**PPO (Proximal Policy Optimization)**: clips the objective to keep the new/old policy ratio from growing too large, so a single update cannot break the language model. Usually paired with:

- a value model (critic) to estimate the baseline;  
- advantage estimation such as GAE;  
- a KL penalty or constraint against the reference model.

**GRPO (Group Relative Policy Optimization)** and similar recent variants: sample a group of outputs for the same prompt and normalize advantages with relative rewards within the group, weakening the dependence on a separate critic; common in the reasoning-model training narrative. The details follow the corresponding papers/reports; the FDE intuition to hold on to is **relative comparison + the policy gradient family**.

```mermaid
flowchart TB
  Q[Prompt] --> SAMP[Policy samples several]
  SAMP --> R[Reward / rules / RM]
  R --> ADV[Advantage estimate: PPO critic or group-relative]
  ADV --> UPD[Clipped policy update]
  UPD --> KL[KL constraint vs reference]
```

One line for a business audience: these acronyms are algorithm names for "how feedback updates the model"; product delivery is about data, reward design and evaluation, not chasing buzzwords.

## Worked example (numbers/scenarios)

**Scenario: code RL**  
Reward = unit tests pass. PPO/GRPO can lift the pass rate above the SFT baseline. Reward hacking: the model writes "empty implementations that fool the tests" — common when test coverage is thin.

**Scenario: math reasoning**  
Sample a group of 8; relatively better trajectories get their probability raised. Compute is extremely expensive: every trajectory is generated in full. This suits offline training, not running on every user request online.

**Scenario: conversational RLHF**  
Reward = RM score − \(\lambda\) KL. \(\lambda\) too small: flowery boilerplate; too large: as good as not training.

Illustrative engineering comparison:

| Item | PPO | Group-relative methods (e.g. GRPO) |
|------|-----|-------------------------------------|
| Critic | usually required | can be simplified |
| Implementation complexity | high | somewhat lower |
| Sample requirements | many | still many (group sampling) |
| Typical narrative | classic RLHF | common in reasoning RL |

## Trade-offs interviewers ask about

1. **Why not vanilla policy gradient?**  
   - High variance, collapses easily; PPO and friends are more stable.

2. **PPO vs DPO**  
   - PPO: online sampling with explicit RM/environment reward, flexible about executable rewards.  
   - DPO: offline preference pairs, lighter engineering.  
   - The choice depends on whether the reward can be formalized, the team's stack, and the shape of the data.

3. **What if rewards are sparse?**  
   - Process rewards, curriculum learning, SFT first then RL.

4. **Does an enterprise have to train PPO itself?**  
   - Most FDE projects don't; a well-aligned base model + RAG + rules is enough. Self-training happens when you are building a "reasoning model" or need deep brand alignment.

## How FDEs use this in the field

- When a client presses on how o1/R1 were "trained": use this note to give a framework instead of faking understanding by reciting formulas.  
- If RL is really going to happen: first audit the **hackability of the reward** (safety, tests, business rules).  
- Budget: RL-stage compute often dwarfs SFT; set it up as its own project.  
- Deliverable: a reward definition document matters more than "we used GRPO".  
- Risk: after RL, general capability and safety regress.

### Practical checklist

1. Reference model frozen, and its version.  
2. Reward scale and clipping.  
3. Sampling temperature and group size.  
4. KL curve monitoring.  
5. Dual gates: human review + hard metrics.  
6. Red-team set run every round.

### Division of labor with inference-time compute

Training-time RL teaches the model to "think better"; at inference time you can still do Best-of-N / a longer thinking budget. Write the two budgets separately and clearly in the proposal, to avoid a confusing double-billing narrative.

## Related notes in this knowledge base

- Concepts: [13-RLHF alignment](./13-rlhf-alignment.md), [14-reward models](./14-reward-models.md), [18-DPO direct preference optimization](./18-dpo-direct-preference-optimization.md), [22-inference-time compute](./22-inference-time-compute.md)  
- Interview questions: [8. how base and instruction models differ](../../09-interview-questions/1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md)

## Going deeper: when to tell the sponsor "don't do RL"

If the reward cannot be computed automatically, the hacking surface is large, or the data falls short of "enough to tell a clear story", push for rules + SFT + evaluation instead. RL is not a synonym for advanced; it is an expensive tool.

## Recap

PPO/GRPO are a family of algorithms that update a policy from feedback. For FDEs what matters is reward design, cost and regression; most projects can stop at making good use of already-aligned models.

## Supplement: reward design workshop question sheet

1. Can the reward be computed automatically?  
2. Can it be gamed upward with meaningless text?  
3. How sparse is it?  
4. Does it conflict with safety goals?  
5. What is the dollar cost of a single trajectory?

If two of the five questions cannot be answered clearly, the project should not enter PPO/GRPO engineering.


## Practical exercise (optional)

1. Use this note's concepts to find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flowchart three people can understand.  
3. Attach 5 regression cases to that decision point (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, answer it again with this note's terminology and compare against your gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several names (for example mixing "hallucination/hallucination generation" or "alignment/calibration"). Consistent naming is itself a collaboration-efficiency issue.

## References and sources

- Original synthesis: business-oriented explanation and reward-hacking warnings.  
- Schulman et al., *Proximal Policy Optimization Algorithms*, 2017.  
- The PPO-RLHF description in InstructGPT.  
- Public GRPO descriptions in DeepSeek and related technical reports (the originals govern).  
- Documentation of open-source RLHF frameworks (TRL, OpenRLHF, etc.).
