# PD-F01-013 — Family 01 Remediation Register

> **Task:** `PD-F01-013` — Family 01 remediation for `PD-F01-011` independent review findings  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — submitted in `REVIEW`; **not `ACCEPTED`** (correction acceptance requires a new independent review and an explicit Product Owner decision).  
> **Date:** 2026-12-23  
> **Authority:** `docs/PROJECT_BACKLOG.md` (`PD-F01-013`); `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` (verdict `REQUIRES CORRECTIONS`); `docs/PROPAGATION_CATALOG.md` v1.0; `docs/PRODUCT_BRIEF.md`.  
> **Revised artifact:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (Draft v0.3, 2026-12-23; v0.2 baseline SHA-256 `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`; v0.3 SHA-256 recorded in `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md`).
> **Document class:** Authorized remediation traceability record. It records corrections and verification limits; it is **not** independent review, acceptance, Catalog governance amendment, scientific validation or capability assessment.

## 1. Scope, method and disposition summary

- **Scope executed:** Remediated `PD-F01-011` findings F-01–F-11 in the Family 01 draft (next authorized revision v0.3); explicitly dispositioned informational findings F-12–F-14; verified official ITU-R source PDFs for all 26 Family 01 source keys, with targeted clause inspection for the findings; preserved all 30 canonical concepts, IDs, preferred names, roles, knowledge statuses, exact Catalog source/role strings, 26 source keys and all 30 × 8 `EVIDENCE-NOT-ASSESSED` capability cells; kept G-01–G-13 open.
- **Method:** Read the full `PD-F01-011` report; retrieved official ITU-R PDFs for all 26 registered Family 01 source keys and extracted text; inspected targeted scope/method clauses (not an exhaustive clause/annex/equation audit); compared every changed assertion with the retrieved text and Catalog §2.3/§10.2/§12/§13.2; applied source-grounded corrections to the draft; reran automated structural/source/status checks (QA report: `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md`).
- **Verification limits preserved:** Retrieval of the 26 PDFs and targeted inspection does **not** complete full-text clause-by-clause, annex or equation verification. `G-01` remains open. No validation, amateur suitability, provider integration, runtime status, new source or validation badge is claimed. All capability cells remain `EVIDENCE-NOT-ASSESSED`.

