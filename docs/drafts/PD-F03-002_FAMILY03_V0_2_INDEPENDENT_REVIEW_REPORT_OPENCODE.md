# PD-F03-002 — Follow-up Independent Review Report (Family 03 draft v0.2)

> **Task / review ID:** `PD-F03-002` — follow-up independent review of Family 03 draft v0.2 editorial revision  
> **Report date:** 2026-12-28  
> **Reviewer:** Independent reviewer agent in a separate OpenCode session (not the authoring agent; not the v0.1 review session)  
> **Reviewer model:** Grok 4.7 (`opencode-go` / `grok-4.7`)  
> **Reviewer session:** `ses_d41584e4cffdYwGXRiVAOTrTjb` (Code Mode `sessionID` global). Shell print of `OPENCODE_SESSION_ID` was not obtained; some shell calls were permission-denied.  
> **Author / authoring session:** OpenCode authoring agent for `PD-F03-001`, prior `PD-F03-002` package preparation and the v0.2 editorial correction; environment model recorded in the frozen package as DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214). This limitation does **not** apply. The reviewer model name matches the prior v0.1 reviewer model; this is a new session and is not a reuse of the v0.1 review conversation.  
> **Frozen package:** `docs/drafts/PD-F03-002_FAMILY03_V0_2_REVIEW_PACKAGE.md` (frozen 2026-12-28)  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.

## 1. Artifacts and hashes checked

SHA-256 was recomputed with read-only `sha256sum`. Early shell calls in this session were permission-denied; later calls succeeded. Results below are from those successful calls, not from the author's QA claims.

| Artifact | Path | Declared SHA-256 | Reviewer result |
| --- | --- | --- | --- |
| Family 03 draft v0.2 | `docs/catalog/03-ionosphere.md` | `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699` | **Match** |
| Prior v0.1 independent review report | `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | `677ea63b26e31dbe98791b901e819e22fea3abc954c2a081ae55ce27b82e05af` | **Match** (unchanged historical record) |
| Prior v0.1 frozen review package | `docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md` | `e821cd3026e776154b595a918a4b0f0fe9389f292e4249d2f892f4b718cdf115` | **Match** (unchanged historical record) |
| `PD-F03-001` execution/QA report | `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` | `ead6fb186bd4f595e1c9a8998eb0316fe056eb10f8d3e7aa8a6244da617c7f37` | **Match** (unchanged historical record) |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | **Match** |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | **Match** |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | **Match** |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | **Match** |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | **Match** |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | **Match** |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | **Match** |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | **Match** |

**Package self-digest (not one of the 12 §4 rows):** recomputed `sha256sum` of `docs/drafts/PD-F03-002_FAMILY03_V0_2_REVIEW_PACKAGE.md` is `30f207d4936ddd69ab85b44145169c026374c40fe4b6d13a637ff1538273e8fb`. That matches the external digest recorded in `docs/README.md` (Family 03 v0.2 review-package row) and `docs/PROJECT_BACKLOG.md` (2026-12-28 follow-up package row). The package correctly states that a file cannot contain its own final digest.

No hash mismatch was found. Git history was not used to prove freeze integrity. The v0.1 draft bytes (`5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0`, historical record only) are not present as a separate file, so a byte-level v0.1↔v0.2 diff was not performed.

## 2. Scope and verification performed

Review type: follow-up documentation/editorial-closure review of Family 03 v0.2. Scope was closure of prior findings R-01–R-05, preservation of Catalog/status/source/template invariants, and honesty of version/review metadata. This is not an exhaustive primary-source scientific validation. No ITU-R, NOAA or journal PDF, annex or URL was retrieved. Author QA and revision-history claims were treated as claims and checked against the current draft and Catalog.

### 2.1 Commands and tool limits

- Read-only `sha256sum` on all 12 §4 artifacts and on the follow-up package itself. All matched the declared or externally recorded digests (see §1).
- Structural checks used read-only search and direct reading. A Python enumeration script was attempted and permission-denied; counts below are from direct enumeration of headings, anchors, index rows, identity lines, source-role lines, the §6 matrix and the §8/§10 tables, cross-checked against Catalog §10.2 lines 546–590, Catalog §2.3, Catalog §5 line 246, and Catalog §12.1–§12.5 rows for the 37 keys.
- Prior v0.1 report, prior v0.1 package and the v0.1 execution report were read as historical records. Their hashes match the freeze. They were not edited.

### 2.2 Structural results

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Primary `#### \`CON-*\`` entries | 45, once each | 45 headings, lines 92–1288, one per canonical Family 03 ID | Match |
| Index rows / internal links | 45 | Index table lines 38–82; 45 links of the form `[CON-…](#con-…)` | Match |
| Anchors `<a id="con-…">` | 45 | 45 anchors, lines 90–1286, matching the index targets | Match |
| Catalog identity lines | 45 explicit alias/abbreviation/prior-working-label statements | 45 lines, lines 94–1290; no residual “aliases as recorded in Catalog v1.0 (where any)” | Match |
| Established vs other knowledge statuses | 37 Established (with qualifiers) + 8 other | Index and knowledge-status lines preserve the Catalog partition | Match |
| Unique Family 03 source keys | 37, all in Catalog §12 | 37 keys in the 45 source-role strings; §10 table lines 1443–1479 = 37 rows; same key set; each key found in Catalog §12 | Match |
| Source-role strings | 45 match Catalog §10.2 | All 45 backtick source-role strings compared to Catalog §10.2 lines 546–590 | Match |
| Capability cells | 360, all `EVIDENCE-NOT-ASSESSED` | 45 entry statements (8 named `CAP-*` cells each) plus §6 lines 1336–1380 (45 rows × 8 cells). Searched status tokens `EVIDENCE-AVAILABLE`, `EVIDENCE-PARTIAL`, `EVIDENCE-INSUFFICIENT`, `SUPPORTED` and `NOT-SUPPORTED`: none | Match |
| Gaps | F03-G-01–F03-G-18 open | §8.1 lines 1403–1420, 18 rows, none closed | Match |
| Review metadata | 45 entries | 45 identical review-metadata lines stating v0.1 verdict and that v0.2 is not independently re-reviewed; acceptance pending | Match (accurate as of the frozen draft; see limits) |

