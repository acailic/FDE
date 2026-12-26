<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/06-模型版本与迁移.md sha256:c1be57cfce2cca695da09a02eae7b953970a434ccdbb18aa3416b2bf62f61530 -->
# Model versioning and migration (vendor model generations)

One-line intuition: the moment a vendor changes generations, your prompts, tools, evals, and cost contracts can all break — migration is "an engine swap with gates", not changing one line of model id.

## Intuition

Enterprise AI leans heavily on **closed-source API models** or **open weights updated on a schedule**. Version changes include:

| Change | Example | Risk |
|------|------|------|
| Minor change within a series | `model-x` → `model-x-2026-03` | small drifts in format/safety/style |
| Same-vendor generation change | GPT/Claude/Gemini major version | behavior and price structure rewritten |
| Cross-vendor migration | vendor A → vendor B | tokenizer, context, tool protocol all change |
| Self-hosted foundation swap | Llama→Qwen etc. | template, quantization, serving all change |
| Forced deprecation | old model id sunset | deadline-driven |

The success criteria for a migration are not "it still chats" but: **no golden-set regression, contracts (JSON/tools) unbroken, latency/cost within budget, no safety-set regression**.

```mermaid
flowchart TD
  A[Learn of a generation change/deprecation] --> B[Freeze the baseline environment]
  B --> C[Double run: old vs new]
  C --> D[Classify differences]
  D --> E[Fix prompts/tools/decoding]
  E --> F[Eval gate]
  F --> G[Shadow/canary]
  G --> H[Traffic switch and rollback point]
```

Layer "the model" apart from "the application contract": business code depends on **stable internal interfaces** (`chat(plan)`, `extract(schema)`), with vendor versions bound behind them — so a generation change touches less business surface.

## Worked example (numbers/scenarios)

**Scenario A: forced deprecation, 6 weeks left**

| Week | Action |
|----|------|
| W1 | Lock the old version's traffic baseline; stand up a new-version staging endpoint |
| W2 | Double-run the full golden set + safety set; list the top failure modes |
| W3 | Fix prompts/constrained decoding; estimate cost (tokenizer ratio) |
| W4 | 10% canary; watch schema failures and the escalation rate |
| W5 | 50% → 100%; keep the old version read-only for a 2-week rollback window |
| W6 | Switch contracts and docs; archive in the registry |

**Scenario B: hidden costs of a cross-vendor migration**

- Chinese token ratio 1.0 → 1.35, so the same workload costs +35% per month;  
- Tool-call JSON key ordering/whitespace policy changed, and the brittle parser broke;  
- Context went from a marketed 128k to 80k effectively usable (system prompt + tools eat the rest).

Countermeasure: list "adaptation engineering weeks" and "token repricing" as separate line items in the migration budget.

**Scenario C: minor self-hosted open-weight releases**

The weight file hash changed but the "name is the same". You must: record the digest in the registry; roll the serving upgrade; warm the KV cache cold start; coordinate with the [track 06 serving note](../06-ml-infrastructure-and-serving/04-inference-serving-vllm-tgi.md).

## Trade-offs interviewers ask about

1. **Chasing new versions early vs pinning versions**  
   - Pinning buys stability but runs into sunsets; chasing new buys capabilities but regression is expensive. Strategy: pin the revision + a regular controlled upgrade window.

2. **Dual-vendor hot standby vs deep optimization on one**  
   - Hot standby survives deprecation and price hikes; deep optimization cuts cost. Double-run the critical path, single vendor for the long tail.

3. **An abstraction layer (LiteLLM-style) vs direct integration**  
   - Abstraction speeds up vendor switches but can lose unique capabilities. Keep native feature switches on the critical path.

4. **Behavioral alignment (fine-tune/distill on data) vs prompt changes only**  
   - Prompts are cheap; if the gap is structural (math/format), consider distillation or a different task decomposition.

## How FDEs use this in the field

- **Contract**: spell out the model id, region, deprecation notice period, and price-change terms.  
- **Technical**: an internal `ProviderAdapter` + contract tests; model strings scattered through business code are forbidden.  
- **Evaluation**: every generation change runs the [07-Eval regression suite](./07-eval-regression-suites-and-ci-gates.md); record the diff report for the customer.  
- **Communication**: use a one-page "migration plan"; never promise a "seamless switch".  
- **Checklist**: work against the rollback and dependency-health checks in the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md).

## Related notes in this knowledge base

- Same track: [02-Model registry and promotion](./02-model-registry-and-promotion.md), [03-Model CI/CD](./03-model-ci-cd.md), [07-Eval regression suites and CI gates](./07-eval-regression-suites-and-ci-gates.md)  
- LLM: [Enterprise deployment model selection](../01-llm-and-genai-fundamentals/29-enterprise-deployment-model-selection.md), [Structured output and schema validation](../01-llm-and-genai-fundamentals/30-structured-output-and-schema-validation.md)  
- Production: [Degradation and vendor failover](../04-production-system-design/16-degradation-and-vendor-failover.md)

## Recap

Vendor generation changes are predictable operational events. With double runs, gates, canaries, and an adapter layer, an FDE turns them into routine changes rather than quarterly fires. The next note makes eval regression a hard CI gate.


## Going deeper: the difference ledger

After the double run, bucket the failures instead of blindly tweaking the prompt:

| Bucket | Example | Priority action |
|----|------|----------|
| Contract | JSON/tool breakage | constrained decoding, fix parsing, revise the schema prompt |
| Knowledge | facts/policy | retrieval and the golden set; don't blindly blame the model |
| Style | verbosity/tone | prompts and decoding parameters |
| Safety | refusal regression | hard rules + safety set, block promotion |
| Cost | token inflation | compress context, change routing, reprice |

### Field checklist
- [ ] Internal model id abstraction; no vendor strings scattered through business code
- [ ] A deprecation calendar with owners
- [ ] A reusable double-run report template
- [ ] A rollback window and an old-version retention policy
- [ ] Price/tokenizer changes go into commercial review

### Common misconceptions
"Just change the model name in the env"; switching all traffic with no holdout; cross-vendor migrations that never re-test tool calling; ignoring the Chinese token ratio.


## One-page migration communication (template)

- Reason: deprecation / capability / price / residency  
- Scope: which traffic, which tools  
- Evidence: eval summary (quality/safety/cost/latency)  
- Cadence: canary percentages and dates  
- Rollback: one-click conditions and the on-call owner  
- Residual risk: slices with known regressions  

What customers want is controlled change, not the "the model is stronger" slogan.

## References and sources

- Original synthesis: deprecation windows, cross-vendor hidden costs, and the internal adapter layer.  
- Model vendors' public deprecation/versioning statements (per the documentation in effect at the time).  
- This knowledge base's model selection, degradation/failover, and productionization checklist.  
- A field migration cadence template with no dependence on paid course material.
