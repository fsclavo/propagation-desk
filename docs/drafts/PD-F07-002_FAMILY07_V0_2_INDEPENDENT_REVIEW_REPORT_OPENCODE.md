# PD-F07-002 — Follow-up Independent Review Report (Family 07 v0.2 editorial revision)

> **Task / review ID:** `PD-F07-002` — follow-up independent review of Family 07 v0.2 editorial revision  
> **Report date:** 2026-12-29  
> **Primary artifact:** `docs/catalog/07-observations-models-and-evidence.md` (draft v0.2, 2026-12-29)  
> **Frozen package:** `docs/drafts/PD-F07-002_FAMILY07_V0_2_REVIEW_PACKAGE.md`  
> **Verdict:** `APPROVED`  
> **This report is not Product Owner acceptance.**

## 1. Header and independence

- **Reviewer identity:** OpenCode independent reviewer agent (`propagation-reviewer` session), not the authoring agent and not the prior v0.1 review session.
- **Reviewer model:** Grok 4.7; provider ID `opencode-go`; model ID `grok-4.7`.
- **Reviewer session:** `ses_d3d192c45ffdpkWzJ64bvMkhjH` (Code Mode `sessionID` global in this session).
- **Author / authoring session:** OpenCode authoring agent for `PD-F07-001`, prior `PD-F07-002` package preparation and the v0.2 editorial correction, as stated in the frozen package §2. Environment model recorded there: DeepSeek V4.1 Flash 1214 (`opencode-go`). Author session identifier is not stored in project files and was not available to this reviewer.
- **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214, per the frozen package). This is not a same-model self-review of the v0.2 editorial revision. The prior v0.1 review also used Grok 4.7, but in a different session (`ses_d3d2d8c03ffdSWNxoHyo2qiePx`, as recorded in that historical report). This follow-up is a separate session. The prior report was read only as a frozen package artifact, not as proof.
- **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

## 2. Artifacts and hashes checked

SHA-256 was recomputed with read-only `sha256sum` calls. Some multi-file and scripted commands were rejected (`permission.rejected`); the digests below were obtained from successful single-file or small-batch calls. Every §4 artifact matched its declared digest. No mismatch was found.

