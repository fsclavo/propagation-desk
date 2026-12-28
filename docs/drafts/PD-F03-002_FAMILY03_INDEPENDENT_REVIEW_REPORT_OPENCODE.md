# PD-F03-002 — Independent Review Report (Family 03 draft v0.1)

> **Task / review ID:** `PD-F03-002` — independent review of Family 03 draft v0.1  
> **Report date:** 2026-12-28  
> **Reviewer:** Independent reviewer agent in a separate OpenCode session (not the authoring agent)  
> **Reviewer model:** Grok 4.7 (`opencode-go` / `grok-4.7`)  
> **Reviewer session:** Not available. The environment variable `OPENCODE_SESSION_ID` could not be read because shell execution was permission-denied in this session.  
> **Author / authoring session:** OpenCode authoring agent for `PD-F03-001` and package preparation; environment model recorded in the frozen package as DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash). This limitation does **not** apply.  
> **Frozen package:** `docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md` (frozen 2026-12-28)  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.

## 1. Artifacts and hashes checked

SHA-256 recomputation was **not performed**. The shell tool was permission-denied on every attempt (`sha256sum` and a session-id print). No other local hashing tool was available. Declared digests below are therefore **not confirmed and not contradicted** by this review. Package self-digest was not computed; the package states that a file cannot contain its own final digest.

| Artifact | Path | Declared SHA-256 | Reviewer result |
| --- | --- | --- | --- |
| Family 03 draft v0.1 | `docs/catalog/03-ionosphere.md` | `5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0` | Not recomputed (shell denied). File was read directly. |
| `PD-F03-001` execution/QA report | `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` | `ead6fb186bd4f595e1c9a8998eb0316fe056eb10f8d3e7aa8a6244da617c7f37` | Not recomputed. File was read directly. Declared Family 03 digest in the report matches the package digest (claim only). |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | Not recomputed. §2.3, §3.2, §5, §10.2 Family 03, §10.4 and §12 were read in place. No edit was made. |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | Not recomputed. Not edited. Not re-read in full; product rules used via `AGENTS.md` and the package. |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | Not recomputed. `id_status` convention sampled only. Not edited. |
| Family 02 v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | Not recomputed. `id_status` convention sampled only. Not edited. |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | Not recomputed. Not edited. Non-inference rules applied from `AGENTS.md`, Catalog §8–§9 and the draft’s own status separation. |
| `PD-F01-002` template | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | Not recomputed. Template §§2–3 read. Not edited. |
| `PD-F01-012` handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | Not recomputed. Not edited. |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | Not recomputed. §1 and §8 read and followed. Not edited. |
| Frozen review package | `docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md` | External self-digest not in file | Read in full. Not edited. Not hashed. |

Integrity of the working tree against git history was **not** checked. The package states that the Family 03 draft and execution report were untracked at freeze and that integrity is by §4 hashes, which this review could not recompute.

## 2. Scope and verification performed

Review type: documentation and traceability review of Family 03 draft v0.1 against Catalog §10.2/§12, Catalog §2.3/§5, and the approved Family 01 template. Not an exhaustive primary-source scientific validation. No ITU-R, NOAA or journal PDF/annex was retrieved. No external URL was fetched.

### 2.1 Commands and tool limits

- Attempted read-only `sha256sum` via the shell tool. Result: permission denied. Hashes not recomputed.
- Structural checks used read-only search/read of the files above. No script was executed. Counts below are from direct enumeration of headings, anchors, index rows, source-role lines, the §6 matrix and the §8/§10 tables, cross-checked against Catalog §10.2 lines 546–590 and Catalog §12.1–§12.5.

### 2.2 Structural results

| Check | Expected | Observed | Result |
| --- | --- | --- | --- |
| Primary `#### \`CON-*\`` entries | 45, once each | 45 headings, lines 92–1288, one per canonical Family 03 ID | Match |
| Index rows / internal links | 45 | Index table lines 38–82, 45 links of the form `[CON-…](#con-…)` | Match |
| Anchors `<a id="con-…">` | 45 | 45 anchors, lines 90–1286, matching the index targets | Match |
| Established vs other knowledge statuses | 37 Established (with qualifiers) + 8 other | Index lines 38–59, 62–63, 65–66, 68, 70–77, 79–80 are Established (with qualifiers). The eight others are lines 60–61, 64, 67, 69, 78, 81–82 | Match |
| Unique Family 03 source keys | 37, all in Catalog §12 | 37 keys enumerated from the 45 source-role strings; §10 table lines 1443–1479 = 37 rows; same key set; no `NOT FOUND` token | Match |
| Capability cells | 360, all `EVIDENCE-NOT-ASSESSED` | 45 entry statements (8 named `CAP-*` cells each) plus §6 lines 1336–1380 (45 rows × 8 cells). Every `EVIDENCE-` token in the file is `EVIDENCE-NOT-ASSESSED` | Match |
| Gaps | F03-G-01–F03-G-18 open | §8.1 lines 1403–1420, 18 rows, none closed | Match |