| Finding | Severity | Disposition in v0.3 | Primary revised locations (v0.3) | Verification basis / residual |
| --- | --- | --- | --- | --- |
| F-01 | Major | **Corrected** | `CON-GROUND-WAVE` (lines 249–273), `CON-SURFACE-WAVE` (276–300), §4.2 (919) | P.368-10 full text (Scope, Recommends 1–4, Annex 1 conditions; Recommends 2–3 use conditions; vertical far-field component; no complete component list); P.341-7 §1.2/Annex 3 contextual direct/reflected rays; Catalog component summary retained and flagged for separate governance; G-01/G-11 open |
| F-02 | Major | **Corrected** | `CON-EARTH-IONOSPHERE-WAVEGUIDE` (303–327), `CON-WAVEGUIDE-GUIDED-PROPAGATION` (330–354), `CON-WAVE-HOP-PROPAGATION` (357–381), §4.2 (920) | P.684-8 full text Scope/considering b/§1.1–1.3/Annex 2: overall below about 150 kHz; use above 150 kHz not recommended; wave-hop LF and VLF <1,000 km / LF ~60–150 kHz; waveguide mode VLF >1,000 km / up to ~60 kHz; not physical boundaries; annex equations/examples not fully audited |
| F-03 | Major | **Corrected** | `CON-CLUTTER-LOSS` (716–740), `CON-BUILT-ENVIRONMENT` (662–686), `CON-VEGETATION` (604–628), `CON-NEAR-GROUND-PROPAGATION` (577–601), §4.3 (928), §5.1 (994, 1003), §7.2 (1071), §8 G-05/G-06 | P.2108-2 Scope/§1–§2 Table 1/§3.1–3.3: overall 30 MHz–100 GHz envelope; §3.1 below-clutter-height terminal 0.03–3 GHz; §3.2 terrestrial terminal within clutter 0.5–67 GHz, path/height/percentage conditions; §3.3 Earth-space/aeronautical elevated-terminal 0.5–100 GHz; near-ground remains context only and Research-pending; sub-model equations not fully audited |
| F-04 | Minor | **Corrected** | `CON-OBSTACLE-GAIN` (770–797) | P.310-11 B9 enhancement relative to obstacle-removed field; B9 states no mechanism; education no longer attributes scattering/diffraction as definitional mechanism |
| F-05 | Minor | **Corrected** | `CON-SITE-SHIELDING` (743–766), §4.3 (928), §9.2 (1133) | P.310-11 B10/B11 full text: reduction of level of **interference radio signals** near ground; factor is a dB ratio; interference-specific definition preserved |
| F-06 | Minor | **Corrected** | `CON-FREE-SPACE` (83–108), §9.2 (1129) | P.310-11 B1 full text: homogeneous ideal dielectric medium considered of infinite extent in all directions; P.525-5 full text also defines free space as perfect vacuum of infinite extent; no formula copied |
| F-07 | Minor | **Corrected** | `CON-VEGETATION` (604–628), `CON-VEGETATION-ATTENUATION` (631–658), §5.1 (995), §7.2 (1068), §9.2 (1133) | P.833-10 full text Recommends/Annex 1: models address 30 MHz–100 GHz overall, individual models narrower/geometry-specific; attenuation/fade dynamics/delay spread and Annex §4 depolarization verified; individual coefficient tables not audited |
| F-08 | Minor | **Corrected** | `CON-ABSORPTION` (465–493), §4.2 (922), §5.1 (996), §8 G-06/G-13, §10 notes (1176) | P.531-16 full text Scope and Annex §6 Absorption (§6.1 auroral, §6.2 polar cap; §7 Table 3 1 GHz estimates): Earth-space satellite-planning scope, not general absorption or Family 03 HF/MF D-region absorption; G-06/G-13 open |
| F-09 | Minor | **Corrected** | `CON-ANTENNA-MEDIUM-COUPLING` (882–904), §4.4 (933), §9.2 (1137) | P.310-11 C33 and P.341-7 §1.2 full text: apparent decrease in sum of transmitting/receiving antenna gains (dB) with significant scattering effects; distinct from polarization coupling loss; no specific ionospheric/sea-surface application asserted; metric distinction retained |
| F-10 | Minor | **Corrected** | `CON-GROUND-WAVE` (252–270), `CON-SURFACE-WAVE` (286), §5.1 (992, 1003), §7.2 (1062), §10 notes (1176) | P.368-10 title/Recommends/Annex 1 use 10 kHz–30 MHz; Scope sentence says less than 30 MHz; Catalog §12 `<30 MHz` recorded as limitation shorthand, not a separate physical bound; no contradictory bound remains |
| F-11 | Minor | **Corrected** | `CON-EARTH-IONOSPHERE-WAVEGUIDE` (303–327), §4.2 (920), §9.2 (1131) | Ambiguous sentence replaced: the below-about-150 kHz model scope is not a physical cutoff and does not authorize use above the Recommendation scope; P.1147 indicated by P.684-8 for higher frequencies (not reviewed in this task) |
| F-12 | Informational | **Dispositioned** — status record reconciled in v0.3; frozen v0.2 history retained | Draft front matter lines 3–9; §11.1 (1186); §11.2 (1194–1197); all 30 entry review-metadata lines | v0.2 freeze lag acknowledged; v0.3 records `PD-F01-011` `REVIEW`/`REQUIRES CORRECTIONS` (not accepted), `PD-F01-013` `REVIEW` (not accepted), `PD-F01-012` `BACKLOG` (not started). No retroactive edit of v0.2; no self-acceptance |
| F-13 | Informational | **Dispositioned** — not a defect; equations/reference values remain intentionally absent from this draft | Draft §5, §5.1, §8 G-01; entries with formulas absent; open questions retained | No equation, numerical Earth-radius value, Fresnel formula, effective-k value, diffraction parameter or validation statistic was invented. Targeted full-text corrections add source conditions/ranges, not formulas. G-01 remains open; a later full-text pass may add verified equations with units/assumptions |
| F-14 | Informational | **Dispositioned for Product Owner decision** — reviewer identity/designation discrepancy remains unresolved | Draft §11.2; execution report D-02; this register §4; backlog open-decision record | `PD-F01-011` report reviewer/session line identifies Grok 4.7 (`opencode-go`/`grok-4.7`) while backlog records designated reviewer ChatGPT; Product Owner must confirm commissioning/identity. No content correction or acceptance effect is decided here; not silently resolved |

