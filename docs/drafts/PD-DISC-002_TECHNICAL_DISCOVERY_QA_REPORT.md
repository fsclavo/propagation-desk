# PD-DISC-002 — Technical Discovery QA and Traceability Report

> **Task:** `PD-DISC-002` — Technical and provider feasibility discovery  
> **Epic:** EPIC-04 — Discovery, MVP Selection and Research  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-29 — draft and QA/traceability report submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “sigamos, y si podes lanzar varias tareas en paralelo sin riesgo usando subagentes, hazlo” on 2026-12-29 after `PD-DISC-001` acceptance/commit/push; execution launched three read-only research subagents in parallel as authorized.  
> **Dependencies:** `PD-DISC-001` — `ACCEPTED` 2026-12-29 (plan/report, 0 participants); `PD-PROV-001` — `ACCEPTED` 2026-12-29 (provider discovery/due-diligence plan). Both satisfied.  
> **Deliverables:** (1) `docs/TECHNICAL_DISCOVERY.md` draft v0.1; (2) this QA/traceability report.  
> **Verification limitations:** Author-side desk research of public official web pages/documentation (accessed/verified 2026-12-29; Catalog-carried URLs retained 2026-12-22 where marked) and repository documents; **no API/account access tests, no legal/licensing review, no performance benchmarks/prototypes, no implementation code, no provider due diligence dossiers, no primary scientific validation, no user research**. No independent review is required for `PD-DISC-002` by backlog §D.6 unless the Product Owner requests it. No MVP, stack, architecture, provider or implementation decision is made or implied.

## 1. Result

