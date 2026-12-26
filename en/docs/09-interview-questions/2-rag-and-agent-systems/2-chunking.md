<!-- en-source: docs/09-面试题/2.RAG和Agent系统/2.分块.md sha256:80f55e00c15bcd89d8496794325267d9ef97c9fe17739008a067f8371ccfbede -->
# Chunking documents for retrieval: how do you chunk documents for retrieval, and how do you judge whether the chunking is good?


**Key points at a glance**: treat chunking as a retrieval recall problem: build a quantifiable fixed-size chunking baseline first, then upgrade to **structure-aware chunking + parent-child retrieval (embed the small child chunks, return the full parent section)**; validate every change against a labeled golden set with the `recall@k` metric.

## How to approach it
Understand chunking as a **retrieval recall problem**, not just a text-splitting problem: the chunk is both the smallest unit the system retrieves and the unit of text the LLM reads. Start from the document type itself — a 200-page contract, Slack conversations, and wiki pages each need different handling — and consider what users actually ask: chunk size should roughly match the length of the answer itself.

## A strong answer
Build the baseline first: **fixed-size chunks** of 300-800 tokens with 10-20% overlap, cut at sentence boundaries where possible. It is crude, but quantifiable; every optimization must be able to say how much it improved over this baseline.

Then layer in the upgrades:
1. **Structure-aware chunking**: split along document structure — headings, sections — into semantically complete units. Nearly free for HTML and Markdown; PDFs need layout-parsing tools (unstructured.io, Docling), plus separate table extraction so a table is not cut in half and loses information.
2. **Semantic chunking**: split where embedding similarity between consecutive sentences drops noticeably; suits free-form prose with no fixed structure.
3. **Parent-child retrieval (small chunks → large parent sections)**: usually the highest-payoff move in engineering practice: **embed small child chunks of 100-300 tokens for precise matching retrieval, but return the corresponding large parent section (1000-2000 tokens) to the LLM for generation**. It resolves the conflicting pain of “small chunks for retrieval precision, large chunks for complete generation context”.
4. **Context enrichment**: prepend each chunk with the document title, section path, and date (for example: `ACME MSA 2024 > Termination > 11.2`), or generate a summary of the chunk with an LLM. It fixes the classic problem of a chunk that reads “the fee is 2%” with no way to tell which contract or clause it belongs to.



```mermaid
flowchart LR
    subgraph DIAGRAM
        A[Query] --> B[Match small child<br/>chunk]
        B --> C[Look up parent id]
        C --> D[Return parent<br/>section]
        D --> E[Generate with full<br/>context]
    end
```



You must be able to explain the logic behind the chunk size in tokens (a high-frequency interviewer follow-up: why 500 tokens, not 200 or 1500?). Three constraints:
- Query granularity: chunk size should roughly match the length of answers to users' typical questions; the answer to most factual questions is a paragraph, not a whole page.
- Embedding dilution: one vector represents the whole chunk; if a 1500-token chunk contains 4 distinct topics, the vector matches each of them more weakly.
- Prompt budget: retrieval returns k chunks, and their total tokens must not exceed the window left for instructions plus the answer.

Small chunks: high retrieval precision, but context easily goes missing. Large chunks: complete context, but worse retrieval precision. For most corpora the sweet spot is 300-800 tokens, aligned with document structure boundaries. Parent-child retrieval exists precisely to break this trade-off.

> A recall failure caused by a bad split boundary:
> The contract says: `11.2 任何一方可提前30日通知终止本协议；但首年度内终止需提前90日并支付违约金。`
> A naive fixed-token split that lands exactly on the semicolon puts “terminate with 30 days' notice” in one chunk and the exception clause in another. Asked “how long is the termination notice period in the first year?”, retrieval misses the exception clause and the model answers wrongly. Structure-aware chunking keeps the entire clause in one chunk.

## How do you judge whether the chunking works?
Build a **golden set**: 50-100 real business user questions, labeled with the document each answer comes from — ideally down to the exact passage.
Hold every other variable fixed, change only the chunking strategy, and compute **recall@k and MRR**.
Offline A/B testing is cheap: rechunk, regenerate embeddings, run the eval. Strong candidates quote real metric deltas and explain where the numbers come from.
On heterogeneous mixed documents, upgrading from plain fixed-size chunking to “structure-aware chunking + parent-child retrieval” typically lifts `recall@10` by 10-20 points. Note that this is an expected range, not a guaranteed outcome — the actual gain depends on the quality of the source documents.

### Comparison of the four strategies
|Strategy|Recall gain|Extra cost|Best for|
| ---- | ---- | ---- | ---- |
|Fixed-size chunking|Baseline|Low|A quantifiable starting point|
|Structure-aware chunking|High|Nearly free for HTML/Markdown; PDFs need layout parsing|Structured documents with headings, sections, tables (contracts, wikis)|
|Semantic chunking|High|Moderate; requires sentence embedding computation|Unformatted free-form prose, narrative text|
|Parent-child retrieval|Usually the biggest real-world gain|Moderate; stores the child-to-parent mapping|When you need retrieval precision and complete generation context together — recommended for most RAG systems|

## High-frequency follow-up questions & reference answers
- **How do you handle PDF tables?**
Extract tables separately, serialize them as Markdown or convert them row by row into text sentences, and keep the table caption.
- **How do you chunk Slack conversations?**
The semantic unit is the full conversation thread, not a single message; chunk by thread and keep the speaker labels.
- **Does overlap really help?**
Limited benefit; it keeps a fact that lands exactly on a chunk boundary from being lost. But parent-child retrieval solves the same boundary problem more cleanly.
- **With long-context embedding models, can you just use huge chunks?**
The embedding model accepts longer input, but that does not remove embedding dilution; a large chunk's vector still mixes topics, and small chunks still matter for retrieval precision.

## Common pitfalls
1. Quoting a single number — “512 tokens” — with no reasoning and no eval plan.
2. Ignoring document structure entirely and cutting contract clauses in half: the number-one killer of recall.
3. Dropping metadata, so the retrieved passage is right but cannot be traced to its source.
4. Tuning by feel: if you cannot say “recall@10 on the golden set went from 62% to 78%”, you are guessing. Eval-focused companies will call this out in the interview.

## Key takeaways
- A chunk does two jobs at once: retrieval unit and model reading unit; size chunks to the answer itself, not to a pretty round number.
- **Parent-child retrieval is the highest-payoff upgrade: small chunks for matching, the large parent section for generation.**
- Every change to the chunking strategy must come with a `recall@k` delta on the golden set — otherwise it is guesswork.

> Editor's note:
> The follow-up that exposes candidates reciting online material is: why 500 tokens, not 200 or 1500? If you cannot connect that number to the embedding model's input characteristics and to real user query granularity, you are copying a blog. Most people miss the deeper point: overlap is only “insurance” against a fact landing on a split boundary; the parameter to tune first is **where the split boundaries sit**, not the chunk size in tokens.

### Discussion

Plainly: there is no universally optimal chunk size; the honest answer is “measure retrieval quality on your own eval dataset”. Mentioning overlap and respecting document structure (headings, tables, code blocks) shows you have actually tuned such a system.
