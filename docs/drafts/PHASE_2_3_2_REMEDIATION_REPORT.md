# Phase 2.3.2 — Canonical Propagation Catalog Remediation Report

> **Status:** Remediation record (documentation only); updated by the Phase 2.3.4 final governance remediation, the Phase 2.3.6 evidence/taxonomy remediation and the Phase 2.3.8 final documentation cleanup to reflect the final catalog state.  
> **Date:** 2026-12-22 (updated 2026-12-23)  
> **Basis:** Independent quality audits of Propagation Catalog v1 and the approved Phase 2.2.1 taxonomy; Phase 2.3.5 independent final catalog audit, Phase 2.3.6 remediation, Phase 2.3.7 final closure audit and Phase 2.3.8 documentation cleanup.  
> **Files remediated (cumulative across remediation phases):** `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/README.md`, `README.md`, `AGENTS.md`, `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md`.  
> **Historical research drafts:** unchanged. No application code, technology/architecture decision or MVP selection was made. No commit or push was performed.

## 1. Audit findings addressed

| Audit area | Finding | Remediation applied |
| --- | --- | --- |
| Product authority | `PRODUCT_BRIEF.md`, `AGENTS.md` and repository `README.md` contained obsolete five-dimension descriptions, planned-catalog statements or “provider availability” terminology; `docs/README.md` and the catalog treated the catalog as existing. | Aligned `PRODUCT_BRIEF.md` §0.2, revision summary, §4.1–4.4, §6.1, §12.1, §14.1, §15.3 R1 and end note; `AGENTS.md` reading order, product-scope/principle text and status terminology; root `README.md` domain dimensions, documentation status and planned-document list; and `docs/README.md`. The catalog is consistently described as the existing canonical v1 baseline; six dimensions include channel effects and impairments; `MET`, `CAP-*`, Provider Integration Status and the Brief/Catalog/family/framework authority hierarchy are consistent. Detailed family and companion documents remain planned. |
| Scientific/classification | `CON-RADIO-HORIZON` conflated radio horizon, Earth curvature and effective Earth radius. | Kept `CON-RADIO-HORIZON` strictly for the P.310-11 B3 horizon concept; added `CON-EARTH-CURVATURE` and `CON-EFFECTIVE-EARTH-RADIUS` (P.310-11 C16/C17); added disambiguation row and updated index. |
| Scientific/classification | `CON-IONOSPHERIC-REFRACTION` was narrowed to “Return of HF waves.” | Redefined as an ionized-medium refraction mechanism due to electron-density gradients/magneto-ionic effects, not restricted to HF skywave return; linked skywave and trans-ionospheric modes (P.373-9/P.1240-2/P.531-16). |
| Scientific/classification | `CON-SPORADIC-E` conflated phenomenon occurrence with P.534-6 model ±60° geomagnetic scope. | Explicitly states global Es occurrence is not limited to ±60° geomagnetic latitude; ±60° is the applicability limit of the P.534-6 statistical field-strength method, with its low-latitude Es vs TEP caveat. “Geomagnetic latitude” terminology is used consistently. |
| Scientific/classification | `CON-HYDROMETEOR-SCATTERING` mixed scattering and absorption. | Restricted definition to scattering by hydrometeors; absorption is `CON-ABSORPTION`; combined rain loss is `CON-RAIN-ATTENUATION`; relationships and wording corrected. |
| Relationships | Undefined overlaps among precipitation/rain scatter, ionospheric scatter/backscatter/equatorial HF scattering, Doppler shift vs Doppler spread, trans-horizon/troposcatter/layer reflection, geomagnetic activity/ionospheric storm, and radio-noise sources. | Added explicit relationships using existing vocabulary. `CON-IONOSPHERIC-SCATTER` was broadened to an HF–UHF, forward/side/back umbrella with legitimate specializations; `CON-DOPPLER-SHIFT` was added to distinguish general frequency shift from `CON-DOPPLER-SPREAD`; trans-horizon, geomagnetic/ionospheric-storm and radio-noise hierarchies are explicit and consistent. |
| Identifier scope/count | 136 “concepts” included path classes, properties and application context; `CON-METEOR-BURST-COMMUNICATION` and property IDs conflicted with concept-only reading. | Kept all existing stable IDs; documented structural exceptions and precise final count: 139 `CON-*` IDs = 129 physical/domain concepts + 7 path architecture classes + 2 cross-cutting property entries + 1 application-context entry (§3.1, §10.1, §10.5). Added `CON-DOPPLER-SHIFT` with documented rationale; no existing ID was renamed or renumbered. |
| Source governance | Many §10.2 entries lacked source citations; shorthand/author-year references and role labels were inconsistent; §13.2 demanded citations for all entries including structural definitions. | All 129 §10.2 entries use canonical §12 source keys and only the four approved roles (`direct`, `context`, `model`, `pending`); no compound or invented role labels remain. Every `Established` entry has at least one `direct` source consistent with the revised §10.1/§13.2 source-type and scope rules; entries without direct support are marked `research_pending` and/or provisional with `pending` source gaps. Pending status, knowledge status and `EVIDENCE-NOT-ASSESSED` are explicitly separated (§10.1, §13.2). Structural entries are exempted from scientific citation requirements with a clarified contextual-source policy. |
| Negative claims | Some “no dedicated model found” statements were unqualified. | `CON-EME` and §11 items 2, 7 and 8 now use dated, scoped review findings; they distinguish “no dedicated ITU-R recommendation identified” from “no scientific model exists” and from lack of amateur validation, and do not claim an exhaustive literature review. Aircraft-scatter and auroral-scatter statements are dated/scoped with direct evidence pending. |
| Frequency applicability | Index lacked explicit separation of physical/typical/amateur/model ranges; several rows conflated model ranges with phenomenon scope. | Added four-way separation requirement to §10.4, §13.4 and Product Brief §4.3; fixed Es model-vs-phenomenon conflation; corrected cloud/fog, ionospheric-scintillation and wave-hop model/effect wording and qualified “strongest at low microwave frequencies” as requiring family research. |
| Missing boundary notes | Phase 2.2.1 precipitation static/receiver charging and high-power ionospheric modification notes were absent. | Restored both as §11 items 18–19, explicitly outside the core taxonomy; added ITU-R P.532-1 (03/1992, in force) to the source register for the modification context. |
| Markdown defects | Catalog §2.2 rule 1 and §5 `driven_by` row had malformed pipes; this report had a malformed table row. | Corrected catalog rows and this report's table row; verified table pipe counts across the catalog and in-scope documents. |
| Wording/cross-reference | `CON-PATH-DIRECT` wording; NVIS/high-angle; scintillation frequency; EPB/IRI; evaporation duct/Babin; NOAA solar-wind historical DSCOVR; structural citation policy; MET vs validation metrics; illustrative MOD IDs. | Revised index and disambiguation text; clarified NVIS/high-angle, EPB/IRI proxy, Babin role and NOAA SOLAR-1/ACE/IMAP vs historical DSCOVR; clarified structural-property citation policy, Catalog `MET` vs future validation metric definitions, and marked §5 `MOD-*` example as illustrative only. |

