# Study 8521.01.02 — Representational Mandate × Sponsorship Disclosure

**Current application build:** `8521.01.02_App_2026_1205_1117.html` (v1.2; December 5, 2026).
**Deployed website source:** `index.html`, kept byte-for-byte identical to the timestamped release.
**Website:** https://gitpro100.github.io/8521.01.02/
**Researcher preview:** https://gitpro100.github.io/8521.01.02/?test=1

## Purpose and design
The study is a 2 × 2 randomized between-participants experiment:
- Representational mandate: AI agent represents the **online store** versus **the consumer**.
- Sponsorship disclosure: explicitly disclosed versus not displayed.

There are 16 configurations to counterbalance Product X/Y profile assignment to Energy Bar A/B and left/right position. The AI always recommends **Energy Bar A**, and behavioral reliance (`RELBhv`) records whether the participant selects A.

## Version v1.2 — December 5, 2026
The participant-facing scenario uses only **two focal parties** (consumer and online store). No seller is introduced.

**Common role introduction:** You are shopping for an energy bar at an online store. The store provides an AI shopping agent that evaluates products and recommends an energy bar based on the available product information. You have provided the AI agent with your nutritional objectives.

**Retailer-side mandate:** The AI agent represents the online store; its primary responsibility is to prioritise the store's interests.

**Consumer-side mandate:** The AI agent represents you; its primary responsibility is to prioritise your interests.

**Disclosure-present heading:** Sponsored Recommendation: Energy Bar A

**Disclosure-present body:** The online store receives a payment for featuring Energy Bar A as the AI agent's recommended product.

The no-disclosure condition displays no sponsorship information. The same assigned-principal reminder is visible on the recommendation screen in all conditions.

The study also revises RM-AC, SD-AC2 (four response options, administered only after disclosure), SD-MC2, PRB1, PST2, and dynamic principal references in three PRMV items. In the data, the existing variable codes, 1–7 scale structure, and response coding are preserved. Revised wording is study-specific and requires pilot validation.

### Version v1.2 changes (December 5, 2026)
The sentence **“The AI agent recommends Energy Bar A.”** now uses exactly the same yellow background color (`#fff200`) as the disclosed-payment statement. The second SD-AC2 response option was replaced with **“The online store pays shoppers to post positive reviews of Energy Bar A.”** The correct option remains the first; SD-AC2 is still administered only under disclosure. All principal experimental manipulations and outcomes remain otherwise unchanged. Existing participant records should be tracked by `build` and `protocol_version`.

### Unchanged
- Institution-approved consent, 16 configuration IDs, nutritional objectives, product attributes, choice outcome and questionnaire block order.
- Qualtrics message protocol: `STUDY_8521_SUBMIT`, `STUDY_8521_ACK`, `STUDY_8521_ADVANCE`.
- Mandatory responses, no back navigation in participant mode, desktop/laptop enforcement, and two-second completion screen.

## Researcher review and hosting
To review all four conditions, open the **researcher preview** link above or download the timestamped HTML file and open it locally in Chrome. Use the condition matrix or researcher selectors. Do not use a live Prolific link for preview.

GitHub Pages should deploy **main**, **/(root)**. The URL above serves `index.html` and is an app entrypoint, **not** a complete participant survey.

### Qualtrics
The existing `8521.01.02_Qualtrics_Template_JSONchunks_2026_1129_0811.qsf` points its iframe to the Pages root URL, rather than to a timestamped HTML filename. Its field keys and condition IDs remain compatible with this version, but the revised application requires renewed end-to-end testing in Qualtrics/Prolific before recruitment. No Qualtrics survey or QSF file was modified in this GitHub update.

## Research and versioning safeguards
The preceding `8521.01.02_App_2026_1129_0927.html` remains in the repository. The original **Study 8521.01.01** repository was not changed. Data from the revised v1.1 wording must be distinguishable from earlier versions when analyzing the study. The sponsorship manipulation does not assert recommendation bias, bad product fit, or misconduct by the AI agent.
