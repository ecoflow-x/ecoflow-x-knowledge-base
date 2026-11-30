<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-negative-colour.svg">
    <img alt="Ecoflow X" src="images/logo-positive-colour.svg" width="260">
  </picture>
</p>

**The streaming industry's experimentation arm for sustainability. Doing, not just reporting.**

Ecoflow X is a cross-industry group working on the energy cost of streaming media. Broadcasters, CDN providers, device makers, technology vendors and industry bodies sit around one table because no single organisation has all the data, or all the answers. It is neutral ground: companies that normally compete share the groundwork here, then compete on what they build on top of it. We run live experiments across the streaming chain, validate what works, and hand the results back to the industry as open frameworks, models and reference code. None of this happens in isolation. We work with the industry bodies and sustainability groups already active in this space (the EBU, DIMPACT, Greening of Streaming and others), building on their work rather than duplicating it.

The initiative started life as an IBC Accelerator project (Ecoflow I, II and III) and has since moved into the IBC Partner Programme. That keeps IBC's visibility and credibility while letting the group operate independently, with no participation fees and a structure the participants shape themselves.

## Contents

- [Why it exists](#why-it-exists)
- [How the pieces fit together](#how-the-pieces-fit-together)
- [What we are building](#what-we-are-building)
- [Where we sit next to everyone else](#where-we-sit-next-to-everyone-else)
- [Who is involved](#who-is-involved)
- [The near horizon](#the-near-horizon)
- [Where it goes next](#where-it-goes-next)
- [Related documents](#related-documents)
- [About this repository](#about-this-repository)
- [Licence](#licence)

## Why it exists

Plenty of organisations now measure streaming's footprint, report on it, or campaign about it. Far fewer are doing the engineering. There is a gap between the sustainability commitments companies have signed up to and the practical changes needed to deliver them, and that gap is where Ecoflow X works.

The questions we keep coming back to are deliberately concrete. What does good energy use look like, and what does bad look like? What is "good enough" in a real production setup, rather than in theory? And how do you make sustainability a normal part of how streaming systems get built and run, instead of a separate box to tick?

The mission and objectives that follow from this are set out in [Future Planning](docs/forward-direction/README.md#objectives).

## How the pieces fit together

The diagram below maps what Ecoflow X runs across the streaming chain, and what the industry gets back.

![Simplified Ecoflow X marchitecture: the streaming value chain feeds three additive workstreams (Observability, Digital Twin, Agentic AI) that close a feedback loop back into the chain and publish open artefacts to the industry.](images/marchitecture-simplified.png)

This is a capability view, not an implementation diagram. The boxes are things Ecoflow X does, not products it ships. Named tools (Accedo Compose, SciLab, HNR to ZERO) appear because they anchor work already in flight, not because the group is committed to any one stack.

Read it from the top. The streaming value chain, from origin server to the screen in someone's living room, is the system we instrument. Three workstreams sit on top of it, and they are additive: each one builds on the one before rather than running in parallel. Signals flow up from the chain into the framework, the framework feeds the model, the model feeds the recommendations. On the right, the feedback loop closes: recommendations turn into operational changes that alter the chain, so the whole thing behaves like a learning loop rather than a one-shot pipeline. Everything a layer produces also gets published back out as an open artefact.

## What we are building

Three workstreams took the group to IBC 2026, and all three carry on past it. What each one aims for next, including the IBC 2026 targets that carry forward, is in [Future Planning](docs/forward-direction/README.md).

**1. Sustainability Observability Framework** (lead: Kristan Bullett, HNR). A standard way to collect and define energy-related signals across the streaming workflow, published open-source on GitHub. This is the flagship. It is the evidence base the other two workstreams rely on, and it is where ideas like "zombie hours" (idle compute that burns power while doing nothing useful) get pinned down and measured.

**2. Digital Twin and Experimentation** (lead: Ian Nock, IET). A parametric model of streaming infrastructure energy use, built in SciLab, that forecasts energy, cost and carbon under different configurations. It lets us test a hypothesis before touching production, and it is where we quantify wasteful patterns rather than just naming them. Models to be licensed under a GPL3.0 license varied for Private Source Available to follow agreed approach that contributors only have access to source.

**3. Agentic AI Operational Recommendations** (lead: François Polarczyk, independent). Built on Accedo Compose, this turns the model's scenarios into supply-chain-aware recommendations, with humans in the loop and guardrails on quality, cost and carbon.

Licensing follows the same open spirit throughout: the framework and instrumentation library under Apache 2.0, the model under open-source terms, shared data under agreed copyright terms.

## Where we sit next to everyone else

There is a real risk of being read as yet another sustainability initiative, so it is worth being precise about the difference. DIMPACT grew out of a carbon calculator and leans towards regulation and reporting. Greening of Streaming works on measurement and awareness. MTSS is events and education. albert is compliance and best practice. Ecoflow X is the one running the experiments, doing the technical validation, and producing operational insight across the chain. We complement the others rather than competing with them, and where it makes sense we align our work with theirs (DIMPACT, the GHG Protocol, the Green Software Foundation, EBU and SMPTE).

## Who is involved

The group runs in three tiers. The **Steering Committee** (Accedo, Humans Not Robots, ITV, IET) makes the calls. **Foundational Participants** (DTG, EBU, Quortex, Channel 4, Fairmile West) contribute to the work and help define what comes next. **Observing Partners** (DIMPACT, UKTV, Bouygues Telecom) follow the experiments and feed back on results. A multi-party Memorandum of Understanding (Version 1.0, July 2026) sets out intent for the period to IBC. It is deliberately light: non-binding, and clear that Ecoflow X is not yet a registered legal entity.

## The near horizon

IBC 2026 in Amsterdam (11 to 14 September) was the milestone the first phase pointed at: an Ecoflow Conference session in room E105, live demos, and published outputs. It was a checkpoint, not the finish line. The group is moving to a year-round model with a steady backlog and continuous delivery. The next marker is IBC 2027 (September 2027), where the draft [success criteria for 2026/27](docs/forward-direction/README.md#success-criteria-for-202627) will be measured. Alongside that, the group is deciding what Ecoflow becomes, including whether it stands up as a permanent organisation.

## Where it goes next

[Future Planning](docs/forward-direction/README.md) sets out where the work goes after IBC 2026: the mission and objectives it serves, what each workstream is for across four horizons, now, next, short term and long term, which experiments are candidates, and the open questions. It is a draft, not a plan, and it is over-full on purpose. Deciding what to cut is the job.

Two asks come out of it, and both are worth more than a comment on the page. The observability framework needs **a second reference implementation**, done by someone other than its author, or it stays a demonstrator with a specification attached. The digital twin needs **more contributors**, because one person maintains it today.

## Related documents

This page is the way in. The rest of the knowledge base goes deeper.

- [The Measurement Problem](docs/the-measurement-problem/README.md): why low-cost consumer smart plugs are reliable for average energy but not for fine-grained power behaviour, and what that means for how their data should be used.
- [Observability Framework](docs/observability-framework/README.md): where, what and how we measure across the streaming value chain (WS1).
- [Future Planning](docs/forward-direction/README.md): the master for Ecoflow X's objectives (mission, four objectives, success criteria for 2026/27), and where the work goes after IBC 2026, grouped now, next, short term and long term, with the candidate experiments and the open questions. A draft, open for comment.
- Digital Twin: the WS2 model, its scenarios and how to run them. *(Forthcoming.)*
- Agentic AI: the WS3 recommendation workflows and the guardrails around them. *(Forthcoming.)*
- Glossary: the shared vocabulary, including zombie hours, ghost power and energy per GB. *(Forthcoming.)*

## About this repository

Public, curated notes from the Ecoflow X project. This repository holds documents we are happy to share openly, added deliberately, one vetted document at a time. Internal project state (contacts, partnership negotiations, meeting decisions, delivery tracking) lives elsewhere and is not published here.

Forward-looking direction is published, and is marked as draft where it is still being argued about. Where a page invites comment, that is genuine: the point of publishing early is to be corrected before the thinking sets.

Each topic gets its own folder under `docs/`, with a `README.md` as the entry point and any supporting images or source files alongside it. Diagrams for this overview live in `images/`.

```
ecoflow-x-knowledge-base/
├── README.md              ← this page: the Ecoflow X overview and index
├── images/                ← logo and diagrams for the overview
│   ├── logo-positive-colour.svg
│   ├── logo-negative-colour.svg
│   ├── marchitecture-simplified.png
│   └── marchitecture-simplified.svg
├── docs/
│   ├── the-measurement-problem/
│   │   ├── README.md
│   │   └── measurement-problem-diagram.png
│   ├── observability-framework/
│   │   ├── README.md
│   │   └── value-chain-measurement.svg
│   ├── forward-direction/
│   │   ├── README.md
│   │   └── forward-direction.svg
│   └── objectives/
│       └── README.md      ← superseded; points to Future Planning
└── LICENSE
```

Conventions:

- British English for prose; dates in ISO format (YYYY-MM-DD).
- No em-dashes.
- Third-party copyrighted material is referenced by link or DOI rather than copied into the repository.

## Licence

To be determined (see [`LICENSE`](LICENSE)). A Creative Commons licence such as CC BY 4.0 is under consideration for an openly shared knowledge base. Until the licence is finalised, all rights are reserved by the authors.
