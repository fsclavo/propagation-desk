# PD-F05-002 — Independent Review Report (Family 05 draft v0.1)

> **Task / review ID:** `PD-F05-002` — independent review of Family 05 draft v0.1 (`docs/catalog/05-space-and-astronomical-paths.md`) and its execution/QA record.  
> **Report date:** 2026-12-28 (session environment date; `date -u` was permission-denied, so this is not a recomputed clock reading).  
> **Reviewer identity:** Independent OpenCode reviewer agent for this task (not the author).  
> **Reviewer model:** Grok 4.7; provider ID `opencode-go`; model ID `grok-4.7`.  
> **Reviewer session:** Session identifier unavailable. Reading `OPENCODE_SESSION_ID` was permission-denied. This is a separate reviewer session from the authoring session described in the frozen package; it is not a continuation of the author's conversation.  
> **Author / authoring session:** OpenCode authoring agent for `PD-F05-001` and package preparation; model recorded in the frozen package as DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was available and was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214). No same-model limitation applies.  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

## 1. Artifacts and hashes checked

SHA-256 was recomputed with read-only `sha256sum` (GNU coreutils 9.4), one file per command. A single multi-file `sha256sum` invocation was permission-denied; that did not prevent per-file verification. All 12 frozen manifest hashes **match**.

| Artifact | Path | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Family 05 draft v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | `cc347885a6f3db75d9e9a48bc55b3e1dbeffa8b2c3293897d4bfc1ba66bc4d29` | same | Match |
| `PD-F05-001` execution/QA report | `docs/drafts/PD-F05-001_FAMILY05_DRAFT_EXECUTION_REPORT.md` | `8cdffb6433708700ab0bb327ff447eb1281b40fa6e33e08ee91c456cffa0a832` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| Family 01 final v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| Family 02 final v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | same | Match |
| Family 03 final v0.2 | `docs/catalog/03-ionosphere.md` | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | same | Match |
| Family 04 final v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | same | Match |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | same | Match |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | same | Match |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | same | Match |

**Additional integrity check (not a §4 manifest row):** the frozen package cannot contain its own digest. `sha256sum docs/drafts/PD-F05-002_FAMILY05_REVIEW_PACKAGE.md` returned `9ffd7193918f662648b6b25c2a8c7ede0bb95d21bb60f9505d99f104e8f7f1d7`, which matches the externally recorded digest in `docs/PROJECT_BACKLOG.md` (task `PD-F05-002` execution output) and `docs/README.md` (review-package row). Hash match is file integrity only.

The four hashes listed in the execution report §3 (Family 05 draft, `PD-F01-012`, `PD-F01-002`, Scientific Evidence Framework) match the recomputed values. Author QA was not treated as proof.

## 2. Scope and verification performed

This is a documentation and traceability review against the frozen package §5 checklist, Catalog v1.0, the approved Family 01 template/conventions, and the Scientific Evidence Framework non-inference rules as referenced. It is not an exhaustive primary-source scientific validation and not Product Owner acceptance.

### 2.1 Commands and inspection method

- Read the frozen package, `docs/INDEPENDENT_REVIEW_TEMPLATE.md` §8, the full Family 05 draft (447 lines), the full `PD-F05-001` execution report, Catalog §2.3 (EME vs lunar-surface rule), §5 (typed relationships), §6.1–§6.5 (path classes and scenario table), §10.2 Family 05 rows (lines 609–617), §12 source rows for the 12 keys, and the template required fields in `PD-F01-002` §3.
- Recomputed SHA-256 as in §1.
- Structural counts were verified by direct reading and ripgrep, not by re-running an author parser. A Python counting script was permission-denied; that limitation is recorded in §6. Counts below are from the inspected text.

