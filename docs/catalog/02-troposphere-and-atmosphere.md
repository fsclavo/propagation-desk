# Propagation Desk — Family 02: Troposphere and Atmosphere

> **Status:** Editorial revision (v0.2) of the accepted Family 02 v0.1 — applies the authorized editorial cleanup (R-01/IN-02/IN-03) to v0.1, which the Product Owner accepted on 2026-12-28 with R-01 recorded as non-blocking; v0.2 submitted for Product Owner acceptance. Open limitations F02-G-01–F02-G-14 remain; no scientific validation or capability assessment is claimed.  
> **Document scope:** Detailed Family 02 concept entries, applicability, source references/limitations, capability/evidence cells, education notes and open questions for the 24 canonical Family 02 concepts in Catalog §10.2.  
> **Authority relationship:** [`docs/README.md`](../README.md) is the documentation index; [`docs/PROPAGATION_CATALOG.md`](../PROPAGATION_CATALOG.md) (Catalog v1.0) remains authoritative for taxonomy, dimensions, stable `CON-*` IDs, roles, source keys/roles, relationships, status vocabularies and governance; [`docs/PRODUCT_BRIEF.md`](../PRODUCT_BRIEF.md) owns product scope and principles. This document owns detailed Family 02 exposition only within Catalog scope and must not redefine the Catalog.  
> **Date:** 2026-12-28 (v0.2)  
> **Source task:** `PD-F02-001` — Family 02 document development; execution output and QA record `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`. Uses the approved Family 01 skeleton/template conventions (`PD-F01-002`, `PD-F01-012`) without copying Family 01 scientific content.  
> **Basis:** Catalog v1.0 (§2.3, §4, §5, §6.2, §8, §10.1–§10.4, §11, §12, §13.2–§13.4); `PD-F01-002` template/QA conventions; Family 01 handoff `PD-F01-012`; Product Brief §4.3/§4.4; independent review `PD-F02-002` (APPROVED WITH MINOR FINDINGS); Product Owner acceptance of v0.1 and authorized editorial cleanup.  
> **Verification and review limitations:** `PD-F02-001` is an authoring task based on Catalog v1.0 and its registered source metadata; primary texts for the 20 Family 02 source keys were not independently retrieved/verified. Source scope/limitations are carried from Catalog §12 and Phase 2.3.5–2.3.8 limitations. All 24×8 capability cells remain `EVIDENCE-NOT-ASSESSED`. Amateur/regional band-plan applicability is not verified. No scientific validation, prediction suitability for amateur use, provider integration or implementation status is claimed. Open gaps and questions remain visible in §8; independent review `PD-F02-002` completed with verdict APPROVED WITH MINOR FINDINGS; v0.2 applies only the authorized editorial cleanup and is pending Product Owner acceptance.

## 1. Front matter, scope and reading conventions

### 1.1 Purpose and scope

This document assembles the initial Family 02 draft for the 24 canonical concepts assigned in Catalog §10.2: neutral atmosphere/refractivity/refraction and sub/super-refraction; tropospheric radio-ducts, ducted propagation, layer reflection, trans-horizon propagation and troposcatter; atmospheric turbulence; water vapour; hydrometeors, rain, cloud/fog, solid/mixed precipitation and weather state; hydrometeor/precipitation/rain scattering; and atmospheric gas, cloud/fog and rain attenuation plus tropospheric scintillation.

