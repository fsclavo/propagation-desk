# PD-F01-004 — Family 01 WP-02 Research Notes and Draft Entries: Guided Waves and Fundamental Mechanisms

> **Task:** `PD-F01-004` — WP-02 research and draft: guided waves and fundamental mechanisms  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner instruction “aceptados, avancemos” after accepting `PD-F01-001` and `PD-F01-002`.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-008` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.  
> **Basis:** `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §10.1–§10.4, §11, §12, §13.2–§13.4), `docs/PRODUCT_BRIEF.md`, `PD-F01-001`, `PD-F01-002`.  
> **Document class:** Authorized working research/draft deliverable for review; not the Family 01 Family Document and not authoritative over the Catalog. No taxonomy, ID, role, status, source register or linked-entity record is changed or created.

## 1. Scope, method and verification limits

- **Assigned canonical concepts (9):** `CON-GROUND-WAVE`, `CON-SURFACE-WAVE`, `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`.
- **Method:** Structured desk synthesis from Catalog rows, §2.3 disambiguation, §10.4 template, §11 uncertainties and §12 register metadata. No new external source was selected or registered.
- **Verification limitation:** No primary-source full-text clause verification was performed in this WP; source scopes/limitations are inherited from §12 and Phase 2.3.7/2.3.8 records. Model/source frequency ranges are labeled as such and are not converted into physical boundaries. General-mechanism breadth for `CON-SCATTERING` and `CON-ABSORPTION` is flagged rather than overstated.
- **Conventions:** Four-way applicability separated; no amateur allocation/band-plan facts asserted without IARU/national sources; all eight `CAP-*` cells remain `EVIDENCE-NOT-ASSESSED`; no `SIG-*`/`OBS-*`/`MOD-*`/`EVD-*` records invented.
- **Out of scope:** Other 21 Family 01 concepts; creating Family 01 document; taxonomy/ID/role/status changes; new source claims; other families; implementation/product work.

## 2. Assigned concept coverage

| Canonical ID | Preferred name | Role(s) | Catalog knowledge status | Draft entry |
| --- | --- | --- | --- | --- |
| `CON-GROUND-WAVE` | Ground wave | MODE | Established | §4.1 |
| `CON-SURFACE-WAVE` | Surface wave | MECH | Established | §4.2 |
| `CON-EARTH-IONOSPHERE-WAVEGUIDE` | Earth–ionosphere waveguide | MODE | Established; scope-limited | §4.3 |
| `CON-WAVEGUIDE-GUIDED-PROPAGATION` | Waveguide-guided propagation (VLF/LF) | MODE | Established; scope-limited | §4.4 |
| `CON-WAVE-HOP-PROPAGATION` | Wave-hop propagation (LF/VLF) | MODE/GEOM | Established; scope-limited | §4.5 |
| `CON-REFLECTION` | Reflection (specular/rough) | MECH | Established | §4.6 |
| `CON-DIFFRACTION` | Diffraction (knife-edge/rounded/Earth curvature) | MECH | Established | §4.7 |
| `CON-SCATTERING` | Scattering (general physical mechanism) | MECH | Established; general mechanism | §4.8 |
| `CON-ABSORPTION` | Absorption (general physical mechanism) | MECH | Established; general mechanism | §4.9 |

## 3. Source extracts used in this WP

All keys resolve in Catalog §12; source scope/limitations are carried from the register. Full-text verification remains limited (see §1).

