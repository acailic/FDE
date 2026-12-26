<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/13.安全护栏设计.md sha256:fdfd87a09fba80b196932e2122539195d96d26d0b87309398ed83048ddcc6d0f -->
> Terminology notes:
> guardrails: safety guardrails / safety verification checkpoints
> jailbreak: jailbreak prompts (prompt jailbreak)
> PII: personally identifiable sensitive information
> canary-string: canary string (a planted watermark string used to detect system prompt leakage)
> defense-in-depth: defense in depth
> holdback: text holdback (buffering a small chunk of tokens in streaming output before the safety scan)
> FDE = Forward Deployed Engineer


# Designing guardrails into the request flow of an LLM serving system: where in the pipeline do they sit, and which risk does each one catch?

An Anthropic-style system design prompt: architectural safety. The answer describes the pipeline diagram in words — 5 verification checkpoints, the risk class each one intercepts, the latency cost each one adds, plus the streaming-output complication that the vast majority of interview candidates miss.


**Designing guardrails into the request flow of an LLM serving system: where in the pipeline do they sit, and which risk does each one catch?**


> One-sentence summary: treat safety as an inherent property of the pipeline itself, not a filter bolted on afterwards. There are 5 checkpoints in total (gateway, pre-model, in-model, post-model, tool node), each intercepting a different class of risk at a different latency cost; only the tool node is enforced in code — all the rest are probabilistic detection. Streaming output must be handled explicitly: use a sliding-buffer scan plus a small token holdback, and every checkpoint must distinguish [flag and alert] from [block outright].


### How to approach it
This is a system design question wearing a security costume, so answer it the way you would answer a system design question: trace the request path in words, place checkpoints at each stage, and for every checkpoint say what it intercepts, what it misses, and how much latency it adds.

In Anthropic's interview rubric, the differentiator is the dimension called "architectural safety": treating safety as a native capability of the pipeline rather than a bolted-on filter, and explicitly handling the hard problem of streaming output.

### Strong reference answer
Request path: client → gateway → pre-processing → model → post-processing → (in agentic flows) tool execution → back to the client. Five checkpoints in total.

```mermaid
flowchart LR
    Client[Client]
    Gateway[Gateway<br/>~5ms<br/>auth / rate limiting / token caps<br/>blocklists, request ID]
    PreModel[Pre-model checks<br/>20~100ms<br/>injection / jailbreak classifiers, PII, scope policy]
    Model[In-model<br/>system prompt, instruction hierarchy, isolated context]
    PostModel[Post-model checks<br/>harmful content + PII scan<br/>canary checks, sliding-buffer streaming scan]
    Tool[Tool node checks<br/>allowlist, arguments, permission checks<br/>human approval, chain rules]

    Client --> Gateway
    Gateway --> PreModel
    PreModel --> Model
    Model --> PostModel
    PostModel --> Tool
    Tool --> Client
```

> The shaded tool node in the diagram is the only checkpoint with hard enforcement; every check upstream of it is probabilistic detection. But when multiple layers are independent, the compounding probabilities deliver far better protection — that is why defense in depth beats a single perfect filter.
> For example: suppose 5 checkpoints have miss rates of 30%, 25%, 40%, 20%, and 10% against some attack class; the attack gets through only if every layer misses at once:
> 0.30 × 0.25 × 0.40 × 0.20 × 0.10 ≈ 0.06% combined miss rate.
> No single layer is reliable enough on its own — even the best-performing layer still misses 1 attack in 10 — but stacked together, the layers block 99.94% of attacks.


The key premise here is **independence**: if the multiple layers are just several versions of the same classifier (with identical failure modes), they only amplify the same blind spot instead of lowering the miss rate.

So these 5 checkpoints deliberately use entirely different mechanisms: deterministic rules, classifier models, instruction hierarchy constraints, output scanning, and code-enforced tool policy — not five copies of the same thing.

Some of these checks can run in parallel rather than serially; when the pre-model checks run in parallel, the cost is the maximum, `max(50,60,40)=60ms`, rather than 150ms from naive addition — another reason to place checkpoints thoughtfully.

1. **Gateway layer (sub-millisecond to ~10ms)**

Authentication, rate limiting per user/key, token quota control, cheap deterministic screening, input length caps, a blocklist of known malicious patterns, format validation.
Catches: flooding at volume and the crudest, most blunt attacks;
Weakness: cannot recognize semantic risks.
The request ID is also generated here, and every downstream log keys off this ID — an indispensable piece of incident forensics.

