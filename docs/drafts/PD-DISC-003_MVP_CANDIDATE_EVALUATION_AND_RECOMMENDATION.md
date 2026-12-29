# PD-DISC-003 — MVP Candidate Evaluation and Recommendation Report (Advisory)

> **Task:** `PD-DISC-003` — MVP candidate evaluation and recommendation  
> **Epic / Priority:** EPIC-04 — Discovery, MVP Selection and Research | P2  
> **Status:** Final advisory evaluation report (v0.1) — accepted by the Product Owner on 2026-12-29 (“aceptada PD-DISC-003”); `PD-DISC-003` `ACCEPTED`; acceptance metadata update 2026-12-29 only. No MVP is selected or announced; no stack, library, architecture, provider or implementation is selected. Acceptance is administrative and is not an MVP selection decision, scientific validation, legal advice or provider support.
> **Authorization:** Product Owner instruction “autorizado, commitea y pushea” on 2026-12-29 after `PD-DISC-002` acceptance/commit/push; `PD-DISC-002` acceptance committed/pushed as `f9a310a`; `PD-DISC-003` report committed/pushed as `b687eeb`; Product Owner acceptance “aceptada PD-DISC-003” 2026-12-29.
> **Acceptance:** Accepted by the Product Owner 2026-12-29 (“aceptada PD-DISC-003”); `PD-DISC-003` `ACCEPTED`; acceptance metadata update 2026-12-29 only; reviewed draft v0.1 baseline SHA-256 `7c767a7c6411c8d785238ab107b05edb30cc6a71674654ee1cbac7b4bb4f9539`; final metadata-updated accepted SHA-256 recorded in `docs/README.md`/`docs/PROJECT_BACKLOG.md`. Acceptance of this report is not an MVP selection decision; OD1 remains open, no candidate selected and the §8 decision template remains unfilled.
> **Dependencies:** `PD-DISC-001` — `ACCEPTED` 2026-12-29 (evidence-limited user research plan/report: 0 participants; A2/A3 unvalidated; OD2/R6/R10 open); `PD-DISC-002` — `ACCEPTED` 2026-12-29 (`docs/TECHNICAL_DISCOVERY.md` v0.1); `PD-PROV-003` — `ACCEPTED` 2026-12-29 (evidence-limited due-diligence matrix: 0 candidate providers evaluated). All dependencies satisfied.  
> **Deliverables:** (1) this MVP evaluation matrix and advisory recommendation report; (2) `docs/drafts/PD-DISC-003_MVP_EVALUATION_QA_REPORT.md`.  
> **Evidence basis and limits:** Synthesis of accepted repository documents only: Product Brief §12.2–§12.3/§15, Catalog v1.0 and accepted Families 01–07, Scientific Evidence Framework v0.2, Provider Integration Strategy v0.1, `PD-PROV-001` plan, `PD-PROV-003` evidence-limited matrix, `PD-DISC-001` evidence-limited user research, `PD-DISC-002` Technical Discovery, and `docs/PROJECT_BACKLOG.md`. **No new user research, provider access/API tests, legal/licensing review, benchmarks/prototypes, implementation code, scientific validation or primary-source verification was performed.** No user participants exist; Product Owner states no practical way to obtain real participants. All candidates remain open. This report is advisory only; the Product Owner alone selects or defers the MVP.

## 1. Result and advisory recommendation

| Item | Result |
| --- | --- |
| **Output** | Structured evaluation of Product Brief candidates **MVP-A–MVP-D** against the §12.3 selection criteria and prerequisite gates, with evidence/limitations per cell, candidate risk profiles, open questions and a Product Owner decision template |
| **Candidates evaluated** | MVP-A HF Skywave Path Workbench; MVP-B VHF/UHF Terrestrial Path & Terrain Workbench; MVP-C Moving-Object / Earth-Space Path Workbench; MVP-D EME Workbench — **all remain open; none selected, ranked or scored** |
| **Advisory recommendation** | **Defer MVP selection/announcement at this time.** Do not select an MVP on current evidence: §12.3 gates for user research, confirmed provider/licensing feasibility, scientific-validation feasibility and architecture readiness are not satisfied, while the Catalog baseline exists with a governance note. If the Product Owner chooses to proceed, explicitly accept the documented limitations and authorize bounded readiness evidence before implementation. **This is advisory only; it is not a Product Owner decision.** |
| **No scores/ranking** | No numeric scores, weights, probabilities, effort estimates, cost claims or comparative rankings are produced; evidence gaps are too large for a defensible preference among A–D |
| **No premature decisions** | No MVP, stack, language, library, framework, architecture, API/protocol/schema, provider, default provider set or implementation selected; Product Brief/Catalog/SEF/Family/Provider documents unchanged |

## 2. Evidence base and §12.3 prerequisite gates

### 2.1 Accepted evidence inputs

