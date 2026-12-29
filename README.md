# Bearing-Homing Cableway Shuttle That Lets Nest-Building Finches Deliver Metered Larvicidal Fibre

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Biodiversity Conservation](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=biodiversity-conservation)

---

### Why We Invented This Technology
The chicks of Darwin's finches and other small Galapagos land birds are eaten alive in the nest by blood-feeding larvae of an invasive fly, Philornis downsi. In heavily infested nests whole broods often die, and the critically endangered mangrove finch, with roughly 100 birds left, could be lost for good. The best current answer is injecting permethrin into nests one at a time, which means climbing or using long poles in mangroves up to 19 m tall; in 2018 only 15 mangrove finch nests were treated, larvae survived in some of them, and there are concerns about toxicity to chicks and native insects. Few people are directly harmed: the main human stake is a few small conservation teams and the roughly 30,000 islanders whose economy leans on this wildlife, so the case rests on permanent species loss rather than on large numbers. A 2017-era review found no long-term control in place; biological control has been under study, but I did not confirm its 2026 status.

### The Innovation
## Abstract
Hidden canopy nests are normally searched for, climbed to and injected. This invention reverses that: the nest-building bird reveals the nest and carries the treatment in. A small solar-charged shuttle on a rope line offers single pre-weighed fibre tufts. A camera records each loaded bird's departure bearing, and the shuttle triangulates the unseen nest using bearings-only navigation borrowed from marine vessels. It then moves closer. Shorter flights should bring more visits, giving more bearings and faster homing: a bounded positive-feedback loop. Untreated tufts serve as location "pings"; treated tufts appear only after homing and stop at a per-nest quota. No person approaches the nest, and each inferred dose is logged.

## Background & Prior Work
Knutie et al. (2014) showed that Darwin's finches take permethrin-treated cotton from [static dispensers 40 m apart](https://www.eurekalert.org/news-releases/560335), and that about 1 g nearly eliminates parasites. A [2025 trial](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7618593/) reported better fledging with microencapsulated permethrin (Permacap), while cyromazine reduced flies without a matching fledging gain. Static dispensers neither locate nests nor control dose. Bee-lining (recalled) finds hives from bearings and trip times, but manually.

**Incumbent and margin:** against climbing or pole injection of canopy nests, the expected saving is about 2.7-fold in labour, with no nest approaches.

**Basis (all project estimates, not published figures):** incumbent, 2 treatments × 2 people × 3 h = 12 person-hours per nest. Shuttle, 10 h installation + 8 h servicing = 18 person-hours per line-season ÷ 4 nests = 4.5. Then 12 ÷ 4.5 ≈ 2.7.

## Competitive Landscape & Strategic Edge
Current options are manual injection, static fibre dispensers, adult-fly trapping, captive rearing and longer-term biological control research. Injection is precise but needs a known, reachable nest. Static dispensers are cheap and need no approach, yet managers cannot tell which nests received an effective amount, or whether one nearby pair took most of it. The blind spot is treating fibre collection only as delivery. Each collection is also a navigation measurement, because a loaded bird usually has one destination. Using that signal gives the shuttle something neither incumbent offers: a counted, location-attributed dose for a nest nobody has seen. Static dispensers remain preferable where nests are dense and dose records are unnecessary.

## Core Concept
**Architecture.** A 120 m line of 4 mm UHMWPE rope runs along a lagoon edge or existing canopy gap, in two 60 m spans, 6–15 m above ground. It is installed by throw-line before breeding. A 2.5 kg shuttle carries a friction-drive gearmotor, perch, wide-angle camera (at least 60 frames/s), single-board computer, 100 Wh LiFePO₄ battery and covered tuft cassette. It docks nightly at an anchor-mounted 30 W solar panel. Rat-guard discs and visible markers are fitted to the line. Where open water exists, the same payload can ride on a small moored or self-propelled pontoon.

