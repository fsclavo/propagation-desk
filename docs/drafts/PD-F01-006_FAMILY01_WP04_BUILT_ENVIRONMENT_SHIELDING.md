# PD-F01-006 — Family 01 WP-04 Research Notes and Draft Entries: Built Environment, Shielding and Obstacles

> **Task:** `PD-F01-006` — WP-04 research and draft: built environment, shielding and obstacles  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner instruction “aceptados, avancemos” after accepting `PD-F01-001` and `PD-F01-002`.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-008` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.  
> **Basis:** `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §6.2, §10.1–§10.4, §11, §12, §13.2–§13.4), `docs/PRODUCT_BRIEF.md`, `PD-F01-001`, `PD-F01-002`.  
> **Document class:** Authorized working research/draft deliverable for review; not the Family 01 Family Document and not authoritative over the Catalog. No taxonomy, ID, role, status, source or linked-entity record is changed or created.

## 1. Scope, method and verification limits

- **Assigned canonical concepts (5):** `CON-BUILT-ENVIRONMENT`, `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN`.
- **Method:** Structured desk synthesis from Catalog rows, §2.3/§6.2 boundaries, §10.4 template, §11 uncertainties and §12 source-register metadata. No new sources selected; no field data or site measurements invented.
- **Verification limitation:** primary-source full texts were not independently re-verified in this WP; scope/limits inherited from Catalog/§12 and Phase 2.3.7/2.3.8. Model ranges (P.2040-4, P.2109-2, P.2108-2, P.1238-13) are treated as source/model scope, not physical boundaries. All definitions remain within Catalog scope.
- **Conventions:** four-way applicability separated; no amateur allocation/band-plan fact asserted; all `CAP-*` cells `EVIDENCE-NOT-ASSESSED`; no validation claim; built structures/terrain/vegetation are environment + geometry + mechanisms, not automatically `CON-PATH-PASSIVE-OBJECT`.
- **Out of scope:** Other 25 Family 01 concepts; Family 01 document creation; taxonomy/ID/role/status changes; new citations/sources; field measurements; implementation/product work.

## 2. Assigned concept coverage

| Canonical ID | Preferred name | Role(s) | Catalog knowledge status | Draft entry |
| --- | --- | --- | --- | --- |
| `CON-BUILT-ENVIRONMENT` | Buildings, indoor and clutter environment | MED | Established; empirical/site-dependent | §4.1 |
| `CON-BUILDING-ENTRY-LOSS` | Building entry loss | EFF | Established; not site-specific | §4.2 |
| `CON-CLUTTER-LOSS` | Clutter loss | EFF | Established; statistical | §4.3 |
| `CON-SITE-SHIELDING` | Site shielding / site shielding factor | ENV | Established; site-specific | §4.4 |
| `CON-OBSTACLE-GAIN` | Obstacle gain | GEOM/EFF | Established; specific geometry | §4.5 |

## 3. Source extracts used in this WP

All keys resolve in Catalog §12; full-text verification remains limited.

| Source key | Version/status and scope (Catalog §12) | Registered limitations | Use in WP-04 |
| --- | --- | --- | --- |
| `ITU-P.2040-4` | P.2040-4 (09/2025), in force — effects of building materials and structures on radiowave propagation 1 MHz–450 GHz | Material data/model uncertainty; not full building stock | Direct for built environment |
| `ITU-P.2109-2` | P.2109-2 (08/2023), in force — building entry loss 80 MHz–100 GHz; not site-specific | Sharing/compatibility-oriented statistical method | Direct/model for building entry loss; model for built environment |
| `ITU-P.2108-2` | P.2108-2 (11/2026), in force — clutter loss 30 MHz–100 GHz | Statistical; local clutter data better | Direct/model for clutter loss; model for built environment |
| `ITU-P.1238-13` | P.1238-13 (09/2025), in force — propagation data/methods for indoor systems and RLANs 300 MHz–450 GHz; indoor loss, delay spread, polarization, siting, movement, materials | Indoor/RLAN scope; not outdoor long paths | Model for built environment |
| `ITU-P.310-11` | P.310-11 (09/2025), in force — non-ionized-media terminology; includes B9 obstacle gain, B10/B11 site shielding | Definitions only; no prediction; not ionospheric terminology source | Direct for site shielding and obstacle gain |

## 4. Draft concept entries

### 4.1 `CON-BUILT-ENVIRONMENT` — Buildings, indoor and clutter environment

