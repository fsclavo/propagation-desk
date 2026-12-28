# Propagation Desk — Project Backlog

> **Status:** Authoritative project work-management source of truth (initial backlog).  
> **Date:** 2026-12-23  
> **Owner/authority:** Product Owner controls scope, priorities, authorization, acceptance and product decisions. OpenCode executes only explicitly authorized tasks and records results; it does not accept its own work.  
> **Relationship to other documents:** This backlog tracks *work*. It is not a product requirement specification, scientific definition, taxonomy, status evidence record or architecture document. Existing authoritative documents remain authoritative.

---

## A. Project overview

### A.1 Purpose

This backlog is the single persistent place to plan and track Propagation Desk project work: epics, tasks, statuses, priorities, dependencies, deliverables, acceptance criteria and execution governance. It supports rolling-wave planning: detailed tasks for the immediate next work, high-level tasks for later work that will be refined as dependencies and decisions become clear.

### A.2 Authority relationships

- **`docs/PRODUCT_BRIEF.md` (Product Brief, Draft for Product Owner Approval)** owns product vision, objectives, scope, target users, scenarios, principles, constraints, non-goals, MVP philosophy/candidates, non-functional requirements and product-level open decisions/research topics. This backlog must not invent, narrow or override product scope or product decisions.
- **`docs/PROPAGATION_CATALOG.md` (Propagation Catalog v1, canonical baseline v1.0)** owns the six approved taxonomy dimensions, stable concept identifiers (`CON-*`), linked entity definitions (`SIG`, `OBS`, `MOD`, `EVD`, `MET`), capability identifiers (`CAP-*`), relationships, path architecture model, status/evidence vocabularies, scientific uncertainties and source/version governance. This backlog must not change taxonomy, IDs, definitions, source roles, statuses or relationships except through a separately authorized task and the Catalog's governance (§13.1/§13.2).
- **Family Documents (`docs/catalog/01…07`)** own detailed per-family concept entries, applicability, evidence/capability assessment cells and educational content within the Catalog taxonomy/IDs/rules. The Family 01 final document v0.4 exists at `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (accepted by the Product Owner 2026-12-28 under `PD-F01-012`; open limitations G-01–G-13 remain). The Family 02 final document v0.2 exists at `docs/catalog/02-troposphere-and-atmosphere.md` (accepted by the Product Owner 2026-12-28 under `PD-F02-001`/`PD-F02-002`; F02-G-01–F02-G-14 remain open); Families 03–07 remain planned and not yet created. Creating or modifying family documents requires an explicitly authorized backlog task; this backlog does not itself start or approve them.
- **`docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (final accepted v0.2)** owns detailed evidence vocabulary, validation scope, method/data quality rules, uncertainty/confidence semantics, comparison criteria, citation/review policy, validation metric definitions, review workflow and claim-approval rules. The Catalog retains minimal `EVD`/status methodology; the framework is distinct from Catalog `MET` metric definitions. Framework v0.2 was accepted by the Product Owner on 2026-12-28 (R-01–R-04 applied; §14.1 vocabularies/decisions approved, including the non-inference condition); `PD-EVID-002`/`PD-EVID-003` are `ACCEPTED`. R2/R5/R8/open research topics remain open.
- **`docs/PROVIDER_INTEGRATION.md` (planned)** will own provider categories, contracts, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, health/error semantics, credential/privacy handling, conformance, evaluation and extension. Provider Integration Status remains distinct from provider multiplicity/coverage and runtime freshness; no provider is declared supported without due diligence.
- **Technical discovery, functional specification, architecture, ADRs, roadmap and implementation work** are future areas governed by the Product Brief and documentation index; no technology stack, architecture, MVP selection or application code is authorized by this backlog.
- **`docs/DEVELOPMENT_BACKLOG.md` (planned)** remains a future detailed implementation-work breakdown derived from approved specifications/architecture/roadmap, subordinate to and consistent with this project backlog; it must not compete with or replace this document as the project work-management source of truth.

### A.3 Backlog scope and anti-goals

- This backlog records work, not scientific conclusions or product requirements.
- Backlog tasks may **propose** changes, research, documents or decisions, but only explicitly authorized tasks are executed; only the Product Owner accepts deliverables.
- Planned documents remain planned/not existing until created, reviewed, accepted and indexed. No planned capability, provider, integration or document is represented as existing.

---

## B. Project baseline and repository state

### B.1 Baseline status

| Area / phase | Repository evidence | Status | Notes |
| --- | --- | --- | --- |
| **Phase 1 — Product Discovery** | `docs/PRODUCT_BRIEF.md`; historical `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`; root `README.md` | **Artifact completed; Product Owner approval pending** | Product Brief is explicitly **Draft for Product Owner Approval**; it is authoritative for product definition but not recorded as finally approved. Historical proposal remains unchanged historical material. |
| **Phase 2.1 — Taxonomy Discovery** | `docs/drafts/PHASE_2_1_TAXONOMY_DISCOVERY.md` | **Completed historical research** | Historical research record retained unchanged; not current catalog authority. |
| **Phase 2.2 / 2.2.1 — Final Taxonomy Reconciliation** | `docs/drafts/PHASE_2_2_1_FINAL_TAXONOMY_RECONCILIATION.md`; Catalog header | **Completed approved taxonomy basis (historical proposal retained)** | Catalog identifies this reconciliation as the approved taxonomy basis; historical drafts remain unchanged. |
| **Phase 2 — Canonical Propagation Catalog v1** | `docs/PROPAGATION_CATALOG.md` | **Existing canonical baseline (v1.0)** | Six dimensions; 139 unique `CON-*` IDs = 129 physical/domain concepts (Family 01 30; 02 24; 03 45; 04 8; 05 9; 06 13) + 7 `CON-PATH-*` classes + 2 cross-cutting properties + 1 application context; 94 unique §12 source keys; 115 rows with `direct`; 110 `Established` rows all with direct support; 15 `pending`/`research_pending` rows. Catalog is a conceptual/taxonomic baseline, not complete scientific validation. |
| **Phase 2.3 — Catalog remediation, independent audits and closure** | `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md`, `PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md`, `PHASE_2_3_6_REMEDIATION_REPORT.md`, `PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md`, Catalog change record | **Completed to accepted-with-minor-findings then cleanup** | Phase 2.3.5 audit identified MAJ-1–MAJ-3 and MIN-1–MIN-8; Phase 2.3.6 remediated; Phase 2.3.7 independent closure audit verdict **ACCEPTED WITH MINOR FINDINGS** (CLOSURE-MIN-1 P.1407-8 source-register wording, CLOSURE-MIN-2 change-control/versioning metadata, CLOSURE-MIN-3 historical report file-list wording); Phase 2.3.8 documentation cleanup closed those three minor items. No further independent re-audit after Phase 2.3.8 is recorded. Product Owner acceptance of the catalog/Phase 2.3 closure is not recorded as a separate sign-off. |
| **Family Documents (01–07)** | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; `docs/catalog/02-troposphere-and-atmosphere.md`; planned `docs/catalog/03…07` | **Family 01 final document v0.4 accepted by Product Owner 2026-12-28; `PD-F01-012` `ACCEPTED` (2026-12-28, with minor findings IR-01/IR-02 recorded); audit deliverable `PD-F01-011` `ACCEPTED` (v0.2 technical verdict remains `REQUIRES CORRECTIONS`); remediation `PD-F01-013` `ACCEPTED` (`APPROVED WITH MINOR FINDINGS`); Family 02 v0.2 final accepted by Product Owner 2026-12-28 following independent review of v0.1 and authorized editorial cleanup (`PD-F02-001` and `PD-F02-002` `ACCEPTED`; R-01/IN-02/IN-03 applied; open limitations F02-G-01–F02-G-14); Families 03–07 planned — not yet created** | `PD-F01-001`–`PD-F01-010` were accepted by the Product Owner on 2026-12-23; draft v0.2 remains the accepted author-QA review baseline. On 2026-12-28 the Product Owner accepted the `PD-F01-011` audit deliverable `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`; its technical verdict on Family 01 draft v0.2 remains **`REQUIRES CORRECTIONS`**. Process exception: the original designation named ChatGPT; the Product Owner ratifies Grok 4.7 as the independent technical reviewer for that cycle. `PD-F01-013` was accepted the same day on the independent review `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md`, verdict **`APPROVED WITH MINOR FINDINGS`**, with non-blocking editorial observations R-01 and R-02. On 2026-12-28 the Product Owner authorized `PD-F01-012`; execution applied R-01/R-02 in v0.4, recorded final Family 01 acceptance and approved the pilot template handoff (`docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`). Internal OpenCode independent review completed 2026-12-28 (`docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, verdict **`APPROVED WITH MINOR FINDINGS`**); the Product Owner accepted `PD-F01-012` on 2026-12-28 (“aceptada opcion A”) with minor findings IR-01/IR-02 recorded as non-blocking. On 2026-12-28 the Product Owner authorized Family 02 development (`PD-F02-001`, “vamos con 1 y 2, en ese orden”); execution created `docs/catalog/02-troposphere-and-atmosphere.md` draft v0.1 and `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`. On 2026-12-28 the Product Owner authorized `PD-F02-002`; frozen review package prepared and independent OpenCode review report delivered at `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` with verdict **`APPROVED WITH MINOR FINDINGS`** (minor non-blocking R-01; no Critical/Major; IN-01–IN-05 informational). On 2026-12-28 the Product Owner accepted option A (“aceptada opcion A, commitea y pushea”): Family 02 v0.1 and tasks `PD-F02-001`/`PD-F02-002` accepted with R-01 recorded non-blocking, not applied. On 2026-12-28 the Product Owner authorized the editorial cleanup step (“vamos con 1 y 2 por ahora”): Family 02 v0.2 applied R-01 (`realized_by`), IN-02 and IN-03 alignment; backlog IR-01 wording clarified. On 2026-12-28 the Product Owner accepted Family 02 v0.2 (“vamos con 1, aceptada Family 02 v0.2”): v0.2 final accepted (SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`). Acceptance is not scientific validation or capability assessment; G-01–G-13 and F02-G-01–F02-G-14 remain open. Families 03–07 documents remain absent; no placeholders exist. |
| **Scientific Evidence Framework** | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; discovery outline `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md`; review report `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | **Framework final v0.2 accepted by Product Owner 2026-12-28 (`PD-EVID-002`/`PD-EVID-003` `ACCEPTED`); §14.1 vocabularies/decisions approved; discovery outline `PD-EVID-001` `ACCEPTED` (2026-12-28); R-01–R-04 applied in v0.2** | Detailed validation/evidence governance delegated here by Catalog/Product Brief; Product Owner approved the `PD-EVID-001` outline/gap analysis/drafting plan on 2026-12-28; `PD-EVID-002` drafted `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.1 and v0.2; final v0.2 SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`; `PD-EVID-003` independent review report delivered 2026-12-28 (SHA-256 `90b1f1becc72af9fed66c52e8217621a1e587597b5e3cf85841744b62684b37e`), verdict `APPROVED WITH MINOR FINDINGS`; Product Owner accepted framework v0.2 and approved §14.1 items 1–6 on 2026-12-28 (including explicit non-inference condition); R2/R5/R8/OD7 tracking and open research remain as recorded; acceptance is not scientific validation. |
| **Provider Integration Strategy** | `docs/PROVIDER_INTEGRATION.md` | **Planned — not yet created** | Provider categories, lifecycle, licensing, caching, evaluation and extension; due diligence required before provider claims. |
| **Technical Discovery, Functional Specification, Architecture/ADRs, Roadmap, Development Backlog** | Planned locations in `docs/README.md` | **Planned — not yet created** | No application code, stack, architecture or MVP selected. |
| **Project Backlog** | `docs/PROJECT_BACKLOG.md` (this document) | **Existing — project work-management source of truth** | Authoritative for task IDs, statuses, priorities, dependencies, acceptance criteria and execution governance. |

### B.2 Current accepted decisions and constraints

- Six approved conceptual dimensions, linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`), `CAP-*` capability identifiers, typed relationships, path architecture model, five provenance value-origin classes, independent status vocabularies and Provider Integration Status terminology are established in the Catalog/Product Brief.
- No MVP is selected; candidates MVP-A–MVP-D remain open in Product Brief §12.2; selection requires the criteria and process in §12.3.
- Provider independence, provenance preservation, evidence-class separation, full-domain conceptual scope, complex-path first-class treatment, education as a core capability and GPL-3.0 licensing are confirmed product principles.
- Assumptions A2/A3 remain unvalidated; license exact wording (`only` vs `or-later`, OD8) remains open; other OD1–OD14 and R1–R10 remain tracked in Product Brief §15.
- Full-text source verification limitations from Phase 2.3.5–2.3.8 remain explicit in the Catalog; this backlog does not convert partial source access into validation.
- **Operating model decision (2026-12-28):** OpenCode is the primary environment for authoring, QA and independent review of project deliverables, as defined in `AGENTS.md` (“Authoring, QA and independent review”) and §D.6 below. ChatGPT is an optional external reviewer only when the Product Owner expressly requests a second external opinion, critical audit or transversal evaluation; no future task depends on ChatGPT as mandatory reviewer unless the Product Owner expressly designates it. Historical ChatGPT and Grok designations from the Family 01 cycle remain unchanged as historical exceptions and do not establish the default for future work.

### B.3 Discrepancies noted during repository inspection

- `docs/README.md` previously listed Phase 2.3.5/2.3.6 records but did not yet index the existing `docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` or mention Phase 2.3.8 cleanup in the Phase 2.3.2 report row. This backlog initialization updates the documentation index to add this backlog and reconcile those existing-file entries; no authoritative content is changed by that index update.
- `docs/README.md` retains a planned `docs/DEVELOPMENT_BACKLOG.md`; it is explicitly treated as a future subordinate implementation-work breakdown, not a competing project tracker. This relationship is recorded in §A.2 and requires Product Owner confirmation if a different interpretation is intended.
- Product Brief remains a Draft for Product Owner Approval; Catalog is the existing canonical baseline v1.0. No contradictory current six-dimension/planned-catalog/provider-availability terminology was found in current documentation.

### B.4 Execution and status record

