<!-- en-source: docs/06-行业案例/09-Airbus-Palantir.md sha256:4489bfb2a482a298948f2b8bfbbd5ce8f2d32b7a088b1759d8dd6cc42654a607 -->
# Airbus × Palantir: operational data integration at industrial scale

> Original source: The Forward Deployed — https://www.theforwarddeployed.io/. This note is a complete translation and adaptation of the Airbus × Palantir case from its "Real Deployments" section; company and product names are kept in English.

Real and sourced. Of the three cases, this is the closest to a genuine forward-deployed engagement: Palantir worked with Airbus around the Skywise platform for years. One honest word first. The public material describes years of collaboration — Foundry entered A350 production in late 2015 and extended to Skywise in 2017 — but it never uses the title "forward-deployed engineer" and never details the staffing model. What we describe is the pattern: a vendor working deep inside a customer's operations for years, without inflating the label. Public detail on internal engineering process is scarce, so this page stays at a high level and cites only outcomes and constraints.

## Concepts covered in this case

Security, compliance and data (regulated, multi-party aviation data) · Deployment (integration at industrial scale) · Driving adoption (competitors sharing one platform) · Observability. Brush up as needed.

## Customer background

Skywise is an open aviation data platform Airbus launched in 2017 on Palantir Foundry, unifying in-flight, engineering, operations and maintenance data for predictive maintenance and fleet health management. Airbus has reported nearly 12,000 connected aircraft; Palantir traces the collaboration back to late 2015, during the A350 production ramp-up.

## Two dates — keep them straight

The Skywise platform went live in 2017. There is also this: in April 2026, Airbus merged its Navblue and digital services businesses into a company also named Skywise. That is a corporate-level rebranding, a different thing from the platform launch. Do not conflate the two.

## The core tension

Every case revolves around one thing. Here, it is pulling heterogeneous, multi-party data into one platform that competitors trust enough to share data on.

Predictive maintenance and fleet health are the visible products. The hard part underneath is the data. Skywise has to unify data from the manufacturer (Airbus), from many airlines and from suppliers, across domains such as in-flight, engineering and maintenance, each with its own formats and systems. And it asks competing airlines to put operational data on a shared platform. That is only possible when data governance and isolation are credible enough that an airline believes its data will not leak to a competitor. A team that treats this as "build an ML model for maintenance" skips exactly everything that makes it hard.

## Before Reading On

Before reading on: an airline executive asks you why they should put their operational data on a platform a competitor also uses. If your answer is about the quality of the analytics, what did you miss?

What you missed: until the data trust question is answered, the analytics are worthless to them — where is my data stored, who can see it, and can you prove competitors cannot. In a multi-party platform, governance and isolation are the precondition for anyone joining — the security and compliance lesson, at platform scale.

## How the FDE-relevant work maps

The public record confirms a years-long collaboration deep inside the customer, but it discloses no internal engineering, so this page stays at a high level. The shape is still the forward-deployed pattern this site teaches throughout.

- The integration is the engagement. Embedding a team at the customer and unifying messy heterogeneous industrial data into one platform is the core Palantir forward-deployed move: years deep in the customer's systems, running on the customer's infrastructure. This is discovery, scoping and handoff at industrial scale.
- Trust is the adoption gate. Getting many airlines — some of them rivals — onto one platform is an adoption problem, solved by data governance. It is the same tension as in the Morgan Stanley case, "a good platform nobody trusts is worthless," in a different industry.
- The environment is the constraint. Safety-critical, regulated aviation with multi-party data ownership shapes every architectural decision from the first box onward, which makes security and compliance a day-one driver here.

## Deep embedding, in a participant's own words

This page does not characterize Skywise itself as an FDE engagement, because the staffing model behind the platform was never made public. Yet the most detailed first-person account of any Palantir forward-deployed engagement happens to be an Airbus one. Nabeel Qureshi writes that his first real engagement sent him to Toulouse for a year, four days a week on the factory floor working alongside the manufacturing team. What he helped build there was software for A350 production, which he called "Asana, but for building airplanes"; that pins the timeline of his account to the late-2015 A350 ramp-up noted on this page, before the 2017 Skywise platform mentioned above. So read it as first-hand witness to the deep-embedding pattern: one engineer inside the customer's building, working on the customer's manufacturing data, for a year straight. The weekly rhythm of that life is described in "The Job."

## Bad / Good / Great: "how would you build a predictive maintenance platform for an airline?"

**Bad** — "Train a model on sensor data to predict failures." You jumped straight to the analytics and skipped what makes the platform hard. Whose sensor data, in what format, and why would a competing airline share it? Without those answers there is no data to train on.

**Good** — "Integrate the data sources first, then build predictive models on top." The order is right: you saw that integration comes before analytics. The gap: nothing on why competitors would take part at all — and that trust-and-governance question is what actually stalls multi-party platforms.

**Great** — "The hard part is unifying heterogeneous data from the manufacturer, many airlines and suppliers, and the harder part is earning enough data-governance trust that competing airlines will share operational data on one platform. So I would open with the isolation and access model, to convince an airline its data stays private, do the integration, and treat predictive models as a layer on top. The moat is the trusted integration; the algorithms are just a layer riding on it." You put the engineering where it is actually hard — multi-party integration and trust — and made the analytics its downstream.

## Deeper

Scale figures move and vary by source: Airbus's April 2026 reporting counts nearly 12,000 connected aircraft but gives no airline count at all, and the airline counts quoted in older material are now out of date. When you cite a figure, attach its date and prefer the platform owner's current numbers. Note the source and the date, instead of quoting a round number as if it were an eternal fact.

## Transferable patterns

For a multi-party industrial platform, the product is the trusted integration, not the model. The adoption gate is proving to every party that its data is safe. Analytics are downstream of the work of unifying heterogeneous data and earning competitors' trust in the governance. Bring this into any system design round spanning multiple data owners: open with the integration and isolation model (the model that wins participation), and treat machine learning as the layer that rides on top once the hard problem is solved.

---

## Quick-use interview card (added by this knowledge base)

| Follow-up question | What you should answer first |
|------|----------|
| Which model would you use? | Multi-party governance and isolation first; ML is downstream |
| Why would airlines share at all? | Trust boundaries and a value story, not a feature list |
| Scale figures? | With dates; prefer the platform owner's current disclosures |
| What does the FDE role look like? | Embedded delivery of integration and adoption, not a one-off consulting report |

**One transferable line:** in multi-party settings, the product is trusted integration; the model rides on top of governance.

## Sources and further reading

- Airbus — "With Skywise, Airbus is re-imagining the digital sky" — first-party source for scale (nearly 12,000 connected aircraft) and the 2026 rebranding.
- Skywise — the official platform site — what the platform is and does.
- Palantir — the Airbus impact page — Palantir's work with Airbus from the A350 ramp-up to Skywise (vendor-reported).

## References and sources

| Source | Link | How this note uses it |
|------|------|----------|
| The Forward Deployed | https://www.theforwarddeployed.io/ | Full translation and adaptation |
