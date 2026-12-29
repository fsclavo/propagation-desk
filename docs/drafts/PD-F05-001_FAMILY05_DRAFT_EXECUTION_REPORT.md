# PD-F05-001 — Family 05 Draft Execution and QA Report

> **Task:** `PD-F05-001` — Family 05 document development  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-28 — submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “commitea, pushea y avanza con family 05” on 2026-12-28, advancing to Family 05 document development (`PD-F05-001`) after acceptance and commit/push of Family 04 v0.1.  
> **Dependencies:** `PD-F01-012` — `ACCEPTED` 2026-12-28; Family 01 pilot template/handoff available. Family 04 v0.1 accepted 2026-12-28; Scientific Evidence Framework v0.2 accepted 2026-12-28.  
> **Deliverables:** `docs/catalog/05-space-and-astronomical-paths.md` (draft v0.1) and this execution/QA record.  
> **Authority:** `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy/IDs/roles/statuses/source register/path architecture; unmodified); `docs/PRODUCT_BRIEF.md` (unmodified); approved conventions `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`; Family 01 handoff `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; accepted `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; `AGENTS.md`.

## 1. Scope and result

- Created `docs/catalog/05-space-and-astronomical-paths.md` (draft v0.1) for all **9** canonical Family 05 concepts in Catalog §10.2.
- Document includes: front matter/status/authority/limitations; reading conventions; concept index/coverage; 9 per-concept entries following the approved template fields; cross-concept/path-architecture boundaries; source/evidence summary; 9×8 capability matrix; applicability overview; gap register F05-G-01–F05-G-14; education notes; 12-key source register; review/change record; Appendix A QA summary.
- Preserves Catalog path-architecture and mixed-scope boundaries: satellite relay as `CON-PATH-ACTIVE-RELAY` specialization, direct Earth-space as `CON-PATH-DIRECT`, airborne/HAPS distinct from Family 04 aircraft scatter and service models not amateur-platform validation, EME as `CON-PATH-ASTRONOMICAL-BODY` with ephemeris/geometry only and RF lunar reflection/scattering research-pending, lunar-surface propagation provisional/future under ITU-P.2170-0 (not EME; `CON-PATH-DIRECT` lunar-surface/space endpoints), P.2170-0 method-specific limits, Moon/regolith separate context, orbital objects GP element-set scope/data-accuracy limits.
- No Catalog, Product Brief, Family 01/02/03/04 document, Scientific Evidence Framework or historical report was modified by this task. `PD-F05-002` remains `BACKLOG` (independent review not started).

## 2. Verification and QA performed

- **Canonical IDs/names/roles/statuses:** automatic parse against Catalog §10.2 Family 05: 9/9 exact matches, each primary entry once, same order; **6 rows beginning `Established`** (including mixed-scope `CON-EME`: path geometry/ephemeris Established, RF mechanism research-pending), **1 Provisional/future** (`CON-LUNAR-SURFACE-PROPAGATION`) and **2 Research-pending** (`CON-SATELLITE-RELAY-PATH`, `CON-LUNAR-REFLECTION-SCATTERING`) preserved exactly.
- **Source/role strings:** 9/9 entry source-reference strings match Catalog §10.2; **12/12 unique canonical source keys** resolve in Catalog §12 (`ARRL-WEAK-SIGNAL`, `CELESTRAK-GP`, `ITU-P.1409-4`, `ITU-P.2041-1`, `ITU-P.2170-0`, `ITU-P.525-5`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.618-14`, `ITU-P.619-6`, `ITU-P.676-13`, `NASA-JPL-HORIZONS`); no new/unregistered source key; 12-row reference table reproduces Catalog metadata/URLs; no spurious scenario-table token (e.g., `EME`) was included as a source key.
- **Template fields:** all required label groups present in each of the 9 entries; four-way applicability in every entry; capability cells explicit.
- **Capability cells:** §6 matrix has 9 concept rows × 8 `CAP-*` cells = **72/72 `EVIDENCE-NOT-ASSESSED`**; no capability/validation inference.
- **Gaps/limitations:** F05-G-01–F05-G-14 visible; Provisional/future, Research-pending and mixed-scope status preserved; P.2170-0 part limits and not-EME scope preserved; P.528-5/P.2041-1/P.1409-4 service-model limits preserved; CELESTRAK-GP age/accuracy/no-covariance limits and JPL Horizons ephemeris/geometry-only scope preserved; no invented EME RF scattering/Doppler/libration/polarization values, lunar medium values, orbit accuracy/covariance or validation claims.
- **Path-architecture/EME/lunar boundaries:** Catalog §2.3/§5/§6 checked (EME vs lunar-surface propagation; lunar ephemeris/geometry vs RF reflection/scattering; P.2170-0 scope exclusion; satellite relay active relay vs direct Earth-space vs airborne/HAPS; lunar-surface link `CON-PATH-DIRECT` vs `CON-PATH-ASTRONOMICAL-BODY`; passive/volume/astronomical boundaries; orbital objects vs Moon vs aircraft).
- **Markdown/links:** headings, tables, 9 internal anchors/index links checked; no broken local anchor; local document links resolve; no malformed tables.
- **Diff scope:** only `docs/catalog/05-space-and-astronomical-paths.md`, this report, `docs/README.md` and `docs/PROJECT_BACKLOG.md` changed in this task; no authoritative Catalog/Product Brief/Family 01–04/Scientific Evidence Framework/historical-report change.

## 3. Integrity record and SHA-256

| Artifact | Path | SHA-256 |
| --- | --- | --- |
| Family 05 draft v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | `cc347885a6f3db75d9e9a48bc55b3e1dbeffa8b2c3293897d4bfc1ba66bc4d29` |
| `PD-F01-012` handoff record (reference/template source) | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` |
| `PD-F01-002` template/QA conventions (reference) | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` |
| Scientific Evidence Framework v0.2 (accepted reference) | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` |

## 4. Limitations and remaining work

- **No independent review yet:** draft is author-produced; `PD-F05-002` independent review (separate OpenCode session, frozen package/prompt per `docs/INDEPENDENT_REVIEW_TEMPLATE.md` and backlog §D.6) has not been authorized or started. Product Owner acceptance is pending.
- **No full-text source verification:** `PD-F05-001` used Catalog §12 metadata/scope summaries only; no primary ITU-R/NASA/JPL/CelesTrak/ARRL texts or annexes were retrieved or verified. Phase 2.3.5–2.3.7 limitations apply. Future source-clause verification must state targeted vs exhaustive scope honestly.
- **Mixed/provisional/research gaps:** EME RF lunar reflection/scattering is research-pending and separated from ephemeris/geometry; P.2170-0 lunar-surface method limits and provisional/future status; lunar regolith rock-density model absent; satellite relay architecture definition source pending; orbital GP element sets have age/accuracy/no-covariance limits; P.2170-0 is not EME; no dedicated ITU-R EME recommendation identified in the dated 2026-12-22 review (scoped finding).
- **No capability or linked-entity records:** all 72 capability cells `EVIDENCE-NOT-ASSESSED`; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` records created; Catalog §10.3 seed identifiers illustrative only.
- **Next gates:** Product Owner authorization for `PD-F05-002` independent review (and subsequent decision) or another authorized task. No commit/push is implied by this record; repository operations follow explicit Product Owner instruction.
