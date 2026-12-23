# Phase 2.3.7 — Independent Final Catalog Closure Audit

> **Audit date:** 2026-12-23  
> **Status:** Independent audit report (audit only)  
> **Scope:** Current repository state of the Propagation Desk documentation baseline before Family Documents.  
> **Repository change during this audit:** This report was created only. No existing file was modified; no commit or push was performed.

## 1. Executive verdict

**ACCEPTED WITH MINOR FINDINGS**

- **Critical findings:** 0
- **Major findings:** 0
- **Minor findings:** 3 (CLOSURE-MIN-1 through CLOSURE-MIN-3)
- **Informational observations:** 4 (CLOSURE-INFO-1 through CLOSURE-INFO-4)

Phase 2.3.5 Major findings **MAJ-1, MAJ-2 and MAJ-3 are resolved** in the current catalog. The Phase 2.3.6 remediation correctly clarified operational-source governance, narrowed affected definitions to source-supported scopes, completed Doppler shift/spread separation, and preserved the stable taxonomy. All prior Minor findings MIN-1 through MIN-7 are resolved; **MIN-8 is partially resolved** because the new change record has date, affected IDs, rationale, sources and review status, but does not identify the editor or reviewer or state a complete changed-section/versioning rule required by §13.1. This is a limited change-control documentation gap, not a taxonomy or evidence-governance blocker.

The catalog is accepted as the stable **conceptual and taxonomic baseline** for the Family Documents. The acceptance is not a claim of complete scientific validation: full-text source verification remains partial, as documented in §10. The three Minor findings can be corrected during normal documentation maintenance without reopening the taxonomy or blocking Family Documents.

## 2. Methodology and files inspected

### 2.1 Files inspected

- `AGENTS.md`
- `README.md` (repository root)
- `docs/PRODUCT_BRIEF.md`
- `docs/README.md`
- `docs/PROPAGATION_CATALOG.md`
- `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md`
- `docs/drafts/PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md` (treated as historical evidence, not proof)
- `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md` (treated as remediation evidence, not proof)
- Historical research drafts inspected only for traceability; they were not modified.

### 2.2 Method

1. Parsed the actual §10.2 table and checked counts, family assignments, identifier uniqueness, references, source-key resolution, source-role labels and statuses.
2. Inspected the exact definitions, source annotations and relationships for all MAJ-1/MAJ-2/MAJ-3 and MIN-1–MIN-8 affected concepts, plus structural entries and §10.1/§13.1/§13.2 governance.
3. Independently inspected public source material relevant to closure:
   - ITU-R P.1407-8 public official/PDF excerpts (Doppler-shifted multipath components; delay-Doppler spread function/Doppler frequency).
   - ITU-R P.531-16 public scope and TOC/§4.6 excerpts (Doppler effects due to non-linear polarization rotations/time delays; TEC rate of change due to ray-path direction and ionosphere).
   - ITU-R P.310-11 public excerpts (C26–C33 definitions), P.533-14 public excerpts (scope/§10.3/Attachment 1), P.371-9 public TOC/snippets (sunspot/Index F), P.2146-0 public scope (≤100 GHz, wind 0.5–25 m/s, non-grazing).
   - `FRISSELL-2023` open-access full-text passages (flare EUV/X-ray D-region absorption/HF fade; SEP/PCA high-latitude effects; geomagnetic storms/solar-wind coupling; auroral-zone particle precipitation context).
   - `GREENBERG-LABELLE-2002` Crossref metadata/abstract and public full-text excerpt (single-receiver HF method; nighttime auroral D-region electron-impact ionization by auroral electrons).
   - Official NASA/JPL Horizons public metadata/quantity documentation for ephemeris/sub-observer geometry context.
   - Crossref metadata for `VIDMAR-CRAWFORD-1985`, `GREENBERG-LABELLE-2002`, `FRISSELL-2023`.
4. Checked change-control metadata, historical remediation-report wording, repository authority consistency, internal links, Markdown tables, stale terminology, historical-draft mtimes and absence of prohibited instance records/placeholders.
5. Live HTTP fetches of the ITU recommendation pages returned a **244 “Request Rejected”** web-application-firewall response during this audit; ITU content was therefore inspected through public ITU excerpts/search results and existing source-register metadata, not through a fresh complete official page download. This limitation is recorded in §10 and applied when classifying verification status.

## 3. MAJ-1, MAJ-2 and MAJ-3 closure assessment

### 3.1 MAJ-1 — operational source governance: **Resolved**

