# Sustainability Observability Framework

Workstream 1 of Ecoflow X. See the [overview](../../README.md) for how this fits with the Digital Twin and Agentic AI work.

The framework is the evidence base. Before anyone can model streaming energy use or act on it, the industry needs a shared way to say what to measure across the delivery chain, and how. This page is an early cut at that: it zooms into the streaming value chain and sets out, stage by stage, where we are measuring, what we are measuring, and how. It reflects what is actually running in the lab today, not a finished specification, and it will change as coverage grows.

## The principle we are working to

The goal for now is a believable demonstrator, not laboratory-grade precision. A number that is honest about its own confidence is worth more than a precise-looking number built on guesswork. So every measurement carries a sense of how it was arrived at:

- **Direct.** Measured at the wall socket or from a real usage feed. Highest confidence.
- **Apportioned.** A shared, real total (for example a cloud bill) divided out across streams or tenants. Mid confidence, and only as good as the apportionment rule.
- **Estimated.** Derived from a model or a published methodology rather than measured. Lower confidence, useful for filling gaps.
- **Not measured.** Where we have no trustworthy method yet, we say so and leave it blank rather than inventing a figure. On the dashboard these segments are greyed out on purpose.

## What we measure

The core signals are deliberately small in number:

- **Power**, the instantaneous draw in watts.
- **Energy**, power over time in kilowatt-hours (kWh).
- **Data transferred**, in bytes, and the rate in bits per second.
- **Device state**, a simple split between active and idle (powered but doing nothing useful). Idle draw is where "zombie hours", energy burned while nothing is being delivered, show up.

From those we derive the comparisons that actually mean something: energy per gigabyte delivered, energy per stream-hour, and, by combining energy with the carbon intensity of the local grid at the time (via the Electricity Maps API), an indicative CO2e figure.

## Where we measure: the streaming value chain

The chain runs from the origin server to the screen in someone's living room. We are instrumenting it in the [DTG](https://dtg.org.uk) Zoo lab, extending out from the home and back up towards the origin.

![Horizontal map of the streaming value chain, from origin to device, showing for each stage what we measure, how, and its current status. Colour marks confidence: cyan for direct/live, amber for apportioned/in progress, indigo for planned, grey for the access-network gap.](value-chain-measurement.png)

The table below says the same thing in words.

| Stage | What we measure | How we measure it | Status |
| --- | --- | --- | --- |
| Origin / source | Energy and compute of ingest and origin | Quortex running on AWS; energy back-calculated from AWS Cost and Usage Reports (the cloud billing feed), apportioned across streams | In progress |
| Encode / package | Energy of transcoding and packaging | Same Quortex-on-AWS route. Just-in-time encoding runs on short-lived AWS spot instances, which AWS does not expose direct power for, so we back-calculate; encoder job logs help attribute usage to specific work | In progress |
| Delivery / CDN | Energy of moving content to the network edge | Broadpeak is the likely delivery partner, with AWS CloudFront as an interim stand-in. Method still being defined, most likely a provider methodology plus traffic-based estimation | Planned |
| Access network | The leg from the CDN edge into the home (ISP, Wi-Fi, mobile) | No trustworthy method yet. Left blank and greyed out rather than guessed | Gap |
| Player / client | Playback behaviour: data requested, bitrate, idle and search time | Client-side telemetry from the player, correlated with the device power below | Early |
| Device / display | Actual wall-socket power of the TV, set-top box and home router | Tapo smart plugs in the DTG Zoo feeding the HNR platform directly. Highest-confidence measurement in the chain | Live |

## What is running today

**Device measurement is live.** A Tapo smart plug on a TV in the DTG Zoo is feeding real power readings into the HNR platform. The next step is to add the set-top box and the home router, and to run two device chains, router plus TV, and router plus set-top box plus TV, across a full 24-hour cycle so idle overnight behaviour shows up alongside active viewing. One caveat we are honest about: the Zoo wires devices through a central router, which is not quite a real home network, so the home-network numbers are indicative rather than representative.

**Origin, encoding and packaging are in progress with Quortex.** Because that part of the chain runs on AWS and Quortex does not operate a shared multi-tenant platform, we cannot read a clean per-stream power figure. Instead we take the AWS Cost and Usage Reports and apportion them, cross-checking against encoder job logs where we can. Just-in-time encoding, which only encodes the profiles actually requested, is exactly the kind of waste-reducing behaviour the framework should be able to show, so getting a believable number here matters even if it is apportioned rather than direct.

**Delivery and the access network are the open edges.** Delivery has a likely home (Broadpeak, CloudFront in the meantime) but no settled method. The access network has neither, and for now it stays greyed out. Naming the gap is part of the point.

## What comes next

Firm up the delivery-side method, wire the Tapo readings for the full router and set-top-box chains into the console, and turn this mapping into the first published version of the taxonomy and measurement definitions, with the confidence level attached to every signal. The open-source instrumentation library follows from that.

---

*Status: initial approach, for iteration. Part of the Ecoflow X knowledge base; see the [overview](../../README.md).*