| Date | Event / authorization | Tasks affected | Status transition | Evidence / notes |
| --- | --- | --- | --- | --- |
| 2026-12-23 | Product Owner instruction to push and start the immediate Family 01 pilot tasks following the backlog recommendation | `PD-F01-001` | `READY` → `IN_PROGRESS` → `REVIEW` | Execution output: `docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md`. Product Owner review/acceptance not yet recorded; OpenCode does not accept the task. |
| 2026-12-23 | Same Product Owner authorization | `PD-F01-002` | `READY` → `IN_PROGRESS` → `REVIEW` | Execution output: `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`. Product Owner review/acceptance initially not recorded; OpenCode does not accept the task. |
| 2026-12-23 | Product Owner instruction “aceptados, avancemos” accepting both gate deliverables and authorizing progression to the dependent Family 01 concept work packages | `PD-F01-001`, `PD-F01-002` | `REVIEW` → `ACCEPTED` | Product Owner acceptance recorded 2026-12-23 for `docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md` and `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`. |
| 2026-12-23 | Same Product Owner instruction “aceptados, avancemos” authorizing the next Family 01 work packages | `PD-F01-003`, `PD-F01-004`, `PD-F01-005`, `PD-F01-006`, `PD-F01-007` | `BACKLOG` → `IN_PROGRESS` | Authorized concept sets from §E.1; working outputs pending. No change to taxonomy/IDs/source roles/statuses; no Family Document creation authorized by this step. |
| 2026-12-23 | Five authorized Family 01 concept work packages completed execution and submitted working drafts for review | `PD-F01-003`–`PD-F01-007` | `IN_PROGRESS` → `REVIEW` | Working outputs: `docs/drafts/PD-F01-003_FAMILY01_WP01_GEOMETRY_BASELINE.md`; `docs/drafts/PD-F01-004_FAMILY01_WP02_GUIDED_WAVES_MECHANISMS.md`; `docs/drafts/PD-F01-005_FAMILY01_WP03_GROUND_TERRAIN_VEGETATION.md`; `docs/drafts/PD-F01-006_FAMILY01_WP04_BUILT_ENVIRONMENT_SHIELDING.md`; `docs/drafts/PD-F01-007_FAMILY01_WP05_SEA_SURFACE_COUPLING.md`. All 30 Family 01 IDs covered exactly once across WPs; no taxonomy/status/source change; awaiting Product Owner review/acceptance. |
| 2026-12-23 | Product Owner instruction “adelante” accepting the five WP deliverables and authorizing integration | `PD-F01-003`–`PD-F01-007` | `REVIEW` → `ACCEPTED` | Product Owner acceptance recorded 2026-12-23 for the five WP outputs in `docs/drafts/`. |
| 2026-12-23 | Same Product Owner instruction “adelante” authorizing `PD-F01-008` and commit/push of accumulated results | `PD-F01-008` | `BACKLOG` → `IN_PROGRESS` → `REVIEW` | Integration output: `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md`; all 30 IDs validated; gaps G-01–G-13 recorded; awaiting Product Owner review/acceptance. No Family Document created. |
| 2026-12-23 | Product Owner instruction “adelante” accepting the integration output and authorizing the full Family 01 draft | `PD-F01-008` | `REVIEW` → `ACCEPTED` | Product Owner acceptance recorded 2026-12-23 for `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md`. |
| 2026-12-23 | Same Product Owner instruction “adelante” authorizing `PD-F01-009` | `PD-F01-009` | `BACKLOG` → `IN_PROGRESS` → `REVIEW` | Created `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (draft v0.1, 30/30 concepts) and `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md`; gaps G-01–G-13 remain explicit; no Catalog/taxonomy/status/source change; awaiting Product Owner review/acceptance. |
| 2026-12-23 | Product Owner instruction “commitea, pushea y continua” accepting the Family 01 draft and authorizing author QA | `PD-F01-009` | `REVIEW` → `ACCEPTED` | Product Owner acceptance recorded 2026-12-23 for `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (draft v0.1) and `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md`. |
| 2026-12-23 | Same Product Owner instruction “commitea, pushea y continua” authorizing `PD-F01-010` | `PD-F01-010` | `BACKLOG` → `IN_PROGRESS` | Author QA/internal consistency review authorized; read-only subagent audits launched; report and authorized corrections pending. No Catalog/taxonomy/source changes authorized. |
| 2026-12-23 | Author QA completed with corrections (QA-01–QA-09) and report submitted for review | `PD-F01-010` | `IN_PROGRESS` → `REVIEW` | Corrected Family 01 draft v0.2 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`) and report `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`; 30/30 consistency checks pass; gaps G-01–G-13 remain open; awaiting Product Owner review/acceptance. |
| 2026-12-23 | Product Owner acceptance “aceptados” | `PD-F01-010` | `REVIEW` → `ACCEPTED` | Accepted author QA report (`docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`) and Family 01 draft v0.2 as review baseline. Final Family Document acceptance remains `PD-F01-012` after independent review `PD-F01-011`; gaps G-01–G-13 and open decisions remain open. |
| 2026-12-23 | Product Owner explicit authorization of independent review; designated independent reviewer **ChatGPT**, external to OpenCode authoring/QA | `PD-F01-011` | `BACKLOG` → `IN_PROGRESS` | Review package prepared/delivered to designated reviewer: Family 01 draft v0.2 frozen (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; SHA-256 `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`), full task definition/acceptance criteria, `PD-F01-010` author QA report, additional-source/reference notes and current G-01–G-13/open-decision state. OpenCode must not execute/self-certify; draft not modified during review; `PD-F01-012` not started; no commits/pushes. Review and acceptance reserved to reviewer/Product Owner. |
| 2026-12-23 | Independent review report delivered by reviewer session (`docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`; report reviewer/session line Grok 4.7, non-author session; F-14 reviewer-identity confirmation remains for Product Owner) | `PD-F01-011` | `IN_PROGRESS` → `REVIEW` | Verdict **`REQUIRES CORRECTIONS`**: Critical none; Major F-01–F-03 (ground wave/direct component, P.684-8 waveguide vs wave-hop applicability, P.2108-2 clutter model ranges); Minor F-04–F-11 (obstacle gain, site shielding, free-space, P.833-10, P.531-16, antenna-medium coupling, P.368 bound, wording); informational F-12–F-14. Task not accepted; Product Owner review/acceptance of review report and reviewer-identity confirmation pending. Draft v0.2 remains unchanged/not accepted. |
| 2026-12-23 | Product Owner instruction to register a new Family 01 remediation task from `PD-F01-011` findings | `PD-F01-013` | — → `BACKLOG` | Created new remediation task using next available `PD-F01` ID; depends on `PD-F01-011` result `REQUIRES CORRECTIONS` and audit report; priority P1; status `BACKLOG`, not authorized/started. `PD-F01-012` updated to depend on remediation and new independent review. `PD-F01-011` retained in `REVIEW`, not `ACCEPTED`. |
| 2026-12-23 | Product Owner explicit exclusive authorization of `PD-F01-013`; baseline package verified before edits | `PD-F01-013` | `BACKLOG` → `IN_PROGRESS` | Verified draft v0.2 SHA-256 `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`, QA report `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc`, review report present (verdict `REQUIRES CORRECTIONS`) and integration matrix; discrepancies D-01–D-05 recorded in `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md` before remediation edits (including F-12 frozen status lag and F-14 reviewer-identity note left for Product Owner). Remediation exclusive; no Catalog/Product Brief edits; no self-acceptance; `PD-F01-012` not started. |

| 2026-12-23 | Authorized remediation execution completed; remediation package submitted for review | `PD-F01-013` | `IN_PROGRESS` → `REVIEW` | Revised Family 01 draft v0.3 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3`); remediation register `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md`; QA report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md`; execution report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md`; SHA-256 record `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md`; frozen review package `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md`. F-01–F-11 corrected; F-12–F-14 dispositioned (F-14 remains Product Owner process question); 26 official ITU-R PDFs retrieved with targeted clause inspection; 30/30 IDs/names/roles/statuses/source strings and 240/240 capability cells `EVIDENCE-NOT-ASSESSED` verified; G-01–G-13 remain open; baseline v0.2 preserved. Task submitted in `REVIEW`, not accepted; new independent review (not author) and Product Owner decision required; `PD-F01-012` not started; no commit/push. |
| 2026-12-28 | Product Owner acceptance of the independent-review audit deliverable; process exception on reviewer identity (F-14) | `PD-F01-011` | `REVIEW` → `ACCEPTED` | Accepted the audit deliverable `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`. The technical verdict on Family 01 draft v0.2 remains **`REQUIRES CORRECTIONS`** and is not changed by this administrative acceptance. Process exception: the backlog originally designated ChatGPT; the Product Owner ratifies Grok 4.7 as the independent technical reviewer for this cycle. This acceptance is not acceptance of Family 01 v0.2 or of the final Family Document. |
| 2026-12-28 | Product Owner acceptance of the Family 01 remediation deliverable, based on the independent review by ChatGPT | `PD-F01-013` | `REVIEW` → `ACCEPTED` | Independent review report `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` (2026-12-28; reviewer ChatGPT, not the remediation author) verdict **`APPROVED WITH MINOR FINDINGS`**, for the remediation response, not final Family Document acceptance. Non-blocking editorial observations: **R-01** — replace “B9 states no propagation mechanism” with “B9 does not specify a propagation mechanism”; **R-02** — replace the heading “Full-text remediation verification record” with “Targeted source-clause verification record” and align the G-13 reference so it describes targeted clause review, not exhaustive full-text review. These observations do not block acceptance of the remediation deliverable and are carried into `PD-F01-012` for later consideration. Accepting `PD-F01-013` is not formal acceptance of the final Family 01 document. |
| 2026-12-28 | Dependencies of `PD-F01-012` satisfied; Product Owner backlog update prepares the task for scheduling | `PD-F01-012` | `BACKLOG` → `READY` | Dependencies `PD-F01-011` (audit deliverable accepted; v0.2 verdict `REQUIRES CORRECTIONS` unchanged) and `PD-F01-013` (accepted after independent review verdict `APPROVED WITH MINOR FINDINGS`) are satisfied. Status is `READY`, not `IN_PROGRESS`. Execution has not started and still requires explicit Product Owner authorization. R-01 and R-02 are non-blocking editorial observations to be considered within `PD-F01-012` where compatible with its current definition. Final Family 01 acceptance is not recorded and remains a Product Owner decision. |
| 2026-12-28 | Product Owner instruction “commitea y pushea, autorizada PD-F01-012”; baseline v0.3 hash re-verified from committed state | `PD-F01-012` | `READY` → `IN_PROGRESS` | Authorized execution of Family 01 acceptance/template handoff following the proposed plan: apply R-01/R-02 editorial cleanup, record final Family 01 acceptance, update README/backlog and prepare pilot template handoff. |
| 2026-12-28 | `PD-F01-012` execution completed; deliverable submitted for Product Owner acceptance | `PD-F01-012` | `IN_PROGRESS` → `REVIEW` | Family 01 v0.4 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; SHA-256 `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`) applies R-01/R-02; Product Owner accepted final Family 01 Document v0.4 and approved pilot template handoff notes in `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; README and backlog updated; G-01–G-13 remain open; no Catalog/Product Brief/taxonomy/status/source changes. Task deliverable awaits Product Owner acceptance; Families 02–07 and EPIC-02 remain `BACKLOG`. |
| 2026-12-28 | Product Owner explicit decision adopting the OpenCode-default independent-review operating model and authorizing the governance update | Governance update implementation (cross-cutting; no PD task ID assigned) | `—` → `REVIEW` | Updated `AGENTS.md`, `docs/PROJECT_BACKLOG.md` and `docs/README.md`; created `docs/INDEPENDENT_REVIEW_TEMPLATE.md`; generalized `.opencode/agents/propagation-reviewer.md` for reuse (prepared for Git tracking); recorded applicability/state rules in §D.6 and the internal review requirement/report path for `PD-F01-012`. Implementation task submitted in `REVIEW`, not `ACCEPTED`; Product Owner acceptance pending. No existing task statuses changed; no acceptance of any task or document; no Family 01/Catalog/Product Brief/historical report modifications; no commit or push. Historical ChatGPT/Grok designations remain unchanged. |
| 2026-12-28 | Product Owner explicit acceptance of the governance-update implementation task (“1) Aceptada”) | Governance update implementation (cross-cutting; no PD task ID assigned) | `REVIEW` → `ACCEPTED` | Product Owner accepted the governance-update implementation; the governance workflow in `AGENTS.md`, backlog §D.6, `docs/README.md`, `docs/INDEPENDENT_REVIEW_TEMPLATE.md` and `.opencode/agents/propagation-reviewer.md` is adopted and accepted. No existing task statuses changed; `PD-F01-012` remains `REVIEW`. |
| 2026-12-28 | Product Owner authorized preparation of the frozen internal review package for `PD-F01-012` (“2) Autorizado”) | `PD-F01-012` review step | `REVIEW` unchanged | Prepared `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` with frozen manifest/SHA-256, scope focused on integrity and traceability, verification limits and self-contained second-session prompt; report output path `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; review not executed; no Family 01/Catalog/Product Brief/historical report changes; no task status changed. |
| 2026-12-28 | Independent OpenCode review report delivered in a separate session (`propagation-reviewer` agent; reviewer model Grok 4.7, session `ses_d42024569ffd0o62mwEgc8hV8l`; not the author) | `PD-F01-012` review step | `REVIEW` unchanged | Report `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `b23d647ed75f6b3b958f42d3523f2629510a79bc63fb744d17fe9e48da82b6de`); verdict **`APPROVED WITH MINOR FINDINGS`**; minor findings **IR-01** (backlog §K `PD-F01-013` bullet says R-01/R-02 “not executed” without clarifying “not executed in PD-F01-013”; non-blocking bookkeeping) and **IR-02** (Family 01 Appendix A heading still says “this draft”; optional later editorial cleanup); no Critical/Major findings; history/gaps/hashes verified; report not Product Owner acceptance. `PD-F01-012` remains `REVIEW` pending explicit Product Owner decision; IR-01/IR-02 recorded, not applied. |
| 2026-12-28 | Product Owner explicit acceptance of `PD-F01-012` (“aceptada opcion A”) with minor findings IR-01/IR-02 recorded as non-blocking observations | `PD-F01-012` | `REVIEW` → `ACCEPTED` | Product Owner accepted `PD-F01-012` following the independent OpenCode review verdict `APPROVED WITH MINOR FINDINGS`. IR-01 and IR-02 remain recorded as non-blocking minor observations, not applied here (IR-02 would require a separately authorized Family 01 editorial version increment); no Family 01/Catalog/Product Brief changes; no commit/push performed as part of this acceptance update. `PD-F01-012` is `ACCEPTED`; Families 02–07 and EPIC-02 tasks remain `BACKLOG` pending explicit authorization. |
| 2026-12-28 | Product Owner instruction “vamos con 1 y 2, en ese orden”: commit/push acceptance records, then authorize Family 02 development (`PD-F02-001`) and subsequent EPIC-02 discovery (`PD-EVID-001`) | `PD-F02-001` | `BACKLOG` → `IN_PROGRESS` | Authorization to execute Family 02 document development after Family 01 handoff; `PD-F02-001` dependencies satisfied (`PD-F01-012` accepted). |
| 2026-12-28 | `PD-F02-001` execution completed; Family 02 draft v0.1 submitted for review | `PD-F02-001` | `IN_PROGRESS` → `REVIEW` | Created `docs/catalog/02-troposphere-and-atmosphere.md` v0.1 (24/24 concepts, 20 source keys, 192 `EVIDENCE-NOT-ASSESSED` capability cells, F02-G-01–F02-G-14) and `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`; SHA-256 of draft `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109`; README/backlog updated; no Catalog/Product Brief/Family 01 changes; independent review `PD-F02-002` not started; Product Owner acceptance pending. |
| 2026-12-28 | `PD-EVID-001` EPIC-02 discovery executed under Product Owner instruction “vamos con 1 y 2, en ese orden” | `PD-EVID-001` | `BACKLOG` → `IN_PROGRESS` → `REVIEW` | Created `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` (discovery/outline/gap analysis EVID-G-01–EVID-G-13/drafting plan); SHA-256 `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6`; no `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` created; no Catalog/Product Brief changes; README/backlog updated; `PD-EVID-002` remains `BACKLOG` pending Product Owner approval of outline/drafting authorization; task submitted in `REVIEW`. |
| 2026-12-28 | Product Owner approval of the `PD-EVID-001` outline (“1) aprobado”) | `PD-EVID-001` | `REVIEW` → `ACCEPTED` | Product Owner approved the `PD-EVID-001` discovery outline/gap analysis/drafting plan (SHA-256 `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6`) and accepted the task. `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` remains planned/not created; `PD-EVID-002` remains `BACKLOG` pending explicit Product Owner authorization for drafting. |
| 2026-12-28 | Product Owner authorization “2) autorizado” for preparation of the frozen Family 02 review package and independent review `PD-F02-002` | `PD-F02-002` | `BACKLOG` → `IN_PROGRESS` | Prepared `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md` (frozen manifest/SHA-256, scope/checklist, verification limits, report expectations and self-contained second-session prompt); authorized report path `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; independent reviewer session not yet executed; `PD-F02-001` remains `REVIEW` pending review/Product Owner acceptance. |
| 2026-12-28 | Independent OpenCode review report delivered in a separate session (`propagation-reviewer` agent; reviewer model Grok 4.7, session `ses_d41e4d529ffdsDcIb6sPqmiqyk`; not the author) | `PD-F02-002` | `IN_PROGRESS` → `REVIEW` | Report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `bdcfd67e8f5f3c31bc4b0148db01c510a8275763b406a91a000a030400d0dcf7`); verdict **`APPROVED WITH MINOR FINDINGS`**; minor finding **R-01** (`CON-TROPOSPHERIC-LAYER-REFLECTION` education note uses `realizes_by` instead of `realized_by`; editorial, non-blocking, not applied; correction requires authorized version increment); no Critical/Major; informational IN-01–IN-05 recorded; all 8 frozen hashes matched; 24/24 concepts, 20 source keys, 192 capability cells, 14 gaps verified; report not Product Owner acceptance. `PD-F02-001`/`PD-F02-002` remain `REVIEW` pending explicit Product Owner decision; findings recorded, not applied. |
| 2026-12-28 | Product Owner acceptance of option A (“aceptada opcion A, commitea y pushea”): Family 02 v0.1 accepted with R-01 recorded non-blocking; commit/push authorized | `PD-F02-001`, `PD-F02-002` | `REVIEW` → `ACCEPTED` (both) | Product Owner accepted Family 02 v0.1 and the independent review outcome: `PD-F02-001` and `PD-F02-002` `ACCEPTED`. R-01 remains recorded as a non-blocking minor observation, not applied; any editorial cleanup requires a separately authorized version increment (v0.2). Frozen Family 02 v0.1 bytes unchanged (SHA-256 `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109`); no Catalog/Product Brief/Family 01 changes; report not itself Product Owner acceptance. |
| 2026-12-28 | Product Owner authorization “autorizado PD-EVID-002” | `PD-EVID-002` | `BACKLOG` → `IN_PROGRESS` → `REVIEW` | Created `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1 (SHA-256 `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b`) and `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`; proposed vocabularies/rules marked [Proposed]; no EVD/MOD/SIG/OBS/MET instances created; no Catalog/Product Brief changes; README/backlog updated; submitted in `REVIEW`; independent review `PD-EVID-003` not started; Product Owner acceptance pending. |
| 2026-12-28 | Product Owner authorization “vamos con 1 y 2 por ahora”: commit/push `PD-EVID-002` draft, then Family 02 editorial cleanup and backlog IR-01 | `PD-F02-001` (document v0.2 editorial revision; task stays `ACCEPTED`); backlog IR-01 | Family 02 v0.2 submitted for Product Owner acceptance; backlog IR-01 fixed | Updated `docs/catalog/02-troposphere-and-atmosphere.md` to v0.2 (submission SHA-256 `fa331418169cef2dcef5c6b1f85380faca8c913214e224cd2f52719b3fa490a0`): applied R-01 (`realizes_by`→`realized_by` in `CON-TROPOSPHERIC-LAYER-REFLECTION` education note), IN-02 P.617-6 wording alignment, IN-03 P.840-9 model-range clarification; updated front matter/review metadata/§11 status; no IDs/roles/statuses/source strings/capability cells/gap statuses changed; no Catalog/Product Brief/Family 01 changes. Clarified backlog §L `PD-F01-013` bullet that R-01/R-02 were not executed in `PD-F01-013` but applied in v0.4 under `PD-F01-012` (IR-01). Family 02 v0.2 pending Product Owner acceptance at submission; Family 01 IR-02 not applied. |
| 2026-12-28 | Product Owner acceptance of Family 02 v0.2 (“vamos con 1, aceptada Family 02 v0.2”) | `PD-F02-001` document v0.2 (tasks `PD-F02-001`/`PD-F02-002` remain `ACCEPTED`) | Family 02 v0.2 `ACCEPTED`; no task status transition | Product Owner accepted Family 02 v0.2 after authorized editorial cleanup (R-01/IN-02/IN-03) and recorded acceptance metadata; final document SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`; no Catalog/Product Brief/Family 01 changes; F02-G-01–F02-G-14 remain open; Family 01 IR-02 remains recorded, not applied. |
| 2026-12-28 | Product Owner instruction “adelante” authorizing commit/push of Family 02 v0.2 acceptance and progress on `PD-EVID-003` package preparation/independent review | `PD-EVID-003` | `BACKLOG` → `IN_PROGRESS` | Prepared `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md` (SHA-256 `f65f5d626713a5a768b90e6db0edd645eb2226ca7c4f5fe74a385e46d94830b0`) with frozen manifest/SHA-256 for framework v0.1, execution report, approved outline, Product Brief, Catalog, Family 01 v0.4, Family 02 v0.2 and review template; scope/checklist; verification limits; self-contained second-session prompt; report path `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; reviewer session/report not yet executed; `PD-EVID-002` remains `REVIEW`. |
| 2026-12-28 | Independent OpenCode review report delivered in a separate session (`propagation-reviewer` agent; reviewer model Grok 4.7, session `ses_d41908cb5ffdPo15Qn4QNcdl9r`; not the author) | `PD-EVID-003` | `IN_PROGRESS` → `REVIEW` | Report `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `90b1f1becc72af9fed66c52e8217621a1e587597b5e3cf85841744b62684b37e`); verdict **`APPROVED WITH MINOR FINDINGS`**; findings R-01 (path-architecture wording list vs Catalog `CON-PATH-*` classes), R-02 (status separation/EV vs `EVIDENCE-*` non-inference mapping condition), R-03 ("unavailable" wording vs `EVIDENCE-NOT-ASSESSED`), R-04 Appendix C stale Family 02 v0.1/Phase 2.3.8 references; all Minor; no Critical/Major; IN-01–IN-05 informational; all 8 manifest hashes matched; report not Product Owner acceptance. `PD-EVID-002`/`PD-EVID-003` remain `REVIEW` pending explicit Product Owner decisions; findings recorded, not applied. |
| 2026-12-28 | Product Owner instruction “autorizo una v0.2 que los aplique” (apply R-01–R-04 editorial clarifications to framework draft) | `PD-EVID-002`/`PD-EVID-003` remain `REVIEW`; framework v0.2 editorial revision prepared | No task status transition; framework v0.2 editorial revision submitted for Product Owner decision | Updated `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` to v0.2 (SHA-256 `5ba01fccb27143dcd6b22a029925120619ac19da3f65f4b0e47362f59968a501` at submission): R-01 Catalog §6 `CON-PATH-*` separation/example wording in §3.2; R-02 status non-inference rule in §11/§14.1; R-03 availability vs `EVIDENCE-NOT-ASSESSED` clarification in §6; R-04 reference corrections in Appendix C + Appendix D revision history; no validation results/instances/Catalog/Product Brief changes; Product Owner decisions on framework acceptance and §14.1 vocabularies pending at submission. |
| 2026-12-28 | Product Owner decision “1) aceptado 2) aprobados 3) commitea y pushea”: accept framework v0.2; approve §14.1 proposals/vocabularies; commit/push | `PD-EVID-002`, `PD-EVID-003` | `REVIEW` → `ACCEPTED` (both) | Product Owner accepted Scientific Evidence Framework v0.2 (final SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`) and approved §14.1 decisions 1–6: VERIFY-*/EV-0–EV-4/CLAIM-* vocabularies with explicit non-inference condition (no knowledge-status change; no EV→EVIDENCE-* implication; mapping undecided); EVD operational representation within Catalog fields/Family 07 coordination; framework-owned validation metric register/protocol approval; claim-specific review/revalidation date or event trigger (no fixed default period); category-5 reports supporting-only with bias disclosure; framework amendment independent-review/Product Owner approval process. `PD-EVID-002` and `PD-EVID-003` `ACCEPTED`; R2/R5/R8/OD7 tracking and open research remain; no Catalog/Product Brief/Family 01/02 changes; acceptance is not scientific validation. |

No status transitions outside those listed above occurred. The Family 01 final document v0.4 is at `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (accepted by Product Owner 2026-12-28 under `PD-F01-012`; v0.2/v0.3 history retained in version/change records and accepted outputs); `PD-F01-001`–`PD-F01-013` are `ACCEPTED` as task deliverables; the `PD-F01-011` technical verdict on v0.2 remains `REQUIRES CORRECTIONS`; `PD-F01-013` independent-review verdict is `APPROVED WITH MINOR FINDINGS`; `PD-F01-012` is `ACCEPTED`; Family 02 v0.1 was accepted with R-01 recorded non-blocking and Family 02 v0.2 is accepted as final Family 02 document (SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`) with `PD-F02-001`/`PD-F02-002` `ACCEPTED`; `PD-EVID-001` discovery outline is `ACCEPTED`; Scientific Evidence Framework final v0.2 is `ACCEPTED` at `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`) with `PD-EVID-002`/`PD-EVID-003` `ACCEPTED`; R2/R5/R8/OD7 tracking and open research remain; Families 03–07 documents are not created. The governance-update implementation task is `ACCEPTED` by the Product Owner (2026-12-28).

---

## C. Epics

| Epic | Objective | Scope | Key dependencies | Completion outcome |
| --- | --- | --- | --- | --- |
| **EPIC-01 — Propagation Family Documents** | Produce and independently review the seven planned `docs/catalog/` family documents within the canonical Catalog taxonomy/IDs, starting with the Family 01 pilot. | Per-family detailed concept entries, applicability/applicability matrices, source references/limitations, capability/evidence statuses, education notes and review; Family 01 pilot establishes reusable conventions. | Catalog v1.0; Product Owner authorization; Family 01 pilot/template acceptance for later families; coordination with EPIC-02 for evidence governance; Family 07 coordination with EPIC-02. | Seven family documents drafted, independently reviewed and accepted by Product Owner; all assigned canonical concepts covered without contradiction; limitations/open questions visible; documentation index updated. |
| **EPIC-02 — Scientific Evidence Framework** | Establish the authoritative planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` for evidence vocabulary, validation scope, method/data quality, uncertainty/confidence, comparison criteria, citation/review policy, validation metric definitions and claim-approval governance. | Framework discovery/outline, drafting, independent review and Product Owner acceptance; coordination with Catalog minimal methodology and Family Documents. | Catalog v1.0; Family 01 pilot learnings/template; Product Owner authorization; Product Brief §4.4/§8/§15; no invention of validation results. | Accepted Scientific Evidence Framework indexed; Catalog/Family Documents align without duplicating or contradicting its governance; validation claims remain scoped and honestly limited. |
| **EPIC-03 — Provider Integration** | Establish the planned Provider Integration Strategy and due-diligence baseline before any provider claim or integration work. | Provider categories, contracts/lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, health/error semantics, credential/privacy, conformance, evaluation, extension model and candidate/provider due diligence. | Product Brief provider principles/R3/R7; Catalog linked entities/status vocabularies; Product Owner authorization; no provider selected without due diligence. | Accepted `docs/PROVIDER_INTEGRATION.md` and traceable due-diligence records; no provider declared supported without verified access/licensing/coverage; integration status remains independent of multiplicity/coverage/runtime state. |
| **EPIC-04 — Product and Technical Discovery** | Gather user, technical and provider feasibility evidence and evaluate MVP candidates without prematurely selecting a stack, architecture or MVP. | User research, technical/provider feasibility discovery, MVP candidate evaluation against Product Brief criteria; feeds Product Owner MVP decision. | Product Brief §12/§15; Catalog baseline; EPIC-03 provider discovery; Product Owner authorization and decisions. | Evidence-backed discovery findings and MVP recommendation recorded for Product Owner decision; no unapproved MVP/stack/architecture selection. |
| **EPIC-05 — Application Development** | Prepare and, only after explicit authorization and decisions, deliver implementation increments. | Future functional specification/architecture/ADR readiness planning and authorized implementation slices; no code/stack/architecture decision until authorized. | EPIC-01/02/03/04 outcomes; Product Owner MVP selection/approvals; future Functional Spec/Architecture/ADRs/Roadmap; explicit authorization. | Authorized implementation increments delivered with tests, docs, provenance/limitations, accessibility/evidence gates and Product Owner acceptance; no scope beyond approved decisions. |

---

## D. Task model, statuses, priorities and governance

### D.1 Task model

- **Stable task IDs:** `PD-F01-###` … `PD-F07-###` for Family Documents; `PD-EVID-###` for EPIC-02; `PD-PROV-###` for EPIC-03; `PD-DISC-###` for EPIC-04; `PD-DEV-###` for EPIC-05. IDs are never reused or renumbered; changes preserve historical traceability.
- **Each task records:** ID; Title; Epic; Status; Priority; Objective; Context and relevant references; Dependencies; Scope; Explicit out-of-scope items; Deliverables; Acceptance criteria; Verification/QA expectations; Human decision or approval requirements (if any).
- **Rolling-wave rule:** Detailed tasks are defined for immediate next work; later tasks remain high-level and are refined when prerequisites/decisions are clear. Do not invent scientific content, implementation details or product decisions merely to fill a task.

### D.2 Task statuses (exact vocabulary)

| Status | Meaning |
| --- | --- |
| `BACKLOG` | Identified but not ready; may have unfinished prerequisites or needs refinement/authorization. |
| `READY` | Sufficiently defined and authorized for scheduling; execution still requires explicit Product Owner authorization per §D.4. |
| `IN_PROGRESS` | Currently being executed under explicit authorization. |
| `REVIEW` | Execution completed, deliverable awaiting independent review and/or Product Owner decision; OpenCode may move a task here after execution. Within `REVIEW`, §D.6 distinguishes: (1) deliverable completed by author, (2) independent review performed and documented, (3) explicit Product Owner decision. |
| `ACCEPTED` | Reviewed and approved by the Product Owner. Only the Product Owner may mark a task `ACCEPTED`; OpenCode never self-accepts. |
| `BLOCKED` | Execution cannot proceed due to an unresolved dependency or issue; blocker must be stated and tracked. |
| `DEFERRED` | Deliberately postponed by Product Owner/backlog decision. |

### D.3 Priority model (exact vocabulary)

- `P0` — critical blocker.
- `P1` — next priority.
- `P2` — planned.
- `P3` — future or optional.

Priority does **not** override dependencies, authority hierarchy, evidence constraints or Product Owner authorization/acceptance. A P0 item is still not executable without Product Owner authorization; a P1 item waiting on a dependency remains not ready.

### D.4 Execution governance

1. OpenCode executes only the task explicitly authorized by the Product Owner.
2. A task's scope and acceptance criteria are its execution contract.
3. No unapproved scope expansion.
4. Newly discovered work is proposed as a backlog item, not automatically executed.
5. Product, taxonomy and scientific decisions must not be invented.
6. Any blocking uncertainty must be reported transparently.
7. Existing authoritative documents must be respected.
8. Changes outside the authorized task must be avoided.
9. No commits or pushes without explicit authorization.
10. Execution reports must identify modified files, tests/QA, results, limitations and remaining work.
11. Tasks remain in `REVIEW` until explicitly accepted by the Product Owner.
12. Backlog changes must preserve stable task IDs and historical traceability (append/status history rather than silently erasing prior decisions).

### D.5 Backlog maintenance

- Update task status/priority/dependencies and record Product Owner authorization/acceptance decisions in this file; do not create a competing tracker or status document.
- When a task is refined, preserve its ID and record changed scope/acceptance criteria and rationale; if a task is split, retain the parent ID and assign new unique child IDs with explicit mapping.
- Only Product Owner approval advances a task to `ACCEPTED` or authorizes `IN_PROGRESS` execution.

### D.6 Independent review workflow (OpenCode default)

**Governance decision (2026-12-28):** OpenCode is the primary environment for authoring, QA and independent review. ChatGPT is an optional external reviewer only when the Product Owner expressly requests a second external opinion, critical audit or transversal evaluation; no future task depends on ChatGPT as mandatory reviewer unless the Product Owner expressly designates it. The detailed operative rules are owned by `AGENTS.md` (“Authoring, QA and independent review”); the package, prompt and report format are owned by `docs/INDEPENDENT_REVIEW_TEMPLATE.md`. This backlog section records applicability, traceability and state-transition rules without duplicating the operative detail.

**Applicability:**

- All future tasks that require independent review.
- Review tasks for Families 02–07 (`PD-F02-002`, `PD-F03-002`, `PD-F04-002`, `PD-F05-002`, `PD-F06-002`, `PD-F07-002`).
- `PD-EVID-003` and `PD-PROV-003`.
- Any other deliverable that requires independent review.
- Unless the Product Owner expressly designates an external reviewer in the task, the default reviewer is an independent OpenCode session using the frozen package and self-contained prompt prepared by the author agent.

**States within `REVIEW` (required sequence):**

1. **Deliverable completed by author:** author execution and author-side QA/structural validation completed; task enters/submits in `REVIEW`.
2. **Independent review performed and documented:** separate OpenCode reviewer session examines the frozen, SHA-256-manifested package (or, where OpenCode Desktop cannot coordinate a second session automatically, the Product Owner runs the prepared self-contained prompt in a second session); reviewer report is written only to the task-authorized path under `docs/drafts/` and uses verdicts `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` (never `ACCEPTED`). Reviewer findings are recorded, and corrections require separate Product Owner authorization and version traceability.
3. **Explicit Product Owner decision:** the Product Owner decides acceptance, conditions or remediation. Only the Product Owner may move a task to `ACCEPTED`; reviewer verdicts and OpenCode reports are not Product Owner acceptance.

A subagent or self-review inside the authoring session does not count as independent review unless effective session/context separation exists and is documented. The author agent must not substitute self-certification for the missing review. Historical ChatGPT/Grok designations and acceptances in `PD-F01-011`, `PD-F01-012` and `PD-F01-013` remain unchanged as exceptions of that cycle and are not the default mechanism for future work.

**Task-specific note — `PD-F01-012`:** `ACCEPTED` by the Product Owner on 2026-12-28 (“aceptada opcion A”) following independent OpenCode review verdict `APPROVED WITH MINOR FINDINGS` (report `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; minor non-blocking IR-01/IR-02 recorded, not applied; no Critical/Major). The review was limited to integrity and traceability and is not a new scientific acceptance of Family 01. The frozen review package is at `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` (2026-12-28). The review report is not Product Owner acceptance.

**Governance-update implementation status:** the implementation task for this governance update was submitted in `REVIEW` and **ACCEPTED by the Product Owner on 2026-12-28** (see §B.4).

---

## E. Initial backlog — EPIC-01 Propagation Family Documents

### E.1 Family 01 pilot: canonical concept coverage

Family 01 owns the 30 canonical concepts in Catalog §10.2. The five primary research/drafting work packages below partition all 30 IDs exactly once; cross-cutting tasks (PD-F01-001/002/008–013) do not re-assign concept ownership.

| Work package task | Canonical concept IDs (exact) | Count |
| --- | --- | --- |
| `PD-F01-003` — WP-01 Geometry and propagation baseline | `CON-FREE-SPACE`, `CON-LINE-OF-SIGHT`, `CON-FRESNEL-ZONE`, `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE`, `CON-EFFECTIVE-EARTH-RADIUS` | 6 |
| `PD-F01-004` — WP-02 Terrestrial guided waves and fundamental mechanisms | `CON-GROUND-WAVE`, `CON-SURFACE-WAVE`, `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION` | 9 |
| `PD-F01-005` — WP-03 Ground, terrain, near-ground and vegetation | `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-NEAR-GROUND-PROPAGATION`, `CON-VEGETATION`, `CON-VEGETATION-ATTENUATION` | 6 |
| `PD-F01-006` — WP-04 Built environment, shielding and obstacles | `CON-BUILT-ENVIRONMENT`, `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN` | 5 |
| `PD-F01-007` — WP-05 Sea surface, coupling and beam effects | `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-BEAM-SPREADING`, `CON-ANTENNA-MEDIUM-COUPLING` | 4 |
| **Total** | All Family 01 canonical concepts | **30** |

### E.2 Family 01 tasks

#### PD-F01-001 — Family 01 scope, ID/source verification and research-planning gate

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Verify the complete Family 01 baseline (30 canonical IDs, names, roles, knowledge/source statuses, source-key assignments, pending/provisional gaps) against the current Catalog; produce a research/source-gap plan for authorized Family 01 drafting.
- **Context and references:** `docs/PROPAGATION_CATALOG.md` §10.2 Family 01 (30 concepts), §10.4 template, §11, §12 source register, §13.2–§13.4; `docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` and Phase 2.3.8 cleanup notes for verification limitations; Product Brief §4.3/§4.4.
- **Dependencies:** None.
- **Scope:** Read-only verification of Family 01 IDs/sources/statuses; identify gaps, pending rows, source-access/verification limitations and research questions; propose research sequencing within Family 01.
- **Out of scope:** Drafting Family 01 content; creating or editing `docs/catalog/` files; changing IDs, taxonomy, definitions, source roles, statuses or relationships; introducing new sources/citations as confirmed without verification; other families.
- **Deliverables:** Family 01 verification/research-gap checklist (attached to execution report; no authoritative catalog change); explicit list of unresolved gaps and source-access limitations.
- **Acceptance criteria:** All 30 Family 01 IDs checked exactly; source keys/roles/statuses recorded against Catalog; any discrepancy identified with exact reference; research plan and gaps transparent; no files outside authorized scope modified.
- **Verification/QA:** Cross-check count and IDs against Catalog §10.2; confirm no changes to stable IDs/roles/statuses; cite source limitations explicitly; verify Markdown if any report file is authorized.
- **Human decision/approval:** Product Owner authorization to execute; Product Owner decides any proposed taxonomy/source/status correction as a separate backlog task.
- **Execution output:** `docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).

#### PD-F01-002 — Family 01 document skeleton, entry template and evidence/applicability conventions

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Produce a reviewable Family 01 document skeleton and per-concept entry template that applies Catalog §10.4 and §13.4, distinguishes physical/typical/amateur/model applicability, preserves source-role/status honesty and provides reusable pilot conventions for later families.
- **Context and references:** Catalog §2.3, §10.1–§10.4, §13.2–§13.4; Product Brief §4.3/§4.4; Phase 2.3.7 audit closure limitations; planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (not yet created; no duplication of its detailed validation governance).
- **Dependencies:** None.
- **Scope:** Template/skeleton structure, field definitions, source-role and uncertainty conventions, four-way applicability separation, education-section outline, review/QA checklist for Family 01. No scientific concept content.
- **Out of scope:** Creating the Family 01 document or any Family Document; drafting definitions/applicability facts/citations; selecting new sources; changing Catalog rules/taxonomy/IDs; creating Scientific Evidence Framework or implementation artifacts.
- **Deliverables:** Reviewable skeleton/template proposal and Family 01 QA checklist (in authorized task output; no unapproved placeholder catalog document).
- **Acceptance criteria:** Template covers every required concept-entry field, preserves Established/pending/provisional distinctions and source limitations, explicitly separates physical/typical/amateur/model applicability, and does not invent content; Product Owner reviews conventions before Family 01 drafting.
- **Verification/QA:** Cross-check template fields against Catalog §10.4/§13.4; ensure no taxonomy/ID/source-role changes; verify Markdown structure.
- **Human decision/approval:** Product Owner approves template conventions/skeleton and authorizes next Family 01 tasks; no Family Document file is created by this task.
- **Execution output:** `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).

#### PD-F01-003 — WP-01 research and draft: geometry and propagation baseline

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Research and draft Family 01 entries for `CON-FREE-SPACE`, `CON-LINE-OF-SIGHT`, `CON-FRESNEL-ZONE`, `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE`, `CON-EFFECTIVE-EARTH-RADIUS` (6 concepts).
- **Context and references:** Catalog §10.2 Family 01 rows; §2.3 disambiguation; §10.4 template; §12 source register; Phase 2.3.7/2.3.8 source/verification limitations.
- **Dependencies:** `PD-F01-001`, `PD-F01-002`.
- **Scope:** Structured research notes and draft concept entries for the six assigned IDs, including definitions within existing Catalog scope, relationships, applicability, source references/limitations, education outline and open questions.
- **Out of scope:** Other 24 Family 01 concepts; new taxonomy/IDs/relationships; changing established roles/statuses; unsupported source claims or invented validation; creating other family docs.
- **Deliverables:** Draft entries for the six IDs and supporting source/applicability notes in the authorized Family 01 working deliverable.
- **Acceptance criteria:** All six IDs covered exactly once; source keys/roles/statuses consistent with Catalog; applicability four-way separation; limitations/pending statuses honest; no unsupported scientific claims; internal links/IDs valid.
- **Verification/QA:** ID coverage check against §E.1; source-key resolution; terminology/relationship check; Markdown QA; explicit residual gaps.
- **Human decision/approval:** Product Owner authorizes execution and reviews; any proposed definition/status/source change must be raised as separate backlog item, not silently implemented.
- **Execution output:** `docs/drafts/PD-F01-003_FAMILY01_WP01_GEOMETRY_BASELINE.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-004 — WP-02 research and draft: guided waves and fundamental mechanisms

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Research and draft Family 01 entries for `CON-GROUND-WAVE`, `CON-SURFACE-WAVE`, `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION` (9 concepts).
- **Context and references:** Catalog §10.2 Family 01 rows and §2.3 distinctions; §10.4 template; §12 source register; §11 uncertainties; Phase 2.3.7/2.3.8 limitations.
- **Dependencies:** `PD-F01-001`, `PD-F01-002`.
- **Scope:** Structured research notes and draft entries for the nine assigned IDs, preserving boundary distinctions (e.g., ground/surface wave, reflection/diffraction/scattering/absorption) and source limits.
- **Out of scope:** Other 21 Family 01 concepts; taxonomy/ID/definition reclassification; unsupported new citations/validation; implementation or education product design.
- **Deliverables:** Draft entries for the nine IDs and supporting notes.
- **Acceptance criteria:** All nine IDs covered exactly once; canonical distinctions preserved; source roles/statuses honest; four-way applicability; gaps/limitations visible; valid Markdown/IDs.
- **Verification/QA:** ID/source/role checks; cross-reference check against disambiguation §2.3; no links outside registry without flag.
- **Human decision/approval:** Product Owner authorization/review; any taxonomy/definition/status change proposed as separate backlog item.
- **Execution output:** `docs/drafts/PD-F01-004_FAMILY01_WP02_GUIDED_WAVES_MECHANISMS.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-005 — WP-03 research and draft: ground, terrain, near-ground and vegetation

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Research and draft Family 01 entries for `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-NEAR-GROUND-PROPAGATION`, `CON-VEGETATION`, `CON-VEGETATION-ATTENUATION` (6 concepts).
- **Context and references:** Catalog §10.2 Family 01 rows (including `CON-TERRAIN` topographic-data scope and `CON-NEAR-GROUND-PROPAGATION` research-pending status); §10.4; §12; §11.
- **Dependencies:** `PD-F01-001`, `PD-F01-002`.
- **Scope:** Structured research notes and draft entries for six assigned IDs, explicitly preserving model/context vs direct support, pending gaps and regional/site limitations.
- **Out of scope:** Other 24 concepts; new source claims without verification; changing statuses/taxonomy; implementation/UI.
- **Deliverables:** Draft entries for six IDs and supporting source/applicability notes.
- **Acceptance criteria:** Six IDs covered exactly once; pending/provisional distinctions preserved; no unsupported topographic/vegetation claims; limitations/gaps visible; valid Markdown/IDs.
- **Verification/QA:** ID/source/status checks; explicit verification of source limitations; cross-reference QA.
- **Human decision/approval:** Product Owner authorization/review; no taxonomy/status change without separate decision.
- **Execution output:** `docs/drafts/PD-F01-005_FAMILY01_WP03_GROUND_TERRAIN_VEGETATION.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-006 — WP-04 research and draft: built environment, shielding and obstacles

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Research and draft Family 01 entries for `CON-BUILT-ENVIRONMENT`, `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN` (5 concepts).
- **Context and references:** Catalog §10.2 Family 01 rows; §10.4; §12 source register; §10.1/§13.2 source-type rules; §11.
- **Dependencies:** `PD-F01-001`, `PD-F01-002`.
- **Scope:** Structured research notes and draft entries for five IDs; distinguish built/urban/clutter material and site-specific geometry claims; preserve statistical/model limitations.
- **Out of scope:** Other 25 concepts; inventing field data/site measurements; new citations without verification; taxonomy/ID changes.
- **Deliverables:** Draft entries for five IDs and supporting notes.
- **Acceptance criteria:** Five IDs covered exactly once; definitions/source scopes accurate; site/statistical limitations explicit; no unsupported validation; valid Markdown/IDs.
- **Verification/QA:** Source-key/role/status checks; applicability distinction checks; links/Markdown QA.
- **Human decision/approval:** Product Owner authorization/review; changes requiring taxonomy/source governance via separate backlog item.
- **Execution output:** `docs/drafts/PD-F01-006_FAMILY01_WP04_BUILT_ENVIRONMENT_SHIELDING.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-007 — WP-05 research and draft: sea surface, coupling and beam effects

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Research and draft Family 01 entries for `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-BEAM-SPREADING`, `CON-ANTENNA-MEDIUM-COUPLING` (4 concepts).
- **Context and references:** Catalog §10.2 Family 01 rows (including P.2146-0 scope-limited sea-surface status); §10.4; §12; §11.
- **Dependencies:** `PD-F01-001`, `PD-F01-002`.
- **Scope:** Structured research notes and draft entries for four IDs; preserve sea-surface model scope and channel/medium boundary distinctions.
- **Out of scope:** Other 26 concepts; overgeneralizing P.2146-0 scope; new source/citation invention; taxonomy/role/status changes.
- **Deliverables:** Draft entries for four IDs and supporting notes.
- **Acceptance criteria:** Four IDs covered exactly once; P.2146-0/model limits and antenna-medium vs path-effect distinction accurate; gaps visible; valid Markdown/IDs.
- **Verification/QA:** Coverage/source/status check; model-scope verification; Markdown QA.
- **Human decision/approval:** Product Owner authorization/review; taxonomy/status changes require separate decision.
- **Execution output:** `docs/drafts/PD-F01-007_FAMILY01_WP05_SEA_SURFACE_COUPLING.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-008 — Integrate Family 01 evidence/applicability matrix and cross-reference QA

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Consolidate the five WP outputs into one coherent Family 01 evidence/applicability/reference matrix and identify cross-concept inconsistencies before full drafting.
- **Context and references:** Outputs of `PD-F01-003`–`PD-F01-007`; Catalog §10.2 Family 01, §10.4, §12, §13.2–§13.4.
- **Dependencies:** `PD-F01-003`, `PD-F01-004`, `PD-F01-005`, `PD-F01-006`, `PD-F01-007`.
- **Scope:** Integration matrix, gap register, cross-reference consistency check, remediation list for drafting; no new research topic expansion.
- **Out of scope:** Rewriting concept definitions beyond authorized correction; new scientific research outside assigned WPs; changing IDs/roles/statuses; other families.
- **Deliverables:** Consolidated Family 01 matrix/gap register and integration QA report.
- **Acceptance criteria:** All 30 IDs present once; matrix columns complete; contradictions/undefined source keys flagged; known limitations/open questions consolidated; no unapproved changes.
- **Verification/QA:** Automated/manual 30-ID coverage check; link/key validation; cross-WP terminology check.
- **Human decision/approval:** Product Owner authorizes execution and reviews integration output; any unresolved gap proposed as task/decision.
- **Execution output:** `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-009 — Assemble complete Family 01 draft document

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Draft the complete planned Family 01 document at `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` using the approved template and integrated WP outputs.
- **Context and references:** Catalog §13.3 Family 01 scope, §10.2 Family 01 (30 IDs), §10.4, §13.4; Phase 2.3.7/2.3.8 limitations; approved template from `PD-F01-002`; integrated matrix from `PD-F01-008`.
- **Dependencies:** `PD-F01-008`.
- **Scope:** Create the one authorized Family 01 document with entries for all 30 concepts, references, applicability, capability/evidence statuses, educational notes and open questions; update only authorized docs.
- **Out of scope:** Creating other family documents; changing Catalog taxonomy/IDs/definitions; inventing validation/results; implementation or product specification; necessarily changing Product Brief/catalog.
- **Deliverables:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` draft and execution report with traceability to the 30 IDs/matrix.
- **Acceptance criteria:** All 30 canonical IDs covered exactly once; no contradictions with Catalog; template fields complete; source/status limitations honest; EVIDENCE-NOT-ASSESSED preserved; links/tables valid; no out-of-scope changes.
- **Verification/QA:** Full ID/coverage audit; link/table/Markdown QA; source-key/status consistency; diff review confirms only authorized files changed.
- **Human decision/approval:** Product Owner authorization required before creating the document; Product Owner owns acceptance (task moves to REVIEW after execution).
- **Execution output:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (draft v0.1) and `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md` (completed 2026-12-23; accepted by Product Owner 2026-12-23).
#### PD-F01-010 — Family 01 author QA and internal consistency review

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Perform author-side QA of the Family 01 draft against Catalog IDs, evidence/source rules, template, applicability separation and Markdown/accessibility conventions; fix authorized defects and record residuals.
- **Context and references:** Draft from `PD-F01-009`; Catalog §10.1–§10.4, §13.2–§13.4; Phase 2.3.7 closure QA checklist.
- **Dependencies:** `PD-F01-009`.
- **Scope:** QA checklist, defect log, authorized corrections within Family 01 draft; no independent-review verdict or taxonomy changes.
- **Out of scope:** Independent review/acceptance; changing Catalog/Product Brief/source register; adding unverified claims; other families.
- **Deliverables:** QA report/checklist with pass/fail evidence and corrected draft (if defects found).
- **Acceptance criteria:** All checklist items pass or documented residual accepted for independent review; no unresolved ID/source/template inconsistency; no unauthorized files changed.
- **Verification/QA:** ID coverage, source/key/role/status consistency, links/tables, terminology, required sections; reproducible checks recorded.
- **Human decision/approval:** Product Owner authorization/review; residual defects proposed/tracked rather than hidden.
- **Execution output:** `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` (completed 2026-12-23; Family 01 draft corrected to v0.2; accepted by Product Owner 2026-12-23; v0.2 accepted as author-QA review baseline).
#### PD-F01-011 — Independent review of Family 01 document

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Conduct an independent review (reviewer not author) of the Family 01 draft against Catalog authority, source traceability, scope/applicability, education and governance; report findings by severity.
- **Context and references:** Family 01 draft and QA report; Catalog; Product Brief; Phase 2.3.7/2.3.8 source-verification limitations; template from `PD-F01-002`.
- **Dependencies:** `PD-F01-010`.
- **Scope:** Independent read-only review and review report; no authoring/remediation of draft by reviewer.
- **Out of scope:** Modifying source documents or Catalog; authoring content; accepting the document (Product Owner only); changing taxonomy.
- **Deliverables:** Independent review report with Critical/Major/Minor findings, evidence, limitations and acceptance recommendation.
- **Acceptance criteria:** All 30 IDs checked; Catalog consistency/source traceability verified; findings prioritized/evidence-based; unresolved source-access limitations separated from defects; reviewer independence recorded.
- **Verification/QA:** Coverage/ID/source/link/table checks; traceability spot checks; report completeness.
- **Human decision/approval:** Product Owner commissions/reviews independent review; Product Owner decides resolution/acceptance of findings.
- **Execution output:** `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` (completed 2026-12-23; technical verdict on Family 01 draft v0.2 remains **`REQUIRES CORRECTIONS`** — Major F-01–F-03, Minor F-04–F-11, informational F-12–F-14). Product Owner accepted this audit deliverable on 2026-12-28. That administrative acceptance does not change the v0.2 verdict and is not acceptance of Family 01 v0.2 or of the final Family Document. Process exception: the original backlog designation named ChatGPT; the Product Owner ratifies Grok 4.7 (non-author session) as the independent technical reviewer for this cycle.
#### PD-F01-012 — Product Owner Family 01 acceptance and pilot template handoff

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Objective:** Obtain explicit Product Owner review/acceptance of Family 01 and approved pilot learnings/template for Families 02–07; record any required follow-up.
- **Context and references:** Family 01 draft v0.3/v0.4, author QA report, `PD-F01-011` independent review report (technical verdict on v0.2 remains `REQUIRES CORRECTIONS`; audit deliverable accepted 2026-12-28), `PD-F01-013` remediation register and independent review `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` (verdict `APPROVED WITH MINOR FINDINGS`); Phase 2.3.8 catalog; future Family 02–07 tasks. R-01/R-02 editorial observations were applied in v0.4 during authorized execution.
- **Dependencies:** `PD-F01-011`, `PD-F01-013`. Both satisfied (`PD-F01-011` accepted audit deliverable; `PD-F01-013` accepted after independent review verdict `APPROVED WITH MINOR FINDINGS`).
- **Scope:** Product Owner acceptance decision, documented remediation conditions (if any) and approved template/handoff checklist for later families; update backlog statuses/index and authorized editorial cleanup (R-01/R-02) of Family 01. Executed under Product Owner authorization 2026-12-28.
- **Independent review of this deliverable (OpenCode default, §D.6):** Completed in a separate OpenCode session; report at `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, verdict `APPROVED WITH MINOR FINDINGS`, minor non-blocking findings IR-01 and IR-02, no Critical/Major findings. The review focused on integrity and traceability only: (1) correct application of R-01 and R-02; (2) integrity of Family 01 v0.4 without reopening its recorded acceptance; (3) correspondence with the v0.3 baseline and authorized changes; (4) preservation of the 30 concepts, identifiers and roles; (5) integrity of source keys and the 240 capability states; (6) G-01–G-13 continuing open unless a documented decision states otherwise; (7) coherence among the acceptance record, README and backlog; (8) integrity of hashes and manifests; (9) absence of modifications outside the authorized scope. The review did not exhaustively re-evaluate Family 01 science and does not constitute a new acceptance of the document. Frozen review package: `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` (2026-12-28).
- **Out of scope:** Drafting Family 02–07; changing taxonomy/IDs/source register/knowledge statuses; Product Owner decision substitution by OpenCode.
- **Deliverables:** Recorded Product Owner acceptance decision, final Family 01 status, and approved template handoff notes; frozen review package `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` (prepared 2026-12-28); independent review report at `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (completed 2026-12-28).
- **Acceptance criteria:** Explicit Product Owner decision recorded; any Critical/Major findings resolved or explicitly accepted with rationale; new independent review of remediation completed and findings resolved or explicitly accepted by Product Owner; approved template/dependencies made available for other families.
- **Verification/QA:** Documentation index updated; no unauthorized changes; backlog traceability verified; 30/30 IDs/names/roles/statuses/source strings and 30×8 capability cells preserved; R-01/R-02 applied; v0.3 baseline/v0.4 final SHA-256 recorded and matched.
- **Acceptance record:** On 2026-12-28 the Product Owner accepted `PD-F01-012` (“aceptada opcion A”) following independent OpenCode review verdict `APPROVED WITH MINOR FINDINGS`; minor findings IR-01 and IR-02 remain recorded as non-blocking observations, not applied (IR-02 would require a separately authorized Family 01 editorial version increment).
- **Human decision/approval:** **Product Owner acceptance is mandatory**; only Product Owner moves this task to `ACCEPTED`. On 2026-12-28 the Product Owner authorized execution (“commitea y pushea, autorizada PD-F01-012”); the execution recorded acceptance of final Family 01 v0.4 and approval of the pilot template handoff. Following the independent internal review, the Product Owner accepted `PD-F01-012` on 2026-12-28 (`REVIEW` → `ACCEPTED`).
- **Execution output:** `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; Family 01 final v0.4 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; SHA-256 `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`; baseline v0.3 SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3`, matched before edits; §11 version/review records updated); `docs/README.md` and backlog updated. G-01–G-13 remain open; no Catalog/Product Brief changes.

#### PD-F01-013 — Family 01 remediation for PD-F01-011 independent review findings

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P1
- **Priority rationale:** P1 — immediate next-priority remediation needed to unblock Family 01 acceptance and downstream `PD-F01-012`; not P0 because it is not a critical system-wide blocker.
- **Objective:** Remediate the Family 01 draft v0.2 findings in the `PD-F01-011` independent review report: analyze and resolve Major F-01 (ground-wave component description/direct-wave omission), F-02 (waveguide-mode vs wave-hop applicability distinctions from ITU-R P.684-8) and F-03 (differentiated ITU-R P.2108-2 clutter-loss model ranges); resolve or documentally justify all Minor findings F-04–F-11; review scientific references and applicability limits; update the Family 01 document and QA documentation; preserve canonical concepts/IDs/roles/statuses and open gaps unless separately justified and authorized; produce a traceable remediation register and SHA-256 integrity record; prepare the result for a new independent review before acceptance.
- **Context and references:** `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` (verdict `REQUIRES CORRECTIONS`; Major F-01–F-03; Minor F-04–F-11; informational F-12–F-14); `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` v0.2; `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`; `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §6.2, §10.1–§10.4, §11, §12, §13.2–§13.4); `docs/PRODUCT_BRIEF.md`; approved template `PD-F01-002`; open gaps G-01–G-13 and residuals recorded in the Family 01 draft §8 and `PD-F01-010` report.
- **Dependencies:** `PD-F01-011` — independent review completed with result `REQUIRES CORRECTIONS`; audit report `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`.
- **Scope:** Authorized remediation of the Family 01 draft and associated QA/remediation records: analyze each finding; apply source-grounded corrections where supported; document rationale/evidence where a finding is declined, partially justified, or requires separate governance; review source references, roles and applicability limits; update affected concept entries, cross-concept boundaries, applicability overview, source summary/references, education notes and gap status notes; produce a finding-by-finding remediation register; update QA documentation; record SHA-256 for the reviewed baseline and revised draft; freeze the revised document and prepare a package for a new independent review.
- **Out of scope:** Executing the new independent review, self-certifying corrections, or changing this task to `ACCEPTED`; modifying `PD-F01-011` or its report/result; starting `PD-F01-012`; changing Catalog taxonomy, definition boundaries, stable IDs, source register or knowledge statuses without separate Product Owner/governance authorization; introducing unverified sources, claims, numerical limits or validation; Family 02–07 work; implementation, providers, architecture, MVP or code; edits outside authorized Family 01 draft/QA/remediation records and necessary governance/index updates.
- **Deliverables:** Revised Family 01 draft at `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (next authorized revision, e.g. v0.3) with Major/Minor findings corrected or documentally justified; remediation register `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` tracing each finding to exact correction/justification, evidence and source/limit references; updated QA report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md`; execution report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md`; SHA-256 integrity record for baseline v0.2 and revised draft; frozen package for a new independent review.
- **Acceptance criteria:** (1) All three Major findings F-01, F-02 and F-03 are analyzed and resolved in the Family 01 draft with source-grounded corrections or documented rationale that does not conceal a defect; (2) every Minor finding F-04–F-11 is resolved or documentally justified with finding-by-finding evidence in the remediation register, and F-12–F-14 are dispositioned explicitly; (3) scientific references and applicability limits are reviewed, with no invented citations/ranges/validation and with source-role/status discipline preserved; (4) all 30 canonical concepts, IDs, names, roles and knowledge statuses are preserved, unless a specific modification is separately justified and authorized; (5) G-01–G-13 remain open while evidence is insufficient to close them (no silent closure; any evidence-based closure requires explicit rationale and governance authorization); (6) Family 01 document and QA documentation are updated, with complete finding traceability and valid Markdown/tables/links; (7) SHA-256 of baseline v0.2 (`88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`) and of the revised draft are recorded, independently recomputed and matched in the execution/QA reports; (8) acceptance of corrections is subject to a new independent review by a reviewer other than the author, followed by Product Owner decision; (9) no unauthorized files, scope, taxonomy/status or source-register changes are made.
- **Verification/QA:** Full 30-ID/name/role/status/source-role/template checks; source-key resolution and reference/applicability-limit checks; finding-closure completeness for F-01–F-11 and explicit F-12–F-14 dispositions; G-01–G-13 integrity check; SHA-256 recomputation and match for reviewed baseline and revised draft; Markdown/table/link and anchor checks; diff-scope review; reproducible QA evidence recorded.
- **Human decision/approval:** Product Owner authorization required before execution. Product Owner decides any proposed scope, taxonomy, definition, source-register or knowledge-status change through separate governance. The author cannot self-certify corrections. On 2026-12-28 the Product Owner accepted this remediation deliverable after the independent review by ChatGPT. That acceptance is not formal acceptance of the final Family 01 document; final Family 01 acceptance and R-01/R-02 cleanup were subsequently recorded under `PD-F01-012` (submitted in `REVIEW`).
- **Execution output:** Family 01 draft v0.3 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3`), remediation register `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md`, QA report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md`, execution report `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md`, SHA-256 record `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` and frozen review package `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md` (execution completed 2026-12-23). Independent review `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` (2026-12-28; ChatGPT, not the author) verdict **`APPROVED WITH MINOR FINDINGS`**. Product Owner accepted the remediation deliverable on 2026-12-28. Non-blocking editorial observations, not applied in this record: **R-01** — replace “B9 states no propagation mechanism” with “B9 does not specify a propagation mechanism”; **R-02** — replace “Full-text remediation verification record” with “Targeted source-clause verification record” and align the G-13 reference to targeted clause review rather than exhaustive full-text review. These observations do not block acceptance of the remediation deliverable and are to be considered in later work, including `PD-F01-012`, where compatible. Accepting `PD-F01-013` is not formal acceptance of the final Family 01 document.


### E.3 Family 02 — Troposphere and atmosphere (24 concepts)

#### PD-F02-001 — Family 02 document development

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P2
- **Objective:** After Family 01 pilot handoff, plan, research and draft `docs/catalog/02-troposphere-and-atmosphere.md` for all 24 Family 02 canonical concepts in Catalog §10.2, within the approved taxonomy/template.
- **Context and references:** Catalog §10.2 Family 02 (24 concepts), §13.3 planned scope; §10.4/§13.4; Family 01 approved template from `PD-F01-012`; Product Brief; Phase 2.3.8 limitations.
- **Dependencies:** `PD-F01-012` — satisfied (`PD-F01-012` accepted 2026-12-28).
- **Scope:** Family 02 concept entries, applicability, evidence/capability statuses, source references/limitations and education outline; coordinated with EPIC-02 governance as applicable.
- **Out of scope:** Other family documents; taxonomy/ID/definition changes; unsupported atmosphere/precipitation claims; implementation/stack.
- **Deliverables:** Complete Family 02 draft document and supporting traceability/QA record.
- **Acceptance criteria:** All 24 canonical IDs covered exactly once; template/source/status rules followed; limitations and open questions honest; no contradiction with Catalog; Markdown valid.
- **Verification/QA:** ID/source/status coverage, link/table/Markdown QA, template compliance, scope diff review.
- **Human decision/approval:** Product Owner authorizes execution and owns acceptance; any taxonomy/source/status change requires separate decision. Product Owner accepted Family 02 v0.1 and `PD-F02-001` on 2026-12-28 (“aceptada opcion A, commitea y pushea”) following independent review verdict `APPROVED WITH MINOR FINDINGS`; R-01 recorded as non-blocking minor observation, not applied; frozen v0.1 bytes unchanged.
- **Acceptance record:** `PD-F02-001` `REVIEW` → `ACCEPTED` 2026-12-28; Family 02 v0.1 accepted with minor R-01 recorded. Editorial cleanup v0.2 (R-01/IN-02/IN-03) applied under Product Owner authorization 2026-12-28 and accepted by Product Owner 2026-12-28 (“vamos con 1, aceptada Family 02 v0.2”): final SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`; no scientific validation/capability assessment claimed; F02-G-01–F02-G-14 remain open.
- **Execution output:** `docs/catalog/02-troposphere-and-atmosphere.md` v0.1 (SHA-256 `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109`; accepted 2026-12-28) and final v0.2 (SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`; accepted 2026-12-28); `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`; independent review report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (APPROVED WITH MINOR FINDINGS; R-01 applied in v0.2, IN-02/IN-03 aligned).

