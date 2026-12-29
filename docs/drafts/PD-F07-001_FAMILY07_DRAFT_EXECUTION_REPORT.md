# PD-F07-001 — Family 07 Draft Execution and QA Report

> **Task:** `PD-F07-001` — Family 07 document development  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-29 — submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “adelante” on 2026-12-29, following acceptance/commit/push of Family 06 v0.2 and selection of Family 07 (`PD-F07-001`).  
> **Dependencies:** `PD-F01-012` — `ACCEPTED` 2026-12-28; `PD-EVID-001` — `ACCEPTED` 2026-12-28; Family 01–06 final documents accepted; Scientific Evidence Framework v0.2 accepted 2026-12-28.  
> **Deliverables:** `docs/catalog/07-observations-models-and-evidence.md` (draft v0.1) and this execution/QA record.  
> **Authority:** `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy/IDs/linked entities/provenance/status/source register; unmodified); `docs/PRODUCT_BRIEF.md` (unmodified); `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 (unmodified); approved conventions `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`; Family 01 handoff `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; Family 01–06 documents; `AGENTS.md`.

## 1. Scope and result

- Created `docs/catalog/07-observations-models-and-evidence.md` (draft v0.1) as the cross-cutting Family 07 document for linked entity/evidence organization, provenance, observation lineage, source/model versions and scoped validation-claim boundaries.
- Catalog §10.2 assigns **no physical/domain `CON-*` concepts** to Family 07; the document creates no concept entries, concept index or concept capability matrix. Families 01–06 retain their 129 physical/domain concepts and accepted/current capability cells.
- Document includes: front matter/status/authority/limitations; reading conventions; linked-entity coverage table; all **16 `SIG-*` seed identifiers**, **17 `OBS-*` seed examples** and **12 `MET-*` metric seed examples** quoted from Catalog §10.3 with disposition/boundary notes; `MOD-*` required-field/boundary coverage and illustrative source contexts without creating MOD records; `EVD-*`/validation-claim governance boundary without creating EVD records or claims; **8 `CAP-*` assessment questions** without creating assessments; five Catalog provenance categories; category-5 operational-report distinctions; ionogram processing lineage; GOES vs L1/SOLAR-1/ACE/DSCOVR operational history; observation network bias/coverage; model/source-version and SEF v0.2 validation/status non-inference; cross-document ownership; status boundaries; **27 canonical Catalog §12 context/reference keys** reproduced as metadata examples; gap register F07-G-01–F07-G-15; education notes; review/change record; Appendix A QA summary.
- Preserves Catalog/SEF boundaries: seed IDs are illustrative, not registered instance records; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` records, `MET` values, capability cells or validation claims are created; category-5 reports are not calibrated measurements and cannot be sole validation basis; no EV→EVIDENCE mapping, capability, provider, implementation or runtime inference; no new source keys/roles/statuses; no Catalog/Product Brief/SEF/Family 01–06 changes.
- `PD-F07-002` remains `BACKLOG` (independent review not started). No Catalog, Product Brief, SEF, Family 01–06 or historical report was modified by this task.

## 2. Verification and QA performed

