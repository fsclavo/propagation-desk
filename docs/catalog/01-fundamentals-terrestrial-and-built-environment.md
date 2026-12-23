# Propagation Desk — Family 01: Fundamentals, Terrestrial and Built Environment

> **Status:** Draft for review (v0.2) — author QA `PD-F01-010` completed 2026-12-23 with authorized corrections (report pending Product Owner review/acceptance); not accepted as final Family Document; independent review (`PD-F01-011`) and Product Owner decision (`PD-F01-012`) pending.  
> **Document scope:** Detailed Family 01 concept entries, applicability, source references/limitations, capability/evidence cells, education notes and open questions for the 30 canonical Family 01 concepts in Catalog §10.2.  
> **Authority relationship:** [`docs/README.md`](../README.md) is the documentation index; [`docs/PROPAGATION_CATALOG.md`](../PROPAGATION_CATALOG.md) (Catalog v1.0) remains authoritative for taxonomy, dimensions, stable `CON-*` IDs, roles, source keys/roles, relationships, status vocabularies and governance; [`docs/PRODUCT_BRIEF.md`](../PRODUCT_BRIEF.md) owns product scope and principles. This draft owns detailed Family 01 exposition only within Catalog scope and must not redefine the Catalog.  
> **Date:** 2026-12-23  
> **Source tasks:** `PD-F01-009` assembled draft v0.1 (execution report: `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md`); `PD-F01-010` performed author QA and authorized corrections to v0.2 (report: `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`).  
> **Basis:** Catalog v1.0 (§2.3, §6.2, §10.1–§10.4, §11, §12, §13.2–§13.4); approved template/conventions from `PD-F01-002`; accepted WP outputs `PD-F01-003`–`PD-F01-007`; integrated matrix/gap register from `PD-F01-008`; author QA findings/corrections from `PD-F01-010`.  
> **Verification and review limitations:** Full primary-source texts were not independently re-verified in this draft (G-01); all capability cells are `EVIDENCE-NOT-ASSESSED` (G-08); amateur/regional band-plan applicability is not verified (G-07); open gaps G-01–G-13 remain in §8. No scientific validation, implementation, provider integration or runtime status is claimed.

## 1. Front matter, scope and reading conventions

### 1.1 Purpose and scope

This document assembles the Family 01 pilot draft for the 30 canonical concepts assigned in Catalog §10.2: free-space/LOS/Fresnel/radio-horizon geometry; ground-wave/surface-wave and Earth–ionosphere waveguide/wave-hop; reflection, diffraction, scattering and absorption mechanisms; ground electrical properties, terrain/topography/roughness/near-ground; vegetation; built/indoor/clutter environment; sea surface/bistatic scattering; site shielding, obstacle gain, beam spreading and antenna-medium coupling.

- **In scope:** Detailed entries for all 30 Family 01 concepts; applicability; source references/limitations; capability/evidence cells; education notes; open questions; review traceability.
- **Out of scope / boundaries:** Other Family 02–07 concepts; changing Catalog IDs, taxonomy, roles, definitions, relationships, source register, statuses or validation governance; creating providers, implementation, architecture, MVP or product requirements; claiming validation, amateur suitability or capability assessment without reviewed evidence; claims about uncreated planned documents as if existing.
- **Planned related documents:** `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (validation/evidence governance), Family 02–07 documents, `docs/PROVIDER_INTEGRATION.md` and implementation/architecture documents remain planned and not created. Detailed validation procedures are not duplicated here.

### 1.2 How to read this document

- **Knowledge status:** `Established` means a genuine `direct` source supports the stated Catalog scope; qualifiers such as `geometry concept`, `general mechanism`, `scope-limited`, `empirical/site-dependent`, `statistical`, `site-specific`, `model-dependent` and `medium-dependent` are meaningful limitations. `Research-pending`/`research_pending` marks the absence of an adequate direct source and is **not** a capability verdict.
- **Source roles (exact Catalog vocabulary):** `direct` = direct scientific/definitional support (or narrowly scoped official operational/observational product/measurement/index/ephemeris support where allowed); `context` = background/terminology/application context; `model` = model applicability/algorithm/limitation reference; `pending` = no adequate registered source for a stated aspect. Multiple roles for one source appear as separate role segments.
- **Status separation:** `pending` (source gap), `research_pending` (knowledge/source status) and `EVIDENCE-NOT-ASSESSED` (capability cell not reviewed) are different conditions and are never substituted for one another.
- **Four-way applicability:** Every entry separates (1) physical frequency applicability, (2) typical operating frequency ranges, (3) amateur allocations and regional/national band plans, and (4) model validity/applicability ranges and limitations. Model/source ranges are never treated as physical boundaries. Geographic, geomagnetic, temporal and environmental conditions are separate from frequency.
- **Evidence classes and non-equivalence:** Prediction, observation, detection, comparison, explanation and validation remain distinct. Catalog inclusion, availability of a source or model, capability, provider integration and runtime freshness do not imply one another. Missing/unavailable evidence is never represented as zero, “none” or “no propagation.”
- **Linked entities:** No `SIG-*`, `OBS-*`, `MOD-*` or `EVD-*` record is registered for these concepts in Catalog v1.0, and none is invented here (G-09). Observable/observation/model sections state where records are absent; `SIG-FIELD-STRENGTH` is a canonical seed but is not asserted as a direct signature mapping. No `MET-*` values/metrics are created.
- **Implementation/provider/runtime fields:** These remain separate from scientific/capability status and are not assessed in this research draft; no such status is inferred.
- **Source access:** All sources are canonical Catalog §12 keys; source versions/status/URLs are recorded in §10. Full-text verification limitation G-01 applies throughout. References were not expanded beyond Catalog scope, and no new sources were invented or registered.
- **Capability cells:** All 30 concepts × 8 `CAP-*` cells are `EVIDENCE-NOT-ASSESSED`; see §6. This means the cell was not reviewed, not that the capability is unavailable or absent.
- **Open decisions:** Gaps G-01–G-13 in §8 remain open; this draft does not resolve them or change Catalog statuses/sources. Product Owner decisions on source verification, band-plan applicability, general-mechanism scope and cross-family boundaries remain tracked in `docs/PROJECT_BACKLOG.md` and `PD-F01-008`.

## 2. Concept index and coverage

All **30** canonical Family 01 IDs from Catalog §10.2 are quoted unchanged and appear exactly once as primary entries in §3 (6 + 9 + 6 + 5 + 4 = 30): **29 Established** (including scope-limited/qualified rows) and **1 Research-pending** (`CON-NEAR-GROUND-PROPAGATION`). No concept ID, preferred name, role or knowledge status was changed. The 30 concepts use **26 unique canonical source keys**, all resolving in Catalog §12.

| # | Canonical ID (link to entry) | Preferred name | Roles | Catalog knowledge status | Entry section |
| --- | --- | --- | --- | --- | --- |
| 1 | [CON-FREE-SPACE](#con-free-space) | Free-space propagation | MODE | Established | §3.1 |
| 2 | [CON-LINE-OF-SIGHT](#con-line-of-sight) | Line-of-sight propagation (LOS) | GEOM | Established | §3.1 |
| 3 | [CON-FRESNEL-ZONE](#con-fresnel-zone) | Fresnel zones | GEOM | Established; geometry concept | §3.1 |
| 4 | [CON-RADIO-HORIZON](#con-radio-horizon) | Radio horizon | GEOM | Established | §3.1 |
| 5 | [CON-EARTH-CURVATURE](#con-earth-curvature) | Earth curvature / Earth bulge geometry | GEOM | Established; geometry concept | §3.1 |
| 6 | [CON-EFFECTIVE-EARTH-RADIUS](#con-effective-earth-radius) | Effective Earth radius / effective Earth-radius factor k | GEOM | Established; model-dependent | §3.1 |
| 7 | [CON-GROUND-WAVE](#con-ground-wave) | Ground wave | MODE | Established | §3.2 |
| 8 | [CON-SURFACE-WAVE](#con-surface-wave) | Surface wave | MECH | Established | §3.2 |
| 9 | [CON-EARTH-IONOSPHERE-WAVEGUIDE](#con-earth-ionosphere-waveguide) | Earth–ionosphere waveguide | MODE | Established; scope-limited | §3.2 |
| 10 | [CON-WAVEGUIDE-GUIDED-PROPAGATION](#con-waveguide-guided-propagation) | Waveguide-guided propagation (VLF/LF) | MODE | Established; scope-limited | §3.2 |
| 11 | [CON-WAVE-HOP-PROPAGATION](#con-wave-hop-propagation) | Wave-hop propagation (LF/VLF) | MODE/GEOM | Established; scope-limited | §3.2 |
| 12 | [CON-REFLECTION](#con-reflection) | Reflection (specular/rough) | MECH | Established | §3.2 |
| 13 | [CON-DIFFRACTION](#con-diffraction) | Diffraction (knife-edge/rounded/Earth curvature) | MECH | Established | §3.2 |
| 14 | [CON-SCATTERING](#con-scattering) | Scattering (general physical mechanism) | MECH | Established; general mechanism | §3.2 |
| 15 | [CON-ABSORPTION](#con-absorption) | Absorption (general physical mechanism) | MECH | Established; general mechanism | §3.2 |
| 16 | [CON-GROUND-ELECTRICAL-PROPERTIES](#con-ground-electrical-properties) | Ground conductivity/permittivity | MED | Established; local variability | §3.3 |
| 17 | [CON-TERRAIN](#con-terrain) | Terrain / digital topography | MED | Established; topographic-data scope; obstruction/shadowing context-limited | §3.3 |
| 18 | [CON-TERRAIN-ROUGHNESS](#con-terrain-roughness) | Terrain irregularity | MED | Established | §3.3 |
| 19 | [CON-NEAR-GROUND-PROPAGATION](#con-near-ground-propagation) | Near-ground propagation / height gain | ENV | Research-pending; `research_pending` (site-dependent; direct source required) | §3.3 |
| 20 | [CON-VEGETATION](#con-vegetation) | Vegetation | MED | Established; empirical/site-dependent | §3.3 |
| 21 | [CON-VEGETATION-ATTENUATION](#con-vegetation-attenuation) | Vegetation attenuation | EFF | Established; scope-limited | §3.3 |
| 22 | [CON-BUILT-ENVIRONMENT](#con-built-environment) | Buildings, indoor and clutter environment | MED | Established; empirical/site-dependent | §3.4 |
| 23 | [CON-BUILDING-ENTRY-LOSS](#con-building-entry-loss) | Building entry loss | EFF | Established; not site-specific | §3.4 |
| 24 | [CON-CLUTTER-LOSS](#con-clutter-loss) | Clutter loss | EFF | Established; statistical | §3.4 |
| 25 | [CON-SITE-SHIELDING](#con-site-shielding) | Site shielding / site shielding factor | ENV | Established; site-specific | §3.4 |
| 26 | [CON-OBSTACLE-GAIN](#con-obstacle-gain) | Obstacle gain | GEOM/EFF | Established; specific geometry | §3.4 |
| 27 | [CON-SEA-SURFACE](#con-sea-surface) | Sea surface / maritime environment | MED | Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent | §3.5 |
| 28 | [CON-SEA-SURFACE-BISTATIC-SCATTERING](#con-sea-surface-bistatic-scattering) | Sea-surface bistatic scattering | MECH | Established; scope-limited | §3.5 |
| 29 | [CON-BEAM-SPREADING](#con-beam-spreading) | Beam spreading loss | EFF | Established | §3.5 |
| 30 | [CON-ANTENNA-MEDIUM-COUPLING](#con-antenna-medium-coupling) | Gain degradation / antenna-to-medium coupling loss | EFF | Established; medium-dependent | §3.5 |

**Coverage/partition:** `PD-F01-003` covers 6 geometry concepts; `PD-F01-004` covers 9 guided-wave/mechanism concepts; `PD-F01-005` covers 6 ground/terrain/vegetation concepts; `PD-F01-006` covers 5 built/shielding/obstacle concepts; `PD-F01-007` covers 4 sea-surface/coupling/beam concepts. Counts and partitions match `PD-F01-008` integration matrix.

## 3. Concept entries

Entries are grouped for readability in the same five work-package groups used for pilot research. Each entry follows the approved Family 01 per-concept template: Catalog identity; roles/boundaries; definition and physical explanation; four-way applicability; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables and signatures; observation methods and provenance; detection possibilities; models/prediction methods; capability assessment cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; implementation/provider/runtime fields.

### 3.1 Geometry and propagation baseline

*Source research and draft entries assembled from accepted task `PD-F01-003` output via `PD-F01-008`/`PD-F01-009`; IDs, roles, statuses and source/role strings remain as Catalog §10.2.*

<a id="con-free-space"></a>

#### `CON-FREE-SPACE` — Free-space propagation

- **Catalog identity:** `concept_id` `CON-FREE-SPACE`; `id_status` stable; preferred English name **Free-space propagation**; aliases/abbreviations: none recorded in Catalog; prior working labels: none recorded in Catalog.
- **Roles / dimensions:** `MODE`. Catalog boundary: ideal homogeneous dielectric medium baseline (P.310-11 B1); **not LOS**. The free-space attenuation method (`ITU-P.525-5`) is a model reference for this baseline, not a definition of `CON-LINE-OF-SIGHT`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-FREE-SPACE` `contrasts_with` `CON-LINE-OF-SIGHT` (Catalog §2.3 separate concepts).
- **Definition and physical explanation:** Catalog scope defines free-space propagation as propagation in an ideal homogeneous dielectric medium without obstacles or atmospheric/ionospheric structure. It is the baseline against which other modes and channel effects are distinguished; it must not be collapsed into line-of-sight geometry or into a complete prediction of real paths.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical frequency boundary is recorded for the concept itself; not established in this draft. Do not infer a physical cutoff from a model.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified against IARU or national band plans in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.525-5` is registered only for calculation of free-space attenuation, free-space only, without atmosphere or obstacles. Its full-text scope/conditions were not re-verified in this draft.
- **Geographic, geomagnetic, temporal and environmental conditions:** the concept assumes an ideal homogeneous medium; regional geography, geomagnetic conditions and temporal variability are not part of the ideal baseline. Real-path applicability depends on terrain, atmosphere, vegetation and structures (other concepts/families).
- **Media and environmental drivers:** ideal homogeneous dielectric medium; no specific `MED`/`ENV` concept record is linked in the Catalog row. Contrast with real media such as `CON-ATMOSPHERE`, `CON-TERRAIN`, `CON-VEGETATION` and `CON-SEA-SURFACE`.
- **Observables and signatures:** no `SIG-*` record is assigned in the Catalog row. `SIG-FIELD-STRENGTH` is a canonical seed for field-strength observations, but no direct signature mapping is asserted here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category or operational observation method claimed. Future empirical mapping would require a defined observation record and calibration/lineage.
- **Detection possibilities:** no detection method or evidence for an event/condition assertion is assessed; `CAP-DETECTION` is not evidence-bearing here.
- **Models and prediction methods:** `ITU-P.525-5` (model) provides free-space attenuation, free-space only; `ITU-P.310-11` (direct) supplies terminology B1. No `MOD-*` record is registered in Catalog v1.0; no service-vs-amateur suitability or validation claim is made.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B1); model: ITU-P.525-5`. Roles/status match Catalog. Full primary-text clauses were not independently verified in this draft; inherit Catalog/Phase 2.3.7–2.3.8 limitations.
- **Knowledge status and limitations:** **Established** (within the Catalog scope of an ideal homogeneous-medium baseline; no real-path validation, accuracy or amateur-suitability claim).
- **Education notes:** *Plain language:* propagation with no obstacles or atmosphere effects, used as a reference baseline. *Accessible science:* a homogeneous ideal medium lets energy spread without boundary interactions; real atmospheres and obstacles add effects. *Technical layer:* distinguish B1 free-space terminology, `ITU-P.525-5` attenuation model scope and LOS geometry. *Misconceptions:* “free-space propagation means any unobstructed path” and “free-space attenuation is the total loss on a real link”; both would improperly absorb other concepts/effects. *Accessibility:* present as text and a simple table comparing ideal baseline vs added mechanisms; do not rely on color.
- **Open questions:** (1) Confirm the exact P.310-11 B1 wording and any scope qualifications from the primary text. (2) Confirm whether P.525-5 contains frequency/geometry conditions beyond free-space-only scope. (3) Document in a later Family document which family concepts use free-space as a baseline versus a realized mode.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-line-of-sight"></a>

#### `CON-LINE-OF-SIGHT` — Line-of-sight propagation (LOS)

- **Catalog identity:** `concept_id` `CON-LINE-OF-SIGHT`; `id_status` stable; preferred English name **Line-of-sight propagation (LOS)**; aliases/abbreviations: LOS (preferred-name abbreviation); prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: direct-ray clearance condition where diffraction is negligible (P.310-11 B2); distinct from `CON-FREE-SPACE` (medium baseline) and from `CON-FRESNEL-ZONE` (clearance volume) and `CON-RADIO-HORIZON` (tangency locus).
- **Typed relationships (Catalog §5 vocabulary):** `CON-LINE-OF-SIGHT` `contrasts_with` `CON-FREE-SPACE` (Catalog §2.3). No other explicit typed edge is recorded for this concept in Catalog v1.0; boundaries with Fresnel zones/radio horizon remain prose per §2.2/§2.3.
- **Definition and physical explanation:** LOS is a geometric condition describing a direct ray between endpoints with clearance such that diffraction is negligible. Catalog §2.3 separates it from free-space propagation; it is not itself a medium or mechanism. Real-path clearance depends on terrain, structures, vegetation and atmospheric refraction, which are separate concepts/families.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the geometry concept; not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.530-19` is context only in this row (terrestrial fixed LOS service design; not all amateur/terrain geometries); `ITU-P.310-11` supplies the definition. No model-role source is assigned in the Catalog row for LOS itself; no dedicated `MOD-*` is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** clearance is path/site-specific and can depend on terrain, buildings, vegetation and atmospheric refraction; the Catalog row records no intrinsic geographic/geomagnetic/temporal restriction. Temporal variability of real clearance is an applicability condition to document, not part of the geometric definition.
- **Media and environmental drivers:** clearance can be constrained by `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-BUILT-ENVIRONMENT`, `CON-VEGETATION` and atmospheric refraction (`CON-ATMOSPHERIC-REFRACTION`); these are interactions/constraints, not synonyms for LOS.
- **Observables and signatures:** no `SIG-*` record assigned. Clearance or field-strength behavior would require separate geometry/field observation records; no signature mapping claimed.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set; no operational observation capability claimed.
- **Detection possibilities:** LOS is a geometric condition/concept, not by itself evidence of an event; no `CAP-DETECTION` method assessed.
- **Models and prediction methods:** `ITU-P.530-19` (context) concerns fixed terrestrial LOS design including multipath/fading and other effects, not an LOS definition; `ITU-P.310-11` (direct) provides B2. No validated amateur-path predictor is assigned in this row.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B2); context: ITU-P.530-19`. Full primary-text clauses not independently verified in this draft; inherit Catalog/Phase 2.3.7–2.3.8 limitations.
- **Knowledge status and limitations:** **Established** (geometric direct-ray clearance condition with diffraction negligible). It does not assert actual path performance, absence of all impairment, or a fixed clearance threshold in this draft.
- **Education notes:** *Plain language:* the direct path between two points where obstacles do not significantly bend/diffract the wave. *Accessible science:* a geometric clearance condition; real links also encounter reflection, atmospheric bending, multipath and attenuation. *Technical layer:* B2 definition; distinguish from free space, Fresnel volume and radio horizon. *Misconceptions:* “LOS means free space,” “LOS is an optical-only condition,” and “radio and geometric horizons are always the same.” *Accessibility:* use a text-described direct-ray diagram and a table of contrasted concepts.
- **Open questions:** (1) Confirm B2 exact wording and the intended negligibility/clearance criterion from P.310-11. (2) Define how Fresnel-zone clearance quantification relates to the concept using primary P.526-16/P.530-19 text. (3) Document where P.530-19 fixed-service applicability does/does not transfer to amateur paths.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

