# PD-F01-013 — Family 01 Remediation Execution Report

> **Task:** `PD-F01-013` — Family 01 remediation for `PD-F01-011` independent review findings  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — submitted in `REVIEW`; **not `ACCEPTED`** (OpenCode cannot self-accept; correction acceptance requires a new independent review and Product Owner decision).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner explicitly authorized exclusive execution of `PD-F01-013`; source of truth for scope/criteria is `docs/PROJECT_BACKLOG.md`.  
> **Baseline audited:** Family 01 draft v0.2 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`), `PD-F01-011` independent review report verdict `REQUIRES CORRECTIONS`, author QA report `PD-F01-010`.  
> **Governance:** Correction acceptance requires a new independent review by a reviewer other than the author and Product Owner decision; `PD-F01-012` is not started; no Catalog/Product Brief/source-register changes authorized.  
> **Deliverables:** Remediated Family 01 draft v0.3; remediation register; remediation QA report; this execution report; SHA-256 record; frozen package for new independent review.

## 1. Baseline package verification and discrepancy log (recorded before remediation edits)

### 1.1 Correspondence check

| Artifact | Path | Expected / reference | Actual SHA-256 (computed before edits) | Correspondence |
| --- | --- | --- | --- | --- |
| Family 01 draft (audited v0.2) | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` (backlog/review baseline) | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` | **MATCH** |
| Author QA report (`PD-F01-010`) | `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` (Product Owner baseline reference) | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | **MATCH** |
| Independent review report (`PD-F01-011`) | `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` | Present; verdict `REQUIRES CORRECTIONS`; reviewed artifact v0.2 | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | **MATCH** (report present; version v0.2 confirmed) |
| Integration matrix (`PD-F01-008`) | `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` | Present | `bcbde1eb013fd67984be2165a8aa2b2f0739ca520038f4ba4e7bcae941f10d80` | **MATCH** (supporting artifact present) |
| Backlog task definition | `docs/PROJECT_BACKLOG.md` | `PD-F01-013` in `BACKLOG`; `PD-F01-011` in `REVIEW` (not accepted), `PD-F01-012` in `BACKLOG` | `b0cdb7c94418e28183f6ac34773dfcd3a4de4cf7041c31e58369775f38a105b1` | **MATCH** |

Additional package checks before edits: draft declared `Draft v0.2` in front matter and version history §11.1; report declared reviewed artifact version `Draft v0.2`; QA report declared execution 2026-12-23 and acceptance as review baseline; all 30 canonical IDs present in draft primary entries; source record is Catalog §12 (26 Family 01 keys). No missing baseline artifact was found.

### 1.2 Discrepancies recorded before edits

1. **D-01 — Frozen status lag (matches reviewer informational F-12):** current v0.2 draft front matter said independent review/Product Owner decision pending and §11.2 review record still marked `PD-F01-011` `Not authorized / BACKLOG`, whereas backlog records `PD-F01-011` `REVIEW` and the independent review report is present with verdict `REQUIRES CORRECTIONS`. Because v0.2 is the frozen audited baseline, this is expected freeze lag; it was reconciled in the authorized v0.3 remediation under F-12.
2. **D-02 — Reviewer identity/designation note (F-14):** backlog authorization/designation history records designated reviewer ChatGPT; the delivered report's reviewer line identifies Grok 4.7 (`opencode-go`/`grok-4.7`) in a non-author session and notes F-14 for Product Owner confirmation. This remediation records the fact but **does not resolve** the designation/identity question; it remains for the Product Owner.
3. **D-03 — Reviewer hash note:** the review report states its own runtime did not recompute the expected artifact SHA-256; this remediation independently verified the draft's baseline hash matches `88b09d…` as recorded in §1.1. No artifact mismatch found.
4. **D-04 — Historical QA/report status notes:** `PD-F01-010` author QA report and `PD-F01-008` integration matrix retain execution-time/historical notes (including errata/correction notes); these are preserved as historical records and were not rewritten by this remediation except where a new QA/remediation record appends traceable updates.
5. **D-05 — Baseline defects correspond to review findings:** all F-01–F-11 defects and G-01–G-13 gaps in `PD-F01-011` are treated as baseline findings to remediate/justify or keep open; no pre-existing discrepancy beyond those findings and D-01–D-04 was identified.

No project document was edited during this baseline check. Following this record, `PD-F01-013` was moved from `BACKLOG` to `IN_PROGRESS` in the backlog; remediation edits proceeded afterward.

## 2. Source research log

- **Retrieval (2026-12-23):** Official ITU-R PDFs were retrieved for **all 26** registered Family 01 source keys from the ITU Recommendation pages, converted to text in the verification workspace (`/tmp/user/1000/itu_sources/`, external to the project deliverables), and checked against the version/date metadata recorded in Catalog §12 and draft §5.1/§10. The 26 keys are `ITU-P.310-11`, `ITU-P.341-7`, `ITU-P.525-5`, `ITU-P.526-16`, `ITU-P.368-10`, `ITU-P.684-8`, `ITU-P.527-6`, `ITU-P.832-4`, `ITU-P.1058-2`, `ITU-P.1511-3`, `ITU-P.833-10`, `ITU-P.2040-4`, `ITU-P.2109-2`, `ITU-P.2108-2`, `ITU-P.1238-13`, `ITU-P.1546-6`, `ITU-P.1812-8`, `ITU-P.528-5`, `ITU-P.452-18`, `ITU-P.834-9`, `ITU-P.676-13`, `ITU-P.530-19`, `ITU-P.617-6`, `ITU-P.372-18`, `ITU-P.531-16` and `ITU-P.2146-0`.
- **Access/verification class:** Official PDF retrieved; targeted clauses/scope inspected for the remediation findings. This is stronger than the excerpt/metadata-only access available to `PD-F01-011`, but it is **not** exhaustive clause-by-clause, annex or equation verification. G-01 remains open; no scientific validation or amateur-suitability claim is made.

| Source key(s) | Clauses/scope inspected for remediation | Finding(s) supported and limits |
| --- | --- | --- |
| `ITU-P.310-11` | B1, B2, B3, B5–B11, C15–C17, C33 definitions | F-04 (B9 enhancement relative to obstacle removed; no mechanism stated), F-05 (B10/B11 interference-specific reduction and dB ratio), F-06 (B1 infinite extent), F-09 (C33 gain degradation with significant scattering); other terms/notes not exhaustively audited |
| `ITU-P.341-7` | §1.2 loss-component list; Annex 3 near-ground direct/reflected rays | F-01 contextual direct/ground-reflected ray terminology; F-09 aperture-to-medium coupling/antenna gain degradation distinct from polarization coupling; full annex derivations not audited |
| `ITU-P.368-10` | Scope, Recommends 1–4, Annex 1 conditions, Notes 1–4; Annex 2 mixed-path method located | F-01/F-10: 10 kHz–30 MHz title/Recommends/Annex 1; Scope says less than 30 MHz; smooth homogeneous spherical Earth; terminals on/near surface; Recommends 2–3 restrictions; vertical far-field component; no complete component decomposition; Annex 2 equations not audited |
| `ITU-P.525-5` | Scope, Annex introduction/free-space definition and calculation context | F-06: Annex defines free space as perfect vacuum of infinite extent; free-space attenuation model only; formulae not copied/audited |
| `ITU-P.684-8` | Scope, considering (a)–(b), §1 Introduction/§1.1–1.3, Annex 2 accuracy | F-02/F-11: overall below about 150 kHz; use above 150 kHz not recommended (P.1147 indicated); wave-hop LF and VLF <1,000 km, considering b >~60 kHz, LF ~60–150 kHz, large-distance extension down to 10 kHz with many paths; waveguide mode VLF >1,000 km up to ~60 kHz; §2–§4 equations/examples and P.1147 not audited |
| `ITU-P.2108-2` | Scope, §1–§2/Table 1, §§3.1–3.3 frequency/applicability text | F-03: overall Scope envelope 30 MHz–100 GHz; §3.1 0.03–3 GHz; §3.2 0.5–67 GHz with path/height/percentage conditions (measurements up to 6 m); §3.3 0.5–100 GHz with elevation/height/scenario conditions; model equations/tables beyond applicability not audited |
| `ITU-P.833-10` | Scope, Recommends, Annex 1 introduction/model-range headings and §4 depolarization | F-07: models address 30 MHz–100 GHz overall; individual models narrower/geometry-specific; fade dynamics/delay spread/depolarization context; individual coefficient tables not audited |
| `ITU-P.531-16` | Scope, Annex §6 Absorption, §6.1 auroral, §6.2 polar cap, §7/Table 3 summary | F-08: Earth–space satellite-planning absorption scope; auroral/polar-cap sections; Table 3 1 GHz estimates; not general/Family 03 HF/MF D-region absorption; calculation annex details not audited |
| `ITU-P.527-6` | Scope, considering/Recommends, Annex 1 definitions | Surface electrical properties up to 1000 GHz, below-30 MHz attachment; material tables not audited |
| `ITU-P.832-4`, `ITU-P.372-18` | Title/scope/version metadata and atlas/noise purpose | Metadata/version checked; conductivity/noise data not audited |
| Remaining 15 keys: `ITU-P.1058-2`, `ITU-P.1238-13`, `ITU-P.1511-3`, `ITU-P.1546-6`, `ITU-P.1812-8`, `ITU-P.2040-4`, `ITU-P.2109-2`, `ITU-P.2146-0`, `ITU-P.452-18`, `ITU-P.528-5`, `ITU-P.526-16`, `ITU-P.530-19`, `ITU-P.617-6`, `ITU-P.676-13`, `ITU-P.834-9` | Full official PDF retrieved; title/version metadata checked | No remediation finding required changing claims in these rows; full clauses/annexes not independently audited; Catalog summaries retained; G-01 open |

## 3. Finding-by-finding remediation summary

Detailed evidence, clause references and limits for every finding are in `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` §1–§2; source-verification clauses are consolidated in draft §5.1.

| Finding | Severity | Disposition | Main v0.3 correction / justification | Residual / decision |
| --- | --- | --- | --- | --- |
| F-01 | Major | **Corrected** | Retained Catalog ground-wave component summary as received while stating P.368-10 does not establish a complete decomposition; added P.368-10 method/scope conditions and a research note on direct/direct-wave contribution using P.341-7 contextual terminology; flagged Catalog governance | G-01/G-11 open; separate Catalog governance required before changing §10.2 wording |
| F-02 | Major | **Corrected** | Added P.684-8 overall below-about-150 kHz scope, no-use-above caution, and distinct wave-hop/waveguide-mode frequency/distance selection conditions; labelled model scopes, not physical boundaries | Annex equations/examples and P.1147 not audited; G-01 open |
| F-03 | Major | **Corrected** | Replaced single clutter range with overall 30 MHz–100 GHz envelope plus §3.1/§3.2/§3.3 model-specific ranges and terminal conditions; near-ground context remains Research-pending, not direct | G-02 preserved; full equations not audited; G-01 open |
| F-04 | Minor | **Corrected** | Obstacle gain defined by P.310-11 B9 relative to obstacle-removed field; B9 states no mechanism; education no longer asserts scattering as source definition | Quantitative/mechanistic evidence remains open |
| F-05 | Minor | **Corrected** | Site shielding is interference-specific reduction (B10/B11); explicitly not general wanted-signal loss or universal factor | Definitions only; no model/frequency claim |
| F-06 | Minor | **Corrected** | Restored "infinite extent in all directions" to free-space definition/roles/education and recorded P.525-5 perfect-vacuum/infinite-extent definition without formulas | Formulae not copied; G-01 open |
| F-07 | Minor | **Corrected** | Added P.833-10 overall 30 MHz–100 GHz model scope, narrower individual models, site/species/season/weather limits; no coefficients copied | Individual model tables not audited; G-01 open |
| F-08 | Minor | **Corrected** | Scoped P.531-16 to Earth–space satellite-planning Annex §6 absorption (auroral/polar cap; §7 1 GHz summary); explicitly not general absorption or Family 03 HF/MF D-region absorption | G-06/G-13 remain open; no Catalog wording change |
| F-09 | Minor | **Corrected** | Used P.310-11 C33 and P.341-7 §1.2 scatter-related gain-degradation/coupling definition; removed unsupported specific ionospheric/sea-surface extension; kept polarization-metric distinction | No general coupling model/formula or validation claim |
| F-10 | Minor | **Corrected** | Used P.368-10 title/Recommends/Annex 1 bounds 10 kHz–30 MHz; recorded Scope sentence and Catalog `<30 MHz` as wording/shorthand, not separate physical bound; added Recommends 2–3 conditions | Catalog §12 unchanged |
| F-11 | Minor | **Corrected** | Replaced ambiguous cutoff sentence: below-about-150 kHz is model scope, not physical cutoff, and does not authorize use above the Recommendation scope | P.1147 higher-frequency methods not reviewed |
| F-12 | Informational | **Dispositioned** | Reconciled v0.3 front matter, §11.1/§11.2 and all 30 entry review-metadata lines with actual statuses: `PD-F01-011` `REVIEW`/`REQUIRES CORRECTIONS` (not accepted), `PD-F01-013` `REVIEW`, `PD-F01-012` `BACKLOG`/not started; v0.2 history preserved | No self-acceptance |
| F-13 | Informational | **Dispositioned** | No equations/reference values fabricated; source-grounded conditions/ranges added only; G-01 and open questions remain; future full-text pass may add equations with units/assumptions | Not a defect; not a stand-alone computational reference |
| F-14 | Informational | **Dispositioned for Product Owner** | Reviewer-identity/designation discrepancy logged in D-02/register/QA; no content change depends on it; not decided by author | Product Owner confirmation required |

**Register-scope reconciliation (no Catalog change):** draft §5.1 and §10 notes preserve the Catalog registered strings while recording verified source detail: P.368-10 10 kHz–30 MHz vs Scope less-than-30-MHz sentence and Catalog `<30 MHz`; P.684-8 overall below-about-150 kHz plus method-selection rules; P.2108-2 overall 30 MHz–100 GHz envelope vs §3.1–3.3 model ranges; P.833-10 recommends 30 MHz–100 GHz overall with narrower models; P.531-16 Annex §6.1/§6.2 absorption sections vs Catalog §12 omission (G-13 open).

## 4. Files changed, created and not modified

- **Updated:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (v0.2 → v0.3; F-01–F-13 corrections/metadata and §5.1 verification record).
- **Created:** `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md`; `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md`; `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md`; `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md`.
- **Updated for governance/execution:** `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md` (this report); `docs/PROJECT_BACKLOG.md` (`PD-F01-013` status `IN_PROGRESS` → `REVIEW`, deliverables/QA/hash summary); `docs/README.md` (indexes Family 01 draft v0.3 and `PD-F01-013` remediation outputs; indexes existing `PD-F01-011` report).
- **Not modified:** `docs/PROPAGATION_CATALOG.md` (canonical taxonomy/IDs/roles/statuses/source register unchanged); `docs/PRODUCT_BRIEF.md`; `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md`; accepted historical `PD-F01-010`, `PD-F01-009`, `PD-F01-008` reports; `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`; `AGENTS.md`; `LICENSE`; planned Families 02–07 documents (not created); no `SIG`/`OBS`/`MOD`/`EVD`/`MET` records created.
- **No commits or pushes were performed during `PD-F01-013`.**

## 5. SHA-256 integrity record

| Artifact | SHA-256 | Verification note |
| --- | --- | --- |
| Baseline Family 01 draft v0.2 | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` | Recomputed before edits; matched recorded audit baseline |
| `PD-F01-010` author QA report (baseline-preserved) | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | Recomputed; preserved unchanged |
| `PD-F01-011` independent review report | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | Recomputed; preserved unchanged |
| `PD-F01-008` integration matrix | `bcbde1eb013fd67984be2165a8aa2b2f0739ca520038f4ba4e7bcae941f10d80` | Recomputed; preserved unchanged |
| Revised Family 01 draft v0.3 | `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` | Recomputed after final remediation edits; matched across QA/register/package/manifest |
| `PD-F01-013` remediation register | `fcc33b5171b10a758c8fc03c60693ae1fc5e81a57a9834f7519db18ffe0c567a` | Recomputed; unchanged |
| `PD-F01-013` remediation QA report | `3934d5cbf232b4d0342a8c295b121949c1c7bf656500a496f0a7c24f54bbf28f` | Recomputed; unchanged |
| `PD-F01-013` execution report (this file) | Recorded in `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` | Self-hash not embedded in this file; manifest records final digest |
| Frozen review package | Recorded in `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` | Manifest records package digest and artifact hashes |