- **In scope:** Detailed entries for all 24 Family 02 concepts; applicability; source references/limitations; capability/evidence cells; education notes; open questions; cross-concept boundaries; review traceability.
- **Out of scope / boundaries:** Other Family 01/03–07 concepts; changing Catalog IDs, taxonomy, roles, definitions, relationships, source register, statuses or validation governance; creating providers/implementation/architecture/MVP; claiming full-text source verification, validation, amateur suitability or capability assessment without reviewed evidence; claims about uncreated planned documents as existing.
- **Planned related documents:** `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, Families 03–07 documents, `docs/PROVIDER_INTEGRATION.md` and implementation/architecture documents remain planned and not created.

### 1.2 How to read this document

- **Knowledge status:** `Established` means a genuine `direct` source supports the stated Catalog scope; qualifiers such as `prediction-limited`, `forecast-limited`, `scope-limited`, `service-model limits`, `climatology-limited` and `amateur prediction limited` are meaningful limitations. `Research-pending` (`research_pending`) and `Provisional; research_pending` mark source/parameterization gaps and are **not** capability verdicts.
- **Source roles (exact Catalog vocabulary):** `direct`, `context`, `model`, `pending` as defined in Catalog §10.1/§10.2. Multiple roles for one source appear as separate role segments.
- **Status separation:** `pending` (source gap), `research_pending` (knowledge/source status) and `EVIDENCE-NOT-ASSESSED` (capability cell not reviewed) are distinct and never substituted for one another.
- **Four-way applicability:** Every entry separates (1) physical frequency applicability, (2) typical operating frequency ranges, (3) amateur allocations/regional/national band plans, and (4) model validity/applicability ranges and limitations. Model/source ranges are never treated as physical boundaries. Geographic, geomagnetic, temporal and environmental conditions are separate from frequency.
- **Evidence classes and non-equivalence:** Prediction, observation, detection, comparison, explanation and validation remain distinct. Catalog inclusion, source availability, model availability, capability, provider integration and runtime freshness do not imply one another.
- **Linked entities:** No `SIG-*`, `OBS-*`, `MOD-*` or `EVD-*` record is registered for these concepts in Catalog v1.0 and none is invented here. No `MET-*` values/metrics are created.
- **Source access:** All source keys are canonical Catalog §12 keys. `PD-F02-001` used Catalog register metadata and scope summaries only; it did not independently retrieve or verify full texts. Source versions/status/URLs are reproduced in §10. Verification limitations from Catalog/Phase 2.3.7–2.3.8 apply throughout.
- **Capability cells:** All 24 concepts × 8 `CAP-*` cells are `EVIDENCE-NOT-ASSESSED`; see §6. This means not reviewed, not that capability is unavailable.
- **Open questions:** Family 02 open gaps F02-G-01–F02-G-14 in §8 remain open; this draft does not resolve them or change Catalog statuses/sources.

## 2. Concept index and coverage

All **24** canonical Family 02 IDs from Catalog §10.2 are quoted unchanged and appear exactly once as primary entries in §3 (7 + 5 + 5 + 7 = 24): **22 Established** (including qualified/scope-limited rows) and **2 research-gap rows** (`CON-ATMOSPHERIC-TURBULENCE` Research-pending/`research_pending`; `CON-SOLID-PRECIPITATION` Provisional/`research_pending`). No concept ID, preferred name, role or knowledge status was changed. The 24 concepts use **20 unique canonical source keys**, all resolving in Catalog §12.

| # | Canonical ID (link to entry) | Preferred name | Roles | Catalog knowledge status | Entry section |
| --- | --- | --- | --- | --- | --- |
| 1 | [CON-ATMOSPHERE](#con-atmosphere) | Neutral atmosphere (troposphere) | MED | Established | §3.1 |
| 2 | [CON-RADIO-REFRACTIVITY](#con-radio-refractivity) | Radio refractivity / modified refractivity | MED/ENV | Established | §3.1 |
| 3 | [CON-ATMOSPHERIC-REFRACTION](#con-atmospheric-refraction) | Atmospheric refraction | MECH | Established | §3.1 |
| 4 | [CON-SUB-REFRACTION](#con-sub-refraction) | Sub-refraction | PHEN/ENV | Established | §3.1 |
| 5 | [CON-SUPER-REFRACTION](#con-super-refraction) | Super-refraction | PHEN/ENV | Established | §3.1 |
| 6 | [CON-TROPOSPHERIC-RADIO-DUCT](#con-tropospheric-radio-duct) | Tropospheric radio-duct (ground-based/surface duct, elevated duct, evaporation-duct subtype) | MED | Established; prediction-limited | §3.2 |
| 7 | [CON-TROPOSPHERIC-DUCTED](#con-tropospheric-ducted) | Ducted tropospheric propagation (ducting) | MODE | Established; forecast-limited | §3.2 |
| 8 | [CON-TROPOSPHERIC-LAYER-REFLECTION](#con-tropospheric-layer-reflection) | Tropospheric layer reflection | MODE/PHEN | Established; scope-limited | §3.2 |
| 9 | [CON-TRANS-HORIZON-PROPAGATION](#con-trans-horizon-propagation) | Trans-horizon propagation | MODE | Established | §3.2 |
| 10 | [CON-TROPOSCATTER](#con-troposcatter) | Tropospheric-scatter propagation (troposcatter) | MODE | Established; service-model limits | §3.2 |
| 11 | [CON-ATMOSPHERIC-TURBULENCE](#con-atmospheric-turbulence) | Atmospheric turbulence / refractive-index inhomogeneities | MED | Research-pending; `research_pending` (parameterization-limited; direct source required) | §3.3 |
| 12 | [CON-WATER-VAPOUR](#con-water-vapour) | Water vapour / humidity | MED | Established | §3.1 |
| 13 | [CON-HYDROMETEORS](#con-hydrometeors) | Hydrometeors | MED | Established | §3.3 |
| 14 | [CON-RAIN](#con-rain) | Rain / precipitation rate / rain height | MED | Established; climatology-limited | §3.3 |
| 15 | [CON-CLOUD-FOG](#con-cloud-fog) | Cloud and fog liquid water | MED | Established | §3.3 |
| 16 | [CON-SOLID-PRECIPITATION](#con-solid-precipitation) | Solid/mixed-phase precipitation (snow, hail, graupel) | MED | Provisional; `research_pending` (solid/mixed-phase parameterization gap) | §3.3 |
| 17 | [CON-WEATHER-STATE](#con-weather-state) | Atmospheric/weather state variables | ENV | Established | §3.1 |
| 18 | [CON-HYDROMETEOR-SCATTERING](#con-hydrometeor-scattering) | Hydrometeor scattering | MECH | Established; scope-limited | §3.4 |
| 19 | [CON-PRECIPITATION-SCATTER](#con-precipitation-scatter) | Precipitation-scatter propagation | MODE/PHEN | Established; scope-limited | §3.4 |
| 20 | [CON-RAIN-SCATTER](#con-rain-scatter) | Rain scatter | PHEN/MODE | Established phenomenon; amateur prediction limited | §3.4 |
| 21 | [CON-ATMOSPHERIC-GAS-ATTENUATION](#con-atmospheric-gas-attenuation) | Atmospheric gas attenuation/effects | EFF | Established; scope-limited | §3.4 |
| 22 | [CON-CLOUD-FOG-ATTENUATION](#con-cloud-fog-attenuation) | Cloud/fog attenuation | EFF | Established; climatology-limited | §3.4 |
| 23 | [CON-RAIN-ATTENUATION](#con-rain-attenuation) | Rain attenuation/fade | EFF | Established; service/scope-limited | §3.4 |
| 24 | [CON-TROPOSPHERIC-SCINTILLATION](#con-tropospheric-scintillation) | Tropospheric scintillation (atmospheric scintillation) | PHEN/EFF | Established; prediction-limited | §3.4 |

**Coverage/partition:** 24/24 canonical IDs present exactly once; grouped for readability into §3.1 atmosphere/refractivity/weather (7 IDs), §3.2 ducts/layers/trans-horizon (5 IDs), §3.3 turbulence/hydrometeors/precipitation media (5 IDs) and §3.4 scattering/attenuation/scintillation effects (7 IDs). Grouping does not alter Catalog ownership or relationships.

## 3. Concept entries

Each entry follows the approved Family 01 per-concept template: Catalog identity; roles/boundaries; typed relationships; definition and physical explanation; four-way applicability; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability assessment cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; implementation/provider/runtime fields.

### 3.1 Atmosphere, refractivity, refraction and weather state

<a id="con-atmosphere"></a>

#### `CON-ATMOSPHERE` — Neutral atmosphere (troposphere)

- **Catalog identity:** `concept_id` `CON-ATMOSPHERE`; `id_status` stable; preferred English name **Neutral atmosphere (troposphere)**; no aliases recorded in Catalog.
- **Roles / dimensions:** `MED`. Catalog scope: lower neutral atmosphere; weather/refractivity medium.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSPHERIC-RADIO-DUCT` `occurs_in` `CON-ATMOSPHERE` (Catalog §5 example). No other explicit typed edge is recorded for this concept in Catalog v1.0.
- **Definition and physical explanation:** The lower neutral (non-ionized) atmosphere in which weather, refractivity variation and tropospheric propagation phenomena occur; distinct from the ionosphere (Family 03) and from ideal free-space medium baseline (`CON-FREE-SPACE`).
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a bounded frequency property in verified sources; propagation effects in this medium are addressed by specific Family 02 concepts.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.310-11` (C1) is terminology direct support; `WMO-No.8` and `ITU-P.453-14` are context only. No model range is asserted as a physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather, climate, season, altitude and local atmosphere vary regionally and temporally; neutral atmosphere is not an intrinsic geomagnetic concept. Conditions are addressed through `CON-WEATHER-STATE`, `CON-RADIO-REFRACTIVITY` and related entries.
- **Media and environmental drivers:** the atmosphere itself is the `MED` concept; drivers include weather state, water vapour, hydrometeors and pressure/temperature structure.
- **Observables and signatures:** no `SIG-*` record assigned in Catalog v1.0; no direct signature mapping asserted.
- **Observation methods and provenance:** no `OBS-*` record assigned; meteorological observation context exists via WMO-No.8 but no radio observation method/provenance category is claimed.
- **Detection possibilities:** no detection method or evidence assessed; `CAP-DETECTION` not evidence-bearing.
- **Models and prediction methods:** no dedicated `MOD-*` record registered; atmospheric profile/weather models and propagation methods are referenced through specific concepts (e.g., `ITU-P.453-14`, `ITU-P.835-7`, `ITU-P.836-6`). Service/amateur suitability not established.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C1); context: WMO-No.8, ITU-P.453-14`. Roles/status match Catalog. Catalog §12 metadata used; primary texts not independently verified in `PD-F02-001`.
- **Knowledge status and limitations:** **Established** (definition/terminology scope only; no prediction accuracy or validation claim).
- **Education notes:** *Plain language:* the air around us near the ground, where weather and bending of radio paths happen. *Accessible science:* neutral air has density, temperature, pressure and water vapour that vary in space/time, changing radio refractive index. *Technical layer:* distinguish neutral atmosphere from ionosphere and free-space baseline. *Misconception:* “atmosphere effects are the same at all frequencies and paths”; effects are concept- and frequency/path-specific. *Accessibility:* use a text table separating medium, weather drivers and effects; do not rely on color.
- **Open questions:** (1) Which Family 02 concept entries depend on which atmospheric profile variables? (2) Coordinate Family 03 boundary (ionosphere) and Family 05 Earth-space scope. (3) Establish source-text verification for P.310-11 C1 under future authorized source verification.
- **Review metadata:** Drafted by OpenCode 2026-12-28 for `PD-F02-001` (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; source verification limited to Catalog register metadata; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-radio-refractivity"></a>

#### `CON-RADIO-REFRACTIVITY` — Radio refractivity / modified refractivity

- **Catalog identity:** `concept_id` `CON-RADIO-REFRACTIVITY`; `id_status` stable; preferred English name **Radio refractivity / modified refractivity**; no aliases recorded.
- **Roles / dimensions:** `MED/ENV`. Catalog scope: refractivity formula/profiles/maps; ITU-P.453-14; ITU-P.310-11 C4–C12.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded in Catalog v1.0; boundaries with `CON-ATMOSPHERIC-REFRACTION`, `CON-SUB-REFRACTION`, `CON-SUPER-REFRACTION` and `CON-TROPOSPHERIC-RADIO-DUCT` are prose (Catalog §2.3).
- **Definition and physical explanation:** A medium/environment property describing how the neutral atmosphere modifies radio-wave phase velocity/refractive index; modified refractivity is used in vertical-profile/ducting contexts. Catalog registers P.453-14 for the formula/data and P.310-11 C4–C12 for terminology.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** refractivity itself is described through the registered methodology; no verified physical frequency boundary is asserted here.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.453-14` direct for formula/data and model for maps/profiles; statistical/climatological maps and local profiles/ducts need additional data (Catalog §12); `ITU-P.310-11` C4–C12 terminology direct. Model/map scope is not a physical limit.
- **Geographic, geomagnetic, temporal and environmental conditions:** varies with altitude, region, season, weather and humidity; local profiles and gradients are not captured universally by global statistical maps. Geomagnetic dependence not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WATER-VAPOUR`, `CON-WEATHER-STATE`; humidity and vertical temperature/pressure structure drive refractivity.
- **Observables and signatures:** no `SIG-*` assigned; refractivity profiles/maps are model inputs rather than asserted real-time observables.
- **Observation methods and provenance:** no `OBS-*` assigned; radiosonde/weather observation linkage is not claimed here.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** `ITU-P.453-14` map/profile model; P.310-11 definitions. No `MOD-*` record registered; local real-time profile availability is a limitation; no amateur validation.
- **Capability assessment cells:** all 8 `CAP-*` cells **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.453-14 (refractivity formula/data), ITU-P.310-11 (C4–C12); model: ITU-P.453-14 (maps/profiles)`. Match Catalog; metadata-only verification in `PD-F02-001`.
- **Knowledge status and limitations:** **Established**; climatological/statistical map limitations; no link-level validation or local real-time accuracy claim.
- **Education notes:** *Plain language:* a number describing how much air bends/changes radio waves. *Accessible science:* temperature, pressure and water vapour change the refractive index; modified refractivity helps describe vertical layering. *Technical layer:* separate formula/terminology (`direct`) from climatological maps/profiles (`model`). *Misconception:* “one global profile represents every location/time.” *Accessibility:* describe with a simple vertical-profile diagram in alternative text/table.
- **Open questions:** (1) Which vertical profile inputs define ducting gradients for Family 02 examples? (2) Document map resolution/limitations only if verified in authorized full-text pass. (3) Coordinate with Family 03 for ionospheric refractivity distinction.
- **Review metadata:** Drafted OpenCode 2026-12-28 under `PD-F02-001` (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-atmospheric-refraction"></a>

#### `CON-ATMOSPHERIC-REFRACTION` — Atmospheric refraction

- **Catalog identity:** `concept_id` `CON-ATMOSPHERIC-REFRACTION`; `id_status` stable; preferred English name **Atmospheric refraction**; no aliases recorded.
- **Roles / dimensions:** `MECH`. Catalog scope: ray bending by vertical refractive-index gradient; ITU-P.834-9; ITU-P.453-14.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded in Catalog v1.0 for this concept; distinct from `CON-IONOSPHERIC-REFRACTION` (ionized medium) and from ducting phenomena in prose.
- **Definition and physical explanation:** Bending of radio ray paths due to vertical gradients of atmospheric refractive index; Catalog cites P.834-9 for tropospheric refraction/ray bending and P.453-14 for refractivity context. It is a mechanism, not a medium or a complete path mode.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical frequency boundary is recorded for the mechanism; does not imply applicability at all frequencies/paths without model scope.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** `ITU-P.834-9` direct for tropospheric refraction and model for ray bending; large-scale refraction, not small-scale turbulence/duct prediction from NWP (Catalog §12). `ITU-P.453-14`, `ITU-P.310-11` context only; model scope not a physical limit.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on atmospheric vertical profile/weather and elevation angle/path geometry; local/seasonal variability; geomagnetic context not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-RADIO-REFRACTIVITY`, `CON-WEATHER-STATE`, `CON-WATER-VAPOUR`.
- **Observables and signatures:** no `SIG-*` assigned; apparent elevation/range/bending are potential model outputs, not registered observations here.
- **Observation methods and provenance:** no `OBS-*` assigned; no observation method claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** `ITU-P.834-9` ray-bending/refraction model; P.453-14 context; no `MOD-*` record; service/amateur suitability unknown; functions such as effective Earth radius are conceptual relationships in Family 01, not new IDs here.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.834-9 (tropospheric refraction); model: ITU-P.834-9 (ray bending); context: ITU-P.453-14, ITU-P.310-11`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; large-scale refraction model scope; not turbulence/duct prediction; no accuracy/validation claim.
- **Education notes:** *Plain language:* air bends radio rays a little, changing apparent horizon and path. *Accessible science:* gradients in refractive index curve ray paths; stronger structure can lead to super-/sub-refraction and ducts. *Technical layer:* mechanism vs regimes (`CON-SUB-REFRACTION`, `CON-SUPER-REFRACTION`) vs duct structures. *Misconception:* “refraction is the same as reflection from a layer.” *Accessibility:* describe bending with a labeled text diagram/alt-text.
- **Open questions:** (1) Link Family 01 geometric effective-Earth-radius concepts without redefining them; (2) document model inputs/elevation limits only after full-text verification; (3) separate turbulence/scintillation from mean refraction.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-sub-refraction"></a>

#### `CON-SUB-REFRACTION` — Sub-refraction

- **Catalog identity:** `concept_id` `CON-SUB-REFRACTION`; `id_status` stable; preferred English name **Sub-refraction**; no aliases recorded.
- **Roles / dimensions:** `PHEN/ENV`. Catalog scope: refractivity gradient less negative/positive vs standard; ITU-P.310-11 C13; context P.834-9.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; contrasts conceptually with `CON-SUPER-REFRACTION` and relates to `CON-ATMOSPHERIC-REFRACTION` in Catalog §2.3 prose.
- **Definition and physical explanation:** A refractive-regime phenomenon in which the vertical refractivity gradient is less negative (or positive) relative to the standard atmosphere, reducing downward bending/radio-horizon extension compared with standard conditions; terminology supported by P.310-11 C13, P.834-9 context.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified frequency boundary recorded; regime condition not frequency-specific in definition.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C13 direct terminology; P.834-9 context only; no dedicated prediction model registered for this row; model ranges not physical limits.
- **Geographic, geomagnetic, temporal and environmental conditions:** controlled by local vertical temperature/humidity/pressure gradient/weather; regional/seasonal/diurnal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-RADIO-REFRACTIVITY`, `CON-WEATHER-STATE`, `CON-WATER-VAPOUR`.
- **Observables and signatures:** no `SIG-*` assigned; potential horizon/path-length changes are not registered observation records.
- **Observation methods and provenance:** no `OBS-*` assigned; radiosonde/profile observation linkage not claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** no dedicated model-role source in Catalog row; P.834-9 context on refraction/effective Earth radius; no `MOD-*` record; no operational amateur prediction claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C13); context: ITU-P.834-9`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established** (terminological regime definition; no forecast/validation claim).
- **Education notes:** *Plain language:* air bends radio paths less than usual, so paths may reach a bit differently. *Accessible science:* vertical refractivity gradient determines ray curvature; sub-refraction is one regime. *Technical layer:* distinguish phenomenon/regime from mechanism (`CON-ATMOSPHERIC-REFRACTION`) and from super-refraction. *Misconception:* “sub-refraction is a duct.” *Accessibility:* use a comparison table standard/sub/super/duct.
- **Open questions:** (1) Identify direct observation/criteria sources for operational detection; (2) quantify occurrence/climatology only with verified sources; (3) coordinate with Family 01 radio-horizon/effective-radius entries.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-super-refraction"></a>

#### `CON-SUPER-REFRACTION` — Super-refraction

- **Catalog identity:** `concept_id` `CON-SUPER-REFRACTION`; `id_status` stable; preferred English name **Super-refraction**; no aliases recorded.
- **Roles / dimensions:** `PHEN/ENV`. Catalog scope: refractivity gradient more negative vs standard; ITU-P.310-11 C14; context P.834-9.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; conceptually contrasts `CON-SUB-REFRACTION`; distinct from duct structure/ducting in Catalog §2.3.
- **Definition and physical explanation:** A refractive-regime phenomenon with a vertical refractivity gradient more negative than standard, producing stronger downward bending/radio-horizon extension; may relate to layering/ducting conditions but is distinguished from a duct in Catalog §2.3.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical frequency boundary; phenomenon definition not bounded by frequency.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C14 direct; P.834-9 context; no dedicated model-role source registered; P.834-9 scope is large-scale refraction, not small-scale turbulence/duct prediction from NWP.
- **Geographic, geomagnetic, temporal and environmental conditions:** local atmospheric stratification/temperature-humidity gradients; coastal/seasonal/diurnal variability plausible but not quantified here; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-RADIO-REFRACTIVITY`, `CON-WEATHER-STATE`, `CON-WATER-VAPOUR`.
- **Observables and signatures:** no `SIG-*` assigned; extended range/horizon signatures not registered observations.
- **Observation methods and provenance:** no `OBS-*` assigned; no profile/radar observation method claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** no dedicated model registered; P.834-9 context; no operational prediction/validation claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C14); context: ITU-P.834-9`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; terminology/regime only; no forecast or link prediction claim.
- **Education notes:** *Plain language:* air bends radio paths more than usual, sometimes extending range. *Accessible science:* stronger negative refractivity gradient increases downward curvature; a duct additionally traps energy. *Technical layer:* super-refraction vs `CON-TROPOSPHERIC-RADIO-DUCT`/`CON-TROPOSPHERIC-DUCTED`. *Misconception:* “all super-refraction is ducting.” *Accessibility:* comparison table/text diagram.
- **Open questions:** (1) Define evidence-based distinction criteria between super-refraction and ducting from verified sources; (2) regional occurrence data; (3) coordinate with Family 01 horizon/radius concepts.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-water-vapour"></a>

#### `CON-WATER-VAPOUR` — Water vapour / humidity

- **Catalog identity:** `concept_id` `CON-WATER-VAPOUR`; `id_status` stable; preferred English name **Water vapour / humidity**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: water-vapour density/columnar content; ITU-P.836-6; refractivity/attenuation context.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded in Catalog v1.0; related to `CON-ATMOSPHERE`, `CON-RADIO-REFRACTIVITY`, `CON-ATMOSPHERIC-GAS-ATTENUATION` in prose.
- **Definition and physical explanation:** Atmospheric water vapour/humidity as a medium/driver variable, represented by surface water-vapour density and total columnar content in P.836-6; affects refractivity and gaseous attenuation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary recorded; water-vapour effects frequency-dependent via specific mechanisms/models (see gas attenuation).
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.836-6 direct for density/column content and model for maps/seasonal variation; global statistical maps, local data preferred (Catalog §12); P.453-14/P.676-13 context.
- **Geographic, geomagnetic, temporal and environmental conditions:** strong geographic/seasonal/weather/altitude variability; global maps statistical; geomagnetic not intrinsic.
- **Media and environmental drivers:** driven by weather/climate; links to `CON-WEATHER-STATE`, `CON-ATMOSPHERE`.
- **Observables and signatures:** no `SIG-*` assigned; surface/column water vapour observables not registered here.
- **Observation methods and provenance:** no `OBS-*` assigned; humidity observation context not asserted as radio observation.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.836-6 maps/seasonal model; no `MOD-*` record; local real-time data limitation; service vs amateur suitability unknown.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.836-6 (water-vapour density/column content); model: ITU-P.836-6 (maps); context: ITU-P.453-14, ITU-P.676-13`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; statistical/climatological map scope; no local real-time accuracy claim.
- **Education notes:** *Plain language:* invisible water vapour in air affects how radio waves travel and are absorbed. *Accessible science:* water vapour contributes to refractive index and gaseous absorption; atmospheric columns vary by region/season. *Technical layer:* distinct from `CON-RAIN` (liquid precipitation) and `CON-CLOUD-FOG` (liquid droplets). *Misconception:* “humidity matters only for weather forecasts.” *Accessibility:* simple table of medium vs process vs effect.
- **Open questions:** (1) Determine which gas-attenuation computation inputs come from P.835-7 vs P.836-6; (2) document spatial/temporal resolution limits after full-text verification; (3) coordinate Family 05 Earth-space attenuation scope.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-weather-state"></a>