| Artifact | Path | Declared SHA-256 | Reviewer result |
| --- | --- | --- | --- |
| Family 07 draft v0.2 | `docs/catalog/07-observations-models-and-evidence.md` | `7a9146e86d3b9b91b0488c99013c925ca7813b516827dfe60353567875dcfcde` | Match |
| Prior v0.1 independent review report | `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | `ba70011c018957757320468e1f89732c0049b3c7e0dd70db02515bb70f0be2d6` | Match; file not overwritten |
| Prior v0.1 frozen review package | `docs/drafts/PD-F07-002_FAMILY07_REVIEW_PACKAGE.md` | `5b65c3c3b9199ad30fc686b28d2e8f5eb95a82b12ff11018dc89e9c6d14433dc` | Match |
| `PD-F07-001` execution/QA report | `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` | `644a07354f847e539d045b3764fea128511d71104ec1d6bc6351a39c625aa816` | Match; historical v0.1 claim set, not proof |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | Match |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | Match |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | Match |
| Family 02 v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | Match |
| Family 03 v0.2 | `docs/catalog/03-ionosphere.md` | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | Match |
| Family 04 v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | Match |
| Family 05 v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | Match |
| Family 06 v0.2 (metadata-updated) | `docs/catalog/06-effects-impairments-and-metrics.md` | `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946` | Match |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | Match |
| `PD-F01-012` handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | Match |

**External package digest (not in §4, because a file cannot contain its own final digest):** `sha256sum` of `docs/drafts/PD-F07-002_FAMILY07_V0_2_REVIEW_PACKAGE.md` returned `db36bd10143f3baa60d0ee6dfc3c6f6b0d7ee5f5994d81cf2e706ec675a83095`. That matches the digest recorded in `docs/README.md` (Family 07 v0.2 follow-up package row) and `docs/PROJECT_BACKLOG.md` (2026-12-29 follow-up package entries). Hash match is integrity only.

**Overwritten v0.1 baseline:** the historical v0.1 draft digest `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4` is recorded in the prior package, prior report, execution report, current v0.2 change record, README and backlog. Those bytes are not retained as a separate file. This reviewer did not recompute that historical digest and did not perform a byte-level v0.1↔v0.2 diff.

## 3. Scope and verification performed

This is a follow-up documentation and editorial-closure review of Family 07 v0.2. It checks closure of prior findings R-01 and R-02, disposition of R-03 and R-04, and preservation of the v0.1 Catalog/SEF/template invariants. It is not scientific validation, not a primary-source audit, and not Product Owner acceptance.

Author QA in `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` and the prior v0.1 review report were treated as claims and checked against the current draft, Catalog and SEF. They were not treated as proof. The execution report still describes v0.1 and says `PD-F07-002` was not started (execution report lines 18 and 45). That is a frozen historical snapshot. The current v0.2 document and backlog supersede it for review status. The execution report was not edited.

### 3.1 Commands and tool limits

- Used: `sha256sum` on all 16 §4 artifacts and on the follow-up package itself. All returned digests matched the declared or externally recorded values.
- Used: direct `Read` of the current Family 07 v0.2 draft (379 lines), the frozen follow-up package, the prior v0.1 report, the v0.1 execution report, Catalog §§4.1–4.4, §7.1–§7.4, §8.1, §10.1–§10.3, §12 rows used by Family 07, and §13.3; SEF §§2.2, 5.1–5.3, 8, 9 and 14.1; template conventions §1–§2; README and backlog status lines for `PD-F07-001`/`PD-F07-002`.
- Used: `Grep` for `#### CON-` headings, seed/capability/gap identifiers, category-5 and `ITU-P.531-16` wording, concrete `MOD-*`/`EVD-*` IDs, and README/backlog task state.
- Not used: URL/PDF/annex retrieval; markdown linter; a scripted table-diff. A Python cell-comparison command was attempted and rejected by shell permission. Structural comparisons below are from direct reading and search, not from a program the reviewer executed.
- Not modified: any reviewed artifact, prior report/package, execution report, Catalog, Product Brief, SEF, Family 01–06, README, backlog or governance file.

### 3.2 Structural counts

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Family 07 physical/domain `#### CON-*` headings | 0 | 0 (search of the draft returned no matches) | Pass |
| Catalog §10.2 family counts cited by the draft | 30+24+45+8+9+13 = 129; no Family 07 concept family | Catalog §10.1 line 469 states 129 physical/domain concepts and the same family split. Individual concept rows were not re-enumerated. | Pass for the stated header/count sentence |
| `SIG-*` seeds | 16, exact Catalog §10.3 set | 16 rows, draft lines 57–72, same IDs and order as Catalog line 641 | Pass |
| `OBS-*` seed examples | 17, exact Catalog §10.3 set | 17 rows, draft lines 80–96, same IDs and order as Catalog line 642 | Pass |
| `MET-*` seed examples | 12, exact Catalog §10.3 set | 12 IDs in §3.5 (lines 132–136): 4+4+2+1+1, same set as Catalog line 643; grouped by Catalog §4.2 rather than §10.3 list order | Pass |
| `CAP-*` question IDs | 8, questions not entity namespaces | 8 rows, draft lines 147–154; question text and typical linked entities match Catalog §8.1 lines 368–375 | Pass |
| Provenance categories | 5 | §4.1 table, lines 166–170, categories 1–5 | Pass |
| Concrete `MOD-*` / `EVD-*` IDs or instance records | 0 | Search for concrete `MOD-`/`EVD-` identifiers returned no matches. Requirements/governance only (§3.3–§3.4). | Pass |
| §10 context source rows | 27, matching Catalog §12 metadata | 27 keys, lines 313–339. Manual cell comparison against the corresponding Catalog §12 rows found no title/version/status, supports, limits or URL content mismatch. Family 07 wraps keys in backticks; that is formatting, not a register change. | Pass, with manual-comparison limit |
| Gaps | F07-G-01–F07-G-15, open | All 15 present once in §8.1 lines 271–285; none closed | Pass |
| `OBS-FIELD-STRENGTH` as an extra seed | Not an 18th seed | Appears only in the §3.5 outside-`MET` row, line 137. Absent from the 17-row §3.2 table. | Pass |