The eight non-Established rows match the required partition:

- `CON-CHORDAL-HOP`, `CON-IONOSPHERIC-DUCTING`: Provisional; research-limited
- `CON-ROUND-THE-WORLD-PROPAGATION`: Scope-limited/research; sparse observations
- `CON-AURORAL-SCATTER`, `CON-IONOSPHERIC-SCATTER`: Research-pending / `research_pending`
- `CON-IONOSPHERIC-BACKSCATTER`, `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`: Provisional; `research_pending`
- `CON-LONG-DELAYED-ECHO`: Research/contested

Preferred names, roles and knowledge-status strings in the index and in each entry’s knowledge-status line match Catalog §10.2. All 45 quoted source-role strings were compared to Catalog §10.2 and match, including parenthetical role qualifiers and `pending:` wording for auroral scatter, ionospheric scatter, backscatter and horizontal gradients.

### 2.3 Content checks performed

- Template label groups were confirmed on sampled entries spanning all five subsections and on the repeated field pattern for all 45 entries: catalog identity, roles, typed relationships, definition, four-way applicability (45 headings), geographic/temporal conditions, media/drivers, observables, observation methods, detection, models, capability cells, source roles, knowledge status, education notes, open questions, review metadata, and separate implementation/provider/runtime fields.
- §10 source-register metadata was compared manually to Catalog §12 for key identity and, for the rows read in full, title/version/supports/limits/URL. Compared in full or near-full: `IRI-2026`, `ITU-P.531-16`, `ITU-P.533-14`, `ITU-P.534-6`, `ITU-P.1147-4`, `NOAA-SOLAR-WIND`, `NOAA-DRAP`, `FRISSELL-2023`, `IGRF-14-NCEI`, `VIDMAR-CRAWFORD-1985`, `ITU-P.310-11`. No metadata contradiction was found in those rows. This was not an automated cell-by-cell diff of all 37 rows (see verification limits).
- Boundaries checked against Catalog §2.3/§5: ionospheric vs atmospheric refraction/scintillation; refraction vs skywave modes and the “ionospheric reflection” alias; absorption vs auroral/PCA/SID; geomagnetic activity vs ionospheric storm; chordal hop vs ionospheric ducting vs Earth–ionosphere waveguide; ionospheric scatter vs backscatter vs equatorial HF scattering; Doppler shift vs spread; TEP vs low-latitude Es; P.531/P.533/P.534 scopes; OVATION not treated as a path predictor; DSCOVR historical vs SOLAR-1/ACE current arrangement preserved in §7.2 and the `NOAA-SOLAR-WIND` register row.
- No `SIG-*`/`OBS-*`/`MOD-*`/`EVD-*`/`MET-*` instance record is created. Catalog §5 illustrative IDs (`SIG-GNSS-TEC-SCINT`, `OBS-GNSS-RECEIVER`) are cited as illustrations and explicitly not registered (scintillation entry, line 1220).
- Draft status remains “Draft for review (v0.1)”, not accepted (lines 3, 1495–1497).
- Author QA in `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` was treated as claims. Coverage, source-string, capability, gap and boundary claims that this review could check against the draft and Catalog are supported. The report’s statement that `PD-F03-002` was still backlog and not authorized (report lines 16 and 40) is earlier than the frozen package, which records later Product Owner authorization to prepare the prompt. That is a time-sequence note, not a defect in the frozen execution report, which must not be edited during review. The claim that six intermediate spurious regex tokens were removed cannot be verified from the submitted artifacts; no such tokens remain in the submitted source-role strings.

## 3. Findings