- **Technical Discovery draft created:** `docs/TECHNICAL_DISCOVERY.md` — draft v0.1, SHA-256 `85ea9311f3ea8aff6cba97158c5d5914a346e6afb49d18a1e251ab065747bde7` (313 lines, 84,232 bytes, 11 Markdown tables).
- **Draft status:** Draft for review — submitted in `REVIEW`; not `ACCEPTED`; not authoritative over `docs/README.md`, Product Brief, Catalog, Scientific Evidence Framework, Provider Integration Strategy or Family documents.
- **Scope delivered:** Candidate data/provider/source approaches by domain (§4.1 ionosphere/HF/space weather; §4.2 terrain/geospatial/weather; §4.3 astronomical/orbital/moving-object/aircraft; §4.4 station/site/local computation/education/content); public access/format/coverage/cadence/history/licensing/terms/caching limitations; cross-cutting feasibility constraints (§5); evidence-limited evaluation of MVP candidates A–D against Product Brief §12.3 (§6); gap register `TD-G-01`–`TD-G-16` (§7); advisory handoff (§8); source register `WS-01`–`WS-47` and `R-01`–`R-11` (§10); Appendix A coverage/QA.
- **Research method:** Three read-only parallel research streams (HF/ionosphere/space weather; terrain/geospatial/weather; orbital/ephemeris and moving objects) were synthesized with repository authorities; all subagent findings are author-side research support, not independent review. Direct retrieval failures/search-indexed-only facts are flagged and were not rounded up to verified facts.
- **No provider claim:** No provider is named as supported, selected, integrated, endorsed, ranked or approved; no `INTEGRATION-*` status is assigned. Public products/sources are candidate approaches for later due diligence only. `PD-PROV-003`'s 0-candidate evidence-limited matrix and `PROV-G-01`–`PROV-G-15` remain current; no provider due diligence is completed.
- **No architecture/stack/MVP/implementation decision:** No MVP selected; no stack, language, library, framework, API/protocol/schema, persistence, deployment, dependency, architecture or code created/selected. All four MVP candidates remain open; §12.3 prerequisites are not satisfied for any.
- **User-evidence limitation preserved:** `PD-DISC-001` records 0 participants/sessions/data/findings; Product Owner states “no tengo forma de conseguir participantes reales”; A2/A3 remain unvalidated and OD2/R6/R10 remain open. §6 records user value as unavailable for all candidates; no fabricated user substitutes.
- **No authority changes:** No changes to `docs/PRODUCT_BRIEF.md`, `docs/PROPAGATION_CATALOG.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, `docs/PROVIDER_INTEGRATION.md`, accepted Family 01–07 documents, accepted `PD-PROV-003` package/report/matrix, accepted `PD-DISC-001` plan/report, `AGENTS.md` or `LICENSE`.

## 2. Task scope and acceptance-criteria traceability

### 2.1 Task scope coverage (`docs/PROJECT_BACKLOG.md` §G `PD-DISC-002`)

| Required scope / acceptance item | Where addressed in `docs/TECHNICAL_DISCOVERY.md` | Result |
| --- | --- | --- |
| Candidate data/provider/source approaches | §4.1–§4.4: NOAA SWPC/NCEI products; ITU-R recommendations/software; IRI-2026; GIRO/DIDBase; Copernicus DEM; USGS 3DEP; SRTM (partial); NCEP GFS/NOMADS; NWS API; ITU-R terrain/atmosphere refs; JPL Horizons/DE440-441; CelesTrak GP; Space-Track; IERS/USNO; IAU SOFA; OpenSky/ADS-B Exchange/FAA SWIM (aircraft gap); local station/site, local computation, IARU band plans, project/external education, saved analyses | Covered with explicit unverified gaps; no source selected/supported |
| Data/provider constraints and feasibility | §4 tables: access/auth, format, coverage, cadence/latency/history, accuracy, licensing/terms/attribution/caching/redistribution, limitations; §5.1–§5.6 cross-cutting offline/data-volume, provider contract, model/validation, terrain/weather, orbital/moving-object, station/privacy/licensing/platform constraints | Covered; no stack/architecture selected |
| Evaluation against Product Brief §12.3 criteria | §6 matrix: user value, semantics coverage, complex-path coverage, provider/source discovery, licensing, validation feasibility, uncertainty reduction, scope/education, overall status for MVP-A–D; explicit “no selection/no ranking” | Covered; user evidence marked unavailable; §12.3 prerequisites explicitly not satisfied |
| Risks and gaps | §5 risks; §7 `TD-G-01`–`TD-G-16` with evidence status and resolution route | Covered; 16 gaps open |
| Evidence/limitations and source/date traceability | §3 method/evidence standards; §4 access/verification and unverified flags; §10.1 public URLs/access dates/limits; §10.2 internal references; §6/§7/§8 limitations; Appendix A | Covered; dates 2026-12-29 (or marked 2026-12-22 Catalog-carried); retrieval failures/search-indexed limits recorded |
| No premature decisions / no unverified provider claims | Header/status, §1, §2.3, §3, §4 evidence-limit lead, §5, §6, §7, §8, Appendix A | Covered: no MVP/stack/architecture/library/provider/code selected; no provider supported; no fabricated data/citations/benchmarks/confidence |
| Markdown QA | 11 tables parsed with consistent column counts; 5 local links resolve; `git diff --check` clean; UTF-8 Markdown | Passed (see §4) |

### 2.2 Acceptance-criteria assessment

| Acceptance criterion (backlog) | Evidence / result |
| --- | --- |
| Required feasibility areas covered | All scope rows above map to document sections; domain tables cover ionosphere/HF/weather/geospatial/orbital/aircraft/station/education; cross-cutting §5 covers offline, provider integration, model/validation, terrain, orbital, privacy/licensing/platform; §6 covers all four candidates; §7 records gaps |
| Evidence/limitations traceable | Every public source cited in §4 has an official URL and access/verification date; 47 public reference IDs and 11 internal references recorded in §10; direct-fetch failures flagged (e.g., SRTM product page HTTP 503; IERS/USNO fetch limits; FAA pages HTTP 403; SOFA/ADS-B docs via search-indexed pages; ITU PDFs not fetched); unverified/not-found statements preserved |
| No stack/architecture/MVP finalized | No technology/library/framework/platform/architecture/API/protocol/schema/storage/dependency/provider selected or designed; no code; no MVP selected; §6 explicitly keeps all candidates open; §8 advisory only |
| Aligns with Product Brief criteria | §2.1 quotes §12.2 candidates and §12.3 criteria/prerequisites; §6 evaluates all against those criteria; §7/§8 map unresolved decisions/R&D; no criteria or labels altered |
| User-evidence honesty | §2.2/§6/§7/§8/Appendix record 0 participants and A2/A3/OD2/R6/R10 open; no user value claimed for any candidate; recommendation says if proceeding without user research, record/accept risk rather than fabricate validation |
| Source/date traceability and Markdown QA | See §4 below; no unsupported provider claims/statuses; baseline hashes unchanged |

## 3. Requirement traceability to authoritative inputs

### 3.1 Product Brief (Draft for Product Owner Approval)

| Requirement / boundary | Coverage in Technical Discovery | Status preserved |
| --- | --- | --- |
| §12.2 MVP candidates A–D and unknowns | §2.1 summarizes A–D; §6 evaluates each against §12.3 criteria | All remain open; no selection/ranking |
| §12.3 selection criteria and prerequisites (Catalog, user research, provider discovery, validation, architecture readiness) | §2.1, §6, §7, §8 | Prerequisites explicitly not satisfied; no MVP decision |
| §13 NFRs, performance/data-volume budgets `[Open]`, R9 | §5.1, §5.6, §7 TD-G-05/TD-G-13/TD-G-16 | No invented budgets/benchmarks; open preserved |
| §15 assumptions A2/A3, OD1/OD4/OD5/OD6/OD8/OD9/OD11/OD12/OD13/OD14, R3/R5/R7/R9/R10 | Header; §2.2–§2.3; §5; §7; §8 | All remain open/unvalidated; no silent resolution |
| §4.4 evidence-class/status separation and provider/education principles | §2.3, §4 evidence-class labels, §5.2–§5.6, §6 | Distinctions preserved; no evidence-class conflation; no provider support/selection |
| Full-domain/complex-path scope and regional honesty | §2.1, §4 (global/regional sources), §5.5, §6 | Complex paths/aircraft/EME/multi-segment represented conceptually; no scope narrowing |
| Open licensing (OD8/GPL-3.0) and legal review R7 | §5.6, §7 TD-G-03, §4 licence/terms columns | No legal conclusion/advice; all licence compatibility open |

### 3.2 Catalog v1.0, Scientific Evidence Framework v0.2 and Provider Integration Strategy v0.1

| Authority / rule | Coverage in Technical Discovery | Result |
| --- | --- | --- |
| Catalog six dimensions/IDs/linked entities/status vocabularies/source register/governance | §1, §2.3, §4 (source/classes), §5.3, §6, §7; references Catalog §12 values | No new IDs/source keys/classifications/statuses invented; Catalog source keys referenced where relevant; no Catalog change |
| Catalog capability/validation boundaries and `EVIDENCE-NOT-ASSESSED` | §5.3, §6, §7 TD-G-06/TD-G-08/TD-G-09 | No validation claim/result/capability assessment; capability cells remain `EVIDENCE-NOT-ASSESSED` in family docs |
| Provider Integration Status exact values/no `INTEGRATION-MULTIPLE`/separate attributes | §2.3, §5.2, §7 TD-G-14, §8 | No status assigned; no `INTEGRATION-MULTIPLE`; multiplicity/coverage not treated as validation; 0-provider baseline retained |
| Provider licensing/caching/offline/export/privacy/conformance boundaries (Provider Integration Strategy/PD-PROV-001) | §4 licensing/caching columns; §5.2, §5.6; §7 TD-G-02/TD-G-03/TD-G-12 | No silent fallback/mixing or provider support; DD-01–DD-21/PROV-G-01–15 preserved; no due diligence dossier |
| SEF v0.2 evidence/validation/uncertainty/comparison/claim governance | §5.3, §6, §7 TD-G-06, §8 | No validation claims/confidence/accuracy invented; evidence classes kept distinct; R5 open |
| Family 01–07 accepted boundaries/gaps | §7 cross-cutting gaps; §5.4–§5.6; §10.2 R-11 | No Family doc edits; gaps remain open; no capability/validation inference |

### 3.3 Accepted `PD-PROV-003` and `PD-DISC-001` constraints

| Constraint | Coverage | Result |
| --- | --- | --- |
| `PD-PROV-003` zero-candidate/provider-evidence baseline; no provider selected/supported; no legal/scientific validation | §2.3, §4 lead, §5.2, §7 TD-G-14 | Preserved; discovery lists candidate approaches only, not dossiers/statuses/support |
| `PD-DISC-001` 0 participants/sessions/data/findings; A2/A3 unvalidated; OD2/R6/R10 open; no fabricated substitutes | §2.2, §6, §7 TD-G-01, §8 | Preserved; all candidate user-value cells marked no evidence |
| Product Owner statement “no tengo forma de conseguir participantes reales” | §2.2, §8 | Recorded as explicit limitation; no recruitment or substitute evidence fabricated |

## 4. Verification and QA performed

- **Files inspected:** `docs/PRODUCT_BRIEF.md` (§12.2–§12.3, §13, §15); `docs/PROPAGATION_CATALOG.md` (v1.0 §9, §12, §13 and source-register metadata); `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; `docs/PROVIDER_INTEGRATION.md` v0.1 (current metadata-updated hash verified); `docs/drafts/PD-PROV-001_PROVIDER_INTEGRATION_DISCOVERY_AND_DUE_DILIGENCE_PLAN.md`; `docs/drafts/PD-PROV-003_PROVIDER_DUE_DILIGENCE_FINDINGS_MATRIX.md`; `docs/drafts/PD-DISC-001_USER_RESEARCH_PLAN_AND_PROTOCOL.md` and `..._FINDINGS_REPORT.md`; `docs/PROJECT_BACKLOG.md`; `docs/README.md`; `AGENTS.md`; accepted Family 01–07 documents (scope/status reference only).
- **Source verification:** Public official pages fetched/searched 2026-12-29 across the three research streams; some facts explicitly flagged as search-indexed or failed direct fetch (e.g., ITU full PDFs not fetched; SRTM product page HTTP 503; IERS/USNO direct fetch timeouts/empty; FAA HTTP 403; SOFA/ADS-B docs search-indexed). Catalog-carried URLs not re-fetched retain 2026-12-22 and are marked. No accounts/API calls/purchases were made; no provider terms were accepted or legally reviewed.
- **Vocabulary/boundary checks:** No `INTEGRATION-*` assignment, no `INTEGRATION-MULTIPLE`, no provider support/selection; no evidence-class conflation (observations vs model forecasts vs standards vs context); evidence-class labels per product/source stated; no new Catalog IDs/source keys, no `MOD`/`OBS`/`EVD` records, no validation claims, no fabricated confidence/cost/volume/accuracy figures.
- **User-evidence boundary checks:** `PD-DISC-001` 0 participants/data acknowledged in header/§2.2/§6/§7/§8; A2/A3 unvalidated; OD2/R6/R10 open; no user quotes/personas/data invented.
- **Open decisions preserved:** OD1/OD4/OD5/OD6/OD8/OD9/OD11/OD12/OD13/OD14 and R1–R10 remain open except where separately decided/recorded; Product Brief remains Draft for Product Owner Approval; no MVP selection.
- **Markdown QA:** 11 tables parsed with consistent column counts (0 malformed); 5 local relative links resolve to existing files; all §4 URLs appear in §10 source register; 93 external URL occurrences; no placeholder HTML comments remain; UTF-8; `git diff --check` clean (verified after README/backlog updates).
- **Protected-baseline checks:** Hashes recomputed after edits and compared with pre-task baseline: Product Brief `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8`; Catalog `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2`; SEF `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`; Provider Integration Strategy current metadata-updated `323f2a2cdc94b6830418f886367aaf752570579cfc430fa221038f58b0092ff8`; Family 01–07 final accepted/current hashes unchanged; accepted `PD-PROV-003` package/report/matrix hashes unchanged; `PD-DISC-001` plan/report hashes unchanged; `AGENTS.md`/`LICENSE` unchanged.
- **Bookkeeping:** `docs/README.md` updated to move `docs/TECHNICAL_DISCOVERY.md` from planned to existing draft and index `PD-DISC-002` deliverables/QA report; `docs/PROJECT_BACKLOG.md` updated (`PD-DISC-002` `BACKLOG` → `IN_PROGRESS` → `REVIEW`; event/status record, task index, immediate tasks, dependency notes, planning QA/history); no other task status changed; `PD-DISC-003`/`PD-DEV-001` remain `BACKLOG`, `PD-DEV-002` remains `DEFERRED`.

