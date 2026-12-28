# PD-F04-002 — Independent Review Report (Family 04 draft v0.1)

> **Task / review ID:** `PD-F04-002` — independent review of Family 04 draft v0.1  
> **Report date:** 2026-12-28  
> **Primary artifact:** `docs/catalog/04-transient-and-object-assisted.md` (draft v0.1)  
> **Frozen package:** `docs/drafts/PD-F04-002_FAMILY04_REVIEW_PACKAGE.md`  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **This report is not Product Owner acceptance.**

## 1. Header and independence

- **Reviewer identity:** Independent reviewer in a separate OpenCode session from the authoring session. Not the author of Family 04 draft v0.1, the `PD-F04-001` execution report, or the frozen review package.
- **Reviewer model:** Grok 4.7 (`opencode-go` / `grok-4.7`).
- **Reviewer session:** `ses_d413c09f2ffdd9C3wTWdAk1cyW`.
- **Author / authoring session:** OpenCode authoring agent for `PD-F04-001` and package preparation. Package §2 records the authoring model as DeepSeek V4.1 Flash 1214 (`opencode-go`); the authoring session identifier is not stored in project files.
- **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214). No model-difference limitation applies.
- **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

## 2. Artifacts and hashes checked

Recomputed with read-only `sha256sum` on 2026-12-28. All 11 package §4 digests match. The package correctly does not embed its own digest; the recomputed package digest matches the external digest recorded in `docs/README.md` (Family 04 review-package row) and `docs/PROJECT_BACKLOG.md` (`PD-F04-002` execution output). Hash match verifies byte integrity only, not scientific correctness.

