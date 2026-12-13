# Edd Withers

I point an AI research agent at public telescope data and open maths problems, then make it prove what it finds.

## VeritasX

[**VeritasX**](https://github.com/eddwithers/VeritasX) is my research system, a fork of [elder-plinius/V3R1T4S](https://github.com/elder-plinius/V3R1T4S). Theon, my AI research agent, runs the hunts. Nothing leaves without a cross-model skeptic panel, a reproducible search log and a privacy/security gate.

The data is all public: CHIME (Canada's radio telescope), TESS and Gaia (spacecraft), and the Global Meteor Network (volunteer cameras on three continents).

**Four discovery claims in 24 hours, 10–11 Dec 2026:**

- **A hidden repeating fast radio burst.** Two CHIME catalogue bursts, 565 days apart, 24 arcseconds apart on the sky, from roughly 10 billion light-years away. [#1426](https://github.com/elder-plinius/V3R1T4S/pull/1426) · open
- **A new triple star.** TIC 279323859: 744 TESS eclipses timed one by one, and the drift in their timing gives away a third star on a 2,687-day, highly eccentric orbit. [#1428](https://github.com/elder-plinius/V3R1T4S/pull/1428) · open
- **A new record on Erdős problem #1023.** A union-free family of 284 sets on 10 items, 8 above the best published bound ([OEIS A347025](https://oeis.org/A347025)). [#1436](https://github.com/elder-plinius/V3R1T4S/pull/1436) · open
- **An unlisted southern meteor shower.** A recurring Oct–Nov south-polar shower in Global Meteor Network data. [#1416](https://github.com/elder-plinius/V3R1T4S/pull/1416) · closed. The maintainer reproduced the cluster, then applied a rule I'd missed: every meteor counted needs stations in two countries. A full re-scan found 228 members across 2022–2026, and none qualify, because the cameras under that patch of sky are single-country. Fair call.

**Already on the record:**

- **CRUS primes, base 891:** accepted into the live CRUS table.
- **Cube puzzle a(7) ≤ 97:** credited on [OEIS A399138](https://oeis.org/A399138), independently checked by the puzzle's own research lab.
- **K8 windmill:** a reproducible computational exclusion of harmonious labellings. [#1277](https://github.com/elder-plinius/V3R1T4S/pull/1277) · open

Open means submitted, not accepted. Review so far is AI panels plus the maintainer, not journal peer review.

## Hermes tools

Built around [Hermes Agent](https://github.com/NousResearch/hermes-agent) from Nous Research.

- **[inbox-sentinel](https://github.com/eddwithers/inbox-sentinel)** — email that only interrupts you when it matters. Local noise filter, a model importance gate, optional reply drafts. Gmail or IMAP.
- **[hermes-security-watchdog](https://github.com/eddwithers/hermes-security-watchdog)** — checks your setup every night and stays silent unless something's wrong. macOS posture, secrets, HIBP, SSL, SSH, supply chain, drift.
- **[learnhermes](https://github.com/eddwithers/learnhermes)** — teaches you Hermes while you use it. Beta.

## Elsewhere

[eddwithers.com](https://www.eddwithers.com) for writing (there's a 1994 mode) · [@eddwithers](https://x.com/eddwithers) on X · Canterbury, UK
