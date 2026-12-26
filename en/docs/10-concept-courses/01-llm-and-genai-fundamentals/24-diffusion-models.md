<!-- en-source: docs/10-概念课程/01-LLM与GenAI基础/24-Diffusion扩散模型.md sha256:1c6ddf16ca9a210677138907e73edf267c6b857361bf264c8b8ca690d932c7f5 -->
# Diffusion models

One-line intuition: diffusion models learn to "denoise step by step, recovering data from pure noise" — most mainstream text-to-image today sits on this trajectory, a different generative paradigm from the LLM's autoregressive next-token prediction.

## Intuition

**Diffusion Models** define two processes:

1. **Forward diffusion**: gradually add noise to the data until it is approximately Gaussian noise;  
2. **Reverse denoising**: a neural network (usually a U-Net or DiT) learns the noise removed at each step, iteratively recovering samples from noise.

Conditional generation (text-to-image) uses text embeddings as the condition (cross-attention or adaptive normalization, among others) to steer the direction of denoising. Sampling steps, guidance strength (classifier-free guidance) and the scheduler determine the quality–speed trade-off.

```mermaid
flowchart LR
  X0[Clean image] --> XT[add noise step by step → noise]
  XT --> Y0[neural network denoises step by step → image]
  T[Text condition] --> Y0
```

Compared with autoregressive images (pixel by pixel / token by token): diffusion iterates in continuous pixel/latent space; **Latent Diffusion** diffuses in a VAE latent space first, cutting compute — the key engineering point behind systems of the Stable Diffusion kind.

LLMs can also work in tandem with diffusion: the LLM writes prompts, expands them and reviews images; or a unified multimodal architecture — but conceptually, don't mistake "ChatGPT can draw" for everything being a Transformer decoding pixels.

## Worked example (numbers/scenarios)

**Scenario: e-commerce product-image background replacement**  
Latent diffusion + masked inpainting. Cutting steps from 20→12 speeds things up, but edges get dirty more easily — A/B it. Control nets (edges/depth) improve structural stability.

**Scenario: localizing ads for overseas markets**  
Same model, different negative prompts and seed strategies; brand colors and logos need IP-Adapter / fine-tuning / compositing afterward — prompts alone are unstable.

**Scenario: safety**  
Generating prohibited content, deepfakes, trademark infringement — you need safety filtering, audits and human processes; sampling parameters cannot solve legal problems.

Illustrative trade-offs:

| Knob | Effect of increasing | Side effects |
|------|----------------------|--------------|
| Sampling steps | often finer detail | slower |
| CFG guidance | sticks closer to the prompt | oversaturation, artifacts |
| Resolution | sharper | VRAM/time ↑ |
| LoRA style | brand consistency | overfitting, artifacts |

## Trade-offs interviewers ask about

1. **Diffusion vs GAN**  
   - Diffusion: stable training, high quality, mainstream; slow sampling (distillation can speed it up).  
   - GAN: fast, with a longer history of mode collapse and unstable training.

2. **Pixel diffusion vs latent space**  
   - Latent space: efficient and mainstream; the VAE may lose detail — depends on the task.

3. **Why can some systems do "one-step images"?**  
   - Distillation, consistency models and the like compress many steps into few — quality/diversity may be traded off.

4. **Should an enterprise train its own base model?**  
   - Rarely. Adapters, controlled generation and workflows are enough; base-model training is a lab problem.

## How FDEs use this in the field

- Pin down the assets: prompt templates, negative prompts, seed strategy, human review.  
- Evaluate more than "looks good": brand consistency, reproducibility, violation rate.  
- Cost: GPU seconds per image; cache results for identical prompts.  
- Pipeline: LLM writes prompts → diffusion generates images → visual QC model → human.  
- Legal: spell out training-data licensing and output usage rights up front.

### Division of labor with LLMs

| Task | Better fit |
|------|------------|
| Contract summarization | LLM |
| Product image generation | Diffusion |
| Extracting fields from images | VLM / OCR |
| Story storyboards | LLM planning + diffusion frames |

### Acceleration technique map (conceptual)

- Better schedulers, fewer steps;  
- Distilling into few-step models;  
- Speculation / feature caching;  
- Distilling the UNet / DiT into a smaller backbone.  

In delivery, negotiate with "seconds per image" and "acceptable quality thresholds", not a pile of acronyms.

## Related notes in this knowledge base

- Concepts: [23-multimodal and VLM](./23-multimodal-and-vlm.md), [26-autoregressive decoding](./26-autoregressive-decoding.md), [17-LoRA and parameter-efficient fine-tuning](./17-lora-and-parameter-efficient-fine-tuning.md)  
- Interview questions: for generation-safety and hallucination questions, compare with [9. what is LLM hallucination](../../09-interview-questions/1-llm-and-ai-fundamentals/9-what-is-llm-hallucination.md) (different mechanism, same kind of governance)

## Going deeper: a brand-consistency pipeline

1. Lock the base model and LoRA;
2. Controlled generation (pose/depth);
3. Color-grading post-processing;
4. Automatic detection of prohibited content/garbled text;
5. Human spot checks.

Magic-incantation prompts alone cannot stabilize an e-commerce shelf.

## Recap

Diffusion is a denoising generative paradigm; the knobs are steps, guidance, resolution and adapters. For enterprises the focus is workflow, compliance and reproducibility, not training your own base.

## Supplement: seeds and reproducibility

Ad creative must be reproducible: fix the seed, the model version, the prompt version and the LoRA version. Only then can you prove "which generation" it was in a legal dispute. A "it looked good at the time" without version records cannot be audited.


## Practical exercise (optional)

1. Use this note's concepts to find a matching decision point (or incident) in your own project.  
2. Write down the options and trade-offs at the time, and add a table or flowchart three people can understand.  
3. Attach 5 regression cases to that decision point (including 1 adversarial/boundary case).  
4. Mark the dependencies on adjacent concept notes (upstream/downstream).  
5. If a matching interview question exists, answer it again with this note's terminology and compare against your gaps.

## Glossary (this note)

Collect the Chinese–English term pairs that appear for the first time in this note into the team glossary, so the same concept does not end up with several names (for example mixing "hallucination/hallucination generation" or "alignment/calibration"). Consistent naming is itself a collaboration-efficiency issue.

## References and sources

- Original synthesis: text-to-image delivery knobs and compliance.  
- Ho et al., DDPM; Song et al., Score-based; Rombach et al., Latent Diffusion.  
- Related work on Classifier-Free Guidance.  
- Public documentation for Stable Diffusion / commercial image APIs.
