# Propagation Catalog v1 — Propagation Desk

> **Status:** Canonical catalog baseline (v1.0) — approved taxonomy implemented; detailed concept research is developed progressively in the planned family documents listed in §13.3.  
> **Date:** 2026-12-22  
> **Last amended:** 2026-12-23 (Phase 2.3.6 evidence/taxonomy remediation; Phase 2.3.8 final documentation cleanup; documented change record below)  
> **Authority:** This document is authoritative for the six conceptual dimensions, classification boundaries, stable concept identifiers (`CON-*`), linked entity definitions (`SIG`, `OBS`, `MOD`, `EVD`, `MET`), capability identifiers (`CAP-*`), relationship vocabulary, path architecture model, observation provenance model, capability assessment methodology, independent status vocabularies, cross-family concept index, scientific uncertainties, and source/version governance.  
> **Product authority:** [`docs/PRODUCT_BRIEF.md`](PRODUCT_BRIEF.md).  
> **Documentation index:** [`docs/README.md`](README.md).  
> **Approved taxonomy basis:** [`PHASE_2_1_TAXONOMY_DISCOVERY.md`](drafts/PHASE_2_1_TAXONOMY_DISCOVERY.md) and the approved final reconciliation [`PHASE_2_2_1_FINAL_TAXONOMY_RECONCILIATION.md`](drafts/PHASE_2_2_1_FINAL_TAXONOMY_RECONCILIATION.md), retained unchanged as historical discovery sources in `docs/drafts/`.  
> **Scope note:** The catalog conceptually covers the complete amateur-radio propagation domain across LF/VLF, MF, HF, VHF, UHF, SHF and EHF, including concepts with no current observation, prediction, provider or validation capability. Catalog inclusion never implies implementation, provider integration or scientific validation.
>
> **Change record (per §13.1):**
>
> - **Phase 2.3.4 — Date: 2026-12-22**
>   - **Editor/reviewer attribution:** Editor: OpenCode agent role (Phase 2.3.4 final governance remediation); individual identity not recorded in the repository, so attribution is role-based. Reviewer: independent Phase 2.3.5 audit (separate from Product Owner acceptance).
>   - **Changed sections:** Header/count references; §2.3; §3.1–3.2; §5; §10.1–10.2; §10.4–10.5 (count/status wording); §11; §13.2; §13.4 review-gate wording.
>   - **Rationale:** Normalize source-role and pending governance; close prior audit findings; distinguish Doppler shift from Doppler spread; broaden the ionospheric-scatter umbrella; clarify structural-entry citation policy.
>   - **Affected IDs / terminology / aliases:** All 129 §10.2 rows affected by source-role/status normalization; added stable ID `CON-DOPPLER-SHIFT`; related IDs `CON-DOPPLER-SPREAD`, `CON-IONOSPHERIC-DOPPLER`, `CON-IONOSPHERIC-SCATTER`, `CON-EQUATORIAL-HF-SCATTERING`, `CON-IONOSPHERIC-BACKSCATTER`. No existing stable ID renamed/removed; no alias identity reassigned.
>   - **Source updates:** No source keys added or removed; §10.2 source-role annotations normalized to canonical keys/roles; no new scientific validation claims.
>   - **Review status:** Completed Phase 2.3.4; independently reviewed in Phase 2.3.5 (MAJ-1–MAJ-3, MIN-1–MIN-8 identified); remediated in Phase 2.3.6. Not Product Owner acceptance.
>
> - **Phase 2.3.6 — Date: 2026-12-23**
>   - **Editor/reviewer attribution:** Editor: OpenCode agent role (Phase 2.3.6 final evidence/taxonomy remediation); individual identity not recorded in the repository, so attribution is role-based. Reviewer: independent Phase 2.3.7 final catalog closure audit (ACCEPTED WITH MINOR FINDINGS; separate from Product Owner acceptance).
>   - **Changed sections:** Header/change record; §2.3; §10.1; §10.2 affected rows; §11 item 8; §12.4–12.5 source-register notes (and row-level source notes for P.1407-8/P.531-16; P.1407-8 §12.3 `Supports` cell completed in Phase 2.3.8); §13.2; §13.4.
>   - **Rationale:** Close Phase 2.3.5 MAJ-1–MAJ-3 and MIN-1–MIN-8; clarify operational-source governance; narrow affected definitions to source-supported scopes; complete Doppler shift/spread separation.
>   - **Affected IDs / terminology / aliases:** `CON-GEOMAGNETIC-ACTIVITY`, `CON-SUDDEN-IONOSPHERIC-DISTURBANCE`, `CON-POLAR-CAP-ABSORPTION`, `CON-ORBITAL-OBJECTS`, `CON-MOON`, `CON-EME`, `CON-DOPPLER-SHIFT`, `CON-NOISE`, `CON-AURORA`, `CON-SOLAR-ACTIVITY`, `CON-IONOSPHERIC-ABSORPTION`, `CON-SEA-SURFACE`, `CON-DOPPLER-SPREAD`, `CON-IONOSPHERIC-DOPPLER`, `CON-HYDROMETEOR-SCATTERING`, `CON-IONOSPHERIC-SCINTILLATION`, `CON-TROPOSPHERIC-SCINTILLATION`, `CON-AURORAL-ABSORPTION`, `CON-RAIN`, `CON-TERRAIN`. Preferred name of `CON-DOPPLER-SPREAD` changed from the historical ambiguous label to **Doppler spread**; stable ID unchanged; no ID aliases reassigned/removed except replacement of that preferred-name wording.
>   - **Source updates:** Existing `FRISSELL-2023` expanded with verified peer-reviewed review support for flare/EUV/X-ray D-region absorption, SEP/PCA, geomagnetic storms/solar-wind coupling and D-region collisional absorption; operational NOAA/WDC/NASA-JPL/CelesTrak records restricted to their own product/index/ephemeris/geometry claims with limitations noted; `ITU-P.1407-8` and `ITU-P.531-16` row-level source-use notes qualified (public excerpt/scope verified, full text/clause not reviewed). No source key added or removed.
>   - **Review status:** Completed Phase 2.3.6; independently audited in Phase 2.3.7 (ACCEPTED WITH MINOR FINDINGS: CLOSURE-MIN-1 P.1407-8 source-register wording, CLOSURE-MIN-2 change-control metadata/versioning, CLOSURE-MIN-3 historical report file-list wording). MIN-8 was partially resolved in Phase 2.3.6 and completed in Phase 2.3.8. Full-text verification limitation remains; not claimed scientifically validated; not Product Owner acceptance.
>
> - **Phase 2.3.8 — Date: 2026-12-23**
>   - **Editor/reviewer attribution:** Editor: OpenCode agent role (Phase 2.3.8 final documentation cleanup); individual identity not recorded in the repository, so attribution is role-based. Reviewer: Phase 2.3.7 independent closure audit findings addressed; no new independent audit performed after this documentation-only cleanup; not Product Owner acceptance.
>   - **Changed sections:** Header/change record and §13.1 versioning policy; §12.3 `ITU-P.1407-8` source record (`Supports` and applicability-limit wording). Companion report edits in `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md` and `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md` are outside this catalog document.
>   - **Rationale:** Close CLOSURE-MIN-1 (ITU-P.1407-8 source-register traceability for its qualified direct Doppler uses), CLOSURE-MIN-2 (complete change-control/versioning metadata), and document the Phase 2.3.7/2.3.8 audit history. CLOSURE-MIN-3 is addressed in the Phase 2.3.2 report.
>   - **Affected IDs / terminology / aliases:** None; no concept IDs, preferred names, aliases, roles, statuses, relationships or definitions changed.
>   - **Source updates:** No source key added/removed; `ITU-P.1407-8` §12.3 description updated to record publicly verified Doppler-shifted multipath, delay-Doppler and Doppler-frequency/Doppler-spread characterization with public-excerpt/full-text limitation preserved; source identity/version/status/URL unchanged.
>   - **Review status:** Completed Phase 2.3.8 documentation cleanup; no taxonomy/evidence change; no new independent audit conducted after cleanup; not Product Owner acceptance.
>
> **Independent review vs Product Owner acceptance:** The independent Phase 2.3.7 final catalog closure audit (`docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md`) returned **ACCEPTED WITH MINOR FINDINGS**. That independent review is not Product Owner acceptance; Product Owner acceptance of the catalog remains a separate approval step and is not recorded as granted by any audit or remediation report.

---

## 1. Purpose, authority and scope

Propagation Desk is an open-source desktop workbench for amateur radio propagation. The catalog is the controlled conceptual foundation for representing, explaining, comparing and assessing propagation knowledge without flattening physical mechanisms, named phenomena, modes/geometries, path architectures, environmental context and channel effects into a single list or hierarchy.

### 1.1 What this document owns

1. The six conceptual dimensions and their classification boundaries.
2. Stable concept identifiers (`CON-*`) and identifier/terminology rules.
3. Linked knowledge entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`) and capability identifiers (`CAP-*`).
4. Typed conceptual relationships.
5. Communication path architectures, including complex, moving, multi-segment, volume-scatter, astronomical-body and mixed/hybrid paths.
6. The five observation provenance categories as value-origin/evidence classes.
7. Capability assessment methodology and independent status vocabularies.
8. The cross-family concept index and proposed concept entry template.
9. Open scientific uncertainties and terminology issues.
10. Source/version register and catalog review/governance rules.
11. The planned family documents and their intended authoritative scopes.

### 1.2 What this document does not own

- **Product requirements, users, scenarios, objectives, principles, non-goals and MVP candidates:** owned by `docs/PRODUCT_BRIEF.md`.
- **Detailed per-concept scientific exposition, applicability tables and educational material:** owned by the planned `docs/catalog/` family documents (§13.3). This main catalog indexes concepts and defines their taxonomy; it does not duplicate all family research.
- **Detailed validation vocabulary, statistical validation procedures, evidence-level definitions, uncertainty/confidence rules, review workflow and claim-approval rules:** owned by the planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`. This catalog records source/concept references and minimal evidence/status methodology; it does not replace that framework.
- **Provider contracts, lifecycle, caching/offline policy, credentials, diagnostics and extension model:** owned by the planned `docs/PROVIDER_INTEGRATION.md`.
- **Implementation behavior, UI flows, architecture, technology stack and MVP selection:** out of scope for this document and not selected here.

### 1.3 Authority and non-equivalence rules

- One concept has one stable `CON-*` identity and may have several roles and relationships. Roles do not require duplicate records.
- A concept may be catalogued without explanation, observation, detection, prediction, provider integration or scientific validation.
- **Observation ≠ detection ≠ prediction ≠ explanation ≠ validation.**
- **Catalog inclusion ≠ implemented ≠ observable ≠ detectable ≠ predictable ≠ scientifically validated.**
- **Scientific plausibility ≠ demonstrated prediction capability.**
- Missing or unavailable evidence must be recorded as `EVIDENCE-NOT-ASSESSED`, `EVIDENCE-NONE-IDENTIFIED` or another explicit controlled value — never silently shown as zero, “none” or “no propagation”.
- No universal numerical propagation score is defined or permitted by this catalog.

---

## 2. Taxonomy dimensions and classification boundaries

### 2.1 Six conceptual dimensions

| Dimension | Roles/namespaces | Responsibility | Boundary rule |
| --- | --- | --- | --- |
| **D1 — Propagation Mechanisms** | `MECH` | Physical processes that transfer, redirect, absorb or alter radio energy. | Must be a process, not a named condition, path topology, environmental state or outcome. |
| **D2 — Named Propagation Phenomena** | `PHEN` | Recognized named conditions/events/regimes with physical extent, usually involving several mechanisms. | May be driven by mechanisms/environment and manifest through signatures; not itself a mechanism. |
| **D3 — Propagation Modes and Path Geometries** | `MODE`, `GEOM` | Segment-level propagation form (`MODE`) and geometrical/clearance concepts (`GEOM`). | Not end-to-end communication architectures; ground/ionospheric bounces inside a skywave mode are part of the mode/geometry. |
| **D4 — Communication Path Architectures** | `PATH` | Compositional connectivity of endpoints, ordered segments and intermediate actor/volume roles. | Does not define the physical mechanism or mode; those are linked records. `PATH` is a role/classification, not an independent ID namespace. |
| **D5 — Media, Environmental and Reception Context** | `MED`, `ENV` | `MED` = physical propagation media, structures and bodies; `ENV` = external drivers, ambient conditions, site and station/reception context. | A medium's physical process belongs in `MECH`; station-specific performance metrics belong in `MET`. |
| **D6 — Channel Effects and Impairments** | `EFF` | Intrinsic channel effects/characteristics: basic transmission loss, multipath, fading/enhancement, attenuation, depolarization, noise environment, interference. | Not receiver/modulation-specific link metrics; those are `MET`. |

**D5 sub-role separation:** `MED` contains physical media/structures/bodies (e.g., ionospheric regions, neutral atmosphere, tropospheric radio-duct, hydrometeor populations, terrain, sea surface, vegetation, built structures, meteor trails, lunar regolith/body). `ENV` contains external drivers, ambient conditions and station/reception context (e.g., solar and geomagnetic activity/drivers, weather-state variables, time/site context, antenna/receiver/site parameters, noise sources). This separation preserves provenance and prevents media, drivers and receiver factors from being collapsed into one undifferentiated “environment” list.

### 2.2 Classification rules

1. **Mechanisms are physical processes.** Name processes (`CON-ATMOSPHERIC-REFRACTION`, `CON-IONOSPHERIC-REFRACTION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`, `CON-SURFACE-WAVE`, `CON-MAGNETO-IONIC-PROPAGATION`). Outcomes are `EFF`.
2. **Phenomena are named conditions/events/regimes.** Record drivers, mechanisms, media, modes, signatures and alternative explanations; do not promote a phenomenon to a mechanism.
3. **Modes/geometries are segment-level.** `MODE` describes how energy traverses a segment/region; `GEOM` describes geometry/clearance/trajectory (LOS condition, Fresnel zone, radio horizon, skip zone, high-angle geometry, scatter geometry).
4. **Path architectures are compositional.** Determine topology and actor/volume roles first; physical mechanisms/modes are linked separately. Terrain, buildings, ridges, ground and sea surface are normally environment + geometry + mechanisms, not passive relay objects.
5. **Media/environment are contextual.** `MED` holds physical media/structures/bodies; `ENV` holds drivers/conditions/site/reception parameters. Neither is a propagation mechanism.
6. **Effects/impairments are derived channel outcomes.** They may be caused by several mechanisms; record relationships rather than duplicating causality. Examples: rain attenuation vs hydrometeor scattering; absorption vs atmospheric attenuation.
7. **Linked entities are evidence/measurement/model records, not propagation dimensions.** `SIG`, `OBS`, `MOD`, `EVD`, `MET` and `CAP-*` have defined responsibilities (§4, §5, §8, §9).
8. **One stable concept record may have multiple roles.** Use role sets and typed relationships; do not create duplicate concepts for different roles.
9. **Do not force consensus.** Record terminology conflicts, alternative definitions and unresolved boundaries explicitly; use provisional IDs where needed.
10. **Applicability is scoped.** Frequency/band, path architecture, mode, region/geomagnetic latitude, season/local time, weather/space-weather conditions and inputs are attributes of applicability, not universal properties.

### 2.3 Approved disambiguation rules

| Concept pair/issue | Rule and terminology |
| --- | --- |
| **Free-space propagation vs line-of-sight geometry** | Separate concepts: `CON-FREE-SPACE` (ideal homogeneous medium baseline; P.310-11 B1; free-space attenuation P.525-5) and `CON-LINE-OF-SIGHT` (geometric direct-ray clearance; P.310-11 B2). `CON-RADIO-HORIZON` is a geometry concept; P.310-11 B3 notes it differs from geometric horizon due to refraction. |
| **Radio horizon vs Earth curvature vs effective Earth radius** | Keep separate: `CON-RADIO-HORIZON` (locus where direct rays are tangent to Earth; P.310-11 B3), `CON-EARTH-CURVATURE` (geometric curvature/Earth-bulge context), and `CON-EFFECTIVE-EARTH-RADIUS` (hypothetical spherical-Earth radius/factor k for straight-line ray geometry; P.310-11 C16/C17; standard-atmosphere value is not universal). Do not collapse them into one concept. |
| **Ionospheric refraction vs HF skywave return** | `CON-IONOSPHERIC-REFRACTION` is the physical refraction mechanism in ionized media; it is not limited to HF skywave return. `CON-SKYWAVE-SINGLE-HOP`, `CON-SKYWAVE-MULTI-HOP` and trans-ionospheric Earth-space paths are modes/applications that use ionospheric refraction; P.373-9 defines basic MUF by refraction alone; P.531-16 covers trans-ionospheric refraction. |
| **Precipitation/rain scattering hierarchy** | `CON-PRECIPITATION-SCATTER` is the umbrella precipitation-scatter concept (P.310-11 C30); `CON-RAIN-SCATTER` `specializes` it for rain/hydrometeor volumes. `CON-HYDROMETEOR-SCATTERING` is the scattering mechanism; absorption is `CON-ABSORPTION`; `CON-RAIN-ATTENUATION` is the combined loss effect and `contrasts_with` rain scatter. |
| **Ionospheric scatter, backscatter and equatorial HF scattering** | `CON-IONOSPHERIC-SCATTER` is the umbrella ionospheric-scatter phenomenon/mode spanning HF–UHF and forward/side/back geometries, produced by scattering from ionospheric irregularities/common volumes; frequency and geometry are applicability attributes, not definitional boundaries. `CON-IONOSPHERIC-BACKSCATTER` `specializes` it using backscatter geometry (provisional); `CON-EQUATORIAL-HF-SCATTERING` `specializes` it for equatorial HF paths (P.533-14 §10.3/Attachment 1). Shared parent classification does not imply identical physical conditions or prediction models. |
| **Doppler shift vs Doppler spread** | `CON-DOPPLER-SHIFT` is the general observed frequency-shift/frequency-offset channel effect caused by the physical Doppler effect (relative motion of endpoints/reflectors) and/or time-varying path/medium; `CON-DOPPLER-SPREAD` is the general statistical dispersion/broadening of Doppler components. They are distinct and `contrasts_with` each other. `CON-IONOSPHERIC-DOPPLER` is an ionospheric/trans-ionospheric frequency-shift effect and `specializes` `CON-DOPPLER-SHIFT`; ionospheric spectral broadening is assessed under `CON-DOPPLER-SPREAD`, not as a subtype of the shift. |
| **Trans-horizon, troposcatter and tropospheric layer reflection** | `CON-TRANS-HORIZON-PROPAGATION` is the umbrella mode (P.310-11 C26) excluding ducting; `CON-TROPOSCATTER` (realized by `CON-SCATTERING`) and `CON-TROPOSPHERIC-LAYER-REFLECTION` (realized by `CON-REFLECTION`) `specialize` it. `CON-TROPOSPHERIC-DUCTED` `contrasts_with` the umbrella because a duct has no radio horizon. |
| **Geomagnetic activity vs ionospheric storm** | `CON-GEOMAGNETIC-ACTIVITY` is an environmental driver/condition (Kp and Dst activity indices, NOAA G-scale geomagnetic storm definitions); `CON-IONOSPHERIC-STORM` is an ionospheric response phenomenon `driven_by` it. Do not use “geomagnetic storm” and “ionospheric storm” interchangeably. |
| **Radio-noise source hierarchy** | `CON-RADIO-NOISE-SOURCES` is a representative, non-exhaustive parent of `CON-LIGHTNING-SFERICS`, `CON-GALACTIC-COSMIC-NOISE`, `CON-MAN-MADE-NOISE` and `CON-SOLAR-RADIO-BURST`; it `composed_of` those children and each child `part_of` the parent. Atmospheric gas/cloud/rain/Earth emission noise listed under `CON-NOISE` is not represented as a separate child. `CON-NOISE` is the received noise environment/effect, not a source. |
| **Ground wave vs surface wave** | `CON-GROUND-WAVE` is the umbrella mode/vocabulary term aligned with ITU-R P.368 ground-wave propagation; `CON-SURFACE-WAVE` is the physical guided component/mechanism. Do not treat the terms as exact synonyms; record both with scope notes. |
| **Ionospheric refraction vs “ionospheric reflection”** | Canonical mechanism `CON-IONOSPHERIC-REFRACTION`; “ionospheric reflection” is a traditional/approximate alias and operational/ray-model vocabulary. P.373-9 defines basic MUF by ionospheric refraction alone; P.1240-2 permits simplified effective-mirror reflection for ray-path estimation. Scattering/partial reflection from irregularities/thin layers links to scattering/reflection mechanisms as appropriate. |
| **Faraday rotation, magneto-ionic propagation and polarization** | Primary process `CON-MAGNETO-IONIC-PROPAGATION`; `CON-FARADAY-ROTATION` is an effect (polarization rotation due to magnetized plasma), not a separate fundamental mechanism. P.310-11 A4/A5/A6 define depolarization/co-polarization/polarization mismatch loss; P.341-7 identifies polarization coupling loss. |
| **Tropospheric vs ionospheric ducting** | `CON-TROPOSPHERIC-RADIO-DUCT` (medium/structure) + `CON-TROPOSPHERIC-DUCTED` (mode/guided propagation; P.310-11 C25) + `CON-SUB-REFRACTION`/`CON-SUPER-REFRACTION`. Ionospheric ducting is a separate provisional research concept `CON-IONOSPHERIC-DUCTING`; `CON-CHORDAL-HOP` is a ray geometry, not synonymous with ducting. `CON-EARTH-IONOSPHERE-WAVEGUIDE` is a distinct VLF/LF mode. |
| **Troposcatter vs scattering** | `CON-SCATTERING` is the general mechanism; `CON-TROPOSCATTER` is the specific tropospheric mode/application (P.310-11 C27). `CON-TRANS-HORIZON-PROPAGATION` (P.310-11 C26) includes diffraction, scattering and layer reflection and excludes ducting because a duct has no radio horizon. |
| **Meteor scatter vs meteor-burst communication** | Meteor scatter is a named propagation phenomenon/mode (`CON-METEOR-SCATTER`, forward/backscatter modes) using transient `CON-METEOR-TRAIL` volume scatter. Meteor-burst communication is an application/service pattern (store-and-forward/burst scheduling) using that propagation; it is not a propagation mechanism or architecture class (§6.5). |
| **Rain scatter vs rain attenuation** | Hydrometeor scattering (`CON-HYDROMETEOR-SCATTERING`) and rain-scatter phenomenon/mode (`CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER`) are distinct from `CON-RAIN-ATTENUATION` (energy loss; P.837/P.838/P.839/P.618/P.530). Both can occur in the same rain event; do not merge them. |
| **Aircraft scatter vs passive reflection** | `CON-AIRCRAFT-SCATTER` is an operational/path phenomenon using a discrete identifiable passive object (`CON-PATH-PASSIVE-OBJECT` subtype aircraft) with complex-object scattering/reflection; not an ideal specular mirror, and not a category for terrain or buildings (§6.2). |
| **EME vs lunar-surface propagation** | `CON-EME` is an astronomical-body path (`CON-PATH-ASTRONOMICAL-BODY`) with two Earth-space segments via the Moon. Lunar ephemeris/geometry supports path geometry/visibility only; it does not establish RF lunar reflection/scattering or EME prediction/validation (`CON-LUNAR-REFLECTION-SCATTERING` remains research-pending). `CON-LUNAR-SURFACE-PROPAGATION` is a separate provisional/future concept for on/near lunar-surface links (P.2170-0); P.2170-0 must not be cited as EME prediction/validation. |
| **NVIS vs high-angle skywave** | `CON-HIGH-ANGLE-SKYWAVE` is the geometry; `CON-NVIS` is the operational mode/application subtype for regional high-angle coverage beyond ground wave. Same physics; no separate mechanism. |
| **Chordal hop vs ionospheric ducting** | `CON-CHORDAL-HOP` is a ray-geometry mode (successive ionospheric returns without ground reflection; Albrecht 1958; Ponyatov et al. 2014). `CON-IONOSPHERIC-DUCTING` is provisional guided propagation in ionospheric plasma structures (Toman 1979). Not synonyms; no operational amateur prediction claim. |
| **Auroral scatter vs auroral absorption** | `CON-AURORA` is the environmental/ionospheric event; `CON-AURORAL-SCATTER` (VHF/UHF mode/effect) and `CON-AURORAL-ABSORPTION` (HF absorption effect) are distinct effects with different regions/frequency/observations. NOAA OVATION is a driver/aurora proxy, not a path prediction for either. |
| **Atmospheric vs ionospheric scintillation** | Keep separate: `CON-TROPOSPHERIC-SCINTILLATION` (neutral-atmosphere refractive-index fluctuations; P.310-11 C32) and `CON-IONOSPHERIC-SCINTILLATION` (electron-density irregularities; P.531-16/P.618-14). Different media, frequencies, observations and models. |
| **Electric field strength, RSSI, S-meter, RST** | Electric field strength is an objective physical field observable (`SIG`/`OBS`/`MOD`), not a `MET` receiver metric. `MET-RSSI` and `MET-SMETER-READING` are receiver-dependent indicators. RST reports and QSO logs are subjective/operational category-5 reports (`OBS-OPERATOR-REPORT`/`OBS-QSO-LOG`), not `MET` propagation metrics. |
| **Provider integration status vocabulary** | Use **Provider Integration Status** (`INTEGRATION-*`; §9.3). Provider multiplicity, coverage and overlapping capabilities are separate attributes; there is no `INTEGRATION-MULTIPLE` status. |
| **Value origin vs processing stages** | The five provenance categories (§7) are value-origin/evidence classes, not a mandatory capture/processing sequence. A reported/decoded operational observation is not a calibrated measurement. |