#### PD-F02-002 — Independent review of Family 02 document

- **Epic / Status / Priority:** EPIC-01 | `ACCEPTED` | P2
- **Objective:** Independently review Family 02 draft against Catalog, template, source traceability and governance; report severity-classified findings and recommendation.
- **Context and references:** Family 02 draft v0.1 (`docs/catalog/02-troposphere-and-atmosphere.md`; SHA-256 `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109`) and QA output `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`; Catalog v1.0; Family 01 pilot conventions; Phase 2.3.8 limitations; frozen package `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md` (prepared 2026-12-28 under Product Owner authorization “2) autorizado”); independent review report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Dependencies:** `PD-F02-001`.
- **Scope:** Independent read-only review report; no authoring/remediation; reviewer must use a separate OpenCode session per AGENTS/§D.6 and the frozen package/self-contained prompt.
- **Out of scope:** Editing family draft/Catalog; acceptance decision (Product Owner only); other families; executing scientific primary-source verification beyond declared verification scope (must record limits).
- **Deliverables:** Independent review report at `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` with findings/evidence/limitations and verdict `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Acceptance criteria:** All Family 02 IDs and template/source rules checked; findings traceable; Critical/Major resolved or escalated; reviewer independence recorded.
- **Verification/QA:** Coverage and traceability checks; Markdown/link validation; report completeness; frozen manifest verification.
- **Human decision/approval:** Product Owner commissions review and decides acceptance/remediation. Review report delivered 2026-12-28 with verdict `APPROVED WITH MINOR FINDINGS` (minor non-blocking R-01; no Critical/Major; IN-01–IN-05 informational); Product Owner accepted `PD-F02-002` on 2026-12-28 (“aceptada opcion A, commitea y pushea”) with R-01 recorded as non-blocking, not applied.
- **Execution output:** `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `bdcfd67e8f5f3c31bc4b0148db01c510a8275763b406a91a000a030400d0dcf7`); reviewer OpenCode `propagation-reviewer` session, model Grok 4.7 (different from author model), not the author; verdict `APPROVED WITH MINOR FINDINGS`; R-01 minor editorial finding recorded, not applied; IN-01–IN-05 informational notes recorded; no Critical/Major; no Family 02/Catalog/Product Brief/Family 01 changes by reviewer; accepted 2026-12-28.

