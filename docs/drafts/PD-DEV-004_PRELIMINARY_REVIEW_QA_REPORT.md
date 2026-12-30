# PD-DEV-004 — MVP-A HF Method/Source Preliminary Review QA and Traceability Report

> **Task:** `PD-DEV-004` — MVP-A HF method/source preliminary review and terms assessment  
> **Epic / Priority:** EPIC-05 — Application Development tasks | P2  
> **Status:** Execution completed 2026-12-29 — preliminary review report and QA/traceability report submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “continua” 2026-12-29 following acceptance of `PD-DEV-003` (MVP-A Functional Specification) and the readiness recommendation for a bounded MVP-A method/source and terms review.  
> **Dependencies:** `PD-DEV-003` `ACCEPTED` 2026-12-29; `PD-DISC-003` `ACCEPTED` 2026-12-29 plus MVP decision record; `PD-DISC-002` `ACCEPTED` 2026-12-29; `PD-PROV-002` `ACCEPTED` 2026-12-29. All satisfied.  
> **Deliverables:** (1) `docs/drafts/PD-DEV-004_MVP_A_HF_METHOD_SOURCE_PRELIMINARY_REVIEW.md`; (2) this QA/traceability report.  
> **Verification limitations:** Author-side synthesis of accepted repository evidence and author QA only; no new external pages/APIs/accounts, provider due diligence dossiers, terms acceptance, legal/licensing review, benchmarks, prototypes, implementation code, validation results or user research. No provider/method selected or supported; no architecture/stack/implementation authorized. No independent review performed; backlog §D.6 does not mandate independent review for this task unless Product Owner requests it.

## 1. Result

- **Preliminary review created:** `docs/drafts/PD-DEV-004_MVP_A_HF_METHOD_SOURCE_PRELIMINARY_REVIEW.md` — draft v0.1, SHA-256 `359e95b19fb81d51162891aec18f1446ecd612d732ea9db46403f18f081e68fe` (129 lines, 27,615 bytes, 7 Markdown tables).
- **Status:** Draft for review — submitted in `REVIEW`; not `ACCEPTED`; preliminary/advisory desk review only.
- **Scope delivered:** Four-role distinction (method/model vs provider vs input/context vs observation); candidate assessments for ITU-R P.533-14, IRI-2026, NOAA SWPC/NCEI, GIRO/Lowell DIDBase and unreviewed other methods; preliminary terms/access/licensing matrix; G3/G4/G5 condition tracker; proposed single-source/experimental disclosure wording; proposed basic coherence/reference-test directions; limitations/next steps/traceability.
- **Advisory result:** ITU-R P.533-14 is the clearest documented HF circuit-prediction method candidate to examine next for MVP-A; not selected, not licensed/cleared, not validated for amateur use; formal terms/input/licence review and basic test plan required before naming/implementing. IRI-2026 is a possible supporting ionospheric model only (not standalone circuit prediction; distribution terms unclear); SWPC/NCEI optional context/observation source; GIRO observation source is terms-constrained (CC BY-NC-SA/account) and should not be bundled without resolution; additional methods not reviewed.
- **No premature claims/decisions:** No provider/method selected, supported, integrated, ranked or assigned `INTEGRATION-*`; no provider dossier/due diligence completed (`PD-PROV-003` 0 candidate baseline and `PROV-G-01`–`PROV-G-15` remain); no legal/licensing advice/clearance; no validation/accuracy/confidence claim; no stack/architecture/code/implementation selected; `PD-DEV-002` remains `DEFERRED`.
- **No authority changes:** Product Brief, Catalog, Families 01–07, SEF v0.2, Provider Integration Strategy, Technical Discovery, MVP decision record, Functional Specification, PD-DEV-001 report/QA, prior reports and `LICENSE` unchanged by this task.

## 2. Scope and requirements traceability