| Input | Status / date | What it contributes to this evaluation | Key limitations |
| --- | --- | --- | --- |
| `docs/PRODUCT_BRIEF.md` | Draft for Product Owner Approval | §12.2 candidates A–D, §12.3 selection criteria/prerequisites, §13 NFRs, §15 assumptions/open decisions/research topics | Product Brief not finally approved; OD/assumptions/research remain open; no candidate confirmed |
| `docs/PROPAGATION_CATALOG.md` + accepted Family 01–07 documents | Catalog v1.0; Families 01–07 accepted 2026-12-28/29 | Conceptual coverage, path architecture classes, linked entities, status/evidence vocabularies, source register, capability questions, education seed content, open gaps | Conceptual/taxonomic baseline, not validation; capability cells `EVIDENCE-NOT-ASSESSED`; many gaps open; no implementation/architecture test |
| `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Final v0.2 accepted 2026-12-28 | Evidence classes, verification scope, uncertainty/quality/comparison rules, validation-claim governance | No validation claims/results/instances; R2/R5/R8/open research remain |
| `docs/PROVIDER_INTEGRATION.md`; `PD-PROV-001` plan; `PD-PROV-003` matrix | Strategy v0.1 accepted; plan/matrix `ACCEPTED` 2026-12-29 | Provider categories, contract/caching/licensing/privacy/conformance expectations; DD-01–DD-21 checklist; evidence-limited 0-candidate baseline | No provider evaluated/dossiered; `PROV-G-01`–`PROV-G-15` open; no provider due diligence, legal review or API/terms tests |
| `PD-DISC-001` plan + findings report | `ACCEPTED` 2026-12-29; hashes `d2271cb4…` / `e63d5a99…` | User-research protocol and evidence-limited findings: 0 participants/sessions/data/findings; A2/A3 unvalidated; OD2/R6/R10 open | No empirical user value/segment/workflow/trust/offline evidence; Product Owner reports no practical way to obtain real participants; no fabricated substitutes |
| `docs/TECHNICAL_DISCOVERY.md` (accepted v0.1) | `ACCEPTED` 2026-12-29; reviewed draft baseline `85ea9311…`; current metadata-updated `7c515e19…` | Public-source landscape, access/terms/coverage/limitations by domain; cross-cutting constraints; evidence-limited candidate assessment; `TD-G-01`–`TD-G-16` | Desk research only; no API/account/legal/benchmark/validation tests; no provider due diligence; no user evidence; public pages snapshot 2026-12-29 |
| `docs/PROJECT_BACKLOG.md`; `docs/README.md`; `AGENTS.md` | Current governance/state | Task contract, acceptance criteria, decision/approval rules, document existence/status | No Product Owner MVP decision recorded; no architecture/implementation phase authorized |

### 2.2 §12.3 selection prerequisite gates

| Gate | Product Brief §12.3 requirement | Current evidence status | Satisfied? |
| --- | --- | --- | --- |
| **G1 — Catalog v1** | Catalog v1 defines dimensions, high-level concept coverage, applicability and known unknowns | Catalog v1.0 exists with six dimensions, 139 `CON-*` IDs, linked entities, source/status vocabularies and gaps; Families 01–07 are accepted. Backlog §K records that separate Product Owner acceptance of Catalog baseline/Phase 2.3 closure is not recorded; Catalog is conceptual, not validation | **Available with governance note** — substantive baseline exists; formal Catalog acceptance/closure sign-off remains open |
| **G2 — User research** | User research validates workflows and segments providing strongest value and learning experience | `PD-DISC-001`: 0 participants/sessions/data/findings; Product Owner reports no practical participant channel; A2/A3 unvalidated; OD2/R6/R10 open; R10 user-value evidence absent | **Not satisfied** |
| **G3 — Technical/provider discovery** | Confirms at least one credible prediction source, observation source and environmental/context source per candidate, including access, licensing, caching/redistribution, coverage, latency and stability | `PD-DISC-002` identified public candidate sources and documented access/terms/limitations, but no provider due diligence/access tests/legal review/dossiers exist; `PD-PROV-003` evaluated 0 candidates and all `PROV-G-01`–`PROV-G-15` remain open; `TD-G-02`/`TD-G-03`/`TD-G-04` and others remain open | **Not satisfied** — public-page discovery only; no candidate has confirmed credible prediction + observation + environment source set with verified terms/coverage/latency/stability |
| **G4 — Scientific/validation review** | Confirms feasible evidence and validation scope for the candidate | No validation feasibility assessment exists; R5 open; all Family capability cells `EVIDENCE-NOT-ASSESSED`; no validation claims/metrics/protocols/data audit; `TD-G-06` open | **Not satisfied** |
| **G5 — Architecture readiness** | Confirms core concepts (complex paths, evidence classes, provenance, provider independence, catalog facets) can be represented without limiting the domain | No architecture phase/readiness review authorized or performed; OD6/OD11/OD12 and other design decisions open; no proof/tests; `TD-G-11`/`TD-G-12`/`TD-G-13`/`TD-G-16` open | **Not satisfied** |

**Gate conclusion:** No candidate satisfies all §12.3 prerequisites. G1 is substantively available with a governance note; G2–G5 are not satisfied for any candidate. Discovery/documentation breadth must not be mistaken for a completed prerequisite.

## 3. Candidate assessments (evidence-limited)

All four candidate scopes and unknowns are defined in Product Brief §12.2 and must not be narrowed or expanded here. Technical/source details below come from accepted `docs/TECHNICAL_DISCOVERY.md` §4–§7 unless otherwise noted; no new provider claims or validation results are introduced.

### 3.1 MVP-A — HF Skywave Path Workbench

- **Proposition (Product Brief §12.2):** fixed terrestrial endpoints, HF bands, single/multi-hop/NVIS/short/long/greyline skywave, space-weather context, one or more prediction providers, observations, minimal transparent detection, comparison and contextual education. Would prove time-dependent prediction, uncertainty, sparse/biased observations, provider independence, core semantic separation and contextual education.
- **Core semantics/domain coverage:** conceptually aligns with Catalog Families 03 (ionosphere/ionospheric propagation), 06 (effects/impairments) and 07 (observations/models/evidence), plus path/geometry/environment factors in Families 01/02. Exercises prediction/observation/detection/comparison/education loop conceptually; no implementation, UI or user validation exists.
- **Public source signals (`PD-DISC-002` §4.1):** public documentation exists for NOAA SWPC/NCEI space-weather products (X-ray/proton/solar wind/Kp/D-RAP/OVATION/GloTEC), ITU-R HF/ionospheric recommendations and software references (P.533-14, P.1239-4 and related references), IRI-2026 and GIRO/DIDBase ionosonde data. These are candidate approaches only; none is licensed/cleared/due-diligence-verified/integrated.
- **Provider/licensing constraints:** ITU terms restrict reuse/modification/redistribution without permission; IRI licence lacks explicit distribution/sublicensing wording and upstream terms are unverified; GIRO/DIDBase is CC BY-NC-SA with account/NC/share-alike restrictions; SWPC/public-domain terms still require third-party/model-IP, attribution, caching/offline/export/GPL-3.0 review. No provider is confirmed feasible.
- **Validation/technical uncertainty:** HF model scope vs amateur/QRP/portable suitability, input requirements, uncertainty and independent observation availability/quality are not assessed (R5, `TD-G-06`, `TD-G-08`); offline/data-volume/model-compute needs are unbenchmarked (R9, `TD-G-05`); `TD-G-13`/`TD-G-16` apply.
- **Scope/education/risks:** broad mechanism and user scope; accepted Family documents provide education seed content and definitions, but no candidate-specific reviewed MVP curriculum or accessibility/localization plan. User value/segment/workflows are unevidenced (G2). Primary risks: legal/licence conflict, validation feasibility, scope breadth, model/technical uncertainty.

### 3.2 MVP-B — VHF/UHF Terrestrial Path & Terrain Workbench

- **Proposition (Product Brief §12.2):** fixed endpoints, line-of-sight/free-space, terrain/horizon/diffraction, one phenomenon/domain (e.g., tropospheric ducting or Sporadic E) with environmental/observational context. Would prove deterministic geometry/terrain reasoning, environmental factor integration, visualization, path cross-sections, provider/environment data quality.
- **Core semantics/domain coverage:** conceptually aligns with Families 01 (fundamentals/terrain/built environment), 02 (troposphere/atmosphere), 06 (effects/impairments) and 07 (evidence), with path/geometry and environmental context. Exercises deterministic geometry and environmental context; observation/detection event sparsity and semantic loop breadth remain unverified.
- **Public source signals (`PD-DISC-002` §4.2):** public documentation exists for Copernicus DEM GLO-30/GLO-90 (global DSM), USGS 3DEP (U.S. terrain), partial NASA SRTM information, NOAA GFS/NOMADS weather model data, NOAA/NWS API weather context and ITU-R terrain/atmosphere/terrestrial recommendations (P.526, P.2001, P.452, P.530, P.1058, P.1511, P.835, P.453). Additional candidates (OSM land use, NLCD, ERA5/CAMS) were not verified in `PD-DISC-002`; none is due-diligence-cleared.
- **Provider/licensing constraints:** Copernicus DEM has Free & Open terms alongside conflicting CCM/CDSE access-route terms and a “maintained until 2026” lifecycle; USGS 3DEP is public domain/no use restrictions but U.S.-only; SRTM access/licence unverified; GFS/NWS API terms/caching/rate limits are partial/unverified; terrain/weather licences/attribution/share-alike vary. No candidate data provider is confirmed feasible; caching/offline/export/redistribution rights and data volumes need review.
- **Validation/technical uncertainty:** terrain/environment model validity, data quality and sparse event/observation validation are not assessed (R5, `TD-G-06`, `TD-G-07`); terrain/weather offline volume and compute are unbenchmarked (R9, `TD-G-05`); no stack/architecture exists (`TD-G-13`/`TD-G-16`).
- **Scope/education/risks:** potentially bounded to one phenomenon/domain, but data/environment scope, geographic coverage and observation/detection needs are not scoped; accepted family education seed exists; no MVP curriculum. User value/segment/workflows are unevidenced (G2). Primary risks: terrain/weather licensing and coverage/data volume, sparse event validation, environment data quality.

### 3.3 MVP-C — Moving-Object / Earth-Space Path Workbench

- **Proposition (Product Brief §12.2):** satellite relay or aircraft-assisted path with moving intermediate object(s), multiple segments and time-dependent geometry. Would prove complex path model, moving geometry/time windows, multiple segments/bands, ephemeris/position provenance and path-level prediction/observation association.
- **Core semantics/domain coverage:** conceptually aligns with Families 04 (transient/object-assisted), 05 (space and astronomical paths; active relay/passive object classes), 03/06 (ionospheric/atmospheric/effects) and 07 (evidence). Directly exercises complex-path classes, time dependence and moving geometry; highest conceptual complex-path coverage among the four candidates, but also high domain/geometry complexity. No model/architecture test exists.
- **Public source signals (`PD-DISC-002` §4.3):** public documentation exists for JPL Horizons/API, DE440/DE441 planetary/lunar ephemerides, CelesTrak GP element sets, Space-Track (account-gated), IERS/USNO Earth-orientation/time data and IAU SOFA algorithms. Aircraft/moving-object non-satellite data remains a gap: no public authoritative global source was verified; OpenSky/ADS-B Exchange are community sources with restrictive terms; FAA SWIM/SCDS is gated, U.S.-focused and marked non-operational. None is due-diligence-cleared.
- **Provider/licensing constraints:** JPL Horizons/FAQ documents public-domain/citation/no-endorsement and API fair-use limits, but Horizons is not a full Earth-satellite catalogue and is best-effort/no-SLA; CelesTrak has rate limits, TLE catalog-number/format limits and no explicit redistribution grant; Space-Track requires accounts and restricts data transfer/redistribution; IERS formal data licence/attribution is unverified; aircraft community/operational terms restrict operational/commercial use and redistribution. No prediction/observation/environment provider set is confirmed feasible.
- **Validation/technical uncertainty:** orbital ephemeris accuracy/time-scale/frame limits vs RF prediction and observation validation are distinct and unassessed (R5, `TD-G-06`, `TD-G-09`); aircraft source/licensing/quality gap (`TD-G-10`); multi-segment/time-dependent path validation is not scoped; offline/data-volume needs unbenchmarked (R9).
- **Scope/education/risks:** high complexity and scope; accepted Family 04/05/06 documents provide education seed content, but no candidate-specific MVP curriculum or user validation. User value/priority is unevidenced (G2). Primary risks: aircraft data absence/terms, orbital terms/accuracy, high model/scope complexity, validation feasibility.

### 3.4 MVP-D — EME Workbench

- **Proposition (Product Brief §12.2):** Moon as astronomical body, Earth-space segments, lunar geometry, high-loss link context, window planning, noise/station assumptions and education. Would prove astronomical-body path type, time-dependent geometry, link-budget context, clear separation of prediction vs capability vs measurement and specialist education.
- **Core semantics/domain coverage:** conceptually aligns with Family 05 (space/astronomical paths, EME/lunar geometry), Family 06 (effects/impairments/noise) and Family 07 (evidence/measurement boundaries). Exercises astronomical-body/time-dependent geometry and link-budget/station context; narrower mechanism/path set than the other candidates; no model/architecture test.
- **Public source signals (`PD-DISC-002` §4.3–§4.4):** public documentation exists for JPL Horizons and DE440/DE441 planetary/lunar ephemerides, plus IERS/USNO EOP/time and SOFA algorithms; station/site profile would be user-supplied/local. No provider is due-diligence-cleared; lunar/planetary geometry availability is documented, but station/noise/receiver assumptions and observation linkages were not verified.
- **Provider/licensing constraints:** SSD FAQ public-domain/citation/no-endorsement statement is the only licence evidence found for Horizons/DE ephemerides; no separate kernel licence verified; IERS formal licence/warranty terms unverified; SOFA software-only licence conditions and GPL compatibility need legal review. No EME prediction/observation/environment provider set is confirmed feasible; caching/offline/export/GPL-3.0 review remains open.
- **Validation/technical uncertainty:** astronomical/link-budget geometry vs RF propagation validation, high-loss/station/noise assumptions and independent reference/observation availability are unassessed (R5, `TD-G-06`, `TD-G-09`, `TD-G-16`); no benchmarks/data-volume budgets (R9); specialist station context adds privacy/user-data considerations (R7/OD12).
- **Scope/education/risks:** narrower specialised scope might be coherent, but the proposed narrower audience/value is unverified (G2) and data/provider/validation gaps remain; accepted Family 05 education seed exists, but no MVP curriculum or accessibility/content review plan. Primary risks: unvalidated user demand, unverified provider/terms, validation and station-context feasibility, risk of too narrow a learning slice (unproven, not asserted).

## 4. Structured evaluation matrix against Product Brief §12.3 criteria

**Reading rule:** Cells record evidence status and limitations, not grades. “No evidence” means no empirical evidence in accepted inputs; “not assessed” means no validation/architecture/benchmark work has been performed. No cell implies candidate selection, provider support or validation.

| §12.3 criterion | MVP-A HF Skywave | MVP-B VHF/UHF Terrain | MVP-C Moving-Object / Earth-Space | MVP-D EME |
| --- | --- | --- | --- | --- |
| **User value** | **No evidence** — `PD-DISC-001` 0 participants; A2/A3/OD2/R6/R10 open; no user-value claim | **No evidence** — same user-evidence absence; workflows/segment unvalidated | **No evidence** — same; user priority for moving-object paths unvalidated | **No evidence** — same; proposed narrower audience/value unverified |
| **Ability to exercise core product semantics** | Conceptual alignment with Families 03/06/07 and HF prediction/observation/detection/comparison/education loop; no implementation/user validation | Conceptual alignment with Families 01/02/06/07: deterministic geometry/terrain/environment and one-phenomenon context; event detection/loop exercise unproven | Conceptual alignment with Families 04/05/03/06/07 and multi-segment moving-object/time-dependent path semantics; high complexity; unproven | Conceptual alignment with Family 05 plus effects/noise/evidence boundaries; narrower mechanism set; unproven |
| **Coverage of complex path/domain-model requirements** | Fixed terrestrial endpoints; single/multi-hop/NVIS/short/long/greyline mechanisms; moderate path-architecture coverage; no model/architecture test | Fixed terrestrial endpoints; terrain/LOS/diffraction and environmental factors; not inherently multi-segment; no model/architecture test | Multi-segment, moving intermediate object(s), time-dependent geometry and multiple bands/segments; strongest conceptual complex-path coverage but highest complexity; no model test | Astronomical-body/Earth-space/Moon path; specialised complex-path class; narrower coverage than C; no model test |
| **Provider and licensing feasibility** | **Not confirmed (G3)** — public docs for SWPC/NCEI, ITU-R, IRI, GIRO; ITU terms, IRI distribution wording, GIRO NC/account/share-alike, SWPC third-party/model IP; no due diligence/legal/caching clearance (`TD-G-02`/`03`/`08`) | **Not confirmed (G3)** — Copernicus DEM Free & Open vs CCM/CDSE conflict/lifecycle, U.S.-only 3DEP, SRTM partial, GFS/NWS limits, unverified OSM/land-use/ERA5/CAMS; no due diligence/legal/caching clearance (`TD-G-02`/`03`/`07`) | **Not confirmed (G3)** — Horizons best-effort/not satellite catalogue, CelesTrak rate/format/no explicit redistribution grant, Space-Track account/transfer limits, IERS licence unclear, aircraft gap and restrictive community/FAA terms (`TD-G-02`/`03`/`09`/`10`) | **Not confirmed (G3)** — Horizons/DE440-441 lunar/planetary docs exist; kernel/terms, IERS/SOFA conditions, station/noise context unverified; no due diligence/legal/caching clearance (`TD-G-02`/`03`/`09`) |
| **Scientific validation feasibility** | **Not assessed (G4/R5)** — HF model scope/amateur suitability, inputs/uncertainty and observation availability/quality unverified (`TD-G-06`/`08`) | **Not assessed (G4/R5)** — terrain/environment/event validation, data quality and sparse observations unverified (`TD-G-06`/`07`) | **Not assessed (G4/R5)** — orbital accuracy vs RF prediction/observation validation distinct and unassessed (`TD-G-06`/`09`) | **Not assessed (G4/R5)** — astronomical/link-budget geometry vs propagation validation, station/noise assumptions unassessed (`TD-G-06`/`09`) |
| **Technical uncertainty reduction** | **Not measured** — public source landscape mapped; model/input/licence/validation/offline uncertainties remain high; no benchmark (`TD-G-05`/`16`) | **Not measured** — some terrain/weather docs; coverage/licence/data-volume/event-sparsity uncertainties remain high; no benchmark | **Not measured** — orbital docs exist; aircraft gap, rates/terms, time/frame precision and multi-segment complexity remain high; no benchmark | **Not measured** — lunar ephemeris docs exist; terms/station/link-budget/validation/audience uncertainties remain high; no benchmark |
| **Reasonable scope for coherent release** | Large mechanism/user scope; coherent subset not selected/sized; no effort/cost estimates | Potentially boundable to one phenomenon/domain, but data/environment/geographic scope and validation not scoped | High complexity/scope; coherent subset not defined; aircraft/satellite scope unclear | Narrower specialised scope possible, but audience/value and data/validation scope unconfirmed |
| **Availability of education content** | Accepted Family 03/06/07 education seed/references exist; no candidate MVP curriculum, review/versioning or accessibility plan; external permissions open | Accepted Family 01/02/06 education seed exists; no candidate MVP curriculum/review/accessibility plan; external permissions open | Accepted Family 04/05/06 education seed exists; no candidate MVP curriculum/review/accessibility plan; external permissions open | Accepted Family 05 education seed exists; no candidate MVP curriculum/review/accessibility plan; external permissions open |

## 5. Cross-candidate observations, risks and unresolved uncertainties

### 5.1 What can and cannot be concluded

- **No defensible candidate preference:** With user value absent and provider/licensing/validation/architecture gates unmet, any preference among A–D would be an unsupported ranking. Differences in public-documentation visibility do not establish feasibility, licences, validation or user value.
- **All candidates share blocking gaps:** G2 user evidence; G3 confirmed prediction + observation + environment source feasibility with access/licensing/caching/coverage/latency/stability; G4 validation feasibility; G5 architecture readiness. Catalog G1 is substantively available but formal acceptance/closure sign-off is unrecorded.
- **No MVP should be announced on this evidence:** §12.3 is the Product Brief's recommended selection process; proceeding without it requires explicit Product Owner risk acceptance, not an OpenCode assumption.

### 5.2 Candidate-specific risk themes (not a ranking)

| Candidate | Main discovery-visible risk themes | What would need confirmation before selection/implementation |
| --- | --- | --- |
| **MVP-A** | Broad scope; ITU/IRI/GIRO/third-party licence restrictions; model/amateur-suitability and validation gaps; observation sparsity/bias; offline/compute unbenchmarked | User value/segment/workflows or explicit risk acceptance; provider due diligence for prediction + observation + space-weather context; legal/licence/caching/offline/export review; validation feasibility; architecture readiness; R9 benchmarks |
| **MVP-B** | Terrain/weather coverage and licence variation (Copernicus conflict/lifecycle, U.S.-only 3DEP, partial SRTM, unverified other sources); data volume/offline; sparse event observation/detection; environmental model validity | Same gate evidence plus candidate-specific terrain/weather/diffraction/ducting-Sporadic-E source due diligence, geographic scope/coverage, data-volume/R9 and validation feasibility |
| **MVP-C** | Aircraft-position source gap and restrictive terms; orbital/GP/IERS redistribution/accuracy limits; multi-segment/time-dependent complexity; validation distinct from ephemeris accuracy | Same gate evidence plus satellite/aircraft source feasibility and licensing, time/frame/precision limits, multi-segment semantics/architecture readiness, observation association/validation |
| **MVP-D** | Unverified audience/value; lunar/planetary ephemeris terms/kernel redistribution; high-loss link/station/noise assumptions; validation and station-context privacy | Same gate evidence plus explicit user/segment evidence or risk acceptance, EME prediction/observation/environment source due diligence, link-budget/station validation scope, architecture/privacy/offline review |

### 5.3 Shared evidence limitations

- No user participants/empirical data; A2/A3/OD2/R6/R10/R5 remain open.
- No provider due diligence, access/API tests, legal/licensing review, terms acceptance, provider dossiers or provider statuses; `PD-PROV-003` baseline of 0 evaluated candidates remains current.
- No scientific validation assessments, validation metrics/claims, independent observation audit or capability assessments; all Family capability cells remain `EVIDENCE-NOT-ASSESSED`.
- No architecture readiness evaluation, benchmarks/prototypes, code or stack/library/framework selection; OD6/OD11/OD12 and other design decisions open.
- Public source/terms snapshot dates from `PD-DISC-002` (2026-12-29; Catalog-carried 2026-12-22) may change; unverified gaps `TD-G-01`–`TD-G-16` remain.

## 6. Advisory recommendation and decision options

### 6.1 Primary advisory recommendation

**R1 (advisory): Defer MVP selection at this time and keep MVP-A–MVP-D open.**

Rationale tied to §12.3:
1. **G2 not satisfied:** No validated user/segment/workflow evidence exists (`PD-DISC-001` 0 participants; A2/A3/OD2/R6/R10 open; Product Owner reports no practical participant channel). User value is one of the §12.3 criteria and cannot be substituted by technical documentation.
2. **G3 not satisfied:** No candidate has a confirmed credible prediction source + observation source + environmental/context source set with verified access, licensing, caching/redistribution, coverage, latency and stability; public-page discovery is not due diligence (`PD-PROV-003` 0 candidates; `PROV-G-01`–`PROV-G-15` open).
3. **G4 and G5 not satisfied:** Validation feasibility (R5) and architecture readiness have not been assessed; capability cells are `EVIDENCE-NOT-ASSESSED`; design/architecture decisions remain open.
4. **G1 available with governance note:** Catalog v1.0 and Families 01–07 exist, but formal Catalog acceptance/Phase 2.3 closure is not separately recorded and Catalog is not scientific validation.

This recommendation is advisory and does not select/defers on the Product Owner's behalf; the Product Owner alone decides.

### 6.2 If the Product Owner chooses to proceed despite unmet gates

The Product Owner may choose a bounded next step without treating §12.3 as satisfied. Before any implementation, any such decision should explicitly record:
- **Risk acceptance:** A2/A3/OD2/R6/R10 user-evidence limitations and the absence of empirical user validation; no fabricated substitute evidence.
- **Bounded scope:** whether the next step is only readiness work (provider due diligence/validation feasibility/architecture-readiness analysis) or a conditional MVP direction; no implementation/stack/architecture/provider selection by this report.
- **Candidate-specific evidence gates:** provider terms/licensing/privacy/legal review (R3/R7/OD8), validation feasibility (R5), architecture readiness (OD6/OD11/OD12), data-volume/performance scoping (R9), and confirmation of at least one credible prediction + observation + environment source per candidate before build.
- **Preserved honesty:** open gaps remain visible; Catalog/SEF/Provider Strategy boundaries remain in force; no provider support/due diligence completion or scientific validation is implied.

No candidate is recommended over another. Any candidate-specific choice is the Product Owner's decision, not a recommendation of this report.

## 7. Open questions and decision dependencies

| Area / ID | Open question / dependency | Why it blocks or conditions MVP selection | Owner / resolution route |
| --- | --- | --- | --- |
| **OD1** | MVP candidate selection | No MVP selected; §12.3 gates unmet; Product Owner alone selects/defers | Product Owner decision using this report/template; separate governance update if selected |
| **OD2 / R6 / R10** | Primary segment/workflows; validated personas/trust/comprehension; MVP user-value evaluation | No user evidence; user value criterion unscored/unknown for A–D | Product Owner decision/acceptance of risk (no practical participant channel recorded); any future research separately authorized and real |
| **A2 / A3** | Local-first/offline desktop; provenance/comparison over opaque score | Assumptions unvalidated; affect scope/architecture/data-volume choices | Product Owner explicitly accepts/records risk if proceeding; no silent validation |
| **G1 / Catalog acceptance** | Formal Product Owner acceptance of Catalog baseline/Phase 2.3 closure not separately recorded | Governance clarity for Catalog baseline used by selection | Product Owner confirmation per backlog §K; no Catalog content change implied |
| **R3 / R7 / OD5 / OD8** | Provider/source due diligence, legal/licensing/privacy compatibility, GPL-3.0 wording/contribution policy, default provider set/extensions | G3 unmet; no provider access/licence/caching/offline/export rights verified; no provider selected | Separate authorized provider due diligence/legal review; Product Owner decisions; `PD-PROV-001` checklist; one candidate focus at a time |
| **R5 / G4** | Validation feasibility, independent observations/references, claim scope/metrics, uncertainty representation (R8) | G4 unmet; no validation claim/metric/data assessment; capability cells `EVIDENCE-NOT-ASSESSED` | Separate scientific/validation readiness task with SEF/Catalog governance; Product Owner approval of any claims |
| **G5 / OD6 / OD11 / OD12** | Architecture readiness; deterministic compute ownership; extension model/timing; offline/data-retention/user lifecycle | G5 unmet; cannot confirm core semantics represented without limiting domain; privacy/security/export unresolved | Product Owner authorizes later architecture/readiness work (not this task); architecture-phase decisions remain open |
| **R9 / TD-G-05 / TD-G-16** | Performance/data-volume budgets, offline packs/history, benchmarks/prototypes | No measurements/prototypes; scope/cost/feasibility uncertain for all candidates | Future authorized benchmark/prototype work; no numeric budgets invented |
| **TD-G-01–TD-G-16 / PROV-G-01–PROV-G-15** | Technical discovery and provider due-diligence gaps | Public source map only; multiple source/terms/validation/aircraft/provider gaps remain | Address via separately authorized readiness/due-diligence tasks; no scope resolved silently |
| **OD3 / OD4 / OD9 / OD10 / OD13 / OD14** | Antenna Desk boundary; detection meaning; platforms/accessibility; sharing; Catalog governance; provisional non-goals | May affect candidate scope/implementation readiness, not resolved here | Product Owner as recorded in Product Brief §15; no changes in this report |

## 8. Product Owner decision template (`PD-DISC-003`)

**Instructions:** Complete this record only after Product Owner review. This template does not select an MVP, provider or architecture by itself; checking an option is an administrative record of the Product Owner's decision and does not imply §12.3 gates are satisfied or authorize implementation. Preserve this file unchanged and record the decision in the backlog/README per governance.

| Field | Product Owner entry |
| --- | --- |
| **Decision date (UTC)** | `YYYY-MM-DD` |
| **Decision-maker** | Product Owner (name/role): ____________ |
| **Report reviewed** | `docs/drafts/PD-DISC-003_MVP_CANDIDATE_EVALUATION_AND_RECOMMENDATION.md` v0.1 (hash: ____________) |
| **Task state after review** | ☐ Accept evaluation report and record MVP decision below ☐ Request corrections/return to `REVIEW` ☐ Other: ____________ |
| **MVP decision** | ☐ **Defer MVP selection** (advisory recommendation R1; keep MVP-A–MVP-D open) ☐ **Authorize bounded readiness work only** (no MVP selection; scope/candidate focus below) ☐ **Select/conditionally select an MVP direction** (candidate: ☐ A ☐ B ☐ C ☐ D; mark conditional if §12.3 gates remain open) ☐ **Other:** ____________ |
| **Selected/authorized direction** | Candidate or scope: ____________; conditions/limits: ____________ |
| **§12.3 gate acknowledgement** | ☐ I acknowledge G2–G5 are not satisfied on current evidence ☐ G1 governance note acknowledged (Catalog acceptance/closure open) ☐ Not deferring; explicit risk acceptance below |
| **Risk/limitation acceptance (if proceeding)** | ☐ A2/A3 unvalidated ☐ OD2/R6/R10 user evidence absent ☐ No provider due diligence/legal/licence clearance (`PROV-G-01`–15) ☐ No validation feasibility (`R5`) ☐ No architecture readiness ☐ No benchmarks/data-volume estimates (`R9`) ☐ Other: ____________ |
| **Required evidence gates before implementation** | ☐ User/segment evidence or documented risk acceptance ☐ Provider due diligence/terms/licensing/privacy/legal review (R3/R7/OD8) ☐ Prediction + observation + environmental/context source confirmation ☐ Validation feasibility/claim scope (R5/SEF) ☐ Architecture readiness (OD6/OD11/OD12) ☐ Data-volume/performance scoping (R9) ☐ Education content review/accessibility plan ☐ Other: ____________ |
| **Next tasks authorized** | `PD-DISC-003` acceptance/corrections: ____________; follow-up readiness/due-diligence task(s): ____________; **no implementation/stack/architecture/provider selection** unless expressly recorded separately: ☐ acknowledged |
| **Rationale / notes** | ____________________________________________________________ |
| **Re-validation trigger/review date** | Date or event (e.g., source/terms change, new user evidence, gate completion): ____________ |
| **Product Owner sign-off** | Name/signature: ____________ Date: ____________ |

## 9. Evidence traceability, QA and change record

### 9.1 Evidence traceability

- **Product Brief §12.3 criteria:** every criterion row in §4 maps directly to the eight criteria in §12.3; §2.2 maps directly to prerequisites 1–5; §7 maps open decisions/research topics.
- **Candidate definitions:** §3 quotes/summarizes Product Brief §12.2 without adding scope; no candidate is narrowed/expanded or confirmed.
- **Technical/provider findings:** all public-source statements in §3/§4 derive from accepted `docs/TECHNICAL_DISCOVERY.md` §4–§7 and its `WS-*` source register; no new external claims/sources/terms were introduced in this task. Where source pages had limitations, they remain recorded in `PD-DISC-002`; no provider is due-diligence-verified.
- **User evidence:** all user-value statements derive from accepted `PD-DISC-001` (0 participants/data/findings; A2/A3 unvalidated; OD2/R6/R10 open); no fabricated participants/quotes/data.
- **Validation/evidence boundaries:** Catalog/Family capability cells remain `EVIDENCE-NOT-ASSESSED`; SEF v0.2 governance is not redefined; no validation claim/status/result is created.
- **No unsupported scores/claims:** no numeric scores, probabilities, cost/effort estimates, provider support statements or guarantees appear; qualitative cells preserve evidence limits.

### 9.2 QA summary (author-side; details in companion QA report)

| Check | Result |
| --- | --- |
| Required acceptance criteria | All candidates A–D and all §12.3 criteria assessed with evidence/limitations; advisory recommendation clearly marked; unresolved uncertainties/open questions visible; Product Owner decision template provided |
| Evidence/source traceability | Every material claim mapped to accepted repository inputs; no new external research/data; user/provider/validation limitations explicit |
| Prohibited-content boundaries | No MVP selected/announced; no stack/library/framework/architecture/provider/API/code selected; no fabricated user data/citations/scores/confidence; no Catalog/SEF/Product Brief/Provider/Family changes |
| Markdown QA | Tables/headings/links parsed and checked; `git diff --check` clean; see QA report for exact counts |
| Independent review | Not performed; backlog §D.6 does not mandate independent review for `PD-DISC-003` unless the Product Owner requests it; author QA only |

### 9.3 Change and review record

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-29 | Accepted by Product Owner 2026-12-29 (“aceptada PD-DISC-003”); `PD-DISC-003` `ACCEPTED`; acceptance metadata update 2026-12-29 only | Initial evidence-limited evaluation of MVP-A–D against Product Brief §12.3 criteria; prerequisite-gate assessment (G1–G5); structured matrix; cross-candidate risks; advisory recommendation to defer selection; open questions; Product Owner decision template; reviewed draft baseline SHA-256 `7c767a7c6411c8d785238ab107b05edb30cc6a71674654ee1cbac7b4bb4f9539`; final metadata-updated accepted SHA-256 recorded in README/backlog; acceptance metadata update only | `PD-DISC-003`; Product Brief §12.2–§12.3/§15; Catalog v1.0/Families 01–07; SEF v0.2; Provider Integration Strategy v0.1; `PD-PROV-003`; `PD-DISC-001`; `PD-DISC-002`; backlog/AGENTS; Product Owner acceptance 2026-12-29 |

| Stage | Status | Notes |
| --- | --- | --- |
| Draft execution | Completed 2026-12-29 — submitted in `REVIEW`; subsequently accepted | Author-side synthesis and QA; companion QA/traceability report `docs/drafts/PD-DISC-003_MVP_EVALUATION_QA_REPORT.md`; authorized “autorizado, commitea y pushea” 2026-12-29 after `PD-DISC-002` acceptance/commit/push `f9a310a`; committed/pushed as `b687eeb` |
| Product Owner review/acceptance | `ACCEPTED` 2026-12-29 (“aceptada PD-DISC-003”) — report accepted; **MVP selection decision (OD1) remains pending** | Product Owner accepted the evaluation report/task only; no candidate selected/ranked; decision template §8 remains unfilled; Product Owner alone selects/defers MVP; no independent review mandated by §D.6; acceptance administrative and not scientific/legal/provider validation; reviewed draft baseline SHA-256 `7c767a7c6411c8d785238ab107b05edb30cc6a71674654ee1cbac7b4bb4f9539`; final accepted metadata-updated hash recorded in README/backlog |
| Downstream | `PD-DEV-001` remains `BACKLOG`; `PD-DEV-002` remains `DEFERRED` | No scaffolding/implementation; next task requires separate Product Owner authorization; MVP selection decision remains open |

*End of PD-DISC-003 MVP Candidate Evaluation and Recommendation Report (v0.1) — accepted by the Product Owner 2026-12-29 (“aceptada PD-DISC-003”); acceptance metadata update 2026-12-29 only. Acceptance is not an MVP selection decision; OD1 remains open and no candidate is selected. Advisory recommendation remains: defer MVP selection on current evidence. All candidates A–D remain open; no stack, architecture, provider or implementation selected; user evidence unavailable; provider due diligence/validation/architecture readiness incomplete.*