### E.4 Family 03 — Ionosphere (45 concepts)

#### PD-F03-001 — Family 03 document development

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** After Family 01 pilot handoff, plan/research/draft `docs/catalog/03-ionosphere.md` for all 45 Family 03 concepts in Catalog §10.2, preserving provisional/pending statuses and ionospheric source limitations.
- **Context and references:** Catalog §10.2 Family 03 (45 concepts), §11 scientific uncertainties, §13.3 planned scope; §10.4/§13.4; Family 01 template; Phase 2.3.7/2.3.8 Doppler/P.531 limitations.
- **Dependencies:** `PD-F01-012`.
- **Scope:** Family 03 entries/applicability/evidence/status/education for 45 IDs, including explicit provisional/pending treatments.
- **Out of scope:** Other families; taxonomy/ID/definition changes; unsupported propagation/validation claims; implementation.
- **Deliverables:** Complete Family 03 draft and traceability/QA record.
- **Acceptance criteria:** All 45 IDs covered exactly once; pending/provisional and open uncertainties preserved; source/template rules followed; no Catalog contradictions; Markdown valid.
- **Verification/QA:** ID/source/status coverage; link/table/Markdown QA; scope diff check; explicit handling of Doppler/P.531/P.534/EME-related caveats.
- **Human decision/approval:** Product Owner authorizes execution and owns acceptance; changes requiring taxonomy/source governance separate.