**Summary:** Major F-01–F-03 remediated; Minor F-04–F-11 remediated; informational F-12 status record updated in the revised artifact; F-13 acknowledged with equations intentionally absent and G-01 open; F-14 left explicitly for Product Owner confirmation. No finding was silently closed and no Catalog status/source-register change was made.

## 2. Detailed finding-by-finding record

### F-01 — Ground-wave component list (Major)

- **Review finding:** The draft taught an incomplete/not-established three-component list (surface-wave/ground-reflected/diffracted), omitted direct/direct-wave contribution and did not make clear that P.368-10 is a field-strength method rather than a component taxonomy. The Catalog §10.2 scope summary itself contains the component wording and must not be silently rewritten.
- **Correction in v0.3:** `CON-GROUND-WAVE` now retains the Catalog scope summary explicitly while stating that P.368-10 full text (Scope, Recommends 1–4, Annex 1) defines a prediction method (10 kHz–30 MHz; smooth homogeneous spherical Earth; terminals on/near surface; Recommends 2–3 restrictions; vertical far-field component; Annex 2 mixed-path allowance) and **does not establish a complete component decomposition**. It adds a clearly labelled research note (not a new definition) that standard ground-wave treatments can include a direct (space) wave, and that P.341-7 §1.2/Annex 3 registered terminology recognizes direct-ray/ground-reflected-ray interference for antennas on/near ground (particularly below 30 MHz). The Catalog component summary is retained as received and flagged for separate Catalog governance. `CON-SURFACE-WAVE`, §4.2 and §9.2 were aligned; the surface-wave mechanism-definition limitation is stated rather than invented.
- **Evidence / limits:** P.368-10 official PDF (08/2022), targeted clauses Scope/Recommends/Annex 1/Annex 2 headings and Notes 1–4 inspected; no complete component list found. P.341-7 official PDF (08/2019), §1.2 loss list and Annex 3 near-ground direct/reflected ray discussion inspected. Full derivations/curves and P.368-10 Annex 2 equations not exhaustively audited (G-01). This resolves the draft defect as a disclosure/source-precision matter; it does **not** amend Catalog wording (separate governance required; G-01/G-11 remain open).

### F-02 — P.684-8 waveguide-mode/wave-hop applicability (Major)

- **Review finding:** Both waveguide-guided propagation and wave-hop were assigned the same “below ~150 kHz” model range, omitting P.684-8's frequency/distance method-selection rules and the recommendation's caution above 150 kHz.
- **Correction in v0.3:** `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION` and `CON-WAVE-HOP-PROPAGATION` now record from the full text: overall field-strength prediction below about 150 kHz; use above 150 kHz not recommended (P.1147 indicated); wave-hop for LF and for VLF distances <1,000 km, considering b above about 60 kHz, Annex 2 LF applicability about 60–150 kHz, and §1.3 extension at large distances down to 10 kHz with many paths; waveguide-mode method for VLF distances >1,000 km and up to about 60 kHz; model scope only, not a physical boundary; Annex 2 accuracy cautions. Catalog role shorthand `below ~150 kHz` is preserved but explained as overall Recommendation scope.
- **Evidence / limits:** P.684-8 official PDF (08/2022), Scope, considering (a)–(b), §1.1–1.3 and Annex 2 inspected. §2–§4 equations, annex worked examples and P.1147 itself were not audited; P.1147 is only reported as the Recommendation's higher-frequency referral (G-01).

### F-03 — P.2108-2 single clutter range versus model-specific ranges (Major)

