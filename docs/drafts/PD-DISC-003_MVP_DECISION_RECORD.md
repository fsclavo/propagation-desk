# PD-DISC-003 — MVP Decision Record (OD1)

> **Status:** Recorded Product Owner decision — 2026-12-29; task `PD-DISC-003` remains `ACCEPTED`; no MVP implementation authorized.  
> **Authority:** `docs/PRODUCT_BRIEF.md` §12.2–§12.3 (revised 2026-12-29), §15 OD1; Product Owner decision recorded from instruction “commitea, pushea y registra la decision” 2026-12-29 following the advisory recommendation of 2026-12-29.  
> **Reviewed report:** `docs/drafts/PD-DISC-003_MVP_CANDIDATE_EVALUATION_AND_RECOMMENDATION.md` v0.1, accepted 2026-12-29 (“aceptada PD-DISC-003”); reviewed draft baseline SHA-256 `7c767a7c6411c8d785238ab107b05edb30cc6a71674654ee1cbac7b4bb4f9539`; current metadata-updated accepted SHA-256 `5c13a31ced16f9a2881981af85e235360925dcd8f22a62395799563672d08371`.  
> **Boundaries:** This record selects an MVP direction only. It does not select a technology stack, library, framework, architecture, provider, API/protocol/schema, persistence or implementation; it does not modify Catalog, accepted family documents, Scientific Evidence Framework or Provider Integration Strategy; it is not scientific validation, provider due diligence, legal advice or public-release approval.

## 1. Decision

| Field | Recorded decision |
| --- | --- |
| **Decision date** | 2026-12-29 |
| **Decision-maker** | Product Owner |
| **Decision** | Select **MVP-A — HF Skywave Path Workbench** as the initial MVP direction |
| **Selection outcome** | **GO WITH CONDITIONS** under revised Product Brief §12.3 |
| **Scope reminder** | Product Brief §12.2: fixed terrestrial endpoints, HF bands, ionospheric skywave modes (single/multi-hop, NVIS, short/long path, greyline), space-weather context, prediction source(s), observations/comparison where feasible, minimal transparent detection and contextual education |
| **Explicitly not decided** | No stack, library, framework, architecture, provider, default provider set, API/protocol/schema, persistence/offline implementation or code; no implementation authority; `PD-DEV-001` remains `BACKLOG` pending separate Product Owner authorization |
| **Other candidates** | MVP-B, MVP-C and MVP-D remain possible future directions; not selected, not rejected, not ranked |

The decision follows the staged selection criteria in Product Brief §12.3 (MVP selection vs MVP build vs public release): selection requires proportionate minimums, not mature-product prerequisites. Conditions below must remain visible and be resolved or explicitly accepted at the stage indicated.

## 2. Conditions by gate

