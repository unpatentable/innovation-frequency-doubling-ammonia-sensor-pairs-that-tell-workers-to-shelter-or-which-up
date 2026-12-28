# Frequency-Doubling Ammonia Sensor Pairs That Tell Workers to Shelter or Which Upwind Exit to Take

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Environment Monitoring](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=environment-monitoring)

---

### Why We Invented This Technology
Docket: open problem #12504 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Ammonia itself switches on this alarm's frequency-doubled signal. Each battery-free head holds two matched polyaniline resistors, one open to air and one behind an acid scrubber, wired through opposite-facing diodes. A test tone at frequency f crosses both. In clean air the halves balance and no 2f current flows. Ammonia unbalances them and 2f appears, while a constant 3f tone proves the head is connected. Heads placed indoors, on each outside wall and at relief outlets show where the gas is. With a wind sensor, a fixed rule table lights "stay in" or one upwind exit, using sounds distinct from fire. Performance figures are design estimates, not test results.

## Background & Prior Work
Plants today use fixed ammonia detectors, a general alarm, windsocks and a trained operator. That incumbent gives workers no automatic direction. This design adds an automatic shelter-or-exit instruction at every door, a function the incumbent lacks entirely.

[US 7,310,047](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7310047) shows wind direction on receivers near doors, but the excerpt reviewed leaves route choice to people and does not separate indoor from outdoor releases. The closest sensing work is a [carbon-nanotube harmonic RFID study](https://www.researchgate.net/publication/234682630_Feasibility_study_of_a_fully_organic_CNT_based_harmonic_RFID_gas_sensor), where ammonia unbalances a resistor bridge that nulls the 2f output. A [harmonic food-quality tag](https://par.nsf.gov/servlets/purl/10583632) uses ammonia to shift an antenna feeding a doubler. Neither excerpt shows an acid-scrubbed twin in the opposite half-cycle, or a 2f/3f ratio that rejects wet-wiring leakage and supervises the line.

## Competitive Landscape & Strategic Edge
Fixed-detector makers sell concentration readings. Fire-alarm makers sell notification. Dynamic-sign developers mostly address fire or security threats, as in [US 12,026,797](https://eureka.patsnap.com/patent/US12026797B2). The blind spot lies between them: nobody converts "ammonia is at the north wall" into "use the south door." Cost is part of the reason, because locating a plume takes many sensing points and each conventional detector carries its own electronics and calibration burden. Here a head is two films, two diodes and a scrubber disc, with an estimated parts cost of $15. All electronics sit in one dry cabinet. Existing detectors remain in service and feed the same rule table through their relay outputs.

## Core Concept
**Reversed assumptions.** Conventional detectors measure a signal that is always present and look for change. This one looks for a frequency that should not exist in clean air. Conventional alarms assume everyone should leave. This one treats every exit as unproven until its outdoor head is alive, clean and not downwind of the gas.

**The sensing head.** Two polyaniline films, each about 10 kΩ, are printed from one batch on one ceramic chip. Film X sits behind an untreated glass-fibre disc. Film R sits behind an identical disc loaded with about 20 mg of phosphoric acid, which captures ammonia. Each film is in series with one half of a matched Schottky pair (BAT54S class). The two branches face opposite ways and join at the same two terminals, so X conducts on positive half-cycles and R on negative ones. Ammonia raises the resistance of X only. Temperature, humidity, carbon dioxide and acidic sanitizer vapours reach both films and largely cancel. Selectivity therefore comes mainly from the scrubber, not the film. Volatile amines, such as those from spoiled fish, are also basic and remain a possible interference.

**The frequency-doubling readout.** The cabinet drives each wire pair with a low-distortion sine at f = 430 Hz, 1.5 V peak, limited to 10 mA. It measures current across a 100 Ω shunt. The products at 860 and 1,290 Hz avoid 50 and 60 Hz mains harmonics. For an ideal diode with a 0.25 V drop:

- Imbalance: δ = (Rx − Rr)/(Rx + Rr)
- Fundamental: I₁ ≈ 0.39·V·(1/Rx + 1/Rr), about 118 µA in clean air
- Second harmonic: I₂ ≈ 0.20·V·(1/Rr − 1/Rx), zero in clean air
- Third harmonic: I₃ ≈ 0.034·V·(1/Rx + 1/Rr), about 10 µA
- Decision ratio: H = I₂/I₃ ≈ 6δ

A 20% rise in Rx gives δ = 0.091, I₂ ≈ 5 µA and H ≈ 0.55. The sign of H comes from the 2f phase relative to the drive. Real diodes conduct gradually, so installers record each head's zero and gas response at commissioning. A temperature reading corrects diode drop.

**Why this suits food plants.** Water in a junction box acts mostly as a linear leak. It increases I₁ but creates almost no 2f or 3f, so H barely moves. A cut wire removes all three currents. A short raises I₁ and removes I₃. If I₃ halves without an alarm, the head is flagged stale, which catches a spent scrubber letting ammonia reach both films. The 3f tone proves wiring, diodes and film conduction. It does not prove chemical sensitivity, so quarterly gas checks remain necessary.

**Layout.** A typical plant uses 12–16 heads, one wire pair each, four per Cat5e cable:

- one in each main work zone and the machinery room
- one outside each exit, near the door but clear of its indoor draught
- one at each relief-valve discharge and condenser

Source-side heads matter because a plume in a 2 m/s wind travels 40 m in 20 s. Freezers below −10 °C keep conventional detectors, connected by relay. A commercial wind sensor stands beside the existing windsock. Frequency doubling detects and locates ammonia; it cannot measure wind, so this separate sensor is essential.

**Decision steps, repeated every second:**

1. Extract I₁, I₂ and I₃ from all heads simultaneously using one-second windows.
2. Band each head by its calibration: clean (<25 ppm), foul (25–300 ppm) or severe (>300 ppm). Require three consecutive windows. Latch alarms until reset.
3. Close an exit if its outdoor head is foul, faulty or stale, or if it lies within ±45° of the downwind bearing from any foul outdoor head.
4. If only outdoor heads are foul, signal **stay in**. Direct people to rooms away from the foul wall and send an air-handler shutdown contact.
5. If only indoor heads are foul, signal **go** at open exits reached without crossing a foul room. Light the assembly point furthest upwind.
6. If both are foul, use an open exit when one exists. Otherwise send people to a clean designated refuge room. If none is clean, light the exit with the lowest band, preferring upwind.
7. Below 0.5 m/s, ignore wind bearing and choose the clean exit furthest from the foul heads.

The rules run on a microcontroller from a site map approved by the employer. No machine learning or network connection is needed.

**The signal.** Each door has a battery-backed panel showing either a green running arrow with "GO / SALGA" or a red cross with "STAY IN / NO SALGA." Other site languages can be substituted. Sound uses an octave pair: 440 rising to 880 Hz means go, and 880 falling to 440 Hz means stay, followed by recorded speech. Both avoid the three-pulse fire and four-pulse carbon monoxide patterns. Doors are never locked, and a fire alarm takes audio priority.

**Cooperative interface.** Each panel has an "I smell ammonia here" button. One press closes that exit for two minutes and shows the reason on other panels. Human reports can close an exit but never open one.

**Optional embodiment.** Two heads from opposite walls can share one wire pair with reversed polarity, so the sign of 2f points to the dirtier side. Equal contamination would cancel the 2f signal. That hidden failure is dangerous, so the primary design gives every head its own pair.

## Physics & Logical Feasibility
Balanced opposite-facing diodes suppress even harmonics, and resistance mismatch restores them. The energy comes from the drive: each head dissipates about 0.1 mW. A 100 m Cat5e run adds roughly 19 Ω and 5 nF, both linear and small beside the films.

Scrubber life follows from diffusion. Through a 0.2 cm² opening and 3 mm path, 1,000 ppm delivers about 0.11 µg/s. Twenty milligrams of acid binds about 3.5 mg of ammonia, giving roughly nine hours at 1,000 ppm or one year at 1 ppm. Discs are therefore replaced yearly and after any alarm.

The critical assumption is film performance: at least a 20% resistance rise within 30 s at 35 ppm, from −10 to 50 °C. Published polyaniline sensors [respond in this concentration range](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9078194/), but this geometry needs testing.

## Implementation Readiness & Key Constraints
Estimated development budget is $210,000:

- films and heads, $60,000
- cabinet electronics and firmware, $45,000
- gas-chamber tests, $35,000
- multilingual sign trials, $25,000
- one plant pilot, $25,000
- preliminary listing review, $20,000

Full product certification is excluded and could exceed the ceiling.

First, test 30 heads at 0, 25, 35 and 300 ppm across temperature, steam and sanitizer exposure. Stop if any clean-air head falsely crosses the 25 ppm limit, or any head misses 35 ppm for 60 s. Next, test wiring with deliberate 1 kΩ leaks, cuts and shorts. Then run tracer-gas or simulated-input drills with untrained workers. The pilot should run in shadow mode beside existing detectors before panels go live. Film ageing is the main dependency; deployment within 2–5 years depends on resolving it.

## Utility & Purpose
The system answers three questions during a leak: what is it, where is it, and which way do I go? It addresses CSB recommendations 2024-03-I-VA-5 and -6, which call for ammonia-specific alarms and separate handling of indoor and outdoor releases. Forty people were hospital-evaluated after the Cuisine Solutions event. Direct beneficiaries are production workers, contractors, night crews and people who do not share the operator's language. The strongest immediate use is an outdoor release, where a general evacuation alarm can send people from clean air into the plume. The instruction does not depend on a trained operator being present.

## Potential Applications & Impact
Initial sites include meat, poultry, dairy, produce and prepared-food plants, cold stores and ice rinks. Fertilizer depots and ammonia-fuel bunkering could use the same heads after separate hazard review. Responders could read the latched head map at the cabinet before entering.

The sensing circuit is also an enabling platform. Any film that changes resistance can be paired with a twin protected by a selective scrubber. An alkaline scrubber, for example, could support acid-gas sensing with a suitable film. The wider effect would be inexpensive chemical sensing over ordinary wire, with electronics kept away from wet or corrosive locations. Open publication lets local firms make heads, discs and panels. It could also encourage standards bodies to define a common ammonia signal, so workers recognize it at any employer.

## Market/Adoption Feasibility (If Applicable)
Estimated parts for a 12-head, eight-door plant are $180 for heads, $250 for the cabinet, $1,200 for panels and $200 for the wind sensor: about $1,830 before enclosures, cable, labour and certification. Annual service covers discs and gas checks. The easiest entry is as a supplementary system that leaves the approved fire alarm and existing ammonia detectors untouched. Low-voltage cable and relay inputs allow phased installation, beginning with exits and relief outlets. Buyers include plant safety managers, refrigeration contractors and insurers. The main barriers are approval of changing exit signs, liability for directional advice, and proof of film stability.

## Risk & Counterarguments
The gravest failure is a green arrow toward gas. Plumes swirl around buildings, so a door head can miss a narrow plume; the wind exclusion and human button reduce this risk but do not remove it. Fast leaks may outrun a 30 s film. Corroded contacts can create false harmonics, so terminals need gold plating and gel. Film poisoning could leave a healthy 3f tone with poor sensitivity. Sheltering fails in leaky buildings unless ventilation stops. Critics may prefer more conventional detectors with the same rules; that works, but at higher expected cost per point. Fire, egress and electrical authorities must approve each installation. Hazardous-area certification cannot be assumed.

## Open Questions & Future Research Directions
How long do paired films stay matched under washdown, cold and low background ammonia? Does steam reach both discs quickly enough to prevent transient imbalance? How many outdoor heads are needed around complex roofs, and is ±45° wide enough in building wakes? Trials should compare arrow, octave and speech cues with hearing-protected and multilingual workers, measuring wrong-door choices. Other work includes films that function in freezers, a tiny on-demand ammonia source for sensitivity checks, and shelter-duration limits based on building leakage. A public test dataset would help separate laboratory performance from plant performance.

## Novelty Threshold Justification
**Medium Novelty.** The [nanotube harmonic study](https://www.researchgate.net/publication/234682630_Feasibility_study_of_a_fully_organic_CNT_based_harmonic_RFID_gas_sensor) already discloses ammonia imbalance producing 2f, and [US4099228A](https://patents.google.com/patent/US4099228A/en) covers even-harmonic suppression in anti-parallel diodes. Neither principle is claimed here. The narrowed contribution is an exposed film and an acid-scrubbed twin conducting on opposite half-cycles, read through the 2f/3f ratio, so one wire pair carries ammonia detection, leakage rejection and line supervision. That signal also sets exit permission in combined indoor, outdoor and wind logic. No searched excerpt showed this combination. Only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- CSB recommendations 2024-03-I-VA-5 and -6, as supplied in the problem statement.
- IIAR Critical Task Guidance for Ammonia Refrigeration System Emergency Planning.
- NFPA 72, alarm signalling (recall).
- NIOSH ammonia limits: 25 ppm REL, 35 ppm short-term, 300 ppm IDLH (recall).
- Virji et al., "Polyaniline Nanofiber Gas Sensors," *Nano Letters*, 2004 (recall).

**Prior art searched:** three searches; results read as excerpts, not full texts.

1. Query: "second harmonic gas sensor antiparallel diode pair chemiresistor imbalance even harmonic ammonia passive harmonic transponder sensor"
   - [Nanotube harmonic RFID gas sensor](https://www.researchgate.net/publication/234682630_Feasibility_study_of_a_fully_organic_CNT_based_harmonic_RFID_gas_sensor)
   - [Zero-power harmonic food tag](https://par.nsf.gov/servlets/purl/10583632)
   - [US4099228A](https://patents.google.com/patent/US4099228A/en)
   - [Diode-pair unbalance paper](https://ieeexplore.ieee.org/document/705125/)
2. Query: "ammonia leak alarm system wind direction indoor outdoor sensors shelter-in-place or evacuate dynamic exit sign upwind route patent"
   - [US 7,310,047](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7310047)
   - [US12026797B2](https://eureka.patsnap.com/patent/US12026797B2)
   - [TR202618937A2, sensor-guided lighting](https://eureka.patsnap.com/patent/TR202618937A2)
   - [WO2024155857A1, leak and wind sensing](https://eureka.patsnap.com/patent/WO2024155857A1)
3. Query: "two-wire gas sensor opposite polarity diodes alternate half cycles sensing and reference chemiresistor acid scrubber ammonia second harmonic third harmonic ratio wiring supervision patent" (the tool reported dropping the scrubber and harmonic-ratio terms, so those features were not directly searched)
   - [US20200271606A1, bipolar-bias chemiresistor](https://patents.google.com/patent/US20200271606A1/en)
   - [US 12,618,816, paired reference chamber](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12618816)
   - [Polyaniline mesh ammonia sensor](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9078194/)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/frequency-doubling-ammonia-sensor-pairs-that-tell-workers-to-shelter-or-which-upwind-exit-to-take)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-frequency-doubling-ammonia-sensor-pairs-that-tell-workers-to-shelter-or-which-upwind-exit-to-take)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-frequency-doubling-ammonia-sensor-pairs-that-tell-workers-to-shelter-or-which-upwind-exit-to-take)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Frequency-Doubling-Ammonia-Sensor-Pairs-That-Tell-Workers-to-Shelter-or-Which-Upwind-Exit-to-Take.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Frequency-Doubling-Ammonia-Sensor-Pairs-That-Tell-Workers-to-Shelter-o.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Frequency-Doubling-Ammonia-Sensor-Pairs-That-Tell-Workers-to-Shelter.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/MOhVvAsvIuvmqAg1pKPlajN_ylSAJUi7AZn0Uv_vng8)
- [View Implementation Guide on Arweave](https://arweave.net/9L4ffNCYcYTBYcTQ0S7vHk70tUWlFqnk9rDnBlOPs4I)

**Suggested Citation:**
> Unpatentable.org (2026). *Frequency-Doubling Ammonia Sensor Pairs That Tell Workers to Shelter or Which Upwind Exit to Take.* Defensive Publication Series.
> https://unpatentable.org/innovation/frequency-doubling-ammonia-sensor-pairs-that-tell-workers-to-shelter-or-which-upwind-exit-to-take

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Environment Monitoring",
  "published": "2026-12-28",
  "arweave_main_tx": "MOhVvAsvIuvmqAg1pKPlajN_ylSAJUi7AZn0Uv_vng8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "9L4ffNCYcYTBYcTQ0S7vHk70tUWlFqnk9rDnBlOPs4I",
  "value_unlocked": "$0.65B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
