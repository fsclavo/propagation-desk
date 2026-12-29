# PD-F07-002 — Independent Review Report (Family 07 draft v0.1)

> **Task / review ID:** `PD-F07-002` — independent review of Family 07 draft v0.1  
> **Report date:** 2026-12-29  
> **Primary artifact:** `docs/catalog/07-observations-models-and-evidence.md` (draft v0.1, 2026-12-29)  
> **Frozen package:** `docs/drafts/PD-F07-002_FAMILY07_REVIEW_PACKAGE.md`  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **This report is not Product Owner acceptance.**

## 1. Header and independence

- **Reviewer identity:** OpenCode independent reviewer agent (`propagation-reviewer` session), not the authoring agent.
- **Reviewer model:** Grok 4.7; provider ID `opencode-go`; model ID `grok-4.7`.
- **Reviewer session:** `ses_d3d2d8c03ffdSWNxoHyo2qiePx` (session global available in this session).
- **Author / authoring session:** OpenCode authoring agent for `PD-F07-001` and for package preparation, as stated in the frozen package §2. Environment model recorded there: DeepSeek V4.1 Flash 1214 (`opencode-go`). Author session identifier is not stored in project files and was not available to this reviewer.
- **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214, per the frozen package). This is not a same-model self-review.
- **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

## 2. Artifacts and hashes checked

SHA-256 recomputation was **not performed**. Two read-only `sha256sum` attempts via the shell tool were rejected (`permission.rejected` / “Permission denied: shell”). No other local hashing tool was available. Declared digests below are copied from the frozen package §4. **Match/mismatch is not established.** This is a verification limitation, not a demonstrated hash mismatch and not, by itself, a defect in Family 07.

| Artifact | Path | Declared SHA-256 (package §4) | Reviewer result |
| --- | --- | --- | --- |
| Family 07 draft v0.1 | `docs/catalog/07-observations-models-and-evidence.md` | `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4` | Not recomputed; file read in full |
| `PD-F07-001` execution/QA report | `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` | `644a07354f847e539d045b3764fea128511d71104ec1d6bc6351a39c625aa816` | Not recomputed; file read in full |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | Not recomputed; relevant sections read |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | Not recomputed; not substantively re-audited beyond package role |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | Not recomputed; §§2.2, 3, 4, 5, 6, 7, 8, 11, 14.1 read |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | Not recomputed; unchanged status not hash-verified |
| Family 02 v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | Not recomputed; unchanged status not hash-verified |
| Family 03 v0.2 | `docs/catalog/03-ionosphere.md` | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | Not recomputed; unchanged status not hash-verified |
| Family 04 v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | Not recomputed; unchanged status not hash-verified |
| Family 05 v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | Not recomputed; unchanged status not hash-verified |
| Family 06 v0.2 (metadata-updated) | `docs/catalog/06-effects-impairments-and-metrics.md` | `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946` | Not recomputed; unchanged status not hash-verified |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | Not recomputed; skeleton/conventions read |
| `PD-F01-012` handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | Not recomputed; not re-audited beyond package role |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | Not recomputed; §1 and §8 read and applied |

The frozen package is not in its own §4 manifest. Backlog text records an external package digest `5b65c3c3b9199ad30fc686b28d2e8f5eb95a82b12ff11018dc89e9c6d14433dc`. That digest was **not** recomputed.

Execution-report §3 declared hashes for the draft, Catalog, SEF, `PD-F01-012` and `PD-F01-002` are textually identical to the package §4 values. That is a cross-document consistency check only, not cryptographic verification.

## 3. Scope and verification performed

This is a documentation and traceability review of Family 07 draft v0.1 against Catalog §4, §7, §8, §9, §10.2, §10.3, §12 and §13.3, Scientific Evidence Framework v0.2, and the approved Family 01 template/conventions where they still apply to a family with no physical/domain concepts. It is not scientific validation and not a primary-source audit.

Author QA in `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` was treated as a claim set and checked against the draft and Catalog/SEF text. It was not treated as proof.