<a id="con-fresnel-zone"></a>

#### `CON-FRESNEL-ZONE` — Fresnel zones

- **Catalog identity:** `concept_id` `CON-FRESNEL-ZONE`; `id_status` stable; preferred English name **Fresnel zones**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: ellipsoidal volumes around the direct ray used for clearance/interference geometry; not a propagation mechanism or path architecture. Related by geometry to `CON-LINE-OF-SIGHT` and diffraction (`CON-DIFFRACTION`); `CON-TERRAIN`/topographic data supply environment inputs.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; its geometry boundary with LOS/diffraction is recorded per §2.2/§2.3 without creating a new edge.
- **Definition and physical explanation:** Fresnel zones are ellipsoidal volumes around the direct ray, describing clearance/interference geometry. The Catalog row assigns direct support from diffraction/terrestrial LOS geometry sources and context from topographic database guidance. The concept describes a geometric volume; obstruction within the volume leads to diffraction effects treated under `CON-DIFFRACTION`.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in this draft; no physical cutoff recorded. The Catalog describes ellipsoidal volumes around the direct ray; no wavelength-dependent formula or cutoff is asserted here.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.526-16` (diffraction models; diffraction only; terrain/clutter/vegetation corrections may be needed) and `ITU-P.530-19` (fixed terrestrial LOS design; not all amateur/terrain geometries) provide direct geometry support; `ITU-P.1058-2` is context for topographic databases (older data-format guidance; resolution/accuracy limits). No `MOD-*` record registered for Fresnel zones.
- **Geographic, geomagnetic, temporal and environmental conditions:** clearance geometry is path-specific and depends on terrain/path profile (and structures/vegetation where they intrude). Topographic data resolution/accuracy limits apply (P.1058-2). No intrinsic geomagnetic/temporal condition recorded; atmospheric refraction modifies effective geometry on real paths.
- **Media and environmental drivers:** `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS` (profile/obstacle geometry), and potentially `CON-BUILT-ENVIRONMENT`/`CON-VEGETATION` where structures or canopy intrude; no direct medium record assigned.
- **Observables and signatures:** no `SIG-*` record assigned. Clearance/obstruction geometry is not itself an observation record; field-strength/interference signatures require separate evidence mapping.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set. Topographic database context is a data input, not an observation of the concept.
- **Detection possibilities:** no `CAP-DETECTION` method assessed; geometric zone encroachment is not an automatic event assertion.
- **Models and prediction methods:** P.526-16 diffraction models and P.530-19 terrestrial LOS design provide the registered geometry/design context; P.1058-2 is topographic database guidance context. No validated amateur clearance predictor or MOD-* record is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.526-16, ITU-P.530-19 (Fresnel-zone clearance/geometry); context: ITU-P.1058-2`. Primary clauses not independently verified; inherited limitations apply.
- **Knowledge status and limitations:** **Established; geometry concept**. Limited to clearance/interference geometry; no numerical clearance criterion, no universal hard boundary and no path-performance validation asserted in this draft.
- **Education notes:** *Plain language:* imaginary ellipsoidal zones surrounding the direct path; obstacles reaching into them affect diffraction/clearance. *Accessible science:* a geometric way to assess path clearance; quantitative wavelength/path dependence must be verified in the cited diffraction/LOS sources. *Technical layer:* connect to diffraction models and terrain-data resolution limits. *Misconceptions:* “crossing one zone boundary is always a binary link failure” and “Fresnel zones are a separate propagation mode.” *Accessibility:* text description plus table of geometry concepts; no color-only diagrams.
- **Open questions:** (1) Verify P.526-16/P.530-19 definitions, formulas and clearance criteria for Fresnel zones. (2) Determine frequency/path limits in those recommendations and distinguish model scope from physical scope. (3) Specify how P.1058-2 topographic resolution/accuracy limits propagate into clearance assessments.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

<a id="con-radio-horizon"></a>

#### `CON-RADIO-HORIZON` — Radio horizon

- **Catalog identity:** `concept_id` `CON-RADIO-HORIZON`; `id_status` stable; preferred English name **Radio horizon**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: locus where direct rays from a point source are tangent to Earth; differs from geometric horizon because of atmospheric refraction (P.310-11 B3). Explicitly separate from `CON-EARTH-CURVATURE` and `CON-EFFECTIVE-EARTH-RADIUS`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-RADIO-HORIZON` `contrasts_with` `CON-EARTH-CURVATURE` and `contrasts_with` `CON-EFFECTIVE-EARTH-RADIUS` (Catalog §2.3 keep separate).
- **Definition and physical explanation:** Radio horizon is the geometric locus of tangency of direct rays from a point source to Earth in the presence of atmospheric refraction. It is not the geometric horizon because refraction bends rays; it is not the Earth-curvature concept itself, nor the effective-Earth-radius device, though effective-radius geometry may represent refractive conditions.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the horizon geometry; not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.834-9` (context; large-scale tropospheric refraction, effective Earth radius, ray bending; not small-scale turbulence/duct prediction from NWP) and P.310-11 B3 definition. No dedicated model-role source assigned in this Catalog row; no `MOD-*` registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** atmospheric refractivity/refraction conditions vary geographically, seasonally, diurnally and with weather; a standard-atmosphere horizon is a reference case, not universal. No geomagnetic dependence is recorded for this neutral-atmosphere geometry.
- **Media and environmental drivers:** `CON-ATMOSPHERE` and refraction conditions (e.g. `CON-ATMOSPHERIC-REFRACTION`, `CON-EFFECTIVE-EARTH-RADIUS` as a modeling representation); compare `CON-TROPOSPHERIC-RADIO-DUCT` for ducting regimes treated in Family 02. Terrain/obstacles change actual visibility but are not the definition of the horizon locus.
- **Observables and signatures:** no `SIG-*` record assigned; horizon-limited field behavior would need observation/model evidence records not defined here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed; horizon geometry is not an event detection record.
- **Models and prediction methods:** P.834-9 context for large-scale atmospheric refraction; P.310-11 direct terminology. No validated service/amateur radio-horizon predictor or MOD-* record assigned in this row.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B3); context: ITU-P.834-9`. Full-text clauses not independently verified; inherited limitations apply.
- **Knowledge status and limitations:** **Established** within the geometric/refractive definition; not a universal numerical distance and not a guarantee of path availability under all refractive conditions.
- **Education notes:** *Plain language:* the farthest direct radio ray can reach near Earth's surface from a point; bending in the atmosphere changes it. *Accessible science:* atmospheric refraction extends or changes the horizon relative to the purely geometric horizon; effective-radius models approximate this. *Technical layer:* B3 definition; connect to P.834-9 large-scale refraction and distinguish physical curvature/effective-radius parameterizations. *Misconceptions:* “radio horizon equals geometric horizon,” “radio horizon is a fixed universal distance,” and “radio horizon is the same concept as Earth curvature.” *Accessibility:* text-described circle/ray diagram and numeric-free comparison table.
- **Open questions:** (1) Confirm B3 wording and refractive assumptions/frequency applicability in P.310-11/P.834-9. (2) Quantify how refractivity profiles and standard-atmosphere references alter radio horizon and identify limits of the effective-radius representation. (3) Clarify treatment of terrain/obstacles versus the ideal horizon locus.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

<a id="con-earth-curvature"></a>

#### `CON-EARTH-CURVATURE` — Earth curvature / Earth bulge geometry

- **Catalog identity:** `concept_id` `CON-EARTH-CURVATURE`; `id_status` stable; preferred English name **Earth curvature / Earth bulge geometry**; aliases/abbreviations: Earth curvature, Earth bulge geometry; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: geometric curvature of Earth relevant to terrestrial path profiles, clearance, horizon and diffraction geometry. Distinct from `CON-EFFECTIVE-EARTH-RADIUS` (modeling device for refractive atmospheres) and `CON-RADIO-HORIZON` (tangency geometry including refraction).
- **Typed relationships (Catalog §5 vocabulary):** `CON-EARTH-CURVATURE` `contrasts_with` `CON-RADIO-HORIZON` and `contrasts_with` `CON-EFFECTIVE-EARTH-RADIUS` (Catalog §2.3 keep separate).
- **Definition and physical explanation:** Earth curvature/Earth bulge geometry accounts for the departure of Earth's surface from a plane along a path, affecting path profiles, clearance, horizon and diffraction geometry. It is a geometric input to path calculations, not a propagation mechanism; the effective Earth-radius concept is a separate parameterization used to simplify ray geometry.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** geometric path geometry has no recorded physical frequency cutoff; not established in this draft.
  2. **Typical operating frequency ranges:** not established/not applicable as a frequency concept; research required if a source imposes scope.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** direct geometry support from `ITU-P.526-16` and `ITU-P.530-19`; P.526-16 diffraction only and P.530-19 fixed terrestrial LOS design (not all amateur/terrain geometries). No model-role source for curvature itself; no `MOD-*` registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** geometry depends on path location, azimuth, distance and Earth/path-profile representation; local terrain modifies effective profile. No intrinsic geomagnetic/temporal dependence; atmospheric refraction can be handled separately through effective radius/refraction models.
- **Media and environmental drivers:** Earth surface/terrain profile (`CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`); atmosphere via separate refraction parameterizations (`CON-ATMOSPHERE`, `CON-ATMOSPHERIC-REFRACTION`).
- **Observables and signatures:** no `SIG-*` record assigned; geometry is computed from path/geodetic inputs, not an observation signature. No field-strength mapping claimed.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set. Geodetic/topographic datasets are inputs, not operational observations of this concept.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.526-16 diffraction geometry and P.530-19 terrestrial LOS design contexts use path-geometry Earth curvature; P.310-11 provides context terminology. No dedicated Earth-curvature prediction model or MOD-* record is registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.526-16, ITU-P.530-19 (path-geometry Earth curvature); context: ITU-P.310-11`. Full text not independently verified; inherited limitations.
- **Knowledge status and limitations:** **Established; geometry concept**. No universal numerical Earth model, path threshold or validation claim is defined in this draft.
- **Education notes:** *Plain language:* Earth's surface curves away under a long path, creating a “bulge” that affects clearance. *Accessible science:* path profiles and diffraction/clearance calculations use curved-Earth geometry; effective Earth radius is a separate approximation when refraction is included. *Technical layer:* distinguish physical curvature, path-profile geometry and refractive parameterizations. *Misconceptions:* “Earth curvature is a propagation mechanism,” “effective Earth radius is the physical radius,” and “curvature can be ignored for all terrestrial paths.” *Accessibility:* text description plus a coordinate-free comparison with effective radius.
- **Open questions:** (1) Confirm P.526-16/P.530-19 path-geometry conventions and required Earth/path-profile inputs. (2) Clarify how curvature interacts with terrain-profile data resolution. (3) Document when effective-radius transformation is used versus direct curved-Earth geometry.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

<a id="con-effective-earth-radius"></a>

#### `CON-EFFECTIVE-EARTH-RADIUS` — Effective Earth radius / effective Earth-radius factor k

- **Catalog identity:** `concept_id` `CON-EFFECTIVE-EARTH-RADIUS`; `id_status` stable; preferred English name **Effective Earth radius / effective Earth-radius factor k**; aliases/abbreviations: effective Earth radius, effective Earth-radius factor k; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: radius of a hypothetical spherical Earth without atmosphere giving straight-line paths with the same heights/ground distances (P.310-11 C16/C17); **model-dependent**; standard-atmosphere k is a reference condition, not universal. Distinct from `CON-EARTH-CURVATURE` and `CON-RADIO-HORIZON`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-EFFECTIVE-EARTH-RADIUS` `contrasts_with` `CON-RADIO-HORIZON` and `contrasts_with` `CON-EARTH-CURVATURE` (Catalog §2.3 keep separate).
- **Definition and physical explanation:** A geometric transformation parameter: replace refractive ray bending by straight-line propagation over a hypothetical Earth of effective radius/factor k, preserving heights/ground distances for the assumed atmospheric profile. It is not a physical change to Earth's radius and not a universal constant; its value depends on refractive conditions/model assumptions.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the parameterization; concept is model-dependent, not established as a frequency-limited physical phenomenon. Not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.834-9` (model; large-scale tropospheric refraction, effective Earth radius; not small-scale turbulence/duct prediction from NWP) and P.310-11 C16/C17 direct definition. Standard-atmosphere k is a reference condition, not universal. No `MOD-*` registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** refractive conditions vary geographically, seasonally, diurnally and with weather; vertical atmospheric structure determines effective radius. No geomagnetic dependence recorded for this neutral-atmosphere parameterization. Ducting/strong gradients may violate ordinary refraction approximations (Family 02).
- **Media and environmental drivers:** `CON-ATMOSPHERE` and atmospheric refractivity/refraction (`CON-ATMOSPHERIC-REFRACTION`; compare `CON-TROPOSPHERIC-RADIO-DUCT` for ducting); no other medium required.
- **Observables and signatures:** no `SIG-*` record assigned; k is derived/model parameter, not an observation signature. No observational mapping claimed.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set. Atmospheric profile inputs for k would carry separate observation provenance (e.g. sounding/model data) not defined here.
- **Detection possibilities:** no detection method assessed; k is not an event.
- **Models and prediction methods:** `ITU-P.834-9` is the registered model applicability reference; P.310-11 supplies C16/C17 definitions. No specific k value or propagation predictor is validated here; service/amateur suitability unassessed.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (C16, C17); model: ITU-P.834-9`. Full text not independently verified; inherited limitations.
- **Knowledge status and limitations:** **Established; model-dependent**. Standard-atmosphere value is a reference condition, not universal; no numeric k asserted; no validation claim.
- **Education notes:** *Plain language:* a trick value for Earth's radius that lets curved, refracting rays be drawn as straight lines. *Accessible science:* if atmospheric bending is approximated as a modified Earth radius, path geometry simplifies; the value depends on assumed refractive profile. *Technical layer:* C16/C17 definitions, P.834-9 large-scale refraction limits, separate from physical Earth curvature and radio horizon. *Misconceptions:* “k is always the standard-atmosphere number,” “effective radius changes actual Earth radius,” and “effective radius is valid for all ducts/turbulence.” *Accessibility:* text explanation with a non-numeric variable table; describe diagrams without relying on color.
- **Open questions:** (1) Confirm C16/C17 definitions, typical reference assumptions and stated limitations in full text. (2) Establish under which refractive gradients the effective-radius approximation remains applicable versus requiring other ray-tracing methods. (3) Document what atmospheric inputs and uncertainty a Family 01 application would need; do not adopt one universal k.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-003` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

### 3.2 Guided waves and fundamental mechanisms

*Source research and draft entries assembled from accepted task `PD-F01-004` output via `PD-F01-008`/`PD-F01-009`; IDs, roles, statuses and source/role strings remain as Catalog §10.2.*

<a id="con-ground-wave"></a>

#### `CON-GROUND-WAVE` — Ground wave

- **Catalog identity:** `concept_id` `CON-GROUND-WAVE`; `id_status` stable; preferred English name **Ground wave**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary (§2.3): umbrella mode/vocabulary term aligned with ITU-R P.368 ground-wave propagation, along/affected by finite-conductivity Earth (surface-wave/ground-reflected/diffracted components); `CON-SURFACE-WAVE` is the physical guided component/mechanism, not an exact synonym.
- **Typed relationships (Catalog §5 vocabulary):** `CON-GROUND-WAVE` `contrasts_with` `CON-SURFACE-WAVE` (Catalog §2.3 not exact synonyms). No other explicit typed edge recorded.
- **Definition and physical explanation:** Umbrella ground-wave propagation along/affected by finite-conductivity Earth, with surface-wave, ground-reflected and diffracted components represented in the concept scope. It is not a single mechanism equal to surface wave, and it is not free-space/LOS propagation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary is established in this draft; no physical cutoff inferred.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Catalog source-register scope for `ITU-P.368-10` is ground-wave field-strength prediction 10 kHz–30 MHz, with local ground data important; `ITU-P.832-4` atlas is coarse with local/geological variation; `ITU-P.527-6` covers electrical surface characteristics with local heterogeneity unresolved; `ITU-P.684-8` is context in this row. Ranges are model/source scope, not physical boundaries.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on local ground electrical characteristics and path environment; regional/geological variation matters. P.368-10 scope notes <30 MHz and ground-conductivity sensitivity; no geomagnetic/temporal dependence intrinsic to the concept is recorded. Weather/seasonal changes to ground properties are not quantified here.
- **Media and environmental drivers:** finite-conductivity Earth (`CON-GROUND-ELECTRICAL-PROPERTIES`), with terrestrial path environment (`CON-TERRAIN`); overlaps with guided `CON-SURFACE-WAVE`.
- **Observables and signatures:** no `SIG-*` record assigned. Field-strength measurements are a plausible future signature context (`SIG-FIELD-STRENGTH` is a canonical seed), but no direct mapping is asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category or operational observation capability claimed.
- **Detection possibilities:** no detection method assessed; `CAP-DETECTION` `EVIDENCE-NOT-ASSESSED`.
- **Models and prediction methods:** `ITU-P.368-10` is the direct registered source and source-register scope is a field-strength prediction method (10 kHz–30 MHz; ground dependence; local data important). In this row its role is recorded as `direct`, not separately as `model`; no `MOD-*` ID is registered. No amateur-suitability/validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.832-4, ITU-P.684-8`. Full primary text not independently verified; inherited limitations.
- **Knowledge status and limitations:** **Established** within the Catalog ground-wave concept. Model/source range and local ground-data limitations remain; no universal frequency boundary or validation claim.
- **Education notes:** *Plain language:* ground wave is radio energy travelling along/affected by the conducting Earth near the surface. *Accessible science:* includes a guided surface-wave component plus reflected/diffracted contributions; ground electrical properties matter. *Technical layer:* distinguish umbrella ground wave from `CON-SURFACE-WAVE`; cite P.368-10 as direct source. *Misconceptions:* “ground wave = surface wave,” “ground wave is just free space along the ground,” and “ground conductivity is uniform everywhere.” *Accessibility:* text description plus table comparing ground/surface/space wave; no color dependence.
- **Open questions:** (1) Verify the precise P.368-10 component decomposition and frequency/ground-data conditions in full text. (2) Determine how local ground conductivity/permittivity data uncertainty propagates into predictions. (3) Clarify where P.684-8 context (low-frequency behavior) meets the ground-wave concept without duplicating waveguide modes.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-surface-wave"></a>

#### `CON-SURFACE-WAVE` — Surface wave

- **Catalog identity:** `concept_id` `CON-SURFACE-WAVE`; `id_status` stable; preferred English name **Surface wave**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: interface-guided ground-bound component; distinct from ground-reflected space wave and from the umbrella ground-wave mode `CON-GROUND-WAVE`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-SURFACE-WAVE` `contrasts_with` `CON-GROUND-WAVE` (Catalog §2.3 not exact synonyms). No other explicit typed edge recorded.
- **Definition and physical explanation:** Physical mechanism of a wave guided along the interface between the ground/conducting Earth and the region above, forming the ground-bound component within ground-wave propagation. It is a mechanism, not the umbrella ground-wave mode and not simple ground reflection.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in this draft; no physical cutoff recorded.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.368-10` direct source (scope 10 kHz–30 MHz ground-wave method; <30 MHz; local ground data matter); `ITU-P.527-6` context (surface permittivity/conductivity up to 1000 GHz, below-30 MHz attachment, local heterogeneity unresolved); `ITU-P.310-11` definitions only.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on ground electrical properties and local geology/soil/water/ice; local heterogeneity unresolved. No intrinsic geomagnetic/temporal dependence recorded; seasonal/weather effects on surface properties are not quantified in this draft.
- **Media and environmental drivers:** ground electrical medium (`CON-GROUND-ELECTRICAL-PROPERTIES`) and terrestrial environment (`CON-TERRAIN`); boundary with `CON-REFLECTION` (ground-reflected space wave).
- **Observables and signatures:** no `SIG-*` assigned; field-strength context is generic, not an asserted direct signature.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no method assessed.
- **Models and prediction methods:** P.368-10 direct source scope is a ground-wave field-strength prediction method; no dedicated `MOD-*` record or separate model role in this row. P.527-6 supplies surface electrical characteristics context, not a propagation predictor.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.310-11`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established** within interface-guided mechanism scope; local ground-property limitations apply; not synonymous with ground wave.
- **Education notes:** *Plain language:* a ground-hugging guided wave travelling along the Earth's surface. *Accessible science:* energy is guided by the finite-conductivity interface; its strength depends on surface electrical properties. *Technical layer:* mechanism within the P.368 ground-wave framework; contrast with ground-reflected space wave. *Misconceptions:* “every ground wave is a surface wave” and “surface wave is just reflection from the ground.” *Accessibility:* text explanation and conceptual interface diagram description; no color-only cues.
- **Open questions:** (1) Confirm P.368-10’s treatment/boundary of the surface-wave component and ground-reflected space wave. (2) Quantify sensitivity to local permittivity/conductivity heterogeneity and validate against experiments. (3) Clarify the role at frequencies/paths outside the registered source scope.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-earth-ionosphere-waveguide"></a>