- **Review finding:** The draft stated P.2108-2 as one 30 MHz–100 GHz statistical clutter-loss method, collapsing its terminal-geometry-specific model ranges, hiding the height-gain correction relevant to near-ground context.
- **Correction in v0.3:** `CON-CLUTTER-LOSS`, `CON-BUILT-ENVIRONMENT`, `CON-VEGETATION`, `CON-NEAR-GROUND-PROPAGATION`, §4.3, §5.1, §7.2, §8 G-05 and education notes now distinguish:
  - overall Recommendation Scope envelope 30 MHz–100 GHz;
  - §3.1 height-gain terminal correction for a terminal below representative clutter height: 0.03–3 GHz (end correction, both ends);
  - §3.2 terrestrial terminal within clutter: 0.5–67 GHz, urban/suburban, terminal heights well below clutter height (development measurements up to 6 m above ground), minimum path length 0.25 km at one end/1.0 km at both ends, 0 < p < 100;
  - §3.3 Earth-space/aeronautical/elevated-terminal statistical clutter loss: 0.5–100 GHz, elevation 0–90°, 0 < p < 100, ground station height ≥1 m, low/mid/high-rise scenarios.
  All are labelled model scopes, not physical boundaries; local clutter data can improve estimates; registration role string `model: ITU-P.2108-2 (30 MHz–100 GHz statistical method)` is preserved as Catalog shorthand and explained. `CON-NEAR-GROUND-PROPAGATION` remains Research-pending with §3.1 as context only, not a direct height-gain definition (G-02).
- **Evidence / limits:** P.2108-2 official PDF (11/2026), Scope, §1, §2/Table 1, §§3.1–3.3 applicability/input text inspected. Full model equations/tables beyond the applicability/conditions were not audited (G-01); no service/amateur validation claimed (G-12).

### F-04 — Obstacle-gain education added scattering (Minor)

- **Correction:** `CON-OBSTACLE-GAIN` definition and education notes now use P.310-11 B9 full-text wording: enhancement at one end of a path including an isolated obstacle relative to the field at the same point with the obstacle removed; notes that B9 does not specify a mechanism such as scattering. Education notes no longer assert diffraction/scattering as the source definition; mechanism/quantitative application remains an open evidence question.
- **Evidence:** P.310-11 B9 official PDF full text inspected; definitions only, no prediction/model role (G-01).

### F-05 — Site shielding broadened beyond interfering signals (Minor)

- **Correction:** `CON-SITE-SHIELDING` roles, definition, education and §4.3/§9.2 now state P.310-11 B10/B11 verbatim in substance: reduction in level of interfering radio signals reaching a near-ground antenna due to natural/artificial obstacles; B11 factor is a dB ratio of unshielded to shielded interfering-signal level. It is explicitly not a general wanted-signal loss model, not a universal factor and not automatically a passive relay object.
- **Evidence:** P.310-11 B10/B11 official PDF full text inspected; definitions only, no frequency/prediction specification.

### F-06 — Free-space infinite extent omitted (Minor)

- **Correction:** `CON-FREE-SPACE` roles, definition and §9.2 now include P.310-11 B1's condition “homogeneous ideal dielectric medium which may be considered of infinite extent in all directions”; the P.525-5 model note records its Annex definition of free space as perfect vacuum of infinite extent, without copying formulae. The idealization excludes boundaries, ground, atmosphere and ionospheric structure; it remains distinct from LOS geometry and from a complete real-path prediction.
- **Evidence:** P.310-11 B1 and P.525-5 Annex introduction official PDFs inspected; free-space model formulae not reproduced (G-01).

### F-07 — P.833-10 vegetation range omitted (Minor)

- **Correction:** `CON-VEGETATION` and `CON-VEGETATION-ATTENUATION` now record P.833-10 full text Recommends Annex 1 models addressing 30 MHz–100 GHz overall for various vegetation types/path geometries, with individual models narrower/geometry-specific; attenuation, fade dynamics, delay spread data and Annex §4 depolarization are context; site/species/season/weather dependence remains. Catalog §12's omission of a numeric range is preserved as registered metadata, while the source-verified model range is recorded in the entry, §5.1, §7.2, §10 notes and misconceptions. No coefficients copied.
- **Evidence:** P.833-10 official PDF (09/2021), Scope, Recommends, Annex 1 introduction/model range headings and §4 heading inspected; individual model tables/coefficients not audited (G-01).

