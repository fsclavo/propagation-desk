# Propagation Desk — Family 03: Ionosphere

> **Status:** Final Family Document (v0.2) — accepted by the Product Owner on 2026-12-28; applies the authorized editorial cleanup (R-01–R-05) to v0.1. Follow-up independent review `PD-F03-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-03/R-04/R-05 closed; R-02 partially closed with V2-01 Minor residual recorded as non-blocking, not applied; V2-02/V2-03 informational). Open limitations F03-G-01–F03-G-18 remain; no scientific validation or capability assessment is claimed.  
> **Document scope:** Detailed Family 03 concept entries, applicability, source references/limitations, capability/evidence cells, education notes and open questions for the 45 canonical Family 03 concepts in Catalog §10.2.  
> **Authority relationship:** [`docs/README.md`](../README.md) is the documentation index; [`docs/PROPAGATION_CATALOG.md`](../PROPAGATION_CATALOG.md) (Catalog v1.0) remains authoritative for taxonomy, dimensions, stable `CON-*` IDs, roles, source keys/roles, relationships, status vocabularies and governance; [`docs/PRODUCT_BRIEF.md`](../PRODUCT_BRIEF.md) owns product scope and principles. This document owns detailed Family 03 exposition only within Catalog scope and must not redefine the Catalog.  
> **Date:** 2026-12-28 (v0.2)  
> **Source task:** `PD-F03-001` — Family 03 document development; execution output and QA record `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md`; independent review `PD-F03-002` reports `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (v0.1) and `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (follow-up v0.2); v0.2 editorial revision and acceptance 2026-12-28. Uses approved Family 01/02 template conventions (`PD-F01-002`, `PD-F01-012`) and the accepted Scientific Evidence Framework v0.2 where applicable.  
> **Basis:** Catalog v1.0 (§2.3, §4, §5, §6, §7, §8, §9, §10.1–§10.4, §11, §12, §13.2–§13.4); `PD-F01-002`; Family 01/02 documents and review outcomes; `PD-F03-002` independent review reports (v0.1 and follow-up v0.2); `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; Product Brief §4.3/§4.4.  
> **Verification and review limitations:** `PD-F03-001` is an authoring task based on Catalog v1.0 and registered source metadata; primary texts/PDFs for the 37 Family 03 source keys were not retrieved/verified in this task. Source scope/limitations are carried from Catalog §12 and Phase 2.3.5–2.3.7 limitations. All 45×8 capability cells remain `EVIDENCE-NOT-ASSESSED`. Amateur/regional band-plan applicability is not verified. No scientific validation, amateur suitability, provider integration or implementation status is claimed. Open gaps F03-G-01–F03-G-18 remain visible; independent review `PD-F03-002` completed 2026-12-28 (v0.1 verdict `APPROVED WITH MINOR FINDINGS`; follow-up v0.2 verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-03/R-04/R-05 closed; R-02 partially closed with V2-01 Minor residual recorded as non-blocking, not applied; V2-02/V2-03 informational); accepted by the Product Owner on 2026-12-28. Acceptance is administrative and is not scientific validation, capability assessment or closure of open gaps.

## 1. Front matter, scope and reading conventions

### 1.1 Purpose and scope

This document assembles the initial Family 03 draft for the **45** canonical concepts assigned in Catalog §10.2: ionosphere/regions/topside/plasmasphere; solar/geomagnetic drivers; ionospheric refraction/absorption; skywave single/multi-hop, high-angle/NVIS, chordal ionospheric ducting, path geometries/greyline/skip zone; Sporadic-E/TEP; aurora/auroral scatter/absorption, SID/PCA/ionospheric storms/TID/ESF/EPB/FAI; ionospheric scatter/scintillation/equatorial HF scattering/backscatter; magneto-ionic/Faraday/group delay/Doppler; horizontal gradients; LDE.

- **In scope:** Detailed entries for all 45 Family 03 concepts; applicability; source references/limitations; capability/evidence cells; education notes; open questions; cross-concept boundaries; review traceability.
- **Out of scope / boundaries:** Other Family 01/02/04–07 concepts; changing Catalog IDs, taxonomy, roles, definitions, relationships, source register, statuses or validation governance; creating providers/implementation/architecture/MVP; claiming primary-source/PDF verification, validation, amateur suitability or capability assessment without reviewed evidence; claims about uncreated planned documents as existing.
- **Planned related documents:** Families 04–07 documents, `docs/PROVIDER_INTEGRATION.md` and implementation/architecture documents remain planned and not created. Scientific Evidence Framework v0.2 is accepted and is referenced where applicable; it supplies no capability evidence for this draft.

### 1.2 How to read this document

- **Knowledge status:** `Established` means a genuine `direct` source supports the stated Catalog scope; qualifiers (`variability-limited`, `forecast-limited`, `prediction-limited`, `scope-limited`, `research-limited`, `service/scope limits`, etc.) are meaningful limitations. `Provisional`/`research_pending`/`Research-pending` mark unresolved source/parameterization gaps and are not capability verdicts.
- **Source roles (exact Catalog vocabulary):** `direct`, `context`, `model`, `pending` as defined in Catalog §10.1/§10.2. No new source key or source-role change is introduced.
- **Status separation:** `pending` (source gap), `research_pending` (knowledge/source status), Catalog knowledge status and `EVIDENCE-NOT-ASSESSED` (capability cell not reviewed) are distinct; the Scientific Evidence Framework v0.2 non-inference rules apply.
- **Four-way applicability:** Physical frequency applicability, typical operating ranges, amateur allocations/regional band plans and model validity/applicability ranges are separate; model ranges are not physical boundaries.
- **Evidence classes and linked entities:** Prediction, observation, detection, comparison, explanation and validation remain distinct. No `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*` or `MET-*` record is created. No capability status is inferred from catalog inclusion/model availability.
- **Source access:** All source keys are canonical Catalog §12 keys. `PD-F03-001` used Catalog register metadata/scope summaries only; no primary PDF/full-text verification. Source versions/status/URLs are reproduced in §10. Phase 2.3.5–2.3.7 limitations apply.
- **Capability cells:** All 45 concepts × 8 `CAP-*` cells = 360 are `EVIDENCE-NOT-ASSESSED`; see §6.
- **Open questions:** Gaps F03-G-01–F03-G-18 in §8 remain open; no Catalog status/source change.

## 2. Concept index and coverage

All **45** canonical Family 03 IDs from Catalog §10.2 are quoted unchanged and appear exactly once as primary entries in §3: **37 Established** (including qualified/scope-limited rows) and **8 research/provisional/scope-limited rows** (`CON-CHORDAL-HOP` and `CON-IONOSPHERIC-DUCTING` Provisional/research-limited; `CON-ROUND-THE-WORLD-PROPAGATION` Scope-limited/research with sparse observations; `CON-AURORAL-SCATTER` and `CON-IONOSPHERIC-SCATTER` Research-pending; `CON-IONOSPHERIC-BACKSCATTER` and `CON-IONOSPHERIC-HORIZONTAL-GRADIENT` Provisional/research_pending; `CON-LONG-DELAYED-ECHO` Research/contested). The 45 concepts use **37 unique canonical source keys**, all resolving in Catalog §12. Grouping into §3.1–§3.5 is for readability and does not alter Catalog ownership or relationships.