### 3.1 Commands and tool limits

- Attempted: `sha256sum` on the §4 artifacts (shell). Result: permission denied. Not retried successfully.
- Used: direct `Read` of the draft (all 376 lines), the execution report (all 49 lines), the frozen package, the review template, Catalog §§4–9, §10.2 family headers, §10.3, §10.5, §12 source rows used by Family 07, and §13.3; SEF §§2.2–8, §11 and §14.1; template conventions §1–§2; README and backlog status lines for `PD-F07-001`/`PD-F07-002`.
- Used: `Grep` for `#### CON-` headings, seed/capability/gap identifiers, provenance wording, and Catalog source-key rows.
- Not used: URL/PDF/annex retrieval; markdown linter; scripted table-diff or scripted ID-set diff (shell unavailable). Structural comparisons below are from direct reading and search, not from a program the reviewer executed.

### 3.2 Structural counts

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Family 07 physical/domain `#### CON-*` headings | 0 | 0 (search of the draft returned no matches) | Pass |
| Catalog §10.2 family counts cited by the draft | 30+24+45+8+9+13 = 129; no Family 07 concept family | Catalog headers at lines 478, 513, 542, 592, 605 and 619 state 30, 24, 45, 8, 9 and 13. Sum is 129. §10.5 structural exceptions are separate. | Pass for stated headers. Individual concept rows were not re-enumerated. |
| `SIG-*` seeds | 16, exact Catalog §10.3 set | 16 rows, draft lines 57–72, same IDs and order as Catalog line 641 | Pass |
| `OBS-*` seed examples | 17, exact Catalog §10.3 set | 17 rows, draft lines 80–96, same IDs and order as Catalog line 642 | Pass |
| `MET-*` seed examples | 12, exact Catalog §10.3 set | 12 IDs in §3.5 groups (4+4+2+1+1), same set as Catalog line 643; grouped by Catalog §4.2 rather than §10.3 list order | Pass |
| `CAP-*` question IDs | 8, questions not entity namespaces | 8 rows, draft lines 147–154; question text and typical linked entities match Catalog §8.1 lines 368–375 | Pass |
| Provenance categories | 5 | §4.1 table, lines 166–170, categories 1–5 | Pass |
| Concrete `MOD-*` / `EVD-*` IDs or instance records | 0 | No concrete `MOD-*` or `EVD-*` identifier created. Requirements/governance only (§3.3–§3.4). | Pass |
| §10 context source rows | 27, matching Catalog §12 metadata | 27 keys, lines 313–339. Manual cell comparison against the corresponding Catalog §12 rows found no title/version/status, supports, limits or URL content mismatch. Family 07 wraps keys in backticks; that is formatting, not a register change. | Pass, with manual-comparison limit |
| Gaps | F07-G-01–F07-G-15, open | All 15 present once in §8.1 lines 271–285; none closed | Pass |
| Catalog §12 unique key count cited at draft line 45 | 94 | Section row spans: §12.1 lines 717–741 = 25; §12.2 lines 747–765 = 19; §12.3 lines 771–784 = 14; §12.4 lines 790–811 = 22; §12.5 lines 817–830 = 14. Total 94. | Pass |

### 3.3 Boundary checks that passed

