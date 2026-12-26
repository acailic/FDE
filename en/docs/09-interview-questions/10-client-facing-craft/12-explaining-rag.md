<!-- en-source: docs/09-面试题/10.客户面手艺/12.解释rag.md sha256:c122f8a9e036a655c7f8d7a19c38df609251ff0d7d39c32503ba1ff1a77ae6ae -->
# Explain RAG to our Chief Legal Officer in two minutes. She is sharp, extremely busy, and non-technical.

Grading is based on two abilities most engineers never practice: the quality of the analogy, and knowing when to stop explaining. The two-minute script below works for a legal executive and maps the depth traps to avoid.




> One-line summary: pick an analogy from her own world (an associate pulling case files before a partner drafts a memo), land on what a legal executive genuinely cares about — accuracy, citations and traceability, confidentiality; state the limitations honestly, then stop explaining. Knowing how to wrap up is the answer itself.

---
## How to answer it
This question tests audience-switching, a core Forward Deployed Engineer skill: explaining the same system to the Chief Legal Officer at 9 a.m. and to the platform engineering team at 10 a.m. Interviewers score two things: analogy quality (does it fit the listener's professional world, and does it survive follow-ups?) and depth control (can you resist explaining embeddings?).
For a legal executive, the best approach is an analogy from the legal industry itself, tied to what she actually cares about: accuracy, citations and traceability, confidentiality. Two minutes is roughly 250 words, so rehearse with a timer.

### Strong reference answer
The script, sized to the time limit:

“You can appreciate the difference: asking a highly capable colleague to answer from memory is completely different from asking him to **pull the relevant case files first** and then answer. That is the core idea of RAG.

A large language model on its own is that colleague answering from memory: widely read and articulate, but its knowledge is general content absorbed during training. It has never seen our contracts, case law, or operating manuals. Ask it about our liability standard and it will answer fluently — but from generic templates, not from our own documents. That is exactly what people fear: a confident, wrong answer.

RAG — retrieval-augmented generation — changes that workflow. Before answering, the system retrieves the relevant source passages from our own document library, the way an associate finds the matching case files before a partner drafts a memo. The model is then instructed to **answer only from those retrieved passages and to cite the original source**. So when it reaches a conclusion — for example, that the liability cap in our master service agreement is 12 months of service fees — the answer carries the citation to the corresponding contract clause, and our team verifies it the way you would check an associate's work.

For you, this has three levels of meaning.
First: every answer is grounded in our own documents, not generic contract templates from the internet.
Second: every answer is verifiable — it carries citations to the source text, not a gut-feel conclusion.
Third: our documents are not used to train the model; they are fetched and read only at the moment of a question, under access controls. Think of a library: you can borrow the material, but no copy is kept.

But there are things it cannot do: it cannot know anything that isn't in the documents, and it will still occasionally misread a passage. So anything that goes out of the company is reviewed by a lawyer first.”

Stop right there. The silence is part of the test. If she wants more, she will ask.

| Don't say this | Say this instead |
| ---- | ---- |
| embeddings, vectors, cosine similarity | “It finds the passages relevant to your question, even when they use different words than yours” |
| retrieval-augmented generation | “It reads your documents before it answers” |
| hallucination | “It can state, very confidently, things that aren't in the documents” |
| chunking, Top-K, reranking | “It reads only the few most relevant pages, not the whole document library” |
| grounding, citations | “Every answer points to the passage it came from, and you can check the source in seconds” |

For a Chief Legal Officer, the last row of the table is the core message. She doesn't need the mechanics of retrieval; she needs confirmation that every conclusion traces back to an original document she can open and read, and that the system will choose to say “I don't know” rather than invent an answer.

“Two minutes” is a hard time limit, not a loose metaphor. Plan the word count in advance or you will run over in the room. A comfortable speaking pace is about 150 words per minute, so two minutes is about 300 words. The script above is deliberately kept just under 300 words to leave room for her to cut in (she will ask questions). The case-files analogy alone is about 60 words, or 24 seconds — a quarter of the budget — and at that point the word RAG hasn't even been said. That allocation is correct, because the analogy is the part she will remember.
The constraint behind the word count is fundamentally subtraction: every sentence spent explaining retrieval mechanics steals time from the analogy and the confidentiality points she actually cares about. Candidates almost never fail this question by saying too little; they fail by still explaining embeddings in minute three — content that was never inside the time budget. So “knowing when to stop explaining” counts as much as the analogy itself, and both are scored.

### Follow-up questions the interviewer may ask
- She asks: “So it can't make things up anymore?” — testing whether your honesty is calibrated.
  Answer: It can still misread a retrieved document; that is comparatively rare, and citations help us catch such errors. The design goal is **verifiability**, not infallibility.

- She asks: “Does this send our documents to the AI vendor?” — you need to own the real answer: documents stay inside your environment/tenant; retrieval happens at query time, and zero-data-retention arrangements are supported.

- “Now a platform engineer joins the meeting — same question.” — you must switch registers immediately: chunking, hybrid retrieval, cited snippets, eval sets. Fluent register-switching is a key hire signal.

---
## Common mistakes
- Depth overrun: the moment you say “vector” or “embedding”, you have failed the depth-control test.
- Using a generic analogy (like an “open-book exam”) instead of one that fits the legal world (an associate pulling case files). Fitting the audience is the point.
- Dodging the limitations. A feature tour that sounds like a sales pitch never shows the right kind of candor. At companies like Harvey in particular, earning lawyers' trust is the core of the product.
- Talking for a full four minutes. The prompt itself signals the audience: sharp and time-poor. Controlling where the explanation ends is the answer to this question.

---
## The closing
Knowing how to wrap up is the real test of this question. One signal shows you passed it: **closing on the limitations, not on how powerful the system is**.
A Chief Legal Officer trusts an ending like “It can still misread a passage, so anything that leaves the company is reviewed by a lawyer” far more than a recital of how powerful the system is. That candid closing line is what earns you the next conversation.

If you need it, I can pull the **two-minute spoken script** out on its own so you can rehearse by reading it aloud.
