# PD-F01-013 — Family 01 Remediation QA Report

> **Task:** `PD-F01-013` — Family 01 remediation for `PD-F01-011` independent review findings  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — submitted in `REVIEW`; **not `ACCEPTED`** (author-side QA is not independent review or acceptance).  
> **Date:** 2026-12-23  
> **Authority:** `docs/PROJECT_BACKLOG.md` (task acceptance criteria); `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`; `docs/PROPAGATION_CATALOG.md` v1.0 (§2.3, §6.2, §10.1–§10.4, §11, §12, §13.2–§13.4); approved template `PD-F01-002`; `docs/PRODUCT_BRIEF.md`.  
> **Artifact QA'd:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` Draft v0.3 (2026-12-23).  
> **Baseline v0.2 SHA-256 (verified before edits):** `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`  
> **Revised v0.3 SHA-256 (computed after final remediation edits):** `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3`  
> **Document class:** Author-side remediation QA report and reproducible check record. It is **not** the independent review, scientific validation, capability assessment or Product Owner acceptance.

## 1. Scope, method and independence

- **Scope:** Author-side remediation QA of the Family 01 draft v0.2 → v0.3 against the `PD-F01-011` findings F-01–F-14, Catalog §10.2/§12, the approved template/fields, evidence/status discipline and Markdown/link/table integrity. No new research task, source register change, taxonomy/ID/role/status change, linked-entity record or validation claim is made.
- **Method:** (1) Verified baseline package/artifact hashes and recorded D-01–D-05 discrepancies in the execution report before editing. (2) Retrieved official ITU-R PDFs for all 26 Family 01 source keys and extracted text; inspected targeted scope/method clauses relevant to the findings. (3) Applied source-grounded corrections in the draft and recorded every finding in `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md`. (4) Ran deterministic parser/consistency checks against Catalog §10.2/§12 and local link/anchor/table checks; recomputed v0.3 SHA-256. (5) Recorded residual limits and open gaps without closing them.
- **Independence:** This QA was performed by the remediation author/OpenCode, not by a new independent reviewer. A new independent review (reviewer not author) and Product Owner acceptance remain required; `PD-F01-012` remains `BACKLOG` and not started.
- **Source verification class:** Official PDFs were retrieved and targeted clauses were inspected (see draft §5.1 and remediation register §3). This is **not** exhaustive clause-by-clause, annex or equation verification; G-01 remains open. No source PDF contents are represented as a validated amateur prediction method.

## 2. Baseline and final integrity verification