No Critical or Major findings. Minor findings are editorial or traceability nits. They do not change taxonomy, IDs, source roles, knowledge status, or capability cells, and they do not close an open gap.

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/03-ionosphere.md` §4, line 1315 | Boundary bullet is garbled: “Power/refraction/absorption/scintillation mechanisms in neutral atmosphere”. “Power” is not a Catalog boundary term and makes the sentence unclear. | Catalog §2.3 separates ionospheric refraction/scintillation from atmospheric/tropospheric counterparts. The same bullet then correctly names `CON-IONOSPHERIC-SCINTILLATION` vs `CON-TROPOSPHERIC-SCINTILLATION` and `CON-IONOSPHERIC-REFRACTION` vs `CON-ATMOSPHERIC-REFRACTION`. | Replace “Power/refraction/…” with the intended neutral-atmosphere mechanisms (refraction, absorption, scintillation). Do not add new relationships. |
| R-02 | Minor | `docs/catalog/03-ionosphere.md` §4, line 1318 | Heading “Precipitations/scattering hierarchies” is Family 02 language applied to the ionospheric-scatter bullet. The following sentence is about `CON-IONOSPHERIC-SCATTER` / backscatter / equatorial HF scattering, not precipitation. | Catalog §2.3 has a separate precipitation/rain hierarchy and a separate ionospheric-scatter rule. The bullet body follows the ionospheric rule, including the “shared parent is not the same model” caution. | Retitle the bullet to ionospheric scatter / backscatter / equatorial HF scattering. Keep the body. |
| R-03 | Minor | `docs/catalog/03-ionosphere.md` `CON-CHORDAL-HOP`, line 696 | Typed-relationship sentence joins two Catalog §5 examples into one edge: chordal hop `disputed_with` “the ducting boundary and `CON-LONG-DELAYED-ECHO` mechanisms”. Catalog lists those as separate examples, not as a chordal-hop↔LDE relationship. | Catalog §5 line 246: “`CON-IONOSPHERIC-DUCTING` / chordal-hop boundary; `CON-LONG-DELAYED-ECHO` mechanisms.” The LDE entry (line 885) correctly limits `disputed_with` to contested LDE mechanisms and does not name chordal hop. The ducting entry (line 723) correctly limits the dispute to the chordal/ducting boundary. | Split the sentence. Keep `contrasts_with` / `disputed_with` only for the chordal-hop/ducting boundary on this entry. Leave LDE mechanism dispute on the LDE entry. |
| R-04 | Minor | `docs/catalog/03-ionosphere.md` `CON-FARADAY-ROTATION`, line 371 | Physical-frequency item adds “lower frequencies stronger rotation”, which is not in the Catalog scope string and was not clause-verified in this metadata-only draft. The same item also places the P.531-16 0.1–12 GHz / tens-of-GHz service range in the physical-frequency slot. | Catalog §10.2 Faraday scope (line 586) is “Polarization rotation proportional to TEC and geomagnetic field; ITU-P.531-16 §4.3; not a separate mechanism.” The entry’s source string (line 382) matches that. Item 4 (line 374) already carries the model scope. The draft’s own limit is metadata-only (line 9; F03-G-01, F03-G-12). | Move the P.531-16 numeric range fully into item 4 and label it satellite-planning scope, not a physical boundary. Delete or explicitly mark “lower frequencies stronger rotation” as unverified in this draft until a source-clause pass supports it. |
| R-05 | Minor | `docs/catalog/03-ionosphere.md` catalog-identity lines for all 45 entries (first at line 94; repeated through line 1290) | Aliases and prior working labels are not stated. Every entry uses the same deferral: “aliases as recorded in Catalog v1.0 (where any).” The approved template asks for aliases/abbreviations and prior working labels, or an explicit “none recorded”. | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` lines 66–67. Family 01/02 entries state “none recorded” or name the alias. Catalog §10.2 embeds some aliases in the preferred name (for example NVIS, TEP, LDE, “ionospheric reflection”), which the preferred-name field does repeat. | In a later editorial pass, replace the boilerplate with “none recorded beyond the preferred-name parenthetical” or list the parenthetical alias. Not a taxonomy change. |

### Informational observations (not defects requiring correction)

| ID | Severity | Location | Description |
| --- | --- | --- | --- |
| R-06 | Informational | All 45 catalog-identity lines, including lines 694, 721, 883, 1263, 1290 | Every ID is marked `id_status` stable, including the five concepts Catalog §3.2 (line 156) lists as provisional/unresolved: `CON-CHORDAL-HOP`, `CON-IONOSPHERIC-DUCTING`, `CON-LONG-DELAYED-ECHO`, `CON-IONOSPHERIC-BACKSCATTER`, `CON-IONOSPHERIC-HORIZONTAL-GRADIENT`. Knowledge statuses for those concepts are correctly provisional/research/contested. The same `id_status` stable convention is used in accepted Family 01 and Family 02 (including `CON-SOLID-PRECIPITATION`). This is a vocabulary tension with Catalog §3.2, not a silent status upgrade. Product Owner may clarify whether family documents should set `id_status` provisional for §3.2 concepts. Not blocking. |
| R-07 | Informational | Physical-frequency items at lines 344, 371, 398, 425, 508, 535, 616, 643, 834, 1214 | Several entries place a model or study range (P.531-16, P.533-14, P.1147-4, P.534-6, the 7 MHz greyline study) in item 1 while also saying there is no universal physical boundary. Item 4 and §7.2 generally label those ranges as model/service scope. The disclaimers prevent a false physical-boundary claim. A later pass could keep numeric model ranges only in item 4. |
| R-08 | Informational | `CON-IONOSPHERIC-DOPPLER` lines 421–423 and 436–437 | The Catalog scope line and the source string preserve the open attribution limit (ionospheric change vs ray-path/satellite geometry; full P.531-16 Doppler clause unverified; spread belongs to `CON-DOPPLER-SPREAD`). The definition sentence (line 423) shortens this to “time-varying TEC/path/plasma motion” and restates “public scope/excerpt verified”. Read with the scope line and F03-G-12, this carries Catalog’s earlier excerpt note rather than a new `PD-F03-001` full-text verification. “Plasma motion” is an elaboration beyond the Catalog scope string. Leave the open attribution question visible in the definition if the entry is edited. |
| R-09 | Informational | `CON-IONOSPHERIC-SCINTILLATION` lines 1210–1212 | The roles/scope line includes amplitude/phase/angle fluctuations and states that P.531-16 frequency notes are not physical boundaries. The definition sentence says amplitude/phase only and omits angle. Not a status or source-role error. |
| R-10 | Informational | Execution report lines 16 and 40 vs package §1 and §9 | The frozen execution report says independent review was not yet authorized. The later frozen package records Product Owner authorization to prepare the reviewer prompt. Both statements are consistent with their dates. Do not edit the frozen execution report to “update” it. |