---

## 3. Identifier and terminology rules

### 3.1 Stable concept identifiers (`CON-*`)

- Every physical/domain concept has one neutral, immutable **`CON-<CONCEPT-SLUG>`** identifier (e.g., `CON-FREE-SPACE`, `CON-IONOSPHERIC-REFRACTION`, `CON-SPORADIC-E`, `CON-EME`).
- The `CON-*` ID identifies the conceptual entity, not its current dimension, role or classification label.
- If a preferred name changes, update the preferred name/alias fields; never reassign the ID.
- **Path architectures use stable `CON-PATH-*` identifiers** (`CON-PATH-DIRECT`, `CON-PATH-MULTI-SEGMENT`, `CON-PATH-ACTIVE-RELAY`, `CON-PATH-PASSIVE-OBJECT`, `CON-PATH-VOLUME-SCATTER`, `CON-PATH-ASTRONOMICAL-BODY`, `CON-PATH-MIXED-HYBRID`). These are documented **structural architecture-class entries**, not physical/domain concepts; `PATH` is a role/classification, not a separate ID namespace.
- **Cross-cutting properties** `CON-MOVING-ENDPOINT` and `CON-ORBITAL-GEOMETRY` and the **application/service context** `CON-METEOR-BURST-COMMUNICATION` retain their stable `CON-*` IDs as explicitly documented structural exceptions (§10.5); they are not counted as physical/domain propagation concepts and do not require scientific citations.
- **Concept count is precise:** 139 unique `CON-*` identifiers = **129 physical/domain concepts** + **7 path architecture classes** + **2 cross-cutting property entries** + **1 application-context entry** (§10.1/§10.5).
- `CON-DOPPLER-SHIFT` was added in the Phase 2.3.4 governance correction to distinguish general Doppler frequency shift from `CON-DOPPLER-SPREAD`; no existing stable ID was renamed or renumbered.
- Phase 2.1 role-prefixed working labels (`MECH-*`, `PHEN-*`, `MODE-*`, `PATH-*`, etc.) are historical research labels, not catalog IDs. They may be recorded as `prior_working_labels` in future family entries but must not be used as stable identifiers.

### 3.2 Provisional and ambiguous IDs

- Use `id_status: provisional` and `review_status: ambiguous/open` where a concept boundary, terminology or classification is unresolved. Provisional IDs are catalogued for completeness but must not be treated as finally approved.
- Current provisional/unresolved areas include: `CON-IONOSPHERIC-DUCTING`, `CON-CHORDAL-HOP` (boundary with ducting), `CON-LONG-DELAYED-ECHO`, `CON-IONOSPHERIC-BACKSCATTER`, `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`, `CON-SOLID-PRECIPITATION`, `CON-LUNAR-SURFACE-PROPAGATION`, and method-specific lunar model limits within P.2170-0. Concepts with evidence gaps but stable scope (e.g., `CON-AIRCRAFT`, `CON-AIRCRAFT-SCATTER`, `CON-LUNAR-REFLECTION-SCATTERING`, `CON-IONOSPHERIC-SCATTER`, `CON-AURORAL-SCATTER`, `CON-ATMOSPHERIC-TURBULENCE`, `CON-NEAR-GROUND-PROPAGATION`, `CON-SCATTER-GEOMETRY`, `CON-SOLAR-RADIO-BURST`, `CON-SATELLITE-RELAY-PATH`, `CON-METEOROID-FLUX`) are marked `pending`/`research_pending` in §10.2 rather than being assigned an invented citation or capability status.
- When evidence is insufficient, prefer an explicit provisional or research-pending record with open questions over an invented fixed definition.

### 3.3 Linked entity identifiers

- `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*`, `MET-*` are stable linked-entity IDs with type prefixes. They are immutable and never reassigned.
- `CAP-*` identifiers are capability assessment questions (§8.1), not entity IDs and not concept IDs. They must not collide with `OBS`, `MOD`, `EVD`, `MET` or `SIG`.

### 3.4 Terminology rules

- Use ITU-R P.310-11 terminology for non-ionized-media concepts: **free-space propagation** (B1), **line-of-sight propagation** (B2), **radio horizon** (B3), **sub-refraction** (C13), **super-refraction** (C14), **tropospheric radio-duct** (C19), **ground-based duct (surface duct)** (C20), **elevated duct** (C21), **ducting** (C25; guided propagation inside a tropospheric radio-duct), **trans-horizon propagation** (C26; excludes ducting), **tropospheric-scatter propagation** (C27), **hydrometeors** (C28), **precipitation-scatter propagation** (C30), **multipath propagation** (C31), **scintillation** (C32; non-ionized media), **depolarization** (A4), **co-polarization** (A5), **polarization mismatch loss** (A6), **smooth/specular surface** (B5), **rough surface** (B6), **diffuse reflection coefficient** (B7), **terrain irregularity** (B8), **obstacle gain** (B9), **site shielding/site shielding factor** (B10/B11), **beam spreading loss** (C15), **effective radius/factor** (C16/C17), **gain degradation/antenna-to-medium coupling loss** (C33), **precipitation rate/rainfall rate/rain rate** (C34).
- Ionospheric terminology follows P.531-16, P.373-9, P.1239-4, P.1240-2 and P.533-14: **ionospheric refraction**, **basic MUF**, **operational MUF**, **LUF**, **OWF/FOT**, **HPF**, **foF2**, **M(3000)F2**, **MUF(3000)F2**, **TEC**, **Faraday rotation**, **ionospheric scintillation**, **group delay/phase advance**, **Doppler**.
- Use **Provider Integration Status** (`INTEGRATION-*`) for integration records; keep provider multiplicity, coverage and overlap separate.
- Use **five provenance value-origin/evidence classes** rather than a mandatory processing pipeline.
- Preserve aliases and conflicting terminology as alias/dispute records rather than silently normalizing them away.

---

## 4. Linked entity definitions

### 4.1 Common entity fields

Linked entities are not propagation dimensions. Each record carries provenance, version/date, source/terms and caveats appropriate to its type.

| Entity | Namespace | Responsibility | Typical required fields |
| --- | --- | --- | --- |
| **Observables and Signatures** | `SIG` | Measurable evidence pattern extracted from observations/data; indicates/characterizes a concept or state. Not the physical phenomenon itself. | `sig_id`, preferred name, linked `CON-*` concepts, signature type, measurement/derived status, units/scale if any, quality/bias notes, source lineage, provenance category, aliases. |
| **Observation Methods and Sources** | `OBS` | Instrument, network, dataset or source and its measurement principle, processing lineage, coverage, latency, quality and terms. | `obs_id`, source/institution, method/principle, direct/derived/processing chain, algorithm/software/version, spatial/temporal coverage, cadence/latency, calibration/quality, bias/caveats, license/terms, URL/reference, provenance category, linked `SIG`/`CON-*`. |
| **Models and Prediction Methods** | `MOD` | Scientific/computational model or prediction method with version/date, inputs, scope, validity limits, assumptions and limitations. | `mod_id`, title/source, version/approval date/status, method type (`PHYS`/`STAT`/`NOWCAST`/empirical/etc.), required inputs, output quantities, frequency/path/region/time validity, assumptions, limitations, service-design context vs amateur suitability, linked `CON-*`, `EVD-*`, source key. |
| **Scientific Evidence and Validation Claims** | `EVD` | Claim-level evidence record: source, method/version, scope, metric, independence, results, limitations, review status/date. | `evd_id`, claim text, linked `CON-*`/`MOD-*`, scope (bands/paths/regions/time/metrics), source/DOI/URL, independence, evidence type, results/limitations, validation status, reviewer/date, uncertainty. Detail governance delegated to planned `SCIENTIFIC_EVIDENCE_FRAMEWORK.md`. |
| **Derived Link and Reception Metrics** | `MET` | Metric definition/boundary depending on link/reception context; values carry a provenance category and link to observation/model source. | `metric_id`, definition/formula, measurement/calculation boundary, units, bandwidth/reference conditions, system dependencies, allowed source provenance, linked `CON-*`/`OBS`/`MOD`/`SIG`, caveats. |

### 4.2 `MET` metric catalog (updated)

**Decision:** `MET` defines link/reception metric concepts and boundaries. Values are separate records carrying one of the five provenance categories (§7); the same metric can have values from measurement, derivation or model estimation with different provenance.

| Metric group | Entities/examples | Definition/boundary and caveats |
| --- | --- | --- |
| **Calibrated/defined link quantities** | `MET-RECEIVED-SIGNAL-LEVEL`, `MET-TRANSMISSION-LOSS`, `MET-SYSTEM-LOSS`, `MET-FADE-MARGIN`, received power | Use P.341-7: basic transmission loss belongs to `EFF` (`CON-BASIC-TRANSMISSION-LOSS`); transmission loss applies actual antenna directivity gains; system loss includes TX/RX antenna/feed losses. `MET-RECEIVED-SIGNAL-LEVEL` requires defined port/bandwidth/antenna/calibration if measured. |
| **Link-performance ratios** | `MET-SNR`, `MET-CN`, `MET-SINAD`, `MET-BER` | Depend on measurement/demodulation point, bandwidth, modulation/coding, integration time, receiver/AGC/filter settings. Never pure propagation metrics; define conditions. |
| **Receiver-dependent indicators (non-calibrated)** | `MET-RSSI`, `MET-SMETER-READING` | Receiver/vendor/firmware/algorithm/AGC/bandwidth/antenna dependent; not equivalent to calibrated received signal level or electric field strength. S-meter reading logged by an operator also has provenance category 5. |
| **Availability/reliability metrics** | `MET-RELIABILITY-AVAILABILITY`, outage/unavailability, worst-month statistics, risk/fade margin | Depend on performance threshold, time/location averaging, system/diversity design; link to P.581-3/P.841-7/P.678-3/P.533-14 and `EVD`. |
| **Polarization/coupling metrics** | `MET-POLARIZATION-MISMATCH-LOSS`; links to `CON-DEPOLARIZATION`, `CON-FARADAY-ROTATION`, `CON-ANTENNA-MEDIUM-COUPLING` | P.310-11 A6/P.341-7; antenna/feed polarization and medium coupling; not just a propagation-path property. |
| **Objective field quantities outside `MET`** | `SIG-FIELD-STRENGTH` / `OBS-FIELD-STRENGTH`; model output via `MOD` | Electric field strength (V/m, dBµV/m) is an objective physical field quantity at a location, dependent on frequency/bandwidth, polarization and antenna/measurement calibration. It may be a direct measurement, scaled/derived observation, or model estimate; it is not a receiver metric. |

**Operational reports (category 5) are not `MET` metrics:**

- `OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER` — automated decoding/software-derived reports; reported SNR is not calibrated field strength.
- `OBS-OPERATOR-REPORT` (including RST/RS reports) — manual subjective operator reports; RST is not an objective propagation metric.
- `OBS-QSO-LOG` — contact/log record; operational event claim, not calibrated measurement.
- These belong to `OBS`/`SIG` with provenance category 5 and may feed `CAP-OBSERVATION`/`CAP-DETECTION` with explicit bias/caveats.

### 4.3 `MOD` and source records

- Models are separate from concepts; a model's scope/validation does not transfer automatically to a concept or to all amateur bands/paths.
- Every `MOD` record references a source key in §12 and records exact version/approval date/status, scope, inputs/assumptions and limitations.
- A published ITU-R recommendation is not assumed validated for amateur operating use unless independent evidence supports that specific claim/scope.

### 4.4 `EVD` and boundary with the planned Scientific Evidence Framework

- This catalog defines the `EVD` record concept and references source-level scope/limitations.
- Detailed evidence vocabulary, validation levels, uncertainty/confidence rules, comparison criteria, review workflow and claim-approval rules are delegated to the planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; the catalog must not duplicate or pre-empt that governance.
- No scientific validation is claimed in this v1 catalog without an identified, scoped source.

---

## 5. Typed relationship vocabulary

Relationships are directional and link stable IDs. They may cross dimensions and entity namespaces. Use the smallest sufficient set; do not create duplicate concepts to model a relationship.

| Relationship | Direction / meaning | Example |
| --- | --- | --- |
| `is_a` | Child concept → broader concept | `CON-SPORADIC-E` `is_a` named ionospheric phenomenon; `CON-TROPOSPHERIC-DUCTED` `is_a` propagation mode. |
| `specializes` | Specific scenario/pattern → general class | `CON-EME` `specializes` `CON-PATH-ASTRONOMICAL-BODY`; `CON-PATH-ACTIVE-RELAY` specializes `CON-PATH-MULTI-SEGMENT`. |
| `part_of` | Component → whole/parent system | `CON-F2-REGION` `part_of` `CON-IONOSPHERE`. |
| `composed_of` | Architecture/process → segments/parts | `CON-PATH-MIXED-HYBRID` `composed_of` component paths/modes; an active relay path composed of segments. |
| `realized_by` | Mode/phenomenon/path → mechanism(s) | `CON-TROPOSCATTER` `realized_by` `CON-SCATTERING`; `CON-IONOSPHERIC-REFRACTION` realized by plasma refraction. |
| `uses_mode` | Path architecture/segment → mode/geometry | `CON-PATH-DIRECT` `uses_mode` `CON-SKYWAVE-SINGLE-HOP`; `CON-PATH-PASSIVE-OBJECT` `uses_mode` `CON-SCATTER-GEOMETRY`. |
| `uses_mechanism` | Path/mode/phenomenon → mechanism | `CON-RAIN-ATTENUATION` uses absorption/scattering; `CON-PATH-VOLUME-SCATTER` uses `CON-SCATTERING`. |
| `occurs_in` | Concept → medium/region | `CON-IONOSPHERIC-SCINTILLATION` `occurs_in` `CON-IONOSPHERE`; `CON-TROPOSPHERIC-RADIO-DUCT` occurs in `CON-ATMOSPHERE`. |
| `driven_by` | Concept → environmental driver/condition | `CON-AURORA` `driven_by` geomagnetic/particle precipitation; `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` `driven_by` solar X-ray/EUV flare. |
| `causes` | Mechanism/driver/condition → effect/outcome | `CON-IONOSPHERIC-ABSORPTION` causes absorption loss/fade; hydrometeors cause scattering and attenuation. |
| `manifests_as` | Concept → signature/effect | `CON-EQUATORIAL-SPREAD-F` manifests as spread-F ionogram signature; `CON-IONOSPHERIC-SCINTILLATION` manifests as amplitude/phase fluctuations. |
| `measured_by` | Concept/signature → observation method | `CON-IONOSPHERIC-SCINTILLATION` measured by `OBS-GNSS-RECEIVER`/`SIG-GNSS-TEC-SCINT`. |
| `observed_by` | Concept → `OBS`/`SIG` | `CON-RAIN-ATTENUATION` observed by link attenuation/rain data. |
| `predicted_by` | Concept → `MOD`/method | `CON-SKYWAVE-SINGLE-HOP` predicted by a `MOD-*` record referencing ITU-P.533-14/ITU-P.1147-4 within stated scope (illustrative only; no `MOD-*` records are registered in v1). |
| `assessed_by` | Concept → capability assessment record (`CAP-*` + status/evidence) | `CON-EME` assessed by `CAP-GEOMETRY` and `CAP-OBSERVATION` cells. |
| `validated_for` | `EVD`/model/claim → specified scope | Validation only for explicit claim/method/scope; never global concept. |
| `requires` | Concept/method/observation → input/condition | EME geometry requires lunar ephemeris; P.533 requires ionospheric inputs. |
| `contrasts_with` | Contrasting/confusable concept | `CON-RAIN-SCATTER` `contrasts_with` `CON-RAIN-ATTENUATION`; `CON-CHORDAL-HOP` `contrasts_with` `CON-IONOSPHERIC-DUCTING`; `CON-DOPPLER-SPREAD` `contrasts_with` `CON-DOPPLER-SHIFT`. |
| `disputed_with` | Explicit scientific/terminology disagreement | `CON-IONOSPHERIC-DUCTING` / chordal-hop boundary; `CON-LONG-DELAYED-ECHO` mechanisms. |
| `alias_of` | Alias/term → canonical concept (names, not separate concepts) | “Ionospheric reflection” alias of `CON-IONOSPHERIC-REFRACTION` with scope note. |

---

## 6. Communication path architecture model

### 6.1 Path architecture classes

All path architecture IDs use stable `CON-*` form; `PATH` is the role classification, not an independent identifier namespace.

| Architecture (`CON-*`) | Definition | Intermediate role | Examples | Exclusions/clarifications |
| --- | --- | --- | --- | --- |
| **`CON-PATH-DIRECT`** | One propagation path between endpoints with no discrete intermediate actor, passive object, distributed scattering volume or astronomical body; medium interactions are modes/mechanisms along that path. | None (medium interactions only). | VHF/UHF LOS; HF single/multi-hop skywave; ground wave; LF/VLF Earth–ionosphere waveguide; direct Earth-space link (space endpoint); ducted direct link; terrain-diffracted direct link. | Ground/ionospheric bounces within a skywave mode are part of mode/geometry, not intermediate actors. |
| **`CON-PATH-MULTI-SEGMENT`** | Structural parent class/container for ≥2 ordered segments joined at one or more intermediate nodes not yet specialized. | Generic/unspecified intermediate node/role; refined by specialized patterns. | Any generic multi-segment route; planning scenario before intermediate role classification. | Not a physical mechanism; active/passive/volume/astronomical are specialized multi-segment patterns. |
| **`CON-PATH-ACTIVE-RELAY`** | Multi-segment path through an actor that actively receives and retransmits (amplification/frequency translation/regeneration/processing). | Active intermediate actor. | Terrestrial repeater/gateway; satellite transponder relay; active airborne relay; active store-and-forward relay platform. | Meteor-burst application-level store-and-forward is not an active intermediate propagation actor. |
| **`CON-PATH-PASSIVE-OBJECT`** | Multi-segment path through an identifiable discrete passive object redirecting/scattering energy without active processing. | Passive discrete object. | Aircraft-assisted forward scatter; similar identifiable discrete passive objects. | **Not** ordinary mountains, ridges, buildings, walls, terrain, vegetation, ground or sea surface; these are environment + geometry + mechanisms. Astronomical bodies are separate. |
| **`CON-PATH-VOLUME-SCATTER`** | Multi-segment path through a distributed scattering/reflection volume/region. | Distributed volume/medium. | Tropospheric common-volume troposcatter; rain/hydrometeor cell; meteor trail; ionospheric irregularity region/auroral E region/equatorial structure. | Not a discrete object; not layer reflection; not ducting. |
| **`CON-PATH-ASTRONOMICAL-BODY`** | Multi-segment path via a natural astronomical body as passive reflector/scatterer with ephemeris/time-dependent geometry. | Passive astronomical body. | EME (Moon). | Not lunar-surface propagation; not generic aircraft/terrain passive object. |
| **`CON-PATH-MIXED-HYBRID`** | Composition pattern/flag combining different architectures, modes, bands or mechanisms in one path. | Inherited from components. | Satellite relay + terrestrial feeder; multi-band repeater chain; mixed-mode direct path. | Not a mutually exclusive physical architecture; retain component segment records. |

### 6.2 Passive object-assisted restriction

- `CON-PATH-PASSIVE-OBJECT` is restricted to identifiable discrete intermediate passive objects that redirect/scatter energy without active processing (e.g., aircraft and similar objects).
- **Mountains, ridges, hills, buildings, walls, vegetation, ground and sea surface** are represented through `MED` environment, `GEOM` clearance/obstruction/reflection geometry, `MECH` diffraction/reflection/scattering and `EFF` multipath/attenuation — not automatically as passive relay objects.
- An actual engineered passive reflector/relay explicitly deployed as a discrete intermediate node may be recorded under passive object-assisted architecture with explicit evidence; ordinary terrain is not.
- Astronomical bodies remain `CON-PATH-ASTRONOMICAL-BODY`; meteor trails/rain cells/tropospheric common volumes/ionospheric irregularity regions remain `CON-PATH-VOLUME-SCATTER`.
- If an aircraft actively receives and retransmits, classify it as `CON-PATH-ACTIVE-RELAY`; if it only passively scatters/reflects, `CON-PATH-PASSIVE-OBJECT` of subtype aircraft (`CON-AIRCRAFT-SCATTER`).

### 6.3 Cross-cutting path properties (not architectures)

