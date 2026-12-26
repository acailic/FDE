<!-- en-source: docs/04-面试通关/编码与Learning轮.md sha256:5c6d58a1ba8abaf6c96eae1f3631d0680e9c7d6ed39cef464ed71eff686725c2 -->
# Coding and Learning rounds

FDE coding tests favor **practicality, communication, and delivering under constraints**, while the Learning round simulates the daily job: "becoming useful in unfamiliar code within an hour". This page gives career changers the review priorities; it is **not** a bottomless drill set.

---

## 1. The coding round: what it tests

From the public picture (especially Palantir-style companies):

| Common element | What it means for prep |
|----------|----------|
| Graphs and grids (BFS, topological sort, etc.) | Review the basic graph algorithms until you can write them from scratch |
| Multi-part progressive problems | Get a correct version first, then extend |
| Aggregation over small datasets | A clean data model and the edge cases |
| SQL | Joins, aggregation, window-function basics |
| Language is flexible | Pick the one you know best; Python is common |

### Communication checklist (talk while you write)

1. Restate the problem and the examples  
2. State the brute-force solution and the target complexity  
3. Make it correct first, then optimize  
4. Think of test cases (empty, single, cycle, duplicates)  
5. Proactively address how you will handle bad input  

### A two-week coding plan for career changers

| Day | Focus |
|----|------|
| 1–3 | Arrays / hashing / two pointers as a warm-up |
| 4–6 | BFS / DFS / topological sort |
| 7–8 | Heaps, union-find (as needed) |
| 9–10 | SQL practice at the 50-question level |
| 11–14 | Timed mocks + reviewing your communication |

If your target is a strong applied-AI company with a lighter algorithm bar, move half of this time to **take-home projects**.

---

## 2. The Learning round: how it runs

Typical setup: you get a small library/API with incomplete docs and must understand it and **extend it without breaking existing behavior**.

### The recommended 60-minute split

| Minutes | Action |
|------|------|
| 0–10 | Get it running; run the tests; read the README / entry point |
| 10–25 | Sketch the module diagram; find the extension points; write down your assumptions |
| 25–50 | Implement the smallest change that works; add tests |
| 50–60 | Write up what you changed, the risks, and the next steps |

### High-scoring behaviors

- Get the tests green first, then add the feature  
- Match the existing style; do not introduce a giant refactor  
- Say out loud "I'm verifying X right now"  
- Write down clearly what is left unfinished  

### Low-scoring behaviors

- A blind big-bang refactor  
- Changing code without asking how to run it  
- No tests  
- Staying silent too long  

---

## 3. Build your own Learning drill

1. Find a small-to-medium open-source tool you don't know well (a CLI or a small web app)  
2. On a 60-minute clock: add one small feature + a test  
3. Review: figure out where the time went  

Do this 1–2 times a week; it matches the FDE job better than grinding exercises alone.

---

## 4. SQL cheat sheet (enough for the interview)

Be fluent in:

- `JOIN` / `LEFT JOIN` and the null-value traps  
- `GROUP BY` + `HAVING`  
- Window functions: `ROW_NUMBER`, `SUM() OVER()`  
- Deduplication and "the latest row per user"  

Narrate them against business scenarios: "how to find consecutive logins", "funnel conversion".

---

## 5. AI-related live coding (some companies)

You may see:

- Parsing and validating a model's JSON output  
- A simple retrieval scoring function  
- Aggregating logs to find failure patterns  

The point is engineering hygiene and boundaries, not training theory.

---

## 6. Do this right after reading

- [ ] Pick your language and complete 2 timed mocks  
- [ ] Complete 1 unfamiliar-library extension on a 60-minute clock  
- [ ] If Palantir is the target: shore up your weak spots in graph algorithms  

## References and sources

| Source | Link | Use in this page |
|------|------|----------|
| The Forward Deployed — Palantir | https://www.theforwarddeployed.io/interviews/palantir | Key points from a close reading of the Coding/Learning rounds |
| Practice plans | — | Original |
