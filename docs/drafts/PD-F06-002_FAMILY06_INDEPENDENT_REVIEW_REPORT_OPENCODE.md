# PD-F06-002 — Independent Review Report (Family 06 draft v0.1)

> **Task / review ID:** `PD-F06-002` — independent review of Family 06 draft v0.1 (`docs/catalog/06-effects-impairments-and-metrics.md`) and its execution/QA record.  
> **Report date:** 2026-12-29  
> **Reviewer:** OpenCode independent reviewer (`propagation-reviewer`), separate session from authoring.  
> **Reviewer model:** Grok 4.7 (`opencode-go` / `grok-4.7`)  
> **Reviewer session:** `ses_d3e606ba5ffdIj0e54GHZ5M00k`  
> **Author / authoring session:** OpenCode authoring agent for `PD-F06-001` and package preparation; environment model recorded in the frozen package as DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214). This limitation does not apply.  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.

## 1. Artifacts and hashes checked

SHA-256 was recomputed with read-only `sha256sum` on 2026-12-29. All 13 manifest rows match the frozen package §4. No mismatch was found.

| Artifact | Path | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Family 06 draft v0.1 | `docs/catalog/06-effects-impairments-and-metrics.md` | `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03` | same | Match |
| `PD-F06-001` execution/QA report | `docs/drafts/PD-F06-001_FAMILY06_DRAFT_EXECUTION_REPORT.md` | `fbd7cee17fe957bce87fc4a726f83bccd2a94c4b2ff788a6763ed62829480202` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| Family 02 v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | same | Match |
| Family 03 v0.2 | `docs/catalog/03-ionosphere.md` | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | same | Match |
| Family 04 v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | same | Match |
| Family 05 v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | same | Match |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | same | Match |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | same | Match |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | same | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | same | Match |

**External package digest (not a §4 row; a file cannot contain its own final digest):** recomputed SHA-256 of `docs/drafts/PD-F06-002_FAMILY06_REVIEW_PACKAGE.md` is `feef24f65fb9f3a43488190963526fa018fe0fb5adb66db44ec6011c0bdcfc7f`. That matches the digest recorded in `docs/README.md` for this package. It was checked as an extra integrity note only; README is not a reviewed deliverable and was not modified.

Hash match verifies byte integrity against the freeze. It is not scientific validation and not Product Owner acceptance.

## 2. Scope and verification performed

This is a documentation and traceability review against the frozen package §5 checklist, Catalog v1.0, the approved Family 01 template (`PD-F01-002` §3), and the author QA report treated as a claim. It is not an exhaustive primary-source scientific validation. No ITU-R, NOAA or WMO PDF, annex or full text was retrieved or verified.

### 2.1 Commands and direct inspections

- `sha256sum` on each §4 path, as recorded above. All matched.
- Direct read of the Family 06 draft (lines 1–597), the execution report (lines 1–52), Catalog §2.3 (Doppler and radio-noise rows), §3.4 terminology, §4.2 `MET` catalog, §5 relationship vocabulary, §10.2 Family 06 rows (lines 619–635), §10.3 seed identifiers (lines 641–643), and §12 rows for the 19 Family 06 keys plus `ITU-P.581-3` and `IARU-BAND-PLANS`.
- Direct comparison of each entry's preferred name, role, knowledge status and source/role string with Catalog §10.2 lines 623–635.
- Direct comparison of draft §10 rows (lines 541–559) with the corresponding Catalog §12 title, version/date, status, supports, limits and URL text.
- Grep of headings, anchors, index links, gap IDs, capability-matrix rows, source-reference lines and the three wording issues cited below.
- Template required label groups checked by reading all 13 entries against `PD-F01-002` §3 and package §5 item 3.

A scripted unique-identifier census and a Markdown linter were not run. Table and link checks below are from direct reading and targeted search, not from an external linter.