#### `CON-WEATHER-STATE` — Atmospheric/weather state variables

- **Catalog identity:** `concept_id` `CON-WEATHER-STATE`; `id_status` stable; preferred English name **Atmospheric/weather state variables**; no aliases recorded.
- **Roles / dimensions:** `ENV`. Catalog scope: temperature/pressure/humidity/wind/precipitation/cloud state; WMO observation context.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded in Catalog v1.0; environmental context for multiple Family 02 concepts; boundaries remain prose.
- **Definition and physical explanation:** Environmental/weather state variables (temperature, pressure, humidity, wind, precipitation, cloud state) used as meteorological context/inputs for propagation media/effects; P.835-7/P.836-6/P.837-8 are model-role inputs; WMO-No.8/WMO-CLOUD-ATLAS direct meteorological classification/observation standards.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not a frequency-bounded concept; controls media/effects across frequencies through specific mechanisms.
  2. **Typical operating frequency ranges:** not applicable/established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** WMO-No.8 and WMO-CLOUD-ATLAS direct for meteorological variables/classification but not propagation models; reference atmospheres/statistical models (P.835-7, P.836-6, P.837-8) do not represent local real-time weather; P.453-14 context.
- **Geographic, geomagnetic, temporal and environmental conditions:** inherently regional/seasonal/diurnal/weather-dependent; geomagnetic not intrinsic.
- **Media and environmental drivers:** acts as driver for `CON-ATMOSPHERE`, `CON-WATER-VAPOUR`, `CON-RAIN`, `CON-CLOUD-FOG`, `CON-RADIO-REFRACTIVITY`, `CON-ATMOSPHERIC-GAS-ATTENUATION`.
- **Observables and signatures:** no `SIG-*` assigned; WMO observation context only, no radio signature mapping.
- **Observation methods and provenance:** no `OBS-*` assigned; meteorological observation standards exist in WMO sources but no radio propagation observation record/provenance claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** reference atmospheres/statistical meteorological models listed; no `MOD-*` record; local vs climatological difference; no amateur suitability claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: WMO-No.8, WMO-CLOUD-ATLAS (meteorological variables/classification); model: ITU-P.835-7, ITU-P.836-6, ITU-P.837-8; context: ITU-P.453-14`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; meteorological variable definitions only; not a propagation prediction/validation claim.
- **Education notes:** *Plain language:* the weather variables that describe the air around a radio path. *Accessible science:* temperature/pressure/humidity/wind/precipitation influence refraction, absorption, scattering and attenuation. *Technical layer:* distinguish observation/classification (WMO) from propagation models. *Misconception:* “weather state is a propagation model.” *Accessibility:* table mapping weather variable → related Family 02 concept.
- **Open questions:** (1) Which variables are mandatory inputs for each Family 02 model? (2) Identify forecast vs climatology use boundaries; (3) coordinate regional/seasonal applicability and data sources outside registered sources.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.2 Ducts, layers, trans-horizon propagation and troposcatter

<a id="con-tropospheric-radio-duct"></a>

#### `CON-TROPOSPHERIC-RADIO-DUCT` — Tropospheric radio-duct (ground-based/surface duct, elevated duct, evaporation-duct subtype)

- **Catalog identity:** `concept_id` `CON-TROPOSPHERIC-RADIO-DUCT`; `id_status` stable; preferred English name **Tropospheric radio-duct (ground-based/surface duct, elevated duct, evaporation-duct subtype)**; aliases as parenthetical names.
- **Roles / dimensions:** `MED`. Catalog scope: quasi-horizontal stratification confining sufficiently high-frequency energy; P.310-11 C18–C21; evaporation-duct subtype modeled via BABIN-1997, not defined in P.310-11.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSPHERIC-RADIO-DUCT` `occurs_in` `CON-ATMOSPHERE` (Catalog §5 example). Other boundaries with `CON-TROPOSPHERIC-DUCTED`, `CON-SUB-REFRACTION`, `CON-SUPER-REFRACTION` are prose (Catalog §2.3).
- **Definition and physical explanation:** A quasi-horizontal atmospheric refractive-index stratification/medium that can confine sufficiently high-frequency radio energy; includes ground-based/surface ducts and elevated ducts; evaporation-duct subtype is marine/atmospheric-modeled via BABIN-1997. Distinct from the propagation mode inside the duct (`CON-TROPOSPHERIC-DUCTED`). P.310-11 definitions are terminology-only; P.834-9/P.453-14 provide context on refractivity/refraction.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Catalog scope says “sufficiently high-frequency energy”; exact physical thresholds are not established in verified sources; do not invent numbers.
  2. **Typical operating frequency ranges:** not established in verified sources; research required.
  3. **Amateur allocations and regional/national band plans:** not verified; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** P.310-11 direct terminology (C18–C21); P.834-9/P.453-14 context; BABIN-1997 model only for evaporation-duct subtype with marine atmospheric inputs, not a full link predictor (Catalog §12). Prediction-limited due to local vertical profiles/mesoscale weather; model scope is not a physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** strongly dependent on vertical temperature/humidity profiles, surface/marine conditions and weather; regional/seasonal/diurnal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-RADIO-REFRACTIVITY`, `CON-WATER-VAPOUR`, `CON-WEATHER-STATE`; `CON-SUPER-REFRACTION` related but distinct.
- **Observables and signatures:** no `SIG-*` assigned; profile/refractivity structure is a model/observation context, not a registered signature.
- **Observation methods and provenance:** no `OBS-*` assigned; no observation method claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** BABIN-1997 evaporation-duct model; P.834-9/P.453-14 context; no `MOD-*` record; local duct occurrence/intensity depends on vertical profiles/mesoscale weather; no operational amateur prediction/validation claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C18–C21); context: ITU-P.834-9, ITU-P.453-14; model: BABIN-1997 (evaporation-duct subtype)`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; prediction-limited**; local profile/forecast limits; BABIN-1997 scope is evaporation duct not universal ducts.
- **Education notes:** *Plain language:* a layer of air that can trap radio waves and carry them farther than usual. *Accessible science:* sharp vertical refractivity gradients can form surface- or elevated-duct structures; evaporation ducts are a marine subtype. *Technical layer:* distinguish duct medium/structure from ducted propagation mode; not every super-refraction is a duct. *Misconception:* “ducts guarantee reliable long-range communication everywhere.” *Accessibility:* labeled cross-section diagram with text explanation.
- **Open questions:** (1) Determine frequency/threshold conditions for confinement only from verified primary sources; (2) local profile data requirements and mesoscale prediction limits; (3) coordinate duct/refraction definitions with Family 01 horizon/radius concepts; (4) map evaporation-duct model scope/inputs.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-tropospheric-ducted"></a>

#### `CON-TROPOSPHERIC-DUCTED` — Ducted tropospheric propagation (ducting)

- **Catalog identity:** `concept_id` `CON-TROPOSPHERIC-DUCTED`; `id_status` stable; preferred English name **Ducted tropospheric propagation (ducting)**; no aliases recorded.
- **Roles / dimensions:** `MODE`. Catalog scope: guided propagation inside a tropospheric radio-duct; P.310-11 C25; `contrasts_with` `CON-TRANS-HORIZON-PROPAGATION` because a duct has no radio horizon.
- **Typed relationships (Catalog §5 vocabulary):** `is_a` propagation mode (Catalog §5 example; no separate concept ID target); `contrasts_with` `CON-TRANS-HORIZON-PROPAGATION` (Catalog §2.3/row). Duct medium is `CON-TROPOSPHERIC-RADIO-DUCT` in prose; no explicit typed edge stated in Catalog row.
- **Definition and physical explanation:** A propagation mode in which energy is guided/trapped within a tropospheric radio duct; distinct from the duct structure (`CON-TROPOSPHERIC-RADIO-DUCT`) and from trans-horizon umbrella mode (`CON-TRANS-HORIZON-PROPAGATION`) because a duct has no radio horizon in that mode. P.310-11 C25 defines the term; P.617-6/P.834-9 are context.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in verified sources; requires conditions captured by duct concept, exact thresholds unverified.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C25 direct terminology; P.617-6 context (fixed trans-horizon design; climate/geometry assumptions); P.834-9 context; no dedicated model role in this row; forecast-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** duct occurrence/intensity depends on local vertical atmospheric profiles/mesoscale weather; regional/seasonal/diurnal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-TROPOSPHERIC-RADIO-DUCT`, `CON-ATMOSPHERE`, `CON-WEATHER-STATE`.
- **Observables and signatures:** no `SIG-*` assigned; enhanced range/signal persistence potential is not a registered observation.
- **Observation methods and provenance:** no `OBS-*` assigned; no observation claim.
- **Detection possibilities:** none assessed; no detection method/version/false-positive caveats registered.
- **Models and prediction methods:** P.617-6 context only; no dedicated `MOD-*` record; forecast of duct occurrence/strength limited by local/mesoscale weather data; no amateur validation.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C25); context: ITU-P.617-6, ITU-P.834-9`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; forecast-limited**; mode terminology/definition; no operational prediction accuracy claim.
- **Education notes:** *Plain language:* radio waves can become trapped in an atmospheric layer and travel beyond the normal horizon. *Accessible science:* a duct acts like a natural waveguide for sufficiently high frequencies under certain profiles. *Technical layer:* distinguish duct medium (`CON-TROPOSPHERIC-RADIO-DUCT`) from guided mode and from trans-horizon diffraction/scatter. *Misconception:* “ducting is a type of tropospheric scatter.” *Accessibility:* text/table comparing ducted vs trans-horizon.
- **Open questions:** (1) Identify verified frequency/geometry conditions for ducted mode; (2) how to characterize ducted paths without inventing a model; (3) coordinate with Family 06 effects. (4) no observation/validation evidence registered.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-tropospheric-layer-reflection"></a>

#### `CON-TROPOSPHERIC-LAYER-REFLECTION` — Tropospheric layer reflection

- **Catalog identity:** `concept_id` `CON-TROPOSPHERIC-LAYER-REFLECTION`; `id_status` stable; preferred English name **Tropospheric layer reflection**; no aliases recorded.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: partial reflection from atmospheric/tropospheric layers; `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `realized_by` `CON-REFLECTION`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSPHERIC-LAYER-REFLECTION` `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `CON-TROPOSPHERIC-LAYER-REFLECTION` `realized_by` `CON-REFLECTION` (Catalog §2.3/row).
- **Definition and physical explanation:** Partial reflection of radio waves from atmospheric/tropospheric layers; a specific mode/phenomenon within the trans-horizon umbrella and realized by the general reflection mechanism. Source row cites P.310-11 C26 direct; P.617-6 context.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in verified sources.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C26 direct terminology; P.617-6 context (trans-horizon radio-relay design with climate/geometry assumptions); no dedicated model-role source registered; scope-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on atmospheric layering/weather and path geometry; regional/seasonal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WEATHER-STATE`, `CON-RADIO-REFRACTIVITY`.
- **Observables and signatures:** no `SIG-*` assigned; partial reflected signals not registered observations.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.617-6 context only; no dedicated `MOD-*`; no amateur-suitability or validation claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C26); context: ITU-P.617-6`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; scope-limited**; definition-level support only.
- **Education notes:** *Plain language:* a weak reflection from a layer of air can return some radio energy beyond the horizon. *Accessible science:* sharp atmospheric layers can partially reflect waves; separate from scattering and ducting. *Technical layer:* `realized_by` reflection; specializes trans-horizon mode; distinct from `CON-TROPOSCATTER` (scattering) and `CON-TROPOSPHERIC-DUCTED`. *Misconception:* “layer reflection is the same as ducting.” *Accessibility:* labeled path diagram/text.
- **Open questions:** (1) Verify layer formation/visibility conditions from primary sources; (2) relation to P.617-6 model scope; (3) distinguish from anomalous propagation terms.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-trans-horizon-propagation"></a>

#### `CON-TRANS-HORIZON-PROPAGATION` — Trans-horizon propagation

- **Catalog identity:** `concept_id` `CON-TRANS-HORIZON-PROPAGATION`; `id_status` stable; preferred English name **Trans-horizon propagation**; no aliases recorded.
- **Roles / dimensions:** `MODE`. Catalog scope: beyond-radio-horizon propagation via diffraction/scattering/layer reflection; excludes ducting (P.310-11 C26). Umbrella parent of `CON-TROPOSCATTER` and `CON-TROPOSPHERIC-LAYER-REFLECTION`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSCATTER` `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `CON-TROPOSPHERIC-LAYER-REFLECTION` `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `CON-TROPOSPHERIC-DUCTED` `contrasts_with` `CON-TRANS-HORIZON-PROPAGATION` (Catalog §2.3).
- **Definition and physical explanation:** Umbrella mode for beyond-radio-horizon propagation through diffraction, scattering and layer reflection, explicitly excluding ducting because a duct has no radio horizon; name/scope P.310-11 C26; P.617-6 model applies to fixed trans-horizon radio-relay design.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established as a single frequency boundary.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C26 direct; P.617-6 model for fixed trans-horizon radio-relay design with climate/geometry assumptions; intended for fixed trans-horizon design, not direct amateur link forecast; no full-text verification.
- **Geographic, geomagnetic, temporal and environmental conditions:** climate/path geometry and atmospheric conditions matter; P.617-6 climate assumptions; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WEATHER-STATE`, `CON-RADIO-REFRACTIVITY`; mechanisms `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-REFLECTION`.
- **Observables and signatures:** no `SIG-*` assigned.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.617-6 model; no `MOD-*` record; service-model vs amateur suitability not assessed; components specialized by child concepts.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C26); model: ITU-P.617-6`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; umbrella mode; excludes ducting; service model assumptions; no validation claim.
- **Education notes:** *Plain language:* radio paths reaching beyond the normal horizon without relying on ducts. *Accessible science:* diffraction, scattering and layer reflection can redistribute energy beyond the horizon. *Technical layer:* umbrella excludes ducting; children are troposcatter and layer reflection. *Misconception:* “trans-horizon means any long-distance HF propagation.” *Accessibility:* hierarchy table/text.
- **Open questions:** (1) Separate mechanisms/boundaries in Family 02 documentation; (2) possible mixed modes; (3) source-clause verification of P.310-11 C26/P.617-6 scope.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-troposcatter"></a>