| Artifact | Expected / recorded reference | Recomputed SHA-256 / status | Result |
| --- | --- | --- | --- |
| Family 01 draft v0.2 (audited baseline) | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` (verified before remediation edits; execution report §1.1) | Recomputed 2026-12-23 before edits: `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` | **MATCH** |
| `PD-F01-010` author QA report | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | Recomputed 2026-12-23: `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | **MATCH** (preserved unchanged) |
| `PD-F01-011` independent review report | Present; verdict `REQUIRES CORRECTIONS` | Recomputed 2026-12-23: `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | **PRESENT / unchanged** |
| `PD-F01-008` integration matrix | Present | Recomputed 2026-12-23: `bcbde1eb013fd67984be2165a8aa2b2f0739ca520038f4ba4e7bcae941f10d80` | **PRESENT / unchanged** |
| Family 01 draft v0.3 (remediated artifact) | Current file | Recomputed after final remediation edits: `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` | **RECORDED**; baseline-to-revised revision authorized; full manifest in `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` |
| `PD-F01-013` remediation register | Current file | SHA-256 recorded in final manifest/QA execution outputs | **CREATED** |
| `PD-F01-013` remediation QA report (this file) | Current file | SHA-256 recorded in final manifest | **CREATED** |
| `PD-F01-013` execution report | Current file | SHA-256 recorded in final manifest | **UPDATED/COMPLETED** |
| Frozen review package | `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md` | SHA-256 recorded in final manifest | **CREATED** |

**Baseline discrepancy log (recorded before edits; full detail in execution report §1.2):** D-01 expected v0.2 frozen status lag (reviewer F-12) reconciled in v0.3; D-02 reviewer-identity/designation discrepancy recorded, not resolved (F-14 for Product Owner); D-03 v0.2 review report did not recompute hash, remediation independently verified match; D-04 historical QA/matrix notes retained for traceability; D-05 baseline defects correspond to F-01–F-11/G-01–G-13 findings. No pre-edit document mismatch was found.

## 3. Final QA checklist (after v0.3 remediation)

| Check | Result | Evidence / method |
| --- | --- | --- |
| Canonical Family 01 IDs as primary entries | **PASS** | Automated parse of Catalog §10.2 vs draft: 30/30 exact `CON-*` IDs, each primary entry once; no missing/extra/duplicate; partition 6 + 9 + 6 + 5 + 4 = 30 preserved |
| Preferred names / roles / knowledge statuses | **PASS** | 30/30 exact match for preferred English name, roles and knowledge status against Catalog §10.2, including `Research-pending; research_pending (site-dependent; direct source required)` for `CON-NEAR-GROUND-PROPAGATION`; no `Provisional` Family 01 row |
| Exact source/role strings | **PASS** | 30/30 entry `Source references and role labels` strings exactly match Catalog §10.2, including `pending` row; no role/source string rewrite |
| Source-key resolution and coverage | **PASS** | 26 unique canonical Family 01 keys in draft §5/§10/§5.1 and source table; all resolve in Catalog §12; no new/unregistered source key; 26 official ITU-R PDFs retrieved and identified in §5.1 (11 individually tabulated + 15 remaining list, all canonical `ITU-P.*` keys) |
| Template field groups | **PASS** | All 18 checked label groups present in every one of 30 entries (17 template field groups plus the explicit typed-relationships field), and all four applicability sub-items 1–4 present in all 30 |
| Capability cells | **PASS** | Draft §6 matrix has 30 rows × 8 capability columns = 240 cells, all `EVIDENCE-NOT-ASSESSED`; every entry's capability line lists all 8 `CAP-*` tokens with shared explicit `all **EVIDENCE-NOT-ASSESSED**`; no capability/validation upgrade |
| Gaps G-01–G-13 integrity | **PASS** | All 13 rows present in §8.1 and remain open; G-01/G-06/G-13 updated with verified scope limits without closure; G-02 pending status preserved; G-05/G-07/G-09/G-10/G-11/G-12 preserved; no silent gap closure |
| Finding closure completeness F-01–F-11 | **PASS** | All 11 findings have finding-by-finding disposition and source/limit evidence in remediation register §1–§2; all corrected in draft v0.3; Major F-01–F-03 resolved as documented; Minor F-04–F-11 corrected |
| Explicit disposition F-12–F-14 | **PASS** | F-12 status lag reconciled in v0.3 §11/metadata; F-13 acknowledged as informational, no invented equations and G-01 remains open; F-14 recorded as unresolved Product Owner reviewer-identity/process decision in register/execution report; none silently resolved |
| Source-verification review | **PASS (targeted)** | Official ITU-R PDFs for all 26 source keys retrieved 2026-12-23; targeted clauses inspected for F-01–F-11 and recorded in draft §5.1/register §2–§3; exhaustive annex/equation audit not claimed (G-01 open) |
| Applicability/model-scope honesty | **PASS** | P.368-10 10 kHz–30 MHz method scope with `<30 MHz` shorthand reconciliation and Recommends 2–3 conditions; P.684-8 overall <about 150 kHz plus method selection and no-use-above caution; P.2108-2 envelope + sub-model ranges; P.833-10 overall 30 MHz–100 GHz with narrower individual models; all labelled model scope, not physical boundaries |
| Catalog/Product Brief/source-register integrity | **PASS** | No changes to `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, source keys/roles/statuses, taxonomy, IDs, roles, capability matrix, linked-entity records or Product Brief; `CON-*`/`CAP-*` tokens in draft resolve to Catalog; `SIG-FIELD-STRENGTH`/`MET-POLARIZATION-MISMATCH-LOSS` remain contextual references only, no `SIG/OBS/MOD/EVD/MET` records created |
| Markdown structure, tables, links and anchors | **PASS** | All Markdown table blocks have consistent column counts; 30 index anchors match primary entry explicit anchors; all local links resolve (`../README.md`, Catalog, Product Brief, docs/drafts reports where linked); no broken local anchor; sections 1–11 + Appendix A present |
| Governance/status alignment | **PASS** | Draft v0.3 declares draft for review, `PD-F01-011` remains `REVIEW`/`REQUIRES CORRECTIONS` (not accepted), `PD-F01-013` execution completed/`REVIEW` (not accepted), `PD-F01-012` `BACKLOG`/not started; no self-acceptance in draft/QA/register; backlog/docs index updated after QA |
| Authorized diff scope | **PASS (author check)** | Changes limited to Family 01 draft v0.3, new remediation register/QA/execution report/frozen package/hash record, and required backlog/README governance index updates; Catalog, Product Brief, accepted historical reports (`PD-F01-010`, `PD-F01-008`, `PD-F01-009`) and `PD-F01-011` report unchanged; no new family documents, code, dependencies or architecture |

## 4. Reproducible check record