| Artifact | Path | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Family 04 draft v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e` | same | Match |
| `PD-F04-001` execution/QA report | `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md` | `f502eb9b5d5e9652a30222605c6c52fd9297f13c8aaec63e33a39e0aad32988a` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| Family 02 v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | same | Match |
| Family 03 v0.2 | `docs/catalog/03-ionosphere.md` | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | same | Match |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | same | Match |
| `PD-F01-002` template | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | same | Match |
| `PD-F01-012` handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | same | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | same | Match |
| Review package (external digest; not a §4 row) | `docs/drafts/PD-F04-002_FAMILY04_REVIEW_PACKAGE.md` | `3612a6f019ecbd9472d3bb87b44fc72e0a6e3002b8afbd0cf0888d5052b686ee` (README/backlog) | same | Match |

No hash mismatch was found. Catalog, Product Brief, Family 01, Family 02, Family 03 and the Scientific Evidence Framework bytes match the frozen manifest, so this review did not observe modification of those authoritative files relative to the freeze.

## 3. Scope and verification performed

This is a documentation and traceability review of Family 04 draft v0.1 against Catalog §10.2/§12, Catalog §2.3/§5/§6, the approved Family 01 template/conventions, and the author QA claims. It is not an exhaustive primary-source scientific validation and not Product Owner acceptance.

### 3.1 Commands and inspection method

- `sha256sum` on each manifest file and on the review package, as recorded in §2. An initial combined shell invocation was permission-denied; subsequent per-batch `sha256sum` calls succeeded. A later combined Python counter was permission-denied, so structural counts below were verified by direct reading and ripgrep, not by one scripted counter.
- Direct read of `docs/catalog/04-transient-and-object-assisted.md` (full document, 411 lines).
- Direct comparison of the 8 Catalog §10.2 Family 04 rows (`docs/PROPAGATION_CATALOG.md` lines 592–603) with the 8 primary entries and their source-role strings.
- Direct comparison of Family 04 §10 (lines 366–374) with Catalog §12 rows for the 9 keys (Catalog lines 736–737, 739, 741, 777, 781, 783, 811, 824) and Catalog §12.6 notes (lines 842–847).
- Read of Catalog §2.3 (lines 126–128), §5 relationship example (line 233), §6.1–§6.5 (lines 251–314) and §10.5 `CON-METEOR-BURST-COMMUNICATION` (line 681).
- Read of template required fields in `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` §§2–6.
- Read of `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md` as an author claim, then checked against the draft and Catalog. Author QA was not treated as proof.
- Spot-check of `docs/README.md` and `docs/PROJECT_BACKLOG.md` Family 04 status wording while confirming the author did not self-accept. Those files were not modified.

### 3.2 Structural results

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Primary entries | 8, each once | 8 headings `#### \`CON-...\`` at lines 56, 83, 110, 137, 164, 193, 220, 249; no extra primary `CON-*` heading | Pass |
| Anchors | 8 | 8 `<a id="con-...">` at lines 54, 81, 108, 135, 162, 191, 218, 247 | Pass |
| Index links | 8 | 8 index links at lines 39–46; each fragment matches an anchor | Pass |
| Established rows | 4 | `CON-METEOR-SCATTER`, `CON-METEOR-TRAIL`, `CON-METEOR-FORWARD-SCATTER`, `CON-METEOR-BACKSCATTER` | Pass |
| Research-pending rows | 4 | `CON-METEOROID-FLUX`, `CON-AIRCRAFT-SCATTER`, `CON-AIRCRAFT`, `CON-SCATTER-GEOMETRY` | Pass |
| Unique source keys | 9 | `ARRL-WEAK-SIGNAL`, `ITU-P.2041-1`, `ITU-P.2146-0`, `ITU-P.452-18`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.620-7`, `ITU-P.843-1`, `SUGAR-1964` | Pass |
| §10 source table | 9 rows | 9 data rows, lines 366–374; metadata/URLs match Catalog §12 | Pass |
| Capability cells | 64, all `EVIDENCE-NOT-ASSESSED` | §6 matrix lines 298–305: 8 concepts × 8 `CAP-*` cells, each `EVIDENCE-NOT-ASSESSED`; entry bullets lines 73, 100, 127, 154, 181, 210, 237, 266 repeat the same eight cells. No other `EVIDENCE-*` status found | Pass |
| Gaps | F04-G-01–F04-G-13 | All 13 present in §8.1 lines 330–342; none closed | Pass |
| Draft acceptance status | Draft / not accepted | Front matter line 3 and §11.2 lines 390–392: draft for review, not accepted | Pass |

### 3.3 Coverage, sources and status

Preferred names, roles, Catalog scope summaries, source/role strings and knowledge statuses of all 8 entries match Catalog §10.2 lines 596–603. Source strings were compared character-for-character with the Catalog source-role cells, including the pending phrases for shower data, aircraft-scatter evidence, aircraft RCS/object evidence and a general scatter-geometry definition. No new or unregistered source key was found. No status was upgraded.

`Established` rows have at least one `direct` source in the Catalog string. The four Research-pending rows do not claim a `direct` source. `pending`, `research_pending` and `EVIDENCE-NOT-ASSESSED` remain distinct (draft §1.2 line 25 and the entry source/status fields).

§10 reproduces Catalog §12 title, version/date, status, supports, applicability limits and URL for all 9 keys. Numeric model/service ranges in §7.2 (lines 315–322) match those register limits and are labeled as model/service scope, not physical boundaries: P.843-1 1997 meteor-burst service method; SUGAR-1964 foundational physics; P.528-5 100 MHz–30 GHz aeronautical services, not passive ground-to-ground aircraft scatter; P.2041-1 airborne-space/airborne-surface, not ground-to-ground aircraft scatter; P.2146-0 up to 100 GHz and wind 0.5–25 m/s, excluding grazing; P.452-18/P.620-7 interference/coordination; P.531-16 satellite planning 0.1–12 GHz or above critical to tens of GHz. “Not modern decoder validation” for P.843-1 is present in Catalog §12.6 line 844, not an invention of this draft. Amateur allocations and `IARU-BAND-PLANS` are explicitly unverified (draft §7.1 line 311; F04-G-11 line 340).

No aircraft RCS, size, attitude, Doppler, tracking-accuracy, meteor rate, radiant coordinate, shower date, geometry formula, scattering coefficient or validation/confidence number was found.

### 3.4 Template fields

Each of the 8 entries contains the required label groups: Catalog identity (including an explicit “no aliases recorded” statement); roles/dimensions; typed relationships; definition/physical explanation; four-way applicability with four numbered items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; and separate implementation/provider/runtime fields. No `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance record is created. `SIG-METEOR-ECHO` and `OBS-METEOR-RADAR` are treated as Catalog §10.3 illustrative seeds only (for example lines 69–70, 96–97).

The education-layer gap in finding R-02 is the template exception. It does not remove the education-notes group.

### 3.5 Path architecture and boundaries

Checked against Catalog §2.3, §5 and §6, not against the author’s summary alone:

