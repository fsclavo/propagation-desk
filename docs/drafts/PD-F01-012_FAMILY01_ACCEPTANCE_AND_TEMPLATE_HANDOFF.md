# PD-F01-012 — Family 01 Acceptance and Pilot Template Handoff

> **Task:** `PD-F01-012` — Product Owner Family 01 acceptance and pilot template handoff  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Priority:** P1  
> **Status:** Execution completed 2026-12-28 — submitted in `REVIEW`; **not self-accepted** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction on 2026-12-28: “commitea y pushea, autorizada PD-F01-012”, authorizing execution following the proposed plan (apply non-blocking editorial observations R-01/R-02, record final Family 01 acceptance, update documentation index/backlog and prepare the pilot template handoff).  
> **Dependencies:** `PD-F01-011` (audit deliverable `ACCEPTED` 2026-12-28; v0.2 technical verdict `REQUIRES CORRECTIONS` unchanged) and `PD-F01-013` (`ACCEPTED` 2026-12-28 after independent review verdict `APPROVED WITH MINOR FINDINGS`).  
> **Authority:** `docs/PROJECT_BACKLOG.md` (task `PD-F01-012`); `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy/IDs/roles/statuses/source register; unmodified); `docs/PRODUCT_BRIEF.md` (unmodified); `docs/README.md` (documentation index).

## 1. Recorded Product Owner decision

- **Decision:** Family 01 is **accepted as the final Family 01 document** at **v0.4** (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`) following application of the two non-blocking editorial observations from the `PD-F01-013` independent review.
- **Acceptance scope:** The acceptance is of the Family 01 document within the Catalog v1.0 scope and the explicitly recorded limitations. It is **not** scientific validation, capability assessment, closure of gaps G-01–G-13, Catalog amendment, or acceptance of any provider/model/implementation.
- **Applied editorial cleanup:**
  - **R-01** — `CON-OBSTACLE-GAIN` source-reference line: “B9 states no propagation mechanism” → “B9 does not specify a propagation mechanism”; the §4.3 cross-concept boundary wording was aligned (“B9 does not specify a mechanism”). G-01 remains open for evidence beyond the definition.
  - **R-02** — §5.1 heading “Full-text remediation verification record (PD-F01-013)” → “Targeted source-clause verification record (PD-F01-013)”; G-13 wording and the §10 note changed to “Targeted review … (PD-F01-013)” / “Targeted source-clause remediation notes” so they describe targeted clause review, not exhaustive full-text verification. G-13 remains open.
- **Open gaps/decisions preserved:** G-01–G-13 remain open in Family 01 §8; the Product Owner decisions on G-01/G-06/G-07/G-13 (and cross-family G-04/G-10) remain pending; Family 01 v0.4 does not alter Catalog v1.0 taxonomy, IDs, roles, statuses, definitions or source register.
- **Pilot template handoff:** Approved for Families 02–07 as described in §3 below.
- **Task status:** `PD-F01-012` is submitted in `REVIEW`; final acceptance of this task deliverable by the Product Owner remains pending. Downstream tasks (`PD-F02-001`–`PD-F07-001`, `PD-EVID-001`, etc.) remain `BACKLOG` and require explicit Product Owner authorization.

## 2. Changes made under PD-F01-012

| File | Change |
| --- | --- |
| `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Version bumped v0.3 → **v0.4**; R-01/R-02 applied; front matter, per-entry review metadata (30 entries), §5.1 heading, G-13 wording, §10 source note, §11 version/review record, Appendix A and footer updated to record `PD-F01-013` acceptance and `PD-F01-012` final acceptance/template handoff. No concept definitions, IDs, roles, knowledge statuses, source keys/role strings, capability cells or gap statuses changed. |
| `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | This acceptance and template handoff record. |
| `docs/README.md` | Family 01 document status updated to existing accepted final Family 01 Document v0.4; `PD-F01-012` output indexed; `PD-F01-011`/`PD-F01-013` status notes aligned with the 2026-12-28 acceptances; front-matter summary updated. |
| `docs/PROJECT_BACKLOG.md` | `PD-F01-012` `READY` → `IN_PROGRESS` → `REVIEW`; execution output recorded; baseline/status tables, summary, dependency notes, assumptions and planning QA updated. |

