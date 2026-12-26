<!-- en-source: docs/09-面试题/2.RAG和Agent系统/18.批处理流水线处理1000条记录.md sha256:345156b2e5c39f8e21865874b49e75ff82190efc93b7382d6770a734c82a1082 -->
# Run an LLM nightly over 10 million records, within budget. Design the batch pipeline
This unassuming design question separates the people who have actually run LLMs in production from those who have not. Batch API half-price discounts, idempotency keys, poison records, spend kill switches: this is the full checklist interviewers probe hardest.



## 17 Run an LLM nightly over 10 million records, within budget. Design the batch pipeline


> Short version: do the token math out loud, pick the smallest model that passes evals, and take the provider's batch API discount. Build a queue-driven pipeline with idempotency keys; give poison records a dead-letter queue; set a hard spend kill switch; after night one, process only incremental changes.

---

## How to approach it
Pin down three numbers that decide the whole design: the deadline (does “nightly” mean an 8-hour processing window?), the budget (cost per record), and fault tolerance (is 99.5% completion acceptable, or must every record complete?).
Then do a back-of-envelope estimate on the spot — interviewers explicitly probe token arithmetic. Example: 10 million records at roughly 1500 input tokens and 200 output tokens each is about 15 billion input tokens; at small-model batch pricing that is only a few thousand dollars a night, while frontier-model interactive API pricing costs 20-50x more. **The cost math is the core driver of the entire design.**

The optimization levers the math reveals, ranked by impact:

| Optimization lever | Impact on cost |
|---|---|
| Model choice | Pick the smallest model that passes evals; frontier-model interactive API costs 20-50x what small-model batch API does |
| Batch API | About 50% off within a 24-hour window |
| Prompt caching | Reuse the shared instruction prefix |
| Shorter prompts | 300 fewer tokens per prompt saves about 3 billion tokens a night |
| Input dedup | Skip exactly identical records before they are billed |
| Delta-only processing | Night two processes only changed rows; cost can drop 10-100x |

---

## A strong reference answer

![Flow diagram](../../../../docs/09-面试题/2.RAG和Agent系统/yiwantiao.png)

### Flow diagram
**Process 10 million records per night, within budget**
1. 10 million records (the nightly input data source)
2. Small side-by-side test (1000 samples): large model vs small model vs fine-tuned small model
> Note: before any infrastructure optimization, pick the smallest model that passes evals against the golden set.
3. Sharding: split into micro-batches of 100-1000 records
4. Queue: holds work items, not raw rows
5. Worker pool: provider batch API
> Note: roughly half price, a 24-hour completion window, no rate limits to fight; back off with jitter on 429 and 5xx errors.
6. Idempotency key: record ID + prompt version + model version
> Note: retries and re-runs neither reprocess nor double-bill.
7. Results table: written with the idempotency key as the primary key
8. Reconciliation: compare the expected processed count with the rows actually written
> Note: a poison record that fails repeatedly goes to the dead-letter queue instead of blocking the remaining 10 million; spend beyond budget trips the kill switch.

> Follow the idempotency-key thread: generated at step 6, written at step 7, verified at step 8. This mechanism is exactly what makes a 10-million-record job safe to restart midway.

```mermaid
flowchart LR
    A[10M records] --> B[Shard into micro-batches]
    B --> C[Queue]
    C --> D[Worker pool: LLM calls + retries]
    D -->|429/5xx after N failures| E[Dead-letter queue]
    D --> F[Checkpoint by idempotency key]
    D -->|spend reaches 120%| G[Kill-switch]
    F --> H[Results table]
```

