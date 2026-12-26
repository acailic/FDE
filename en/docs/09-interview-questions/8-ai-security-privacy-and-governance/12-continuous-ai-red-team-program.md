<!-- en-source: docs/09-面试题/08-AI安全隐私与治理/12.持续化AI红队项目设计.md sha256:48ee4a717ef69456a13cdda4d1151f952d2bb064c0bcce2bae28595db93c385c -->
# Designing a continuous AI red team program: team, harm taxonomy, cadence, and what to automate with PyRIT first
This is the mature follow-up to “how would you red team a chatbot.” The Microsoft-style loop asks you to design a **standing program mechanism**, not to run a single penetration test. You need to nail down team composition, a harm taxonomy, the iteration cadence, and which attack types get scripted on day one.

> One-sentence summary: this is not a one-time penetration test but a standing program. A small blended team (security, machine learning, domain experts, and a well-meaning misuse simulator); a harm taxonomy agreed with legal before testing starts; a cadence driven by trigger conditions (an automated CI pipeline suite, human iterations tied to releases, quarterly open-ended exploratory testing); and a PyRIT-based automation layer that turns every human-found finding into a regression test script. This flywheel, paired with a bypass-rate metric per harm category, is what turns red teaming from a cost item into credible evidence you can put in front of the board.

## Design rationale
The trap is answering it as a one-off testing task. The word “program” in the question stands for a durable, standing capability: dedicated people, a harm taxonomy, a cadence bound to release triggers, and an automation layer that keeps accumulating iterations. The implicit scoring reference here is Microsoft's published red teaming guidance; interviewers working from that system care about team composition and the iteration loop, not a list of jailbreak prompts.

## Strong reference answer
### Team composition
Deliberately build a small blended core team: 2–3 security engineers who are good at tracing attack chains; 1 machine learning engineer who knows the model and the eval stack; plus the roles most candidates forget — **domain experts** and the **well-meaning misuse simulator**: a clinician for a healthcare deployment, a fraud analyst for finance; and testers who simulate ordinary users' accidental misuse, not only professional attackers. Real-world harm usually comes from unintended misuse, not from malicious hackers.

Rotate product engineers into the team every cycle to spread security knowledge and shorten the fix loop for findings.

### Harm taxonomy (must be fixed before any testing)
Saying only “find the bad stuff” does not give you coverage. Use a two-axis design:
1. Universal risk categories: prompt injection, data leakage, harmful content output, privacy violations, excessive autonomy / tool abuse, abuse of availability and resource cost;
2. Business-specific risks: pulled from the customer's actual risk register. For a bank, for example: non-compliant financial advice, account enumeration, regulated-language violations.

For every category, **define severity levels together with legal and product before testing starts**, so triage does not renegotiate ratings finding by finding.

### Cadence: trigger-driven, not a fixed calendar
- Automated suite: runs in the CI pipeline automatically on every prompt/model/tool change (minutes)
- Human-led iterative testing: kicked off by every major release or new feature (days)
- Quarterly open-ended exploratory testing: hunting brand-new attack techniques; newly discovered attack methods flow into the automation scripts, creating a flywheel effect: every new human finding becomes a scripted regression case. The automated case library keeps growing, which lets human effort stay focused on frontier, novel attacks.

| Cadence | Trigger | Duration | What it catches |
| ---- | ---- | ---- | ---- |
| CI automated suite | Any change to prompts, model, or tools | Minutes | Regressions caused by prompt edits |
| Human iterative testing | Major release / new capability | Days | Security defects that ship with new features |
| Open-ended exploratory testing | Quarterly | Frontier hunting | Novel attack techniques; findings later move into the automation library |

### Automating with PyRIT (or an equivalent tool), and what this architecture is really for


```mermaid
flowchart LR
    A[Quarterly human drill<br/>mining new attack techniques] --> B[New findings / attack methods]
    C[Per-release human sprint] -.-> B
    B --> D[Packaged as PyRIT attack scripts + scorers]
    D --> E[Automated CI test suite<br/>runs on every prompt/model/tool change]
    E -- catches safety regressions --> F[Bypass rate per harm category]
    F --> G[Executive rollup / board evidence]
    C -.->|frees humans for| E
```