#### PD-F03-002 — Independent review of Family 03 document

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** Independently review Family 03 draft for Catalog consistency, source traceability, uncertainty honesty and template compliance.
- **Context and references:** Family 03 draft/QA; Catalog; Family 01 conventions; Phase 2.3.8 limitations.
- **Dependencies:** `PD-F03-001`.
- **Scope:** Independent review report only.
- **Out of scope:** Authoring/remediation; Catalog changes; acceptance decision.
- **Deliverables:** Independent review report with severity findings and recommendation.
- **Acceptance criteria:** All 45 IDs checked; source/status/template compliance verified; findings traceable/prioritized; reviewer independence recorded.
- **Verification/QA:** Coverage/link/table/source checks; report completeness.
- **Human decision/approval:** Product Owner commissions review and decides acceptance.

### E.5 Family 04 — Transient and object-assisted paths (8 concepts)

#### PD-F04-001 — Family 04 document development

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** After Family 01 pilot handoff, plan/research/draft `docs/catalog/04-transient-and-object-assisted.md` for all 8 Family 04 concepts, including pending aircraft/scatter evidence and meteor/object-assisted boundaries.
- **Context and references:** Catalog §10.2 Family 04 (8 concepts), §6 path architecture model, §13.3 planned scope; Family 01 template; Phase 2.3.8 limitations.
- **Dependencies:** `PD-F01-012`.
- **Scope:** Family 04 entries/applicability/evidence/status/education for 8 IDs, preserving pending/provisional states and path architecture boundaries.
- **Out of scope:** Other families; taxonomy/ID changes; inventing aircraft RCS/lunar/meteor validation; implementation.
- **Deliverables:** Complete Family 04 draft and traceability/QA record.
- **Acceptance criteria:** All 8 IDs covered exactly once; pending rows preserved; path architecture/passive-object distinctions accurate; template/source rules followed; Markdown valid.
- **Verification/QA:** ID/source/status/link/table QA; cross-reference to Catalog §6; diff check.
- **Human decision/approval:** Product Owner authorizes execution/accepts; taxonomy/source changes separate.

#### PD-F04-002 — Independent review of Family 04 document

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** Independently review Family 04 draft for Catalog/path-architecture consistency, source traceability and pending-evidence honesty.
- **Context and references:** Family 04 draft/QA; Catalog; Family 01 conventions.
- **Dependencies:** `PD-F04-001`.
- **Scope:** Independent review report only.
- **Out of scope:** Authoring/remediation; Catalog changes; acceptance.
- **Deliverables:** Independent review report with severity findings/recommendation.
- **Acceptance criteria:** All 8 IDs and path-architecture references checked; findings traceable; Critical/Major resolved/escalated; reviewer independence recorded.
- **Verification/QA:** Coverage/link/table/source checks.
- **Human decision/approval:** Product Owner commissions review and decides acceptance.

### E.6 Family 05 — Space and astronomical paths (9 concepts)

#### PD-F05-001 — Family 05 document development

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** After Family 01 pilot handoff, plan/research/draft `docs/catalog/05-space-and-astronomical-paths.md` for all 9 Family 05 concepts, preserving ephemeris/geometry vs RF mechanism distinctions and P.2170-0 scope.
- **Context and references:** Catalog §10.2 Family 05 (9 concepts), §6/§13.3 planned scope; Family 01 template; Phase 2.3.8 EME/ephemeris/P.2170-0 limitations.
- **Dependencies:** `PD-F01-012`.
- **Scope:** Family 05 entries/applicability/evidence/status/education for 9 IDs; explicit pending/mixed-scope states.
- **Out of scope:** Other families; taxonomy/ID changes; EME/lunar validation claims; implementation.
- **Deliverables:** Complete Family 05 draft and traceability/QA record.
- **Acceptance criteria:** All 9 IDs covered exactly once; EME geometry vs RF mechanism, lunar-surface scope and pending states preserved; template/source rules followed; Markdown valid.
- **Verification/QA:** ID/source/status/link/table QA; cross-check §2.3/§6 EME rules; diff check.
- **Human decision/approval:** Product Owner authorizes execution/accepts; taxonomy/source changes separate.

#### PD-F05-002 — Independent review of Family 05 document

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** Independently review Family 05 draft for Catalog/path-architecture consistency, ephemeris/mechanism distinctions and source traceability.
- **Context and references:** Family 05 draft/QA; Catalog; Family 01 conventions.
- **Dependencies:** `PD-F05-001`.
- **Scope:** Independent review report only.
- **Out of scope:** Authoring/remediation; Catalog changes; acceptance.
- **Deliverables:** Independent review report with severity findings/recommendation.
- **Acceptance criteria:** All 9 IDs and EME/lunar rules checked; findings traceable; Critical/Major resolved/escalated; reviewer independence recorded.
- **Verification/QA:** Coverage/link/table/source checks.
- **Human decision/approval:** Product Owner commissions review and decides acceptance.