## 2. Decisions about concept, property and application-context identifiers

No existing identifier was renamed or renumbered. All previously approved stable `CON-*` identifiers were preserved.

| Entry/category | Decision | Count effect |
| --- | --- | --- |
| `CON-RADIO-HORIZON` | Retained stable ID; narrowed scope to radio horizon only. | No ID removed. |
| `CON-EARTH-CURVATURE`; `CON-EFFECTIVE-EARTH-RADIUS` | Added two physical/domain concept IDs by splitting the conflated geometry content. No migration required because no old ID renamed. | +2 physical/domain concepts. |
| `CON-DOPPLER-SHIFT` | Added one physical/domain concept ID to distinguish general Doppler frequency shift/frequency offset from `CON-DOPPLER-SPREAD`; `CON-IONOSPHERIC-DOPPLER` now `specializes` `CON-DOPPLER-SHIFT`, and `CON-DOPPLER-SPREAD` is restricted to statistical Doppler spread. | +1 physical/domain concept. |
| Seven `CON-PATH-*` architecture classes | Retained as stable structural architecture-class entries, not physical/domain concepts; listed in §10.5; taxonomy constructs do not require scientific citations. | 7 structural entries (not in 129 concept count). |
| `CON-MOVING-ENDPOINT`; `CON-ORBITAL-GEOMETRY` | Retained stable IDs as cross-cutting property entries (explicit structural exceptions) in §10.5. | 2 structural property entries. |
| `CON-METEOR-BURST-COMMUNICATION` | Retained stable ID as an application/service context entry (explicit structural exception) in §10.5; not a propagation mechanism, mode or architecture; contextual source `ITU-P.843-1`. | 1 application-context entry. |
| Final count | **139 unique `CON-*` IDs** = 129 physical/domain concepts (Family 01: 30; 02: 24; 03: 45; 04: 8; 05: 9; 06: 13) + 7 architecture classes + 2 properties + 1 application context. | Precise distinction documented in §3.1, §10.1, §10.5. |