| Required content / source | Coverage in preliminary review | Result |
| --- | --- | --- |
| Candidate HF method/source preliminary review | §3 candidate assessments (P.533-14, IRI-2026, SWPC/NCEI, GIRO, additional unreviewed); §2 role distinction | Covered; no provider/method selected; candidate advisory only |
| Preliminary terms/licence/access review | §4 matrix (ITU-R P.533, IRI, SWPC/NCEI, GIRO, user/local, test/reference) | Covered as preliminary summary of accepted Technical Discovery evidence; no legal advice/clearance; required reviews/alternatives flagged |
| Distinguish method/model, provider, input/context, observation | §2 four-role table + §3/§4 mapping | Covered; no equivalence assumed; single credible prediction source allowed under revised §12.3 |
| G3/G4/G5 decision-record conditions | §5 condition tracker (method/source, access/terms, single-source disclosure, observation/environment need, validation/basic tests, G5 architecture phase) | Covered; statuses/blockers/stages identified; no silent resolution |
| Single-source/experimental disclosure wording | §6 template + required Functional Spec behavior | Covered; placeholders and missing-data handling explicit; no fabricated confidence |
| Basic coherence/reference-test directions | §7 directions (geometry/time/unit consistency, sensitivity/smoke, reference-case, optional observation comparison) | Covered as proposal only; no tests executed/validation claimed |
| Limitations and next step | §1/§8 limits, authority boundaries, next advisory action | Covered; no implementation/architecture provider selection |

## 3. Evidence and authority traceability

