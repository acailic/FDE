<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/02-量化Quantization.md sha256:0608143118804813972687aff892ac966fad794dac81ae461d4fe70628de94fa -->
# Quantization

One-sentence intuition: store numbers (weights/activations/KV) in fewer bits to buy memory and bandwidth; ideally quality drops only a little — but "a little" must be measured with your golden set, not blog screenshots.

## Intuition

Neural network parameters are FP32/FP16/BF16 by default. **Quantization** maps them to smaller representations such as INT8, INT4, FP8, dequantizing or doing integer arithmetic at inference.

| Type | When quantization happens | Characteristics |
|------|----------|------|
| PTQ (post-training) | Compress existing weights | fast and cheap; extreme bit widths can lose quality |
| QAT (quantization-aware training) | Simulate quantization during training | steadier; costly |
| Weight-only | Mostly compresses the parameters | saves memory; operators must support it |
| Weights + activations | W8A8 and similar | more throughput potential; harder calibration |
| KV quantization | Compresses the cache | friendly to long contexts |

Common notation: `W4A16` = weights at 4 bits, activations still 16 bits. GPTQ, AWQ, the GGUF/llama.cpp family, SmoothQuant and others are different engineering routes — an FDE tracks the **results contract** (latency, memory, golden set), not paper jargon to recite for show.

```mermaid
flowchart LR
  A[FP16 weights] --> B[Calibration data]
  B --> C[PTQ algorithm]
  C --> D[Low-bit weights]
  D --> E[Serving loads]
  E --> F[Golden-set regression]
```

Risks: long-tail tasks, math, tight JSON constraints, multilingual text — their sensitivity to quantization differs; **a similar average score does not mean all your slices are safe**.

## Worked example (numbers/scenarios)

**Scenario A: a 13B model on a 24GB card**

| Option | Rough memory feel | Quality action |
|------|----------|----------|
| FP16 | doesn't fit | — |
| INT8 | fits + low concurrency | run Core Eval |
| INT4 | higher concurrency | safety set + structured output are must-tests |

**Scenario B: quantization breaks the JSON**

The golden-set total score drops 1%, but schema failures go from 0.5%→3%. Unacceptable for the product. Remedies: keep higher precision on that path; or constrained decoding + retries; or quantize only the non-critical expert layers (if the framework supports it).

**Scenario C: the cost story**

Concurrency on the same card goes 2→5 and unit cost falls, but you need the [Eval gate](../05-mlops-and-lifecycle/07-eval-regression-suites-and-ci-gates.md) to prove quality; otherwise it's "cheap wrong answers".

## Trade-offs interviewers ask about

1. **4-bit vs 8-bit**  
   - 4-bit saves more; 8-bit is usually steadier. Default to 8-bit and try 4-bit once memory becomes the bottleneck.

2. **Quantization vs switching to a smaller model**  
   - When a small model's architecture fits the task better, it beats "a big model cut down to a weakened version". Compare with the same Eval suite.

3. **Weight quantization vs distilling into a smaller model**  
   - Quantization keeps the architecture; distillation can go smaller and faster but needs data and training (see [03](./03-knowledge-distillation.md)).

4. **One quantization scheme everywhere vs precision per path**  
   - Critical paths keep high precision; batch/summarization can be more aggressive — routing beats one-size-fits-all.

## How FDEs use this in the field

- **Process**: quantized artifacts go into the registry and get promoted as a new model version; no "hand-editing files to overwrite".  
- **Calibration set**: use non-sensitive samples from the customer's domain; don't rely only on public web wiki text.  
- **Hardware**: check the target GPU's FP8/INT8 tensor-core support; lock down the software stack versions.  
- **Acceptance**: all four gates pass — memory, P95, golden-set slices, safety set.  
- **Communication**: show the customer "how many cards saved / which question types degrade"; reporting only the average score is off-limits.

## Related notes in this knowledge base

- Same track: [01 GPU memory](./01-gpu-memory-and-vram.md), [03 distillation](./03-knowledge-distillation.md), [04 serving](./04-inference-serving-vllm-tgi.md)  
- MLOps: [Model registry and promotion](../05-mlops-and-lifecycle/02-model-registry-and-promotion.md), [Eval gate](../05-mlops-and-lifecycle/07-eval-regression-suites-and-ci-gates.md)  
- LLM: [Enterprise deployment model selection](../01-llm-and-genai-fundamentals/29-enterprise-deployment-model-selection.md)

## Recap

Quantization is a lever on memory and bandwidth, not a free lunch. FDEs price the "quality drop" with golden-set slices and contract tests. The next note covers distillation: a teacher model teaching a smaller student.


## Going deeper: calibration and domain shift

PTQ depends on the calibration data representing the production distribution. If the calibration set is all English wiki and production is all Chinese tickets + tables, the quality drop will "explode in concentrated spots". The calibration set should include: short instructions, long documents, JSON, tool calls, and refusal samples.

### Field checklist

- [ ] Quantization algorithm and bit width recorded in the registry
- [ ] Full regression across Core + Safety + schema
- [ ] Whether critical paths can keep higher precision
- [ ] Target GPU operator support confirmed
- [ ] Latency/memory comparison table against the unquantized baseline

### Common misconceptions

Looking only at the average score; going all-in on 4-bit in one shot; overwriting the original weights with a quantized file and no versioning; ignoring long-tail languages and code.

### Interaction with caches

When the weights change, prefix caches / engine compilation caches may need to be invalidated and rebuilt — treat a quantization switch as a promotion event.


## Common confusion points

- **INT8 training** and **INT8 inference PTQ** are not the same thing.  
- **GGUF, a consumer-side format**, and **server-side GPTQ/AWQ** run different workflows; don't copy files across.  
- **"Close enough"** must be defined by sliced Evals, not gut feeling.

## Interview 60 seconds

Quantization stores weights/activations/KV in fewer bits to buy memory and bandwidth; I start with 8-bit PTQ, accept with the customer's golden set + safety set, keep higher precision on sensitive paths, and promote the artifact as a new version.


## Interplay with continuous batching

The memory quantization saves should be deliberately converted into one of: higher concurrency, a longer window, or a smaller card model — pick one and write it into the goal, avoiding "memory saved but still running at the old concurrency", where the dividend evaporates into idle capacity.

Quantization is the means; the goal must be a capacity or cost outcome you can state.

## References and sources

- Original synthesis: PTQ/QAT, the W4A16 notation, and field acceptance gates.  
- Public methods such as GPTQ/AWQ/SmoothQuant (concept level).  
- Quantization loading docs of the inference frameworks (per current versions).  
- The model-selection and Eval gate notes in this knowledge base.