`docs/PROPAGATION_CATALOG.md` §10.1 (lines 436–444) and §13.2 (lines 844–852) now explicitly distinguish:

- scientific/definitional `direct` support requiring standards or peer-reviewed literature; and
- official operational/observational documentation as `direct` only for narrowly scoped claims about its own measurements, products, indices, orbital elements or ephemeris outputs.

Operational sources are explicitly barred from establishing broader physical mechanisms, model validity or amateur applicability. Mixed-scope entries are explicitly permitted to combine a narrowly scoped Established claim with a `research_pending` aspect.

Verification by concept:

| Concept | Current treatment | Closure assessment |
| --- | --- | --- |
| `CON-GEOMAGNETIC-ACTIVITY` (line 530) | Definition limited to Kp/Dst activity indices, NOAA G-scale storm definitions and geomagnetic storms driven by solar-wind/IMF coupling. `FRISSELL-2023` peer-reviewed review provides direct scientific support for storms/solar-wind coupling; `NOAA-KP`, `WDC-DST`, `NOAA-SCALES` are direct only for their own index/scale products. `Ap` was removed from the definition. Status: `Established; operational index definitions; short-term prediction-limited`. | Resolved. |
| `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` (line 550) | Definition limited to flare EUV/X-ray D-region ionization/collisional absorption and dayside HF blackout; LF/VLF phase effects deferred. Direct: verified `FRISSELL-2023` review and narrow `NOAA-GOES-XRAY` product; `NOAA-DRAP` is model; `NOAA-SCALES`/`ITU-P.533-14` context. | Resolved. |
| `CON-POLAR-CAP-ABSORPTION` (line 551) | Definition limited to SEP-associated polar-cap D-region absorption/high-latitude effects; direct `FRISSELL-2023` verification and narrow `NOAA-GOES-PROTON` product; `NOAA-DRAP` model; `NOAA-SCALES` context. | Resolved. |
| `CON-ORBITAL-OBJECTS` (line 593) | Definition limited to orbital objects and their GP element-set representations/format/catalog-transition claims; physical orbital dynamics beyond GP is context. `CELESTRAK-GP` is direct only for its own GP element-set/format data; `NASA-JPL-HORIZONS` context. Status: `Established; operational GP element-set scope; data-accuracy limited`. | Resolved. |
| `CON-MOON` (line 590) | Definition limited to lunar distance/orbit/phase/libration/orientation/ephemeris geometry; surface/regolith is separate context (`ITU-P.2170-0 Part C`, `CON-LUNAR-REGOLITH`). `NASA-JPL-HORIZONS` direct only for ephemeris/geometry outputs. Status: `Established; ephemeris/geometry scope`. | Resolved. |
| `CON-EME` (line 588) | Explicitly separates lunar ephemeris/geometry (direct `NASA-JPL-HORIZONS`) from RF lunar reflection/scattering/path loss, which is stated **NOT established by ephemeris** and tracked as `research_pending` under `CON-LUNAR-REFLECTION-SCATTERING`. `pending` role added; `ITU-P.2170-0` context/scope exclusion. Status: `Established path geometry only (ephemeris); RF mechanism research_pending; prediction/validation limited`. | Resolved; the mixed-scope rule in §10.1 explicitly covers this. |

Source-register §12.4 rows for `NOAA-DRAP`, `NOAA-GOES-XRAY`, `NOAA-GOES-PROTON`, `NOAA-SOLAR-WIND`, `NOAA-KP`, `NOAA-SCALES`, `WDC-DST`, `NASA-JPL-HORIZONS` and `CELESTRAK-GP` now include their operational/own-product scope limitations. The catalog change record (line 14) records the affected IDs and source updates.

### 3.2 MAJ-2 — direct-source scope: **Resolved**

