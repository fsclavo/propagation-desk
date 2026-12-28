# PD-F03-001 — Family 03 Draft Execution and QA Report

> **Task:** `PD-F03-001` — Family 03 document development  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-28 — submitted in `REVIEW`; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “avanza” on 2026-12-28, advancing to Family 03 document development (`PD-F03-001`) after the accepted Family 01/02 and Scientific Evidence Framework v0.2 baseline.  
> **Dependencies:** `PD-F01-012` — `ACCEPTED` 2026-12-28; Family 01 pilot template/handoff available. `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 accepted 2026-12-28.  
> **Deliverables:** `docs/catalog/03-ionosphere.md` (draft v0.1) and this execution/QA record.  
> **Authority:** `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy/IDs/roles/statuses/source register; unmodified); `docs/PRODUCT_BRIEF.md` (unmodified); approved conventions `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`; Family 01 handoff `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`; accepted `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; `AGENTS.md`.

## 1. Scope and result

- Created `docs/catalog/03-ionosphere.md` (draft v0.1) for all **45** canonical Family 03 concepts in Catalog §10.2.
- Document includes: front matter/status/authority/limitations; reading conventions; concept index/coverage; 45 per-concept entries following the approved template fields; cross-concept relationships/boundaries; source/evidence summary; 45×8 capability matrix; applicability overview; gap register F03-G-01–F03-G-18; education notes; 37-key source register; review/change record; Appendix A QA summary.
- No Catalog, Product Brief, Family 01/02 document, Scientific Evidence Framework or historical report was modified by this task. `PD-F03-002` remains `BACKLOG` (independent review not started).

## 2. Verification and QA performed

- **Canonical IDs/names/roles/statuses:** automatic parse against Catalog §10.2 Family 03: 45/45 exact matches, each primary entry once; **37 Established** (including qualified/scope-limited rows) and **8 provisional/research-pending/scope-limited rows** (`CON-CHORDAL-HOP`, `CON-IONOSPHERIC-DUCTING` Provisional/research-limited; `CON-ROUND-THE-WORLD-PROPAGATION` Scope-limited/research with sparse observations; `CON-AURORAL-SCATTER`, `CON-IONOSPHERIC-SCATTER` Research-pending; `CON-IONOSPHERIC-BACKSCATTER`, `CON-IONOSPHERIC-HORIZONTAL-GRADIENT` Provisional/research_pending; `CON-LONG-DELAYED-ECHO` Research/contested).
- **Source/role strings:** 45/45 entry source-reference strings match Catalog §10.2; **37/37 unique source keys** resolve in Catalog §12; no new/unregistered source key; 37-row reference table reproduces Catalog metadata/URLs; the six spurious regex tokens found in an intermediate authoring pass were removed before submission.
- **Template fields:** all required label groups present in each of the 45 entries; four-way applicability in every entry; capability cells explicit.
- **Capability cells:** §6 matrix has 45 concept rows × 8 `CAP-*` cells = **360/360 `EVIDENCE-NOT-ASSESSED`**; no capability/validation inference.
- **Gaps/limitations:** F03-G-01–F03-G-18 visible; pending/provisional/research/contested statuses preserved; source scope/limitations carried from Catalog §12; model ranges labeled as model/service scope, not physical boundaries; amateur allocations unverified; no validation or amateur-suitability claim.
- **Cross-concept boundaries:** Catalog §2.3/§5 disambiguations preserved (ionospheric vs atmospheric refraction/absorption/scintillation; refraction vs skywave modes; geomagnetic activity vs ionospheric storm; chordal hop vs ionospheric ducting; ionospheric scatter/backscatter/equatorial HF scattering; Doppler shift vs spread; TEP vs low-latitude Es; P.533/P.534/P.531 model scopes).
- **Markdown/links:** headings, tables, 45 internal anchors/index links checked; no broken local anchor; local document links resolve to existing files; no malformed tables.
- **Diff scope:** only `docs/catalog/03-ionosphere.md`, this report, `docs/README.md` and `docs/PROJECT_BACKLOG.md` changed in this task; no authoritative Catalog/Product Brief/Family 01/02/Scientific Evidence Framework/historical-report change.

## 3. Integrity record and SHA-256

| Artifact | Path | SHA-256 |
| --- | --- | --- |
| Family 03 draft v0.1 | `docs/catalog/03-ionosphere.md` | `5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0` |
| `PD-F01-012` handoff record (reference/template source) | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | (reference; unchanged) |
| `PD-F01-002` template/QA conventions (reference) | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | (reference; unchanged) |
| Scientific Evidence Framework v0.2 (accepted reference) | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` |

## 4. Limitations and remaining work

- **No independent review yet:** draft is author-produced; `PD-F03-002` independent review (separate OpenCode session, frozen package/prompt per `docs/INDEPENDENT_REVIEW_TEMPLATE.md` and backlog §D.6) has not been authorized or started. Product Owner acceptance is pending.
- **No full-text source verification:** `PD-F03-001` used Catalog §12 metadata/scope summaries only; no primary ITU-R/NOAA/journal texts or annexes were retrieved or verified. Phase 2.3.5–2.3.7 limitations apply, including P.531-16 clause limits and Doppler attribution limits. Future source-clause verification must state targeted vs exhaustive scope honestly.
- **Research/provisional gaps:** direct sources remain missing for auroral scatter, ionospheric scatter/backscatter and horizontal gradients; chordal-hop/ducting/TEP/LDE have research-only status; NOAA/GOES/L1 product scope and current-source caveats (SOLAR-1 primary/ACE backup/DSCOVR historical) remain as recorded.
- **No capability or linked-entity records:** all 360 capability cells `EVIDENCE-NOT-ASSESSED`; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` records created.
- **Next gates:** Product Owner authorization for `PD-F03-002` independent review (and subsequent decision) or another authorized task. No commit/push is implied by this record; repository operations follow explicit Product Owner instruction.
