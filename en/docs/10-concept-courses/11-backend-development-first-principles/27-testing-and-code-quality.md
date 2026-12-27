<!-- en-source: docs/10-概念课程/11-后端开发第一性原理/27-测试与代码质量.md sha256:0a15274c006e827a509d35528e2ecc3283dbe77063150959da3ce29ba83da117 -->
# 27. Testing & code quality

## Intuition in one sentence

A test is a **second program**: it runs your program and asserts things about "what happened". Bad tests, false greens, and fragile tests are more dangerous than "zero tests for now" — because they give you **false confidence** and distort the team's reaction to failure.

## Questions this lesson tackles

- The first twenty-odd lessons deliberately had zero tests — why? Where exactly is a bad test worse than no test?
- What are a test / runner / assertion / regression?
- Unit / integration / E2E vs "small/medium/large (does it touch other processes, the machine, the outside internet)" — which mental model is more enforceable?
- Dummy / Stub / Spy / Mock / Fake; state verification vs interaction verification; why "only mock what you own"?
- Why test the database against a real DB (Testcontainers) instead of an in-memory fake? How do you test time and the network?
- When does TDD red-green-refactor work well? How do you use flaky-test knowledge, coverage, mutation testing, cyclomatic complexity, and static tools?

---

## Core concepts in detail

### 1. Why the whole course deliberately ran zero tests first

The many concept lessons before (auth, databases, layering, caching, queues, realtime …) **deliberately had no tests**.

The reason: hastily written, incomplete, **bad tests** do more harm than no tests — they give people the **false confidence** that "the code/application is solid". The concepts themselves matter more than "stuffing a little testing into every video"; this lesson covers testing systematically, and tries hard to explain the "why" thoroughly.

Scope: the roughly **80%** of tests a backend engineer writes and runs themselves. Company-level manual QA, test-management tools, mobile/frontend browser automation etc. are not covered.

### 2. What a test actually is

**A test = a second program**: it runs your program and makes claims about "what happened".

There are many motivations: TDD (write the test first as the target), documentation, guidance … but the **most useful and most important** motivation is catching **regressions**:

- Logic written months ago should still behave as it did back then (as it looked when it passed manual testing) when you later add features.
- Every type, metric, and tool in this lesson is a variant of this one definition.

Testing is a huge field (some people do it full-time); we narrow it to "the backend engineer's daily life".

### 3. It counts as testing without a framework; what frameworks solve

The most primitive form (any language):

1. Another piece of code calls your backend logic;
2. Given inputs fixed in advance;
3. Look at the output; if it is wrong, report an error / panic / throw an exception.

Hand-written ifs, a hand-written runner, hand-written mocks are **not scalable** in a complex backend — hence libraries and language built-in test facilities.

Languages / frameworks usually provide a **test runner**:

- Finds the test files → runs them → a pretty report: how many passed, how many failed.
- Go, for example: `go test` generates `_testmain.go`, links a `board.test` binary and executes it — **the runner writes main for you and collects the results**.

**An assertion**: if the condition does not hold, that test fails/stops. Go's standard library has no separate `assert`; `if` + `t.Errorf` is the common pattern; other languages have assertion libraries. Failure messages should be **meaningful**, so other people can debug.

### 4. Regression + CI: where a test suite really pays off

**A regression** = a bug fixed in the past comes back (a colleague changes a function, an interface, behavior — completely normal on a team).

The classic setup: CI such as GitHub Actions runs the whole suite before a PR merges. A failure → you know **immediately** the new code is digging up an old hole, instead of waiting for user complaints. The payoff: you can **add features fast** while a deterministic suite pins down "old bugs must stay fixed".

### 5. Unit / integration / E2E — and the more enforceable "size" model

#### 5.1 The traditional three-way split

| Type | Meaning (as the course puts it) |
|------|------------------|
| **Unit** | Tests "one unit" in isolation; a unit has no universal definition (function? struct? package? service? you learn to recognize it through experience) |
| **Integration** | Tests two or more pieces working together; often includes **external pieces you did not write** (such as a database) |
| **End-to-end** | Walks the full system like a real user: usually starts from **login/auth** and carries a session through journeys like creating a task |

Integration need not respect "every path a user must take" (it can bypass the auth middleware and test internal logic directly); E2E usually has to cover the user's real paths.