#### `CON-EARTH-IONOSPHERE-WAVEGUIDE` — Earth–ionosphere waveguide

- **Catalog identity:** `concept_id` `CON-EARTH-IONOSPHERE-WAVEGUIDE`; `id_status` stable; preferred English name **Earth–ionosphere waveguide**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary: VLF/LF guided propagation between conducting Earth and lower ionosphere (`ITU-P.684-8`); distinguished from the guided-mode formulation `CON-WAVEGUIDE-GUIDED-PROPAGATION` and wave-hop geometry `CON-WAVE-HOP-PROPAGATION` by scope/role.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundaries with waveguide-guided/wave-hop formulations and ionospheric ducting remain prose per Catalog row/§2.3 without creating a new edge.
- **Definition and physical explanation:** A natural waveguide propagation mode between the conducting Earth surface and the lower ionosphere in the VLF/LF range, as represented by P.684-8. It is not a structural path architecture or a tropospheric duct; it is a distinct VLF/LF guided mode.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Catalog scopes this mode to VLF/LF; no exact physical boundary established in this draft. Do not extend below-~150 kHz source scope into a universal physical cutoff.
  2. **Typical operating frequency ranges:** not separately verified; no typical amateur range asserted.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.684-8` direct, source scope field-strength prediction below about 150 kHz with waveguide methods, D-region/ground conductivity inputs; `ITU-P.527-6` context (surface electrical properties); `ITU-P.372-18` context (statistical radio-noise background 0.1 Hz–100 GHz, not receiver model).
- **Geographic, geomagnetic, temporal and environmental conditions:** lower-ionosphere/D-region and ground-conductivity conditions are source-scope inputs (P.684-8); global geography and time-varying D-region conditions affect real paths. Catalog does not record quantified geomagnetic/solar/seasonal limits here; no spatial/temporal model claim.
- **Media and environmental drivers:** lower `CON-IONOSPHERE` and Earth's surface (`CON-GROUND-ELECTRICAL-PROPERTIES`); source scope names D-region/ground conductivity. Radio-noise context P.372-18 is environmental background, not propagation medium.
- **Observables and signatures:** no `SIG-*` record assigned; VLF/LF field-strength or noise observations would need separate linked records; none created.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set.
- **Detection possibilities:** no event/detection method assessed.
- **Models and prediction methods:** P.684-8 waveguide method below ~150 kHz is direct source scope; no `MOD-*` ID or separate model role in this row. Source scope includes D-region/ground-conductivity inputs; service/amateur suitability not assessed.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.684-8; context: ITU-P.527-6, ITU-P.372-18`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited**. Limited to the VLF/LF waveguide scope and registered source evidence; no universal physical band boundary or validation claim.
- **Education notes:** *Plain language:* very-low-frequency signals can be guided between the ground and the lower ionosphere, like waves in a natural waveguide. *Accessible science:* conducting boundaries guide energy over long distances; D-region and ground conductivity matter. *Technical layer:* P.684-8 waveguide/wave-hop distinction; compare with tropospheric ducts and free-space/LOS. *Misconceptions:* “the Earth–ionosphere waveguide is the same as an atmospheric radio duct” and “wave-hop is a separate physical waveguide.” *Accessibility:* text explanation and comparison table; no color-only diagram.
- **Open questions:** (1) Verify P.684-8 definition, exact frequency-scope wording and D-region/ground-conductivity input assumptions. (2) Separate physical waveguide behavior from the model’s below-~150 kHz applicability range. (3) Characterize D-region temporal variability and observational evidence via separately registered OBS/SIG/EVD records.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-waveguide-guided-propagation"></a>

#### `CON-WAVEGUIDE-GUIDED-PROPAGATION` — Waveguide-guided propagation (VLF/LF)

- **Catalog identity:** `concept_id` `CON-WAVEGUIDE-GUIDED-PROPAGATION`; `id_status` stable; preferred English name **Waveguide-guided propagation (VLF/LF)**; aliases/abbreviations: VLF/LF waveguide-mode propagation; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary: guided waveguide-mode propagation in the Earth–ionosphere waveguide; distinguished from the waveguide medium/mode context `CON-EARTH-IONOSPHERE-WAVEGUIDE` and the wave-hop representation `CON-WAVE-HOP-PROPAGATION`.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; representation boundary with wave-hop/Earth–ionosphere waveguide remains prose per Catalog row/§2.3 without creating a new edge.
- **Definition and physical explanation:** Guided mode propagation in the Earth–ionosphere waveguide. P.684-8 supplies direct waveguide-mode support and model applicability below ~150 kHz. The Catalog explicitly warns that the model range is not a physical boundary of waveguide-guided propagation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** VLF/LF guided-mode scope; no verified physical frequency cutoff established in this draft. The below-~150 kHz value is model scope, not a physical boundary.
  2. **Typical operating frequency ranges:** not separately verified; no typical range asserted.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.684-8` direct (waveguide-mode propagation) and model (below ~150 kHz); source scope includes field-strength prediction below about 150 kHz with waveguide/wave-hop methods and D-region/ground-conductivity inputs. `ITU-P.310-11` context definitions only; not ionospheric terminology source.
- **Geographic, geomagnetic, temporal and environmental conditions:** waveguide propagation depends on the lower-ionosphere/ground-conductivity environment; local/regional and time-varying D-region conditions are applicability factors to verify. No quantified geomagnetic/solar/temporal limits in this row.
- **Media and environmental drivers:** lower ionosphere (`CON-IONOSPHERE`) and ground boundary (`CON-GROUND-ELECTRICAL-PROPERTIES`); source scope names D-region/ground conductivity.
- **Observables and signatures:** no `SIG-*` assigned; field-strength records would need separate registration.
- **Observation methods and provenance:** no `OBS-*` assigned; provenance category unset.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** `ITU-P.684-8` has both direct and model roles for this concept; model role scope is below ~150 kHz. No `MOD-*` record registered; model is low-frequency waveguide/wave-hop with D-region/ground-conductivity inputs; not validated for amateur use.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.684-8 (waveguide-mode propagation); model: ITU-P.684-8 (below ~150 kHz); context: ITU-P.310-11`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited**. Scope-limited waveguide mode; model-range caution explicit; no physical boundary or validation claim.
- **Education notes:** *Plain language:* signal energy travelling in guided modes between Earth and the lower ionosphere. *Accessible science:* the waveguide geometry constrains how VLF/LF energy propagates; source recommendations model this below a stated range. *Technical layer:* distinguish waveguide-mode formulation from wave-hop geometry and from the broader waveguide environment; don't turn a model range into a physical cutoff. *Misconceptions:* “waveguide propagation stops physically at the model's upper frequency” and “waveguide-guided propagation is the same model as wave-hop.” *Accessibility:* text-only description and range-caveat table.
- **Open questions:** (1) Verify exact P.684-8 waveguide-mode definition, boundary with wave-hop and parameter inputs. (2) Identify independent evidence (if any) outside the model frequency scope without reusing weak citations. (3) Quantify D-region/ground-conductivity input uncertainty.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-wave-hop-propagation"></a>

#### `CON-WAVE-HOP-PROPAGATION` — Wave-hop propagation (LF/VLF)

- **Catalog identity:** `concept_id` `CON-WAVE-HOP-PROPAGATION`; `id_status` stable; preferred English name **Wave-hop propagation (LF/VLF)**; aliases/abbreviations: LF/VLF wave-hop; prior working labels: none recorded.
- **Roles / dimensions:** `MODE/GEOM`. Boundary: wave-hop representation/geometry used in the ITU-P.684-8 model below ~150 kHz (model range, not a physical boundary of wave-hop propagation); contrast with `CON-WAVEGUIDE-GUIDED-PROPAGATION` guided-mode formulation and `CON-EARTH-IONOSPHERE-WAVEGUIDE` environment.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; representation boundary with waveguide-guided propagation remains prose per Catalog row/§2.3 without creating a new edge.
- **Definition and physical explanation:** A mode/geometry representation in which LF/VLF propagation is treated through successive ionospheric/ground hops in the P.684-8 framework. It is a representation/geometry, not proof that the physical path consists of discrete classical reflections; the Catalog labels the model applicability range as below ~150 kHz and explicitly says this is not a physical boundary.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** LF/VLF scope in the Catalog; no physical frequency cutoff established. The below-~150 kHz range is model scope, not a physical boundary.
  2. **Typical operating frequency ranges:** not separately verified; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.684-8` direct (wave-hop representation) and model (below ~150 kHz); source scope includes field-strength prediction below about 150 kHz with waveguide/wave-hop methods and D-region/ground-conductivity inputs.
- **Geographic, geomagnetic, temporal and environmental conditions:** model inputs include D-region/ground conductivity; propagation varies with path and lower-ionosphere conditions. No quantified geographic/temporal limits are recorded in this row.
- **Media and environmental drivers:** lower ionosphere (`CON-IONOSPHERE`) and ground boundary (`CON-GROUND-ELECTRICAL-PROPERTIES`); source scope names D-region/ground conductivity.
- **Observables and signatures:** no `SIG-*` assigned; field-strength observations would require separate linked records.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** `ITU-P.684-8` carries direct and model roles; model range below ~150 kHz, source scope field-strength prediction with D-region/ground-conductivity inputs; no `MOD-*` registered; not a validated amateur predictor.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.684-8 (wave-hop representation); model: ITU-P.684-8 (below ~150 kHz)`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited**. Scope-limited wave-hop representation; model-range/physical-boundary distinction explicit.
- **Education notes:** *Plain language:* a way of representing low-frequency propagation as a series of hops between the lower ionosphere and the ground. *Accessible science:* at LF/VLF it is used within a prediction model as a representation/geometry; P.684-8 also lists waveguide methods, and the representation alone is not a separate physical proof. *Technical layer:* P.684-8 representation below ~150 kHz; model range ≠ physical boundary; compare with guided-mode concept. *Misconceptions:* “each hop is necessarily a simple specular reflection,” “wave-hop and waveguide modes are always incompatible physical processes,” and “the ~150 kHz model limit is a hard physical cutoff.” *Accessibility:* text explanation plus table comparing representation and physical process; no color-only cues.
- **Open questions:** (1) Verify the P.684-8 wave-hop formulation and its stated physical/mathematical relationship to waveguide modes. (2) Identify evidence and limitations outside the below-~150 kHz model scope. (3) Clarify why/when wave-hop versus waveguide-mode representation is preferred, without asserting an unavailable justification.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-reflection"></a>

#### `CON-REFLECTION` — Reflection (specular/rough)

- **Catalog identity:** `concept_id` `CON-REFLECTION`; `id_status` stable; preferred English name **Reflection (specular/rough)**; aliases/abbreviations: smooth/specular reflection, rough-surface reflection/diffuse components (Catalog terminology); prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: wave returns from a boundary; smooth/specular vs rough/diffuse (P.310-11 B5–B7). Distinct from `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`, and from specific sea-surface bistatic scattering (`CON-SEA-SURFACE-BISTATIC-SCATTERING`).
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSPHERIC-LAYER-REFLECTION` `realized_by` `CON-REFLECTION` (Catalog §2.3/§10.2). No other explicit typed edge recorded for this concept.
- **Definition and physical explanation:** Wave energy returning from a boundary, including smooth/specular and rough/diffuse reflection terminology in P.310-11 B5–B7. It is a physical mechanism, not a complete path architecture or a guarantee of a single reflected ray. Surface properties determine specular versus diffuse character.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.310-11` direct definitions B5–B7 (definitions only; no prediction). `ITU-P.2146-0` context is specific to sea-surface bistatic scattering/coherent reflection up to 100 GHz, wind 0.5–25 m/s, excluding grazing; its model scope must not be generalized to all reflecting surfaces. `ITU-P.530-19` context is fixed terrestrial LOS design (multipath/fading etc.), not all amateur/terrain geometries. No model-role source assigned to general reflection in this row.
- **Geographic, geomagnetic, temporal and environmental conditions:** boundary roughness/material/surface state determine reflection character; terrain/built structures/sea surface are environment-dependent; no intrinsic geomagnetic/temporal dependence recorded. Local geometry controls specular versus diffuse returns.
- **Media and environmental drivers:** boundary media such as `CON-SEA-SURFACE`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-BUILT-ENVIRONMENT`; smooth/rough surface concept from P.310-11.
- **Observables and signatures:** no `SIG-*` assigned; reflected signal/multipath signatures would require separate linked observations; no mapping asserted.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no event/detection method assessed.
- **Models and prediction methods:** P.310-11 direct terminology; P.2146-0/P.530-19 context only, with their own limitations. No dedicated general reflection model or `MOD-*` record registered; no validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B5–B7); context: ITU-P.2146-0, ITU-P.530-19`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established** (general mechanism per P.310-11 terminology); no universal reflection coefficient or surface model asserted; sea-surface model limits remain scoped.
- **Education notes:** *Plain language:* radio energy bouncing off a surface such as ground, a building or the sea. *Accessible science:* smooth surfaces tend toward specular reflection; rough surfaces produce diffuse returns and scattering; real paths also lose energy or diffract. *Technical layer:* P.310-11 B5–B7; contrast reflection/scattering/diffraction/absorption; scope limits of P.2146-0/P.530-19. *Misconceptions:* “reflection is always a mirror-like single ray,” “sea-surface reflection coefficients apply to every surface,” and “reflection and scattering are unrelated.” *Accessibility:* text description with surface-roughness contrast table; no color-only encoding.
- **Open questions:** (1) Verify B5–B7 terminology and how smooth/rough/diffuse boundaries are defined in P.310-11. (2) Establish which model sources can support reflection on terrain/buildings/sea without misusing adjacent-service scopes. (3) Clarify quantitative transition criteria between specular and diffuse reflection via independent sources.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-diffraction"></a>

#### `CON-DIFFRACTION` — Diffraction (knife-edge/rounded/Earth curvature)

- **Catalog identity:** `concept_id` `CON-DIFFRACTION`; `id_status` stable; preferred English name **Diffraction (knife-edge/rounded/Earth curvature)**; aliases/abbreviations: knife-edge/rounded/Earth-curvature diffraction; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: obstacle/edge/Earth-curvature diffraction (P.526-16); distinct from reflection, scattering, absorption, and from geometric clearance concepts (`CON-FRESNEL-ZONE`, `CON-EARTH-CURVATURE`, `CON-LINE-OF-SIGHT`).
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary with reflection/scattering/absorption and geometry concepts remains prose per §2.2/§2.3 without creating a new edge.
- **Definition and physical explanation:** Physical mechanism by which radio waves bend/spread around obstacles, edges and curved Earth, as represented by P.526-16 diffraction models. Not a mode or path architecture by itself; it contributes to non-line-of-sight/obstructed propagation and can combine with reflection/scattering.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the mechanism; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.526-16` direct; source register scope is diffraction models for obstacle types/geometries, diffraction only, with possible need for terrain/clutter/vegetation corrections. `ITU-P.310-11` context terminology only. `ITU-P.1812-8` context is path-specific terrestrial service method 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges, not air-ground/space-Earth and not an amateur predictor. No model-role source assigned to general diffraction in this row.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on obstacle/edge geometry and terrain/clutter/vegetation corrections; local path profile matters. No intrinsic geomagnetic/temporal dependence recorded; time-varying obstacles/atmosphere need separate evidence.
- **Media and environmental drivers:** terrain/obstacles (`CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-BUILT-ENVIRONMENT`, `CON-VEGETATION`) as geometry/media interacting with the wave; Earth curvature geometry (`CON-EARTH-CURVATURE`) for curved-Earth paths.
- **Observables and signatures:** no `SIG-*` assigned; field-strength variation behind obstacles would need separate observations; no direct mapping asserted.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.526-16 is the direct registered diffraction source (models for obstacle types/geometries; diffraction only; corrections may be needed). P.1812-8 provides context only, with terrestrial-service limits; no `MOD-*` record registered; no validation/amateur-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.526-16; context: ITU-P.310-11, ITU-P.1812-8`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established** within obstacle/edge/Earth-curvature diffraction scope; not a complete path predictor, and terrain/clutter/vegetation corrections remain limits.
- **Education notes:** *Plain language:* radio waves bend around obstacles and the curved Earth rather than stopping abruptly. *Accessible science:* diffraction allows signals beyond direct geometric visibility, but loss depends on obstacle shape/clearance. *Technical layer:* P.526-16 model families; contrast with LOS direct-ray condition and Fresnel-zone geometry. *Misconceptions:* “anything beyond the horizon has no signal,” “diffraction is the same as reflection,” and “a diffraction model alone predicts every real path.” *Accessibility:* text-described obstacle diagram and comparison table; no color-only cues.
- **Open questions:** (1) Verify P.526-16 model coverage for obstacle types/geometries and its frequency/geometry assumptions. (2) Identify when terrain/clutter/vegetation corrections become material and what sources support them. (3) Establish applicability to amateur path profiles separately from fixed-service P.1812-8 context.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-scattering"></a>

#### `CON-SCATTERING` — Scattering (general physical mechanism)

