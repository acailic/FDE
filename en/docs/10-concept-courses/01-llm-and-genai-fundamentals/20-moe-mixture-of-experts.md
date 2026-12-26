<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/20-MoE混合专家.md sha256:917ca6647069f7a3f51e8d7b123b69ed2820b8fa94d5619b267d50c59c95b4a2 -->
# MoE: Mixture of Experts

One-line intuition: MoE does not use all of its parameters every time — routing activates only a subset of the "expert" FFNs, so per-token compute stays under control even when the total parameter count is huge; the price is new routing, VRAM and operations problems.

## Intuition

**MoE (Mixture of Experts)** replaces the single FFN in a Transformer block with a set of expert networks (usually FFNs); a **router (gating)** picks the top-k experts to execute for each token. Total parameters can reach hundreds of B or more, while **active parameters per token** are far smaller — so the compute story for training and inference differs from that of a dense model with the same parameter count.

Key concepts:

| Term | Meaning |
|------|---------|
| Experts | parallel expert subnetworks |
| Gate / Router | decides which experts a token goes to |
| Top-k | number of experts activated per token |
| Capacity | how many tokens an expert can take |
| Load balancing | keeps everyone from crowding onto the same expert |

```mermaid
flowchart LR
  T[token hidden state] --> G[Router]
  G --> E1[Expert 1]
  G --> E2[Expert 2]
  G --> Ek[Expert k]
  E1 --> M[merge outputs]
  E2 --> M
  Ek --> M
```

Dense vs MoE (intuition):

- Dense: simple to implement, per-layer compute is predictable.  
- MoE: the same compute can back more capacity / a stronger model, but communication, load and expert collapse need managing.

## Worked example (numbers/scenarios)

**Scenario: choosing a "670B MoE"**  
Marketing says the parameter count is enormous. You must ask: **how many active parameters, how many experts, what top-k, what context, what throughput curve**. If the active parameters resemble a 70B dense model, latency may be in the same class, but VRAM loading and sharding are a bigger headache.

**Scenario: batch inference**  
Different tokens go to different experts → expert compute is sparse and unbalanced, requiring special kernels and parallelism strategies. Self-hosting complexity ↑.

**Scenario: fine-tuning**  
Which modules does LoRA target? The router or the experts? Recklessly changing the router can hurt load balancing. Follow the model's official guidance and evaluate in small steps.

A numerical illustration: 8 experts with top-2 means each token uses about 2/8 of the expert FFN compute (ignoring shared layers); total parameters still include every expert — that is where "big yet compute-cheap" comes from.

## Trade-offs interviewers ask about

1. **Is MoE always stronger?**  
   - Not necessarily; it depends on the training recipe and the task. Its strength is the design space of the capacity–compute trade-off.

2. **Why is inference not necessarily cheaper?**  
   - Total weight footprint, cross-device communication and uneven load can eat the dividend of "fewer active parameters".

3. **Do experts correspond to humanly interpretable skills?**  
   - Occasionally correlated, but not something to treat as reliable interpretability.

4. **Small dense model vs large MoE API**  
   - Enterprises usually compare first on latency, price, operations and controllability, not on parameter leaderboards.

## How FDEs use this in the field

- Read the model card: active parameters, expert configuration, licence, recommended inference hardware.  
- For an on-prem PoC, have the platform team estimate the pipeline and VRAM early; don't judge by demo quality alone.  
- For API scenarios, treat MoE as just another model family and let evaluations speak.  
- Build the cost model from measured "per million tokens", not from the assumption that price inversely tracks parameter count.  
- Incidents: if service quality jitters over time, ask whether it is routing/load related (rare, but you need the concept).

### Problems specific to training (for awareness)

- Expert collapse: the router keeps picking a few experts — counter it with an auxiliary load-balancing loss.  
- Capacity overflow: tokens are dropped or spill over to other experts — quality suffers.  
- Communication: the bandwidth pressure of expert parallelism across machines.

### Product communication script

Avoid: "This model is 500B, so it must beat 70B."  
Replace with: "On our task set, latency–quality–price as in the table above."

## Related notes in this knowledge base

- Concepts: [04-Transformer intuition](./04-transformer-intuition.md), [21-scaling laws](./21-scaling-laws.md), [29-choosing models for enterprise deployment](./29-enterprise-deployment-model-selection.md), [27-model routing and cascading](./27-model-routing-and-cascading.md)  
- Interview questions: [20. ways to cut latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md)

## Going deeper: licence and deployment checks

Some open-weight MoE models carry commercial-use conditions; inference frameworks differ widely by version in their expert-parallelism support. In the first week of a PoC:
- get the target batch size and context length running;
- measure tokens/s and VRAM;
- confirm the licence.

## Recap

MoE trades sparse activation for capacity. Whenever parameter counts come up, always ask for active parameters and measured throughput; in delivery talk, use a price–quality–latency table, not parameter worship.

## Supplement: dense alternatives

If self-hosting MoE is painful, evaluate:
- a stronger small dense model + routing;
- a hosted MoE API;
- a mid-size dense model with slightly lower quality but simpler operations.

"Not MoE or nothing" rarely holds.


## Practical exercise (optional)

1. Use this note's concepts to find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flowchart three people can understand.  
3. Attach 5 regression cases to that decision point (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, answer it again with this note's terminology and compare against your gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several names (for example mixing "hallucination/hallucination generation" or "alignment/calibration"). Consistent naming is itself a collaboration-efficiency issue.

## References and sources

- Original synthesis: active parameters and delivery talk.  
- Shazeer et al., *Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer*, 2017.  
- Public technical reports such as Switch Transformer, GLaM, Mixtral and DeepSeek-MoE.  
- Framework documentation on MoE support.