### 2.2 Structural results

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Primary entries | 13 canonical `CON-*` IDs, each once | 13 `####` headings, lines 61, 88, 115, 142, 171, 198, 225, 252, 281, 308, 335, 362, 389; IDs and order match Catalog §10.2 lines 623–635 | Pass |
| Anchors and index links | 13 | 13 `<a id="con-…">` anchors (lines 59, 86, 113, 140, 169, 196, 223, 250, 279, 306, 333, 360, 387) match the 13 index fragments in lines 39–51 | Pass |
| Knowledge-status partition | 12 rows beginning `Established` (including definitional `CON-BASIC-TRANSMISSION-LOSS`) + 1 Research-pending | Index lines 39–50 are Established variants; line 51 is Research-pending for `CON-SOLAR-RADIO-BURST`. Knowledge-status lines 80, 107, 134, 161, 190, 217, 244, 271, 300, 327, 354 and 381 begin `Established`; line 408 is Research-pending / `research_pending` | Pass |
| Unique row source keys | 19 canonical keys; `IARU-BAND-PLANS` not a row key | Entry source-reference lines use exactly `ITU-P.1238-13`, `ITU-P.1407-8`, `ITU-P.1853-2`, `ITU-P.2001-6`, `ITU-P.310-11`, `ITU-P.341-7`, `ITU-P.372-18`, `ITU-P.452-18`, `ITU-P.525-5`, `ITU-P.530-19`, `ITU-P.531-16`, `ITU-P.533-14`, `ITU-P.618-14`, `ITU-P.619-6`, `ITU-P.620-7`, `ITU-P.678-3`, `ITU-P.841-7`, `NOAA-GOES-XRAY`, `WMO-No.8`. `IARU-BAND-PLANS` appears only as an unused registered key in §7.1 line 472 and gap F06-G-13 line 514 | Pass |
| §10 source table | 19 rows matching Catalog §12 | Lines 541–559 are 19 rows. Title/version/status/supports/limits/URL text matches the Catalog §12 rows read (including the inherited Catalog wording “Free-space basic/basic/transmission/system loss definitions” at draft line 546 / Catalog line 718) | Pass |
| Capability cells | 104, all `EVIDENCE-NOT-ASSESSED` | §6 lines 454–466: 13 concept rows × 8 cells, each cell `EVIDENCE-NOT-ASSESSED`. Each entry also states the same eight cells as `EVIDENCE-NOT-ASSESSED` | Pass |
| Gaps | F06-G-01–F06-G-16 open | Table lines 502–517 contain all 16 IDs, consecutive, with no closure language | Pass |
| Template label groups | All required groups in each entry | Each of the 13 entries has catalog identity with an explicit alias statement, roles, typed relationships, definition, four-way applicability (four numbered items), geographic/temporal/environmental conditions, media/drivers, observables, observation/provenance, detection, models, capability cells, source/role labels, knowledge status, education notes with plain-language / accessible-science / technical-layer / misconception / accessibility labels, open questions, review metadata, and separate implementation/provider/runtime fields | Pass |

### 2.3 Authority, boundary and QA-claim checks

Names, roles, statuses and per-entry source/role strings match Catalog §10.2 lines 623–635. No taxonomy, ID, `MET` definition, source-register or status change was found in the draft. Hash match of Catalog, Product Brief, Families 01–05 and the Scientific Evidence Framework against the freeze is consistent with the author's claim that those files were not modified by `PD-F06-001`. Git history was not re-audited.

Boundary checks against Catalog §2.3, §4.2, §5 and §10.2:

- `CON-DOPPLER-SHIFT` and `CON-DOPPLER-SPREAD` are recorded as `contrasts_with`. Ionospheric spectral broadening is placed under spread. `CON-IONOSPHERIC-DOPPLER` is recorded as specializing shift, not spread. P.1407-8 public-excerpt and P.531-16 public-scope limits are preserved on the source-reference lines (draft lines 133 and 160).
- `CON-MULTIPATH` is multiple-ray propagation, with P.310-11 C31, P.1407-8 parameterization and model sources P.530-19 / P.533-14 / P.1238-13, and is not treated as synonymous with Doppler or fading or as a universal predictor.
- `CON-BASIC-TRANSMISSION-LOSS` remains `EFF` / Established definition, distinct from `MET-TRANSMISSION-LOSS`, `MET-SYSTEM-LOSS` and received-power metrics. Field strength is kept outside `MET`. No numeric loss value is invented.
- §4.2 reproduces Catalog §4.2 metric groups and category-5 operational reports (`OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT`, `OBS-QSO-LOG`) as notes only. The P.581-3 mention at draft line 435 reproduces Catalog §4.2 line 197; `ITU-P.581-3` is registered in Catalog §12 line 760 and is correctly not counted as a Family 06 row source key. No `MET` value, formula, threshold or record is created.
- External noise, interference and receiver-generated noise are kept distinct. `CON-RADIO-NOISE-SOURCES` is a non-exhaustive parent `composed_of` the four named children; atmospheric gas/cloud/rain/Earth emission noise stays under `CON-NOISE`.
- `CON-SOLAR-RADIO-BURST` remains Research-pending with `pending: direct solar radio-burst source required`. NOAA-GOES-XRAY is context only. Distinction from `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` is preserved.
- `CON-DEPOLARIZATION` is kept distinct from `MET-POLARIZATION-MISMATCH-LOSS`. P.310-11 A4 / A6 and P.341-7 distinctions are preserved. No XPD value is invented.
- `CON-FADING-ENHANCEMENT` is an effect, not a single attenuation mechanism. Availability/reliability metrics remain boundaries. No fade statistic or margin is invented.
- Model/service scopes in §7.2 and entry applicability item 4 are labeled as model/service scope, not physical boundaries or amateur validation, for the sources named in package §5 item 8. Amateur allocations and `IARU-BAND-PLANS` are explicitly unverified (F06-G-13).

