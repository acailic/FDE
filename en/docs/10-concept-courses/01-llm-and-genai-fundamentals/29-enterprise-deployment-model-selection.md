<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/29-企业部署模型选型.md sha256:98e561054dfc7a715f3a6b73b059822b55044d23f60ef1697934cf071ed7fa4c -->
# Enterprise deployment model selection

One-sentence intuition: selection is not about picking first place on a benchmark leaderboard — it is finding a shippable Pareto point across the six dimensions of quality, latency, cost, compliance, controllability and team capability, while keeping an exit path for swapping models.

## Intuition

Enterprises usually have three paths (they can be mixed):

| Path | Meaning | Typical motivation |
|------|------|----------|
| Managed API | call the vendor's model | fast, less ops burden |
| VPC / dedicated zone | private endpoint in the cloud | data boundary |
| Self-hosted open source | run the weights yourself | control, customization, long-horizon TCO |

Evaluation axes:

1. **Task quality** (your golden set, not the public leaderboards)  
2. **Latency and throughput** (TTFT, P95, concurrency)  
3. **Unit price and total cost of ownership** (including engineering labor)  
4. **Compliance** (geography, industry, logging, training opt-out)  
5. **Controllability** (version pinning, degradation, fine-tuning)  
6. **Ecosystem** (tool calling, JSON, multimodal)

```mermaid
quadrantChart
    title Selection sketch (illustrative coordinates)
    x-axis more control --> less to manage
    y-axis cheaper at the margin --> pricier but stronger
    quadrant-1 Managed flagship
    quadrant-2 Self-hosted large
    quadrant-3 Self-hosted small
    quadrant-4 Managed small
```

(If your renderer does not support quadrant charts, ignore the diagram and trust the table.)

## Worked example (numbers/scenarios)

**Scenario: finance read-only Q&A**  
The data must not leave the country. Choose: self-hosted open source at the 14B–72B scale plus RAG; or a cloud vendor's in-region private endpoint. Even a stronger flagship public API may not clear legal review.

**Scenario: startup SaaS with global chit-chat**  
Managed API + routing across small/large models; validate the market first. Reserve an OpenAI-compatible layer to make swapping the base model easy.

**Scenario: three-year TCO**  
Self-hosting saves token fees, but you must count: GPUs, power, reliability engineering, on-call, security patches. At low traffic the API is cheaper; only stable high traffic tilts toward self-hosting.

**PoC protocol (two weeks suggested)**

| Day | Deliverable |
|----|------|
| 1–2 | 100 golden-set items and safety test cases |
| 3–5 | blind evaluation of 2–3 candidate models |
| 6–7 | latency/cost stress tests |
| 8–9 | compliance questionnaire and logging plan |
| 10 | decision memo |

## Trade-offs interviewers ask about

1. **Is open source always safer?**  
   - Not necessarily. Self-hosting brings the security responsibility in-house; a misconfiguration leaks all the same.

2. **Multiple models vs a single vendor?**  
   - Multiple models guard against lock-in and allow routing optimization; integration and evaluation costs go up.

3. **Should you wait for the next generation of models?**  
   - Product cadence: build a swappable architecture first, then chase the new.

4. **How to pick a base model for fine-tuning?**  
   - Does the license allow it; is the inference stack mature; is it first on your domain evals.

## How FDEs use this in the field

- Deliver a one-page "selection scorecard"; the business fills in the weights.  
- Abstract: an internal `Completion` interface, with vendors as adapters.  
- Pin versions: in production, forbid the silent drift of `latest`.  
- Prepare a degradation chain: primary → backup → rules/human.  
- Contracts: whether data is used for training, retention days, incident clauses.

### Scorecard template fields

- Golden-set accuracy / per task  
- P95 latency  
- Cost per 1k requests  
- Tool-calling success rate  
- Chinese / code / table-specific scores  
- Privacy compliance pass/fail (a veto item)  
- Engineer familiarity

### Anti-patterns

- Looking only at LMSYS rankings.  
- "Everyone thinks it's smart" with no golden set.  
- Ignoring output-side DLP.  
- Going all-in on a fully self-built platform with no business launch for half a year.

## Related notes in this knowledge base

- Concepts: [20-moe-mixture-of-experts](./20-moe-mixture-of-experts.md), [27-model-routing-and-cascading](./27-model-routing-and-cascading.md), [12-fine-tuning-vs-rag-vs-prompt](./12-fine-tuning-vs-rag-vs-prompt.md), [21-scaling-laws](./21-scaling-laws.md)  
- Interview questions: [20. Ways to reduce latency and cost](../../09-interview-questions/1-llm-and-ai-fundamentals/20-reducing-latency-and-cost.md), [11. Choosing between prompt, RAG and fine-tuning](../../09-interview-questions/1-llm-and-ai-fundamentals/11-prompt-vs-rag-vs-fine-tuning.md), [8. Difference between base and instruction-tuned models](../../09-interview-questions/1-llm-and-ai-fundamentals/8-base-vs-instruction-tuned-models.md)

## Going deeper: the vendor exit strategy

Reserve this in contracts and architecture:
- prompts and evals that can move;
- an abstract API;
- data export;
- the ability to shadow-run two vendors for a week.

Being locked onto a single `latest` model is a strategic risk.

## Recap

Selection is optimization across six dimensions, with compliance holding a veto. A scorecard, pinned versions and a degradation chain are closer to an FDE's daily work than any parameter leaderboard.

## References and sources

- Original synthesis: the six-dimension scorecard and the PoC protocol.  
- Model cards and licenses (Apache/Llama/restricted commercial terms), public texts.  
- Cloud vendors' private deployment / dedicated zone documentation.  
- Public material on the open-source inference and evaluation tooling ecosystem.