### E.7 Family 06 — Effects, impairments and metrics (13 concepts)

#### PD-F06-001 — Family 06 document development

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** After Family 01 pilot handoff, plan/research/draft `docs/catalog/06-effects-impairments-and-metrics.md` for all 13 Family 06 concepts and `MET` metric catalog boundaries, preserving shift/spread, noise/station and metric distinctions.
- **Context and references:** Catalog §10.2 Family 06 (13 concepts), §4.2 `MET`, §13.3 planned scope; Family 01 template; Phase 2.3.8 Doppler/source limitations.
- **Dependencies:** `PD-F01-012`.
- **Scope:** Family 06 entries/applicability/evidence/status/education for 13 IDs and metric-boundary notes within Catalog ownership.
- **Out of scope:** Other families; changing `MET` definitions/taxonomy/IDs; receiver-metric conflation; implementation.
- **Deliverables:** Complete Family 06 draft and traceability/QA record.
- **Acceptance criteria:** All 13 IDs covered exactly once; Doppler shift/spread, noise/receiver and effect/metric boundaries preserved; pending/research statuses honest; template/source rules; Markdown valid.
- **Verification/QA:** ID/source/status/link/table QA; Doppler/noise boundary checks; diff check.
- **Human decision/approval:** Product Owner authorizes execution/accepts; taxonomy/source changes separate.

#### PD-F06-002 — Independent review of Family 06 document

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** Independently review Family 06 draft for Catalog/metric boundary consistency, Doppler/noise distinctions and source traceability.
- **Context and references:** Family 06 draft/QA; Catalog §4.2/§10.2; Family 01 conventions.
- **Dependencies:** `PD-F06-001`.
- **Scope:** Independent review report only.
- **Out of scope:** Authoring/remediation; Catalog changes; acceptance.
- **Deliverables:** Independent review report with severity findings/recommendation.
- **Acceptance criteria:** All 13 IDs and metric/Doppler/noise boundaries checked; findings traceable; Critical/Major resolved/escalated; reviewer independence recorded.
- **Verification/QA:** Coverage/link/table/source checks.
- **Human decision/approval:** Product Owner commissions review and decides acceptance.

### E.8 Family 07 — Observations, models and evidence (linked entities/evidence; planned document)

*Family 07 is the planned observations/models/evidence document in Catalog §13.3; it has no separate §10.2 physical/domain concept count and coordinates with EPIC-02.*

#### PD-F07-001 — Family 07 document development

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** After Family 01 pilot handoff and EPIC-02 discovery, plan/research/draft `docs/catalog/07-observations-models-and-evidence.md` covering linked `SIG`, `OBS`, `MOD`, `EVD`, `MET`/`CAP-*` seed records, provenance categories, observation bias, model/source versions and scoped validation claims without creating unsupported instance records.
- **Context and references:** Catalog §4, §7, §10.3, §13.3 planned Family 07 scope; §12 source register; Product Brief §4.4/§8; planned Scientific Evidence Framework; EPIC-02 `PD-EVID-001`.
- **Dependencies:** `PD-F01-012`, `PD-EVID-001`.
- **Scope:** Family 07 document plan/draft for linked-entity/evidence coverage, provenance categories and validation/capability boundaries; coordinate with framework.
- **Out of scope:** Creating unsupported `MOD-*`/`EVD-*`/`CAP-*`/`MET` instance records; changing Catalog definitions/status vocabularies; implementation or data feeds; validation claims without evidence.
- **Deliverables:** Complete Family 07 draft and traceability/QA record.
- **Acceptance criteria:** Planned scope in Catalog §13.3 covered; linked entity/status/provenance distinctions preserved; no invented records/validation; source-key/limitation discipline; coordination with Scientific Evidence Framework explicit; Markdown valid.
- **Verification/QA:** Scope checklist against §13.3; link/table/source QA; cross-check with EPIC-02 framework decisions; diff review.
- **Human decision/approval:** Product Owner authorizes execution/accepts; framework taxonomy/validation decisions remain with EPIC-02/Product Owner.

#### PD-F07-002 — Independent review of Family 07 document

- **Epic / Status / Priority:** EPIC-01 | `BACKLOG` | P2
- **Objective:** Independently review Family 07 draft for coverage of planned observations/models/evidence scope, linked-entity boundaries, provenance honesty and coordination with Scientific Evidence Framework.
- **Context and references:** Family 07 draft/QA; Catalog §13.3/§4/§7; EPIC-02 outputs; Family 01 conventions.
- **Dependencies:** `PD-F07-001`.
- **Scope:** Independent review report only.
- **Out of scope:** Authoring/remediation; Catalog/framework changes; acceptance.
- **Deliverables:** Independent review report with severity findings/recommendation.
- **Acceptance criteria:** Planned Family 07 scope fully checked; entity/provenance/validation distinctions preserved; findings traceable; Critical/Major resolved/escalated; reviewer independence recorded.
- **Verification/QA:** Scope/source/link/table checks.
- **Human decision/approval:** Product Owner commissions review and decides acceptance.

---

## F. EPIC-02 — Scientific Evidence Framework tasks

#### PD-EVID-001 — Evidence framework discovery and outline