### F-08 — P.531-16 absorption citation scope (Minor)

- **Correction:** `CON-ABSORPTION` now states P.531-16 is direct only for the Earth–space ionospheric-absorption aspect inside a satellite-network-planning Recommendation (Scope 0.1–12 GHz or above critical frequency to several tens of GHz): Annex §6 Absorption with §6.1 auroral, §6.2 polar cap, and §7 Table 3 summary estimates including polar-cap/auroral/mid-latitude absorption at 1 GHz. It explicitly is not a general absorption definition or Family 03 HF/MF D-region absorption; general-mechanism breadth remains under G-06 and the Catalog §12 summary omission remains G-13 (open). No source/role/status change.
- **Evidence:** P.531-16 official PDF (09/2025), Scope, Annex §6–§7/Table 3 inspected; absorption calculation annex details not audited (G-01).

### F-09 — Antenna-medium coupling extended beyond retrieved clauses (Minor)

- **Correction:** `CON-ANTENNA-MEDIUM-COUPLING` now states P.310-11 C33 full-text definition: apparent decrease in sum of transmitting and receiving antenna gains (dB) when significant scattering effects occur on the propagation path. P.341-7 §1.2 lists aperture-to-medium coupling loss/antenna gain degradation due to substantial scatter phenomena on the path, distinct from polarization coupling loss. Unsupported sea-surface/ionospheric exemplar assertions were removed from this row and §4.4; medium-dependent/scatter-context scope and distinction from `MET-POLARIZATION-MISMATCH-LOSS` and antenna gain remain; no specific ionospheric/sea-surface application or universal coupling loss is claimed.
- **Evidence:** P.310-11 C33 and P.341-7 §1.2 official PDFs inspected; quantitative applied evidence/coupling formula not established by these definitions (G-01).

### F-10 — P.368-10 upper bound wording (Minor)

- **Correction:** `CON-GROUND-WAVE` uses the title/Recommends/Annex 1 method scope **10 kHz–30 MHz**; the Scope sentence's “less than 30 MHz” and Catalog §12's `<30 MHz` are recorded as wording/limitation shorthand, not a separate physical boundary or exclusion of 30 MHz. The same reconciliation appears in `CON-SURFACE-WAVE`, §5.1, §7.2, §10 notes and misconceptions. Recommends 2–3 conditions are also recorded.
- **Evidence:** P.368-10 official PDF title/Scope/Recommends/Annex 1 inspected.

### F-11 — Ambiguous “do not extend below-~150 kHz” sentence (Minor)

- **Correction:** The ambiguous sentence was replaced in `CON-EARTH-IONOSPHERE-WAVEGUIDE` and related §4.2/§9.2 wording: P.684-8's overall scope below about 150 kHz must not be restated as a physical cutoff, and the document does not authorize use of the Recommendation above that scope; the method-selection conditions in F-02 are stated separately.
- **Evidence:** P.684-8 Scope/§1 text inspected.

### F-12 — Frozen status lag in v0.2 §11.2 (Informational)

- **Disposition:** Treated as expected freeze lag in audited v0.2, not a content defect to fix by editing the frozen baseline. In the authorized v0.3 remediation, front matter, §11.1/§11.2, all 30 entry review-metadata lines and Appendix A now record `PD-F01-011` as `REVIEW` with verdict `REQUIRES CORRECTIONS` and not accepted; `PD-F01-013` as execution completed/`REVIEW`, not accepted; `PD-F01-012` as `BACKLOG`, not started. v0.2 history is retained; no self-acceptance is claimed.

### F-13 — Equations/reference values absent by design (Informational)

- **Disposition:** Not treated as a defect. The draft continues to make no invented equation, numeric Earth-radius/k value, Fresnel radius, diffraction parameter, conductivity value, confidence score or validation badge. The source-verification pass recorded source conditions, scopes and method-selection restrictions (e.g. P.368-10 Recommends/Annex 1 conditions; P.684-8 distance/frequency split; P.2108-2 model ranges) without adding formulas. Remaining formula/annex/reference-value work stays under G-01 and open questions for a later authorized technical pass; G-01 is not silently closed.