#### `CON-TROPOSCATTER` — Tropospheric-scatter propagation (troposcatter)

- **Catalog identity:** `concept_id` `CON-TROPOSCATTER`; `id_status` stable; preferred English name **Tropospheric-scatter propagation (troposcatter)**; abbreviation `troposcatter`.
- **Roles / dimensions:** `MODE`. Catalog scope: forward scatter from refractive-index inhomogeneities; `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `realized_by` `CON-SCATTERING`; P.310-11 C27; P.617-6 model applicability.
- **Typed relationships (Catalog §5 vocabulary):** `CON-TROPOSCATTER` `specializes` `CON-TRANS-HORIZON-PROPAGATION`; `CON-TROPOSCATTER` `realized_by` `CON-SCATTERING` (Catalog §2.3/§5).
- **Definition and physical explanation:** Specific tropospheric propagation mode/application in which forward scattering from refractive-index inhomogeneities in the troposphere carries energy beyond the horizon; distinguished from the general mechanism `CON-SCATTERING` and from layer reflection; P.310-11 C27 terminology; P.617-6 fixed trans-horizon design model.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary recorded; P.617-6 model scope is fixed trans-horizon design, not a universal physical range.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C27 direct; P.617-6 model with climate/geometry assumptions; service-model limits; not direct amateur link forecast; turbulence parameterization gap (`CON-ATMOSPHERIC-TURBULENCE` Research-pending) affects physical explanation.
- **Geographic, geomagnetic, temporal and environmental conditions:** depends on climate, weather, path geometry and atmospheric turbulence/inhomogeneities; regional/seasonal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WEATHER-STATE`, `CON-ATMOSPHERIC-TURBULENCE` (research-pending); mechanism `CON-SCATTERING`.
- **Observables and signatures:** no `SIG-*` assigned; weak scattered signal not registered observation.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.617-6 model; no `MOD-*` record; service-model scope/assumptions; direct small-scale turbulence definition source missing; no validation for amateur paths.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C27); model: ITU-P.617-6`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; service-model limits**; parameterization/prediction limits; no validation claim.
- **Education notes:** *Plain language:* radio waves weakly scatter off turbulent air to reach beyond the horizon. *Accessible science:* refractive-index inhomogeneities scatter a small fraction forward; requires suitable geometry/antennas. *Technical layer:* troposcatter is mode/application realized by general scattering; not layer reflection or ducting. *Misconception:* “troposcatter is just diffraction.” *Accessibility:* path geometry text/diagram.
- **Open questions:** (1) Need direct definition/physics source for atmospheric turbulence; (2) P.617-6 scope/assumptions versus amateur systems; (3) identify observation/validation evidence if claimed later.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.3 Turbulence, hydrometeors and precipitation media

<a id="con-atmospheric-turbulence"></a>

#### `CON-ATMOSPHERIC-TURBULENCE` — Atmospheric turbulence / refractive-index inhomogeneities

- **Catalog identity:** `concept_id` `CON-ATMOSPHERIC-TURBULENCE`; `id_status` stable; preferred English name **Atmospheric turbulence / refractive-index inhomogeneities**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: small-scale refractive-index fluctuations; scattering/scintillation driver. No direct definition/physics source registered; context/model sources only; direct source research pending.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; prose links to `CON-SCATTERING` (`CON-TROPOSCATTER`), `CON-TROPOSPHERIC-SCINTILLATION` and `CON-WEATHER-STATE`.
- **Definition and physical explanation:** Small-scale fluctuations of atmospheric refractive index associated with turbulence; acts as medium/driver for scattering and scintillation. Catalog marks **Research-pending** because no direct definition/physics source is registered; P.453-14/P.834-9/P.618-14 are context/model only and cannot be relabeled direct without governance.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established; effects frequency/scale dependent through specific mechanisms/models.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** context sources only (P.453-14, P.834-9, P.618-14); no direct definition/physics or dedicated model-role source registered; no model range asserted as physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather/atmosphere dependent; regional/seasonal/diurnal variation not quantified here; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WEATHER-STATE`; small-scale refractive-index fluctuations.
- **Observables and signatures:** no `SIG-*` assigned; no registered turbulence signature.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.618-14 context only (Earth-space prediction scope includes scintillation models); no dedicated model/source registered; parameterization-limited.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.453-14, ITU-P.834-9, ITU-P.618-14; pending: direct definition/physics source for small-scale refractive-index turbulence required`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (parameterization-limited; direct source required)**; not a capability verdict; context sources cannot be relabeled direct without governance.
- **Education notes:** *Plain language:* turbulent air has small eddies that disturb radio waves. *Accessible science:* refractive-index variations at small scales scatter/scintillate signals; still a research gap for direct definitional support in this Catalog. *Technical layer:* distinguish medium/driver from effects `CON-TROPOSCATTER`/`CON-TROPOSPHERIC-SCINTILLATION`. *Misconception:* “context model references prove the full turbulence definition.” *Accessibility:* simple eddy diagram in alt text/text.
- **Open questions:** (1) Identify and register a direct definition/physics source via Catalog governance; (2) define applicable scales/inputs only from verified sources; (3) coordinate with Family 05 Earth-space scintillation and Family 06 effects. (4) Do not relabel context as direct.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only; research-pending status preserved.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-hydrometeors"></a>

#### `CON-HYDROMETEORS` — Hydrometeors

- **Catalog identity:** `concept_id` `CON-HYDROMETEORS`; `id_status` stable; preferred English name **Hydrometeors**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: water/ice particles (rain, fog, cloud, snow, hail); P.310-11 C28.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; umbrella medium concept related in prose to `CON-RAIN`, `CON-CLOUD-FOG`, `CON-SOLID-PRECIPITATION`, `CON-HYDROMETEOR-SCATTERING` and attenuation effects.
- **Definition and physical explanation:** Atmospheric water/ice particles (liquid/cloud/fog/rain, snow/hail) as a propagation medium category; P.310-11 C28 defines hydrometeors; contextual classification from WMO-CLOUD-ATLAS; not itself a propagation mechanism or attenuation effect.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary recorded; effects depend on particle type/size/frequency.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C28 direct terminology; WMO-CLOUD-ATLAS context (classification only, not radio model); P.837-8/P.840-9 context on precipitation/cloud models; no single universal hydrometeor propagation model.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather/regional/seasonal/climate dependent; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WEATHER-STATE`; subtypes `CON-RAIN`, `CON-CLOUD-FOG`, `CON-SOLID-PRECIPITATION`.
- **Observables and signatures:** no `SIG-*` assigned; precipitation/cloud observations are meteorological context not registered radio signatures.
- **Observation methods and provenance:** no `OBS-*` assigned; WMO observation/classification context only.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** no dedicated `MOD-*`; particle-specific models referenced under child/effect concepts; service/amateur suitability not established.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C28); context: WMO-CLOUD-ATLAS, ITU-P.837-8, ITU-P.840-9`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established** (terminology/medium category); solid/mixed-phase gap carried by `CON-SOLID-PRECIPITATION`.
- **Education notes:** *Plain language:* water and ice particles in the air. *Accessible science:* rain, cloud droplets, fog droplets, snow and hail interact with radio waves differently depending on state/size/frequency. *Technical layer:* hydrometeors are medium; scattering/absorption/attenuation are mechanisms/effects. *Misconception:* “all hydrometeors act like rain attenuation.” *Accessibility:* table hydrometeor type → related concepts and limitations.
- **Open questions:** (1) Distinguish particle populations and solid-phase parameterization gaps; (2) link observations/models only after verification; (3) coordinate with Family 02 effects entries and Family 06.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-rain"></a>

#### `CON-RAIN` — Rain / precipitation rate / rain height

- **Catalog identity:** `concept_id` `CON-RAIN`; `id_status` stable; preferred English name **Rain / precipitation rate / rain height**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: rain-rate and rain-height statistics and model inputs; P.837-8/P.838-3/P.839-4; drop-size distribution not directly documented in registered sources (Family 02 research).
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; `CON-RAIN-SCATTER` `occurs_in` `CON-RAIN` (Catalog row for rain scatter); related to `CON-HYDROMETEORS` and `CON-RAIN-ATTENUATION` in prose.
- **Definition and physical explanation:** Rain/precipitation medium characterized by rain rate/statistics and rain height; provides inputs to rain attenuation/scattering models; P.837-8 precipitation characteristics, P.839-4 rain-height model, P.838-3 specific attenuation coefficient model needing rain rate/statistics; drop-size distribution not documented in registered sources.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary; rain interaction effects frequency-dependent in models.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.837-8 direct for precipitation characteristics and model; P.838-3/P.839-4 model inputs; climatological statistics, local extremes/variability not resolved; P.837-8 1-min rainfall statistics/GPCC/ERA-Interim background per §12; WMO-No.8 context. Model scope not physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** strong regional/climatic/seasonal/weather variability; climatology-limited; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-HYDROMETEORS`, `CON-WEATHER-STATE`, `CON-ATMOSPHERE`; drives `CON-RAIN-SCATTER`/`CON-RAIN-ATTENUATION`.
- **Observables and signatures:** no `SIG-*` assigned; precipitation rate/height meteorological inputs, not registered radio observations.
- **Observation methods and provenance:** no `OBS-*` assigned; rainfall observation/statistics context via sources; no radio observation provenance claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.837-8 statistics, P.839-4 rain height, P.838-3 coefficients; no `MOD-*` record; local extremes/climatology limits; no amateur link validation.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.837-8 (precipitation characteristics); model: ITU-P.837-8, ITU-P.838-3, ITU-P.839-4; context: WMO-No.8`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; climatology-limited**; drop-size distribution gap; local variability limits.
- **Education notes:** *Plain language:* rain rate and rain height are key ingredients for estimating rain effects on radio links. *Accessible science:* climatological rain statistics summarize how often/strongly it rains; actual storms vary locally. *Technical layer:* `CON-RAIN` medium/inputs vs `CON-RAIN-SCATTER`/`CON-RAIN-ATTENUATION` effects. *Misconception:* “climatological rain maps give exact local storm conditions.” *Accessibility:* text explanation + table of inputs; no color-only distinction.
- **Open questions:** (1) Drop-size distribution source gap; (2) local/extreme statistics representation; (3) integration time conversions/limits; (4) coordinate model inputs with `CON-RAIN-ATTENUATION` and `CON-RAIN-SCATTER`.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-cloud-fog"></a>

#### `CON-CLOUD-FOG` — Cloud and fog liquid water

- **Catalog identity:** `concept_id` `CON-CLOUD-FOG`; `id_status` stable; preferred English name **Cloud and fog liquid water**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: cloud/fog droplets; P.840-9; WMO-CLOUD-ATLAS context.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; related in prose to `CON-HYDROMETEORS`, `CON-CLOUD-FOG-ATTENUATION`, `CON-WEATHER-STATE`.
- **Definition and physical explanation:** Liquid cloud and fog droplets as propagation medium; WMO-CLOUD-ATLAS defines fog/cloud classification (fog small water droplets reducing visibility); P.840-9 addresses cloud/fog propagation medium and attenuation model.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical boundary established; cloud/fog effects frequency-dependent in models.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.840-9 direct for cloud/fog propagation medium and model; model applicability 1–200 GHz (P.840-9 / `CON-CLOUD-FOG-ATTENUATION` model scope in Catalog §12), requires cloud liquid water content, statistical/climatological; WMO-CLOUD-ATLAS context only (not propagation model). Model range not physical boundary.
- **Geographic, geomagnetic, temporal and environmental conditions:** regional/seasonal/weather/altitude-dependent cloud/fog occurrence and liquid water; climatology-limited; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-HYDROMETEORS`, `CON-WEATHER-STATE`, `CON-ATMOSPHERE`; `CON-WATER-VAPOUR` related but distinct.
- **Observables and signatures:** no `SIG-*` assigned; cloud/fog meteorological observations context only.
- **Observation methods and provenance:** no `OBS-*` assigned; WMO cloud classification context.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.840-9 model (cloud liquid water required; log-normal for P.1853 per §12); no `MOD-*`; local data preferred; no amateur validation.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.840-9 (cloud/fog propagation medium); model: ITU-P.840-9; context: WMO-CLOUD-ATLAS`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established**; requires cloud liquid water; statistical/climatological model limits; no validation claim.
- **Education notes:** *Plain language:* tiny water droplets in cloud/fog can absorb and scatter radio waves. *Accessible science:* cloud/fog attenuation depends on liquid water content and frequency; meteorological classification is separate from propagation modeling. *Technical layer:* `CON-CLOUD-FOG` medium vs `CON-CLOUD-FOG-ATTENUATION` effect. *Misconception:* “cloud and fog are radio-identical to rain.” *Accessibility:* text/table comparing cloud/fog/rain.
- **Open questions:** (1) Liquid water content inputs and climatology limits; (2) frequency/model scope from verified full text; (3) coordinate with Family 05 Earth-space impairments. (4) Observation/validation evidence absent.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-solid-precipitation"></a>

#### `CON-SOLID-PRECIPITATION` — Solid/mixed-phase precipitation (snow, hail, graupel)

- **Catalog identity:** `concept_id` `CON-SOLID-PRECIPITATION`; `id_status` stable; preferred English name **Solid/mixed-phase precipitation (snow, hail, graupel)**; no aliases recorded.
- **Roles / dimensions:** `MED`. Catalog scope: solid/mixed hydrometeor attenuation/scatter/depolarization; P.837-8/P.838-3/P.840-9 do not uniformly parameterize solid phases; direct solid/mixed-phase parameterization source pending.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; related to `CON-HYDROMETEORS` in prose; Catalog §11 lists solid/mixed-phase precipitation as a research gap.
- **Definition and physical explanation:** Solid or mixed-phase precipitation (snow, hail, graupel) as a medium, with attenuation/scattering/depolarization potential; Catalog explicitly marks **Provisional; `research_pending`** because registered sources only list/limit hydrometeors and do not uniformly parameterize solid phases.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** not established in verified sources; research gap noted for SHF/EHF in Catalog §11.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** context-only sources: P.310-11 C28 lists snow/hail; P.837-8/P.838-3/P.840-9 model limitations; pending direct solid/mixed-phase parameterization source required. No model range asserted.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather/climate/regional/seasonal (snow/hail/convective conditions); not quantified here; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-HYDROMETEORS`, `CON-WEATHER-STATE`, `CON-ATMOSPHERE`.
- **Observables and signatures:** no `SIG-*` assigned; no solid-phase observation mapping claimed.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** no direct parameterization source registered; context models cannot be relabeled direct; no `MOD-*` record; no operational amateur prediction claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.310-11 (C28 lists snow/hail); context: ITU-P.837-8, ITU-P.838-3, ITU-P.840-9 (model limitations); pending: direct solid/mixed-phase parameterization source required`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Provisional; `research_pending` (solid/mixed-phase parameterization gap)**; not a capability verdict; no direct source yet.
- **Education notes:** *Plain language:* snow, hail and mixed precipitation can affect radio signals, but standard rain models do not cover them uniformly. *Accessible science:* particle phase/shape/size change scattering/absorption and depolarization; research gap remains. *Technical layer:* distinguish from `CON-RAIN`; do not treat rain attenuation model as validated for solid/mixed precipitation. *Misconception:* “rain attenuation formulas apply equally to snow and hail.” *Accessibility:* table rain vs solid/mixed phase and evidence status.
- **Open questions:** (1) Identify/register direct solid/mixed-phase parameterization source via Catalog governance; (2) frequency/region/phase dependence; (3) observation/validation needs; (4) coordinate with Family 05 Earth-space and Family 06 effects. (5) Preserve provisional status pending evidence.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only; provisional/research_pending status preserved.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 3.4 Scattering, attenuation effects and tropospheric scintillation

<a id="con-hydrometeor-scattering"></a>

#### `CON-HYDROMETEOR-SCATTERING` — Hydrometeor scattering

- **Catalog identity:** `concept_id` `CON-HYDROMETEOR-SCATTERING`; `id_status` stable; preferred English name **Hydrometeor scattering**; no aliases recorded.
- **Roles / dimensions:** `MECH`. Catalog scope: scattering (redistribution of wave energy) by hydrometeors; P.310-11 C30 terminology. Absorption is separately `CON-ABSORPTION`; combined rain loss is `CON-RAIN-ATTENUATION`. Hydrometeors are the scattering medium; `CON-PRECIPITATION-SCATTER` is `realized_by` `CON-HYDROMETEOR-SCATTERING`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-PRECIPITATION-SCATTER` `realized_by` `CON-HYDROMETEOR-SCATTERING`; `CON-RAIN-SCATTER` `realized_by` `CON-HYDROMETEOR-SCATTERING`; `CON-RAIN-ATTENUATION` involves scattering/absorption (prose/§5 example); `CON-HYDROMETEOR-SCATTERING` contrasts with absorption/effect concepts in prose.
- **Definition and physical explanation:** Scattering mechanism redistributing wave energy by hydrometeors (rain/cloud/fog/solid particles); separate from absorption (`CON-ABSORPTION`) and from the combined loss effect `CON-RAIN-ATTENUATION`. P.310-11 C30 terminology direct; P.452-18/P.620-7 context/model in related scatter concepts.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary recorded; scattering depends on particle size/frequency etc. not quantified here.
  2. **Typical operating frequency ranges:** not established.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C30 direct terminology; P.452-18/P.620-7 context only for this row (interference/coordination methods); no dedicated model-role source in this row; scope-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather/hydrometeor occurrence dependent; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-HYDROMETEORS`, `CON-RAIN`, `CON-CLOUD-FOG`, `CON-SOLID-PRECIPITATION`, `CON-WEATHER-STATE`.
- **Observables and signatures:** no `SIG-*` assigned; hydrometeor scatter observation not registered here.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** no dedicated `MOD-*`; scatter model scope appears under `CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER` (P.452-18, P.620-7); service/amateur suitability unknown.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C30); context: ITU-P.452-18, ITU-P.620-7`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; scope-limited**; mechanism definition; no universal hydrometeor scatter model/validation claim.
- **Education notes:** *Plain language:* raindrops and other particles scatter some radio energy in different directions. *Accessible science:* scattering redistributes energy; absorption converts energy to heat; combined rain loss includes both. *Technical layer:* distinguish mechanism from `CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER` modes and from `CON-RAIN-ATTENUATION` effect. *Misconception:* “scattering and attenuation are synonyms.” *Accessibility:* text/diagram showing incident/scattered/absorbed energy.
- **Open questions:** (1) Particle-size/frequency dependencies only with verified sources; (2) solid-phase scattering gap; (3) coordinate with Family 06 effects/metrics and Family 04 rain scatter architecture.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-precipitation-scatter"></a>