- **Epic / Status / Priority:** EPIC-02 | `ACCEPTED` | P2
- **Objective:** Review the Catalog's minimal evidence/status methodology, Product Brief requirements and Family 01 pilot learnings; produce a planned outline/scope for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.
- **Context and references:** Product Brief §4.4/§8/§15; Catalog §4.4/§8/§9/§13.2; Family 01 template from `PD-F01-012`; Phase 2.3.7/2.3.8 source limitations.
- **Dependencies:** `PD-F01-012` — satisfied (`PD-F01-012` accepted 2026-12-28).
- **Scope:** Discovery/outline for evidence vocabulary, validation scope, quality/uncertainty/comparison/review/citation/validation-metric governance; no final framework content.
- **Out of scope:** Creating the framework document; modifying Catalog `MET` definitions; creating `EVD`/`MOD` instance records; choosing implementation.
- **Deliverables:** Reviewable framework outline/gap analysis and drafting plan.
- **Acceptance criteria:** Outline covers all planned Product Brief/README scope, distinguishes Catalog minimal methodology vs framework governance, avoids invented validation rules; limitations/open questions recorded.
- **Verification/QA:** Cross-check references/scope; no changes to authoritative docs; Markdown QA if report file authorized.
- **Human decision/approval:** Product Owner authorizes execution and approves outline before drafting. Product Owner approved the outline and accepted `PD-EVID-001` on 2026-12-28 (“1) aprobado”); `PD-EVID-002` drafting remains `BACKLOG` pending explicit authorization.
- **Execution output:** `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` (SHA-256 `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6`); submitted in `REVIEW` 2026-12-28; Product Owner approved outline/accepted task 2026-12-28; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` not created; `PD-EVID-002` remains `BACKLOG` pending explicit authorization.

#### PD-EVID-002 — Draft Scientific Evidence Framework

- **Epic / Status / Priority:** EPIC-02 | `ACCEPTED` | P2
- **Objective:** Draft the authoritative planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` within approved scope.
- **Context and references:** Approved outline from `PD-EVID-001` (`docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md`); Product Brief §4.4/§8/§15; Catalog §4.4/§8/§9/§13; Phase 2.3.7/2.3.8 limitations; Family 01/02 pilot learnings.
- **Dependencies:** `PD-EVID-001` — satisfied (outline approved/task accepted 2026-12-28).
- **Scope:** Evidence vocabulary, validation scope, method/data quality, uncertainty/confidence semantics, comparison criteria, scientific review/citation policy, detailed validation procedures, evidence levels, validation metric definitions (distinct from Catalog `MET`), review workflow and claim-approval rules.
- **Out of scope:** Changing Catalog taxonomy/IDs/MET definitions; inventing validation results/source claims; creating application code/provider integrations; Family Documents authoring.
- **Deliverables:** Draft `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` and execution/QA report.
- **Acceptance criteria:** Required scope complete; distinctions from Catalog/Family docs explicit; validation claims scoped; no unsupported evidence/claims; links/tables valid; no unauthorized files.
- **Verification/QA:** Scope/reference checks; cross-document link/terminology checks; Markdown QA; review limitations.
- **Human decision/approval:** Product Owner authorizes and reviews; only Product Owner accepts. Product Owner authorized “autorizado PD-EVID-002” 2026-12-28; independent review `PD-EVID-003` completed (verdict `APPROVED WITH MINOR FINDINGS`, R-01–R-04 applied in v0.2); Product Owner accepted framework v0.2 on 2026-12-28 (“1) aceptado 2) aprobados 3) commitea y pushea”) and approved §14.1 vocabularies/decisions.
- **Acceptance record:** `PD-EVID-002` `REVIEW` → `ACCEPTED` 2026-12-28; framework final v0.2 accepted (SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`); §14.1 items 1–6 approved; no validation results or instance records; R2/R5/R8/OD7 tracking and open research remain; acceptance is not scientific validation or provider/implementation support.
- **Execution output:** `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.1 (SHA-256 `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b`), v0.2 editorial submission (SHA-256 `5ba01fccb27143dcd6b22a029925120619ac19da3f65f4b0e47362f59968a501`), and final accepted v0.2 with approval/status updates (SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`); `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`; no EVD/MOD/SIG/OBS/MET instances or Catalog changes.

#### PD-EVID-003 — Independent review and Product Owner acceptance of Scientific Evidence Framework

- **Epic / Status / Priority:** EPIC-02 | `ACCEPTED` | P2
- **Objective:** Independently review the framework draft and obtain explicit Product Owner acceptance/remediation decision.
- **Context and references:** Framework draft `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.1 (SHA-256 `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b`) and execution/QA report `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`; Product Brief; Catalog; approved `PD-EVID-001` outline; governance rules; frozen package `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md` prepared under Product Owner instruction “adelante” (2026-12-28); independent review report `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Dependencies:** `PD-EVID-002`.
- **Scope:** Independent review report and recorded Product Owner decision; no authoring/remediation; reviewer must use a separate OpenCode session per AGENTS/§D.6 and the frozen package/self-contained prompt.
- **Out of scope:** Modifying framework/catalog; accepting on behalf of Product Owner; implementation; approving proposed vocabularies/policies on Product Owner's behalf.
- **Deliverables:** Independent review report at `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` with findings/evidence/limitations and verdict `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` (never `ACCEPTED`) and recorded Product Owner acceptance/conditions.
- **Acceptance criteria:** Scope/consistency/evidence honesty checked; Critical/Major findings resolved or explicitly accepted; Product Owner decision recorded.
- **Verification/QA:** Review coverage/links/tables; verify no unauthorized changes; frozen manifest verification.
- **Human decision/approval:** Product Owner commissions review and owns acceptance. Review report delivered 2026-12-28 with verdict `APPROVED WITH MINOR FINDINGS` (R-01–R-04 Minor; no Critical/Major; IN-01–IN-05 informational); Product Owner accepted framework v0.2 and `PD-EVID-003` on 2026-12-28 (“1) aceptado 2) aprobados 3) commitea y pushea”); R-01–R-04 applied in framework v0.2 and §14.1 proposals approved.
- **Acceptance record:** `PD-EVID-003` `REVIEW` → `ACCEPTED` 2026-12-28; report accepted as review deliverable with framework v0.2 acceptance.
- **Execution output:** `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `90b1f1becc72af9fed66c52e8217621a1e587597b5e3cf85841744b62684b37e`); reviewer OpenCode `propagation-reviewer` session, model Grok 4.7 (different from author model), not the author; all 8 manifest hashes matched; verdict `APPROVED WITH MINOR FINDINGS`; findings R-01 (path-architecture wording list vs Catalog `CON-PATH-*` classes), R-02 (status-separation/EV vs `EVIDENCE-*` non-inference mapping condition), R-03 ("unavailable" wording vs `EVIDENCE-NOT-ASSESSED`), R-04 (Appendix C Family 02 v0.1/Phase 2.3.8 stale references); all Minor, no Critical/Major; IN-01–IN-05 informational; R-01–R-04 applied in framework v0.2; no artifact/backlog modification by reviewer.

---

## G. EPIC-03 — Provider Integration tasks

#### PD-PROV-001 — Provider integration discovery and due-diligence plan

- **Epic / Status / Priority:** EPIC-03 | `BACKLOG` | P2
- **Objective:** Plan provider categories, evaluation criteria and due-diligence process for `docs/PROVIDER_INTEGRATION.md`, respecting provider independence, licensing/terms and no provider-support claims before due diligence.
- **Context and references:** Product Brief §9, §14, §15 R3/R7; Catalog §4, §9 status vocabularies and linked entities; `docs/README.md` Provider Integration planned scope.
- **Dependencies:** None.
- **Scope:** Discovery/planning: provider categories, capability declaration expectations, due-diligence checklist (access, licensing, caching/redistribution, coverage, latency, history, stability, costs), evaluation approach.
- **Out of scope:** Declaring any provider supported/selected; creating provider dossiers with unverified claims; modifying Catalog/Product Brief; implementation/provider code.
- **Deliverables:** Reviewable provider discovery/due-diligence plan and checklist.
- **Acceptance criteria:** Plan covers required due-diligence dimensions and separates Provider Integration Status from multiplicity/coverage/runtime state; no provider endorsement/selection; limitations/open questions clear.
- **Verification/QA:** Cross-reference Product Brief/Catalog requirements; check no unsupported provider claims; Markdown QA if report file authorized.
- **Human decision/approval:** Product Owner authorizes execution and approves plan approach.

#### PD-PROV-002 — Draft Provider Integration Strategy

- **Epic / Status / Priority:** EPIC-03 | `BACKLOG` | P2
- **Objective:** Draft authoritative planned `docs/PROVIDER_INTEGRATION.md` according to approved scope.
- **Context and references:** `PD-PROV-001` plan; Product Brief §9/§14; Catalog linked entities/status vocabularies; planned Technical Discovery; GPL-3.0/licensing constraints.
- **Dependencies:** `PD-PROV-001`.
- **Scope:** Provider categories; contract/lifecycle; capability declaration; provenance; licensing/attribution; caching/offline policy; health/error/degraded semantics; credentials/privacy; conformance/evaluation; extension model; due-diligence/evidence expectations.
- **Out of scope:** Selecting/declaring providers supported; choosing technology stack/architecture/dependencies; implementation; changing product/taxonomy governance.
- **Deliverables:** Draft `docs/PROVIDER_INTEGRATION.md` and QA/traceability report.
- **Acceptance criteria:** Planned scope complete; status/multiplicity/coverage/freshness distinctions preserved; no unsupported provider claims; licenses/terms/attribution boundaries explicit; links/tables valid.
- **Verification/QA:** Requirement cross-check; terminology/status consistency; Markdown/link QA; diff review.
- **Human decision/approval:** Product Owner authorizes and reviews; acceptance remains Product Owner decision.

#### PD-PROV-003 — Provider due-diligence evaluation and independent review toward acceptance

- **Epic / Status / Priority:** EPIC-03 | `BACKLOG` | P2
- **Objective:** Review/due-diligence candidate provider evidence and independently review Provider Integration Strategy; prepare recommendation for Product Owner acceptance.
- **Context and references:** Provider strategy draft; `PD-PROV-001` due-diligence plan; Product Brief R3/R7/OD5; Catalog status vocabularies.
- **Dependencies:** `PD-PROV-002`.
- **Scope:** Evaluate candidate provider/source access, licensing/terms, caching/redistribution, coverage, latency, stability, cost and quality using verifiable evidence; independent review report; recommendation only.
- **Out of scope:** Declaring providers supported/selected; unverified provider claims; implementation/integration code; product/MVP decisions.
- **Deliverables:** Due-diligence findings matrix with evidence/limitations and independent review report/recommendation.
- **Acceptance criteria:** Evidence/limitations traceable; providers without verified due diligence not marked supported; independent review findings addressed; Product Owner decision ready.
- **Verification/QA:** Source/date/terms traceability; consistency with status vocabularies; review completeness.
- **Human decision/approval:** Product Owner commissions/accepts; provider selection/support remains Product Owner decision.

---

## H. EPIC-04 — Product and Technical Discovery tasks

#### PD-DISC-001 — User research plan and validation of assumptions A2/A3

- **Epic / Status / Priority:** EPIC-04 | `BACKLOG` | P2
- **Objective:** Plan and execute user/segment research to validate product needs, workflows and assumptions A2/A3 without selecting an MVP/stack.
- **Context and references:** Product Brief §2, §3, §12.2–§12.3, §15 A2/A3/OD2/R6/R10; `AGENTS.md` research requirements.
- **Dependencies:** None.
- **Scope:** Research plan, participant/segment approach, interview/protocol design, evidence synthesis and implications for MVP criteria; truthful limitations/bias recording.
- **Out of scope:** Selecting MVP or product scope; feature implementation; inventing participant data/results; technical stack/architecture.
- **Deliverables:** User research plan/protocol and findings report (as separate authorized output; not a Product Brief rewrite).
- **Acceptance criteria:** Research questions/assumptions explicit; methodology/recruitment/limitations documented; findings distinguish evidence from hypotheses; no unapproved product decision.
- **Verification/QA:** Traceability to A2/A3/OD2/R6/R10; check no fabricated results/citations; documentation QA.
- **Human decision/approval:** Product Owner authorizes research and reviews findings; product decisions remain Product Owner's.

#### PD-DISC-002 — Technical and provider feasibility discovery

- **Epic / Status / Priority:** EPIC-04 | `BACKLOG` | P2
- **Objective:** Assess technical and data/provider feasibility needed for MVP selection and future architecture choices without prematurely choosing stack/architecture.
- **Context and references:** Product Brief §12.3/§15 R3/R7/R9; `PD-PROV-001` provider plan; Catalog capabilities/status boundaries; User research output where available.
- **Dependencies:** `PD-DISC-001`, `PD-PROV-001`.
- **Scope:** Discover candidate data/provider approaches, constraints, feasibility, risks, evaluations against §12.3 criteria; record evidence/limitations.
- **Out of scope:** Selecting stack, libraries, architecture, providers or MVP; writing implementation code; unverified provider claims.
- **Deliverables:** `docs/TECHNICAL_DISCOVERY.md` draft or authorized discovery findings report with evidence/limitations.
- **Acceptance criteria:** Required feasibility areas covered; evidence/limitations traceable; no stack/architecture/MVP finalized; aligns with Product Brief criteria.
- **Verification/QA:** Source/date traceability; cross-check provider/catalog constraints; no unsupported claims; Markdown QA.
- **Human decision/approval:** Product Owner authorizes execution and reviews; technical/provider conclusions feed Product Owner decisions.

#### PD-DISC-003 — MVP candidate evaluation and recommendation

- **Epic / Status / Priority:** EPIC-04 | `BACKLOG` | P2
- **Objective:** Evaluate Product Brief MVP candidates A–D against §12.3 criteria using user, technical and provider evidence and provide a recommendation for Product Owner decision.
- **Context and references:** Product Brief §12.2–§12.3/§15 R10; `PD-DISC-001`, `PD-DISC-002`, `PD-PROV-003`; Catalog/evidence constraints.
- **Dependencies:** `PD-DISC-001`, `PD-DISC-002`, `PD-PROV-003`.
- **Scope:** Structured comparison of candidates, evidence gaps, risks, recommendation and open questions; no MVP selection by OpenCode.
- **Out of scope:** Selecting/announcing MVP or stack; implementing; overriding Product Owner scope/principles; inventing evidence.
- **Deliverables:** MVP evaluation matrix and recommendation report.
- **Acceptance criteria:** All candidates and criteria assessed with evidence/limitations; recommendation clearly marked advisory; unresolved uncertainties visible; Product Owner decision template provided.
- **Verification/QA:** Criteria traceability to §12.3; evidence/source checks; no unsupported scores/claims; Markdown QA.
- **Human decision/approval:** Product Owner alone selects/defers MVP; task ends in `REVIEW` pending decision.

---

## I. EPIC-05 — Application Development tasks

#### PD-DEV-001 — Delivery specification, architecture and ADR readiness planning

- **Epic / Status / Priority:** EPIC-05 | `BACKLOG` | P3
- **Objective:** After MVP selection and relevant discovery/evidence outcomes, coordinate readiness planning for future Functional Specification, Architecture, ADRs, Roadmap and subordinate Development Backlog without choosing technologies prematurely.
- **Context and references:** Product Brief §7, §11, §12.4, §13, §14; `PD-DISC-003`; `PD-EVID-002`; `PD-PROV-002`; planned docs in `docs/README.md`.
- **Dependencies:** `PD-DISC-003`, `PD-EVID-002`, `PD-PROV-002`.
- **Scope:** Readiness assessment, decision-log/backlog of governance decisions needed, identification of required specs/ADRs and acceptance gates; no implementation.
- **Out of scope:** Selecting technology stack/libraries/architecture without explicit Product Owner phase authorization; writing application code; rewriting Product Brief/Catalog; scaffolding roadmap/capabilities.
- **Deliverables:** Delivery-readiness assessment and proposed next-phase decision checklist (no code).
- **Acceptance criteria:** Required approvals/inputs identified; no premature architecture/stack decision; no unsupported implementation scope; links/traceability to Product Brief/backlog.
- **Verification/QA:** Cross-check Product Brief/AGENTS constraints; confirm no code/files outside scope; Markdown QA.
- **Human decision/approval:** Product Owner authorizes phase/decisions; architecture/technology choices only through approved ADR/process.

#### PD-DEV-002 — Authorized MVP implementation increment

- **Epic / Status / Priority:** EPIC-05 | `DEFERRED` | P3
- **Objective:** When explicitly authorized after MVP selection, architecture/specification approval and defined scope, deliver an implementation increment that satisfies approved acceptance criteria.
- **Context and references:** Approved `PD-DEV-001` outputs; future Functional Specification/Architecture/ADRs/Roadmap/Development Backlog; Product Brief principles/Definition of Done §12.4.
- **Dependencies:** `PD-DEV-001`.
- **Scope:** Implement only the explicitly authorized MVP slice/verticals following approved decisions; include tests, documentation, provenance/limitations, education/accessibility/evidence gates as applicable.
- **Out of scope:** Any work before explicit authorization; unapproved stack/dependencies/scope; provider claims without due diligence; full roadmap scaffolding; unrelated refactors.
- **Deliverables:** Authorized implementation slice, tests/QA evidence, documentation, execution report with limitations/remaining work.
- **Acceptance criteria:** Approved scope/acceptance criteria met; tests and accessibility/evidence gates pass; no unauthorized files/scope; Product Owner reviews and accepts.
- **Verification/QA:** Reproducible tests/fixtures, accessibility/QA checks, provenance/limitations verification, diff review.
- **Human decision/approval:** Explicit Product Owner authorization and acceptance are mandatory; no code/stack decision from backlog alone.

---

## J. Backlog summary and dependency view

### J.1 Task index

| Task ID | Title | Epic | Status | Priority | Direct dependencies |
| --- | --- | --- | --- | --- | --- |
| `PD-F01-001` | Family 01 scope, ID/source verification and research-planning gate | EPIC-01 | `ACCEPTED` | P1 | — |
| `PD-F01-002` | Family 01 document skeleton, entry template and evidence/applicability conventions | EPIC-01 | `ACCEPTED` | P1 | — |
| `PD-F01-003` | WP-01 geometry and propagation baseline | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-001`, `PD-F01-002` |
| `PD-F01-004` | WP-02 guided waves and fundamental mechanisms | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-001`, `PD-F01-002` |
| `PD-F01-005` | WP-03 ground, terrain, near-ground and vegetation | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-001`, `PD-F01-002` |
| `PD-F01-006` | WP-04 built environment, shielding and obstacles | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-001`, `PD-F01-002` |
| `PD-F01-007` | WP-05 sea surface, coupling and beam effects | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-001`, `PD-F01-002` |
| `PD-F01-008` | Integrate Family 01 evidence/applicability matrix and cross-reference QA | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-003`–`PD-F01-007` |
| `PD-F01-009` | Assemble complete Family 01 draft document | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-008` |
| `PD-F01-010` | Family 01 author QA and internal consistency review | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-009` |
| `PD-F01-011` | Independent review of Family 01 document | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-010` |
| `PD-F01-012` | Product Owner Family 01 acceptance and pilot template handoff | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-011`, `PD-F01-013` |
| `PD-F01-013` | Family 01 remediation for PD-F01-011 independent review findings | EPIC-01 | `ACCEPTED` | P1 | `PD-F01-011` |
| `PD-F02-001` | Family 02 document development | EPIC-01 | `ACCEPTED` | P2 | `PD-F01-012` |
| `PD-F02-002` | Independent review of Family 02 document | EPIC-01 | `ACCEPTED` | P2 | `PD-F02-001` |
| `PD-F03-001` | Family 03 document development | EPIC-01 | `BACKLOG` | P2 | `PD-F01-012` |
| `PD-F03-002` | Independent review of Family 03 document | EPIC-01 | `BACKLOG` | P2 | `PD-F03-001` |
| `PD-F04-001` | Family 04 document development | EPIC-01 | `BACKLOG` | P2 | `PD-F01-012` |
| `PD-F04-002` | Independent review of Family 04 document | EPIC-01 | `BACKLOG` | P2 | `PD-F04-001` |
| `PD-F05-001` | Family 05 document development | EPIC-01 | `BACKLOG` | P2 | `PD-F01-012` |
| `PD-F05-002` | Independent review of Family 05 document | EPIC-01 | `BACKLOG` | P2 | `PD-F05-001` |
| `PD-F06-001` | Family 06 document development | EPIC-01 | `BACKLOG` | P2 | `PD-F01-012` |
| `PD-F06-002` | Independent review of Family 06 document | EPIC-01 | `BACKLOG` | P2 | `PD-F06-001` |
| `PD-F07-001` | Family 07 document development | EPIC-01 | `BACKLOG` | P2 | `PD-F01-012`, `PD-EVID-001` |
| `PD-F07-002` | Independent review of Family 07 document | EPIC-01 | `BACKLOG` | P2 | `PD-F07-001` |
| `PD-EVID-001` | Evidence framework discovery and outline | EPIC-02 | `ACCEPTED` | P2 | `PD-F01-012` |
| `PD-EVID-002` | Draft Scientific Evidence Framework | EPIC-02 | `ACCEPTED` | P2 | `PD-EVID-001` |
| `PD-EVID-003` | Independent review and PO acceptance of Scientific Evidence Framework | EPIC-02 | `ACCEPTED` | P2 | `PD-EVID-002` |
| `PD-PROV-001` | Provider integration discovery and due-diligence plan | EPIC-03 | `BACKLOG` | P2 | — |
| `PD-PROV-002` | Draft Provider Integration Strategy | EPIC-03 | `BACKLOG` | P2 | `PD-PROV-001` |
| `PD-PROV-003` | Provider due-diligence evaluation and independent review toward acceptance | EPIC-03 | `BACKLOG` | P2 | `PD-PROV-002` |
| `PD-DISC-001` | User research plan and validation of assumptions A2/A3 | EPIC-04 | `BACKLOG` | P2 | — |
| `PD-DISC-002` | Technical and provider feasibility discovery | EPIC-04 | `BACKLOG` | P2 | `PD-DISC-001`, `PD-PROV-001` |
| `PD-DISC-003` | MVP candidate evaluation and recommendation | EPIC-04 | `BACKLOG` | P2 | `PD-DISC-001`, `PD-DISC-002`, `PD-PROV-003` |
| `PD-DEV-001` | Delivery specification, architecture and ADR readiness planning | EPIC-05 | `BACKLOG` | P3 | `PD-DISC-003`, `PD-EVID-002`, `PD-PROV-002` |
| `PD-DEV-002` | Authorized MVP implementation increment | EPIC-05 | `DEFERRED` | P3 | `PD-DEV-001` |

### J.2 Immediate tasks and review state

- **`PD-F01-001`–`PD-F01-010`** — Family 01 pilot gates, five concept WPs, integration matrix, initial Family 01 draft and author QA; **`ACCEPTED`** by Product Owner 2026-12-23. Family 01 draft v0.2 remains the accepted author-QA review baseline.
- **`PD-F01-011`** — Independent review of Family 01 document. **`ACCEPTED`** on 2026-12-28 as the audit deliverable `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`. The technical verdict on Family 01 draft v0.2 remains **`REQUIRES CORRECTIONS`** (Major F-01–F-03, Minor F-04–F-11, informational F-12–F-14) and is not changed by that acceptance. Process exception: the Product Owner ratifies Grok 4.7 as the independent technical reviewer for this cycle, although the original designation named ChatGPT.
- **`PD-F01-013`** — Family 01 remediation for `PD-F01-011` findings. **`ACCEPTED`** on 2026-12-28 on the independent review `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md`, verdict **`APPROVED WITH MINOR FINDINGS`**. Non-blocking editorial observations R-01 (B9 wording) and R-02 (targeted-verification heading and G-13 wording) were applied later in v0.4 under `PD-F01-012`.
- **`PD-F01-012`** — Product Owner final acceptance/template handoff. **`ACCEPTED`** on 2026-12-28 following independent OpenCode review report `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, verdict **`APPROVED WITH MINOR FINDINGS`** (minor non-blocking IR-01/IR-02 recorded, not applied; no Critical/Major). Execution applied R-01/R-02 in Family 01 final v0.4 (`475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`), recorded Product Owner acceptance of final Family 01 v0.4, approved pilot template handoff in `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`, updated README/backlog. G-01–G-13 remain open. Frozen review package at `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` (2026-12-28).
- **`PD-F02-001`** — Family 02 document development. **`ACCEPTED`** on 2026-12-28 (“aceptada opcion A, commitea y pushea”) following independent review verdict `APPROVED WITH MINOR FINDINGS`; Family 02 v0.1 accepted with R-01 recorded as non-blocking, not applied. Execution created `docs/catalog/02-troposphere-and-atmosphere.md` v0.1 (24/24 concepts; 20 source keys; 192 `EVIDENCE-NOT-ASSESSED` capability cells; F02-G-01–F02-G-14) and `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`.
- **`PD-F02-002`** — Independent review of Family 02 document. **`ACCEPTED`** on 2026-12-28 (“aceptada opcion A, commitea y pushea”) with review report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, verdict **`APPROVED WITH MINOR FINDINGS`** (minor non-blocking R-01 recorded, not applied; no Critical/Major; IN-01–IN-05 informational). Report not Product Owner acceptance; Product Owner decision recorded on 2026-12-28.
- **`PD-EVID-001`** — Evidence framework discovery and outline. **`ACCEPTED`** on 2026-12-28 (“1) aprobado”): Product Owner approved `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` (outline, EVID-G-01–EVID-G-13 gap analysis, drafting plan); no framework document created.
- **`PD-EVID-002`** — Draft Scientific Evidence Framework. **`ACCEPTED`** on 2026-12-28 (“1) aceptado 2) aprobados 3) commitea y pushea”) following independent review verdict `APPROVED WITH MINOR FINDINGS` and v0.2 editorial revision; §14.1 vocabularies/decisions approved; final framework SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`; `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`; no EVD/MOD/SIG/OBS/MET instances; R2/R5/R8/open research remain.
- **`PD-EVID-003`** — Independent review and Product Owner acceptance of Scientific Evidence Framework. **`ACCEPTED`** on 2026-12-28; review report `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, verdict **`APPROVED WITH MINOR FINDINGS`** (R-01–R-04 Minor; applied in framework v0.2; no Critical/Major; IN-01–IN-05 informational); accepted as review deliverable with framework v0.2.

No task is currently `IN_PROGRESS`, `REVIEW` or `BLOCKED`. Open gaps G-01–G-13, F02-G-01–F02-G-14, EVID-G-01–EVID-G-13 and open research R2/R5/R8/OD7 remain documented in Family 01 §8, Family 02 §8, `PD-EVID-001` outline, framework, review report and associated reports. Family 01 v0.4, `PD-F01-012`, Family 02 v0.2, `PD-F02-001`, `PD-F02-002`, Scientific Evidence Framework final v0.2 and `PD-EVID-001`/`PD-EVID-002`/`PD-EVID-003` are accepted; §14.1 vocabularies/decisions approved. Families 03–07 and other EPIC tasks remain `BACKLOG` pending explicit Product Owner authorization. The governance-update implementation task is `ACCEPTED` by the Product Owner (2026-12-28).


### J.3 Dependency observations

- Dependency graph is acyclic: all Family 01 concept work packages depend on `PD-F01-001/002`; integration/drafting/QA/review follow in order; remediation `PD-F01-013` depends on `PD-F01-011` (v0.2 result `REQUIRES CORRECTIONS` and audit report) and is `ACCEPTED` as a remediation deliverable after independent review; final acceptance `PD-F01-012` depends on `PD-F01-011` and `PD-F01-013`, both satisfied, and is `ACCEPTED` (2026-12-28); `PD-F02-001` depends on `PD-F01-012` (satisfied) and is `ACCEPTED`; `PD-F02-002` depends on `PD-F02-001` and is `ACCEPTED` (report delivered 2026-12-28); Families 03–07 depend on `PD-F01-012`; EPIC-02 discovery `PD-EVID-001` depends on Family 01 handoff and is `ACCEPTED` (2026-12-28); `PD-EVID-002` depends on `PD-EVID-001` and is `ACCEPTED`; `PD-EVID-003` depends on `PD-EVID-002` and is `ACCEPTED` (report delivered 2026-12-28); Family 07 also depends on EPIC-02 discovery; EPIC-04/05 depend on discovery/evidence/provider outcomes.
- `PD-F01-012`, `PD-F02-001`, `PD-F02-002`, `PD-EVID-001`, `PD-EVID-002` and `PD-EVID-003` are `ACCEPTED`; no task is `IN_PROGRESS`, `REVIEW` or `BLOCKED`; `PD-F01-001`–`PD-F01-013` are `ACCEPTED` as task deliverables; the `PD-F01-011` technical verdict on v0.2 remains `REQUIRES CORRECTIONS`; Family 01 v0.4 and Family 02 v0.2 are Product Owner-accepted family documents; Scientific Evidence Framework final v0.2 and `PD-EVID-001` outline are accepted; `PD-DEV-002` is deliberately `DEFERRED`; remaining 17 tasks are `BACKLOG`.

---

## K. Assumptions and decisions requiring Product Owner review

1. **Authorization/priority assumptions:** `PD-F01-001`–`PD-F01-010` were accepted by the Product Owner on 2026-12-23; Family 01 draft v0.2 remains the accepted author-QA review baseline. On 2026-12-28 the Product Owner accepted the `PD-F01-011` audit deliverable and recorded a process exception: Grok 4.7 is ratified as the independent technical reviewer for that cycle, although the original designation named ChatGPT. The technical verdict on v0.2 remains `REQUIRES CORRECTIONS`. The same day the Product Owner accepted `PD-F01-013` on `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md`, verdict `APPROVED WITH MINOR FINDINGS`, with non-blocking editorial observations R-01 and R-02. The Product Owner then authorized and `PD-F01-012` executed (2026-12-28): R-01/R-02 applied in Family 01 v0.4, final Family 01 acceptance recorded, template handoff approved; independent OpenCode review completed with verdict `APPROVED WITH MINOR FINDINGS` and `PD-F01-012` accepted by the Product Owner on 2026-12-28 (“aceptada opcion A”) with IR-01/IR-02 recorded as non-blocking. The Product Owner then authorized “vamos con 1 y 2, en ese orden” (2026-12-28): `PD-F02-001` executed and is `REVIEW` (Family 02 draft v0.1); `PD-EVID-001` executed, its outline approved, and the task accepted (“1) aprobado”).

The Product Owner then authorized “2) autorizado” (2026-12-28) for preparation of the frozen review package for `PD-F02-002` and independent review of Family 02; independent OpenCode review report delivered at `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` with verdict **`APPROVED WITH MINOR FINDINGS`** (minor non-blocking R-01; no Critical/Major; IN-01–IN-05 informational). On 2026-12-28 the Product Owner accepted option A (“aceptada opcion A, commitea y pushea”): `PD-F02-001` and `PD-F02-002` are `ACCEPTED`; Family 02 v0.1 accepted with R-01 recorded non-blocking, not applied; optional v0.2 editorial cleanup requires separate authorization.

On 2026-12-28 the Product Owner authorized “autorizado PD-EVID-002”: `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1 and `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md` were created, submitted in `REVIEW`, not accepted; proposed vocabularies/decisions ([Proposed] verification scope, EV levels, CLAIM statuses, metric register, review cadence) require Product Owner approval. On 2026-12-28 the Product Owner instructed “adelante”: Family 02 v0.2 acceptance committed/pushed and `PD-EVID-003` review package prepared (`docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md`). Independent review report `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` was delivered with verdict **`APPROVED WITH MINOR FINDINGS`** (R-01–R-04 Minor recorded, no Critical/Major; IN-01–IN-05 informational); `PD-EVID-003` is `REVIEW` pending explicit Product Owner decisions on the review, framework acceptance and proposed vocabularies/§14.1 items. On 2026-12-28 the Product Owner instructed “autorizo una v0.2 que los aplique”: `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 editorial revision applied R-01–R-04 (submission SHA-256 `5ba01fccb27143dcd6b22a029925120619ac19da3f65f4b0e47362f59968a501`). On 2026-12-28 the Product Owner decided “1) aceptado 2) aprobados 3) commitea y pushea”: framework final v0.2 accepted (SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`), `PD-EVID-002`/`PD-EVID-003` accepted, and §14.1 vocabularies/decisions 1–6 approved (VERIFY-/EV-/CLAIM- vocabularies with non-inference condition; EVD operational representation within Catalog fields/Family 07 coordination; framework-owned validation metric register/protocol approval; claim-specific review date/event trigger; category-5 supporting-only with bias disclosure; framework amendment review/PO approval process). R2/R5/R8/OD7 tracking and open research remain. Other open gaps G-01/G-06/G-07/G-13 (and cross-family G-04/G-10), Family 02 gaps F02-G-01–F02-G-14, EVID-G-01–EVID-G-13 remain pending; Catalog baseline acceptance, Product Brief approval and `DEVELOPMENT_BACKLOG.md` relationship remain as recorded below.
2. **Catalog acceptance status:** The Catalog exists as canonical baseline v1.0; Phase 2.3.7 independent closure audit returned ACCEPTED WITH MINOR FINDINGS and Phase 2.3.8 documentation cleanup closed those minor items, but no separate Product Owner acceptance of Catalog/Phase 2.3 closure is recorded in the repository. Confirm whether Product Owner accepts the Catalog baseline as-is; authorization of pilot gates `PD-F01-001`/`PD-F01-002` does not itself record Catalog acceptance.
3. **Product Brief status:** The Product Brief remains Draft for Product Owner Approval; confirm product decisions/assumptions and whether Family 01 work should treat it as current baseline or await final Product Owner approval.
4. **Relationship to planned `DEVELOPMENT_BACKLOG.md`:** This backlog is the project work-management source of truth; `DEVELOPMENT_BACKLOG.md` remains planned for future subordinate implementation-work ordering. Confirm that interpretation or direct a different governance relationship.
5. **Family work sequencing:** Family 01 is prioritized as the pilot; Families 02–07 and EPIC-02–05 are proposed as later rolling-wave work. Confirm sequencing and whether work outside Family 01 should be scheduled earlier.