### 3.3 Prior-finding closure

**R-01 is closed.** The five category-5 seed rows no longer put `(category 5)` in the theme column. Lines 90–94 (`OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT`, `OBS-QSO-LOG`) each state that Catalog §7.2 classifies the report type as category 5, that this draft assigns no stored provenance category, and that no record is created. Line 139 no longer says those identifiers “remain category-5 `OBS`/`SIG` records.” It now says Catalog §4.2/§7.2 classify the report types as category 5, that they belong to `OBS`/`SIG` with bias/caveats, and that this draft assigns no stored provenance category and creates no records. That matches Catalog §4.2 lines 201–206 and §7.2 lines 336–342, which classify report types and do not register instance records. §4.1 line 162, F07-G-12 line 282 and Appendix A line 372 remain consistent: no category is assigned to any seed or record. No new record, value or stored provenance assignment was introduced.

**R-02 is closed.** Draft §3.3 line 114 now parenthesizes `ITU-P.531-16` as “satellite network planning; not all effects equal at all frequencies; scintillation short-term limits.” That is the Catalog §12 applicability-limit cell at Catalog line 777, reproduced again at draft §10 line 318. The prior phrase “public-scope limits” is absent from the current draft. Line 217’s shorter “P.531-16 satellite planning” is consistent with that limit and is not a competing applicability statement. No source role, status or scope was changed.

**R-03 is dispositioned, not a remaining defect.** v0.2 front matter (lines 3, 7 and 9), §11.1 lines 351–352, §11.2 lines 358–361, Appendix A line 376 and the footer line 379 record the v0.1 review report path, reviewer model/session, verdict `APPROVED WITH MINOR FINDINGS`, the historical v0.1 digest, application of R-01/R-02, informational disposition of R-03/R-04, and that v0.2 was not independently re-reviewed and is not accepted. Those statements were accurate at freeze, before this follow-up review. README and backlog, read in place and not edited, record `PD-F07-001` and `PD-F07-002` as `REVIEW`, not accepted, and record this follow-up package as prepared with review then pending. The frozen execution report still says review was not started; that file is a historical record and was correctly left unchanged.

**R-04 is retained as informational, with no required change.** `OBS-FIELD-STRENGTH` remains only in the MET-boundary row (line 137), in the same notation as Catalog §4.2 line 199. It is not an eighteenth `OBS-*` seed. The 16/17/12 seed counts are unchanged.

### 3.4 Invariants that remain intact