- **Endpoint types:** fixed terrestrial, portable/mobile, airborne, space-based, lunar-surface; one-way/two-way.
- **Motion:** static, moving endpoint, moving intermediate actor, both.
- **Time dependence:** quasi-static, slowly/rapidly varying, transient/event-driven; validity interval and cadence.
- **Geometry provenance:** geodesy, terrain/topography, aircraft tracking/ADS-B, orbital elements (TLE/GP/OMM), lunar/planetary ephemeris, atmospheric/NWP profiles; uncertainty attaches to path scenario.
- **Segments:** order, number, per-segment band/frequency/polarization/bandwidth.
- **Mixed/hybrid composition flag:** component list; not a separate topology.
- **Evidence scope:** whole path, segment, region/volume or time interval.
- Moving endpoints and time-dependent geometry apply to every architecture and are not independent architecture classes.

### 6.4 Classification precedence

1. If no discrete intermediate actor/volume → `CON-PATH-DIRECT`.
2. If ≥2 segments, use `CON-PATH-MULTI-SEGMENT` as structural parent, then refine:
   - Active receive/process/retransmit → `CON-PATH-ACTIVE-RELAY`.
   - Identifiable discrete passive object (aircraft-like) → `CON-PATH-PASSIVE-OBJECT`.
   - Distributed volume (rain/meteor/troposphere/ionospheric irregularity/aurora) → `CON-PATH-VOLUME-SCATTER`.
   - Astronomical body (Moon) → `CON-PATH-ASTRONOMICAL-BODY`.
3. If different architectures/modes/mechanisms compose → `CON-PATH-MIXED-HYBRID` flag plus component records.
4. Terrain/buildings/ridges/ground/sea are environment + geometry + mechanisms unless explicit deployed discrete passive object evidence exists.
5. Mechanisms/modes/effects are linked separately; architecture labels never substitute for mechanism/mode attribution.

### 6.5 Path scenario decomposition and examples

A path scenario records endpoints, ordered segments, intermediate actor/volume roles, per-segment band/frequency/mode/mechanism, time dependence/validity interval, geometry/ephemeris provenance, mixed/hybrid components and evidence scope (whole path/segment/region/time).

| Scenario | Architecture | Representation details and caveats |
| --- | --- | --- |
| VHF/UHF path over mountain ridge | `CON-PATH-DIRECT` | `CON-TERRAIN` + `CON-DIFFRACTION`/`CON-REFLECTION` + `CON-MULTIPATH`/attenuation as applicable. Not passive object. |
| Urban VHF/UHF building reflections | `CON-PATH-DIRECT` | `CON-BUILT-ENVIRONMENT` + reflection/scattering mechanisms + multipath/clutter/building-entry effects. Not passive object. |
| HF path with sea reflection | `CON-PATH-DIRECT` | `CON-SEA-SURFACE` + reflection/sea-surface bistatic scattering + multipath. Not passive object. |
| Terrestrial repeater/gateway | `CON-PATH-ACTIVE-RELAY` | Two or more terrestrial segments; active intermediate station; per-segment modes/bands. |
| Satellite relay | `CON-PATH-ACTIVE-RELAY` (specialized by `CON-SATELLITE-RELAY-PATH`) | Uplink/downlink Earth-space segments; active satellite transponder; orbital geometry/time dependence/Doppler; segment atmospheric/ionospheric effects linked. |
| Aircraft scatter | `CON-PATH-PASSIVE-OBJECT` (subtype `CON-AIRCRAFT-SCATTER`) | Two terrestrial segments via moving passive aircraft; forward-scatter geometry; aircraft scattering/reflection mechanisms; RCS/attitude/tracking uncertainty. |
| EME | `CON-PATH-ASTRONOMICAL-BODY` (specialized by `CON-EME`) | Two Earth-space segments via Moon; lunar reflection/scattering, libration/Doppler/polarization; lunar ephemeris provenance; not lunar-surface propagation or P.2170-0. |
| Meteor scatter | `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype) | Two terrestrial segments via `CON-METEOR-TRAIL`; forward/backscatter modes; event-driven meteor flux/trail decay. Meteor-burst communication is an application/service pattern (store-and-forward/burst scheduling), not a separate propagation architecture. |
| Rain scatter | `CON-PATH-VOLUME-SCATTER` | Hydrometeor volume; scattering mechanism; separate `CON-RAIN-ATTENUATION` effect; weather/time-dependent. |
| Lunar-surface link | `CON-PATH-DIRECT` (lunar-surface/space endpoints) | `CON-LUNAR-SURFACE-PROPAGATION` provisional/future concept; P.2170-0 method-specific scope (Parts A/B 20–37 GHz; Part C 1–37 GHz; Part D free-space/atmospheric with unobstructed/no-reflection conditions); not EME. |
| Mixed/hybrid | `CON-PATH-MIXED-HYBRID` + component architectures | Satellite relay + terrestrial feeder; multi-band/multi-mode path; record each segment/mode/mechanism and evidence scope. |

---

## 7. Observation provenance model

### 7.1 Five value-origin/evidence classes

These categories describe **what kind of value/evidence record exists**, not mandatory sequential processing stages. A record must carry one category; downstream processing/algorithm/version provenance is recorded separately. Values can be transformed between forms, but each stored value retains its own category and lineage.

| Category | Definition | Examples |
| --- | --- | --- |
| **1. Direct measurement** | Raw or calibrated instrument output at the measurement point, before geophysical retrieval/scaling. | Raw ionosonde sounder echoes/IQ or calibrated echo power vs delay/frequency; GOES X-ray irradiance; GOES proton flux; magnetometer field components; GNSS pseudorange/carrier phase; surface/radiosonde temperature, humidity, wind; radar reflectivity; riometer sky-noise power; calibrated receiver power. |
| **2. Scaled or interpreted measurement parameter** | Parameter extracted from direct measurements by documented scaling/retrieval/inversion; depends on calibration, algorithm/version and assumptions. | Ionogram-scaled foF2, foF1, foEs, M(3000)F2, h′F; GNSS-derived slant/vertical TEC; scintillation indices S4/σφ; Kp/Ap/Dst; radar-derived rain rate; cloud liquid-water retrieval; solar-wind plasma moments; flare class from X-ray flux. |
| **3. Derived quantity** | Computed from scaled/interpreted parameters and/or geometry using explicit definitions/formulas; not directly observed as such. | MUF(3000)F2 = foF2 × M(3000)F2; NmF2 from foF2; path bearing/distance; derived availability/worst-month statistics from time series. |
| **4. Model-generated estimate** | Output of a scientific, empirical or numerical model, including climatology, data assimilation, nowcast or forecast. | IRI-2026 electron density; ITU-R P.533 HF performance; P.618 rain-attenuation statistics; D-RAP absorption maps; GloTEC TEC maps; OVATION aurora; NWP forecasts; propagated orbital ephemerides. |
| **5. Reported / Decoded Operational Observation** | Operational reports from automated decoding software or human operators/logs; **not calibrated physical measurements**. Includes automated software-derived measurements, manual subjective reports and contact/log records. | WSPR spots; Reverse Beacon Network (RBN) reports; PSK Reporter records; operator-submitted signal reports; RST reports; DX cluster/operator reports; contact/QSO/log records (ADIF/log entries). |

### 7.2 Category 5 distinctions

| Report type | Production mode | Interpretation | Required provenance/caveats |
| --- | --- | --- | --- |
| WSPR spots | Automated decoding by WSJT-X/other software; reported SNR is software-derived, not calibrated field strength. | Successful decode under receiver/software/band/mode/time; useful for path/closure statistics. | Network/source, receiver callsign/locator, software/version, band/frequency, mode, timestamp, reported SNR, decoder thresholds; activity/mode/geography bias; no raw IQ necessarily. |
| RBN reports | Automated skimmers/decoders report callsign/frequency/SNR. | Automated operational reception reports; receiver/antenna/skimmer dependent. | Skimmer callsign/location, band, frequency, mode, SNR, timestamp, software/version, receiver/antenna context; not calibrated field strength. |
| PSK Reporter records | Automated digital-mode reception reports from participating software. | Decode/reception event; software/receiver/band/mode dependent. | Reporter callsign/locator, software/version, band/frequency, mode, SNR if present, timestamp; same caveats as WSPR/RBN. |
| Operator signal reports / RST | Manual subjective human report (Readability, Strength, Tone; S component operator-estimated). | Qualitative/subjective operational observation; not an objective propagation metric. | Reporter identity/role, band/mode, timestamp, receiver/antenna context, report wording/type (RST/RS/other), uncertainty/subjectivity explicit. |
| Contact/QSO/log records | Human and/or logging-software operational record. | Claimed/logged contact; not a calibrated measurement; duplicates/errors/exchange variations possible. | Log source, callsigns/locators, band, mode, timestamp, confirmation status (QSL/LoTW/confirmed), uncertainty; distinguish logged vs independently confirmed. |

**Rules:** automated decoding output is software-derived; manual reports are subjective/operational; neither is a calibrated measurement; neither may be ranked with calibrated measurements without explicit labels. Category 5 inputs may feed detection methods (`CAP-DETECTION`) with method/version/false-positive caveats; detection remains separate from observation. Absence of spots/reports never implies absence of propagation.

### 7.3 Ionogram visualization and processing lineage

- The raw instrument measurement is the sounder's received echo data (power/phase/delay/frequency samples or calibrated echo trace before display processing).
- An **ionogram visualization** (virtual height vs frequency plot) is a **processed representation derived from instrument measurements**, not necessarily raw measurement data. Processing may include calibration, polarization selection, filtering, scaling, display interpolation, thresholding and rendering.
- Record the processing chain: instrument ID, raw data reference/availability, calibration, polarization/mode, scaling algorithm/software/version, display/imaging transformations, operator/automatic scaling.
- `foF2`, `foEs`, `h′F`, `M(3000)F2` scaled from an ionogram are category 2; `MUF(3000)F2 = foF2 × M(3000)F2` is category 3. An ionogram visualization must not be labelled a direct measurement without its processing lineage.

### 7.4 GOES near-Earth observations vs L1 upstream solar-wind/IMF

| Source/product | Location / directly measured | Derived/model products | What it is not |
| --- | --- | --- | --- |
| **GOES X-ray Flux** (NOAA SWPC) | Geostationary orbit near Earth; solar X-ray irradiance (1–8 Å, 0.5–4 Å; 1-min averages) | Flare begin/max/end classification, flare class, R-scale/radio-blackout alerts; D-RAP absorption estimate is a separate model using GOES X-ray input | Not direct ionospheric absorption, HF field strength or solar-wind IMF. |
| **GOES Proton Flux** (NOAA SWPC) | Geostationary orbit near Earth; energetic proton flux (5-min averaged integral thresholds; ≥10/≥50/≥100/≥500 MeV plotted; more thresholds in JSON) | Proton event warnings/alerts/summaries; S-scale radiation storm classification; PCA/ionospheric impact inference; D-RAP modeling | Not direct D-region electron density or HF absorption; not L1 upstream measurement. |
| **Solar Wind / IMF at L1** (NOAA SWPC) | Upstream near Sun–Earth L1 (~1.5 million km forward of Earth); in-situ IMF, solar-wind plasma, energetic particles. **Current operational arrangement:** SOLAR-1 primary; ACE backup until IMAP I-ALiRT has 24/7 coverage. **DSCOVR real-time ingest/processing stopped June 2026**; historical DSCOVR archive is separate and must not be presented as a current real-time feed. | Solar-wind speed/density/temperature/IMF components, forecast/model inputs; active-primary tag; possible interruptions; new display lacks legacy quality flags for suspect/error data | Not Earth-orbit/geostationary measurement; not ionospheric response observation; not a guarantee of Earth arrival/impact. |
| **NOAA ACE Real-Time Solar Wind** | L1; MAG/EPAM/SWEPAM/SIS; real-time since 1998; ~up to 1 h warning context | Backup solar-wind source while IMAP I-ALiRT coverage is ramped; forecasts | Not Earth surface/ionosphere measurement; quality/coverage/primary-source caveats apply. |

---

## 8. Capability assessment methodology

### 8.1 Explicit capability identifiers (`CAP-*`)

| Capability ID | Assessment question | Typical linked entities |
| --- | --- | --- |
| `CAP-GEOMETRY` | Can relevant geometry be calculated deterministically from stated inputs? | `GEOM`, `MOD`, ephemeris/topography/weather/ionosphere inputs |
| `CAP-PHYSICAL` | Is there a documented physical/empirical calculation of a propagation quantity for this scope? | `MOD`, `EVD` |
| `CAP-STATISTICAL` | Are statistical/climatological predictions available for this scope? | `MOD`, `EVD` |
| `CAP-NOWCAST` | Are short-term forecast/nowcast products available, with lead time/skill? | `MOD`, `OBS`, `EVD` |
| `CAP-DETECTION` | Is there a documented method deriving an event/condition assertion from evidence? | `SIG`, `OBS`, `EVD` |
| `CAP-OBSERVATION` | Can the concept/signature be observed or retrieved, with provenance/quality? | `OBS`, `SIG` |
| `CAP-VALIDATION` | Is there independent evidence for a specified claim/method/scope/metric? | `EVD` |
| `CAP-EDUCATION` | Is reviewed explanatory content available/feasible? | Educational content links; product status facet |

**`CAP-*` identifiers are assessment questions, not linked entity namespaces.** `CAP-OBSERVATION` links to `OBS`/`SIG`; it does not replace them. `CAP-VALIDATION` links to `EVD`; it is not `EVD` itself.

### 8.2 Assessment record and status

- Every cell records: `concept_id`, `capability_id` (`CAP-*`), scope (frequency/bands, path architecture, mode, region/geomagnetic context, time horizon/lead time, inputs/assumptions), evidence assessment status (§9.1), method/source ID (`MOD`/`OBS`/`SIG`/`EVD` with version/date), evidence type/independence/metrics/limitations, reviewer/date/next review.
- Use **`EVIDENCE-NOT-ASSESSED`** wherever no review has been completed; never infer capability or absence from silence.
- Do not carry forward Phase 2.1 preliminary A/B/C/R ratings as definitive classifications. Do not aggregate cells into a universal numerical propagation score; do not average provider/model disagreement away.
- Capability assessment is independent from implementation maturity, Provider Integration Status, provider coverage/multiplicity and runtime state (§9).

### 8.3 Worked separation examples

| Example | Separate capability cells |
| --- | --- |
| Satellite pass geometry vs RF link quality | `CAP-GEOMETRY`: pass times/azimuth/elevation from orbital ephemeris with accuracy/age caveats. RF observations/predictions require separate `CAP-PHYSICAL`/`CAP-STATISTICAL`/`CAP-NOWCAST`/`CAP-OBSERVATION` cells for path loss, atmosphere/ionosphere, antenna/transponder and receiver; pass geometry does not imply RF suitability. |
| EME lunar geometry vs received echo prediction | `CAP-GEOMETRY`: lunar position/rise/set/range/libration from JPL Horizons. `CAP-PHYSICAL`/`CAP-OBSERVATION`/`CAP-VALIDATION`: lunar reflection/scattering, path loss, polarization, libration/Doppler and echo evidence are separate and evidence-limited; P.2170-0 is not EME support. |
| Ionosonde observation vs MUF(3000)F2 vs operational MUF | `CAP-OBSERVATION`: ionogram trace direct measurement; foF2/M(3000)F2 scaled/interpreted; `CAP-GEOMETRY`/derived quantity: MUF(3000)F2 = foF2 × M(3000)F2 for a 3000 km path; `CAP-STATISTICAL`/`CAP-PHYSICAL`: P.1239/P.1240/P.533 model estimates; operational MUF/reliability conditioned on working conditions/required SNR (P.373/P.533). |
| GOES X-ray vs D-RAP vs ionospheric observation | `CAP-OBSERVATION`: GOES X-ray direct measurement; flare detection `CAP-DETECTION`; D-RAP absorption maps `CAP-NOWCAST` empirical model estimate; riometer/ionosonde/beacon absorption `CAP-OBSERVATION`; `CAP-VALIDATION` requires independent scoped evidence. |
| P.533 statistical HF prediction vs live spot detection | P.533-14 is `CAP-STATISTICAL` monthly-median circuit performance/climatology. Live spot/beacon observations are `CAP-OBSERVATION`; automated opening detection is `CAP-DETECTION`; combined nowcast is `CAP-NOWCAST`; none implies another. |
| Field strength vs RSSI vs RST | Objective field strength observation/model output is `CAP-OBSERVATION`/`CAP-PHYSICAL` linked to `SIG-FIELD-STRENGTH`; RSSI/S-meter are receiver-dependent `MET` indicators; RST is category-5 subjective `OBS-OPERATOR-REPORT`; none is equivalent propagation quality. |

---

## 9. Independent status vocabularies

The following vocabularies are **independent**. No value in one may be inferred from another. `EVIDENCE-SUPPORTED` does not imply `IMPL-SUPPORTED`, `INTEGRATION-INTEGRATED` or `RUNTIME-LIVE`.

### 9.1 Evidence / capability assessment status

- `EVIDENCE-SUPPORTED` — documented method/source and adequate evidence for the declared scope, with limitations recorded.
- `EVIDENCE-PARTIAL` — method/evidence exists but is restricted in scope, indirect, incomplete, service-mismatched or only partially validated.
- `EVIDENCE-RESEARCH-ONLY` — research methods/studies only; no operational validated capability for the declared scope.
- `EVIDENCE-NONE-IDENTIFIED` — documented search performed; no suitable method/source found for the declared scope.
- `EVIDENCE-NOT-ASSESSED` — no review performed for this cell; must not be read as “unavailable”.
- `EVIDENCE-NOT-APPLICABLE` — capability type not meaningful for this concept (with explanation).

### 9.2 Implementation maturity

- `IMPL-CATALOG-ONLY` — catalogued knowledge only; no implementation.
- `IMPL-EXPERIMENTAL` — experimental implementation, not stable/general.
- `IMPL-SUPPORTED` — supported implementation in the product.
- `IMPL-DEPRECATED` — deprecated implementation.
- `IMPL-NOT-ASSESSED` / `IMPL-NOT-APPLICABLE`.

### 9.3 Provider Integration Status

Use **Provider Integration Status** for provider integration records.

- `INTEGRATION-NONE`
- `INTEGRATION-CANDIDATE`
- `INTEGRATION-INTEGRATED`
- `INTEGRATION-NOT-ASSESSED`
- `INTEGRATION-NOT-APPLICABLE`

**There is no `INTEGRATION-MULTIPLE` status.** Provider multiplicity, provider coverage and overlapping capabilities are separate attributes (e.g., counts/coverage declarations/capability overlap notes) attached to provider/source records, not integration-status values.

### 9.4 Runtime availability / freshness

- `RUNTIME-LIVE`
- `RUNTIME-CACHED`
- `RUNTIME-STALE`
- `RUNTIME-PARTIAL`
- `RUNTIME-FAILED`
- `RUNTIME-UNAVAILABLE`
- `RUNTIME-NOT-ASSESSED` / `RUNTIME-NOT-APPLICABLE`

### 9.5 Relationship to the Product Brief's six facets

The Product Brief requires six independent facets per concept/applicability scope: catalog inclusion, explanation availability, observation capability, event-detection capability, prediction capability and scientific validation. In this catalog:

- **Catalog inclusion** is represented by a `CON-*` record and its roles/relationships.
- **Explanation availability** maps to `CAP-EDUCATION` plus product/content status.
- **Observation capability** maps to `CAP-OBSERVATION` (`OBS`/`SIG` evidence).
- **Event-detection capability** maps to `CAP-DETECTION`.
- **Prediction capability** maps to `CAP-PHYSICAL`, `CAP-STATISTICAL`, and/or `CAP-NOWCAST` as applicable; geometry to `CAP-GEOMETRY`.
- **Scientific validation** maps to `CAP-VALIDATION`/`EVD` for a specified claim/scope/date.
- Implementation maturity, Provider Integration Status and runtime freshness are separate vocabularies above; none implies or is implied by the six facets.

---

## 10. Cross-family concept index

### 10.1 Knowledge-status legend and count

- **Established** — definition/physics or a narrowly scoped operational/observational claim supported by at least one genuinely **`direct`** source for the stated scope. For scientific definitions/mechanisms, the direct source must be a standard or peer-reviewed literature. For a claim about an official operational service's own measurements, products, indices, orbital elements or ephemeris outputs, authoritative official service documentation may be `direct` only for that narrowly scoped claim and must not be used to establish the broader physical phenomenon, mechanism, model validity or amateur applicability. `model`, `context` or `pending` sources alone do not satisfy Established.
- **Mixed-scope entries** — an entry may combine a narrowly scoped `Established` claim (e.g., ephemeris/geometry or an operational index/product definition) with a `research_pending` aspect; state both explicitly and do not generalize Established to the unresolved aspect.
- **Scope-limited** — qualifier for explicit applicability/model/validation limits on an Established or Research-pending concept; it does not by itself assert Established status.
- **Provisional** — catalogued for completeness while boundary/terminology/model is unresolved; ID is provisional.
- **Research/contested** — research or disputed; no operational capability claimed.
- **Research-pending** — concept catalogued for completeness, but a direct definition/physics source or scoped evidence is not yet registered; marked `research_pending` in §10.2. This is a knowledge/source status, not a capability assessment.
- **Source-role labels in §10.2:** exactly one of `direct:` direct scientific/definitional support or narrowly scoped official operational/observational product/measurement/index/ephemeris support as defined above; `context:` contextual/background/terminology/application context; `model:` model applicability/algorithm/limitation reference; `pending:` no adequate registered source for the stated aspect — requires research/evidence assessment. Multiple roles for a source are expressed as separate role segments; explanatory qualifiers stay in parentheses.
- **Operational-source limitation:** an operational dataset or service may be authoritative for its own measurements, products, indices, orbital elements or ephemeris outputs, but it does not by itself establish the underlying physical phenomenon or propagation mechanism. Operational `direct` roles must be accompanied by a narrowly scoped definition/status and must not imply model validation or amateur-radio validation.
- **Status separation:** `pending` (source gap) and `research_pending` (knowledge/source status) are distinct from `EVIDENCE-NOT-ASSESSED` (no capability/evidence review has been performed for a cell). Do not use them interchangeably.
- **Count:** **139 unique `CON-*` identifiers** total: **129 physical/domain concepts** in §10.2 (Family 01: 30; 02: 24; 03: 45; 04: 8; 05: 9; 06: 13), **7 path architecture classes**, **2 cross-cutting property entries** and **1 application-context entry** in §10.5. The seven `CON-PATH-*` classes and the property/context entries are stable structural exceptions, not physical/domain concepts; structural definitions require taxonomy/internal justification, not scientific citations (§13.2).
- All physical/domain concepts are **proposed catalog inclusion**; per-concept capability assessment cells are `EVIDENCE-NOT-ASSESSED` unless a family document records an assessed cell with evidence. No preliminary A/B/C/R ratings are carried forward.
- Index scope summaries are not applicability tables: any frequency/range attached to an ITU-R source is that model's validity range, not automatically the physical boundary of the phenomenon. The four-way applicability separation is required in §10.4 and §13.4.
- **Full-text verification limitation:** source metadata in §12 was verified for the Phase 2.3.5 audit, but complete source texts were not independently read for all entries; direct-support clauses marked as unverified or source-clause-limited remain subject to primary-text verification in Family Documents and future `EVD` records.

### 10.2 Concepts by family

**Source-role labels:** canonical roles are `direct:` direct scientific/definitional support; `context:` contextual/background/terminology/application context; `model:` model applicability/algorithm/limitation reference; `pending:` no adequate registered source — evidence/research assessment required. Every row uses only these four labels (one or more per source as genuinely justified). An `Established` row has at least one `direct` source; rows without direct support carry a research-pending or provisional status. Structural path architecture classes, cross-cutting properties and application contexts are listed separately in §10.5 and are not counted here as physical/domain concepts.

#### Family 01 — Fundamentals, terrestrial and built environment (planned `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`) — 30 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-FREE-SPACE` | Free-space propagation | MODE | Ideal homogeneous dielectric medium baseline; ITU-P.310-11 B1; not LOS. | direct: ITU-P.310-11 (B1); model: ITU-P.525-5 | Established |
| `CON-LINE-OF-SIGHT` | Line-of-sight propagation (LOS) | GEOM | Direct-ray clearance condition where diffraction is negligible; ITU-P.310-11 B2. | direct: ITU-P.310-11 (B2); context: ITU-P.530-19 | Established |
| `CON-FRESNEL-ZONE` | Fresnel zones | GEOM | Ellipsoidal volumes around direct ray; clearance/interference geometry. | direct: ITU-P.526-16, ITU-P.530-19 (Fresnel-zone clearance/geometry); context: ITU-P.1058-2 | Established; geometry concept |
| `CON-RADIO-HORIZON` | Radio horizon | GEOM | Locus where direct rays from a point source are tangent to Earth; differs from geometric horizon because of atmospheric refraction (ITU-P.310-11 B3). Separate from `CON-EARTH-CURVATURE` and `CON-EFFECTIVE-EARTH-RADIUS`. | direct: ITU-P.310-11 (B3); context: ITU-P.834-9 | Established |
| `CON-EARTH-CURVATURE` | Earth curvature / Earth bulge geometry | GEOM | Geometric curvature of Earth relevant to terrestrial path profiles, clearance, horizon and diffraction geometry. | direct: ITU-P.526-16, ITU-P.530-19 (path-geometry Earth curvature); context: ITU-P.310-11 | Established; geometry concept |
| `CON-EFFECTIVE-EARTH-RADIUS` | Effective Earth radius / effective Earth-radius factor k | GEOM | Radius of hypothetical spherical Earth without atmosphere giving straight-line paths with same heights/ground distances; ITU-P.310-11 C16/C17; standard-atmosphere k is a reference condition, not universal. | direct: ITU-P.310-11 (C16, C17); model: ITU-P.834-9 | Established; model-dependent |
| `CON-GROUND-WAVE` | Ground wave | MODE | Umbrella ground-wave propagation along/affected by finite-conductivity Earth (surface-wave/ground-reflected/diffracted components); ITU-P.368-10. | direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.832-4, ITU-P.684-8 | Established |
| `CON-SURFACE-WAVE` | Surface wave | MECH | Interface-guided ground-bound component; distinct from ground-reflected space wave. | direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.310-11 | Established |
| `CON-EARTH-IONOSPHERE-WAVEGUIDE` | Earth–ionosphere waveguide | MODE | VLF/LF guided propagation between conducting Earth and lower ionosphere; ITU-P.684-8. | direct: ITU-P.684-8; context: ITU-P.527-6, ITU-P.372-18 | Established; scope-limited |
| `CON-WAVEGUIDE-GUIDED-PROPAGATION` | Waveguide-guided propagation (VLF/LF) | MODE | Guided waveguide-mode propagation in Earth–ionosphere waveguide; ITU-P.684-8 model/context. | direct: ITU-P.684-8 (waveguide-mode propagation); model: ITU-P.684-8 (below ~150 kHz); context: ITU-P.310-11 | Established; scope-limited |
| `CON-WAVE-HOP-PROPAGATION` | Wave-hop propagation (LF/VLF) | MODE/GEOM | Wave-hop representation/geometry used in ITU-P.684-8 model below ~150 kHz (model range, not a physical boundary of wave-hop propagation). | direct: ITU-P.684-8 (wave-hop representation); model: ITU-P.684-8 (below ~150 kHz) | Established; scope-limited |
| `CON-REFLECTION` | Reflection (specular/rough) | MECH | Wave returns from boundary; smooth/specular vs rough/diffuse (ITU-P.310-11 B5–B7). | direct: ITU-P.310-11 (B5–B7); context: ITU-P.2146-0, ITU-P.530-19 | Established |
| `CON-DIFFRACTION` | Diffraction (knife-edge/rounded/Earth curvature) | MECH | Obstacle/edge/Earth-curvature diffraction; ITU-P.526-16. | direct: ITU-P.526-16; context: ITU-P.310-11, ITU-P.1812-8 | Established |
| `CON-SCATTERING` | Scattering (general physical mechanism) | MECH | General redistribution of wave energy by inhomogeneities/objects/surfaces; realized in specific modes. | direct: ITU-P.310-11 (C27, C30); model: ITU-P.617-6, ITU-P.452-18, ITU-P.2146-0 | Established; general mechanism |
| `CON-ABSORPTION` | Absorption (general physical mechanism) | MECH | Conversion of wave energy into other forms; distinct from attenuation/effects; hydrometeor scattering is separately `CON-HYDROMETEOR-SCATTERING`. | direct: ITU-P.531-16 (ionospheric absorption), ITU-P.676-13 (gaseous absorption); context: ITU-P.310-11 | Established; general mechanism |
| `CON-GROUND-ELECTRICAL-PROPERTIES` | Ground conductivity/permittivity | MED | Electrical characteristics of Earth surface; ITU-P.527-6; conductivity atlas ITU-P.832-4. | direct: ITU-P.527-6; model: ITU-P.832-4; context: ITU-P.368-10 | Established; local variability |
| `CON-TERRAIN` | Terrain / digital topography | MED | Topographic data, terrain/obstruction representation and propagation path profiles; direct sources ITU-P.1058-2/ITU-P.1511-3 provide topographic database/data guidance; obstruction/shadowing diffraction geometry is context/model (ITU-P.526-16/ITU-P.1812-8) and remains scope-limited. | direct: ITU-P.1058-2, ITU-P.1511-3 (topographic databases/data); model: ITU-P.1812-8; context: ITU-P.526-16 | Established; topographic-data scope; obstruction/shadowing context-limited |
| `CON-TERRAIN-ROUGHNESS` | Terrain irregularity | MED | Statistical terrain variation (ITU-P.310-11 B8); affects diffraction/clutter. | direct: ITU-P.310-11 (B8); context: ITU-P.526-16 | Established |
| `CON-NEAR-GROUND-PROPAGATION` | Near-ground propagation / height gain | ENV | Antenna-height/ground-proximity effects on ground wave, reflection, diffraction and Fresnel illumination; site-specific. Direct definition/physics source pending. | context: ITU-P.368-10, ITU-P.527-6, ITU-P.1812-8, ITU-P.2108-2; pending: direct height-gain/near-ground definition source required | Research-pending; `research_pending` (site-dependent; direct source required) |
| `CON-VEGETATION` | Vegetation | MED | Foliage/canopy environment; attenuation/scattering/depolarization context. | direct: ITU-P.833-10 (vegetation propagation medium); model: ITU-P.833-10; context: ITU-P.2108-2 | Established; empirical/site-dependent |
| `CON-VEGETATION-ATTENUATION` | Vegetation attenuation | EFF | Attenuation/fade/delay effects through vegetation; ITU-P.833-10. | direct: ITU-P.833-10 (attenuation in vegetation); model: ITU-P.833-10 | Established; scope-limited |
| `CON-BUILT-ENVIRONMENT` | Buildings, indoor and clutter environment | MED | Buildings/urban/indoor structures and clutter. | direct: ITU-P.2040-4 (building materials/structures); model: ITU-P.2109-2, ITU-P.2108-2, ITU-P.1238-13 | Established; empirical/site-dependent |
| `CON-BUILDING-ENTRY-LOSS` | Building entry loss | EFF | Statistical building entry loss; ITU-P.2109-2. | direct: ITU-P.2109-2 (building entry loss); model: ITU-P.2109-2 (80 MHz–100 GHz statistical method) | Established; not site-specific |
| `CON-CLUTTER-LOSS` | Clutter loss | EFF | Statistical clutter attenuation; ITU-P.2108-2. | direct: ITU-P.2108-2 (clutter loss); model: ITU-P.2108-2 (30 MHz–100 GHz statistical method) | Established; statistical |
| `CON-SEA-SURFACE` | Sea surface / maritime environment | MED | Wind/roughness-dependent sea-surface/maritime environment; direct model evidence is limited to sea-surface bistatic scattering/coherent reflection in ITU-P.2146-0 (≤100 GHz, wind 0.5–25 m/s, non-grazing); other sea-surface propagation characteristics deferred to Family 02. | direct: ITU-P.2146-0 (sea-surface bistatic scattering/coherent reflection); model: ITU-P.2146-0; context: ITU-P.1546-6, ITU-P.528-5 | Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent |
| `CON-SEA-SURFACE-BISTATIC-SCATTERING` | Sea-surface bistatic scattering | MECH | Coherent/diffuse sea-surface scattering/reflection; ITU-P.2146-0 (≤100 GHz, 0.5–25 m/s, not grazing). | direct: ITU-P.2146-0 (bistatic scattering); model: ITU-P.2146-0 (≤100 GHz, 0.5–25 m/s, not grazing); context: ITU-P.530-19 | Established; scope-limited |
| `CON-SITE-SHIELDING` | Site shielding / site shielding factor | ENV | Local obstruction/shielding of signals/interference; ITU-P.310-11 B10/B11. | direct: ITU-P.310-11 (B10, B11) | Established; site-specific |
| `CON-OBSTACLE-GAIN` | Obstacle gain | GEOM/EFF | Field enhancement by an isolated obstacle; ITU-P.310-11 B9. | direct: ITU-P.310-11 (B9) | Established; specific geometry |
| `CON-BEAM-SPREADING` | Beam spreading loss | EFF | Spreading loss due to vertical refractive-index variation; ITU-P.310-11 C15; ITU-P.341-7 loss component. | direct: ITU-P.310-11 (C15); context: ITU-P.341-7 | Established |
| `CON-ANTENNA-MEDIUM-COUPLING` | Gain degradation / antenna-to-medium coupling loss | EFF | Coupling loss in scatter/medium interaction; ITU-P.310-11 C33; ITU-P.341-7 loss component. | direct: ITU-P.310-11 (C33); context: ITU-P.341-7 | Established; medium-dependent |