- Meteor scatter is treated as a phenomenon/mode using transient `CON-METEOR-TRAIL` volume scatter, represented by `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype), not as a passive object or astronomical body (draft lines 60, 87, 276–278; Catalog lines 126, 263, 311).
- `CON-METEOR-BURST-COMMUNICATION` is kept as an application/service pattern (store-and-forward/burst scheduling), not a mechanism, mode, architecture class or active relay actor (draft lines 60, 277; Catalog lines 126, 261, 311, 681). It is not a primary Family 04 entry.
- Aircraft scatter is `CON-PATH-PASSIVE-OBJECT` subtype aircraft, complex-object scattering, not an ideal mirror, and not terrain/buildings/vegetation/ground/sea (draft lines 197, 213, 279–280; Catalog lines 128, 262, 269–273, 309).
- Active aircraft receive/retransmit is `CON-PATH-ACTIVE-RELAY` (draft lines 197, 224, 280; Catalog line 273).
- Astronomical bodies remain `CON-PATH-ASTRONOMICAL-BODY` (draft line 279; Catalog lines 264, 272).
- Catalog §5 `CON-PATH-PASSIVE-OBJECT` `uses_mode` `CON-SCATTER-GEOMETRY` is described as an illustrative architecture-mode edge, not a typed edge invented from a Family 04 concept row (draft lines 197, 253; Catalog line 233). Entries state that no explicit typed edge is recorded for the concept row. No new relationship verb or target was asserted as a Catalog change.
- Cross-family scatter references use existing IDs (`CON-PRECIPITATION-SCATTER`, `CON-RAIN-SCATTER`, `CON-RAIN-ATTENUATION`, `CON-HYDROMETEORS`, `CON-IONOSPHERE`, `CON-AURORA`, `CON-SEA-SURFACE`) as prose boundaries, not merged mechanisms (draft lines 261, 282).

P.528-5 and P.2041-1 remain adjacent-service context only. The 2026-12-22 “no dedicated ITU-R/peer-reviewed amateur predictor” statement is kept as a scoped research finding, not a universal fact (draft lines 196, 203, 212, 281; Catalog lines 601, 693). ADS-B/tracking is a provenance caveat without a registered source (draft lines 204–207, 223–236).

### 3.6 Author QA claims

The execution report’s structural claims (8/8 IDs, matching names/roles/statuses/source strings, 9 keys, 4+4 status partition, 64 `EVIDENCE-NOT-ASSESSED` cells, 13 gaps, 8 anchors, metadata-only verification, no acceptance) were rechecked against the draft and Catalog and hold. Its declared SHA-256 values for the draft, handoff, template and Scientific Evidence Framework match the recomputed digests. It does not claim primary-text verification. It does not mark `PD-F04-001` or `PD-F04-002` accepted.

The execution report line 17 and line 41 say `PD-F04-002` was still `BACKLOG` and not yet authorized. That is the state at `PD-F04-001` completion. The later frozen package and backlog record the subsequent Product Owner authorization and `IN_PROGRESS` package preparation. The frozen execution report was not rewritten, which is correct change control. See R-03 for a separate index-wording observation outside the draft.

## 4. Findings

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/04-transient-and-object-assisted.md` §3.1, line 76, `CON-METEOR-SCATTER` education notes | Plain-language note states that meteor scatter is used “mainly over relatively short VHF/UHF paths.” That path-length and band characterization is not in the Catalog scope for `CON-METEOR-SCATTER` and is not supported by the registered source-role strings. Catalog assigns amateur VHF/UHF context only to `CON-METEOR-FORWARD-SCATTER` (Catalog line 599). The same entry’s four-way applicability correctly refuses a specific operating range (draft lines 63–65). “Relatively short” is also an unsupported qualitative range and is a poor teaching description of beyond-horizon meteor-scatter paths. | Draft line 76 versus lines 63–65 and Catalog lines 596 and 599. No numeric range is invented, and capability/status/source strings are unaffected. | In an authorized follow-up, replace the sentence with wording limited to Catalog scope (transient trail scatter/reflection; no established universal path length or band boundary here; VHF/UHF is forward-scatter applicability context, not a physical cutoff). Do not add a path-length number. Not blocking: the formal applicability section does not adopt the claim. |
| R-02 | Minor | `docs/catalog/04-transient-and-object-assisted.md` §9 line 356; entry education notes at lines 76, 103, 130, 157, 184, 213, 240 and 269 | §9 says each entry includes plain-language, accessible-science and technical-layer guidance. The eight entries label plain language, technical layer, misconception and accessibility, but none labels a distinct accessible-science / accessible-explanation layer. `PD-F01-002` §3 and §6 ask for plain language, accessible scientific explanation and technical detail. | Template lines 51–52 and 103–105; Family 04 §9 line 356; eight education-note lines listed. Family 01/02 use the three labels; accepted Family 03 is mixed, so this is a convention gap and an internal overclaim, not a taxonomy or evidence defect. | Either add a short accessible-science sentence to each entry in an authorized revision, or correct §9 so it does not claim a layer the entries do not label. Not blocking for this documentation review. |
| R-03 | Informational | `docs/README.md` Family 04 document row (around line 97); `docs/PROJECT_BACKLOG.md` summary paragraph around line 876. Not a defect in the frozen Family 04 draft. | Index/backlog wording is not fully synchronized with the later review-package state. README’s Family 04 document row still says `PD-F04-002` not started, while the review-package row and later README/backlog statements say the package is prepared and the task is `IN_PROGRESS`. One backlog summary sentence still says `PD-F04-002` remains `BACKLOG`, immediately followed by a paragraph that records `IN_PROGRESS`. | Observed while checking that the author did not self-accept. The draft itself correctly records, at authoring time, that review had not started (§11.2 lines 390–392). | Product Owner may correct the stale index sentences in a separate documentation update. No change to the frozen draft is required for this observation. The reviewer did not modify README or the backlog. |

