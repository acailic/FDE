<!-- en-source: docs/09-面试题/4.生产系统设计/11.为短视频信息流设计排序系统.md sha256:37a7b83d1ac9a8d0806aebf99ad09b97dd16bd41bf3c5071f50261d2180f503e -->
# Design a ranking system for a short-video “For You” feed
The whole product lives or dies on a feedback loop measured in seconds: each swipe is one labeled sample, and the next video's recommendation must adjust accordingly. The difficulty: explore the user's tastes thoroughly without trapping them in an information cocoon, and without pushing more and more low-quality content.

> One-line summary: score candidate videos with one multi-task model that predicts completion rate, rewatches, shares, and follows, while applying a negative penalty to quick skips; the system is driven by a near-real-time feedback loop in which each swipe influences the next recommendation request within seconds. Reserve a fixed exploration traffic quota to keep digging up the user's latent interests and avoid falling into an information cocoon; set content-compliance and diversity guardrails as well, so the model cannot amplify clickbait content for the sake of traffic.

### How to approach it
The defining trait of this system is the extremely fast feedback loop: a swipe from a few seconds ago is a labeled sample, and the next video pushed must reflect that signal. So this is both a modeling problem and an online learning and serving latency problem.
The core tension is **exploration vs. exploitation**: pure exploitation traps the user in a narrow interest cocoon where new tastes are never discovered; too much exploration makes the feed feel like a chaotic jumble.
First pin down the core north-star metric (it should be long-term retention, not single-session watch time), the latency ceiling per recommendation request, and content freshness requirements; then design in order: candidate retrieval, the multi-task ranking model, the feedback loop, and the compliance guardrail mechanisms.

---

### Strong reference answer
Use the classic two-stage architecture, customized for speed and freshness.
**Candidate retrieval**: on each request, recall a few thousand candidate videos from multiple pools:
- Two-tower collaborative filtering model (user and video Embeddings, served via ANN vector retrieval)
- New content pool (videos uploaded just a few minutes ago get a chance at exposure)
- Follow-graph retrieval
- Trending/viral content pool

**Ranking**: score these candidates with a more complex model and emit an ordered batch of videos; the client pre-caches the next few videos so scrolling stays smooth and stutter-free.

The ranking model is a multi-task architecture, and choosing the task targets is the single most important decision. Likes are a weak, biased signal (many heavy users never like anything); more reliable are implicit behavioral signals:
- Completion rate (share of the video watched, loop rewatches): the densest, truest signal — the content held on to the user
- Rewatch, share, follow after watching: high-value positive signals, strongly correlated with long-term value
- Quick skip (swipe past within 2 seconds): an explicit negative; treating it merely as “no positive feedback” throws away a huge amount of usable signal
- “Not interested” / report: strong negative, and at the same time a content-compliance signal

![Generated diagram](../../../../docs/09-面试题/4.生产系统设计/生成图片.png)

On a model with a shared backbone, each behavior gets its own prediction head; the final score merges them with tuned weights, for example with the formula:
$$\boldsymbol{score = w_1*P(completion)+w_2*P(share)+w_3*P(follow)-w_4*P(quick skip)}$$
These weights are not mere modeling details; they are product decisions that must be tuned through A/B testing — the weights define how we value one share versus one completed view.

> Flowchart as Mermaid:
```mermaid
flowchart LR
    A[Feed request / session] --> B{Candidate retrieval}
    B -->|two-tower ANN, new content pool, follows, trending| C[~2k candidate videos]
    C --> D[Multi-task ranking model]
    D --> E[Exploration quota slots]
    E --> F[Compliance/diversity filters]
    F --> G[Client pre-caches upcoming videos]
    G --> H[Completions, rewatches, shares, follows, skips]
    H --> I[Near-real-time feedback loop]
    I --> A
```

Label engineering needs careful polishing: watch time can be “faked”. A long play might mean “the content was gripping”, or it might mean “I couldn't follow it and kept re-reading the subtitles”; and total watch time is inherently biased toward long videos. So use **completion rate (normalized by video length)** and fuse multiple signals rather than relying on watch time alone.
Position bias matters just as much: the video at the very top is naturally more likely to be watched to the end, regardless of content quality. Training must record the display position and debias it, or the model only ever learns “videos placed at the front perform well”.

**Exploration traffic is a hard requirement, not an option**. Purely “exploit-only” ranking just maximizes engagement inside known tastes, never pushes a brand-new category, and the feed grows stale — the root of a slow product death.
Reserve an explicit exploration quota (roughly 5–15% of impression slots), allocated across content clusters and new creators with contextual bandits / Thompson sampling.
This mechanism doubles as the cold-start capability:
- New users: explore broadly until a single session surfaces the user's preferences
- New videos: give every uploaded video a controlled initial exposure budget; great content can take off from there, and the model can learn that video's Embedding from real interactions

The labeled-sample density of the short-video setting is on a completely different order of magnitude from other recommenders — a quick back-of-envelope calculation:
assume a 30-minute session, an average video of 20 seconds, roughly 90 videos in total, each producing a [completed / skipped] label. One session yields about 90 labels; e-commerce might see only 2 clicks per session, and a movie site maybe 1 rating.
With 100M daily active users, that approaches 9 billion brand-new labels per day (illustrative example only, not an industry benchmark).
It is exactly this extreme sample density that makes near-online learning feasible here: a new user can be effectively ranked within one session (around minute 30); quick-skip samples make up the overwhelming majority of labels and must absolutely not be discarded.

