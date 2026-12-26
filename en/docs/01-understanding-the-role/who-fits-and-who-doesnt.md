<!-- en-source: docs/01-角色认知/适合谁不适合谁.md sha256:c1e8fb0d784464632930f9eb50086bdb2e6d06862a3b09793f7b98e50066be40 -->
# Who fits, and who doesn't

Moving to FDE is not cheap (unusual interview formats, a forward-leaning work rhythm, outcome-weighted evaluation). Using the checklist below for an **honest self-assessment** matters more than "jumping on the AI-job bandwagon".

---

## 1. Strong-fit signals (the more, the better)

- You have delivered **cross-team work / work with external users**, not just internal microservices
- You can tolerate **ambiguous requirements** and enjoy making problems clear
- You are willing to write docs, give demos, and sit in meetings — and don't consider it "a waste of coding time"
- You have patience for **on-site debugging** (permissions, dirty data, users not adopting)
- You care about **metrics and adoption**, not just technical elegance
- You can stay structured under pressure (strongly correlated with the Decomposition interview)
- Your attitude toward AI is "fallible systems need engineering", not "models are all-powerful"

---

## 2. Risk signals (if 3 or more apply, be careful)

- You believe customer communication "should be entirely the PM's/SE's job" and engineers just handle tickets
- You strongly reject travel / on-site work / timezone-spanning meetings (while the target company explicitly requires them)
- You only want to go deep on a single technical core (compilers/kernels/training) and hate integration grunt work
- You cannot accept "the business priorities all changed this week"
- You resist being judged on "did the project produce a business outcome"
- You tend to escalate emotionally in conflict instead of writing a decision memo
- You treat applause for the demo as success and have no interest in evals or security

Risk signals ≠ you can never do it, but they mean you should first shore up behaviors and motivation, or choose a **more platform-leaning SWE** role.

---

## 3. Self-assessment questionnaire (1–5, 1 = nothing like me, 5 = exactly me)

| # | Question | Score |
|---|------|----|
| 1 | I have proactively clarified ambiguous requirements and driven all parties to agree on success criteria | |
| 2 | I have had the painful experience of "the system runs but users don't use it" and resolved it | |
| 3 | I can translate technical limits into business options (cost/risk/time) | |
| 4 | In conflict I can hold the scope instead of silently accepting everything | |
| 5 | I am willing to do adequate frontend/scripting/dirty-data work for the sake of the outcome | |
| 6 | I care about security and permissions, not just features | |
| 7 | I can accept that my code may not land in a star open-source project but in a customer's environment | |
| 8 | I am willing to distill field patterns into reusable documentation | |
| 9 | My tolerance for travel / dense meetings is high enough for the target company's requirements | |
| 10 | I am willing to keep learning models and evaluation methods, not just tune hyperparameters like a dark art | |

**Reference interpretation**:

| Total score | Suggestion |
|------|------|
| 40–50 | Strong fit; proceed straight down the career-change path |
| 30–39 | Can switch; do 4–8 weeks of deliberate practice on the low-scoring items |
| 20–29 | First manufacture "FDE-like" experiences in your current job, then apply |
| <20 | Prefer a product SWE / platform role, or first work as an SE and observe from the side |

---

## 4. When your experience is thin: how to manufacture FDE-like evidence

You don't need to quit cold. Ask for these opportunities proactively in your current job:

1. **An internal customer**: hand a tool to a real business team and track the adoption rate
2. **End to end**: from requirements through go-live to training, and write the review
3. **Evaluation**: add a golden set to any AI feature
4. **Permissions**: volunteer for data classification and audit logging
5. **Pushback**: document one successful scope control by email (anonymizable for interviews)

---

## 5. How to choose versus the Solutions Engineer

| What excites you more… | Better fit |
|---------------|--------|
| Winning deals, demos, working shoulder to shoulder with sales, solution storytelling | SE |
| Long-term getting systems into production, changing code, carrying the outcome | FDE |
| Both | Look at the JD's coding share; you can go SE first then switch to FDE, or the reverse |

---

## 6. Life and career constraints (assess honestly, separately)

| Constraint | Ask yourself |
|------|--------|
| Travel/on-site work | Does the target company's JD spell it out? Can your family bear it? |
| Time zones | Can you reliably attend the customer's early-morning meetings? |
| Income variability | In some roles bonuses/sign-ons are tied to project outcomes |
| Status and visas | Is on-site work for multinational customers feasible? |
| Interest curve | After 12 months, will you still want to do integration and adoption rather than only chase model papers? |

Three or more "clear conflicts" → prefer a platform SWE / internal tools role, or an Applied AI role with little travel.

---

## 7. Four typical profiles

| Profile | Advice |
|------|------|
| Full-stack, has done B2B delivery, likes the field | Strong push; add eval/permission depth |
| Strong backend, afraid of meetings | Practice communication on an internal customer project first, then apply |
| Research-oriented ML, hates dirty integration | Lean research/platform; or only apply to research-oriented Applied roles |
| SE wanting to write more code | Look at the JD's coding share; use a take-home to prove engineering strength |

---

## 8. How to hold your ground when "everything is becoming FDE"

> Added from [Sierra's talk](https://www.youtube.com/watch?v=Byv311hdoHE) and [a walkthrough of the six-phase FDE workflow](https://www.youtube.com/watch?v=7jbyXygn9h0).

- **Don't chase the title alone**: the FDE may be renamed or absorbed; the core capabilities (understand the business → design → build → deploy → prove → scale) won't disappear.
- **It's not an entry-level role**: public content often stresses years of real production experience; certificates can't skip "delivering in dirty environments".
- **Pricing mindset**: seats → usage → **outcomes**; if the company charges by outcome, your job is to guarantee the outcome — be honest when this clashes with a "just ship features" personality.
- **Who fits Factory/Cognition-type companies**: former founders, systems thinkers, technical people who can talk to every level; people who want to "run complete professional-services projects for customers" often clash with the "product spearhead" positioning.

---

## 9. Do this right after reading

- [ ] Complete the questionnaire and write down your total score and lowest 3 questions
- [ ] For each of the lowest 3, find one practice "doable this month"
- [ ] Finish the constraints table in section 6
- [ ] Answer in one sentence: do you want "accountability under outcome-based pricing" or "well-bounded feature tickets"?
- [ ] If you decide to switch: enter [the learning path for career changers](../00-getting-started/learning-path-career-changers.md) at Week 2

## References and sources

| Source | Link | How this piece uses it |
|------|------|----------|
| The body of this article | — | Original self-assessment tool |
| YouTube — Sierra / Natalie Mirror | https://www.youtube.com/watch?v=Byv311hdoHE | §8 role convergence and outcome-based pricing |
| YouTube — the six-phase FDE workflow | https://www.youtube.com/watch?v=7jbyXygn9h0 | §8 capabilities don't vanish with the title |
| Role boundaries | [What is an FDE](./what-is-fde.md), [sources.md](../../../references/sources.md) S01 | For comparison |
