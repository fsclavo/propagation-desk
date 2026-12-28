# PD-F02-002 — Independent Review Report (OpenCode)

> **Task / review ID:** `PD-F02-002` — independent review of the Family 02 draft v0.1 and its QA record.  
> **Report date:** 2026-12-28.  
> **Reviewer:** OpenCode session executing the frozen package §7 reviewer prompt. Not the author.  
> **Reviewer model:** Grok 4.7 (provider `opencode-go`, model ID `grok-4.7`).  
> **Reviewer session:** `ses_d41e4d529ffdsDcIb6sPqmiqyk`.  
> **Author / authoring session:** OpenCode authoring agent for `PD-F02-001` and package preparation, as identified in the frozen package; environment model DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214).  
> **Frozen package:** `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md`.  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`.

**Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

This review is a documentation and traceability review of Family 02 draft v0.1. It is not primary-source scientific validation, not a full ITU-R/WMO/BABIN text audit, and not Product Owner acceptance of `PD-F02-001`, `PD-F02-002`, or any document.

## 1. Artifacts and hashes checked

Recomputed on 2026-12-28 with `sha256sum` on the working-tree files listed in package §4. All eight declared hashes **match**.

| Artifact | Path | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Family 02 draft v0.1 | `docs/catalog/02-troposphere-and-atmosphere.md` | `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109` | same | Match |
| `PD-F02-001` execution/QA report | `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md` | `61d60ee5f8c470a2088b11602e5144315f47534dc151ebf408583b5824a0d61d` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | same | Match |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | same | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | same | Match |

The frozen package cannot contain its own final digest. Recomputed externally during this review: `c8d7503bd6a6909521e4d04dc43a630ac9ba67a2975d5b9d95ffa806e439d733` for `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md`. This is a recorded external digest, not a manifest mismatch.

The execution report's recorded Family 02 draft hash (`docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md` line 33) matches the recomputed draft hash. Its note that the `PD-F01-002` conventions file was unchanged is consistent with the matching package hash; that report does not itself print the conventions-file digest.

## 2. Scope and verification performed

Checks actually performed (read-only). Author QA statements were treated as claims and re-checked against the draft and Catalog.

Commands and inspections:

- `sha256sum` on the eight package §4 files and on the package file.
- Python parse of Catalog §10.2 Family 02 rows (lines 517–540) against Family 02 headings, §2 index, per-entry source-role backtick strings, roles, knowledge-status lines and four-way item counts.
- Python parse of Catalog §12 source-register rows against Family 02 §10 (20 keys × title/supports/limits/URL).
- Counts of §6 matrix cells, explicit `<a id="...">` anchors, index links, gap IDs, and `CON-*` tokens not present in the Catalog.
- Direct reads of Family 02 front matter, index, relationship sections §4, source summary, capability matrix, applicability overview, gap register F02-G-01–F02-G-14, education notes, §10–§11 and Appendix A; sampled and searched all 24 entries.
- Direct reads of Catalog §2.3 disambiguation rows, §5 relationship examples, §10.2 Family 02 table, §11 solid-precipitation note, and §12 rows for the 20 keys.
- Consulted in place, without editing: `docs/PROJECT_BACKLOG.md` (`PD-F02-001` / `PD-F02-002` / `PD-EVID-001` status) and `docs/README.md` Family 02 index rows. Template field list from `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` §3.

### 2.1 Coverage, identity and authority

- **24 primary entries, exactly once.** 24 `#### \`CON-*\`` headings and 24 index rows. No duplicate, missing or extra Family 02 ID. Every `CON-*` token in the draft exists in the Catalog (34 unique tokens, including cross-family references such as `CON-IONOSPHERE`, `CON-REFLECTION`, `CON-SCATTERING`, `CON-ABSORPTION`, `CON-DIFFRACTION`, `CON-FREE-SPACE`, `CON-IONOSPHERIC-SCINTILLATION` and `CON-PATH-VOLUME-SCATTER`).
- **Names, roles and knowledge statuses match Catalog §10.2.** Index preferred names, roles and status cells match the Catalog rows, including `CON-ATMOSPHERIC-TURBULENCE` (`Research-pending; \`research_pending\` (parameterization-limited; direct source required)`) and `CON-SOLID-PRECIPITATION` (`Provisional; \`research_pending\` (solid/mixed-phase parameterization gap)`). Per-entry role strings and knowledge-status lines also contain the Catalog role and status text. The 22/2 Established-versus-research-gap count is correct (10 unqualified Established + 12 qualified Established + 2 research-gap rows).
- **Grouping does not change identity.** §3.1–§3.4 are 7 + 5 + 5 + 7 entries. Water vapour and weather state are indexed to §3.1, where they are written, rather than in Catalog table order. The draft states that grouping does not alter Catalog ownership.
- **No taxonomy, ID, source-register or status change** in the Catalog. Catalog and Product Brief hashes match the freeze.

