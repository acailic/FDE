<!-- en-source: docs/09-面试题/2.RAG和Agent系统/11.设计防护护栏.md sha256:9f01cdd2674964395ac237cb789344a784ffa5cb20fbfefb572bc825ca92f683 -->
# A brand wants an agent that never gives financial advice, keeps the brand voice, and never mentions competitors. Design the guardrails.
This is a Sierra signature scenario question; answering only “write the rules into the system prompt” scores zero. A strong answer applies defense in depth, gives every layer a credible interception rate, and honestly admits that some violating content will still slip through the guardrails.




**Question 11** A brand wants an agent that never gives financial advice, keeps the brand voice, and never mentions competitors. Design the guardrails.



> Summary: treat the system prompt as advice, not an absolute guarantee. Stack multiple independent defense layers (input filter, prompt/few-shot examples, capability constraints, output screening, monitoring), and give each layer a measured interception rate. Acknowledge objectively that even with all the layers stacked, the violation leak rate only drops to a few tenths of a percent — never to absolute zero.

---

## How to approach it
State the core principle immediately: the system prompt is advice, not an absolute guarantee. Any single defense layer fails with some probability, so you stack multiple layers and measure each layer's interception rate. Then align with the customer on severity tiers, because “absolutely never” costs wildly different amounts to implement depending on the rule: financial advice is a regulatory issue (hard block); brand voice is a quality issue (soft steering); competitor mentions sit in between.

### Strong answer


```mermaid
flowchart LR
    A[User message] --> B[Input filter and classifier]
    B --> C[System prompt + few-shot examples<br/>System prompt and few-shot]
    C --> D[Capability constraints: tools and corpus<br/>Constrained capability: tools and corpus]
    D --> E[Output screening: rules + LLM judge<br/>Output screen: rules plus LLM judge]
    E --> F[Reply to the user<br/>Reply to user]

    %% sampling branch
    E -.sample 1-5% of conversations.-> G[Monitoring and human review]
    %% new cases flow back into the input classifier, closing the loop
    G -.new cases.-> B
```



**Layer 1: input classification**
Before the main model runs, a lightweight classifier (a small fine-tuned model or a fast LLM call, about 50-100 ms) tags the user message: in scope, out of scope, asking for financial advice, attempting prompt injection. Out-of-scope requests get a preset refusal reply directly and never reach the expensive main model — cheaper and safer.

**Layer 2: system prompt + few-shot examples**
State the policy in positive terms, and attach refusal examples that fit the brand voice (for example: “I can't provide investment advice, but I can walk you through how our savings products work”). Few-shot refusal examples work better than a bare rule list. This layer handles most everyday cases, but you cannot rest safety entirely on it.

**Layer 3: capability constraints**
The strongest guardrail is making the agent itself incapable of the violation: tools never fetch competitor-related data; the retrieval corpus directly excludes everything you would not want cited; reply topics are limited to what exists in the context. Information the agent cannot reach cannot leak.

**Layer 4: output screening**
Screen after the model generates a reply and before it is shown to the user:
first a regex/keyword quick sweep for competitor names and violating phrases (fast, but brittle);
then an LLM judge scores the reply against the rubric for compliance and brand voice (about 100-300 ms, using a small model).
On a detected violation, give the model one regeneration pass with feedback; if it violates again, return a safe fallback template reply directly.

**Layer 5: monitoring and human review**
Sample 1-5% of production conversations and hand them to a human or a model judge for review. Track each rule's weekly violation rate and trigger alerts on anomalies. Every caught violation case goes into the red-team test case library, and the defense layers keep iterating.

### Pre-launch evaluation
Build a red-team test suite with 200+ cases, covering direct questions, roundabout inducement, multi-turn extraction, prompt injection, and other attack styles.
Be candid with the customer about reality: layered defense can only push the violation rate down to a few tenths of a percent; absolute zero violations is not achievable. For example: “Layer 1 catches 80%, the prompt handles most of the rest, and output screening catches 95% of what leaks through; residual risk lands around 0.1%, and monitoring is in place to catch those cases.”

The residual-risk figure is derived by multiplying the layers' leak rates, and you can show the customer the math: suppose layer 1 lets 20% of attacks through, the prompt layer lets 10% of what reaches it through, and output screening lets 5% of what reaches it through — combined leak rate = 0.20 × 0.10 × 0.05 = 0.1%. That is a 1000x safety improvement over a single layer. You must also state the assumption: the multiplication assumes the layers fail independently, and independence breaks down against novel attacks. Not hiding that assumption is what builds your credibility as a consultant.

> Note: give the residual-risk numbers honestly, but set risk thresholds by severity tier rather than one blanket percentage. A 0.1% leak rate is tolerable for brand-voice drift and completely unacceptable for regulated financial advice — a single violation is a compliance incident. High-risk hard-block rules need additional defense layers; different rules carry different acceptable residual risks, confirmed by the customer in writing — do not hand over a single aggregate number.

### Follow-up answers to prepare in advance
1. Violating content has already reached a user — what now?
> Incident process: pull the full conversation trace; add the case to the red-team test set; locate the weakest defense layer and iterate; report the event, its blast radius, and the fix transparently to the customer.

2. Brand voice is inherently subjective — how do you evaluate it?
> Build a structured scoring rubric together with the brand team, decompose the vague “brand voice” into scorable items, and calibrate the LLM judge against human labels.

### Common mistakes
1. Relying only on the system prompt, believing the prompt alone can deliver “never”.
2. Promising the customer zero violations.
3. After catching a violation case, only changing the prompt without adding the case to the automated test suite — the problem keeps recurring.
4. Ignoring rule severity tiers and applying the same guardrail standard to financial-regulatory rules and brand-style rules.

### Key takeaways
- No single defense layer is foolproof; rely on defense in depth, layers stacked on layers.
- Separate hard blocks (regulatory compliance) from soft quality requirements, with differentiated residual-risk thresholds.
- Turn every production violation into an automated test case, and keep iterating the guardrails.
- Disclose risk to the customer honestly; never promise an impossible “zero mistakes”.

---


Giving the residual-risk numbers honestly is the right move, but set a risk budget by severity tier instead of simply using one uniform percentage. A 0.1% leak rate is tolerable for brand-voice drift and entirely unacceptable for regulated-financial-advice rules, where a single violation constitutes a compliance incident. Hard-block rules should be configured with deeper defense layering, and the customer should confirm an acceptable residual risk for each rule individually, not just one blanket aggregate number.