- **Catalog identity:** `concept_id` `CON-SCATTERING`; `id_status` stable; preferred English name **Scattering (general physical mechanism)**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: general redistribution of wave energy by inhomogeneities/objects/surfaces; realized in specific modes. Distinct from `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-ABSORPTION`, and from named specific modes/phenomena such as `CON-TROPOSCATTER`, `CON-PRECIPITATION-SCATTER`, `CON-RAIN-SCATTER`, `CON-HYDROMETEOR-SCATTERING`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSCATTER` `realized_by` `CON-SCATTERING`; `CON-SPORADIC-E-HOP` `realized_by` `CON-SCATTERING` as applicable (Catalog §2.3/§10.2). No new edge is created.
- **Definition and physical explanation:** General physical mechanism redistributing wave energy by inhomogeneities, objects or surfaces; specific realizations are recorded in specific modes/phenomena. Catalog row is marked **general mechanism**, but direct citations are P.310-11 C27/C30 (tropospheric-scatter and precipitation-scatter terminology); the breadth of a universal general definition is a documented research question, not silently equated with proof for every medium.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the general mechanism; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 definitions C27/C30 direct, definitions only. Model-role references are scoped: P.617-6 (fixed trans-horizon radio-relay, tropospheric scatter/ducting/layer reflection; climate/geometry assumptions); P.452-18 (interference prediction above about 100 MHz incl. clear-air and hydrometeor scatter; not direct amateur forecast); P.2146-0 (sea-surface bistatic scattering up to 100 GHz, wind 0.5–25 m/s, excludes grazing; not full link model). None is a universal scattering predictor.
- **Geographic, geomagnetic, temporal and environmental conditions:** specific scattering depends on the medium/objects (atmosphere, hydrometeors, sea surface, ionosphere, terrain/objects) and their state; no general geographic/temporal condition can be assigned to the general mechanism without a specific realization. P.2146-0 wind/sea-state conditions apply only to its sea-surface scope.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-HYDROMETEORS`, `CON-SEA-SURFACE`, `CON-IONOSPHERE`, `CON-TERRAIN`, `CON-BUILT-ENVIRONMENT`; medium-specific phenomena have their own concepts.
- **Observables and signatures:** no `SIG-*` assigned; scattering signatures are realization-specific and require separate records; none invented.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.310-11 direct terminology C27/C30; P.617-6/P.452-18/P.2146-0 model references with their service/geometry/sea-state limits. No `MOD-*` registered for the general mechanism; no validation or universal applicability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (C27, C30); model: ITU-P.617-6, ITU-P.452-18, ITU-P.2146-0`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; general mechanism**. Direct source terminology is tropospheric/precipitation-scatter oriented; generality across other media must be verified via full text and specific realizations; no universal validation claim.
- **Education notes:** *Plain language:* radio energy is redistributed in many directions by irregularities, particles or surfaces rather than simply continuing or reflecting in one direction. *Accessible science:* scattering is a general mechanism; tropospheric, hydrometeor, ionospheric and sea-surface scattering are specific realizations with different physics and models. *Technical layer:* P.310-11 C27/C30 direct terms, model scopes of P.617-6/P.452-18/P.2146-0, and contrast with absorption/reflection/diffraction. *Misconceptions:* “scattering and absorption are the same,” “any scattering model applies to all media,” and “scattering always means rain scatter.” *Accessibility:* text comparison table of mechanisms and realizations; no color-only encoding.
- **Open questions:** (1) Verify whether P.310-11 C27/C30 support the full Catalog general-mechanism scope or only tropospheric/precipitation-specific terminology; if the latter, record scope limits without silently changing status (raise separate governance item if needed). (2) Compile evidence for realization-specific scattering without overgeneralizing service models. (3) Clarify boundaries among reflection, diffraction, rough-surface scattering and hydrometeor/ionospheric scattering.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-absorption"></a>

#### `CON-ABSORPTION` — Absorption (general physical mechanism)

- **Catalog identity:** `concept_id` `CON-ABSORPTION`; `id_status` stable; preferred English name **Absorption (general physical mechanism)**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: conversion of wave energy into other forms; distinct from attenuation/effects; hydrometeor scattering is separately `CON-HYDROMETEOR-SCATTERING`. Specific ionospheric absorption concepts and models belong in Family 03; gaseous attenuation/effects are Family 02.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; separation from attenuation/hydrometeor scattering remains prose per §2.2/§2.3 without creating a new edge.
- **Definition and physical explanation:** General mechanism converting radio-wave energy into other forms. It is not an effect/outcome (attenuation may combine absorption with scattering/other losses), and it is not hydrometeor scattering. Catalog row is marked **general mechanism**, with direct sources scoped to ionospheric absorption (P.531-16) and gaseous absorption (P.676-13); general breadth beyond those scopes is a research question.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the general mechanism; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.531-16 direct for ionospheric absorption aspect; source scope is satellite network planning 0.1–12 GHz or above critical to tens GHz, with warning that not all effects are equal at all frequencies and scintillation short-term limits; references GISM report P.2097. P.676-13 direct for gaseous absorption aspect; source scope 1–1000 GHz (approximate 1–350 GHz), requires pressure/temperature/water-vapour profiles/maps with spectroscopy/continuum uncertainty. P.310-11 context definitions only. No model-role source assigned to general absorption in this row.
- **Geographic, geomagnetic, temporal and environmental conditions:** real absorption depends on medium/path: ionospheric absorption depends on ionospheric conditions (Family 03); gaseous absorption depends on atmospheric pressure/temperature/water-vapour profiles (P.676-13); both vary geographically/temporally and with atmospheric state. No universal condition recorded for the general mechanism.
- **Media and environmental drivers:** `CON-ATMOSPHERE` (gases/water vapour), `CON-IONOSPHERE`; hydrometeors are a distinct medium with scattering/attenuation concepts (`CON-HYDROMETEORS`, `CON-RAIN-ATTENUATION` contrast).
- **Observables and signatures:** no `SIG-*` assigned; absorption signatures depend on medium/observation; none invented.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.531-16 and P.676-13 are direct registered sources for specific absorption aspects with their source-scope limits; P.310-11 context terminology. No `MOD-*` registered for general absorption and no universal predictor or amateur-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.531-16 (ionospheric absorption), ITU-P.676-13 (gaseous absorption); context: ITU-P.310-11`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; general mechanism**. Direct source scopes are specific (ionospheric/gaseous); no universal absorption model or claim across all media/frequencies; no validation claim.
- **Education notes:** *Plain language:* absorption is wave energy being taken up by a medium and converted to other forms, so less remains for the radio link. *Accessible science:* gases, plasma and other media can absorb; attenuation is the observed outcome and may combine absorption with scattering. *Technical layer:* contrast `CON-ABSORPTION` with `CON-RAIN-ATTENUATION`/`CON-HYDROMETEOR-SCATTERING`; cite P.531-16/P.676-13 scope limits. *Misconceptions:* “absorption and attenuation are identical,” “rain attenuation is pure absorption,” and “one absorption source applies at all frequencies/media.” *Accessibility:* text explanation and mechanism-vs-effect table; no color-only encoding.
- **Open questions:** (1) Verify whether P.531-16/P.676-13 support the general mechanism scope or only specific ionic/gaseous aspects; document scope without unapproved status changes. (2) Build explicit links to Family 02/03 absorption concepts and attenuation effects during subsequent cross-family coordination. (3) Identify independent sources if a broader general definition is desired, following Catalog source governance.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-004` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.3 Ground, terrain, near-ground and vegetation

*Source research and draft entries assembled from accepted task `PD-F01-005` output via `PD-F01-008`/`PD-F01-009`; IDs, roles, statuses and source/role strings remain as Catalog §10.2.*

<a id="con-ground-electrical-properties"></a>

#### `CON-GROUND-ELECTRICAL-PROPERTIES` — Ground conductivity/permittivity

- **Catalog identity:** `concept_id` `CON-GROUND-ELECTRICAL-PROPERTIES`; `id_status` stable; preferred English name **Ground conductivity/permittivity**; aliases/abbreviations: ground conductivity, ground permittivity; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: electrical characteristics of the Earth surface, including conductivity/permittivity; not a propagation mechanism or `CON-GROUND-WAVE` itself. It is an environmental medium property feeding ground-wave and near-ground propagation.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; medium interplay remains prose without creating a new edge.
- **Definition and physical explanation:** Complex electrical characteristics (conductivity/permittivity) of Earth-surface materials, with P.527-6 covering water, sea, ice, soil and vegetation up to 1000 GHz (below-30 MHz attachment in source scope); P.832-4 provides a coarse global conductivity atlas for P.368. Local/geological heterogeneity is unresolved; a single uniform value is not assumed.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no generic physical frequency cutoff recorded; not established here. Source/data scope differs across materials and methods.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.527-6` direct source scope covers permittivity/conductivity up to 1000 GHz with below-30 MHz attachment, local heterogeneity unresolved; `ITU-P.832-4` model reference is a coarse global atlas with local/geological variation; `ITU-P.368-10` context model/source scope 10 kHz–30 MHz where local ground data matter.
- **Geographic, geomagnetic, temporal and environmental conditions:** strongly local and regional (soil, rock, water, sea, ice, vegetation cover, geology); atlas resolution is coarse. No intrinsic geomagnetic/temporal dependence recorded. Seasonal/weather changes of surface properties are not quantified in this draft.
- **Media and environmental drivers:** Earth-surface medium itself (`MED`), related to `CON-TERRAIN`, `CON-SEA-SURFACE` and `CON-VEGETATION`; residual ground-water/ice conditions would need explicit inputs.
- **Observables and signatures:** no `SIG-*` assigned; surface electrical measurements would need separate OBS/SIG records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set. Atlas values are model/data guidance, not direct observations of every path.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.832-4 (model) atlas guidance; P.368-10 (context) uses ground dependence in ground-wave prediction; P.527-6 direct data/characteristics source (not a propagation predictor). No `MOD-*` registered; no validation/amateur-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.527-6; model: ITU-P.832-4; context: ITU-P.368-10`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; local variability**. Coarse atlas and unresolved local heterogeneity remain; no uniform-Earth assumption or exact local value asserted.
- **Education notes:** *Plain language:* how well the ground stores/dissipates electric fields, affecting radio waves near the surface. *Accessible science:* conductivity and permittivity vary with material and moisture; maps are approximations. *Technical layer:* P.527-6 direct properties, P.832-4 coarse atlas, P.368-10 context. *Misconceptions:* “ground conductivity is one global constant” and “an atlas value is exact for my antenna site.” *Accessibility:* text explanation + qualitative material table; no color-only cues.
- **Open questions:** (1) Verify P.527-6 frequency/material scope and local variability caveats in full text. (2) Quantify atlas error versus local measurements and path sensitivity. (3) Determine which environmental/temporal variables (moisture, freezing, sea state) require explicit Family 01 inputs and sources.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-terrain"></a>

#### `CON-TERRAIN` — Terrain / digital topography

- **Catalog identity:** `concept_id` `CON-TERRAIN`; `id_status` stable; preferred English name **Terrain / digital topography**; aliases/abbreviations: terrain, digital topography; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: terrain/topographic representation and path profiles; not a propagation mechanism, not automatically a passive object, and not generic clutter/vegetation. Established scope is limited to topographic-data/terrain representation; obstruction/shadowing diffraction geometry is context/model and remains scope-limited.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary with `CON-PATH-PASSIVE-OBJECT` is an exclusion rule in Catalog §6.2, not a registered typed edge (no new edge created).
- **Definition and physical explanation:** Terrain/topographic data describing Earth-surface form and propagation path profiles. Direct sources P.1058-2/P.1511-3 provide topographic database/data guidance (P.1058-2 digital topographic databases with older data-format guidance and resolution/accuracy limits; P.1511-3 Earth-space topography, not clutter/vegetation). Obstruction/shadowing physics is represented only via diffraction model/context (`P.526-16`, `P.1812-8`), not established as direct terrain physics in this row.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** topographic representation itself has no recorded physical frequency cutoff; diffraction interaction frequency dependence is not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.1058-2 direct with resolution/accuracy limits; P.1511-3 direct Earth-space topography (not clutter/vegetation); P.1812-8 model reference is path-specific terrestrial 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges, not air-ground/space-Earth; P.526-16 context diffraction only, terrain/clutter/vegetation corrections may be needed. These are source/model scopes, not physical boundaries.
- **Geographic, geomagnetic, temporal and environmental conditions:** terrain is geographically/path-specific; digital data resolution, accuracy and representation affect results; Earth-space versus terrestrial data contexts differ. Surface/land cover changes and temporal terrain changes are not quantified in this row; no geomagnetic dependence recorded.
- **Media and environmental drivers:** terrain as `MED`, related to `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN-ROUGHNESS`, `CON-VEGETATION`, `CON-BUILT-ENVIRONMENT`; interactions through diffraction/clearance geometry.
- **Observables and signatures:** no `SIG-*` assigned. Digital elevation/topographic datasets are inputs, not an operational `OBS-*` propagation observation; no mapping claimed.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set; topographic data provenance/resolution/accuracy must be carried as geometry provenance in later applications.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.1812-8 model (terrestrial service scope) uses terrain-specific inputs; P.526-16 context for diffraction geometry; P.1058-2/P.1511-3 direct source keys for topographic data/representation. No `MOD-*` registered; no amateur-suitability/validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.1058-2, ITU-P.1511-3 (topographic databases/data); model: ITU-P.1812-8; context: ITU-P.526-16`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; topographic-data scope; obstruction/shadowing context-limited**. Do not present terrain data as complete physical characterization of clutter or obstruction; diffraction interaction evidence remains limited.
- **Education notes:** *Plain language:* digital maps/heights of the ground used to describe the shape of a radio path. *Accessible science:* terrain profiles show hills/valleys and clearance; diffraction around terrain affects beyond-LOS paths. *Technical layer:* distinguish topographic-data scope from diffraction model/context; note resolution/accuracy caveats. *Misconceptions:* “terrain data includes all buildings and trees” and “topography alone predicts obstruction loss.” *Accessibility:* text explanation and path-profile table; no color-only cues.
- **Open questions:** (1) Verify P.1058-2/P.1511-3 resolution/accuracy statements and intended path types in full text. (2) Identify independent evidence for terrain diffraction/obstruction beyond context/model references without overstating. (3) Clarify data provenance/resolution requirements for Family 01 and future implementation inputs.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-terrain-roughness"></a>

#### `CON-TERRAIN-ROUGHNESS` — Terrain irregularity

- **Catalog identity:** `concept_id` `CON-TERRAIN-ROUGHNESS`; `id_status` stable; preferred English name **Terrain irregularity**; aliases/abbreviations: terrain roughness; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: statistical terrain variation (P.310-11 B8), affecting diffraction/clutter; distinct from `CON-TERRAIN` (topographic representation), a specific obstacle, or `CON-CLUTTER-LOSS` effect.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary remains prose without creating a new edge.
- **Definition and physical explanation:** An environmental/medium characterization of statistical terrain variation/irregularity, P.310-11 B8. It affects diffraction/clutter processes but is not itself a loss effect; quantitative statistical parameters are not asserted in this draft.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established here.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct B8 is definitions only, no prediction. P.526-16 context is diffraction models (diffraction only; terrain/clutter/vegetation corrections may be needed). No model-role source assigned to terrain roughness in this row and no `MOD-*` registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** local/regional terrain morphology and the scale of variation matter; statistical characterization depends on data/resolution. No intrinsic geomagnetic/temporal dependence recorded; vegetation/land-use changes not quantified here.
- **Media and environmental drivers:** `CON-TERRAIN` underlying terrain medium; influences `CON-DIFFRACTION`, `CON-CLUTTER-LOSS` and path clearance.
- **Observables and signatures:** no `SIG-*` assigned; terrain-derived statistical parameters would be geometric/data inputs, not operational observations; none registered.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.310-11 direct terminology; P.526-16 context only; no dedicated terrain-roughness model or `MOD-*` registered; no validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B8); context: ITU-P.526-16`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established** in terminology/statistical-variation scope; no numerical parameterization or path-loss prediction asserted.
- **Education notes:** *Plain language:* how bumpy/irregular the terrain is, treated statistically rather than as one hill. *Accessible science:* terrain irregularity affects how radio waves diffract and clutter; different terrains/path scales need suitable data. *Technical layer:* P.310-11 B8 terminology; contrast terrain representation, roughness statistics and diffraction/clutter effects. *Misconceptions:* “roughness is a fixed terrain class” and “roughness is the same as clutter loss.” *Accessibility:* text description with qualitative table; no color-only cues.
- **Open questions:** (1) Verify B8 definition and any statistical parameters/units in P.310-11. (2) Identify how P.526-16/P.1812-8 or other registered sources use terrain roughness, without inventing citations. (3) Determine data-resolution requirements for statistical terrain characterization.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-near-ground-propagation"></a>

#### `CON-NEAR-GROUND-PROPAGATION` — Near-ground propagation / height gain

- **Catalog identity:** `concept_id` `CON-NEAR-GROUND-PROPAGATION`; `id_status` stable; preferred English name **Near-ground propagation / height gain**; aliases/abbreviations: height gain, near-ground propagation; prior working labels: none recorded.
- **Roles / dimensions:** `ENV`. Boundary: antenna-height/ground-proximity effects on ground wave, reflection, diffraction and Fresnel illumination; site-specific. It is an environment/reception-context concept, not a loss effect or a mode by itself.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; its site/height-effect boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Effects of antenna height above ground and proximity to the ground on ground wave, reflection, diffraction and Fresnel illumination, with site-dependent behavior. The Catalog marks the direct definition/physics source **pending**; no direct source is registered and the row is **Research-pending** (`research_pending`).
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established; no direct physical scope available. Context sources cover different bands and must not be treated as a near-ground frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** context only — P.368-10 ground-wave source scope 10 kHz–30 MHz; P.527-6 surface electrical properties up to 1000 GHz with below-30 MHz attachment; P.1812-8 terrestrial service method 30 MHz–6 GHz (0.25–~3000 km, p/pL ranges), not air-ground/space-Earth; P.2108-2 statistical clutter loss 30 MHz–100 GHz, local clutter data better. A direct height-gain/near-ground definition source is **required**; no model-role source assigned.
- **Geographic, geomagnetic, temporal and environmental conditions:** explicitly **site-specific** (Catalog): antenna height/ground proximity, local ground properties and surrounding terrain/clutter/vegetation matter. No verified general geographic, geomagnetic or temporal model exists in this row; site-specific variation must not be flattened into one universal curve.
- **Media and environmental drivers:** ground surface (`CON-GROUND-ELECTRICAL-PROPERTIES`), terrain/terrain roughness, vegetation/built clutter, and antenna/site geometry (environment/reception context); no direct causal links are elevated to established physics here.
- **Observables and signatures:** no `SIG-*` assigned; height-dependent field-strength measurements would need separate linked records; not created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set. Site measurements would require site/geometry/calibration provenance if later registered.
- **Detection possibilities:** no detection method assessed; the concept is an effect/context, not an event.
- **Models and prediction methods:** only context sources listed above; **no direct source and no model-role source** in the Catalog row. No `MOD-*` registered; do not infer a height-gain model or validation from context sources.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `context: ITU-P.368-10, ITU-P.527-6, ITU-P.1812-8, ITU-P.2108-2; pending: direct height-gain/near-ground definition source required`. Full text unverified; pending gap preserved.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (site-dependent; direct source required)**. Must remain pending unless an adequate direct source is verified and governance updated; do not relabel context as direct or claim capability.
- **Education notes:** *Plain language:* how high an antenna is above the ground changes the signal, especially very near the surface. *Accessible science:* antenna height/proximity can change ground-wave, reflected, diffracted and Fresnel-zone effects; the effect is site-specific. *Technical layer:* clear evidence-status notice—only context sources are registered, so teaching content must label the direct physics definition as pending/research, not established in this row. *Misconceptions:* “height gain is one universal number,” “context ground-wave/clutter methods define near-ground height gain,” and “missing evidence means no effect.” *Accessibility:* text explanation and explicit evidence-status table; no color-only cues.
- **Open questions:** (1) Identify and verify a direct scientific definition/physics source for height gain/near-ground propagation; if none meets Catalog rules, retain research-pending. (2) Define site/ground/antenna-height geometry and separate interactions (ground wave vs reflection/diffraction/Fresnel). (3) Determine whether any registered context source supports a scoped model (then raise governance update separately), rather than silently reclassifying it now.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-vegetation"></a>

#### `CON-VEGETATION` — Vegetation

- **Catalog identity:** `concept_id` `CON-VEGETATION`; `id_status` stable; preferred English name **Vegetation**; aliases/abbreviations: foliage/canopy environment; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: vegetation/foliage/canopy as a physical propagation medium/environment with attenuation, scattering and depolarization context; distinct from `CON-VEGETATION-ATTENUATION` (effect), `CON-CLUTTER-LOSS` (clutter effect) and specific mechanisms like absorption/scattering.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary with attenuation/effects remains prose without creating a new edge.
- **Definition and physical explanation:** Vegetation/foliage/canopy environment acting as a propagation medium and contributing attenuation, scattering and depolarization context (Catalog row). P.833-10 is direct for the vegetation propagation medium and model reference for vegetation attenuation models/fade dynamics/delay spread data; P.2108-2 context is statistical clutter loss, not direct vegetation proof. Empirical/site-dependent.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency cutoff recorded; not established here.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.833-10 direct (vegetation medium) and model; source scope: vegetation attenuation models, fade dynamics, delay spread data; site/species/season/weather dependent. P.2108-2 context: clutter loss 30 MHz–100 GHz, statistical, local clutter data better; not direct vegetation. No model-role source beyond P.833-10; no `MOD-*`.
- **Geographic, geomagnetic, temporal and environmental conditions:** strongly site/species/season/weather dependent (P.833-10 registered limitation); canopy conditions may change seasonally/with weather; no geomagnetic dependence recorded. Local vegetation structure matters.
- **Media and environmental drivers:** vegetation as `MED`; related `CON-TERRAIN`, `CON-VEGETATION-ATTENUATION`, `CON-ABSORPTION`, `CON-SCATTERING`, `CON-DEPOLARIZATION`, and clutter concept `CON-CLUTTER-LOSS`.
- **Observables and signatures:** no `SIG-*` assigned; attenuation/fade/delay/depolarization signatures would need separate evidence records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.833-10 has direct and model roles; scope is vegetation attenuation models, fade dynamics, delay spread data with site/species/season/weather dependence; P.2108-2 context is clutter loss, not a vegetation-specific proof; no `MOD-*` record or amateur-suitability/validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.833-10 (vegetation propagation medium); model: ITU-P.833-10; context: ITU-P.2108-2`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; empirical/site-dependent**. Not a universal vegetation loss value; model limits and context clutter distinction remain.
- **Education notes:** *Plain language:* trees, crops and foliage are a medium that can weaken, scatter or change polarization of radio signals. *Accessible science:* the effect depends on species, moisture, season, path length and weather; it is more than a simple constant loss. *Technical layer:* P.833-10 medium/model scope; contrast P.2108-2 clutter context; distinguish vegetation medium from attenuation effect. *Misconceptions:* “vegetation loss is the same everywhere/year-round,” “clutter loss is a vegetation measurement,” and “vegetation only absorbs.” *Accessibility:* text explanation + qualitative factor table (species/season/weather/path); no color-only cues.
- **Open questions:** (1) Verify P.833-10 exact scope/frequency/path types and species/season/weather limitations. (2) Separate attenuation, scattering and depolarization evidence without inventing mechanisms. (3) Determine when clutter-loss methods are appropriate vs vegetation-specific data; do not substitute one for the other.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-vegetation-attenuation"></a>

