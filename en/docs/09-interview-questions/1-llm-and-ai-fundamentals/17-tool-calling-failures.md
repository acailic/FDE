<!-- en-source: docs/09-面试题/1.LLM和AI基础/17.工具调用失败.md sha256:9feb5bcadc082f3d9fed3d139e1113b43c326c6af038ec156cd2fbafb7e1a1f6 -->
# What are the failure modes of tool/function calling, and how do you handle them in production?
> Malformed arguments, calls to the wrong tool, hallucinated arguments, retry death spirals: the complete failure taxonomy, plus the production defenses (validation, idempotency, capped retries) that separate ordinary developers from senior engineers.

**Question 17: What are the failure modes of tool/function calling, and how do you handle them in production?**


> 💡 One-sentence summary: the genuinely dangerous failure is not malformed JSON but **arguments that are syntactically valid yet hallucinated in content** (say, an order ID the user never provided) — such calls execute normally but operate on the wrong data.
> Defense in layers: schema validation before execution, then semantic validation; authorization lives at the tool layer (never in the prompt); side-effecting operations use idempotency keys; cap retries; write tool descriptions that are clear and non-overlapping.

## How to approach it
Don't reach for scattered anecdotes; the interviewer wants to see that you understand tool calling's several independent failure scenarios and have designed a defense for each. Cover both directions: the model calling tools wrong, and tools returning errors to the model. Finish with a production-hardening checklist.

### Good example answer
Tool calling means the model outputs a structured request (tool name + JSON arguments) that your code then executes. Here is what goes wrong at each stage of the lifecycle:

```mermaid
flowchart LR
    M[Model] -->|"Tool call (name + JSON arguments)"| V[Validator]
    V -->|"Validation passes"| T[Tool]
    T -->|"Returns result / error"| M
    V -->|"Validation fails"| M
    note1["Failure scenarios: malformed output, hallucinated arguments, wrong tool chosen, missing call, runaway loops<br/>Defenses: schema validation, semantic validation, idempotency keys, retry caps, circuit breaking and graceful degradation"]
```

## Failure mode taxonomy
### Model-side failures
1. **Malformed output**: invalid JSON, missing required fields, wrong field types (a string like “30 days” passed where an integer is required). Native tool-calling APIs and strict mode/schema constraints sharply reduce how often this happens, but it never disappears entirely.
2. **Hallucinated arguments**: syntactically flawless, but the argument values are invented by the model. For example, making up an order ID the user never gave, or guessing the user's email. **This is the highest-risk failure class** — the call executes normally, but on the wrong data.
3. **Wrong tool / unnecessary calls**: the user asks about the refund policy, and the model calls the refund endpoint; or it should simply answer directly but calls a tool instead. The root cause is usually vague tool descriptions and unclear boundaries of responsibility between tools, leaving the model confused about what to pick.
4. **Failing to call a tool**: the model answers straight from internal memory (say, replying “your order shipped on Tuesday”) without calling the lookup tool for fresh, real data. **These failures happen silently and produce no error logs at all, which makes them extremely dangerous.**
5. **Loops and runaway execution**: the agent repeatedly calls the same failing tool, spinning into an infinite retry loop that burns tokens and trips rate limits.

### Tool-side failures
1. **Timeouts, 500 errors, rate limiting**: the downstream service is unstable and returns raw errors with terrible developer friendliness.
2. **Error messages the model cannot use**: returning machine-readable error codes the model cannot understand, so it cannot self-correct.
    > Comparison:
    > Version A: `{"err":403}` (meaningless to the model)
    > Version B: `{"error":"This order does not belong to the current user; please double-check the order number"}` (the model understands it and can relay it to the user)
3. **API schema drift**: the downstream API changes its fields while tool calls keep sending the old format, producing silent failures.
4. **Partial success**: in a batch call, some subtasks succeed and some fail.


