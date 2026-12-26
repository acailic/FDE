<!-- en-source: docs/09-面试题/4.生产系统设计/8.图像识别系统设计.md sha256:14c2ca69eeae63d1d8aa38a01ad5d2989c7a8aa63328f562d25a6d34d0672186 -->
# Designing a large-scale landmark/image recognition system
One-line summary: treat this problem as **open-set embedding retrieval**, not a classification task: train an image encoder with metric-learning losses, store reference-image Embeddings in an approximate nearest neighbor (ANN) index; to identify a query image, match nearest neighbors and use calibrated similarity thresholds, returning “unknown” when nothing matches instead of forcing a guess. Applying Softmax classification directly over millions of long-tailed, constantly growing classes is the wrong approach.


---
## How to approach it
First break out of the default framing: “recognize landmarks” sounds like a classification task, but the landmark catalog runs to millions of entries, grows every day, and is extremely long-tailed (the Eiffel Tower has millions of samples; a village church has 3); meanwhile the user's camera may capture trees, passersby, or landmarks not in the catalog. A fixed Softmax classifier cannot fit this scenario.
So define the essence of the problem first: **retrieval over learned Embeddings + open-set rejection (the ability to say “I don't know”)**.
Next pin down scale and product shape: total number of landmarks; an on-device approach (Apple style, privacy first) or a server-side approach (Google Lens); whether “cannot identify” is an acceptable outcome (it must be). Then decompose in order: encoder & loss function, index, thresholds, annotation, evaluation.

## Strong reference answer
Train an image encoder (a ViT or a high-performance CNN backbone) that maps images to normalized Embedding vectors; train it with **metric learning / contrastive losses** (ArcFace, triplet loss, SimCLR-style objectives) so that different photos of the same landmark have vectors close together and different landmarks far apart.
Build a reference vector index over known landmarks: each landmark stores several canonical reference photos covering different angles, seasons, and day/night scenes.
Query phase: encode the image to identify into a vector, search the index with approximate nearest neighbor retrieval (ANN, HNSW / IVF-PQ, via the FAISS or ScaNN frameworks); judge by the best match's similarity: above threshold, return the landmark name; below threshold, return **unknown**.

The core reason retrieval beats classification: adding a landmark only requires inserting vectors into the index, **no model retraining**; a long-tail landmark works with just a few reference photos, while the classification approach needs hundreds to thousands of training images per class.

```mermaid
flowchart LR
    A[Query image] --> B[Image encoder<br/>ViT / CNN]
    B --> C[L2-normalized Embedding vector]
    D[Reference photo set per landmark] --> E[Offline encoder]
    E --> F[ANN index<br/>HNSW / IVF-PQ]
    C --> F
    F --> G{"Top1 similarity > threshold?<br/>(optionally add a Top1-Top2 gap check)"}
    G -- Yes --> H[Return landmark + confidence]
    G -- No --> I["Return “unknown”"]
```

## Open-set thresholds (most easily overlooked by candidates; they decide product trust)
**Better to say “I don't know” honestly than to give a confident wrong answer** (identifying a shopping street as the Taj Mahal severely destroys user trust).
Calibrate thresholds on an independent validation set, and the validation set must contain negatives: non-landmark photos, and landmark photos deliberately left out of the index, so the model learns which samples belong to the “unknown region”.
Beyond Top1 similarity, it is best to add a **Top1-Top2 gap check**: if one image is similarly similar to 10 landmarks, judge it as ambiguous and uncertain rather than forcing an answer.
Thresholds can be tuned per business scenario: a travel-info feature tolerates more error and can be looser; automatic album tagging should be more conservative and return “unknown” more readily.

## Annotation and data (the dullest part but the most critical)
Data sources:
1. Human-curated reference photo sets (Wikimedia Commons, geotagged Wikipedia images)
2. GPS metadata from user photos (a strong signal, but very noisy: a photo taken near the Colosseum is not necessarily a photo of the Colosseum)
3. Human-verified annotation for head, popular landmarks

The long tail is the hard part: the vast majority of landmarks cannot be manually annotated. Rely on GPS clustering of photos + weakly supervised training; accept that long-tail landmarks will have lower precision than head popular landmarks.
Model bias must be stated explicitly: training data skews Western and toward viral popular check-in spots; in regions with little photographed material, the model systematically underperforms. When reporting recall, **break it down by region and landmark popularity — you cannot report only overall metrics**.

## Approach comparison: closed-set classifier vs Embedding+ANN retrieval
| Dimension | Closed-set classifier (N-class Softmax) | Embedding + ANN retrieval |
| ---- | ---- | ---- |
|Adding a landmark|Retrain / add a classification head|Insert vectors into the index directly, no retraining|
|Long-tail scenarios (few images)|Classes are undertrained, poor results|A few reference photos are enough to work|
|Unknown/non-landmark images|Forced to output a class — guaranteed to guess wrong at some point|Threshold control, returns “unknown”|
|Scaling to millions of landmarks|Output layer parameter count explodes|ANN retrieval is sublinear and can support it|

### Hybrid architecture (on-device + server, with the math)
- Server-side sizing: 10 million landmarks × 20 reference photos per landmark × 512-dim float16 vectors
$10M × 20 × 512 × 2 bytes ≈ 205GB$ of raw vectors — suitable for a server-side ANN cluster, impossible to put on a phone.
- On-device sizing: top 50k popular landmarks × 5 reference photos per landmark × 128-dim int8 vectors, 32MB in total, smaller than most camera apps occupy; the vast majority of user queries are popular landmarks (the query distribution matches the long-tailed landmark distribution).

This number is the core of the architecture: the phone handles popular landmarks quickly within a 32MB local index, private and low latency; when the local side cannot identify, it fires a network request and calls the server-side 205GB full index for long-tail samples.

### On-device vs server-side trade-off (not a default either/or)
- **On-device (Apple's approach)**: extremely low latency, photos never upload, privacy protected; the downside is that phone storage is limited, so only a compressed encoder + small index fit, covering only popular landmarks, with long-tail recognition handed to the backend.
- **Server-side (Google Lens)**: can carry the full million-scale index and larger models; the downside is network round trips and uploading photos to servers.

✅ Best answer: **hybrid architecture**
On-device carries a small model + head-landmark index for fast decisions and low latency, while doing a first-pass triage: judge whether this image is even a landmark; ambiguous samples and long-tail samples are then sent back to the server index for retrieval.
Latency targets: interactive recognition requires end-to-end <300ms; on-device inference is only tens of milliseconds; the server path's cost is mostly network round trip + ANN retrieval (a few ms to ~15ms per query with a good index).

## Evaluation plan
### Offline evaluation (retrieval metrics)
Compute Precision@1, Recall@k on a labeled query set; **report head, long-tail and different regions separately**.
The most important open-set metrics: the false accept rate on a negative set (the probability of confidently identifying a non-landmark as some landmark), traded off against coverage (the share of real landmarks successfully identified). Plot the “precision-coverage curve” and choose thresholds from the curve.

### Online A/B experiments
Watch click-through rate and the user correction rate (manually editing/rejecting recognition results); set hard launch-breaker rules: a rise in confidently wrong reports, a drop in long-tail recall, and latency regressions all block the release.

### Data feedback loop
User confirmations and corrections become new annotations and new reference photos, of extremely high value for long-tail landmarks; samples users dislike are used to iterate the next round of model training.

## Interviewers' frequent follow-ups
1. **How do you implement “I don't know”?**
Calibrate the similarity threshold on an independent set containing non-landmarks and held-out landmark samples; add a Top1-Top2 gap check to identify ambiguous samples; tune the threshold to the business's tolerance for wrong guesses.
2. **Millions of classes — you cannot retrain the model for every new landmark?**
This is exactly the advantage of the retrieval approach: adding a landmark only requires inserting into the index; the encoder learns general visual similarity, not a fixed class list.
3. **On-device or server-side?**
Hybrid: head popular landmarks on-device, balancing latency and privacy; long-tail and ambiguous queries go back to the server. Quantify with index size and network round-trip cost.
4. **Where is the model biased?**
It favors Western popular tourist landmarks; recall must be reported by region and by popularity, with targeted data supplementation for long-tail regions — overall metrics hide the regional performance gaps.

## Common wrong answers
- Defining it directly as: train a CNN to classify N landmarks, no retrieval. Cannot scale, retraining on every new landmark, poor long tail.
- Not handling open-set recognition: every image is forced to output a landmark, confidently misidentifying unrelated objects.
- Reporting only overall accuracy, hiding terrible long-tail and regional performance.
- Ignoring on-device hardware constraints, assuming every request goes to the server index.
- Treating GPS tags directly as ground truth, ignoring GPS noise.
- No user feedback loop, wasting user corrections as low-cost long-tail annotation.

## Key takeaways
1. The essence of the problem: **open-set Embedding retrieval, not closed-set classification**. Metric-learning encoder + ANN index; adding new and long-tail landmarks requires only index inserts and a few reference photos, no retraining.
2. Calibrated similarity thresholds (paired with a Top1/Top2 gap check) and support for returning “unknown” are the core of product trust; the calibration dataset must contain negatives and landmarks held out of the index.
3. Choose on-device/server-side deliberately; the mainstream answer is a hybrid architecture: head popular landmarks recognized on-device, low latency + privacy; the long tail handed to the server.
4. Evaluate with retrieval metrics (Precision@1, Recall@k) + open-set false accept rate; split metrics head/long-tail and by region; recycle user correction feedback as long-tail annotation.


The senior bar: recognizing that this is **open-set retrieval, not closed-set classification**. The landmark catalog is at million scale, constantly growing, long-tailed, and users will photograph out-of-catalog objects — you cannot assign a Softmax class to every landmark. Strong candidates use an Embedding model + ANN index + calibrated thresholds that can return unknown.
Interviewers dig into the on-device vs server-side trade-off (latency, privacy vs index capacity) and the long-tail annotation plan.
Failing answer: only saying “train a CNN to classify N landmarks”, with no retrieval and no open-set rejection logic, loses points immediately.


The trust-deciding detail is how the “unknown threshold” is calibrated, and most candidates get the calibration set wrong: the validation set must include negatives and landmarks not in the index; otherwise the threshold has never seen the samples it needs to reject.
The Top1-minus-Top2 gap check is a low-cost optimization that fixes the problem of “the image is about equally similar to a pile of landmarks, yet the threshold forces an output”.