#### `CON-VEGETATION-ATTENUATION` — Vegetation attenuation

- **Catalog identity:** `concept_id` `CON-VEGETATION-ATTENUATION`; `id_status` stable; preferred English name **Vegetation attenuation**; aliases/abbreviations: foliage attenuation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: attenuation/fade/delay effects through vegetation, P.833-10; channel effect/outcome, distinct from vegetation medium (`CON-VEGETATION`), mechanisms (absorption/scattering/depolarization), and `CON-CLUTTER-LOSS`.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; effect boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Channel attenuation/fade/delay effect of propagation through vegetation; Catalog scope explicitly includes attenuation/fade/delay effects linked to P.833-10. It is an effect/outcome concept, not the vegetation medium itself or a mechanism; P.833-10 provides vegetation attenuation models, fade dynamics and delay spread data, with site/species/season/weather dependence.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established here.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.833-10 direct (attenuation in vegetation) and model; source scope vegetation attenuation models/fade dynamics/delay spread data; site/species/season/weather dependent. No frequency range given in Catalog §12 for P.833-10; do not invent one. No other source assigned to this row; no `MOD-*` registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** empirical/site-dependent through vegetation species, structure, season and weather; temporal changes matter; no geomagnetic dependence recorded. Path geometry through canopy also matters.
- **Media and environmental drivers:** `CON-VEGETATION` medium, `CON-TERRAIN`, local weather/seasonal canopy state; mechanisms include absorption/scattering/depolarization context (Catalog row for vegetation), not fully separated here.
- **Observables and signatures:** no `SIG-*` assigned; attenuation/fade/delay observations would need separate linked records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed; an attenuation effect is not an event detection method.
- **Models and prediction methods:** P.833-10 direct and model; vegetation attenuation models/fade dynamics/delay spread; site/species/season/weather limitations. No `MOD-*` or validation/service-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.833-10 (attenuation in vegetation); model: ITU-P.833-10`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited**. Site/species/season/weather dependence and model/data limits preserved; no universal dB loss or validation claim.
- **Education notes:** *Plain language:* vegetation makes a radio signal weaker as it passes through leaves/trunks/crops, and can also produce fading or delay spread. *Accessible science:* it is an outcome affected by vegetation type, moisture, season and weather, not a single constant number. *Technical layer:* P.833-10 scope; distinguish vegetation medium vs attenuation effect vs absorption/scattering mechanisms. *Misconceptions:* “vegetation attenuation is always one fixed loss per tree,” “it applies unchanged year-round,” and “it is the same as clutter loss.” *Accessibility:* text explanation + factor table; no color-only cues.
- **Open questions:** (1) Verify P.833-10 frequency/path scope, attenuation/fade/delay metrics and environmental limits from full text. (2) Clarify decomposition of attenuation into absorption/scattering/depolarization using independent evidence, without inventing citations. (3) Establish how seasonal/species variability should be represented in future applicability tables.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-005` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.4 Built environment, shielding and obstacles

*Source research and draft entries assembled from accepted task `PD-F01-006` output via `PD-F01-008`/`PD-F01-009`; IDs, roles, statuses and source/role strings remain as Catalog §10.2.*

<a id="con-built-environment"></a>

#### `CON-BUILT-ENVIRONMENT` — Buildings, indoor and clutter environment

- **Catalog identity:** `concept_id` `CON-BUILT-ENVIRONMENT`; `id_status` stable; preferred English name **Buildings, indoor and clutter environment**; aliases/abbreviations: built/indoor/clutter environment; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: buildings/urban/indoor structures and clutter as a physical propagation medium/environment; distinct from effects (`CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`) and mechanisms. Not automatically a `CON-PATH-PASSIVE-OBJECT`; §6.2 states buildings/walls/ordinary structures are environment + geometry + mechanisms unless an explicitly identifiable discrete passive relay object is evidenced.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; Catalog §6.2 exclusion from automatic `CON-PATH-PASSIVE-OBJECT` is an exclusion rule, not a registered typed edge (no new edge created).
- **Definition and physical explanation:** The built environment comprises buildings, indoor/urban structures and clutter that affect radio propagation through material/structure interactions and clutter. `ITU-P.2040-4` directly supports building-material/structure effects (1 MHz–450 GHz); P.2109-2/P.2108-2/P.1238-13 are model references for building entry loss/indoor propagation, clutter loss and indoor/RLAN planning within their source scopes. Empirical/site-dependent.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency cutoff recorded for the medium; not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.2040-4 direct source scope 1 MHz–450 GHz, material data/model uncertainty and not full building stock; P.2109-2 model scope 80 MHz–100 GHz statistical building entry loss, not site-specific, sharing/compatibility-oriented; P.2108-2 model scope 30 MHz–100 GHz statistical clutter loss, local clutter data better; P.1238-13 model scope indoor/RLAN 300 MHz–450 GHz, not outdoor long paths, includes indoor loss/delay/polarization/siting/movement/materials. Ranges are source/model scope, not physical boundaries.
- **Geographic, geomagnetic, temporal and environmental conditions:** strongly empirical/site-dependent: building materials/geometry, indoor vs outdoor, urban clutter density and local layout; P.2040-4 warns not full building stock, P.2108-2 notes local clutter data better. Indoor movement/siting context in P.1238-13; temporal changes require explicit data. No geomagnetic dependence recorded.
- **Media and environmental drivers:** built structures/clutter as `MED`; related media `CON-TERRAIN`, `CON-VEGETATION`, `CON-SEA-SURFACE`; relevant effects `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN`.
- **Observables and signatures:** no `SIG-*` assigned; indoor/outdoor signal or material measurements would require separate linked records; no mapping invented.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.2040-4 direct material/structure source; P.2109-2/P.2108-2/P.1238-13 model references with their scoped limits. No `MOD-*` registered for the built-environment concept; no service-vs-amateur suitability or validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.2040-4 (building materials/structures); model: ITU-P.2109-2, ITU-P.2108-2, ITU-P.1238-13`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; empirical/site-dependent**. Limited to material/structure/indoor/clutter environment scope; not a universal building-stock model and not automatically a passive object.
- **Education notes:** *Plain language:* buildings, walls, indoor spaces and urban clutter all affect radio paths differently from open air. *Accessible science:* materials reflect/absorb/transmit and structures create entry loss, indoor multipath and clutter; results depend on actual site/material. *Technical layer:* direct P.2040-4 material effects; model scopes P.2109-2/P.2108-2/P.1238-13; contrast medium vs loss effects. *Misconceptions:* “one building-loss number covers all buildings,” “indoor models apply to long outdoor paths,” and “any building is automatically a passive relay object.” *Accessibility:* text explanation + qualitative environment/material table; no color-only cues.
- **Open questions:** (1) Verify P.2040-4 material scope/uncertainty and whether building stock extrapolation is supported. (2) Coordinate boundary with Family 06 effects and Family 04 passive-object exclusion. (3) Identify site/material data required for any future applicability table without inventing field data.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-006` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-building-entry-loss"></a>

#### `CON-BUILDING-ENTRY-LOSS` — Building entry loss

- **Catalog identity:** `concept_id` `CON-BUILDING-ENTRY-LOSS`; `id_status` stable; preferred English name **Building entry loss**; aliases/abbreviations: building penetration/entry loss; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: statistical building entry loss effect (`ITU-P.2109-2`), not the built-environment medium, not clutter loss, and not a site-specific prediction of a particular building.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; effect boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Channel effect of loss when a signal enters a building; Catalog scope is statistical building entry loss per P.2109-2, with a statistical method covering 80 MHz–100 GHz and explicitly not site-specific (sharing/compatibility-oriented statistical method). It is an effect/outcome, not a single material mechanism.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical cutoff asserted; the 80 MHz–100 GHz bound is the registered method's applicability scope, not a physical boundary.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.2109-2 direct (building entry loss) and model (80 MHz–100 GHz statistical method); explicit **not site-specific**; source register describes sharing/compatibility-oriented statistical method; 80 MHz–100 GHz is model scope, not physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** statistical/not site-specific; actual building entry loss depends on building materials/structure/frequency/geometry (P.2040-4 material context is in built environment, not a direct row source here). No geomagnetic/temporal dependence recorded for the statistical method; site/building variation not resolved.
- **Media and environmental drivers:** building envelope/built environment (`CON-BUILT-ENVIRONMENT`), materials/structures (`ITU-P.2040-4` related context), indoor/outdoor transition; contrast `CON-CLUTTER-LOSS`.
- **Observables and signatures:** no `SIG-*` assigned; building entry attenuation measurements would need separate linked records; not created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.2109-2 direct/model; statistical method, not site-specific, sharing/compatibility-oriented; no `MOD-*` registered; no independent validation/amateur-suitability claim. No site-specific building prediction asserted.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.2109-2 (building entry loss); model: ITU-P.2109-2 (80 MHz–100 GHz statistical method)`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; not site-specific**. Statistical effect only; cannot claim exact loss for a particular building or a universal frequency boundary.
- **Education notes:** *Plain language:* the extra loss when a radio signal passes from outside into a building. *Accessible science:* walls/windows/materials and building geometry attenuate/reflect/scatter signals; a statistical model gives an aggregate description, not an exact building measurement. *Technical layer:* P.2109-2 direct/model; 80 MHz–100 GHz method scope; not site-specific; contrast clutter/built environment. *Misconceptions:* “the method tells me the exact loss for my house,” “entry loss covers outdoor clutter,” and “the method's frequency range is where building loss physically exists only.” *Accessibility:* text explanation and qualitative factors table; no color-only cues.
- **Open questions:** (1) Verify P.2109-2 statistical assumptions/limitations and applicability distribution from full text. (2) Identify independent site-specific evidence vs statistical scope; do not overstate. (3) Clarify relation to indoor propagation (P.1238-13) and built-environment material data (P.2040-4) in integration.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-006` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-clutter-loss"></a>

#### `CON-CLUTTER-LOSS` — Clutter loss

- **Catalog identity:** `concept_id` `CON-CLUTTER-LOSS`; `id_status` stable; preferred English name **Clutter loss**; aliases/abbreviations: clutter attenuation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: statistical clutter attenuation effect (`ITU-P.2108-2`), not a medium, not a specific building-entry loss, not vegetation attenuation, and not automatically terrain diffraction.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; effect boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Channel effect of statistical clutter loss/attenuation, with P.2108-2 as direct/model reference; source scope 30 MHz–100 GHz, statistical, with local clutter data preferred. It is an aggregate statistical loss effect, not a universal exact prediction of local clutter.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary established; 30 MHz–100 GHz is the registered model/source scope, not a physical cutoff.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.2108-2 direct (clutter loss) and model (30 MHz–100 GHz statistical method); source register notes statistical method and local clutter data better; 30 MHz–100 GHz is method scope, not physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** clutter depends on local/regional environment (urban, suburban, terrain/vegetation/built clutter) and geometry; method is statistical, local data better. No intrinsic geomagnetic/temporal dependence recorded; changes in local clutter/morphology require updated data.
- **Media and environmental drivers:** built/urban environment (`CON-BUILT-ENVIRONMENT`), vegetation (`CON-VEGETATION`), terrain (`CON-TERRAIN`), local clutter structures; effect concept distinct from those media.
- **Observables and signatures:** no `SIG-*` assigned; local clutter-loss measurements or path-loss observations would need separate evidence records; none invented.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.2108-2 direct/model, statistical 30 MHz–100 GHz, local clutter data better; no `MOD-*` registered; no validation/amateur-suitability claim; no site-specific measurement claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.2108-2 (clutter loss); model: ITU-P.2108-2 (30 MHz–100 GHz statistical method)`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; statistical**. Statistical effect; local data may improve/change estimates; method frequency range not a physical boundary; no universal clutter value.
- **Education notes:** *Plain language:* extra weakening of a radio signal caused by nearby buildings, vegetation or other clutter. *Accessible science:* clutter scatters/blocks energy depending on local environment; statistical methods describe aggregate loss rather than each tree/building. *Technical layer:* P.2108-2 direct/model, 30 MHz–100 GHz method scope, comparison with building entry loss/vegetation attenuation. *Misconceptions:* “clutter loss is a fixed terrain constant,” “clutter loss is the same as building entry loss,” and “the method knows my exact local clutter.” *Accessibility:* text explanation + environment-factor table; no color-only cues.
- **Open questions:** (1) Verify P.2108-2 statistical scope and local-data caveats from full text. (2) Determine how local clutter data should supersede statistical defaults without inventing measurements. (3) Coordinate with Family 06 effects and Family 01 vegetation/built/terrain entries to prevent duplicate definitions.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-006` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-site-shielding"></a>

#### `CON-SITE-SHIELDING` — Site shielding / site shielding factor

- **Catalog identity:** `concept_id` `CON-SITE-SHIELDING`; `id_status` stable; preferred English name **Site shielding / site shielding factor**; aliases/abbreviations: site shielding factor; prior working labels: none recorded.
- **Roles / dimensions:** `ENV`. Boundary: local obstruction/shielding of signals/interference at a site; environmental/site context (P.310-11 B10/B11). It is not a propagation mechanism, not automatically a passive object architecture, and not the same as statistical clutter loss or building entry loss.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Site shielding/site shielding factor describes local obstruction/shielding of signals or interference around a station/site, using P.310-11 B10/B11 terminology. It is a site-specific environmental context factor, not a universal path-loss model and not an identifiable passive relay object by default.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct B10/B11; definitions only, no prediction, not ionospheric terminology source. No model-role source or `MOD-*` registered for site shielding in this row; no universal numerical shielding factor asserted.
- **Geographic, geomagnetic, temporal and environmental conditions:** explicitly **site-specific**: local terrain, buildings, vegetation and obstruction geometry around the station/site determine shielding; location/azimuth/path geometry matter. No intrinsic geomagnetic/temporal dependence recorded; local changes would require re-evaluation.
- **Media and environmental drivers:** local built structures (`CON-BUILT-ENVIRONMENT`), terrain (`CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`), vegetation (`CON-VEGETATION`), site geometry; environmental/reception context `ENV`.
- **Observables and signatures:** no `SIG-*` assigned; site shielding/interference measurements would require separate OBS/SIG records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.310-11 direct terminology only; no model-role source, no `MOD-*`, no prediction/validation claim; a site shielding factor is not registered as a universal numerical function here.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B10, B11)`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; site-specific**. Definitional concept only in this draft; no universal factor, model, or site guarantee.
- **Education notes:** *Plain language:* how much a particular location is shielded from signals or interference by nearby obstacles. *Accessible science:* surrounding terrain/buildings/foliage can block or redirect energy differently for different directions; it is site-specific, not a global constant. *Technical layer:* P.310-11 B10/B11; distinguish from clutter loss (statistical effect), building entry loss and terrain diffraction. *Misconceptions:* “site shielding is one universal attenuation value,” “every obstruction is a passive relay object,” and “shielding is identical to clutter loss.” *Accessibility:* text explanation + site-factor checklist; no color-only cues.
- **Open questions:** (1) Verify B10/B11 definitions, factor conventions and whether any frequency/geometry caveats are stated in P.310-11. (2) Identify how site shielding differs operationally from clutter/obstruction loss without inventing formulas. (3) Determine what site/geometry evidence would be needed for a future scoped assessment.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-006` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-obstacle-gain"></a>

#### `CON-OBSTACLE-GAIN` — Obstacle gain

