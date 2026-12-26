<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/07-机制可解释性.md sha256:eacfd0ae334220406ee77fdc1d25b9791ae6a7c5379ca631e3a4b1c02b2c3dc6 -->
# Mechanistic interpretability

One-line intuition: interpretability is not as simple as "letting the model explain itself one more time" — you have to tell apart post-hoc accounts, feature attribution and mechanistic understanding, and match them to regulatory and operational uses.

## Intuition

**Explainability / explainable AI (XAI)** helps humans understand why a system produced a given output. There are different levels:

| Level | Meaning | Example |
|------|------|-----|
| Transparent by design | The model itself is simple | Linear models, rules |
| Post-hoc attribution | Approximates which inputs mattered | Attention visualizations, SHAP/IG, feature ablation |
| Evidence-based | Points to external grounds | RAG citations of clauses |
| Mechanistic | Internal circuits / feature semantics | Research-oriented; rarely complete in production |
| Process-level | Human-auditable steps | Agent trajectories, tool logs |

For LLMs, **"the model's own account of its reasons" must not be treated as a faithful explanation** — it may be just another fluent hallucination. What enterprises can control better: **retrieved evidence + tool trajectories + policy versions + human checkpoints**.

```mermaid
flowchart LR
  Out[Output] --> E1[Cited evidence]
  Out --> E2[Tool trajectory]
  Out --> E3[Policy/model version]
  Out --> E4[Optional attribution]
  E1 --> H[Human review]
  E2 --> H
  E3 --> H
```

Regulatory contexts (such as high-risk AI) often require traceability and human oversight — which is not the same as being asked to open every neuron.

## Worked example (numbers/scenarios)

**Scenario A: assisted credit denials**

The regulator wants the "principal reasons". Practice: use auditable features (income, debt ratio, number of delinquencies) plus a rules-based/calibrated model to produce denial codes; the LLM only generates a user-readable explanation and **must not add facts**. The explanation template is bound to the denial-code table.

**Scenario B: RAG customer support**

The explanation is a citation that points back to the source, `[Policy 3.1]`, not "because I am the expert". Acceptance: no high-confidence answers without citations.

**Scenario C: an agent misoperation**

The review looks at the trajectory: the Thought/Action/Observation chain and the permission decisions. This is process-level explainability — more useful than heatmaps.

| Method | Faithfulness risk | Cost |
|------|------------|------|
| Model self-account | High | Low |
| RAG citations | Low to medium (if verification is enforced) | Medium |
| Feature attribution | Medium (approximate) | Medium |
| Full mechanistic analysis | Research-oriented | Very high |

## Trade-offs interviewers ask about

1. **Are attention weights an explanation?**  
   - Not always; they can be inaccurate or incomplete. Use with caution.  

2. **Is a white-box model required?**  
   - Depends on the risk level. High-risk decisions usually require auditable features and human approval; there is no need to dogmatically ban LLMs.  

3. **Explainability vs performance?**  
   - The tension is real; use a hybrid architecture: key decisions go through an auditable path, and the LLM handles the interface and the summaries.  

4. **Relation to calibration?**  
   - Confidence calibration helps with "does it know"; explanation helps with "why". Different things.  

## How FDEs use this in the field

1. Ask exactly who the customer needs the explanation for: users, auditors, or scientists.  
2. Deliver "evidence + trajectory + version" by default; do not promise to open the GPT black box.  
3. In high-risk domains: keep decision logic separate from wording generation.  
4. Evaluate "explanation faithfulness": change the evidence deliberately and see whether the account changes.  
5. Sound bite: "Citable evidence beats a confident narrative."

## Related notes in this knowledge base

- Same track: [Audit trails and traceability](./04-audit-trails-and-traceability.md), [AI governance: SOC2 and EU AI Act](./08-ai-governance-soc2-eu-ai-act.md), [AI incident response](./14-ai-incident-response.md)  
- Evaluation: [Calibration and uncertainty](../03-evaluation-and-ml-fundamentals/07-calibration-and-uncertainty.md), [Faithfulness vs answer relevance](../03-evaluation-and-ml-fundamentals/24-faithfulness-vs-answer-relevance.md)  
- RAG: [Retrieval-augmented generation (RAG)](../02-retrieval-and-agents/01-rag-retrieval-augmented-generation.md)

## Going deeper: layering the deliverables

### For users
Short reasons + clickable evidence; never let long chains of "thought" pass for substance.

### For auditors
Decision codes, feature snapshots, model versions, human approvers.

### For engineers
Trajectories, retrieval scores, guardrail hits, ablation experiments.

### Evaluating "faithful explanations"
Change a key number in the evidence and see whether the explanation follows; if it does not, the explanation is not faithful.

### Recap
Productizing interpretability = an evidence system + process logs; do not promise to open the black box of a proprietary large model.

## Quick checklist and one-week rollout

### 60-second self-check on arrival
-  Are the success criteria measurable and alertable?
- When something fails, can downstream be blocked or degraded instead of failing silently?
- Do the key artifacts have a clear owner and version?
- Is there a demonstrable rollback/rerun path?
- Are security and privacy controls built in the same iteration as the feature, rather than a sticker slapped on at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the sources of truth, identities and boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Ship the minimal control or a pipeline slice |
| D4 | Validate with realistic volumes / red-team samples |
| D5 | Write the runbook, the customer talking points and the residual risks |

### The 60-second interview version
First give the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally the rollback/gates. An FDE earns points through operability, not through stacking buzzwords.

### Common anti-patterns (repeated)
- Only a happy-path demo, no negative tests  
- Retries/automation amplify the incident (no idempotency or no kill switch)  
- Treating the prompt/documentation as the only enforcement point  
- Metrics that cannot be computed, or that nobody watches  
- Cost, quality and safety split into three voices that contradict each other  

### Handoff line to upstream and downstream
"What this concept page hands over is a gate that can be written into the SOW and an operations guide someone can go on call with; the next note keeps filling in the adjacent capabilities."

## References and sources

- Original synthesis: layering enterprise AI explainability and field-deliverable artifacts for LLMs (this note).  
- Concepts of the common XAI attribution methods (SHAP and others as reference points; formulas not expanded).  
- This knowledge base's notes on faithfulness and auditing.  
- Reminder: self-explanation output must pass fact verification, or it is double the hallucination.
