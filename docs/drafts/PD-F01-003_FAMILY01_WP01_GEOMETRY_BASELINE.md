# PD-F01-003 — Family 01 WP-01 Research Notes and Draft Entries: Geometry and Propagation Baseline

> **Task:** `PD-F01-003` — WP-01 research and draft: geometry and propagation baseline  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner instruction “aceptados, avancemos” after accepting `PD-F01-001` and `PD-F01-002`; authorizes the five dependent Family 01 concept WPs.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-008` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.  
> **Basis:** `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §10.1–§10.4, §12, §13.2–§13.4), `docs/PRODUCT_BRIEF.md`, Protocol from `PD-F01-002` (`docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`), and `PD-F01-001` (`docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md`).  
> **Document class:** Authorized working research/draft deliverable for review. It is **not** the Family 01 Family Document, is not authoritative over the Catalog, and does not create `MOD-*`, `EVD-*`, `SIG-*`, `OBS-*` or `CAP-*` records.

## 1. Scope, method and verification limits

- **Assigned canonical concepts (6):** `CON-FREE-SPACE`, `CON-LINE-OF-SIGHT`, `CON-FRESNEL-ZONE`, `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE`, `CON-EFFECTIVE-EARTH-RADIUS`.
- **Method:** Structured desk synthesis from Catalog v1.0 concept rows, approved disambiguation rules (§2.3), concept-entry template (§10.4), source register (§12) and inherited Phase 2.3.7/2.3.8 limitations. No taxonomy, stable ID, role, source assignment or knowledge status was changed.
- **Source verification limitation:** This WP did **not** independently re-verify the full text of ITU-R Recommendations or other primary sources; it verifies internal consistency with the Catalog and source-register metadata. The verification limitations recorded in Catalog §10.1/§13.2 and the Phase 2.3.7/2.3.8 records remain in force. Claims requiring clause-level confirmation are listed as open questions.
- **Conventions:** Four-way applicability is kept explicit; model/source-scope ranges are not represented as physical frequency boundaries. No amateur allocation or regional band-plan fact is asserted because IARU/national band-plan sources are not registered in §12 and were not reviewed. All capability cells remain `EVIDENCE-NOT-ASSESSED`. No validation, accuracy, amateur-suitability or provider claim is made.
- **Out of scope:** The other 24 Family 01 concepts; creating the Family 01 document (`docs/catalog/`); changing taxonomy/IDs/relationships/source roles/statuses; introducing unregistered sources; family 02–07 work; implementation/product design.

## 2. Assigned concept coverage

| Canonical ID | Preferred name | Role(s) | Catalog knowledge status | Draft entry |
| --- | --- | --- | --- | --- |
| `CON-FREE-SPACE` | Free-space propagation | MODE | Established | §4.1 |
| `CON-LINE-OF-SIGHT` | Line-of-sight propagation (LOS) | GEOM | Established | §4.2 |
| `CON-FRESNEL-ZONE` | Fresnel zones | GEOM | Established; geometry concept | §4.3 |
| `CON-RADIO-HORIZON` | Radio horizon | GEOM | Established | §4.4 |
| `CON-EARTH-CURVATURE` | Earth curvature / Earth bulge geometry | GEOM | Established; geometry concept | §4.5 |
| `CON-EFFECTIVE-EARTH-RADIUS` | Effective Earth radius / effective Earth-radius factor k | GEOM | Established; model-dependent | §4.6 |

## 3. Source extracts used in this WP

All keys below resolve in Catalog §12. Source scope/limitations are carried from the register; full-text verification is inherited as limited (see §1).

| Source key | Version/status and scope (Catalog §12) | Registered limitations | Use in WP-01 |
| --- | --- | --- | --- |
| `ITU-P.310-11` | P.310-11 (09/2025), in force — definitions of terms relating to propagation in non-ionized media; free-space/LOS/radio horizon, refraction regimes, ducts/ducting, multipath, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source | Direct definitions B1/B2/B3/C16/C17; context for Earth curvature |
| `ITU-P.525-5` | P.525-5 (11/2024), in force — calculation of free-space attenuation | Free-space only; no atmosphere/obstacles | Model reference for free-space attenuation |
| `ITU-P.526-16` | P.526-16 (11/2025), in force — propagation by diffraction; diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed | Direct geometry support for Fresnel zones/Earth curvature; diffraction boundary for LOS/Fresnel |
| `ITU-P.530-19` | P.530-19 (09/2025), in force — propagation data and prediction methods for terrestrial line-of-sight systems; multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | Direct Fresnel/Earth-curvature geometry support; context for LOS |
| `ITU-P.1058-2` | P.1058-2 (10/1999), in force — digital topographic databases for propagation studies | Older data-format guidance; resolution/accuracy limits | Context for Fresnel-zone clearance/topography |
| `ITU-P.834-9` | P.834-9 (12/2017), in force — effects of tropospheric refraction; ray bending, ducting layers, effective Earth radius, apparent elevation/boresight, path length | Large-scale refraction; not small-scale turbulence/duct prediction from NWP | Context for radio horizon; model reference for effective Earth radius |