- **Seed/record honesty.** Seed tables state that identifiers are illustrative and that no record, value, calibration, unit or formal concept link is created. `OBS-FIELD-STRENGTH` appears only in the §3.5 “outside `MET`” row (line 136), reproducing Catalog §4.2 line 199. It is not added to the 17-seed table. See R-04.
- **Five provenance categories.** Definitions at draft lines 166–170 match Catalog §7.1 lines 326–330. Example cells are slightly condensed (for example “temperature, humidity, wind” becomes “weather variables”) without changing category meaning. Categories are described as per stored value/record, not per concept (draft lines 26, 162). The residual wording tension is R-01, not a missing category.
- **Category-5 caveats.** WSPR, RBN, PSK Reporter, operator/RST and QSO/log distinctions at lines 178–182 match Catalog §7.2 lines 336–340. Absence of spots/reports is not treated as absence of propagation (lines 174, 208, 300). Category-5 is not the sole validation basis (line 123 and line 174, citing SEF §14.1 item 5). That citation matches SEF line 289.
- **Ionogram lineage.** Draft §4.3 lines 186–190 match Catalog §7.3 lines 346–349: raw echo data versus processed visualization; processing-chain fields; `foF2` / `foEs` / `h′F` / `M(3000)F2` as category 2; `MUF(3000)F2 = foF2 × M(3000)F2` as category 3. No raw data or scaled value is created. Category 2 examples in the §4.1 table also retain `foF1`, consistent with Catalog §7.1.
- **GOES versus L1 / operational history.** Draft §4.4 lines 198–203 and the `NOAA-SOLAR-WIND` / `NOAA-SOLAR-WIND-CHANGES` / `NOAA-ACE` / `NOAA-GOES-*` / `NOAA-DRAP` §10 rows preserve: GOES X-ray and proton are geostationary near-Earth products, not ionospheric absorption, HF field strength, D-region electron density or L1/IMF; D-RAP is a separate model using GOES input; current arrangement is SOLAR-1 primary and ACE backup until IMAP I-ALiRT has 24/7 coverage; DSCOVR real-time ingest/processing stopped June 2026 with historical archive distinct; notice date 2026-06-30 21:35 UTC. These statements are attributed to Catalog metadata dated 2026-12-22, not to a live feed. No provider integration or runtime claim is made.
- **Network bias.** Lines 207–209 state sparse/biased coverage, non-ground-truth observations, and no invented numeric coverage/bias/quality/confidence. Consistent with Catalog §7.2/§11 item 12 and SEF §6/§7.2.
- **MOD / EVD / MET / CAP boundaries.** MOD required fields at lines 104–112 track Catalog §4.1/§4.3 and SEF §7.1 (version/date/status, method type, inputs/outputs, scope, service versus amateur suitability, source key, revalidation, geometry not RF validation). No MOD record, ranking or amateur-suitability claim. EVD/claim fields at lines 120–124 track Catalog §4.1 and SEF §3.1/§5. `EV-0`–`EV-4`, the eight `CLAIM-*` statuses and the four `VERIFY-*` labels are listed and explicitly not applied. No EV→`EVIDENCE-*` mapping. MET groups and caveats at lines 132–137 match Catalog §4.2 lines 194–199, including field strength outside `MET` and category-5 reports not being `MET` metrics. No formulas, thresholds or values are created. No capability cells are created; existing Family 01–06 cells are left `EVIDENCE-NOT-ASSESSED` (lines 29, 143, 252). This reviewer did not re-open Family 01–06 matrices.
- **SEF v0.2 non-inference.** Draft §§5.2–5.3 and §6 keep prediction, observation, detection, comparison, explanation and validation distinct, and keep Catalog knowledge status, `EVIDENCE-*`, `EV-*`, `CLAIM-*`, `VERIFY-*`, `IMPL-*`, `INTEGRATION-*` and `RUNTIME-*` non-inferential. Product Owner remains the sole claim approver (lines 121, 223). Comparison outcomes `agreement` / `disagreement` / `insufficient evidence` / `not comparable` match SEF §8. No numeric confidence, threshold or validation result is invented.
- **Sources.** No new source key, role or status. §10 is a context/reference extract, not a concept-row role assignment. `VERIFY-METADATA-ONLY` is limited to Catalog/SEF metadata review (lines 9, 222, 263). No `VERIFY-TARGETED-CLAUSE` or `VERIFY-EXHAUSTIVE` label is applied. Governance references are separated from Catalog source keys (line 341).
- **Scope and non-goals.** No provider, stack, architecture, MVP or product-requirement selection. Planned documents are described as not created (line 19). README and backlog, read in place and not edited, record `PD-F07-001` as `REVIEW` and `PD-F07-002` as `IN_PROGRESS`, not accepted.
- **Template fit.** The Family 01 per-concept skeleton does not apply as concept entries because Catalog §10.2 assigns Family 07 no physical/domain concepts. The draft still has front matter, coverage, boundaries, source register, open gaps, education notes, review/change record and an appendix QA table, which is the applicable subset of `PD-F01-002`.
- **Links.** The four relative links at draft lines 5 (`../README.md`, `../PROPAGATION_CATALOG.md`, `../SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, `../PRODUCT_BRIEF.md`) resolve to existing documents that were read. No link checker was run. External URLs were not fetched.

### 3.4 Author QA claims

The execution report’s structural claims (0 concept headings; 16/17/12 seeds; 8 CAP IDs; 5 provenance categories; 0 instance records/values/claims/capability cells; 27 source rows; 15 open gaps; no new keys/roles/statuses; `VERIFY-METADATA-ONLY`) are consistent with the checks above. The claim that §10 metadata cells match Catalog §12 exactly is consistent with the manual comparison, subject to the no-scripted-diff limit. Hash claims in that report were not independently recomputed. The report’s statement that `PD-F07-002` was not yet authorized is a freeze-time snapshot; see R-03. The report does not self-accept.

## 4. Findings

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/07-observations-models-and-evidence.md` §3.2 lines 90–94; §3.5 line 139; contrasted with §4.1 line 162, §8.1 F07-G-12 line 282, and Appendix A line 370 | Category-5 orientation is scientifically right, but the draft both assigns a category label to seed rows and says no category was assigned to any seed, and one sentence calls the seeds existing records. | Lines 90–94 put “(category 5)” in the “Literal seed label / context” column for `OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT` and `OBS-QSO-LOG`, while also saying “no record created”. Line 139 says those identifiers “remain category-5 `OBS`/`SIG` records”. Line 162 says “no category assignment is made to any seed identifier.” Line 282 and line 370 repeat “0 assignments” / “no category assigned to any record/seed”. Catalog §4.2 lines 201–206 and §7.2 lines 336–342 do classify those report types as category 5 and say they belong to `OBS`/`SIG`; they do not register instance records. The scientific caveat (not calibrated measurement; absence is not absence of propagation; not sole validation basis) is preserved. | In a later authorized edit, keep the Catalog type distinction but separate it from record assignment. Prefer “Catalog §7.2 classifies these report types as category 5; this draft assigns no stored provenance category and creates no record” and replace “remain category-5 `OBS`/`SIG` records” with Catalog’s “belong to `OBS`/`SIG`” wording plus the existing “no record created” statement. Not blocking. Do not edit the frozen v0.1 during this review. |
| R-02 | Minor | Same file, §3.3 line 114; contrasted with §5.1 line 217 and §10 line 318 | An illustrative parenthetical attributes “public-scope limits” to `ITU-P.531-16`. That phrase is not the Catalog §12 applicability limit for that key. | Line 114: “`ITU-P.531-16` (satellite-planning ionospheric effects; public-scope limits)”. Catalog §12 line 777, reproduced correctly at draft line 318, limits the key to “Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits”. Line 217 later says only “P.531-16 satellite planning”, which is consistent with §12. “Public scope verified, full text not reviewed” is a verification-mode note used elsewhere in the Catalog (for example Catalog line 626 for a different concept row), not this source’s registered applicability limit. The binding §10 row is correct, so this is not a source-register or role change. | In a later authorized edit, replace the line 114 parenthetical with the Catalog §12 limits, or explicitly label any public-scope remark as a verification-mode caveat rather than an applicability limit. Not blocking. |
| R-03 | Informational | Draft §11.2 line 358; execution report lines 18 and 45 | Frozen artifacts still say independent review `PD-F07-002` is `BACKLOG` / not started / not authorized, and that the report path is still to be authorized. | Those sentences match the draft and QA report freeze before package preparation. The frozen package §9, README and backlog now record `PD-F07-002` as `IN_PROGRESS`, with authorized report path `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, and review not yet executed at package freeze. Editing the frozen draft or QA report during review would violate change control. Same class of snapshot lag as Family 06 review R-04, used here only as quality context. | Do not correct the frozen v0.1 or the frozen execution report as part of this review. The Product Owner records review completion in the backlog. A version or metadata increment is needed only if the Product Owner wants the family document itself to carry the review result. |
| R-04 | Informational | Draft §3.5 line 136; Catalog §4.2 line 199; Catalog §10.3 line 642 | `OBS-FIELD-STRENGTH` is not an extra Family 07 seed and is not an invented identifier. | It appears only in the “objective field quantities outside `MET`” boundary row, in the same `SIG-FIELD-STRENGTH` / `OBS-FIELD-STRENGTH` notation as Catalog §4.2. It is absent from the 17-row §3.2 seed table and from Catalog §10.3’s `OBS-*` example list. | No change required for seed-count honesty. If a future record task uses `OBS-FIELD-STRENGTH`, it must be created under authorized record governance; this draft does not create it. |

No Critical or Major findings.

## 5. Disposition of prior findings

No prior Family 07 independent-review findings exist. Family 01–06 and Scientific Evidence Framework review lessons were used only as quality context (status non-inference, metadata-only honesty, freeze-time backlog wording, and not treating awkward Catalog wording as a family invention). They are not findings against this draft and are not reopened.

| Prior item | Disposition |
| --- | --- |
| Prior Family 07 review findings | Not applicable. None exist. |
| Family 01–06 / SEF lessons | Context only. Not charged to this draft except where the same class of issue actually appears here (R-01–R-04). |

## 6. Verification limits

- **Hashes:** not recomputed. Shell access was denied. No match or mismatch is claimed for any declared SHA-256, including the externally reported package digest.
- **Unchanged baselines:** Family 01–06, Catalog, Product Brief, SEF, template and handoff files were not byte-compared to a baseline. “Must be unchanged” was not cryptographically verified. This review did not edit them.
- **No scripted diff:** seed-set, source-cell and table-column checks were manual reads and searches. A missed whitespace or punctuation difference in a long §12 cell is possible, though none was seen.
- **Concept-row census:** the 129 count was checked as the sum of Catalog §10.2 family headers, not by recounting every `CON-*` row.
- **No primary-source verification:** no ITU-R, NOAA, WMO, agency or journal PDF, URL, clause or annex was fetched. Operational history (SOLAR-1 / ACE / IMAP / DSCOVR / GOES / D-RAP) was checked only as Catalog §7.4/§12 metadata. `VERIFY-METADATA-ONLY` remains the correct limit. This review does not validate propagation models, amateur suitability, live-feed status or provider terms.
- **No markdown linter or link crawler.** Four local relative links were confirmed by opening the targets. External URLs were not opened.
- **README and backlog** were consulted in place for task-state accuracy and were not modified. Their working-tree status was not hash-verified.
- **No implementation, architecture, provider or MVP review** was in scope, and none was performed.

## 7. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 07 draft v0.1 meets the review checklist on the points that would block acceptance: no invented §10.2 concept family; exact 16/17/12 seed coverage without extra seed IDs; eight `CAP-*` questions and no capability cells; five provenance categories with category-5, ionogram and GOES/L1 boundaries preserved; zero concrete `MOD-*`/`EVD-*` records, metric values, validation claims and source-key/role/status changes; 27 context rows consistent with Catalog §12 on manual comparison; 15 gaps left open; SEF v0.2 vocabularies referenced and not applied or redefined.

R-01 and R-02 are editorial/traceability inconsistencies. They do not create records, change Catalog metadata, or assert validation. They should be corrected only in a later authorized version increment if the Product Owner wants them applied. They do not require holding acceptance for a rewrite. R-03 and R-04 need no draft edit.

**Recommendation to the Product Owner:** the draft is suitable for acceptance consideration as v0.1, with R-01 and R-02 recorded as non-blocking. Acceptance, if given, should remain explicit and separate from this verdict. Do not treat this report as closing F07-G-01–F07-G-15, as scientific validation, or as authorization to create linked-entity records.

## 8. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