The eight non-Established rows match Catalog §10.2:

- `CON-CHORDAL-HOP`, `CON-IONOSPHERIC-DUCTING`: Provisional; research-limited
- `CON-ROUND-THE-WORLD-PROPAGATION`: Scope-limited/research; sparse observations
- `CON-AURORAL-SCATTER`, `CON-IONOSPHERIC-SCATTER`: Research-pending / `research_pending`
- `CON-IONOSPHERIC-BACKSCATTER`, `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`: Provisional; `research_pending`
- `CON-LONG-DELAYED-ECHO`: Research/contested

Preferred names and roles in the index and entry headings match Catalog §10.2. No new `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*` or `MET-*` record is created. No acceptance claim appears in the Family 03 draft.

### 2.3 Closure checks for R-01–R-05

- **R-01 — closed.** §4 line 1315 now reads “Refraction, absorption and scintillation mechanisms in the neutral atmosphere (Family 02)” and keeps the Catalog §2.3 pairs `CON-IONOSPHERIC-SCINTILLATION` vs `CON-TROPOSPHERIC-SCINTILLATION` and `CON-IONOSPHERIC-REFRACTION` vs `CON-ATMOSPHERIC-REFRACTION`. Search found no residual “Power/”.
- **R-02 — partially closed.** The heading is retitled and the precipitation wording is gone, but the body is shorter than the body the v0.1 review said to keep. See finding V2-01.
- **R-03 — closed.** `CON-CHORDAL-HOP` line 696 limits `contrasts_with` / `disputed_with` to the chordal-hop/ducting boundary. `CON-LONG-DELAYED-ECHO` does not appear in that entry. The LDE entry (line 885) keeps `disputed_with` contested mechanisms and does not name chordal hop. The ducting entry (line 723) keeps the chordal-hop/ducting boundary. Catalog §5 line 246 still lists those as separate examples.
- **R-04 — closed.** Faraday item 1 (line 371) has no P.531-16 numeric range and no “lower frequencies stronger rotation”. Item 4 (line 374) carries “0.1–12 GHz or above critical to tens GHz” and labels it satellite-planning / model-service scope, not a physical boundary. Source-role string (line 382) and knowledge status (line 383) still match Catalog §10.2 line 586. A residual qualitative phrase is noted as informational only (V2-03); it does not restore the prohibited claim.
- **R-05 — closed.** All 45 Catalog identity lines replace the boilerplate with an explicit statement. `CON-IONOSPHERIC-REFRACTION` (line 449) records the preferred-name parenthetical traditional alias “ionospheric reflection” and states no separate aliases or prior working labels beyond that parenthetical. Entries whose preferred names contain another parenthetical (umbrella, environmental driver, NVIS, Es, TEP, LDE, SID, PCA, TID, ESF, EPB, FAI) state no separate aliases or abbreviations beyond that parenthetical and no prior working labels. Entries without a parenthetical state that no aliases, abbreviations or prior working labels are recorded. No preferred name was changed and no alias was invented beyond the Catalog parenthetical.

