# Positive-Control Silence Voting with Paired Bloom Filters for Fallen Rocket Stage Search

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Launch Systems](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=launch-systems)

---

### Why We Invented This Technology
A [Science paper of 22 January 2026](https://www.science.org/doi/10.1126/science.adz4676) (Fernando and Charalambous) showed that existing earthquake stations can reconstruct the speed, altitude, descent angle and breakup timing of falling space debris from its sonic booms. For China's Shenzhou-15 module in 2024, the seismic track sat almost 20 miles south of the radar forecast, and the authors say the approach could become nearly real-time; what is still missing is the step from sky track to the exact fields where surviving pieces lie. Those who suffer are rural families, farmers and first responders under re-entry tracks and booster drop zones. No reliable headcount was found, so a fair guess is thousands to tens of thousands seriously affected, with a very small risk spread over billions. About [124 rocket stages came down uncontrolled in 2024](https://www.space.com/space-exploration/satellites/the-risk-of-space-debris-falling-to-earth-and-causing-deaths-and-is-growing-experts-say), with an estimated chance above 4% of causing a casualty that year and a projected 33% over ten years at that pace, although ESA knows of no injuries so far. After the 19 February 2025 Falcon 9 re-entry over Poland, [tank-sized pressure vessels were found at several places, the last dated 22 March](https://amostech.com/TechnicalPapers/2025/Poster/Kruzynski.pdf), a month later. Where stages burn hydrazine-type fuels, the harm can last: a [November 2025 study in Toxics](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12656182/) treats fuel residue in Kazakhstan's drop zones as a continuing soil problem and rates its by-product NDMA a worse cancer risk than the fuel itself. If nothing changes, people will keep finding wreckage by chance, handling it without knowing what it held, and living or farming beside contamination nobody has mapped.

### The Innovation
## Abstract
Seismic stations can trace a rocket stage's breakup, but the trace leaves a wide area where surviving tanks may lie. This invention shrinks that area using phones that did *not* hear a fragment. A phone's silence counts only if it logged the main breakup booms, which prove it was listening and calibrate its microphone in place. Phones test precomputed fall paths locally and merge answers in two Bloom filters with opposite safety roles: one records who could have heard each path, the other who did. Paths with enough qualified silence are deprioritised. The same filter format carries hazard screening and offline warnings, targeting a ranked search map within about an hour.

## Background & Prior Work
Fernando and Charalambous showed that sonic-boom arrivals on seismic networks can reconstruct an uncontrolled reentry ([Science, 2026](https://www.science.org/doi/10.1126/science.adz4676)). Coverage notes that [wind remains a difficulty](https://aerospaceamerica.aiaa.org/paper-sonic-booms-could-reveal-where-debris-has-fallen-after-uncontrolled-reentries/). Smartphones recorded the OSIRIS-REx capsule's boom ([arXiv 2407.02420](https://arxiv.org/pdf/2407.02420)). Phone networks that locate sounds from pooled detections are patented ([US9218728B2](https://patents.google.com/patent/US9218728B2/en), [US9135797B2](https://patents.google.com/patent/US9135797)). Negative sensor evidence is also established in target tracking (Koch, 2007).

These boom and phone methods localise from positive detections. The present concept makes silence usable. It requires each phone to pass an event-supplied hearing test, then combines qualified silence through duplicate-proof filters that let any one hearer block an elimination.

## Competitive Landscape & Strategic Edge
Space-surveillance organisations predict reentry windows, seismic groups reconstruct paths, gunshot-detection vendors operate dedicated microphones, and earthquake apps such as MyShake use phones as accelerometers. None of those identified here combines these capabilities to find fallen tanks. The blind spot is treating a silent phone as missing data. Silence is normally ambiguous because the phone may be muffled, asleep or in a noisy place. Reentry offers an unusual remedy: a loud main breakup precedes or accompanies quieter fragment booms, so nature supplies a positive control. The strategic edge is that useful phones need not be near the wreckage. Booms can travel tens of kilometres sideways, so a town can help rule out empty land nearby.

## Core Concept
**1. Arming and logging.** An opt-in app listens only during predicted overflights, typically 15 minutes per pass, or during scheduled stage drops. It samples audio at 8 kHz and stores no recordings. For each impulsive onset lasting 5–150 ms, it logs time, peak level, duration and current trigger level. Overflowing or interrupted logs disqualify the phone. Fixed infrasound units can run the same software.

**2. Hypothesis table.** Seismic arrivals yield the main trajectory and a *control sequence* of at least two, preferably three, located booms. A server then generates about 2,000 fall hypotheses, for example 20 release points × 10 ballistic coefficients (β = 30–300 kg/m²) × 10 wind-ensemble members. Each hypothesis `h` has:

- a drag-and-wind trajectory and a 1 km² impact tile;
- a ray-traced boom arrival time `t_h(x)` at location `x`;
- a predicted peak pressure `A_h(x)`.

β matters because it controls both the boom pattern and the landing point. Approximating Mach 1 as 300 m/s, equilibrium descent gives air density ρ = 2βg/v². A β = 50 tank therefore goes subsonic near 33 km, and a β = 200 tank near 24 km. Hypotheses that jurors cannot distinguish within the timing window are merged.

**3. Positive-control qualification.** Each phone scans a common clock-and-path offset δ over ±5 s in 0.5 s steps. It qualifies only if at least two control booms match its log at the same δ, each within ±0.75 s. The strongest unclipped control boom then calibrates the phone in its actual pocket or room:

`T_Pa = T_counts × (P_control,predicted / C_control,recorded)`

The phone may testify about `h` only if `A_h(x) ≥ 2.5 × T_Pa`. Fragments too small to be heard can therefore never be ruled out by silence.

**4. Paired filters.** A qualified phone writes to two Bloom filters, each with 10 hash functions and an event-specific salt:

- **E (eligible witnesses):** insert `(h, r)`, where `r = hash(100 m place cell, salt) mod 32`.
- **S (support):** insert `h` if a logged onset lies within ±0.75 s of `t_h(x) + δ` and has compatible duration and amplitude.

Place cells carry the social-network insight. Households and crowds are correlated clusters, not independent witnesses, so everyone in one cell counts as one place. Slot collisions can only undercount places. Phones pass filters through ordinary data links or friend-to-friend Bluetooth gossip. Merging is bitwise OR, so receiving the same report through ten friends changes nothing. This duplicate immunity is why Bloom filters are used in place of counters or lists.

E and S must always travel as one checksummed pair. Eligibility arriving without its matching support could create a false elimination.

**5. Jury sizing.** If every phone in a city testified, random bangs would support every hypothesis. The query packet therefore sets a participation rate for each area. A hash of place and hypothesis selects about 12 places per hypothesis. With an assumed 10 boom-like background onsets per hour, one phone falsely matches a 1.5 s window about 0.42% of the time, and 12 phones about 5%. Such errors only retain extra search area.

**6. Elimination rule.** The server or any offline phone counts the slots `r` for which `(h, r)` is present in E, giving `c(h)`:

`eliminate h only if c(h) ≥ 6 and h is absent from S`

Bloom filters give false positives but no false negatives. A false positive in S merely keeps a path. Once inserted, a real hearer's support cannot be erased by collisions or merging. False positives in E are the unsafe direction, so E is sized for the worst case. For 24,000 entries at 0.1% error it needs about 43 KB. S needs 3.6 KB for 2,000 entries at the same error rate.

A tile is deprioritised only when all its hypotheses are eliminated. The seismic solver also hides a known, located boom among the hypotheses as a *canary*, excluding it from the control sequence. If jurors eliminate the canary, silence voting is disabled for that region and the original seismic area stands.

**7. Hazard check and warning.** Operators publish a third filter of hazardous-part signatures: shape plus 10 cm length and diameter bins. Neighbouring bins are inserted to absorb measurement error. Responders photograph a piece by zoom or drone from at least 100 m. A match means "hazardous-materials team only". A non-match means "trained inspection required", never "safe". Teams approach from upwind with hydrazine and nitrogen dioxide detectors and check for pressurised vessels.

Surviving tiles form a warning filter. For 300 tiles at 1% false alarms it occupies about 360 bytes, or three binary SMS messages. Phones check their own tile offline and display distance, direction and "do not touch". Radio and plain-text messages name affected villages for people without the app. Everyone in the original seismic area still receives a general caution.

**Target timeline:** seismic solution by 20 minutes, hypothesis packet by 30, phone replies by 45, and ranked map and warning by 60.

## Physics & Logical Feasibility
Simplified sonic-boom scaling suggests a 1 m tank at about 30 km produces roughly 2–5 Pa at ground level, or 100–108 dB peak. This is an estimate; buildings, wind and shock direction can reduce it substantially. The app therefore uses predicted audibility at each phone and does not assume universal hearing.

If a qualified place misses an audible fragment 30% of the time, six independent places all miss it with probability 0.3⁶ ≈ 0.07%. Real errors will be correlated, so this is a best case. With 10 background onsets per hour, a chance two-boom qualification across 21 offsets has a probability of about 0.04%. After going subsonic, tanks fall for roughly 3–7 minutes. A 15 m/s mean wind shifts them about 3–7 km, which requires ensemble forecasts. The method assumes at least two located control booms.

## Implementation Readiness & Key Constraints
All components exist: seismic feeds, trajectory codes, acoustic ray tracing, weather ensembles, phones, Bluetooth, SMS and gas detectors.

- **Months 0–9:** build the solver and app; replay public reentry data with synthetic phone logs.
- **Months 9–24:** test phones in pockets, homes and vehicles during capsule returns, scheduled stage drops and supersonic flights. Measure miss rates and set the jury threshold.
- **Months 24–42:** run shadow operations with one civil-protection agency, comparing maps with recovered debris.
- **Months 42–60:** enable public warnings.

Key constraints are background-microphone permissions, app participation, real-time seismic access and operator release of parts data. Phone automatic gain control needs disabling or per-model characterisation. Ground-truth events will be scarce, so controlled drops of inert tanks may be necessary.

## Utility & Purpose
The system addresses the days or weeks in which residents may encounter tanks containing toxic propellant or trapped pressure. Families receive a specific warning, farmers learn which fields to avoid, and responders receive a ranked search map with a presumption of danger for every object. Places with few seismic stations benefit if some residents have phones, including residents outside the landing area. Where participation is too low, the output reverts to the seismic area and does not imply safety. Immediate users include civil-protection agencies beneath launch corridors, space agencies tracking uncontrolled reentries, and communities downrange of inland launch sites.

## Potential Applications & Impact
The same method could guide meteorite recovery, searches after aircraft breakups, and debris collection following failed launches. In research, archived eligibility and support filters would provide a low-disclosure record of where fragments were audible, helping improve breakup and boom-propagation models.

The broader contribution is a rule for crowdsensing: a non-report becomes evidence only after the same event proves that the observer could report. This could extend to volcanic explosions or accidental industrial blasts that have a strong primary signal and weaker secondary ones. Over time, faster recovery would also give stage designers better evidence about which tanks survive, supporting safer end-of-life design. Open publication lets countries under flight paths operate the system without depending on a launch provider or proprietary sensor network.

## Market/Adoption Feasibility (If Applicable)
Estimated development and five-year pilot cost is $15–40 million, far below the $1 billion ceiling. This is a planning estimate, not a vendor quotation. Software dominates; optional fixed acoustic units can fill sparsely populated gaps. The likely payers are civil-protection agencies, space agencies and launch insurers. Adoption will be easiest as a module inside existing earthquake or public-alert apps, because few people will install a debris-only app. Brief listening windows limit battery use, while on-device processing eases privacy concerns. The main barrier is participation: each useful hypothesis needs at least six qualified, distinct places within its predicted audible zone, not merely six phones.

## Risk & Counterarguments
The gravest failure is steering searchers away from real wreckage. Shared wind or ray-tracing errors could make every juror listen at the wrong moment; wind ensembles, canaries and retaining the wider caution reduce but do not remove this risk. Phones may hear a low-frequency main boom yet miss a shorter fragment boom, so margins need field calibration. Malicious phones can falsely support tiles, enlarging the search, or fabricate eligible silence. Device attestation helps, and one honest juror's support blocks elimination. Hashing locations is not anonymity, since place cells may be guessed; salts, short retention and consent are necessary. Microphone law, alerting authority and liability vary by country.

## Open Questions & Future Research Directions
Priority questions include how often tank-sized fragments produce separable booms, how miss rates correlate across neighbourhoods, and how accurately wind ensembles predict differential arrival times. Researchers should compare the six-place rule with a full Bayesian model using identical data. Independent juries might allow more witnesses without letting background noise retain every path. An optional extension could test for ground-impact sounds within roughly a kilometre, although reliable detection is unproven. Tests should also determine whether livestock collars or barometers can contribute. The hazard filter needs trials using scorched, deformed parts, because a signature mismatch must never be mistaken for evidence of safety.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. The closest prior art is seismic reentry tracking ([Fernando and Charalambous](https://www.science.org/doi/10.1126/science.adz4676)), peer-to-peer phone sound location ([US9218728B2](https://patents.google.com/patent/US9218728B2/en)) and Koch's negative-evidence tracking. Seismic tracking, Bloom filters, phone sensing and negative evidence are not claimed individually. What appears new is their specific coupling: main-breakup booms qualify and calibrate each phone; eligibility and support occupy separate, atomically merged filters with opposite error consequences; and only sufficient, place-distinct silence removes a fall path. The three searches did not surface this combination. That is limited evidence, not a patentability opinion or full claims review.

## References & Prior Art Checks
**From recall:**
- Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors," *Communications of the ACM*, 1970.
- Koch, "On Exploiting 'Negative' Sensor Evidence for Target Tracking and Sensor Data Fusion," *Information Fusion*, 2007.
- Kong et al., MyShake, *Science Advances*, 2016.
- Carlson, simplified sonic-boom prediction, NASA, 1978.

Search findings were reviewed as excerpts, not full documents.

**Prior art searched:**
1. Query: `seismic network sonic boom space debris reentry trajectory fallout location Shenzhou-15 Fernando Charalambous Science limitations fragments ground search`
   - [Science paper](https://www.science.org/doi/10.1126/science.adz4676)
   - [Aerospace America](https://aerospaceamerica.aiaa.org/paper-sonic-booms-could-reveal-where-debris-has-fallen-after-uncontrolled-reentries/)
2. Query: `smartphone microphones crowdsourced sonic boom detection reentry capsule or meteorite fall localization non-detection "did not hear" negative evidence constrain trajectory`
   - [OSIRIS-REx observations](https://arxiv.org/pdf/2407.02420)
3. Query: `patent Bloom filter merge OR mobile devices acoustic event arrival time hypothesis elimination distributed sensing localization gunshot debris`
   - [US9218728B2](https://patents.google.com/patent/US9218728B2/en)
   - [US9135797B2](https://patents.google.com/patent/US9135797)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/positive-control-silence-voting-with-paired-bloom-filters-for-fallen-rocket-stage-search)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-positive-control-silence-voting-with-paired-bloom-filters-for-fallen-rocket-stage-search)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-positive-control-silence-voting-with-paired-bloom-filters-for-fallen-rocket-stage-search)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Positive-Control-Silence-Voting-with-Paired-Bloom-Filters-for-Fallen-Rocket-Stage-Search.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Positive-Control-Silence-Voting-with-Paired-Bloom-Filters-for-Fallen-R.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Positive-Control-Silence-Voting-with-Paired-Bloom-Filters-for-Fallen.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Jlhoh-HAgfN4siwlLeWCVUEmw_isz44MQ85UfJdU6r0)
- [View Implementation Guide on Arweave](https://arweave.net/CQUXxwj6suxK8oU7DI3bBPXMcMWeKnPYATaSNy-pwYc)

**Suggested Citation:**
> Unpatentable.org (2026). *Positive-Control Silence Voting with Paired Bloom Filters for Fallen Rocket Stage Search.* Defensive Publication Series.
> https://unpatentable.org/innovation/positive-control-silence-voting-with-paired-bloom-filters-for-fallen-rocket-stage-search

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Launch Systems",
  "published": "2026-12-24",
  "arweave_main_tx": "Jlhoh-HAgfN4siwlLeWCVUEmw_isz44MQ85UfJdU6r0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "CQUXxwj6suxK8oU7DI3bBPXMcMWeKnPYATaSNy-pwYc",
  "value_unlocked": "$3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
