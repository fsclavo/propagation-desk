# PD-F01-001 — Family 01 Verification and Research-Planning Gate

> **Task:** `PD-F01-001` — Family 01 scope, ID/source verification and research-planning gate  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner authorized starting `PD-F01-001` and `PD-F01-002` in the session instruction following the backlog proposal.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-003`–`PD-F01-007` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.
> **Basis:** Current `docs/PROPAGATION_CATALOG.md` v1.0 and `docs/PROJECT_BACKLOG.md`; no Catalog, Product Brief, taxonomy or Family Document was modified.

## 1. Scope and method

- Read-only verification of the **30 Family 01 canonical concepts** in Catalog §10.2 against the Catalog's own rows, source keys, source-role labels and knowledge statuses.
- Verified ID uniqueness, exact concept count, family membership, canonical role vocabulary (`direct`, `context`, `model`, `pending`) and resolution of every source key to Catalog §12.
- Produced a per-concept checklist and research/source-gap plan for the five Family 01 work packages (`PD-F01-003`–`PD-F01-007`).
- Full-text source verification was **not** performed as part of this gate; it remains a Family 01 research/drafting task and inherits the verification limitations documented in Catalog §10.1/§13.2 and the Phase 2.3.7/2.3.8 records.

## 2. Summary verification

| Check | Result |
| --- | --- |
| Family 01 canonical rows | **30** unique rows in Catalog §10.2 |
| Exact ID coverage | All 30 IDs verified; no duplicates omitted (matches backlog §E.1 partition) |
| Knowledge statuses | **29** rows contain `Established`; **1** row is `Research-pending` (`CON-NEAR-GROUND-PROPAGATION`) |
| Direct-source compliance | All **29** `Established` rows have at least one `direct` role; the one `Research-pending` row has no `direct` role and has `pending` |
| Source-role segments | `direct`: 29; `model`: 14; `context`: 20; `pending`: 1 |
| Source keys used | **26** unique canonical ITU source keys; all 26 resolve to Catalog §12; no unknown/unresolved source key (the single `pending` entry is a prose gap, not a source-key token) |
| Pending/provisional rows | Only `CON-NEAR-GROUND-PROPAGATION` is `Research-pending`; none are `Provisional` in Family 01 |
| Scope-limited/qualified rows | All other status qualifiers (geometry, general mechanism, local variability, empirical/site-dependent, topographic-data scope, sea-surface scope, model-dependent, etc.) preserved from Catalog |
| Taxonomy/ID changes | **None**; no concepts/roles/statuses/definitions/source assignments were altered |

## 3. Complete Family 01 concept verification table

| # | Canonical ID | Preferred name | Roles | Catalog knowledge status | Catalog source keys / roles | Catalog-level verification result (full text not reviewed) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `CON-FREE-SPACE` | Free-space propagation | MODE | Established | direct: ITU-P.310-11 (B1); model: ITU-P.525-5 | Verified; key resolves; direct role present (Catalog-level) |
| 2 | `CON-LINE-OF-SIGHT` | Line-of-sight propagation (LOS) | GEOM | Established | direct: ITU-P.310-11 (B2); context: ITU-P.530-19 | Verified; key resolves; direct role present (Catalog-level) |
| 3 | `CON-FRESNEL-ZONE` | Fresnel zones | GEOM | Established; geometry concept | direct: ITU-P.526-16, ITU-P.530-19 (Fresnel-zone clearance/geometry); context: ITU-P.1058-2 | Verified; keys resolve; direct role present (Catalog-level) |
| 4 | `CON-RADIO-HORIZON` | Radio horizon | GEOM | Established | direct: ITU-P.310-11 (B3); context: ITU-P.834-9 | Verified; keys resolve; direct role present (Catalog-level) |
| 5 | `CON-EARTH-CURVATURE` | Earth curvature / Earth bulge geometry | GEOM | Established; geometry concept | direct: ITU-P.526-16, ITU-P.530-19 (path-geometry Earth curvature); context: ITU-P.310-11 | Verified; keys resolve; direct role present (Catalog-level) |
| 6 | `CON-EFFECTIVE-EARTH-RADIUS` | Effective Earth radius / effective Earth-radius factor k | GEOM | Established; model-dependent | direct: ITU-P.310-11 (C16, C17); model: ITU-P.834-9 | Verified; keys resolve; direct/model distinction preserved |
| 7 | `CON-GROUND-WAVE` | Ground wave | MODE | Established | direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.832-4, ITU-P.684-8 | Verified; keys resolve; direct role present (Catalog-level) |
| 8 | `CON-SURFACE-WAVE` | Surface wave | MECH | Established | direct: ITU-P.368-10; context: ITU-P.527-6, ITU-P.310-11 | Verified; key resolves; direct role present (Catalog-level) |
| 9 | `CON-EARTH-IONOSPHERE-WAVEGUIDE` | Earth–ionosphere waveguide | MODE | Established; scope-limited | direct: ITU-P.684-8; context: ITU-P.527-6, ITU-P.372-18 | Verified; keys resolve; scope qualifier preserved |
| 10 | `CON-WAVEGUIDE-GUIDED-PROPAGATION` | Waveguide-guided propagation (VLF/LF) | MODE | Established; scope-limited | direct: ITU-P.684-8 (waveguide-mode propagation); model: ITU-P.684-8 (below ~150 kHz); context: ITU-P.310-11 | Verified; direct/model same source allowed; model range note preserved |
| 11 | `CON-WAVE-HOP-PROPAGATION` | Wave-hop propagation (LF/VLF) | MODE/GEOM | Established; scope-limited | direct: ITU-P.684-8 (wave-hop representation); model: ITU-P.684-8 (below ~150 kHz) | Verified; model-range note preserved |
| 12 | `CON-REFLECTION` | Reflection (specular/rough) | MECH | Established | direct: ITU-P.310-11 (B5–B7); context: ITU-P.2146-0, ITU-P.530-19 | Verified; keys resolve; direct role present (Catalog-level) |
| 13 | `CON-DIFFRACTION` | Diffraction (knife-edge/rounded/Earth curvature) | MECH | Established | direct: ITU-P.526-16; context: ITU-P.310-11, ITU-P.1812-8 | Verified; keys resolve; direct role present (Catalog-level) |
| 14 | `CON-SCATTERING` | Scattering (general physical mechanism) | MECH | Established; general mechanism | direct: ITU-P.310-11 (C27, C30); model: ITU-P.617-6, ITU-P.452-18, ITU-P.2146-0 | Verified; keys resolve; scope note to check in research |
| 15 | `CON-ABSORPTION` | Absorption (general physical mechanism) | MECH | Established; general mechanism | direct: ITU-P.531-16 (ionospheric absorption), ITU-P.676-13 (gaseous absorption); context: ITU-P.310-11 | Verified; keys resolve; source scope to check in research |
| 16 | `CON-GROUND-ELECTRICAL-PROPERTIES` | Ground conductivity/permittivity | MED | Established; local variability | direct: ITU-P.527-6; model: ITU-P.832-4; context: ITU-P.368-10 | Verified; local-variability qualifier preserved |
| 17 | `CON-TERRAIN` | Terrain / digital topography | MED | Established; topographic-data scope; obstruction/shadowing context-limited | direct: ITU-P.1058-2, ITU-P.1511-3 (topographic databases/data); model: ITU-P.1812-8; context: ITU-P.526-16 | Verified; scope qualifier preserved; research source-scope check required |
| 18 | `CON-TERRAIN-ROUGHNESS` | Terrain irregularity | MED | Established | direct: ITU-P.310-11 (B8); context: ITU-P.526-16 | Verified; direct role present (Catalog-level) |
| 19 | `CON-NEAR-GROUND-PROPAGATION` | Near-ground propagation / height gain | ENV | Research-pending; `research_pending` (site-dependent; direct source required) | context: ITU-P.368-10, ITU-P.527-6, ITU-P.1812-8, ITU-P.2108-2; pending: direct height-gain/near-ground definition source required | Verified; no direct source; pending treatment consistent; research gap confirmed |
| 20 | `CON-VEGETATION` | Vegetation | MED | Established; empirical/site-dependent | direct: ITU-P.833-10 (vegetation propagation medium); model: ITU-P.833-10; context: ITU-P.2108-2 | Verified; empirical/site qualifier preserved |
| 21 | `CON-VEGETATION-ATTENUATION` | Vegetation attenuation | EFF | Established; scope-limited | direct: ITU-P.833-10 (attenuation in vegetation); model: ITU-P.833-10 | Verified; direct/model distinction preserved |
| 22 | `CON-BUILT-ENVIRONMENT` | Buildings, indoor and clutter environment | MED | Established; empirical/site-dependent | direct: ITU-P.2040-4 (building materials/structures); model: ITU-P.2109-2, ITU-P.2108-2, ITU-P.1238-13 | Verified; empirical/site qualifier preserved |
| 23 | `CON-BUILDING-ENTRY-LOSS` | Building entry loss | EFF | Established; not site-specific | direct: ITU-P.2109-2 (building entry loss); model: ITU-P.2109-2 (80 MHz–100 GHz statistical method) | Verified; model range/statistical caveat preserved |
| 24 | `CON-CLUTTER-LOSS` | Clutter loss | EFF | Established; statistical | direct: ITU-P.2108-2 (clutter loss); model: ITU-P.2108-2 (30 MHz–100 GHz statistical method) | Verified; model range/statistical caveat preserved |
| 25 | `CON-SEA-SURFACE` | Sea surface / maritime environment | MED | Established; scope-limited to P.2146-0 sea-surface scattering domain; wind-dependent | direct: ITU-P.2146-0 (sea-surface bistatic scattering/coherent reflection); model: ITU-P.2146-0; context: ITU-P.1546-6, ITU-P.528-5 | Verified; scope-limited status preserved; cross-family deferral noted |
| 26 | `CON-SEA-SURFACE-BISTATIC-SCATTERING` | Sea-surface bistatic scattering | MECH | Established; scope-limited | direct: ITU-P.2146-0 (bistatic scattering); model: ITU-P.2146-0 (≤100 GHz, 0.5–25 m/s, not grazing); context: ITU-P.530-19 | Verified; model limits preserved |
| 27 | `CON-SITE-SHIELDING` | Site shielding / site shielding factor | ENV | Established; site-specific | direct: ITU-P.310-11 (B10, B11) | Verified; site-specific qualifier preserved |
| 28 | `CON-OBSTACLE-GAIN` | Obstacle gain | GEOM/EFF | Established; specific geometry | direct: ITU-P.310-11 (B9) | Verified; geometry qualifier preserved |
| 29 | `CON-BEAM-SPREADING` | Beam spreading loss | EFF | Established | direct: ITU-P.310-11 (C15); context: ITU-P.341-7 | Verified; keys resolve; direct role present (Catalog-level) |
| 30 | `CON-ANTENNA-MEDIUM-COUPLING` | Gain degradation / antenna-to-medium coupling loss | EFF | Established; medium-dependent | direct: ITU-P.310-11 (C33); context: ITU-P.341-7 | Verified; keys resolve; direct role present (Catalog-level) |

## 4. Source-key inventory (26 keys) and verification notes

All 26 keys below resolve in Catalog §12; roles shown are those used in Family 01 rows.

| Source key | Role(s) in Family 01 | Usage / verification note |
| --- | --- | --- |
| `ITU-P.1058-2` | direct, context | Topographic database guidance (direct only for `CON-TERRAIN` topographic scope; context for Fresnel) |
| `ITU-P.1238-13` | model | Indoor/loss model applicability for built environment; not direct physical validation |
| `ITU-P.1511-3` | direct | Topography for Earth-space modelling; direct only within `CON-TERRAIN` data scope |
| `ITU-P.1546-6` | context | Terrestrial point-to-area application context for sea surface; not direct physical-mechanism support |
| `ITU-P.1812-8` | context, model | Terrestrial model context for terrain/near-ground; model applicability |
| `ITU-P.2040-4` | direct | Building materials/structures effects; supports built-environment entries |
| `ITU-P.2108-2` | context, direct, model | Clutter-loss direct/model and context; statistical method limits preserved |
| `ITU-P.2109-2` | direct, model | Building-entry-loss direct/model; 80 MHz–100 GHz statistical limits preserved |
| `ITU-P.2146-0` | context, direct, model | Sea-surface bistatic scattering/coherent reflection; ≤100 GHz, wind 0.5–25 m/s, non-grazing limits preserved |
| `ITU-P.310-11` | context, direct | Non-ionized terminology; many direct B/C definitions; preserves citation B/C/B9/B10/B11/C15/C16/C17/C27/C30/C33 |
| `ITU-P.341-7` | context | Transmission-loss terminology context (basic loss vs loss components) |
| `ITU-P.368-10` | context, direct | Ground-wave prediction/ground dependence; supports ground/surface-wave entries |
| `ITU-P.372-18` | context | Radio-noise context for waveguide row only; not direct for Family 01 mechanisms |
| `ITU-P.452-18` | model | Interference/hydrometeor-scatter model reference for scattering; model role only |
| `ITU-P.525-5` | model | Free-space attenuation model for free-space baseline; not LOS/geometry definition |
| `ITU-P.526-16` | context, direct | Diffraction and Fresnel/Earth-curvature geometry; direct geometry/definition support in listed rows, context elsewhere |
| `ITU-P.527-6` | context, direct | Ground electrical characteristics/permittivity; direct for ground properties, context elsewhere |
| `ITU-P.528-5` | context | Aeronautical service context for sea-surface row; not direct mechanism |
| `ITU-P.530-19` | context, direct | Terrestrial LOS design/fading; direct for Fresnel/Earth-curvature geometry, context elsewhere |
| `ITU-P.531-16` | direct | Ionospheric absorption (general absorption source); source scope is ionospheric, not general absorption |
| `ITU-P.617-6` | model | Trans-horizon model reference for scattering; model role only |
| `ITU-P.676-13` | direct | Gaseous absorption/effects (general absorption source); source-register scope in §12: 1–1000 GHz (approximate 1–350 GHz) |
| `ITU-P.684-8` | context, direct, model | Low-frequency waveguide/wave-hop methods below ~150 kHz; model-range caution preserved |
| `ITU-P.832-4` | context, model | World Atlas of Ground Conductivities; model/data guidance; local variability caveat |
| `ITU-P.833-10` | direct, model | Attenuation in vegetation direct/model; empirical/site-dependent limits |
| `ITU-P.834-9` | context, model | Tropospheric refraction/effective-radius methods; model/context only for geometry |

**Verification limitation:** The 26 source keys and roles resolve internally, but complete source full texts were not independently reviewed in this gate. Catalog-wide limitations from Phase 2.3.7/2.3.8 remain: public excerpts/official metadata were inspected for selected sources; full texts remain unverified for most. Family 01 research/drafting must verify primary clauses before expanding definitions, numerical limits or validation claims.

## 5. Research gaps, scope cautions and research-planning checklist

### 5.1 Confirmed gaps/constraints carried into research

- **`CON-NEAR-GROUND-PROPAGATION`** is the only Family 01 `Research-pending` row (`research_pending`; no direct source; context keys P.368-10, P.527-6, P.1812-8, P.2108-2). Research must either identify/verify an adequate direct source or keep this concept research-pending; do not relabel context as direct.
- **`CON-TERRAIN`** direct sources are topographic-data/database guidance (P.1058-2/P.1511-3); obstruction/shadowing claims are model/context (P.1812-8/P.526-16). Keep the established scope limited to topographic-data/terrain representation; do not overstate physical obstruction physics.
- **`CON-SEA-SURFACE`** is explicitly limited to P.2146-0 sea-surface scattering/coherent-reflection scope; other sea-surface characteristics are deferred (Catalog notes Family 02). Keep cross-family boundary explicit and do not expand model limits (≤100 GHz, wind 0.5–25 m/s, non-grazing) into physical boundaries.
- **Model-range caveats:** `CON-WAVEGUIDE-GUIDED-PROPAGATION`/`CON-WAVE-HOP-PROPAGATION` (P.684-8 below ~150 kHz model representation), `CON-BUILDING-ENTRY-LOSS` (P.2109-2 80 MHz–100 GHz statistical), `CON-CLUTTER-LOSS` (P.2108-2 30 MHz–100 GHz statistical), `CON-SEA-SURFACE-BISTATIC-SCATTERING` (P.2146-0 limits) are model/applicability ranges, not automatically physical boundaries. Research must preserve that distinction.
- **`CON-EFFECTIVE-EARTH-RADIUS`** is model-dependent; standard-atmosphere k value is a reference condition, not universal.
- **`CON-GROUND-WAVE`/`CON-SURFACE-WAVE`** distinction: P.368-10 direct for both; Catalog §2.3/§8 terminology note requires preserving ground-wave umbrella vs surface-wave guided component; research must not treat them as exact synonyms.
- **General-mechanism breadth:** `CON-SCATTERING` direct source is P.310-11 C27/C30 (specific tropospheric/precipitation-scatter terminology) with model contexts; `CON-ABSORPTION` direct sources are ionospheric P.531-16 and gaseous P.676-13. Research must verify whether general definitions are supported by those scopes or remain explicitly scoped/qualified; do not invent broad citations.
- **`CON-VEGETATION`/`CON-BUILT-ENVIRONMENT`** are empirical/site-dependent; keep P.833/P.2040/P.2108/P.2109/P.1238 scope/statistical limits and regional/site variability explicit.
- **`CON-TERRAIN`/topographic and local inputs** P.1058-2/P.1511-3/P.832-4 local/accuracy limitations must remain visible.

### 5.2 Research plan by work package

| Work package | Assigned IDs | Priority research checklist |
| --- | --- | --- |
| `PD-F01-003` — Geometry/baseline | 6 IDs | Verify P.310-11 B1/B2/B3/C16/C17 definitions; P.526-16/P.530-19 Fresnel/Earth-curvature geometry; P.525-5 free-space model scope; P.834-9 effective-radius model limitations; preserve free-space vs LOS vs horizon vs curvature distinctions. |
| `PD-F01-004` — Guided waves/mechanisms | 9 IDs | Verify P.368-10 ground/surface-wave boundary; P.684-8 waveguide/wave-hop model-frequency scope; P.310-11 B5–B7/C27/C30/C33 definitions; P.531-16/P.676-13 absorption scope; P.617-6/P.452-18/P.2146-0 model contexts; no model range treated as physical boundary. |
| `PD-F01-005` — Ground/terrain/vegetation | 6 IDs | Verify P.527-6/P.832-4/P.368-10 electrical/ground data variability; P.1058-2/P.1511-3 topographic-data scope vs P.526-16/P.1812-8 obstruction context; attempt verified source for `CON-NEAR-GROUND-PROPAGATION` or retain pending; P.833-10/P.2108-2 vegetation empirical/site limits. |
| `PD-F01-006` — Built/shielding/obstacles | 5 IDs | Verify P.2040-4 materials/structures, P.2109-2/P.2108-2/P.1238-13 statistical model scope, P.310-11 B9/B10/B11 definitions; preserve site-specific/statistical limits; distinguish building material/urban clutter from passive-object architecture. |
| `PD-F01-007` — Sea surface/coupling/beam | 4 IDs | Verify P.2146-0 ≤100 GHz/wind/non-grazing domain vs physical sea-surface environment; preserve sea-surface deferral to Family 02; P.310-11 C15/C33 and P.341-7 terminology boundaries; no overgeneralization. |

### 5.3 Cross-cutting Family 01 research checklist

- [ ] Confirm all 30 IDs/names/aliases/roles against Catalog; do not rename or reclassify IDs.
- [ ] Verify source keys/roles/statuses; use only canonical §12 keys or propose a new source record through Catalog governance (do not invent).
- [ ] Apply four-way applicability separation (physical frequency, typical operating ranges, amateur allocations/regional band plans, model validity/limits) plus geographic/geomagnetic/temporal/environmental conditions.
- [ ] Keep `Established` vs `Scope-limited`/`Research-pending`/`Provisional` statuses honest; no capability/validation upgrade without evidence.
- [ ] Mark all capability cells `EVIDENCE-NOT-ASSESSED` unless explicitly reviewed with evidence; do not invent confidence scores or validation badges.
- [ ] Preserve full-text verification limitations and source-access dates/versions; distinguish metadata/register support from verified primary clauses.
- [ ] Record cross-family boundaries (e.g., ground/surface wave, sea-surface deferral, terrain/clutter vs passive-object architecture, absorption/attenuation) and unresolved questions.
- [ ] Do not create Family 01 document until `PD-F01-009` is separately authorized.

## 6. Execution report

- **Deliverable:** This verification/research-planning report (`docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md`).
- **Modified files:** Created this report; updated `docs/PROJECT_BACKLOG.md` task status to `REVIEW` and added execution output reference; updated `docs/README.md` index entry. No Catalog, Product Brief, Family Document, taxonomy or historical audit file changed.
- **QA performed:** ID/count check against Catalog §10.2 (30/30); source-key resolution check (26/26); canonical roles/status checks; backlog coverage cross-check; Markdown table/link validation.
- **Limitations:** No new primary-source full-text verification was performed in this gate; source full-text/access limitations remain as recorded in Catalog §10.1/§13.2 and Phase 2.3.7/2.3.8. No scientific definitions were expanded or validated.
- **Remaining work:** Product Owner review/acceptance of `PD-F01-001`; `PD-F01-002` template review; authorizing `PD-F01-003`–`PD-F01-007` after both gates.