| Source key | Version/status and scope (Catalog §12) | Registered limitations | Use in WP-02 |
| --- | --- | --- | --- |
| `ITU-P.310-11` | P.310-11 (09/2025), in force — definitions of terms relating to propagation in non-ionized media | Definitions only; no prediction; not ionospheric terminology source | Direct reflection B5–B7, scattering C27/C30; context for surface wave, waveguide/modes, diffraction, absorption |
| `ITU-P.368-10` | P.368-10 (08/2022), in force — ground-wave propagation prediction method for frequencies between 10 kHz and 30 MHz | <30 MHz; ground-wave method; local ground data matter | Direct for ground wave/surface wave; context ground electrical properties/near-ground |
| `ITU-P.527-6` | P.527-6 (09/2021), in force — electrical characteristics of the surface of the Earth; complex permittivity/conductivity up to 1000 GHz; below-30 MHz attachment | Ground electrical properties; local heterogeneity unresolved | Context for ground/surface wave and Earth–ionosphere waveguide |
| `ITU-P.832-4` | P.832-4 (07/2015), in force — World Atlas of Ground Conductivities; global maps for P.368 | Coarse atlas; local/geological variation | Context for ground-wave inputs |
| `ITU-P.684-8` | P.684-8 (08/2022), in force — field-strength prediction below about 150 kHz; waveguide and wave-hop methods below ~150 kHz | Low-frequency waveguide/wave-hop; D-region/ground conductivity | Direct/model for waveguide/wave-hop; context for ground wave, Earth–ionosphere waveguide |
| `ITU-P.372-18` | P.372-18 (09/2026), in force — radio noise 0.1 Hz–100 GHz | Statistical background; local man-made noise variable; not receiver model | Context only for Earth–ionosphere waveguide row |
| `ITU-P.526-16` | P.526-16 (11/2025), in force — diffraction models for obstacle types/geometries | Diffraction only; terrain/clutter/vegetation corrections may be needed | Direct for diffraction |
| `ITU-P.1812-8` | P.1812-8 (09/2025), in force — path-specific terrestrial method 30 MHz–6 GHz, 0.25–~3000 km, p/pL ranges | Not air-ground/space-Earth; terrestrial service assumptions | Context for diffraction |
| `ITU-P.2146-0` | P.2146-0 (08/2022), in force — sea-surface bistatic scattering/coherent reflection up to 100 GHz, wind 0.5–25 m/s | Excludes grazing; sea-state/wind inputs; not full link model | Context for reflection; model for scattering |
| `ITU-P.530-19` | P.530-19 (09/2025), in force — terrestrial LOS design; multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | Context for reflection |
| `ITU-P.617-6` | P.617-6 (09/2025), in force — trans-horizon radio-relay; tropospheric scatter, diffraction, ducting/layer reflection, anomalous propagation | Fixed trans-horizon design; climate/geometry assumptions | Model reference for scattering |
| `ITU-P.452-18` | P.452-18 (10/2023), in force — interference prediction above about 100 MHz incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast | Model reference for scattering |
| `ITU-P.531-16` | P.531-16 (09/2025), in force — ionospheric propagation for satellite networks; Faraday, TEC delay, scintillation, refraction, Doppler; 0.1–12 GHz or above critical to tens GHz | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits | Direct for ionospheric absorption aspect |
| `ITU-P.676-13` | P.676-13 (08/2022), in force — gaseous attenuation/effects 1–1000 GHz, approximate 1–350 GHz | Requires pressure/temperature/water-vapour profiles/maps; spectroscopy/continuum uncertainty | Direct for gaseous absorption aspect |

## 4. Draft concept entries

### 4.1 `CON-GROUND-WAVE` — Ground wave

- **Catalog identity:** `concept_id` `CON-GROUND-WAVE`; `id_status` stable; preferred English name **Ground wave**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary (§2.3): umbrella mode/vocabulary term aligned with ITU-R P.368 ground-wave propagation, along/affected by finite-conductivity Earth (surface-wave/ground-reflected/diffracted components); `CON-SURFACE-WAVE` is the physical guided component/mechanism, not an exact synonym.
- **Definition and physical explanation:** Umbrella ground-wave propagation along/affected by finite-conductivity Earth, with surface-wave, ground-reflected and diffracted components represented in the concept scope. It is not a single mechanism equal to surface wave, and it is not free-space/LOS propagation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary is established in this WP; no physical cutoff inferred.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; task `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.2 `CON-SURFACE-WAVE` — Surface wave

- **Catalog identity:** `concept_id` `CON-SURFACE-WAVE`; `id_status` stable; preferred English name **Surface wave**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: interface-guided ground-bound component; distinct from ground-reflected space wave and from the umbrella ground-wave mode `CON-GROUND-WAVE`.
- **Definition and physical explanation:** Physical mechanism of a wave guided along the interface between the ground/conducting Earth and the region above, forming the ground-bound component within ground-wave propagation. It is a mechanism, not the umbrella ground-wave mode and not simple ground reflection.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in this WP; no physical cutoff recorded.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.368-10` direct source (scope 10 kHz–30 MHz ground-wave method; <30 MHz; local ground data matter); `ITU-P.527-6` context (surface permittivity/conductivity up to 1000 GHz, below-30 MHz attachment, local heterogeneity unresolved); `ITU-P.310-11` definitions only.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on ground electrical properties and local geology/soil/water/ice; local heterogeneity unresolved. No intrinsic geomagnetic/temporal dependence recorded; seasonal/weather effects on surface properties are not quantified in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.3 `CON-EARTH-IONOSPHERE-WAVEGUIDE` — Earth–ionosphere waveguide