## 3. Source-key normalization and unresolved source gaps

### 3.1 Normalization applied

- Every concept entry in §10.2 now has a canonical source-key column using keys from §12 (`ITU-P.*`, `IRI-2026`, `NOAA-*`, `WMO-*`, `IGRF-14-*`, `IGRF-14-NCEI`, `WDC-DST`, `FRISSELL-2023`, `MATHEWS-1998`, `BHATTACHARYYA-2022`, `PATIL-2023`, `SUGAR-1964`, `PONYATOV-2014`, `VIDMAR-CRAWFORD-1985`, `BABIN-1997`, `GREENBERG-LABELLE-2002`, `TOMAN-1979`, `ALBRECHT-1958`, `CELESTRAK-GP`, `NASA-JPL-HORIZONS`, `ARRL-WEAK-SIGNAL`, etc.). All keys match §12 exactly.
- Source-role labels use only `direct`, `context`, `model` and `pending`. Multiple roles for a source are expressed as separate role segments; explanatory qualifiers remain in parentheses/notes. No compound or invented labels remain.
- `direct` is assigned where a source directly defines/physically supports the concept, or—only for narrowly scoped claims about an official operational service's own measurements, products, indices, orbital elements or ephemeris outputs—where authoritative official service documentation supports that limited claim (see revised §10.1/§13.2). Operational sources do not establish broader physical mechanisms, model validity or amateur applicability. Every `Established` row has at least one `direct` source consistent with these rules; rows without direct support are marked `Research-pending` or `Provisional` and carry a `pending` source role where a source gap remains. *Correction (Phase 2.3.6): earlier wording here overstated direct-support verification; the Phase 2.3.5 audit identified source-type/scope mismatches (MAJ-1/MAJ-2/MAJ-3), remediated in Phase 2.3.6; full-text verification limitations remain.*
- Shorthand and author-year references in §10.2 were normalized to canonical source keys; `ITU-P.*` references in scope summaries normalized.
- §13.2 distinguishes structural entries (no scientific citation required; contextual sources allowed and labelled `context`) from physical/domain concepts and requires canonical keys with canonical roles and a consistent knowledge status.

### 3.2 Entries marked research/evidence pending

- `CON-NEAR-GROUND-PROPAGATION`: `Research-pending`; context/model sources only; `pending` direct height-gain/near-ground definition source.
- `CON-ATMOSPHERIC-TURBULENCE`: `Research-pending`; context/model sources only; `pending` direct small-scale turbulence definition/physics source.
- `CON-SOLID-PRECIPITATION`: `Provisional; research_pending`; solid/mixed-phase parameterization source pending.
- `CON-AURORAL-SCATTER`: `Research-pending`; `NOAA-OVATION` is driver context only; direct scatter source pending.
- `CON-IONOSPHERIC-SCATTER`: `Research-pending`; `ITU-P.844-1`/`ITU-P.531-16` are context only; direct definitional/amateur evidence and prediction method pending.
- `CON-IONOSPHERIC-BACKSCATTER`: `Provisional; research_pending`; no direct source key in §12; radar/amateur observation claims require an evidence record.
- `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`: `Provisional; research_pending`; `ITU-P.533-14` equatorial-instability note as context; direct gradient/effects source pending.
- `CON-METEOROID-FLUX`: `Research-pending; scope-limited`; `ITU-P.843-1` flux context; external astronomical shower data source not registered.
- `CON-AIRCRAFT-SCATTER`: `Research-pending`; `ITU-P.528-5`/`ITU-P.2041-1` are adjacent-service context only; direct aircraft-scatter evidence/validation pending.
- `CON-AIRCRAFT`: `Research-pending`; no direct RCS/object source key in §12.
- `CON-SCATTER-GEOMETRY`: `Research-pending`; context/model geometry sources only; direct general scatter-geometry definition source pending.
- `CON-SATELLITE-RELAY-PATH`: `Research-pending; scope-limited`; segment propagation models available; direct architecture definition source pending.
- `CON-LUNAR-REFLECTION-SCATTERING`: `Research-pending`; `ARRL-WEAK-SIGNAL` is amateur EME context only; direct quantitative lunar-scattering source pending.
- `CON-SOLAR-RADIO-BURST`: `Research-pending`; `NOAA-GOES-XRAY` is flare/context only; direct solar radio-burst source pending.
- `CON-EME`: `Established path geometry only (ephemeris)`; `NASA-JPL-HORIZONS` supports lunar ephemeris/geometry only; RF lunar reflection/scattering mechanism remains `research_pending` under `CON-LUNAR-REFLECTION-SCATTERING` (added in Phase 2.3.6; `pending` source role records the RF mechanism gap).

