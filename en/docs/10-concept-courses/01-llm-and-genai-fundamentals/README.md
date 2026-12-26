<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/README.md sha256:b67eee8e3f9cb8da44a6cafc4502b2d45624ccc7f784bbd02a14809eebad3a9d -->
# LLM and GenAI fundamentals (concept course)

This directory holds **original concept notes in Chinese**, focused on "intuition + worked examples + trade-offs + how FDEs use them in the field". It complements `docs/09-面试题/1.LLM和AI基础/`: the interview questions emphasize answer structure, while this course emphasizes conceptual depth and decision-making.

| No. | Title | File |
|------|------|------|
| 01 | Tokenization and tokens | [01 Tokenization and tokens](./01-tokenization-and-tokens.md) |
| 02 | Context window | [02 Context window](./02-context-window.md) |
| 03 | Embeddings and vector representations | [03 Embeddings and vector representations](./03-embeddings-and-vector-representations.md) |
| 04 | Transformer intuition | [04 Transformer intuition](./04-transformer-intuition.md) |
| 05 | Attention and self-attention | [05 Attention and self-attention](./05-attention-and-self-attention.md) |
| 06 | RoPE and positional encoding | [06 RoPE and positional encoding](./06-rope-and-positional-encoding.md) |
| 07 | Temperature, top-p, and sampling | [07 Temperature, top-p, and sampling](./07-temperature-top-p-and-sampling.md) |
| 08 | Constrained decoding | [08 Constrained decoding](./08-constrained-decoding.md) |
| 09 | Prompt engineering | [09 Prompt engineering](./09-prompt-engineering.md) |
| 10 | Chain of thought (CoT) | [10 Chain of thought (CoT)](./10-chain-of-thought.md) |
| 11 | Why LLMs hallucinate | [11 Why LLMs hallucinate](./11-why-llms-hallucinate.md) |
| 12 | Fine-tuning vs RAG vs prompt | [12 Fine-tuning vs RAG vs prompt](./12-fine-tuning-vs-rag-vs-prompt.md) |
| 13 | RLHF alignment | [13 RLHF alignment](./13-rlhf-alignment.md) |
| 14 | Reward models | [14 Reward models](./14-reward-models.md) |
| 15 | Constitutional AI and RLAIF | [15 Constitutional AI and RLAIF](./15-constitutional-ai-and-rlaif.md) |
| 16 | KV cache | [16 KV cache](./16-kv-cache.md) |
| 17 | LoRA and parameter-efficient fine-tuning | [17 LoRA and parameter-efficient fine-tuning](./17-lora-and-parameter-efficient-fine-tuning.md) |
| 18 | Direct preference optimization (DPO) | [18 Direct preference optimization (DPO)](./18-dpo-direct-preference-optimization.md) |
| 19 | PPO and GRPO policy optimization | [19 PPO and GRPO policy optimization](./19-ppo-and-grpo-policy-optimization.md) |
| 20 | Mixture of experts (MoE) | [20 Mixture of experts (MoE)](./20-moe-mixture-of-experts.md) |
| 21 | Scaling laws | [21 Scaling laws](./21-scaling-laws.md) |
| 22 | Inference-time compute | [22 Inference-time compute](./22-inference-time-compute.md) |
| 23 | Multimodal and VLM | [23 Multimodal and VLM](./23-multimodal-and-vlm.md) |
| 24 | Diffusion models | [24 Diffusion models](./24-diffusion-models.md) |
| 25 | Speech and voice AI | [25 Speech and voice AI](./25-speech-and-voice-ai.md) |
| 26 | Autoregressive decoding | [26 Autoregressive decoding](./26-autoregressive-decoding.md) |
| 27 | Model routing and cascading | [27 Model routing and cascading](./27-model-routing-and-cascading.md) |
| 28 | Prompt caching and semantic caching | [28 Prompt caching and semantic caching](./28-prompt-cache-and-semantic-cache.md) |
| 29 | Model selection for enterprise deployment | [29 Model selection for enterprise deployment](./29-enterprise-deployment-model-selection.md) |
| 30 | Structured output and schema validation | [30 Structured output and schema validation](./30-structured-output-and-schema-validation.md) |
| 31 | System One decision model (Jev) | [31 System One decision model (Jev)](./31-system-one-decision-model-jev.md) |

## Suggested reading order

1. **Representation and backbone**: 01 → 02 → 03 → 04 → 05 → 06  
2. **Generation and control**: 07 → 08 → 26 → 30 → 09 → 10  
3. **System levers**: 11 → 12 → 16 → 27 → 28 → 29  
4. **Alignment and training**: 13 → 14 → 15 → 17 → 18 → 19  
5. **Scale and modalities**: 20 → 21 → 22 → 23 → 24 → 25  
6. **Closing on decisions**: 31  

## Alongside the interview questions directory

For overlapping topics (context window, tokens, embeddings, temperature, hallucination, RAG/fine-tuning, etc.), build the concepts with this course first, then go to `docs/09-面试题/1.LLM和AI基础/` to practice answer structure; the notes already cross-link each other at the end where possible.