#### Family 02 — Troposphere and atmosphere (planned `docs/catalog/02-troposphere-and-atmosphere.md`) — 24 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-ATMOSPHERE` | Neutral atmosphere (troposphere) | MED | Lower neutral atmosphere; weather/refractivity medium. | direct: ITU-P.310-11 (C1); context: WMO-No.8, ITU-P.453-14 | Established |
| `CON-RADIO-REFRACTIVITY` | Radio refractivity / modified refractivity | MED/ENV | Refractivity formula/profiles/maps; ITU-P.453-14; ITU-P.310-11 C4–C12. | direct: ITU-P.453-14 (refractivity formula/data), ITU-P.310-11 (C4–C12); model: ITU-P.453-14 (maps/profiles) | Established |
| `CON-ATMOSPHERIC-REFRACTION` | Atmospheric refraction | MECH | Ray bending by vertical refractive-index gradient; ITU-P.834-9; ITU-P.453-14. | direct: ITU-P.834-9 (tropospheric refraction); model: ITU-P.834-9 (ray bending); context: ITU-P.453-14, ITU-P.310-11 | Established |
| `CON-SUB-REFRACTION` | Sub-refraction | PHEN/ENV | Refractivity gradient less negative/positive vs standard; ITU-P.310-11 C13. | direct: ITU-P.310-11 (C13); context: ITU-P.834-9 | Established |
| `CON-SUPER-REFRACTION` | Super-refraction | PHEN/ENV | Refractivity gradient more negative vs standard; ITU-P.310-11 C14. | direct: ITU-P.310-11 (C14); context: ITU-P.834-9 | Established |
| `CON-TROPOSPHERIC-RADIO-DUCT` | Tropospheric radio-duct (ground-based/surface duct, elevated duct, evaporation-duct subtype) | MED | Quasi-horizontal stratification confining sufficiently high-frequency energy; ITU-P.310-11 C18–C21. Evaporation-duct subtype is modeled/studied via BABIN-1997 (marine inputs), not defined in ITU-P.310-11. | direct: ITU-P.310-11 (C18–C21); context: ITU-P.834-9, ITU-P.453-14; model: BABIN-1997 (evaporation-duct subtype) | Established; prediction-limited |
| `CON-TROPOSPHERIC-DUCTED` | Ducted tropospheric propagation (ducting) | MODE | Guided propagation inside a tropospheric radio-duct; ITU-P.310-11 C25. `contrasts_with` `CON-TRANS-HORIZON-PROPAGATION` because a duct has no radio horizon. | direct: ITU-P.310-11 (C25); context: ITU-P.617-6, ITU-P.834-9 | Established; forecast-limited |
| `CON-TROPOSPHERIC-LAYER-REFLECTION` | Tropospheric layer reflection | MODE/PHEN | Partial reflection from atmospheric/tropospheric layers; `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `realized_by` `CON-REFLECTION`. | direct: ITU-P.310-11 (C26); context: ITU-P.617-6 | Established; scope-limited |
| `CON-TRANS-HORIZON-PROPAGATION` | Trans-horizon propagation | MODE | Beyond-radio-horizon propagation via diffraction/scattering/layer reflection; excludes ducting (ITU-P.310-11 C26). Umbrella parent of `CON-TROPOSCATTER` and `CON-TROPOSPHERIC-LAYER-REFLECTION`. | direct: ITU-P.310-11 (C26); model: ITU-P.617-6 | Established |
| `CON-TROPOSCATTER` | Tropospheric-scatter propagation (troposcatter) | MODE | Forward scatter from refractive-index inhomogeneities; `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `realized_by` `CON-SCATTERING`. ITU-P.310-11 C27; ITU-P.617-6 model applicability. | direct: ITU-P.310-11 (C27); model: ITU-P.617-6 | Established; service-model limits |
| `CON-ATMOSPHERIC-TURBULENCE` | Atmospheric turbulence / refractive-index inhomogeneities | MED | Small-scale refractive-index fluctuations; scattering/scintillation driver. No direct definition/physics source registered in §12; context/model sources only; direct source research pending. | context: ITU-P.453-14, ITU-P.834-9, ITU-P.618-14; pending: direct definition/physics source for small-scale refractive-index turbulence required | Research-pending; `research_pending` (parameterization-limited; direct source required) |
| `CON-WATER-VAPOUR` | Water vapour / humidity | MED | Water-vapour density/columnar content; ITU-P.836-6; refractivity/attenuation context. | direct: ITU-P.836-6 (water-vapour density/column content); model: ITU-P.836-6 (maps); context: ITU-P.453-14, ITU-P.676-13 | Established |
| `CON-HYDROMETEORS` | Hydrometeors | MED | Water/ice particles (rain, fog, cloud, snow, hail); ITU-P.310-11 C28. | direct: ITU-P.310-11 (C28); context: WMO-CLOUD-ATLAS, ITU-P.837-8, ITU-P.840-9 | Established |
| `CON-RAIN` | Rain / precipitation rate / rain height | MED | Rain-rate and rain-height statistics and model inputs; ITU-P.837-8/P.838-3/P.839-4; drop-size distribution is not directly documented in the registered sources (Family 02 research). | direct: ITU-P.837-8 (precipitation characteristics); model: ITU-P.837-8, ITU-P.838-3, ITU-P.839-4; context: WMO-No.8 | Established; climatology-limited |
| `CON-CLOUD-FOG` | Cloud and fog liquid water | MED | Cloud/fog droplets; ITU-P.840-9; WMO-CLOUD-ATLAS context. | direct: ITU-P.840-9 (cloud/fog propagation medium); model: ITU-P.840-9; context: WMO-CLOUD-ATLAS | Established |
| `CON-SOLID-PRECIPITATION` | Solid/mixed-phase precipitation (snow, hail, graupel) | MED | Solid/mixed hydrometeor attenuation/scatter/depolarization; ITU-P.837-8/ITU-P.838-3/ITU-P.840-9 do not uniformly parameterize solid phases. Direct solid/mixed-phase parameterization source pending. | context: ITU-P.310-11 (C28 lists snow/hail); context: ITU-P.837-8, ITU-P.838-3, ITU-P.840-9 (model limitations); pending: direct solid/mixed-phase parameterization source required | Provisional; `research_pending` (solid/mixed-phase parameterization gap) |
| `CON-WEATHER-STATE` | Atmospheric/weather state variables | ENV | Temperature/pressure/humidity/wind/precipitation/cloud state; WMO observation context. | direct: WMO-No.8, WMO-CLOUD-ATLAS (meteorological variables/classification); model: ITU-P.835-7, ITU-P.836-6, ITU-P.837-8; context: ITU-P.453-14 | Established |
| `CON-HYDROMETEOR-SCATTERING` | Hydrometeor scattering | MECH | Scattering (redistribution of wave energy) by hydrometeors; ITU-P.310-11 C30 terminology. Absorption is separately `CON-ABSORPTION`; combined rain loss is `CON-RAIN-ATTENUATION`. Hydrometeors are the scattering medium; `CON-PRECIPITATION-SCATTER` is `realized_by` `CON-HYDROMETEOR-SCATTERING`. | direct: ITU-P.310-11 (C30); context: ITU-P.452-18, ITU-P.620-7 | Established; scope-limited |
| `CON-PRECIPITATION-SCATTER` | Precipitation-scatter propagation | MODE/PHEN | Umbrella precipitation-scatter concept caused by hydrometeors, mainly rain (ITU-P.310-11 C30); `realized_by` `CON-HYDROMETEOR-SCATTERING`; `CON-RAIN-SCATTER` `specializes` it; `contrasts_with` `CON-RAIN-ATTENUATION`. | direct: ITU-P.310-11 (C30); model: ITU-P.452-18, ITU-P.620-7 | Established; scope-limited |
| `CON-RAIN-SCATTER` | Rain scatter | PHEN/MODE | Rain/hydrometeor-volume forward/side/back scatter; `specializes` `CON-PRECIPITATION-SCATTER`; `realized_by` `CON-HYDROMETEOR-SCATTERING`; `occurs_in` `CON-RAIN`; `contrasts_with` `CON-RAIN-ATTENUATION`. | direct: ITU-P.310-11 (C30, precipitation-scatter terminology); model: ITU-P.452-18, ITU-P.620-7, ITU-P.837-8 (rain inputs) | Established phenomenon; amateur prediction limited |
| `CON-ATMOSPHERIC-GAS-ATTENUATION` | Atmospheric gas attenuation/effects | EFF | Oxygen/water-vapour attenuation, emission/noise temperature, phase/path effects; ITU-P.676-13 (1–1000 GHz; approximate 1–350 GHz). | direct: ITU-P.676-13 (gaseous attenuation/effects); model: ITU-P.676-13 (1–1000 GHz, approximate 1–350 GHz); context: ITU-P.835-7, ITU-P.836-6, ITU-P.618-14 | Established; scope-limited |
| `CON-CLOUD-FOG-ATTENUATION` | Cloud/fog attenuation | EFF | Cloud/fog attenuation (combined absorption/scattering loss); ITU-P.840-9 model applicability 1–200 GHz (model range, not a physical frequency boundary); climatology-limited. | direct: ITU-P.840-9 (cloud/fog attenuation); model: ITU-P.840-9 (1–200 GHz); context: ITU-P.618-14, ITU-P.1853-2 | Established; climatology-limited |
| `CON-RAIN-ATTENUATION` | Rain attenuation/fade | EFF | Combined absorption plus hydrometeor-scattering loss; rain-attenuation models/statistics. | direct: ITU-P.838-3 (specific rain attenuation); model: ITU-P.837-8, ITU-P.838-3, ITU-P.839-4, ITU-P.618-14, ITU-P.530-19, ITU-P.841-7, ITU-P.1853-2 | Established; service/scope-limited |
| `CON-TROPOSPHERIC-SCINTILLATION` | Tropospheric scintillation (atmospheric scintillation) | PHEN/EFF | Rapid amplitude/phase fluctuations from neutral-atmosphere refractive-index turbulence; ITU-P.310-11 C32; typical/model applicability context: SHF/EHF Earth-space low-elevation paths (not a physical frequency/elevation boundary); ITU-P.618-14/P.1853-2 model applicability. Frequency/elevation details deferred to Family 02. | direct: ITU-P.310-11 (C32); model: ITU-P.618-14, ITU-P.1853-2 | Established; prediction-limited |

