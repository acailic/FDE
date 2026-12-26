<!-- en-source: docs/09-面试题/4.生产系统设计/2.设计音乐推荐流.md sha256:0080fe21edcbb07d772f61264ba8c54ec6ed81d683e3823128d9c6c8cbac4d66 -->
# Design a music recommendation system (Spotify-style)
A track runs 3 minutes, a listening session lasts 1 hour, and a new song has 0 plays on its launch day. The core of this interview is how to fuse collaborative filtering with audio content Embeddings, solve two-sided cold start, and treat "skipping" as strong negative feedback.

---
## 02 Design a music recommendation system (Spotify-style)

> In one line (TL;DR): fuse collaborative filtering (matrix factorization over the play matrix, learning user/track Embeddings) with content Embeddings extracted from audio and metadata, so that new tracks and new users are not "invisible" in the system; recall the candidate set with approximate nearest neighbor retrieval (ANN) over these Embeddings; then rerank with session and sequence context; treat early skips as strong negatives; and use a contextual multi-armed bandit for exploration, so the recommendation pool does not end up containing nothing but the top 1% of hit songs.

## How to approach it
First be clear about how music recommendation differs from generic feed recommendation:

Music is consumed sequentially within a session; the same track can be played over and over (replaying is positive behavior, not content fatigue); feedback is almost entirely implicit; **skipping within the first 5 seconds is very strong negative feedback, while listening to the end is a mild positive**.

Then name the core difficulty: **two-sided cold start**. Pure collaborative filtering fails completely when a new user signs up or a new artist uploads a song.
Also confirm the business scenario: is it a curated playlist, radio/autoplay, or a home-page recommendation shelf? The weights of sequence dependency and exploration diversity differ completely across scenarios.
You need to cover: the Embedding fusion design, sample label definitions, session modeling, cold-start strategy, and the exploration mechanism.

## A high-quality interview answer

The core is a **dual-signal Embedding space**.

Collaborative filtering captures the correlation structure of user taste: factorize the user-track play matrix (implicit-feedback weighted ALS, or a two-tower model) so that tracks which similar users often listen to together sit close in vector space, even if those tracks share nothing acoustically. For established users with behavior and established tracks with play data, collaborative filtering is the strongest-performing signal.

But collaborative filtering fails completely on zero-play content, so we additionally bring in **content Embeddings**:

Train a model on raw audio (a CNN or Transformer over spectrograms, outputting vectors that represent tempo, timbre, energy, vocals-vs-instrumental and similar attributes), add metadata (artist, genre, release date, language), and, if available, review text and official editorial tags.

There are two ways to fuse the two kinds of Embeddings: concatenate them and feed them into the reranking model; or keep them separate as two retrieval sources, with the reranking model merging the two candidate sets at the end.

```mermaid
flowchart LR
    A[Play/skip/favorite logs] --> B[Collaborative-filtering Embeddings<br/>ALS / two-tower model]
    C[Raw audio + metadata] --> D[Audio/content Embeddings]
    B --> E[ANN index<br/>track vector store]
    D --> E
    F[Session context: last N tracks, time, device] --> G[Sequence reranker]
    E --> G
    H[Contextual bandit model (exploration)] --> G
    G --> I[Play queue / playlist]
    I --> J[User]
    J --> K[Feedback: plays, skip within 5s, favorites, loop plays]
    K --> A
    K --> C
```

### Label definitions (implicit feedback, weights must be distinguished)
Priority order of the feedback signals:
Favorite/add to playlist > full play (or listen > 30s) > repeat loop plays (positive — repeats must not be suppressed the way they are in feeds) > late skip (weak negative)
**A skip within the first 5–10s = a strong negative**; tracks that were never exposed are unlabeled samples and **must not be treated as negatives**.
Samples are typically weighted by listen fraction: a track listened to 90% of the way through outweighs a sample that was listened to only 35%.
As in every recommender, the retrieval stage samples unexposed tracks as easy negatives, but **never treat them as content the user explicitly dislikes**.

### Session and sequence context: the dividing line between music recommendation and feed ranking
A good play queue depends heavily on what played just before: you will not jump from a calm piano piece straight into thrash metal.
The reranking model therefore takes features such as the most recent N tracks of the session, time of day, and device; a sequence model (a session-based Transformer or GRU) predicts the next fitting track from the entire listening trajectory, instead of relying only on the user's static taste vector. This is exactly the key to why radio and autoplay sound coherent and smooth.

### Cold start (the question the interviewer really focuses on: two-sided cold start)
| Cold-start case | Why collaborative filtering fails | Production answer |
| ---- | ---- | ---- |
| New user (no play history at all) | Has no corresponding user row in the play matrix | Onboarding seed-artist selection, demographic/contextual priors, popular-content fallback; collect behavior quickly over the first few sessions to complete personalization |
| New track (0 plays) | Has no corresponding track column in the play matrix | Use audio/content Embeddings to place it next to acoustically similar songs in vector space; assign a small exploration traffic budget to capture the first play feedback |
| New artist | No behavioral signal for their work at all | Rely on content Embeddings + official editorial/genre tags; the bandit model grants a fixed exploration impression quota, so the music has a chance to be heard |

The new-artist case is the most hardcore test.
With collaborative filtering alone, a zero-play song stays invisible forever, forming a rich-get-richer (Matthew effect) vicious cycle.
Content Embeddings solve "how to represent this new song", while an **explicit exploration traffic quota** guarantees it gets exposure.

