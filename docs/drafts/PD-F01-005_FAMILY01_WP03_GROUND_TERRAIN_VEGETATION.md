# PD-F01-005 — Family 01 WP-03 Research Notes and Draft Entries: Ground, Terrain, Near-Ground and Vegetation

> **Task:** `PD-F01-005` — WP-03 research and draft: ground, terrain, near-ground and vegetation  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner instruction “aceptados, avancemos” after accepting `PD-F01-001` and `PD-F01-002`.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-008` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.  
> **Basis:** `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §10.1–§10.4, §11, §12, §13.2–§13.4), `docs/PRODUCT_BRIEF.md`, `PD-F01-001`, `PD-F01-002`.  
> **Document class:** Authorized working research/draft deliverable for review; not the Family 01 Family Document and not authoritative over the Catalog. No taxonomy, ID, role, status, source or linked-entity record is changed or created.

## 1. Scope, method and verification limits

- **Assigned canonical concepts (6):** `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-NEAR-GROUND-PROPAGATION`, `CON-VEGETATION`, `CON-VEGETATION-ATTENUATION`.
- **Method:** Structured desk synthesis from Catalog concept rows, §2.3 distinctions, §10.4 template, §11 uncertainties and §12 source-register metadata. No new sources selected.
- **Verification limitation:** primary-source full texts were not independently re-reviewed in this WP; scope/limits are inherited from Catalog/§12 and Phase 2.3.7/2.3.8. `CON-TERRAIN` topographic-data scope and `CON-NEAR-GROUND-PROPAGATION` research-pending status are preserved strictly; no context source is relabeled direct.
- **Conventions:** Four-way applicability separated; no physical cutoff inferred from model scope; no amateur band-plan claim without registered IARU/national source; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Out of scope:** Other 24 Family 01 concepts; Family 01 document creation; taxonomy/ID/role/status changes; new source claims; implementation/product work.

## 2. Assigned concept coverage

| Canonical ID | Preferred name | Role(s) | Catalog knowledge status | Draft entry |
| --- | --- | --- | --- | --- |
| `CON-GROUND-ELECTRICAL-PROPERTIES` | Ground conductivity/permittivity | MED | Established; local variability | §4.1 |
| `CON-TERRAIN` | Terrain / digital topography | MED | Established; topographic-data scope; obstruction/shadowing context-limited | §4.2 |
| `CON-TERRAIN-ROUGHNESS` | Terrain irregularity | MED | Established | §4.3 |
| `CON-NEAR-GROUND-PROPAGATION` | Near-ground propagation / height gain | ENV | Research-pending; `research_pending` (site-dependent; direct source required) | §4.4 |
| `CON-VEGETATION` | Vegetation | MED | Established; empirical/site-dependent | §4.5 |
| `CON-VEGETATION-ATTENUATION` | Vegetation attenuation | EFF | Established; scope-limited | §4.6 |

## 3. Source extracts used in this WP

All keys resolve in Catalog §12; source scope/limitations are carried from the register. Full-text verification remains limited.