| Concept | Current definition/scope and direct support | Closure assessment |
| --- | --- | --- |
| `CON-DOPPLER-SHIFT` (line 602) | Definition distinguishes observed channel frequency offset from the physical Doppler effect and limits explicitly covered contexts to P.1407-8 motion-induced multipath components, P.531-16 ionospheric Doppler effects and P.533-14 HF bulk-motion context. `P.1407-8` and `P.531-16` direct roles are explicitly qualified public-scope/public-excerpt-limited; P.533 is context. Status: `Established; channel-effect definition; source-context-limited`. | Resolved. |
| `CON-NOISE` (line 605) | Definition now covers external radio-noise environment only; receiver-generated noise explicitly moved outside the propagation-channel concept to station/reception context/MET boundary. P.372-18 direct/model support is appropriate for external noise. | Resolved. |
| `CON-AURORA` (line 547) | Definition narrowed to auroral-zone ionization and HF absorption associated with precipitating auroral electrons, explicitly excluding optical aurora morphology and general magnetospheric particle acceleration as unsupported by registered sources. Greenberg & LaBelle (2002) direct title/abstract plus public full-text excerpt support auroral HF absorption and electron-impact ionization context; full article not accessed. FRISSELL-2023 is context; NOAA-OVATION model. Status: `Established; auroral-zone ionization/absorption scope; broader aurora context limited`. | Resolved; definition is now appropriately scoped. |
| `CON-SOLAR-ACTIVITY` (line 529) | Definition maps solar-activity indices to ITU-P.371-9 (public TOC/snippets confirm sunspot/Index F), flare/EUV/X-ray/CME/SEP/solar-wind drivers to verified `FRISSELL-2023` passages, and operational X-ray/solar-wind products to their own measurement scope. Status: `Established; forecast-limited`. | Resolved. |
| `CON-IONOSPHERIC-ABSORPTION` (line 532) | Definition narrowed to D-region-dominated collisional absorption of HF/MF signals with empirical methods and D-region model context; E/F-region absorption and detailed collision-frequency physics deferred. Direct `FRISSELL-2023` D-region absorption/HF-fade support verified; P.533/P.1147 methods and NOAA-DRAP model are appropriately scoped. Status: `Established; empirical D-region/HF-MF scope; prediction-limited`. | Resolved. |
| `CON-SEA-SURFACE` (line 482) | Definition narrowed to wind/roughness-dependent sea-surface/maritime environment with direct model evidence limited to ITU-P.2146-0 bistatic scattering/coherent reflection domain (≤100 GHz, wind 0.5–25 m/s, non-grazing); other sea-surface propagation deferred to Family 02. Public P.2146-0 scope confirms those limits. Status: `Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent`. | Resolved; does not downgrade the general environmental phenomenon, only scopes model evidence. |

### 3.3 MAJ-3 — Doppler taxonomy: **Resolved**

- `CON-DOPPLER-SPREAD` (line 601) preferred name is **Doppler spread**, not “Doppler shift/spread.” Its definition covers statistical dispersion/width of Doppler-shifted multipath components, distinct from net Doppler shift, and explicitly states `CON-IONOSPHERIC-DOPPLER` is a frequency-shift specialization of `CON-DOPPLER-SHIFT`, not of spread.
- `CON-DOPPLER-SHIFT` (line 602) remains the stable frequency-shift concept. Its definition cleanly distinguishes the physical Doppler effect (mechanism) from observed frequency offset (channel effect), states its verified source contexts, and preserves `contrasts_with CON-DOPPLER-SPREAD`.
- `CON-IONOSPHERIC-DOPPLER` (line 564) `specializes CON-DOPPLER-SHIFT`. Its wording is qualified: “associated with time-varying TEC/phase path and polarization/time-delay effects,” with relative ionospheric change vs ray-path/satellite geometry explicitly deferred to Family 03 verification. The direct P.531-16 note says public scope/excerpt verified, full clause unverified; status is `Established; source-clause/attribution limitation`.
- §2.3 (line 93), §5 (`contrasts_with`, line 221), §11 item 17 (line 679), `docs/README.md` (line 108), and `docs/PRODUCT_BRIEF.md` D6 use separate shift/spread language. No current concept row, alias, relationship example or planned-family scope uses the old combined “Doppler shift/spread” label; the phrase survives only as historical finding wording in `PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md` and the finding-disposition text of `PHASE_2_3_6_REMEDIATION_REPORT.md`, not as a current concept label.

**MAJ-3 resolved.**

## 4. Status of all eight previous Minor findings