### 2.4 Metadata, README and backlog

Family 03 front matter (lines 3–9), §11.1 (v0.1 retained; v0.2 row at line 1490), §11.2 (lines 1496–1499), Appendix A and the footer state: v0.1 reviewed with verdict `APPROVED WITH MINOR FINDINGS`; v0.2 applies R-01–R-05 editorially; v0.2 not independently re-reviewed; Product Owner acceptance pending. That was accurate at freeze. This report does not authorize editing those sentences.

`docs/README.md` describes Family 03 as draft v0.2, records the v0.1 verdict, states that the follow-up review was not yet executed, and does not claim acceptance. The v0.2 digest in the README matches the recomputed digest.

`docs/PROJECT_BACKLOG.md` task records for `PD-F03-001` and `PD-F03-002` keep both tasks at `REVIEW`, record the v0.1 verdict, record the v0.2 digest, and do not claim acceptance. One opening sentence is stale (finding V2-02). After this report is written, README and backlog sentences that say the follow-up review is “not yet executed” will be stale until a separately authorized documentation update. This review did not make that update.

Prior v0.1 report, prior v0.1 package and the v0.1 execution report remain at their frozen hashes. This report does not overwrite the v0.1 report.

## 3. Findings

No Critical or Major findings. The residual below does not change taxonomy, IDs, source-role strings, knowledge-status fields, capability cells or open gaps.

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| V2-01 | Minor | `docs/catalog/03-ionosphere.md` §4, line 1318 | The ionospheric-scatter heading is corrected, but the body was not kept intact. It no longer states the Catalog rule that shared parent classification does not imply identical physical conditions or prediction models. The parenthetical “(provisional/scope-limited)” is attached to both specializations. That shorthand is imprecise: `CON-IONOSPHERIC-BACKSCATTER` is provisional / `research_pending`; `CON-EQUATORIAL-HF-SCATTERING` is an Established model component, scope-limited, not provisional. | Prior v0.1 finding R-02 (report line 83) said the body followed the ionospheric rule, including the “shared parent is not the same model” caution, and recommended retitling while keeping the body. Current line 1318 is only: “`CON-IONOSPHERIC-SCATTER` umbrella spans HF–UHF/forward-side-back geometries; `CON-IONOSPHERIC-BACKSCATTER` and `CON-EQUATORIAL-HF-SCATTERING` specialize it (provisional/scope-limited).” Catalog §2.3 line 116 and the concept scope at draft lines 1183 and 1237 still carry the shared-parent caution and the distinct statuses. No residual “Precipitations/scattering” heading remains. A byte-level v0.1↔v0.2 diff was not possible. | In a later editorial pass, restore the shared-parent non-equivalence sentence and do not label both children provisional. Do not change IDs, statuses or source roles. Not blocking: the detailed entries already preserve the Catalog wording. |
| V2-02 | Informational | `docs/PROJECT_BACKLOG.md` §A.2, line 20 | The authority paragraph still says a Family 03 draft v0.1 exists at `docs/catalog/03-ionosphere.md`. The file at that path is v0.2. Later backlog task records correctly describe v0.2 and keep `PD-F03-001` / `PD-F03-002` at `REVIEW`, not accepted. | Line 20 versus current draft line 3 and backlog execution rows that record v0.2 SHA-256 `eb5c4554…`. README Family 03 rows already say v0.2. | When the Product Owner next authorizes a backlog edit, align §A.2 with the v0.2 draft. Do not treat this sentence as acceptance or as a scientific defect. This review did not edit the backlog. |
| V2-03 | Informational | `docs/catalog/03-ionosphere.md` `CON-FARADAY-ROTATION`, line 371 | Item 1 still says “Frequency-dependent polarization rotation”. That directional-free phrase is not in the Catalog scope string. It is bounded by “no universal physical frequency boundary established in this metadata-only draft” and does not restore the prohibited numeric range or the unverified “lower frequencies stronger rotation” claim. | Catalog §10.2 line 586: “Polarization rotation proportional to TEC and geomagnetic field; ITU-P.531-16 §4.3; not a separate mechanism.” Item 4, line 374, holds the P.531-16 range as model/service scope. | Optional later wording pass may drop “Frequency-dependent” or mark it unverified until a source-clause pass. Not a status, source or capability change. R-04 remains closed. |

