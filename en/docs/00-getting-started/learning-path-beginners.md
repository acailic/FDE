<!-- en-source: docs/00-导读/学习路径-零基础.md sha256:8d243c954ea032f09fd9ff1bb8a96312ad4a398ddcf5726b316c2ffa6f5e12d7 -->
# Learning path: beginners / weak programming background

For readers who are **interested in FDE but have a weak programming or engineering background**. The goal is not to get you into a Palantir interview right away; it is to take the shortest path to "able to keep up with Week 2 of the main path."

> The main path remains [Learning path: career changers](./learning-path-career-changers.md). This page is the **prerequisite map that merges into it**.

---

## The three capabilities to build first

| Area | Minimum bar (what you can do) | Suggested time |
|----|----------------------|----------|
| Programming basics | Read Python functions/classes; write small scripts that call HTTP APIs; use Git | 2–4 weeks |
| Web/backend intuition | Know what APIs, auth, databases, and logs are; able to sketch a simple request path | 1–2 weeks |
| LLM intuition | Comfortable with mainstream chat/API tools; understand the concepts of token, context, hallucination, and tool calling | 1 week |

For the detailed checklist see the [Programming catch-up map for total beginners](../05-skill-building/beginner-programming-catch-up-map.md).

---

## Stage 0 (read in parallel; no code required)

These chapters **build the career picture first**, so you don't drown in framework names on day one:

1. [What is an FDE](../01-understanding-the-role/what-is-fde.md)
2. [Who it suits and who it doesn't](../01-understanding-the-role/who-fits-and-who-doesnt.md)
3. [Discover-Design-Deploy-Review](../02-delivery-methodology/discover-design-deploy-review.md) (just grasp each stage's goal)
4. [Enterprise AI in production overview](../03-ai-in-production/enterprise-ai-in-production-overview.md) (start by understanding "when not to use an LLM")

**Output**: 500 words on "FDE as I understand it," written in non-technical language.

---

## Stage 1 — catch-up (2–4 weeks)

Follow the [Programming catch-up map for total beginners](../05-skill-building/beginner-programming-catch-up-map.md). Weekly acceptance checks:

| Week | Acceptance task |
|----|--------|
| 1 | Get a script that calls the LLM API running locally and printing the reply |
| 2 | Put that script under Git; write a README explaining how to run it |
| 3 | Read a small open-source project's README + entry file and explain aloud "where a request comes in and where it goes out" |
| 4 | Build a minimal "local folder Q&A" demo (the official Playground plus manual pasting is fine at first, but write the limitations down clearly) |

---

## Stage 2 — merging into the main path

When the following conditions hold, switch to **Week 2** of [Learning path: career changers](./learning-path-career-changers.md):

- [ ] You can write API-calling scripts on your own and handle errors and keys (environment variables)
- [ ] You understand REST, JSON, and basic SQL SELECT
- [ ] You can explain to someone else what RAG does (retrieve → augment → generate)

Role awareness (Week 1) can be skimmed quickly and its details skipped.

For interviews (Week 4), wait until you have a **small demonstrable project** before going all in; otherwise get the project solid first.

---

## What not to do

- Don't grind a pile of algorithm problems right away (FDE values application and decomposition more; add algorithms later based on your target companies)
- Don't learn 5 Agent frameworks at once; first get good at "HTTP + prompts + retrieval"
- Don't replace "one demo that runs" with "100 bookmarked blog posts"

---

## When you get stuck

| Symptom | Action |
|------|------|
| Your environment won't install | Switch to the official cloud notebook / a container; first make sure "calling the API works" |
| You can't read the error | Paste the complete error into your notes; learn to search section 1 of the official docs |
| Anxiety that "everyone else already knows agents" | Go back to the acceptance tasks; frameworks are a later optimization |
| You want to switch careers but family/time won't allow it | Stretch the plan to 8–12 weeks; fix 3 blocks of 90 minutes each week |

---

## Handoff checklist into the career-changer path

Check once more before merging into Week 2:

- [ ] Keys live only in environment variables, and the README has a `.env.example`  
- [ ] You can explain what a hallucination is and give one example you have seen  
- [ ] You have a 3-minute spoken script for the "local folder Q&A" demo or an equivalent  
- [ ] You have finished the who-it-suits self-assessment and written down your total score and lowest area  

## References and sources

This article is an original getting-started note.