- **Hash recomputation command:** `sha256sum docs/catalog/01-fundamentals-terrestrial-and-built-environment.md docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` → values in §2; baseline v0.2 was recomputed before any remediation edit and matched the recorded expected digest (execution report §1.1).
- **Parsed conformance checks (author QA script):** parsed Catalog §10.2 Family 01 table (30 rows: ID, name, roles, scope, source string, status), Catalog §12 registered keys, draft §2 index (30 rows), draft §3 primary entries, draft §5.1 verification table, draft §6 capability matrix, draft §8 gap table and draft §10 reference table. Compared exact IDs/names/roles/statuses/source strings, counted keys/cells, checked required field labels and applicability items 1–4. Result: **0 errors** across 30/30 ID/name/role/status/source checks; 26/26 source-key resolution; 240/240 capability cells; 13/13 gap rows; all tables column-consistent; all local links/anchors resolve.
- **Source-key checks:** draft §5 and §10 key sets equal the 26 Family 01 keys extracted from Catalog §10.2; §5.1 lists all 26 keys with no non-canonical abbreviation; every key occurs in Catalog §12; PDF availability check found 26 official PDFs (>1 KB each) and extracted `.txt` files in the verification workspace for all 26 keys (versions/dates match draft §5.1/§10).
- **Finding traceability checks:** remediation register contains one row each for F-01–F-14 with severity, disposition, primary locations and verification basis; detailed sections exist for F-01–F-14; draft v0.3 contains the required source-grounded corrections (P.368-10 conditions/direct-wave caveat, P.684-8 selection conditions, P.2108-2 three sub-model ranges, B9 no mechanism, B10/B11 interference-specific, B1 infinite extent, P.833-10 overall range/narrower models, P.531-16 Earth-space auroral/polar-cap, C33/P.341-7 coupling definition, P.368-10 10 kHz–30 MHz bound, rewritten 150 kHz caution); `PD-F01-011`/`PD-F01-012` status records updated in §11 and metadata.
- **Table/link/heading checks:** a Markdown table parser counted columns per table row (no inconsistent block found after edits); all local Markdown link targets were resolved relative to the draft and all explicit `#anchor` targets were found; section headings 1–11 and Appendix A present; `docs/README.md` and backlog cross-references checked by author after governance updates.
- **Diff-scope review:** working-tree status checked; changed/created project files are limited to the authorized draft, remediation/QA/execution outputs, frozen package, SHA manifest and `docs/README.md`/`docs/PROJECT_BACKLOG.md` governance records; no Catalog/Product Brief changes; no commits or pushes performed.

## 5. Residual limitations and open decisions (not QA failures)

- **G-01:** exhaustive primary-source clause/annex/equation verification remains open; targeted clauses inspected for the remediation findings are recorded in draft §5.1. No formula or numeric validation claim added.
- **G-02:** `CON-NEAR-GROUND-PROPAGATION` remains `Research-pending`/`research_pending`; P.2108-2 §3.1 is context only, not a direct height-gain definition.
- **G-06/G-13:** general-mechanism breadth for `CON-SCATTERING`/`CON-ABSORPTION` and Catalog §12 P.531-16 absorption wording remain open; a separate governance change would be required to amend Catalog.
- **F-01/F-10 governance:** complete ground-wave component/direct-wave decomposition and any change to Catalog §10.2 component wording require verified sources and separate Catalog governance; Catalog summary was preserved and flagged, not rewritten.
- **G-07:** amateur/regional/national band-plan applicability not verified; `IARU-BAND-PLANS` remains registered but unused/unreviewed as a Family 01 row source.
- **F-14:** reviewer identity/designation discrepancy remains for Product Owner confirmation; no self-resolution.
- **Acceptance:** this report is author-side QA only. A new independent review (reviewer not author) and explicit Product Owner decision are required; `PD-F01-013` is in `REVIEW`, not `ACCEPTED`, and `PD-F01-012` remains `BACKLOG` and not started.

## 6. Files and final status

- **Updated:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (Draft v0.3; SHA-256 `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` before report/manifest capture).
- **Created:** `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md`; `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` (this file); `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md`; `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md`.
- **Updated for execution/governance:** `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md`; `docs/PROJECT_BACKLOG.md` (`PD-F01-013` → `REVIEW` with deliverables/QA); `docs/README.md` (Family 01 draft v0.3 and remediation records indexed).
- **Not modified:** `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`, accepted historical `PD-F01-010`/`PD-F01-009`/`PD-F01-008` reports, `AGENTS.md`, `LICENSE`; no Families 02–07 documents created; no commits/pushes performed.
- **Final status:** `PD-F01-013` execution completed and submitted in `REVIEW`; not accepted. New independent review and Product Owner decision pending. `PD-F01-012` remains `BACKLOG` and not started.