### 2.2 Sources and traceability

- **24/24 source/role strings match.** Each entry's first source-reference backtick string equals the Catalog §10.2 source column, including the `pending:` segments for turbulence and solid precipitation. No unregistered key is introduced in those strings.
- **20 unique keys, all in Catalog §12, and all reproduced in §10.** Keys: `ITU-P.310-11`, `WMO-No.8`, `ITU-P.453-14`, `ITU-P.834-9`, `BABIN-1997`, `ITU-P.617-6`, `ITU-P.836-6`, `ITU-P.676-13`, `WMO-CLOUD-ATLAS`, `ITU-P.837-8`, `ITU-P.838-3`, `ITU-P.839-4`, `ITU-P.840-9`, `ITU-P.835-7`, `ITU-P.452-18`, `ITU-P.620-7`, `ITU-P.618-14`, `ITU-P.1853-2`, `ITU-P.530-19`, `ITU-P.841-7`. Field-by-field comparison of Family 02 §10 against Catalog §12 (title/version/status, supports, applicability limits, URL) found **no mismatches**.
- **`IARU-BAND-PLANS` is not used as a Family 02 source**, which matches the draft's explicit “not verified” allocation statements and F02-G-06. It remains a Catalog §12.4 key, not a new or missing Family 02 key.
- Model ranges cited in entries and §7.2 (including P.676-13 1–1000 GHz / approximate 1–350 GHz, P.840-9 1–200 GHz, P.452-18 above about 100 MHz, P.620-7 100 MHz–105 GHz) are present in Catalog rows or §12 and are labeled as model/service scope, not physical boundaries. No numeric confidence, accuracy percentage or validation badge was found.

### 2.3 Template, capability cells and status separation

- All 24 entries contain the 17 required label groups plus the separate implementation/provider/runtime field: Catalog identity; roles/dimensions; typed relationships; definition and physical explanation; four-way applicability; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability assessment cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata.
- Every entry has four explicit applicability items. Amateur allocations are stated as not verified. No entry equates ITU service-model applicability with amateur validation.
- **192/192 capability cells are `EVIDENCE-NOT-ASSESSED`.** §6 has 24 concept rows × 8 `CAP-*` columns, all that status, with no other `EVIDENCE-*` value. Per-entry lines also state all eight cells unassessed. `CON-ATMOSPHERE` names the eight `CAP-*` identifiers; the other entries use “all 8 `CAP-*`” and rely on §6 for the cell grid. That is explicit enough for the package check. No cell was inferred from catalog inclusion or model availability.
- `pending`, `research_pending` and `EVIDENCE-NOT-ASSESSED` are kept distinct in §1.2, the two research-gap entries, §5 and the gap register. No `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*` or `MET-*` instance identifier is created.

### 2.4 Boundaries and relationships

Catalog §2.3 / §5 relationships checked in the entries and in §4 are preserved and not invented as new registered edges:

- Neutral atmosphere versus ionosphere / free space (`CON-ATMOSPHERE` line 79; §4.5).
- Refraction mechanism versus sub-/super-refraction regimes versus duct medium versus ducted mode (§4.1; duct `occurs_in` atmosphere as the Catalog §5 example).
- Trans-horizon umbrella excludes ducting; troposcatter `specializes` it and is `realized_by` `CON-SCATTERING`; layer reflection `specializes` it and is `realized_by` `CON-REFLECTION`; ducted mode `contrasts_with` the umbrella (§4.2; entry lines 296, 323, 350, 377).
- Precipitation-scatter umbrella, rain scatter specializing it, both `realized_by` hydrometeor scattering, rain scatter `occurs_in` rain, and both contrasting with rain attenuation, with the statement that both can occur (§4.3). Rain-attenuation `uses_mechanism` / `observed_by` wording is labeled as the Catalog §5 vocabulary example, not as a new `SIG`/`OBS` record.
- Tropospheric versus ionospheric scintillation (§4.4), citing P.310-11 C32 versus P.531-16/P.618-14 as in Catalog §2.3.
- Sea-surface deferral from the Family 01 `CON-SEA-SURFACE` row is recorded as not added (F02-G-14); no new `CON-*` ID is invented.
- Turbulence and solid precipitation remain research-pending / provisional. Context and model sources are not relabeled `direct`.

### 2.5 Gaps, Markdown and QA claims

- F02-G-01 through F02-G-14 each appear once as a gap-register row (lines 834–847). None is marked closed. “No status upgraded” is the preserved-open wording, not a closure.
- 24 explicit anchors `<a id="con-...">` match the 24 index links. Relative links to `docs/README.md`, `docs/PROPAGATION_CATALOG.md` and `docs/PRODUCT_BRIEF.md` resolve. No fenced-code imbalance and no short Markdown table rows were found.
- Structural QA claims in the execution report §2 and in Family 02 Appendix A (24/24 identities, 20 keys, 192 unassessed cells, 14 open gaps, no Catalog change) match the recomputed checks. The execution report hash for the draft matches.
- Catalog, Product Brief and Family 01 bytes match the frozen hashes. This review did not modify them. Family 02 remains a draft for review in its own front matter and §11.2; it is not marked accepted.

