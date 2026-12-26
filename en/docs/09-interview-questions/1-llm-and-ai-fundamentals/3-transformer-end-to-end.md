<!-- en-source: docs/09-面试题/1.LLM和AI基础/3.从头到尾梳理transformer.md sha256:bce02124ac7097d29a2c59c6612e40c5dc01a55f2eb2b18425834442f95492bc -->
# 02 Walking through the Transformer architecture end to end, without heavy math


**One-sentence summary:** Walk through the five stages (tokenization/embedding, position encoding + the residual stream, attention, feed-forward network / mixture-of-experts, next-token sampling) and keep one core distinction in mind: attention passes information between tokens, and the feed-forward network stores world knowledge.

## How to answer
The worst thing you can do here is sound fluent but empty. If a candidate explains mixture-of-experts (MoE) as “a smaller, cheaper model” and says the model's knowledge “lives in the attention weights”, both statements sound plausible but are exactly backwards — and this is precisely the kind of mistake interviewers listen for.
Set the frame before you start: you are describing the architectural skeleton, not deriving backpropagation. Say you will follow the flow (how text becomes output), then walk through it step by step: tokens, embeddings, position encoding, attention, the feed-forward block, sampling. What the interviewer is really testing is whether you can hold the whole pipeline in your head, and whether you know which part handles the information exchange between tokens and which part stores knowledge. Most candidates conflate the two; separating them cleanly shows you have actually read how models work inside.

## Strong reference answer
All modern large models share these five stages.

---
### Diagram
#### The five stages inside a Transformer

![The five stages inside a Transformer](../../../../docs/09-面试题/1.LLM和AI基础/transformer.png)


1. Text
What the user types in
↓
2. Tokenization
Subword pieces become integer IDs
↓
3. Embedding
Each ID becomes a vector
↓
4. Position information is added
RoPE rotary encoding, rotated by distance
> Plain attention has no concept of word order. RoPE rotates the query and key vectors by position-dependent angles to restore position information.
↓
[single-layer block, repeated and stacked]
5. Attention
Passes information between tokens
> In the sentence “The server crashed because it ran out of memory”, the query of “it” aligns with the key of “server”, so server's value dominates the weighted average.
↓
6. Feed-forward network / mixture-of-experts MoE
Where knowledge is stored
> Attention routes information; the feed-forward network stores it. The feed-forward layers hold two-thirds of a Transformer's parameters (Geva et al., 2021).

↓
7. Un-embedding into logits
One score per vocabulary entry
↓
8. Sampling
Temperature · top-k · top-p
> These three knobs reshape a fixed distribution. The weights themselves never change.
↓
9. Next token
Appended to the sequence, then the loop repeats

---
What the interviewer focuses on are the two blocks in the diagram: stages 5 and 6, with the dashed arrow between them representing the repeatedly stacked single layer. Everything above them prepares the input; everything below reads out the output.

1. **Tokenization and embedding**. The model reads integers, not words. The tokenizer splits text into subword pieces and maps each piece to a fixed ID; the embedding matrix turns each ID into a long vector. Meaning lives in geometric space: related concepts sit close together in this high-dimensional space.

2. **Position encoding and the residual stream**. Plain attention has no concept of word order. Rotary position embedding (RoPE) rotates the query and key vectors by position-dependent angles, letting the model track relative distances between tokens. The residual stream is the addition channel running through the whole network: each layer **adds an update on top of the existing token vector rather than overwriting it**, so early signals survive through very deep stacks.

3. **Attention, the communicator**. This is where tokens exchange information. Each token produces a query (Query: “what am I looking for”), a key (Key: “what I show about myself, so other tokens can look me up”), and a value (Value: “the information I hand over once we match”). Queries and keys are dotted to score the match, softmax turns those scores into weights that sum to 1, and the layer takes a weighted average of the value vectors.

These symbols stay abstract until you watch it handle pronoun resolution. Take the sentence “The server crashed because it ran out of memory”. When the model processes the token “it”, its query is essentially asking: “I am a pronoun — who do I refer to?” The key of “server” advertises “singular noun, subject of this sentence”, which matches far better than “it” matching “crashed” or “because”. The weighted average therefore draws heavily on the value vector of “server”, and by the time the “it” token leaves this layer, its vector carries the semantics of server. Nowhere in the network is there a hard-coded pronoun-resolution rule; this behavior **emerges** because attention learned that this query-key geometry reduces prediction error. Every impressive long-range behavior — using a variable 3000 tokens after it was defined, calling back to the start of a conversation — is essentially this same mechanism over longer distances.

The lettered symbols remain abstract until you see it resolve a pronoun. Take the sentence *The server crashed because it ran out of memory.* When the model processes the token “it”, that token's query amounts to asking: “I am a pronoun — who is my referent?” The key of “server” declares itself “singular noun, subject of this sentence”, and the match is far stronger than “it” matching “crashed” or “because”. The weighted average therefore draws mostly on the value vector of “server”, and the vector of “it” leaves the layer carrying the semantics of server. There is no hard-coded rule for pronoun resolution anywhere in the network; the behavior emerges because attention learned that this query-key geometry lowers prediction error. All the striking long-range behaviors — calling a variable 3000 tokens after its definition, recalling the start of a conversation — are this same mechanism over longer distances.

