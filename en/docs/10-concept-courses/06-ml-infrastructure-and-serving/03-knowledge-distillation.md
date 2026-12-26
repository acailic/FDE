<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/03-知识蒸馏Distillation.md sha256:1c6f0f9d5a964a7c42d242b3b161f3d543eeee711af5ef2c1eca2ecfe9ba5978 -->
# Knowledge distillation

One-sentence intuition: let a big (or strong) teacher pass its "soft knowledge" to a small (or cheap) student — the goal is approaching the teacher on your task distribution, not copying the teacher's parameter count onto a general leaderboard.

## Intuition

**Knowledge distillation (KD)** in its classic form: the student fits the teacher's output distribution (soft labels / logits) instead of only learning the hard 0/1 labels. For LLMs, common variants:

| Form | What the teacher provides | What the student learns |
|------|--------------|------------|
| Response distillation | Complete high-quality answers | SFT-style imitation |
| Reasoning distillation | Traces with chain-of-thought | learns decomposition steps (watch for leakage and verbosity) |
| Preference distillation | Preference pairs / rankings | aligns style and safety |
| Features / hidden states | Intermediate representations | rarely usable with black-box API teachers |
| Tool-trace distillation | Successful tool-call traces | learns when to call and the argument formats |

With a black-box API as the teacher, you can usually only do **data distillation** (generating synthetic supervised data), with no access to logits — it still works, but it is "imitation learning"; guard against the student copying the teacher's hallucinations.

```mermaid
flowchart LR
  T[Teacher model] --> D[Synthetic/labeled data]
  H[Human golden set] --> D
  D --> S[Student training]
  S --> E[Eval gate]
  E --> P[Production routing: student first]
```

Difference from quantization: quantization barely changes the architecture; distillation often yields a **smaller model or shorter inference**, and can change the task head and the prompting strategy.

## Worked example (numbers/scenarios)

**Scenario A: support intent + slots**

Teacher: a large model zero-shot. Student: 1B–3B, or a classic classifier.  
Process: the teacher labels historical tickets → 5% human spot check → train the student → in production 90% of traffic goes to the student, and low confidence escalates to the teacher.

| Metric | Teacher | Student | After routing |
|------|------|------|--------|
| Intent F1 | 0.91 | 0.88 | 0.90 |
| Unit price | 1.0× | 0.05× | ~0.2× |
| P95 | 800ms | 40ms | 120ms |

**Scenario B: RAG answer distillation**

Use the teacher to generate answers for "retrieved context + question"; the student learns only **when retrieval context is present** — avoiding parametric memory being treated as knowledge, and reducing hallucination transfer. The Eval watches faithfulness, not just fluency.

**Scenario C: a failed distillation**

Distilling only "open chat" made the tool-call format collapse. Fix: the training set must include tool-call positive/negative examples; the gate must include schema checks.

## Trade-offs interviewers ask about

1. **Distillation vs directly quantizing the big model**  
   - Need extreme latency / edge → distill or go small; only need it to fit in memory → quantize first.

2. **Soft-label logits vs hard-answer SFT**  
   - With a white-box teacher, soft labels are richer; with an API teacher, use high-quality answers + diverse sampling.

3. **Distill all the way vs keeping the teacher as a cascade**  
   - Cascades are steadier (see model routing); distillation cuts cost. The two often coexist: student + escalation.

4. **Synthetic data amplification vs quality**  
   - Unfiltered amplification amplifies bias and hallucination. You need diversity and review, not just record counts.

## How FDEs use this in the field

- **Scope**: pin down 1–2 high-QPS intents to distill first; avoid "distilling the whole GPT".  
- **Data ownership**: synthetic data, the teacher's ToS, and customer data residency must clear legal.  
- **Versions**: a teacher generation change calls for re-distillation or at least a regression run (linked to the MLOps migration note).  
- **Routing**: escalate by confidence/rules, keeping the teacher as a safety net.  
- **Infrastructure**: bookkeep training compute and inference separately; see the GCP note on GPU quotas.

## Related notes in this knowledge base

- Same track: [02 quantization](./02-quantization.md), [04 serving](./04-inference-serving-vllm-tgi.md)  
- LLM: [fine-tuning vs RAG vs prompt](../01-llm-and-genai-fundamentals/12-fine-tuning-vs-rag-vs-prompt.md), [Model routing and cascading](../01-llm-and-genai-fundamentals/27-model-routing-and-cascading.md), [Synthetic data generation](../03-evaluation-and-ml-fundamentals/13-synthetic-data-generation.md)  
- MLOps: [model CI-CD](../05-mlops-and-lifecycle/03-model-ci-cd.md)

## Recap

Distillation is a data-engineering + training project that swaps expensive intelligence for cheap intelligence. FDEs control risk with narrow tasks, the golden set, and a cascade fallback. The next note moves on to choosing an inference serving engine.


## Going deeper: the data recipe

Good distillation data usually mixes:

1. de-identified successful traces from production;  
2. diverse teacher-generated answers (filtered after multi-temperature sampling);  
3. hard cases and refusals;  
4. tool-call positive and negative examples.  

A skewed mix (all long CoT) makes the student slow and expensive — the opposite of what distillation is for.

### Field checklist

- [ ] Task scope narrow enough, golden set clear enough
- [ ] Teacher ToS / data residency reviewed
- [ ] Student + escalation routing has a switch
- [ ] Teacher generation changes trigger the regression / re-distillation policy
- [ ] Unit-economics comparison table (teacher/student/cascade)

### Common misconceptions

Distilling "the whole general chat"; unfiltered synthetic data; deleting the teacher after launch with no fallback; learning only the answers and not "when to refuse".


## Common confusion points

- Distillation is not "compressing a file"; it is **re-learning**.  
- A student beating the teacher on one slice may just reflect a narrower task; it doesn't mean stronger in general.  
- Trace distillation must guard against learning the teacher's hallucinations and over-long CoT.

## Interview 60 seconds

For high-QPS narrow tasks I train a student on teacher-generated/labeled data; in production the student goes first and low confidence escalates to the teacher; I prove it with the golden set and unit economics, not just "the model is smaller".

## References and sources

- Original synthesis: response/trace distillation coexisting with routing in LLM settings.  
- Hinton et al.'s classic knowledge distillation idea (concept level).  
- Industry common practice of "using big models to generate data to train small models".  
- The routing, fine-tuning comparison, and synthetic data notes in this knowledge base.