- **Catalog identity:** `concept_id` `CON-OBSTACLE-GAIN`; `id_status` stable; preferred English name **Obstacle gain**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM/EFF`. Boundary: field enhancement by an isolated obstacle (P.310-11 B9); specific geometry effect, distinct from loss/attenuation concepts and from the general diffraction/reflection mechanisms. Not automatically a passive-object path architecture.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; geometry/effect boundary remains prose without creating a new edge.
- **Definition and physical explanation:** A geometry/effect concept describing field enhancement by an isolated obstacle, with P.310-11 B9 as direct definitional source. Unlike loss terms, it concerns enhancement under specific obstacle geometry; it is not a general propagation mode or a promise that obstacles always enhance signals.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft.
  2. **Typical operating frequency ranges:** not established; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct B9, definitions only, no prediction; specific geometry scope. No model-role source or `MOD-*` registered; no general predictor/validation claim.
- **Geographic, geomagnetic, temporal and environmental conditions:** **specific geometry**: depends on isolated obstacle shape/position/path geometry and alignment; not a universal geographic/geomagnetic/temporal property. Environmental/physical obstacle conditions would need explicit geometry/evidence.
- **Media and environmental drivers:** isolated obstacle geometry; related `CON-DIFFRACTION`, `CON-TERRAIN`, `CON-BUILT-ENVIRONMENT`, `CON-REFLECTION`, `CON-MULTIPATH`; ordinary terrain/buildings remain environment + geometry + mechanisms per §6.2, not automatically passive relay objects.
- **Observables and signatures:** no `SIG-*` assigned; field-enhancement observations would need separate linked records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.310-11 direct terminology only; no model-role source, no `MOD-*`, no universal obstacle-gain predictor or validation claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B9)`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; specific geometry**. Definitional concept only; no general claim that obstacles enhance signals or that site transmission is validated.
- **Education notes:** *Plain language:* under particular geometry, an isolated obstacle can make the field stronger at a receiver rather than only blocking it. *Accessible science:* diffraction/scattering around an obstacle can create enhancement in some locations; it is geometry-specific. *Technical layer:* P.310-11 B9; contrast diffraction loss, reflection/multipath and clutter loss. *Misconceptions:* “obstacles always weaken signals,” “obstacle gain is a general path model,” and “any hill/building is a passive relay object.” *Accessibility:* text explanation + geometry caveat table; no color-only cues.
- **Open questions:** (1) Verify B9 definition and the geometric conditions/limits stated in P.310-11. (2) Identify independent evidence for when obstacle enhancement occurs vs diffraction/reflection/multipath, without inventing citations. (3) Clarify boundary with passive-object architecture and built/terrain media in cross-family coordination.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-006` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.5 Sea surface, coupling and beam effects

*Source research and draft entries assembled from accepted task `PD-F01-007` output via `PD-F01-008`/`PD-F01-009`; IDs, roles, statuses and source/role strings remain as Catalog §10.2.*

<a id="con-sea-surface"></a>

#### `CON-SEA-SURFACE` — Sea surface / maritime environment

- **Catalog identity:** `concept_id` `CON-SEA-SURFACE`; `id_status` stable; preferred English name **Sea surface / maritime environment**; aliases/abbreviations: maritime environment, sea surface; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: wind/roughness-dependent sea-surface/maritime environment; not a propagation mechanism, not free space, not automatically a passive object. Catalog defers other sea-surface propagation characteristics to Family 02; direct model evidence here is limited to P.2146-0 sea-surface scattering/coherent reflection.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary with `CON-PATH-PASSIVE-OBJECT` is an exclusion rule in Catalog §6.2, not a registered typed edge (no new edge created).
- **Definition and physical explanation:** The sea surface as a wind/roughness-dependent maritime propagation medium/environment. Catalog scope explicitly limits the direct evidence to P.2146-0 sea-surface bistatic scattering/coherent reflection (≤100 GHz, wind 0.5–25 m/s, non-grazing); other sea-surface propagation characteristics are deferred to Family 02. It is a medium/environment concept, not just a boundary or a loss effect.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft. P.2146-0's ≤100 GHz is model scope, not a physical limit of the sea surface.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.2146-0 direct/model limited to sea-surface bistatic scattering/coherent reflection up to 100 GHz, wind 0.5–25 m/s, excludes grazing, sea-state/wind inputs, not full link model. Context P.1546-6: terrestrial point-to-area 30 MHz–4 GHz up to 1000 km/heights <3000 m, broadcast/land-mobile emphasis, not air-ground/space-Earth; context P.528-5: aeronautical 100 MHz–30 GHz, not passive ground-ground aircraft scatter. Context sources do not define or validate sea-surface propagation generally.
- **Geographic, geomagnetic, temporal and environmental conditions:** wind-dependent and sea-state/roughness-dependent; the registered direct evidence excludes grazing incidence and wind outside 0.5–25 m/s. Spatial/temporal weather/sea-state variability matters; no geomagnetic dependence recorded. Maritime geography matters but no geographic range is inventoried in Catalog.
- **Media and environmental drivers:** sea surface as `MED`; wind/roughness and sea state are source-scope inputs; related concepts include `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-REFLECTION`, `CON-MULTIPATH`; other maritime/atmospheric aspects belong to Family 02 coordination.
- **Observables and signatures:** no `SIG-*` assigned; sea-clutter/sea-surface signal observations would need separate records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.2146-0 direct/model with explicit scope/limits (up to 100 GHz, wind 0.5–25 m/s, excludes grazing, not full link model); P.1546-6 and P.528-5 context only with their own service limits. No general sea-surface propagation predictor or `MOD-*` record registered; no validation/amateur-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.2146-0 (sea-surface bistatic scattering/coherent reflection); model: ITU-P.2146-0; context: ITU-P.1546-6, ITU-P.528-5`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent**. Other sea-surface characteristics remain deferred; do not treat the P.2146-0 constraints as the definition of all sea-surface propagation.
- **Education notes:** *Plain language:* the sea surface is a moving, wind-roughened boundary that reflects and scatters radio waves. *Accessible science:* roughness and wind matter; reflection can be coherent in some directions and diffuse/scattered in others. *Technical layer:* direct evidence limited to P.2146-0 scattering/coherent-reflection scope; context services not direct proof. *Misconceptions:* “the sea is always a perfect mirror,” “P.2146-0 covers every sea-surface path,” and “the model's wind range is a physical cutoff.” *Accessibility:* text explanation + qualitative wind/roughness factor table; no color-only cues.
- **Open questions:** (1) Verify P.2146-0 full-text definitions, coherent/diffuse regimes, geometry and sea-state assumptions. (2) Coordinate the deferred non-P.2146-0 sea-surface characteristics with Family 02 so no overlap/omission occurs. (3) Identify independent evidence outside source scope without overgeneralizing the model.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-007` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-sea-surface-bistatic-scattering"></a>

#### `CON-SEA-SURFACE-BISTATIC-SCATTERING` — Sea-surface bistatic scattering

- **Catalog identity:** `concept_id` `CON-SEA-SURFACE-BISTATIC-SCATTERING`; `id_status` stable; preferred English name **Sea-surface bistatic scattering**; aliases/abbreviations: sea-surface bistatic scattering; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: coherent/diffuse sea-surface scattering/reflection mechanism (P.2146-0); distinct from the sea-surface medium (`CON-SEA-SURFACE`), general `CON-SCATTERING`, and generic single-boundary `CON-REFLECTION`.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; mechanism boundary remains prose without creating a new edge.
- **Definition and physical explanation:** Physical mechanism of bistatic scattering/coherent and diffuse reflection from the sea surface, represented by P.2146-0 within a bounded domain: up to 100 GHz, wind 0.5–25 m/s, non-grazing, sea-state/wind inputs, not a full link model. It is a mechanism, not a complete path prediction or the whole sea environment.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency cutoff asserted; ≤100 GHz is P.2146-0 model scope, not a physical boundary of the mechanism.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.2146-0 direct (bistatic scattering) and model (≤100 GHz, 0.5–25 m/s, not grazing); source register: excludes grazing incidence, sea-state/wind inputs, not full link model. P.530-19 context only (terrestrial fixed LOS design including multipath/fading/hydrometeor attenuation/XPD/mitigation; not all amateur/terrain geometries) and not sea-surface-specific validation.
- **Geographic, geomagnetic, temporal and environmental conditions:** wind/sea-state-dependent; model domain excludes grazing incidence and winds outside 0.5–25 m/s; weather/sea-state variability matters; no geomagnetic dependence recorded. Path geometry (bistatic transmitter/receiver directions) matters; exact geometry limits must be verified in full text.
- **Media and environmental drivers:** sea surface (`CON-SEA-SURFACE`), wind/roughness/sea state; related mechanisms `CON-SCATTERING`, `CON-REFLECTION`; possible channel effect `CON-MULTIPATH`.
- **Observables and signatures:** no `SIG-*` assigned; bistatic sea-clutter/scattering measurements would need separate records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed.
- **Models and prediction methods:** P.2146-0 direct/model with explicit domain and not-full-link-model limitation; P.530-19 context only. No `MOD-*` record or validation/amateur-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.2146-0 (bistatic scattering); model: ITU-P.2146-0 (≤100 GHz, 0.5–25 m/s, not grazing); context: ITU-P.530-19`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; scope-limited**. Limited to P.2146-0 domain; no grazing/general sea-surface validation; model constraints not physical boundaries.
- **Education notes:** *Plain language:* radio waves hitting a rough sea can scatter in many directions rather than bounce as one mirror beam; “bistatic” means transmitter and receiver view the patch from different directions. *Accessible science:* wind roughens the surface; coherent and diffuse scattering coexist depending on geometry/roughness. *Technical layer:* P.2146-0 coherent/diffuse coefficients scope/domain; contrast general scattering and reflection; not full link model. *Misconceptions:* “sea scattering is only specular reflection,” “bistatic scattering ignores receiver direction,” and “P.2146-0 applies to grazing paths or all frequencies.” *Accessibility:* text description + bistatic geometry table; no color-only cues.
- **Open questions:** (1) Verify P.2146-0 coherent/diffuse definitions, angular limits (including grazing exclusion), wind/sea-state assumptions and frequency range in full text. (2) Establish boundary with polarimetric/rough-surface scattering and reflection concepts without duplicating mechanisms. (3) Identify independent evidence beyond the model domain if future Family work requires it.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-007` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-beam-spreading"></a>

#### `CON-BEAM-SPREADING` — Beam spreading loss

- **Catalog identity:** `concept_id` `CON-BEAM-SPREADING`; `id_status` stable; preferred English name **Beam spreading loss**; aliases/abbreviations: beam spreading; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: spreading loss due to vertical refractive-index variation; P.310-11 C15; P.341-7 loss component. Distinct from free-space propagation/attenuation (`CON-FREE-SPACE`), refraction mechanism (`CON-ATMOSPHERIC-REFRACTION`) and antenna-medium coupling loss.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary remains prose without creating a new edge.
- **Definition and physical explanation:** A channel loss effect: beam spreading loss attributed to vertical refractive-index variation, with P.310-11 C15 definition and P.341-7 transmitting the loss-component terminology. It is an effect/outcome category, not the refraction mechanism itself and not ordinary free-space spherical spreading.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct C15 is definitions only, no prediction; P.341-7 context is link-budget/transmission-loss terminology, not a propagation model. No model-role source or `MOD-*` registered; no numerical beam-spreading model asserted.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on vertical atmospheric refractive-index structure/refraction conditions, which vary spatially/temporally; no geomagnetic dependence recorded. No quantitative geographic/temporal scope in this row; verify primary sources before application.
- **Media and environmental drivers:** neutral atmosphere (`CON-ATMOSPHERE`), atmospheric refraction/refractive-index gradients (`CON-ATMOSPHERIC-REFRACTION`); effect separate from medium/mechanism. Ducting/other refractive structures belong to Family 02 coordination.
- **Observables and signatures:** no `SIG-*` assigned; beam-spreading/field-profile observations would need separate records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed; loss effect not an event.
- **Models and prediction methods:** P.310-11 direct definition C15; P.341-7 context loss-component terminology; no dedicated model-role source or `MOD-*`; no validation/service-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (C15); context: ITU-P.341-7`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established** within terminology/loss-component scope; no universal loss formula/value or validated prediction asserted.
- **Education notes:** *Plain language:* vertical bending in the atmosphere can spread a beam and add a loss component. *Accessible science:* refractive-index variation changes ray geometry so energy spreads more than in ideal free space. *Technical layer:* P.310-11 C15 and P.341-7 loss-component terminology; distinguish from free-space attenuation and antenna-medium coupling. *Misconceptions:* “beam spreading is just free-space spreading,” “it is the same as antenna-medium coupling,” and “P.341-7 supplies a propagation model.” *Accessibility:* text explanation + concept-boundary table; no color-only cues.
- **Open questions:** (1) Verify P.310-11 C15 wording and P.341-7 loss-component placement from full text. (2) Identify where beam spreading sits relative to refraction/ducting models and whether any registered model includes it quantitatively. (3) Distinguish measurement/model evidence for beam spreading from generic free-space spreading without inventing citations.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-007` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-antenna-medium-coupling"></a>

#### `CON-ANTENNA-MEDIUM-COUPLING` — Gain degradation / antenna-to-medium coupling loss

- **Catalog identity:** `concept_id` `CON-ANTENNA-MEDIUM-COUPLING`; `id_status` stable; preferred English name **Gain degradation / antenna-to-medium coupling loss**; aliases/abbreviations: antenna-to-medium coupling loss, gain degradation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: coupling loss in scatter/medium interaction (P.310-11 C33; P.341-7 loss component); medium-dependent; not simply antenna gain/directivity, not identical to `MET-POLARIZATION-MISMATCH-LOSS` (which links separately to depolarization/Faraday rotation/antenna-medium coupling), and not the medium/mechanism itself.
- **Typed relationships (Catalog §5 vocabulary):** No explicit typed relationship edge is registered in Catalog v1.0 for this concept; boundary remains prose without creating a new edge.
- **Definition and physical explanation:** A medium-dependent channel loss component describing gain degradation/antenna-to-medium coupling loss in scatter/medium interaction, using P.310-11 C33 and P.341-7 loss-component terminology. It is an effect/outcome concept that depends on the interacting medium; it is not a universal constant and not a complete link budget or antenna design model. Catalog §4.2 lists `MET-POLARIZATION-MISMATCH-LOSS` as linked to `CON-ANTENNA-MEDIUM-COUPLING`; they remain distinct records/concepts.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this draft.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct C33 definitions only, no prediction; P.341-7 context link-budget/transmission-loss terminology, not a propagation model. No model-role source or `MOD-*` registered; no numerical coupling-loss formula or validation claim.
- **Geographic, geomagnetic, temporal and environmental conditions:** explicitly **medium-dependent**; depends on the interacting medium/geometry in scatter/medium propagation; no universal geographic/geomagnetic/temporal property recorded. Any time variability follows the medium/interaction and requires separate evidence.
- **Media and environmental drivers:** the interacting propagation medium/path (e.g. scattering/medium interaction; links to `CON-SCATTERING`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-IONOSPHERE` where scatter/medium interaction applies); antenna/medium coupling concept; `MET-POLARIZATION-MISMATCH-LOSS` is a distinct metric record, not equivalent to total coupling loss.
- **Observables and signatures:** no `SIG-*` assigned; gain/coupling measurements would require separate records; none created.
- **Observation methods and provenance:** no `OBS-*` assigned; no provenance category set.
- **Detection possibilities:** no detection method assessed; loss effect not an event.
- **Models and prediction methods:** P.310-11 direct C33; P.341-7 context loss-component terminology; no model-role source, no `MOD-*`, no universal prediction or validation/service-suitability claim.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (C33); context: ITU-P.341-7`. Full text unverified; inherited limitations.
- **Knowledge status and limitations:** **Established; medium-dependent**. Definitional loss component only; do not equate with all antenna gain degradation, polarization mismatch loss or a validated system budget.
- **Education notes:** *Plain language:* in some scatter/medium interactions, coupling between the antenna and the medium reduces effective gain — an extra loss term. *Accessible science:* the effect depends on the medium and interaction geometry, unlike a fixed antenna property. *Technical layer:* P.310-11 C33; P.341-7 loss-component terminology; keep separate from `MET-POLARIZATION-MISMATCH-LOSS` and other system/link metrics. *Misconceptions:* “antenna-medium coupling is just antenna gain,” “it is always identical to polarization mismatch,” and “there is one universal coupling loss.” *Accessibility:* text explanation + concept-vs-metric distinction table; no color-only cues.
- **Open questions:** (1) Verify P.310-11 C33 and P.341-7 definitions/placement from full text. (2) Clarify relationship to polarization mismatch loss, antenna directivity/gain and medium interaction without merging distinct concepts/metrics. (3) Determine what measured/model evidence exists for medium-dependent coupling in family contexts; do not invent numerical values.
- **Review metadata:** Entry prepared under `PD-F01-009` from accepted task `PD-F01-007` output; author QA/corrections `PD-F01-010` applied in v0.2 (2026-12-23; report awaiting Product Owner review/acceptance); status draft for review; independent review `PD-F01-011` and Product Owner acceptance `PD-F01-012` pending; full-text source verification outstanding (G-01).
- **Implementation/provider/runtime fields (separate):** not assessed.

## 4. Cross-concept relationships and boundaries

The following boundaries are inherited from Catalog §2.3/§6.2 and verified during `PD-F01-008`/`PD-F01-010`; they are binding on this draft. Only explicit typed relationships or approved contrast boundaries already stated in Catalog are restated using Catalog §5 vocabulary; where no explicit typed edge exists, the entry states that limitation rather than inventing one.

### 4.1 Geometry and baseline

- `CON-FREE-SPACE` is the ideal homogeneous-medium baseline, not `CON-LINE-OF-SIGHT` (direct-ray clearance where diffraction is negligible). `ITU-P.525-5` is free-space attenuation model scope, not an LOS geometry definition.
- `CON-FRESNEL-ZONE` is ellipsoidal clearance/interference geometry around the direct ray, not a mechanism or mode; it relates to `CON-LINE-OF-SIGHT` and `CON-DIFFRACTION`.
- `CON-RADIO-HORIZON` is the tangent-ray locus including atmospheric refraction; it is distinct from geometric horizon, physical `CON-EARTH-CURVATURE` and the model parameterization `CON-EFFECTIVE-EARTH-RADIUS`. Standard-atmosphere k is a reference condition, not universal.

### 4.2 Guided waves and fundamental mechanisms

- **Ground wave vs surface wave:** `CON-GROUND-WAVE` is the umbrella mode/vocabulary term aligned with ITU-R P.368; `CON-SURFACE-WAVE` is the physical interface-guided component/mechanism. They are not exact synonyms; ground-reflected space wave is distinct from surface wave.
- **Waveguide concepts:** `CON-EARTH-IONOSPHERE-WAVEGUIDE` is the VLF/LF waveguide mode/environment between conducting Earth and lower ionosphere; `CON-WAVEGUIDE-GUIDED-PROPAGATION` is guided waveguide-mode propagation; `CON-WAVE-HOP-PROPAGATION` is a mode/geometry representation used in P.684-8. The below-~150 kHz model scope is not a physical boundary of any of these concepts.
- **Mechanisms:** `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING` and `CON-ABSORPTION` are distinct physical mechanisms. Reflection covers smooth/specular vs rough/diffuse boundary returns; diffraction covers obstacle/edge/Earth-curvature bending; scattering redistributes energy via inhomogeneities/objects/surfaces in specific realizations; absorption converts wave energy into other forms and is distinct from attenuation effects (which may combine absorption and scattering). Hydrometeor scattering is separate; rain attenuation is an effect, not absorption alone.
- **General-mechanism scope caution (G-06):** `CON-SCATTERING` and `CON-ABSORPTION` retain Catalog status `Established; general mechanism`, while direct sources are specific (P.310-11 C27/C30 tropospheric/precipitation-scatter terminology; P.531-16 ionospheric absorption and P.676-13 gaseous absorption). Broader scope requires primary-clause verification/governance; no silent status change or unsupported universal claim is made.

### 4.3 Terrestrial media, terrain, vegetation and structures

- **Ground/terrain/vegetation:** `CON-GROUND-ELECTRICAL-PROPERTIES` is a surface medium property; `CON-TERRAIN` is topographic data/terrain representation; `CON-TERRAIN-ROUGHNESS` is statistical terrain variation; `CON-NEAR-GROUND-PROPAGATION` is site-specific antenna-height/ground-proximity context (Research-pending, direct source required); `CON-VEGETATION` is the vegetation medium; `CON-VEGETATION-ATTENUATION` is the effect through vegetation. They are not interchangeable, and vegetation/clutter context does not make them mechanisms or loss effects.
- **Built/shielding/obstacles:** `CON-BUILT-ENVIRONMENT` is the buildings/indoor/clutter medium; `CON-BUILDING-ENTRY-LOSS` and `CON-CLUTTER-LOSS` are channel effects (statistical/not site-specific vs statistical); `CON-SITE-SHIELDING` is site-specific environmental shielding context; `CON-OBSTACLE-GAIN` is field enhancement by an isolated obstacle under specific geometry. Buildings, walls, ordinary terrain, ridges, vegetation, ground and sea surface are environment + geometry + mechanisms, **not automatically** `CON-PATH-PASSIVE-OBJECT` (Catalog §6.2).
- **Model limits:** P.2040-4 (1 MHz–450 GHz material/structure effects; not full building stock), P.2109-2 (80 MHz–100 GHz statistical building entry loss; not site-specific), P.2108-2 (30 MHz–100 GHz statistical clutter loss; local data better) and P.1238-13 (indoor/RLAN 300 MHz–450 GHz; not outdoor long paths) are source/model scopes, not physical boundaries.

### 4.4 Sea surface, coupling and beam effects

- `CON-SEA-SURFACE` is the wind/roughness-dependent maritime medium; `CON-SEA-SURFACE-BISTATIC-SCATTERING` is the coherent/diffuse scattering/reflection mechanism. Direct/model evidence in this row is limited to `ITU-P.2146-0` domain (≤100 GHz, wind 0.5–25 m/s, non-grazing; not a full link model); other sea-surface propagation characteristics are deferred to Family 02 and require coordination (G-04/G-10).
- `CON-BEAM-SPREADING` is a loss effect due to vertical refractive-index variation (P.310-11 C15; P.341-7 loss component context), not free-space spreading, not the refraction mechanism and not antenna-medium coupling. `CON-ANTENNA-MEDIUM-COUPLING` is a medium-dependent coupling/gain-degradation loss component in scatter/medium interaction (P.310-11 C33; P.341-7 context); it is distinct from antenna gain, the medium itself and `MET-POLARIZATION-MISMATCH-LOSS`, and is not a validated system budget.

### 4.5 Cross-family boundaries and governance

| Boundary area | Family 01 handling | Coordination / status |
| --- | --- | --- |
| Sea surface deferred aspects | Direct scope limited to P.2146-0 domain; explicit deferral stated | Coordinate with Family 02; confirm ownership boundary (G-04/G-10) |
| Atmospheric/ionospheric absorption and refraction | Only Family 01 concepts/rows here; no expansion into Family 02/03 concepts | Preserve links; coordinate Families 02–03 (G-10) |
| Media vs passive-object paths | Terrain/buildings/vegetation/ground/sea surface are media+geometry+mechanisms | Not automatically `CON-PATH-PASSIVE-OBJECT`; coordinate Families 04/05 (§6.2) |
| Effects vs metrics | Family 01 EFF concepts kept separate from `MET-*` definitions/values | Coordinate Family 06/07; no MET records created (G-09) |
| Observations/models/evidence | `SIG`/`OBS`/`MOD`/`EVD` not registered; capability cells not assessed | Coordinate Family 07 and planned Scientific Evidence Framework (G-08/G-09) |

### 4.6 Typed relationship inventory

The following explicit typed edges/boundaries are restated from Catalog §2.3/§10.2 using Catalog §5 vocabulary: `CON-FREE-SPACE` `contrasts_with` `CON-LINE-OF-SIGHT`; `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE` and `CON-EFFECTIVE-EARTH-RADIUS` pairwise `contrasts_with`; `CON-GROUND-WAVE` `contrasts_with` `CON-SURFACE-WAVE`; `CON-TROPOSPHERIC-LAYER-REFLECTION` `realized_by` `CON-REFLECTION`; `CON-TROPOSCATTER` `realized_by` `CON-SCATTERING`; `CON-SPORADIC-E-HOP` `realized_by` `CON-SCATTERING` as applicable. For all other Family 01 concepts, Catalog v1.0 records no explicit typed relationship edge; their boundary statements remain prose per §2.2/§2.3/§6.2 and do not create new edges. No new typed edge or taxonomy change is introduced by this draft (author QA clarification; Catalog untouched).

## 5. Source and evidence summary

All 30 entries cite only canonical keys from Catalog §12. **26 unique ITU-R source keys** are used; all resolve in §12; no new source was selected, registered, modified or substituted. Role-segment totals across Family 01 rows: `direct`: 29, `context`: 20, `model`: 14, `pending`: 1. All **29 Established** rows have at least one `direct` role; **1 Research-pending** row (`CON-NEAR-GROUND-PROPAGATION`) has context/pending only and no direct role. No Family 01 row is `Provisional`. Role labels below are exactly those assigned in Catalog §10.2 rows.

| Source key | Role(s) used in Family 01 | Registered scope (Catalog §12) | Registered limitations (Catalog §12) |
| --- | --- | --- | --- |
| `ITU-P.310-11` | direct, context | Non-ionized-media terminology: free-space/LOS/radio horizon, refraction regimes, ducts/ducting, trans-horizon, tropospheric scatter, hydrometeors, precipitation scatter, multipath, scintillation, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source |
| `ITU-P.341-7` | context | Free-space basic/basic/transmission/system loss definitions, loss components | Link-budget terminology; not a propagation model |
| `ITU-P.525-5` | model | Free-space attenuation | Free-space only; no atmosphere/obstacles |
| `ITU-P.526-16` | direct, context | Diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed |
| `ITU-P.368-10` | direct, context | Ground-wave field strength/dependence on ground characteristics | <30 MHz; ground-wave method; local ground data matter |
| `ITU-P.684-8` | direct, context, model | Waveguide and wave-hop methods below ~150 kHz | Low-frequency waveguide/wave-hop; D-region/ground conductivity |
| `ITU-P.527-6` | direct, context | Complex permittivity/conductivity of water, sea, ice, soil, vegetation up to 1000 GHz; below-30 MHz attachment | Ground electrical properties; local heterogeneity unresolved |
| `ITU-P.832-4` | context, model | Global ground-conductivity maps for P.368 | Coarse atlas; local/geological variation |
| `ITU-P.1058-2` | direct, context | Topographic database characteristics | Older data-format guidance; resolution/accuracy limits |
| `ITU-P.1511-3` | direct | Global topographic/geographic data for Earth-space paths | Earth-space topography; not clutter/vegetation |
| `ITU-P.833-10` | direct, model | Vegetation attenuation models, fade dynamics, delay spread data | Site/species/season/weather dependent |
| `ITU-P.2040-4` | direct | Building material/structure effects | Material data/model uncertainty; not full building stock |
| `ITU-P.2109-2` | direct, model | Building entry loss 80 MHz–100 GHz, 0<P<1; not site-specific | Sharing/compatibility-oriented statistical method |
| `ITU-P.2108-2` | direct, context, model | Clutter loss 30 MHz–100 GHz | Statistical; local clutter data better |
| `ITU-P.1238-13` | model | Indoor loss, delay spread, polarization, siting, movement, materials | Indoor/RLAN scope; not outdoor long paths |
| `ITU-P.1546-6` | context | Empirical field-strength curves 30 MHz–4 GHz, up to 1000 km, heights <3000 m | Point-to-area broadcast/land-mobile emphasis; not air-ground/space-Earth; terrain/clutter corrections |
| `ITU-P.1812-8` | context, model | Terrain-specific 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges | Not air-ground or space-Earth; terrestrial service assumptions |
| `ITU-P.528-5` | context | Basic transmission loss 100 MHz–30 GHz for aeronautical services | Aeronautical model; not passive ground-ground aircraft scatter |
| `ITU-P.452-18` | model | Interference prediction incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast |
| `ITU-P.834-9` | context, model | Ray bending, ducting layers, effective Earth radius, apparent elevation/boresight, path length | Large-scale refraction; not small-scale turbulence/duct prediction from NWP |
| `ITU-P.676-13` | direct | Gaseous attenuation, phase nonlinearity, bending, excess path, noise temperature 1–1000 GHz; approximate 1–350 GHz | Requires pressure/temperature/water-vapour profiles or maps; spectroscopy/continuum uncertainty |
| `ITU-P.530-19` | direct, context | Terrestrial LOS design: multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries |
| `ITU-P.617-6` | model | Trans-horizon radio-relay: tropospheric scatter, diffraction, ducting/layer reflection, anomalous propagation | Fixed trans-horizon design; climate/geometry assumptions |
| `ITU-P.372-18` | context | Background radio noise 0.1 Hz–100 GHz: lightning, atmospheric gases, clouds, rain, Earth, galaxy, man-made | Statistical background; local man-made noise variable; not receiver model |
| `ITU-P.531-16` | direct | Faraday rotation, TEC group delay/phase advance, scintillation, refraction, Doppler; ionospheric effects 0.1–12 GHz or above critical to tens GHz; references GISM report P.2097 | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits |
| `ITU-P.2146-0` | direct, context, model | Bistatic scattering/coherent reflection coefficients for sea surface up to 100 GHz, wind 0.5–25 m/s | Excludes grazing incidence; sea-state/wind inputs; not full link model |

**Pending/provisional summary:** `CON-NEAR-GROUND-PROPAGATION` is the only Research-pending row (`research_pending`; direct height-gain/near-ground definition source required). Its four sources are context only and cannot be relabeled direct without separate governance. No provisional Family 01 concepts exist.

**Verification limitations:** Primary full texts were not independently reviewed for this draft (G-01); scope/limitations derive from Catalog rows and §12 metadata, with inherited Phase 2.3.7/2.3.8 limitations. P.531-16 source-summary vs ionospheric-absorption wording needs verification (G-13). No new sources may be treated as registered without a complete source record under Catalog governance.

## 6. Capability/evidence status matrix

Per Catalog §8.1, each capability cell is independent and defaults to **`EVIDENCE-NOT-ASSESSED`** where no review with scoped evidence has been performed. This is not a statement that a capability is absent or unavailable. The matrix below explicitly records all 30 concepts × 8 capability questions; **no cell has been upgraded**.

| Concept ID | `CAP-GEOMETRY` | `CAP-PHYSICAL` | `CAP-STATISTICAL` | `CAP-NOWCAST` | `CAP-DETECTION` | `CAP-OBSERVATION` | `CAP-VALIDATION` | `CAP-EDUCATION` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CON-FREE-SPACE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-LINE-OF-SIGHT` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-FRESNEL-ZONE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-RADIO-HORIZON` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-EARTH-CURVATURE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-EFFECTIVE-EARTH-RADIUS` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-GROUND-WAVE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-SURFACE-WAVE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-EARTH-IONOSPHERE-WAVEGUIDE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-WAVEGUIDE-GUIDED-PROPAGATION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-WAVE-HOP-PROPAGATION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-REFLECTION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-DIFFRACTION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-SCATTERING` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-ABSORPTION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-GROUND-ELECTRICAL-PROPERTIES` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-TERRAIN` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-TERRAIN-ROUGHNESS` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-NEAR-GROUND-PROPAGATION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-VEGETATION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-VEGETATION-ATTENUATION` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-BUILT-ENVIRONMENT` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-BUILDING-ENTRY-LOSS` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-CLUTTER-LOSS` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-SITE-SHIELDING` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-OBSTACLE-GAIN` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-SEA-SURFACE` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-SEA-SURFACE-BISTATIC-SCATTERING` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-BEAM-SPREADING` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |
| `CON-ANTENNA-MEDIUM-COUPLING` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` | `EVIDENCE-NOT-ASSESSED` |