## 4. Draft concept entries

### 4.1 `CON-FREE-SPACE` — Free-space propagation

- **Catalog identity:** `concept_id` `CON-FREE-SPACE`; `id_status` stable; preferred English name **Free-space propagation**; aliases/abbreviations: none recorded in Catalog; prior working labels: none recorded in Catalog.
- **Roles / dimensions:** `MODE`. Catalog boundary: ideal homogeneous dielectric medium baseline (P.310-11 B1); **not LOS**. The free-space attenuation method (`ITU-P.525-5`) is a model reference for this baseline, not a definition of `CON-LINE-OF-SIGHT`.
- **Definition and physical explanation:** Catalog scope defines free-space propagation as propagation in an ideal homogeneous dielectric medium without obstacles or atmospheric/ionospheric structure. It is the baseline against which other modes and channel effects are distinguished; it must not be collapsed into line-of-sight geometry or into a complete prediction of real paths.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical frequency boundary is recorded for the concept itself; not established in this WP. Do not infer a physical cutoff from a model.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified against IARU or national band plans in this WP; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.525-5` is registered only for calculation of free-space attenuation, free-space only, without atmosphere or obstacles. Its full-text scope/conditions were not re-verified in this WP.
- **Geographic, geomagnetic, temporal and environmental conditions:** the concept assumes an ideal homogeneous medium; regional geography, geomagnetic conditions and temporal variability are not part of the ideal baseline. Real-path applicability depends on terrain, atmosphere, vegetation and structures (other concepts/families).
- **Media and environmental drivers:** ideal homogeneous dielectric medium; no specific `MED`/`ENV` concept record is linked in the Catalog row. Contrast with real media such as `CON-ATMOSPHERE`, `CON-TERRAIN`, `CON-VEGETATION` and `CON-SEA-SURFACE`.
- **Observables and signatures:** no `SIG-*` record is assigned in the Catalog row. `SIG-FIELD-STRENGTH` is a canonical seed for field-strength observations, but no direct signature mapping is asserted here.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category or operational observation method claimed. Future empirical mapping would require a defined observation record and calibration/lineage.
- **Detection possibilities:** no detection method or evidence for an event/condition assertion is assessed; `CAP-DETECTION` is not evidence-bearing here.
- **Models and prediction methods:** `ITU-P.525-5` (model) provides free-space attenuation, free-space only; `ITU-P.310-11` (direct) supplies terminology B1. No `MOD-*` record is registered in Catalog v1.0; no service-vs-amateur suitability or validation claim is made.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B1); model: ITU-P.525-5`. Roles/status match Catalog. Full primary-text clauses were not independently verified in this WP; inherit Catalog/Phase 2.3.7–2.3.8 limitations.
- **Knowledge status and limitations:** **Established** (within the Catalog scope of an ideal homogeneous-medium baseline; no real-path validation, accuracy or amateur-suitability claim).
- **Education notes:** *Plain language:* propagation with no obstacles or atmosphere effects, used as a reference baseline. *Accessible science:* a homogeneous ideal medium lets energy spread without boundary interactions; real atmospheres and obstacles add effects. *Technical layer:* distinguish B1 free-space terminology, `ITU-P.525-5` attenuation model scope and LOS geometry. *Misconceptions:* “free-space propagation means any unobstructed path” and “free-space attenuation is the total loss on a real link”; both would improperly absorb other concepts/effects. *Accessibility:* present as text and a simple table comparing ideal baseline vs added mechanisms; do not rely on color.
- **Open questions:** (1) Confirm the exact P.310-11 B1 wording and any scope qualifications from the primary text. (2) Confirm whether P.525-5 contains frequency/geometry conditions beyond free-space-only scope. (3) Document in a later Family document which family concepts use free-space as a baseline versus a realized mode.
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; task `PD-F01-003`, status `REVIEW`; no independent scientific review or Product Owner acceptance of this entry yet; full-text source verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 4.2 `CON-LINE-OF-SIGHT` — Line-of-sight propagation (LOS)

