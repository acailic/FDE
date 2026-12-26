<!-- en-source: docs/09-面试题/10.客户面手艺/9.token计算.md sha256:1fc0a6f4b48d79b177dfefbe70567df3ed0dd32ad3144692485524ba80e9258c -->
# Estimation: how many large language model (LLM) tokens does a Fortune 500 customer-support organization consume per day?


**Key takeaways:** State the decomposition formula before computing (conversations × LLM calls per conversation × tokens per call), narrate every assumption out loud, run the sanity check in reverse, and then complete the advanced FDE move (this is Fermi estimation): proactively convert the tokens into cost and a rate limit, then re-evaluate that spend against the labor cost it assists.

## How to approach it
Fermi estimation questions in the FDE loop (Google's “general cognitive ability” round, Palantir-style estimation) are scored on three dimensions: **a clean decomposition framework stated before any arithmetic**, assumptions that hold up at every step and are stated aloud, and a sanity check at the end. The FDE role adds a fourth, bonus dimension: proactively converting tokens into dollars and rate limits, because that is exactly what you will be discussing with customers every week. Narrate the entire thought process out loud; a person who silently computes an answer scores lower than one who estimates while explaining the reasoning.

## A strong reference answer
“I'll set up the computation framework first: total tokens per day = conversations per day × LLM calls per conversation × tokens per call. I'll estimate each term one by one, then run a sanity check.

Conversations per day: a Fortune 500 consumer business, say a telecom, has roughly 50 million customers. If 2% of them contact support in a given month, that is 1 million inquiries per month, about 33,000 per day. Round up to 50,000 per day to cover web chat, email, and speech-to-text scenarios as well.

LLM calls per conversation: a modern support agent does not make just one LLM call. A single conversation includes intent classification, 2–3 RAG retrievals with generation, possibly a tool-calling loop, and a summary written into the CRM. Estimate 10 LLM calls per conversation.

Tokens per call: input tokens dominate — system prompt (about 1k), retrieved context (about 3k), conversation history (about 1–2k; we take the floor of 1k) — so about 5k input plus about 500 output → about 5.5k tokens per call in total. Note the imbalance between input and output token counts: input tokens dominate. That matters: although input tokens cost less per token, this is exactly where prompt caching pays off.

Multiply: 50,000 × 10 × 5.5k ≈ 2.75 billion tokens/day. I'll give a range: 1–5 billion tokens/day.”

![Token counting](../../../../docs/09-面试题/10.客户面手艺/token.png)

> Diagram
> 50000 conversations × 10 calls per conversation × 5500 tokens per call = 2.75B tokens/day, range 1B–5B
> The differentiating advanced move: keep computing
> Blended-rate estimate: about \$3,000–8,000/day
> Sustained rate limit: about 32k tokens/second
> Compare against the human payroll bill (the only meaningful comparison)
> Order of magnitude is the point, precision is not required. Say every assumption out loud; the range is the answer.

Reverse sanity check: 2.75 billion ÷ 86400 seconds ≈ 32k tokens/second of sustained throughput, possibly tripling at peak, about 100k tokens/second. That is a large number, but reasonable for enterprise-grade serving; it also shows that rate limits are a topic that needs a serious conversation, not a checkbox to tick.

Next, convert to money, because this is what the customer asks about right afterward: assume a blended rate of roughly \$1–3 per million tokens (input and output combined), which is about \$3,000–8,000 per day, or \$1–3 million per year. (On a price list, output tokens cost more per token than input tokens, so the precise calculation is: 2.5 billion input tokens × the input price + 250 million output tokens × the output price, priced per million tokens; the blended rate is a simplification, not a formal quote.) Compare that against the labor cost of this 5,000-person support team: roughly \$250 million per year in total labor cost. The LLM spend is about 1% of the labor cost it empowers, so the ROI discussion centers on the **self-service resolution rate for support issues**, not the per-token price. If the customer wants to shrink this bill: enable prompt caching for the system prompt and context (those 5k input tokens are highly repetitive), apply model routing (run intent classification on a small model), and batch-generate the CRM summaries in off-peak hours — these moves easily cut token usage by 3–5x.

## Questions the interviewer will ask next
- “Which assumption is your estimate most sensitive to?”: LLM calls per conversation (the calls in an agent loop can be 3, or they can reach 30). Saying this shows you know the error bars on your estimate.
- “What changes if it is voice support instead?”: speech-to-text tokens on top, latency-target constraints, streaming output.
- “The CFO says this is too expensive.”: re-walk each cost lever, and re-analyze the spend side by side with the cost of the inquiries deflected by self-service (about \$5–10 per inquiry).
- Scenario perturbations: switch to a B2B business, grow the document corpus 10x, move to on-premises private deployment. Your formula framework should absorb such changes in one line, and understanding what “absorb in one line” means is itself very valuable. B2B scenario: conversation volume drops (2000 per day instead of 50,000), but tokens per call triple because the documents are heavier, so 2000 × 10 × ~16.5k ≈ 330 million tokens/day — one order of magnitude lower, formula unchanged. Document corpus 10x larger: total tokens barely change, because corpus size never appears in the decomposition formula at all; retrieval still returns the same top-k document chunks per call — saying this is the core insight this perturbation is designed to test. On-premises private deployment scenario: the money calculation is replaced by a GPU count, and this arithmetic needs careful handling. Of the 32k tokens/second the overwhelming majority are input tokens: roughly 2.9k/second are prompt tokens processed in the prefill phase, roughly 2.9k/second are output tokens generated in the decode phase; the two phases load a GPU completely differently, so you cannot compute the GPU count by dividing total throughput by a single GPU's decode speed. Size the hardware based on benchmarks of that model under this mixed prompt-and-response workload and the latency target, then layer on a 3x peak multiplier and redundancy (state that this part is full of assumptions) — but the formula framework adapts seamlessly. What the three scenarios have in common: **the decomposition formula itself does not change at all; only its factors move**, and that is exactly the point of a decomposition framework.

## Common mistakes
- Burrowing into the arithmetic before writing down the decomposition formula — the number-one point loser.
- Assuming one LLM call per conversation (which reveals you have never built an agent system), or ignoring the asymmetry between input and output token counts.
- Skipping the sanity check, so a 1000x error goes straight through unnoticed.
- Stopping once the token count is computed. In an FDE Fermi estimation, the token count is only the warm-up; cost, rate limits, and cost-reduction levers are the core task.

---

# Editor's note
The bonus move unique to the FDE question: proactively convert tokens into dollars and a rate limit, then re-evaluate that spend against the labor cost it assists, because that is the actual conversation you have with the CFO. Assuming one LLM call per conversation exposes you as someone who has never built an agent; a modern support workflow includes intent classification, retrieval, tool loops, and CRM summaries. When the interviewer asks which assumption your estimate is most sensitive to, name **LLM calls per conversation** directly, because the agent-loop call count ranges from 3 to 30 — that is where the error band comes from.

### Discussion


One more phrasing that signals senior thinking: write the answer as **a range with a dominant uncertainty term**, rather than a point estimate dressed up with a sanity check. Saying “the result is between 1 and 5 billion, and nearly all of that range's spread comes from LLM calls per conversation” tells the interviewer you know the weak point of your own model — which matters more than the midpoint number.