| # | Canonical ID (link to entry) | Preferred name | Roles | Catalog knowledge status | Entry section |
| --- | --- | --- | --- | --- | --- |
| 1 | [CON-IONOSPHERE](#con-ionosphere) | Ionosphere (umbrella) | MED | Established | §3.1 |
| 2 | [CON-D-REGION](#con-d-region) | D region | MED | Established; D-region modeling limited | §3.1 |
| 3 | [CON-E-REGION](#con-e-region) | E region | MED | Established | §3.1 |
| 4 | [CON-F1-REGION](#con-f1-region) | F1 region | MED | Established | §3.1 |
| 5 | [CON-F2-REGION](#con-f2-region) | F2 region | MED | Established; variability-limited | §3.1 |
| 6 | [CON-IONOSPHERE-TOPSIDE-PLASMASPHERE](#con-ionosphere-topside-plasmasphere) | Ionosphere topside/plasmasphere | MED | Established; scope-limited | §3.1 |
| 7 | [CON-GEOMAGNETIC-FIELD](#con-geomagnetic-field) | Geomagnetic field / dip latitude | ENV | Established; main field only | §3.2 |
| 8 | [CON-SOLAR-ACTIVITY](#con-solar-activity) | Solar activity/solar cycle | ENV | Established; forecast-limited | §3.2 |
| 9 | [CON-GEOMAGNETIC-ACTIVITY](#con-geomagnetic-activity) | Geomagnetic activity and geomagnetic storms (environmental driver) | ENV | Established; operational index definitions; short-term prediction-limited | §3.2 |
| 10 | [CON-MAGNETO-IONIC-PROPAGATION](#con-magneto-ionic-propagation) | Magneto-ionic propagation | MECH | Established | §3.2 |
| 11 | [CON-FARADAY-ROTATION](#con-faraday-rotation) | Faraday rotation | EFF | Established; TEC/model-limited | §3.2 |
| 12 | [CON-IONOSPHERIC-GROUP-DELAY](#con-ionospheric-group-delay) | Ionospheric group delay/phase advance/dispersion | EFF | Established | §3.2 |
| 13 | [CON-IONOSPHERIC-DOPPLER](#con-ionospheric-doppler) | Ionospheric Doppler/frequency shift | EFF | Established; source-clause/attribution limitation | §3.2 |
| 14 | [CON-IONOSPHERIC-REFRACTION](#con-ionospheric-refraction) | Ionospheric refraction (“ionospheric reflection” traditional alias) | MECH | Established; simplified ray models limited | §3.3 |
| 15 | [CON-IONOSPHERIC-ABSORPTION](#con-ionospheric-absorption) | Ionospheric absorption | MECH | Established; empirical D-region/HF-MF scope; prediction-limited | §3.3 |
| 16 | [CON-SKYWAVE-SINGLE-HOP](#con-skywave-single-hop) | Single-hop skywave | MODE | Established; monthly-median limits | §3.3 |
| 17 | [CON-SKYWAVE-MULTI-HOP](#con-skywave-multi-hop) | Multi-hop skywave | MODE | Established; scope-limited | §3.3 |
| 18 | [CON-HIGH-ANGLE-SKYWAVE](#con-high-angle-skywave) | High-angle skywave | GEOM | Established | §3.3 |
| 19 | [CON-NVIS](#con-nvis) | Near vertical incidence skywave (NVIS) | MODE | Established; amateur-specific prediction limited | §3.3 |
| 20 | [CON-SPORADIC-E](#con-sporadic-e) | Sporadic E (Es) | PHEN | Established phenomenon; day-to-day prediction limited | §3.3 |
| 21 | [CON-SPORADIC-E-HOP](#con-sporadic-e-hop) | Sporadic-E hop/path | MODE | Established; scope-limited | §3.3 |
| 22 | [CON-TRANS-EQUATORIAL-PROPAGATION](#con-trans-equatorial-propagation) | Trans-equatorial propagation (TEP) | PHEN | Established phenomenon; prediction research | §3.3 |
| 23 | [CON-CHORDAL-HOP](#con-chordal-hop) | Chordal hop | MODE/GEOM | Provisional; research-limited | §3.4 |
| 24 | [CON-IONOSPHERIC-DUCTING](#con-ionospheric-ducting) | Ionospheric ducting | MED/MODE | Provisional; research-limited | §3.4 |
| 25 | [CON-SHORT-PATH](#con-short-path) | Short path geometry | GEOM | Established | §3.4 |
| 26 | [CON-LONG-PATH](#con-long-path) | Long path geometry | GEOM | Established | §3.4 |
| 27 | [CON-ROUND-THE-WORLD-PROPAGATION](#con-round-the-world-propagation) | Round-the-world HF propagation | MODE/PHEN | Scope-limited/research; sparse observations | §3.4 |
| 28 | [CON-GREYLINE](#con-greyline) | Greyline propagation | PHEN/GEOM | Established phenomenon; prediction limited | §3.4 |
| 29 | [CON-SKIP-ZONE](#con-skip-zone) | Skip distance/zone | GEOM | Established | §3.4 |
| 30 | [CON-LONG-DELAYED-ECHO](#con-long-delayed-echo) | Long-delayed echoes (LDE) | PHEN | Research/contested | §3.4 |
| 31 | [CON-AURORA](#con-aurora) | Aurora/auroral ionization | PHEN/ENV | Established; auroral-zone ionization/absorption scope; broader aurora context limited | §3.5 |
| 32 | [CON-AURORAL-SCATTER](#con-auroral-scatter) | Auroral scatter/propagation | MODE/PHEN | Research-pending; `research_pending` (direct scatter source required) | §3.5 |
| 33 | [CON-AURORAL-ABSORPTION](#con-auroral-absorption) | Auroral absorption | PHEN/EFF | Established; local prediction limited | §3.5 |
| 34 | [CON-SUDDEN-IONOSPHERIC-DISTURBANCE](#con-sudden-ionospheric-disturbance) | Sudden ionospheric disturbance (SID)/solar flare HF blackout | PHEN/EFF | Established phenomenon; path-specific impact variable | §3.5 |
| 35 | [CON-POLAR-CAP-ABSORPTION](#con-polar-cap-absorption) | Polar cap absorption (PCA) | PHEN/EFF | Established phenomenon; event prediction limited | §3.5 |
| 36 | [CON-IONOSPHERIC-STORM](#con-ionospheric-storm) | Ionospheric storms | PHEN/ENV | Established; forecast-limited | §3.5 |
| 37 | [CON-TRAVELING-IONOSPHERIC-DISTURBANCE](#con-traveling-ionospheric-disturbance) | Traveling ionospheric disturbances (TID) | PHEN | Established; prediction limited | §3.5 |
| 38 | [CON-EQUATORIAL-SPREAD-F](#con-equatorial-spread-f) | Equatorial spread F (ESF) | PHEN | Established; day-to-day variability open | §3.5 |
| 39 | [CON-EQUATORIAL-PLASMA-BUBBLE](#con-equatorial-plasma-bubble) | Equatorial plasma bubble (EPB) | PHEN/MED | Established; prediction limited | §3.5 |
| 40 | [CON-FIELD-ALIGNED-IRREGULARITIES](#con-field-aligned-irregularities) | Field-aligned irregularities (FAI) | PHEN/MED | Established; parameterization limited | §3.5 |
| 41 | [CON-IONOSPHERIC-SCATTER](#con-ionospheric-scatter) | Ionospheric scatter | MODE/PHEN | Research-pending; `research_pending` (umbrella classification; direct source/validation required) | §3.5 |
| 42 | [CON-IONOSPHERIC-SCINTILLATION](#con-ionospheric-scintillation) | Ionospheric scintillation | PHEN/EFF | Established; short-term prediction limited | §3.5 |
| 43 | [CON-EQUATORIAL-HF-SCATTERING](#con-equatorial-hf-scattering) | Equatorial HF scattering | PHEN/MECH | Established model component; scope-limited | §3.5 |
| 44 | [CON-IONOSPHERIC-BACKSCATTER](#con-ionospheric-backscatter) | Ionospheric backscatter | MODE/PHEN | Provisional; `research_pending` | §3.5 |
| 45 | [CON-IONOSPHERIC-HORIZONTAL-GRADIENT](#con-ionospheric-horizontal-gradient) | Ionospheric horizontal gradients/tilts | ENV/MED | Provisional; `research_pending` | §3.5 |

## 3. Concept entries

Each entry follows the approved template fields. Source verification is metadata-only in `PD-F03-001`; all capability cells are `EVIDENCE-NOT-ASSESSED`.

### 3.1 Ionosphere regions and environment

<a id="con-ionosphere"></a>

#### `CON-IONOSPHERE` — Ionosphere (umbrella)

- **Catalog identity:** `concept_id` `CON-IONOSPHERE`; `id_status` stable; preferred English name **Ionosphere (umbrella)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Ionized upper atmosphere; parent of D/E/F/topside regions.
- **Typed relationships (Catalog §5 vocabulary):** `CON-D-REGION`, `CON-E-REGION`, `CON-F1-REGION`, `CON-F2-REGION` and `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE` are components/regions in prose; `CON-F2-REGION` `part_of` `CON-IONOSPHERE` (Catalog §5 example). No other explicit typed edge recorded.
- **Definition and physical explanation:** Ionized upper atmosphere as the umbrella medium for ionospheric regions, refraction/absorption/scattering and space-weather responses; distinct from the neutral atmosphere (Family 02).
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** see registered source scope/limitations in §7.2/§10; model scope is not a physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** Varies with solar/geomagnetic activity, local time, season, latitude/geomagnetic latitude and altitude; not globally uniform.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`, `CON-GEOMAGNETIC-FIELD`; neutral atmosphere coupling at lower boundary.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** IRI-2026 is a registered empirical/climatological ionosphere model; ITU-P.1239-4 provides monthly reference-characteristics context. No `MOD-*` record is registered; no real-time or amateur-specific prediction is claimed.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: Bilitza-2022 (peer-reviewed IRI description/ionospheric regions); model: IRI-2026; context: ITU-P.1239-4`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Umbrella definition; no single ionospheric profile, frequency effect or prediction accuracy implied.
- **Education notes:** *Plain language:* the ionosphere is the electrically charged upper part of Earth's atmosphere where many long-distance radio paths bend or fade. *Accessible science:* solar radiation and space weather change ionized regions (D, E, F1/F2 and topside/plasmasphere), which in turn affect HF skywave and satellite links. *Technical layer:* umbrella medium integrating regions, drivers and propagation mechanisms; individual behaviours belong to the linked entries. *Misconception:* “the ionosphere is one uniform reflecting shell.” *Accessibility:* text diagram/table of regions with labels in text, not color alone.
- **Open questions:** (1) Verify primary-source clauses/scope in a future authorized source-clause review; (2) coordinate region boundaries with Families 02/05/06; (3) keep model, observation and prediction distinctions explicit.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-d-region"></a>

#### `CON-D-REGION` — D region

- **Catalog identity:** `concept_id` `CON-D-REGION`; `id_status` stable; preferred English name **D region**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Lowest region (~50–90 km per NOAA-DRAP); absorption, VLF/LF waveguide; no regular HF reflection. D-region chemistry/modeling limitations apply.
- **Typed relationships (Catalog §5 vocabulary):** Component of `CON-IONOSPHERE` in prose; region of `CON-IONOSPHERIC-ABSORPTION` and VLF/LF waveguide boundary; no explicit typed edge recorded.
- **Definition and physical explanation:** Lowest ionospheric region (~50–90 km per NOAA-DRAP) where collisional absorption affects MF/HF and the region bounds VLF/LF waveguide propagation; no regular HF reflection. D-region chemistry/modeling limitations apply.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** NOAA-DRAP empirical D-region absorption product scope; IRI-2026 model; ITU-P.684-8 low-frequency waveguide/wave-hop context; D-region modeling limitations; no real-time local validation claimed.
- **Geographic, geomagnetic, temporal and environmental conditions:** Electron density driven by solar X-ray/EUV and energetic particle precipitation; strong day/night and solar/geomagnetic-event dependence; polar/auroral enhancement.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`, particle precipitation; lower boundary of `CON-IONOSPHERE`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** NOAA-DRAP empirical D-region absorption product (own product scope, not a full circuit model); IRI-2026 empirical/climatological model; ITU-P.684-8 low-frequency waveguide/wave-hop context. No `MOD-*` record is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: Bilitza-2022 (peer-reviewed IRI description/lower ionosphere); model: NOAA-DRAP, IRI-2026; context: ITU-P.684-8`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; D-region modeling limited**. D-region chemistry/modeling limitations apply; empirical absorption products are not full circuit models.
- **Education notes:** Plain language: a low layer that absorbs some radio signals, especially after solar events and on lower HF/MF bands. Technical: D-region ionization and collisional absorption; IRI/climatology vs D-RAP empirical products. Misconception: D region is not a regular HF reflection layer.
- **Open questions:** (1) Direct D-region profile/absorption evidence and model limits; (2) coordinate with Family 02 neutral atmosphere and Family 03 absorption/solar-event entries.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-e-region"></a>

#### `CON-E-REGION` — E region

- **Catalog identity:** `concept_id` `CON-E-REGION`; `id_status` stable; preferred English name **E region**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Regular E layer, Es, auroral/electrojet irregularities; foE.
- **Typed relationships (Catalog §5 vocabulary):** Component of `CON-IONOSPHERE`; medium/region for `CON-SPORADIC-E`/`CON-SPORADIC-E-HOP`; distinguishes Es from regular E (Catalog prose).
- **Definition and physical explanation:** Regular E-region layer (foE) and its role as medium/region for Sporadic E; Catalog distinguishes regular E from thin transient Es patches.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.1239-4 reference characteristics; IRI-2026 monthly model; regular-E monthly characteristics not event-specific; Es day-to-day event prediction limited (see `CON-SPORADIC-E`).
- **Geographic, geomagnetic, temporal and environmental conditions:** Ionospheric conditions and solar/geomagnetic variability; neutral atmospheric dynamics/winds are relevant to Es (per registered Es review context); Es is transient/localized.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`; neutral atmospheric tides/winds for Es.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** ITU-P.1239-4 reference characteristics; IRI-2026 monthly-climate model; regular-E characteristics are not event-specific. Es statistical modelling belongs to `CON-SPORADIC-E` (ITU-P.534-6, ±60° geomagnetic latitude restriction); no dedicated regular-E event predictor is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.1239-4 (reference characteristics), MATHEWS-1998 (E-region/Es review); model: IRI-2026`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Reference/monthly-climate characteristics, not event-specific; Sporadic-E event prediction is limited (see `CON-SPORADIC-E`).
- **Education notes:** Plain language: a middle ionospheric layer and the site of thin Sporadic-E clouds. Technical: regular E layer vs transient Es; monthly medians vs event variability. Misconception: Es is a permanent layer.
- **Open questions:** (1) Es occurrence/climatology and regional limits; (2) link to Family 03 Es/TEP entries without conflating.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-f1-region"></a>

#### `CON-F1-REGION` — F1 region

- **Catalog identity:** `concept_id` `CON-F1-REGION`; `id_status` stable; preferred English name **F1 region**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Daytime lower F layer/ledge; foF1.
- **Typed relationships (Catalog §5 vocabulary):** Component of `CON-IONOSPHERE`; adjacent to `CON-F2-REGION`; no explicit typed edge beyond prose.
- **Definition and physical explanation:** Daytime lower F-layer ledge/transition below F2; characterized by foF1 in reference ionosphere.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.1239-4 reference characteristics; IRI-2026 monthly-climate model.
- **Geographic, geomagnetic, temporal and environmental conditions:** Daytime, seasonal, solar activity, latitude dependence; sunlit-side phenomenon.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`; neutral atmosphere composition/temperature.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** ITU-P.1239-4 reference characteristics (foF1); IRI-2026 monthly-climate model; monthly-median/reference scope, not event-specific. No `MOD-*` record is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.1239-4 (reference characteristics); model: IRI-2026`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Monthly-median/reference characteristics, not event-specific.
- **Education notes:** Plain language: a daytime ledge below the main F2 layer. Technical: foF1 reference parameter; IRI/climatology model scope. Misconception: F1 is a separate permanent propagation mode.
- **Open questions:** (1) Frequency/region dependence of foF1; (2) coordinate with HF prediction models (P.533/P.1239).
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-f2-region"></a>

#### `CON-F2-REGION` — F2 region

- **Catalog identity:** `concept_id` `CON-F2-REGION`; `id_status` stable; preferred English name **F2 region**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Main HF reflecting peak; foF2/hmF2; ESF/TEP/NVIS; high variability.
- **Typed relationships (Catalog §5 vocabulary):** `CON-F2-REGION` `part_of` `CON-IONOSPHERE` (Catalog §5 example); region for HF skywave/refraction and equatorial phenomena in prose; no other explicit typed edge recorded.
- **Definition and physical explanation:** Main HF ionospheric reflecting region/peak (foF2/hmF2); linked to ESF/TEP/NVIS contexts in Catalog scope; high variability.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.1239-4 reference characteristics, Bilitza-2022 IRI description; IRI-2026/P.1240-2/P.533-14 model applicability; monthly/climatological, not real-time event prediction.
- **Geographic, geomagnetic, temporal and environmental conditions:** Strong solar-cycle, seasonal, local-time, geographic/geomagnetic-latitude and space-weather variability; geomagnetic storms cause positive/negative responses.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`, `CON-GEOMAGNETIC-FIELD`; thermospheric neutral composition/winds.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** ITU-P.1239-4 reference characteristics and Bilitza-2022 IRI description; IRI-2026, ITU-P.1240-2 and ITU-P.533-14 model applicability; monthly/climatological models cannot capture day-to-day storm/ESF variability. No `MOD-*` record is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.1239-4 (reference characteristics), Bilitza-2022 (peer-reviewed IRI description); model: IRI-2026, ITU-P.1240-2, ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; variability-limited**. High variability; monthly medians and models cannot capture day-to-day storm/ESF variability.
- **Education notes:** Plain language: the main high part of the ionosphere that reflects HF signals. Technical: foF2/hmF2 are reference characteristics; models are monthly/climatological. Misconception: foF2 maps are real-time propagation guarantees.
- **Open questions:** (1) Storm-time positive/negative phase forcing; (2) real-time TEC/foF2 observation linkage; (3) coordinate HF prediction limits.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionosphere-topside-plasmasphere"></a>

#### `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE` — Ionosphere topside/plasmasphere

- **Catalog identity:** `concept_id` `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE`; `id_status` stable; preferred English name **Ionosphere topside/plasmasphere**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Topside/plasmaspheric electron content; IRI altitude range extends to 30,000 km; TEC/GNSS context.
- **Typed relationships (Catalog §5 vocabulary):** Upper component of `CON-IONOSPHERE` in prose; connected to `CON-FARADAY-ROTATION`/`CON-IONOSPHERIC-GROUP-DELAY` via TEC context, no explicit typed edge recorded.
- **Definition and physical explanation:** Ionosphere above the F2 peak and plasmasphere/upper electron content; IRI extends to 30,000 km; relevant to TEC/GNSS/trans-ionospheric paths.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** IRI-2026 and NOAA-GLOTEC model/near-real-time data-assimilative context; model/data limits near/away from assimilation.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar/geomagnetic activity, local time, latitude; plasmaspheric structure varies with geomagnetic conditions.
- **Media and environmental drivers:** `CON-GEOMAGNETIC-FIELD`, `CON-SOLAR-ACTIVITY`; ionosphere–plasmasphere coupling.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** IRI-2026 model with top-side/plasmasphere limitations; NOAA-GLOTEC data-assimilative context whose trust varies with observation coverage; no dedicated `MOD-*` record registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: Bilitza-2022 (peer-reviewed IRI topside description); model: IRI-2026, NOAA-GLOTEC`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; scope-limited**. IRI top-side/plasmasphere limitations; GLOTEC data-assimilative trust varies with coverage.
- **Education notes:** Plain language: the upper ionosphere and space around Earth that add to the total electron content seen by satellites. Technical: topside/plasmasphere vs F2 peak; TEC/GLOTEC context. Misconception: ionosphere stops at the F2 peak.
- **Open questions:** (1) Topside/plasmasphere observation coverage and model limitations; (2) coordinate TEC/trans-ionospheric claims with Family 05.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.2 Solar/geomagnetic drivers and magneto-ionic/plasma effects

<a id="con-geomagnetic-field"></a>

#### `CON-GEOMAGNETIC-FIELD` — Geomagnetic field / dip latitude

- **Catalog identity:** `concept_id` `CON-GEOMAGNETIC-FIELD`; `id_status` stable; preferred English name **Geomagnetic field / dip latitude**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `ENV`. Catalog scope: Earth main field/IGRF-14; controls gyrofrequency, O/X modes, Faraday, aurora/TEP geometry.
- **Typed relationships (Catalog §5 vocabulary):** Environmental context for `CON-MAGNETO-IONIC-PROPAGATION`, `CON-FARADAY-ROTATION`, `CON-AURORA`, `CON-TRANS-EQUATORIAL-PROPAGATION`; no explicit typed edge recorded.
- **Definition and physical explanation:** Earth's main geomagnetic field/dip geometry (IGRF-14); controls gyrofrequency, O/X modes, Faraday rotation, auroral/TEP geometry.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** IGRF-14 model (main field, secular variation predictive); no external storm currents/crustal anomalies.
- **Geographic, geomagnetic, temporal and environmental conditions:** Slow secular variation; dip latitude/geomagnetic coordinates regional/global; storm/current fields not represented by IGRF main field.
- **Media and environmental drivers:** Main field from IGRF-14; solar-wind/geomagnetic activity modifies real ionosphere beyond main field.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** IGRF-14-NCEI main-field model and IGRF-14-PAPER model description; secular variation is predictive; external storm currents/crustal anomalies are not represented. No `MOD-*` record registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: IGRF-14-PAPER (peer-reviewed IGRF-14 model description); model: IGRF-14-NCEI`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; main field only**. Main field only; not a propagation or storm model; secular variation is predictive.
- **Education notes:** Plain language: Earth's magnetic field shapes how ionized layers affect radio waves and where auroral/equatorial effects occur. Technical: IGRF-14 main field/dip latitude vs external storm fields. Misconception: IGRF predicts space weather.
- **Open questions:** (1) How dip latitude/geomagnetic coordinates map to regional applicability; (2) coordinate with magneto-ionic/Faraday/TEP entries.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-solar-activity"></a>

#### `CON-SOLAR-ACTIVITY` — Solar activity/solar cycle

- **Catalog identity:** `concept_id` `CON-SOLAR-ACTIVITY`; `id_status` stable; preferred English name **Solar activity/solar cycle**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `ENV`. Catalog scope: Solar-activity indices used for long-term ionospheric prediction (sunspot/F10.7 indices per ITU-P.371-9); solar flares (EUV/X-ray), CMEs, SEPs and solar wind/IMF drivers (FRISSELL-2023 peer-reviewed review); NOAA operational X-ray/solar-wind products for their own measurement scope.
- **Typed relationships (Catalog §5 vocabulary):** Environmental driver for `CON-IONOSPHERIC-STORM`, `CON-SUDDEN-IONOSPHERIC-DISTURBANCE`, `CON-POLAR-CAP-ABSORPTION`, `CON-AURORA`; no explicit typed edge recorded except prose.
- **Definition and physical explanation:** Solar activity/cycle and flare/CME/SEP/solar-wind drivers affecting the ionosphere; long-term indices and operational solar/space-weather observations context.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.371-9 long-term indices; IRI-2026 model input context; NOAA GOES X-ray and L1 solar-wind operational products for their own measurement scope; no direct Earth-ionosphere or arrival guarantee.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar-cycle and longer-term index variations, solar rotation, flare/CME/SEP events and solar-wind/IMF variations; forecast-limited.
- **Media and environmental drivers:** Solar EUV/X-ray/flare/CME/SEP and solar-wind/IMF; geomagnetic coupling via `CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** ITU-P.371-9 long-term indices; IRI-2026 model input context; NOAA-GOES-XRAY and NOAA-SOLAR-WIND operational products have their own measurement scope; no dedicated `MOD-*` record registered and no local ionospheric response guarantee.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed review of flares/EUV/X-ray/CMEs/SEPs/solar-wind drivers), ITU-P.371-9 (solar-activity indices), NOAA-GOES-XRAY (X-ray flux product), NOAA-SOLAR-WIND (solar-wind/IMF observations); context: NOAA-SCALES; model: IRI-2026`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; forecast-limited**. Forecast-limited; operational products have geostationary/L1 location, coverage and latency caveats; not local ionospheric response.
- **Education notes:** Plain language: the Sun's activity changes the ionosphere through radiation and particle streams. Technical: solar-cycle indices vs flare/CME/SEP events; GOES near-Earth vs L1 solar-wind measurements. Misconception: an X-ray flare or L1 event guarantees a specific local HF blackout.
- **Open questions:** (1) Source/forecast lead-time and local response limits; (2) coordination with GOES/L1 product provenance and scale definitions.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-geomagnetic-activity"></a>

#### `CON-GEOMAGNETIC-ACTIVITY` — Geomagnetic activity and geomagnetic storms (environmental driver)

- **Catalog identity:** `concept_id` `CON-GEOMAGNETIC-ACTIVITY`; `id_status` stable; preferred English name **Geomagnetic activity and geomagnetic storms (environmental driver)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `ENV`. Catalog scope: Geomagnetic activity indices and geomagnetic storm conditions: Kp and Dst activity indices, NOAA G-scale geomagnetic storm definitions, and geomagnetic storms driven by solar-wind/IMF coupling (FRISSELL-2023 peer-reviewed review); environmental driver/condition, not the ionospheric storm response.
- **Typed relationships (Catalog §5 vocabulary):** Environmental condition/driver; `CON-IONOSPHERIC-STORM` `driven_by` geomagnetic activity in prose (Catalog §2.3); no other explicit typed edge recorded.
- **Definition and physical explanation:** Geomagnetic activity/geomagnetic storm driver/condition indexed by Kp/Dst and NOAA G scales; distinct from the ionospheric storm response.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded physical frequency property in verified sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Operational index products for own scope; not local/path propagation predictions; no prediction accuracy claimed.
- **Geographic, geomagnetic, temporal and environmental conditions:** Kp 3-hour estimated planetary/13-observatory index; Dst quicklook/provisional/final distinctions; regional/geomagnetic-latitude response varies; short-term prediction limited.
- **Media and environmental drivers:** Solar-wind/IMF coupling; index products from NOAA-KP/WDC-DST/NOAA-SCALES.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** NOAA-KP, WDC-DST and NOAA-SCALES operational index/scale products for their own scope; IRI-2026 context; planetary indices are not local/path propagation predictions; no dedicated `MOD-*` record registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed review of geomagnetic storms/solar-wind coupling), NOAA-KP (Kp index product), WDC-DST (Dst index product), NOAA-SCALES (G-scale storm definitions); context: IRI-2026`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; operational index definitions; short-term prediction-limited**. Operational index definitions only; planetary indices are not local/path-specific; Dst quicklook is unverified; short-term prediction limited.
- **Education notes:** Plain language: geomagnetic storms are disturbances in Earth's magnetic environment driven by solar wind. Technical: Kp/Dst/G-scale indices vs ionospheric storm effects. Misconception: geomagnetic storm and ionospheric storm are synonyms or locally uniform.
- **Open questions:** (1) Index validity/provisional/final handling; (2) relation between Kp/Dst and regional ionospheric response.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-magneto-ionic-propagation"></a>

#### `CON-MAGNETO-IONIC-PROPAGATION` — Magneto-ionic propagation

- **Catalog identity:** `concept_id` `CON-MAGNETO-IONIC-PROPAGATION`; `id_status` stable; preferred English name **Magneto-ionic propagation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MECH`. Catalog scope: Characteristic O/X modes in magnetized plasma; ITU-P.531-16 context; ITU-P.310-11 polarization terms for depolarization.
- **Typed relationships (Catalog §5 vocabulary):** Primary mechanism (Catalog §2.3); related to `CON-FARADAY-ROTATION` (effect) and ionospheric polarization in prose; no explicit typed edge recorded.
- **Definition and physical explanation:** Magneto-ionic propagation: wave propagation in magnetized plasma with ordinary/extraordinary (O/X) modes and polarization effects; ITU-P.531-16 direct; context P.310-11 polarization terms.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Ionospheric/trans-ionospheric frequency-dependent dispersion/polarization; P.531-16 0.1–12 GHz or above critical to tens GHz for satellite context; no universal cutoff.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.531-16 direct; P.310-11 context; no dedicated prediction model in this row beyond P.531 context.
- **Geographic, geomagnetic, temporal and environmental conditions:** Magnetized ionosphere/plasmasphere, geomagnetic field orientation, TEC/electron density, frequency; solar/geomagnetic variability.
- **Media and environmental drivers:** `CON-GEOMAGNETIC-FIELD` (magnetized plasma) and `CON-IONOSPHERE` (plasma medium); `CON-FARADAY-ROTATION` is a related effect, not a driver.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.531-16 propagation effects for satellite planning; model/context scope; no universal amateur predictor.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.531-16 (ionospheric magneto-ionic effects); context: ITU-P.310-11 (polarization terms)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Polarization/magneto-ionic phenomena are source-dependent; not a standalone predictor.
- **Education notes:** Plain language: Earth's magnetic field changes how ionized plasma affects radio wave polarization and speed. Technical: magneto-ionic O/X modes vs Faraday rotation effect; P.531-16 scope. Misconception: Faraday rotation is a separate fundamental mechanism from magneto-ionic propagation.
- **Open questions:** (1) Verify P.531-16 magneto-ionic clauses and applicability; (2) link polarization metrics; (3) coordinate Family 05.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-faraday-rotation"></a>

#### `CON-FARADAY-ROTATION` — Faraday rotation

- **Catalog identity:** `concept_id` `CON-FARADAY-ROTATION`; `id_status` stable; preferred English name **Faraday rotation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `EFF`. Catalog scope: Polarization rotation proportional to TEC and geomagnetic field; ITU-P.531-16 §4.3; not a separate mechanism.
- **Typed relationships (Catalog §5 vocabulary):** Effect; related to `CON-MAGNETO-IONIC-PROPAGATION`; context IGRF-14-NCEI/P.618-14; no explicit typed edge recorded.
- **Definition and physical explanation:** Faraday rotation: rotation of linear polarization of a radio wave due to magnetized ionospheric plasma (P.531-16 §4.3); depends on TEC/B-field/path; TEC/model limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Frequency-dependent polarization rotation in magnetized plasma; no universal physical frequency boundary established in this metadata-only draft.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.531-16 direct (§4.3) satellite-planning scope 0.1–12 GHz or above critical to tens GHz; IGRF-14-NCEI/P.618-14 context; TEC/model-limited; P.531-16 range is model/service scope, not a physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on TEC, geomagnetic field, frequency and path/satellite geometry; solar/geomagnetic variability.
- **Media and environmental drivers:** `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE`/TEC, `CON-GEOMAGNETIC-FIELD`, `CON-MAGNETO-IONIC-PROPAGATION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.531-16 Faraday rotation method for satellite networks; input TEC/model limits; no full amateur prediction claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.531-16 (§4.3); context: IGRF-14-NCEI, ITU-P.618-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; TEC/model-limited**. TEC/model-limited.
- **Education notes:** Plain language: the ionosphere can rotate the polarization of satellite signals. Technical: Faraday rotation effect from magneto-ionic plasma; TEC/B-field dependence; P.531-16 scope. Misconception: polarization is unchanged for all frequencies/paths.
- **Open questions:** (1) Verify P.531 §4.3 details/limits; (2) link to polarization metrics; (3) coordinate Family 05/06.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-group-delay"></a>

#### `CON-IONOSPHERIC-GROUP-DELAY` — Ionospheric group delay/phase advance/dispersion

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-GROUP-DELAY`; `id_status` stable; preferred English name **Ionospheric group delay/phase advance/dispersion**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `EFF`. Catalog scope: TEC-dependent delay/phase/dispersion; ITU-P.531-16; GNSS/ranging.
- **Typed relationships (Catalog §5 vocabulary):** Effect; related to TEC/`CON-FARADAY-ROTATION`/`CON-IONOSPHERIC-REFRACTION`; model P.531-16; no explicit typed edge.
- **Definition and physical explanation:** Ionospheric group delay/phase advance/dispersion due to TEC along trans-ionospheric path; affects timing/range; P.531-16 direct.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Trans-ionospheric frequency-dependent delay/phase; P.531-16 satellite context; no universal cutoff.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.531-16 direct/model (TEC group delay/phase advance); NOAA-GLOTEC/IRI-2026 context; model/TEC-dependent.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on TEC, frequency, path/elevation, solar/geomagnetic/local-time variability.
- **Media and environmental drivers:** `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE`/TEC, `CON-IONOSPHERIC-REFRACTION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.531-16 delay/phase methods; GLOTEC/IRI context; no timing accuracy claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.531-16 (TEC group delay/phase advance); model: ITU-P.531-16; context: NOAA-GLOTEC, IRI-2026`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Model/TEC-dependent; no timing accuracy guarantee.
- **Education notes:** Plain language: satellite signals slow down and arrive slightly delayed because of ionospheric electrons. Technical: group delay/phase advance from TEC; dual-frequency correction concept. Misconception: ionospheric delay is the same constant everywhere.
- **Open questions:** (1) Verify P.531-16 TEC/delay clauses; (2) coordinate GNSS/trans-ionospheric observations; (3) no invented error bounds.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-doppler"></a>

#### `CON-IONOSPHERIC-DOPPLER` — Ionospheric Doppler/frequency shift

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-DOPPLER`; `id_status` stable; preferred English name **Ionospheric Doppler/frequency shift**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `EFF`. Catalog scope: Ionospheric/trans-ionospheric Doppler frequency shift associated with time-varying TEC/phase path and polarization/time-delay effects; `specializes` `CON-DOPPLER-SHIFT` (general frequency shift). Relative contributions of ionospheric change versus ray-path/satellite geometry require Family 03 verification; ionospheric spectral broadening is assessed under `CON-DOPPLER-SPREAD`, not as a subtype of the shift.
- **Typed relationships (Catalog §5 vocabulary):** Effect; `specializes` `CON-DOPPLER-SHIFT` (Catalog §2.3); related TEC rate of change; no other typed edge.
- **Definition and physical explanation:** Ionospheric Doppler/frequency shift due to time-varying TEC/path/plasma motion; effect/specialization of Doppler shift; P.531-16 public scope/excerpt verified, full clause unverified.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Trans-ionospheric/HF related; P.531-16 satellite-planning context; no universal frequency limit.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.531-16 direct (Doppler effects/TEC rate; public scope/excerpt verified, full clause unverified); Frissell-2023 HF Doppler observations context; source-clause/attribution limitation.
- **Geographic, geomagnetic, temporal and environmental conditions:** Time-varying TEC/plasma motion, solar/geomagnetic/space-weather and path geometry; event-dependent.
- **Media and environmental drivers:** `CON-IONOSPHERE`, TEC variations, `CON-SOLAR-ACTIVITY`/`CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.531-16 Doppler context; full-clause verification pending; no dedicated amateur predictor.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.531-16 (Doppler effects and TEC rate of change; public scope/excerpt verified, full clause unverified); context: FRISSELL-2023 (HF Doppler observations context)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; source-clause/attribution limitation**. P.531-16 public scope/excerpt verified; full clause unverified; source-clause/attribution limitation.
- **Education notes:** Plain language: moving or changing ionospheric plasma shifts the frequency of radio signals. Technical: ionospheric Doppler as frequency-shift effect vs Doppler spread; TEC rate. Misconception: all frequency spreading is ionospheric Doppler shift.
- **Open questions:** (1) Verify P.531-16 Doppler clause; (2) distinguish shift vs spread; (3) coordinate Family 06 metrics.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.3 Refraction, absorption and skywave modes

<a id="con-ionospheric-refraction"></a>

#### `CON-IONOSPHERIC-REFRACTION` — Ionospheric refraction (“ionospheric reflection” traditional alias)

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-REFRACTION`; `id_status` stable; preferred English name **Ionospheric refraction (“ionospheric reflection” traditional alias)**; no separate aliases recorded beyond the preferred-name parenthetical (which records the traditional alias “ionospheric reflection”); no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MECH`. Catalog scope: Refraction of radio waves in ionized medium due to electron-density gradients (and magneto-ionic effects); not limited to HF skywave return. `CON-SKYWAVE-SINGLE-HOP`/`CON-SKYWAVE-MULTI-HOP` and trans-ionospheric Earth-space paths use it; ITU-P.373-9 basic MUF by refraction alone; ITU-P.1240-2 simplified effective-mirror approximation; ITU-P.531-16 trans-ionospheric refraction.
- **Typed relationships (Catalog §5 vocabulary):** `CON-SKYWAVE-SINGLE-HOP`/`CON-SKYWAVE-MULTI-HOP`/`CON-SPORADIC-E-HOP` are `realized_by` ionospheric refraction in prose; distinct from `CON-ATMOSPHERIC-REFRACTION`; “ionospheric reflection” is an `alias_of` label with a scope note that the mechanism is refraction (Catalog §5). No other explicit typed edge recorded.
- **Definition and physical explanation:** Refraction/ray bending in ionized plasma due to electron-density gradients and magneto-ionic effects; not limited to HF skywave return; basis of skywave modes and trans-ionospheric bending.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Frequency-dependent plasma refraction; no single verified physical cutoff or universal frequency boundary established; model/planning scopes are recorded separately.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.373-9/ITU-P.531-16 direct; ITU-P.1240-2 model; simplified ray approximations limited; P.533 context.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on electron-density profile/TEC, solar/geomagnetic conditions, frequency and elevation/path geometry.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`, `CON-MAGNETO-IONIC-PROPAGATION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.373-9 definitions (basic MUF by refraction), P.531-16 trans-ionospheric refraction, P.1240-2 simplified ray methods; monthly/climatological limits; P.533 context.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.373-9, ITU-P.531-16 (ionospheric refraction); model: ITU-P.1240-2; context: ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; simplified ray models limited**. Simplified ray models limited; no universal path prediction.
- **Education notes:** Plain language: ionized layers bend radio rays back toward Earth or alter satellite links. Technical: refraction mechanism vs skywave modes; plasma vs neutral atmosphere. Misconception: 'ionospheric reflection' is a literal mirror reflection.
- **Open questions:** (1) Distinguish refraction from partial scattering/reflection in thin layers; (2) verify P.531/P.1240 ray-model limits; (3) coordinate Family 05.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-absorption"></a>

#### `CON-IONOSPHERIC-ABSORPTION` — Ionospheric absorption

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-ABSORPTION`; `id_status` stable; preferred English name **Ionospheric absorption**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MECH`. Catalog scope: D-region-dominated collisional absorption of HF/MF sky-wave signals; increases at lower frequencies and with D-region electron density and solar-zenith/day dependence; empirical HF/MF absorption methods and D-region model context. E/F-region absorption and detailed collision-frequency physics deferred to Family 03.
- **Typed relationships (Catalog §5 vocabulary):** Mechanism (`MECH`); distinct from `CON-AURORAL-ABSORPTION`, `CON-POLAR-CAP-ABSORPTION`, `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` effects; absorbs HF/MF skywave energy.
- **Definition and physical explanation:** D-region-dominated collisional absorption of HF/MF skywave signals; increases at lower frequencies and with D-region ionization; empirical absorption methods/model context.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF/MF absorption dominated by the D region; no invented hard cutoff; frequency-dependent and solar-zenith/event dependent.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** FRISSELL-2023/ITU-P.533-14/P.1147-4 direct empirical HF/MF methods; NOAA-DRAP model/operational D-region context; NOAA-SCALES context; empirical/E-region/detailed collision physics limits.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar zenith angle, local time, season, solar X-ray/EUV flux, particle precipitation; geomagnetic/auroral enhancement at high latitudes.
- **Media and environmental drivers:** `CON-D-REGION`, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14/P.1147-4 HF/MF absorption methods; NOAA-DRAP D-region maps (own product scope); not universal real-time absorption predictor.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed review of D-region collisional absorption/HF fade), ITU-P.533-14, ITU-P.1147-4 (HF/MF absorption methods); model: NOAA-DRAP; context: NOAA-SCALES`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; empirical D-region/HF-MF scope; prediction-limited**. Empirical D-region/HF-MF scope, prediction-limited; detailed collision-frequency/E-region physics remain open/deferred.
- **Education notes:** Plain language: lower ionospheric electrons absorb some HF/MF signal energy. Technical: D-region collisional absorption vs auroral/PCA/SID effects; empirical models. Misconception: all ionospheric loss is absorption or all fade is absorption-only.
- **Open questions:** (1) Frequencies/zenith/geomagnetic dependencies from verified sources; (2) coordinate with Family 02 gas/rain attenuation distinctions and Family 06 metrics.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-skywave-single-hop"></a>

#### `CON-SKYWAVE-SINGLE-HOP` — Single-hop skywave

- **Catalog identity:** `concept_id` `CON-SKYWAVE-SINGLE-HOP`; `id_status` stable; preferred English name **Single-hop skywave**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: One ionospheric return via E/F; `realized_by` `CON-IONOSPHERIC-REFRACTION`.
- **Typed relationships (Catalog §5 vocabulary):** Skywave mode; realized_by `CON-IONOSPHERIC-REFRACTION` in prose; distinct from `CON-SKYWAVE-MULTI-HOP` and `CON-SPORADIC-E-HOP`.
- **Definition and physical explanation:** HF/MF propagation via one ionospheric return (single-hop E/F refraction) between endpoints.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF/MF planning scope in P.533/P.1147; P.1147 150–1700 kHz; P.533 HF circuit methods; no physical frequency cutoff claimed.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.1240-2/P.533-14/P.1147-4 direct definitions/methods; models are monthly-median/planning, not live link guarantees.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar cycle, season, local time, geomagnetic activity, path geometry and frequency determine support; monthly medians omit short-term variability.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-E-REGION`, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14/P.1147-4 monthly-median/climatological ray/field-strength methods; P.1240-2 MUF/ray prediction; P.1147 older broadcast/interference planning scope.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.1240-2, ITU-P.533-14, ITU-P.1147-4 (sky-wave definitions/methods); model: ITU-P.533-14, ITU-P.1147-4`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; monthly-median limits**. Monthly-median limits; not real-time or validated amateur prediction.
- **Education notes:** Plain language: a signal goes up to the ionosphere and comes back down once. Technical: one-hop skywave via ionospheric refraction; P.533/P.1147 planning scope. Misconception: single-hop predictions are live path guarantees.
- **Open questions:** (1) Verify MUF/OWF/ray-path conditions; (2) distinguish from multi-hop and ground wave; (3) amateur suitability unverified.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-skywave-multi-hop"></a>

#### `CON-SKYWAVE-MULTI-HOP` — Multi-hop skywave

- **Catalog identity:** `concept_id` `CON-SKYWAVE-MULTI-HOP`; `id_status` stable; preferred English name **Multi-hop skywave**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: Multiple ionosphere-ground hops; long path; `realized_by` `CON-IONOSPHERIC-REFRACTION`.
- **Typed relationships (Catalog §5 vocabulary):** Skywave mode; realized_by `CON-IONOSPHERIC-REFRACTION`; distinct from single-hop/chordal hop; context PONYATOV-2014.
- **Definition and physical explanation:** Skywave propagation via multiple ionosphere–ground hops for long paths; realized by repeated ionospheric refraction.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF/method-dependent; P.533/P.1147 planning domains; no physical cutoff.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.533-14/P.1147-4 methods; context Ponyatov 2014 observations; scope-limited, not event-resolved.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar/geomagnetic activity, season/time, path length/geometry and surface-reflection conditions; model scope is planning/climatological, not event-resolved.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-SOLAR-ACTIVITY`; ground-surface reflection context in prose (no explicit typed edge to `CON-REFLECTION` recorded for this concept).
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14/P.1147-4 multi-hop planning methods; Ponyatov-2014 superlong observations context; no real-time guarantee.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.533-14, ITU-P.1147-4 (sky-wave methods); context: PONYATOV-2014; model: ITU-P.533-14, ITU-P.1147-4`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; scope-limited**. Scope-limited; multi-hop field strength/absorption/noise uncertainties.
- **Education notes:** Plain language: a skywave can bounce between the ionosphere and ground multiple times to cover long distances. Technical: sequential refractions/ground reflections; planning model scope. Misconception: more hops always means better reliability.
- **Open questions:** (1) Hop partition/ground-reflection assumptions; (2) coordinate superlong/round-the-world observations; (3) amateur validation unverified.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-high-angle-skywave"></a>

#### `CON-HIGH-ANGLE-SKYWAVE` — High-angle skywave

- **Catalog identity:** `concept_id` `CON-HIGH-ANGLE-SKYWAVE`; `id_status` stable; preferred English name **High-angle skywave**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `GEOM`. Catalog scope: Near-vertical/high-elevation skywave geometry; `CON-NVIS` `specializes` it.
- **Typed relationships (Catalog §5 vocabulary):** Geometry; `CON-NVIS` `specializes` `CON-HIGH-ANGLE-SKYWAVE` (Catalog §2.3).
- **Definition and physical explanation:** High-elevation/near-vertical skywave geometry; NVIS specializes it for regional coverage.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Geometry concept not inherently frequency-bounded; operational NVIS context is treated separately in `CON-NVIS`; no invented numeric limit.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Witvliet 2017 direct NVIS overview; P.533 context; P.1240-2 context; no validated real-time NVIS predictor.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar/geomagnetic state, time/season/location and ionospheric critical-frequency conditions; requires suitable high-angle ray support; no universal numerical boundary asserted.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-SOLAR-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533 context; not a separate mechanism; NVIS operational overview.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: WITVLIET-2017 (peer-reviewed NVIS/high-angle overview); model: ITU-P.533-14; context: ITU-P.1240-2`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Geometry/operational concept; no separate physical mechanism or validated amateur predictor.
- **Education notes:** Plain language: signals sent steeply upward can come back down over a nearby region. Technical: high-angle geometry vs NVIS operational mode. Misconception: NVIS is a separate physical mechanism or uses any frequency.
- **Open questions:** (1) Frequency/antenna/elevation conditions from verified sources; (2) distinguish geometry from NVIS application; (3) link to Family 06.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-nvis"></a>

#### `CON-NVIS` — Near vertical incidence skywave (NVIS)

- **Catalog identity:** `concept_id` `CON-NVIS`; `id_status` stable; preferred English name **Near vertical incidence skywave (NVIS)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: Operational high-angle skywave subtype (`specializes` `CON-HIGH-ANGLE-SKYWAVE`) for regional coverage; not a separate mechanism.
- **Typed relationships (Catalog §5 vocabulary):** Mode; `specializes` `CON-HIGH-ANGLE-SKYWAVE`; context `FRISSELL-2023`/`ITU-P.533-14`.
- **Definition and physical explanation:** Near Vertical Incidence Skywave operational mode: high-angle skywave subtype used for regional coverage; same physics as high-angle skywave, not a separate mechanism.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Operational HF high-angle skywave subtype context; no universal frequency/elevation boundary invented; amateur-specific prediction limited.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Witvliet-2017 direct overview; P.533 context; no real-time NVIS predictor validated.
- **Geographic, geomagnetic, temporal and environmental conditions:** Requires high-angle ray support from the ionosphere; day/night, season, solar/geomagnetic variability and local terrain/antenna coupling matter (WITVLIET-2017 overview; no universal frequency/elevation threshold asserted).
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-SOLAR-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533 context; WITVLIET-2017 operational overview; amateur-specific prediction limited.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: WITVLIET-2017 (peer-reviewed NVIS overview); context: FRISSELL-2023; model: ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; amateur-specific prediction limited**. Amateur-specific prediction limited; operational/antenna coupling caveats.
- **Education notes:** Plain language: NVIS uses upward-directed HF signals for reliable regional coverage while avoiding skip-zone gaps. Technical: operational subtype of high-angle skywave; not a mechanism. Misconception: NVIS works identically on all HF frequencies and conditions.
- **Open questions:** (1) Antenna/elevation/frequency conditions; (2) verified amateur examples/limits; (3) separate from high-angle geometry.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-sporadic-e"></a>

#### `CON-SPORADIC-E` — Sporadic E (Es)

- **Catalog identity:** `concept_id` `CON-SPORADIC-E`; `id_status` stable; preferred English name **Sporadic E (Es)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN`. Catalog scope: Thin transient E-region ionization patches; **global occurrence not limited to ±60° geomagnetic latitude**. ITU-P.534-6 statistical field-strength method is restricted to ±60° geomagnetic latitude and warns that low-latitude Es must be distinguished from TEP.
- **Typed relationships (Catalog §5 vocabulary):** `is_a` named ionospheric phenomenon (Catalog §5 example); `CON-SPORADIC-E-HOP` is propagation mode from Es; medium/region for Es hop; no explicit edge otherwise.
- **Definition and physical explanation:** Thin, transient E-region ionization patches (Es); global occurrence not limited to ±60° geomagnetic latitude; P.534-6 statistical method restricted to ±60° and warns low-latitude Es vs TEP.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Impact frequency is application/geometry-dependent; no universal physical frequency limit established; ITU-P.534-6 statistical method scope is VHF and possibly higher HF (model scope, not a physical boundary).
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** MATHEWS-1998 direct physics review; ITU-P.534-6 statistical model restricted to ±60° geomagnetic latitude and up to 4000 km; IRI-2026/ITU-P.1239-4/FRISSELL-2023 context; day-to-day prediction limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Day-to-day, seasonal, local-time and geographic/geomagnetic variability; wind-shear/neutral dynamics; low-latitude distinction from TEP.
- **Media and environmental drivers:** `CON-E-REGION`, neutral atmosphere/winds, `CON-SOLAR-ACTIVITY` context.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.534-6 statistical Es field strength (VHF/HF, up to 4000 km, ±60° geomagnetic) restricted limitation; day-to-day prediction limited.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: MATHEWS-1998; model: ITU-P.534-6; context: ITU-P.1239-4, IRI-2026, FRISSELL-2023`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established phenomenon; day-to-day prediction limited**. Established phenomenon; day-to-day prediction limited; model latitude restriction must be preserved.
- **Education notes:** Plain language: temporary dense patches in the E region can reflect VHF/HF signals for short periods. Technical: Es is transient/localized; statistical P.534-6 scope; low-latitude Es vs TEP distinction. Misconception: Es is predictable like a permanent layer or limited to high latitudes.
- **Open questions:** (1) Global occurrence and low-latitude/TEP separation; (2) day-to-day prediction evidence; (3) verify P.534-6 scope limits.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-sporadic-e-hop"></a>

#### `CON-SPORADIC-E-HOP` — Sporadic-E hop/path

- **Catalog identity:** `concept_id` `CON-SPORADIC-E-HOP`; `id_status` stable; preferred English name **Sporadic-E hop/path**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: Oblique propagation from an Es layer/patch; `realized_by` `CON-IONOSPHERIC-REFRACTION` and/or `CON-SCATTERING` as applicable (partial reflection from thin layers follows the §2.3 terminology rule).
- **Typed relationships (Catalog §5 vocabulary):** Mode; `realized_by` `CON-IONOSPHERIC-REFRACTION` and/or `CON-SCATTERING` as applicable (Catalog §2.3); distinct from regular-layer skywave.
- **Definition and physical explanation:** Oblique propagation via a sporadic-E patch/layer; realized by ionospheric refraction and/or scattering as applicable; P.534-6 field-strength method.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** VHF and possibly higher HF; P.534-6 model scope; no universal frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.534-6 direct/model Es field-strength method; Mathews-1998 Es physics review; monthly/statistical, not event-resolved.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on Es patch occurrence/density/thickness/geometry; seasonal/time/latitude/solar/geomagnetic; day-to-day limited.
- **Media and environmental drivers:** `CON-SPORADIC-E`, `CON-E-REGION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.534-6 Es field-strength method restrictions (VHF, possibly higher HF; up to 4000 km; ±60° geomagnetic); no operational real-time prediction.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.534-6 (Es field-strength method), MATHEWS-1998 (Es physics review); model: ITU-P.534-6`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; scope-limited**. Scope-limited statistical method; day-to-day variability.
- **Education notes:** Plain language: a signal can bounce off a temporary E-region patch to reach farther on VHF/HF. Technical: Es hop uses refraction/partial reflection/scattering from thin layer; model scope. Misconception: Es hop is the same as regular F-layer skywave.
- **Open questions:** (1) Thin-layer mechanism terminology at the Family 03/04 cross-reference boundary; (2) model scope and latitude limits; (3) verify P.534-6 applicability and coordinate Family 04 cross-references.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-trans-equatorial-propagation"></a>

#### `CON-TRANS-EQUATORIAL-PROPAGATION` — Trans-equatorial propagation (TEP)

- **Catalog identity:** `concept_id` `CON-TRANS-EQUATORIAL-PROPAGATION`; `id_status` stable; preferred English name **Trans-equatorial propagation (TEP)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN`. Catalog scope: Long-distance VHF/HF propagation across geomagnetic equator; equatorial F-region irregularities/conjugate geometry; ITU-P.534-6 model distinguishes TEP from low-latitude Es.
- **Typed relationships (Catalog §5 vocabulary):** Named equatorial phenomenon; related to `CON-EQUATORIAL-SPREAD-F`/`CON-EQUATORIAL-PLASMA-BUBBLE`/`CON-FIELD-ALIGNED-IRREGULARITIES` in prose; P.534-6 distinguishes TEP from low-latitude Es.
- **Definition and physical explanation:** Long-distance VHF/HF propagation across the geomagnetic equator associated with equatorial F-region irregularities/conjugate geometry; mechanisms/predictability remain research.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Low-latitude/equatorial regions; VHF/HF propagation context; no verified universal frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Nielson-Crochet-1974 direct review; P.534-6 context distinguishes TEP from Es; no dedicated amateur predictor identified (Catalog review).
- **Geographic, geomagnetic, temporal and environmental conditions:** Low-latitude/equatorial regions and conjugate geometry; solar/geomagnetic/seasonal variability; mechanisms and day-to-day predictability remain research (NIELSON-CROCHET-1974 review; P.534-6 indicates distinction from low-latitude Es).
- **Media and environmental drivers:** `CON-EQUATORIAL-SPREAD-F`, `CON-EQUATORIAL-PLASMA-BUBBLE`, `CON-FIELD-ALIGNED-IRREGULARITIES`, `CON-GEOMAGNETIC-FIELD`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No dedicated operational TEP model in registered sources; P.534-6 warning only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: NIELSON-CROCHET-1974 (peer-reviewed TEP review); context: FRISSELL-2023, BHATTACHARYYA-2022; model: ITU-P.534-6 (distinguishes TEP from low-latitude Es)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established phenomenon; prediction research**. Mechanisms/predictability remain research; no dedicated predictor identified.
- **Education notes:** Plain language: distant VHF/HF paths can open across the magnetic equator between conjugate regions. Technical: equatorial irregularities/plasma structures; distinct from low-latitude Es. Misconception: TEP is just another name for Es.
- **Open questions:** (1) Mechanisms and day-to-day predictability; (2) coordinate equatorial phenomena entries; (3) no dedicated predictor claim.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.4 Path geometry and long-distance phenomena

<a id="con-chordal-hop"></a>

#### `CON-CHORDAL-HOP` — Chordal hop

- **Catalog identity:** `concept_id` `CON-CHORDAL-HOP`; `id_status` stable; preferred English name **Chordal hop**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE/GEOM`. Catalog scope: Successive ionospheric returns without ground reflection; ALBRECHT-1958/PONYATOV-2014 context; not separately parameterized in ITU-P.533-14. `contrasts_with` `CON-IONOSPHERIC-DUCTING`.
- **Typed relationships (Catalog §5 vocabulary):** `contrasts_with` `CON-IONOSPHERIC-DUCTING` (Catalog §2.3); `disputed_with` the chordal-hop/ducting boundary (Catalog §5 example); context `ITU-P.533-14`; not synonymous with ducting.
- **Definition and physical explanation:** Ray-geometry mode with successive ionospheric returns without ground reflection between hops; Albrecht 1958/Ponyatov 2014 theory/observations; not separately parameterized in P.533.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Research context; no verified general frequency limit; not an operational model.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Albrecht-1958/Ponyatov-2014 direct theory/observations; P.533 context only; no operational modern model.
- **Geographic, geomagnetic, temporal and environmental conditions:** Requires successive ionospheric returns without intervening ground reflection; ray geometry and ionospheric conditions matter; sparse/limited observations.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-IONOSPHERIC-REFRACTION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No dedicated operational prediction model; research observations only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ALBRECHT-1958, PONYATOV-2014 (chordal-hop theory/observations); context: ITU-P.533-14 (not separately parameterized)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Provisional; research-limited**. Research-limited; sparse validation; no operational modern model.
- **Education notes:** Plain language: a ray can bounce from one part of the ionosphere to another without hitting the ground. Technical: chordal-hop geometry vs ionospheric ducting; historical research. Misconception: chordal hop is the same as an ionospheric duct or routine HF prediction.
- **Open questions:** (1) Mechanism/observation evidence and validation; (2) boundary with ionospheric ducting; (3) no amateur prediction claim.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-ducting"></a>

#### `CON-IONOSPHERIC-DUCTING` — Ionospheric ducting

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-DUCTING`; `id_status` stable; preferred English name **Ionospheric ducting**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED/MODE`. Catalog scope: Field-aligned plasma-duct guided propagation; research/limited; `contrasts_with` `CON-CHORDAL-HOP`; distinct from `CON-EARTH-IONOSPHERE-WAVEGUIDE`.
- **Typed relationships (Catalog §5 vocabulary):** `contrasts_with` `CON-CHORDAL-HOP` (Catalog §2.3); `disputed_with` the chordal-hop/ducting boundary (Catalog §5 example); distinct from `CON-EARTH-IONOSPHERE-WAVEGUIDE`; provisional.
- **Definition and physical explanation:** Guided propagation in field-aligned ionospheric plasma ducts/structures; provisional research topic, distinct from Earth–ionosphere waveguide and chordal hop.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Research/limited; no verified operational frequency range or prediction method.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Toman-1979 direct review; research-limited; no operational amateur predictor.
- **Geographic, geomagnetic, temporal and environmental conditions:** Requires field-aligned plasma density structures/tilts; geomagnetic/ionospheric conditions; sparse evidence.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-GEOMAGNETIC-FIELD`, `CON-F2-REGION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No operational prediction model; research review only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: TOMAN-1979 (peer-reviewed ionospheric-ducting review)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Provisional; research-limited**. Research-limited; no amateur prediction/validation.
- **Education notes:** Plain language: a radio ray might be guided along a tube of enhanced ionospheric plasma. Technical: field-aligned ducts vs chordal hop vs Earth–ionosphere waveguide. Misconception: ionospheric ducting is an established HF prediction method.
- **Open questions:** (1) Evidence for duct occurrence/guidance; (2) distinguish from chordal hop and waveguide; (3) preserve provisional status.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-short-path"></a>

#### `CON-SHORT-PATH` — Short path geometry

- **Catalog identity:** `concept_id` `CON-SHORT-PATH`; `id_status` stable; preferred English name **Short path geometry**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `GEOM`. Catalog scope: Great-circle short-way geometry.
- **Typed relationships (Catalog §5 vocabulary):** Path geometry; paired/distinguished from `CON-LONG-PATH` in prose; no explicit typed edge recorded.
- **Definition and physical explanation:** Great-circle short-way path geometry between endpoints; standard planning geometry baseline.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Geometry concept; no physical frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.533-14/P.1240-2 definitions; method geometry only.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on endpoint coordinates; path distance/azimuth; independent of frequency except propagation mode.
- **Media and environmental drivers:** Endpoint geometry; path geometry calculations.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14/P.1240-2 short-path definitions; no propagation prediction by itself.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.533-14, ITU-P.1240-2 (short-path geometry definitions)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Geometry only; not a propagation model or validation.
- **Education notes:** Plain language: the shorter great-circle route between two points. Technical: short-way geometry vs long-way; no mode inference. Misconception: short path is always the better/stronger path.
- **Open questions:** (1) Antipodal/ambiguity handling; (2) coordinate path geometry with Family 05/06.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-long-path"></a>

#### `CON-LONG-PATH` — Long path geometry

- **Catalog identity:** `concept_id` `CON-LONG-PATH`; `id_status` stable; preferred English name **Long path geometry**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `GEOM`. Catalog scope: Long-way great-circle geometry.
- **Typed relationships (Catalog §5 vocabulary):** Path geometry; distinguished from `CON-SHORT-PATH`; Ponyatov context for superlong observations; no explicit typed edge.
- **Definition and physical explanation:** Long-way great-circle path geometry between endpoints, distinct from the short-way geometry; used as a path-geometry context for long/superlong paths.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Geometry concept; no physical frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.533-14 long-path definitions; Ponyatov-2014 context; no standalone prediction model.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on endpoint geometry and path direction; path distance can be a large fraction of Earth's circumference; mode/ionospheric conditions matter.
- **Media and environmental drivers:** Endpoint geometry; path geometry; ionospheric conditions.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14 long-path geometry; context Ponyatov observations.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.533-14 (long-path geometry); context: PONYATOV-2014 (superlong/round-the-world observations)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Geometry only; not a propagation prediction.
- **Education notes:** Plain language: the long way around the Earth between two points. Technical: long-way great-circle geometry; distinct from short path. Misconception: long-path is always weaker or impossible.
- **Open questions:** (1) Geometry/antipodal handling; (2) round-the-world path distinctions; (3) model support.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-round-the-world-propagation"></a>

#### `CON-ROUND-THE-WORLD-PROPAGATION` — Round-the-world HF propagation

- **Catalog identity:** `concept_id` `CON-ROUND-THE-WORLD-PROPAGATION`; `id_status` stable; preferred English name **Round-the-world HF propagation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: Circumnavigating HF paths; sparse validation.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/mode; Ponyatov-2014 direct observations; P.533 context; no explicit typed edge recorded.
- **Definition and physical explanation:** Circumnavigating HF propagation phenomenon/path; sparse experimental validation (Ponyatov 2014); distinct from generic long-path geometry.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF research; no verified operational frequency range or prediction.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** PONYATOV-2014 experimental observations; ITU-P.533-14 context only (no operational model registered); scope-limited/research with sparse observations.
- **Geographic, geomagnetic, temporal and environmental conditions:** Requires global path/ionospheric and surface conditions; rare/limited observations; solar/geomagnetic variability.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-LONG-PATH`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No operational validated predictor; experimental observations only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: PONYATOV-2014 (peer-reviewed observations/path features); context: ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Scope-limited/research; sparse observations**. Sparse observations; no general operational prediction or amateur claim.
- **Education notes:** Plain language: signals that travel all the way around the world via ionospheric paths. Technical: circumnavigating HF paths vs ordinary long path; Ponyatov observations. Misconception: every long HF path is round-the-world.
- **Open questions:** (1) Evidence/path features and reproducibility; (2) relation to multi-hop/ducting; (3) keep scope-limited status.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-greyline"></a>

#### `CON-GREYLINE` — Greyline propagation

- **Catalog identity:** `concept_id` `CON-GREYLINE`; `id_status` stable; preferred English name **Greyline propagation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/GEOM`. Catalog scope: Sunrise/sunset terminator enhancement; not a mechanism.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/geometry; context Frissell-2023/P.533; no explicit typed edge.
- **Definition and physical explanation:** Propagation enhancement along the sunrise/sunset terminator; phenomenon/geometry, not a separate mechanism; Lo 2022 7 MHz beacon study.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Specific 7 MHz study; general frequency dependence unverified; no hard frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Lo-2022 empirical 7 MHz beacon study; Frissell/P.533 context; no general greyline predictor.
- **Geographic, geomagnetic, temporal and environmental conditions:** Sunrise/sunset terminator geometry, time/season/latitude; empirical study limited to specific network/frequency.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`/terminator illumination; `CON-IONOSPHERE`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No general validated greyline model; empirical 7 MHz study only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: LO-2022 (peer-reviewed 7 MHz greyline study); context: FRISSELL-2023, ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established phenomenon; prediction limited**. Prediction limited; specific-frequency (7 MHz) study scope.
- **Education notes:** Plain language: paths along the day/night boundary can sometimes be stronger. Technical: terminator geometry/illumination effect, not a mechanism. Misconception: greyline guarantees long-distance communication every day.
- **Open questions:** (1) Frequency/time/latitude dependence; (2) distinguish from ordinary day/night skywave changes; (3) validated prediction evidence.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-skip-zone"></a>

#### `CON-SKIP-ZONE` — Skip distance/zone

- **Catalog identity:** `concept_id` `CON-SKIP-ZONE`; `id_status` stable; preferred English name **Skip distance/zone**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `GEOM`. Catalog scope: Region between ground wave and nearest skywave return; not a sharp boundary.
- **Typed relationships (Catalog §5 vocabulary):** Geometry; P.533-14/P.1147-4 sky-wave path geometry; distinct from `CON-GROUND-WAVE`/skywave modes.
- **Definition and physical explanation:** Region between ground-wave coverage and nearest skywave return where skywave is absent; not a sharp boundary.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF/MF geometry depending on frequency, ionosphere and ground-wave; no universal numeric limit.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.533-14/P.1147-4 definitions/methods; planning geometry only.
- **Geographic, geomagnetic, temporal and environmental conditions:** Varies with frequency, solar/geomagnetic conditions, time, ground conductivity and antenna; not sharp.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-D-REGION` (absorption), `CON-GROUND-WAVE` context.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14/P.1147-4 sky-wave geometry; no standalone predictive model.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.533-14, ITU-P.1147-4 (sky-wave path geometry)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established**. Geometry/planning concept; no sharp boundary or universal values.
- **Education notes:** Plain language: the gap where a skywave skips over before returning to Earth. Technical: frequency/ionosphere-dependent skip distance/zone, not an absolute line. Misconception: skip zone is identical on every band/time.
- **Open questions:** (1) Band/time dependence examples from verified sources; (2) coordinate with NVIS/ground-wave; (3) no hard global boundary.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-long-delayed-echo"></a>

#### `CON-LONG-DELAYED-ECHO` — Long-delayed echoes (LDE)

- **Catalog identity:** `concept_id` `CON-LONG-DELAYED-ECHO`; `id_status` stable; preferred English name **Long-delayed echoes (LDE)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN`. Catalog scope: Rare seconds-delayed echoes; proposed magnetospheric/ionospheric ducting/plasma mechanisms; contested.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon; `disputed_with` contested mechanisms (Catalog §5 example); VIDMAR-CRAWFORD-1985 observations/mechanism discussion; FRISSELL-2023 context; no explicit other typed edge recorded.
- **Definition and physical explanation:** Long-delayed echoes (LDE): rare seconds-delayed echoes with proposed magnetospheric/ionospheric ducting/plasma mechanisms; contested and research-limited; no reliable prediction.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF observations; no verified frequency/geometry bounds; rare/contested.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** VIDMAR-CRAWFORD-1985 direct observations/mechanism discussion; no reliable prediction method; research/contested.
- **Geographic, geomagnetic, temporal and environmental conditions:** Rare events; conditions/mechanisms uncertain; contested.
- **Media and environmental drivers:** `CON-IONOSPHERE`/contested mechanisms; no established driver.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No operational prediction model; research only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: VIDMAR-CRAWFORD-1985 (peer-reviewed LDE observations/mechanism discussion); context: FRISSELL-2023`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Research/contested**. Contested; no reliable prediction.
- **Education notes:** Plain language: occasionally radio signals are heard after unusually long delays; the cause is still debated. Technical: LDE observations vs contested mechanisms; not a practical prediction mode. Misconception: LDEs are routine long-path propagation.
- **Open questions:** (1) Mechanism evidence/validation; (2) keep research/contested status; (3) no operational prediction claim.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.5 Disturbances, auroral/space-weather effects and irregularities

<a id="con-aurora"></a>

#### `CON-AURORA` — Aurora/auroral ionization

- **Catalog identity:** `concept_id` `CON-AURORA`; `id_status` stable; preferred English name **Aurora/auroral ionization**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/ENV`. Catalog scope: Auroral-zone ionization and HF absorption associated with precipitating auroral electrons (high-latitude D-region context); optical aurora morphology and general magnetospheric particle acceleration are not established by the registered sources.
- **Typed relationships (Catalog §5 vocabulary):** `driven_by` geomagnetic/particle precipitation (Catalog §5 example); environmental/ionospheric event for `CON-AURORAL-ABSORPTION`/`CON-AURORAL-SCATTER`; no other typed edge.
- **Definition and physical explanation:** Auroral ionization/phenomenon driven by particle precipitation in high-latitude/auroral zones; source of auroral HF absorption and related effects; broader visible-aurora context limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** High-latitude/auroral-zone phenomenon; no single frequency limit; HF absorption/VHF scatter are separate effects.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Greenberg-LaBelle-2002 direct HF absorption study; NOAA-OVATION aurora forecast proxy (not path model); Frissell/NOAA SCALES/P.533 context.
- **Geographic, geomagnetic, temporal and environmental conditions:** Auroral zone/geomagnetic latitude, geomagnetic activity, particle precipitation, season/time; OVATION 30–90 min forecast with Kp fallback limitations.
- **Media and environmental drivers:** Geomagnetic/particle precipitation, `CON-GEOMAGNETIC-ACTIVITY`, `CON-SOLAR-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** NOAA-OVATION visible-aurora/particle proxy only; not VHF/HF path model; Greenberg single-receiver absorption modeling context.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: GREENBERG-LABELLE-2002 (peer-reviewed auroral HF absorption measurement/modeling); model: NOAA-OVATION; context: FRISSELL-2023 (auroral-zone particle precipitation/TID context), NOAA-SCALES, ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; auroral-zone ionization/absorption scope; broader aurora context limited**. Auroral-zone ionization/absorption scope; broader visible-aurora context limited.
- **Education notes:** Plain language: energetic particles create extra ionization in the auroral zone, affecting HF/VHF signals. Technical: aurora event/ionization driver vs specific absorption/scatter effects. Misconception: an aurora forecast is a path propagation forecast.
- **Open questions:** (1) Link particle precipitation to absorption/scatter; (2) OVATION scope/limitations; (3) separate auroral scatter/absorption.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-auroral-scatter"></a>

#### `CON-AURORAL-SCATTER` — Auroral scatter/propagation

- **Catalog identity:** `concept_id` `CON-AURORAL-SCATTER`; `id_status` stable; preferred English name **Auroral scatter/propagation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: VHF/UHF forward/side scatter from auroral E-region field-aligned irregularities. No dedicated ITU-R prediction identified in 2026-12-22 review; no direct scatter source in §12.
- **Typed relationships (Catalog §5 vocabulary):** Mode/phenomenon; distinct from `CON-AURORA` event and `CON-AURORAL-ABSORPTION`; context NOAA-OVATION only; no explicit typed edge recorded.
- **Definition and physical explanation:** Auroral scatter/propagation: VHF/UHF forward/side scatter from auroral E-region field-aligned irregularities; Catalog marks Research-pending because no direct scatter mechanism/prediction source is registered.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** VHF/UHF scatter context implied by Catalog; no verified physical frequency limits or prediction method.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Context NOAA-OVATION driver only; pending direct scatter mechanism/prediction source; no operational model.
- **Geographic, geomagnetic, temporal and environmental conditions:** High-latitude/auroral zones and geomagnetic activity; sparse direct evidence.
- **Media and environmental drivers:** `CON-AURORA`, particle precipitation; context NOAA-OVATION.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No direct registered source/model; Research-pending.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: NOAA-OVATION (driver context only); pending: direct scatter mechanism/prediction source required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (direct scatter source required)**. Direct scatter source required; not validated.
- **Education notes:** Plain language: VHF/UHF signals can scatter off auroral ionization, but this Catalog lacks a direct scatter source. Technical: separate phenomenon from auroral absorption; OVATION is driver context only. Misconception: OVATION predicts auroral scatter links.
- **Open questions:** (1) Identify/register direct auroral scatter mechanism/prediction source; (2) preserve research-pending; (3) coordinate with auroral absorption.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-auroral-absorption"></a>

#### `CON-AURORAL-ABSORPTION` — Auroral absorption

- **Catalog identity:** `concept_id` `CON-AURORAL-ABSORPTION`; `id_status` stable; preferred English name **Auroral absorption**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/EFF`. Catalog scope: HF absorption from auroral electron precipitation; single-receiver HF measurement/modeling context (Greenberg & LaBelle 2002); other observation methods and climatologies deferred to Family 03/observations.
- **Typed relationships (Catalog §5 vocabulary):** Effect/phenomenon distinct from `CON-AURORA` driver and `CON-IONOSPHERIC-ABSORPTION` general mechanism; context P.533/NOAA-SCALES.
- **Definition and physical explanation:** HF absorption from auroral electron precipitation/ionization in auroral zones; local prediction limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF absorption; no universal frequency limit; high-latitude/auroral dependence.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Greenberg-LaBelle-2002 direct measurement/modeling; P.533/NOAA-SCALES context; single-receiver study, not global/path exact.
- **Geographic, geomagnetic, temporal and environmental conditions:** Auroral zone/geomagnetic latitude, geomagnetic activity/particle precipitation, time; local prediction limited.
- **Media and environmental drivers:** `CON-AURORA` (auroral electron precipitation/ionization) and `CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533 can account for auroral loss in HF planning; no local real-time predictor from registered sources.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: GREENBERG-LABELLE-2002 (peer-reviewed auroral HF absorption measurement/modeling); context: ITU-P.533-14, NOAA-SCALES`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; local prediction limited**. Local prediction limited; single-receiver evidence scope.
- **Education notes:** Plain language: particle precipitation increases absorption of HF signals passing through auroral regions. Technical: auroral absorption effect vs general D-region absorption and auroral scatter. Misconception: auroral absorption affects all latitudes equally.
- **Open questions:** (1) Path/geometry dependence and local prediction; (2) verify P.533 auroral loss applicability; (3) coordinate with P.531/PCA.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-sudden-ionospheric-disturbance"></a>

#### `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` — Sudden ionospheric disturbance (SID)/solar flare HF blackout

- **Catalog identity:** `concept_id` `CON-SUDDEN-IONOSPHERIC-DISTURBANCE`; `id_status` stable; preferred English name **Sudden ionospheric disturbance (SID)/solar flare HF blackout**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/EFF`. Catalog scope: Solar-flare EUV/X-ray enhancement causing rapid D-region ionization and collisional absorption (dayside HF blackout/SID); path-specific HF impact variable; LF/VLF phase effects and detailed mechanisms deferred to Family 03.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/effect; `driven_by` solar X-ray/EUV flare (Catalog §5 example); distinct from `CON-IONOSPHERIC-ABSORPTION` general mechanism and `CON-POLAR-CAP-ABSORPTION`.
- **Definition and physical explanation:** Sudden ionospheric disturbance (SID)/solar-flare HF blackout on sunlit side due to flare X-ray/EUV enhanced D-region absorption.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF sunlit-side blackout; no physical frequency boundary invented; path impact variable.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** FRISSELL-2023 direct review; NOAA-GOES-XRAY direct flare X-ray-flux product scope; NOAA-DRAP empirical model; NOAA-SCALES/ITU-P.533-14 context; no path-specific blackout guarantee.
- **Geographic, geomagnetic, temporal and environmental conditions:** Sunlit-side only; flare X-ray/EUV flux/timing; flares vary; path impact variable; geostationary GOES measurement.
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, `CON-D-REGION`, flare X-ray/EUV.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** D-RAP empirical absorption maps vs actual path; GOES X-ray flux product scope; no path-specific blackout prediction guarantee.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed review of flare EUV/X-ray D-region absorption/HF fade), NOAA-GOES-XRAY (flare X-ray flux product); model: NOAA-DRAP; context: NOAA-SCALES, ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established phenomenon; path-specific impact variable**. Path-specific impact variable; event prediction limited.
- **Education notes:** Plain language: a solar flare can cause sudden HF radio blackouts on the daylit side. Technical: SID/blackout via D-region absorption; GOES X-ray/D-RAP context, not path guarantee. Misconception: every flare produces the same blackout everywhere.
- **Open questions:** (1) Path/sunlit-side dependence and recovery; (2) verify GOES/D-RAP product scope; (3) coordinate with solar-activity/absorption.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-polar-cap-absorption"></a>

#### `CON-POLAR-CAP-ABSORPTION` — Polar cap absorption (PCA)

- **Catalog identity:** `concept_id` `CON-POLAR-CAP-ABSORPTION`; `id_status` stable; preferred English name **Polar cap absorption (PCA)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/EFF`. Catalog scope: Polar-cap D-region absorption (PCA) associated with solar energetic proton events affecting the high-latitude ionosphere; NOAA GOES proton-flux and D-RAP polar-absorption products provide operational context.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/effect; driven by SEP/particle flux, distinct from auroral absorption/SID; context NOAA-SCALES/NOAA-DRAP.
- **Definition and physical explanation:** Polar cap absorption (PCA) driven by solar energetic particles (SEPs) ionizing the high-latitude D region and absorbing HF signals.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** High-latitude/polar cap HF absorption; no hard frequency boundary invented.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** FRISSELL-2023 direct review; NOAA-GOES-PROTON direct proton-flux product scope; NOAA-DRAP empirical model; NOAA-SCALES context; event prediction limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Polar-cap/high-latitude region and solar energetic proton events; geomagnetic/access context; event timing/severity variable (NOAA products own scope; not local path guarantee).
- **Media and environmental drivers:** `CON-SOLAR-ACTIVITY`, solar energetic particles, `CON-D-REGION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** GOES proton flux measurement (geostationary, 5-min averages) vs D-RAP empirical absorption; not direct D-region/HF observation; event prediction limited.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed review of SEP-driven polar cap absorption), NOAA-GOES-PROTON (proton flux product); model: NOAA-DRAP; context: NOAA-SCALES`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established phenomenon; event prediction limited**. Event prediction limited; product scope caveats.
- **Education notes:** Plain language: protons from the Sun can ionize the polar upper atmosphere and absorb HF signals over polar paths. Technical: PCA via SEP/D-region ionization; GOES proton flux vs D-RAP absorption. Misconception: GOES proton flux directly measures HF absorption at any path.
- **Open questions:** (1) SEP-to-D-region absorption relation; (2) event prediction limits; (3) coordinate GOES proton/D-RAP scopes.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-storm"></a>

#### `CON-IONOSPHERIC-STORM` — Ionospheric storms

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-STORM`; `id_status` stable; preferred English name **Ionospheric storms**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/ENV`. Catalog scope: Positive/negative ionospheric response to geomagnetic activity; `driven_by` `CON-GEOMAGNETIC-ACTIVITY`; complex regional response.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/response; `driven_by` `CON-GEOMAGNETIC-ACTIVITY`/solar-wind coupling in prose (Catalog §2.3); distinct from geomagnetic activity driver.
- **Definition and physical explanation:** Ionospheric storm: perturbed ionospheric response to geomagnetic activity/solar-wind coupling, with positive/negative phase and regional variability.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Ionospheric storm affects HF/trans-ionospheric systems; no single frequency boundary; response varies by region/storm phase.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** FRISSELL-2023 direct review; IRI-2026 model storm effects; NOAA-SCALES/NOAA-KP/WDC-DST context; forecast-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Geomagnetic latitude/region, storm phase, season/local time, solar activity; positive/negative storm responses vary.
- **Media and environmental drivers:** `CON-GEOMAGNETIC-ACTIVITY`, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-FIELD`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** IRI-2026 storm effects option; no precise local forecast; indices context only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed storm studies); model: IRI-2026; context: NOAA-SCALES, NOAA-KP, WDC-DST`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; forecast-limited**. Forecast-limited; regional storm response uncertain.
- **Education notes:** Plain language: geomagnetic disturbances can raise or lower ionospheric electron density and disrupt HF/satellite links. Technical: ionospheric storm response vs geomagnetic storm driver; regional/phase variability. Misconception: a geomagnetic storm index tells you the exact HF effect at your path.
- **Open questions:** (1) Positive/negative storm mechanisms and regional predictors; (2) IRI storm option limits; (3) coordinate with geomagnetic activity.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-traveling-ionospheric-disturbance"></a>

#### `CON-TRAVELING-IONOSPHERIC-DISTURBANCE` — Traveling ionospheric disturbances (TID)

- **Catalog identity:** `concept_id` `CON-TRAVELING-IONOSPHERIC-DISTURBANCE`; `id_status` stable; preferred English name **Traveling ionospheric disturbances (TID)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN`. Catalog scope: Propagating ionospheric density perturbations; HF Doppler/TEC effects.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon; distinct from `CON-IONOSPHERIC-STORM`; Frissell-2023 remote-sensing review; no explicit typed edge recorded.
- **Definition and physical explanation:** Traveling ionospheric disturbance (TID): propagating wave-like perturbation of ionospheric electron density; affects HF/trans-ionospheric paths; prediction limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Broad ionospheric effect; no verified single frequency cutoff; TID impacts vary by path/frequency.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** FRISSELL-2023 direct remote-sensing review; no dedicated TID prediction model registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Solar/geomagnetic/auroral forcing, local time/season/region; transient; prediction limited.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`, `CON-AURORA` context.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No operational TID predictor registered; research/remote-sensing context.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: FRISSELL-2023 (peer-reviewed TID remote-sensing review)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; prediction limited**. Prediction limited; observation/validation sparse.
- **Education notes:** Plain language: wave-like ripples in the ionosphere can disturb radio paths temporarily. Technical: TID as traveling density perturbation vs storm; remote-sensing evidence. Misconception: TIDs are static local conditions.
- **Open questions:** (1) Detection/observation methods and provenance; (2) propagation effects/severity; (3) prediction research.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-equatorial-spread-f"></a>

#### `CON-EQUATORIAL-SPREAD-F` — Equatorial spread F (ESF)

- **Catalog identity:** `concept_id` `CON-EQUATORIAL-SPREAD-F`; `id_status` stable; preferred English name **Equatorial spread F (ESF)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN`. Catalog scope: Post-sunset equatorial F-region irregularity/ionogram spread-F.
- **Typed relationships (Catalog §5 vocabulary):** `manifests_as` spread-F ionogram signature (Catalog §5 example); related to `CON-EQUATORIAL-PLASMA-BUBBLE`/`CON-FIELD-ALIGNED-IRREGULARITIES` in prose; context IRI-2026 occurrence maps; no other explicit typed edge recorded.
- **Definition and physical explanation:** Equatorial spread F (ESF): equatorial F-region irregularity phenomenon, often associated with plasma bubbles; strong day-to-day variability remains open.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Equatorial irregularity phenomenon; impacts are path/frequency-dependent; no universal frequency boundary established.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Bhattacharyya-2022/Patil-2023 direct reviews; IRI-2026 spread-F occurrence maps context; day-to-day prediction open.
- **Geographic, geomagnetic, temporal and environmental conditions:** Low-latitude/equatorial, evening/night, seasonal/solar/geomagnetic variability; regional longitudes differ.
- **Media and environmental drivers:** `CON-EQUATORIAL-PLASMA-BUBBLE`, equatorial electrodynamics, `CON-SOLAR-ACTIVITY`, `CON-GEOMAGNETIC-ACTIVITY`.
- **Observables and signatures:** Catalog §5 illustrates `manifests_as` spread-F ionogram signature; no `SIG-*` record is registered for this concept in Catalog v1.0 and no direct signature mapping is asserted here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** IRI occurrence maps context only; no local day-to-day forecast.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: BHATTACHARYYA-2022, PATIL-2023; context: IRI-2026 (spread-F occurrence maps)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; day-to-day variability open**. Day-to-day variability open; prediction limited.
- **Education notes:** Plain language: irregular patches of equatorial ionosphere distort or scatter radio signals, especially at night. Technical: ESF/equatorial irregularities vs plasma bubble; statistical occurrence maps. Misconception: spread-F maps predict whether a path opens tonight.
- **Open questions:** (1) ESF/EPB relation and observation signatures; (2) day-to-day prediction; (3) coordinate equatorial HF/scintillation entries.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-equatorial-plasma-bubble"></a>

#### `CON-EQUATORIAL-PLASMA-BUBBLE` — Equatorial plasma bubble (EPB)

- **Catalog identity:** `concept_id` `CON-EQUATORIAL-PLASMA-BUBBLE`; `id_status` stable; preferred English name **Equatorial plasma bubble (EPB)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/MED`. Catalog scope: Low-density field-aligned plasma depletions; scintillation driver. IRI spread-F occurrence is contextual proxy, not direct EPB observation/prediction.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/medium; related to `CON-EQUATORIAL-SPREAD-F`/`CON-FIELD-ALIGNED-IRREGULARITIES` in prose; IRI-2026 proxy/context only; no explicit typed edge.
- **Definition and physical explanation:** Equatorial plasma bubble (EPB): low-density field-aligned plasma depletions acting as a scintillation driver; IRI spread-F occurrence is contextual proxy only, not direct EPB observation or prediction.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Equatorial/low-latitude ionospheric structure; impacts trans-ionospheric/equatorial paths; frequency effect path-dependent.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** BHATTACHARYYA-2022/PATIL-2023 direct reviews; IRI-2026 context/proxy; no validated operational local prediction.
- **Geographic, geomagnetic, temporal and environmental conditions:** Equatorial/low-latitude ionosphere; seasonal/solar/geomagnetic variability and longitude; generation/perturbation physics remain research (source reviews; event-time details require source-clause verification).
- **Media and environmental drivers:** Equatorial electrodynamics/neutral winds/geomagnetic field; `CON-EQUATORIAL-SPREAD-F`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No operational EPB predictor registered; IRI context only.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: BHATTACHARYYA-2022, PATIL-2023; context: IRI-2026 (proxy/context only)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; prediction limited**. Prediction limited; variability/mechanism open.
- **Education notes:** Plain language: large low-density plasma bubbles form over the equator at night and disturb radio signals. Technical: EPB medium/irregularity vs ESF signature; scintillation/scattering links. Misconception: EPBs are the same as geomagnetic storms.
- **Open questions:** (1) Bubble detection/observation and scintillation relationship; (2) local prediction/validation; (3) coordinate equatorial entries.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-field-aligned-irregularities"></a>

#### `CON-FIELD-ALIGNED-IRREGULARITIES` — Field-aligned irregularities (FAI)

- **Catalog identity:** `concept_id` `CON-FIELD-ALIGNED-IRREGULARITIES`; `id_status` stable; preferred English name **Field-aligned irregularities (FAI)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/MED`. Catalog scope: Electron-density irregularities along geomagnetic field; VHF/UHF scatter/scintillation.
- **Typed relationships (Catalog §5 vocabulary):** Phenomenon/medium; linked to EPB/ESF/equatorial HF scattering/scintillation in prose; P.531-16 context; no explicit typed edge.
- **Definition and physical explanation:** Field-aligned irregularities (FAI): plasma density irregularities elongated along geomagnetic field lines; source of scattering/scintillation; parameterization limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Ionospheric/equatorial irregularity phenomenon; frequency/path effects vary; no single boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** BHATTACHARYYA-2022/PATIL-2023/FRISSELL-2023 direct descriptions; P.531-16 context; parameterization limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Equatorial/low-latitude ionosphere, geomagnetic field alignment, night/solar/geomagnetic variability.
- **Media and environmental drivers:** `CON-GEOMAGNETIC-FIELD`, `CON-EQUATORIAL-PLASMA-BUBBLE`, equatorial E/F region plasma processes.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** Context descriptions; no dedicated operational predictor registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: BHATTACHARYYA-2022, PATIL-2023, FRISSELL-2023 (peer-reviewed descriptions); context: ITU-P.531-16`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; parameterization limited**. Parameterization limited.
- **Education notes:** Plain language: narrow, aligned plasma irregularities scatter radio waves and cause scintillation. Technical: FAI geometry/scale vs ESF/EPB/scintillation; parameterization limits. Misconception: FAI are identical to geomagnetic field variations.
- **Open questions:** (1) Parameterization/observation methods; (2) link to scintillation/ionospheric scatter; (3) coordinate with Family 05/06.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-scatter"></a>

#### `CON-IONOSPHERIC-SCATTER` — Ionospheric scatter

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-SCATTER`; `id_status` stable; preferred English name **Ionospheric scatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: Umbrella ionospheric-scatter phenomenon/mode spanning HF–UHF and forward/side/back geometries, produced by scattering from ionospheric irregularities/common volumes; frequency and geometry are applicability attributes, not definitional boundaries. `CON-IONOSPHERIC-BACKSCATTER` and `CON-EQUATORIAL-HF-SCATTERING` each `specializes` it; shared parent classification does not imply identical physical conditions or prediction models. ITU-P.844-1/ITU-P.531-16 provide sharing/ionospheric context only; direct definitional/amateur evidence and prediction method pending.
- **Typed relationships (Catalog §5 vocabulary):** Umbrella phenomenon/mode; `CON-IONOSPHERIC-BACKSCATTER` `specializes` it (provisional); `CON-EQUATORIAL-HF-SCATTERING` `specializes` it (Catalog §2.3); context P.844-1/P.531-16.
- **Definition and physical explanation:** Ionospheric scatter umbrella mode/phenomenon spanning HF–UHF and forward/side/back geometry, produced by scattering from ionospheric irregularities/common volumes; Catalog marks Research-pending due to missing direct definitional/amateur evidence/prediction method.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF–UHF umbrella per Catalog §2.3; not definitional limit; specific modes differ; research-pending.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Context P.844-1/P.531-16 only; pending direct definitional/amateur evidence and prediction method.
- **Geographic, geomagnetic, temporal and environmental conditions:** Ionospheric irregularities/auroral/equatorial/common volumes, frequency/geometry vary; sparse validation.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-FIELD-ALIGNED-IRREGULARITIES`, `CON-AURORA` context.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No direct registered prediction model; Research-pending.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.844-1 (VHF/UHF sharing context), ITU-P.531-16 (ionospheric-effects context); pending: direct definitional/amateur evidence and prediction method required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (umbrella classification; direct source/validation required)**. Umbrella classification; direct source/validation required.
- **Education notes:** Plain language: ionospheric irregularities can scatter radio signals over the horizon or back toward the transmitter. Technical: umbrella across HF–UHF and geometries; not one physical condition/model. Misconception: all ionospheric scattering has the same mechanism or established amateur prediction.
- **Open questions:** (1) Identify direct definitional/prediction sources; (2) distinguish scattering from refraction/absorption; (3) preserve research-pending.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-scintillation"></a>

#### `CON-IONOSPHERIC-SCINTILLATION` — Ionospheric scintillation

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-SCINTILLATION`; `id_status` stable; preferred English name **Ionospheric scintillation**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/EFF`. Catalog scope: Rapid amplitude/phase/angle fluctuations from electron-density irregularities; GNSS/beacon observations. Frequency dependence is observation/model-context dependent: P.531-16 public scope describes ionospheric effects generally from 0.1 to 12 GHz or above critical frequency to tens of GHz, while its scintillation section notes effects may be observed occasionally up to 10 GHz and describes frequency dependence (e.g., S4 scaling in weak/moderate regimes); these are not physical frequency boundaries. Exact frequency/elevation/model-validity details deferred to Family 03.
- **Typed relationships (Catalog §5 vocabulary):** `occurs_in` `CON-IONOSPHERE` and `manifests_as` amplitude/phase fluctuations (Catalog §5 examples); distinct from `CON-TROPOSPHERIC-SCINTILLATION`; linked to EPB/FAI in prose.
- **Definition and physical explanation:** Rapid amplitude/phase fluctuations of trans-ionospheric radio waves due to electron-density irregularities; P.531-16 definition/effects; short-term prediction limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** P.531-16 scope 0.1–12 GHz or above critical up to tens GHz for satellite planning; not universal physical limit; severity frequency/geometry dependent.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.531-16 direct/model (public excerpt verified; full text not reviewed); P.618-14 model; Bhattacharyya/Patil context; short-term prediction limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Equatorial/high-latitude/auroral ionosphere, local time/season/solar/geomagnetic activity; path elevation/geometry.
- **Media and environmental drivers:** `CON-EQUATORIAL-PLASMA-BUBBLE`, `CON-FIELD-ALIGNED-IRREGULARITIES`, `CON-IONOSPHERE`, `CON-SOLAR-ACTIVITY`.
- **Observables and signatures:** Catalog §5 illustrates `manifests_as` amplitude/phase fluctuations and a `measured_by` example referencing `OBS-GNSS-RECEIVER`/`SIG-GNSS-TEC-SCINT`; no `SIG-*`/`OBS-*` record is registered for this concept in Catalog v1.0 and no observation method is claimed here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.531-16/P.618-14 statistical scintillation methods for satellite network planning; short-term prediction limited; context reviews.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.531-16 (ionospheric scintillation definition/effects; public excerpt verified, full text not reviewed); model: ITU-P.531-16, ITU-P.618-14; context: BHATTACHARYYA-2022, PATIL-2023`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established; short-term prediction limited**. Short-term prediction limited; P.531-16 public excerpt/full-clause verification limited.
- **Education notes:** Plain language: patchy ionospheric plasma makes satellite/trans-ionospheric signals flicker in strength and phase. Technical: amplitude/phase scintillation from electron-density irregularities vs tropospheric scintillation. Misconception: scintillation is the same as rain fade or a total signal outage.
- **Open questions:** (1) Verify P.531-16 clauses and model scope; (2) equatorial/high-latitude distinction; (3) coordinate with Family 05 Earth-space and Family 06 fading.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-equatorial-hf-scattering"></a>

#### `CON-EQUATORIAL-HF-SCATTERING` — Equatorial HF scattering

- **Catalog identity:** `concept_id` `CON-EQUATORIAL-HF-SCATTERING`; `id_status` stable; preferred English name **Equatorial HF scattering**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/MECH`. Catalog scope: HF scattering/time-frequency spread component in the equatorial region; `specializes` `CON-IONOSPHERIC-SCATTER` for equatorial HF paths; shared parent classification does not imply identical physical conditions or models. ITU-P.533-14 §10.3/Attachment 1 model component.
- **Typed relationships (Catalog §5 vocabulary):** `specializes` `CON-IONOSPHERIC-SCATTER` (Catalog §2.3); model component in P.533-14; no other typed edge.
- **Definition and physical explanation:** Equatorial HF scattering component in HF prediction methods (ITU-P.533-14 §10.3/Attachment 1), associated with equatorial ionospheric irregularities/evening instabilities; model component, scope-limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** HF; P.533-14 component scope; no universal frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.533-14 direct/model (§10.3/Attachment 1 equatorial scattering component); model component scope-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** Equatorial/low-latitude region; seasonal/solar/geomagnetic variability; ITU-P.533-14 notes equatorial evening instabilities are not fully accounted for.
- **Media and environmental drivers:** `CON-EQUATORIAL-SPREAD-F`, `CON-FIELD-ALIGNED-IRREGULARITIES`, equatorial ionosphere.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** P.533-14 Attachment 1 model component; scope-limited; no standalone validation.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.533-14 (§10.3/Attachment 1, equatorial scattering component); model: ITU-P.533-14`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Established model component; scope-limited**. Scope-limited; equatorial evening instability limits.
- **Education notes:** Plain language: HF signals can be scattered by equatorial ionospheric irregularities in ways included as a component of P.533. Technical: P.533 equatorial-scattering model component vs general ionospheric scatter mechanism. Misconception: P.533's component predicts every equatorial opening.
- **Open questions:** (1) Verify P.533 attachment details/limits; (2) distinguish from TEP/ESF; (3) validation evidence.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-backscatter"></a>

#### `CON-IONOSPHERIC-BACKSCATTER` — Ionospheric backscatter

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-BACKSCATTER`; `id_status` stable; preferred English name **Ionospheric backscatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: Backscatter geometry variant `specializes` `CON-IONOSPHERIC-SCATTER`; return scatter toward transmitter from irregularities/structures. No direct source key in §12; radar/amateur observation claims require evidence record.
- **Typed relationships (Catalog §5 vocabulary):** `specializes` `CON-IONOSPHERIC-SCATTER` using backscatter geometry (provisional) (Catalog §2.3); no direct source key; no other typed edge.
- **Definition and physical explanation:** Ionospheric backscatter: ionospheric scatter returning energy toward the transmitter; provisional classification with no direct source key in Catalog §12; research/evidence assessment required.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Research/provisional; frequency/geometry not established in registered sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** No direct source key in §12; pending research/evidence assessment; no operational model.
- **Geographic, geomagnetic, temporal and environmental conditions:** Requires ionospheric scattering structures and backscatter geometry; conditions not established in registered sources.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-FIELD-ALIGNED-IRREGULARITIES` context; mechanism research.
- **Observables and signatures:** No `SIG-*` record assigned in Catalog v1.0; catalog scope states radar/amateur observation claims require an evidence record; none is created here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No registered direct source/model; Provisional/research_pending.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `pending: no direct source key in §12 — research/evidence assessment required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Provisional; `research_pending`**. No direct source key; radar/amateur observation claims require an evidence record.
- **Education notes:** Plain language: some ionospheric irregularities scatter radio energy back in the direction of the transmitter. Technical: backscatter geometry as provisional specialization of ionospheric scatter; no direct registered source. Misconception: backscatter is the same as reflection or has an established amateur predictor.
- **Open questions:** (1) Identify direct source/definition and observation evidence; (2) preserve provisional/research_pending; (3) distinguish forward/side/back geometry.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-ionospheric-horizontal-gradient"></a>

#### `CON-IONOSPHERIC-HORIZONTAL-GRADIENT` — Ionospheric horizontal gradients/tilts

- **Catalog identity:** `concept_id` `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`; `id_status` stable; preferred English name **Ionospheric horizontal gradients/tilts**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `ENV/MED`. Catalog scope: Horizontal ionospheric structure affecting ray paths/skip/storm/TEP response. ITU-P.533-14 notes equatorial evening instabilities; no direct gradient source in §12.
- **Typed relationships (Catalog §5 vocabulary):** Environment/medium characteristic; context P.533-14 equatorial evening instability note only; no explicit typed edge.
- **Definition and physical explanation:** Ionospheric horizontal gradients/tilts in electron density; provisional/research-pending due to lack of direct gradient/effects source.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Provisional; no established frequency/region specifics in registered sources.
  2. **Typical operating frequency ranges:** not established in verified sources except where a source/model scope is explicitly noted; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Context P.533-14 only; pending direct gradient/effects source required.
- **Geographic, geomagnetic, temporal and environmental conditions:** Ionospheric spatial gradients/tilts vary with region/local time/space weather; source evidence pending.
- **Media and environmental drivers:** `CON-IONOSPHERE`, `CON-F2-REGION`, `CON-IONOSPHERIC-REFRACTION`.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no observation method/provenance category claimed here.
- **Detection possibilities:** none assessed; no detection method/version or false-positive caveats registered here.
- **Models and prediction methods:** No direct model/source; Provisional/research_pending.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.533-14 (equatorial evening instability note); pending: direct gradient/effects source required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F03-001`.
- **Knowledge status and limitations:** **Provisional; `research_pending`**. Direct source required.
- **Education notes:** Plain language: the ionosphere is not uniform horizontally, and those gradients can affect radio paths. Technical: horizontal electron-density gradients/tilts vs vertical profiles; evidence gap. Misconception: a single vertical profile describes the whole path.
- **Open questions:** (1) Primary direct source/evidence for gradients/effects; (2) preserve provisional/research_pending; (3) coordinate equatorial/ionospheric path modeling.
- **Review metadata:** Drafted under `PD-F03-001` 2026-12-28 (v0.1); independent review `PD-F03-002` v0.1 verdict `APPROVED WITH MINOR FINDINGS`; v0.2 editorial revision 2026-12-28 applies R-01–R-05; follow-up independent review of v0.2 verdict `APPROVED WITH MINOR FINDINGS` (R-02 partially closed; V2-01 Minor residual recorded as non-blocking, not applied); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

## 4. Cross-concept relationships and boundaries

- **Ionospheric vs atmospheric/tropospheric:** Refraction, absorption and scintillation mechanisms in the neutral atmosphere (Family 02) are distinct from ionospheric plasma processes; `CON-IONOSPHERIC-SCINTILLATION` vs `CON-TROPOSPHERIC-SCINTILLATION` and `CON-IONOSPHERIC-REFRACTION` vs `CON-ATMOSPHERIC-REFRACTION` (Catalog §2.3).
- **Refraction vs modes:** `CON-IONOSPHERIC-REFRACTION` is the mechanism; single/multi-hop skywave, NVIS, Es hop and chordal hop are modes/geometries/applications; do not treat “ionospheric reflection” as a literal mirror mechanism (Catalog §2.3).
- **Trans-horizon/ducting boundaries:** Ionospheric ducting (`CON-IONOSPHERIC-DUCTING`) is provisional and distinct from chordal hop and from Family 02 tropospheric ducting/Earth–ionosphere waveguide (Catalog §2.3).
- **Ionospheric scatter, backscatter and equatorial HF scattering hierarchy:** `CON-IONOSPHERIC-SCATTER` umbrella spans HF–UHF/forward-side-back geometries; `CON-IONOSPHERIC-BACKSCATTER` and `CON-EQUATORIAL-HF-SCATTERING` specialize it (provisional/scope-limited).
- **Geomagnetic vs ionospheric storm:** `CON-GEOMAGNETIC-ACTIVITY` is driver/condition (Kp/Dst/G scales); `CON-IONOSPHERIC-STORM` is the ionospheric response phenomenon (Catalog §2.3).
- **Drivers:** `CON-SOLAR-ACTIVITY` and `CON-GEOMAGNETIC-ACTIVITY` are environmental drivers/conditions; SID, PCA, auroral absorption/scatter, TID and storms are distinct phenomena/effects with different regions/frequency/observations (Catalog §2.3).
- **Doppler:** `CON-IONOSPHERIC-DOPPLER` specializes `CON-DOPPLER-SHIFT`; `CON-DOPPLER-SPREAD` is separate dispersion; link to Family 06 metrics.

## 5. Source and evidence summary

- **Coverage:** 45/45 concepts; **37 unique canonical source keys** resolve in Catalog §12; no new source key/role change.
- **Role/status usage:** 37 Established (with qualifiers) and 8 provisional/research-pending/scope-limited rows preserved exactly as Catalog §10.2; no status upgraded or downgraded.
- **Verification limitation:** `PD-F03-001` used Catalog register metadata/scope summaries only; no primary full-text/PDF verification; Phase 2.3.5–2.3.7 limitations apply. No scientific validation/amateur suitability claim.
- **Model/service scope caution:** P.531-16 (satellite network planning 0.1–12 GHz or above critical to tens GHz), P.533-14 (HF monthly-median planning, equatorial evening instabilities not fully accounted), P.1147-4 (MF/HF broadcast/interference planning), P.534-6 (±60° geomagnetic latitude statistical Es method), P.1240-2/P.1239-4 (monthly reference maps) are service/planning scopes, not amateur validation.

## 6. Capability/evidence status matrix

All 45 concepts × 8 `CAP-*` capabilities = **360 cells** are `EVIDENCE-NOT-ASSESSED`.

| `CON-*` | `CAP-GEOMETRY` | `CAP-PHYSICAL` | `CAP-STATISTICAL` | `CAP-NOWCAST` | `CAP-DETECTION` | `CAP-OBSERVATION` | `CAP-VALIDATION` | `CAP-EDUCATION` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CON-IONOSPHERE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-D-REGION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-E-REGION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-F1-REGION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-F2-REGION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-GEOMAGNETIC-FIELD` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SOLAR-ACTIVITY` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-GEOMAGNETIC-ACTIVITY` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-MAGNETO-IONIC-PROPAGATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-FARADAY-ROTATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-GROUP-DELAY` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-DOPPLER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-REFRACTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-ABSORPTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SKYWAVE-SINGLE-HOP` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SKYWAVE-MULTI-HOP` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-HIGH-ANGLE-SKYWAVE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-NVIS` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SPORADIC-E` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SPORADIC-E-HOP` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TRANS-EQUATORIAL-PROPAGATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-CHORDAL-HOP` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-DUCTING` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SHORT-PATH` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-LONG-PATH` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-ROUND-THE-WORLD-PROPAGATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-GREYLINE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SKIP-ZONE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-LONG-DELAYED-ECHO` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-AURORA` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-AURORAL-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-AURORAL-ABSORPTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-POLAR-CAP-ABSORPTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-STORM` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TRAVELING-IONOSPHERIC-DISTURBANCE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-EQUATORIAL-SPREAD-F` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-EQUATORIAL-PLASMA-BUBBLE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-FIELD-ALIGNED-IRREGULARITIES` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-SCINTILLATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-EQUATORIAL-HF-SCATTERING` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-BACKSCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-IONOSPHERIC-HORIZONTAL-GRADIENT` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |

## 7. Applicability overview

### 7.1 Four-way separation and global cautions

Physical frequency applicability, typical operating ranges, amateur/regional band plans and model validity are separated in every entry. Model/service ranges (P.531-16 satellite planning scope; P.533-14 HF monthly planning; P.1147-4 MF/HF broadcast/interference planning; P.534-6 ±60° geomagnetic latitude statistical Es model; P.1240-2/P.1239-4 monthly reference maps) are model/service scopes, not physical boundaries or amateur validation. Amateur allocations/regional band plans and `IARU-BAND-PLANS` were not verified in this draft.

### 7.2 Registered model/source scopes to preserve (not physical boundaries)

- `ITU-P.531-16`: ionospheric effects 0.1–12 GHz or above critical up to tens GHz; satellite network planning; Faraday/TEC/scintillation/refraction/Doppler; public excerpt verified in Catalog, full text not reviewed.
- `ITU-P.533-14`: HF circuits monthly-median planning/climatology, ray analysis up to 7000 km/composite >9000 km; equatorial evening instabilities not fully accounted; not real-time.
- `ITU-P.1147-4`: MF/HF sky-wave 150–1700 kHz, 50–12,000 km; older broadcast/interference planning; ground-conductivity sensitivity.
- `ITU-P.534-6`: statistical Es field strength, VHF and possibly higher HF, up to 4000 km, ±60° geomagnetic latitude; warns low-lat Es vs TEP; regular-layer propagation needs P.533.
- `ITU-P.1240-2`/`ITU-P.1239-4`: monthly-reference MUF/ray/ionospheric characteristics; not event nowcast/TID/Es-specific.
- NOAA operational products (D-RAP, GOES X-ray/proton, solar wind, GloTEC, OVATION, Kp, Dst): own-product/measurement scope only; geostationary/L1/data-assimilative/proxy/quicklook caveats; not direct local ionospheric/HF predictions. L1 current arrangement SOLAR-1 primary/ACE backup; DSCOVR historical only (real-time stopped June 2026).

## 8. Open research questions and limitations

### 8.1 Consolidated gap register (F03-G-01–F03-G-18)

| Gap ID | Gap / limitation | Scope | Current status/evidence (Catalog-based) | Action/constraint |
| --- | --- | --- | --- | --- |
| **F03-G-01** | Primary source texts/annexes not verified in PD-F03-001 | All 45 concepts / 37 source keys | Catalog §12 metadata/scope only; Phase 2.3.5–2.3.7 limitations | No full-text/PDF verification claim; independent review must check completeness/honesty |
| **F03-G-02** | Auroral scatter lacks direct definition/prediction source | CON-AURORAL-SCATTER | Research-pending; NOAA-OVATION driver context only | Preserve research_pending; direct source required via governance |
| **F03-G-03** | Ionospheric scatter umbrella lacks direct source/prediction method | CON-IONOSPHERIC-SCATTER | Research-pending; P.844-1/P.531-16 context only | Preserve research_pending; direct source/validation required |
| **F03-G-04** | Ionospheric backscatter no direct source key | CON-IONOSPHERIC-BACKSCATTER | Provisional/research_pending; no direct §12 source | Keep provisional; do not invent ID/source |
| **F03-G-05** | Ionospheric horizontal gradients lack direct gradient/effects source | CON-IONOSPHERIC-HORIZONTAL-GRADIENT | Provisional/research_pending; P.533 context only | Preserve provisional; direct source required |
| **F03-G-06** | Chordal-hop/ducting boundaries research-limited | CON-CHORDAL-HOP, CON-IONOSPHERIC-DUCTING | Historical/research sources; no operational amateur predictor; Catalog §2.3 disambiguation | Keep contrasts_with/provisional; no operational prediction claim |
| **F03-G-07** | TEP mechanisms/predictability open | CON-TRANS-EQUATORIAL-PROPAGATION | Nielson-Crochet review/context; P.534 distinguishes TEP from Es; no dedicated predictor identified | Preserve research status; coordinate ESF/EPB/FAI |
| **F03-G-08** | Aurora/NOAA-OVATION scope vs path prediction | CON-AURORA, CON-AURORAL-SCATTER, CON-AURORAL-ABSORPTION | OVATION visible-aurora/particle proxy 30–90 min; not path model | Do not equate aurora forecast with propagation prediction |
| **F03-G-09** | Solar/space-weather product scope/current source caveats | CON-SOLAR-ACTIVITY, CON-GEOMAGNETIC-ACTIVITY, SID/PCA/storm entries | GOES X-ray/proton geostationary; L1 SOLAR-1 primary/ACE backup/DSCOVR historical only; Kp/Dst caveats | Keep own-product scope, latency/quality/historical caveats |
| **F03-G-10** | Ionospheric storm/TID prediction limits | CON-IONOSPHERIC-STORM, CON-TRAVELING-IONOSPHERIC-DISTURBANCE, CON-GEOMAGNETIC-ACTIVITY | Forecast-limited; IRI storm option; no local TID predictor | No precise local forecast/validation claim |
| **F03-G-11** | Equatorial ESF/EPB/FAI variability and prediction | CON-EQUATORIAL-SPREAD-F, CON-EQUATORIAL-PLASMA-BUBBLE, CON-FIELD-ALIGNED-IRREGULARITIES, CON-EQUATORIAL-HF-SCATTERING | Day-to-day variability open; reviews/IRI occurrence/context only; P.533 equatorial evening limits | Preserve research/scope limits; no invented model |
| **F03-G-12** | Ionospheric scintillation short-term prediction/verification limits | CON-IONOSPHERIC-SCINTILLATION, CON-FARADAY-ROTATION, CON-IONOSPHERIC-GROUP-DELAY, CON-IONOSPHERIC-DOPPLER | P.531-16 satellite planning scope; public excerpt/full clause limits; model/TEC dependence | Verify P.531 clauses in authorized source pass; no accuracy claim |
| **F03-G-13** | P.533/P.1147/P.1240/P.1239 model scope vs amateur validation | Skywave/NVIS/path/Es/greyline/skip-zone entries | Monthly-median/broadcast/planning scopes; amateur suitability unverified | Preserve service-vs-amateur distinction; no validation claim |
| **F03-G-14** | P.534-6 ±60° geomagnetic latitude and Es/TEP distinction | CON-SPORADIC-E, CON-SPORADIC-E-HOP, CON-TRANS-EQUATORIAL-PROPAGATION | Model restricted; low-lat Es vs TEP warning; day-to-day Es limited | Do not generalize model globally; preserve latitude limit |
| **F03-G-15** | Long-delayed echoes research/contested | CON-LONG-DELAYED-ECHO | Vidmar-Crawford observations/mechanism discussion; no reliable prediction | Research-only status; no operational claim |
| **F03-G-16** | Amateur allocations/regional band-plan applicability not verified | All 45 concepts | IARU-BAND-PLANS registered but not used; no allocation claim | Product Owner decision whether to authorize band-plan verification |
| **F03-G-17** | No capability evidence review / no linked entity records | 45×8 CAP cells; no SIG/OBS/MOD/EVD/MET records | All EVIDENCE-NOT-ASSESSED; Catalog v1.0 has none | Coordinate with Family 07/Scientific Evidence Framework v0.2; do not invent records |
| **F03-G-18** | Cross-family boundaries and source-clause verification for magneto-ionic/Doppler/PCA/etc. | Family 02/04/05/06/07 boundaries; P.531/P.533/P.534 clauses | Catalog §2.3/§13; public excerpt/full-clause limitations recorded | Coordinate without taxonomy changes; keep G-01/source limits open |

### 8.2 Consolidated open research questions

- **Source verification (F03-G-01/F03-G-18):** Authorized verification must state targeted vs exhaustive scope; no primary-text verification was performed in `PD-F03-001`.
- **Research gaps (F03-G-02–F03-G-07):** direct sources for auroral scatter, ionospheric scatter/backscatter, horizontal gradients; chordal/ducting/TEP mechanisms and predictability; preserve provisional/research_pending statuses.
- **Space-weather drivers/products (F03-G-08–F03-G-10):** distinguish product measurement scope, L1 vs geostationary, forecast limits, local ionospheric response.
- **Equatorial/scintillation (F03-G-11–F03-G-12):** verify P.531-16/P.533-14 clauses and limits; preserve day-to-day variability/short-term prediction limits.
- **Es/TEP (F03-G-14):** P.534-6 latitude restriction and low-latitude Es vs TEP distinction.
- **LDE (F03-G-15):** contested mechanisms/prediction; no operational claim.
- **Amateur/regional applicability (F03-G-16):** IARU/national band plans unverified; decide separately.
- **Capabilities/linked entities (F03-G-17):** all 360 cells unassessed; coordinate Family 07/SEF v0.2; no invented records.

## 9. Education notes

Each entry includes plain-language, technical and misconception/accessibility notes. Teaching simplifications must remain distinct from live predictions; evidence/uncertainty/limitations must be visible; no color-only meaning; missing/unreviewed evidence shown as not assessed. Cross-concept misconceptions: ionospheric refraction is not literal mirror reflection; tropo vs iono scintillation/ducting differ; geomagnetic activity is not ionospheric storm; TEP is not Es; OVATION/D-RAP are not path predictors; P.533/P.531/P.534 model scopes are not amateur validation; capability cells are not validation badges.

## 10. References and source register

All 37 source keys below are canonical Catalog §12 keys used by Family 03 rows; no new sources registered. Metadata reproduced from Catalog v1.0 §12; `PD-F03-001` did not independently re-verify primary texts/URLs.

| Source key | Title, version/date, status | Registered supports (Catalog §12) | Registered applicability limits (Catalog §12) | URL (Catalog §12) |
| --- | --- | --- | --- | --- |
| `Bilitza-2022` | Bilitza, Pezzopane, Truhlik et al. (2022), “The International Reference Ionosphere Model: A Review and Description of an Ionospheric Benchmark,” *Reviews of Geophysics* 60, e2022RG000792 | Peer-reviewed description/benchmark of IRI; M(3000)F2 relation | Model review; not real-time service | https://doi.org/10.1029/2022RG000792 |
| `IRI-2026` | International Reference Ionosphere, IRI-2026 official page (availability listed 2026-09-28; IRI-2020 also available), IRI/COSPAR-URSI | Empirical standard ionosphere: monthly averages of electron density/temperature/composition, TEC options, F1/spread-F/Es occurrence probabilities, storm effects; inputs F10.7, sunspot, IG, ap; electron density daytime 65–30,000 km, nighttime 80–30,000 km | Climatological/empirical; monthly averages, not event nowcast; top-side/plasmasphere/D-region limitations | https://irimodel.org/ |
| `ITU-P.1239-4` | *ITU-R reference ionospheric characteristics*, P.1239-4 (08/2023), in force | Monthly median ionospheric characteristics/maps and variability | Monthly medians; not real-time/TID/Es event-specific | https://www.itu.int/rec/R-REC-P.1239/en |
| `NOAA-DRAP` | NOAA SWPC, *D Region Absorption Predictions (D-RAP)*, operational since 2009, Release 2; accessed 2026-12-22 | D-region absorption from GOES X-ray (1-min) and proton (5-min) flux; global 1 dB/polar 10 dB maps; 50–90 km D region; empirical relations | Operational empirical product; path/local uncertainty; not full HF circuit model; direct role limited to its own D-region absorption product scope, not physical mechanism or validation (§10.1/§13.2) | https://www.swpc.noaa.gov/products/d-region-absorption-predictions-d-rap |
| `ITU-P.684-8` | *Prediction of field strength at frequencies below about 150 kHz*, P.684-8 (08/2022), in force | Waveguide and wave-hop methods below ~150 kHz | Low-frequency waveguide/wave-hop; D-region/ground conductivity | https://www.itu.int/rec/R-REC-P.684/en |
| `MATHEWS-1998` | Mathews (1998), “Sporadic E: current views and recent progress,” *Journal of Atmospheric and Solar-Terrestrial Physics* 60(4):413–435 | Es morphology, wind-shear theory, open questions | Review; day-to-day/global prediction limited | https://doi.org/10.1016/S1364-6826(97)00043-6 |
| `ITU-P.1240-2` | *ITU-R methods of basic MUF, operational MUF and ray-path prediction*, P.1240-2 (07/2015), in force | Basic/operational MUF and ray-path methods | Uses reference ionospheric maps; monthly/planning basis | https://www.itu.int/rec/R-REC-P.1240/en |
| `ITU-P.533-14` | *Method for the prediction of the performance of HF circuits*, P.533-14 (08/2019), in force | HF available frequencies, signal levels, reliability, time/frequency spreads, absorption, auroral loss, noise, equatorial scattering attachment; ray analysis up to 7000 km, composite >9000 km | Monthly-median planning/climatology; equatorial evening instabilities not fully accounted; not real-time guarantee | https://www.itu.int/rec/R-REC-P.533/en |
| `NOAA-GLOTEC` | NOAA SWPC, *GloTEC*, data-assimilative model; accessed 2026-12-22 | Global 3D electron-density/TEC maps using GNSS sTEC, COSMIC-2 radio occultation, IRI-2016 background | Data-assimilative; trust highest near ingested observations; relaxes to IRI-2016 away from data | https://www.swpc.noaa.gov/products/glotec |
| `IGRF-14-PAPER` | Beggan, Kloss, Amblard et al. (2026), “International geomagnetic reference field: the fourteenth generation,” *Earth, Planets and Space* 78:127, published 2026-06-29 | IGRF-14 derivation/equations/coefficients/maps | Model paper; coefficients adopted Nov 2024 | https://doi.org/10.1186/s40623-025-02360-0 |
| `IGRF-14-NCEI` | IAGA/NOAA NCEI, *International Geomagnetic Reference Field (IGRF-14)*, adopted Nov 2024; page accessed 2026-12-22 | Main geomagnetic field coefficients/calculators; definitive 2020, 2025 field, predictive secular variation 2025–2030 | Main field only; external storm currents/crustal anomalies not represented; secular variation predictive | https://www.ncei.noaa.gov/products/international-geomagnetic-reference-field |
| `FRISSELL-2023` | Frissell, Ackermann, Alexander et al. (2023), “Heliophysics and amateur radio: citizen science collaborations for atmospheric, ionospheric, and space physics research and operations,” *Frontiers in Astronomy and Space Sciences* 10:1184171, published 2023-11-16 | Amateur networks (RBN, WSPRNet, PSKReporter), ionospheric remote sensing, TIDs, Es, NVIS, greyline, TEP, flare/storm studies, LDEs, education/citizen science; peer-reviewed review content verified for solar-flare EUV/X-ray D-region absorption/HF fade, SEP/PCA high-latitude effects, geomagnetic storms/solar-wind coupling and D-region collisional absorption | Review/position paper; notes biases/needs; not a propagation model; secondary review, not primary measurement or model validation | https://doi.org/10.3389/fspas.2023.1184171 |
| `ITU-P.371-9` | *Choice of indices for long-term ionospheric predictions*, P.371-9 (08/2023), in force | Relations to compute long-term ionospheric indices | Long-term indices; not short-term prediction | https://www.itu.int/rec/R-REC-P.371/en |
| `NOAA-GOES-XRAY` | NOAA SWPC, *GOES X-ray Flux*, operational, accessed 2026-12-22 | Solar flare X-ray flux, flare event timing, HF sunlit-side blackout context; strong radio bursts interference note | Geostationary measurement; flare geo-effectiveness/path impact varies; direct role limited to its own X-ray flux/flare product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/goes-x-ray-flux |
| `NOAA-SOLAR-WIND` | NOAA SWPC, *Solar Wind*, operational, accessed 2026-12-22 | L1 upstream IMF/plasma/particle data; **current operational sources:** SOLAR-1 primary, ACE backup until IMAP I-ALiRT has 24/7 coverage; primary selection via “active” tag; possible interruptions; new display lacks legacy quality flags; NCEI archive. **Historical only:** DSCOVR (real-time ingest/processing stopped June 2026; historical archive must not be treated as current operational feed). | L1 upstream, not Earth-orbit/ionosphere; primary-source/quality caveats; historical vs current status explicit; direct role limited to its own solar-wind/IMF measurement scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/real-time-solar-wind |
| `NOAA-SCALES` | NOAA SWPC, *NOAA Space Weather Scales*, operational; accessed 2026-12-22 | G/S/R scales and qualitative impacts | Not path-specific propagation predictions; direct role limited to its own scale definitions (§10.1/§13.2) | https://www.swpc.noaa.gov/noaa-scales-explanation |
| `NOAA-KP` | NOAA SWPC, *Planetary K-index*, operational; accessed 2026-12-22 | 3-hour estimated planetary Kp from 13 observatories 44–60° geomagnetic latitude; geomagnetic storm indicator | Planetary index, not local/path-specific; estimated real-time product; direct role limited to its own Kp index product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/planetary-k-index |
| `WDC-DST` | WDC for Geomagnetism, Kyoto, *Real-time (Quicklook) Dst index*, accessed 2026-12-22 | Quicklook Dst for monitoring/diagnostics/forecasting | Unverified raw data; use provisional/final for scientific analysis; direct role limited to its own Dst index product scope (§10.1/§13.2) | https://wdc.kugi.kyoto-u.ac.jp/dst_realtime/ |
| `ITU-P.373-9` | *Definitions of maximum and minimum transmission frequencies*, P.373-9 (09/2013), in force | Basic/operational MUF, LUF, OWF/FOT, HPF definitions | Definitions; not prediction | https://www.itu.int/rec/R-REC-P.373/en |
| `ITU-P.531-16` | *Ionospheric propagation data and prediction methods required for the design of satellite networks and systems*, P.531-16 (09/2025), in force | Faraday rotation, TEC group delay/phase advance, scintillation, refraction, Doppler; ionospheric effects 0.1–12 GHz or above critical to tens GHz; references GISM report P.2097 | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits | https://www.itu.int/rec/R-REC-P.531/en |
| `ITU-P.1147-4` | *Prediction of sky-wave field strength at frequencies between about 150 and 1 700 kHz*, P.1147-4 (08/2007), in force | MF/HF sky-wave prediction 150–1700 kHz, paths 50–12,000 km | Broadcast/interference planning; old but in force; ground-conductivity sensitivity | https://www.itu.int/rec/R-REC-P.1147/en |
| `PONYATOV-2014` | Ponyatov, Vertogradov, Uryadov et al. (2014), “Features of Superlong-Distance and Round-the-World Propagation of HF Waves,” *Radiophysics and Quantum Electronics* 57:417–434 | Superlong/round-the-world HF observations/path features | Specific experiments; not general operational model | https://doi.org/10.1007/s11141-014-9524-7 |
| `WITVLIET-2017` | Witvliet & Alsina-Pagès (2017), “Radio communication via Near Vertical Incidence Skywave propagation: an overview,” *Telecommunication Systems* 66:295–309 | NVIS overview/operational characteristics/antenna coupling | Review; not validated real-time NVIS predictor | https://doi.org/10.1007/s11235-017-0287-2 |
| `ALBRECHT-1958` | Albrecht (1958), “Further studies on the chordal-hop theory of ionospheric long-range propagation,” *Arch. Met. Geoph. Biokl. A* 11:84–92, published 1958-12-01 | Chordal-hop ray geometry | Historical/limited; not operational modern model | https://doi.org/10.1007/BF02247643 |
| `TOMAN-1979` | Toman (1979), “High-frequency ionospheric ducting—A review,” *Radio Science* 14(3):447–453 | Ionospheric ducting research review | Research/limited; not operational amateur predictor | https://doi.org/10.1029/RS014i003p00447 |
| `LO-2022` | Lo, Rankov, Mitchell et al. (2022), “A Systematic Study of 7 MHz Greyline Propagation Using Amateur Radio Beacon Signals,” *Atmosphere* 13(8):1340, published 2022-08-22 | Empirical 7 MHz greyline study using amateur beacons | Specific frequency/network; not general greyline predictor | https://doi.org/10.3390/atmos13081340 |
| `ITU-P.534-6` | *Method for calculating sporadic-E field strength*, P.534-6 (09/2021), in force | Statistical Es field strength via midpoint foEs, VHF and possibly higher HF, up to 4000 km, geomagnetic ±60° | Restricted latitude; warns low-lat Es vs TEP; regular-layer propagation needs P.533; day-to-day variability | https://www.itu.int/rec/R-REC-P.534/en |
| `NIELSON-CROCHET-1974` | Nielson & Crochet (1974), “Ionospheric propagation of HF and VHF radio waves across the geomagnetic equator,” *Reviews of Geophysics* 12(4):688–702 | Foundational review of trans-equatorial HF/VHF propagation | Older review; TEP mechanisms/predictability still research | https://doi.org/10.1029/RG012i004p00688 |
| `BHATTACHARYYA-2022` | Bhattacharyya (2022), “Equatorial Plasma Bubbles: A Review,” *Atmosphere* 13(10):1637, published 2022-10-08 | EPB/ESF physics, observations, scintillation/variability | Review; day-to-day variability remains challenge | https://doi.org/10.3390/atmos13101637 |
| `GREENBERG-LABELLE-2002` | Greenberg & LaBelle (2002), “Measurement and modeling of auroral absorption of HF radio waves using a single receiver,” *Radio Science* 37, DOI 10.1029/2000RS002550 | Auroral HF absorption measurement/modeling | Single-receiver study; not global/path-specific operational model | https://doi.org/10.1029/2000RS002550 |
| `NOAA-OVATION` | NOAA SWPC, *Aurora — 30 Minute Forecast* (OVATION 2020), operational; accessed 2026-12-22 | 30–90 min aurora location/intensity forecast; auroral precipitation proxy | Visible aurora/particle model; not VHF/HF path model; Kp fallback no lead time | https://www.swpc.noaa.gov/products/aurora-30-minute-forecast |
| `NOAA-GOES-PROTON` | NOAA SWPC, *GOES Proton Flux*, operational, accessed 2026-12-22 | GOES 5-min averaged integral proton fluxes (≥10/≥50/≥100/≥500 MeV plotted; more thresholds in JSON); S-scale thresholds; polar D-region ionization context; proton event warnings/alerts/summaries | Geostationary measurement; not direct D-region/HF absorption; not L1 solar wind; direct role limited to its own proton-flux product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/goes-proton-flux |
| `PATIL-2023` | Patil, Nade, Taori et al. (2023), “A Brief Review of Equatorial Plasma Bubbles,” *Space Science Reviews* 219:16, published 2023-02-15 | EPB generation/perturbations/drift/scintillation | Review; prediction limits | https://doi.org/10.1007/s11214-023-00958-y |
| `ITU-P.844-1` | *Ionospheric factors affecting frequency sharing in the VHF and UHF bands (30 MHz-3 GHz)*, P.844-1 (08/1994), in force | Ionospheric factors/scintillation/scatter for VHF/UHF sharing | Older sharing-oriented recommendation; not comprehensive amateur predictor | https://www.itu.int/rec/R-REC-P.844/en |
| `ITU-P.618-14` | *Propagation data and prediction methods required for the design of Earth-space telecommunication systems*, P.618-14 (08/2023), in force | Earth-space attenuation/scintillation/ionospheric effects incl. gas, rain, cloud, XPD, Faraday, ionospheric scintillation | Earth-space network planning; validity varies by annex/phenomenon; service assumptions | https://www.itu.int/rec/R-REC-P.618/en |
| `ITU-P.310-11` | *Definitions of terms relating to propagation in non-ionized media*, P.310-11 (09/2025), in force | Non-ionized-media terminology: free-space/LOS/radio horizon, refraction regimes, ducts/ducting, trans-horizon, tropospheric scatter, hydrometeors, precipitation scatter, multipath, scintillation, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source | https://www.itu.int/rec/R-REC-P.310/en |
| `VIDMAR-CRAWFORD-1985` | Vidmar & Crawford (1985), “Long-delayed radio echoes: Mechanisms and observations,” *Journal of Geophysical Research* 90(A2):1523–1530 | LDE observations/mechanism discussion | Rare/contested; no reliable prediction | https://doi.org/10.1029/JA090iA02p01523 |

**Source version/access notes:** Versions/status/URLs from Catalog v1.0 §12 as of 2026-12-22. `PD-F03-001` used metadata-only; re-verification required before claims beyond Catalog scope or source editing under Catalog §13.1/§13.2. No URL is presented as validation/amateur suitability.

## 11. Review and change record

### 11.1 Version and change history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-28 | Draft for review; reviewed by `PD-F03-002` (`APPROVED WITH MINOR FINDINGS`); superseded by accepted v0.2 | Initial complete Family 03 draft for all 45 canonical concepts, template fields, four-way applicability, 37 source keys, capability matrix (360 `EVIDENCE-NOT-ASSESSED`), gap register F03-G-01–F03-G-18 and education notes; no Catalog/taxonomy/source/status changes | `PD-F03-001`; `PD-F01-002`/Family 01/02 conventions; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; Catalog v1.0; `PD-F03-002` review report |
| 0.2 | 2026-12-28 | Editorial revision — accepted by Product Owner 2026-12-28 | Applied `PD-F03-002` minor findings R-01–R-05: §4 neutral-atmosphere boundary wording (R-01); §4 ionospheric scatter/backscatter/equatorial HF scattering heading (R-02); `CON-CHORDAL-HOP` `disputed_with` restricted to chordal-hop/ducting boundary (R-03); `CON-FARADAY-ROTATION` physical-frequency/model-scope separation and removal of unverified “lower frequencies stronger rotation” claim (R-04); explicit Catalog identity alias/prior-working-label statements in all 45 entries beyond the preferred-name parenthetical (R-05); follow-up independent review `PD-F03-002` verdict `APPROVED WITH MINOR FINDINGS`: R-01/R-03/R-04/R-05 closed; R-02 partially closed with V2-01 Minor residual recorded as non-blocking, not applied; V2-02/V2-03 informational; no ID/role/definition/status/source/capability/gap changes; no Catalog/Product Brief changes; acceptance metadata update 2026-12-28 only (reviewed v0.2 baseline SHA-256 `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699`; final accepted hash recorded in backlog/README) | `PD-F03-002` review reports; Product Owner authorization for v0.2 editorial correction 2026-12-28; Product Owner acceptance 2026-12-28 (“aceptado”) |

### 11.2 Review and approval record

| Stage | Task | Status | Notes |
| --- | --- | --- | --- |
| Draft development | `PD-F03-001` | `ACCEPTED` (Product Owner, 2026-12-28) | v0.1 draft and execution/QA report `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md`; accepted with Family 03 v0.2 and V2-01 recorded non-blocking |
| Independent review | `PD-F03-002` | Completed 2026-12-28 — v0.1 and follow-up v0.2 verdicts `APPROVED WITH MINOR FINDINGS`; `ACCEPTED` (Product Owner, 2026-12-28) | Reports `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (v0.1; SHA-256 `677ea63b26e31dbe98791b901e819e22fea3abc954c2a081ae55ce27b82e05af`) and `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (follow-up v0.2; SHA-256 `f7b31776b41f165273d5613202e88254bcd6aa8042817d26b3b8c117a3a0eb8d`); reviewer Grok 4.7 in separate OpenCode sessions (not author; model matches prior reviewer but new session); v0.1 R-01–R-05 applied in v0.2; follow-up R-01/R-03/R-04/R-05 closed, R-02 partially closed with V2-01 Minor residual recorded as non-blocking, not applied; V2-02/V2-03 informational; no Critical/Major; all 12 follow-up manifest hashes independently recomputed and matched |
| Editorial cleanup | `PD-F03-001`/v0.2 | `ACCEPTED` (Product Owner, 2026-12-28) | Applies `PD-F03-002` R-01–R-05 (editorial/traceability only); follow-up independent review completed; V2-01 residual recorded non-blocking, not applied; acceptance metadata update 2026-12-28 only (reviewed v0.2 baseline SHA-256 `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699`; final accepted hash in backlog/README); no IDs/roles/statuses/sources/capability cells/gaps changed; no Catalog/Product Brief changes |
| Product Owner acceptance | `PD-F03-001`/`PD-F03-002` path | `ACCEPTED` 2026-12-28 (“aceptado”) | Family 03 v0.2 accepted with V2-01 recorded non-blocking; only Product Owner acceptance recorded; no Catalog changes |

Open questions/limitations are recorded in §8 (F03-G-01–F03-G-18). Family 03 v0.1 was independently reviewed with verdict `APPROVED WITH MINOR FINDINGS`; v0.2 applied the authorized editorial correction R-01–R-05 and was independently reviewed in follow-up with verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-03/R-04/R-05 closed; R-02 partially closed with V2-01 Minor residual recorded as non-blocking, not applied; V2-02/V2-03 informational). Family 03 v0.2 was accepted by the Product Owner on 2026-12-28. Acceptance is administrative, not scientific validation or capability assessment. The document is not authoritative over the Catalog; changes require traceable version entries and preserve stable IDs/source governance.

## Appendix A — Coverage and QA verification for this document

| Check | Result |
| --- | --- |
| Canonical Family 03 IDs as primary entries | **45/45 exactly once** |
| Preferred names / roles / knowledge statuses | **45/45 match Catalog §10.2** |
| Source/role strings | **45/45 match Catalog §10.2**; 37 unique keys resolve in Catalog §12; no unknown/extra source |
| Template fields per entry | All required label groups present per entry |
| Capability cells | 45 concepts × 8 `CAP-*` = 360 all `EVIDENCE-NOT-ASSESSED` |
| Pending/provisional preserved | Research-pending/provisional rows preserved as Catalog |
| Boundaries/terminology | Catalog §2.3 disambiguations preserved; v0.2 applies editorial fixes R-01–R-03; follow-up review V2-01 Minor residual recorded non-blocking |
| Taxonomy/IDs/source changes | None; no Catalog or Product Brief modification; v0.2 applies editorial fixes R-04–R-05 without status/source/capability changes |
| Markdown structure/links | Tables/headings/local anchors verified; no broken local link |
| Independent review follow-up | v0.1 and follow-up v0.2 reports delivered; follow-up verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-03/R-04/R-05 closed; R-02 partially closed with V2-01 Minor non-blocking residual; all 12 frozen hashes independently verified; report is not Product Owner acceptance |
| Known limitations | Source texts not full-text verified; F03-G-01–F03-G-18 visible; no validation/amateur-suitability claim |

*End of Family 03 document (v0.2, `PD-F03-001`). Independent review `PD-F03-002` completed with verdict APPROVED WITH MINOR FINDINGS for v0.1 and follow-up v0.2; v0.2 applies R-01–R-05 and was accepted by the Product Owner on 2026-12-28 with V2-01 recorded non-blocking; all 360 capability cells remain EVIDENCE-NOT-ASSESSED; no Catalog changes.*
