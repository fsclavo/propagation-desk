# PD-F01-007 — Family 01 WP-05 Research Notes and Draft Entries: Sea Surface, Coupling and Beam Effects

> **Task:** `PD-F01-007` — WP-05 research and draft: sea surface, coupling and beam effects  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner instruction “aceptados, avancemos” after accepting `PD-F01-001` and `PD-F01-002`.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-008` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.  
> **Basis:** `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §10.1–§10.4, §11, §12, §13.2–§13.4), `docs/PRODUCT_BRIEF.md`, `PD-F01-001`, `PD-F01-002`.  
> **Document class:** Authorized working research/draft deliverable for review; not the Family 01 Family Document and not authoritative over the Catalog. No taxonomy, ID, role, status, source or linked-entity record is changed or created.

## 1. Scope, method and verification limits

- **Assigned canonical concepts (4):** `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-BEAM-SPREADING`, `CON-ANTENNA-MEDIUM-COUPLING`.
- **Method:** Structured desk synthesis from Catalog rows, §2.3 distinctions, §10.4 template, §11 uncertainties and §12 metadata. No new external source selected.
- **Verification limitation:** no full-text primary-clause verification in this WP; source scope/limitations inherited from Catalog/§12 and Phase 2.3.7/2.3.8. P.2146-0 model scope is preserved strictly (≤100 GHz, wind 0.5–25 m/s, non-grazing) and never generalized to all sea-surface propagation or to a physical frequency boundary.
- **Conventions:** four-way applicability separated; no amateur allocation/band-plan claim; all `CAP-*` cells `EVIDENCE-NOT-ASSESSED`; no `SIG`/`OBS`/`MOD`/`EVD` records created; no validation claim.
- **Out of scope:** Other 26 Family 01 concepts; Family 01 document creation; taxonomy/ID/role/status changes; new citations/sources; other families; implementation/product design.

## 2. Assigned concept coverage

| Canonical ID | Preferred name | Role(s) | Catalog knowledge status | Draft entry |
| --- | --- | --- | --- | --- |
| `CON-SEA-SURFACE` | Sea surface / maritime environment | MED | Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent | §4.1 |
| `CON-SEA-SURFACE-BISTATIC-SCATTERING` | Sea-surface bistatic scattering | MECH | Established; scope-limited | §4.2 |
| `CON-BEAM-SPREADING` | Beam spreading loss | EFF | Established | §4.3 |
| `CON-ANTENNA-MEDIUM-COUPLING` | Gain degradation / antenna-to-medium coupling loss | EFF | Established; medium-dependent | §4.4 |

## 3. Source extracts used in this WP

All keys resolve in Catalog §12; source scope/limitations carried from register. Full-text verification remains limited.

| Source key | Version/status and scope (Catalog §12) | Registered limitations | Use in WP-05 |
| --- | --- | --- | --- |
| `ITU-P.2146-0` | P.2146-0 (08/2022), in force — sea surface bistatic scattering/coherent reflection coefficients up to 100 GHz, wind 0.5–25 m/s | Excludes grazing incidence; sea-state/wind inputs; not full link model | Direct/model for sea surface and sea-surface bistatic scattering; model reference for scattering |
| `ITU-P.1546-6` | P.1546-6 (08/2019), in force — point-to-area terrestrial predictions 30 MHz–4 GHz, up to 1000 km, heights <3000 m | Point-to-area broadcast/land-mobile emphasis; not air-ground/space-Earth; terrain/clutter corrections | Context for sea-surface row only |
| `ITU-P.528-5` | P.528-5 (09/2021), in force — aeronautical mobile/radionavigation propagation 100 MHz–30 GHz | Aeronautical model; not passive ground-ground aircraft scatter | Context for sea-surface row only |
| `ITU-P.530-19` | P.530-19 (09/2025), in force — terrestrial LOS design; multipath/fading, hydrometeor attenuation, XPD, mitigation | Fixed LOS service design; not all amateur/terrain geometries | Context for sea-surface bistatic scattering row |
| `ITU-P.310-11` | P.310-11 (09/2025), in force — non-ionized-media terminology; includes C15 beam spreading loss, C33 gain degradation/antenna-to-medium coupling loss | Definitions only; no prediction; not ionospheric terminology source | Direct for beam spreading and antenna-medium coupling |
| `ITU-P.341-7` | P.341-7 (08/2019), in force — concept of transmission loss; loss components/terminology | Link-budget terminology; not a propagation model | Context for beam spreading and antenna-medium coupling |

## 4. Draft concept entries

### 4.1 `CON-SEA-SURFACE` — Sea surface / maritime environment