`pending` (missing source aspect), `research_pending` (knowledge/source status of the entry) and `EVIDENCE-NOT-ASSESSED` (capability cell not reviewed) are explicitly distinct in §10.1 and §13.2. All capability cells remain `EVIDENCE-NOT-ASSESSED` unless a family document records an assessed cell with evidence.

### 3.3 Citations intentionally not added

- No direct citation was invented for aircraft scatter/RCS, lunar EME scattering, ionospheric backscatter, solid-precipitation parameterization, solar radio bursts or other pending entries.
- No adjacent-service ITU-R recommendation was presented as direct validation of an amateur mechanism.
- Negative model-availability statements were qualified as dated/scoped review findings, not universal facts; no exhaustive literature review is claimed.

## 4. Scientific issues corrected

1. **`CON-RADIO-HORIZON`/geometry split:** radio horizon, Earth curvature and effective Earth radius/factor are separate concepts, consistent with ITU-R P.310-11 B3/C16/C17.
2. **`CON-IONOSPHERIC-REFRACTION`:** general ionized-medium refraction mechanism, distinct from specific skywave/trans-ionospheric modes; traditional “ionospheric reflection” retained as alias/approximation.
3. **`CON-SPORADIC-E`:** global phenomenon occurrence explicitly separated from ITU-R P.534-6 ±60° geomagnetic model scope and low-latitude Es/TEP caveat.
4. **`CON-HYDROMETEOR-SCATTERING`:** restricted to scattering; absorption (`CON-ABSORPTION`) and combined rain attenuation (`CON-RAIN-ATTENUATION`) separated with relationships and corrected wording.
5. **Precipitation/rain scatter hierarchy:** `CON-RAIN-SCATTER specializes CON-PRECIPITATION-SCATTER`; both `realized_by CON-HYDROMETEOR-SCATTERING` and `contrasts_with CON-RAIN-ATTENUATION`.
6. **Ionospheric scatter hierarchy:** `CON-IONOSPHERIC-SCATTER` is a broad umbrella spanning HF–UHF and forward/side/back geometries; `CON-IONOSPHERIC-BACKSCATTER` specializes it by backscatter geometry (provisional); `CON-EQUATORIAL-HF-SCATTERING` specializes it for equatorial HF paths; shared parent classification does not imply identical physical conditions or models.
7. **Doppler shift vs spread:** `CON-DOPPLER-SHIFT` is the general frequency shift/frequency offset; `CON-DOPPLER-SPREAD` is statistical spread; they `contrasts_with` each other; `CON-IONOSPHERIC-DOPPLER` specializes `CON-DOPPLER-SHIFT`, while ionospheric spectral broadening is assessed under `CON-DOPPLER-SPREAD`.
8. **Trans-horizon:** `CON-TRANS-HORIZON-PROPAGATION` umbrella excludes ducting (P.310-11 C26); `CON-TROPOSCATTER` (`realized_by CON-SCATTERING`) and `CON-TROPOSPHERIC-LAYER-REFLECTION` (`realized_by CON-REFLECTION`) specialize it; `CON-TROPOSPHERIC-DUCTED contrasts_with` it.
9. **Geomagnetic activity vs ionospheric storm:** `CON-GEOMAGNETIC-ACTIVITY` environmental driver; `CON-IONOSPHERIC-STORM` response phenomenon `driven_by` it.
10. **Radio-noise source hierarchy:** `CON-RADIO-NOISE-SOURCES` is a representative (non-exhaustive) parent `composed_of` four children; children `part_of` parent; `CON-NOISE` is received noise environment/effect, not a source; atmospheric gas/cloud/rain/Earth emission noise is noted as not a separate child.
11. **Frequency/model applicability:** model ranges are labeled as model applicability, not physical boundaries (`CON-CLOUD-FOG-ATTENUATION`, `CON-IONOSPHERIC-SCINTILLATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-ATMOSPHERIC-GAS-ATTENUATION`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`); four-way separation required in §10.4/§13.4/Brief §4.3.
12. **Negative model-availability claims:** `CON-EME` and §11 items 2, 7, 8 qualified with date/scope and distinction between no dedicated ITU-R recommendation and no scientific model; no exhaustive-review claim.
13. **Supporting clarifications:** `CON-PATH-DIRECT` wording; `CON-NVIS`/`CON-HIGH-ANGLE-SKYWAVE`; scintillation frequency/elevation caveats; `CON-EQUATORIAL-PLASMA-BUBBLE` IRI proxy caveat; `CON-TROPOSPHERIC-RADIO-DUCT` evaporation-duct/BABIN-1997 role; NOAA SOLAR-1/ACE/IMAP vs historical DSCOVR status; structural-property citation policy; Catalog `MET` vs validation metric definitions; illustrative `MOD-*` example.
14. **Markdown fixes:** catalog §2.2 rule 1 and §5 `driven_by` row corrected; this report's malformed table row corrected; table pipe counts verified.

## 5. Items deferred to family research or Scientific Evidence Framework

- Detailed per-concept definitions, frequency/band applicability matrices, regional band-plan distinctions and educational content: deferred to the seven planned `docs/catalog/` family documents (not created).
- Full `CAP-*` assessment cells, `MOD-*` model records, `EVD-*` validation claims and `MET` instance records: not populated; all unassessed cells remain `EVIDENCE-NOT-ASSESSED`. No capability, prediction or validation claim was strengthened.
- Detailed evidence vocabulary, validation procedures, validation metric definitions, uncertainty/confidence semantics, review workflow and claim-approval rules: remain delegated to planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; catalog retains minimal status methodology, `MET` metric definitions/boundaries and source register.
- Source gaps listed in §3.2 require research/evidence assessment; they are not resolved by assumption.

## 6. Remaining blockers and unresolved ambiguities

- No blocking documentation, authority or source-role conflict is known in the inspected files after the Phase 2.3.4 final governance remediation; the subsequent Phase 2.3.5 independent audit found three Major evidence/taxonomy findings (MAJ-1–MAJ-3) and eight Minor findings (MIN-1–MIN-8), which were addressed in the Phase 2.3.6 remediation (see `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md`). The Product Brief, Catalog, `AGENTS.md` and both README files agree on six dimensions, `MET`, Provider Integration Status, catalog authority/status and repository documentation state. Full-text source verification limitations remain explicit; the catalog is not claimed scientifically validated.
- Remaining unresolved scientific ambiguities (explicitly preserved): ionospheric ducting vs chordal hop; TEP mechanisms/predictability; Sporadic E day-to-day variability; equatorial spread F/plasma bubbles/scintillation short-term prediction; tropospheric duct/layer-reflection prediction; solid precipitation; aircraft scatter; EME lunar scattering; meteor flux/spatial shower data; long-delayed echoes; multi-segment/mixed-path composition; operational-report bias; metric boundaries; service-model amateur suitability.
- Structural exceptions remain deliberate: 7 path architecture classes, 2 cross-cutting property entries and 1 application-context entry carry stable `CON-*` IDs but are not physical/domain concepts and are excluded from the 129-concept count.
- Planned family documents and future Scientific Evidence Framework remain uncreated; no placeholders were added.
- Internal links in `docs/PROPAGATION_CATALOG.md` resolve in the working tree. The catalog and research drafts remain untracked in git as in the prior state, so version-control inclusion must be handled when the documentation set is committed.

## 7. Cumulative files changed across remediation phases

*Cumulative list across the remediation history; a file may have been changed in more than one phase, and entries are annotated by phase where practical. This report does not list separate audit/remediation files created in other phases (e.g., the Phase 2.3.5 audit or Phase 2.3.6 report).*

- Modified: `docs/PROPAGATION_CATALOG.md` — Phase 2.3.2 remediation; Phase 2.3.4 source-role/count/scope amendments; Phase 2.3.6 evidence/taxonomy remediation; Phase 2.3.8 documentation cleanup (§12.3 `ITU-P.1407-8` description, header change record, §13.1 versioning policy).
- Modified: `docs/PRODUCT_BRIEF.md` — Phase 2.3.2 product-authority/catalog-state alignment; Phase 2.3.4 validation-metric definition clarification.
- Modified: `docs/README.md` — Phase 2.3.2 documentation index alignment; Phase 2.3.4/2.3.6 documentation-status, family-scope and report-index wording.
- Modified: `README.md` (repository root) — Phase 2.3.4 repository-wide authority/taxonomy alignment.
- Modified: `AGENTS.md` — Phase 2.3.4 repository-wide taxonomy/authority/terminology alignment.
- Created/updated: `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md` — created Phase 2.3.2; updated Phase 2.3.4 and Phase 2.3.6; §7/heading and cumulative phase annotations updated Phase 2.3.8.
- Unchanged across remediation phases: historical research drafts in `docs/drafts/` (`PHASE_2_1_TAXONOMY_DISCOVERY.md`, `PHASE_2_2_1_FINAL_TAXONOMY_RECONCILIATION.md`, `PRODUCT_BRIEF_PROPOSAL.md`, `README.md`), `LICENSE`.