- **Catalog identity:** `concept_id` `CON-EARTH-IONOSPHERE-WAVEGUIDE`; `id_status` stable; preferred English name **Earth–ionosphere waveguide**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary: VLF/LF guided propagation between conducting Earth and lower ionosphere (`ITU-P.684-8`); distinguished from the guided-mode formulation `CON-WAVEGUIDE-GUIDED-PROPAGATION` and wave-hop geometry `CON-WAVE-HOP-PROPAGATION` by scope/role.
- **Definition and physical explanation:** A natural waveguide propagation mode between the conducting Earth surface and the lower ionosphere in the VLF/LF range, as represented by P.684-8. It is not a structural path architecture or a tropospheric duct; it is a distinct VLF/LF guided mode.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Catalog scopes this mode to VLF/LF; no exact physical boundary established in this WP. Do not extend below-~150 kHz source scope into a universal physical cutoff.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.4 `CON-WAVEGUIDE-GUIDED-PROPAGATION` — Waveguide-guided propagation (VLF/LF)

- **Catalog identity:** `concept_id` `CON-WAVEGUIDE-GUIDED-PROPAGATION`; `id_status` stable; preferred English name **Waveguide-guided propagation (VLF/LF)**; aliases/abbreviations: VLF/LF waveguide-mode propagation; prior working labels: none recorded.
- **Roles / dimensions:** `MODE`. Boundary: guided waveguide-mode propagation in the Earth–ionosphere waveguide; distinguished from the waveguide medium/mode context `CON-EARTH-IONOSPHERE-WAVEGUIDE` and the wave-hop representation `CON-WAVE-HOP-PROPAGATION`.
- **Definition and physical explanation:** Guided mode propagation in the Earth–ionosphere waveguide. P.684-8 supplies direct waveguide-mode support and model applicability below ~150 kHz. The Catalog explicitly warns that the model range is not a physical boundary of waveguide-guided propagation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** VLF/LF guided-mode scope; no verified physical frequency cutoff established in this WP. The below-~150 kHz value is model scope, not a physical boundary.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.5 `CON-WAVE-HOP-PROPAGATION` — Wave-hop propagation (LF/VLF)

- **Catalog identity:** `concept_id` `CON-WAVE-HOP-PROPAGATION`; `id_status` stable; preferred English name **Wave-hop propagation (LF/VLF)**; aliases/abbreviations: LF/VLF wave-hop; prior working labels: none recorded.
- **Roles / dimensions:** `MODE/GEOM`. Boundary: wave-hop representation/geometry used in the ITU-P.684-8 model below ~150 kHz (model range, not a physical boundary of wave-hop propagation); contrast with `CON-WAVEGUIDE-GUIDED-PROPAGATION` guided-mode formulation and `CON-EARTH-IONOSPHERE-WAVEGUIDE` environment.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.6 `CON-REFLECTION` — Reflection (specular/rough)

- **Catalog identity:** `concept_id` `CON-REFLECTION`; `id_status` stable; preferred English name **Reflection (specular/rough)**; aliases/abbreviations: smooth/specular reflection, rough-surface reflection/diffuse components (Catalog terminology); prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: wave returns from a boundary; smooth/specular vs rough/diffuse (P.310-11 B5–B7). Distinct from `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`, and from specific sea-surface bistatic scattering (`CON-SEA-SURFACE-BISTATIC-SCATTERING`).
- **Definition and physical explanation:** Wave energy returning from a boundary, including smooth/specular and rough/diffuse reflection terminology in P.310-11 B5–B7. It is a physical mechanism, not a complete path architecture or a guarantee of a single reflected ray. Surface properties determine specular versus diffuse character.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.7 `CON-DIFFRACTION` — Diffraction (knife-edge/rounded/Earth curvature)