- **Catalog identity:** `concept_id` `CON-SEA-SURFACE`; `id_status` stable; preferred English name **Sea surface / maritime environment**; aliases/abbreviations: maritime environment, sea surface; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: wind/roughness-dependent sea-surface/maritime environment; not a propagation mechanism, not free space, not automatically a passive object. Catalog defers other sea-surface propagation characteristics to Family 02; direct model evidence here is limited to P.2146-0 sea-surface scattering/coherent reflection.
- **Definition and physical explanation:** The sea surface as a wind/roughness-dependent maritime propagation medium/environment. Catalog scope explicitly limits the direct evidence to P.2146-0 sea-surface bistatic scattering/coherent reflection (≤100 GHz, wind 0.5–25 m/s, non-grazing); other sea-surface propagation characteristics are deferred to Family 02. It is a medium/environment concept, not just a boundary or a loss effect.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP. P.2146-0's ≤100 GHz is model scope, not a physical limit of the sea surface.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-007`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.2 `CON-SEA-SURFACE-BISTATIC-SCATTERING` — Sea-surface bistatic scattering

- **Catalog identity:** `concept_id` `CON-SEA-SURFACE-BISTATIC-SCATTERING`; `id_status` stable; preferred English name **Sea-surface bistatic scattering**; aliases/abbreviations: sea-surface bistatic scattering; prior working labels: none recorded.
- **Roles / dimensions:** `MECH`. Boundary: coherent/diffuse sea-surface scattering/reflection mechanism (P.2146-0); distinct from the sea-surface medium (`CON-SEA-SURFACE`), general `CON-SCATTERING`, and generic single-boundary `CON-REFLECTION`.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-007`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.3 `CON-BEAM-SPREADING` — Beam spreading loss

- **Catalog identity:** `concept_id` `CON-BEAM-SPREADING`; `id_status` stable; preferred English name **Beam spreading loss**; aliases/abbreviations: beam spreading; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: spreading loss due to vertical refractive-index variation; P.310-11 C15; P.341-7 loss component. Distinct from free-space propagation/attenuation (`CON-FREE-SPACE`), refraction mechanism (`CON-ATMOSPHERIC-REFRACTION`) and antenna-medium coupling loss.
- **Definition and physical explanation:** A channel loss effect: beam spreading loss attributed to vertical refractive-index variation, with P.310-11 C15 definition and P.341-7 transmitting the loss-component terminology. It is an effect/outcome category, not the refraction mechanism itself and not ordinary free-space spherical spreading.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-007`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.4 `CON-ANTENNA-MEDIUM-COUPLING` — Gain degradation / antenna-to-medium coupling loss

- **Catalog identity:** `concept_id` `CON-ANTENNA-MEDIUM-COUPLING`; `id_status` stable; preferred English name **Gain degradation / antenna-to-medium coupling loss**; aliases/abbreviations: antenna-to-medium coupling loss, gain degradation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: coupling loss in scatter/medium interaction (P.310-11 C33; P.341-7 loss component); medium-dependent; not simply antenna gain/directivity, not identical to `MET-POLARIZATION-MISMATCH-LOSS` (which links separately to depolarization/Faraday rotation/antenna-medium coupling), and not the medium/mechanism itself.
- **Definition and physical explanation:** A medium-dependent channel loss component describing gain degradation/antenna-to-medium coupling loss in scatter/medium interaction, using P.310-11 C33 and P.341-7 loss-component terminology. It is an effect/outcome concept that depends on the interacting medium; it is not a universal constant and not a complete link budget or antenna design model. Catalog §4.2 lists `MET-POLARIZATION-MISMATCH-LOSS` as linked to `CON-ANTENNA-MEDIUM-COUPLING`; they remain distinct records/concepts.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; task `PD-F01-007`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

## 5. WP-05 QA record and residual gaps

- **Coverage:** all 4 assigned IDs appear exactly once; names/roles/statuses match Catalog.
- **Model scope check:** P.2146-0 ≤100 GHz, wind 0.5–25 m/s, non-grazing, not full link model retained; context P.1546-6/P.528-5/P.530-19 not treated as direct sea-surface validation; P.310-11 C15/C33 and P.341-7 kept as definitions/loss-component terminology.
- **Source keys/roles:** all 6 keys resolve in §12; per-entry role strings match Catalog. Full-text verification not performed.
- **Applicability/capability:** four-way separation; no invented allocations/physical boundaries; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Residual gaps:** clause-level verification; non-P.2146-0 sea-surface aspects deferred to Family 02; no `MOD`/`EVD`/`SIG`/`OBS` records; integration matrix remains `PD-F01-008`.
- **Markdown QA:** headings/bullets/tables validated; no links to nonexistent local files.