We implement exploration with a **contextual multi-armed bandit** (Thompson sampling and ε-greedy both work): set aside a small share of impression slots and give them to high-uncertainty content, to learn its real user feedback instead of forever serving only the current best.
Without an exploration module, the system eventually converges on the hit catalog and never uncovers promising new songs.

You can quote concrete numbers so the bandit scheme is not just an empty buzzword:
assume the platform serves 100M plays per day and sets aside 1% as exploration traffic: that is 1M exploration plays per day.
If about 50K new songs arrive each day, each new song gets roughly 20 plays on average (this figure is for illustration only, not a production baseline). That scale is enough to obtain a first, noisy reading of skip-rate data.
The bandit's job is to reallocate traffic dynamically: tracks whose first play feedback is good earn more exposure; tracks skipped at high frequency within the first 5 seconds stop consuming the exploration budget.

Two design points here:
1. The exploration budget is a real business cost: 1% of plays, deliberately given up from the current best recommendation. You need to explain to the business that this is the price that must be paid to keep the catalog alive two years from now.
2. Traffic must not be spread evenly — that is a waste of resources. The core of the bandit is **allocating traffic by uncertainty**: content already confirmed unpopular after a small number of plays is retired from the exploration pool in time.

### Evaluation
The evaluation approach is broadly the same as feed recommendation, but adapted to music-specific metrics.
Offline metrics: compute Recall@k and NDCG on held-out real play data, and check the calibration of predicted play probabilities.
Online A/B experiment metrics: look first at user-satisfaction signals rather than raw play counts: skip rate (lower is better), session length, favorite rate; plus long-term metrics: user retention and discovery metrics (did the user hear artists they had never heard before).
Also set catalog coverage and diversity metrics as guardrail constraints: the model can lift play counts in the short term (pushing only proven hits), but will exhaust the long tail in the long run, and only metrics can police that.

> To summarize and close: this recommender is not a single model. Collaborative filtering learns the taste of known users and tracks; content Embeddings handle unknown cold-start content; sequence context keeps the listening queue coherent; and the bandit exploration mechanism keeps the system learning instead of endlessly re-serving the same content.

## Follow-up questions interviewers commonly ask
- [Question] A brand-new artist joined today — how can their songs get plays?
> Answer: The audio content Embedding gives this zero-play song a retrievable vector, and the exploration quota (the bandit) allocates exposure and collects real user feedback. Pure collaborative filtering would leave it invisible forever.

- [Question] How do you keep recommendations fresh without jarring style jumps that break the experience?
> Answer: A sequence-aware reranker maintains the coherence of the play queue; music legitimately allows repeat plays (unlike a news feed); diversity and novelty constraints plus the exploration module prevent cycling over the same 20 songs forever.

- [Question] With only implicit feedback, how do you trust the "skip" behavior?
> Answer: Early skips within 5–10s are strong negatives; skips in the second half of a track are weak negatives; listening to the end and looping are positive; weight samples by listen fraction; never label unexposed tracks as negatives.

## Common mistakes
1. Presenting collaborative filtering as the entire solution, with no idea at all for handling new users or zero-play new songs;
2. Suppressing loop replays as content fatigue — that logic suits a news feed and is wrong for music;
3. Ignoring session order, so the playlist's genre and mood lurch wildly;
4. Treating every track without plays as a negative sample, burying the long-tail content for good;
5. Not considering an exploration mechanism at all, so the model mines only the top hits and locks in a rich-get-richer loop — a hard flaw the interviewer will spot at a glance.

## Key takeaways
- Fuse collaborative-filtering Embeddings (established users/tracks) + audio content Embeddings (cold-start content), with both paths recalled through ANN retrieval;
- Cold start is two-sided: content Embeddings place new songs, new users rely on onboarding preferences + prior information, and the bandit model gives new artists exposure;
- Distinguish implicit feedback by strength and priority: favorite > full play > loop play > weak skip; early fast skips are strong negatives, and unexposed ≠ negative;
- Model the session sequence to keep the play queue smooth; evaluate online on skip rate, favorites, retention, and new-song discovery rather than raw play counts.

---

> What is being tested here is whether you can genuinely handle the **two-sided cold start** problem: collaborative filtering alone cannot place a vector for a new user with no behavior history or a new song with zero plays. Strong candidates choose to use content/audio embedding vectors paired with a contextual bandit for exploration, instead of papering over it with a breezy "we fall back to the popularity chart".
> They also judge skips within the first few seconds as strong negative feedback and fold session and sequence context into the modeling.
> The interviewer will throw out this follow-up: **"A brand-new artist uploaded work today — how does this song get plays?"** to separate two kinds of candidates: those who have actually built this system in production, and those who have only read matrix factorization theory.



What the interviewer really wants to hear underneath the "how does a new artist get plays" question: **content Embeddings alone are not enough**.
The audio Embedding does make a zero-play song retrievable, but without a dedicated, reserved exploration budget it still never gets exposure, stays at 0 plays forever, and falls into the Matthew effect loop.

The two modules are inseparable: content Embeddings solve "how to represent this song", and the bandit is responsible for getting it real user feedback.
If you answer only one half, the interviewer will conclude you have read the matrix factorization theory but never launched a real recommender system.