**Interpretation:** `EVIDENCE-NOT-ASSESSED` is distinct from `pending`/`research_pending` source-knowledge status. No validation, accuracy, amateur-suitability or operational claim follows from catalog inclusion or source availability. Implementation maturity, Provider Integration Status, provider multiplicity/coverage and runtime freshness are separate facets and are not assessed here.

## 7. Applicability overview

### 7.1 Four-way separation and global cautions

1. **Physical frequency applicability:** No universal physical frequency cutoff is established in this draft for these concepts from verified primary clauses; geometry and mechanisms are not defined by arbitrary band boundaries. Where Catalog rows state a scope (e.g. VLF/LF waveguide, maritime domain), that scope is preserved, not expanded into a universal physical boundary.
2. **Typical operating frequency ranges:** Not established in verified sources; research required (G-01). No typical amateur range is asserted.
3. **Amateur allocations and regional/national band plans:** **Not verified** for any of the 30 concepts (G-07). No IARU allocation, national band-plan limit or regional difference is asserted. `IARU-BAND-PLANS` **is** registered in Catalog §12.4 (IARU *Band Plans*, global/R1/R2/R3; page updated 2022-09-21) as amateur band-plan guidance/regional differences, with limits “operating guidance, not propagation model; national regulations take precedence; consult national regulator.” It is not one of the 26 source keys used by Family 01 concept rows and was not reviewed/used for this draft; band-plan applicability remains an explicit open gap for Product Owner decision.
4. **Model validity/applicability ranges and limitations:** Listed in each entry and summarized in §7.2; model/source scopes are never treated as physical boundaries. Service, statistical, indoor, broadcast, aeronautical or satellite-planning model scopes are not amateur-validation evidence (G-12).

### 7.2 Registered model/source scopes to preserve (not physical boundaries)

| Source key | Registered scope / limitation (abridged from §5 and Catalog §12) | Representative Family 01 concepts/roles |
| --- | --- | --- |
| `ITU-P.310-11` | Definitions only; no prediction; not ionospheric terminology source | Direct for free-space, LOS, radio horizon, effective radius (C16/C17), reflection (B5–B7), scattering (C27/C30), terrain roughness (B8), site shielding (B10/B11), obstacle gain (B9), beam spreading (C15), antenna-medium coupling (C33); context elsewhere (e.g. Earth curvature, surface wave, waveguide modes, diffraction, absorption) |
| `ITU-P.525-5` | Free-space attenuation only; no atmosphere/obstacles | Free-space (model) |
| `ITU-P.526-16` | Diffraction models for obstacle types/geometries; diffraction only; terrain/clutter/vegetation corrections may be needed | Fresnel/Earth curvature/diffraction (direct geometry); terrain/roughness context |
| `ITU-P.530-19` | Fixed terrestrial LOS design (multipath/fading, hydrometeor attenuation, XPD, mitigation); not all amateur/terrain geometries | LOS/reflection/sea-surface bistatic context; Fresnel/Earth curvature direct geometry |
| `ITU-P.834-9` | Large-scale tropospheric refraction (ray bending, ducting layers, effective Earth radius); not small-scale turbulence/duct prediction from NWP | Radio horizon (context), effective Earth radius (model) |
| `ITU-P.368-10` | Ground-wave prediction 10 kHz–30 MHz; local ground data matter | Ground wave/surface wave (direct); ground properties/near-ground context |
| `ITU-P.832-4` | World Atlas of Ground Conductivities (coarse; local/geological variation) | Ground electrical properties (model); ground-wave context |
| `ITU-P.684-8` | Field-strength prediction below about 150 kHz; waveguide/wave-hop methods; D-region/ground conductivity | Earth–ionosphere waveguide (direct); waveguide-guided/wave-hop (direct/model); ground-wave context |
| `ITU-P.1058-2` | Digital topographic databases; older data-format guidance; resolution/accuracy limits | Terrain (direct topographic scope); Fresnel (context) |
| `ITU-P.1511-3` | Topography for Earth-space modelling; not clutter/vegetation | Terrain (direct topographic scope) |
| `ITU-P.527-6` | Surface permittivity/conductivity up to 1000 GHz; below-30 MHz attachment; local heterogeneity unresolved | Ground electrical properties (direct); ground/surface/waveguide/near-ground context |
| `ITU-P.833-10` | Vegetation attenuation models/fade dynamics/delay spread data; site/species/season/weather dependent | Vegetation/vegetation attenuation (direct/model) |
| `ITU-P.2040-4` | Building material/structure effects 1 MHz–450 GHz; material uncertainty; not full building stock | Built environment (direct) |
| `ITU-P.2109-2` | Building entry loss 80 MHz–100 GHz statistical method; not site-specific; sharing/compatibility-oriented | Built environment (model), building entry loss (direct/model) |
| `ITU-P.2108-2` | Clutter loss 30 MHz–100 GHz statistical; local clutter data better | Built environment (model), clutter loss (direct/model), vegetation/near-ground context |
| `ITU-P.1238-13` | Indoor/RLAN systems and networks 300 MHz–450 GHz; not outdoor long paths | Built environment (model) |
| `ITU-P.1546-6` | Point-to-area terrestrial predictions 30 MHz–4 GHz, up to 1000 km, heights <3000 m; not air-ground/space-Earth | Sea surface (context only) |
| `ITU-P.1812-8` | Path-specific terrestrial point-to-area 30 MHz–6 GHz, 0.25–~3000 km; not air-ground/space-Earth | Terrain (model), near-ground/diffraction context |
| `ITU-P.452-18` | Interference prediction above about 100 MHz incl. clear-air/hydrometeor scatter; not direct amateur link forecast | Scattering (model) |
| `ITU-P.528-5` | Aeronautical mobile/radionavigation 100 MHz–30 GHz; not passive ground-ground aircraft scatter | Sea surface (context only) |
| `ITU-P.2146-0` | Sea-surface bistatic scattering/coherent reflection up to 100 GHz, wind 0.5–25 m/s; excludes grazing; sea-state/wind inputs; not full link model | Sea surface/bistatic scattering (direct/model); reflection context; scattering model |
| `ITU-P.617-6` | Fixed trans-horizon radio-relay design; climate/geometry assumptions | Scattering (model) |
| `ITU-P.531-16` | Satellite network planning 0.1–12 GHz or above critical to tens GHz; not all effects equal at all frequencies; scintillation limits | Absorption (direct ionospheric aspect) |
| `ITU-P.676-13` | Gaseous attenuation/effects 1–1000 GHz (approx. 1–350 GHz); requires pressure/temperature/water-vapour profiles/maps; spectroscopy/continuum uncertainty | Absorption (direct gaseous aspect) |
| `ITU-P.372-18` | Statistical radio-noise background 0.1 Hz–100 GHz; local man-made noise variable; not receiver model | Earth–ionosphere waveguide (context only) |
| `ITU-P.341-7` | Transmission-loss concept/terminology; not a propagation model | Beam spreading/antenna-medium coupling (context only) |

**Geographic, geomagnetic, temporal and environmental conditions (overview):** Family 01 geometry/mechanisms are not assigned universal geographic or geomagnetic limits; real applicability depends on modeled medium/path/environment. Ground electrical properties vary locally/regionally/geologically; terrain depends on data resolution/accuracy; vegetation is site/species/season/weather dependent; built environment is empirical/site-dependent; sea surface is wind/sea-state-dependent and non-grazing in P.2146-0; atmospheric refraction varies geographically/seasonally/diurnally/with weather; D-region/ground-conductivity conditions matter for VLF/LF waveguide concepts. Quantified geomagnetic/solar/seasonal conditions are not established in this draft and require primary-source verification (G-01).

**Amateur/regional applicability:** Not verified for any concept (G-07); see §7.1 and §8. No amateur allocation or regional band-plan statement should be inferred from model frequency ranges or service-design scopes.

## 8. Open research questions and limitations

### 8.1 Consolidated gap register (G-01–G-13)

These gaps are inherited/consolidated from `PD-F01-001`, `PD-F01-002`, WP-01–WP-05 and `PD-F01-008`; none is silently resolved by this draft. Source/capability/status changes require separate Product Owner/governance authorization.