- **Catalog identity:** `concept_id` `CON-DIFFRACTION`; `id_status` stable; preferred English name **Diffraction (knife-edge/rounded/Earth curvature)**; aliases/abbreviations: knife-edge/rounded/Earth-curvature diffraction; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: obstacle/edge/Earth-curvature diffraction (P.526-16); distinct from reflection, scattering, absorption, and from geometric clearance concepts (`CON-FRESNEL-ZONE`, `CON-EARTH-CURVATURE`, `CON-LINE-OF-SIGHT`).
- **Definition and physical explanation:** Physical mechanism by which radio waves bend/spread around obstacles, edges and curved Earth, as represented by P.526-16 diffraction models. Not a mode or path architecture by itself; it contributes to non-line-of-sight/obstructed propagation and can combine with reflection/scattering.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the mechanism; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.8 `CON-SCATTERING` — Scattering (general physical mechanism)

- **Catalog identity:** `concept_id` `CON-SCATTERING`; `id_status` stable; preferred English name **Scattering (general physical mechanism)**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: general redistribution of wave energy by inhomogeneities/objects/surfaces; realized in specific modes. Distinct from `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-ABSORPTION`, and from named specific modes/phenomena such as `CON-TROPOSCATTER`, `CON-PRECIPITATION-SCATTER`, `CON-RAIN-SCATTER`, `CON-HYDROMETEOR-SCATTERING`.
- **Definition and physical explanation:** General physical mechanism redistributing wave energy by inhomogeneities, objects or surfaces; specific realizations are recorded in specific modes/phenomena. Catalog row is marked **general mechanism**, but direct citations are P.310-11 C27/C30 (tropospheric-scatter and precipitation-scatter terminology); the breadth of a universal general definition is a documented research question, not silently equated with proof for every medium.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the general mechanism; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding. Proposed scope-clarification questions are for later governance, not changes made here.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.9 `CON-ABSORPTION` — Absorption (general physical mechanism)

- **Catalog identity:** `concept_id` `CON-ABSORPTION`; `id_status` stable; preferred English name **Absorption (general physical mechanism)**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: conversion of wave energy into other forms; distinct from attenuation/effects; hydrometeor scattering is separately `CON-HYDROMETEOR-SCATTERING`. Specific ionospheric absorption concepts and models belong in Family 03; gaseous attenuation/effects are Family 02.
- **Definition and physical explanation:** General mechanism converting radio-wave energy into other forms. It is not an effect/outcome (attenuation may combine absorption with scattering/other losses), and it is not hydrometeor scattering. Catalog row is marked **general mechanism**, with direct sources scoped to ionospheric absorption (P.531-16) and gaseous absorption (P.676-13); general breadth beyond those scopes is a research question.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded for the general mechanism; not established in this WP.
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
- **Open questions:** (1) Verify whether P.531-16/P.676-13 support the general mechanism scope or only specific ionic/gaseous aspects; document scope without unapproved status changes. (2) Build explicit links to Family 02/03 absorption concepts and attenuation effects during integration. (3) Identify independent sources if a broader general definition is desired, following Catalog source governance.
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-004`, `REVIEW`; no independent review/acceptance; full-text verification outstanding. General-mechanism scope question is raised for later governance.
- **Implementation/provider/runtime fields (separate):** not assessed.

## 5. WP-02 QA record and residual gaps

- **Coverage:** all 9 assigned IDs appear exactly once; names/roles/statuses match Catalog.
- **Source keys/roles:** all 14 registered keys resolve in §12; per-entry role strings match Catalog rows. Full-text verification not performed.
- **Disambiguation checks:** ground wave vs surface wave; Earth–ionosphere waveguide/waveguide-guided/wave-hop representations; reflection/diffraction/scattering/absorption distinct; model-range caveat preserved for P.684-8 below ~150 kHz; P.2146-0 scope not generalized.
- **Applicability/capability:** four-way separation per entry; no physical cutoff or amateur allocation invented; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Residual gaps:** general-mechanism breadth for `CON-SCATTERING`/`CON-ABSORPTION`; clause-level source verification; no `MOD`/`EVD`/`SIG`/`OBS` record creation; integration matrix remains `PD-F01-008`.
- **Markdown QA:** headings/bullets/tables validated; no links to nonexistent local files.