No Critical or Major finding was identified.

### 4.1 Distinctions

- **Defects:** R-01 is an unsupported teaching characterization inside an otherwise honest entry. R-02 is a template/documentation inconsistency. Neither changes IDs, roles, statuses, source keys or path architecture.
- **Evidence limitations, not defects:** Metadata-only source verification; no ITU-R/ARRL/SUGAR full text, PDF or annex in the package; Phase 2.3.5–2.3.7 limits; F04-G-01–F04-G-13 remain open. These are correctly disclosed.
- **Legitimate open questions, not defects:** direct aircraft-scatter evidence; aircraft RCS/object and ADS-B/tracking source; general scatter-geometry definition source; external astronomical shower data; P.843-1 service-method limits; meteor-burst application versus architecture; passive-object versus active-relay/volume/astronomical-body boundaries; unverified amateur band plans; unassessed capability cells.

## 5. Disposition of prior findings

No prior Family 04 independent-review findings exist. None to disposition.

Family 01/02/03 review lessons and Scientific Evidence Framework v0.2 non-inference rules were used only as quality context. They are not findings against this draft. The draft follows the relevant honesty pattern: Research-pending rows are not upgraded, capability cells are not inferred, and adjacent-service recommendations are not treated as direct aircraft-scatter support.

## 6. Verification limits

- No primary ITU-R, ARRL or SUGAR full text, PDF or annex was in the package or retrieved for this review. Source checks are consistency checks against Catalog §12 metadata and scope text. This review does not verify clauses, equations, annexes or URLs by fetching them, and it does not claim scientific validation or amateur suitability.
- Hash verification confirms freeze integrity of the listed files. It does not prove the author’s narrative except where this report independently rechecked the draft and Catalog.
- Structural counts were verified by reading the draft and by ripgrep. A single Python counter script was not available in the final shell attempt (permission denied). The 64-cell count was confirmed by reading every matrix row, not by a scripted cell total.
- `docs/README.md` and `docs/PROJECT_BACKLOG.md` were consulted in place and were not hash-compared to a pre-task baseline. R-03 records the wording drift observed. They were not modified.
- No external web source was consulted.
- The reviewer did not modify any reviewed artifact, did not implement corrections, and did not commit or push.

## 7. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 04 draft v0.1 covers all 8 canonical concepts once, preserves the 4 Established + 4 Research-pending partition, resolves exactly 9 Catalog §12 source keys, keeps all 64 capability cells `EVIDENCE-NOT-ASSESSED`, keeps F04-G-01–F04-G-13 open, and preserves the meteor-burst, passive-object, volume-scatter, active-relay and astronomical-body boundaries required by Catalog §2.3/§5/§6. Author QA claims that were rechecked hold. The two minor findings are wording/template issues, not blocking taxonomy, source or evidence defects.

**Recommendation to the Product Owner:** Family 04 draft v0.1 may be considered for acceptance with R-01 and R-02 recorded as non-blocking, or a small authorized wording follow-up may apply them before acceptance. Do not treat this review as closing aircraft-scatter, aircraft-object, scatter-geometry, shower-data, band-plan or capability gaps. Do not treat P.528-5/P.2041-1 as direct ground-to-ground aircraft-scatter support. Acceptance, if given, must be an explicit Product Owner decision recorded in the backlog. This reviewer does not accept `PD-F04-001`, `PD-F04-002`, or the Family 04 document.

## 8. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