#### Family 03 — Ionosphere (planned `docs/catalog/03-ionosphere.md`) — 45 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-IONOSPHERE` | Ionosphere (umbrella) | MED | Ionized upper atmosphere; parent of D/E/F/topside regions. | direct: Bilitza-2022 (peer-reviewed IRI description/ionospheric regions); model: IRI-2026; context: ITU-P.1239-4 | Established |
| `CON-D-REGION` | D region | MED | Lowest region (~50–90 km per NOAA-DRAP); absorption, VLF/LF waveguide; no regular HF reflection. D-region chemistry/modeling limitations apply. | direct: Bilitza-2022 (peer-reviewed IRI description/lower ionosphere); model: NOAA-DRAP, IRI-2026; context: ITU-P.684-8 | Established; D-region modeling limited |
| `CON-E-REGION` | E region | MED | Regular E layer, Es, auroral/electrojet irregularities; foE. | direct: ITU-P.1239-4 (reference characteristics), MATHEWS-1998 (E-region/Es review); model: IRI-2026 | Established |
| `CON-F1-REGION` | F1 region | MED | Daytime lower F layer/ledge; foF1. | direct: ITU-P.1239-4 (reference characteristics); model: IRI-2026 | Established |
| `CON-F2-REGION` | F2 region | MED | Main HF reflecting peak; foF2/hmF2; ESF/TEP/NVIS; high variability. | direct: ITU-P.1239-4 (reference characteristics), Bilitza-2022 (peer-reviewed IRI description); model: IRI-2026, ITU-P.1240-2, ITU-P.533-14 | Established; variability-limited |
| `CON-IONOSPHERE-TOPSIDE-PLASMASPHERE` | Ionosphere topside/plasmasphere | MED | Topside/plasmaspheric electron content; IRI altitude range extends to 30,000 km; TEC/GNSS context. | direct: Bilitza-2022 (peer-reviewed IRI topside description); model: IRI-2026, NOAA-GLOTEC | Established; scope-limited |
| `CON-GEOMAGNETIC-FIELD` | Geomagnetic field / dip latitude | ENV | Earth main field/IGRF-14; controls gyrofrequency, O/X modes, Faraday, aurora/TEP geometry. | direct: IGRF-14-PAPER (peer-reviewed IGRF-14 model description); model: IGRF-14-NCEI | Established; main field only |
| `CON-SOLAR-ACTIVITY` | Solar activity/solar cycle | ENV | Solar-activity indices used for long-term ionospheric prediction (sunspot/F10.7 indices per ITU-P.371-9); solar flares (EUV/X-ray), CMEs, SEPs and solar wind/IMF drivers (FRISSELL-2023 peer-reviewed review); NOAA operational X-ray/solar-wind products for their own measurement scope. | direct: FRISSELL-2023 (peer-reviewed review of flares/EUV/X-ray/CMEs/SEPs/solar-wind drivers), ITU-P.371-9 (solar-activity indices), NOAA-GOES-XRAY (X-ray flux product), NOAA-SOLAR-WIND (solar-wind/IMF observations); context: NOAA-SCALES; model: IRI-2026 | Established; forecast-limited |
| `CON-GEOMAGNETIC-ACTIVITY` | Geomagnetic activity and geomagnetic storms (environmental driver) | ENV | Geomagnetic activity indices and geomagnetic storm conditions: Kp and Dst activity indices, NOAA G-scale geomagnetic storm definitions, and geomagnetic storms driven by solar-wind/IMF coupling (FRISSELL-2023 peer-reviewed review); environmental driver/condition, not the ionospheric storm response. | direct: FRISSELL-2023 (peer-reviewed review of geomagnetic storms/solar-wind coupling), NOAA-KP (Kp index product), WDC-DST (Dst index product), NOAA-SCALES (G-scale storm definitions); context: IRI-2026 | Established; operational index definitions; short-term prediction-limited |
| `CON-IONOSPHERIC-REFRACTION` | Ionospheric refraction (“ionospheric reflection” traditional alias) | MECH | Refraction of radio waves in ionized medium due to electron-density gradients (and magneto-ionic effects); not limited to HF skywave return. `CON-SKYWAVE-SINGLE-HOP`/`CON-SKYWAVE-MULTI-HOP` and trans-ionospheric Earth-space paths use it; ITU-P.373-9 basic MUF by refraction alone; ITU-P.1240-2 simplified effective-mirror approximation; ITU-P.531-16 trans-ionospheric refraction. | direct: ITU-P.373-9, ITU-P.531-16 (ionospheric refraction); model: ITU-P.1240-2; context: ITU-P.533-14 | Established; simplified ray models limited |
| `CON-IONOSPHERIC-ABSORPTION` | Ionospheric absorption | MECH | D-region-dominated collisional absorption of HF/MF sky-wave signals; increases at lower frequencies and with D-region electron density and solar-zenith/day dependence; empirical HF/MF absorption methods and D-region model context. E/F-region absorption and detailed collision-frequency physics deferred to Family 03. | direct: FRISSELL-2023 (peer-reviewed review of D-region collisional absorption/HF fade), ITU-P.533-14, ITU-P.1147-4 (HF/MF absorption methods); model: NOAA-DRAP; context: NOAA-SCALES | Established; empirical D-region/HF-MF scope; prediction-limited |
| `CON-SKYWAVE-SINGLE-HOP` | Single-hop skywave | MODE | One ionospheric return via E/F; `realized_by` `CON-IONOSPHERIC-REFRACTION`. | direct: ITU-P.1240-2, ITU-P.533-14, ITU-P.1147-4 (sky-wave definitions/methods); model: ITU-P.533-14, ITU-P.1147-4 | Established; monthly-median limits |
| `CON-SKYWAVE-MULTI-HOP` | Multi-hop skywave | MODE | Multiple ionosphere-ground hops; long path; `realized_by` `CON-IONOSPHERIC-REFRACTION`. | direct: ITU-P.533-14, ITU-P.1147-4 (sky-wave methods); context: PONYATOV-2014; model: ITU-P.533-14, ITU-P.1147-4 | Established; scope-limited |
| `CON-HIGH-ANGLE-SKYWAVE` | High-angle skywave | GEOM | Near-vertical/high-elevation skywave geometry; `CON-NVIS` `specializes` it. | direct: WITVLIET-2017 (peer-reviewed NVIS/high-angle overview); model: ITU-P.533-14; context: ITU-P.1240-2 | Established |
| `CON-NVIS` | Near vertical incidence skywave (NVIS) | MODE | Operational high-angle skywave subtype (`specializes` `CON-HIGH-ANGLE-SKYWAVE`) for regional coverage; not a separate mechanism. | direct: WITVLIET-2017 (peer-reviewed NVIS overview); context: FRISSELL-2023; model: ITU-P.533-14 | Established; amateur-specific prediction limited |
| `CON-CHORDAL-HOP` | Chordal hop | MODE/GEOM | Successive ionospheric returns without ground reflection; ALBRECHT-1958/PONYATOV-2014 context; not separately parameterized in ITU-P.533-14. `contrasts_with` `CON-IONOSPHERIC-DUCTING`. | direct: ALBRECHT-1958, PONYATOV-2014 (chordal-hop theory/observations); context: ITU-P.533-14 (not separately parameterized) | Provisional; research-limited |
| `CON-IONOSPHERIC-DUCTING` | Ionospheric ducting | MED/MODE | Field-aligned plasma-duct guided propagation; research/limited; `contrasts_with` `CON-CHORDAL-HOP`; distinct from `CON-EARTH-IONOSPHERE-WAVEGUIDE`. | direct: TOMAN-1979 (peer-reviewed ionospheric-ducting review) | Provisional; research-limited |
| `CON-SHORT-PATH` | Short path geometry | GEOM | Great-circle short-way geometry. | direct: ITU-P.533-14, ITU-P.1240-2 (short-path geometry definitions) | Established |
| `CON-LONG-PATH` | Long path geometry | GEOM | Long-way great-circle geometry. | direct: ITU-P.533-14 (long-path geometry); context: PONYATOV-2014 (superlong/round-the-world observations) | Established |
| `CON-ROUND-THE-WORLD-PROPAGATION` | Round-the-world HF propagation | MODE/PHEN | Circumnavigating HF paths; sparse validation. | direct: PONYATOV-2014 (peer-reviewed observations/path features); context: ITU-P.533-14 | Scope-limited/research; sparse observations |
| `CON-GREYLINE` | Greyline propagation | PHEN/GEOM | Sunrise/sunset terminator enhancement; not a mechanism. | direct: LO-2022 (peer-reviewed 7 MHz greyline study); context: FRISSELL-2023, ITU-P.533-14 | Established phenomenon; prediction limited |
| `CON-SKIP-ZONE` | Skip distance/zone | GEOM | Region between ground wave and nearest skywave return; not a sharp boundary. | direct: ITU-P.533-14, ITU-P.1147-4 (sky-wave path geometry) | Established |
| `CON-SPORADIC-E` | Sporadic E (Es) | PHEN | Thin transient E-region ionization patches; **global occurrence not limited to ±60° geomagnetic latitude**. ITU-P.534-6 statistical field-strength method is restricted to ±60° geomagnetic latitude and warns that low-latitude Es must be distinguished from TEP. | direct: MATHEWS-1998; model: ITU-P.534-6; context: ITU-P.1239-4, IRI-2026, FRISSELL-2023 | Established phenomenon; day-to-day prediction limited |
| `CON-SPORADIC-E-HOP` | Sporadic-E hop/path | MODE | Oblique propagation from an Es layer/patch; `realized_by` `CON-IONOSPHERIC-REFRACTION` and/or `CON-SCATTERING` as applicable (partial reflection from thin layers follows the §2.3 terminology rule). | direct: ITU-P.534-6 (Es field-strength method), MATHEWS-1998 (Es physics review); model: ITU-P.534-6 | Established; scope-limited |
| `CON-TRANS-EQUATORIAL-PROPAGATION` | Trans-equatorial propagation (TEP) | PHEN | Long-distance VHF/HF propagation across geomagnetic equator; equatorial F-region irregularities/conjugate geometry; ITU-P.534-6 model distinguishes TEP from low-latitude Es. | direct: NIELSON-CROCHET-1974 (peer-reviewed TEP review); context: FRISSELL-2023, BHATTACHARYYA-2022; model: ITU-P.534-6 (distinguishes TEP from low-latitude Es) | Established phenomenon; prediction research |
| `CON-AURORA` | Aurora/auroral ionization | PHEN/ENV | Auroral-zone ionization and HF absorption associated with precipitating auroral electrons (high-latitude D-region context); optical aurora morphology and general magnetospheric particle acceleration are not established by the registered sources. | direct: GREENBERG-LABELLE-2002 (peer-reviewed auroral HF absorption measurement/modeling); model: NOAA-OVATION; context: FRISSELL-2023 (auroral-zone particle precipitation/TID context), NOAA-SCALES, ITU-P.533-14 | Established; auroral-zone ionization/absorption scope; broader aurora context limited |
| `CON-AURORAL-SCATTER` | Auroral scatter/propagation | MODE/PHEN | VHF/UHF forward/side scatter from auroral E-region field-aligned irregularities. No dedicated ITU-R prediction identified in 2026-12-22 review; no direct scatter source in §12. | context: NOAA-OVATION (driver context only); pending: direct scatter mechanism/prediction source required | Research-pending; `research_pending` (direct scatter source required) |
| `CON-AURORAL-ABSORPTION` | Auroral absorption | PHEN/EFF | HF absorption from auroral electron precipitation; single-receiver HF measurement/modeling context (Greenberg & LaBelle 2002); other observation methods and climatologies deferred to Family 03/observations. | direct: GREENBERG-LABELLE-2002 (peer-reviewed auroral HF absorption measurement/modeling); context: ITU-P.533-14, NOAA-SCALES | Established; local prediction limited |
| `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` | Sudden ionospheric disturbance (SID)/solar flare HF blackout | PHEN/EFF | Solar-flare EUV/X-ray enhancement causing rapid D-region ionization and collisional absorption (dayside HF blackout/SID); path-specific HF impact variable; LF/VLF phase effects and detailed mechanisms deferred to Family 03. | direct: FRISSELL-2023 (peer-reviewed review of flare EUV/X-ray D-region absorption/HF fade), NOAA-GOES-XRAY (flare X-ray flux product); model: NOAA-DRAP; context: NOAA-SCALES, ITU-P.533-14 | Established phenomenon; path-specific impact variable |
| `CON-POLAR-CAP-ABSORPTION` | Polar cap absorption (PCA) | PHEN/EFF | Polar-cap D-region absorption (PCA) associated with solar energetic proton events affecting the high-latitude ionosphere; NOAA GOES proton-flux and D-RAP polar-absorption products provide operational context. | direct: FRISSELL-2023 (peer-reviewed review of SEP-driven polar cap absorption), NOAA-GOES-PROTON (proton flux product); model: NOAA-DRAP; context: NOAA-SCALES | Established phenomenon; event prediction limited |
| `CON-IONOSPHERIC-STORM` | Ionospheric storms | PHEN/ENV | Positive/negative ionospheric response to geomagnetic activity; `driven_by` `CON-GEOMAGNETIC-ACTIVITY`; complex regional response. | direct: FRISSELL-2023 (peer-reviewed storm studies); model: IRI-2026; context: NOAA-SCALES, NOAA-KP, WDC-DST | Established; forecast-limited |
| `CON-TRAVELING-IONOSPHERIC-DISTURBANCE` | Traveling ionospheric disturbances (TID) | PHEN | Propagating ionospheric density perturbations; HF Doppler/TEC effects. | direct: FRISSELL-2023 (peer-reviewed TID remote-sensing review) | Established; prediction limited |
| `CON-EQUATORIAL-SPREAD-F` | Equatorial spread F (ESF) | PHEN | Post-sunset equatorial F-region irregularity/ionogram spread-F. | direct: BHATTACHARYYA-2022, PATIL-2023; context: IRI-2026 (spread-F occurrence maps) | Established; day-to-day variability open |
| `CON-EQUATORIAL-PLASMA-BUBBLE` | Equatorial plasma bubble (EPB) | PHEN/MED | Low-density field-aligned plasma depletions; scintillation driver. IRI spread-F occurrence is contextual proxy, not direct EPB observation/prediction. | direct: BHATTACHARYYA-2022, PATIL-2023; context: IRI-2026 (proxy/context only) | Established; prediction limited |
| `CON-FIELD-ALIGNED-IRREGULARITIES` | Field-aligned irregularities (FAI) | PHEN/MED | Electron-density irregularities along geomagnetic field; VHF/UHF scatter/scintillation. | direct: BHATTACHARYYA-2022, PATIL-2023, FRISSELL-2023 (peer-reviewed descriptions); context: ITU-P.531-16 | Established; parameterization limited |
| `CON-IONOSPHERIC-SCATTER` | Ionospheric scatter | MODE/PHEN | Umbrella ionospheric-scatter phenomenon/mode spanning HF–UHF and forward/side/back geometries, produced by scattering from ionospheric irregularities/common volumes; frequency and geometry are applicability attributes, not definitional boundaries. `CON-IONOSPHERIC-BACKSCATTER` and `CON-EQUATORIAL-HF-SCATTERING` each `specializes` it; shared parent classification does not imply identical physical conditions or prediction models. ITU-P.844-1/ITU-P.531-16 provide sharing/ionospheric context only; direct definitional/amateur evidence and prediction method pending. | context: ITU-P.844-1 (VHF/UHF sharing context), ITU-P.531-16 (ionospheric-effects context); pending: direct definitional/amateur evidence and prediction method required | Research-pending; `research_pending` (umbrella classification; direct source/validation required) |
| `CON-IONOSPHERIC-SCINTILLATION` | Ionospheric scintillation | PHEN/EFF | Rapid amplitude/phase/angle fluctuations from electron-density irregularities; GNSS/beacon observations. Frequency dependence is observation/model-context dependent: P.531-16 public scope describes ionospheric effects generally from 0.1 to 12 GHz or above critical frequency to tens of GHz, while its scintillation section notes effects may be observed occasionally up to 10 GHz and describes frequency dependence (e.g., S4 scaling in weak/moderate regimes); these are not physical frequency boundaries. Exact frequency/elevation/model-validity details deferred to Family 03. | direct: ITU-P.531-16 (ionospheric scintillation definition/effects; public excerpt verified, full text not reviewed); model: ITU-P.531-16, ITU-P.618-14; context: BHATTACHARYYA-2022, PATIL-2023 | Established; short-term prediction limited |
| `CON-EQUATORIAL-HF-SCATTERING` | Equatorial HF scattering | PHEN/MECH | HF scattering/time-frequency spread component in the equatorial region; `specializes` `CON-IONOSPHERIC-SCATTER` for equatorial HF paths; shared parent classification does not imply identical physical conditions or models. ITU-P.533-14 §10.3/Attachment 1 model component. | direct: ITU-P.533-14 (§10.3/Attachment 1, equatorial scattering component); model: ITU-P.533-14 | Established model component; scope-limited |
| `CON-IONOSPHERIC-BACKSCATTER` | Ionospheric backscatter | MODE/PHEN | Backscatter geometry variant `specializes` `CON-IONOSPHERIC-SCATTER`; return scatter toward transmitter from irregularities/structures. No direct source key in §12; radar/amateur observation claims require evidence record. | pending: no direct source key in §12 — research/evidence assessment required | Provisional; `research_pending` |
| `CON-MAGNETO-IONIC-PROPAGATION` | Magneto-ionic propagation | MECH | Characteristic O/X modes in magnetized plasma; ITU-P.531-16 context; ITU-P.310-11 polarization terms for depolarization. | direct: ITU-P.531-16 (ionospheric magneto-ionic effects); context: ITU-P.310-11 (polarization terms) | Established |
| `CON-FARADAY-ROTATION` | Faraday rotation | EFF | Polarization rotation proportional to TEC and geomagnetic field; ITU-P.531-16 §4.3; not a separate mechanism. | direct: ITU-P.531-16 (§4.3); context: IGRF-14-NCEI, ITU-P.618-14 | Established; TEC/model-limited |
| `CON-IONOSPHERIC-GROUP-DELAY` | Ionospheric group delay/phase advance/dispersion | EFF | TEC-dependent delay/phase/dispersion; ITU-P.531-16; GNSS/ranging. | direct: ITU-P.531-16 (TEC group delay/phase advance); model: ITU-P.531-16; context: NOAA-GLOTEC, IRI-2026 | Established |
| `CON-IONOSPHERIC-DOPPLER` | Ionospheric Doppler/frequency shift | EFF | Ionospheric/trans-ionospheric Doppler frequency shift associated with time-varying TEC/phase path and polarization/time-delay effects; `specializes` `CON-DOPPLER-SHIFT` (general frequency shift). Relative contributions of ionospheric change versus ray-path/satellite geometry require Family 03 verification; ionospheric spectral broadening is assessed under `CON-DOPPLER-SPREAD`, not as a subtype of the shift. | direct: ITU-P.531-16 (Doppler effects and TEC rate of change; public scope/excerpt verified, full clause unverified); context: FRISSELL-2023 (HF Doppler observations context) | Established; source-clause/attribution limitation |
| `CON-IONOSPHERIC-HORIZONTAL-GRADIENT` | Ionospheric horizontal gradients/tilts | ENV/MED | Horizontal ionospheric structure affecting ray paths/skip/storm/TEP response. ITU-P.533-14 notes equatorial evening instabilities; no direct gradient source in §12. | context: ITU-P.533-14 (equatorial evening instability note); pending: direct gradient/effects source required | Provisional; `research_pending` |
| `CON-LONG-DELAYED-ECHO` | Long-delayed echoes (LDE) | PHEN | Rare seconds-delayed echoes; proposed magnetospheric/ionospheric ducting/plasma mechanisms; contested. | direct: VIDMAR-CRAWFORD-1985 (peer-reviewed LDE observations/mechanism discussion); context: FRISSELL-2023 | Research/contested |

#### Family 04 — Transient and object-assisted paths (planned `docs/catalog/04-transient-and-object-assisted.md`) — 8 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-METEOR-SCATTER` | Meteor scatter | PHEN/MODE | Scattering/reflection from transient meteor trails; underdense/overdense regimes. | direct: SUGAR-1964 (peer-reviewed meteor-trail physics), ITU-P.843-1 (meteor-burst propagation); model: ITU-P.843-1; context: ARRL-WEAK-SIGNAL | Established phenomenon; prediction limited |
| `CON-METEOR-TRAIL` | Meteor trail (underdense/overdense) | MED | Ionized transient trail; line-density regimes. | direct: SUGAR-1964, ITU-P.843-1 (meteor-trail physics/regimes) | Established; trail physics limited |
| `CON-METEOROID-FLUX` | Meteoroid flux/radiant/showers | ENV | Sporadic/shower flux; ITU-P.843-1 month variation; spatial distribution incomplete; shower forecasts require external astronomical data not registered in §12. | model: ITU-P.843-1 (sporadic flux month variation/planning); pending: external astronomical shower data source not registered | Research-pending; scope-limited; `research_pending` for shower data |
| `CON-METEOR-FORWARD-SCATTER` | Meteor forward scatter | MODE | Bistatic scattering toward separated stations; amateur VHF/UHF. | direct: SUGAR-1964, ITU-P.843-1 (meteor-scatter geometry/physics); context: ARRL-WEAK-SIGNAL | Established; statistical prediction |
| `CON-METEOR-BACKSCATTER` | Meteor backscatter | MODE | Return toward transmitter/same site; radar-like geometry. | direct: SUGAR-1964, ITU-P.843-1 (meteor-scatter geometry/physics) | Established; amateur prediction limited |
| `CON-AIRCRAFT-SCATTER` | Aircraft scatter | PHEN/MODE | Operational VHF–SHF passive-object forward scatter using `CON-PATH-PASSIVE-OBJECT` subtype aircraft. Adjacent-service sources ITU-P.528-5/ITU-P.2041-1 are not direct support for ground-to-ground aircraft scatter; no dedicated ITU-R/peer-reviewed amateur predictor identified in 2026-12-22 review (scoped research finding, not universal fact). | context: ITU-P.528-5, ITU-P.2041-1 (adjacent services only); pending: direct aircraft-scatter evidence/validation | Research-pending; `research_pending` (operational/amateur-documented; direct source/validation required) |
| `CON-AIRCRAFT` | Aircraft as discrete passive object | MED | Aircraft physical shape/RCS/attitude/trajectory/Doppler as passive scatterer; ADS-B/tracking provenance; no direct source in §12. | pending: no direct source key in §12 — research/evidence assessment required | Research-pending; `research_pending` (direct RCS/object evidence required) |
| `CON-SCATTER-GEOMETRY` | Forward/side/backscatter geometry | GEOM | Geometry of common-volume/side/back scatter; applies to hydrometeor, ionospheric, meteor, auroral and sea-surface scattering. | context: ITU-P.2146-0, ITU-P.452-18, ITU-P.620-7, ITU-P.531-16; pending: direct general scatter-geometry definition source required | Research-pending; `research_pending` (direct geometry source required) |

