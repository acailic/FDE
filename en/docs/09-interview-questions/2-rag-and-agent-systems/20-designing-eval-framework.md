<!-- en-source: docs/09-面试题/2.RAG和Agent系统/20.设计评估框架.md sha256:b96b502fda71111495f92db3ac0e6c01e8121fd2d9b199461961b5c311c71981 -->
# Design a complete evaluation framework for an LLM product: an offline golden set, an LLM judge, online A/B experiments, CI gates
This is a staff-level “evals-first” plan. Four layers, each with its own job, cost, and blind spots, plus judge calibration metrics and a data flywheel that feeds production failures back into CI.

## 19 Design a complete evaluation framework for an LLM product: an offline golden set, an LLM judge, online A/B experiments, CI gates

> One-line summary: build the four-layer eval system from low to high fidelity and cost: deterministic assertions on every code commit; a sliced offline golden dataset on every prompt change; a calibrated LLM judge for fuzzy subjective metrics; online shadow traffic + A/B experiments as the only real ground truth. CI gates block merges on regressions; a weekly data flywheel turns production failures into new golden cases.

---

## How to answer it
Present the eval system as a **fidelity-cost pyramid**, the same logic as the software testing pyramid: cheap deterministic checks run continuously, expensive human-labeled checks run sparingly; and build a data flywheel that feeds production failures back into the lower eval layers.
First pin down what you are evaluating: a single RAG question-answer exchange or a multi-turn agent execution chain. The frameworks differ: QA evaluates outputs; agents evaluate execution paths (tool choices, step counts, side effects).

## A strong answer
```mermaid
flowchart TD
    A[Prompt or model change] --> B[Layer 1: assertion checks]
    B --> C[Layer 2: sliced golden dataset]
    C --> D[Layer 3: LLM judge]
    D --> E{CI gate}
    E -- pass --> F[Layer 4: shadow traffic]
    F --> G[Online A/B experiment]
    G --> H[Weekly failure review]
    H -- new cases --> C
    E -- fail --> I[Block merge]
    H -- new cases --> D
```

### Layer 1: deterministic assertions (every commit, seconds to run, nearly free)
What it checks: schema validity, that required citations are present, regex matches for banned content, tool-call argument validity, latency and token budgets. It instantly catches 20% of obvious regressions.

### Layer 2: offline golden dataset (every prompt/model change, minutes to run, some cost)
100-500 samples from real traffic, labeled with true reference answers, and sliced by user intent, difficulty, language, and adversarial/refusal cases — because a single blended score hides regressions inside slices.
For agent scenarios: standard tasks with a simulated user and mock tools, scoring task success rate, execution-trace efficiency (step counts, wrong-tool-call rate), and side-effect correctness.
Statistical rigor matters; in the interview you can write out this arithmetic directly (verified):
with a sample of 100 and a true pass rate near 80%, the standard error is √(0.8 × 0.2 / 100) = 4 points, so ±8-point swings between runs are normal sampling noise; blocking a merge over a mere 3-point “regression” very likely blocks on noise.
Getting the standard error down to about 2 points takes roughly 400 samples — a 4x bigger eval set. Many teams discover this only after a bad rollout and a rollback.
Practical recipe: size the golden set to the metric delta you need to detect; rerun borderline results; set the CI threshold outside the computed noise band instead of picking an arbitrary round number.

### Layer 3: LLM as judge (extends layer 2 to fuzzy subjective metrics)
A judge model scores **faithfulness, helpfulness, and tone** against a written rubric plus a small set of labeled anchor examples.
Hard requirement: calibrate on 50-100 human-labeled samples and report agreement (target agreement above 85%-90% on binary ratings); only then is it trustworthy. Recalibrate whenever the rubric or the judge model changes.
Mitigate the judge's built-in biases: position bias (randomize the A/B order in pairwise comparisons), verbosity bias, and self-preference bias (where feasible, choose a judge from a different model family than the system under test).

### Layer 4: online evaluation (the only real ground truth)
Shadow mode first: the new version runs silently on real traffic while the judge compares outputs pairwise, catching distribution shift that offline datasets cannot see, at zero user risk.
Then run an A/B experiment and watch product metrics: resolution rate / suppression rate, thumbs-down rate, human escalation rate, retention.
Set guardrail metrics that auto-terminate the experiment when breached: violation rate, error rate.

### Four-layer eval summary table
| Eval layer | Cost | Fidelity | What it catches |
| ---- | ---- | ---- | ---- |
| Deterministic assertions | Nearly free, seconds | Low | Schemas, citations, tool args, budgets; 20% of obvious basic errors |
| Offline golden dataset | Small cost, minutes | Medium | Regressions sliced by intent, difficulty, language, adversarial cases |
| LLM judge | Higher | Medium-high, needs calibration | Fuzzy metrics: faithfulness, helpfulness, tone |
| Online shadow traffic + A/B experiments | Highest | Real ground truth | Distribution shift, product metrics, guardrail regressions |

### CI gates (the key to putting it into production)
Prompts, retrieval configs, and model versions are all versioned artifacts. Any change automatically runs the layer 1, layer 2, and layer 3 evals; a regression beyond threshold **blocks the merge** — for example the rule that no slice may drop more than 3 points.
This is the core value at the engineering-culture level: prompt changes go through quality control exactly as strict as code changes.

### The data flywheel
Review production failures weekly (thumbs-downs, human escalations, samples the judge flags during a 1-5% traffic audit); confirmed failures become new golden cases. Early in a project the eval set grows by roughly 10-20 cases a week; an eval set that never changes goes stale within a quarter and waves regressions through.

## Follow-up questions interviewers ask
- “How do you evaluate multi-turn conversations?” (Use a simulated user persona with goals; evaluate goal completion + judge-scored conversation quality; accept that this kind of eval is noisier.)
- “Who judges the judge?” (Periodic human audits of judge outputs; monitor agreement drift.)
- “You take over a client project from zero — what do you build in week one?” (50 golden cases mined from the client's real tickets, layer 1 assertions, a spreadsheet: fidelity first, infrastructure later.)

## Common mistakes
1. A single blended accuracy number, no slice analysis
2. An uncalibrated judge treated as absolute truth
3. An eval set written entirely by the dev team and then frozen forever
4. No CI integration — an eval that needs a human to run it will eventually stop being run
5. Skipping shadow traffic and going straight from offline evals to a user-facing A/B experiment

## Key takeaways
- Order the eval system by fidelity and cost: assertion checks, a sliced golden dataset, a calibrated judge, online evaluation last.
- A judge is only trustworthy once it reaches >85%-90% agreement with human labels on the same rubric.
- CI gates + a weekly flywheel feeding failures back into the golden set keep the eval system from going stale.

About that noise floor: with 100 samples on a binary metric, ±5 points is not symmetric or fixed — that is a **Wilson interval**: widest near 50%, narrower near the extremes.

On 100 samples, a metric moving from 92% to 95% can still sit inside the noise band even though it looks like a clear win.
If a team hard-codes “±5 points” as the gate threshold, it will be misled wherever the baseline is high; compute the real interval for your current score instead.
