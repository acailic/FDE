<!-- en-source: docs/03-AI落地/LLM评测双环.md sha256:6f47e0ca4d803bc98a3ef1cdf7f4aaf1a9220c9acaf6d2ea6fd0882dd5b1aeaf -->
# The LLM eval double loop (inner dev loop × outer production loop)

> Compiled and expanded from Awesome FDE, "LLM Systems Evaluation".  
> FDEs don't evaluate agents "by feel"; the double loop is how you prove reliability to the customer.  
> Complements this knowledge base's [Evals and guardrails](./eval-and-guardrails.md): this note leans toward the double-loop working method and the GCP/ADK toolchain names.

---

## 1. Why two loops

| Loop | Question it answers | Cadence |
|----|------------|------|
| **Inner loop** | Did this prompt/tool change make things locally better? | Minutes to hours, during development |
| **Outer loop** | Is the whole measurably better on the golden set and in production? | Hours to days, in CI / at release |

Inner loop only: easy to overfit the 5 examples in front of you.  
Outer loop only: feedback is too slow; development runs on guesses.  
**Both loops together** are what makes you fast and stable.

---

## 2. The inner loop: development-time evaluation

Goal: fast, interactive, and able to localize failures.

### How to run it

- Run the execution path against a **Golden Dataset** (CLI / Web UI, something like `adk eval`)  
- Change one variable at a time (prompt / retrieval / tool permissions), then compare the scores  
- Failures go into an "error notebook" to be worked off that day or that week  

### Intuition for the common metrics

| Metric | What it asks |
|------|----------|
| Tool trajectory score | Were the right tools called, in a sensible order? |
| Answer match score | Similarity to the reference answer (ROUGE-like; reference only) |
| Rubric quality score | Scored against a business rubric (correct / partial / harmful) |
| Latency / tokens | Did this change blow up the cost? |

The inner set can be small (20–50), but it must contain a few of each: **answerable, should-refuse, permissions, adversarial**.

---

## 3. The outer loop: production and CI evaluation

Goal: at scale and repeatable, proving that a "model/prompt upgrade" nets a win on the large set.

| Capability | Meaning | When to use |
|------|------|--------|
| **Rapid Eval** | Synchronous, geared to development/testing | Small sets as PR gates |
| **Pipeline Eval** | Asynchronous, large-scale | The full set before a release |
| **Pairwise** | A judge model compares A vs B and gives a win rate with reasons | Prompt/model selection |
| **Pointwise** | Scores one output on several dimensions | RAG quality monitoring |

Platform docs entry point (the branding may have been renamed):  
https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/computation-based-eval-pipeline  

### The RAG triangle (example pointwise dimensions)

| Dimension | Meaning |
|------|------|
| **Groundedness** | Does it strictly follow the retrieved context (suppresses hallucination) |
| **Fulfillment** | Did it carry out the system-prompt instructions |
| **Coherence / Summarization** | Is it readable, and dense enough with information |

**Judge models are biased too**: key decisions still get human spot checks, especially in high-risk domains.

---

## 4. Day-2: monitoring model and data drift

After go-live, the customer's data changes: new categories, new phrasing, new exploits.

Watch for:

- Prediction drift (the output distribution has shifted)  
- Sudden moves in retrieval hit rate / refusal rate  
- Tool failure rate, cost curves  
- Negative feedback and incident tickets  

Overview entry point:  
https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/model-monitoring/overview  

Also read: Anthropic's [Evaluating AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents).

---

## 5. A one-week script for landing the double loop (pilot)

| Day | Inner loop | Outer loop |
|----|------|------|
| 1 | Build a 30-case golden set | Agree on the pass line |
| 2–3 | Tune retrieval; watch the failure cases | — |
| 4 | Freeze the candidate configuration | Run the full/extended set |
| 5 | Fix the systemic issues the outer loop exposed | Produce the comparison report |
| 6–7 | Prepare the go-live gate materials | Wire up the monitoring dashboard |

---

## 6. How to present it to the customer

Weak: "We feel it's better."  

Strong: "Inner loop: tool-trajectory score on 40 questions went 0.62→0.81; outer loop: pairwise win rate against the old version 64% (n=200); the known weakness is table questions, and this iteration does not widen the automated scope."

---

## 7. Eval-driven development

> The naming and practice are supplemented from the [OpenAI FDE interview](https://www.youtube.com/watch?v=cBD7_R-Cizg). It does not duplicate this note's double loop: here the emphasis is on the **definition of done** and scaffolding.

The mantra: **code an LLM wrote, or behavior it changed, is not done until a set of evals verifies the effect.**

Practice points (paraphrased):

1. Add **telemetry** to the runtime first, so it can record multi-step trajectories (which logs were checked, which judgments were made).  
2. Co-build a **small labeled set** with the customer's experts (even just 5 cases to start), then expand.  
3. For steps that need determinism, get real results from a simulator/tool instead of leaving it all to the model's "feel".  
4. When models get stronger, the ideal is to **rerun the same eval set** out of the box — which is why eval assets are worth more than any single prompt.

In regulated environments, "the pipeline runs in 6–8 weeks" and "the consultants trust it enough to actually use it" are often months apart — the outer loop and experts in the loop cannot be skipped. See the [Morgan Stanley case](../../../docs/06-行业案例/07-Morgan-Stanley-OpenAI.md).

For quick validation (mentioned in the interview): official Playground-style tools work as feasibility probes — "run a screenshot/sample 10 times and count the successes" — before deciding whether to start a project; they cannot replace production evals.

---

## 8. Actionable checklist

- [ ] Map your project's inner/outer loop triggers (local script? CI?)  
- [ ] The golden set includes should-refuse and permission cases  
- [ ] Every release runs the outer loop, or documents why it is exempt  
- [ ] At least 3 drift/quality alerts in production  
- [ ] Prepare a one-page "eval brief" for security and the sponsor  
- [ ] Write down this project's "definition of done": which failing eval means it isn't done  

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| Awesome FDE — LLM Systems Evaluation | Digest | Expansion |
| Anthropic Evals for Agents | Above | A framing to compare against |
| This knowledge base's eval note | ./评测Eval与Guardrails.md | The general method |
| YouTube — OpenAI FDE interview | https://www.youtube.com/watch?v=cBD7_R-Cizg | §7 eval-driven development |