| Source key | Version/status and scope (Catalog §12) | Registered limitations | Use in WP-03 |
| --- | --- | --- | --- |
| `ITU-P.527-6` | P.527-6 (09/2021), in force — electrical characteristics of Earth's surface; complex permittivity/conductivity up to 1000 GHz; below-30 MHz attachment | Ground electrical properties; local heterogeneity unresolved | Direct for ground electrical properties; context for ground wave/near-ground |
| `ITU-P.832-4` | P.832-4 (07/2015), in force — World Atlas of Ground Conductivities; global maps for P.368 | Coarse atlas; local/geological variation | Model reference for ground electrical properties |
| `ITU-P.368-10` | P.368-10 (08/2022), in force — ground-wave prediction 10 kHz–30 MHz | <30 MHz; ground-wave method; local ground data matter | Context for ground electrical properties/near-ground |
| `ITU-P.1058-2` | P.1058-2 (10/1999), in force — digital topographic databases for propagation studies | Older data-format guidance; resolution/accuracy limits | Direct for `CON-TERRAIN` topographic-data scope |
| `ITU-P.1511-3` | P.1511-3 (08/2024), in force — topography for Earth-space propagation modelling | Earth-space topography; not clutter/vegetation | Direct for `CON-TERRAIN` topographic-data scope |
| `ITU-P.1812-8` | P.1812-8 (09/2025), in force — path-specific terrestrial method 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges | Not air-ground/space-Earth; terrestrial service assumptions | Model for `CON-TERRAIN`; context for near-ground |
| `ITU-P.526-16` | P.526-16 (11/2025), in force — diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed | Context for terrain obstruction/shadowing and terrain roughness |
| `ITU-P.310-11` | P.310-11 (09/2025), in force — non-ionized-media terminology | Definitions only; no prediction | Direct B8 terrain irregularity |
| `ITU-P.833-10` | P.833-10 (09/2021), in force — attenuation in vegetation; models, fade dynamics, delay spread data | Site/species/season/weather dependent | Direct/model for vegetation and vegetation attenuation |
| `ITU-P.2108-2` | P.2108-2 (11/2026), in force — clutter loss 30 MHz–100 GHz | Statistical; local clutter data better | Context for vegetation and near-ground (not direct vegetation proof) |

## 4. Draft concept entries

### 4.1 `CON-GROUND-ELECTRICAL-PROPERTIES` — Ground conductivity/permittivity