#### `CON-PRECIPITATION-SCATTER` — Precipitation-scatter propagation

- **Catalog identity:** `concept_id` `CON-PRECIPITATION-SCATTER`; `id_status` stable; preferred English name **Precipitation-scatter propagation**; no aliases recorded.
- **Roles / dimensions:** `MODE/PHEN`. Catalog scope: umbrella precipitation-scatter concept caused by hydrometeors, mainly rain (P.310-11 C30); `realized_by` `CON-HYDROMETEOR-SCATTERING`; `CON-RAIN-SCATTER` `specializes` it; `contrasts_with` `CON-RAIN-ATTENUATION`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-PRECIPITATION-SCATTER` `realized_by` `CON-HYDROMETEOR-SCATTERING`; `CON-RAIN-SCATTER` `specializes` `CON-PRECIPITATION-SCATTER`; `CON-PRECIPITATION-SCATTER` `contrasts_with` `CON-RAIN-ATTENUATION` (Catalog §2.3/row).
- **Definition and physical explanation:** Umbrella precipitation-scatter propagation mode/phenomenon caused by hydrometeors (mainly rain), realized by hydrometeor scattering and distinct from attenuation; P.310-11 C30 definition; P.452-18/P.620-7 model/context for interference/coordination scatter methods.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary; P.452-18 is for frequencies above about 100 MHz (row/source scope), not a physical boundary.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C30 direct; P.452-18 (interference prediction/coordination, not direct amateur link forecast) and P.620-7 (coordination method) model; both service/regulatory scope, not amateur validation; model scope-limited.
- **Geographic, geomagnetic, temporal and environmental conditions:** dependent on precipitation occurrence/weather and path geometry; regional/climatic variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-HYDROMETEORS`, `CON-RAIN`, `CON-WEATHER-STATE`.
- **Observables and signatures:** no `SIG-*` assigned; scattered precipitation signals not registered observations.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.452-18/P.620-7 model; no `MOD-*` record; interference/coordination vs amateur link applicability caution; no validation for amateur paths.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C30); model: ITU-P.452-18, ITU-P.620-7`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; scope-limited**; umbrella concept; rain-specific child `CON-RAIN-SCATTER`; no amateur prediction validation.
- **Education notes:** *Plain language:* precipitation can scatter radio signals so they reach places off the direct path. *Accessible science:* hydrometeors scatter energy; it is not the same as signal loss along the path. *Technical layer:* umbrella `CON-PRECIPITATION-SCATTER` vs specialized `CON-RAIN-SCATTER`; contrasts with `CON-RAIN-ATTENUATION`; realized by scattering mechanism. *Misconception:* “rain scatter and rain fade are the same.” *Accessibility:* path diagram with text description.
- **Open questions:** (1) Separate precipitation scatter from attenuation in education/applicability; (2) P.452-18/P.620-7 scope limits vs amateur usage; (3) coordinate with Family 04 passive/volume-scatter path architecture; (4) observation evidence absent.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-rain-scatter"></a>

#### `CON-RAIN-SCATTER` — Rain scatter

- **Catalog identity:** `concept_id` `CON-RAIN-SCATTER`; `id_status` stable; preferred English name **Rain scatter**; no aliases recorded.
- **Roles / dimensions:** `PHEN/MODE`. Catalog scope: rain/hydrometeor-volume forward/side/back scatter; `specializes` `CON-PRECIPITATION-SCATTER`; `realized_by` `CON-HYDROMETEOR-SCATTERING`; `occurs_in` `CON-RAIN`; `contrasts_with` `CON-RAIN-ATTENUATION`.
- **Typed relationships (Catalog §5 vocabulary):** `CON-RAIN-SCATTER` `specializes` `CON-PRECIPITATION-SCATTER`; `realized_by` `CON-HYDROMETEOR-SCATTERING`; `occurs_in` `CON-RAIN`; `contrasts_with` `CON-RAIN-ATTENUATION` (Catalog row/§2.3/§5).
- **Definition and physical explanation:** Specialized precipitation-scatter phenomenon/mode for rain/hydrometeor volumes in forward/side/back geometry; P.310-11 C30 precipitation-scatter terminology direct; P.452-18/P.620-7 coordination/interference models; P.837-8 rain inputs; distinguishes from rain attenuation which is energy loss along the path.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no verified physical boundary; P.452-18 above about 100 MHz scope (service context).
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.452-18/P.620-7 model for interference/coordination; P.837-8 rain inputs model; service/regulatory scope, not direct amateur prediction; "amateur prediction limited" per Catalog.
- **Geographic, geomagnetic, temporal and environmental conditions:** precipitation/weather/regional/climatic; precipitation occurrence and path geometry; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-RAIN`, `CON-HYDROMETEORS`, `CON-WEATHER-STATE`; mechanism `CON-HYDROMETEOR-SCATTERING`.
- **Observables and signatures:** no `SIG-*` assigned; no registered rain-scatter observation.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.452-18/P.620-7 model; P.837-8 rain inputs; no `MOD-*`; amateur prediction limited; no validation claim.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C30, precipitation-scatter terminology); model: ITU-P.452-18, ITU-P.620-7, ITU-P.837-8 (rain inputs)`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established phenomenon; amateur prediction limited**; volume scatter, not attenuation; service/coordination model limits; solid-phase gap remains.
- **Education notes:** *Plain language:* heavy rain can scatter radio waves so they arrive from a different direction/path. *Accessible science:* raindrops scatter energy in forward/side/back directions; same storm may also attenuate direct path. *Technical layer:* `CON-RAIN-SCATTER` specializes precipitation scatter, realized by hydrometeor scattering, occurs in rain, contrasts with attenuation. *Misconception:* “rain scatter is a reliable replacement for direct path” / “rain scatter equals rain fade.” *Accessibility:* text/diagram of scatter geometry.
- **Open questions:** (1) Amateur-use prediction/validation evidence not identified in Catalog; (2) relation to Family 04 volume-scatter architecture; (3) solid-phase contribution; (4) coordinate with effects/metrics Family 06.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-atmospheric-gas-attenuation"></a>

#### `CON-ATMOSPHERIC-GAS-ATTENUATION` — Atmospheric gas attenuation/effects

- **Catalog identity:** `concept_id` `CON-ATMOSPHERIC-GAS-ATTENUATION`; `id_status` stable; preferred English name **Atmospheric gas attenuation/effects**; no aliases recorded.
- **Roles / dimensions:** `EFF`. Catalog scope: oxygen/water-vapour attenuation, emission/noise temperature, phase/path effects; P.676-13 (1–1000 GHz; approximate 1–350 GHz).
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; related in prose to `CON-ATMOSPHERE`, `CON-WATER-VAPOUR`, `CON-WEATHER-STATE`, `CON-CLOUD-FOG-ATTENUATION`, `CON-RAIN-ATTENUATION`.
- **Definition and physical explanation:** Atmospheric gaseous attenuation and related effects (oxygen/water-vapour absorption, emission/noise temperature, phase nonlinearity/bending/excess path per source scope) in the neutral atmosphere; distinct from hydrometeor attenuation (cloud/fog/rain) and from ionospheric absorption (Family 03).
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** gas attenuation is frequency-dependent with spectral features; no physical cutoff asserted; P.676-13 model scope is 1–1000 GHz, approximate 1–350 GHz (row/source register), not a physical boundary.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.676-13 direct and model for gaseous attenuation/effects; 1–1000 GHz (approximate 1–350 GHz per §12); requires pressure/temperature/water-vapour profiles or maps; spectroscopy/continuum uncertainty; P.835-7/P.836-6 context/profiles; P.618-14 Earth-space context. Model scope limited; not amateur validation.
- **Geographic, geomagnetic, temporal and environmental conditions:** pressure/temperature/humidity/altitude/elevation angle and weather/climate matter; regional/seasonal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-WATER-VAPOUR`, `CON-WEATHER-STATE`; reference atmospheres P.835-7 context.
- **Observables and signatures:** no `SIG-*` assigned; gaseous noise/attenuation effects not registered observations.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.676-13 model; P.835-7/P.836-6 inputs; P.618-14 context; no `MOD-*`; requires atmospheric profiles/maps; spectroscopy uncertainty; service/amateur suitability not validated.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.676-13 (gaseous attenuation/effects); model: ITU-P.676-13 (1–1000 GHz, approximate 1–350 GHz); context: ITU-P.835-7, ITU-P.836-6, ITU-P.618-14`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; scope-limited**; model range/profile requirements/uncertainty; not all frequency/path predictions validated.
- **Education notes:** *Plain language:* air gases absorb and emit a little radio energy, especially at some microwave frequencies. *Accessible science:* oxygen and water vapour absorb/emit; attenuation depends on frequency, pressure, temperature, humidity and path. *Technical layer:* gas attenuation/effects vs cloud/fog/rain attenuation vs ionospheric absorption. *Misconception:* “air absorption is negligible at every frequency” or “P.676 range is a physical cutoff.” *Accessibility:* table of effect vs medium; text description of spectrum dependence.
- **Open questions:** (1) Verify details/equations/annex scope in authorized full-text pass; (2) input data source boundaries (P.835-7/P.836-6); (3) coordinate Family 05 Earth-space and Family 06 noise/effects; (4) amateur band-specific applicability unverified.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-cloud-fog-attenuation"></a>

#### `CON-CLOUD-FOG-ATTENUATION` — Cloud/fog attenuation

- **Catalog identity:** `concept_id` `CON-CLOUD-FOG-ATTENUATION`; `id_status` stable; preferred English name **Cloud/fog attenuation**; no aliases recorded.
- **Roles / dimensions:** `EFF`. Catalog scope: cloud/fog attenuation (combined absorption/scattering loss); P.840-9 model applicability 1–200 GHz (model range, not a physical frequency boundary); climatology-limited.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; related in prose to `CON-CLOUD-FOG` (medium), `CON-ATMOSPHERIC-GAS-ATTENUATION` and `CON-RAIN-ATTENUATION`.
- **Definition and physical explanation:** Combined absorption/scattering loss effect caused by cloud/fog liquid water droplets; P.840-9 cloud/fog attenuation model and medium definition; distinct from cloud/fog medium concept and gas/rain attenuation.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical boundary; frequency-dependent attenuation; P.840-9 model applicability 1–200 GHz is a model range, not physical limit.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.840-9 direct/model with 1–200 GHz model applicability; requires cloud liquid water content; statistical/climatological; log-normal for P.1853 per §12; P.618-14/P.1853-2 context (Earth-space/time-series synthesis).
- **Geographic, geomagnetic, temporal and environmental conditions:** cloud/fog occurrence, liquid water content, altitude/season/weather; climatology-limited; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-CLOUD-FOG`, `CON-HYDROMETEORS`, `CON-WEATHER-STATE`.
- **Observables and signatures:** no `SIG-*` assigned; cloud/fog attenuation observations not registered.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.840-9 model; P.618-14/P.1853-2 context (Earth-space and time-series synthesis); no `MOD-*`; local data/climatology limits; no amateur validation.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.840-9 (cloud/fog attenuation); model: ITU-P.840-9 (1–200 GHz); context: ITU-P.618-14, ITU-P.1853-2`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; climatology-limited**; cloud liquid water input required; model scope not physical boundary; no validation claim.
- **Education notes:** *Plain language:* cloud and fog droplets can weaken radio signals, especially at higher frequencies. *Accessible science:* absorption plus scattering removes energy; attenuation depends on droplet liquid water content/path length/frequency. *Technical layer:* `CON-CLOUD-FOG` medium vs `CON-CLOUD-FOG-ATTENUATION` effect; model range 1–200 GHz is not physical cutoff. *Misconception:* “the model range is where clouds physically affect radio.” *Accessibility:* text/table; no color-only information.
- **Open questions:** (1) Cloud liquid water climatology/local data requirements; (2) P.840-9 model details from verified full text; (3) coordinate with `CON-CLOUD-FOG`, `CON-RAIN-ATTENUATION`, Family 05; (4) amateur applicability unverified.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-rain-attenuation"></a>

#### `CON-RAIN-ATTENUATION` — Rain attenuation/fade

- **Catalog identity:** `concept_id` `CON-RAIN-ATTENUATION`; `id_status` stable; preferred English name **Rain attenuation/fade**; no aliases recorded.
- **Roles / dimensions:** `EFF`. Catalog scope: combined absorption plus hydrometeor-scattering loss; rain-attenuation models/statistics.
- **Typed relationships (Catalog §5 vocabulary):** `CON-RAIN-ATTENUATION` `uses_mechanism` absorption/scattering (Catalog §5 example: uses absorption/scattering); `CON-RAIN-ATTENUATION` `observed_by` link attenuation/rain data (Catalog §5 example); `CON-RAIN-ATTENUATION` `contrasts_with` `CON-RAIN-SCATTER` (Catalog §2.3/§5).
- **Definition and physical explanation:** Combined loss effect due to absorption and hydrometeor scattering along a path in rain; distinct from rain-scatter propagation and from individual mechanisms. P.838-3 direct for specific rain attenuation; P.837-8/P.839-4/P.618-14/P.530-19/P.841-7/P.1853-2 model sources for rain statistics/height/Earth-space/LOS/statistics/time-series.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical boundary; frequency-dependent specific attenuation via P.838-3 model; relative to polarization/elevation per source scope.
  2. **Typical operating frequency ranges:** not established in verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.838-3 direct and model; P.837-8 rain statistics, P.839-4 rain height, P.618-14 Earth-space design, P.530-19 terrestrial LOS design, P.841-7 annual-to-worst-month conversion, P.1853-2 time-series synthesis; service/scope-limited; P.530-19 fixed LOS not all amateur/terrain geometries; requires rain inputs; no amateur validation.
- **Geographic, geomagnetic, temporal and environmental conditions:** rain rate/height/climate/season/weather and path geometry (elevation/terrestrial); statistic/worst-month model scope; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-RAIN`, `CON-HYDROMETEORS`, `CON-WEATHER-STATE`; mechanisms absorption and scattering.
- **Observables and signatures:** no `SIG-*` assigned; link attenuation/rain data are conceptual observation context (`observed_by` example) but no `OBS-*` record created.
- **Observation methods and provenance:** no `OBS-*` assigned; no observation provenance claimed.
- **Detection possibilities:** none assessed.
- **Models and prediction methods:** P.838-3 specific attenuation; P.837-8/P.839-4 rain inputs; P.618-14 Earth-space design; P.530-19 terrestrial LOS design; P.841-7 annual-to-worst-month; P.1853-2 time-series synthesis; no `MOD-*`; service/scope limitations; no validation for amateur paths.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.838-3 (specific rain attenuation); model: ITU-P.837-8, ITU-P.838-3, ITU-P.839-4, ITU-P.618-14, ITU-P.530-19, ITU-P.841-7, ITU-P.1853-2`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; service/scope-limited**; combined effect; requires rain statistics/model inputs; solid/mixed precipitation gap; no validation claim.
- **Education notes:** *Plain language:* rain weakens radio signals along a path by absorbing and scattering energy. *Accessible science:* rain attenuation combines absorption and scattering; amount depends on rain rate, path length, frequency and geometry. *Technical layer:* `CON-RAIN-ATTENUATION` effect uses absorption/scattering and contrasts with `CON-RAIN-SCATTER`; distinct from `CON-RAIN` medium. *Misconception:* “rain scatter and rain attenuation are the same thing.” *Accessibility:* diagram/text of direct path loss vs scattered path.
- **Open questions:** (1) Amateur applicability/validation unverified; (2) worst-month/annual statistics scope; (3) solid-phase contribution; (4) coordinate with Family 05/06; (5) rain drop-size distribution gap.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

<a id="con-tropospheric-scintillation"></a>

#### `CON-TROPOSPHERIC-SCINTILLATION` — Tropospheric scintillation (atmospheric scintillation)

- **Catalog identity:** `concept_id` `CON-TROPOSPHERIC-SCINTILLATION`; `id_status` stable; preferred English name **Tropospheric scintillation (atmospheric scintillation)**; alias atmospheric scintillation.
- **Roles / dimensions:** `PHEN/EFF`. Catalog scope: rapid amplitude/phase fluctuations from neutral-atmosphere refractive-index turbulence; P.310-11 C32; typical/model applicability context SHF/EHF Earth-space low-elevation paths (not a physical frequency/elevation boundary); P.618-14/P.1853-2 model applicability.
- **Typed relationships (Catalog §5 vocabulary):** no explicit typed edge recorded; distinct from `CON-IONOSPHERIC-SCINTILLATION` and related to `CON-ATMOSPHERIC-TURBULENCE` in prose (Catalog §2.3).
- **Definition and physical explanation:** Rapid amplitude and phase fluctuations of a radio wave caused by small-scale refractive-index fluctuations/turbulence in the neutral atmosphere; P.310-11 C32 terminology; not ionospheric scintillation (different medium/mechanisms/frequencies/models). Derived from `CON-ATMOSPHERIC-TURBULENCE`, which remains Research-pending for direct definition.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency cutoff; typical/model applicability context SHF/EHF Earth-space low-elevation paths, explicitly not a physical frequency/elevation boundary (Catalog row).
  2. **Typical operating frequency ranges:** "SHF/EHF Earth-space low-elevation paths" is typical/model applicability context, not an established universal operating range; frequency/elevation details deferred to Family 02 and require verified sources.
  3. **Amateur allocations and regional/national band plans:** not verified.
  4. **Model validity/applicability ranges and limitations:** P.310-11 C32 direct terminology; P.618-14/P.1853-2 model applicability (Earth-space design/time-series synthesis); model-dependent; prediction-limited; P.618-14 validity varies by annex/phenomenon, service assumptions.
- **Geographic, geomagnetic, temporal and environmental conditions:** weather/atmosphere turbulence and path elevation/geometry; Earth-space low-elevation context; regional/seasonal variability; geomagnetic not intrinsic.
- **Media and environmental drivers:** `CON-ATMOSPHERE`, `CON-ATMOSPHERIC-TURBULENCE` (research-pending), `CON-WEATHER-STATE`.
- **Observables and signatures:** no `SIG-*` assigned; amplitude/phase fluctuations are conceptual signature descriptions not registered observations.
- **Observation methods and provenance:** no `OBS-*` assigned.
- **Detection possibilities:** none assessed (no method/evidence).
- **Models and prediction methods:** P.618-14/P.1853-2 model applicability; no `MOD-*`; prediction-limited; turbulence direct physics source missing; no amateur validation.
- **Capability assessment cells:** all 8 `CAP-*` **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: ITU-P.310-11 (C32); model: ITU-P.618-14, ITU-P.1853-2`. Match Catalog; metadata-only.
- **Knowledge status and limitations:** **Established; prediction-limited**; neutral atmosphere vs ionospheric scintillation distinction; model scope/service limitations; turbulence parameterization gap.
- **Education notes:** *Plain language:* turbulent air can make a signal rapidly flutter in strength and phase. *Accessible science:* refractive-index irregularities cause amplitude/phase scintillation; different from ionospheric scintillation. *Technical layer:* SHF/EHF low-elevation Earth-space context is model applicability context, not a physical boundary. *Misconception:* “all scintillation is caused by the ionosphere” / “frequency range is a hard cutoff.” *Accessibility:* text description + table comparing tropospheric vs ionospheric scintillation.
- **Open questions:** (1) Quantify frequency/elevation dependence only from verified sources; (2) identify direct turbulence physics source (shared with `CON-ATMOSPHERIC-TURBULENCE`); (3) distinguish observation methods/provenance if later registered; (4) coordinate with Family 05 Earth-space and Family 06 fading/metrics; (5) amateur applicability unverified.
- **Review metadata:** Drafted under `PD-F02-001` 2026-12-28 (v0.1); independent review `PD-F02-002` verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 editorial cleanup applied (R-01/IN-02/IN-03), pending Product Owner acceptance; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed.

