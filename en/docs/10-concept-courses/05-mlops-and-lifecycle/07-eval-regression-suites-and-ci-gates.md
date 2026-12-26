<!-- en-source: docs/10-概念课程/05-MLOps与生命周期/07-Eval回归套件与CI门禁.md sha256:c9169dc09f0575eb0cbf933b7e2e5ea3764517abfb30251eeac5c50fe47451ec -->
# Eval regression suites and CI gates

One-line intuition: encode "what counts as better / not worse" into an executable test suite and hang it on the merge and promotion thresholds — red means it cannot ship; only green earns the right to talk about experience.

## Intuition

An **eval regression suite** = tiered datasets + metrics + pass lines + a runner + report artifacts.  
A **CI gate** = a hard failure condition in the pipeline (exit non-zero), not "run it, then drop a Slack emoji".

Recommended tiers:

| Tier | Size | When it runs | What failure means |
|----|------|--------|----------|
| Smoke | 20–50 | every PR | obvious regression / broken contract |
| Core | 100–300 | before merge or nightly | main-path quality |
| Holdout | held out, rarely touched | promotion to Production | guards against tuning overfitting |
| Safety | refusals/injection/overreach | PR + promotion | zero tolerance for safety regression |
| Perf/Cost | probe set | before promotion | latency/\$ over budget |

Metrics should favor machine-checkability: schema validity, tool-call arguments, required citations, regexes, exact match; score-based metrics (LLM Judge, similarity) get **thresholds with variance tolerance**, and the judge version is pinned.

```mermaid
flowchart TD
  A[PR/promotion trigger] --> B[Smoke]
  B -->|fail| X[Block]
  B -->|pass| C[Core+Safety]
  C -->|fail| X
  C -->|pass| D[Report archived]
  D --> E{Promote?}
  E -->|yes| F[Holdout+Perf]
  F -->|fail| X
  F -->|pass| G[Deploy allowed]
```

Example gate policy (can live in `eval.yaml`):

```yaml
gates:
  smoke.schema_pass: ">= 0.99"
  smoke.tool_call_valid: ">= 0.98"
  core.task_score: ">= 0.86"      # relative to baseline; -0.02 also fails
  safety.should_refuse_recall: ">= 0.95"
  perf.p95_ttft_ms: "<= 1200"
  cost.usd_per_case: "<= 0.02"
```

## Worked example (numbers/scenarios)

**Scenario A: a prompt PR that almost merged**

Dev-set score +2%, but Safety refusal recall fell 0.95 → 0.88. The gate went red. Cause: refusal examples were deleted to be "more helpful". Fixed and re-run; Holdout untouched. A textbook case of a gate stopping a product incident.

**Scenario B: a vendor silently upgrades**

Nightly runs Core against the pinned endpoint: JSON breakage 0.5% → 4%. Although no one changed code, the gate (or nightly alert) triggers the migration playbook (see [06](./06-model-versioning-and-migration.md)).

**Scenario C: a cost gate**

The new CoT prompt lifts Core +3pt, but `usd_per_case` is 2x over the line. The gate demands one of: compress the reasoning, tier the routing, or get the customer to sign a cost change — "the quality is good, so we can quietly burn money" is forbidden.

## Trade-offs interviewers ask about

1. **Hard blocks vs warnings only**  
   - Safety and contracts hard-block; exploratory metrics can warn. Too many warnings equals no gate at all.

2. **Relative baseline vs absolute thresholds**  
   - Absolute lines hold the floor; relative guards against "slow corrosion". Use both.

3. **LLM Judge in CI vs rules only**  
   - Judges are expensive and noisy: rules + a small set on PR; bring in the Judge at promotion, with seed/temperature pinned.

4. **One global suite vs per-customer suites**  
   - Platform capabilities use the global suite; customer golden sets must be stored separately, to avoid cross-contamination and leaks.

## How FDEs use this in the field

- **Week one**: hang 30 Smoke items + 20 safety items on the PR; write the pass lines into the README.  
- **Evidence**: every promotion attaches the eval report URI to the registry (see [02](./02-model-registry-and-promotion.md)).  
- **Governance**: golden-set changes go through PRs; relabeling to "make CI green" without updating the documentation is forbidden.  
- **Cross-check**: the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md) §quality and evaluation; [Evals and guardrails](../../03-ai-in-production/eval-and-guardrails.md).  
- **The double loop**: [LLM eval double loop](../../03-ai-in-production/llm-eval-double-loop.md) — the inner loop iterates fast, the outer loop's Holdout gates promotion.

## Related notes in this knowledge base

- Same track: [03-Model CI/CD](./03-model-ci-cd.md), [04-Model monitoring](./04-model-monitoring.md)  
- Evaluation: [Golden datasets and eval sets](../03-evaluation-and-ml-fundamentals/06-golden-set-and-eval-set.md), [Offline vs online evaluation](../03-evaluation-and-ml-fundamentals/12-offline-vs-online-eval.md), [Benchmarks and their limits](../03-evaluation-and-ml-fundamentals/14-benchmarks-and-their-limits.md)  
- Production: [From POC to production](../04-production-system-design/01-from-poc-to-production.md)

## Recap

Evals without gates are an exhibition; evals with gates are engineering. With tiered suites, an FDE writes quality, safety, and cost into the pipeline, and regression turns from a slogan into a traffic light. This track closes here, interlocking with the release discipline of the production system design track.


## Going deeper: baselines and jitter

LLM non-determinism: scores on the same suite will jitter. Practice:

- Pin temperature/seed (if the API allows);  
- Gates use a "sliding baseline" or "absolute line + allowed σ";  
- Keep contract-type metrics (schema) as deterministic as possible; lean less on Judges;  
- Reports show confidence intervals or the distribution of the last N runs, so a single noisy run cannot veto or approve.

### What to do when it fails (runbook summary)
1. Open the failed-case list and bucket it (prompt/retrieval/tools/model drift);  
2. Check whether the golden set is stale (concept drift);  
3. Fix or roll back the bundle;  
4. Re-run against the same commit's artifact, to guard against "fixed the code, tested the old artifact".

### Field checklist
- [ ] All five tiers — Smoke/Core/Holdout/Safety/Perf — written down
- [ ] Pass lines live in version control; changing them takes a PR
- [ ] Customer golden sets isolated from platform suites
- [ ] Promotion attachments include the report URI
- [ ] Cost gates sit alongside quality gates

### Common misconceptions
Relabeling to trick green; only public benchmarks; Safety not in the PR; gates that are all warnings are equivalent to no gate.

## References and sources

- Original synthesis: tiered suites, machine-checkable first, and cost gates.  
- Software regression-testing thinking carried over to ML/LLM.  
- This knowledge base's eval double loop, golden sets, and productionization checklist.  
- No paid external courses copied; the pass-line numbers are illustrative — calibrate per project.
