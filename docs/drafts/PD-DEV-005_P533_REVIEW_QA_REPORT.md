# PD-DEV-005 — ITU-R P.533-14 Formal Review QA and Traceability Report

> **Task:** `PD-DEV-005` — Formal bounded review of ITU-R P.533-14 (terms/licence, inputs, basic coherence/test plan)  
> **Epic / Priority:** EPIC-05 — Application Development tasks | P2  
> **Status:** Execution completed 2026-12-29 — formal review report and QA/traceability report submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “autorizo la revisión formal acotada de ITU-R P.533-14 (términos/licencia, entradas necesarias y plan de coherencia/pruebas básicas)” 2026-12-29.  
> **Dependencies / inputs:** `PD-DISC-002` `ACCEPTED`; `PD-DISC-003` `ACCEPTED` + decision record; `PD-DEV-003` `ACCEPTED`; `PD-PROV-002` `ACCEPTED`; `PD-DEV-004` report submitted in `REVIEW` (not accepted; used as background input under direct Product Owner authorization).  
> **Deliverables:** (1) `docs/drafts/PD-DEV-005_ITU_R_P533_14_FORMAL_METHOD_TERMS_REVIEW.md`; (2) this QA/traceability report.  
> **Verification limitations:** Author-side official-document review and author QA only; P.533-14 PDF/landing page, ITU Terms/Copyright and WP 3M page accessed 2026-12-29; no provider/method selection, no provider due diligence dossiers, no legal advice/licence clearance, no permissions requested from ITU, no API/account/software execution; ITU-R-HF_14.3.zip archive listing inspected (not extracted/executed); nested package contents/licence files not inspected; no benchmarks/prototypes/tests, no validation results/claims, no user research. No independent review performed; backlog §D.6 does not mandate independent review for this task unless requested.

## 1. Result

- **Formal review created:** `docs/drafts/PD-DEV-005_ITU_R_P533_14_FORMAL_METHOD_TERMS_REVIEW.md` — draft v0.1, SHA-256 `2f3491d0d89398b4187092278cd073292f6606ed7201981e7a2e6fbc0fb825df` (112 lines, 28,657 bytes, 8 Markdown tables).
- **Status:** Draft for review — submitted in `REVIEW`; not `ACCEPTED`; preliminary review only.
- **Scope delivered:** Official P.533-14 status/scope/method/limits from PDF; official terms/copyright/WP 3M software evidence; required input/dependency inventory (path/geometry, time/season, R12/indices/P.1239/P.371, 2–30 MHz frequency, power/antenna/noise/required SNR and digital parameters; required vs optional context/observations); preliminary terms/licence/permission questions; basic coherence/test plan T-01–T-08; blockers/conditions/next steps.
- **Outcome:** P.533-14 is a technically credible documented HF circuit-prediction method candidate for the MVP-A scope (2–30 MHz skywave, MUF/field strength/SNR/LUF/reliability); **not selected/supported/licensed/validated**. Formal ITU terms/licence/implementation/distribution clearance is an unresolved gate before implementation/integration/public release; referenced ITU maps/data/software terms also need review. No technical blocker to preparing the basic test plan; no code/tests executed.
- **No premature decisions/claims:** No provider/method selected/supported/integrated/ranked; no `INTEGRATION-*`/`MOD`/`OBS`/`EVD` records; no provider dossier/status; no legal advice/permission/clearance; no accuracy/confidence/validation claim; no architecture/stack/code/implementation; no Product Brief/Catalog/Family/SEF/Provider Strategy/Functional Specification/decision-record/PD-DEV-004 edits.

## 2. Task scope and evidence traceability