| Prior finding | Current status | Independent verification |
| --- | --- | --- |
| **MIN-1** | Resolved | `CON-HYDROMETEOR-SCATTERING` (line 510) no longer contains the self-referential `causes` “scattering” clause; it states hydrometeors are the scattering medium and `CON-PRECIPITATION-SCATTER` `realized_by` `CON-HYDROMETEOR-SCATTERING`. |
| **MIN-2** | Resolved | `CON-IONOSPHERIC-SCINTILLATION` (line 558) removes “strongest at VHF–L-band/low-microwave” and “up to at least 12 GHz” universal claims; it distinguishes P.531-16 public general scope and scintillation-section observations and defers exact frequency/elevation/model validity to Family 03. |
| **MIN-3** | Resolved | `CON-TROPOSPHERIC-SCINTILLATION` (line 516) labels “SHF/EHF Earth-space low-elevation paths” as typical/model applicability, explicitly not a physical boundary. |
| **MIN-4** | Resolved | `CON-AURORAL-ABSORPTION` (line 549) removes the riometer claim; records single-receiver HF measurement/modeling context and defers other methods to Family 03/observations. |
| **MIN-5** | Resolved | `CON-RAIN` (line 506) removes the unverified drop-size statistics claim and states drop-size distribution is not directly documented in registered sources. |
| **MIN-6** | Resolved | `CON-TERRAIN` (line 474) restricts direct support to P.1058-2/P.1511-3 topographic databases/data, keeps obstruction/shadowing geometry as model/context, and records a scope-limited status. |
| **MIN-7** | Resolved | `PHASE_2_3_2_REMEDIATION_REPORT.md` §3.1 (line 47) and §6 (line 103) now carry explicit Phase 2.3.6 correction notes, distinguish operational-source limits, reference the Phase 2.3.5 findings/Phase 2.3.6 remediation, and do not claim complete scientific validation. Historical traceability is preserved. |
| **MIN-8** | **Partially resolved** | The catalog now has a top-level Change record (§ header lines 12–14), but it does not identify an editor or reviewer, does not enumerate all changed sections/aliases completely, and does not state the v1.0 amendment/versioning rule. This does not block taxonomy/evidence closure but is **CLOSURE-MIN-2** below; `PHASE_2_3_6_REMEDIATION_REPORT.md` line 36 describing MIN-8 as fully resolved is slightly overstated. |

## 5. P.1407-8 source-register traceability assessment

**Current use:** `ITU-P.1407-8` is assigned `direct` in:

- `CON-DOPPLER-SPREAD` line 601 — “multipath Doppler-spread parameterization; public excerpt verified, full text not reviewed”;
- `CON-DOPPLER-SHIFT` line 602 — “motion-induced Doppler-shifted multipath components; public excerpt verified, full text not reviewed”.

**Independent content check:** Public ITU-R P.1407-8 excerpts confirm that multipath signal components “can be Doppler shifted by different amounts due to the movement of the mobile or of reflecting objects,” that the multipath phenomenon is represented in delay/Doppler frequency/power dimensions, and that the delay-Doppler spread function/Doppler frequency axis is part of the parameterization. This supports the Doppler-shift and Doppler-spread aspects attributed to it. Complete P.1407-8 text was not read; row annotations explicitly record public-excerpt verification and full-text limitation.

**Register discrepancy:** `docs/PROPAGATION_CATALOG.md` §12.3 source row for `ITU-P.1407-8` (line 756) still says only “Multipath nature, statistical parameters, correlation examples” and does **not** document Doppler shift, Doppler spread/delay-Doppler characterization. The catalog change record line 14 says “`ITU-P.1407-8` and `ITU-P.531-16` scope notes clarified”; the row-level annotations were clarified, but the §12.3 `Supports` cell was not. This is **CLOSURE-MIN-1**: a limited source-register traceability wording omission, not a Major defect, because the source key, title/version metadata, direct-row qualifications and actual public excerpt are all present and the definitions themselves are correct.

**Smallest correction:** update the §12.3 `ITU-P.1407-8` `Supports` cell to state multipath characterization including Doppler-shifted components and delay-Doppler/Doppler-spread parameterization (and retain the existing parameterization/not-path-specific limitation); align the change-record/Phase 2.3.6 wording to distinguish row annotations from §12 register updates. No ID/definition change is required.

## 6. P.531-16 ionospheric Doppler assessment

**Current use:** `CON-IONOSPHERIC-DOPPLER` line 564 assigns `direct: ITU-P.531-16 (Doppler effects and TEC rate of change; public scope/excerpt verified, full clause unverified)` and retains `specializes CON-DOPPLER-SHIFT`. Its definition says “associated with time-varying TEC/phase path and polarization/time-delay effects” and explicitly leaves relative ionospheric change vs ray-path/satellite geometry to Family 03 verification. `CON-DOPPLER-SHIFT` line 602 also cites P.531-16 for ionospheric Doppler effects, with public-scope-only verification.

**Public material verified:**