### 2.2 Structural results

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Primary entries | 9, each once | Headings at draft lines 58, 85, 112, 141, 168, 195, 224, 251, 278 | Pass |
| Anchors and index links | 9 / 9 | Anchors at lines 56, 83, 110, 139, 166, 193, 222, 249, 276; index links in §2 lines 40–48 use the matching `#con-…` fragments | Pass |
| Status partition | 6 Established-start, including mixed-scope EME; 1 Provisional/future; 2 Research-pending | Established-start: `CON-DIRECT-EARTH-SPACE-PATH`, `CON-AIRBORNE-HAPS-PATH`, `CON-EME`, `CON-MOON`, `CON-LUNAR-REGOLITH`, `CON-ORBITAL-OBJECTS`. Provisional/future: `CON-LUNAR-SURFACE-PROPAGATION`. Research-pending: `CON-SATELLITE-RELAY-PATH`, `CON-LUNAR-REFLECTION-SCATTERING` | Pass |
| Unique Family 05 source keys | 12, not 13; `EME` not a source key | §5 and §10 list exactly `ARRL-WEAK-SIGNAL`, `CELESTRAK-GP`, `ITU-P.1409-4`, `ITU-P.2041-1`, `ITU-P.2170-0`, `ITU-P.525-5`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.618-14`, `ITU-P.619-6`, `ITU-P.676-13`, `NASA-JPL-HORIZONS`. `EME` appears as a path/scenario token and inside the ARRL title “EME-Moonbounce”, not as a source key. `IARU-BAND-PLANS` is named only as registered-but-not-used (F05-G-12), not as a Family 05 source row | Pass |
| §10 source table | 12 rows | Lines 399–410, one row per key | Pass |
| Capability cells | 72, all `EVIDENCE-NOT-ASSESSED` | §6 lines 325–333: 9 rows × 8 cells, all that token. Each entry also states all eight `CAP-*` cells are `EVIDENCE-NOT-ASSESSED`. No other `EVIDENCE-*` token appears | Pass |
| Gaps | F05-G-01–F05-G-14, open | §8.1 lines 362–375, sequential, no closure | Pass |

### 2.3 Authority, source strings and boundaries

Preferred names, roles, Catalog scope sentences, source/role strings and knowledge-status strings in the nine entries were compared with Catalog §10.2 lines 609–617. They match, including mixed-scope `CON-EME` (“Established path geometry only (ephemeris); RF mechanism research_pending; prediction/validation limited”) and the pending architecture / quantitative-scattering source strings. No ID, taxonomy, definition, source-register or path-class change was found in the draft.

§10 metadata, applicability limits and URLs were compared with Catalog §12 rows for the same 12 keys (Catalog lines 720, 736–738, 740, 755, 758, 777, 782, 809–811). Titles, versions/dates/status, supports, limits and URLs match, including P.2170-0 “1 MHz–37 GHz”, lossless linear isotropic antennas, rock-density absence, not-EME scope, CELESTRAK-GP age/accuracy/no-covariance limits, and JPL Horizons best-effort / own-outputs-only limits. No new source key was introduced.

Path-architecture and EME/lunar checks against Catalog §2.3, §5, §6.1 and §6.5:

- Satellite relay is treated as a `CON-PATH-ACTIVE-RELAY` specialization; the draft correctly says no explicit typed edge is recorded on the concept row and does not invent one. Direct architecture source remains pending; P.618-14 / P.531-16 / P.619-6 are segment/interference models, not architecture validation.
- Direct Earth-space is a `CON-PATH-DIRECT` specialization with a space endpoint, distinct from active relay and from EME.
- Airborne/HAPS is kept distinct from Family 04 passive aircraft scatter. P.528-5 (100 MHz–30 GHz aeronautical), P.2041-1 (airborne-space/surface) and P.1409-4 (HAPS/stratospheric above about 700 MHz) are labeled service-model scope, not amateur-platform validation. Catalog §6.1 does list “active airborne relay” as a `CON-PATH-ACTIVE-RELAY` example; the draft’s cross-reference is consistent and does not collapse the concepts.
- EME specializes `CON-PATH-ASTRONOMICAL-BODY`; the draft cites Catalog `specializes` and `requires` (lunar ephemeris) and marks the `assessed_by` example as illustrative. JPL Horizons is limited to ephemeris/geometry/visibility/Doppler geometry. RF lunar reflection/scattering/path loss is not treated as established. P.2170-0 is scope-exclusion context only. The 2026-12-22 “no dedicated ITU-R EME recommendation” statement is kept as a scoped review finding.
- Lunar-surface propagation remains Provisional/future, represented by `CON-PATH-DIRECT` (lunar-surface/space endpoints), not astronomical-body/EME. Part limits (Parts A/B ILM 20–37 GHz, point-to-area/point-to-point, linear isotropic matched polarization, narrowbeam/circular outside scope, Part C 1–37 GHz, Part D unobstructed/no-reflection) are preserved in the entry, §4, §7 and §10. The one gap-register exception is R-01.
- Moon, regolith and lunar reflection/scattering stay separate. Regolith does not invent density or electrical values; rock-density model absence is preserved. Orbital objects stay on GP element-set scope (TLE/GP/OMM, age/accuracy, no covariance in legacy TLE) and are not treated as the Moon or as Family 04 aircraft.
- No `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance is registered. Catalog §10.3 seeds (`SIG-EME-ECHO`, `OBS-EME-ECHO`, `SIG-ORBIT-EPHEMERIS`, `OBS-ORBIT-EPHEMERIS`) are labeled illustrative. All capability cells remain `EVIDENCE-NOT-ASSESSED`. The draft does not claim full-text/PDF verification, amateur band-plan verification, validation, provider integration or implementation status.
- Required template label groups are present in all nine entries, including an explicit alias statement, four-way applicability, separate implementation/provider/runtime fields, and open questions. See R-02 for the education-layer label gap.