| Required scope item | Where addressed | Result |
| --- | --- | --- |
| Official ITU-R P.533-14 identification/scope | §1, §2 S-01–S-03, §3 | Verified from official landing page, TOC, English PDF (28 pages): P.533-14 (08/2019), in force Main, free download, 2–30 MHz Annex 1 skywave method, monthly median MUF/field strength/receiver power/SNR/LUF/reliability, path-density regimes, equatorial evening caveat |
| Terms/licence review | §1, §2 S-04–S-06, §4 | Official ITU Terms/Copyright and PDF copyright statement reviewed; free download not open licence; restrictions on modify/reproduce/distribute/commercial/derivative; permission contact `jur@itu.int`; software “as is”; no explicit software licence found on WP3M page; archive listing inspected (nested archives, Windows bins/DLLs, Linux `.so`; no standalone top-level licence/readme listed); nested contents/licence not inspected; no legal advice |
| Required inputs/dependencies | §3 | User/path/time/R12/frequency/power/antenna/noise/required-SNR/digital params mapped; referenced P.1239/P.371/P.372/P.373/P.842/P.1057/BS.705 dependencies identified; optional context/observation separated; missing-input handling/no invented defaults specified |
| Basic coherence/test plan | §5 T-01–T-08 | Deterministic geometry/units/time, scope/input validation, 7k/9k transition, internal coherence, reliability bounds, version/reproducibility, optional lawfully permitted reference comparison, optional observation comparison; no validation claim/code/tests |
| Blockers/conditions/next steps | §6 | Terms/licence gate; input/data/software conditions; validation open; architecture/implementation separate authorization; advisory options permission/legal review/alternative method/pause |
| Authority boundaries | Header/§1/§6/§7 | No method/provider selection, no provider due diligence/status, no legal conclusion, no architecture/stack/code, no validation claim, no Catalog/Family/SEF/Provider/Product/Brief edits |

## 3. Evidence register for this task

| Source | Access/use | Limit |
| --- | --- | --- |
| ITU-R P.533-14 landing page `https://www.itu.int/rec/R-REC-P.533-14-201908-I/en` | Accessed 2026-12-29; verified title/approval/status/format links/updated date | Public page snapshot; terms may change; free download not licence |
| ITU-R P.533-14 English PDF `.../R-REC-P.533-14-201908-I!!PDF-E.pdf` (28 pages) | Retrieved 2026-12-29 to temporary external workspace; text-extracted and reviewed (scope, considering/recommends, Annex 1 §§1–10, Attachment 1) | No redistribution of PDF in repo; full-text reading for review only; legal terms remain ITU copyright |
| ITU-R P.533-14 TOC | Accessed 2026-12-29; verified section structure | Navigation only |
| ITU Website Terms of Use & ITU Copyright/Disclaimer pages | Accessed 2026-12-29; verified copyright/permission restrictions/contact | Not legal advice; publication-specific terms may differ |
| ITU-R WP 3M Software/Data/Validation page | Accessed 2026-12-29; verified P.533 software entries ITURHFPROP 14.3/REC533, “as is” disclaimer, validation list lacking P.533 | Page snapshot may change |
| ITU-R-HF_14.3.zip archive listing | Downloaded 2026-12-29 to temporary external workspace; listing inspected without extraction/execution: 773,883,066 bytes; nested `.tar.gz`/`.zip` archives, Windows executables/DLLs, Linux `libp533.so`/`libp372.so`; no standalone top-level licence/readme listed | Nested package contents/licence not inspected; no platform/function test; no redistribution |
| Repository inputs (`PD-DEV-004`, `PD-DEV-003`, `PD-DISC-002`, decision record, Provider Strategy, SEF v0.2, Catalog/Families, Product Brief, AGENTS/backlog/README) | Used for context/requirements/governance; no changes to those documents | Their recorded limits/open items apply |

## 4. Verification and QA performed