| Gap | Description | Affected concepts/scope | Evidence / impact | Proposed next step / decision |
| --- | --- | --- | --- | --- |
| **G-01** | Primary-source full-text/clause verification not performed for registered sources | All 30 concepts / 26 source keys | Inherited Phase 2.3.7/2.3.8 and `PD-F01-001` limitation; WP entries rely on Catalog rows and §12 metadata | Product Owner decides whether to authorize targeted full-text verification before finalization/independent review or carry the explicit limitation forward |
| **G-02** | `CON-NEAR-GROUND-PROPAGATION` lacks an adequate direct definition/physics source | `CON-NEAR-GROUND-PROPAGATION` (WP-03) | Catalog status `Research-pending`; `research_pending`; only context sources; direct height-gain/near-ground source required | Keep pending unless a direct source is verified and governance updated; do not relabel context as direct |
| **G-03** | `CON-TERRAIN` established scope is topographic data; obstruction/shadowing physics context-limited | `CON-TERRAIN`; related `CON-TERRAIN-ROUGHNESS`, `CON-DIFFRACTION` | P.1058-2/P.1511-3 data guidance direct; obstruction/shadowing via P.1812-8 model/P.526-16 context only | Verify primary text and scope before expanding terrain obstruction claims; keep scope-limited wording |
| **G-04** | `CON-SEA-SURFACE` direct evidence limited to P.2146-0 domain; other sea-surface characteristics deferred to Family 02 | `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING` | P.2146-0 ≤100 GHz, wind 0.5–25 m/s, non-grazing, not full link model; Catalog row defers other characteristics to Family 02 | Confirm Family 02 ownership boundary in cross-family coordination; keep model limits and deferral explicit; no domain broadening |
| **G-05** | Model/source ranges must not be misread as physical frequency boundaries | Many concepts using P.684-8, P.2109-2, P.2108-2, P.2040-4, P.2146-0, P.1546-6, P.528-5, P.1238-13, P.1812-8, P.531-16, P.676-13 | WP entries label ranges as model/source scope; Catalog §10.1/§10.4 rule | Preserve distinction in this draft's applicability columns and education text; no physical cutoffs inferred |
| **G-06** | General-mechanism breadth for `CON-SCATTERING` and `CON-ABSORPTION` needs scope verification | `CON-SCATTERING`, `CON-ABSORPTION` | Direct sources are specific: P.310-11 C27/C30 (tropospheric/precip-scatter terminology); P.531-16 (ionospheric absorption) and P.676-13 (gaseous absorption). Catalog marks both `Established; general mechanism` | Verify primary clauses and decide whether scope clarification/additional evidence is needed via separate governance; do not silently alter status |
| **G-07** | Amateur allocations and regional/national band-plan applicability not verified; registered IARU guidance not used/reviewed in Family 01 rows | All 30 concepts | WPs/draft state not verified/no allocation claim. `IARU-BAND-PLANS` is registered in Catalog §12.4 as band-plan guidance (global/R1/R2/R3; operating guidance, **not a propagation model**; national regulations take precedence) but is not one of the 26 Family 01 source keys and was not used/reviewed in this draft | Product Owner decides whether to authorize use/verification of IARU/national band-plan guidance for Family 01 applicability or retain explicit unknown/not-verified status; no allocation claim until verified |
| **G-08** | No capability evidence review performed | All 30 concepts × 8 `CAP-*` cells | All cells `EVIDENCE-NOT-ASSESSED`; Catalog §8 requires no inference from catalog inclusion/model availability | Keep `EVIDENCE-NOT-ASSESSED` in full draft; future evidence assessment via EVD/Family 07/Scientific Evidence Framework after authorization |
| **G-09** | No `SIG`/`OBS`/`MOD`/`EVD` linked-entity records are registered for Family 01 concepts | All 30 concepts / future Family 07 coordination | Catalog v1.0 has no registered `MOD-*`/`EVD-*` records; WPs deliberately did not create any | Do not invent IDs in this draft; use explicit not-assigned/not-assessed language and coordinate with Family 07/Evidence Framework |
| **G-10** | Cross-family boundaries require coordination in subsequent family work | Sea surface ↔ Family 02; absorption/gas/ionosphere ↔ Families 02/03; media vs passive-object architecture ↔ Families 04/05; effects/metrics ↔ Family 06; observations/models ↔ Family 07 | Catalog §6.2, §13.3; WP boundary notes | Keep boundaries explicit in this draft/review; coordinate with later families without changing taxonomy/ownership unilaterally |
| **G-11** | Terminology/disambiguation must remain consistent under integration | All 30 concepts, especially ground/surface wave; free-space/LOS; horizon/curvature/effective radius; reflection/diffraction/scattering/absorption; built/clutter/site shielding/obstacle gain; beam spreading/antenna-medium coupling | Catalog §2.3; WP manual terminology check | Use Catalog terms/IDs; resolve any draft wording drift during author QA `PD-F01-010` and independent review `PD-F01-011` |
| **G-12** | Service/source model scope is not amateur-radio validation | P.368-10, P.530-19, P.1546-6, P.528-5, P.1812-8, P.452-18, P.617-6, P.1238-13, P.2040-4, P.2109-2, P.2108-2, P.2146-0 and others | §12 service/empirical/statistical/planning limitations; no amateur validation evidence | Keep service-vs-amateur suitability explicit in every full entry; no validation claim without scoped evidence |
| **G-13** | Source-register descriptive consistency check for P.531-16 absorption | `CON-ABSORPTION` | Catalog §10.2 uses ITU-P.531-16 (ionospheric absorption), while §12 P.531-16 summary lists Faraday/TEC/scintillation/refraction/Doppler and general ionospheric effects without explicitly naming absorption | Verify primary clause/metadata before finalization/independent review; no source/role/status change in this task |

### 8.2 Consolidated open research questions

- **Full-text clause verification (G-01/G-13):** verify exact definitions, formulas/criteria, bands and clause scope for P.310-11 B1/B2/B3/B5–B9/B10–B11/B8/C15/C16/C17/C27/C30/C33; P.525-5; P.526-16/P.530-19 clearance/curvature geometry; P.834-9 refraction limits; P.368-10/P.684-8 ground/waveguide/wave-hop scopes; P.1058-2/P.1511-3 data limits; P.527-6/P.832-4 ground properties; P.833-10 vegetation; P.2040-4/P.2109-2/P.2108-2/P.1238-13 indoor/built/clutter; P.2146-0 sea-surface; P.531-16/P.676-13 absorption. Confirm P.531-16 absorption wording in §12.
- **Near-ground direct source (G-02):** identify/verify a direct definition/physics source for `CON-NEAR-GROUND-PROPAGATION`/height gain; until then retain `Research-pending`/`research_pending` and do not use context as direct.
- **Terrain/vegetation/built/sea boundaries (G-03/G-04/G-10/G-11):** verify terrain obstruction/shadowing physics scope; data-resolution effects; indoor vs outdoor and statistical vs site-specific scopes; P.2146-0 non-grazing/wind/sea-state domain and Family 02 deferral ownership; distinguish media, effects, mechanisms and passive-object architecture.
- **General mechanisms (G-06):** verify whether P.310-11 C27/C30, P.531-16 and P.676-13 support the general-mechanism scope of `CON-SCATTERING`/`CON-ABSORPTION` or require scope clarification/additional evidence via governance.
- **Amateur/regional applicability (G-07):** determine whether to authorize use/verification of the registered `IARU-BAND-PLANS` guidance (Catalog §12.4) and national band-plan sources for Family 01 applicability, or retain explicit unknown/not-verified status; operating guidance is not a propagation model and national regulations take precedence.
- **Capabilities and linked entities (G-08/G-09):** capability assessment (30 × 8 cells) remains unreviewed; no `SIG`/`OBS`/`MOD`/`EVD` records exist; coordinate with Family 07 and planned Scientific Evidence Framework; never invent IDs/validation.
- **Service-model vs amateur suitability (G-12):** all service/statistical/indoor/satellite/aeronautical scopes remain non-validating for amateur paths; verify any future amateur claim independently and scoped.

## 9. Education notes

### 9.1 Layered explanation policy

Each concept entry includes an education outline with plain-language, accessible-science and technical layers, misconceptions and accessibility notes. Future explanatory UI/content must preserve this depth and distinguish teaching simplifications from live predictions, observations, detections or validation; source references, review metadata and limitations must remain visible at the point of use.

### 9.2 Cross-concept misconceptions to prevent

- Free-space propagation ≠ line-of-sight geometry; free-space attenuation ≠ total real-link loss.
- Radio horizon ≠ geometric horizon ≠ physical Earth curvature ≠ effective Earth radius; neither k nor horizon distance is universal.
- Ground wave ≠ surface wave; waveguide-guided propagation ≠ wave-hop representation; P.684-8 below-~150 kHz model range is not a physical cutoff.
- Reflection ≠ diffraction ≠ scattering ≠ absorption; attenuation is an effect/outcome and may combine mechanisms; rain attenuation is not pure absorption; scattering models are realization/service scoped.
- Terrain data ≠ terrain roughness ≠ clutter/building losses; vegetation ≠ vegetation attenuation; near-ground height gain is site-specific and direct-source pending.
- Buildings/terrain/vegetation/sea surface are environment + geometry + mechanisms, not automatically passive relay objects; indoor/building/clutter/statistical/site-specific scopes differ.
- Sea-surface coherent reflection ≠ all sea-surface propagation; P.2146-0 is a bounded model domain (≤100 GHz, wind 0.5–25 m/s, non-grazing), not full link prediction.
- Beam spreading loss ≠ free-space spreading ≠ antenna-medium coupling loss; antenna-medium coupling ≠ antenna gain or polarization mismatch loss alone.
- Catalog inclusion/source availability ≠ observation/detection/prediction/validation/implementation capability; missing capability evidence never means no propagation.

### 9.3 Accessibility and review status

Education content must provide tables/text alternatives, non-color-only encoding, explicit terminology/units/time/scope, and references/review metadata. These are draft outlines, not reviewed educational content: all `CAP-EDUCATION` cells are `EVIDENCE-NOT-ASSESSED`. No live-prediction or product UI claims are made.

## 10. References and source register

All sources below are canonical Catalog §12 source keys used by Family 01 rows. URLs/DOIs were accessed or verified 2026-12-22 unless noted in Catalog §12. “In force” for ITU-R means in force as an ITU-R Recommendation as of that verification date and does not establish validation or suitability for amateur operating predictions. Full primary clauses were not re-verified in this draft (G-01). No new source is registered here; any change requires Catalog source governance.

| Source key | Title, version/date, status | Registered supports (Catalog §12) | Registered applicability limits (Catalog §12) | URL (Catalog §12) |
| --- | --- | --- | --- | --- |
| `ITU-P.310-11` | *Definitions of terms relating to propagation in non-ionized media*, P.310-11 (09/2025), in force | Non-ionized-media terminology: free-space/LOS/radio horizon, refraction regimes, ducts/ducting, trans-horizon, tropospheric scatter, hydrometeors, precipitation scatter, multipath, scintillation, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source | https://www.itu.int/rec/R-REC-P.310/en |
| `ITU-P.341-7` | *The concept of transmission loss for radio links*, P.341-7 (08/2019), in force | Free-space basic/basic/transmission/system loss definitions, loss components | Link-budget terminology; not a propagation model | https://www.itu.int/rec/R-REC-P.341/en |
| `ITU-P.525-5` | *Calculation of free-space attenuation*, P.525-5 (11/2024), in force | Free-space attenuation | Free-space only; no atmosphere/obstacles | https://www.itu.int/rec/R-REC-P.525/en |
| `ITU-P.526-16` | *Propagation by diffraction*, P.526-16 (11/2025), in force | Diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed | https://www.itu.int/rec/R-REC-P.526/en |
| `ITU-P.368-10` | *Ground-wave propagation prediction method for frequencies between 10 kHz and 30 MHz*, P.368-10 (08/2022), in force | Ground-wave field strength/dependence on ground characteristics | <30 MHz; ground-wave method; local ground data matter | https://www.itu.int/rec/R-REC-P.368/en |
| `ITU-P.684-8` | *Prediction of field strength at frequencies below about 150 kHz*, P.684-8 (08/2022), in force | Waveguide and wave-hop methods below ~150 kHz | Low-frequency waveguide/wave-hop; D-region/ground conductivity | https://www.itu.int/rec/R-REC-P.684/en |
| `ITU-P.527-6` | *Electrical characteristics of the surface of the Earth*, P.527-6 (09/2021), in force | Complex permittivity/conductivity of water, sea, ice, soil, vegetation up to 1000 GHz; below-30 MHz attachment | Ground electrical properties; local heterogeneity unresolved | https://www.itu.int/rec/R-REC-P.527/en |
| `ITU-P.832-4` | *World Atlas of Ground Conductivities*, P.832-4 (07/2015), in force | Global ground-conductivity maps for P.368 | Coarse atlas; local/geological variation | https://www.itu.int/rec/R-REC-P.832/en |
| `ITU-P.1058-2` | *Digital topographic databases for propagation studies*, P.1058-2 (10/1999), in force | Topographic database characteristics | Older data-format guidance; resolution/accuracy limits | https://www.itu.int/rec/R-REC-P.1058/en |
| `ITU-P.1511-3` | *Topography for Earth-space propagation modelling*, P.1511-3 (08/2024), in force | Global topographic/geographic data for Earth-space paths | Earth-space topography; not clutter/vegetation | https://www.itu.int/rec/R-REC-P.1511/en |
| `ITU-P.833-10` | *Attenuation in vegetation*, P.833-10 (09/2021), in force | Vegetation attenuation models, fade dynamics, delay spread data | Site/species/season/weather dependent | https://www.itu.int/rec/R-REC-P.833/en |
| `ITU-P.2040-4` | *Effects of building materials and structures on radiowave propagation in the range of 1 MHz to 450 GHz*, P.2040-4 (09/2025), in force | Building material/structure effects | Material data/model uncertainty; not full building stock | https://www.itu.int/rec/R-REC-P.2040/en |
| `ITU-P.2109-2` | *Prediction of building entry loss*, P.2109-2 (08/2023), in force | Building entry loss 80 MHz–100 GHz, 0<P<1; not site-specific | Sharing/compatibility-oriented statistical method | https://www.itu.int/rec/R-REC-P.2109/en |
| `ITU-P.2108-2` | *Prediction of clutter loss*, P.2108-2 (11/2026), in force | Clutter loss 30 MHz–100 GHz | Statistical; local clutter data better | https://www.itu.int/rec/R-REC-P.2108/en |
| `ITU-P.1238-13` | *Propagation data and prediction methods for the planning of indoor radiocommunication systems and radio local area networks in the frequency range from 300 MHz to 450 GHz*, P.1238-13 (09/2025), in force | Indoor loss, delay spread, polarization, siting, movement, materials | Indoor/RLAN scope; not outdoor long paths | https://www.itu.int/rec/R-REC-P.1238/en |
| `ITU-P.1546-6` | *Method for point-to-area predictions for terrestrial services in the frequency range 30 MHz to 4 000 MHz*, P.1546-6 (08/2019), in force | Empirical field-strength curves 30 MHz–4 GHz, up to 1000 km, heights <3000 m | Point-to-area broadcast/land-mobile emphasis; not air-ground/space-Earth; terrain/clutter corrections | https://www.itu.int/rec/R-REC-P.1546/en |
| `ITU-P.1812-8` | *A path-specific propagation prediction method for point-to-area terrestrial services in the frequency range 30 MHz to 6 GHz*, P.1812-8 (09/2025), in force | Terrain-specific 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges | Not air-ground or space-Earth; terrestrial service assumptions | https://www.itu.int/rec/R-REC-P.1812/en |
| `ITU-P.528-5` | *A propagation prediction method for aeronautical mobile and radionavigation services using the VHF, UHF and SHF bands*, P.528-5 (09/2021), in force | Basic transmission loss 100 MHz–30 GHz for aeronautical services | Aeronautical model; not passive ground-ground aircraft scatter | https://www.itu.int/rec/R-REC-P.528/en |
| `ITU-P.452-18` | *Prediction procedure for the evaluation of interference between stations on the surface of the Earth at frequencies above about 100 MHz*, P.452-18 (10/2023), in force | Interference prediction incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast | https://www.itu.int/rec/R-REC-P.452/en |
| `ITU-P.834-9` | *Effects of tropospheric refraction on radiowave propagation*, P.834-9 (12/2017), in force | Ray bending, ducting layers, effective Earth radius, apparent elevation/boresight, path length | Large-scale refraction; not small-scale turbulence/duct prediction from NWP | https://www.itu.int/rec/R-REC-P.834/en |
| `ITU-P.676-13` | *Attenuation by atmospheric gases and related effects*, P.676-13 (08/2022), in force | Gaseous attenuation, phase nonlinearity, bending, excess path, noise temperature 1–1000 GHz; approximate 1–350 GHz | Requires pressure/temperature/water-vapour profiles or maps; spectroscopy/continuum uncertainty | https://www.itu.int/rec/R-REC-P.676/en |
| `ITU-P.530-19` | *Propagation data and prediction methods required for the design of terrestrial line-of-sight systems*, P.530-19 (09/2025), in force | Terrestrial LOS design: multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | https://www.itu.int/rec/R-REC-P.530/en |
| `ITU-P.617-6` | *Propagation prediction techniques and data required for the design of trans-horizon radio-relay systems*, P.617-6 (09/2025), in force | Trans-horizon radio-relay: tropospheric scatter, diffraction, ducting/layer reflection, anomalous propagation | Fixed trans-horizon design; climate/geometry assumptions | https://www.itu.int/rec/R-REC-P.617/en |
| `ITU-P.372-18` | *Radio noise*, P.372-18 (09/2026), in force | Background radio noise 0.1 Hz–100 GHz: lightning, atmospheric gases, clouds, rain, Earth, galaxy, man-made | Statistical background; local man-made noise variable; not receiver model | https://www.itu.int/rec/R-REC-P.372/en |
| `ITU-P.531-16` | *Ionospheric propagation data and prediction methods required for the design of satellite networks and systems*, P.531-16 (09/2025), in force | Faraday rotation, TEC group delay/phase advance, scintillation, refraction, Doppler; ionospheric effects 0.1–12 GHz or above critical to tens GHz; references GISM report P.2097 | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits | https://www.itu.int/rec/R-REC-P.531/en |
| `ITU-P.2146-0` | *Sea surface bistatic scattering*, P.2146-0 (08/2022), in force | Bistatic scattering/coherent reflection coefficients for sea surface up to 100 GHz, wind 0.5–25 m/s | Excludes grazing incidence; sea-state/wind inputs; not full link model | https://www.itu.int/rec/R-REC-P.2146/en |

**Source version/access notes:** Source versions/status are those recorded in Catalog v1.0 §12 as of 2026-12-22; re-verification is required when editing under Catalog §13.1/§13.2. P.531-16 absorption wording is flagged in G-13. No source URL is presented as proof of validation or amateur suitability.

## 11. Review and change record

### 11.1 Version and change history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-23 | Draft for review | Initial complete Family 01 draft assembled from accepted WP outputs and integration matrix; all 30 IDs and template fields populated; gaps/limitations recorded | `PD-F01-003`–`PD-F01-008`; `PD-F01-009` |
| 0.2 | 2026-12-23 | Draft for review — author QA completed | Author QA corrections: corrected G-07/§7.1 IARU-BAND-PLANS source-register statement; repaired §7.2 table and corrected abridged role annotations; added candidate typed-relationship statements/limitations from Catalog; added README front-matter links; updated stale gap/action wording and review/status record; normalized terrain status punctuation; added author-QA references | `PD-F01-010` (see `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`) |

### 11.2 Review and approval record

| Stage | Task | Status | Notes |
| --- | --- | --- | --- |
| Draft assembly | `PD-F01-009` | `ACCEPTED` (Product Owner, 2026-12-23) | Initial v0.1 draft and execution report accepted; final Family Document acceptance remains `PD-F01-012` |
| Author QA and internal consistency review | `PD-F01-010` | Execution completed 2026-12-23 — `REVIEW` | Author QA report `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` and v0.2 corrections awaiting Product Owner review/acceptance; not independent review |
| Independent review | `PD-F01-011` | Not authorized / `BACKLOG` | Reviewer not author; findings Critical/Major/Minor; no self-acceptance |
| Product Owner decision | `PD-F01-012` | Not authorized / `BACKLOG` | Only Product Owner can accept/conditionally accept/reject and hand off template |

Open comments/residual issues are recorded in §8 and `PD-F01-010` QA report; no independent reviewer/approver sign-off exists yet. Changes require traceable version entries and must preserve stable IDs/source governance.

## Appendix A — Coverage and QA verification for this draft

| Check | Result |
| --- | --- |
| Canonical Family 01 IDs as primary entries | **30/30 exactly once** (`CON-*` headings in §3; partition 6 + 9 + 6 + 5 + 4) |
| Preferred names / roles / knowledge statuses | **30/30 match Catalog §10.2** |
| Source/role strings | **30/30 match Catalog §10.2**; 26 unique keys resolve in §12; no unknown/extra source |
| Template fields per entry | All 17 required label groups present per entry (identity, roles, definition, four-way applicability, geography/time/environment, media, observables, observation, detection, models, capabilities, sources, knowledge status, education, open questions, review metadata, implementation/provider/runtime separation) |
| Capability cells | 30 concepts × 8 `CAP-*` columns all `EVIDENCE-NOT-ASSESSED`; no capability/validation inference |
| Pending status preserved | `CON-NEAR-GROUND-PROPAGATION` remains Research-pending/`research_pending`; no status upgraded |
| Boundaries/terminology | Cross-WP/integration manual QA passed; Catalog §2.3/§6.2 disambiguations preserved; explicit typed relationships restated only where Catalog records them; no contradiction with Catalog (author QA v0.2) |
| Taxonomy/IDs/source changes | None; no Catalog or Product Brief modification; only authorized Family 01 draft created under `docs/catalog/` plus governance/index bookkeeping |
| Markdown structure/links | Tables, headings, local document links and explicit entry anchors checked; §7.2 table repair and all table/columns verified after author QA v0.2; no broken local link |
| Known limitations | G-01–G-13 remain visible in §8; no validation or amateur-suitability claim; G-07 now accurately notes registered `IARU-BAND-PLANS` guidance was not reviewed/used |


*End of Family 01 draft (v0.2). Author QA `PD-F01-010` completed; full-text source verification, independent review and Product Owner acceptance remain pending.*