## 4. Cross-concept relationships and boundaries

### 4.1 Atmosphere, refractivity and refraction

- `CON-ATMOSPHERE` is the neutral atmospheric medium; `CON-RADIO-REFRACTIVITY` is a medium/environment property; `CON-ATMOSPHERIC-REFRACTION` is the ray-bending mechanism; `CON-SUB-REFRACTION` and `CON-SUPER-REFRACTION` are refractive regimes; `CON-TROPOSPHERIC-RADIO-DUCT` is a stratified medium structure and `CON-TROPOSPHERIC-DUCTED` is the guided mode. Do not collapse these into one concept (Catalog §2.3).
- `CON-WATER-VAPOUR` and `CON-WEATHER-STATE` are medium/environment variables; they are not models or attenuation effects.
- Sub-refraction is less negative/positive gradient relative to standard; super-refraction is more negative gradient (Catalog definitions). Neither is automatically a duct.

### 4.2 Trans-horizon hierarchy

- `CON-TRANS-HORIZON-PROPAGATION` is the umbrella mode (P.310-11 C26) covering diffraction, scattering and layer reflection and **excluding ducting** because a duct has no radio horizon.
- `CON-TROPOSCATTER` `realized_by` `CON-SCATTERING` and `specializes` trans-horizon propagation; `CON-TROPOSPHERIC-LAYER-REFLECTION` `realized_by` `CON-REFLECTION` and `specializes` trans-horizon propagation; `CON-TROPOSPHERIC-DUCTED` `contrasts_with` the umbrella (Catalog §2.3/§5).
- `CON-TROPOSCATTER` is a tropospheric mode/application, not the general `CON-SCATTERING` mechanism.

### 4.3 Precipitation hierarchy and attenuation vs scatter

- `CON-HYDROMETEORS` is the medium category; `CON-RAIN`, `CON-CLOUD-FOG`, `CON-SOLID-PRECIPITATION` are more specific media/inputs (solid/mixed phase remains Provisional/research_pending).
- `CON-PRECIPITATION-SCATTER` is the umbrella precipitation-scatter concept caused by hydrometeors (P.310-11 C30); `CON-RAIN-SCATTER` `specializes` it; `CON-HYDROMETEOR-SCATTERING` is the scattering mechanism; `CON-RAIN-SCATTER` `occurs_in` `CON-RAIN`.
- `CON-RAIN-ATTENUATION` is the combined loss effect (absorption plus scattering) and `contrasts_with` rain scatter (`CON-RAIN-SCATTER`); both can occur in the same rain event; do not merge (Catalog §2.3/§5).
- `CON-ATMOSPHERIC-GAS-ATTENUATION` and `CON-CLOUD-FOG-ATTENUATION` are distinct effects for gaseous vs cloud/fog media; gas attenuation is not ionospheric absorption.