**Tufts as pings and doses.** Weighing fibre on a swaying line is unreliable, so dose is measured by counting. Each tuft is 40 ± 5 mg of cotton or wool, with staple cut to 25 mm or less to limit entanglement. A spring clip releases it at 0.1–0.3 N. An indexed belt exposes one tuft at a time, and an optical gate confirms removal. The cassette holds 60 untreated and 180 treated tufts, enough for about five nests.

**Bearing measurement.** The camera tracks each departing bird for 0.3–1 s. A departure counts only if the tuft is gone and the bird is visibly carrying it. Bearing φ is measured from the line axis in the horizontal plane. A mixture of circular (von Mises) distributions separates simultaneous nests into bearing clusters. Return interval, T = τ + 2d/v, is a secondary check only: variation in nest-working time τ can exceed the flight-time signal. This is why the design does not rely on trip timing alone.

**Own-ship manoeuvre.** A vessel tracking a target by bearing alone must move to obtain range. The shuttle does the same:

1. At position x₁, offer untreated tufts until a cluster has 8 valid departures; compute mean φ₁.
2. With no bird within view, move 20–30 m towards the along-line component of φ₁, at 0.05 m/s or less.
3. Collect 8 more departures at x₂; compute φ₂.
4. Solve lateral offset y = (x₂ − x₁)/(cot φ₁ − cot φ₂) and along-line nest position xₙ = x₁ + y·cot φ₁.
5. Move halfway to xₙ, update with new bearings, and repeat until the estimated position changes by less than 5 m.
6. Hold at least 10 m from the estimated nest, offsetting along the line if necessary.
7. Switch to treated tufts until the quota is reached, then revert to untreated tufts or depart.

If cot φ₁ and cot φ₂ are nearly equal, the solution is rejected and the baseline lengthened. With an assumed 25° bearing scatter, eight departures give a standard error near 9°. For a nest 25 m to the side, midway along a 30 m baseline, lateral error is then about 6 m. That is adequate for positioning a dispenser, though not for touching a nest.

**Positive feedback.** Expected collection rate is modelled as λ(d) = p₀e^(−d/L)/(τ + 2d/v). Homing speed follows the arrival of bearings: dx/dt = −kλ(d)(x − xₙ). As distance falls, λ rises, so evidence, movement and delivery reinforce each other. With design assumptions L = 30 m, τ = 90 s and v = 5 m/s, moving from 60 m to 15 m raises λ about 5.3-fold (4.5 from willingness to visit × 1.2 from shorter trips). L must be measured for each species.

Uncontrolled, this loop would lock onto the nearest or busiest pair. Three limits bound it: the per-nest quota, the 10 m standoff, and an exploration rule reserving 20% of daylight for positions with few visits. After a quota is met, the shuttle moves at least 40 m away or offers that cluster only untreated tufts. The gain is therefore spent on one nest and then released to find another.

**Dose.** The quota is 36 treated tufts, or 1.44 g. If 20% are dropped, 1.15 g still reaches the nest, just above the reported 1 g benchmark. Sixteen pings plus 36 doses at roughly 100 s each require about 1.4 hours of active collecting, probably spread over one to three days.

**Payload selection.** The payload is interchangeable and uses existing products:

- **Preferred mode:** cyromazine, a growth regulator acting mainly on fly larvae. Fibre retaining 5 mL/g of a 0.75 g/L solution carries 3.75 mg/g, or 5.4 mg per quota. Because published use did not improve fledging, this mode must first pass a fledging trial in common finches. Metering tests whether inconsistent dosing contributed.
- **Interim mode:** microencapsulated permethrin fibre, target 5 mg/g, or about 7 mg per quota. It has fledging evidence but remains broad-acting. Metering and covered storage reduce exposure; they do not eliminate it.

**Inversion summary.** The nest is not found and then treated. Treatment-seeking behaviour finds the nest, and the machine is guided by the animal it serves.