## 5. Limitations and unresolved items

- **No user evidence:** A2/A3/OD2/R6/R10 have no empirical validation; Product Owner reports no practical way to obtain real participants. Technical/provider feasibility cannot substitute for user value; MVP selection remains unsubstantiated on user criteria.
- **No provider due diligence / access tests:** No accounts, API calls, credentials, purchases, rate-limit tests, uptime/latency/coverage tests, or terms negotiations were performed; public page claims are not verified operationally. `PROV-G-01`–`PROV-G-15` and `TD-G-02`/`TD-G-04`/`TD-G-14` remain open.
- **No legal/licensing review:** GPL-3.0/OD8 compatibility, attribution/share-alike, caching/offline/export/redistribution, third-party model/data IP and privacy/credential obligations were not legally reviewed; notable licence-risk flags include ITU terms, IRI distribution wording, GIRO CC BY-NC-SA, Copernicus terms-route conflict, CelesTrak/Space-Track redistribution restrictions, aircraft community-network restrictions; `TD-G-03` remains open.
- **No scientific validation or benchmarks:** Model accuracy/scope, amateur suitability, independent validation evidence/metrics and validation feasibility are not assessed (`R5`/`TD-G-06`); no performance/data-volume measurements or prototypes exist (`R9`/`TD-G-05`/`TD-G-16`).
- **Source snapshot limitations:** Public pages/terms/APIs can change after 2026-12-29; some sources had retrieval failures or search-indexed-only facts; Catalog-carried URLs retain 2026-12-22; gaps `TD-G-15` and open source areas (OSM/land use, ERA5/CAMS, full SRTM terms, etc.) remain.
- **No independent review:** This is author QA/traceability, not independent review or Product Owner acceptance; backlog §D.6 does not mandate independent review for `PD-DISC-002` unless the Product Owner requests it. No MVP/architecture/provider decision is authorized by this task.