| Input | Use | Boundary preserved |
| --- | --- | --- |
| `docs/TECHNICAL_DISCOVERY.md` accepted v0.1 (sources WS-01–WS-21, WS-23–WS-34 accessed 2026-12-29 in PD-DISC-002) | Candidate method/source/terms facts for ITU-R, IRI, SWPC/NCEI, GIRO, local content | No new external retrieval/claims/tests; source/date/limitation caveats retained; public-page discovery not due diligence |
| `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md` | MVP-A direction `GO WITH CONDITIONS`; G3/G4/G5 conditions; single-source allowance | No condition waived; no provider selected; no architecture/stack/implementation authorized |
| `docs/FUNCTIONAL_SPECIFICATION.md` accepted v0.1 | Prediction/provenance/experimental/single-source disclosure behavior and UI requirements; open decisions list | No contradiction; exact Functional Spec text unchanged |
| `docs/PROVIDER_INTEGRATION.md` + `PD-PROV-001`/`PD-PROV-003` | Provider contract/capability/terms/caching/privacy expectations; 0 candidates evaluated; DD-01–DD-21 future scope | No provider status assigned/dossier created; no provider support; `PROV-G-01`–`PROV-G-15` open |
| `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 | Evidence classes/validation/uncertainty boundaries | No validation claim/result; basic tests distinct from scientific validation; no fabricated confidence |
| Catalog v1.0/Families 01–07 | HF/ionospheric/space-weather concepts and source/role references | No Catalog IDs/status/source keys changed; no science claims invented |
| Product Brief §12.3/§15, AGENTS, backlog/README | Stage rules, MVP conditions, open decisions, documentation governance | No scope/taxonomy/open decision changed; task registration/bookkeeping only |

## 4. Verification and QA performed

- **Files inspected:** `docs/TECHNICAL_DISCOVERY.md` §4.1–§4.2/source register; `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`; `docs/FUNCTIONAL_SPECIFICATION.md`; `docs/PROVIDER_INTEGRATION.md`; `docs/drafts/PD-PROV-001_...PLAN.md`; `docs/drafts/PD-PROV-003_...MATRIX.md`; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; `docs/PROPAGATION_CATALOG.md`; accepted Family 01–07 scope; `docs/PRODUCT_BRIEF.md`; `docs/PROJECT_BACKLOG.md`; `docs/README.md`; `AGENTS.md`.
- **Boundary checks:** no code/files outside scope; no provider/method selected/supported/integrated; no provider status/dossier/`INTEGRATION-*` assignment; no stack/language/library/framework/platform/architecture/API/protocol/schema/persistence selection; no planned Architecture/ADRs/Roadmap/Development Backlog created; no Product Brief/Catalog/Family/SEF/Provider Strategy/decision record/Functional Spec/prior report edits; no new external source claims/tests/legal review.
- **Evidence/claim checks:** no validation results/accuracy metrics/confidence percentages/cost/performance claims; no invented reference values or test results; single-source/experimental disclosure template includes placeholders and missing-data handling; roles differentiated; alternatives for unclear permissions listed; preliminary terms summarized faithfully from accepted Technical Discovery with limitations explicit.
- **Markdown QA:** 7 tables parsed with consistent column counts (0 malformed); local relative links resolve; no placeholder HTML comments; UTF-8; `git diff --check` clean (verified after README/backlog bookkeeping).
- **Protected-baseline checks:** Product Brief, Catalog, Families 01–07, SEF, Provider Integration Strategy, Technical Discovery, MVP decision record, Functional Specification and accepted reports hashes unchanged by this task; `LICENSE` unchanged.
- **Bookkeeping:** `docs/README.md` indexes review/QA; `docs/PROJECT_BACKLOG.md` registers `PD-DEV-004` in `REVIEW`, event log, task index/summaries/history; task counts become 36 `ACCEPTED`, 1 `REVIEW`, 0 `BACKLOG`, 1 `DEFERRED`; no other task status change; `PD-DEV-002` remains `DEFERRED`.

## 5. Limitations and unresolved items

- **Preliminary desk synthesis only:** no new external retrieval/verification, API/account tests, provider due diligence dossiers, formal legal/licensing review, terms acceptance, benchmarks/prototypes or validation; full ITU-R P.533-14 PDF/software licences/input list and code distribution terms not yet reviewed.
- **Terms/licensing risks:** ITU terms restrict reuse/distribution/commercial use without permission; IRI distribution/sublicensing/upstream terms unclear; SWPC third-party/model IP/caching terms need verification; GIRO CC BY-NC-SA/account/share-alike constraints are high friction for GPL distribution; no permission assumed.
- **Scientific/technical gaps:** P.533-14 applicability/accuracy/uncertainty/amateur suitability and too-specific data/input needs not assessed; IRI not standalone circuit predictor; no observation/context source selected; no validation/test results; `R5`/`R8`/`R9` open; no benchmarks.
- **Open decisions preserved:** OD2/OD4–OD14, A2/A3, R3/R5/R7/R8/R9/R10 remain as recorded; architecture/ADR phase not authorized; implementation `PD-DEV-002` deferred.
- **No independent review:** author QA only; Product Owner acceptance pending; advice is advisory, not selection or legal clearance.

## 6. Files changed and handoff

- **Created deliverables:** `docs/drafts/PD-DEV-004_MVP_A_HF_METHOD_SOURCE_PRELIMINARY_REVIEW.md` (draft v0.1; SHA-256 `359e95b19fb81d51162891aec18f1446ecd612d732ea9db46403f18f081e68fe`); `docs/drafts/PD-DEV-004_PRELIMINARY_REVIEW_QA_REPORT.md` (this report).
- **Updated indexes/bookkeeping:** `docs/README.md` (PD-DEV-004 review/QA rows/overview); `docs/PROJECT_BACKLOG.md` (`PD-DEV-004` registered/submitted in `REVIEW`; event/task index/summaries/history; no other task status change; `PD-DEV-002` remains `DEFERRED`).
- **Unmodified authorities/artifacts:** Product Brief, Catalog, Families 01–07, SEF, Provider Integration Strategy, Technical Discovery, MVP decision record, Functional Specification, PD-DEV-001 acceptance artifacts, prior reports, `AGENTS.md`, `LICENSE`.
- **Status/handoff:** `PD-DEV-004` `REVIEW`, not accepted; no provider/method selected, no implementation/architecture/stack authorized. Next Product Owner decision: review/accept preliminary review or request corrections; if accepted, decide whether to authorize formal ITU-R P.533-14 method/terms/input/coherence-test review and/or architecture/ADR phase separately. No commit/push performed for this task.
