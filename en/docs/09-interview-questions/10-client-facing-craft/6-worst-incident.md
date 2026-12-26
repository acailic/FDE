<!-- en-source: docs/09-面试题/10.客户面手艺/6.最严重的事故.md sha256:cabbff08e2b051155114807f874e39222784a7c4d184d99a1a1ea06effde07bd -->
# Describe the worst production incident you have encountered at a client site. What did you tell them, and when?
The incident itself is backdrop; **the disclosure timeline is what is being tested**. The interviewer is measuring the gap between “you knew about the problem” and “the client knew about the problem.” The answer below builds trust instead of destroying it.


### 06 Describe the worst production incident you have encountered at a client site. What did you tell them, and when?


> In one sentence: **the disclosure timeline is the test, not the bug.** Pick a real incident you caused, then show: you called the client within an hour of confirming the problem, before the root cause was fully pinned down. Structure the message clearly: what happened, how it affects you, what we are doing about it, when the next update comes.

## How to think about it
This question hides a second question inside it. The surface question tests your competence under pressure; **what it really tests is the ethics of disclosure**: when you break something in a client's environment, how long did you sit on it? An FDE's work rests on client trust, and the interviewer is measuring exactly the gap between “you knew about the problem” and “the client knew about the problem.” Pick an incident where you (or your team) genuinely caused damage: wrong data, an outage, money lost — not a “near-miss” story. When you tell it, cover the technical fix, but put the communication timeline front and center.

### Strong answer example
“During a go-live deployment, a pipeline change I submitted silently double-counted transactions in the client's revenue dashboard — the one their CFO checked every day. We found it nine days later; the whole time, the data had been wrong.

What I told the client, and when: within the first hour of confirming the bug was real — before we had fully scoped the impact — I called the client contact. My exact words: ‘We have found a defect introduced on our side. Since the 14th, your revenue dashboard has overestimated by roughly 3%–6%. We do not yet know the exact extent. Please do not act on these numbers for now. This is what we know at this point, and we will update you again at 4 p.m.’ I did not wait for the root cause before notifying, because every hour the client made decisions on wrong data was another hour of damage we were causing.

The message structure I follow: what happened, how it affects you, what we are doing, and when you will hear from me next. **Never speculate beyond confirmed facts, never deflect blame, and always give the time of the next update even when there is nothing new.** We pushed corrected historical data within 48 hours, then delivered a written incident review with the fix and the regression tests to keep the same class of problem from coming back.

The outcome was counterintuitive, and it is why I would handle it the same way again: **the relationship got stronger**. The client's CFO told our account lead that this was the first time a vendor had ever called them before the client found the problem themselves. Trust is not built by never breaking anything; it is built in the first hour after you do.”

The timeline is itself the answer, and the gaps in it are where the interviewer scores you:

| Timeline point | What a strong answer must include |
| ---- | ---- |
| You detect the problem | How it was detected — our own alerting fired, or the client called |
| You notify the client | Notify early, with incomplete information, and before the client asks. This is the core of the whole question |
| You contain the incident | Narrow the affected surface rather than shutting everything down |
| You scope the impact | What is affected, and whether you can confirm the boundary |
| You resolve it | And how you communicated while you still did not have all the facts |
| Post-incident review | What changed at the system level, not just in mindset |

If **the client found it first and you told them after**, say so honestly. Every interviewer in the room has been there; what they want to hear is how you learned to shorten that gap.

It is worth rehearsing what the first call sounds like when you know almost nothing, because this is where people stall and burn an hour for nothing. A script that works is built entirely from **confirmed facts plus an explicit statement of what is still unknown**:
“We have found a defect introduced on our side. It affects your revenue dashboard. We believe the overestimation started around the 14th; we do not yet know the full scale, and we do not know whether downstream systems have consumed these numbers. Until you hear from us again, treat the data as suspect. Either way, there will be an update at 4 p.m.”

Every sentence is either a verified fact or a stated unknown, so nothing has to be walked back later.
Two sentences must never be said on this call:
1. “It looks minor” before the impact is scoped — if the impact turns out bigger, you have misled the client a second time;
2. “We'll have it fixed tonight” before the root cause is found — if hour two breaks that promise, a technical incident becomes a credibility incident.

The communication principle here is deliberately asymmetric: **disclose more uncertainty, promise less remediation** — and make the 4 p.m. update the window for delivering good news, if there is any.

## Follow-up questions the interviewer will ask
- “Why did it take nine days to detect?” Own the detection gap plainly — it is the lesson your monitoring needs to absorb (for example: “we have now added an alert that fires on a day-over-day swing above X%”).
- “What if your manager tells you to hold off telling the client?” Strong answer: escalate fast and fight for disclosure; silence makes things worse. If your disclosure timeline is overruled, get the reasoning and the new deadline in writing.
- “What did you change after the review?” Name a concrete, durable mechanism: validation logic, launch gates, a runbook — not “we will be more careful.”
- “Were there contract/SLA implications?” Show you understand that disclosure has legal dimensions (loop in the account lead; do not casually commit to liability language on your own) — that reads as senior.

## Common mistakes
- Picking a sanitized near-miss (“we almost caused an outage”). They asked for your worst incident; producing no real incident reads as inexperience or evasion.
- Fixing it quietly and never telling the client. At companies that run on trust, this answer is an instant no.
- Blaming the client's data, a teammate, or a third-party provider. Owning the failure is exactly what they are probing for.
- Technical detail throughout with no communication detail. The question explicitly asks **what you told the client, and when** — answer that part.

> The sharpest follow-up is “what if your manager tells you to hold off telling the client?” The answer that scores: escalate fast and fight for disclosure; if your disclosure timeline is overruled, get the reasoning and the new deadline in writing. Asked for your worst incident, producing a sanitized “close call” reads as inexperience or evasion. Watch the SLA dimension too: showing you would loop in the account lead rather than casually committing to liability on your own is a quiet signal of seniority.

### Discussion ·



Calling the client within the first hour is the right instinct — but say who you notified internally before dialing. Reaching the client inside an hour while leaving our own account lead completely in the dark is another kind of failure. An account lead who hears about it from the client cannot back you up. The standard play: a few minutes of internal sync first, then the client call.



Just as important: turn the detection lesson into a system mechanism, not a verbal promise. “We have added an alert that fires on a day-over-day swing above X%” is a passing answer; “we will be more careful next launch” is how the same incident happens again.