#### Family 05 — Space and astronomical paths (planned `docs/catalog/05-space-and-astronomical-paths.md`) — 9 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-SATELLITE-RELAY-PATH` | Satellite relay path | PATH | Specialization of `CON-PATH-ACTIVE-RELAY` with satellite transponder; Earth-space segments, moving orbital geometry/Doppler, ephemeris provenance. Direct architecture definition source pending; segment propagation models only. | model: ITU-P.618-14, ITU-P.531-16, ITU-P.619-6; context: CELESTRAK-GP; pending: direct satellite-relay architecture definition source required | Research-pending; scope-limited; `research_pending` (segment models available; architecture source required) |
| `CON-DIRECT-EARTH-SPACE-PATH` | Direct Earth-space path | PATH | Specialization of `CON-PATH-DIRECT` with space endpoint; atmospheric/ionospheric effects. | direct: ITU-P.618-14, ITU-P.531-16 (Earth-space propagation); model: ITU-P.618-14, ITU-P.531-16 | Established; service-model scope |
| `CON-AIRBORNE-HAPS-PATH` | Airborne/HAPS path | PATH | Paths involving aircraft/balloons/UAV/stratospheric platforms; moving geometry; service models are not amateur-platform validation. | direct: ITU-P.528-5, ITU-P.2041-1, ITU-P.1409-4 (airborne/HAPS propagation); model: ITU-P.528-5, ITU-P.2041-1, ITU-P.1409-4 | Established; model scope-limited |
| `CON-EME` | Earth–Moon–Earth (EME/moonbounce) | PATH | Specialization of `CON-PATH-ASTRONOMICAL-BODY`: two Earth-space segments via Moon; lunar ephemeris/geometry, visibility and Doppler geometry are established by JPL Horizons ephemeris outputs; RF lunar reflection/scattering/path loss is NOT established by ephemeris and is tracked as research-pending under `CON-LUNAR-REFLECTION-SCATTERING`; segment models apply per segment context; ITU-P.2170-0 scope explicitly excludes EME; no dedicated ITU-R EME recommendation was identified in the 2026-12-22 ITU-R P-series review (scoped review finding, not a claim that no scientific EME model exists). | direct: NASA-JPL-HORIZONS (lunar ephemeris/geometry only); model: ITU-P.525-5, ITU-P.676-13, ITU-P.618-14, ITU-P.531-16 (segment context); context: ARRL-WEAK-SIGNAL (amateur EME context), ITU-P.2170-0 (scope exclusion only); pending: direct RF lunar reflection/scattering evidence required (see `CON-LUNAR-REFLECTION-SCATTERING`) | Established path geometry only (ephemeris); RF mechanism research_pending; prediction/validation limited |
| `CON-LUNAR-SURFACE-PROPAGATION` | Lunar-surface/near-lunar propagation | PATH/MODE | Provisional/future on/near lunar-surface links; ITU-P.2170-0 general scope 1 MHz–37 GHz; method limits: Parts A/B ILM 20–37 GHz, point-to-area/point-to-point assumptions, linear isotropic matched polarization, narrowbeam/circular outside scope; Part C regolith/rock 1–37 GHz; Part D unobstructed/no-reflection free-space/atmospheric. | direct: ITU-P.2170-0 (lunar-surface propagation scope/methods); model: ITU-P.2170-0 (Parts A/B 20–37 GHz, Part C 1–37 GHz, Part D) | Provisional/future; scope-limited |
| `CON-MOON` | Moon as astronomical body | MED/ENV | Moon as astronomical body: lunar distance, orbit, phase, libration/orientation and ephemeris geometry; lunar surface/regolith environment is a separate context (ITU-P.2170-0 Part C; `CON-LUNAR-REGOLITH`). | direct: NASA-JPL-HORIZONS (lunar orbit/position/ephemeris/geometry); context: ITU-P.2170-0 (lunar surface environment only, not EME) | Established; ephemeris/geometry scope |
| `CON-LUNAR-REFLECTION-SCATTERING` | Lunar reflection/scattering | MECH | Rough lunar-surface reflection/scattering governing EME; no direct quantitative/peer-reviewed lunar-scattering source in §12; ITU-P.2170-0 not applicable to EME. | context: ARRL-WEAK-SIGNAL (amateur EME context only); pending: direct quantitative lunar-scattering source required | Research-pending; `research_pending` (quantitative direct source required) |
| `CON-LUNAR-REGOLITH` | Lunar regolith/bedrock/exosphere medium | MED | Lunar surface electrical/structural medium; ITU-P.2170-0 Part C 1–37 GHz; rock density model absent. | direct: ITU-P.2170-0 (Part C regolith/rock electrical characteristics); model: ITU-P.2170-0 (Part C, rock density model absent) | Established; scope-limited |
| `CON-ORBITAL-OBJECTS` | Satellites/orbital objects | ENV/MED | Satellites/orbital objects and their GP element-set representations: satellite positions/velocities, TLE/GP/OMM element sets, ephemeris provenance/accuracy/age, format/catalog-number transitions; physical orbital dynamics beyond GP element sets is context. | direct: CELESTRAK-GP (satellite GP element sets/format/catalog transition); context: NASA-JPL-HORIZONS (ephemeris/geometry context) | Established; operational GP element-set scope; data-accuracy limited |

#### Family 06 — Effects, impairments and metrics (planned `docs/catalog/06-effects-impairments-and-metrics.md`) — 13 concepts

| ID | Preferred name (aliases) | Roles | Scope summary | Source keys and role | Knowledge status |
| --- | --- | --- | --- | --- | --- |
| `CON-BASIC-TRANSMISSION-LOSS` | Basic transmission loss | EFF | ITU-P.341-7 basic transmission loss/basic loss relative to free space (isotropic matched antennas, obstacles near antennas disregarded); channel-level outcome, distinct from transmission/system loss (`MET`). | direct: ITU-P.341-7; model: ITU-P.525-5 | Established definition |
| `CON-MULTIPATH` | Multipath propagation | EFF | Multiple rays/delays/angles/amplitudes/polarizations; ITU-P.310-11 C31 definition; ITU-P.1407-8 parameterization; ITU-P.530-19/ITU-P.533-14/ITU-P.1238-13 application models. | direct: ITU-P.310-11 (C31), ITU-P.1407-8 (multipath parameterization); model: ITU-P.530-19, ITU-P.533-14, ITU-P.1238-13 | Established |
| `CON-DOPPLER-SPREAD` | Doppler spread | EFF | Doppler spread — statistical dispersion/width of Doppler-shifted components in a received signal due to multipath/time-varying channel; distinct from net Doppler shift (`CON-DOPPLER-SHIFT`, `contrasts_with`). Ionospheric spectral broadening is assessed under this general effect with ionospheric context; `CON-IONOSPHERIC-DOPPLER` is a frequency-shift specialization of `CON-DOPPLER-SHIFT`, not of this spread concept. | direct: ITU-P.1407-8 (multipath Doppler-spread parameterization; public excerpt verified, full text not reviewed); context: ITU-P.531-16, ITU-P.533-14 | Established; attribution limits |
| `CON-DOPPLER-SHIFT` | Doppler shift / frequency offset (general) | EFF | Observed net frequency shift of a received signal relative to transmitted frequency caused by the physical Doppler effect (relative motion of endpoints/reflectors) and/or time-varying propagation path/medium; the physical Doppler effect is the underlying mechanism, while observed frequency offset is a channel effect. Contexts explicitly covered by registered sources: motion-induced Doppler-shifted multipath components (ITU-P.1407-8) and ionospheric/satellite Doppler effects (ITU-P.531-16); HF sky-wave bulk-motion shift context ITU-P.533-14. Distinct from statistical Doppler spread (`CON-DOPPLER-SPREAD`, `contrasts_with`); `CON-IONOSPHERIC-DOPPLER` `specializes` it. | direct: ITU-P.1407-8 (motion-induced Doppler-shifted multipath components; public excerpt verified, full text not reviewed), ITU-P.531-16 (ionospheric Doppler effects; public scope verified, full text not reviewed); context: ITU-P.533-14 (HF sky-wave bulk-motion frequency-shift context) | Established; channel-effect definition; source-context-limited |
| `CON-FADING-ENHANCEMENT` | Fading and enhancement | EFF | Slow/fast level variations, enhancement events, worst-month/risk; model applicability across sources. | direct: ITU-P.530-19, ITU-P.618-14 (fading/enhancement definitions/methods); model: ITU-P.530-19, ITU-P.618-14, ITU-P.2001-6, ITU-P.678-3, ITU-P.841-7, ITU-P.1853-2 | Established; local/climate limits |
| `CON-DEPOLARIZATION` | Depolarization / cross-polar discrimination | EFF | Polarization change from hydrometeors, Faraday/mode coupling, multipath; ITU-P.310-11 A4 definition; model context ITU-P.530-19/ITU-P.618-14/ITU-P.531-16; distinct from `MET-POLARIZATION-MISMATCH-LOSS`. | direct: ITU-P.310-11 (A4); model: ITU-P.530-19, ITU-P.618-14, ITU-P.531-16 | Established |
| `CON-NOISE` | Radio noise / received noise environment | EFF | External radio-noise environment — lightning sferics/atmospheric noise, galactic/cosmic noise, man-made noise, atmosphere/cloud/rain/Earth emission noise; ITU-P.372-18 statistical background; SNR context. Receiver-generated noise is a station/reception characteristic outside this propagation-channel concept (station context/MET boundary). | direct: ITU-P.372-18 (external radio-noise definitions/characteristics); model: ITU-P.372-18; context: ITU-P.533-14 | Established; external-noise scope; local variability |
| `CON-INTERFERENCE` | Interference | EFF | Unwanted signal from other transmitters/services/scatter; not propagation noise. | direct: ITU-P.452-18, ITU-P.619-6, ITU-P.620-7 (interference definitions/methods); model: ITU-P.452-18, ITU-P.619-6, ITU-P.620-7 | Established; service-specific limits |
| `CON-RADIO-NOISE-SOURCES` | Radio-noise sources | ENV | Representative (non-exhaustive) external radio-noise source classes: parent of lightning sferics, galactic/cosmic noise, man-made noise and solar radio bursts; `composed_of` those children (each child `part_of` this parent). Atmospheric gas/cloud/rain/Earth emission noise listed under `CON-NOISE` is not represented as a separate child here. | direct: ITU-P.372-18 (radio-noise source categories); context: WMO-No.8 (lightning detection context), NOAA-GOES-XRAY (solar radio-burst context) | Established; representative subset; local variability |
| `CON-LIGHTNING-SFERICS` | Lightning sferics / atmospheric noise | ENV | Lightning-generated VLF/LF/HF noise; `part_of` `CON-RADIO-NOISE-SOURCES`. | direct: ITU-P.372-18 (atmospheric noise/lightning sferics); context: WMO-No.8 (lightning detection context) | Established |
| `CON-GALACTIC-COSMIC-NOISE` | Galactic/cosmic radio noise | ENV | Galactic/cosmic background; `part_of` `CON-RADIO-NOISE-SOURCES`. | direct: ITU-P.372-18 (galactic/cosmic noise) | Established |
| `CON-MAN-MADE-NOISE` | Man-made radio noise | ENV | Electrical/electronic noise environment; `part_of` `CON-RADIO-NOISE-SOURCES`; highly local. | direct: ITU-P.372-18 (man-made noise) | Established; highly local |
| `CON-SOLAR-RADIO-BURST` | Solar radio burst interference | ENV | Flare-associated radio bursts interfering with receivers; `part_of` `CON-RADIO-NOISE-SOURCES`; distinct from `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` absorption. Direct solar radio-burst source pending; NOAA-GOES-XRAY is flare/context only. | context: NOAA-GOES-XRAY (solar flare/radio-burst context only); pending: direct solar radio-burst source required | Research-pending; `research_pending` (direct source required) |

### 10.3 Linked entity seed index (not `CON-*` concepts)

The following linked entity IDs are established in this catalog's model; detailed records belong to family 07/future evidence framework:

- **`SIG-*`:** `SIG-IONOGRAM`, `SIG-OBLIQUE-SOUNDING`, `SIG-BEACON-SPOTS`, `SIG-GNSS-TEC-SCINT`, `SIG-RIOMETER`, `SIG-MAGNETOMETER`, `SIG-GOES-XRAY`, `SIG-GOES-PROTON`, `SIG-L1-SOLAR-WIND-IMF`, `SIG-WEATHER-OBS`, `SIG-ORBIT-EPHEMERIS`, `SIG-METEOR-ECHO`, `SIG-EME-ECHO`, `SIG-LIGHTNING-SFERIC`, `SIG-AURORA-OPTICAL`, `SIG-FIELD-STRENGTH`.
- **`OBS-*` examples:** `OBS-IONOSONDE`, `OBS-GNSS-RECEIVER`, `OBS-RIOMETER`, `OBS-MAGNETOMETER`, `OBS-GOES`, `OBS-L1-SOLAR-WIND`, `OBS-SURFACE-WEATHER`, `OBS-RADIOSONDE`, `OBS-WEATHER-RADAR`, `OBS-ORBIT-EPHEMERIS`, `OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT`, `OBS-QSO-LOG`, `OBS-METEOR-RADAR`, `OBS-EME-ECHO`.
- **`MET-*` examples:** `MET-SNR`, `MET-CN`, `MET-SINAD`, `MET-BER`, `MET-RECEIVED-SIGNAL-LEVEL`, `MET-RSSI`, `MET-SMETER-READING`, `MET-RELIABILITY-AVAILABILITY`, `MET-SYSTEM-LOSS`, `MET-TRANSMISSION-LOSS`, `MET-FADE-MARGIN`, `MET-POLARIZATION-MISMATCH-LOSS`.
- **`MOD-*` / `EVD-*`:** created/described in family documents with source keys from §12; detailed validation governance belongs to `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (planned).

### 10.4 Proposed concept entry template for family documents

Each family concept entry should include, where supported:

- `concept_id` (`CON-*`), `id_status` (stable/provisional), preferred English name, aliases/abbreviations, prior working labels.
- Role set (`MECH`, `PHEN`, `MODE`, `GEOM`, `PATH`, `MED`, `ENV`, `EFF`) and typed relationships to related concepts/entities.
- Definition and physical explanation; explicit boundary/contrast with confusable concepts.
- **Frequency/band applicability separated explicitly:** (1) physical frequency applicability, (2) typical operating frequency ranges, (3) amateur allocations and band plans including regional/national differences (IARU regions/national regulators), and (4) model validity/applicability ranges and limitations. Never invent exact limits; do not treat a model's range as a physical boundary or vice versa.
- Geographic, geomagnetic and temporal conditions (latitudinal sectors, solar/geomagnetic/seasonal/diurnal); environmental conditions.
- Relevant media/env drivers (`MED`/`ENV` links).
- Typical observable signatures (`SIG`), observation methods/sources (`OBS`) with provenance category and processing lineage.
- Detection possibilities (`CAP-DETECTION`) with method/version/false-positive caveats.
- Prediction methods/models (`MOD`), scope, inputs, assumptions, limitations, and service-vs-amateur suitability statements.
- Capability assessment cells for `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION`, using `EVIDENCE-NOT-ASSESSED` where not reviewed.
- Scientific evidence/references using canonical §12 source keys labelled by one or more of the four roles (`direct`, `context`, `model`, `pending`) and a knowledge status consistent with §10.1 (`Established` requires at least one `direct` source; otherwise use `research_pending`/provisional status); reviewer/date, limitations and open questions.
- Educational explanation opportunities, visualizations and common misconceptions (distinguishing teaching simplifications from live predictions).
- Implementation/provider/runtime fields remain separate and are not inferred from scientific capability.

---

### 10.5 Structural entries: path architecture classes, properties and application contexts

These entries retain stable `CON-*` identifiers as explicitly documented structural exceptions. They are **not** physical/domain propagation concepts and do not count toward the 129 concepts in §10.2. Their definitions are taxonomy/architecture constructs; scientific citations are not required by §13.2, although contextual sources may be listed where relevant.

| ID | Category | Roles/use | Definition/relationship | Justification/source requirement | Status |
| --- | --- | --- | --- | --- | --- |
| `CON-PATH-DIRECT` | Path architecture class | PATH | One propagation path between endpoints with no discrete intermediate actor, passive object, distributed scattering volume or astronomical body; medium interactions are modes/mechanisms along that path. | Structural taxonomy definition (§6, §3.1); no scientific citation required. | Established structural entry |
| `CON-PATH-MULTI-SEGMENT` | Path architecture class | PATH | Structural parent for ≥2 ordered segments; specialized by active relay, passive object, volume scatter or astronomical-body patterns. | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-PATH-ACTIVE-RELAY` | Path architecture class | PATH | Multi-segment path through an actor that actively receives and retransmits/processes (amplification/frequency translation/regeneration). | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-PATH-PASSIVE-OBJECT` | Path architecture class | PATH | Multi-segment path through an identifiable discrete passive object redirecting/scattering energy without active processing; excludes terrain/buildings/ground/sea and astronomical bodies. | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-PATH-VOLUME-SCATTER` | Path architecture class | PATH | Multi-segment path through a distributed scattering/reflection volume/region. | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-PATH-ASTRONOMICAL-BODY` | Path architecture class | PATH | Multi-segment path via a natural astronomical body as passive reflector/scatterer with ephemeris/time-dependent geometry. | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-PATH-MIXED-HYBRID` | Path architecture class / composition pattern | PATH | Composition flag/pattern combining architectures/modes/bands/mechanisms; retain component records. | Structural taxonomy definition; no scientific citation required. | Established structural entry |
| `CON-MOVING-ENDPOINT` | Cross-cutting path property | ENV/GEOM property | Moving endpoints/time-dependent geometry applies to all path architectures; represented as scenario property, not an architecture class. | Structural property definition (§6.3); no scientific citation required. | Established structural property |
| `CON-ORBITAL-GEOMETRY` | Cross-cutting path property | GEOM property | Orbital/moving-path pass geometry, visibility, Doppler and moving endpoints/intermediate actors; ephemeris-dependent property, not an architecture class. | Structural property definition (§6.3); context: CELESTRAK-GP, NASA-JPL-HORIZONS for geometry inputs. | Established structural property |
| `CON-METEOR-BURST-COMMUNICATION` | Application/service context (explicit structural exception) | Application/service pattern | Store-and-forward/burst communication using meteor-trail propagation; not a propagation mechanism, mode or path architecture. | Structural application-context entry; context: ITU-P.843-1. | Established application context |

## 11. Scientific uncertainties and open issues

Preserve these unresolved issues explicitly; do not force closure in family documents:

1. **Ionospheric ducting vs chordal-hop boundary** (`CON-IONOSPHERIC-DUCTING`, `CON-CHORDAL-HOP`): terminology/boundaries and operational relevance research-limited; provisional IDs; no operational amateur prediction claim.
2. **TEP** (`CON-TRANS-EQUATORIAL-PROPAGATION`): documented phenomenon, but mechanisms (equatorial F-region irregularities/plasma bubbles, refraction/scattering, conjugate geometry) and day-to-day predictability remain open; no dedicated ITU-R amateur TEP predictor was identified in the 2026-12-22 ITU-R P-series review (scoped review finding, not a claim that no scientific TEP model exists).
3. **Sporadic E** (`CON-SPORADIC-E`): P.534-6 restricted to ±60° geomagnetic latitude and warns low-latitude Es vs TEP; mechanisms still researched (Mathews 1998); day-to-day variability remains.
4. **Equatorial spread F/plasma bubbles and ionospheric scintillation**: Bhattacharyya (2022) and Patil et al. (2023) emphasize unresolved day-to-day variability; P.531/P.618 statistical methods scope-limited; short-term forecasting limited.
5. **Tropospheric duct/layer-reflection prediction**: P.310-11 definitions and P.834-9/P.453-14/P.617-6 methods exist; local duct occurrence/intensity depends on vertical atmospheric profiles/mesoscale weather; Babin et al. (1997) evaporation-duct model requires marine inputs; scope-limited.
6. **Solid/mixed-phase precipitation** (`CON-SOLID-PRECIPITATION`): snow/hail/graupel attenuation/scatter/depolarization not uniformly parameterized by P.837/P.838/P.839/P.840; research gap SHF/EHF.
7. **Aircraft scatter** (`CON-AIRCRAFT-SCATTER`): complex-object scattering/RCS/forward-scatter enhancement physically plausible and amateur-documented; no dedicated ITU-R/peer-reviewed broadly validated amateur prediction model was identified in the 2026-12-22 review of the catalog source register (scoped review finding, not an exhaustive literature review or a claim that no scientific model exists); P.528-5/P.2041-1 are adjacent services; RCS/attitude/tracking uncertainty dominates.
8. **EME lunar scattering and P.2170-0 scope**: no dedicated ITU-R EME recommendation was identified in the 2026-12-22 ITU-R P-series review (scoped review finding, not a claim that no scientific EME model exists); P.2170-0 covers lunar-surface/near-lunar links with method-specific limits (Parts A/B 20–37 GHz; linear isotropic matched polarization assumptions; narrowbeam/circular outside scope; Part C regolith 1–37 GHz; Part D unobstructed/no-reflection free-space/atmospheric), not EME. Lunar ephemeris/geometry (JPL Horizons) is distinct from RF lunar reflection/scattering; the latter remains research-pending (`CON-LUNAR-REFLECTION-SCATTERING`). Lunar roughness/regolith scattering, libration/Doppler/polarization remain empirical/validation-limited.
9. **Meteor flux/trail modeling**: P.843-1 notes incomplete spatial flux information; shower forecasts need external astronomical data; modern digital decoder detection efficiency differs from older planning assumptions.
10. **Long-delayed echoes**: rare/contested mechanisms (Vidmar & Crawford 1985); research-only; no operational prediction method identified in the catalog review.
11. **Multi-segment/mixed-path composition**: no unified end-to-end model was identified in the catalog review; segment correlations, relay behavior, interference and evidence scoping remain open.
12. **Observation category 5 bias/processing**: WSPR/RBN/PSK Reporter/operator reports useful but biased by activity, mode, band, receiver/software/algorithm/version, geography and internet infrastructure; decoder/software versions affect longitudinal comparisons; absence of spots ≠ absence of propagation.
13. **Metric boundaries**: SNR/C/N/SINAD/BER/received level/availability depend on bandwidth, measurement point, modulation/coding, receiver/thresholds; RSSI/S-meter non-calibrated receiver-dependent; RST subjective; no universal propagation score.
14. **Service-model suitability**: ITU-R P.533/P.1147/P.530/P.617/P.618/P.1546/P.1812/P.2001/P.452/P.619/P.620 are service-oriented; amateur low-power/small-antenna/portable use requires separate evidence; never assume validation for amateur operations.
15. **NOAA solar-wind operational continuity/provenance**: SOLAR-1 primary, ACE backup until IMAP I-ALiRT has 24/7 coverage; DSCOVR real-time ingest/processing stopped June 2026; historical DSCOVR archive distinct; primary-source/quality-flag changes require provenance tracking.
16. **D-region/ionosphere topside modeling**: IRI lower boundary/altitude limits, D-region chemistry/absorption empirical, topside/plasmasphere contribution to TEC; scope-limited.
17. **Open terminology/uncertain concepts**: ground wave vs surface wave; ionospheric refraction vs traditional reflection; tropospheric ducting/radio-duct vs ionospheric ducting vs chordal hop; atmospheric vs ionospheric scintillation; Doppler shift vs Doppler spread; rain scatter vs attenuation; aircraft scatter vs complex scattering; EME vs lunar-surface propagation; free-space vs LOS; model output vs observation vs derived metric.
18. **Precipitation static and receiver charging — boundary/research note (Phase 2.2.1):** electrostatic charging and discharge effects on antennas/receivers are reception/site impairments, not core propagation mechanisms. They remain outside the core propagation taxonomy; include only under reception/site context if user research and evidence justify it.
19. **High-power ionospheric modification — boundary/research note (Phase 2.2.1):** deliberate artificial modification of the ionosphere/radio-wave channel (e.g., high-power HF heating) is not an ordinary amateur propagation path. ITU-R P.532-1 (03/1992, in force) provides historical/contextual treatment of ionospheric effects and operational considerations; it remains outside the core taxonomy unless new evidence justifies a different classification.

---

## 12. Source and version register

All URLs/DOIs accessed or verified 2026-12-22 unless noted. ITU-R pages list current in-force versions and superseded history. **Status note:** “in force” for ITU-R means in force as an ITU-R Recommendation as of verification date; it does **not** establish validation or suitability for amateur operating predictions. Source keys are catalog bibliography identifiers; full `MOD-*` records reference them.

### 12.1 ITU-R Recommendations — definitions, terrestrial/ground and built environment

