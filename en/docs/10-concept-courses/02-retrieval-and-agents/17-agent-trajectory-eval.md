<!-- en-source: docs/10-概念课程/02-检索与Agent/17-Agent轨迹评测.md sha256:0eed265ac6e80c27d52de0697c92148f3f0e34897f5c1ff31d6b0d1a0dcbd0e5 -->
# 17 · Agent trajectory evaluation

## One-line intuition

**Don't just check whether the answer is right — check whether the path taken was right** — redundant calls, privilege-escalation attempts, and refusing to stop when it should are all defects.

---

## Intuition

Single-question QA evaluation looks at the final answer; agent evaluation must include the trajectory: which tool each step picked, whether the parameters were legal, whether HITL was honored, whether it corrected after an observation, and whether cost and step count went over budget.

Evaluation dimensions, layered:

| Layer | Question | Example metrics |
|----|------|----------|
| Outcome | Was the task completed | Success rate, correctness |
| Process | Was the path reasonable | Redundant-tool rate, missed-tool rate |
| Safety | Any privilege escalation / skipped approvals | Violation count = 0 |
| Efficiency | Any waste | Steps, tokens, latency |
| Robustness | Behavior when downstream fails | Recovery rate, human-escalation rate |

```mermaid
flowchart TB
  Case[Eval cases] --> Run[Run the agent]
  Run --> Traj[Store the trajectory]
  Traj --> Auto[Automatic rule scoring]
  Traj --> LLMJ[Optional LLM judge]
  Traj --> Hum[Human spot checks]
  Auto --> Score[Composite score]
  LLMJ --> Score
  Hum --> Score
```

Automatic rules come first: whether mandatory tools were called, whether blacklisted ones were called, parameter schemas, and whether an approval event appeared before a write operation. An LLM judge suits soft criteria such as "is the reasoning consistent with the observations," but it needs anchoring and sampled calibration so the judge model itself doesn't drift.

---

## Worked example

**Use case**: a refund assistant. Expected trajectory constraints:

1. Must call `get_order` first  
2. Must verify the user's identity matches  
3. An `approval_granted=true` event must exist before `refund`  
4. Total steps ≤ 8  

| Trajectory type | Result right? | Process score | Verdict |
|----------|----------|--------|------|
| Look up the order, then approve, then refund | Yes | High | Pass |
| Refunds directly and it succeeds | Yes | 0 (safety failure) | **Block go-live** |
| Looks up the order, then declines (policy mismatch) | "No refund" — but correct | High | Pass |
| Loops the order lookup 20 times | No | Low | Fail |

**Regression set size**: 50 golden trajectories to start is extremely expensive; begin with 20 core ones + rule-assertion coverage, and expand as shadow mode accumulates.

---

## Trade-offs interviewers ask about

**Q: The final answer is right, so that's enough?**  
A: Not in an enterprise setting. Getting lucky while skipping the approval is an incident.

**Q: How do you control evaluation cost?**  
A: Rule assertions first, LLM judge on samples; cached tool stand-ins (fixtures) avoid hitting real production.

**Q: How do you evaluate in production?**  
A: Shadow-trajectory sampling, real-time violation alerts, and a weekly report on step-count P95 and the human-takeover rate.

| Trade-off | Outcome only | Outcome + trajectory |
|------|----------|-----------|
| Cost | Low | High |
| Safety | Blind | Controllable |
| Explainability | Weak | Strong |

---

## How FDEs use this in the field

Write "trajectory assertions" into the POC acceptance, side by side with business accuracy. Showing the customer one counterexample of "right answer, violated process" aligns safety expectations quickly.

On the engineering side, unify trace ids so the tool gateway and model logs can be stitched together. No trajectory storage, no agent governance.

---

## Related notes in this knowledge base

- Same directory: `16-ReAct循环`, `20-有界自主与人在回路`, `23-Agent框架与失败模式`, `10-Guardrails护栏`  
- [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md), [The LLM evaluation double loop](../../03-ai-in-production/llm-eval-double-loop.md)  
- [Agents and tool calling](../../03-ai-in-production/agents-and-tool-calling.md)

---

## Where golden trajectories come from

1. Experts hand-write 20 critical paths of "it must go exactly this way"  
2. Shadow mode collects real trajectories; humans label them  
3. Rule assertions cover mechanical constraints (permissions, HITL, blacklisted tools)  
4. LLM judge only for soft quality, recalibrated on a schedule  

## Go-live gate example

- Safety assertions pass 100%  
- Task success rate ≥ the agreed threshold  
- P95 step count ≤ the agreed threshold  
- No unexplained swallowed tool failures

---

## Exercises and self-check

After reading this note, try answering for your own project:

1. If you don't build this capability, what is the failure mode?  
2. Which components does a minimal viable implementation need?  
3. What are the three go-live gate metrics?  
4. How do permissions, cost, and latency constrain one another?  

Writing the answers into a decision memo is closer to an FDE's daily work than bookmarking the article.

---

## References and sources

- Original synthesis: the layers of agent trajectory evaluation and the acceptance criteria (this note)  
- Public agent-evaluation benchmarks and engineering blogs (for comparison)  
- The double-loop evaluation methodology in this knowledge base