---

## L. Planning QA record

- **Task IDs:** 36 unique task IDs; prefixes match epics; no duplicate IDs; no ID reuse/renumbering.
- **Dependencies:** acyclic graph; every dependent task references existing task IDs; no cycles.
- **Statuses:** only the exact seven statuses used; `PD-F01-001`–`PD-F01-013` are `ACCEPTED` as task deliverables by explicit Product Owner decision; the `PD-F01-011` technical verdict on v0.2 remains `REQUIRES CORRECTIONS`; `PD-F01-013` verdict is `APPROVED WITH MINOR FINDINGS`; `PD-F01-012` is `ACCEPTED` (2026-12-28) with IR-01/IR-02 recorded as non-blocking minor observations; Family 01 v0.4 accepted as final Family Document under `PD-F01-012`; `PD-F02-001` is `ACCEPTED` (2026-12-28; Family 02 v0.2 final accepted); `PD-F02-002` is `ACCEPTED` (2026-12-28; review report verdict `APPROVED WITH MINOR FINDINGS`); `PD-EVID-001` is `ACCEPTED` (2026-12-28, outline approved); `PD-EVID-002` is `ACCEPTED` (2026-12-28; framework final v0.2 accepted, §14.1 items 1–6 approved); `PD-EVID-003` is `ACCEPTED` (2026-12-28; review report delivered/verified, verdict `APPROVED WITH MINOR FINDINGS`, R-01–R-04 applied in v0.2); `PD-DEV-002` is `DEFERRED`; remaining 17 tasks are `BACKLOG`; no task is `IN_PROGRESS`, `REVIEW` or `BLOCKED`. No task is accepted except those explicitly accepted by the Product Owner.
- **Priorities:** only P0–P3 used; no P0/false critical blocker; priority does not override dependencies/approval.
- **Family 01 coverage:** 30 canonical IDs from Catalog §10.2 partition exactly once across `PD-F01-003`–`PD-F01-007` (6 + 9 + 6 + 5 + 4 = 30); no duplicates/omissions (verified by independent count against Catalog).
- **Remaining families:** Family 02–06 task scopes reference Catalog §10.2 counts (24/45/8/9/13) and planned `docs/catalog/` documents; Family 07 references Catalog §13.3 planned scope and EPIC-02 coordination; no invented scientific content.
- **Authority:** backlog does not modify Product Brief/Catalog/Family Documents; no product/architecture/stack/MVP decisions invented; planned documents not represented as existing.
- **Family 01 WP outputs:** all 30 canonical IDs are partitioned exactly once across `PD-F01-003`–`PD-F01-007` outputs (6 + 9 + 6 + 5 + 4); each entry carries the template sections, four-way applicability, source-key/role lines consistent with Catalog, and explicit limitations/pending statuses; all capability cells `EVIDENCE-NOT-ASSESSED`; no new scientific sources or validation claims.
- **Family 01 integration:** `PD-F01-008` matrix/QA passed 30/30 ID coverage, exact name/role/status/source consistency, 26/26 source-key resolution, no cross-WP contradictions; gaps G-01–G-13 visible; Family 01 draft created via `PD-F01-009` and author-QA-corrected (v0.2) via `PD-F01-010`.
- **Family 01 draft (`PD-F01-009`):** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` has 30/30 exact primary IDs, matching Catalog names/roles/statuses/source/role strings, all 17 entry fields, 26/26 source keys resolved, 30×8 capability cells `EVIDENCE-NOT-ASSESSED`, anchors/index/links/tables valid; G-01–G-13 visible; no Catalog/Product Brief changes.
- **Family 01 author QA (`PD-F01-010`):** QA-01–QA-09 corrected in draft v0.2 (including `IARU-BAND-PLANS` source-register accuracy, §7.2 table/role annotations, explicit Catalog-typed relationship statements/limitations, README front-matter links, stale wording/status alignment); all 30/30 ID/source/template/capability/Markdown checks pass; report `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` and draft v0.2 accepted by Product Owner 2026-12-23 as review baseline; residual R-01 broader Catalog/AGENTS/root README planned-wording drift remains outside scope; no independent review performed.
- **Markdown:** headings/lists/tables valid; no internal links to nonexistent present files.
- **Family 01 remediation (`PD-F01-013`):** authorized exclusively by Product Owner 2026-12-23; priority P1; depends on `PD-F01-011` result `REQUIRES CORRECTIONS` and audit report; baseline package verified before edits (D-01–D-05 recorded in execution report); execution completed 2026-12-23; revised draft v0.3 SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3`; QA checks: 30/30 exact IDs/names/roles/statuses/source strings, 26/26 source-key resolution, 240/240 capability cells `EVIDENCE-NOT-ASSESSED`, G-01–G-13 open, F-01–F-14 dispositioned, Markdown/tables/links valid; 26 official ITU-R PDFs retrieved with targeted clause inspection (§5.1) and G-01 remains open; no Catalog/Product Brief/taxonomy/status/source change. Product Owner accepted the remediation deliverable on 2026-12-28 on `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md`, verdict `APPROVED WITH MINOR FINDINGS`. Non-blocking editorial observations, not executed in `PD-F01-013` (subsequently applied in Family 01 v0.4 under `PD-F01-012`): R-01 (replace “B9 states no propagation mechanism” with “B9 does not specify a propagation mechanism”) and R-02 (replace “Full-text remediation verification record” with “Targeted source-clause verification record” and align G-13 to targeted clause review). These are distinct from the `PD-F01-010` residual about planned-wording drift. Accepting `PD-F01-013` is not formal acceptance of the final Family 01 document.
- **Family 01 independent review (`PD-F01-011`):** report `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` delivered; technical verdict on v0.2 remains `REQUIRES CORRECTIONS` (Major F-01–F-03, Minor F-04–F-11, informational F-12–F-14). Product Owner accepted the audit deliverable on 2026-12-28 and ratified Grok 4.7 as the independent technical reviewer for this cycle, as a process exception to the original ChatGPT designation. That acceptance does not change the v0.2 verdict.
- **Family 01 acceptance/template handoff (`PD-F01-012`):** authorized by Product Owner 2026-12-28 (“commitea y pushea, autorizada PD-F01-012”); baseline v0.3 SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` verified before edits; R-01/R-02 applied in v0.4; final Family 01 v0.4 SHA-256 `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`; checks: 30/30 canonical entries/fields, 30 capability lines all `EVIDENCE-NOT-ASSESSED`, 26 source keys unchanged/resolved, G-01–G-13 open, markdown/tables/links checked; acceptance/handoff record `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; README/backlog updated; no Catalog/Product Brief changes; frozen review package prepared at `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` (2026-12-28, SHA-256 `74bdd1282a6c3c853f3bd7f85a0eb86bf1b2bba836d182593b497e71e9381005`); independent internal review completed in separate OpenCode session; report `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `b23d647ed75f6b3b958f42d3523f2629510a79bc63fb744d17fe9e48da82b6de`), verdict `APPROVED WITH MINOR FINDINGS`; minor non-blocking findings IR-01 (backlog §K wording qualifying R-01/R-02 not executed in `PD-F01-013`) and IR-02 (Family 01 Appendix A heading says “this draft”; optional later editorial cleanup), no Critical/Major; Product Owner accepted `PD-F01-012` on 2026-12-28 (“aceptada opcion A”) → `ACCEPTED`; findings recorded, not applied.
- **Operating-model governance update (2026-12-28):** Product Owner adopted OpenCode-default independent review and authorized minimal governance changes to `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`; created `docs/INDEPENDENT_REVIEW_TEMPLATE.md`; generalized `.opencode/agents/propagation-reviewer.md` for task-independent use and prepared only that file for Git tracking; added §D.6 applicability/state-transition rules and historical-exception note; updated `PD-F01-012` definition without changing its `REVIEW` status or existing task states; no Family 01/Catalog/Product Brief/historical report modifications. The governance-update implementation task was accepted by the Product Owner on 2026-12-28; the governance update was subsequently committed and pushed per Product Owner instruction.
- **Family 02 draft (`PD-F02-001`):** executed 2026-12-28 under Product Owner authorization “vamos con 1 y 2, en ese orden”; created `docs/catalog/02-troposphere-and-atmosphere.md` v0.1 (24/24 canonical IDs, names/roles/statuses/source strings matching Catalog §10.2; 20/20 unique source keys resolved; 24×8=192 capability cells `EVIDENCE-NOT-ASSESSED`; gaps F02-G-01–F02-G-14; 24 anchors/links valid) and `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md`; v0.1 SHA-256 `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109`; README/backlog updated; no Catalog/Product Brief/Family 01/historical-report changes; submitted in `REVIEW`; independent review `PD-F02-002` completed with verdict `APPROVED WITH MINOR FINDINGS`; Product Owner accepted `PD-F02-001` and Family 02 v0.1 on 2026-12-28 with R-01 recorded non-blocking. Editorial cleanup v0.2 authorized 2026-12-28 (“vamos con 1 y 2 por ahora”): applied R-01 (`realized_by`), IN-02, IN-03; updated review metadata/§11; no IDs/roles/statuses/sources/capability/gap changes; v0.2 accepted by Product Owner 2026-12-28 (“vamos con 1, aceptada Family 02 v0.2”); final SHA-256 `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f`. Backlog §L IR-01 wording clarified (not executed in `PD-F01-013`; applied in Family 01 v0.4 under `PD-F01-012`); Family 01 IR-02 not applied.
- **Evidence framework discovery (`PD-EVID-001`):** executed 2026-12-28 under Product Owner authorization “vamos con 1 y 2, en ese orden”; created `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` (outline, inputs/gap analysis EVID-G-01–EVID-G-13, scope cross-check and drafting plan; SHA-256 `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6`); no `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` created; no Catalog/Product Brief changes; README/backlog updated; submitted in `REVIEW`; Product Owner approved outline and accepted `PD-EVID-001` on 2026-12-28 (“1) aprobado”); `PD-EVID-002` remains `BACKLOG` pending explicit authorization.
- **Family 02 independent review (`PD-F02-002`):** authorized 2026-12-28 (“2) autorizado”); prepared `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md` (frozen manifest/SHA-256; scope/checklist; verification limits; self-contained second-session prompt); independent review completed in separate OpenCode session (reviewer model Grok 4.7, not author; report `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, SHA-256 `bdcfd67e8f5f3c31bc4b0148db01c510a8275763b406a91a000a030400d0dcf7`); verdict `APPROVED WITH MINOR FINDINGS`; all 8 manifest hashes matched; 24/24 concepts, 20 source keys, 192 capability cells, 14 gaps verified; minor non-blocking R-01 (`CON-TROPOSPHERIC-LAYER-REFLECTION` education note uses `realizes_by` instead of `realized_by`; not applied; correction requires authorized version increment); IN-01–IN-05 informational; no Critical/Major; Product Owner accepted `PD-F02-001`/`PD-F02-002` and Family 02 v0.1 on 2026-12-28 (“aceptada opcion A, commitea y pushea”) with R-01 recorded non-blocking; optional v0.2 editorial cleanup requires separate authorization.
- **Scientific Evidence Framework draft (`PD-EVID-002`):** authorized 2026-12-28 (“autorizado PD-EVID-002”); created `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.1 (SHA-256 `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b`) and `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`; no EVD/MOD/SIG/OBS/MET instances or Catalog/Product Brief changes; README/backlog updated. On 2026-12-28 Product Owner instruction “autorizo una v0.2 que los aplique” authorized editorial revision: v0.2 applied R-01 (Catalog §6 `CON-PATH-*` separation), R-02 (status non-inference rule/§14.1 condition), R-03 (availability vs `EVIDENCE-NOT-ASSESSED`), R-04 (reference corrections + Appendix D revision history). On 2026-12-28 Product Owner decision “1) aceptado 2) aprobados 3) commitea y pushea”: framework final v0.2 accepted (`docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, SHA-256 `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c`); §14.1 vocabularies/decisions 1–6 approved (VERIFY-/EV-/CLAIM- vocabularies with non-inference condition; EVD operational representation; framework-owned validation metric register/protocol approval; claim-specific review date/event trigger; category-5 supporting-only; framework amendment process); `PD-EVID-002` accepted; no scientific validation/provider/implementation claim; R2/R5/R8/open research remain.
- **Scientific Evidence Framework independent review (`PD-EVID-003`):** Product Owner instruction “adelante” 2026-12-28 authorized progress; prepared `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md`; independent review report delivered `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `90b1f1becc72af9fed66c52e8217621a1e587597b5e3cf85841744b62684b37e`), verdict `APPROVED WITH MINOR FINDINGS`; all 8 manifest hashes matched; R-01–R-04 applied in framework v0.2; no Critical/Major; IN-01–IN-05 informational; product owner decision “1) aceptado 2) aprobados 3) commitea y pushea” accepted `PD-EVID-003` on 2026-12-28 and accepted framework v0.2/§14.1 approvals; no task remains `REVIEW`.
