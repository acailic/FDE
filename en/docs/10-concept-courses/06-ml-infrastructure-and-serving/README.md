<!-- en-source: docs/10-概念课程/06-ML基础设施与Serving/README.md sha256:d5a8996b9412e656d6e603c5afc3eb20c83325bf95a5d71200f24bf1bf4cf018 -->
# 06 · ML infrastructure and Serving

The concept track on inference and training infrastructure for FDEs: memory, quantization, distillation, Serving engines, continuous batching, PagedAttention, speculative decoding, distributed training (FSDP), the GPU execution model, and multi-tenant noisy-neighbor governance. Original Chinese content, with an emphasis on capacity planning and field trade-offs; read alongside `docs/05-能力补强/GCP云架构与基础设施.md` and `docs/03-AI落地/生产化清单.md`.

## How to read it

1. **The capacity foundation**: **01 memory** → **09 GPU architecture** — understand the bottleneck first.  
2. **Smaller and faster**: **02 quantization**, **03 distillation**, **07 speculative decoding**.  
3. **The main Serving chain**: **04 engines** → **05 continuous batching** → **06 PagedAttention** → **10 fair share**.  
4. **The training side, for awareness**: **08 FSDP** (for fine-tuning/full-parameter plan conversations).

## Topic index

| # | File | In one sentence |
|---|------|--------|
| 01 | [GPU memory and VRAM](./01-gpu-memory-and-vram.md) | Weights+activations+KV all fighting for the same desk |
| 02 | [Quantization](./02-quantization.md) | Fewer bits traded for memory bandwidth |
| 03 | [Knowledge distillation](./03-knowledge-distillation.md) | A teacher trains a cheap student |
| 04 | [Inference Serving: vLLM and TGI](./04-inference-serving-vllm-tgi.md) | Engines and gateways in layers |
| 05 | [Continuous batching](./05-continuous-batching.md) | Requests get on and off at the iteration level |
| 06 | [PagedAttention](./06-paged-attention.md) | KV paged like virtual memory |
| 07 | [Speculative decoding](./07-speculative-decoding.md) | A small draft plus a large verifier speeds up decoding |
| 08 | [Distributed training and parallelism: FSDP](./08-distributed-training-and-parallelism-fsdp.md) | Sharded data parallelism saves memory |
| 09 | [GPU architecture and execution model](./09-gpu-architecture-and-execution-model.md) | Throughput-oriented and bandwidth-bound |
| 10 | [Noisy neighbors and the KV fair share](./10-noisy-neighbor-and-kv-fair-share.md) | Multi-tenant isolation of the blast radius |

## Elsewhere in this knowledge base

- [Productionization checklist](../../03-ai-in-production/productionization-checklist.md)
- [GCP cloud architecture and infrastructure](../../05-skill-building/gcp-cloud-architecture-and-infrastructure.md)
- [05 MLOps and the lifecycle](../05-mlops-and-lifecycle/README.md)
- [04 Production system design](../04-production-system-design/README.md)
- [01 LLM and GenAI fundamentals](../01-llm-and-genai-fundamentals/README.md) (KV cache, model selection, routing, and more)
