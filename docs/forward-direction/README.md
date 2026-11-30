# Future Planning

See the [overview](../../README.md) for what Ecoflow X is and how the workstreams fit together.

This page sets out where Ecoflow X goes after IBC 2026, and it is the master for the project's [objectives](#objectives): the mission, what the work is for, and what would count as a successful year. It is published deliberately early and deliberately unfinished, specifically to embrace input and contribution.

**Nothing here is agreed, and none of it commits any participant to anything.** It is a proposal. If an item looks wrong, or missing, or filed under the wrong horizon, say so: [How to contribute](#how-to-contribute).

## Contents

- [How to read this](#how-to-read-this)
- [Objectives](#objectives)
- [The shape of the work](#the-shape-of-the-work)
- [Observability Framework](#observability-framework)
- [Digital Twin](#digital-twin)
- [Agentic AI](#agentic-ai)
- [What Ecoflow X becomes](#what-ecoflow-x-becomes)
- [Candidate experiments](#candidate-experiments)
- [Open questions](#open-questions)
- [How to contribute](#how-to-contribute)

## How to read this

The roadmap estimates 12 months of work without making a firm commitment.

Four horizons:

| Horizon | Means |
| --- | --- |
| **Now** | In flight, or the next thing to pick up. Mostly whatever IBC 2026 leaves half finished. |
| **Next** | Ready to start once Now clears. Dependencies understood. |
| **Short term** | Wanted, plausible, waiting on something in Now or Next to land first. |
| **Long term** | Where this is heading. Real intent, no plan. |

Going on the last year, the group can run about one experiment and ship one framework release at a time. Everything below is a candidate.

Where a target set for IBC 2026 has not been hit, it says so and carries forward.

## Objectives

This section is the single home for what Ecoflow X is trying to achieve over the next three to five years. The rest of the page says what gets built and in what order; this section says what it is all for. Like everything else here, it is proposed, not agreed.

A roadmap of experiments needs a target, or it is exploration with a schedule. The *Media Sustainability in 2026* workshop report found that streaming sustainability is better resourced than two years ago but operationally stuck, held back by measurement gaps and a shortage of KPIs anyone can act on, and that cost and efficiency move organisations where carbon framing alone does not. The objectives should take that seriously.

The 30 September 2026 steering proposed a change of shape: after three years of open-ended experiments, turn the strongest of that work into a small number of things Ecoflow X offers, each with defined users, a roadmap and an implementation plan. That direction is not agreed either. A strategy workshop will test it against the alternatives (see [open question 3](#open-questions)).

### Mission

Make energy a routine engineering signal in media distribution, backed by open, measured evidence the industry can act on.

### The four objectives

Each has a long-term measure and a first-year marker.

**1. Operationalise.** Energy is measured and acted on as part of normal engineering, not as a separate reporting exercise.

- **Long-term measure:** organisations running the framework in their own operations, with no integration built for them by Ecoflow X.
- **First-year marker:** a second reference implementation of the [Observability Framework](../observability-framework/README.md), done by someone other than its author.

**2. Build the evidence base.** Open, measured data across the chain, from origin to device, that others can use.

- **Long-term measure:** reference datasets published, and the share of the chain that is measured rather than modelled.
- **First-year marker:** framework v1.0 with the gap list published, and the first end-to-end measured chain.

What the data can and cannot support matters as much as how much of it there is. [The Measurement Problem](../the-measurement-problem/README.md) covers why.

**3. Prove reductions.** Pilots with a measured before and after, in the lab first, then with an operator.

- **Long-term measure:** a reduction target, in zombie-hours or watts per viewer-hour, set from year two once a shared baseline exists.
- **First-year marker:** one experiment with a measured before and after, reported through the framework.

**4. Improve the methods others own.** Supply measured evidence to the methodologies and standards the industry already uses.

- **Long-term measure:** contributions accepted or cited by external methodologies and standards bodies.
- **First-year marker:** one formal contribution route open, for example to the [Global Media Sustainability Framework](https://adnetzero.com/global-media-sustainability-framework/) (GMSF) or a standards submission such as CMCD v2.

Much of the industry's current method allocates network and device energy by modelling rather than measurement. Measured data is what Ecoflow X can add, and handing it to the bodies that own those methods keeps Ecoflow X alongside them rather than competing with them.

### Candidate headline measures

Each objective could carry one headline number. Candidates, not yet chosen:

| Outcome | Objective | The measure | Why it might be the one |
| --- | --- | --- | --- |
| Adoption | 1. Operationalise | N organisations actively emitting signals through the framework within 12 months | Measures something the group controls. Needs no baseline. |
| Data coverage | 2. Evidence base | N reference datasets and conformance tests covering origin to device | Fixes the blocker the report keeps finding, before any reduction claim that would depend on it. |
| Zombie-hours cut | 3. Prove reductions | Measured zombie-hours across pilot deployments down 20% | The concept this group coined, as one clean number. Needs the pilots first. |
| Efficiency per unit | 3. Prove reductions | Watts per viewer-hour in the DTG Zoo, down X% | The KPI Zoo Phase 1 already agreed, at 10-second samples. Nothing new to invent. |
| Avoided impact | 3. Prove reductions | X kWh avoided through carbon-aware scheduling | Scoped to one workstream, so small enough to defend. Matches what the IBC demo already shows. |
| Cost-linked | 3. Prove reductions | X% operational cost saved from de-provisioning and green-scheduling pilots | Rides on the thing that actually moves organisations. |

Objective 4 has no headline candidate yet.

The tension: a reduction number is compelling on stage and indefensible without a shared baseline, which is the wall workshop participants kept hitting. An adoption or coverage number is defensible today and duller to announce. The objectives above take one of each: a capability goal for the first year, and a reduction target from year two once the baseline exists.

### Order of work

Measure first, then model, then reduce.

1. **Measure.** Objective 2, through the Observability Framework.
2. **Model.** The Digital Twin, checked against measured data rather than standing in for it.
3. **Reduce.** Objective 3. It depends on the first two, so it is the furthest out, and it is where the most interesting results will be. The Agentic AI recommendation loop sits here: it is one route to the measured before and after that Objective 3 asks for.

Objectives 1 and 4 run alongside. Each measured result is something an operator can adopt and something to hand to the bodies that own the methods.

### Success criteria for 2026/27

A draft of what would count as a successful year, measured at IBC 2027 (September 2027). Each one either happened or it did not. Criteria 3 and 6 track a pillar and the shape of the group rather than one of the four objectives.

1. **Operationalise.** An organisation other than the framework's author has run the Observability Framework in its own environment and shared the result.
2. **Evidence base.** Framework v1.0 is published with its gap list, and one chain has been measured end to end, from origin to device, with the dataset published.
3. **Model (Digital Twin).** The Digital Twin has been checked against that measured chain, and the gap between measured and modelled is published.
4. **Prove reductions.** One experiment has a measured before and after, reported through the framework.
5. **Methods.** One formal contribution route is open, to GMSF, a standards body or similar.
6. **Offer (What Ecoflow X becomes).** If the product direction is agreed: each thing Ecoflow X offers has a named user group, a roadmap and an implementation plan.

## The shape of the work

![Grid of the four Ecoflow X pillars against four horizons, Now, Next, Short term and Long term. Now defines the framework around one measured chain, Next lands and expands the measured chain, Short term proves the tools through real world adoption, Long term publishes. Each cell carries the headline outcome for that workstream in that horizon.](forward-direction.png)

The same thing in words:

| Horizon | Theme | The question it answers |
| --- | --- | --- |
| Now | Define the framework | Does one end-to-end chain actually produce numbers we trust? |
| Next | Land and expand | Can we measure the parts we currently shade out or estimate? |
| Short term | Real world adoption | Does any of this work when we are not the ones running it? |
| Long term | Publish and provoke | What do we put in front of the industry next time? |

The instruments got built. Now we find out whether anyone outside this group can pick them up and get an answer they trust.

## Observability Framework

Workstream 1. What gets measured today, where, and how, is on the [Observability Framework](../observability-framework/README.md) page.

**Now, define the framework.** The framework arrives at IBC 2026 as a v0.1 beta. First job is making partial defensible: publish the gap list with a name against each gap, then take it to v1.0 with all four components finished, meaning glossary, measurement definitions, reference implementation, published artefacts. Second, finish the first end-to-end measured chain, source through distribution to a client. Third, publish the apportionment method for the Quortex-on-AWS leg, meaning how a shared cloud bill gets divided across streams. Every operator on shared infrastructure needs one, and a method someone else can copy is worth more than our particular answer.

**Next, land and expand.** Three gaps. The **access network** is the leg from the network edge into the home; the options are published constants with the estimate clearly labelled, a home-router partner, or a network operator joining. **Device and display** turns per-model device power data into cohorts by capability, which is what makes candidate B below measurable. **Delivery** moves off its interim stand-in when the Broadpeak experiment runs. **Production and contribution** is everything upstream of content preparation, and we do not touch it at all today.

**A second reference implementation.** Somebody other than us instruments something and reports through the framework. Until that happens this is only a demonstrator. If the adoption outcome above is chosen, this is where the count starts.

**Short term, real world adoption.** Three organisations collecting against the framework without us building the integration for them. That target was set for IBC 2026 and it moves here. Then v1.1, shaped by whoever tries it and finds it broken.

**Long term, publish and provoke.** A v2.0 built from use instead of intent.

## Digital Twin

Workstream 2. Open source, and a third party can download it and get output. Changing the input data is the part still undocumented, which means "runnable" currently means runnable if you already know how it works.

**Now, define the framework.** Finish the documentation, then find contributors: one person maintains the model today.

After that, feed it measured data. The observability platform is the interface layer and the model pulls from it, which works in a demo and now has to work routinely. The first two workflow blocks, content preparation and distribution preparation, still run on placeholder numbers, with quality control, asset management and playout hidden behind a single fixed estimate. We need real numbers to fix that hole.

**Next, land and expand.** More scenarios. Today the model covers standard adaptive bitrate, multicast ABR (one stream shared by many viewers instead of one stream each), peer to peer, and Quortex's just-in-time encoding (only encoding the quality levels somebody actually requests). Next up: newer transports such as Media over QUIC, and switching idle infrastructure off instead of leaving it warm, which is where a zombie-hours outcome would get its number, and where the IBC 2026 target of zombie-hour patterns identified, quantified and documented lands. A display-energy scenario joins if candidate B runs, and it would be the first demand-side scenario in a model that is otherwise all infrastructure.

Then validate it, and publish the error. Accuracy is deliberately rough today. After that it needs a modelled-versus-measured comparison on at least one segment, with the gap stated in the open. Separately: running a scenario should not require installing the modelling environment first.

**Short term, real world adoption.** An operator runs the twin on their own data and publishes the shape of the answer, not the data. That was always the design, model public and data private. Then twin and framework written up as one path.

**Long term, publish and provoke.** A release an operator can use inside a planning cycle, ideally with one decision that a scenario run actually changed. That last one is hard to evidence, and worth chasing anyway.

## Agentic AI

Workstream 3. Least proven of the three, and most likely to look different in six months.

**Now, define the framework.** Carbon and cost-aware scheduling goes to IBC 2026 as a live demo built on grid carbon-intensity and cloud spot-price feeds, running synthetic data behind a mocked-up interface. The next decision is real inputs or retirement. The IBC 2026 target of one recommendation workflow with measured impact moves here.

The second use case, playback adaptation that responds to content and context, needs settling. It has no measurement path and no host platform. Candidate B is the most plausible way to give it both.

**Next, land and expand.** One loop, measured before and after. If the avoided-impact outcome is chosen, this loop is what produces the number. Alongside it, write the guardrails down: urgency, budget and quality thresholds, where a human signs off, what sits in the audit trail.

**Short term, real world adoption.** A broadcaster runs a loop somewhere non-production.

**Long term, publish and provoke.** The method, published, with whatever the measured impact turns out to be.

## What Ecoflow X becomes

Not a technical workstream, and the thinnest part of this page. Most of it sits in Now, because the memorandum of understanding runs out with the milestone it was written for.

**Basis of operation.** There is no registered legal entity. The group operates through participating companies under a non-binding memorandum of understanding written for the period to IBC 2026. It needs renewing or replacing.

**Funding.** Still a project chasing long-term funding, not a members organisation with a fee attached. Public routes are in play. How much of this page is deliverable depends on how they land.

**Participation.** Attendance is not delivery. That is the clearest thing last year taught us. So a session exits with one artefact, one owner and one date, or it was a conversation. Fewer sessions, sharper ones, experiments as the way people come and go. Cohorts or continuous intake is still open.

**The next IBC.** Decide the position in spring, not summer. One preparation crunch landing in the middle of everyone's holiday is enough.

**Further out**, with no plan attached: framework governance goes to a body that is not Ecoflow X, or Ecoflow X becomes that body; the twin gets a team, or gets archived with the reasons written down; funding becomes recurring, or the programme winds down into a publication and says so out loud.

## Candidate experiments

Each one is a partner, a hypothesis, a measurement and an exit. All of them in one place:

| Experiment | Partner | Horizon | Status |
| --- | --- | --- | --- |
| A. CDN measurement and multicast ABR | Broadpeak | Now | Named delivery partner for the lab chain. Already agreed as post-IBC work. |
| B. AI-enabled PVR and luminance-adaptive ABR | InterDigital | Next | No relationship yet. Proposed from published material only. |
| C. Production and contribution measurement | Vizrt | Next or short term | No relationship yet. Proposed from published material only. |
| Data apportionment | Quortex | Now | Committed under the framework's Now. Needs Quortex's active participation to land. |
| Home-router measurement | To find | Next | The lab wires devices through a central router, which is not how a house works. Small, cheap, and it answers a fair criticism. |
| Media over QUIC transition | None needed | Next | Twin scope. Modelling only. |
| Infrastructure off-states | None needed | Next | Twin scope, and the nearest headline result on offer: zombie hours, kit drawing power while delivering nothing, counted instead of just named. |
| Inter-lab validation | Adjacent organisations | Short term | A second measurement platform running alongside ours. Makes alignment concrete instead of diplomatic. |

The three lettered candidates get detail below.

### A. Broadpeak: CDN measurement and multicast ABR

The delivery leg, the content delivery network that pushes content to the network edge, currently runs on an interim stand-in, and Broadpeak is the named delivery partner for the lab chain. Unlike the other two lettered candidates, this one has a relationship behind it and is already agreed as post-IBC work, which is why it is first.

The experiment: instrument the CDN leg, then run multicast ABR (one stream shared by many viewers) against standard unicast ABR on the same content and compare energy per stream-hour delivered.

**Hypothesis.** At audience scale, multicast ABR cuts delivery-side energy per stream-hour by a material margin against unicast, and the saving can be measured and reported through the framework.

**Horizon.** Now.

**Open questions.** Where does the measurement come from, a provider methodology or traffic-based estimation? And multicast's benefit depends on many people watching the same thing at the same time, so the result will look different for linear and on-demand, which is worth designing for rather than discovering.

### B. InterDigital: AI-enabled PVR and luminance-adaptive ABR

**No relationship exists and nobody has approached them.** Everything here comes from their published material; if you know someone there, that is genuinely useful.

AI-enabled Pixel Value Reduction (PVR), published by InterDigital, pre-processes content to adjust luminance and contrast against the way human vision actually works, cutting the power a display draws with no visible change in the picture. It pairs with the MPEG Energy-Efficient Media Consumption standard, so a device can weigh picture quality against its own energy use when it picks a stream: luminance-adaptive ABR.

Their published figures: **up to 15% display energy reduction in subjective studies, and up to 22% longer watch time on smartphones in controlled testing.** InterDigital's numbers, not ours. Testing them is the experiment.

Why this one ahead of the rest. Display energy is the segment we currently strip out of analysis because it drowns everything else, and this turns it into a variable you can move instead of a constant you subtract, through a published standard instead of a private arrangement. It hands the twin a demand-side scenario. It hands playback adaptation a measurement path. And it is testable here in a way most ideas are not, because the reference lab has real televisions on real power meters, so display energy gets measured, not estimated.

**Hypothesis.** Luminance-adaptive delivery cuts measured end-device energy by a material amount on real televisions, with no measurable quality penalty, and the saving can be attributed and reported through the framework.

**Horizon.** Next, once device cohorts exist.

**Open questions.** Where does the pre-processing sit, and who pays for it? Would an operator adopt a step whose visible effect is, by design, almost nothing? And the awkward one: the saving lands on the viewer's electricity bill, not the operator's. So who is motivated to deploy it?

### C. Vizrt: production and contribution measurement

**No relationship exists and nobody has approached them.** Same caveat as above.

Measurement starts at content preparation. Live production and contribution, everything before that point, sits outside it, and is not small. In the twin it shows up as placeholder numbers in the first two workflow blocks and one fixed estimate covering quality control, asset management and playout.

The proposition: a live production vendor contributes per-component energy from a real production environment. Vizrt is a candidate on the strength of its published sustainability reporting and its cloud-production efficiency claims. Both public. Neither tested.

**Hypothesis.** Per-component energy from a live production environment can come in through the framework and replace the placeholders in the first two blocks, moving the modelled result by a material margin.

**Horizon.** Next or short term, depending on whether production comes into scope at all.

**Open questions.** Does this complete the chain, or blur a group that deliberately stayed on streaming? Do the production-side sustainability bodies already own it? And cloud production moves energy from the venue to the data centre without necessarily removing it, which is exactly the sort of claim the twin exists to check.

## Open questions

These shape everything above. A view on any of them is worth more than a general comment.

1. **Are four the right four, and what anchors them?** See [Objectives](#objectives). Which headline measure, if any, goes with each objective: one number, or a capability goal now and a reduction goal later?
2. **How long is this?** The roadmap works to 12 months; the objectives to three to five years, with success measured at IBC 2027. Three years is easier to hold anyone to than five.
3. **Accelerator, products, or a hybrid?** This page assumes experiments, which is the accelerator model. The alternative is to turn the strongest work into products with defined users. A hybrid keeps some experimentation alongside the products. The strategy workshop will look at what has been done, where things stand, what success looks like and which path fits, including governance and how it is funded.
4. **Streaming, or media distribution?** The mission says media distribution: broadcast, streaming and advertising delivery. Ecoflow X has worked on streaming until now. Widening the scope reflects where the industry is heading, but it asks more of the same people.
5. **Does production come into scope?** Candidate C decides it.
6. **Does device and display?** Candidate B decides it, and it is the stronger of the two.
7. **What replaces the memorandum of understanding** when it expires with IBC 2026?
8. **Cohorts, or continuous intake?**
9. **What gets cut?** Nothing here is cut yet, which is exactly why the page is wrong. Arguments for cutting beat arguments for adding.
10. **Who owns each pillar?**

## How to contribute

This page is a working draft and it should be edited by more than one person.

- **A view on an item, a missing item, or one in the wrong horizon:** open an issue titled `future planning: <the item>`.
- **A view on an objective, or a missing one:** open an issue titled `objectives: <the item>`.
- **A specific change:** open a pull request against `docs/forward-direction/README.md`. Small and single-topic beats large. The diagram is generated, so flag a change instead of editing the SVG.
- **An offer to run or host an experiment, or a contact at InterDigital or Vizrt:** open an issue titled `experiment: <the candidate>`.
- **The two standing asks**, both worth more than any comment on this page: a second reference implementation of the framework, and more contributors on the twin.

---

*Status: draft, open for comment. Last updated 2026-10-20, when the Objectives page (draft v0.2) was merged into this one. Part of the Ecoflow X knowledge base; see the [overview](../../README.md).*

*Sources for the candidate experiments, all public material gathered 2026-08-26: [InterDigital on energy-efficient streaming at the 2026 FOKUS Media Web Symposium](https://www.globenewswire.com/news-release/2026/06/15/3311557/24691/en/InterDigital-to-Spotlight-Innovation-Underpinning-Interactive-AR-and-Energy-Efficient-Video-Streaming-at-2026-FOKUS-Media-Web-Symposium.html), [InterDigital on end-to-end VVC encoding of energy-aware HDR content](https://www.interdigital.com/post/at-rest-end-to-end-vvc-encoding-of-energy-aware-hdr-content), [Vizrt Sustainability Report 2025](https://cms.vizrt.com/wp-content/uploads/2026/04/Vizrt-Sustainability-Report-2025.pdf), [Vizrt on cloud production and climate impact](https://www.vizrt.com/blog/cloud-productions-sustainability-and-reduced-climate-impact/). The outcome candidates draw on the Media Sustainability in 2026 workshop report, available via [ecoflow.tv](https://ecoflow.tv).*
