<!-- en-source: docs/04-面试通关/代码库Learning操练.md sha256:ce8a21c9684777d065ceb4d4a02b346c42d838dae18b8b8ab9361f5b448d1639 -->
# Codebase / Learning Drills

> Original source: The Forward Deployed — Interview Practice (https://www.theforwarddeployed.io/interview-practice)
> Full translation and adaptation. This page is the **drill layer** for the two rounds "Coding / Learning", and complements the concept note [Coding and Learning](./coding-and-learning-rounds.md): the concept note covers the process, the review priorities, and the 60-minute time allocation, while this page covers hands-on drills — the framework, sample exercises, Bad/Good/Great comparisons, follow-up questions, the question bank, and the AI interviewer protocols. Use this page when you are close to the interview and need reps.

Palantir has two rounds testing the same muscle, the very one this job uses every day: **becoming useful quickly in code you have never seen**. (Both rounds come from candidate accounts — one personal write-up and several anonymous forum posts — so treat these details as mutually corroborating rather than ironclad.) In the re-engineering round, you are asked to "fix a bug in a codebase of 250+ lines", where the bug has a subtle logic flaw. One described example is a "double-counting issue". In the learning round, you build against unfamiliar documentation. One candidate account describes receiving modules written by the interviewer and enhancing them with the provided library docs; another, while preparing, planned "to read the API or docs of a language (I had) never touched", then implement something basic. This is the interview version of week one of any engagement: dropped into a customer's unfamiliar stack and expected to produce by the afternoon.

The signal being tested is not whether you already know this code, but whether you can **orient** before you start typing: read the one path that actually matters, form a hypothesis, then use tools and documentation (including AI assistants) to close the gaps quickly.

---

## The framework: orient first, then act

1. **Find the entry point and trace a single path through.** Do not read the whole file. Follow the one flow between the input and that bug or that feature. Narrate out loud as you trace.
2. **Form a hypothesis before changing anything.** "I think X is double-counting because it gets added once in the loop and once in the helper." Say the hypothesis first, then go confirm it. Do not shotgun random changes.
3. **Reproduce first, then fix, then verify.** Make the failing case actually fail once, so you know your fix really worked instead of moving the bug somewhere else.
4. **Say what you would do with more time.** Point out the tests you would add, the edge cases you set aside for now, the spots you would refactor. Even when the clock beats you, this shows judgment.

---

## Drill 1 — a subtle bug in unfamiliar code

**The exercise**: you are given about 250 lines of code you have never seen, say an order-totalling service, and told that one test is failing: some orders report a total slightly too high. Find it and fix it. (The bug's shape matches the "double-counting issue"; the code is fictional, written for practice.)

**Before reading on**: you have twenty-five minutes. What do you do in the first five? It is not "read all 250 lines top to bottom".

### Bad / Good / Great — the first five minutes

**Bad** — read everything first, then start changing. You scroll through all 250 lines, lose the thread around line 120, and start changing whatever "looks suspicious". Now you are debugging your own changes on top of the original bug. The interviewer sees someone who cannot orient.

**Good** — read the failing test first, then the relevant function. You open the test, see which input produces the wrong total, and jump to the totalling function. Solid. But if you then start changing the first suspicious line, you are still guessing. Better than shotgun-scanning the whole file, but still not a hypothesis.

**Great** — reproduce first, say the hypothesis out loud, then confirm. "The test says an order with two items is being overcharged. Let me trace one order from the start: it gets totalled in this loop, and addItem also sets a subtotal field. I bet tax or the discount is applied in both places. Before touching anything, I'll add a print to confirm... yes, the discount is subtracted once in the loop and again in finalize. That's the double count. I fix it in finalize, then rerun the failing test, plus one I add for 'discounted orders'." You never touched code on a guess, and you left behind a test that proves the fix works.

### Follow-up questions you may hit

**Interviewer**: "You found it fast. What if you couldn't reproduce it?"

**You**: "Then I'd narrow it down by bisecting the path: comment out the discount logic and see if the total is right, then tax in turn, until the wrong number moves. I trust reproduction over reading, because a bug I can't reproduce is a bug I can't prove I fixed."

---

## Drill 2 — an unfamiliar API

**The exercise**: here are the docs for a library you have never used. In twenty minutes, build something small that runs against them — say, call this vector-store client to index three documents and run a query.

**Before reading on**: you don't know this API. What is the fastest path to "one working call", and what do you read first?

### Bad / Good / Great — learning under the clock

**Bad** — read the docs cover to cover. You start at the overview and read every page. Twenty minutes later you understand the whole library and have written no code. This round tests "delivering under unfamiliar conditions", and you did not deliver.

**Good** — find an example and bend it. You search the docs for the quickstart, copy the closest snippet, and modify it. Fine — that is how real engineers move. But if it breaks and you debug silently with your head down, you throw away the narration signal.

**Great** — quickstart first, narrate the gaps, use every tool. "I'll grab the quickstart to get one call running, then bend it to three documents. This signature takes an embedding function. The docs say there's a default, so I'll lean on the default for now and note that. It errors on the shape of the query; let me check the query method's parameters in the reference... it wants a list, not a string. Fixed." You got a working call fast, said what you assumed and why, and used the docs (and, where allowed, an AI assistant) as the tools they actually are on the job.

### Follow-up questions you may hit

**Interviewer**: "You lean heavily on the quickstart and the docs. Would you really work this way?"

**You**: "Yes. On an engagement, I get productive in a new stack by reading the one path I need plus standing on examples, not by digesting the whole library first. I read deeply where it matters. Here, I'd read carefully how embeddings and persistence work, because correctness hides there. I read deep where it's risky and shallow everywhere else."

---

## Drill 3 — AI-assisted, done well

**Sample exercise**

> Fictional, written for practice. What it drills is the real situation of the modern FDE: using an AI coding assistant well, under the interview conditions that allow one.

**The exercise**: the same unfamiliar-codebase task, but this time you are allowed an AI coding assistant. Fix the failing test.

**Before reading on**: the assistant can write the fix for you. What separates a strong candidate from someone who pastes in the error and submits whatever comes back?

### Bad / Good / Great — driving the assistant

**Bad** — paste the error, deliver the reply. You hand the assistant the stack trace, get a plausible patch, and apply it without really looking. It may even pass that one test. But you can't explain why it works, and when the interviewer changes the input, you are stuck. You have demonstrated "the assistant can write code", not "you can write code".

**Good** — use it to explore, then verify. You have it explain the totalling function and hint at where the double count might be, read its answer, and confirm it against the code. This treats the assistant as a very fast reader — legitimate and effective.

**Great** — drive it, verify it, own it. "I'd have it locate where the discount is applied, because that's my hypothesis. Then, before I trust it, I'd read the two call sites myself. I'd write the failing test first, so I'm grading it against something real instead of its own say-so. And I'd keep the change small enough that I can explain every line, because I'll have to defend it in front of the customer." You use the assistant for speed while remaining the engineer accountable for the result. That last point is the whole FDE posture, and the site author's related course on driving coding agents covers it in depth.

### Follow-up questions you may hit

**Interviewer**: "Most of that was written by the assistant. What did you add?"

**You**: "The hypotheses, the failing test that proves the fix works, and the judgment to keep the change small and explainable. The assistant is fast; it is not accountable. On a customer's system, I am the one accountable. So I verify what it hands me, and I only ship what I can defend."

---

## How to practice this

Both halves of this round can be drilled solo. The Rep Kit below turns them into a protocol: an assistant that plants a bug for you without telling you what it is, plus a bank of unfamiliar-library tasks. Score yourself on orientation, not prior knowledge: did you trace a single path, form a hypothesis before changing anything, reproduce before fixing? Becoming useful fast in unfamiliar code is the FDE's daily reality; this round just puts a clock on it.

---

## Rep Kit

The drills above come with their answers, so once you have read them they can no longer test you. This round has one advantage over the others, though: an AI assistant can manufacture brand-new, genuinely unseen tests for you on demand. The protocol below has it hide a bug for you; the question bank after it holds twenty learning-round tasks. Narrate through both, and score against the framework at the top of this page: trace a single path, form a hypothesis before changing anything, reproduce before fixing, and say what you would do with more time.

### The seeded-bug protocol

Paste the following **verbatim** into any capable AI chat, unchanged. It will set up the round, track the clock you report, demand narration, and score against the framework. If the chat supports voice mode, use it; these rounds are entirely spoken.

```text
You are the bug-planter and timekeeper for a Forward Deployed Engineer re-engineering drill.

Setup:
1. I will tell you a language I know and pick one of two settings:
   - "generate": write me a self-contained program in that language — a few hundred lines,
     realistic logic (totalling, parsing, scheduling, caching), no external dependencies — with exactly one
     subtle logic bug planted in it: the kind that "still runs but produces plausible-looking wrong
     results" (off-by-one, double-counting, a wrong boundary, an inverted condition). Give me the complete code so I can save and run it.
   - "real repo": I will pick an open-source file of at most a few hundred lines and paste its full contents into this chat,
     setting the original aside without opening it (a diff would find the bug without the drill). You return the same code
     verbatim with exactly one such subtle logic bug introduced, as the complete file, top to bottom —
     never a diff or patch, and never an ellipsis like "everything else unchanged";
     if the file is too long to return whole, say so and stop — change nothing else.
2. Either way, do not tell me what the bug is, where it is, or what type it is.
   Describe only the symptom, the way a ticket would: "this input produces a slightly wrong result."
3. Give me one failing input and its expected output — and, for pasted code with no entry point,
   a minimal snippet that triggers it — so I can reproduce the failure before I start digging.
   Derive the expected output by tracing the code, keep the input small enough to check by hand,
   and confirm the planted bug actually changes the output for this input.

Running the round:
4. I will run my own 25-minute timer and prefix every message with the minutes I have used;
   when my reported time passes 12 minutes and then 20 minutes, tell me how much is left; call time at the end.
5. Demand narration. If any of my messages reports a change or a conclusion
   without the "reading" and "hypothesis" that led there, ask: "What are you thinking?"
   and record that one against me.
6. Give no hints unless I explicitly say "hint" — and then give the smallest one:
   first which region of the file, then which function, then which line, one layer per request,
   and record every hint in the score.

Scoring (when I say "done" or time runs out):
7. Reveal the bug. Score against the four actions, quoting specific moments:
   (a) did I trace a path from the input to the wrong output instead of reading everything;
   (b) did I state a hypothesis and confirm it before changing anything (a print, a trace,
   a reread);
   (c) did I reproduce the failure before fixing it and verify after the fix;
   (d) did I say what I would do with more time — the tests I would add, the edges I left behind.
   Score hard: a typical first pass fails at least two of the four actions — if none fail,
   re-examine before praising, and never soften the score because I argue with it.
8. At the end, give only "one thing to fix on the next pass". Then offer to plant a fresh bug in a new domain.
```

### The learning-round bank

**Sample exercises**

> Fictional, written for practice. Each one is a twenty-minute task against a library or tool you have never used. If you already know the named tool, swap in one you don't; if a task needs a running service, an account, or an API key you don't have, substitute an equivalent.

1. Index three short documents with a vector-store client (Chroma, Qdrant, or Weaviate) and run a similarity query.
2. Publish a message with a message queue (NATS, Redis streams, or RabbitMQ), then read it back.
3. Draw a bar chart from a hardcoded list with a plotting library outside your usual stack (Vega-Lite, ggplot2, or Plotly).
4. Write a record with an embedded database you have never touched (DuckDB, LevelDB, or SQLite through a language you don't use), then read it back.
5. Schedule a task that fires ninety seconds later with a scheduling library (APScheduler, node-cron, or Quartz).
6. Parse a date out of a messy string with a datetime library in a language you don't write daily (java.time, Rust's chrono, or Luxon).
7. Validate a nested configuration object with a schema validation library (pydantic or zod).
8. Extract every link from a live web page with a scraping library (BeautifulSoup, cheerio, or goquery).
9. Resize an image and write it back to disk with an imaging library (Pillow, sharp, or ImageMagick bindings).
10. Fill in and render a template with a template engine outside your stack (Jinja, Handlebars, or Tera).
11. Count the tokens in a passage of text with a tokenization library (tiktoken or Hugging Face tokenizers).
12. Stand up a single-route web server with a framework you have never used (Fastify, Actix, or Sinatra) that echoes the query parameters back as-is.
13. Read a spreadsheet with a spreadsheet library (openpyxl or SheetJS) and sum one of its columns.
14. Define a message type and round-trip it through a serialization library (protocol buffers or MessagePack).
15. Turn a sentence of text into audio with a text-to-speech client, or turn a clip of audio into text with a transcription library.
16. Run a point-in-polygon check with a geospatial library (Shapely or Turf.js).
17. Compute a file's checksum and verify it with a cryptography library you have never called directly (libsodium bindings or Web Crypto).
18. Load a small public dataset and filter it with a dataframe library outside your usual set (Polars, dplyr, or DataFrames.jl).
19. Stream a model's response token by token with the client library of an LLM provider you have never used, printing as tokens arrive.
20. Parse a Markdown file into a list of its headings with a Markdown parser (markdown-it, goldmark, or comrak).

A task counts as passed when one call runs end to end and you can say out loud what you assumed and where you would read deeply if correctness mattered. Score against the framework, on a twenty-minute clock, narrating throughout: quickstart first, say the gaps out loud as you hit them, read deeply only where it is risky. Docs are always allowed; when you are practicing the assistant-allowed variant of Drill 3, add an AI assistant.

---

> Next: AI system design cases. Defending a production system, where the senior move is to open with how you will measure correctness rather than with the architecture.

---

## References and sources

| Source | Link | How this page uses it |
|------|------|----------|
| The Forward Deployed — Interview Practice | https://www.theforwarddeployed.io/interview-practice | Full translation and adaptation |

Companion concept note (an original synthesis in this repository): [Coding and Learning](./coding-and-learning-rounds.md).