### F-14 — Designated-reviewer identity (Informational)

- **Disposition:** Recorded as an unresolved commissioning/process fact in execution report D-02, this register and the QA report; left for Product Owner confirmation. The delivered `PD-F01-011` report identifies its reviewer/session line as Grok 4.7 (`opencode-go`/`grok-4.7`) in a non-author session, while the backlog records the designated reviewer as ChatGPT; the findings do not depend on that label. This remediation neither confirms nor substitutes the reviewer and does not decide acceptance of `PD-F01-011` or `PD-F01-013`. No content change or status upgrade is based on F-14.

## 3. Source evidence and verification classification

- **Official ITU-R PDFs retrieved 2026-12-23:** all 26 Family 01 source keys from Catalog §12, with versions/dates recorded in draft §5.1 and §10. The 26 keys are `ITU-P.310-11`, `ITU-P.341-7`, `ITU-P.525-5`, `ITU-P.526-16`, `ITU-P.368-10`, `ITU-P.684-8`, `ITU-P.527-6`, `ITU-P.832-4`, `ITU-P.1058-2`, `ITU-P.1511-3`, `ITU-P.833-10`, `ITU-P.2040-4`, `ITU-P.2109-2`, `ITU-P.2108-2`, `ITU-P.1238-13`, `ITU-P.1546-6`, `ITU-P.1812-8`, `ITU-P.528-5`, `ITU-P.452-18`, `ITU-P.834-9`, `ITU-P.676-13`, `ITU-P.530-19`, `ITU-P.617-6`, `ITU-P.372-18`, `ITU-P.531-16` and `ITU-P.2146-0`.
- **Verification class used here:** official PDF retrieved and **targeted clauses/scope inspected**; this is stronger than metadata/excerpt-only but is **not** a complete clause-by-clause, annex or equation audit. Draft §5.1 records the exact inspected clauses and boundary for the sources central to findings F-01–F-10; the remaining source keys were retrieved and version/identity metadata checked, with no finding requiring a substantive claim change in those entries.
- **Unresolved verification limits:** P.368-10 complete component/direct-wave theory and mixed-path annex derivation; P.684-8 §2–§4 equations, examples and P.1147 referral outside this task; P.2108-2 full model equations and coefficient/uncertainty details; P.833-10 individual model tables/coefficients; P.526-16/P.530-19 diffraction/clearance formulas; P.834-9 refraction limits; P.1058-2/P.1511-3 data limits; P.527-6/P.832-4 material/map values; P.2040-4/P.2109-2/P.1238-13 equations; P.2146-0 coefficients; P.531-16 calculation annex/details. These remain under G-01; no claim of exhaustive audit or scientific validation is made.

## 4. Open governance and Product Owner decisions after remediation

1. **New independent review (not performed here):** Commission a reviewer who is not the author to review the frozen v0.3 remediation package, the remediation register/QA and this task's execution; only Product Owner can record acceptance. `PD-F01-013` returns to `REVIEW`, not `ACCEPTED`.
2. **F-14:** Confirm whether the delivered `PD-F01-011` reviewer/session identity satisfies the designated-reviewer condition recorded in the backlog; resolve any process discrepancy separately.
3. **Catalog/governance items kept open:** F-01 ground-wave component/direct-wave decomposition requires a verified source basis and separate Catalog §10.2 scope-summary governance before any change; G-06 general-mechanism breadth (P.531-16/P.676-13/P.310-11 scope vs general statuses); G-13 P.531-16 §12 wording omission; G-07 band-plan applicability and `IARU-BAND-PLANS` decision; G-02 near-ground direct source; G-03 terrain obstruction scope; G-04/G-10 sea-surface/Family 02 ownership and cross-family boundaries; G-01 remaining source/anchor/equation verification.
4. **No scope expansion:** No changes to Catalog, Product Brief, source register, taxonomy, IDs, names, roles, knowledge statuses, capability cells, linked-entity records, other family documents or implementation/provider/architecture plans. `PD-F01-012` remains `BACKLOG` and has not started.