- **Seed/record honesty.** Seed tables still state that identifiers are illustrative and that no record, value, calibration, unit or formal concept link is created. No capability cell, MET value, formula, threshold or validation claim is created.
- **Five provenance categories.** Definitions at draft lines 166–170 still match Catalog §7.1 lines 326–330 in category meaning. Example cells remain slightly condensed relative to Catalog (for example “temperature, humidity, wind” as “weather variables”). The prior v0.1 review noted that condensation and did not charge it. It is not a v0.2 regression and is not re-raised.
- **Category-5 caveats.** WSPR, RBN, PSK Reporter, operator/RST and QSO/log distinctions at lines 178–182 still match Catalog §7.2 lines 336–340. Absence of spots/reports is not treated as absence of propagation (lines 174, 208 and 300). Category 5 is not the sole validation basis (lines 123 and 174, citing SEF §14.1 item 5). That citation matches SEF line 289.
- **Ionogram lineage.** Draft §4.3 lines 186–190 match Catalog §7.3 lines 346–349. No raw data or scaled value is created.
- **GOES versus L1 / operational history.** Draft §4.4 lines 198–203 and the corresponding §10 rows preserve the Catalog §7.4/§12 boundaries: GOES X-ray and proton are geostationary near-Earth products, not ionospheric absorption, HF field strength, D-region electron density or L1/IMF; D-RAP is a separate model; current arrangement is SOLAR-1 primary and ACE backup until IMAP I-ALiRT has 24/7 coverage; DSCOVR real-time ingest/processing stopped June 2026 with historical archive distinct; notice date 2026-06-30 21:35 UTC. These statements are attributed to Catalog metadata, not to a live feed. No provider integration or runtime claim is made.
- **MOD / EVD / MET / CAP boundaries.** Required fields at lines 104–124 track Catalog §4.1/§4.3 and SEF §§3.1, 5 and 7.1. `EV-0`–`EV-4`, the eight `CLAIM-*` statuses and the four `VERIFY-*` labels are listed and explicitly not applied. No EV→`EVIDENCE-*` mapping. MET groups and caveats at lines 132–137 match Catalog §4.2 lines 194–199.
- **SEF v0.2 non-inference.** Draft §§5.2–5.3 and §6 keep prediction, observation, detection, comparison, explanation and validation distinct, and keep Catalog knowledge status, `EVIDENCE-*`, `EV-*`, `CLAIM-*`, `VERIFY-*`, `IMPL-*`, `INTEGRATION-*` and `RUNTIME-*` non-inferential. Product Owner remains the sole claim approver (lines 121 and 223). Comparison outcomes `agreement` / `disagreement` / `insufficient evidence` / `not comparable` match SEF §8 lines 215–218. No numeric confidence, threshold or validation result is invented. `VERIFY-METADATA-ONLY` is limited to Catalog/SEF metadata review (lines 9, 222 and 263).
- **Sources.** No new source key, role or status. §10 is a context/reference extract, not a concept-row role assignment. The 27-row metadata cells match the Catalog §12 cells read for this review.
- **Template fit.** The Family 01 per-concept skeleton does not apply as concept entries because Catalog §10.2 assigns Family 07 no physical/domain concepts. The draft still has front matter, coverage, boundaries, source register, open gaps, education notes, review/change record and an appendix QA table, which is the applicable subset of `PD-F01-002`.
- **Links.** The four relative links at draft line 5 resolve to `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` and `docs/PRODUCT_BRIEF.md`, all of which were read. No link checker was run. External URLs were not fetched.
- **Task state.** README and backlog, consulted in place, do not mark `PD-F07-001` or `PD-F07-002` accepted and do not treat this follow-up review as already executed. The v0.2 digest they record matches the recomputed digest.

## 4. Findings

No new findings.

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| — | — | — | No Critical, Major, Minor or Informational defect was found in Family 07 v0.2 against the authorized checklist. | R-01 and R-02 closure text, R-03/R-04 disposition, seed/source/gap counts and recomputed hashes are recorded in §§2–3 and §5. | None. Do not edit the frozen v0.2 as part of this review. |

The freeze-time sentence that v0.2 “has not been independently re-reviewed” (draft lines 3, 9, 352, 360, 363 and 379) was accurate when the artifact was frozen. It will not update itself when this report is written. That is expected change control, not a defect in the reviewed text. A later metadata note citing this report is optional and belongs to a separate Product Owner decision; it is not a correction required by this review.

## 5. Disposition of prior findings

No other prior Family 07 independent-review findings exist. Family 01–06 and Scientific Evidence Framework review lessons were used only as quality context (status non-inference, metadata-only honesty, and not treating a freeze-time status sentence as a content defect). They are not reopened.