- **Catalog identity:** `concept_id` `CON-BUILT-ENVIRONMENT`; `id_status` stable; preferred English name **Buildings, indoor and clutter environment**; aliases/abbreviations: built/indoor/clutter environment; prior working labels: none recorded.
- **Roles / dimensions:** `MED`. Boundary: buildings/urban/indoor structures and clutter as a physical propagation medium/environment; distinct from effects (`CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`) and mechanisms. Not automatically a `CON-PATH-PASSIVE-OBJECT`; §6.2 states buildings/walls/ordinary structures are environment + geometry + mechanisms unless an explicitly identifiable discrete passive relay object is evidenced.
- **Definition and physical explanation:** The built environment comprises buildings, indoor/urban structures and clutter that affect radio propagation through material/structure interactions and clutter. `ITU-P.2040-4` directly supports building-material/structure effects (1 MHz–450 GHz); P.2109-2/P.2108-2/P.1238-13 are model references for building entry loss/indoor propagation, clutter loss and indoor/RLAN planning within their source scopes. Empirical/site-dependent.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency cutoff recorded for the medium; not established in this WP.
  2. **Typical operating frequency ranges:** not established in verified sources; no claim.
  3. **Amateur allocations and regional/national band plans:** not verified in this WP; no allocation claim.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-006`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.2 `CON-BUILDING-ENTRY-LOSS` — Building entry loss

- **Catalog identity:** `concept_id` `CON-BUILDING-ENTRY-LOSS`; `id_status` stable; preferred English name **Building entry loss**; aliases/abbreviations: building penetration/entry loss; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: statistical building entry loss effect (`ITU-P.2109-2`), not the built-environment medium, not clutter loss, and not a site-specific prediction of a particular building.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-006`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.3 `CON-CLUTTER-LOSS` — Clutter loss

- **Catalog identity:** `concept_id` `CON-CLUTTER-LOSS`; `id_status` stable; preferred English name **Clutter loss**; aliases/abbreviations: clutter attenuation; prior working labels: none recorded.
- **Roles / dimensions:** `EFF`. Boundary: statistical clutter attenuation effect (`ITU-P.2108-2`), not a medium, not a specific building-entry loss, not vegetation attenuation, and not automatically terrain diffraction.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-006`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.4 `CON-SITE-SHIELDING` — Site shielding / site shielding factor

- **Catalog identity:** `concept_id` `CON-SITE-SHIELDING`; `id_status` stable; preferred English name **Site shielding / site shielding factor**; aliases/abbreviations: site shielding factor; prior working labels: none recorded.
- **Roles / dimensions:** `ENV`. Boundary: local obstruction/shielding of signals/interference at a site; environmental/site context (P.310-11 B10/B11). It is not a propagation mechanism, not automatically a passive object architecture, and not the same as statistical clutter loss or building entry loss.
- **Definition and physical explanation:** Site shielding/site shielding factor describes local obstruction/shielding of signals or interference around a station/site, using P.310-11 B10/B11 terminology. It is a site-specific environmental context factor, not a universal path-loss model and not an identifiable passive relay object by default.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP.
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
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-006`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

### 4.5 `CON-OBSTACLE-GAIN` — Obstacle gain

- **Catalog identity:** `concept_id` `CON-OBSTACLE-GAIN`; `id_status` stable; preferred English name **Obstacle gain**; aliases/abbreviations: none recorded; prior working labels: none recorded.
- **Roles / dimensions:** `GEOM/EFF`. Boundary: field enhancement by an isolated obstacle (P.310-11 B9); specific geometry effect, distinct from loss/attenuation concepts and from the general diffraction/reflection mechanisms. Not automatically a passive-object path architecture.
- **Definition and physical explanation:** A geometry/effect concept describing field enhancement by an isolated obstacle, with P.310-11 B9 as direct definitional source. Unlike loss terms, it concerns enhancement under specific obstacle geometry; it is not a general propagation mode or a promise that obstacles always enhance signals.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** no physical frequency boundary recorded; not established in this WP.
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
- **Open questions:** (1) Verify B9 definition and the geometric conditions/limits stated in P.310-11. (2) Identify independent evidence for when obstacle enhancement occurs vs diffraction/reflection/multipath, without inventing citations. (3) Clarify boundary with passive-object architecture and built/terrain media during integration.
- **Review metadata:** Drafted by OpenCode 2026-12-23; `PD-F01-006`, `REVIEW`; no independent review/acceptance; full-text verification outstanding.
- **Implementation/provider/runtime fields (separate):** not assessed.

## 5. WP-04 QA record and residual gaps

- **Coverage:** all 5 assigned IDs appear exactly once; names/roles/statuses match Catalog.
- **Boundaries/limits:** built/urban/clutter environment not automatically passive object; building entry loss not site-specific; clutter loss statistical; site shielding site-specific; obstacle gain specific geometry. Model ranges labeled as model scope.
- **Source keys/roles:** all 5 keys resolve in §12; per-entry role strings match Catalog. Full-text verification not performed.
- **Applicability/capability:** four-way separation per entry; no invented allocations/physical boundaries; all capability cells `EVIDENCE-NOT-ASSESSED`.
- **Residual gaps:** clause-level verification; numerical/site data intentionally absent; `MOD`/`EVD`/`SIG`/`OBS` records not created; integration matrix remains `PD-F01-008`.
- **Markdown QA:** headings/bullets/tables validated; no links to nonexistent local files.
