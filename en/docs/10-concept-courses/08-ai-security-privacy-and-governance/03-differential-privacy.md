<!-- en-source: docs/10-概念课程/08-AI安全隐私与治理/03-差分隐私.md sha256:efa544f125e16d4499e211dce016b810ebde879f746be821c3e755dc3c31dc40 -->
# Differential privacy

One-sentence intuition: differential privacy uses "quantifiable noise" to bound how much "with you or without you" changes the output — what you trade away is a privacy budget, not slogan-style anonymity.

## Intuition

**Differential privacy (DP)**: a mathematical definition — for adjacent datasets (differing in a single individual's record), the difference between the mechanism's output distributions is bounded by the parameters **ε (and usually δ)**. The smaller ε, the stronger the privacy and usually the worse the utility.

Intuition: in the results of a query / model release, an attacker struggles to confirm "whether a given person is in the dataset".

| Concept | Meaning |
|------|------|
| ε (epsilon) | The privacy budget; smaller is stricter |
| δ | A relaxation that allows a tiny failure probability |
| Mechanism | Adding noise such as Laplace / Gaussian, or DP-SGD |
| Composition | Multiple queries consume the budget; accounting is required |

```mermaid
flowchart LR
  D[Dataset] --> Q[Query or training]
  Q --> N[Calibrated noise]
  N --> O[External release]
  O --> B[Budget accounting ε]
```

Applies to: statistical report releases, some federated / centralized training (DP-SGD), telemetry aggregation. A fantasy where it does not apply: claiming DP for a single support conversation because you "added a little noise" — with the wrong definition or threat model it is void.

## Worked example (numbers and scenarios)

**Scenario A: a hospital publishing visit counts by department**

Tiny departments have so few people that exact counts may let individuals be inferred. Add Laplace noise to the counts and set a minimum threshold (merge cells that are too small). Publish ε and the purpose.

**Scenario B: telemetry "feature usage rates"**

Local randomized response on the client (RAPPOR-style ideas) or server-side aggregation with noise, so precise user trajectories never leave the product. The product watches trends, not "what user X clicked on Monday at 9:03".

**Scenario C: DP-SGD fine-tuning**

Clip and noisify gradients so the training process satisfies DP. The cost: slower convergence and possibly worse results; evaluate whether utility still meets the bar. Enterprises often enable it only for subsets of highly sensitive corpora.

| Choice | Effect |
|------|------|
| ε=0.1 | Very strict, heavy utility damage |
| ε=1–10 | The common engineering discussion range, still needing justification |
| Unaccounted free-for-all queries | "Fake DP" |

**Number sense**: query the same report 1000 times without accounting and the budget is exhausted — the nominal ε is meaningless. The release pipeline needs query limits and composition accounting.

## Trade-offs interviewers ask about

1. **DP vs masking / anonymization?**  
   - Masking is an engineering control; DP is a provable upper bound on release risk (under the model's assumptions). They can be layered.  

2. **What value of ε passes?**  
   - There is no universal magic number; it depends on data sensitivity, threats, and utility. Security / legal / business must set it together.  

3. **Local DP vs central DP?**  
   - Local: data is noised before it leaves the device; stronger, worse utility.  
   - Central: trusts the aggregator; better utility.  

4. **Can it keep a model from leaking training sentences?**  
   - DP-SGD helps; also pair it with membership-inference evals and output filtering — don't rely on DP alone.  

## How FDEs use this in the field

1. First ask: is the external release statistics or row-level detail? For detail, access control comes first — don't force-fit DP.  
2. If the customer raises DP, require it in writing: mechanism, ε/δ, composition accounting, evaluated utility.  
3. An AI assistant reading row-level data directly is not a DP scenario; don't treat the word as a sticker.  
4. When combining with federated learning, keep "data never leaves the domain" and "DP" distinct as different controls.  
5. Talking point: "Differential privacy without budget accounting is just a noised placebo."

## Related notes in this knowledge base

- Same track: [02-PII handling and masking](./02-pii-handling-and-masking.md), [05-Federated learning](./05-federated-learning.md), [08-AI governance SOC2-EU-AI-Act](./08-ai-governance-soc2-eu-ai-act.md)  
- Evals: [03-Evaluation and ML fundamentals](../03-evaluation-and-ml-fundamentals/README.md) (utility trade-offs)  
- OWASP: [../../07-外文精读/07-OWASP-LLM应用风险Top10.md](../../../../docs/07-外文精读/07-OWASP-LLM应用风险Top10.md)

## Going deeper: accounting, utility, and misuse

### Composition accounting
Sequential and parallel composition follow different rules; in engineering, use a library for privacy accounting — don't compute ε in your head.

### Utility evaluation
The error band of the same business metric with and without noise; the business signs off on an "acceptable error".

### Common misuses
1. Noising already-public individual identifiers while still publishing joinable keys  
2. Claiming DP while changing the mechanism per query with no budget  
3. Treating DP as a replacement for row-level access control  

### Layered with federated learning
FL+DP is a research and rare-production combination; complexity is high — first confirm you really need it.

### Recap
DP is a release valve with a budget; the valve parameters are a governance decision, not a model-tuning game.

## Quick checklist and a one-week rollout

### 60-second self-check when you arrive
- Are success criteria measurable and alertable?
- On failure, can you block downstream or degrade instead of failing silently?
- Do key artifacts have a clear owner and a version?
- Is there a demonstrable rollback / rerun path?
- Are security and privacy controls shipped in the same iteration as the feature, rather than stickers at go-live?

### Suggested one-week cadence
| Day | Action |
|----|------|
| D1 | Map the current state and blast radius; name the authoritative sources / identity / boundaries |
| D2 | Set the minimal acceptance numbers and counterexamples (cases that should fail) |
| D3 | Implement the minimal control or a pipeline slice |
| D4 | Validate with real scale / red-team samples |
| D5 | Write the runbook, customer talking points, and open risks |

### 60-second interview version
First describe the business blast radius of the problem, then 2–3 key controls with observable evidence, and finally rollback / gating. FDE points come from being operable, not from stacking buzzwords.

### Common anti-patterns (stressed again)
- Only happy-path demos, no negative tests  
- Retries / automation amplifying incidents (missing idempotency or a kill switch)  
- Treating prompts / documents as the only enforcement point  
- Metrics that cannot be computed or that nobody watches  
- Cost, quality, and security as three mutually contradictory voices  

### Handoff line to upstream and downstream
"The exit from this concept note is a gate that can be written into an SOW and an operations manual someone can go on call with; the next note continues to fill in adjacent capabilities."

## References and sources

- Original synthesis: The DP definition and intuition, budgets, and the boundaries of FDE applicability (this note).  
- Dwork et al., the foundational definitions of differential privacy (the academic origin).  
- DP-SGD and industry deployment cases as conceptual references.  
- Reminder: this note does not replace cryptography / compliance sign-off; parameters need expert review.