- ITU-R P.531-16 scope lists ionospheric propagation effects including “Doppler effects due to non-linear polarization rotations and time delays” and a frequency scope of 0.1–12 GHz or above critical frequency to several tens of GHz.
- Public contents list §4.6 “TEC rate of change”, and public excerpts state the observed TEC rate of change is due in part to change of ray-path direction and in part to change in the ionosphere itself. This supports association with time-varying TEC/ray path and time-delay/polarization effects at a general level.

**Not verified from primary text:** The complete P.531-16 Doppler/§4.6 text and equations were not independently retrieved (ITU web fetch returned a 244 WAF rejection; no complete PDF was obtained). Public material does not independently verify a specific frequency-shift equation or a one-to-one attribution of Doppler shift solely to ionospheric motion; it explicitly includes ray-path/satellite geometry effects in TEC rate of change. The catalog row correctly labels this as a source-clause/attribution limitation rather than claiming full-clause verification.

**Assessment:** The qualified definition and specialization relationship are scientifically appropriate and honestly bounded. No Major or Minor defect is identified here; the remaining full-clause verification belongs to Family 03 and is recorded as **CLOSURE-INFO-2**. Any future Family 03 text should inspect P.531-16 §4.6 and its Doppler section before attributing magnitudes or separating ionospheric motion from geometry.

## 7. Change-control and versioning assessment

`docs/PROPAGATION_CATALOG.md` §13.1 line 833 requires main catalog version changes to record: **date, editor/reviewer, changed sections, rationale, affected IDs/aliases, source updates and review status**.

The header Change record (lines 12–14) provides date, affected IDs, rationale, source updates and review status (“pending next independent audit”), but:

- **no editor/reviewer identification** is recorded in the catalog or in `PHASE_2_3_6_REMEDIATION_REPORT.md`;
- **changed sections** are only partially identified (§10.1/§13.2 and affected IDs; §2.3, §5, §10.2 rows, §12.4 source notes and §13.4 are not listed);
- **aliases** are not explicitly recorded (notably no preferred-name/alias field record for `CON-DOPPLER-SPREAD` beyond the change record note);
- no explicit **amendment rule** explains why the catalog remains `v1.0` despite added stable ID `CON-DOPPLER-SHIFT` and amendments. Retaining `v1.0` is defensible because the approved taxonomy dimensions, existing stable IDs (no renames/removals) and structural exceptions are unchanged, but the policy should be stated or a version increment rule adopted.

This is **CLOSURE-MIN-2** (limited change-control metadata/versioning clarity). It does not undermine taxonomy or evidence reliability and does not require a major version increment; the smallest fix is to add editor/reviewer, complete changed-section/alias fields, and state the v1.0 amendment policy (or adopt an explicit version bump rule). `PHASE_2_3_6_REMEDIATION_REPORT.md` line 36 should then be read as MIN-8 **partially resolved** until those fields exist.

## 8. Historical report consistency assessment

### 8.1 `PHASE_2_3_2_REMEDIATION_REPORT.md`

- Header (lines 3–7) correctly says the record is updated by Phase 2.3.4 and Phase 2.3.6, lists cumulative files remediated, keeps historical drafts unchanged, and records no commit/push.
- §3.1 (line 47) now includes the explicit correction for earlier direct-support overstatement and references the Phase 2.3.5 findings/Phase 2.3.6 remediation; full-text limitation remains visible.
- §3.2 lists 15 pending/research-pending entries, including `CON-EME`; counts and descriptions match the current catalog's 15 pending rows (14 no-direct pending/provisional/research-pending entries plus `CON-EME` mixed geometry/RF-pending).
- §6 (line 103) now clearly separates chronology: post-Phase 2.3.4 state, Phase 2.3.5 findings (3 Major, 8 Minor), Phase 2.3.6 remediation, and remaining verification limitation/open ambiguities. This resolves the chronology concern.
- **§7 (lines 109–117) “Files changed”** is a cumulative list spanning the remediation history, not files changed in one phase: `PRODUCT_BRIEF.md`, `README.md` and `AGENTS.md` were changed in Phase 2.3.4, while Phase 2.3.6 changed the catalog, this report and `docs/README.md` (and earlier phases changed other listed files). The list is not false as a cumulative record, but the heading/wording does not state the phase scope; this is **CLOSURE-MIN-3** (documentation clarity only). Recommendation: label the section “Cumulative files changed across remediation phases” and annotate phase-specific changes if the report is updated in future maintenance. Do not alter historical drafts.

### 8.2 `PHASE_2_3_6_REMEDIATION_REPORT.md`