| Gate | Outcome | Conditions to track | Resolution stage |
| --- | --- | --- | --- |
| **G1 — Catalog availability** | **GO** (administrative note) | Catalog v1.0 and accepted Families 01–07 provide concepts relevant to HF skywave. Formal Product Owner acceptance of the Catalog baseline/Phase 2.3 closure is not separately recorded; resolve as a governance record unless a concrete conflict affects MVP-A. Do not modify Catalog criteria/IDs/source roles/statuses for this decision. | Governance record before/alongside build; no candidate conflict identified |
| **G2 — User need and segment definition** | **GO WITH CONDITIONS** | Record explicit target user/segment, problem/need, practical utility and unvalidated assumptions for MVP-A (HF operators are the Product Brief §2.1/§12.2 hypothesis; not empirically validated). The Product Owner records no practical participant channel; validate assumptions with radio-amateur feedback during MVP where feasible without fabricating evidence. A2, A3, OD2, R6 and R10 remain open assumptions/decisions; no formal participant count is required before selection. | Selection record → MVP learning/build; visible as risk/assumption |
| **G3 — Technical and provider discovery** | **GO WITH CONDITIONS** | Choose and document at least one technically credible HF prediction method/model or prediction source (candidate public documentation includes ITU-R P.533/P.1239, IRI-2026 and NOAA SWPC products; no provider/model is selected by this decision). Identify required input/context data (e.g., space-weather indices, user path/station inputs) and a plausible access path. Perform preliminary terms/licence review for the chosen source/model (e.g., ITU terms, IRI licence wording, GIRO NC/account/share-alike if considered, SWPC third-party/model-IP boundaries); single-source use is allowed with explicit user-facing disclosure of source/model/provider, date/time when available, application scope, limitations and absence of independent corroboration where applicable. Do not require multiple/independent providers, extra observation/environment sources when unnecessary, full provider integration, or exhaustive caching/redistribution/latency/SLA/stability diligence before selection; confirm actual permissions before integration/public release and never assume redistribution rights. | Selection/build: method/source and preliminary terms; integration: concrete use terms; public release: permissions for caching/storage/redistribution |
| **G4 — Scientific evidence and validation** | **GO WITH CONDITIONS** | Use a method with identifiable technical/scientific basis and documented scope, assumptions and known limitations; define basic coherence/reference-case tests during build. Until validated for the concrete use, present results as experimental estimates, not validated predictions; do not infer validation from an ITU recommendation, publication, provider or known model, and do not invent confidence percentages or accuracy metrics. Rigorous validation within defined scope may be a later activity or an MVP objective (R5/open matters remain). | Build: basic tests and experimental labeling; later/MVP validation scope definition |
| **G5 — Architectural readiness** | **GO WITH CONDITIONS** | Produce minimal architecture/decision notes for MVP-A without choosing the final stack/architecture prematurely: reasonable separation of models and providers, provenance of inputs/results, explicit inputs/outputs/limitations, ability to substitute/add sources/models, and a decision/technical-debt log. Do not require resolving the entire domain architecture, all complex paths/mechanisms or future scenarios before starting build. OD6/OD11/OD12 and related decisions remain open and must be addressed as needed at build/release. | Before/early build readiness note; evolve with product |

## 3. Risks, accepted limitations and unresolved items

- **Accepted at selection:** unvalidated user value/segment (`A2`/`A3`/`OD2`/`R6`/`R10`; `PD-DISC-001` 0 participants); single-source/partial functionality allowed with disclosure; incomplete validation plan (`R5`); no provider due diligence (`R3`/`PROV-G-01`–`PROV-G-15` still open); no architecture/stack decision (`OD5`/`OD6`/`OD8`/`OD11`/`OD12` open); no performance/data-volume benchmarks (`R9`); Catalog formal closure note.
- **Not waived:** scientific honesty and uncertainty limitations; source attribution/provenance; exact evidence-class separation; Catalog v1.0 criteria/source roles/status vocabularies; GPL-3.0/licence constraints; no fabricated data/citations/confidence; no provider support/integration without due diligence; no export/redistribution without permissions; no claim of scientific validation.
- **Real blocker note:** no blocker prevents selecting/starting MVP-A under revised §12.3. Licensing/terms or access failure for every plausible prediction method/source would trigger a later `HOLD`/re-scope before integration/public release. This record does not authorize bypassing unresolved restrictions.

## 4. Next tasks and authorization

- **Authorized by this record:** recording of the MVP-A direction and conditions; no implementation.
- **Not authorized yet:** `PD-DEV-001` remains `BACKLOG` pending separate Product Owner authorization; `PD-DEV-002` remains `DEFERRED`; provider integration, legal review, validation work and coding each require separate authorization.
- **Re-validation triggers:** Product Brief/scope change; new evidence on user value; source/model/terms change; failed coherence/validation test; architecture or licensing blocker; transition to build or public release.

## 5. Sign-off record

| Field | Record |
| --- | --- |
| **Product Owner decision** | `MVP-A — HF Skywave Path Workbench` — `GO WITH CONDITIONS` |
| **Decision recorded from** | Product Owner instruction “commitea, pushea y registra la decision” 2026-12-29, following the advisory recommendation “MVP-A GO WITH CONDITIONS” of 2026-12-29 |
| **Recorded by** | OpenCode authoring session, 2026-12-29 |
| **Task status impact** | None: `PD-DISC-003` remains `ACCEPTED`; `PD-DEV-001` remains `BACKLOG`; `PD-DEV-002` remains `DEFERRED` |

*End of PD-DISC-003 MVP Decision Record (OD1) — MVP-A selected as initial direction, GO WITH CONDITIONS, 2026-12-29.*