No unsupported validation badge, numeric confidence score, amateur-suitability claim, or capability inference was found. Provisional and research-pending rows are not upgraded. Gaps F03-G-01–F03-G-18 remain open. P.531-16 public-excerpt/full-clause and Doppler attribution limits remain visible (source strings, §7.2, F03-G-12, F03-G-18).

## 4. Disposition of prior findings

No prior Family 03 independent-review findings exist. None to close.

Family 01/02 review lessons and accepted Scientific Evidence Framework v0.2 non-inference rules were used only as quality context: keep `pending` / `research_pending` / `EVIDENCE-NOT-ASSESSED` distinct; do not infer capability from catalog inclusion or model availability; do not treat author QA as proof. They are not findings against this draft.

| Prior item | Disposition |
| --- | --- |
| Family 03 prior review findings | Not applicable — none exist |
| Family 01/02/SEF lessons | Context only; not re-opened and not treated as defects of this draft |

## 5. Verification limits

- **Hashes:** not recomputed. Shell permission denied. No match/mismatch can be asserted for the §4 manifest. A later read-only `sha256sum` of the frozen paths should be run before any acceptance decision that relies on byte identity.
- **Package self-digest:** not computed.
- **Git diff / “unchanged” proof:** not performed. This review did not modify Catalog, Product Brief, Family 01, Family 02, the Scientific Evidence Framework, backlog, README, the Family 03 draft, the execution report, or the review package. Absence of modification by this reviewer is not a hash proof that those files still match the freeze.
- **Primary sources:** no ITU-R/NOAA/journal full text, PDF, or annex was opened. Agreement with Catalog §12 is register-metadata agreement only. Phase 2.3.5–2.3.7 limits, including P.531-16 excerpt/full-clause and Doppler attribution limits, remain open (F03-G-01, F03-G-12, F03-G-18). This review is not scientific validation.
- **§10 vs §12:** manual comparison, not an automated 37-row cell diff. No contradiction was found in the rows compared. A scripted diff was not run.
- **Author QA “spurious token” cleanup:** intermediate authoring pass is not in the package. Only the submitted text was checked.
- **README / backlog:** `docs/README.md` was consulted only to see how Family 03 is indexed (it is described as draft v0.1, not accepted). Backlog state transitions were not edited and were not fully re-audited.
- **Link rendering:** anchors and index targets were matched by text. A Markdown renderer was not executed.
- **Session identifier:** unavailable, as stated in the header.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

Family 03 draft v0.1 covers all 45 canonical Family 03 concepts once, preserves Catalog names, roles, source-role strings and the 37/8 status partition, keeps all 360 capability cells `EVIDENCE-NOT-ASSESSED`, leaves F03-G-01–F03-G-18 open, and does not claim primary-text verification, amateur validation, or provider/implementation status. The defects found are editorial or local traceability nits (R-01–R-05). None is Critical or Major. They do not require holding the draft for scientific correction before Product Owner consideration.

Recommendation to the Product Owner:

- This review supports considering the draft for acceptance with the minor findings recorded, or scheduling a small editorial correction (R-01–R-05) before acceptance. Either choice is an administrative decision. This report does not make it.
- Do not treat this verdict as acceptance of `PD-F03-001`, `PD-F03-002`, or `docs/catalog/03-ionosphere.md`.
- Do not close F03-G-01 or the P.531/P.533/P.534/Doppler source-clause gaps on the basis of this review.
- If byte-identity of the freeze matters to the acceptance record, recompute the package §4 SHA-256 values with a read-only hashing tool before recording acceptance. This reviewer could not.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