### 4.4 Scintillation and turbulence boundaries

- `CON-TROPOSPHERIC-SCINTILLATION` (neutral-atmosphere refractive-index fluctuations; P.310-11 C32) is kept separate from `CON-IONOSPHERIC-SCINTILLATION` (electron-density irregularities; P.531-16/P.618-14) (Catalog §2.3).
- `CON-ATMOSPHERIC-TURBULENCE` remains Research-pending because no direct definition/physics source is registered; context/model sources cannot be relabeled direct without Catalog governance.

### 4.5 Cross-family boundaries

- `CON-ATMOSPHERE`/Family 02 vs `CON-IONOSPHERE`/Family 03: ionospheric refraction, absorption, scintillation and skywave concepts belong to Family 03; do not include them here.
- `CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER` vs Family 04 path architecture: Family 02 owns the scatter propagation phenomenon/mode; `CON-PATH-VOLUME-SCATTER` is a structural path class owned by the Catalog (not redefined here).
- Earth-space path architecture, satellite/relay paths and lunar/astronomical paths belong to Family 05; Family 02 owns atmosphere/weather media, attenuation/scintillation effects and model limitations used within those paths.
- General effects/fading metrics and noise/interference concepts belong to Family 06; no `MET-*` definitions are created here.
- Sea-surface characteristics deferred from Family 01 to Family 02 (Catalog Family 01 `CON-SEA-SURFACE` row) are not added as new Family 02 concepts in this draft; preserve the Catalog boundary and note visible limitation.

## 5. Source and evidence summary

- **Coverage:** 24/24 concepts; 20 unique canonical source keys, all resolve in Catalog §12.
- **Role usage:** direct sources support Established rows; `CON-ATMOSPHERIC-TURBULENCE` and `CON-SOLID-PRECIPITATION` have no direct source and retain `research_pending`; no new source key or role change.
- **Verification limitation:** `PD-F02-001` used Catalog register metadata/scope summaries only; no primary PDF/full-text verification was performed. Phase 2.3.7/2.3.8 source-verification limitations remain; future authorized source-clause verification must be recorded precisely (targeted vs exhaustive).
- **Pending/provisional rows:** `CON-ATMOSPHERIC-TURBULENCE` (`Research-pending; research_pending`), `CON-SOLID-PRECIPITATION` (`Provisional; research_pending`). No status upgraded.
- **Model/service scope caution:** P.618-14 Earth-space design, P.530-19 terrestrial LOS design, P.617-6 fixed trans-horizon design, P.452-18/P.620-7 interference/coordination, P.841-7 worst-month conversion and P.1853-2 time-series synthesis are service/statistical/regulatory scopes, not amateur-radio validation.

## 6. Capability/evidence status matrix

All 24 concepts × 8 `CAP-*` capabilities = **192 cells** are `EVIDENCE-NOT-ASSESSED` (no capability review performed in `PD-F02-001`). No capability, provider integration or runtime status is inferred.

| `CON-*` | `CAP-GEOMETRY` | `CAP-PHYSICAL` | `CAP-STATISTICAL` | `CAP-NOWCAST` | `CAP-DETECTION` | `CAP-OBSERVATION` | `CAP-VALIDATION` | `CAP-EDUCATION` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CON-ATMOSPHERE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-RADIO-REFRACTIVITY` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-ATMOSPHERIC-REFRACTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SUB-REFRACTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SUPER-REFRACTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TROPOSPHERIC-RADIO-DUCT` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TROPOSPHERIC-DUCTED` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TROPOSPHERIC-LAYER-REFLECTION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TRANS-HORIZON-PROPAGATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TROPOSCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-ATMOSPHERIC-TURBULENCE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-WATER-VAPOUR` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-HYDROMETEORS` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-RAIN` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-CLOUD-FOG` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SOLID-PRECIPITATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-WEATHER-STATE` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-HYDROMETEOR-SCATTERING` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-PRECIPITATION-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-RAIN-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-ATMOSPHERIC-GAS-ATTENUATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-CLOUD-FOG-ATTENUATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-RAIN-ATTENUATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-TROPOSPHERIC-SCINTILLATION` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |

## 7. Applicability overview

### 7.1 Four-way separation and global cautions

Every entry separates physical frequency applicability (generally not established/verified), typical operating frequency ranges (generally not established/verified), amateur allocations/regional band plans (not verified; `IARU-BAND-PLANS` registered in Catalog §12.4 but not used here) and model validity/limitations (specific to registered model sources). Model ranges cited in source metadata (e.g., P.676-13 1–1000 GHz with approximate 1–350 GHz; P.840-9 1–200 GHz; P.452-18 above about 100 MHz; P.620-7 100 MHz–105 GHz) are model/service scopes, **not physical frequency boundaries** or amateur suitability claims.

### 7.2 Registered model/source scopes to preserve (not physical boundaries)

| Source key | Registered scope/limitations (Catalog §12) |
| --- | --- |
| `ITU-P.676-13` | Gaseous attenuation/effects 1–1000 GHz; approximate 1–350 GHz; requires pressure/temperature/water-vapour profiles/maps; spectroscopy/continuum uncertainty |
| `ITU-P.840-9` | Cloud/fog attenuation 1–200 GHz; requires cloud liquid water content; statistical/climatological; log-normal for P.1853 |
| `ITU-P.837-8` | 1-min rainfall statistics; GPCC V2015/ERA-Interim background; integration-time conversion; climatological/local extremes limits |
| `ITU-P.838-3` | Specific rain attenuation coefficients vs frequency/polarization/elevation; requires rain rate/statistics; not scatter/geometry |
| `ITU-P.839-4` | Rain-height model; climatological, not storm-resolved |
| `ITU-P.618-14` | Earth-space design prediction; validity varies by annex/phenomenon; service assumptions |
| `ITU-P.530-19` | Terrestrial LOS design; fixed LOS service, not all amateur/terrain geometries |
| `ITU-P.617-6` | Fixed trans-horizon radio-relay design; climate/geometry assumptions |
| `ITU-P.452-18` | Interference/coordination prediction incl. clear-air/hydrometeor scatter above about 100 MHz; not direct amateur link forecast |
| `ITU-P.620-7` | Coordination distances 100 MHz–105 GHz; regulatory/coordination method |
| `ITU-P.841-7` | Annual-to-worst-month conversion statistical model |
| `ITU-P.1853-2` | Time-series synthesis gas/cloud/rain attenuation, scintillation; model-dependent |
| `ITU-P.834-9` | Ray bending/ducting layers/effective Earth radius; large-scale refraction, not small-scale turbulence/NWP duct prediction |
| `ITU-P.453-14` | Refractivity formula/maps; statistical/climatological; local profiles/ducts need additional data |
| `ITU-P.835-7` | Reference atmospheres for gaseous attenuation/effects; not local real-time weather |
| `BABIN-1997` | Oceanic evaporation-duct model; marine inputs; not full link predictor |
| `WMO-No.8` | Meteorological observation/metrology guidance; not radio propagation model |
| `WMO-CLOUD-ATLAS` | Cloud/fog/hydrometeor classification; not attenuation/radio model |

## 8. Open research questions and limitations

### 8.1 Consolidated gap register (F02-G-01–F02-G-14)

| Gap ID | Gap / limitation | Scope | Current status/evidence (Catalog-based) | Action/constraint |
| --- | --- | --- | --- | --- |
| **F02-G-01** | Primary source texts/annexes not verified in `PD-F02-001` | All 24 concepts / 20 source keys | Task used Catalog §12 metadata/scope only; Phase 2.3.7/2.3.8 limitations apply | Independent review/authorized source verification must not claim full-text checks unless performed; keep limitations explicit |
| **F02-G-02** | `CON-ATMOSPHERIC-TURBULENCE` lacks direct definition/physics source | `CON-ATMOSPHERIC-TURBULENCE`; affects troposcatter/scintillation explanation | Research-pending; context sources only (P.453-14/P.834-9/P.618-14); parameterization-limited | Keep `research_pending`; identify/register direct source via Catalog governance; do not relabel context direct |
| **F02-G-03** | `CON-SOLID-PRECIPITATION` solid/mixed-phase parameterization gap | `CON-SOLID-PRECIPITATION`; rain/snow/hail effects | Provisional/research_pending; P.837-8/P.838-3/P.840-9 do not uniformly parameterize solid phases; SHF/EHF gap noted in Catalog §11 | Keep provisional; direct source required via governance; do not generalize rain models |
| **F02-G-04** | Local vertical atmospheric profiles/duct prediction limits | Duct/ducting/layer reflection/refraction/water vapour | P.310-11 definitions, P.834-9/P.453-14 context, BABIN-1997 marine evaporation-duct model; local/mesoscale weather dependence | Do not present climatological maps as local real-time predictions; document profile/data requirements if verified |
| **F02-G-05** | Model ranges must not be misread as physical frequency boundaries | P.676-13, P.840-9, P.452-18, P.620-7, P.835-7/P.836-6/P.837-8, etc. | Source/model scopes recorded in §7.2; no physical cutoffs established | Preserve model-vs-physical distinction in all entries/education |
| **F02-G-06** | Amateur allocations/regional band-plan applicability not verified | All 24 concepts | `IARU-BAND-PLANS` registered in Catalog §12.4 but not used; no allocation/regional verification in `PD-F02-001` | Product Owner decides whether to authorize band-plan verification; no allocation claim until verified |
| **F02-G-07** | No capability evidence review performed | 24×8 = 192 `CAP-*` cells | All `EVIDENCE-NOT-ASSESSED` | Keep unassessed; future evidence review via Family 07/Scientific Evidence Framework |
| **F02-G-08** | No linked entity records (`SIG`/`OBS`/`MOD`/`EVD`) registered | All 24 concepts | Catalog v1.0 has none; draft invents none | Coordinate with Family 07/SEF; do not create IDs here |
| **F02-G-09** | Service/statistical/coordination model scope vs amateur suitability | P.618-14/P.530-19/P.617-6/P.452-18/P.620-7/P.841-7/P.1853-2 etc. | Catalog §12 service/regulatory/statistical limitations; no amateur validation | Keep service-vs-amateur suitability explicit; no validation claims |
| **F02-G-10** | Rain-scatter vs rain-attenuation and hydrometeor-medium relationship must remain distinct | `CON-HYDROMETEORS`, `CON-RAIN`, `CON-HYDROMETEOR-SCATTERING`, `CON-PRECIPITATION-SCATTER`, `CON-RAIN-SCATTER`, `CON-RAIN-ATTENUATION` | Catalog §2.3/§5 disambiguation; both can occur in same event | Preserve hierarchy and `contrasts_with`; do not merge mechanisms/effects |
| **F02-G-11** | Tropospheric vs ionospheric scintillation/refraction/ducting boundaries | `CON-TROPOSPHERIC-SCINTILLATION`, `CON-ATMOSPHERIC-REFRACTION`, `CON-TROPOSPHERIC-RADIO-DUCT` vs Family 03 concepts | Catalog §2.3 disambiguation; neutral vs ionized media | Keep boundaries explicit; coordinate Family 03/05 without taxonomy changes |
| **F02-G-12** | Drop-size distribution and local precipitation extremes not directly documented | `CON-RAIN`, rain attenuation/scatter | Catalog row notes drop-size distribution not directly documented; P.837-8 climatological/local extremes limitations | Research gap; do not invent distributions or local values |
| **F02-G-13** | Solid/mixed precipitation and Earth-space/time-series model scope limits | `CON-SOLID-PRECIPITATION`, `CON-CLOUD-FOG-ATTENUATION`, `CON-RAIN-ATTENUATION`, `CON-TROPOSPHERIC-SCINTILLATION` | P.840-9/P.618-14/P.1853-2/P.841-7 model dependencies; P.840-9 log-normal for P.1853; P.618-14 validity varies by annex | Document only verified annex/scope details; carry limitations forward |
| **F02-G-14** | Sea-surface characteristics deferred from Family 01 to Family 02 not added as concepts in this draft | Cross-family Family 01 `CON-SEA-SURFACE` deferral; Family 02 scope | Catalog Family 01 row says other sea-surface characteristics deferred to Family 02; Family 02 Catalog §10.2 has no separate sea-surface concept row | Preserve Catalog ownership; do not invent new `CON-*` IDs; flag for Product Owner/taxonomy governance if future scope requires |

### 8.2 Consolidated open research questions

- **Primary source verification (F02-G-01):** Which sources/clauses/annexes must be verified for future prediction/education claims? Record targeted vs exhaustive verification boundaries; do not repeat the Family 01 v0.2/v0.3 verification-clarity issues.
- **Turbulence (F02-G-02):** Find/register direct definition/physics source for small-scale refractive-index turbulence; clarify its relation to `CON-TROPOSCATTER` and `CON-TROPOSPHERIC-SCINTILLATION`.
- **Solid precipitation (F02-G-03/F02-G-13):** Identify direct parameterization evidence for snow/hail/graupel; preserve provisional status until governance.
- **Duct/layer/trans-horizon prediction (F02-G-04):** Document local profile requirements and mesoscale forecast limits; avoid treating statistical maps as real-time predictions.
- **Amateur/regional applicability (F02-G-06):** Decide whether to use `IARU-BAND-PLANS`/national guidance; otherwise retain not-verified status.
- **Model-to-amateur suitability (F02-G-09):** Any future amateur suitability claim needs scoped evidence independent of ITU service-model applicability.
- **Capabilities/linked entities (F02-G-07/F02-G-08):** All 192 capability cells unreviewed; no `SIG`/`OBS`/`MOD`/`EVD` records registered; coordinate with Family 07/SEF.
- **Rain scatter vs attenuation (F02-G-10):** Maintain explicit distinction in future education, comparison and path-architecture work.
- **Cross-family boundaries (F02-G-11/F02-G-14):** Coordinate Family 03 ionosphere, Family 04 scatter path architecture, Family 05 Earth-space/astronomical paths, Family 06 effects/metrics; the Family 01→Family 02 sea-surface deferral has no Family 02 concept row in Catalog §10.2 and must not be resolved by inventing IDs.
- **Drop-size distribution/statistics (F02-G-12):** Research gap remains; no invented distribution or local extremes.