| Source key | Title, version/date, status | Supports | Applicability limits | URL |
| --- | --- | --- | --- | --- |
| ITU-P.310-11 | *Definitions of terms relating to propagation in non-ionized media*, P.310-11 (09/2025), in force | Non-ionized-media terminology: free-space/LOS/radio horizon, refraction regimes, ducts/ducting, trans-horizon, tropospheric scatter, hydrometeors, precipitation scatter, multipath, scintillation, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source | https://www.itu.int/rec/R-REC-P.310/en |
| ITU-P.341-7 | *The concept of transmission loss for radio links*, P.341-7 (08/2019), in force | Free-space basic/basic/transmission/system loss definitions, loss components | Link-budget terminology; not a propagation model | https://www.itu.int/rec/R-REC-P.341/en |
| ITU-P.373-9 | *Definitions of maximum and minimum transmission frequencies*, P.373-9 (09/2013), in force | Basic/operational MUF, LUF, OWF/FOT, HPF definitions | Definitions; not prediction | https://www.itu.int/rec/R-REC-P.373/en |
| ITU-P.525-5 | *Calculation of free-space attenuation*, P.525-5 (11/2024), in force | Free-space attenuation | Free-space only; no atmosphere/obstacles | https://www.itu.int/rec/R-REC-P.525/en |
| ITU-P.526-16 | *Propagation by diffraction*, P.526-16 (11/2025), in force | Diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed | https://www.itu.int/rec/R-REC-P.526/en |
| ITU-P.368-10 | *Ground-wave propagation prediction method for frequencies between 10 kHz and 30 MHz*, P.368-10 (08/2022), in force | Ground-wave field strength/dependence on ground characteristics | <30 MHz; ground-wave method; local ground data matter | https://www.itu.int/rec/R-REC-P.368/en |
| ITU-P.684-8 | *Prediction of field strength at frequencies below about 150 kHz*, P.684-8 (08/2022), in force | Waveguide and wave-hop methods below ~150 kHz | Low-frequency waveguide/wave-hop; D-region/ground conductivity | https://www.itu.int/rec/R-REC-P.684/en |
| ITU-P.527-6 | *Electrical characteristics of the surface of the Earth*, P.527-6 (09/2021), in force | Complex permittivity/conductivity of water, sea, ice, soil, vegetation up to 1000 GHz; below-30 MHz attachment | Ground electrical properties; local heterogeneity unresolved | https://www.itu.int/rec/R-REC-P.527/en |
| ITU-P.832-4 | *World Atlas of Ground Conductivities*, P.832-4 (07/2015), in force | Global ground-conductivity maps for P.368 | Coarse atlas; local/geological variation | https://www.itu.int/rec/R-REC-P.832/en |
| ITU-P.1058-2 | *Digital topographic databases for propagation studies*, P.1058-2 (10/1999), in force | Topographic database characteristics | Older data-format guidance; resolution/accuracy limits | https://www.itu.int/rec/R-REC-P.1058/en |
| ITU-P.1511-3 | *Topography for Earth-space propagation modelling*, P.1511-3 (08/2024), in force | Global topographic/geographic data for Earth-space paths | Earth-space topography; not clutter/vegetation | https://www.itu.int/rec/R-REC-P.1511/en |
| ITU-P.833-10 | *Attenuation in vegetation*, P.833-10 (09/2021), in force | Vegetation attenuation models, fade dynamics, delay spread data | Site/species/season/weather dependent | https://www.itu.int/rec/R-REC-P.833/en |
| ITU-P.2040-4 | *Effects of building materials and structures on radiowave propagation in the range of 1 MHz to 450 GHz*, P.2040-4 (09/2025), in force | Building material/structure effects | Material data/model uncertainty; not full building stock | https://www.itu.int/rec/R-REC-P.2040/en |
| ITU-P.2109-2 | *Prediction of building entry loss*, P.2109-2 (08/2023), in force | Building entry loss 80 MHz–100 GHz, 0<P<1; not site-specific | Sharing/compatibility-oriented statistical method | https://www.itu.int/rec/R-REC-P.2109/en |
| ITU-P.2108-2 | *Prediction of clutter loss*, P.2108-2 (11/2026), in force | Clutter loss 30 MHz–100 GHz | Statistical; local clutter data better | https://www.itu.int/rec/R-REC-P.2108/en |
| ITU-P.1238-13 | *Propagation data and prediction methods for the planning of indoor radiocommunication systems and radio local area networks in the frequency range from 300 MHz to 450 GHz*, P.1238-13 (09/2025), in force | Indoor loss, delay spread, polarization, siting, movement, materials | Indoor/RLAN scope; not outdoor long paths | https://www.itu.int/rec/R-REC-P.1238/en |
| ITU-P.1546-6 | *Method for point-to-area predictions for terrestrial services in the frequency range 30 MHz to 4 000 MHz*, P.1546-6 (08/2019), in force | Empirical field-strength curves 30 MHz–4 GHz, up to 1000 km, heights <3000 m | Point-to-area broadcast/land-mobile emphasis; not air-ground/space-Earth; terrain/clutter corrections | https://www.itu.int/rec/R-REC-P.1546/en |
| ITU-P.1812-8 | *A path-specific propagation prediction method for point-to-area terrestrial services in the frequency range 30 MHz to 6 GHz*, P.1812-8 (09/2025), in force | Terrain-specific 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges | Not air-ground or space-Earth; terrestrial service assumptions | https://www.itu.int/rec/R-REC-P.1812/en |
| ITU-P.2001-6 | *A general purpose wide-range terrestrial propagation model in the frequency range 30 MHz to 50 GHz*, P.2001-6 (09/2025), in force | Wide-range terrestrial basic transmission loss, 0–100% time, 3–≥1000 km | General terrestrial model; not guaranteed amateur link predictor | https://www.itu.int/rec/R-REC-P.2001/en |
| ITU-P.528-5 | *A propagation prediction method for aeronautical mobile and radionavigation services using the VHF, UHF and SHF bands*, P.528-5 (09/2021), in force | Basic transmission loss 100 MHz–30 GHz for aeronautical services | Aeronautical model; not passive ground-ground aircraft scatter | https://www.itu.int/rec/R-REC-P.528/en |
| ITU-P.2041-1 | *Prediction of path attenuation on links between an airborne platform and Space and between an airborne platform and the surface of the Earth*, P.2041-1 (09/2026), in force | Airborne-space/airborne-surface link attenuation | Airborne platform links; not ground-ground aircraft scatter | https://www.itu.int/rec/R-REC-P.2041/en |
| ITU-P.1409-4 | *Propagation data and prediction methods for systems using high altitude platform stations and other elevated stations in the stratosphere at frequencies greater than about 700 MHz*, P.1409-4 (09/2025), in force | HAPS/stratospheric propagation/interference | HAPS/stratospheric; not generic amateur aircraft scatter | https://www.itu.int/rec/R-REC-P.1409/en |
| ITU-P.452-18 | *Prediction procedure for the evaluation of interference between stations on the surface of the Earth at frequencies above about 100 MHz*, P.452-18 (10/2023), in force | Interference prediction incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast | https://www.itu.int/rec/R-REC-P.452/en |
| ITU-P.619-6 | *Propagation data required for the evaluation of interference between stations in space and those on the surface of the Earth*, P.619-6 (09/2025), in force | Space-surface interference losses 100 MHz–100 GHz, 0.001–50% time | Interference method; narrower validity for some mechanisms | https://www.itu.int/rec/R-REC-P.619/en |
| ITU-P.620-7 | *Propagation data required for the evaluation of coordination distances in the frequency range 100 MHz to 105 GHz*, P.620-7 (06/2017), in force | Coordination area, clear air and hydrometeor/rain scatter | Regulatory/coordination method | https://www.itu.int/rec/R-REC-P.620/en |

### 12.2 ITU-R Recommendations — troposphere, Earth-space, noise and statistics

| Source key | Title, version/date, status | Supports | Applicability limits | URL |
| --- | --- | --- | --- | --- |
| ITU-P.453-14 | *The radio refractive index: its formula and refractivity data*, P.453-14 (08/2019), in force | Refractivity formula, surface/vertical statistics, global maps | Statistical/climatological; local profiles/ducts need additional data | https://www.itu.int/rec/R-REC-P.453/en |
| ITU-P.834-9 | *Effects of tropospheric refraction on radiowave propagation*, P.834-9 (12/2017), in force | Ray bending, ducting layers, effective Earth radius, apparent elevation/boresight, path length | Large-scale refraction; not small-scale turbulence/duct prediction from NWP | https://www.itu.int/rec/R-REC-P.834/en |
| ITU-P.835-7 | *Reference atmospheres*, P.835-7 (08/2024), in force | Reference atmospheres for gaseous attenuation/related effects | Reference profiles, not local real-time weather | https://www.itu.int/rec/R-REC-P.835/en |
| ITU-P.836-6 | *Water vapour: surface density and total columnar content*, P.836-6 (12/2017), in force | Surface water-vapour density/columnar content maps/seasonal variation | Global statistical maps; local data preferred | https://www.itu.int/rec/R-REC-P.836/en |
| ITU-P.837-8 | *Characteristics of precipitation for propagation modelling*, P.837-8 (09/2025), in force | 1-min rainfall statistics; GPCC V2015 land and ERA-Interim water background; integration-time conversion | Climatological statistics; local extremes/variability | https://www.itu.int/rec/R-REC-P.837/en |
| ITU-P.838-3 | *Specific attenuation model for rain for use in prediction methods*, P.838-3 (03/2005), in force | Specific rain attenuation coefficients vs frequency/polarization/elevation | Requires rain rate/statistics; not scatter/geometry | https://www.itu.int/rec/R-REC-P.838/en |
| ITU-P.839-4 | *Rain height model for prediction methods*, P.839-4 (09/2013), in force | Rain-height model | Climatological; not storm-resolved | https://www.itu.int/rec/R-REC-P.839/en |
| ITU-P.840-9 | *Attenuation due to clouds and fog*, P.840-9 (08/2023), in force | Cloud/fog attenuation 1–200 GHz, instantaneous/statistical, log-normal for P.1853 | Requires cloud liquid water content; statistical/climatological | https://www.itu.int/rec/R-REC-P.840/en |
| ITU-P.676-13 | *Attenuation by atmospheric gases and related effects*, P.676-13 (08/2022), in force | Gaseous attenuation, phase nonlinearity, bending, excess path, noise temperature 1–1000 GHz; approximate 1–350 GHz | Requires pressure/temperature/water-vapour profiles or maps; spectroscopy/continuum uncertainty | https://www.itu.int/rec/R-REC-P.676/en |
| ITU-P.530-19 | *Propagation data and prediction methods required for the design of terrestrial line-of-sight systems*, P.530-19 (09/2025), in force | Terrestrial LOS design: multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | https://www.itu.int/rec/R-REC-P.530/en |
| ITU-P.617-6 | *Propagation prediction techniques and data required for the design of trans-horizon radio-relay systems*, P.617-6 (09/2025), in force | Trans-horizon radio-relay: tropospheric scatter, diffraction, ducting/layer reflection, anomalous propagation | Fixed trans-horizon design; climate/geometry assumptions | https://www.itu.int/rec/R-REC-P.617/en |
| ITU-P.618-14 | *Propagation data and prediction methods required for the design of Earth-space telecommunication systems*, P.618-14 (08/2023), in force | Earth-space attenuation/scintillation/ionospheric effects incl. gas, rain, cloud, XPD, Faraday, ionospheric scintillation | Earth-space network planning; validity varies by annex/phenomenon; service assumptions | https://www.itu.int/rec/R-REC-P.618/en |
| ITU-P.678-3 | *Characterization of the variability of propagation phenomena and estimation of the risk associated with propagation margin*, P.678-3 (07/2015), in force | Year-to-year/inter-annual rain/attenuation variability, risk parameters | Statistical risk; rainfall/attenuation focus | https://www.itu.int/rec/R-REC-P.678/en |
| ITU-P.581-3 | *The concept of “worst month”*, P.581-3 (08/2022), in force | Worst-month definitions | Statistical definition | https://www.itu.int/rec/R-REC-P.581/en |
| ITU-P.841-7 | *Conversion of annual statistics to worst-month statistics*, P.841-7 (08/2022), in force | Annual-to-worst-month conversion | Statistical model | https://www.itu.int/rec/R-REC-P.841/en |
| ITU-P.1057-7 | *Probability distributions relevant to radiowave propagation modelling*, P.1057-7 (08/2022), in force | Probability distributions for propagation modelling | Statistical reference; not a predictor | https://www.itu.int/rec/R-REC-P.1057/en |
| ITU-P.1853-2 | *Time series synthesis of tropospheric impairments*, P.1853-2 (08/2019), in force | Time-series synthesis gas/cloud/rain attenuation, scintillation; terrestrial rain-attenuation time series | Earth-space/terrestrial impairment synthesis; model-dependent | https://www.itu.int/rec/R-REC-P.1853/en |
| ITU-P.372-18 | *Radio noise*, P.372-18 (09/2026), in force | Background radio noise 0.1 Hz–100 GHz: lightning, atmospheric gases, clouds, rain, Earth, galaxy, man-made | Statistical background; local man-made noise variable; not receiver model | https://www.itu.int/rec/R-REC-P.372/en |
| ITU-P.311-20 | *Acquisition, presentation and analysis of data in studies of radio-wave propagation*, P.311-20 (09/2026), in force | Data acquisition/presentation/analysis guidance | Measurement/data methodology; not propagation model | https://www.itu.int/rec/R-REC-P.311/en |

### 12.3 ITU-R Recommendations — ionosphere, HF/MF and related

| Source key | Title, version/date, status | Supports | Applicability limits | URL |
| --- | --- | --- | --- | --- |
| ITU-P.533-14 | *Method for the prediction of the performance of HF circuits*, P.533-14 (08/2019), in force | HF available frequencies, signal levels, reliability, time/frequency spreads, absorption, auroral loss, noise, equatorial scattering attachment; ray analysis up to 7000 km, composite >9000 km | Monthly-median planning/climatology; equatorial evening instabilities not fully accounted; not real-time guarantee | https://www.itu.int/rec/R-REC-P.533/en |
| ITU-P.1147-4 | *Prediction of sky-wave field strength at frequencies between about 150 and 1 700 kHz*, P.1147-4 (08/2007), in force | MF/HF sky-wave prediction 150–1700 kHz, paths 50–12,000 km | Broadcast/interference planning; old but in force; ground-conductivity sensitivity | https://www.itu.int/rec/R-REC-P.1147/en |
| ITU-P.534-6 | *Method for calculating sporadic-E field strength*, P.534-6 (09/2021), in force | Statistical Es field strength via midpoint foEs, VHF and possibly higher HF, up to 4000 km, geomagnetic ±60° | Restricted latitude; warns low-lat Es vs TEP; regular-layer propagation needs P.533; day-to-day variability | https://www.itu.int/rec/R-REC-P.534/en |
| ITU-P.1239-4 | *ITU-R reference ionospheric characteristics*, P.1239-4 (08/2023), in force | Monthly median ionospheric characteristics/maps and variability | Monthly medians; not real-time/TID/Es event-specific | https://www.itu.int/rec/R-REC-P.1239/en |
| ITU-P.1240-2 | *ITU-R methods of basic MUF, operational MUF and ray-path prediction*, P.1240-2 (07/2015), in force | Basic/operational MUF and ray-path methods | Uses reference ionospheric maps; monthly/planning basis | https://www.itu.int/rec/R-REC-P.1240/en |
| ITU-P.371-9 | *Choice of indices for long-term ionospheric predictions*, P.371-9 (08/2023), in force | Relations to compute long-term ionospheric indices | Long-term indices; not short-term prediction | https://www.itu.int/rec/R-REC-P.371/en |
| ITU-P.531-16 | *Ionospheric propagation data and prediction methods required for the design of satellite networks and systems*, P.531-16 (09/2025), in force | Faraday rotation, TEC group delay/phase advance, scintillation, refraction, Doppler; ionospheric effects 0.1–12 GHz or above critical to tens GHz; references GISM report P.2097 | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits | https://www.itu.int/rec/R-REC-P.531/en |
| ITU-P.844-1 | *Ionospheric factors affecting frequency sharing in the VHF and UHF bands (30 MHz-3 GHz)*, P.844-1 (08/1994), in force | Ionospheric factors/scintillation/scatter for VHF/UHF sharing | Older sharing-oriented recommendation; not comprehensive amateur predictor | https://www.itu.int/rec/R-REC-P.844/en |
| ITU-P.1148-1 | *Standardized procedure for comparing predicted and observed HF sky-wave signal intensities and the presentation of such comparisons*, P.1148-1 (05/1997), in force | Method for comparing HF predictions with observations 2–30 MHz | Validation/comparison procedure; needs suitable observation dataset | https://www.itu.int/rec/R-REC-P.1148/en |
| ITU-P.1407-8 | *Multipath propagation and parameterization of its characteristics*, P.1407-8 (09/2021), in force | Multipath nature, statistical parameters, correlation examples; publicly verified excerpt documents multipath signal components subject to motion-induced Doppler shifts from moving terminals/reflecting objects, delay-Doppler characterization and Doppler-frequency/Doppler-spread parameterization (public excerpt only; full text not independently reviewed) | Parameterization; not path-specific predictor for every scenario; Doppler/delay-Doppler support verified only from public excerpt pending full-text review | https://www.itu.int/rec/R-REC-P.1407/en |
| ITU-P.843-1 | *Communication by meteor-burst propagation*, P.843-1 (08/1997), in force | Meteor-burst propagation, sporadic flux month variation, underdense/overdense trails, link method | Old fixed meteor-burst service method; spatial flux unquantified; not shower-specific/real-time | https://www.itu.int/rec/R-REC-P.843/en |
| ITU-P.2170-0 | *Methods and models for predicting lunar radio-wave propagation characteristics*, P.2170-0 (09/2025), in force | Lunar-surface/near-lunar point-to-area/point-to-point attenuation and related propagation characteristics; general scope 1 MHz–37 GHz, on/near lunar surface; **not EME** | Method limits: Parts A/B ILM 20–37 GHz, point-to-area/point-to-point assumptions (lossless linear isotropic antennas, matched polarization; narrowbeam/circular outside scope); Part C regolith/rock 1–37 GHz; Part D free-space/atmospheric for unobstructed/no-reflection paths; not lunar-reflection EME | https://www.itu.int/rec/R-REC-P.2170/en |
| ITU-P.2146-0 | *Sea surface bistatic scattering*, P.2146-0 (08/2022), in force | Bistatic scattering/coherent reflection coefficients for sea surface up to 100 GHz, wind 0.5–25 m/s | Excludes grazing incidence; sea-state/wind inputs; not full link model | https://www.itu.int/rec/R-REC-P.2146/en |
| ITU-P.532-1 | *Ionospheric effects and operational considerations associated with artificial modification of the ionosphere and the radio-wave channel*, P.532-1 (03/1992), in force | Historical/contextual treatment of artificial ionospheric modification and operational considerations | Boundary/research context only; not ordinary amateur propagation; not a validated amateur capability | https://www.itu.int/rec/R-REC-P.532/en |

### 12.4 Scientific institutions, models and observational networks