The same behavior can be tested in several ways (the course's board example):

1. Mock bus (only records publishes)  
2. Real bus + hub  
3. A real HTTP port receiving POSTs  
4. Real Postgres

The timing lesson: **what is expensive is not "how much logic is covered"** but **whether you leave this process and enter the outside world** (a containerized Postgres can eat most of the seconds).

#### 5.2 The test pyramid vs "what it is allowed to touch"

The pyramid: a wide base = lots of cheap fast unit tests; the middle = fewer integration tests; the top = very few E2E tests. The higher, the slower and more expensive (money/CPU/memory/time).

The course recommends a more enforceable mental model — do not ask "how much of the system does it cover", ask **"what is this test allowed to touch"**:

| Size | Allowed |
|------|------|
| **Small** | One process; no network, DB, or filesystem; no artificial sleeps |
| **Medium** | Same machine: DB/Redis etc. in local containers; **no outside internet** |
| **Large** | Almost anything goes |

The advantage: no human can arbitrate "does this count as a unit test", but a machine can objectively check "did it open a socket". Rules can be enforced; opinions cannot.

Unit / Integration / E2E answer **scope**; regression tests, functional tests, performance tests, security tests etc. are **variations over the same set of scopes** (a regression test can be a unit test; a security check can be E2E). The second half of the course mostly thinks in terms of "what was touched".

### 6. Test Doubles: Dummy / Stub / Spy / Mock / Fake

A realistic handler: change the board → publish to the bus → write Postgres → maybe check a payment limit → maybe send email … In a test you cannot really charge a card or really send mail.

**A test double**: looks like the external dependency and can be swapped in. The name comes from the film world's "stand-in". Colloquially all five are often lumped together as **mock**, but the finer breakdown is useful:

| Type | Behavior |
|------|------|
| **Dummy** | Required by the signature, never actually used (e.g. a no-op logger passed in a test) |
| **Stub** | Returns the same pre-written answer no matter how it is asked (e.g. always returns user 7) |
| **Spy** | Like a stub, but **also records** how it was called and what changed |
| **Mock** | Has expectations set in advance (e.g. `save` must be called exactly once with certain arguments); fails if unmet |
| **Fake** | A working but production-unfit implementation (an in-memory map as the user store), with input/output behavior aligned to the real one |

#### State verification vs interaction (behavior) verification

- **State verification**: ask the system about its **current state** — is the task in done? Did the sequence number +1?
- **Interaction / behavior verification**: ask the double **what it saw** — was `publish` called once with `task.moved`?

If a refactor merges "two publishes" into "one combined event", the board the outside sees is unchanged:

- State verification usually stays green;
- Interaction verification goes red because the call count changed → a **change detector test**: it tests the implementation steps, not the final result.

**Rule of thumb**: by default assert only what the system **is now**, not "how it got there". Use interaction verification only when necessary (e.g. an email must be sent exactly once). Google has writing on this worth further reading.

#### “Don’t mock what you don’t own”

If the payment client is mocked entirely according to the success object you invented: the tests are all green while production blows up on the real field names, the real duplicate-charge error format, and so on — **everything inside the test was written by you**.

The rule: **Don’t mock what you don’t own.**

How to do it:

1. Wrap the third party in a thin wrapper / your own interface, so production and tests both depend on **the shape you own**;
2. Add a small, fast set of contract-alignment tests between the wrapper and the real sandbox API (no repeated real charges).

### 7. Dependency injection and "functional core / imperative shell"

The root cause of hard-to-test code: the handler **creates its own DB/Redis clients out of thin air** → the outside world cannot swap them.

**Dependency injection**: dependencies arrive as parameters instead of being self-made. Frameworks are optional; the essence is the same. As the program grows, a framework can improve the experience.

Structural advice:

- **Functional core**: keep the business computation as pure as possible — values in, values out; easy to test, nothing to mock.
- **Imperative shell**: a thin layer that talks to the network, the DB, third parties — hard to test, but thin, so there is also little that needs testing.

This makes you more **willing** to write tests.

### 8. Databases: the in-memory fake trap, and making the real DB cheap

The instinct: the DB is slow → swap in an in-memory map / H2 / a fake repository for speed.

What you gain: speed, a feeling of maintainability; what you give up: **fidelity**.

Real data-layer bugs usually live on the Postgres side: a wrong column name, a missing index, unique constraints, transaction semantics, JSON operators Postgres has that the fake lacks … **you swapped out exactly the layer where things go wrong**.

The right answer: **test against the real database**, and make it cheap and pleasant. Two techniques:

1. **A transaction per test**: open a transaction at the start, **rollback** at the end (the DB stays clean; requires the code to accept a transaction handle — back to DI).
2. **Template databases**: Postgres can clone databases from a template quickly; each test gets its own database and tests can run in parallel.

**Testcontainers**: start real containers from test code, returning a connectable address; SDKs in many languages. Course demo: a Postgres 18 container was ready in about 7 seconds (**once for the whole suite**), then each test cloned from a template, individual tests at millisecond scale; the whole suite on the order of 10.5 seconds.

### 9. The network and time

**The network**: still wrap third parties first; if you need to test your own HTTP client/header handling, start a real local HTTP server (Go's `httptest` etc.) and let requests travel over real TCP. Node has MSW and friends intercepting at the network layer.

**Time**: an async wait like `sleep(100ms)` → passes locally, fails on CI at 110ms under load. Lengthening the sleep treats the symptom, not the cause, and slows the suite.

Two fixes:

1. **Wait for a condition/signal** (channel, callback), not for an abstract duration;
2. **Inject a clock**, so the test fully controls "what time it is now".

**Hermetic testing**: the test brings its own environment — it depends on nothing a human started by hand and nothing that "must already be running"; it starts what it needs and stops it when done. Testcontainers = hermetic with respect to the DB; an injected clock = hermetic with respect to time. Only then can it run anywhere: locally / over SSH / on GitHub Actions.

### 10. TDD: red → green → refactor

TDD is a **workflow**, not a new kind of test (still unit/integration/e2e, just **written first**).

| Phase | Meaning |
|------|------|
| **Red** | Write a test for behavior that does not exist yet and watch it fail |
| **Green** | Write the **minimum** code that makes the test pass (temporarily ugly code is allowed) |
| **Refactor** | Once green, tidy up; run again and it must still be green — **most people skip this step** |

The red phase is design: it forces you to imagine the API **from the caller's side** before implementing; a test that is hard or awkward to write → the interface itself has a problem, discovered within minutes.

Red before green: it avoids "your own code paired with your own tests, green on the first run, with no way to know whether the assertions are checking what they should".

Demo: a task may not jump **directly** from todo to done (it must pass through doing) → first write the red test "it should error" → add the minimal if → green → extract the rule into `canMove`, run again, still green.

Debates in the ecosystem (good further reading):

- Kent Beck on the TDD cycle;
- Ian Cooper's "TDD, Where Did It All Go Wrong": a unit ≠ every class; test the **module's public behavior**, or one refactor shatters a hundred tests;
- DHH's "TDD is dead": against test-first culture and "designing for mockability"; he once debated Beck and Fowler heatedly.

The course's stance: TDD is a good tool, excellent when **you know what the answer looks like but not yet how to build it** (parsers, pricing rules, state machines); when you are still exploring the space and comparing architectures, it is often **not** the right tool — and a large share of backend features belong to the latter kind.

### 11. Flaky tests

The same code, sometimes passing, sometimes failing. Worse than no test: with no test you know there is a hole; flaky trains the team that "rerunning makes it pass" — so when a real failure arrives, they rerun first instead of fixing.

A 2014 study by Luo et al.: the top three root causes of flakiness fixed in open-source projects:

1. **Wrong async waits** (the sleep problem → wait for signals instead);
2. **Concurrency races**;
3. **Test-order dependencies** (B only passes after A — shared globals/rows/files).

Order dependencies explode when tests are added or parallelism is switched on. Handling: delete them (deleting a test is often worth it) / **quarantine** with an owner + date + reason / retry (the least recommended). The course leans toward quarantine with the context left behind.

### 12. Coverage: what it can and cannot say

**Coverage** = the percentage of the code executed while the tests run. Tools usually instrument and count; a block with 0 = never executed.

Traps:

- It only records "was it run", not "was anything truly asserted" → calling every function with zero assertions can still reach 100%.
- It is not one number: **line coverage** vs **branch coverage** (an if with no else: lines can be 100%, branches maybe 50%).

Empirical research (Inozemtseva & Holmes, ICSE 2014): once suite size is controlled for, coverage correlates only **weakly to moderately** with real defects caught; mandating "must be 80%/100%" as a quality goal is **not enough**.

Three things worth taking:

1. The paper's order-of-magnitude reference: about 60% acceptable, 75% praiseworthy, 90% outstanding — **there is no universal ideal number**;
2. **The uncovered lines (the red lines) carry more information than the percentage**;
3. Forcing 100% → engineers write low-value tests to fill the quota, then stop improving.

### 13. Mutation testing

A tool **deliberately breaks** the code (`>` → `>=`, `+` → `-`, a return changed to 0 …) → each broken version is a **mutant** → run your tests:

- Tests fail = the mutant is **killed** (good);
- They still pass = it **survived** (the assertions are not checking what they should).

The score = the share killed. The course's Stryker example: a pagination function with 100% line coverage scored about **52%** on mutation — full coverage on the surface, weak assertions underneath.

### 14. Code complexity and static tools

#### Cyclomatic complexity

The number of independent paths. McCabe 1976: on the graph, **E − N + 2**; shortcut: **1 + the number of decision points** (every if/loop/case/`&&`/`||`). A function with no branches = 1.

Common practice: most functions **≤ 10**; the author calls it reasonable, not magic. A big switch with many cases pushes the number very high while the code stays readable → judging by this metric alone causes false convictions.

#### Cognitive complexity

Proposed by Sonar: it measures "how hard to understand" rather than "how many paths". A flat switch adds almost nothing; **nesting** adds weight. So a long flat switch: high cyclomatic, low cognitive; deep nesting: moderate cyclomatic, high cognitive.

Usage: do not blindly trust the numbers; use them as **flags** pointing at code worth reading, and let the team decide.

#### Linter / formatter / type checker / static analysis

| Tool | What it does |
|------|--------|
| **Linter** | Pattern-level problems (conditions that are always true, unchecked errors …); it does not replace the compiler's syntax checking and does not prove business correctness |
| **Formatter** | Unifies layout without changing semantics |
| **Type checker** | Types used wrong (e.g. arithmetic on a string) |
| **Static analysis** | Stronger: without running the code, it tracks values to find suspicious conditions |

Code quality is subjective: ESLint / go lint and friends help, but there is no single deterministic "high quality" gauge.

---

## Checklist

- [ ] Can explain why "bad tests / flaky" are more dangerous than zero tests
- [ ] Can state: a test is a second program; what a runner and an assertion each do
- [ ] Can size tests by "touches another process / same machine / outside internet", not just recite pyramid vocabulary
- [ ] Can distinguish the five kinds of double, and defaults to state verification
- [ ] Follows "don't mock what you don't own"; third parties go through a wrapper + sandbox contract tests
- [ ] Tests the data layer against a real DB (transaction rollback / template databases / Testcontainers), understanding that fakes lose fidelity
- [ ] Does not gamble on sleeps for async; waits for signals or injects a clock; aims for hermetic
- [ ] Knows when TDD red-green-refactor applies and when it does not fit exploratory backend features
- [ ] For flaky: fix the root cause or quarantine; never normalize "just rerun it"
- [ ] Reads coverage by the red lines; uses mutation testing to check "are the tests really asserting"
- [ ] Reads cyclomatic and cognitive complexity side by side; linter/format/type checks as the floor

## Common pitfalls

| Pitfall | Explanation |
|----|------|
| Cramming half-baked tests into concept lessons | False confidence > temporarily none |
| Interaction verification welded to implementation details | One refactor turns everything red (change detector) |
| Mocking the payment/email client's real shape | Production formats change and the tests stay green |
| "Testing the data layer" with an in-memory fake | The real SQL/constraint bugs go untested |
| Relying on sleep in CI | Flaky as soon as load rises |
| Sharing global state between tests | Explodes the moment parallelism is on |
| Mandating 100% coverage | Quota-filling tests; quality stalls |
| Skipping TDD's refactor step | Leaving green-but-rotten code in place forever |
| Adding a retry to flaky tests and moving on | Trains the team to ignore real failures |

## Relation to the neighboring lessons

- **Before**: the realtime lesson's task board becomes this lesson's app under test; interfaces and layering (Handler/Service/Repo) pave the way for DI and doubles; the external dependencies from the configuration and security lessons are discussed here as "how to test them".
- **This lesson**: the engineering means of quality and confidence.
- **After**: twelve-factor (repeatable builds, CI); OpenAPI (contract tests, mocked services); DevOps/CI pipelines will run these tests.

## References and sources

- Course subtitles: `待整理的后端开发课程/27.md`
- Further: Kent Beck on TDD; Ian Cooper's talk; DHH's "TDD is dead"; Inozemtseva & Holmes (coverage research); Luo et al. (causes of flakiness); Stryker; McCabe; Sonar Cognitive Complexity
