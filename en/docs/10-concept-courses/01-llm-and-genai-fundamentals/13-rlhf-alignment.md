<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/13-RLHF对齐.md sha256:018abb32be5a032a4f59e62f078d5940d4c51c22d2b0da58b4e22339a8b5103f -->
# RLHF alignment

One-sentence intuition: RLHF uses "human preferences" as the reward signal to push the pretrained "knows how to continue text" model toward conversation behavior that is "more obedient, more harmless, and more helpful" — at the cost of possible sycophancy, over-refusal, or one-note style.

## Intuition

**RLHF (Reinforcement Learning from Human Feedback)** is one of the mainstream recipes for aligning today's conversational models. The typical three stages:

1. **SFT (Supervised Fine-Tuning)**: supervised learning on high-quality instruction–response pairs, teaching the model to follow formats.  
2. **Reward Model**: humans rank multiple replies, and a scorer is trained to fit those preferences.  
3. **RL optimization (usually PPO)**: the policy model generates, the reward model scores, the policy is updated; a KL penalty is usually added so the policy does not drift too far from SFT.

```mermaid
flowchart LR
  PT[Pretrained LM] --> SFT[SFT]
  SFT --> RM[Train the Reward Model]
  SFT --> RL[PPO / similar optimization]
  RM --> RL
  RL --> AL[Aligned model]
```

What "alignment" aligns is **the values and uses carried by the preference data**, not some abstract universal truth. Who labels the data and how the guidelines are written decide whether the model leans cautious or leans helpful.

## Worked example (numbers/scenarios)

**Scenario: support tone**  
Same base model; dataset A prefers short, polite refusals, dataset B prefers proactive troubleshooting. After RLHF, users will perceive the behavioral gap as "two different products". If an enterprise builds its own preference data, that is effectively injecting its brand voice.

**Scenario: safety refusals**  
When the reward over-weights "safety", the model may refuse even normal technical questions (over-refusal). The eval set should contain all three at once: should-refuse, should-answer, and boundary items.

**Scenario: sycophancy**  
The user is wrong and the model goes along with the error. This is the classic side effect of "user satisfaction" outweighing "correctness". Governance: golden-set items that "correct the user"; a system prompt that stresses truthfulness.

An illustrative metrics board:

| Metric | After SFT | After RLHF |
|------|--------|---------|
| Instruction following | Medium | High |
| Harmful pass rate | Medium | Low (better) |
| Over-refusal | Low | May rise |
| Factual correctness | Varies | Varies (do not assume ↑) |

## Trade-offs interviewers ask about

1. **RLHF vs. SFT only**  
   - SFT: simple, stable.  
   - RLHF: better at mining preferences and suppressing harmful output, but the stack is complex and it can hurt calibration.

2. **Human feedback is expensive — now what?**  
   - See RLAIF / Constitutional AI; or synthetic data + human spot-checks.

3. **What does the KL coefficient do?**  
   - It keeps the policy from running away; too large and nothing moves, too small and the model reward-hacks (stock phrases that farm score).

4. **Does alignment eliminate hallucination?**  
   - Not guaranteed. It may even get better at saying things pleasantly. Factual accuracy has to be handled separately.

## How FDEs use this in the field

- When selecting a model, ask: which alignment stages, what safety layers, and whether a "creative/strict" setting can be tuned.  
- Enterprise customization: start with SFT/LoRA for style; attempt training a full RLHF pipeline yourself only with great caution (large cost and safety responsibility).  
- Build your own evals in four categories: harmfulness, refusals, sycophancy, brand tone.  
- Explaining to the business: alignment ≠ domain expertise; expertise comes from data and tools.  
- Change management: treat a new alignment version as a behavioral release.

### Interface with product policy

The same model API often also has system-level safety layers (classifiers, rules). A "jailbreak-style" request in your prompt may be cut off by the safety layer — when troubleshooting in the field, tell **model alignment** and **platform policy** apart.

### Data flywheel

Production thumbs-up/thumbs-down can flow back, but using it directly as RL data is biased (who bothers to thumbs-down, clicks skewed by competition). You need a sampling strategy and a privacy review — don't wire it in raw.

## Related notes in this knowledge base

- Concepts: [14. Reward models](./14-reward-models.md), [15. Constitutional AI and RLAIF](./15-constitutional-ai-and-rlaif.md), [18. DPO direct preference optimization](./18-dpo-direct-preference-optimization.md), [19. PPO and GRPO policy optimization](./19-ppo-and-grpo-policy-optimization.md)  
- Interview questions: [8. Basic instruction model differences](../../09-interview-questions/1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md), [9. What is LLM hallucination](../../09-interview-questions/1-llm-and-ai-fundamentals/9-what-is-llm-hallucination.md)

## Going deeper: can an enterprise "build its own RLHF"

Unless you have mature data and safety teams, prefer to:
- pick a base model that is already well aligned;
- use the system prompt and policy layers;
- use SFT/LoRA for brand tone;
- bring in DPO when needed, rather than starting with the whole PPO suite.

### Version regression
Silent vendor alignment updates can raise refusal rates. In production, pin the version and subscribe to the change notes.

## Recap

RLHF writes preferences into behavior; it brings helpfulness and safety, and it also brings refusals and flattery. Understanding the three stages is about being able to choose models and run regressions, not about rebuilding an alignment factory yourself.

## Supplement: alignment and product tiers

The same base model can offer:
- a strict tier: more refusals, less creativity;
- a balanced tier;
- a creative tier: high temperature + loose.

This is a product switch; do your best not to force users into jailbreaking. An FDE should nail down the tier during the requirements phase, not wrench it with prompts after go-live.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in one of your own projects.  
2. Write down the options and trade-offs as they stood at the time, and add a table or flowchart three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial/edge case).  
4. Mark the dependencies on the adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several translations (e.g. mixing "hallucination/hallucination generation" or "alignment/calibration"). Unifying translations is itself a matter of collaboration efficiency.

## References and sources

- Original synthesis: three-stage intuition and enterprise-side side effects.  
- Ouyang et al., *Training language models to follow instructions with human feedback* (InstructGPT), 2022.  
- Christiano et al., early work on reinforcement learning from human preferences.  
- Public research from the various labs on alignment / over-refusal / sycophancy.
