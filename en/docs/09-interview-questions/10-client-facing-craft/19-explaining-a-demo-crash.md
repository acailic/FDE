<!-- en-source: docs/09-面试题/10.客户面手艺/19.演示崩溃解释.md sha256:d692306bb00d3a3578bbc0bb7a5cee3671bdcf42ba232e71e04b0e0fcee1b738 -->
# Question: your demo crashes midway through a customer presentation. What do you do in the moment?
Interviewers sometimes stage a failure on purpose to set up this question. Incident recovery has a 60-second playbook, and handled well, a demo that breaks can close the deal even more effectively than a flawless one.


## 18 Your demo crashes midway through a customer presentation. What do you do in the moment?

One-line takeaway: what the interviewer is really testing is what it is like to handle a production incident with you. Run the four-step play and hold the time limits strictly: calmly narrate the situation, spend 60 seconds debugging out loud, switch to the backup demo video recorded that morning, then use the failure itself to show the customer how the product handles errors in production.

---
## How to answer
Demo failures are a routine part of field work, so some interview panels manufacture them deliberately: flaky Wi‑Fi, or questions designed to knock you off your rhythm. What they are testing is your composure and your recovery plan, not whether you can prevent every failure. Strong candidates read the deeper signal: the interviewer is not evaluating this demo — they are evaluating **what handling a production incident with you would be like**. Panicking, blaming, or silently debugging for ten-plus minutes all cost you points. A calm, orderly diagnosis lands well — sometimes even better than a flawless demo.

### Strong reference answer
On site I would run a four-step play and hold the time limits strictly:

1. **First 10 seconds: calmly say the problem out loud**

Do not pretend everything is fine, and do not go silent and bury yourself in the keyboard. Say something like: “Live demo software hits this every so often. Give me 60 seconds to look into it — if it does not resolve quickly, I have a backup ready.” In this moment, your composure is itself part of the demo.

2. **60 seconds of debugging, narrating your thinking as you work**

Time it strictly and check only the three most common causes: network/VPN issues, an expired token, a dependency (the same dependency that worked from my hotel room this morning). Narrate briefly while you work, because silent debugging in front of a customer is agony for everyone. If nothing obvious turns up within a minute, stop immediately. The worst outcome is the repeated “give me one more minute” that drags on and on.

3. **Switch to the backup seamlessly, without breaking the demo's momentum**

Before any on-site customer demo, I always prepare two layers of backup for the live demo: a screen recording of the exact same flow captured that morning, plus appendix screenshots. I say: “Let's not spend the meeting debugging — here is the full flow, recorded this morning on the same system. After the meeting, if you would like, I am happy to run it live again.” Then I keep presenting the solution itself; the core goal of this meeting is to make the business scenario clear, not to guarantee that my laptop's VPN stays online.

4. **Put the failure to work instead of covering it up**

Before wrapping up you can say: “You have just watched the system fail — and this was actually a part I had planned to show later anyway: what happens when this kind of failure hits the production environment. You can see the error-handling logic, the degradation fallbacks, and what your team would find in the logs.”
I have just turned the worst moment of the demo into the segment that most moves skeptical engineers.
Same day, close the loop: “the root cause was X; here is the full recording; can we do another live run on Thursday?” Closing the loop is itself a demonstration of what handling an incident with you looks like.

If the interviewer asks how you prevent failures in advance, answer concisely: rehearse under the customer's actual network conditions (or prepare an offline fallback that does not depend on uncontrolled online dependencies), freeze the demo environment the night before, pin the software versions, warm up every service ahead of time, and plan in advance which sections you will skip if you lose 10 minutes mid-meeting.

| Time window | What you should do | What you must never do |
| ---- | ---- | ---- |
| 0–5 seconds | Say the failure out loud, in a steady voice | Freeze, or read out the error stack trace |
| 5–30 seconds | Run one rehearsed recovery attempt | Improvising a second and third fix over and over |
| 30–60 seconds | Switch to the backup: play the recording, show the screenshots, walk through the flow verbally | Clicking and retrying repeatedly under everyone's gaze |
| Rest of the meeting | Finish telling the business story the demo was there to tell | Apologizing nonstop and derailing the meeting's rhythm entirely |
| After the meeting | Send the customer working demo materials the same day, along with an explanation of the cause | Pretending it never happened |

What the interviewer grades is not the software but you. Composure plus a fallback prepared in advance signals reliability; retrying without ever stopping signals panic.

The 60-second limit is not a gut-feel requirement — it is a rule with logic behind it. Explain that logic to the interviewer yourself, and you prove you have actually been in this kind of high-pressure situation.

To you, each debugging attempt in front of the room feels like it took only a moment; to everyone else present, time stretches: at 60 seconds people still think you are “just checking something”; at three minutes the executives have quietly opened other tabs; at five minutes the meeting's momentum is gone for good, with no way to win it back.

A hard time cutoff is far better than “one last try.” Debugging time is uncertain and cannot be estimated — at second 45 you have no idea whether the remaining fix takes 15 more seconds or 15 more minutes. Keep debugging and you are betting the customer's attention on odds you cannot know.

Set the limit in advance, and you never have to make the call at your most stressed, worst-judging moment. This is also why you rehearse the switch to the backup over and over, until it becomes a reflex rather than a reluctant compromise.

If you can explain why the countdown exists — protecting the time of everyone in the room, keeping debugging from stretching indefinitely — you have shown the incident-handling judgment this question is truly designed to surface.

## Follow-up questions the interviewer may ask next
- [A customer VP is here specifically to see this part of the demo] Respond to that VP directly, start the recording immediately, and book a make-up demo: “I will run it live for you on Thursday — 15 minutes is enough, and I can make my calendar work.”
- [A skeptical engineer in the room says: and this is production-ready?] Validate first, then redirect: “You are right. Demo environments are inherently more failure-prone than production — no redundancy, and riding on hotel Wi‑Fi. Which makes this the perfect moment to show you how failures are handled in the real production environment.”
- [What exactly is in your backup kit?] Have a real list ready: the demo video recorded that morning, a document of screenshots, a local environment preloaded with data, a backup laptop or a personal hotspot.

### Common mistakes
1. Silent debugging for ten-plus minutes: the most common and most damaging mistake.
2. Blame-shifting: the Wi‑Fi, the customer's VPN, a colleague's commit. Even when the cause really is one of these, it tells people this is what you look like during a production incident.
3. No backup plan: showing up with only a live demo is not confidence — it is underpreparation, and that is how the panel will score it.
4. Apologizing over and over and letting the failure become the center of the meeting: one brief mention is enough — attempt the recovery, then return to the customer's business agenda.

> The 60-second limit is the crux of this question. Spell out the logic behind it yourself: the interviewer is not watching whether you can fix this bug, but whether you would burn the room's time grinding on a fix in a real production incident. Voluntarily capping yourself at 60 seconds and switching to the recorded demo is exactly the judgment they want to see.