R-06–R-10 from the v0.1 report remain informational observations about the unchanged scientific body (`id_status` stable on provisional concepts; model ranges in some physical-frequency items; Doppler definition shortening; scintillation definition omitting angle; frozen execution-report timing). They were not closure requirements. They were not re-litigated as new defects. R-07’s general note that some model ranges still sit in item 1 remains true outside the Faraday entry; that was informational in v0.1 and was not part of the authorized R-01–R-05 correction.

## 4. Disposition of prior findings

| Prior ID | Prior severity | Disposition | Evidence |
| --- | --- | --- | --- |
| R-01 | Minor | **Closed** | §4 line 1315 replaces the garbled “Power/…” phrase with neutral-atmosphere refraction, absorption and scintillation, and keeps the Catalog §2.3 concept pairs. No new relationship. |
| R-02 | Minor | **Partially closed** | Heading at line 1318 is “Ionospheric scatter, backscatter and equatorial HF scattering hierarchy”. No “Precipitations/scattering” residual. Body covers the umbrella and both specializations, but omits the shared-parent caution the v0.1 review said to keep and uses an imprecise joint status parenthetical. Residual recorded as V2-01. The caution and correct statuses remain in the concept entries (lines 1183, 1237, 1253, 1280) and in Catalog §2.3 line 116. |
| R-03 | Minor | **Closed** | Chordal-hop line 696; ducting line 723; LDE line 885. No chordal-hop↔LDE attribution. |
| R-04 | Minor | **Closed** | Item 1 line 371 has neither the P.531-16 numeric range nor “lower frequencies stronger rotation”. Item 4 line 374 labels the range as model/service scope, not a physical boundary. Source/status strings unchanged. Informational residual V2-03 does not reopen the finding. |
| R-05 | Minor | **Closed** | 45/45 identity lines explicit; refraction alias named; no boilerplate; no invented aliases; preferred names unchanged. |
| R-06–R-10 | Informational | **Not closure requirements** | Left as historical informational notes. Not treated as defects to close in v0.2. No contradictory change found in the spots re-read (stable `id_status` still used; Doppler attribution limit still in the scope/source lines 421 and 436; scintillation scope line 1210 still includes angle). |

## 5. Verification limits

- No primary ITU-R, NOAA or journal full text, PDF or annex was included or fetched. Source-register comparison is metadata/register consistency only. This review does not validate scientific claims, amateur suitability, provider integration or capability cells.
- Byte-level v0.1↔v0.2 diff was not possible. The historical v0.1 digest remains only as a recorded hash. Closure judgments use the current v0.2 text, the v0.1 review’s description of the defect text, Catalog §2.3/§5/§10.2/§12, and the revision record. Absence of a diff is a limit, not evidence that unstated scientific edits did not occur. The checks that were performed (45 source-role strings, 45 knowledge statuses, 45 names/roles, 360 capability cells, 18 gaps, targeted relationship and Faraday/identity wording) found no unintended status, source, capability or ID change.
- Structural counts were enumerated by search/read, not by an executed script. The attempted Python counter was permission-denied.
- Family 03 §10 rows were read in full and compared with the corresponding Catalog §12 rows read in this session (§12.1 rows for `ITU-P.310-11`, `ITU-P.373-9` and `ITU-P.684-8`; §12.2 `ITU-P.618-14`; §12.3–§12.5 for the remaining Family 03 keys). Comparison was manual, not an automated cell diff. No metadata contradiction was found in those rows.
- The draft, README and backlog still say v0.2 has not been independently re-reviewed and that this follow-up review was not yet executed. Those statements were true of the frozen package. This report does not edit them. Updating them is a later Product Owner-authorized documentation step, not part of this review.
- This review did not modify Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance files, the Family 03 draft, the v0.1 package, the v0.1 report or the execution report. It did not commit or push.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 03 v0.2 closes R-01, R-03, R-04 and R-05. R-02’s wrong heading is fixed; a minor body residual remains (V2-01) and does not alter Catalog statuses in the concept entries. Invariants checked here are intact: 45/45 concepts once, names/roles/statuses/source-role strings matching Catalog §10.2, 37 source keys resolving in Catalog §12, 37 Established + 8 other rows, 360 `EVIDENCE-NOT-ASSESSED` cells, and F03-G-01–F03-G-18 open. All 12 frozen hashes match. No Critical or Major finding was found.

Recommendation to the Product Owner: v0.2 may be considered for acceptance with V2-01 recorded as a non-blocking editorial residual, or a one-sentence §4 restoration may be authorized before acceptance. Either choice is an administrative decision. This report does not make it and does not accept `PD-F03-001`, `PD-F03-002` or any document.

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