> Settle the model and API tier first, then the infrastructure.
> For classification or extraction over 10 million records, reach for the smallest model that passes evals first. Run a side-by-side test on a 1000-record sample (large model, small model, fine-tuned small model) against the golden set before any other optimization.
> Then use the provider's batch API (Anthropic Message Batches, OpenAI Batch): about 50% off, a 24-hour completion window, and no rate limits to fight.
> If the nightly window is tight and the batch API's SLA cannot meet it, fall back to the regular streaming API with token-bucket rate limiting tuned to your rate cap.
> Example: at 2 million tokens per minute (TPM) of throughput, a single key needs about 125 hours to push 15 billion tokens (15B ÷ 2M = 7500 minutes). Finishing inside the nightly window therefore means many parallel keys, multiple regions, or the batch API; walk the interviewer through this math clearly.

### Pipeline architecture: queue-driven
Records are split into work items (micro-batches of 100-1000); workers process the items; results land in a table. Every work item carries an **idempotency key (record ID + prompt version + model version)**, and results are written with that key as the primary key. Re-runs and retries therefore neither reprocess nor double-bill.
Retries use **exponential backoff with jitter** on 429 and 5xx errors with a retry cap; a record that fails repeatedly goes to the **dead-letter queue** instead of dragging down the whole job. A malformed record must never block the remaining 10 million.
When the job ends, run reconciliation: compare the expected count with the rows actually written and emit a completion report.

### Cost and spend controls
At this scale prompt engineering is a cost lever too: cutting 300 redundant template tokens per prompt saves about 3 billion tokens a night. Turn on **prompt caching** for the shared instruction prefix.
Hard spend controls: an alert at 80% of budget, and a kill switch at 120%. Runaway retries produce enormous bills — a pit hit in real production.

### Quality assurance at scale
10 million outputs cannot be checked by eye: schema-validate every response (structured output); auto-retry once on a parse failure; sample about 0.1% per run and grade it against the golden set with an LLM judge or human QA.
Monitor quality metrics for each run right next to throughput; a quality drop from a model or prompt version change should surface in the next morning's report, not in a customer complaint.

### Default to incremental processing
Night two should process only the delta — new/changed records, via an updated-at watermark or change data capture (CDC) — not rerun all 10 million.
Quick math shows this is the highest-impact part of the entire design (using real small-model batch reference rates):
15 billion input tokens at \$0.15/M is \$2250; 2 billion output tokens at \$0.60/M is \$1200; about **\$3450 per night** in total.
Blindly rerunning everything costs about \$103k a month.
At a realistic 2% daily change rate, incremental processing costs only about **\$69** a night.
The full-rerun pipeline and the incremental pipeline produce the exact same results table, at 50x different cost.
No model choice, caching, or discount reaches this order of savings. So “what changed since the last run” is the first architectural question, not a later optimization.

### Questions interviewers ask next
1. “The batch API has returned only 92% of results by morning — what do you do?”
> Re-enqueue the remainder onto the interactive API path; design downstream consumers to tolerate partially refreshed data.
2. “Where do the results live?”
> A versioned results table keyed on record ID + prompt version; downstream can pin a version or migrate.
3. “How would you cut the cost 10x?”
> A smaller or fine-tuned model, caching, shorter prompts, input dedup, delta-only processing.

### Common mistakes
1. Not doing the token math: an instant fail on this question.
2. Ignoring the batch API and idempotency keys.
3. One poison record blocking the entire job.
4. Skipping output validation; then discovering in the morning that 4% of the 10 million rows failed JSON parsing.

### Key takeaways
- Token math is the core of the design; talk through the arithmetic on the spot and use it to settle the model and API tier.
- When the time window allows, the batch API cuts cost roughly in half.
- Idempotency keys + a dead-letter queue make re-runs safe and keep poison records from wrecking the job.
- Set a hard spend kill switch; after the first run, process only incremental changes.

---

### Additional annotation
The idempotency-key design (record ID + prompt version + model version) is itself correct, but watch the consequence: **every prompt or model version update invalidates all historical results and triggers a full rerun of 10 million records, directly canceling the savings incremental processing bought you.**

For non-critical fields you can usually keep the old results and reprocess only when the record content itself changes — accepting a dataset that mixes results generated under different prompt versions. Whether that is acceptable is a product decision, and this design forces you to confront it.