| Prior item | Disposition | Evidence |
| --- | --- | --- |
| R-01 Minor — category-5 seed-table labels versus no stored assignment; line 139 “category-5 `OBS`/`SIG` records” | **Closed** | Theme cells at lines 90–94 contain no `(category 5)`. Each disposition cell uses Catalog §7.2 type-classification plus “assigns no stored provenance category and creates no record.” Line 139 uses “belong to `OBS`/`SIG`” and an explicit no-record statement. §4.1 line 162, F07-G-12 line 282 and Appendix A line 372 agree. |
| R-02 Minor — `ITU-P.531-16` parenthetical “public-scope limits” versus Catalog §12 applicability limits | **Closed** | Line 114 parenthetical and line 318 applicability cell both use “Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits,” matching Catalog line 777. “public-scope limits” is absent. No role/status/scope change. |
| R-03 Informational — freeze-time review-status wording | **Addressed in v0.2 metadata; no remaining defect** | §11.1–§11.2, front matter, Appendix A and footer record the v0.1 report, verdict, historical digest and non-acceptance. They honestly said, at freeze, that v0.2 had not yet been independently re-reviewed. README/backlog agree and remain `REVIEW`. The frozen execution report was correctly left as a historical snapshot. |
| R-04 Informational — `OBS-FIELD-STRENGTH` MET-boundary mention is not an extra seed | **Retained; no change required** | Still only at line 137. Not in the 17-row seed table. 16/17/12 counts unchanged. |
| Other prior Family 07 findings | Not applicable | None exist. |

## 6. Verification limits

- **No byte-level v0.1↔v0.2 diff.** The reviewed v0.1 draft bytes were replaced in place by the authorized v0.2 revision and are not retained as a separate file. Closure was verified against the prior findings, the v0.2 revision metadata and the current text, not by diffing the overwritten baseline. The historical v0.1 digest was not recomputed.
- **No scripted source-cell diff.** A Python comparison command was permission-denied. The 27-row comparison was manual. A missed whitespace or punctuation difference in a long §12 cell is possible, though none was seen. Family 07 backtick wrapping of source keys was treated as formatting.
- **Concept-row census:** the 129 count was checked against Catalog §10.1’s stated family split, not by recounting every `CON-*` row.
- **No primary-source verification.** No ITU-R, NOAA, WMO, agency or journal PDF, URL, clause or annex was fetched. Operational history was checked only as Catalog §7.4/§12 metadata. `VERIFY-METADATA-ONLY` remains the correct limit. This review does not validate propagation models, amateur suitability, live-feed status or provider terms.
- **No markdown linter or link crawler.** Four local relative links were confirmed by opening the targets. External URLs were not opened.
- **README and backlog** were consulted in place for task-state and hash consistency and were not modified. Their own file hashes are not in the §4 manifest and were not recomputed.
- **Catalog §13.3 and SEF §13** still describe Family 07 / family documents as planned in those older authority texts. Family 07 v0.2 does not amend those documents and does not claim that it does. That currency lag is outside this editorial-closure review and was not charged to v0.2.
- **No implementation, architecture, provider or MVP review** was in scope, and none was performed.
- **Hash match is not scientific correctness.** It establishes that the frozen files read for this review are the files named in the manifest.

## 7. Verdict and recommendation

**Verdict: `APPROVED`**

Family 07 v0.2 closes the two prior minor findings without creating records, values, claims, capability cells, source keys, roles or statuses. R-01’s category-5 wording now separates Catalog type classification from stored provenance assignment. R-02’s `ITU-P.531-16` parenthetical now uses the Catalog §12 applicability limits, and the binding §10 row matches. R-03 metadata is synchronized and honest at freeze. R-04 remains an informational boundary mention, not an extra seed.

The invariants checked here remain intact: 0 Family 07 §10.2 concept headings; 16/17/12 Catalog §10.3 seeds; 8 `CAP-*` question IDs and no capability cells; 5 provenance categories and no seed/record category assignment; 0 concrete `MOD-*`/`EVD-*` IDs or instance records; 27 context rows consistent with Catalog §12 on manual comparison; 15 gaps left open; SEF v0.2 vocabularies referenced and not applied or redefined. All 16 manifest hashes matched.

**Recommendation to the Product Owner:** Family 07 v0.2 is suitable for acceptance consideration. Acceptance, if given, must remain an explicit Product Owner decision and must not be inferred from this verdict. Do not treat acceptance as closing F07-G-01–F07-G-15, as scientific validation, as primary-source verification, or as authorization to create linked-entity records. If the Product Owner wants the family document itself to cite this follow-up report, that is an optional later metadata increment, not a correction required by this review. The frozen v0.1 report, v0.1 package and v0.1 execution report should remain unchanged historical records.

## 8. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