Version A hands the model a pile of tokens it cannot interpret at all. The model typically reacts by guessing wildly (“looks like that order doesn't exist”), apologizing vaguely, or locking into a high-frequency retry death spiral.
Version B tells the model what happened, what it can try, and what it must absolutely not assert — and the model complies. Because **instructions inside a tool result are treated by the model as authoritative information** (this exact property enables the “tool-result injection” security attack, but here we can put it to work for us).

Rewriting the error payload a tool returns is the cheapest reliability optimization in this entire failure taxonomy: no retraining, no major prompt changes; you just word the tool's response for whoever actually reads it. From the moment your agent goes live, the reader of a tool response is no longer a human.

API schema drift causes serious problems too: once the API team renames a field, every tool call fails at once.

## How to handle it in production
1. **Validate the schema before execution**
    Run JSON schema validation on every tool call (Pydantic, JSON Schema). On failure, return the validation error to the model and allow a limited number of retries; cap retries at 2-3. This resolves the vast majority of malformed-JSON problems.

2. **Validate semantics, not just syntax**
    Before actually executing the tool's logic, check that the entities the arguments reference really exist and belong to the current user. This defends against “hallucinated order ID” risks. **Authorization logic must live in the tool-layer code and must never live in the prompt.**

3. **Design for failure, safely**
    - Every side-effecting operation (refunds, order creation) must carry an **idempotency key**, so repeated execution cannot cause business incidents — e.g. a refund being executed multiple times.
    - Provide a dry-run mode.
    - Add a human confirmation step for irreversible operations.
    - Every tool follows the principle of least privilege.

4. **Bound the loop; set up circuit breaking and graceful degradation**
    Set a maximum number of tool-call rounds per conversation; stop retrying when the same error repeats, degrade gracefully, and report the error directly to the user — no death spirals.

5. **Rewrite the error messages tools return**
    Do not dump raw backend errors back into the LLM. Rewrite machine error codes as natural-language errors the model can understand, telling it what went wrong and how to fix it. Low cost, high payoff for reliability.

6. **Observability and evaluation**
    - Log every tool call in full: arguments, and returned results. Track a failure rate per tool.
    - Maintain an eval case set that includes “no tool should have been called” scenarios. Run it on every prompt change and every model version switch.
    - For missing-call failures: track the tool-call rate per user intent and alert as soon as it drops. A request about order status should trigger the lookup tool; if the call rate falls after a model change, that is a missing-call regression live in production.

## Where interviewers take the follow-ups
- “How do you stop the model from making up an answer and skipping the tool call?”
  > Key points to hit: add explicit prompt constraints; add eval cases where the correct behavior requires calling a tool, and assert the tool actually fired; monitor the tool-call rate per intent in production; re-verify known entities at the tool layer, never trusting model output.
- “What are the gotchas of parallel tool calls?”
- “How do you handle partial success?”

## Common wrong answers (pitfalls)
- Covering only malformed JSON — a surface-level answer that ignores the failures that actually cause production incidents, like “syntactically valid but hallucinated arguments”.
- Writing authorization logic into the system prompt.
- Retries with no cap, so an API outage leaves the agent in an overnight death loop.
- Ignoring the missing-call failure class entirely — precisely because it produces no error logs.

## Key takeaways
1. The failure taxonomy matters more than any single fix: distinguish model-side from tool-side failures, and stress that **syntactically valid hallucinated arguments are the highest-risk failure**.
2. Two layers of validation before execution: schema validation + semantic validation; authorization lives in tool-layer code — never depend on the prompt for authorization.
3. The keys to production hardening: idempotency keys, retry caps, per-conversation loop limits, clear and precise tool descriptions, rewritten error messages, continuous evaluation.

---

### Supplementary material

> Missing-call failures need their own detection: as noted above, they emit no error logs. Add cases to the eval dataset where the correct behavior requires calling a tool, and assert that the tool actually fired.
> Production logs cannot catch “the model answered from stale memory instead of calling the tool”, because the output looks perfectly normal. Only a standard test case where the known ground truth has changed will reproduce the problem.


> One production monitoring idea: track the tool-call rate per user intent and alert when it drops. For example, after a prompt change or a model switch, order-status queries stop triggering the lookup tool. Even when each individual reply looks fine, the missing-call regression shows up as a falling call-rate metric.

---

### Terminology table
| English term | Meaning |
| ---- | ---- |
|Tool/function calling|tool / function calling|
|Malformed arguments|malformed arguments / wrongly formatted arguments|
|Hallucinated parameters|hallucinated parameters|
|Retry loops|retry loops|
|Schema validation|schema validation|
|Semantic validation|semantic validation|
|Idempotency keys|idempotency keys|
|Side effects|side effects (operations that modify data)|
|Circuit breaker|circuit breaker|
|Graceful degradation|graceful degradation|
|Dry-run|dry run / trial run|
|Least-privilege|least privilege|
|Schema drift|schema drift|
|Missing-call mode|missing-call mode|