- **Catalog identity:** `concept_id` `CON-LINE-OF-SIGHT`; `id_status` stable; preferred English name **Line-of-sight propagation (LOS)**; aliases/abbreviations: LOS (preferred-name abbreviation); prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: direct-ray clearance condition where diffraction is negligible (P.310-11 B2); distinct from `CON-FREE-SPACE` (medium baseline) and from `CON-FRESNEL-ZONE` (clearance volume) and `CON-RADIO-HORIZON` (tangency locus).
- **Definition and physical explanation:** LOS is a geometric condition describing a direct ray between endpoints with clearance such that diffraction is negligible. Catalog §2.3 separates it from free-space propagation; it is not itself a medium or mechanism. Real-path clearance depends on terrain, structures, vegetation and atmospheric refraction, which are separate concepts/families.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the geometry concept; not established in this WP.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.530-19` is context only in this row (terrestrial fixed LOS service design; not all amateur/terrain geometries); `ITU-P.310-11` supplies the definition. No model-role source is assigned in the Catalog row for LOS itself; no dedicated `MOD-*` is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** clearance is path/site-specific and can depend on terrain, buildings, vegetation and atmospheric refraction; the Catalog row records no intrinsic geographic/geomagnetic/temporal restriction. Temporal variability of real clearance is an applicability condition to document, not part of the geometric definition.
- **Media and environmental drivers:** clearance can be constrained by `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-BUILT-ENVIRONMENT`, `CON-VEGETATION` and atmospheric refraction (`CON-ATMOSPHERIC-REFRACTION`); these are interactions/constraints, not synonyms for LOS.
- **Observables and signatures:** no `SIG-*` record assigned. Clearance or field-strength behavior would require separate geometry/field observation records; no signature mapping claimed.
- **Observation methods and provenance:** no `OBS-*` record assigned; no provenance category set; no operational observation capability claimed.
- **Detection possibilities:** LOS is a geometric condition/concept, not by itself evidence of an event; no `CAP-DETECTION` method assessed.
- **Models and prediction methods:** `ITU-P.530-19` (context) concerns fixed terrestrial LOS design including multipath/fading and other effects, not an LOS definition; `ITU-P.310-11` (direct) provides B2. No validated amateur-path predictor is assigned in this row.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`** (no capability review performed; draft date 2026-12-23).
- **Source references and role labels:** `direct: ITU-P.310-11 (B2); context: ITU-P.530-19`. Full primary-text clauses not independently verified in this WP; inherit Catalog/Phase 2.3.7–2.3.8 limitations.
- **Knowledge status and limitations:** **Established** (geometric direct-ray clearance condition with diffraction negligible). It does not assert actual path performance, absence of all impairment, or a fixed clearance threshold in this draft.
- **Education notes:** *Plain language:* the direct path between two points where obstacles do not significantly bend/diffract the wave. *Accessible science:* a geometric clearance condition; real links also encounter reflection, atmospheric bending, multipath and attenuation. *Technical layer:* B2 definition; distinguish from free space, Fresnel volume and radio horizon. *Misconceptions:* “LOS means free space,” “LOS is an optical-only condition,” and “radio and geometric horizons are always the same.” *Accessibility:* use a text-described direct-ray diagram and a table of contrasted concepts.
- **Open questions:** (1) Confirm B2 exact wording and the intended negligibility/clearance criterion from P.310-11. (2) Define how Fresnel-zone clearance quantification relates to the concept using primary P.526-16/P.530-19 text. (3) Document where P.530-19 fixed-service applicability does/does not transfer to amateur paths.
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; task `PD-F01-003`, status `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

### 4.3 `CON-FRESNEL-ZONE` — Fresnel zones

- **Catalog identity:** `concept_id` `CON-FRESNEL-ZONE`; `id_status` stable; preferred English name **Fresnel zones**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: ellipsoidal volumes around the direct ray used for clearance/interference geometry; not a propagation mechanism or path architecture. Related by geometry to `CON-LINE-OF-SIGHT` and diffraction (`CON-DIFFRACTION`); `CON-TERRAIN`/topographic data supply environment inputs.
- **Definition and physical explanation:** Fresnel zones are ellipsoidal volumes around the direct ray, describing clearance/interference geometry. The Catalog row assigns direct support from diffraction/terrestrial LOS geometry sources and context from topographic database guidance. The concept describes a geometric volume; obstruction within the volume leads to diffraction effects treated under `CON-DIFFRACTION`.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in this WP; no physical cutoff recorded. The Catalog describes ellipsoidal volumes around the direct ray; no wavelength-dependent formula or cutoff is asserted here.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; `PD-F01-003`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

### 4.4 `CON-RADIO-HORIZON` — Radio horizon

- **Catalog identity:** `concept_id` `CON-RADIO-HORIZON`; `id_status` stable; preferred English name **Radio horizon**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: locus where direct rays from a point source are tangent to Earth; differs from geometric horizon because of atmospheric refraction (P.310-11 B3). Explicitly separate from `CON-EARTH-CURVATURE` and `CON-EFFECTIVE-EARTH-RADIUS`.
- **Definition and physical explanation:** Radio horizon is the geometric locus of tangency of direct rays from a point source to Earth in the presence of atmospheric refraction. It is not the geometric horizon because refraction bends rays; it is not the Earth-curvature concept itself, nor the effective-Earth-radius device, though effective-radius geometry may represent refractive conditions.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the horizon geometry; not established in this WP.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; `PD-F01-003`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

### 4.5 `CON-EARTH-CURVATURE` — Earth curvature / Earth bulge geometry

- **Catalog identity:** `concept_id` `CON-EARTH-CURVATURE`; `id_status` stable; preferred English name **Earth curvature / Earth bulge geometry**; aliases/abbreviations: Earth curvature, Earth bulge geometry; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: geometric curvature of Earth relevant to terrestrial path profiles, clearance, horizon and diffraction geometry. Distinct from `CON-EFFECTIVE-EARTH-RADIUS` (modeling device for refractive atmospheres) and `CON-RADIO-HORIZON` (tangency geometry including refraction).
- **Definition and physical explanation:** Earth curvature/Earth bulge geometry accounts for the departure of Earth's surface from a plane along a path, affecting path profiles, clearance, horizon and diffraction geometry. It is a geometric input to path calculations, not a propagation mechanism; the effective Earth-radius concept is a separate parameterization used to simplify ray geometry.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** geometric path geometry has no recorded physical frequency cutoff; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; `PD-F01-003`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

### 4.6 `CON-EFFECTIVE-EARTH-RADIUS` — Effective Earth radius / effective Earth-radius factor k

- **Catalog identity:** `concept_id` `CON-EFFECTIVE-EARTH-RADIUS`; `id_status` stable; preferred English name **Effective Earth radius / effective Earth-radius factor k**; aliases/abbreviations: effective Earth radius, effective Earth-radius factor k; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM`. Boundary: radius of a hypothetical spherical Earth without atmosphere giving straight-line paths with the same heights/ground distances (P.310-11 C16/C17); **model-dependent**; standard-atmosphere k is a reference condition, not universal. Distinct from `CON-EARTH-CURVATURE` and `CON-RADIO-HORIZON`.
- **Definition and physical explanation:** A geometric transformation parameter: replace refractive ray bending by straight-line propagation over a hypothetical Earth of effective radius/factor k, preserving heights/ground distances for the assumed atmospheric profile. It is not a physical change to Earth's radius and not a universal constant; its value depends on refractive conditions/model assumptions.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the parameterization; concept is model-dependent, not established as a frequency-limited physical phenomenon. Not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23 from Catalog v1.0; `PD-F01-003`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed; no inference from scientific/capability status.

## 5. WP-01 QA record and residual gaps

- **Coverage:** all 6 assigned IDs appear exactly once as draft entries and match Catalog names/roles/statuses.
- **Source keys/roles:** `ITU-P.310-11`, `ITU-P.525-5`, `ITU-P.526-16`, `ITU-P.530-19`, `ITU-P.1058-2`, `ITU-P.834-9` all resolve in Catalog §12; per-entry role strings copied from Catalog.
- **Boundaries preserved:** free-space ≠ LOS; radio horizon ≠ Earth curvature ≠ effective Earth radius; Fresnel zone is geometry, not a mechanism/mode.
- **Applicability/capabilities:** four-way separation present per entry; no amateur allocation or physical boundary invented; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Residual gaps:** primary-source clause verification not performed; numerical clearance/curvature formulas not authored; no new source records; general Family 01 integration/matrix remains `PD-F01-008` (not authorized here).
- **Markdown QA:** headings/bullets/tables validated; no links to nonexistent local files.