| Source key | Source/title/version/date/status | Supports | Applicability limits | URL/DOI |
| --- | --- | --- | --- | --- |
| IRI-2026 | International Reference Ionosphere, IRI-2026 official page (availability listed 2026-09-28; IRI-2020 also available), IRI/COSPAR-URSI | Empirical standard ionosphere: monthly averages of electron density/temperature/composition, TEC options, F1/spread-F/Es occurrence probabilities, storm effects; inputs F10.7, sunspot, IG, ap; electron density daytime 65–30,000 km, nighttime 80–30,000 km | Climatological/empirical; monthly averages, not event nowcast; top-side/plasmasphere/D-region limitations | https://irimodel.org/ |
| Bilitza-2022 | Bilitza, Pezzopane, Truhlik et al. (2022), “The International Reference Ionosphere Model: A Review and Description of an Ionospheric Benchmark,” *Reviews of Geophysics* 60, e2022RG000792 | Peer-reviewed description/benchmark of IRI; M(3000)F2 relation | Model review; not real-time service | https://doi.org/10.1029/2022RG000792 |
| Bilitza-2017 | Bilitza et al. (2017), “International Reference Ionosphere 2016: From ionospheric climate to real-time weather predictions,” *Space Weather* 15:418–429 | IRI-2016 model/definition context including M(3000)F2 = MUF(3000)/foF2 | Model/definition source; not operational amateur prediction | https://doi.org/10.1002/2016SW001593 |
| NOAA-DRAP | NOAA SWPC, *D Region Absorption Predictions (D-RAP)*, operational since 2009, Release 2; accessed 2026-12-22 | D-region absorption from GOES X-ray (1-min) and proton (5-min) flux; global 1 dB/polar 10 dB maps; 50–90 km D region; empirical relations | Operational empirical product; path/local uncertainty; not full HF circuit model; direct role limited to its own D-region absorption product scope, not physical mechanism or validation (§10.1/§13.2) | https://www.swpc.noaa.gov/products/d-region-absorption-predictions-d-rap |
| NOAA-GOES-XRAY | NOAA SWPC, *GOES X-ray Flux*, operational, accessed 2026-12-22 | Solar flare X-ray flux, flare event timing, HF sunlit-side blackout context; strong radio bursts interference note | Geostationary measurement; flare geo-effectiveness/path impact varies; direct role limited to its own X-ray flux/flare product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/goes-x-ray-flux |
| NOAA-GOES-PROTON | NOAA SWPC, *GOES Proton Flux*, operational, accessed 2026-12-22 | GOES 5-min averaged integral proton fluxes (≥10/≥50/≥100/≥500 MeV plotted; more thresholds in JSON); S-scale thresholds; polar D-region ionization context; proton event warnings/alerts/summaries | Geostationary measurement; not direct D-region/HF absorption; not L1 solar wind; direct role limited to its own proton-flux product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/goes-proton-flux |
| NOAA-SOLAR-WIND | NOAA SWPC, *Solar Wind*, operational, accessed 2026-12-22 | L1 upstream IMF/plasma/particle data; **current operational sources:** SOLAR-1 primary, ACE backup until IMAP I-ALiRT has 24/7 coverage; primary selection via “active” tag; possible interruptions; new display lacks legacy quality flags; NCEI archive. **Historical only:** DSCOVR (real-time ingest/processing stopped June 2026; historical archive must not be treated as current operational feed). | L1 upstream, not Earth-orbit/ionosphere; primary-source/quality caveats; historical vs current status explicit; direct role limited to its own solar-wind/IMF measurement scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/real-time-solar-wind |
| NOAA-SOLAR-WIND-CHANGES | NOAA SWPC, “Solar Wind Data and Display Changes,” published 2026-06-30 21:35 UTC | SOLAR-1 primary solar-wind source; ACE backup until IMAP I-ALiRT has 24/7 coverage; DSCOVR real-time ingest/processing stopped; legacy RTSW plot and DSCOVR tracking removed | Operational status notice; historical DSCOVR archive distinct from current real-time feeds | https://swpc.noaa.gov/news/solar-wind-data-and-display-changes |
| NOAA-ACE | NOAA SWPC, *ACE Real-Time Solar Wind*, operational; accessed 2026-12-22 | ACE at L1 ~1,500,000 km forward of Earth; up to ~1 h warning; real-time since 1998; MAG/EPAM/SWEPAM/SIS | Not Earth surface/ionosphere; current backup role; coverage/primary caveats | https://www.swpc.noaa.gov/products/ace-real-time-solar-wind |
| NOAA-KP | NOAA SWPC, *Planetary K-index*, operational; accessed 2026-12-22 | 3-hour estimated planetary Kp from 13 observatories 44–60° geomagnetic latitude; geomagnetic storm indicator | Planetary index, not local/path-specific; estimated real-time product; direct role limited to its own Kp index product scope (§10.1/§13.2) | https://www.swpc.noaa.gov/products/planetary-k-index |
| NOAA-SCALES | NOAA SWPC, *NOAA Space Weather Scales*, operational; accessed 2026-12-22 | G/S/R scales and qualitative impacts | Not path-specific propagation predictions; direct role limited to its own scale definitions (§10.1/§13.2) | https://www.swpc.noaa.gov/noaa-scales-explanation |
| NOAA-OVATION | NOAA SWPC, *Aurora — 30 Minute Forecast* (OVATION 2020), operational; accessed 2026-12-22 | 30–90 min aurora location/intensity forecast; auroral precipitation proxy | Visible aurora/particle model; not VHF/HF path model; Kp fallback no lead time | https://www.swpc.noaa.gov/products/aurora-30-minute-forecast |
| NOAA-GLOTEC | NOAA SWPC, *GloTEC*, data-assimilative model; accessed 2026-12-22 | Global 3D electron-density/TEC maps using GNSS sTEC, COSMIC-2 radio occultation, IRI-2016 background | Data-assimilative; trust highest near ingested observations; relaxes to IRI-2016 away from data | https://www.swpc.noaa.gov/products/glotec |
| IGRF-14-NCEI | IAGA/NOAA NCEI, *International Geomagnetic Reference Field (IGRF-14)*, adopted Nov 2024; page accessed 2026-12-22 | Main geomagnetic field coefficients/calculators; definitive 2020, 2025 field, predictive secular variation 2025–2030 | Main field only; external storm currents/crustal anomalies not represented; secular variation predictive | https://www.ncei.noaa.gov/products/international-geomagnetic-reference-field |
| IGRF-14-PAPER | Beggan, Kloss, Amblard et al. (2026), “International geomagnetic reference field: the fourteenth generation,” *Earth, Planets and Space* 78:127, published 2026-06-29 | IGRF-14 derivation/equations/coefficients/maps | Model paper; coefficients adopted Nov 2024 | https://doi.org/10.1186/s40623-025-02360-0 |
| WDC-DST | WDC for Geomagnetism, Kyoto, *Real-time (Quicklook) Dst index*, accessed 2026-12-22 | Quicklook Dst for monitoring/diagnostics/forecasting | Unverified raw data; use provisional/final for scientific analysis; direct role limited to its own Dst index product scope (§10.1/§13.2) | https://wdc.kugi.kyoto-u.ac.jp/dst_realtime/ |
| WMO-No.8 | WMO, *Guide to Instruments and Methods of Observation (WMO-No. 8)*, 2024 edition (latest version page updated 2026-12-14) | Meteorological observation standards, visibility/cloud/precipitation/upper-air/lightning detection/radar | Observation/metrology guidance; not radio propagation models | https://wmo.int/guide-instruments-and-methods-of-observation-wmo-no-8-0 |
| WMO-CLOUD-ATLAS | WMO, *International Cloud Atlas / Manual on the Observation of Clouds and Other Meteors (WMO-No. 407)*, 2017 edition; accessed 2026-12-22 | Cloud/fog/hydrometeor classification and definitions (fog: small water droplets reducing visibility) | Meteorological classification; not attenuation/radio model | https://cloudatlas.wmo.int/en/home.html |
| IARU-BAND-PLANS | IARU, *Band Plans* (global/R1/R2/R3; page updated 2022-09-21) | Amateur band-plan guidance and regional differences; national regulations take precedence | Operating guidance, not propagation model; consult national regulator | https://www.iaru.org/reference/band-plans/ |
| NASA-JPL-HORIZONS | NASA/JPL Solar System Dynamics, *JPL Horizons*, accessed 2026-12-22 | Solar System ephemerides (Moon, Sun, planets, spacecraft); geometry/time frames | Best-effort service; ephemeris/time-frame model applies; direct role limited to its own ephemeris/geometry outputs, not RF propagation mechanisms or validation (§10.1/§13.2) | https://ssd.jpl.nasa.gov/horizons/ |
| CELESTRAK-GP | CelesTrak, *Current GP Element Sets*, accessed 2026-12-22 | Satellite general perturbations (TLE/GP/OMM); format/catalog-number transition | Element accuracy/age limits; no covariance in legacy TLE; direct role limited to its own GP element-set/format/catalog-transition data, not orbital mechanics or physical validation (§10.1/§13.2) | https://celestrak.org/NORAD/elements/ |
| ARRL-WEAK-SIGNAL | ARRL, *Weak Signal — VHF-DX, Meteor Scatter, EME-Moonbounce*, updated 2024-02-06 | Amateur operational context for EME/meteor scatter/troposcatter | Amateur technical overview; not peer-reviewed validation | https://www.arrl.org/weak-signal-vhf-dx-meteor-scatter-eme-moonbounce |

### 12.5 Peer-reviewed and technical literature

| Source key | Citation/version/date/status | Supports | Applicability limits | DOI/URL |
| --- | --- | --- | --- | --- |
| FRISSELL-2023 | Frissell, Ackermann, Alexander et al. (2023), “Heliophysics and amateur radio: citizen science collaborations for atmospheric, ionospheric, and space physics research and operations,” *Frontiers in Astronomy and Space Sciences* 10:1184171, published 2023-11-16 | Amateur networks (RBN, WSPRNet, PSKReporter), ionospheric remote sensing, TIDs, Es, NVIS, greyline, TEP, flare/storm studies, LDEs, education/citizen science; peer-reviewed review content verified for solar-flare EUV/X-ray D-region absorption/HF fade, SEP/PCA high-latitude effects, geomagnetic storms/solar-wind coupling and D-region collisional absorption | Review/position paper; notes biases/needs; not a propagation model; secondary review, not primary measurement or model validation | https://doi.org/10.3389/fspas.2023.1184171 |
| LO-2022 | Lo, Rankov, Mitchell et al. (2022), “A Systematic Study of 7 MHz Greyline Propagation Using Amateur Radio Beacon Signals,” *Atmosphere* 13(8):1340, published 2022-08-22 | Empirical 7 MHz greyline study using amateur beacons | Specific frequency/network; not general greyline predictor | https://doi.org/10.3390/atmos13081340 |
| WITVLIET-2017 | Witvliet & Alsina-Pagès (2017), “Radio communication via Near Vertical Incidence Skywave propagation: an overview,” *Telecommunication Systems* 66:295–309 | NVIS overview/operational characteristics/antenna coupling | Review; not validated real-time NVIS predictor | https://doi.org/10.1007/s11235-017-0287-2 |
| MATHEWS-1998 | Mathews (1998), “Sporadic E: current views and recent progress,” *Journal of Atmospheric and Solar-Terrestrial Physics* 60(4):413–435 | Es morphology, wind-shear theory, open questions | Review; day-to-day/global prediction limited | https://doi.org/10.1016/S1364-6826(97)00043-6 |
| NIELSON-CROCHET-1974 | Nielson & Crochet (1974), “Ionospheric propagation of HF and VHF radio waves across the geomagnetic equator,” *Reviews of Geophysics* 12(4):688–702 | Foundational review of trans-equatorial HF/VHF propagation | Older review; TEP mechanisms/predictability still research | https://doi.org/10.1029/RG012i004p00688 |
| BHATTACHARYYA-2022 | Bhattacharyya (2022), “Equatorial Plasma Bubbles: A Review,” *Atmosphere* 13(10):1637, published 2022-10-08 | EPB/ESF physics, observations, scintillation/variability | Review; day-to-day variability remains challenge | https://doi.org/10.3390/atmos13101637 |
| PATIL-2023 | Patil, Nade, Taori et al. (2023), “A Brief Review of Equatorial Plasma Bubbles,” *Space Science Reviews* 219:16, published 2023-02-15 | EPB generation/perturbations/drift/scintillation | Review; prediction limits | https://doi.org/10.1007/s11214-023-00958-y |
| SUGAR-1964 | Sugar (1964), “Radio Propagation by Reflection from Meteor Trails,” *Proceedings of the IEEE* 52(2):116–136 | Meteor trail reflection/scattering physics, underdense/overdense echoes | Classic foundational; not current shower/real-time prediction | https://doi.org/10.1109/PROC.1964.2801 |
| PONYATOV-2014 | Ponyatov, Vertogradov, Uryadov et al. (2014), “Features of Superlong-Distance and Round-the-World Propagation of HF Waves,” *Radiophysics and Quantum Electronics* 57:417–434 | Superlong/round-the-world HF observations/path features | Specific experiments; not general operational model | https://doi.org/10.1007/s11141-014-9524-7 |
| VIDMAR-CRAWFORD-1985 | Vidmar & Crawford (1985), “Long-delayed radio echoes: Mechanisms and observations,” *Journal of Geophysical Research* 90(A2):1523–1530 | LDE observations/mechanism discussion | Rare/contested; no reliable prediction | https://doi.org/10.1029/JA090iA02p01523 |
| BABIN-1997 | Babin, Young & Carton (1997), “A New Model of the Oceanic Evaporation Duct,” *Journal of Applied Meteorology* 36(3):193–204 | Oceanic evaporation-duct model | Marine atmospheric inputs; not full link predictor | https://doi.org/10.1175/1520-0450(1997)036<0193:ANMOTO>2.0.CO;2 |
| GREENBERG-LABELLE-2002 | Greenberg & LaBelle (2002), “Measurement and modeling of auroral absorption of HF radio waves using a single receiver,” *Radio Science* 37, DOI 10.1029/2000RS002550 | Auroral HF absorption measurement/modeling | Single-receiver study; not global/path-specific operational model | https://doi.org/10.1029/2000RS002550 |
| TOMAN-1979 | Toman (1979), “High-frequency ionospheric ducting—A review,” *Radio Science* 14(3):447–453 | Ionospheric ducting research review | Research/limited; not operational amateur predictor | https://doi.org/10.1029/RS014i003p00447 |
| ALBRECHT-1958 | Albrecht (1958), “Further studies on the chordal-hop theory of ionospheric long-range propagation,” *Arch. Met. Geoph. Biokl. A* 11:84–92, published 1958-12-01 | Chordal-hop ray geometry | Historical/limited; not operational modern model | https://doi.org/10.1007/BF02247643 |

### 12.6 Model-specific scope notes

- **P.533-14:** monthly-median HF circuit performance/ray analysis; ray analysis up to 7000 km, composite beyond 9000 km; equatorial evening structural instabilities not fully accounted; not real-time guarantee.
- **P.1147-4:** MF/HF skywave 150–1700 kHz, 50–12,000 km; broadcast/interference planning; old but in force; ground-conductivity sensitivity noted.
- **P.534-6:** statistical Es field strength; midpoint foEs; VHF and possibly higher HF; up to 4000 km; geomagnetic ±60°; warns low-lat Es vs TEP; regular-layer propagation needs P.533; day-to-day variability not captured.
- **P.531-16:** ionospheric effects for satellite networks 0.1–12 GHz or above critical frequency; Faraday, TEC group delay/phase advance, scintillation, refraction, Doppler; references GISM report P.2097.
- **P.618-14:** Earth-space planning; separate validity ranges per annex/phenomenon; includes gas/rain/cloud, XPD, Faraday/ionospheric scintillation; not auto-validated for amateur use.
- **P.368-10 / P.684-8:** ground wave <30 MHz; waveguide/wave-hop below ~150 kHz; ground conductivity/D-region limits.
- **P.2170-0:** general scope on/near lunar surface 1–37 GHz; Parts A/B ILM 20–37 GHz, point-to-area/point-to-point assumptions, linear isotropic matched polarization; narrowbeam/circular outside scope; Part C regolith/rock 1–37 GHz, rock density model absent; Part D free-space/atmospheric for unobstructed/no-reflection paths; **not EME**.
- **P.372-18:** external radio noise background 0.1 Hz–100 GHz; statistical; local man-made noise variable.
- **P.452-18/P.620-7:** interference/coordination and hydrometeor scatter; not direct amateur link forecast.
- **P.838-3/P.837-8/P.839-4/P.840-9:** rain statistics/specific attenuation/rain height/cloud-fog attenuation; require rain/cloud inputs; not solid-precipitation-ready across all phases.
- **P.843-1:** 1997 meteor-burst communication planning; notes spatial flux variation unquantified; not shower-specific/real-time; not modern decoder validation.
- **P.617-6:** trans-horizon fixed radio-relay; tropospheric scatter, diffraction, ducting/layer reflection; service/climate assumptions.
- **P.526-16/P.834-9/P.676-13/P.1546-6/P.1812-8/P.2001-6:** specified frequency/geometry/applicability constraints in source table; not universal amateur path predictors.
- **P.528-5/P.2041-1/P.1409-4:** aeronautical/airborne/HAPS links; not passive aircraft scatter between ground stations.
- **IRI-2026 / D-RAP / GloTEC / OVATION:** model/climatology/nowcast products; not direct observations; scope/quality/assimilation limits as listed.
- **NOAA solar wind:** SOLAR-1 primary/ACE backup; DSCOVR real-time stopped June 2026; historical archive separate.

---

## 13. Review and governance rules

### 13.1 Change control

- Catalog amendments and main catalog version changes require recording: date, editor/reviewer, changed sections, rationale, affected IDs/aliases, source updates and review status.
- **Versioning policy:** The approved catalog baseline uses the `v1.0` designation. Backward-compatible clarifying or additive amendments that preserve the six approved taxonomy dimensions, classification boundaries, structural-exception rules and all existing stable `CON-*`/structural identifiers without renaming or removing them may be recorded as documented amendments to the same baseline version (e.g., `v1.0` with `Last amended` and the Change record fields above); no version increment is required solely for wording clarification, definition-scope narrowing/qualification, source-register clarification, or addition of a new stable concept identifier that leaves existing identifiers and taxonomy unchanged. Taxonomy-breaking or non-backward-compatible changes—renaming, removing or reassigning stable identifiers; changing taxonomy dimensions/classification boundaries or structural-exception policy; or altering source-key identities in a way that invalidates existing references—require formal review and a version increment under this section, plus Product Owner approval where taxonomy meaning changes. Independent audit outcomes and Product Owner acceptance must be recorded as distinct statuses.
- Stable `CON-*` IDs are immutable. Aliases may be added; concepts are not silently renamed, merged, split or reclassified. Any merge/split requires a migration note and Product Owner approval where taxonomy meaning changes.
- Provisional IDs remain flagged until scientific review and approval. Do not promote a provisional concept to stable merely to make the catalog look complete.
- New concepts require a defensible scientific basis and stated amateur relevance; do not add concepts merely to increase count.
- Terminology conflicts/disagreements are recorded explicitly; do not force false consensus.
- Source versions/status must be re-verified when editing a record; update `MOD`/`EVD`/source register references if a standard/source changes.
- Detailed evidence/validation governance belongs to the future `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; copy no detailed validation procedure into family documents when it belongs there. Coordinate `EVD` records with that framework.
- Product Brief, AGENTS.md and LICENSE are not modified by catalog work; changes to product scope/principles require Product Owner approval.

### 13.2 Source and citation integrity

- Every **physical/domain concept** entry cites canonical source key(s) from §12 or a newly reviewed source added to the register, with role labels drawn only from `direct`, `context`, `model`, `pending` (one or more per source when genuinely justified; no compound or invented role labels) and exact version/approval date/status/URL/DOI/scope/limitations. An `Established` knowledge status requires at least one genuinely `direct` source supporting the stated scope under §10.1. Scientific definitions/mechanisms require standards or peer-reviewed literature as direct support; official operational/observational source documentation may be `direct` only for narrowly scoped claims about its own measurements, products, indices, orbital elements or ephemeris outputs, with the limitation recorded in the row and source record. Operational sources must not be used as `direct` evidence for broader physical mechanisms, model validation or amateur applicability, and contextual or model-applicability sources must not be relabelled `direct` to satisfy this rule. Where direct support is unavailable, use `pending` for the missing source aspect and a provisional/research-pending knowledge status rather than adding a weak or adjacent citation. If a definition combines supported and unsupported clauses, narrow it or mark the unsupported aspect `pending`/research-pending; do not mark the whole concept Established.
- **Status separation:** `pending` (no adequate registered source for a stated aspect), `research_pending` (knowledge/source status of the concept entry) and `EVIDENCE-NOT-ASSESSED` (capability/evidence cell not reviewed) are different conditions and must not be substituted for one another.
- **Structural entries** (the seven `CON-PATH-*` architecture classes, cross-cutting property entries `CON-MOVING-ENDPOINT`/`CON-ORBITAL-GEOMETRY`, and application-context entry `CON-METEOR-BURST-COMMUNICATION`) require internal taxonomy justification/cross-references, not scientific citations. Contextual or geometry-input sources may be listed for structural properties and the application-context entry when relevant, always labelled `context`; they do not count as scientific validation.
- Use exact canonical source keys from §12 in concept/model/claim entries; do not substitute author-year-only or unversioned shorthand in place of registered keys.
- Distinguish **direct scientific support** from **contextual/background** and **model applicability** references. Adjacent-service recommendations (e.g., P.528-5/P.2041-1 for aircraft; P.844-1/P.531-16 for ionospheric scatter) do not thereby validate an amateur propagation mechanism.
- Negative claims about absence of dedicated prediction models must be scoped as dated research/review findings (e.g., “no dedicated model identified in the 2026-12-22 review”), not universal facts; record scope/date in an `EVD`/research note when available.
- Use original sources where possible: ITU-R recommendations, peer-reviewed papers, NOAA/NASA/WMO/IAGA/IRI/IARU/JPL/CelesTrak and established amateur technical references (last for operational context, not sole scientific authority).
- Do not fabricate references, URLs, versions, validation claims or capability statuses.
- “In force” or “operational” does not equal “validated for amateur operating use”; use `EVIDENCE-*` with explicit scope/evidence and `EVIDENCE-NOT-ASSESSED` where insufficient.
- Historical references (e.g., Albrecht 1958, Toman 1979, Nielson & Crochet 1974, Sugar 1964, Vidmar & Crawford 1985) are retained where they explain disputed terminology or scientific development, with historical limitations noted.

### 13.3 Planned family documents (not yet created)

These documents are **planned** and must not be treated as existing until created and reviewed. Each will own detailed concept entries, applicability, evidence/citations and capability assessment cells for its family, referencing this main catalog for taxonomy/IDs/rules.

| Planned document | Intended authoritative scope |
| --- | --- |
| `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Free-space/LOS/Fresnel/radio-horizon geometry; ground wave/surface wave; Earth–ionosphere waveguide/wave-hop; diffraction/reflection/scattering basics; ground electrical properties, terrain/topography/roughness/near-ground; vegetation; built/indoor/clutter; sea surface/bistatic scattering; site shielding/obstacle gain/beam/coupling terms. |
| `docs/catalog/02-troposphere-and-atmosphere.md` | Atmospheric refractivity/refraction; sub/super-refraction; tropospheric radio-ducts/ducting/layer reflection; trans-horizon/troposcatter; atmosphere/water vapour/hydrometeors/rain/cloud/fog/solid precipitation research; hydrometeor/precipitation/rain scattering vs rain attenuation; gas/cloud/fog/rain attenuation; tropospheric scintillation; weather-state drivers. |
| `docs/catalog/03-ionosphere.md` | Ionosphere/regions/topside/plasmasphere; solar/geomagnetic drivers/activity; ionospheric refraction/absorption; skywave single/multi-hop, high-angle/NVIS, chordal, ionospheric ducting; short/long/round-the-world path, greyline, skip zone; Es, TEP, aurora scatter/absorption, SID, PCA, storms, TID, ESF/EPB, FAI, ionospheric scatter/backscatter/scintillation; equatorial HF scattering; magneto-ionic/Faraday/group delay/Doppler; horizontal gradients; LDE. |
| `docs/catalog/04-transient-and-object-assisted.md` | Meteor scatter/trail/flux/forward-backscatter; meteor-burst application context (not propagation architecture); aircraft passive object-assisted paths and RCS/tracking caveats; rain/precipitation scatter cross-links; explicit terrain/building exclusion from passive-object architecture; scatter geometry. |
| `docs/catalog/05-space-and-astronomical-paths.md` | Path architecture classes; direct Earth-space; satellite relay/active relay; airborne/HAPS; EME/astronomical-body; lunar-surface propagation and P.2170-0 method limits; Moon/lunar regolith/lunar reflection; orbital objects/geometry/moving/time-dependent properties; mixed/hybrid path composition. |
| `docs/catalog/06-effects-impairments-and-metrics.md` | `EFF` concepts (basic transmission loss, multipath, Doppler spread, fading/enhancement, depolarization, noise, interference, beam spreading/coupling, clutter/building/vegetation attenuation) and `MET` metric catalog (transmission/system loss, received signal level, SNR/C/N/SINAD/BER, RSSI/S-meter, reliability/availability, fade margin, polarization mismatch loss); field-strength boundary; category-5 operational reports vs metrics. |
| `docs/catalog/07-observations-models-and-evidence.md` | `SIG`, `OBS`, `MOD`, `EVD`, `MET` and `CAP-*` records; five provenance categories; ionogram/processing lineage; GOES vs L1/SOLAR-1/ACE/DSCOVR history; observation network bias; model scope/validity; source versions and scoped validation claims; coordinate with planned `SCIENTIFIC_EVIDENCE_FRAMEWORK.md`. |

None of these family documents exists yet; do not create placeholder files. They will be developed and reviewed progressively. Clickable links from this main catalog will be added only when each family document exists and is indexed in `docs/README.md`.

### 13.4 Review gates for future family documents

1. Verify IDs/aliases/roles against this catalog; no conflicting definitions; use `EVIDENCE-NOT-ASSESSED` where not reviewed.
2. Verify all sources against §12/register using canonical source keys and roles (`direct`, `context`, `model`, `pending`) and consistent knowledge status (`Established` requires a `direct` source matching the revised §10.1/§13.2 rules; operational sources only for narrowly scoped own-product/measurement/index/ephemeris claims); add new sources with version/date/status/URL/DOI/scope/limitations.
3. Apply the four-way frequency/band separation (physical applicability, typical operating ranges, amateur allocations/regional band plans, model validity/limits) and record geographic/geomagnetic/temporal/environmental conditions.
4. Separate established knowledge, provisional concepts, research-only topics and unresolved terminology.
5. Verify citations and model applicability (especially service-model vs amateur-use suitability; P.2170-0 method limits vs EME; rain scatter vs attenuation; passive object restriction; category-5 reports).
6. Check all six dimensions, complex paths, all amateur bands LF–EHF, and absence of invented prediction/observation/validation claims.
7. Record reviewer/date and open questions; update docs/README index only when files are actually created.

---

*End of Propagation Catalog v1. This document is canonical for the taxonomy and governance described above; detailed family research will be added progressively in the planned `docs/catalog/` documents.*
