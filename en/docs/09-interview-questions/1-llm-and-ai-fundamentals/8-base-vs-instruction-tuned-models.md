<!-- en-source: docs/09-面试题/1.LLM和AI基础/8.基础指令模型区别.md sha256:acf777f0746c1daf0f132da4dcd190ffc40bf3ca98cb9f9acb4bbc68e93a65a0 -->
# What is the difference between base models and instruct models, and why should customers care?


**One-sentence summary**: a base model is the raw pretrained model (a powerful autocomplete engine that follows text patterns, not instructions); an instruct model adds a post-training stage after pretraining (supervised fine-tuning, SFT + RLHF/DPO human preference alignment) so it can follow instructions and act as an assistant. About 95% of enterprise scenarios should use an instruct model; and with open-weights models, the **chat template** is the trap to watch closely.

---

![Instruct model](../../../../docs/09-面试题/1.LLM和AI基础/指令模型.png)

## How to read the flowchart
Pretrain → SFT → RLHF
- Pretraining: trillions of tokens of data in → **base model: a next-token predictor**
- SFT: trained on demonstration data
- RLHF: trained on human preference data
> **Instruct model: can follow instructions**

> Pretraining gives the model its knowledge; alignment (SFT, RLHF) teaches it to follow instructions.

---

## How to answer
Structure the answer: what pretraining produces, what post-training adds, and the behaviorally observable differences between the two. Then give real weight to the “why customers care” part — most candidates only answer the first half.

## Strong reference answer
A base model is what you get straight after pretraining: it does **next-token prediction** over internet-scale text. It is an extraordinarily powerful autocomplete engine with vast knowledge, but it has no concept of “being an assistant”. Prompt it with “What is the capital of France?” and it may well continue with more quiz questions, because statistically that is the most plausible continuation of the text. **It learns text patterns, not human instructions.**

An instruct model (a chat model) = base model + post-training:
1. Supervised fine-tuning (SFT): fine-tune the model on large numbers of instruction–response pairs, teaching it the output format of following instructions;
2. Preference optimization (RLHF or DPO): keep tuning against human preference rankings, shaping the model's helpfulness, tone, refusal behavior, and safety.

An instruct model also comes with a critical companion artifact: the **chat template (the system/user/assistant role format)**. Use the wrong chat template and output quality silently degrades; this is a real bug in on-prem private deployments.

The chat template issue needs to be understood concretely, and its danger is that **it raises no error at all**. During post-training, an instruct model was trained on conversations wrapped in a specific format scaffold. Example of the format:
```
<s>[INST] You are a customer support assistant.
How do I reset my password? [/INST]
```

Feed the same model the bare text string `How do I reset my password?` instead. The model still generates fluent text — fluent generation is a base capability of large models, it will not fail. But every capability post-training gave the model is impaired: instruction following, refusing inappropriate requests, output format constraints all decay to some degree, and no error ever appears in the logs.

The classic on-prem deployment symptom is the business saying: “our locally deployed model is clearly worse than the official API”. The check is simple: run 20 identical prompts against both the official hosted API and your private deployment. If output quality diverges, verify whether the serving layer is applying the model's companion chat template correctly. Most serving frameworks support chat templates, but they must be configured manually.

### Why do customers care?
1. **Default choice**: 95%-plus of enterprise scenarios (chat, RAG, information extraction, agents) should use an instruct model. Field engineers at the customer need to state this plainly; recommending a base model for a customer-support chatbot is a selection mistake.
2. **Model behavior comes from post-training**: refusal policy, answer length, JSON output ability, the model's “persona” — even with near-identical base weights, different versions differ, and post-training is why. When a customer reports behavior changes in a new version, the root is post-training.
3. **When to pick a base model**: custom output formats, research, building your own alignment pipeline from scratch — those are the base-model scenarios. Many open-weights releases (Mistral, Llama) publish base-model weights only, so in-house deployment teams face this choice directly.
4. **Safety expectations**: a base model has no safety guardrails at all. Customers deploying raw open weights directly need to understand that the refusals and safety protections built into the API version simply do not exist in the base model.

---

## Follow-up questions (high frequency)
1. **What does RLHF actually optimize?**
Train a reward model that scores human preference comparisons; then optimize the large model to score high on that reward model. State the side effect too: the model learns to please users — it will output confidently wrong answers even when it does not know.

2. **Why can fine-tuning a base model sometimes work better than fine-tuning an instruct model?**
Fine-tuning a base model does not conflict with the model's existing post-training alignment, so you control behavior completely; the price is that you must build instruction following and safety protection yourself — a lot of work, and in most scenarios not worth it.

3. **A customer fine-tunes an instruct model and chat quality gets worse afterward — why?**
Catastrophic forgetting, or a distribution shift introduced by the fine-tuning dataset. Mitigations: mix in general conversation data, use low-rank LoRA fine-tuning, and add evaluation checkpoints.

## Common mistakes
- Getting the base-versus-instruct definitions right but failing on the business-level impact for customers; that second half is exactly where the interview points are.
- Conflating instruction tuning, RAG, and fine-tuning on the customer's private data.
- Not knowing chat templates exist at all: a sign the candidate has never run an open-weights model; Mistral and Cohere interviewers probe this specifically.
- Believing RLHF makes the model “factually correct”. RLHF optimizes **human preference**, which is exactly why hallucinated content sounds so confident.

## Key takeaways
1. A base model learns text patterns; an instruct model gains instruction-following assistant behavior through post-training (SFT + RLHF/DPO).
2. For the vast majority of enterprise work, default to an instruct model; pick a base model only for custom behavior, research, or building your own alignment pipeline.
3. With open-weights models: a wrong chat template silently degrades output, with no error; and a base model ships with no safety guardrails whatsoever.

---

### Editor's note
With open models, **the chat template is the invisible killer**: load an instruct model, feed it raw bare text without the system/user/assistant format scaffold, and output quality drops immediately — with no error raised. At companies running on-prem Mistral or Llama deployments, interviewers specifically ask: “why is our locally deployed model clearly worse than the official API?” — to sort candidates who have only called hosted APIs from those who have actually done private deployments.

### Discussion thread comment

As tool calling has become widespread, the chat-template trap has gotten worse. Models are now post-trained on a specific tool-call serialization format (special tokens, JSON conventions). If an on-prem deployment hand-writes prompts instead of calling the tokenizer's built-in chat template, tool-call output looks plausible on the surface but has hidden format errors underneath. The result: ordinary chat looks fine, but agent chains degrade noticeably — the “our private deployment got dumber” bug.



---
### Terminology table
|English term|Meaning|
| ---- | ---- |
|base model|the raw pretrained model|
|instruct model|the instruction-following model|
|pretraining|pretraining|
|SFT (Supervised Fine-Tuning)|supervised fine-tuning|
|RLHF|reinforcement learning from human feedback|
|DPO|direct preference optimization|
|chat template|chat template|
|next-token prediction|next-token prediction|
|hallucinations|hallucinations (the model making things up)|
|guardrails|safety guardrails / content protections|
|catastrophic forgetting|catastrophic forgetting|
|LoRA|low-rank adaptation fine-tuning technique|
|RAG|retrieval-augmented generation|
|open-weights|open-weights model|
|on-prem|on-premises private deployment|