## Physics & Logical Feasibility
For a 24.5 N load at the middle of a 60 m span with 1.5 m sag, tension is WL/4s ≈ 245 N, before rope weight and wind. This is far below the multi-kilonewton strength of 4 mm UHMWPE rope. Electronics averaging 2.5 W for 12 h use 30 Wh; motion and losses add about 6 Wh. A 30 W panel receiving two peak-sun hours at 70% efficiency supplies 42 Wh, leaving a narrow margin that shading could erase; duty cycling is the fallback.

Critical assumptions are that mangrove finches collect the fibre, that loaded birds depart roughly nestward, and that nearer supplies attract more visits. Dense foliage may force indirect departures, so bearing scatter must be measured before treated fibre is deployed.

## Implementation Readiness & Key Constraints
- **Months 0–6:** build two shuttles; test tuft release, bearing accuracy and line behaviour using birds with known nests.
- **Months 6–18:** run untreated trials on common finches in Galápagos, comparing estimated with actual nest positions; assay fibre residue.
- **Months 18–30:** compare metered cyromazine, metered permethrin and static dispensers, with fledging as the primary outcome.
- **Months 30–42:** deploy at mangrove finch territories only if safety and accuracy criteria pass.

The estimated budget is $95,600: engineering $35,000; 14 units at $900, $12,600; field work and permits $30,000; assays $8,000; contingency $10,000. This assumes in-kind support from an established field programme. Permits, biosecurity and short breeding seasons are the main dependencies.

## Utility & Purpose
The system addresses brood loss where nests are scattered, fragile and too high for routine treatment. Its first beneficiaries would be mangrove finches and the small teams protecting them. It could serve pairs whose nests have not been located, provided that they are still collecting material. It would also give managers a record of tufts taken, estimated nest position, treatment date and pairs not yet served, directing scarce climbing effort to those exceptions. Nests completed before the shuttle arrives are not covered and still require injection. The approach therefore complements current protection, while reserving nest visits for cases where they are truly needed.

## Potential Applications & Impact
The same platform could support other small birds affected by nest parasites, provided they collect loose fibre. Used with untreated tufts alone, it becomes a nest-survey instrument, estimating active nest locations without tagging birds or searching vegetation. Researchers could also measure collection distance, material preference and the effect of dose on fledging, which static dispensers leave uncertain.

More broadly, the concept treats animal deliveries as navigation signals. Conservation equipment could be guided by central-place foragers instead of requiring people to locate every den or nest. If validated, this could make targeted, dose-accounted treatment practical where area-wide spraying is unacceptable. Its long-term role is as a bridge, protecting broods until lasting population-level control of the fly becomes available.

## Market/Adoption Feasibility (If Applicable)
The estimated $900 unit cost covers rope and hardware ($150), drive and frame ($200), camera and computing ($200), battery and solar ($200), and cassette ($150). All are existing component types, and parts can be repaired locally. Twelve field units would cost about $10,800, leaving two of the fourteen budgeted as spares. Static dispensers will always cost less, so adoption should focus on high-value nests where missed treatment matters. Likely users are conservation agencies and research stations, not retail customers. Open designs, printable cassettes and shared tracking software would lower barriers. Skilled line installation, payload approval and evidence of acceptance by mangrove finches will determine uptake.

## Risk & Counterarguments
Birds may reject the shuttle or fly indirectly, making static dispensers the better choice. Lines could cause collisions or help rats move, so markers, guards, inspections and off-season removal are required. Fibre could entangle chicks; short staples reduce this risk but need nest-level checks. Moving equipment might disturb parents or draw predators, justifying slow movement, the standoff and automatic shutdown if visits fall sharply. Camera attribution shows that a tuft left towards a nest, not that it was woven in. Post-fledging nest inspection must calibrate this. Insects may evolve resistance to either payload. Permits, animal-ethics review and veterinary oversight are essential, and first trials must not involve mangrove finches.