## 9. Education notes

### 9.1 Layered explanation policy

Each entry provides plain-language, accessible-science and technical layers; distinguish teaching models from live predictions; state model/assumption/uncertainty limits. Accessibility: text/table alternatives, labels in text not color alone; missing data shown as missing/not assessed.

### 9.2 Cross-concept misconceptions to prevent

- “All atmospheric refraction is ducting”; “super-refraction equals a duct”; “sub-refraction is a separate mechanism.” Keep mechanism/regime/medium structure/mode separate.
- “Trans-horizon propagation includes ducting”; Catalog excludes ducting from the trans-horizon umbrella because a duct has no radio horizon.
- “Troposcatter is the general scattering mechanism”; troposcatter is a tropospheric mode/application realized by scattering.
- “Rain scatter and rain attenuation are the same”; one is re-radiated/scattered energy, the other path loss; both can occur together.
- “Model frequency ranges are physical cutoffs”; P.676-13, P.840-9, P.452-18, P.620-7 etc. are model/service scopes.
- “Tropospheric scintillation is ionospheric scintillation”; different media/mechanisms/models.
- “Rain attenuation formulas apply uniformly to snow/hail”; solid/mixed-phase gap remains provisional/research-pending.
- “ITU service-model applicability proves amateur suitability”; no amateur validation claimed.

### 9.3 Accessibility and review status

Draft education notes are explanatory only and not independently reviewed; all review/validation metadata remain open (`PD-F02-002` not started; Product Owner acceptance pending).

## 10. References and source register

All 20 source keys are canonical Catalog §12 keys used by Family 02 rows; no new sources registered. Metadata below reproduces Catalog §12 (accessed/verified per Catalog; not independently re-verified in `PD-F02-001`).

| Source key | Title, version/date, status | Registered supports (Catalog §12) | Registered applicability limits (Catalog §12) | URL (Catalog §12) |
| --- | --- | --- | --- | --- |
| `ITU-P.310-11` | *Definitions of terms relating to propagation in non-ionized media*, P.310-11 (09/2025), in force | Non-ionized-media terminology: free-space/LOS/radio horizon, refraction regimes, ducts/ducting, trans-horizon, tropospheric scatter, hydrometeors, precipitation scatter, multipath, scintillation, polarization/site/beam terms | Definitions only; no prediction; not ionospheric terminology source | https://www.itu.int/rec/R-REC-P.310/en |
| `WMO-No.8` | WMO, *Guide to Instruments and Methods of Observation (WMO-No. 8)*, 2024 edition (latest version page updated 2026-12-14) | Meteorological observation standards, visibility/cloud/precipitation/upper-air/lightning detection/radar | Observation/metrology guidance; not radio propagation models | https://wmo.int/guide-instruments-and-methods-of-observation-wmo-no-8-0 |
| `ITU-P.453-14` | *The radio refractive index: its formula and refractivity data*, P.453-14 (08/2019), in force | Refractivity formula, surface/vertical statistics, global maps | Statistical/climatological; local profiles/ducts need additional data | https://www.itu.int/rec/R-REC-P.453/en |
| `ITU-P.834-9` | *Effects of tropospheric refraction on radiowave propagation*, P.834-9 (12/2017), in force | Ray bending, ducting layers, effective Earth radius, apparent elevation/boresight, path length | Large-scale refraction; not small-scale turbulence/duct prediction from NWP | https://www.itu.int/rec/R-REC-P.834/en |
| `BABIN-1997` | Babin, Young & Carton (1997), “A New Model of the Oceanic Evaporation Duct,” *Journal of Applied Meteorology* 36(3):193–204 | Oceanic evaporation-duct model | Marine atmospheric inputs; not full link predictor | https://doi.org/10.1175/1520-0450(1997)036<0193:ANMOTO>2.0.CO;2 |
| `ITU-P.617-6` | *Propagation prediction techniques and data required for the design of trans-horizon radio-relay systems*, P.617-6 (09/2025), in force | Trans-horizon radio-relay: tropospheric scatter, diffraction, ducting/layer reflection, anomalous propagation | Fixed trans-horizon design; climate/geometry assumptions | https://www.itu.int/rec/R-REC-P.617/en |
| `ITU-P.836-6` | *Water vapour: surface density and total columnar content*, P.836-6 (12/2017), in force | Surface water-vapour density/columnar content maps/seasonal variation | Global statistical maps; local data preferred | https://www.itu.int/rec/R-REC-P.836/en |
| `ITU-P.676-13` | *Attenuation by atmospheric gases and related effects*, P.676-13 (08/2022), in force | Gaseous attenuation, phase nonlinearity, bending, excess path, noise temperature 1–1000 GHz; approximate 1–350 GHz | Requires pressure/temperature/water-vapour profiles or maps; spectroscopy/continuum uncertainty | https://www.itu.int/rec/R-REC-P.676/en |
| `WMO-CLOUD-ATLAS` | WMO, *International Cloud Atlas / Manual on the Observation of Clouds and Other Meteors (WMO-No. 407)*, 2017 edition; accessed 2026-12-22 | Cloud/fog/hydrometeor classification and definitions (fog: small water droplets reducing visibility) | Meteorological classification; not attenuation/radio model | https://cloudatlas.wmo.int/en/home.html |
| `ITU-P.837-8` | *Characteristics of precipitation for propagation modelling*, P.837-8 (09/2025), in force | 1-min rainfall statistics; GPCC V2015 land and ERA-Interim water background; integration-time conversion | Climatological statistics; local extremes/variability | https://www.itu.int/rec/R-REC-P.837/en |
| `ITU-P.838-3` | *Specific attenuation model for rain for use in prediction methods*, P.838-3 (03/2005), in force | Specific rain attenuation coefficients vs frequency/polarization/elevation | Requires rain rate/statistics; not scatter/geometry | https://www.itu.int/rec/R-REC-P.838/en |
| `ITU-P.839-4` | *Rain height model for prediction methods*, P.839-4 (09/2013), in force | Rain-height model | Climatological; not storm-resolved | https://www.itu.int/rec/R-REC-P.839/en |
| `ITU-P.840-9` | *Attenuation due to clouds and fog*, P.840-9 (08/2023), in force | Cloud/fog attenuation 1–200 GHz, instantaneous/statistical, log-normal for P.1853 | Requires cloud liquid water content; statistical/climatological | https://www.itu.int/rec/R-REC-P.840/en |
| `ITU-P.835-7` | *Reference atmospheres*, P.835-7 (08/2024), in force | Reference atmospheres for gaseous attenuation/related effects | Reference profiles, not local real-time weather | https://www.itu.int/rec/R-REC-P.835/en |
| `ITU-P.452-18` | *Prediction procedure for the evaluation of interference between stations on the surface of the Earth at frequencies above about 100 MHz*, P.452-18 (10/2023), in force | Interference prediction incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast | https://www.itu.int/rec/R-REC-P.452/en |
| `ITU-P.620-7` | *Propagation data required for the evaluation of coordination distances in the frequency range 100 MHz to 105 GHz*, P.620-7 (06/2017), in force | Coordination area, clear air and hydrometeor/rain scatter | Regulatory/coordination method | https://www.itu.int/rec/R-REC-P.620/en |
| `ITU-P.618-14` | *Propagation data and prediction methods required for the design of Earth-space telecommunication systems*, P.618-14 (08/2023), in force | Earth-space attenuation/scintillation/ionospheric effects incl. gas, rain, cloud, XPD, Faraday, ionospheric scintillation | Earth-space network planning; validity varies by annex/phenomenon; service assumptions | https://www.itu.int/rec/R-REC-P.618/en |
| `ITU-P.1853-2` | *Time series synthesis of tropospheric impairments*, P.1853-2 (08/2019), in force | Time-series synthesis gas/cloud/rain attenuation, scintillation; terrestrial rain-attenuation time series | Earth-space/terrestrial impairment synthesis; model-dependent | https://www.itu.int/rec/R-REC-P.1853/en |
| `ITU-P.530-19` | *Propagation data and prediction methods required for the design of terrestrial line-of-sight systems*, P.530-19 (09/2025), in force | Terrestrial LOS design: multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | https://www.itu.int/rec/R-REC-P.530/en |
| `ITU-P.841-7` | *Conversion of annual statistics to worst-month statistics*, P.841-7 (08/2022), in force | Annual-to-worst-month conversion | Statistical model | https://www.itu.int/rec/R-REC-P.841/en |

**Source version/access notes:** Versions/status/URLs reproduced from Catalog v1.0 §12 as of 2026-12-22. `PD-F02-001` did not independently retrieve/verify primary texts; re-verification is required before any claim beyond Catalog scope or before editing sources under Catalog §13.1/§13.2. No source URL is presented as proof of validation or amateur suitability.

## 11. Review and change record

### 11.1 Version and change history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-28 | Draft for review; accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking | Initial complete Family 02 draft for all 24 canonical concepts, template fields, four-way applicability, 20 registered source keys, capability matrix (192 `EVIDENCE-NOT-ASSESSED`), gap register F02-G-01–F02-G-14 and education notes; no Catalog/taxonomy/source/status changes; independent review `PD-F02-002` verdict `APPROVED WITH MINOR FINDINGS` (minor R-01, no Critical/Major; IN-01–IN-05 informational) | `PD-F02-001`; `PD-F01-002` conventions; Catalog v1.0; `PD-F02-002`; Product Owner acceptance 2026-12-28 |
| 0.2 | 2026-12-28 | Editorial revision — submitted for Product Owner acceptance | Applied authorized editorial cleanup: R-01 (`realizes_by`→`realized_by` in `CON-TROPOSPHERIC-LAYER-REFLECTION` education note); IN-02 alignment of P.617-6 limitation wording in `CON-TRANS-HORIZON-PROPAGATION`; IN-03 clarification of P.840-9 model-range reference in `CON-CLOUD-FOG`; updated front matter/review metadata/§11 status; no IDs, roles, definitions, knowledge statuses, source strings, capability cells or gap statuses changed; no Catalog/Product Brief changes; v0.2 not independently re-reviewed | `PD-F02-002` review R-01/IN-02/IN-03; Product Owner authorized editorial cleanup 2026-12-28 |

### 11.2 Review and approval record

| Stage | Task | Status | Notes |
| --- | --- | --- | --- |
| Draft development | `PD-F02-001` | `ACCEPTED` (Product Owner, 2026-12-28) | Initial v0.1 draft and execution/QA report `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`; accepted with R-01 recorded non-blocking |
| Independent review | `PD-F02-002` | Completed 2026-12-28 — verdict `APPROVED WITH MINOR FINDINGS`; accepted by Product Owner 2026-12-28 | Report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; minor R-01, IN-01–IN-05; no Critical/Major; reviewer not author |
| Editorial cleanup | `PD-F02-001`/v0.2 | Submitted 2026-12-28 — pending Product Owner acceptance | Applies R-01/IN-02/IN-03 to accepted v0.1; editorial-only diff; no scientific validation/capability changes; no independent re-review performed |

Open questions/limitations are recorded in §8 (F02-G-01–F02-G-14). Family 02 v0.1 was accepted by the Product Owner with R-01 recorded as non-blocking; v0.2 applies the authorized editorial cleanup and awaits explicit Product Owner acceptance. The document is not authoritative over the Catalog; changes require traceable version entries and preserve stable IDs/source governance.

## Appendix A — Coverage and QA verification for this document

| Check | Result |
| --- | --- |
| Canonical Family 02 IDs as primary entries | **24/24 exactly once** (`CON-*` headings in §3; groups 7 + 5 + 5 + 7 = 24) |
| Preferred names / roles / knowledge statuses | **24/24 match Catalog §10.2** |
| Source/role strings | **24/24 match Catalog §10.2**; 20 unique keys resolve in Catalog §12; no unknown/extra source |
| Template fields per entry | All 17 required label groups present per entry |
| Capability cells | 24 concepts × 8 `CAP-*` columns = 192 all `EVIDENCE-NOT-ASSESSED`; no capability/validation inference |
| Pending/provisional preserved | `CON-ATMOSPHERIC-TURBULENCE` Research-pending/`research_pending`; `CON-SOLID-PRECIPITATION` Provisional/`research_pending`; no status upgraded |
| Boundaries/terminology | Catalog §2.3 disambiguations preserved (trans-horizon vs ducting/troposcatter/layer reflection; precipitation-scatter vs attenuation; tropospheric vs ionospheric scintillation) |
| Taxonomy/IDs/source changes | None; no Catalog or Product Brief modification |
| Markdown structure/links | Tables/headings/local anchors verified; no broken local link |
| Known limitations | Source texts not full-text verified; all gaps F02-G-01–F02-G-14 visible; no validation or amateur-suitability claim |

*End of Family 02 document (v0.2 editorial revision of accepted v0.1, `PD-F02-001`). Independent review `PD-F02-002` completed with verdict APPROVED WITH MINOR FINDINGS; v0.1 accepted by Product Owner 2026-12-28 with R-01 recorded non-blocking; v0.2 applies the authorized editorial cleanup and awaits Product Owner acceptance; all 192 capability cells remain EVIDENCE-NOT-ASSESSED; no Catalog changes.*
