<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/04-推理Serving-vLLM-TGI.md sha256:82bdb3220529ec12160aba4e83ed4425f9b63a58777d66158c8957997f6ea6c2 -->
# Inference serving: vLLM / TGI

One-sentence intuition: a serving engine turns "loading weights + scheduling requests + efficient decoding" into a stable service; vLLM, TGI and similar are the common open-source options — pick by ecosystem, features, and the team's operations surface, not by brand faith.

## Intuition

When self-hosting an LLM, bare `transformers generate` struggles to hold up in production. Dedicated engines usually provide:

- model loading and multi-adapter support;  
- **continuous batching** and paged KV (see notes 05/06 on the same track);  
- OpenAI-compatible HTTP and streaming tokens;  
- tensor parallelism and quantized loading;  
- metrics (queue, throughput, memory).

| Engine (illustrative) | Common impression | FDE focus |
|--------------|----------|------------|
| vLLM | High throughput, active PagedAttention ecosystem | version/model compatibility matrix, multi-LoRA |
| TGI (Text Generation Inference) | Hugging Face ecosystem integration | Hub workflows, container operations |
| TensorRT-LLM and similar | Peak-performance potential | compilation/engine build cost, hardware lock-in |
| Cloud-hosted endpoints | Low ops burden | data residency, deprecation, unit price |

```mermaid
flowchart LR
  C[Client] --> G[Gateway/auth/rate limiting]
  G --> E[Serving engine]
  E --> GPU[GPU pool]
  E --> M[metrics]
  G --> L[Logs/traces]
```

The layering FDEs usually land on: the **gateway owns product policy** (tenants, budgets, routing), the **engine owns model execution**. Never let business services connect directly to GPU pods.

## Worked example (numbers/scenarios)

**Scenario A: POC → staging**

1. Start the engine in Docker on a single card and verify the OpenAI-compatible endpoint end to end;  
2. Fix `max_model_len`, concurrency, and timeouts;  
3. Hook up golden-set smoke tests;  
4. K8s Deployment + GPU nodeSelector + PDB;  
5. The readiness probe checks "the model is loaded", not just that the port is open.

**Scenario B: multi-LoRA tenants**

One copy of base weights, hot-swapping adapters. Watch out for: the memory and scheduling fairness of adapter switching; register an Eval for every adapter. If the engine proves unstable, fall back to "one dedicated copy per tenant" (expensive but strongly isolated).

**Scenario C: mixing with SaaS**

Internal documents go to the self-hosted model; general chit-chat goes to SaaS. The gateway routes by intent; observability uses a unified field `backend=vllm|vendor`.

## Trade-offs interviewers ask about

1. **Self-hosting vs pure API**  
   - Residency / cost / customization → self-host; speed to market / fewer GPUs → API. See the enterprise model-selection note.

2. **vLLM vs TGI vs others**  
   - Compare: whether the needed model is supported day-0, quantization, multi-LoRA, the team's existing experience, issue activity. Build a scoring sheet; don't argue in the abstract.

3. **Rate limiting inside the engine vs at the gateway**  
   - You need both: the engine guards against OOM; the gateway guards against noisy tenants (see [10](./10-noisy-neighbor-and-kv-fair-share.md)).

4. **Resident model vs load on demand**  
   - Resident means low latency; on-demand saves idle cost. Cold starts can take tens of seconds — the product must expect that.

## How FDEs use this in the field

- **Pin versions**: image digest, engine version, CUDA, and weight hash go into the registry.  
- **Load testing**: use the real prompt length distribution, not only short prompts.  
- **Security**: internal network / private links, no admin exposed to the public internet; see [GCP](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md) and the plain-language networking note.  
- **Checklist**: rollback = switch the image or switch the route; rehearse it once.  
- **Docs**: give the customer a one-pager "supported model list and known limitations".

## Related notes in this knowledge base

- Same track: [05 continuous batching](./05-continuous-batching.md), [06 PagedAttention](./06-paged-attention.md), [07 speculative decoding](./07-speculative-decoding.md)  
- Production: [containers and K8s in customer deployments](../04-production-system-design/13-containers-and-k8s-for-customer-deployments.md), [rate limiting](../04-production-system-design/05-rate-limiting.md)  
- LLM: [Enterprise deployment model selection](../01-llm-and-genai-fundamentals/29-enterprise-deployment-model-selection.md)  
- Productionization: the [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)

## Recap

The serving engine is the operating system of production inference. FDEs use gateway + engine layering, version pinning, and load-test acceptance instead of demoing generation in a notebook. The next note dissects why continuous batching raises throughput.


## Going deeper: production checklist (engine view)

- Readiness probe: take traffic only after the weights finish loading  
- Graceful shutdown: a timeout policy for in-flight streaming requests  
- Horizontal scaling: stateless replicas + external queue / gateway stickiness (if you depend on prefix-cache hits, don't scale blindly)  
- Resources: `nvidia.com/gpu`, node taints, PDB  
- Security: no admin on the public internet, network policies, secrets never baked into image layers  

### Illustrative selection scoring sheet

| Dimension | Weight | Engine A | Engine B |
|------|------|-------|-------|
| Model day-0 support | High | | |
| Quantization / multi-LoRA | Medium | | |
| Ops familiarity | High | | |
| Observability metrics | Medium | | |
| Community / support | Medium | | |

### Field checklist

- [ ] Image digest pinned
- [ ] Contract tests between the OpenAI-compatible layer and business expectations
- [ ] Load tests include the real length distribution
- [ ] Rollback rehearsed
- [ ] Gateway rate limiting and engine hard caps both in place

### Common misconceptions

Business services connecting straight to pod IPs; reporting good numbers from load tests with short prompts; ignoring that the tokenizer/chat template differs from training.


## Common confusion points

- OpenAI-compatible ≠ behavior-compatible (tool calling, log probabilities, and rate-limit headers can differ).  
- High engine benchmark scores ≠ better under your prompt length distribution.  
- Multi-LoRA saves weight memory; it does not automatically mean secure multi-tenant isolation.

## One-week rollout cadence

| Day | Action |
|----|------|
| D1 | Single-card engine + compatible API working end to end |
| D2 | Smoke-test Eval |
| D3 | K8s/GPU manifests and probes |
| D4 | Load test with mixed lengths |
| D5 | Gateway rate limiting + rollback rehearsal |

## References and sources

- Original synthesis: gateway/engine layering and the selection scoring sheet approach.  
- Public docs and architecture blogs of vLLM, TGI and similar projects (concept level; versions as of their time).  
- The K8s delivery, rate limiting, and model selection notes in this knowledge base.  
- Not tied to any single vendor's marketing line.