2. **Pre-model checks (20–100ms)**
Semantic input-side checks: prompt injection / jailbreak classifiers (small fine-tuned models, or a Prompt-Shields-like service), policy-driven PII detection and masking, and business scope policy (for example, this insurance bot may only discuss insurance-policy content).

These checks run **in parallel, not serially**. And each check must distinguish: block, or flag only. High-confidence jailbreaks are blocked outright; medium confidence is only flagged and logged.

Why: if a customer service bot's false block rate reaches 2%, the user complaints pile up within a week.

3. **In-model checks**

The system prompt itself, and a model trained with instruction hierarchy, are themselves a guardrail layer; the lowest cost, but the weakest protection on its own.
Plus architectural choices: delimit and mark retrieved external content, and expose tools at task granularity rather than globally.


4. **Post-model checks**
Output-side checks: harmful content classifiers, output PII scans (the model can leak training data or context information that the input scan never caught), canary string checks (detecting the system prompt being regurgitated verbatim), format / structure validation, and citation completeness checks in RAG flows.

> The difficulty that separates senior candidates: streaming output.
> You cannot run full classification before the model has finished generating the reply, yet the user expects time-to-first-token under 1 second. The workable design: incremental sliding-buffer scanning over the text already emitted, with a small token holdback (say 50–100 tokens), scoring as the text accumulates; once an alert threshold trips, you can stop, retract, or replace the response mid-stream.
> Be honest about the limit: a prepared attacker can outrun the scanner; guardrails in streaming scenarios can only reduce risk, they cannot eliminate it.

5. **Tool node checks (agentic flows)**

Policy is verified **before a tool call executes**: an allowlist of tools available for the current task, argument schema validation, verification of the end user's actual permission scope, human confirmation gates for irreversible / outward-facing operations, and chain rules (banning combinations like [read private data] immediately followed by [write externally]).

This is the checkpoint with the strongest enforcement; all upstream checks are probabilistic detection, while this layer is enforced in code.

### Design shared across the pipeline
Every checkpoint emits structured events into the same trace (request ID, verdict, confidence score, latency); threshold configuration is decoupled from code (adjustable dynamically per customer and per security incident, without a redeploy); every layer has an explicit acceptable-miss-rate target. The essence of defense in depth is compounding interception rates across layers — in the interview, you need to be able to explain that multiplication clearly.

### What the interviewer will most likely ask next

> Defense in depth means 90% interception per layer compounds across layers — you must be able to state that multiplication logic.

### Directions the interviewer will probe next
- **Total latency budget?**
Gateway ~5ms; pre-model parallel checks ~50–80ms; post-model streaming scanning, amortized, adds almost no perceived latency; tool checks ~10ms.
On top of an LLM call that already takes several seconds, roughly 100ms of total overhead is acceptable to the business; 400ms from serial execution is not.

- **Do guardrails live on the gateway side, the product side, or the business application side?**
Generic checks (PII, jailbreak detection, rate limiting) are implemented once at the gateway so all applications behave consistently; business-specific policies (business scope, tool rules) live in the business application that has the context. Split the two — do not pick one.

- **How do you tune thresholds?**
Test candidate thresholds offline against labeled replays of production traffic; tally false positives and false negatives for every check weekly; every security incident and every red team finding becomes a labeled sample. Thresholds are calibrated and iterated continuously, not frozen once at launch.

### Common mistakes
- One giant filter in front of the model and no checks at all after it; output-side information leaks and tool abuse are the most expensive failure scenarios.
- Ignoring streaming output, then earnestly proposing to classify only after the full response is generated. The interviewer will almost certainly push on this point; raise it yourself in advance.
- Running every check serially and adding 300ms+ of latency; if you cannot quote the latency numbers per stage, you have no production deployment experience.
- Failing to distinguish [flag and alert] from [block] and making every detection a hard block; in production that blows up the support ticket queue, ends with the guardrails switched off entirely — the worst possible security outcome.


The text holdback in streaming gives you a scanning window, but it collides badly with tool calls:

if the model emits a tool call instruction mid-stream, the tool action may execute before the post-model scan has finished.

For agentic flows, tool node checks must be governed independently and cannot depend on the streaming text scanner; otherwise you block the text content while the high-risk action has already executed.