- **Boundary checks:** no provider/method selected/supported/integrated; no provider status/dossier/`INTEGRATION-*` assignment; no legal advice/licence clearance or permission claim; no code/tests/architecture/stack/implementation; no planned Architecture/ADRs/Roadmap/Development Backlog created; no edits to Product Brief/Catalog/Families/SEF/Provider Strategy/Functional Specification/decision record/PD-DEV-004 reports; no temporary PDFs placed in repo.
- **Evidence checks:** all claims tied to official pages/PDF sections or accepted repository records; “free download” distinguished from licence; software “as is”/no explicit licence/package uninspected recorded; validation statement attributed to P.533 considering clause with no numeric accuracy claimed; absence of P.533 validation example on reviewed WP3M page described as absence on that page only; no invented permission/accuracy/fixtures.
- **Test-plan checks:** T-01–T-08 described as proposed basic coherence/reproducibility tests, not scientific validation; no test executed/pass claimed; reference/observation comparisons conditional on lawful access; missing inputs/material assumptions explicitly rejected/no invented defaults; test coverage ≠ validation statement included.
- **Markdown QA:** 8 tables parsed with consistent column counts (0 malformed); local relative links resolve; no placeholder HTML comments; UTF-8; `git diff --check` clean (verified after README/backlog bookkeeping).
- **Protected-baseline checks:** Product Brief, Catalog, Families 01–07, SEF v0.2, Provider Integration Strategy, Technical Discovery, Functional Specification, MVP decision record, PD-DEV-001/003/004 reports and accepted artifacts unchanged by this task; `LICENSE` unchanged.
- **Bookkeeping:** `docs/README.md` indexes formal review/QA; `docs/PROJECT_BACKLOG.md` registers `PD-DEV-005` in `REVIEW`, event log, task index/summaries/history; task counts become 36 `ACCEPTED`, 2 `REVIEW` (`PD-DEV-004`, `PD-DEV-005`), 0 `BACKLOG`, 1 `DEFERRED`; task IDs 38→39; no other task status change.

## 5. Limitations and unresolved items

- **Licence/legal gate unresolved:** ITU terms restrict reproduction/modification/distribution/derivatives/commercial use without written permission; no permission requested/granted; GPL-3.0 compatibility and use of referenced ITU maps/data/software are unresolved; obtain legal review/written clarification before implementation/distribution; alternatives if not acceptable.
- **Software/reference package unknown:** ITURHFPROP 14.3 archive listing inspected but nested package/licence files not inspected; REC533 terms not reviewed; archive listing shows Windows executables/DLLs and Linux `.so` libraries but platform/function untested; no execution/reference comparison; `PD-DEV-002` remains `DEFERRED`; architecture/ADR phase not authorized.
- **Input/data availability terms unknown:** P.1239/P.371/P.372/P.842/P.1057/BS.705 maps/data and R12/indices sources not acquired/licensed; exact minimal input subset depends on chosen output set; no provider/data source selected; no fabricated defaults.
- **Scientific/validation limits:** P.533-14 is monthly-median/climatological; equatorial evening distortions not fully accounted; antenna/performance assumptions matter; no accuracy/validation results; P.533 validation examples not found on reviewed WP3M page (absence there only); basic tests not run; R5/R8/R9 remain open.
- **No user/provider evidence:** 0 participants/user evidence; no provider due diligence; no benchmark; open OD/A/R items preserved; no independent review (author QA only); Product Owner acceptance pending.

## 6. Files changed and handoff

- **Created deliverables:** `docs/drafts/PD-DEV-005_ITU_R_P533_14_FORMAL_METHOD_TERMS_REVIEW.md` (SHA-256 `2f3491d0d89398b4187092278cd073292f6606ed7201981e7a2e6fbc0fb825df`); `docs/drafts/PD-DEV-005_P533_REVIEW_QA_REPORT.md` (this report).
- **Updated indexes/bookkeeping:** `docs/README.md` (PD-DEV-005 review/QA rows/overview); `docs/PROJECT_BACKLOG.md` (`PD-DEV-005` registered/submitted in `REVIEW`, event/task/summary/history; task ID count updated; no other task status change; `PD-DEV-002` remains `DEFERRED`; `PD-DEV-004` remains `REVIEW`).
- **Unmodified authorities/artifacts:** Product Brief, Catalog, Families 01–07, SEF, Provider Integration Strategy, Technical Discovery, Functional Specification, MVP decision record, PD-DEV-001/003/004 reports/QA, prior reports, `AGENTS.md`, `LICENSE`.
- **Status/handoff:** `PD-DEV-005` `REVIEW`, not accepted; no method/provider selected, no legal/licence clearance, no implementation/architecture/stack/test execution authorized. Next Product Owner decision: review/accept formal review or request corrections; then decide whether to pursue written ITU permission/legal review, evaluate alternative documented methods with clearer licensing, or pause method selection; any architecture/ADR phase or `PD-DEV-002` implementation requires separate explicit authorization. No commit/push performed for this task.