- **Catalog boundary:** Catalog §10.2 contains **0** Family 07 physical/domain concepts; no `#### CON-*` concept headings created. Families 01–06 129-concept count unchanged. All Family 07 seed/context identifiers resolve in Catalog v1.0 (no invented namespace ID); `SIG`/`OBS`/`MET` seed lists were programmatically extracted from Catalog §10.3 and compared: **16/16**, **17/17**, **12/12** present, no missing/extra seed IDs.
- **CAP-* coverage:** **8/8** `CAP-*` IDs present (`CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION`); 0 assessments/cells created or changed.
- **Source/context table:** §10 has **27** rows; all 27 keys resolve in Catalog §12; title/version/status/supports/limits/URL metadata cells match Catalog §12 exactly; **0** new source keys, roles or statuses; metadata reproduced from Catalog v1.0 §12 as accessed/verified 2026-12-22; no URL/text fetched or verified.
- **Provenance/lineage coverage:** all **5** provenance categories reproduced; all **5** category-5 report types (WSPR/RBN/PSK Reporter/operator-RST/QSO log) and caveats; ionogram raw-vs-visualization lineage and `foF2`/`foEs`/`h′F`/`M(3000)F2` vs `MUF(3000)F2` category distinction; GOES X-ray/proton vs L1 solar wind; SOLAR-1 primary/ACE backup until IMAP I-ALiRT 24/7/DSCOVR real-time stopped June 2026 historical-only status preserved.
- **SEF v0.2 coordination:** verification-scope vocabularies (`VERIFY-*`), evidence levels (`EV-0`–`EV-4`), claim statuses (`CLAIM-*`), EVD workflow, uncertainty/quality/freshness/coverage, comparison outcomes, validation-metric vs `MET` boundary and non-inference rules referenced without redefining SEF; **0** validation claims/EVD records/approvals created; `VERIFY-METADATA-ONLY` applies to Catalog/SEF metadata review only.
- **Gaps/limitations:** F07-G-01–F07-G-15 visible; seed/record boundary, metadata-only source verification, category-5 bias, ionogram lineage, GOES/L1 operational date-limit, network bias, model scope/validity, source-version revalidation, EVD workflow/schema, capability/status boundary, MET values, provenance assignment, comparison/metrics/thresholds, uncertainty/presentation and provider/technical-discovery boundaries all recorded; no invented records, values, thresholds, metrics, validation claims or capability statuses.
- **Markdown/links/tables:** all tables have consistent columns; four relative document links resolve (`../README.md`, `../PROPAGATION_CATALOG.md`, `../SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, `../PRODUCT_BRIEF.md`); headings/gap IDs/seed counts consistent; no stale/copy-paste namespace placeholder remains.
- **Diff scope:** only `docs/catalog/07-observations-models-and-evidence.md`, this report, `docs/README.md` and `docs/PROJECT_BACKLOG.md` changed in this task; no authoritative Catalog/Product Brief/SEF/Family 01–06/historical-report change.

## 3. Integrity record and SHA-256

| Artifact | Path | SHA-256 |
| --- | --- | --- |
| Family 07 draft v0.1 | `docs/catalog/07-observations-models-and-evidence.md` | `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4` |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` |
| `PD-F01-012` handoff record (reference/template source) | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` |
| `PD-F01-002` template/QA conventions (reference) | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` |

This execution report's own SHA-256 is reported externally (a file cannot contain its own final digest).

## 4. Limitations and remaining work

- **No independent review yet:** draft is author-produced; `PD-F07-002` independent review (separate OpenCode session, frozen package/prompt per `docs/INDEPENDENT_REVIEW_TEMPLATE.md` and backlog §D.6) has not been authorized or started. Product Owner acceptance is pending.
- **No full-text source verification:** `PD-F07-001` used Catalog/SEF/Family metadata only; no primary ITU-R/NOAA/WMO/agency/journal text, URL, PDF or annex was retrieved or verified. Phase 2.3.5–2.3.7 limitations and SEF verification-scope honesty apply.
- **No records/claims/capability assessments:** seed IDs remain illustrative; **0** instance records (`SIG`/`OBS`/`MOD`/`EVD`/`MET`), **0** MET values, **0** validation claims/approvals and **0** capability cells created/assessed; existing Family 01–06 cells remain `EVIDENCE-NOT-ASSESSED`.
- **Open gaps:** F07-G-01–F07-G-15 remain open; no Catalog/SEF/Product Brief/Family 01–06 changes; no provider/implementation/architecture/market/MVP selections or amateur-suitability claims.
- **Next gates:** Product Owner authorization for `PD-F07-002` independent review (and subsequent decision) or another authorized task. No commit/push is implied by this record; repository operations follow explicit Product Owner instruction.