The feedback loop is the skeleton of this system. Every completion or skip must update the user's recent-interaction features within seconds, ideally updating the model too, relying on streaming features and frequently refreshed (near-online) model updates rather than nightly batch training alone. That is why after two or three swipes, the feed already feels like it “gets you”.
Latency must be strictly controlled: ANN retrieval keeps candidate recall in the few-millisecond range; ranking a few thousand candidates stays in the tens of milliseconds; the client pre-caches videos so users never wait on a network round trip with every swipe. Target server-side P99 latency for a ranking batch at around 100 ms.

The compliance and diversity guardrail layer sits after ranking; omitting it is the root of the system blowing up in public.
Without constraints, the optimizer will discover that controversial content, clickbait, and borderline content earn engagement more easily. So you need a classifier layer that downranks and filters violating, misleading, and low-quality content up front, plus creator and topic diversity caps (never push 5 videos in a row from the same creator or on the same topic), anti-cocoon constraints, and forced topical diversity injection.
These are all explicit hard constraints the model will never learn on its own; engagement gains and content compliance inherently conflict, and this trade-off must be defined by the business side.

**Online evaluation is the final gate**: offline metrics look at NDCG and per-user AUC, but they only measure fit against historically biased logs. The real test is the A/B experiment:
the primary metric is **long-term retention (7-day, 30-day active)**, not single-session watch time; set guardrail metrics alongside: violative content exposure volume, creator diversity, “not interested”/complaint rate, latency.

| Metric | Why it looks attractive | Why it misleads you | Role |
| ---- | ---- | ---- | ---- |
| Single-session watch time | Dense samples, metric moves fast | Rewards “binge once then churn” content and clickbait | Short-term diagnostic, not the final goal |
| Completion rate | True signal of individual video quality | Ignores content diversity and long-term impact | Core ranking label |
| 30-day retention | Represents real business value | Feedback is very slow; takes weeks to get results | Core primary A/B metric |
| Violative content exposure | Catches spam content being amplified | Requires reliable content classifiers | Launch-blocking guardrail metric |

### Follow-up questions interviewers commonly ask next
- ✅ “Watch time went up in the A/B test, but 30-day retention dropped — why?”
The model is optimizing a short-term proxy metric, amplifying clickbait content or pushing users into a narrow cocoon; users binge, then quickly burn out and churn. That is why retention is the primary metric and watch time is diagnostic only; the fix is tightening the compliance weights, raising the exploration traffic share, and re-running the experiment.
- ✅ “How do you keep the feed from becoming an information cocoon?”
Rely on the exploration quota + topic diversity caps; without dedicated exploration slots, exploit-only ranking will inevitably keep narrowing the recommendation range. Monitor **per-user topic entropy** as a guardrail metric.
- ✅ “How does a brand-new video get its first viewers?”
New content pool + exploration quota, giving every uploaded video a controlled initial exposure; from the completion/skip data of that small traffic sample, the video's Embedding is learned within a few hours, after which collaborative filtering can distribute it.

### Common pitfalls
1. Treating total watch time or session length as the success objective — rewards clickbait, users binge and then burn out and churn, retention collapses
2. Relying on likes during training while ignoring completion rate and skips, the denser and truer signals
3. Treating skips as missing data instead of explicit negatives, wasting the vast majority of labels
4. Ignoring position bias, so the model only learns “videos placed at the front are more likely to be watched”
5. No exploration quota, so the feed grows stale, the cocoon hardens, and new content can hardly get exposure
6. Launching without the compliance guardrail layer — the optimizer automatically discovers that controversial, borderline content raises engagement more easily

### Key takeaways
- Label signals: completion rate, rewatches, shares, follows, with quick skips penalized; likes are a weak signal and watch time is easily gamed
- Exploration traffic is a hard quota (5–15%, bandit policies) that simultaneously covers new-user and new-video cold start
- The feedback loop is near real time: each swipe influences the next recommendation within seconds, with client pre-caching hiding the latency
- A/B experiments use 30-day retention as the primary metric; compliance and diversity are hard launch guardrails, and engagement gains inherently conflict with compliance

---


The key point for a senior candidate: seize the **exploration vs. exploitation** tension and treat [completed plays / quick skips] as the real labels instead of likes. The strong solution builds a multi-task ranking model (completion, rewatch, share, follow, skip penalty), builds a low-latency near-real-time feedback loop, and adds compliance and diversity guardrails to stop the model from amplifying clickbait or sealing users inside a cocoon.
Interviewers use “watch time up, retention down” to test whether the candidate understands the classic failure modes of gaming short-term metrics and burning users out.


“Watch time up but retention down” in one sentence is almost this entire interview question in miniature. The trap: per-video completion rate and session watch time are true signals of individual content, but aggregated they still amplify clickbait and burn users out, so retention must be the primary A/B metric while watch time is used only to aid diagnosis. The senior move is to make **per-user topic entropy** a guardrail metric — a narrowing cocoon is the leading indicator of a retention drop, while the retention metric itself takes weeks to read.
