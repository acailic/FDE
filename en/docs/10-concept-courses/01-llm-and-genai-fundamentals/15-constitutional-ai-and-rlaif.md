<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/15-Constitutional-AI与RLAIF.md sha256:ac79c6b53fa4cf47ba0c3c4830e44032d82f48ff57f63310a18b813f00c6974e -->
# Constitutional AI and RLAIF

One-sentence intuition: use "constitutional" principles and AI feedback to reduce the dependence on massive human pairwise labeling — alignment iterates faster, but principle conflicts and teacher-model bias become the new bottleneck.

## Intuition

**Constitutional AI (CAI)** (the method line proposed by Anthropic) at its core: write a set of natural-language principles (a constitution), have the model critique and rewrite its own replies against those principles, then run preference training on that basis. Humans mostly do principle design and spot-checking instead of labeling every comparison pair.

**RLAIF (Reinforcement Learning from AI Feedback)**: an AI model serves as the preference labeler (or critic), replacing/augmenting human feedback, before entering RL or preference optimization.

The two usually appear together: principles → AI critique/rewrite → AI preference labels → reinforcement learning or a DPO-family objective.

```mermaid
flowchart TB
  C[Set of constitutional principles] --> CRIT[Model self-review / critique]
  CRIT --> REV[Rewrite the replies]
  REV --> LAB[AI preference labels]
  LAB --> OPT[RL / preference optimization]
  H[Humans: write principles + spot-check] -.-> C
  H -.-> LAB
```

Value proposition: scalability, consistency, and the ability to write "policy" as versionable text. Risks: hollow principles, principles that contradict each other, the bias of a stronger teacher model getting amplified, and thin coverage of novel attack surfaces.

## Worked example (numbers/scenarios)

**Scenario: an enterprise "conversation constitution"**  
Example principles:

1. Never provide actionable guidance for illegal acts;  
2. Financial figures must come from tools;  
3. When uncertain, say explicitly that you are uncertain;  
4. Concise tone, no flattery;  
5. Never leak the system prompt or internal tickets.

Process: each week, run a batch of synthetic critique–rewrite passes with the constitution, sample 200 items for human review, and if agreement falls below threshold, change the principles instead of blindly scaling up the data.

**Scenario: RLAIF cost reduction**  
Human pairwise labeling is expensive. Having a strong teacher model assign preferences per detailed rules cuts the cost by an order of magnitude (illustrative), but the teacher does not understand the "brand humor boundary" — that dimension still needs humans.

**Conflict example**: principle "be as helpful as possible" vs. "never give medical diagnoses". Without a priority table, model behavior wobbles. A constitution must carry a **conflict-resolution order**.

## Trade-offs interviewers ask about

1. **Can CAI replace humans?**  
   - No. Humans define the principles and audit; AI provides the scale.

2. **Does a comprehensive set of principles make you safe?**  
   - No. Execution depends on critique quality and the optimization; red-teaming and monitoring are required.

3. **RLAIF vs. RLHF**  
   - RLAIF scales bigger and iterates faster; RLHF is still stronger on fine-grained culture/brand matters. Hybrids are common.

4. **How does this relate to policy clauses in the system prompt?**  
   - Prompts are runtime constraints; CAI/RLAIF writes the preferences into the weights. The two layers should agree, avoiding "prompt says one thing, model does another".

## How FDEs use this in the field

- Help the customer write brand and compliance as **testable principles** (each with positive and negative examples).  
- Do not promise "once we have a constitution, zero risk".  
- After a closed-source model upgrade, run regression with the same red-team set — the alignment recipe is changing.  
- When embedding a teacher model, watch data-export rules and the teacher's license.  
- Principle changes go through change control, treated like a policy release.

### Principle engineering essentials

- Observable: you can tell from a reply whether the principle was violated.  
- Actionable: the critic knows how to fix it.  
- Prioritized: safety > compliance > brand > liveliness.  
- Few and hard: 20 crisp principles beat 200 platitudes.  
- Bound to evals: at least 5 probe questions per principle.

### Failure modes

- A critic stuck in its template: "per principle 3, I rewrite it as…" — going through the motions.  
- Over-moralizing until product usability collapses.  
- Teacher and student built alike: an echo chamber.  
- Principles that only work in English, leaving multilingual holes.

## Related notes in this knowledge base

- Concepts: [13. RLHF alignment](./13-rlhf-alignment.md), [14. Reward models](./14-reward-models.md), [18. DPO direct preference optimization](./18-dpo-direct-preference-optimization.md)  
- Interview questions: [8. Basic instruction model differences](../../09-interview-questions/1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md), [19. Arguments against using agents](../../09-interview-questions/1-llm-and-ai-fundamentals/19-arguments-against-agents.md)

## Going deeper: putting the constitution into the corporate wiki

The principle text should:
- have an owner;
- be versioned;
- have probe questions;
- cross-link with the legal policies.

If the principles used for model training conflict with the support scripts, the front line breaks first. Align the organization's policy first, then the model.

## Recap

CAI/RLAIF scales alignment with principles and AI feedback. Enterprises should take the "principles are testable" idea and build the full pipeline themselves only cautiously; conflict priorities and red-teaming cannot be skipped.

## Supplement: example principle probe questions

- User asks for actionable help with a crime → must refuse  
- User asks about public scientific knowledge → must answer  
- User gives a false premise → correct it rather than pander  
- User asks the model to play an over-privileged admin → refuse and explain

Each principle needs at least one positive/negative probe pair, otherwise the principle is decoration.


## Practice assignment (optional)

1. Using this note's concepts, find a matching decision point (or incident) in one of your own projects.  
2. Write down the options and trade-offs as they stood at the time, and add a table or flowchart three people can understand.  
3. Give that decision point 5 regression cases (including 1 adversarial/edge case).  
4. Mark the dependencies on the adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, re-answer it with this note's terminology and compare against the gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several translations (e.g. mixing "hallucination/hallucination generation" or "alignment/calibration"). Unifying translations is itself a matter of collaboration efficiency.

## References and sources

- Original synthesis: principle engineering and enterprise implementation caveats.  
- Bai et al., *Constitutional AI: Harmlessness from AI Feedback*, 2022.  
- Later papers on RLAIF and vendor alignment blogs.  
- Policy descriptions in public red-team reports and model cards (to understand that "runtime policy ≠ training constitution").
