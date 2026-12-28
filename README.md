# Unanswered-Call Fob That Detects a Repeated Name Through a Photopolymer Listening Tube

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Value-Sensitive Design](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=value-sensitive-design)

---

### Why We Invented This Technology
In clinics, pharmacies, government offices and stations, people are still told it is their turn by a voice across a noisy room, so those who cannot hear it must watch staff the whole time, sit near the desk, or ask a stranger to listen. About 430 million people have disabling hearing loss (WHO), and anyone who is older, in a noisy room, or called in an unfamiliar language or with a mispronounced name can be caught too. In a 2009 UK survey of 525 deaf and hard of hearing people, 35% had missed an appointment because they did not hear their name called ([Digital Health](https://www.digitalhealth.net/2009/10/survey-calls-for-it-to-help-deaf/)), and a separate survey cited in 2021 put it at about one in seven ([BJGP Open](https://bjgpopen.org/content/5/1/BJGPO.2020.0174)); these are UK samples, not global rates. Most single incidents mean stress and lost time rather than injury, but a missed call can delay care, waste a clinic slot and discourage people from coming back. The best current answers are number screens, buzzing pagers, text alerts and asking staff to come over: they work where installed and remembered, but they depend on each site buying, running and consistently using them, so a person cannot count on them at the next place they visit, especially in low-budget clinics.

### The Innovation
## Abstract

Existing name alerts try to recognise a person's name. This fob recognises that nobody answered. When a called person stays silent, staff usually call again. The same voice, from the same spot, says the same short phrase twice. A pocket fob detects that self-similar pair, checks loosely that it could be the owner's name, and vibrates privately. Because one utterance is compared with its own repeat, accent, language and mispronunciation largely cancel. So does the coloration of a cheap directional tube made by vat photopolymerization. The result needs no site equipment, phone, internet or staff training. Estimated parts cost is about $12. Performance figures below are calculations or design targets, not test results.

## Background & Prior Work

People now rely on watching the desk, asking staff for help, venue pagers, or phone features. The strongest incumbent is [Apple's Name Recognition](https://support.apple.com/guide/iphone/get-notified-when-your-name-is-called-iphb865d79be/ios), which alerts an iPhone user when an enrolled name is heard. [Lumename](https://arxiv.org/pdf/2508.01576) describes a haptic wearable for a custom name, and [US9877100B1](https://patents.google.com/patent/US9877100B1/en) covers names and phrases as audio triggers. All of these ask, "Was this the stored name?"

This design first asks, "Was a call just repeated because nobody answered?" **Expected margin:** at an estimated $30 retail, against several hundred dollars for a compatible iPhone, it costs under one-fifth as much, and it can alert when the name is badly mispronounced.

## Competitive Landscape & Strategic Edge

Venue pagers and call screens serve only equipped sites. Phone name alerts serve only owners of supported phones, and live captions still demand watching a screen. Directional accessories such as [SonicSieve](https://arxiv.org/pdf/2504.10793) aim to extract cleaner speech, which is a harder goal than this problem requires. The shared blind spot is treating the missed first call as pure failure. Socially, it is a signal: silence causes the caller to produce a second, matched sample. No competitor identified here uses that sample as the trigger. The advantage is strongest where names are unfamiliar to staff, languages are mixed, connectivity is absent, or a smartphone is unaffordable.

## Core Concept

**The inversion.** Conventional design makes the listener recognise the name. Here, the listener's non-response makes the call recognisable. Calls to people who answer promptly usually occur once; a call to someone who cannot hear it is usually repeated. The cross-border insight comes from travel. A name crossing scripts and languages may be pronounced in ways its owner never enrolled, yet one caller tends to mispronounce it consistently. Two wrong versions can match each other even when neither matches the correct name. Like a passport, the solution travels with its holder and needs nothing installed at the destination.

**The device.** The primary embodiment is a 135 × 16 × 12 mm fob resembling a pen case. It contains one omnidirectional MEMS microphone, a Cortex-M4F-class microcontroller with 256 kB RAM, an accelerometer, a vibration motor, a 150 mAh rechargeable cell and one button. The user holds it or rests it on a thigh, pointing roughly toward the desk. There is no screen, radio or stored audio waveform.

**The photopolymer tube.** The microphone sits in the rigid end wall of a slotted interference tube printed in 405 nm (meth)acrylate resin:

- Bore 6 mm, active length 110 mm, wall 1.2 mm.
- Seventeen transverse slots, each 1.0 mm wide with a 6 mm arc, at 6.4 mm pitch (about 102 mm² open area).
- Commercial woven acoustic mesh, nominally 500 MKS rayl (400–600 acceptable), covering the slots and the open tip.
- 50 µm layers, solvent wash, mesh wrapped onto the still-reactive printed surface, a thin bead of thixotropic UV resin on the lands between slots, then 405 nm post-cure.

Photopolymerization does two jobs: it forms the slotted waveguide in one piece, and it bonds the mesh through residual surface acrylate groups without gaskets or tooling. The mesh at the tip nearly matches air's characteristic impedance (about 413 rayl), so internal reflections are small. Sound from ahead travels inside and outside the tube nearly in step and adds. Sound from the side enters the slots out of step and partly cancels. A leaky-line calculation gives roughly 5 dB side rejection at 2 kHz and 9 dB at 4 kHz, with about 2 dB loss at 4 kHz when aim is wrong by 45°.

**Why the cheap tube fits this algorithm.** A small interference tube colors sound and barely works below 1.5 kHz, which are faults for listening. Here both calls pass through the same tube, along nearly the same room path, so fixed coloration appears equally in both and largely cancels in comparison. Calls from other directions receive different coloration and match less well. Tolerance errors that would spoil a recording microphone become a harmless, or even useful, direction signature.

**Detection steps.**

1. Sample at 16 kHz. Every 20 ms, compute 24 log-mel bands spanning 1.2–7 kHz from a 25 ms window. Subtract a running noise floor.
2. Mark a candidate when at least eight bands rise 6 dB above the floor for 0.3–2.0 s. Reject frames disturbed by handling, using the accelerometer.
3. Compare the candidate with features from 2–45 s earlier using subsequence dynamic time warping, allowing tempo ratios of 0.6–1.6. For aligned frames *aᵢ* and *bⱼ*, distance is *D = mean[1 − cos(aᵢ, bⱼ)]*.
4. Declare a repeat only if *D* falls below the lowest 1% of distances between non-repeated candidates in the preceding five minutes, using a factory threshold until enough exist. Also require average spectral shape to agree within 3 dB per band, after removing overall level, and the second call to be no more than 3 dB quieter.
5. Apply a loose name check. A small neural classifier converts both copies to five classes (vowel, nasal, stop, fricative, liquid/glide). Average the aligned class probabilities, then accept if normalised edit distance to the enrolled pattern is at most 0.4.
6. Signal: **three strong pulses** means "repeated, and probably you." **One light tick** means "someone's call went unanswered; glance up." A third matching call within 60 s always gives strong pulses.
7. Suppress phrases that recur more than three times across ten minutes, such as "next, please," and tonal chimes.

**Enrolment and use.** The user holds the button while a companion or a text-to-speech voice says the name; up to three variants are stored as sound classes, not recordings. A queue number can be enrolled the same way. Optionally, one press as the clerk reads the name aloud at check-in stores that site-specific pronunciation and enables a light tick on a matching *first* call. This is a bonus path, since a different person may later call.

**Refinement path.** Iteration one was a directional microphone with name spotting; it still failed on mangled names. Iteration two made repetition the gate and name identity a loose secondary check. The final version pairs that gate with a tube whose defects cancel under self-comparison. A free phone-only version can run the same steps without the tube, with weaker side rejection.

## Physics & Logical Feasibility

A raised call of 70 dB at 1 m, in a 300 m³ room with 0.6 s reverberation, remains near 64 dB at 6 m because reflections support it. That is workable against 55–60 dB noise. The tube adds little signal-to-noise benefit against fully diffuse sound, perhaps 1–2 dB. Its main value is suppressing a nearby side conversation and strengthening the direct path. It cannot rescue a call buried below the room noise.

Comparing one candidate with 45 s of history needs about 5 million multiply-accumulates and 54 kB for 8-bit features, within the chosen processor's capacity. At an estimated 8 mA average draw, the battery lasts about 18 hours. The critical behavioural assumption is that staff call at least twice from roughly the same place. If they call once and move on, only the optional first-call path can help.

## Implementation Readiness & Key Constraints

All components exist. The roadmap for a development team is:

- **Months 0–4:** print tubes, measure directivity, and build the detector on a microcontroller board.
- **Months 4–10:** collect consented recordings of repeated calls across languages and rooms, then set thresholds.
- **Months 10–18:** trial with deaf and hard-of-hearing co-designers, who continue their usual strategies until reliability is shown.
- **Months 18–24:** certify, publish files and begin small-batch production.

Estimated development cost is $1.5–2.5 million. Suggested release targets are at least 90% detection of twice-spoken calls at 6 m in 60 dBA noise, and no more than 0.3 false strong alerts per 20-minute wait. The main challenges are handling noise, callers who change wording ("Maria?" then "Mrs. Lopez?"), and keeping resin out of the mesh openings.

## Utility & Purpose

The fob replaces continuous watching with a private touch signal. It serves people with hearing loss in clinics, pharmacies, government offices, repair counters and restaurants. Staff see an ordinary object and change nothing, while the user decides whether to disclose a disability. It also helps travellers and migrants whose names are routinely mispronounced, and hearing people in noisy rooms. The problem statement's illustrative total is 570 million hours yearly; every 10% of those waits made watch-free would release about 57 million hours of attention. The benefit is not only time. A person can read, rest, or care for a child without fearing a silent loss of their turn.

## Potential Applications & Impact

The same trigger could be added to hearing aids, watches, earbuds and phones, making it an enabling method rather than one gadget. Airports could benefit from repeated gate-side passenger calls, schools from roll calls, and care homes from detecting that a resident has been addressed twice without responding. In research, "unanswered utterance" becomes a measurable event for studying accessibility without identifying speakers.

The wider value-sensitive principle is that a person's non-response can be treated as information, not as absence or fault. Assistive systems could look for the repairs people naturally make, such as repeating, rephrasing or approaching, and use those instead of demanding new behaviour. Open publication lets manufacturers adopt the method in existing products while community workshops print the standalone version.

## Market/Adoption Feasibility (If Applicable)

Estimated volume parts cost is $12: electronics $7, battery and motor $2.50, resin and mesh $1, sleeve and assembly materials $1.50. A $30 retail price appears plausible. No venue must buy, install or approve anything, so one person can benefit alone. Masked-LCD printers cure a whole layer at once, so build time depends on height, not quantity. A 125 mm build at 50 µm needs 2,500 layers, roughly five hours at seven seconds each; sixty tubes per plate would average five minutes each. Barriers include awareness, regional radio-free electronics certification, and medical-device classification if hearing-treatment claims are made.

## Risk & Counterarguments

The strongest objection is that a second call is later than a first. That is true, but calls normally repeat within seconds, and the first call was already being missed. Another person's repeated call may resemble the user's name. Assuming seven other calls per wait, 15% repeated and 20% passing the loose check, false strong alerts average about 0.2 per wait. The assumptions need field measurement. The device must not be relied upon for emergencies. Always-listening products raise privacy concerns, so only 45 seconds of volatile features are held and no transcript is made. Uncured resin can sensitise skin; full curing and an outer sleeve are mandatory.

## Open Questions & Future Research Directions

How often, how soon and how consistently do staff repeat unanswered calls across cultures? This is the first question to answer because it sets the performance ceiling. Next, researchers should test whether tube coloration measurably improves same-place matching, and how far a caller can walk before the match fails. Further work could handle rephrased calls by comparing voice and direction without requiring identical words. Shorter tubes, hearing-aid integration and shared detection thresholds deserve study. Deaf users should determine acceptable false-alert rates, vibration patterns and appearance, since designers' assumptions about discretion may be wrong.

## Novelty Threshold Justification

**Medium Novelty**, with a potentially high-novelty trigger. Name alerts are known ([Apple](https://support.apple.com/guide/iphone/get-notified-when-your-name-is-called-iphb865d79be/ios), [Lumename](https://arxiv.org/pdf/2508.01576)), as are resin interference tubes with mesh ([US7747033](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7747033)) and stereolithographic directional attachments ([SonicSieve](https://arxiv.org/pdf/2504.10793)). None is claimed as new. New relative to these sources is the combination of: using same-caller repetition after the owner's silence as the primary alert condition; applying name identity only as a loose second gate; and passing both utterances through one imperfect photopolymer tube so its coloration cancels while separating directions. The limited search found no disclosure of this mechanism, but it does not prove legal novelty.

## References & Prior Art Checks

- [Apple Support, iPhone name alerts](https://support.apple.com/guide/iphone/get-notified-when-your-name-is-called-iphb865d79be/ios)
- [Lumename, arXiv 2508.01576](https://arxiv.org/pdf/2508.01576)
- [US9877100B1, audio sensing alert](https://patents.google.com/patent/US9877100B1/en)
- [US12032155B2, head-mounted unit for hearing-impaired users](https://eureka.patsnap.com/patent/US12032155B2)
- [US7747033, acoustic tube](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7747033)
- [SonicSieve, arXiv 2504.10793](https://arxiv.org/pdf/2504.10793)

Search summaries and excerpts were reviewed, not full documents. Check patent status before manufacture.

**Prior art searched:**

1. "Name Recognition iPhone accessibility notifies deaf user when their name is called iOS 26 sound recognition waiting room Live Transcribe name vibrate." Used: Apple Support.
2. "patent detect repeated utterance same speaker acoustic similarity unanswered name call alert wearer headphones hearing impaired vibration "repeated" call." Used: Lumename, US9877100B1, US12032155B2.
3. "3D printed stereolithography resin interference tube slotted acoustic resistance directional microphone hearing assistive single microphone." Used: US7747033, SonicSieve.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/unanswered-call-fob-that-detects-a-repeated-name-through-a-photopolymer-listening-tube)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-unanswered-call-fob-that-detects-a-repeated-name-through-a-photopolymer-listening-tube)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-unanswered-call-fob-that-detects-a-repeated-name-through-a-photopolymer-listening-tube)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Unanswered-Call-Fob-That-Detects-a-Repeated-Name-Through-a-Photopolymer-Listening-Tube.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Unanswered-Call-Fob-That-Detects-a-Repeated-Name-Through-a-Photopolyme.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Unanswered-Call-Fob-That-Detects-a-Repeated-Name-Through-a-Photopoly.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/DYu65C85M0Fa8xV55uy1xNIGqEl2kWPQNctxgJYXRs8)
- [View Implementation Guide on Arweave](https://arweave.net/5RN8yRkCuqcDlRR18cSZtP_qH9zjEc3iZqouLiyyRYE)

**Suggested Citation:**
> Unpatentable.org (2026). *Unanswered-Call Fob That Detects a Repeated Name Through a Photopolymer Listening Tube.* Defensive Publication Series.
> https://unpatentable.org/innovation/unanswered-call-fob-that-detects-a-repeated-name-through-a-photopolymer-listening-tube

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Value-Sensitive Design",
  "published": "2026-12-28",
  "arweave_main_tx": "DYu65C85M0Fa8xV55uy1xNIGqEl2kWPQNctxgJYXRs8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "5RN8yRkCuqcDlRR18cSZtP_qH9zjEc3iZqouLiyyRYE",
  "value_unlocked": "$0.57B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