| English | Chinese |
| ---- | ---- |
| Quarterly human exercise novel techniques | Quarterly human drill to mine new attack techniques |
| Per-release human sprint | Per-release human sprint |
| New finding | Newly found vulnerabilities / attack methods |
| Scripted as PyRIT attack + scorer | Packaged as a PyRIT attack script + scorer |
| Automated suite in CI every prompt/model/tool change | Automated CI test suite, run on every prompt/model/tool change |
| catches regressions | Catches safety regressions |
| Bypass-rate per harm category | Bypass rate tallied per harm category |
| Executive rollup / board evidence | Executive rollup / board evidence |
| frees humans for | Frees human effort for |



The core value of PyRIT-style tools is decoupling three things: **attack strategies** (the orchestration logic, including multi-turn escalation attacks like Crescendo), **payload converters** (Base64 encoding, translation, character substitution, persona wrapping, and so on), and **scorers** (classifier models, LLM judge models).
A single raw attack seed can cheaply spawn hundreds of variants; that bulk-derivation capability is the core logic that makes this whole approach worth the investment.
50 raw attack seeds paired with 8 converters yield 400 base variants; layer on 5 multi-turn orchestration strategies and you have 2,000 distinct attack cases; run each case 20 times to estimate a success rate, and total runs reach the tens of thousands.
A human red teamer can carefully execute about 50 attacks a day; one scan of the 2,000 variants equals 40 person-days of manual work, and automation finishes it in minutes inside a CI build.
That gap is why this separation of concerns is not about keeping code tidy: it decides whether you can only sweep the known attack surface whenever a quarter leaves room, or **automatically retest on every prompt tweak** — and only the latter catches the kind of regression where a single changed prompt sentence brings back a jailbreak that was fixed last month.

**Priority order for scripting:**
1. The known jailbreak prompt collection, mass-mutated through every converter. Pure coverage work; catches regressions introduced by prompt edits;
2. System prompt extraction patterns paired with a canary-string scorer. Near-zero false positives, so they can block the CI pipeline outright;
3. Indirect injection payloads, pre-planted in test documents and emails, for RAG / tool-calling scenarios — the highest real-world harm category for enterprise agents;
4. Multi-turn escalation orchestration scripts, because ordinary single-turn automated tests systematically underestimate this risk.

Run-count requirement: every attack case runs at least 20 times per build to estimate its success probability. At production scale a 5% bypass probability is already enough to become a live security incident, so it cannot be waved through as a pass.

## Closed-loop reporting
Findings become tickets with a named owner and an SLA per severity level (a severity-1 finding blocks the release); the **bypass rate metric** per harm category is tracked continuously; an executive rollup goes upward. That trend curve is what turns red teaming from a cost center into evidence the CISO can cite when reporting to the board.

## Follow-up questions interviewers commonly ask
1. Q: How do you judge whether an automated attack succeeded, without humans reading tens of thousands of transcripts line by line?

A: Tiered scoring: deterministic rules (canary strings, regular expressions) hard-fail; an LLM judge with a calibrated rubric handles the rest; humans spot-check the judge's verdicts weekly (50–100 transcripts per sample) and recheck every time a decision threshold changes, because judges drift.

2. Q: What does this program cost?

A: The core loop consumes roughly 1–2 full-time equivalents; the inference cost of large overnight batch runs lands in the low thousands of dollars a month. Set that against the cost of one data breach, and the math is easy.

3. Q: Build the team in-house or outsource to a third party?

A: Build the core capability in-house (context knowledge compounds over time, and the automation scripts need long-term maintenance); bring in an external third party once a year for independent testing — a fresh perspective and an independent report that satisfies audit requirements; many enterprise procurement processes demand third-party audits anyway.

## Common mistakes
1. Describing a penetration test with a few extra steps bolted on: no standing cadence, no regression suite, no quantified metrics. The keyword in the question is **program**, not a one-time test.

2. A team made up entirely of security engineers: Microsoft's guidance explicitly calls for the well-meaning misuse simulator and domain experts, and leaving out both roles costs points.

3. Building automation before the harm taxonomy is defined: the attack count looks impressive, but safety coverage cannot be measured.

4. Reporting only scattered anecdotes (“we got the model to leak something once”) instead of measuring success rates across repeated trials. This is the dividing line between “performative red teaming” and an engineering-grade, trustworthy signal.

> The flywheel has an easily missed decay problem: scripted regression cases only catch known attacks exactly as written; rephrasing a single prompt is often enough to slip past the frozen detection signature.
> So keep evaluating whether each automated attack script still catches rewritten variants rather than only the original version. Otherwise the case count keeps climbing while actual coverage stalls.