### 2.4 Author QA claims

The execution report’s coverage claims (9/9 IDs, exact source/status strings, 12 keys, 6+1+2 partition, 72 `EVIDENCE-NOT-ASSESSED` cells, 14 open gaps, metadata-only verification, no Catalog/Product Brief/Family 01–04/framework hash change) are consistent with this reviewer’s direct inspection and with the matching frozen hashes. They are confirmed as claims that held, not accepted on the author’s assertion alone. The execution report’s statement that `PD-F05-002` had not been authorized is historically true of that frozen report; later package preparation is recorded in the review package and backlog. See R-05. No self-acceptance of `PD-F05-001` or Family 05 was found in the draft or execution report.

## 3. Findings

No Critical or Major findings. Minor findings are documentation inconsistencies. They do not change Catalog IDs, roles, source-role strings, knowledge status, capability cells or the open-gap set. Informational items are not defects in the scientific content of the frozen draft.

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/05-space-and-astronomical-paths.md` §8.1, line 365, gap **F05-G-04**, “Current status/evidence” cell | The gap cell states P.2170-0 “General scope 1–37 GHz”. Catalog §10.2 line 613, Catalog §12 line 782, and the draft’s own entry, cross-concept, applicability and source-register text state the general scope as **1 MHz–37 GHz**. Dropping “MHz” changes the lower bound by three orders of magnitude if that cell is read alone. The same cell also omits the Catalog §12 “lossless” qualifier on the Parts A/B antenna assumption (“linear isotropic matched-polarization” only) and compresses “point-to-area/point-to-point” to “point-to-area-point-to-point”. | Draft line 365 versus draft lines 171, 176, 178, 308, 339, 350 and 403, and Catalog lines 613 and 782. Concept entries and §10 are correct. Part C “1–37 GHz” in the same cell is the registered Part C range and is not the error. | In an authorized editorial pass, restore “1 MHz–37 GHz” and the lossless linear-isotropic matched-polarization wording in F05-G-04, or point that cell explicitly at §10 / Catalog §12. Do not change knowledge status or cite P.2170-0 as EME support. Not blocking: the formal entries and source register do not adopt the shortened general scope. |
| R-02 | Minor | Draft §9, line 389; education notes at lines 78, 105, 132, 161, 188, 215, 244, 271 and 298 | §9 says each entry includes plain-language, accessible-science and technical-layer guidance. The nine entries label plain language, technical layer, misconception and accessibility. None labels a distinct accessible-science / accessible-explanation layer. `PD-F01-002` §3 and the education section ask for plain language, an accessible scientific explanation and technical detail. | Template `PD-F01-002` lines 51–52 and 103–105; draft §9 line 389; nine education-note lines listed. This repeats the Family 04 review pattern (quality context only; not a prior Family 05 finding). | Either add a short accessible-science sentence to each entry in an authorized revision, or correct §9 so it does not claim a layer the entries do not label. Not a taxonomy, source or evidence defect. |
| R-03 | Minor | Draft line 77 (`CON-SATELLITE-RELAY-PATH` knowledge-status elaboration); draft line 294 (`CON-ORBITAL-OBJECTS` models paragraph) | Reserved source-role word “context” is used colloquially where the registered role is not `context`. Line 77 says segment models are “available as context only”, while the same entry’s source string (line 76) and Catalog line 609 assign ITU-P.618-14, ITU-P.531-16 and ITU-P.619-6 the role `model`. Line 294 says “CELESTRAK-GP is GP element-set context”, while line 296 and Catalog line 617 assign it `direct` for its own GP element sets. The scientific point (models/element sets are not architecture or RF validation) is right; the role word is not. | Draft lines 76–77 and 294–296 versus Catalog lines 609 and 617. Bold status strings and source-reference lines match the Catalog. | Replace “as context only” with “do not validate the relay architecture” (role remains `model`), and replace “GP element-set context” with “direct for its own GP element sets, not a propagation predictor”. Do not change the registered source strings. |
| R-04 | Informational | Draft line 159, `CON-EME` source-reference line | The Catalog source string contains an inner backtick around `CON-LUNAR-REFLECTION-SCATTERING`. Wrapping that whole string in a single-backtick span makes the inline code span terminate early. The source text is still present and matches Catalog line 612. This is a rendering defect, not a source-role or status error. | Draft line 159; Catalog line 612. | In an authorized editorial pass, use a longer code span or break the inner ID out of the outer span. No source-string change is required. |
| R-05 | Informational | Draft §11.2 line 427; execution report §4 line 41 and §1 line 17; `docs/PROJECT_BACKLOG.md` line 892. Not a scientific defect in the frozen Family 05 entries. | Those sentences say `PD-F05-002` is `BACKLOG` / not authorized / not started. That was true when the draft and execution report were frozen. The later package, README Family 05 row, and backlog task row correctly record `PD-F05-002` as `IN_PROGRESS` with the package prepared and review not yet executed at package freeze. Backlog line 892 still says the review “remains `BACKLOG`”, immediately followed by line 893 recording `IN_PROGRESS`. | Draft line 427; execution report lines 17 and 41; backlog lines 125, 784, 892–893; README Family 05 document row. Frozen hashes of the draft and execution report still match, so this is sequencing, not silent editing of the reviewed draft during this review. | No change to the frozen draft is required for this observation. The Product Owner may align the stale backlog sentence in a separate documentation update. The reviewer did not modify the backlog, README or draft. |

### 3.1 Legitimate open questions and evidence limitations (not findings)

These are already visible and correctly left open. They are not defects and were not closed by this review.

- F05-G-01 / F05-G-14: no primary ITU-R, NASA/JPL, CelesTrak or ARRL full text, PDF or annex was in the package or verified here.
- F05-G-02: direct satellite-relay architecture source remains pending.
- F05-G-03 / F05-G-07 / F05-G-11: EME RF mechanism remains research-pending and separate from Established ephemeris/geometry.
- F05-G-04 / F05-G-05 / F05-G-06: lunar-surface propagation remains provisional/future; P.2170-0 part limits and absent rock-density model remain; R-01 is only the gap-cell wording slip.
- F05-G-08 / F05-G-09: Earth-space, interference and airborne/HAPS ranges remain model/service scope, not physical boundaries or amateur validation.
- F05-G-10: GP element-set age/accuracy/format limits and no covariance in legacy TLE remain.
- F05-G-12: amateur allocations and regional band plans were not verified.
- F05-G-13: 72 capability cells remain `EVIDENCE-NOT-ASSESSED`; no linked-entity records were created.

No invented EME scattering coefficient, Doppler/libration/polarization law, lunar electrical value, orbital covariance, link prediction, numeric confidence or validation badge was found.

## 4. Disposition of prior findings

No prior Family 05 independent-review findings exist. There is nothing to mark resolved, partially resolved or not resolved against an earlier Family 05 report.

Family 01–04 review lessons and Scientific Evidence Framework v0.2 non-inference rules were used only as quality context. R-02 notes the same education-layer labeling gap previously recorded against Family 04; that is a new observation on this draft, not a reopening of the accepted Family 04 document. No accepted Family 01–04 or framework record was modified or reopened.

## 5. Verification limits

- No ITU-R, NASA/JPL, CelesTrak or ARRL primary text, PDF or annex was retrieved or checked. Consistency was checked against Catalog §12 metadata and the draft’s own scope text only. This review does not validate P.618-14, P.531-16, P.619-6, P.528-5, P.2041-1, P.1409-4, P.2170-0, P.525-5, P.676-13, Horizons outputs or CelesTrak element sets, and it does not confirm that no scientific EME model exists outside the dated 2026-12-22 scoped finding.
- Hash matching verifies byte integrity of the frozen files. It does not prove scientific correctness.
- A multi-file `sha256sum`, a Python structural script, and a read of `OPENCODE_SESSION_ID` / `date -u` were permission-denied. Per-file `sha256sum` succeeded for all 12 manifest files and for the package self-digest. Structural counts were made by reading the draft and by ripgrep, not by an independent parser. The reviewer did not re-execute the author’s unpublished parse.
- Markdown anchors and index fragments were checked in source. Rendered HTML was not opened in a browser. External URLs were not fetched.
- The reviewer did not run a git diff. Unchanged status of Catalog, Product Brief, Families 01–04 and the Scientific Evidence Framework is supported by hash match to the frozen manifest, not by a separate commit inspection.
- Package §4 “Verified by reviewer?” cells were left for the reviewer and were not edited. This report records the verification instead. The reviewer did not modify the package.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 05 draft v0.1 covers all 9 canonical Family 05 concepts once, preserves Catalog names, roles, source/role strings and the 6 + 1 + 2 status partition, keeps 12 registered source keys (without treating `EME` as a source key), keeps 72 capability cells at `EVIDENCE-NOT-ASSESSED`, and preserves the required EME versus lunar-surface, ephemeris versus RF mechanism, P.2170-0 not-EME, satellite-relay pending-architecture, and GP element-set limitations. Author QA claims that were checked held. There is no Critical or Major defect requiring correction before the Product Owner considers the draft.

Recommendation to the Product Owner: the minor findings R-01, R-02 and R-03 may be recorded as non-blocking and left for an authorized editorial follow-up, or applied in a separately authorized editorial revision that does not change taxonomy, IDs, source strings, statuses or capability cells. R-04 and R-05 do not require a draft change for this review. Do not treat this verdict as acceptance, scientific validation, or closure of F05-G-01–F05-G-14.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