- **Catalog identity:** `concept_id` `CON-GROUND-ELECTRICAL-PROPERTIES`; `id_status` stable; preferred English name **Ground conductivity/permittivity**; aliases/abbreviations: ground conductivity, ground permittivity; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: electrical characteristics of the Earth surface, including conductivity/permittivity; not a propagation mechanism or `CON-GROUND-WAVE` itself. It is an environmental medium property feeding ground-wave and near-ground propagation.
- **Definition and physical explanation:** Complex electrical characteristics (conductivity/permittivity) of Earth-surface materials, with P.527-6 covering water, sea, ice, soil and vegetation up to 1000 GHz (below-30 MHz attachment in source scope); P.832-4 provides a coarse global conductivity atlas for P.368. Local/geological heterogeneity is unresolved; a single uniform value is not assumed.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no generic physical frequency cutoff recorded; not established here. Source/data scope differs across materials and methods.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.527-6` direct source scope covers permittivity/conductivity up to 1000 GHz with below-30 MHz attachment, local heterogeneity unresolved; `ITU-P.832-4` model reference is a coarse global atlas with local/geological variation; `ITU-P.368-10` context model/source scope 10 kHz–30 MHz where local ground data matter.
- **Geographic, geomagnetic, temporal and environmental conditions:** strongly local and regional (soil, rock, water, sea, ice, vegetation cover, geology); atlas resolution is coarse. No intrinsic geomagnetic/temporal dependence recorded. Seasonal/weather changes of surface properties are not quantified in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.2 `CON-TERRAIN` — Terrain / digital topography

- **Catalog identity:** `concept_id` `CON-TERRAIN`; `id_status` stable; preferred English name **Terrain / digital topography**; aliases/abbreviations: terrain, digital topography; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: terrain/topographic representation and path profiles; not a propagation mechanism, not automatically a passive object, and not generic clutter/vegetation. Established scope is limited to topographic-data/terrain representation; obstruction/shadowing diffraction geometry is context/model and remains scope-limited.
- **Definition and physical explanation:** Terrain/topographic data describing Earth-surface form and propagation path profiles. Direct sources P.1058-2/P.1511-3 provide topographic database/data guidance (P.1058-2 digital topographic databases with older data-format guidance and resolution/accuracy limits; P.1511-3 Earth-space topography, not clutter/vegetation). Obstruction/shadowing physics is represented only via diffraction model/context (`P.526-16`, `P.1812-8`), not established as direct terrain physics in this row.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** topographic representation itself has no recorded physical frequency cutoff; diffraction interaction frequency dependence is not established in this WP.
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
- **Knowledge status and limitations:** **Established; topographic-data scope; obstruction/shadowing context-limited.** Do not present terrain data as complete physical characterization of clutter or obstruction; diffraction interaction evidence remains limited.
- **Education notes:** *Plain language:* digital maps/heights of the ground used to describe the shape of a radio path. *Accessible science:* terrain profiles show hills/valleys and clearance; diffraction around terrain affects beyond-LOS paths. *Technical layer:* distinguish topographic-data scope from diffraction model/context; note resolution/accuracy caveats. *Misconceptions:* “terrain data includes all buildings and trees” and “topography alone predicts obstruction loss.” *Accessibility:* text explanation and path-profile table; no color-only cues.
- **Open questions:** (1) Verify P.1058-2/P.1511-3 resolution/accuracy statements and intended path types in full text. (2) Identify independent evidence for terrain diffraction/obstruction beyond context/model references without overstating. (3) Clarify data provenance/resolution requirements for Family 01 and future implementation inputs.
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.3 `CON-TERRAIN-ROUGHNESS` — Terrain irregularity

- **Catalog identity:** `concept_id` `CON-TERRAIN-ROUGHNESS`; `id_status` stable; preferred English name **Terrain irregularity**; aliases/abbreviations: terrain roughness; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: statistical terrain variation (P.310-11 B8), affecting diffraction/clutter; distinct from `CON-TERRAIN` (topographic representation), a specific obstacle, or `CON-CLUTTER-LOSS` effect.
- **Definition and physical explanation:** An environmental/medium characterization of statistical terrain variation/irregularity, P.310-11 B8. It affects diffraction/clutter processes but is not itself a loss effect; quantitative statistical parameters are not asserted in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.4 `CON-NEAR-GROUND-PROPAGATION` — Near-ground propagation / height gain

- **Catalog identity:** `concept_id` `CON-NEAR-GROUND-PROPAGATION`; `id_status` stable; preferred English name **Near-ground propagation / height gain**; aliases/abbreviations: height gain, near-ground propagation; prior working labels: none recorded.
- **Roles / dimensions:** `ENV`. Boundary: antenna-height/ground-proximity effects on ground wave, reflection, diffraction and Fresnel illumination; site-specific. It is an environment/reception-context concept, not a loss effect or a mode by itself.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding. Pending status is not resolved by this WP.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.5 `CON-VEGETATION` — Vegetation

- **Catalog identity:** `concept_id` `CON-VEGETATION`; `id_status` stable; preferred English name **Vegetation**; aliases/abbreviations: foliage/canopy environment; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: vegetation/foliage/canopy as a physical propagation medium/environment with attenuation, scattering and depolarization context; distinct from `CON-VEGETATION-ATTENUATION` (effect), `CON-CLUTTER-LOSS` (clutter effect) and specific mechanisms like absorption/scattering.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.6 `CON-VEGETATION-ATTENUATION` — Vegetation attenuation

- **Catalog identity:** `concept_id` `CON-VEGETATION-ATTENUATION`; `id_status` stable; preferred English name **Vegetation attenuation**; aliases/abbreviations: foliage attenuation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: attenuation/fade/delay effects through vegetation, P.833-10; channel effect/outcome, distinct from vegetation medium (`CON-VEGETATION`), mechanisms (absorption/scattering/depolarization), and `CON-CLUTTER-LOSS`.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-005`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

## 5. WP-03 QA record and residual gaps

- **Coverage:** all 6 assigned IDs appear exactly once; names/roles/statuses match Catalog.
- **Status/pending checks:** `CON-TERRAIN` retains topographic-data scope and obstruction/shadowing context limit; `CON-NEAR-GROUND-PROPAGATION` remains Research-pending/`research_pending` with no direct source relabeled; `CON-VEGETATION` empirical/site-dependent and `CON-VEGETATION-ATTENUATION` scope-limited preserved.
- **Source keys/roles:** all 10 keys resolve in §12; per-entry role strings match Catalog. Full-text verification not performed.
- **Applicability/capability:** four-way separation per entry; no invented frequency ranges/amateur allocations; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Residual gaps:** near-ground direct-source gap; terrain obstruction physics scope; primary-text verification; no new `MOD`/`EVD`/`SIG`/`OBS` records; integration matrix remains `PD-F01-008`.
- **Markdown QA:** headings/bullets/tables validated; no links to nonexistent local files.