**Unchanged:** `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `AGENTS.md`, `LICENSE`, all accepted historical task outputs and review reports (including `PD-F01-013` frozen records and `PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md`).

## 3. Pilot template handoff for Families 02–07

The approved pilot conventions are those established by `PD-F01-002` (`docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`), as validated through the Family 01 pilot cycle. Later family tasks should:

1. **Follow the approved Family document structure:** front matter (status, authority relationship, source tasks, basis, verification/review limitations); concept index and complete coverage count against Catalog §10.2; concept entries grouped for readability; cross-concept relationships and boundaries; source and evidence summary; capability/evidence status matrix; applicability overview (four-way separation); open research questions and gap register; education notes; references/source register; review and change record; optional QA appendix.
2. **Use the 17-field per-concept entry template** from `PD-F01-002` for every canonical concept exactly once: Catalog identity; roles/boundaries; definition and physical explanation; four-way applicability; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables and signatures; observation methods and provenance; detection possibilities; models/prediction methods; capability assessment cells; source references and role labels; knowledge status and limitations; education notes; open questions; review metadata; separate implementation/provider/runtime fields.
3. **Preserve Catalog authority:** quote canonical `CON-*` IDs, preferred names, roles, knowledge statuses and exact source/role strings; resolve every source key in Catalog §12; do not create `SIG`/`OBS`/`MOD`/`EVD`/`MET` records, new sources, statuses or taxonomy changes without separate governance authorization.
4. **Keep evidence boundaries honest:** capability cells default to `EVIDENCE-NOT-ASSESSED` unless reviewed under the future Scientific Evidence Framework; keep source/model ranges distinct from physical frequency limits; keep service/planning model scope distinct from amateur-radio validation; keep G-xx gaps and open decisions visible; never convert missing evidence into “none/zero/good”.
5. **Label source review precisely:** describe targeted clause/scope inspection as such; do not claim exhaustive full-text verification unless actually performed; list inspected clauses and verification boundaries; keep G-01-style limitations open where evidence is incomplete.
6. **Maintain integrity and history:** freeze review packages with SHA-256 manifests; increment document version on changes; avoid overwriting the sole copy of a frozen baseline (Family 01 v0.2 was overwritten in place, so its historical bytes could not be independently re-hashed by the reviewer); record the final digest of each accepted version and preserve hashes/traceability.
7. **Follow the review workflow:** research/draft outputs → integration/QA → document assembly → author QA → independent review by a reviewer who is not the author → remediation if required → re-review → Product Owner decision. Only the Product Owner accepts tasks/documents; OpenCode does not self-accept.
8. **Reuse verified lessons from Family 01:** e.g. distinguish recommendation overall scope from method-selection conditions (P.684-8), overall model scope from geometry-specific sub-model ranges (P.2108-2/P.833-10), terminology vs applicability, and keep cross-family ownership boundaries explicit (sea surface ↔ Family 02, absorption/gas/ionosphere ↔ Families 02/03, media vs passive-object architecture ↔ Families 04/05, effects/metrics ↔ Family 06, observations/models/evidence ↔ Family 07/EPIC-02).
9. **Keep task traceability:** each family task records its deliverables, acceptance criteria, verification/QA, human decisions and execution output; updates to `docs/README.md` and `docs/PROJECT_BACKLOG.md` are part of each authorized change.

## 4. Verification and QA

- **Document version/integrity:** Family 01 updated v0.3 → v0.4 on 2026-12-28. Baseline v0.3 SHA-256 was `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` (recorded in `PD-F01-013` records and matched before edits). Final v0.4 SHA-256: `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`.
- **Catalog/status checks:** 30/30 canonical Family 01 concept entries present exactly once; 30/30 `Catalog identity` and `Review metadata` fields present; 30 capability lines (30 × 8 `CAP-*` cells) all `EVIDENCE-NOT-ASSESSED`; 26 unique Family 01 source keys remain resolved in Catalog §12 with unchanged source/role strings; `CON-NEAR-GROUND-PROPAGATION` remains Research-pending/`research_pending`; G-01–G-13 remain open.
- **Editorial-fix checks:** R-01 and R-02 applied; no remaining “B9 states no propagation mechanism”, “Full-text remediation verification record” or “full-text check confirms” wording; alternative wording is consistent in §4.3, §5.1, G-13 and §10.
- **Scope checks:** no Catalog, Product Brief, taxonomy, IDs, roles, knowledge statuses or source-register changes; accepted historical reports left unchanged; README/backlog status and traceability updated. Markdown tables/headings/links checked.
- **Verification limits:** these checks verify documentation integrity and traceability only; they are not scientific validation or capability assessment. Open gaps and source-verification limits remain as recorded in Family 01 §8 and the independent review reports.

## 5. Residual items and next gates

- `PD-F01-012` deliverable awaits Product Owner acceptance (`REVIEW`); upon acceptance, Family 01 acceptance/template handoff becomes fully recorded and downstream tasks may be scheduled.
- Next candidate work (requires explicit Product Owner authorization): Family 02 development `PD-F02-001` (`docs/catalog/02-troposphere-and-atmosphere.md`, 24 concepts) and/or EPIC-02 Scientific Evidence Framework discovery `PD-EVID-001`.
- Pending governance confirmations previously tracked in `docs/PROJECT_BACKLOG.md` §K: Catalog baseline acceptance, Product Brief approval status, `DEVELOPMENT_BACKLOG.md` relationship, and decisions on open gaps G-01/G-06/G-07/G-13 (plus cross-family G-04/G-10).
- No commits or pushes are implied by this task record; repository operations follow explicit Product Owner instruction.