- It accurately reports resolved MAJ-1/2/3 and MIN-1–7 changes, source uses, QA counts (139/129; 115 direct rows; 110 Established all with direct; 15 pending/research-pending), and primary-source limitations (FRISSELL complete open-access text; Greenberg abstract/public excerpt; ITU excerpts; no complete ITU PDFs). It does not claim complete scientific validation.
- Line 36 describes MIN-8 as “Resolved”; the current catalog has a change record but lacks editor/reviewer/completed fields, so **MIN-8 is partially resolved** as noted in §7. Line 14 of the catalog change record says P.1407-8/P.531-16 “scope notes clarified”; P.1407-8 §12.3 `Supports` is still incomplete (CLOSURE-MIN-1). These are wording/accuracy qualifications, not a reversal of MAJ closure.

## 9. Global structural and documentation QA

Independently verified on the current files:

| Check | Result |
| --- | --- |
| `CON-*` definitions | **139 unique**: 129 §10.2 physical/domain concepts + 7 `CON-PATH-*` classes + 2 cross-cutting property entries + 1 application-context entry (§10.5) |
| §10.2 rows / family counts | **129** rows: Family 01 30; 02 24; 03 45; 04 8; 05 9; 06 13 |
| Duplicate/orphan IDs | None; all `CON-*` references resolve to defined identifiers (regex artifacts `CON-PATH-*` wildcard and `CON-SPOTS` substring excluded) |
| §12 source keys | **94 unique keys**; all source-key tokens in §10.2 resolve to §12; no unknown key tokens |
| Source roles | Only canonical `direct`, `context`, `model`, `pending`; 115 rows with `direct`, 84 with `context`, 67 with `model`, 15 with `pending`; no compound/invented roles |
| Knowledge status / pending | 110 rows contain `Established`; all 110 have at least one `direct` source; 15 rows have `pending` roles and all 15 carry `research_pending` status; no pending/research mismatch; 14 no-direct rows are pending/provisional/research-pending; `CON-EME` is mixed geometry-Established/RF-research-pending |
| Status vocabulary separation | `pending`, `research_pending` and `EVIDENCE-NOT-ASSESSED` remain distinct; no capability/validation claim strengthened; no unsupported `CAP-*`, `MOD-*`, `EVD-*` or `MET-*` instance records (the `CAP-ABSORPTION` regex hit is a substring of `CON-POLAR-CAP-ABSORPTION`, not an ID; only 8 CAP definitions exist; 12 MET definitions are catalog metric definitions) |
| Six dimensions | Six conceptual dimensions including Channel Effects and Impairments are consistent across `PROPAGATION_CATALOG.md`, `PRODUCT_BRIEF.md`, `AGENTS.md`, both READMEs and authority language; no five-dimension or planned-catalog/provider-availability stale terminology found (only legitimate “planned family documents” statements) |
| Authority and repository docs | Product Brief/Catalog/`docs/README.md` authority and existing-vs-planned status agree; `AGENTS.md` points to existing catalog; `docs/README.md` indexes Phases 2.3.2/2.3.5/2.3.6 records; root README and Product Brief reflect existing canonical catalog baseline and planned family/companion documents |
| Links and Markdown | All internal links in inspected current docs resolve; all tables have consistent pipe columns |
| Historical material | `PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md` and historical research drafts are unchanged (mtimes preserve pre-remediation state); no placeholders, code, or Family Documents created |
| Change-control/index | Change record exists with date/affected IDs/rationale/sources/review status; documentation-index completeness is present; missing editor/reviewer and complete changed-section/versioning fields are CLOSURE-MIN-2; P.1407-8 register cell omission is CLOSURE-MIN-1; Phase 2.3.2 §7 scope wording is CLOSURE-MIN-3 |

## 10. Remaining source-access and scientific limitations

