<!-- en-source: docs/06-行业案例/08-John-Deere-Blue-River.md sha256:198d3b96102d60fc76e08e17d7a93d7f43e88a50e5273ed91ce36d3999673f74 -->
# John Deere & Blue River: See & Spray — computer vision and precision agriculture in the field

> Original source: The Forward Deployed — https://www.theforwarddeployed.io/. This note is a complete translation and adaptation of the John Deere & Blue River case from its "Real Deployments" section; company and product names are kept in English.

Real and sourced, with two honest disclaimers up front. First, this is not an OpenAI engagement, and it is not a forward-deployed vendor project. See & Spray is John Deere's own technology, built by Blue River Technology, which Deere acquired in 2017. Second, it is not an FDE staffing model; it is included here because it is a clear, public example of the hardest thing this job demands: production AI on messy data, in real time, against the physical world — where one wrong answer is a real event. Wherever the public record falls short, this page stays at a high level.

## Concepts covered in this case

Cost and latency (real-time edge inference) · Evaluations (measuring correctness on real fields) · Observability (knowing it still works out in the wild) · Deployment (production on uncontrollable data). Brush up as needed.

## Customer background

Traditional broadcast spraying treats an entire field to kill some of the weeds in it, so most of the herbicide lands on bare soil or on the crop. See & Spray mounts cameras and onboard processors on the spray boom; computer vision separates crop from weed in real time and fires individual nozzles only at weeds. In 2025, John Deere reported that the system had run across more than 5 million acres, cut non-residual herbicide use by nearly 50% on average, and saved almost 31 million gallons of herbicide mix. Independent field trials at the University of Arkansas showed reductions in a similar range compared with broadcast spraying.

## The core tension

Every case revolves around one thing. Here, it is real-time correctness at the edge, on data the lab has never seen.

The model gets no cloud and no second chance, only milliseconds to decide. The machine travels at up to 15 mph and scans more than 2500 square feet per second, completing the classification and firing the nozzles before each plant passes. A demo that runs on clean images in the office is worthless; the system has to stay correct on particular weeds, at speed, in dust, glare and rain, in a field it has never seen. John Deere characterized 2025 as a season of "elevated weed pressure and frequent rainfall," and it still delivered a reduction of roughly 50%.

## Before Reading On

Before reading on: you have a weed/crop classifier scoring highly on a test set you labeled yourself. Name why it could still fail in a customer's field — model architecture is not the answer.

The reason is distribution shift: your test set is clean daytime imagery from a handful of farms, while fields bring different lighting, a weed you never labeled, mud on the lens, a crop growth stage you never sampled. The model's ceiling depends on how well your evaluation data matches the messy reality it will actually run in.

## How the FDE-relevant work maps

Public material describes the outcomes and the constraints, and Blue River's own engineers have publicly documented core parts of the vision stack, even though the full production pipeline remains confidential. The shape of this work is the shape this site teaches throughout.

- The data problem is the product. A classifier is easy; a classifier that holds up across regions, weeds, crops, lighting and weather is where the years of work go. That is evaluation discipline at industrial scale. The gap between demo and field is closed by continually expanding what you measure.
- Constraints drive the architecture. Real-time with no cloud forces inference onto the machine's edge, and this cost-and-latency constraint is so hard it dictates the entire design. You cannot make a round trip to a server; the model must run where the nozzles are.
- A mistake is a real event. Spray the crop and you damage it; miss a weed and the field suffers. There is no soft failure like "confidently saying the wrong thing" here. Failure is physical, which raises the bar on continuously knowing it still works.

## The documented tech stack

For such a proprietary system, the vision stack is unusually well documented in public, because Blue River's own director of computer vision and machine learning, Chris Padwick, wrote it up in 2020. The classifier is a convolutional neural network (CNN) trained in PyTorch that segments every frame pixel by pixel, labeling "crop vs weed" rather than judging the whole frame — and it is that per-pixel map that lets the spray boom aim individual nozzles at individual plants. The model runs on the machine, on an NVIDIA Jetson AGX Xavier embedded in the sprayer; NVIDIA's own account describes those onboard modules making real-time weed/crop calls on frames from the machine's cameras, because a moving sprayer has no server to call and only milliseconds to decide. That write-up dates from 2020, so today's fleet likely runs newer chips and newer models; what persists is the shape — a CNN classifying pixel by pixel in real time at the edge.

## Bad / Good / Great: "your classifier works in tests — how do you know it works in the field too?"

**Bad** — "It scores highly on our test set, so it's ready." A benchmark number with no connection to the field's distribution. This is the answer of someone who has never watched a model face reality. The test set is clean; the field is not.

**Good** — "Before launch, we would test on data from a few real farms first." A genuine step toward field validation, sampling actual conditions. The gap: it is a one-time check that says nothing about the conditions and weeds you never sampled, nor about how you catch failures once it runs at scale.

**Great** — "The field is a distribution unlike any test set, so this job is continually expanding what I evaluate — new regions, weeds, crops, lighting, weather — and measuring on ugly cases, not clean ones. I would add observability to the machine to surface where it is uncertain or wrong, and feed those cases back into training; I would treat robustness on messy real inputs as the metric, ranked above benchmark accuracy." You located the problem in the data distribution and turned evaluation into a standing, ever-expanding process — which is exactly why this work takes years.

## Deeper

The headline reduction number is company-reported (John Deere's own newsroom); the figures cited elsewhere often come from specific research trials, which are not the same as Deere's fleet-wide claim. The University of Arkansas trials reported a 43%–59% reduction versus broadcast spraying, so attribute every number to its source and conditions. In an interview, citing a company-reported number and saying so plainly is far better than presenting it as audited fact.

## Transferable patterns

When AI meets the physical world in real time, the real achievement is robustness on messy real inputs, not accuracy on clean benchmarks. Getting there means making evaluation a continuously expanding process aimed at ugly cases. The model is the easy part; the gap between demo and field is closed by data and evaluation discipline. Bring this into any system design round that involves real-world perception: answer first with "how do we measure correctness on the distribution we will actually face" and "how do we catch the cases we never anticipated."

---

## Quick-use interview card (added by this knowledge base)

| Follow-up question | What you should answer first |
|------|----------|
| Which model would you pick? | Latency / edge hardware / field distribution first, architecture second |
| How much accuracy is enough? | Ask the business cost of a missed spray vs a wrong spray; keep expanding the ugly-case set |
| How is this different from lab CV? | Dust, lighting, speed; the onboard inference constraint |
| How do you cite the numbers? | With dates and sources; separate company announcements from independent trials |

**One transferable line:** demo distribution ≠ field distribution; evaluation has to grow alongside the ugly cases.

## Sources and further reading

- John Deere: See & Spray covered more than 5 million acres in 2025. First-party company announcement: nearly 50% reduction, about 31 million gallons saved, 5 million+ acres. Note: deere.com may block automated scraping; these figures are republished in the news link below.
- High Plains Journal's republication of Deere's announcement. The same figures and technical details (15 mph, 2500 square feet per second).
- University of Arkansas — See & Spray research. Independent field-trial herbicide reduction figures.
- Chris Padwick — "AI for AG: Production machine learning for agriculture." Blue River's CV/ML director on the PyTorch CNN, per-pixel segmentation and onboard NVIDIA Jetson AGX Xavier inference, corroborated by NVIDIA's 2019 account.

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| The Forward Deployed | https://www.theforwarddeployed.io/ | Full translation and adaptation |