Author QA claims in `docs/drafts/PD-F06-001_FAMILY06_DRAFT_EXECUTION_REPORT.md` §§1–3 (13/13 IDs, 19 keys, 12+1 status partition, 104 cells, 16 gaps, 13 anchors, boundary preservation, metadata-only verification, declared hashes) were re-checked against the draft and Catalog and are supported, except for the minor wording defects in R-01–R-03, which the QA summary does not identify. The QA statement that review had not started (execution report lines 17 and 46; draft §11.2 line 576) was true at those documents' freeze and is not treated as a false claim. See R-04.

Spot-checks of cross-referenced `CON-*`, `MET-*`, `SIG-*` and `OBS-*` identifiers used in the draft (`SIG-FIELD-STRENGTH`, `OBS-FIELD-STRENGTH`, `SIG-LIGHTNING-SFERIC`, `SIG-GOES-XRAY`, `OBS-GOES`, category-5 `OBS-*` IDs, and the `MET-*` groups) found them in Catalog §4.2 or §10.3. No invented concept or metric identifier was found in those checks. The author's exact count of “50” identifiers was not independently recomputed by script.

No acceptance language is used as a reviewer verdict. The draft and execution report correctly leave Product Owner acceptance pending.

## 3. Findings

No Critical or Major findings. Three Minor documentation defects and two Informational notes.

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/06-effects-impairments-and-metrics.md`, `CON-NOISE` models line, line 241 | Malformed source-key token `ITU-ITU-P.372-18` (doubled `ITU-`). | The canonical source-reference line at line 243 correctly reads `direct: ITU-P.372-18 …; model: ITU-P.372-18; context: ITU-P.533-14` and matches Catalog §10.2 line 629. Line 241 alone says `ITU-ITU-P.372-18`. Targeted search found this doubled prefix only once. | In a later authorized edit, replace `ITU-ITU-P.372-18` with `ITU-P.372-18`. Do not treat this as a new source key or a status change. Not blocking. |
| R-02 | Minor | Same file, `CON-GALACTIC-COSMIC-NOISE` education notes, line 355, contrasted with applicability item 2 at line 343 | Plain-language education text asserts a band emphasis (“especially for sensitive VHF/UHF reception”) that is not in the Catalog scope for this concept and is inconsistent with the entry's own “no invented range” statement. | Catalog §10.2 line 633 scope is “Galactic/cosmic background; `part_of` `CON-RADIO-NOISE-SOURCES`.” The only registered frequency scope in the entry is ITU-P.372-18 background noise 0.1 Hz–100 GHz as model/source scope (line 345 and §10 line 547), not a VHF/UHF operating claim. Line 343 says no typical operating range is established and no range is invented. | Qualify or remove the VHF/UHF clause so plain language does not add an unsourced operating-range claim. A teaching simplification, if retained, must be labeled as such and not as catalog-established applicability. Not blocking. |
| R-03 | Minor | Same file, `CON-DOPPLER-SHIFT` education technical layer, line 162 | Teaching text calls both ITU-P.1407-8 and ITU-P.531-16 “public excerpts,” which misstates the Catalog-recorded verification mode for P.531-16. | Draft source-reference line 160, matching Catalog §10.2 line 626, correctly distinguishes P.1407-8 (“public excerpt verified, full text not reviewed”) from P.531-16 (“public scope verified, full text not reviewed”). Line 162 collapses both to “public excerpts.” The binding source string is still correct, so this is a wording inconsistency, not a status or role upgrade. | Align the education technical layer with line 160: public excerpt for P.1407-8; public scope, full text not reviewed, for P.531-16. Not blocking. |
| R-04 | Informational | Draft §11.2 line 576 and per-entry review metadata (for example lines 83, 110, 137); execution report lines 17 and 46 | Frozen artifacts still say independent review `PD-F06-002` is `BACKLOG` / not started. | Those statements match the documents' own freeze dates (draft and QA report 2026-12-28; package prepared 2026-12-29 before reviewer execution). Backlog status `IN_PROGRESS` and this report supersede that historical sentence. Editing the frozen draft during review would violate change control. | Do not correct the frozen v0.1 text as part of this review. Product Owner records review completion in the backlog. A version increment is needed only if the Product Owner wants the family document itself to carry the review result. |
| R-05 | Informational | Draft §10 line 546; Catalog §12 line 718 | “Free-space basic/basic/transmission/system loss definitions” looks duplicated, but it is a faithful reproduction of Catalog §12, not a Family 06 invention. | Both lines use the same supports cell. Package §5 requires §10 metadata to match Catalog §12. Changing only the family document would create a register divergence. | Leave the Family 06 reproduction aligned with Catalog. Any cleanup of the doubled “basic” belongs to a separately authorized Catalog source-register correction, not to this review. |

R-01–R-03 are documentation inconsistencies. They are not taxonomy, status, source-role or evidence-class defects. F06-G-01–F06-G-16 remain legitimate open questions and evidence limitations, not defects: metadata-only source verification, P.1407-8/P.531-16 full-text limits, the missing direct solar radio-burst source, unverified amateur band plans, and unassessed capability cells are disclosed and not silently closed.

## 4. Disposition of prior findings

No prior Family 06 independent-review findings exist. None to disposition as resolved, partially resolved or not resolved.

Family 01–05 review lessons and Scientific Evidence Framework v0.2 non-inference rules were used only as quality context. They are not findings against this draft. This review did not reopen accepted Family 01–05 or Scientific Evidence Framework records. Hash match shows those files are unchanged relative to the freeze.

## 5. Verification limits

- No primary ITU-R, NOAA or WMO full text, PDF or annex was opened. Source-scope statements were checked only against Catalog §12 register metadata and the draft's reproduction of that metadata. This review does not validate scientific content, amateur suitability, numeric model accuracy or URL liveness.
- Phase 2.3.5–2.3.7 limitations and the Catalog's P.1407-8 public-excerpt and P.531-16 public-scope limits are inherited. They were confirmed as preserved, not re-verified against primary text.
- Markdown was inspected by reading and targeted search. No dedicated Markdown linter, link checker or table parser was run. The three relative document links in line 5 (`../README.md`, `../PROPAGATION_CATALOG.md`, `../PRODUCT_BRIEF.md`) point at files that were read. The 13 local anchors match the index. External URLs in §10 were not fetched.
- The author's “50 identifiers” census was spot-checked, not recomputed by script.
- Git diff and commit history were not re-audited. Byte identity of the frozen authoritative files was verified by SHA-256 only.
- An initial shell invocation was denied; subsequent `sha256sum` calls succeeded and are the hash evidence above. No hash result in this report is inferred.
- This reviewer did not modify any reviewed artifact and did not implement R-01–R-03.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 06 draft v0.1 covers all 13 canonical concepts once, preserves Catalog names, roles, statuses and source/role strings, keeps the required Doppler, `MET`, field-strength, noise/interference/receiver-noise, radio-noise hierarchy, solar-burst/SID, depolarization and category-5 boundaries, leaves all 104 capability cells `EVIDENCE-NOT-ASSESSED`, and keeps F06-G-01–F06-G-16 open without invented metric values or validation claims. The three Minor findings are local wording defects. They do not require correction before the Product Owner may consider the draft.

**Recommendation to the Product Owner:** The draft may be considered for acceptance with R-01, R-02 and R-03 recorded as non-blocking minor findings, consistent with prior family practice of recording minors without applying them in the accepted text. If a correction pass is preferred, it should be a separately authorized version increment limited to those three wording fixes, with hashes recomputed and traceability preserved. Do not treat this verdict as acceptance. Do not close F06-G-01–F06-G-16, upgrade `CON-SOLAR-RADIO-BURST`, or infer capability, provider or validation status from this review.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