1. **ITU primary text access:** Complete ITU-R recommendation PDFs were not independently retrieved during this audit; direct ITU recommendation URLs returned HTTP 244 WAF rejection. Public ITU excerpts/search results were used for P.1407-8, P.531-16, P.310-11, P.533-14, P.371-9, P.2146-0, P.840-9, P.676-13 and P.2170-0. Metadata identity was established from source-register records and earlier official-page checks; no version mismatch was observed, but current live official metadata re-confirmation is not claimed.
2. **Peer-reviewed/full-text access:** `FRISSELL-2023` open-access full-text passages were inspected and verified for the specific claims assigned; it is a secondary review, not primary measurement or model validation. `GREENBERG-LABELLE-2002` Crossref metadata/abstract and a public full-text excerpt were inspected; the complete article was not accessed. Other DOI records' metadata were previously verified; full articles were not read in full. `VIDMAR-CRAWFORD-1985`, `GREENBERG-LABELLE-2002` and `FRISSELL-2023` Crossref titles/venues/dates were rechecked in this audit.
3. **Qualified clauses that remain primary-text verification tasks:** P.531-16 Doppler/§4.6 full clause and any explicit TEC-to-Doppler equation; P.1407-8 full text beyond public delay-Doppler/Doppler excerpts; Greenberg & LaBelle full auroral ionization/absorption analysis; P.371-9 full index derivation for F10.7/Index F; P.533/P.1147 absorption methodology details; NASA/JPL Horizons ephemeris/libration-output details beyond public metadata/quantity documentation. These are explicitly qualified/limited in affected rows or global governance and are not claimed fully verified.
4. **Operational sources:** Operational NOAA/WDC/NASA-JPL/CelesTrak pages are treated as authoritative only for their own products/measurements/indices/orbital-element/ephemeris outputs, not as peer-reviewed validation of physical mechanisms or amateur suitability. Source-register limitations now state this.
5. **Legitimate scientific uncertainty:** §11 items 1–19 remain open and intact (ionospheric ducting vs chordal hop; TEP; Sporadic E; ESF/EPB/scintillation short-term prediction; tropospheric duct/layer reflection; solid precipitation; aircraft scatter; EME lunar reflection/scattering; meteor flux/showers; long-delayed echoes; mixed-path composition; category-5 report bias; metric boundaries; service-model amateur suitability; NOAA solar-wind continuity; D-region/topside modeling; precipitation static/high-power modification boundaries; Doppler/terminology boundaries). The 15 pending/research-pending rows remain visibly not Established and do not imply absence of phenomena.
6. **No scientific validation claim:** The catalog is accepted as a conceptual/taxonomic baseline with traceable references and explicit limits, not as a fully scientifically validated model or universally validated amateur prediction reference.

## 11. Critical, Major, Minor and Informational findings

### Critical findings

**None.**

### Major findings

**None.**

### Minor findings (3)

**CLOSURE-MIN-1 — ITU-P.1407-8 source-register `Supports` cell does not document the Doppler/delay-Doppler support used by direct roles.**

- **Exact reference:** `docs/PROPAGATION_CATALOG.md` §12.3 line 756 (`ITU-P.1407-8` row); direct usages at §10.2 lines 601 (`CON-DOPPLER-SPREAD`) and 602 (`CON-DOPPLER-SHIFT`); change record line 14; `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md` §4.
- **What is wrong:** The §12.3 `Supports` field says only “Multipath nature, statistical parameters, correlation examples,” omitting the Doppler-shifted multipath components, delay-Doppler spread function/Doppler frequency characterization, and motion-induced Doppler aspects that justify the direct roles. The change record says P.1407-8 scope notes were clarified, but the source-register cell was not updated.
- **Why it matters:** Limited source traceability: a reader of §12 cannot see why `ITU-P.1407-8` is assigned `direct` to Doppler concepts without reading §10.2 notes/public excerpt. It does not invalidate the definitions because the direct rows already qualify public-excerpt/full-text limitation and public ITU excerpts confirm the relevant content.
- **Evidence:** public P.1407-8 excerpts state signal components “can be Doppler shifted by different amounts due to the movement of the mobile or of reflecting objects” and describe the delay-Doppler spread function/Doppler frequency; current §12.3 row omits this.
- **Recommended resolution:** update the §12.3 `ITU-P.1407-8` `Supports` cell to include multipath Doppler/delay-Doppler characterization and motion-induced Doppler shifts, retaining the parameterization/not-path-specific limitation; align change-record/Phase 2.3.6 wording. No ID or definition change.

**CLOSURE-MIN-2 — Catalog change-control record is incomplete per §13.1 and the v1.0 amendment basis is unstated.**

