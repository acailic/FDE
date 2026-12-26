<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/22-推理时计算Inference-Time-Compute.md sha256:9ce8ea55904083ce51826df71567cfa1c2092f4f455a38a133c2eb487a1673ae -->
# Inference-Time Compute

One-line intuition: beyond "bigger at training time", you can also spend more compute at inference — longer thinking, more samples, search and tool turns — trading latency and money for accuracy on hard problems.

## Intuition

**Inference-Time Compute** means improving performance by adding test-time computation once the weights are fixed. Common forms:

| Form | How it works | Cost |
|------|--------------|------|
| Longer CoT / "thinking" tokens | generate more intermediate steps | output costs more and runs slower |
| Self-Consistency / Best-of-N | multiple samples + voting/RM | ×N |
| Search / MCTS-style | tree-search over candidate steps | very expensive |
| Multi-turn tools | code execution, retrieval | per-turn latency |
| Cascading retry | escalate failures to a larger model | tail cost |

This complements training-time scaling: one product can offer a "fast tier / deep-think tier".

```mermaid
flowchart TB
  Q[Request] --> R{difficulty / risk routing}
  R -->|easy| F[short decoding, small model]
  R -->|hard| S[long thinking / more samples / tools]
  S --> V[verifier]
  V -->|fail| S
  V -->|pass| A[answer]
  F --> A
```

Key insight: the extra compute should go to **uncertain or high-value** requests; turning thinking all the way up for all traffic usually has negative ROI.

## Worked example (numbers/scenarios)

**Scenario: expense-policy Q&A**  
90% of questions are answered by retrieval alone; 10% involve several overlapping policies. Routing: easy → short answer; complex → long CoT + mandatory citations. Overall cost rises only 30%, hard-case accuracy +12 points (illustrative).

**Scenario: Best-of-N code completion**  
N=1 → 40% pass tests; N=8 + selection by unit-test reward → 58%; the latency cannot fit an interactive session, so switch to asynchronous "patch generation".

**Scenario: thinking-model APIs**  
Vendors bill for "thinking + visible output". Set a thinking-budget cap at the gateway so a single request cannot burn through the budget.

Comparison table:

| Strategy | Relative cost | Use |
|----------|---------------|-----|
| Temperature 0, single pass | 1× | extraction |
| Single-pass CoT | 1.5–3× | medium reasoning |
| 5× Self-Consistency | ~5× | high value |
| Multi-turn tool agent | varies widely | needs environment interaction |

## Trade-offs interviewers ask about

1. **Does it replace a larger model?**  
   - Sometimes a small model + more inference approaches a large model in a single pass; sometimes a capability floor exists. Measure the Pareto curve for yourself.

2. **Should users see the thinking?**  
   - A product decision: explainability vs leaking secrets / verbosity. Think internally, summarize externally.

3. **Where does the verifier come from?**  
   - Unit tests, schemas, rules, cross-model checks, humans. Best-of-N without a verifier can get every candidate wrong together.

4. **How does it differ from agents?**  
   - Agents emphasize acting in an environment; inference-time compute emphasizes allocating test-time compute. They often overlap.

## How FDEs use this in the field

- Draw the accuracy–cost curve and pick the operating point.  
- Fast path by default; hard-code the slow-path trigger conditions (confidence, intent, amount).  
- Budgets: max thinking tokens / max tool turns per request.  
- Observability: slow-path share, escalation rate, ROI.  
- In demos, use the same hard example to show the fast/slow difference and manage expectations.

### Design patterns

- **Speculative decoding** is a latency optimization; it does not add "thinking quality" — don't mix the two up.  
- **Draft model + large-model verification**: another way to allocate inference compute.  
- **Defense-style dual model**: generator / critic taking turns; watch the bill.  
- **Caching**: don't re-think the same hard problem — the cache key must capture the problem's meaning.

### Risks

- Thinking text leaks system policy.  
- Hallucinated steps in verbose reasoning are taken as fact by users.  
- Runaway cost and DoS-style prompts ("please think for ten thousand steps").

## Related notes in this knowledge base

- Concepts: [10-chain-of-thought CoT](./10-chain-of-thought.md), [21-scaling laws](./21-scaling-laws.md), [27-model routing and cascading](./27-model-routing-and-cascading.md), [14-reward models](./14-reward-models.md)  
- Interview questions: [20. ways to cut latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [19. arguments against using agents](../../09-interview-questions/1-llm-and-ai-fundamentals/19-arguments-against-agents.md)

## Going deeper: an SLA example

"Ordinary requests: P95 < 2s with short decoding; when the amount involved exceeds 10,000 or the model reports uncertainty, a slow path with P95 < 15s is allowed, with progress shown in the UI."

Putting inference-time compute into the SLA matters more than putting it into a blog post.

## Recap

Test-time compute is the third scaling axis. Route to a slow path, set budgets and pair with verifiers — only then does the money land where it counts.

## Supplement: a library of slow-path triggers

- Low retrieval score  
- Self-consistency runs disagreeing across two passes  
- The user explicitly asks for "detailed argumentation"  
- Amount/legal-intent classification hit  
- Small-model output fails schema validation  

Triggers must be configurable, observable and switchable off.


## Practical exercise (optional)

1. Use this note's concepts to find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flowchart three people can understand.  
3. Attach 5 regression cases to that decision point (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, answer it again with this note's terminology and compare against your gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several names (for example mixing "hallucination/hallucination generation" or "alignment/calibration"). Consistent naming is itself a collaboration-efficiency issue.

## References and sources

- Original synthesis: fast/slow paths and budget governance.  
- Public papers such as Self-Consistency, Tree of Thoughts and process rewards.  
- Vendor "reasoning model" product descriptions and billing documentation.  
- Survey blogs and articles on test-time scaling.