## 6. Files changed and handoff

- **Created deliverables:** `docs/TECHNICAL_DISCOVERY.md` (draft v0.1; SHA-256 `85ea9311f3ea8aff6cba97158c5d5914a346e6afb49d18a1e251ab065747bde7`); `docs/drafts/PD-DISC-002_TECHNICAL_DISCOVERY_QA_REPORT.md` (this report).
- **Updated indexes/bookkeeping:** `docs/README.md` (Technical Discovery moved from planned to existing draft; `PD-DISC-002` deliverables/QA rows added; source-of-truth status updated); `docs/PROJECT_BACKLOG.md` (`PD-DISC-002` status `BACKLOG` → `IN_PROGRESS` → `REVIEW`; authorization/execution/QA record; task index, immediate-task summary, dependency observation and planning-QA status updated; no other task status changed).
- **Unmodified authorities/frozen artifacts:** Product Brief, Catalog, SEF, Provider Integration Strategy (metadata-updated state preserved), accepted Family 01–07 documents, `PD-PROV-001` plan, `PD-PROV-002` QA report (historical), `PD-PROV-003` matrix/package/report, `PD-DISC-001` plan/report, `AGENTS.md`, `LICENSE`.
- **Status:** `PD-DISC-002` is `REVIEW`, not `ACCEPTED`; no commit/push performed (separate explicit Product Owner authorization required).
- **Next Product Owner decision:** review/accept the Technical Discovery draft and QA report (or request corrections); decide whether to authorize `PD-DISC-003` MVP candidate evaluation/recommendation, which depends on accepted `PD-DISC-002` plus `PD-DISC-001`/`PD-PROV-003` and remains `BACKLOG` pending explicit authorization; `PD-DEV-001` remains `BACKLOG`; `PD-DEV-002` remains `DEFERRED`.