- **Exact reference:** `docs/PROPAGATION_CATALOG.md` header lines 3–14 (especially Change record lines 12–14), §13.1 line 833; `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md` §2 MIN-8 line 36.
- **What is wrong:** The Change record lacks an identified editor/reviewer, does not enumerate all changed sections/aliases (notably §2.3, §5, §10.2 rows, §12.4 source notes, §13.4 and preferred-name/aliases for `CON-DOPPLER-SPREAD`), and gives no explicit amendment/versioning rule explaining retention of `v1.0` after adding `CON-DOPPLER-SHIFT` and modifying definitions. Phase 2.3.6 reports MIN-8 as fully resolved though it is partial under §13.1.
- **Why it matters:** Limited governance/traceability metadata; the catalog remains usable and its taxonomy/IDs are stable, but §13.1's required fields are not fully satisfied and `v1.0` amendment status could be ambiguous. Retaining `v1.0` is defensible as an amendment because dimensions/IDs were not renamed/removed; a major version increment is not required merely for amendments.
- **Recommended resolution:** add editor/reviewer identification, complete changed sections/aliases, and an explicit amendment/versioning statement (or documented version-increment policy) to the Change record; label MIN-8 partial until then. No taxonomy/ID change.

**CLOSURE-MIN-3 — Phase 2.3.2 report §7 “Files changed” does not state that it is a cumulative multi-phase list.**

- **Exact reference:** `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md` header lines 3–7 and §7 lines 109–117.
- **What is wrong:** §7 lists files modified across remediation phases (Phase 2.3.2 base, Phase 2.3.4 changes to `PRODUCT_BRIEF.md`, `README.md`, `AGENTS.md`, and Phase 2.3.6 changes to catalog/report/`docs/README.md`) without labeling them as cumulative or annotating phase-specific changes. The header “Files remediated” is also cumulative. The list is not false as a cumulative record, but its scope is ambiguous.
- **Why it matters:** Limited historical-report clarity; it could be misread as files changed only in Phase 2.3.2 or only in the last update. It does not affect the current catalog's technical accuracy.
- **Recommended resolution:** label §7 as cumulative across remediation phases and annotate phase-specific files if the report is updated; preserve historical traceability; do not alter historical research drafts.

### Informational observations (4)

**CLOSURE-INFO-1 — Remaining primary-source verification limitation (does not block).** Complete ITU PDFs/paywalled articles were not independently read; live ITU page fetches returned WAF HTTP 244 this phase; public excerpts, Crossref metadata/abstracts, official agency pages and FRISSELL open-access text were inspected as documented. No source metadata mismatch observed. This limitation is explicit in catalog §10.1/§13.2 and inherited by Family Documents/future `EVD` records.

**CLOSURE-INFO-2 — Residual clause-level verification tasks (do not block; Family research items).** P.531-16 Doppler/§4.6 full clause; P.1407-8 full text; Greenberg & LaBelle full article ionization/absorption analysis; P.371-9 full Index F derivation; P.533/P.1147/P.2146 full-text details; NASA/JPL Horizons full output documentation. Relevant rows are qualified or scoped; Family 03/02/01/05 should verify primary text before quantitative use.

**CLOSURE-INFO-3 — Legitimate open scientific uncertainties preserved (not defects).** §11 items 1–19, §3.2 provisional concepts and 15 pending/research-pending rows remain open, visibly scoped and not promoted. They properly belong to future Family Documents/evidence framework, not to catalog closure remediation.

**CLOSURE-INFO-4 — Structural/documentation integrity passed.** 139 unique IDs = 129 + 7 + 2 + 1; family counts 30/24/45/8/9/13; 94 unique source keys; 115 direct rows; 110 Established all with direct; 15 pending/research-pending; canonical roles only; no orphan IDs; links/tables valid; six dimensions and authority/Provider Integration Status/MET-vs-validation metric statements consistent; no unsupported CAP/MOD/EVD/MET instance records; no placeholders/code; historical audit/drafts unchanged.

## 12. Final recommendation

**Phase 2.3 can be closed, and Family Documents can begin** using `docs/PROPAGATION_CATALOG.md` v1.0 as the accepted conceptual and taxonomic baseline, subject to the three Minor documentation corrections above being applied in normal maintenance (none changes IDs, dimensions, definitions, or the approved taxonomy) and subject to the remaining source-verification limitations being carried into Family Documents.

- **Closure criteria met:** no Critical or Major findings remain; the three Minor findings are limited source-register/traceability and documentation-metadata issues that do not undermine the canonical taxonomy, evidence governance or overall source traceability; legitimate scientific uncertainties and incomplete full-text verification remain explicitly documented.
- **Family Documents guidance:** carry forward the §10.1/§13.2 source-type rules, the listed full-text verification limitations, the open §11 questions, the 15 pending/research-pending entries, and the distinction between physical phenomena, operational products, models, validation and amateur applicability. Do not represent the catalog as complete scientific validation.
- **No repository change beyond this report was made; no commit or push was performed.**