4. **The feed-forward network and mixture-of-experts MoE: the memory**. Attention passes information between tokens, while the feed-forward network (FFN) **processes each token independently**: it expands the vector, applies a nonlinearity, and compresses it back. The vast majority of the model's stored factual knowledge lives here. Attention is the conversation between tokens; the FFN is the knowledge base each token can consult. The parameter counts confirm it: in a standard Transformer layer, the FFN's two matrices hold roughly twice the parameters of the attention block (expanding to 4x width and compressing back takes about 8d² weights, versus 4d² for attention), so most of what you download when you get a model is this knowledge base. That is a measured fact, not a metaphor. The 2021 paper by Geva et al., “Transformer Feed-Forward Layers Are Key-Value Memories”, showed that feed-forward layers behave as key-value memories: each key matches a pattern in the training text, and each value pushes probability toward the tokens that followed that pattern; lower layers store shallow patterns, higher layers store semantic ones. The parameter accounting at the top of the paper says it too: the feed-forward layers hold two-thirds of a Transformer's parameters.
This is also why MoE targets the FFN specifically: it is the largest module, and because it is a per-token lookup, it can be routed. Many frontier models scale it with mixture-of-experts: each layer has many parallel FFN experts, and a router assigns each token to a few of them (say 2 of 8), so total parameters can grow enormously while per-token compute does not grow along with them.

5. **Next-token prediction**. In the final layer, the resulting vector is multiplied by the un-embedding matrix, producing a logit score for every possible token; softmax turns those scores into a probability distribution. The temperature scales the logits first: low temperature (0.2) sharpens the result toward deterministic output, high temperature (1.4) adds diversity, and top-k and top-p filter the candidate pool. These three knobs largely determine the “personality” the model displays.
We sample one token and append it to the prompt; the KV cache holds all past keys and values to avoid recomputation, and the loop repeats.

### Follow-up questions the interviewer might ask
- **“Where are the facts actually stored?”** Mostly in the FFN/MoE weights. Attention routes information; it does not store world knowledge.
- **“Why use MoE?”** It decouples total parameters from per-token compute: routing to 2 of 8 experts gives you the capability of a huge model at a fraction of the inference cost.
- **“What does the KV cache cost?”** Memory grows linearly with [sequence length × layers × heads]. That is why long-context inference is so expensive, and why batch size and context length compete for the same GPU memory.
- **“Why RoPE instead of learned position encodings?”** It supports relative positions and extrapolates more cleanly and stably to sequences longer than the training length.

### Statements that sound right but contradict how models actually work
|What people blurt out|Where it goes wrong|How to answer instead|
| ---- | ---- | ---- |
|“The facts live in attention”|Attention only takes a weighted average across tokens; it moves information, it does not store it|**Attention routes, the FFN stores**|
|“MoE is a smaller model”|Total parameters stay the same or get bigger; each token merely activates a subset of the experts|**Equal capability, fewer parameters activated per token**|
|“It just predicts the next token”|True, but it explains no mechanism and proves no understanding|Walk through the five stages, then say where knowledge lives|
|“Temperature changes the model itself”|It only rescales the logits before sampling; the weights never change|**It only reshapes the sampling from a fixed distribution**|

### Common mistakes
- Stopping at “it just predicts the next token”. The statement itself is not wrong, but it describes no mechanism, and the interviewer will conclude you have only skimmed forum posts rather than read the model material.
- Believing factual knowledge lives in attention. Attention is routing; the FFN is the memory.
- Reciting the softmax and dot-product formulas without understanding what Q, K, and V actually do.
- Assuming temperature, top-k, and top-p modify the model. They only reshape the sampling distribution; the weights never change.

---
## Key takeaways
- **Attention routes, the FFN stores**: saying this sentence proves you understand what happens inside the model.
- MoE keeps per-token compute constant while raising total model capacity by activating only a few experts per token.
- Sampling parameters (temperature, top-k, top-p) reshape a fixed distribution; they never touch the weights.
- Say **“attention routes, the FFN stores”** early; if pressed, add the two-thirds parameter split. That difference separates people who have actually read the model documentation from people who have only read headlines.



## Interview key-point breakdown
The line that wins this round of the interview is: **attention routes information, the feed-forward network stores knowledge (attention routes, the FFN stores)**. Deliver that line well and the interviewer will often skip the rest of the architecture quiz.

Many strong candidates fall into one trap: explaining MoE (mixture-of-experts) as “a smaller model”. In reality an MoE model keeps its total parameters and only activates a small fraction of them per token. Conflating the two reveals that you have read the headlines without understanding the routing mechanism.

One caveat is worth adding to the “the feed-forward network stores knowledge” claim: it is the mainstream intuition, but reality is messier than this short summary. The value vectors of attention heads also carry factual associations; a great deal of stored knowledge is spread across both the attention layers and the feed-forward network, and interpretability research is still mapping out its distribution. The line makes an excellent interview answer precisely because it is a concise, abstract summary rather than a scientifically precise statement.

---

### 1. attention routes, the FFN stores
- **Attention (the attention layers): routes, associates, and retrieves information**
The attention mechanism performs the association matching between tokens, decides which information to pull in, and acts as the “information router” — it **does not store knowledge long-term**.
- **FFN (feed-forward network): stores factual knowledge**
After training, a large body of factual and commonsense knowledge is encoded in the FFN's weights.

> ⚠️ Important qualifier: this is an **interview abstraction**, not a rigorous academic conclusion.
> In real models, the value vectors of attention also carry factual information, and knowledge is stored distributively across layers — the split is not 100% clean. Lead with the soundbite in the interview, then add this caveat: it immediately separates you from average candidates.

### 2. MoE (mixture-of-experts): the high-frequency trap
❌ Wrong: MoE = a smaller model
✅ Correct:
An MoE **has a very large total parameter count — often larger than a dense model of the same capability**; each token passes through the router and only activates a subset of the expert parameters.
- Total parameter count stays the same, **fewer parameters are activated per pass**, which is where the inference speed benefit comes from.
- Confusing “total parameters” with “parameters activated per token” is a high-frequency deduction; it signals someone who has only read explainer headlines and does not understand router logic.