The final manifest `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` records final digests for the frozen package and execution report and baseline/revised artifact digests; its own digest is reported in final execution summary rather than embedded in itself. No hash was asserted without recomputation of the actual file.

## 6. QA summary and remaining work

- **Author QA result:** All checks in `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` pass within the disclosed limits: 30/30 canonical IDs/names/roles/statuses exact; 30/30 exact Catalog source/role strings; 26/26 source-key resolution; 30 × 8 = 240 capability cells remain `EVIDENCE-NOT-ASSESSED`; G-01–G-13 remain open; F-01–F-14 explicitly dispositioned in the register; Markdown tables, 30 index anchors, local links and all required sections pass; no unauthorized Catalog/Product Brief/taxonomy/ID/status/source changes.
- **Scientific/verification limits:** Targeted official-PDF clause inspection does not replace exhaustive full-text/annex/equation verification; all original limitations remain explicit. No capability, validation, amateur-suitability, implementation, provider or runtime claim is made.
- **Final status:** `PD-F01-013` execution completed and returned to **`REVIEW`**; it is **not `ACCEPTED`**. A new independent review by a reviewer other than the author and an explicit Product Owner decision are required for correction acceptance. `PD-F01-011` remains `REVIEW`/`REQUIRES CORRECTIONS` (not accepted); F-14 reviewer-identity confirmation remains with the Product Owner.
- **Not started:** `PD-F01-012` remains `BACKLOG` and has not started; no Family 02–07 work, implementation, architecture, MVP selection, provider integration or validation work was performed.
- **No commit/push:** No commit or push was performed during `PD-F01-013`.