## 3. Findings

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/catalog/02-troposphere-and-atmosphere.md`, `CON-TROPOSPHERIC-LAYER-REFLECTION` education notes, line 339 | The education note uses `realizes_by`, which is not a Catalog §5 relationship. The canonical verb is `realized_by`. Read literally, the invented verb reverses the direction (the mode is realized by reflection; reflection does not “realize by” the mode). | Line 339: “`realizes_by` reflection”. The formal relationship bullet at line 323 and §4.2 line 737 correctly say `CON-TROPOSPHERIC-LAYER-REFLECTION` `realized_by` `CON-REFLECTION`. No other `realizes_by` occurrence was found. | Do not block Product Owner consideration. On the next authorized editorial pass, replace `realizes_by` with `realized_by` in that education note. Do not treat the correction as a taxonomy or relationship change. |

No Critical or Major findings.

### Informational notes (not findings requiring correction)

- **IN-01.** Sub-refraction and super-refraction definitions (lines 160 and 187) add an operational consequence — less or more downward bending / radio-horizon extension — that is not in the Catalog §10.2 scope cell. The gradient wording matches the Catalog row, no numeric range is invented, and the document already states metadata-only verification. This is a teaching expansion under a declared evidence limit, not a status or source change. Optional later tightening: keep the Catalog gradient sentence distinct from the unverified operational consequence.
- **IN-02.** `CON-TRANS-HORIZON-PROPAGATION` line 356 says P.617-6 is “not direct amateur link forecast”. That exact limitation phrase is the Catalog §12 wording for P.452-18, not for P.617-6. The same entry's line 362 correctly says service-model versus amateur suitability is not assessed. The line 356 phrase is conservative rather than a validation claim. Optional alignment with the registered P.617-6 limitation (“fixed trans-horizon design; climate/geometry assumptions”).
- **IN-03.** `CON-CLOUD-FOG` line 493 says model applicability is 1–200 GHz “per row”. That range is in Catalog §12 for `ITU-P.840-9` and in the `CON-CLOUD-FOG-ATTENUATION` row, not in the `CON-CLOUD-FOG` §10.2 scope cell. The entry labels it as model range, not a physical boundary, and the source role `model: ITU-P.840-9` is correct. “Per row” is slightly ambiguous. Not a source-register error.
- **IN-04.** Family 02 §11.2 line 925, §9.3 line 881, and per-entry review metadata say `PD-F02-002` is `BACKLOG` / not started. That was true when the draft was frozen. `docs/PROJECT_BACKLOG.md` now records `PD-F02-002` as `IN_PROGRESS` because the review package was prepared after the draft freeze (backlog line 103 and task header line 409). The frozen draft must not be edited to catch up. A later authorized version can record that this review occurred.
- **IN-05.** The execution report lines 16, 39 and 43 say independent review had not been authorized and that `PD-EVID-001` remained `BACKLOG`. Those are point-in-time statements from draft execution. The review package §9 and the current backlog record later same-day events: review authorized (“2) autorizado”) and `PD-EVID-001` accepted. They do not falsify the structural QA claims, which were re-checked. The report is not current project status.

## 4. Disposition of prior findings

No prior Family 02 independent-review findings exist. Family 01 pilot lessons (R-01/R-02 verification-scope wording, IR-01/IR-02 editorial observations, source-verification limits) were used as quality context only. They are **not applicable** as findings against this draft, and this review does not reopen Family 01.

| Prior item | Disposition | Evidence |
| --- | --- | --- |
| Family 02 prior review findings | Not applicable | Package §9: Family 02 is a new draft; no prior Family 02 review. |
| Family 01 R-01 / R-02 and IR-01 / IR-02 | Not applicable to this deliverable | Those findings concerned Family 01 v0.3/v0.4 wording and backlog bookkeeping. Family 01 hash matches the freeze and was not reviewed again here. The Family 02 draft states metadata-only verification and does not use the retired “full-text check confirms” label. |

## 5. Verification limits

- **No primary-text verification.** No ITU-R, WMO or BABIN PDF or full text was opened. Source checks are consistency checks against Catalog §10.2 and §12 metadata and against the draft's own limitation statements. Agreement with the register is not scientific validation and is not clause-level confirmation of P.310-11 C1–C32 or of model annexes.
- **Physical-explanation sentences** were checked for contradiction with Catalog rows, invented identifiers, invented numeric ranges, status upgrades and validation claims. They were not checked against primary literature. IN-01 records the main place where explanation goes beyond the Catalog scope cell without being treated as a defect.
- **Hash checks verify byte integrity of the frozen files only.** They do not prove that every later backlog or README sentence still matches the draft's authoring-time status (see IN-04 and IN-05).
- **Markdown link check** covered explicit HTML anchors, index fragment links, and the three relative documentation links. It was not a rendered-browser check of every GitHub heading slug. The index uses the explicit `id` anchors, so heading-slug differences do not break those links.
- **This review did not re-run the author's unpublished parser.** Counts above were recomputed independently. Where the author's claim and the recomputation agree, that agreement is recorded; it is not deference to the QA report.
- **No external source was consulted.** Web pages and recommendation texts were not fetched.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`.**

There is no Critical or Major defect. Family 02 draft v0.1 covers all 24 canonical concepts once, preserves Catalog names, roles, knowledge statuses and source/role strings, reproduces the 20 Catalog §12 register rows without new keys, keeps 192 capability cells at `EVIDENCE-NOT-ASSESSED`, leaves F02-G-01–F02-G-14 open, and states the metadata-only verification limit. The one minor finding is an editorial relationship-verb error in one education note (R-01). It does not change a typed-relationship bullet or the Catalog.

**Recommendation to the Product Owner:** Family 02 draft v0.1 may be considered for acceptance with R-01 recorded as non-blocking, or a separately authorized editorial correction may fix R-01 before or with acceptance. Either choice is a Product Owner decision. Do not treat this verdict as acceptance. Do not silently edit the frozen draft; any correction needs a traceable version increment. Catalog, Product Brief and Family 01 should remain unchanged by this review. Updating backlog/README sentences that still say the reviewer report is pending is bookkeeping after this report exists, not a defect to be fixed inside the frozen Family 02 file.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
