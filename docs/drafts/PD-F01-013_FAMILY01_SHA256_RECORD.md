# PD-F01-013 — Family 01 SHA-256 Integrity Record

> **Task:** `PD-F01-013` — Family 01 remediation for `PD-F01-011` independent review findings  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — submitted in `REVIEW`; **not `ACCEPTED`**.  
> **Purpose:** Record recomputed SHA-256 digests for the audited v0.2 baseline, preserved historical/reference documents and final v0.3 remediation/QA/package artifacts.  
> **Hash method:** `sha256sum` on the actual project files in `/home/fsclavo/Dropbox/Mios/Radioaficionado/propagation-desk` after all final content updates on 2026-12-23. Baseline v0.2 was recomputed **before** remediation edits; final artifacts were recomputed **after** their final content was written.  
> **Self-hash note:** A file cannot contain its own final SHA-256 digest. The manifest's own digest is computed after finalization and reported in the final execution summary; this file records all other listed artifact hashes.

## 1. Baseline and preserved artifacts

| Artifact | Path | SHA-256 | Status / verification |
| --- | --- | --- | --- |
| Family 01 draft v0.2 (audited baseline) | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` | Recomputed before remediation edits; **MATCH** to recorded baseline; file revised to v0.3 under `PD-F01-013` |
| `PD-F01-010` author QA report | `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | Recomputed; preserved unchanged (matches Product Owner baseline reference) |
| `PD-F01-011` independent review report | `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | Recomputed; preserved unchanged; verdict `REQUIRES CORRECTIONS` |
| `PD-F01-008` integration matrix/QA | `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` | `bcbde1eb013fd67984be2165a8aa2b2f0739ca520038f4ba4e7bcae941f10d80` | Recomputed; preserved unchanged |
| `PD-F01-009` draft execution report | `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md` | `48ee0e47429a91db66fcc6ec5b9fb3b2f99375aeacb2b9a4b6be5d3a7634ab79` | Recomputed; preserved unchanged |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | Recomputed; read-only reference, unchanged |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | Recomputed; read-only reference, unchanged |

## 2. Final `PD-F01-013` artifacts

| Artifact | Path | SHA-256 | Notes |
| --- | --- | --- | --- |
| Revised Family 01 draft v0.3 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` | Final post-remediation draft; matched across QA report, package and backlog |
| Remediation register | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` | `fcc33b5171b10a758c8fc03c60693ae1fc5e81a57a9834f7519db18ffe0c567a` | F-01–F-14 traceability and source evidence |
| Remediation QA report | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` | `3934d5cbf232b4d0342a8c295b121949c1c7bf656500a496f0a7c24f54bbf28f` | Author-side QA; not independent review/acceptance |
| Remediation execution report | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md` | `11c4b69db4652fbe940dc25be29d2439a064364d1ab4ceaca3065c6300ef9cc1` | Includes baseline verification D-01–D-05, source log and task report |
| Frozen review package | `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md` | `6cb423a09184f2668bd9ef14697f988dd3aecbe3300de6857964d1030bfb7f79` | Frozen 2026-12-23 for new independent review; not acceptance |
| Documentation index | `docs/README.md` | `0bd313748760d3f2f06e1def233fe192bbfbcdf94880bbabd611da3c4eb212dc` | Indexes v0.3, remediation outputs and `PD-F01-011` report |
| Project backlog | `docs/PROJECT_BACKLOG.md` | `4203b41c83bd8b61d92c0bf697026b73260dd346dd6e747b8c9ddefc3eeb86fd` | `PD-F01-013` in `REVIEW`; `PD-F01-012` remains `BACKLOG`; status history and QA record updated |

## 3. Verification and freeze statement

- **Baseline integrity:** Before any remediation edit, the draft v0.2 digest was recomputed and matched the expected `88b09d…`; `PD-F01-010`, `PD-F01-011` and `PD-F01-008` digests were also recomputed and matched/recorded. No baseline mismatch was found.
- **Final integrity:** After final content updates, the draft v0.3 digest recomputed as `d7f5dfee…` and matched the values used in the QA report, frozen package, execution report and backlog. The remediation register, QA report, execution report, frozen package, documentation index and backlog digests above were computed from the actual final files.
- **Frozen state:** These artifacts are frozen as of 2026-12-23 for the new independent review. Any subsequent correction requires an authorized follow-up revision/task and a new integrity record; historical v0.2 remains the baseline hash `88b09d…` and is not retroactively rewritten.
- **Verification limits:** Hash verification confirms file integrity only; it is not scientific validation, capability assessment or Product Owner acceptance. Source-verification limits (G-01 etc.) and the required new independent review remain as recorded in the QA/execution reports and frozen package.
- **No commit/push:** No git commit or push was performed during `PD-F01-013`.
- **Manifest self-digest:** The SHA-256 of this record file after finalization is reported in the final execution summary and is not embedded here.