## Open Questions & Future Research Directions
Key measurements are departure-bearing scatter in closed canopy, distance-decay length L, typical tuft load, and the share of tufts retained. Does metered cyromazine improve fledging, or do young larvae cause critical harm before it acts? Does fibre placement within the nest affect larval contact? Trials should compare homing shuttles with equal quantities of fibre in static dispensers, isolating the benefit of movement. Later work could test two cooperating shuttles for simultaneous cross-bearings, pontoons along flooded channels, and non-insecticidal fibre treatments. Social learning also deserves study: one pair's collecting may recruit neighbours, strengthening the feedback but making nest attribution harder.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a specific new control mechanism. The closest prior art is [bird-delivered treated cotton](https://www.researchgate.net/publication/262109853_Darwin's_finches_combat_introduced_nest_parasites_with_fumigated_cotton), followed by [RFID-monitored wool stations](https://link.springer.com/article/10.1007/s00265-023-03289-8) and bee-lining. Self-fumigation, cyromazine fibre, cableways and bearings-only ranging are not claimed as new. The new combination is a movable dispenser that uses loaded-bird departure bearings to triangulate an unseen nest, moves to amplify collection, switches from untreated ping tufts to treated tufts after homing, and ends treatment at a counted quota. The limited search found no disclosure of this closed loop. That is not a formal patentability or freedom-to-operate opinion.

## References & Prior Art Checks
- Knutie et al. (2014): [treated-cotton study](https://www.researchgate.net/publication/262109853_Darwin's_finches_combat_introduced_nest_parasites_with_fumigated_cotton); [press summary](https://www.eurekalert.org/news-releases/560335).
- 2025 [nest-treatment trial](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7618593/).
- 2023 [tit wool-station study](https://link.springer.com/article/10.1007/s00265-023-03289-8).
- *Condor* 114(2): [wool-like lining material](https://academic.oup.com/condor/article/114/2/385/5152752).
- Recalled, not searched: bee-lining; marine bearings-only target motion analysis.

Search excerpts, not full papers, were reviewed.

**Prior art searched:**
1. "mangrove finch Philornis downsi nest treatment tree canopy injection self-fumigation dispensers treated cotton nesting material trial distance uptake". Used: Knutie study, press summary, 2025 trial.
2. "Philornis downsi cyromazine insect growth regulator nests Darwin's finches larvae fledging success treated nesting material". Used: 2025 trial.
3. "locating bird nests from return time interval between visits nesting material dispenser RFID automated movable dispenser trip duration distance to nest". Used: tit wool-station and *Condor* studies.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/bearing-homing-cableway-shuttle-that-lets-nest-building-finches-deliver-metered-larvicidal-fibre)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-bearing-homing-cableway-shuttle-that-lets-nest-building-finches-deliver-metered-larvicidal-fibre)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-bearing-homing-cableway-shuttle-that-lets-nest-building-finches-deliver-metered-larvicidal-fibre)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Bearing-Homing-Cableway-Shuttle-That-Lets-Nest-Building-Finches-Deliver-Metered-Larvicidal-Fibre.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Bearing-Homing-Cableway-Shuttle-That-Lets-Nest-Building-Finches-Delive.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Bearing-Homing-Cableway-Shuttle-That-Lets-Nest-Building-Finches-Deli.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/CCp1UNHSZ0rtSSjbSio9z7z4zCp5nSyUbcDkHfxI280)
- [View Implementation Guide on Arweave](https://arweave.net/Wu1YMowCc7jKd8_X-SEdmlcahBvo84afC3oJzJ7PPe4)

**Suggested Citation:**
> Unpatentable.org (2026). *Bearing-Homing Cableway Shuttle That Lets Nest-Building Finches Deliver Metered Larvicidal Fibre.* Defensive Publication Series.
> https://unpatentable.org/innovation/bearing-homing-cableway-shuttle-that-lets-nest-building-finches-deliver-metered-larvicidal-fibre

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Biodiversity Conservation",
  "published": "2026-12-29",
  "arweave_main_tx": "CCp1UNHSZ0rtSSjbSio9z7z4zCp5nSyUbcDkHfxI280",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Wu1YMowCc7jKd8_X-SEdmlcahBvo84afC3oJzJ7PPe4",
  "value_unlocked": "$0.2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
