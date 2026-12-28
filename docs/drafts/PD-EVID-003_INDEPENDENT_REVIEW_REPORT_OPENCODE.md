# PD-EVID-003 — Independent Review Report (OpenCode)

> **Task / review ID:** `PD-EVID-003` — independent review of `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1  
> **Report date:** 2026-12-28  
> **Reviewer:** OpenCode session executing the frozen self-contained reviewer prompt in `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md` §7. This session was not the authoring session.  
> **Reviewer model:** Grok 4.7 (`opencode-go` / `grok-4.7`)  
> **Reviewer session:** `ses_d41908cb5ffdPo15Qn4QNcdl9r`  
> **Author / authoring session:** OpenCode authoring agent for `PD-EVID-002` drafting and `PD-EVID-003` package preparation; session identifier not stored in project files. Authoring model recorded in the frozen package: DeepSeek V4.1 Flash 1214 (`opencode-go`).  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214).  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`  
> **Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

## 1. Artifacts and hashes checked

Recomputed with `sha256sum` on 2026-12-28. All §4 manifest hashes **match**. Working tree was clean (`git status --short` empty). `PD-EVID-002` commit `e99706b` touched only `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`, `docs/README.md` and `docs/PROJECT_BACKLOG.md`. It did not modify the Catalog, Product Brief, Family 01 or Family 02.

| Artifact | Path | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Scientific Evidence Framework draft v0.1 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b` | same | Match |
| `PD-EVID-002` execution/QA report | `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md` | `630f3dbaffb28f2e0058859948d16bf731314f667cff78ad3c8f865a16e684b7` | same | Match |
| `PD-EVID-001` approved outline | `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` | `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | same | Match |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | same | Match |

Package self-digest is not inside the package. Recomputed `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md` = `f65f5d626713a5a768b90e6db0edd645eb2226ca7c4f5fe74a385e46d94830b0`, which matches the digest recorded in `docs/PROJECT_BACKLOG.md` (2026-12-28 “adelante” row). Hash match verifies byte integrity only, not scientific correctness.

## 2. Scope and verification performed

Governance/documentation review only. No primary-source scientific validation. No external ITU-R, WMO, literature or PDF retrieval.

Checks performed:

1. Read the frozen package, the framework draft (all 337 lines, §§1–14 and Appendices A–C), the `PD-EVID-002` execution report, and the approved `PD-EVID-001` outline.
2. Cross-checked Product Brief §4.4, §5.1, §8.1–§8.2 and §15 (OD7, R2, R5, R8); Catalog §1.2–§1.3, §4.1–§4.4, §6.1–§6.4, §7.1–§7.2, §8, §9, §10.1, §13.1–§13.3; README ownership row for the framework; `AGENTS.md` review rules as referenced by the package.
3. SHA-256 manifest verification (table above) and commit-scope check that `PD-EVID-002` did not modify Catalog, Product Brief or Family 01/02.
4. Structural check: sections 1–14 and Appendices A–C present; EVID-G-01 through EVID-G-13 each appear once in Appendix A and point at sections that actually address those gaps.
5. Status-token search: proposed `VERIFY-*`, `EV-0`–`EV-4` and `CLAIM-*` are marked **[Proposed]**; no collision with Catalog `EVIDENCE-*`, `IMPL-*`, `INTEGRATION-*` or `RUNTIME-*` tokens; no `EVD`/`MOD`/`SIG`/`OBS`/`MET` instance identifiers; no numeric confidence, accuracy percentage or universal threshold asserted as a result.
6. Author QA claims in the execution report treated as claims. Scope coverage, boundary and honesty claims are substantially supported. The “references point to existing documents” claim is only partly precise (R-04).
7. Markdown: headings, tables and lists are well formed. The framework contains no Markdown links (`[text](url)`), so the “no broken local links” claim is vacuously true for link syntax. References are backtick paths or prose citations.

What held:

- Authority boundaries in §§1.2–1.4 defer taxonomy, `CON-*`, linked-entity namespaces, `CAP-*`, `MET-*`, provenance classes, Catalog status vocabularies, source register and change control to the Catalog, and product scope to the Product Brief. Conflicts are explicitly resolved in favor of the Catalog until Catalog governance changes them.
- README-required scope is present: evidence vocabulary, validation scope, method/data quality, uncertainty/confidence semantics, comparison criteria, citation/review policy, validation procedures, evidence levels, validation metrics distinct from `MET-*`, review workflow and claim-approval rules.
- Five provenance classes and category-5 caveats match Catalog §7, including that absence of spots/reports is not absence of propagation. WSPR/RBN/PSK Reporter/RST/QSO wording does not add new source-register claims.
- `CLAIM-*` rules reserve `CLAIM-APPROVED-SCOPED` and `CLAIM-CONDITIONAL` for the Product Owner. Reviewer/agent approval is explicitly forbidden (§5.2, §10.1). Reviewer verdict vocabulary matches the template and is not treated as acceptance.
- Six product facets and non-equivalence are preserved: validation is claim/method/scope/date scoped; no universal badge or universal propagation score; missing evidence is not zero/none/good in the governing rules; provider/model disagreement is not to be averaged away.
- OD7, R2, R5 and R8 remain open in §14. The draft does not silently approve vocabularies or invent validation results.
- Family 07, Provider Integration, Technical Discovery and Functional Specification are identified as planned coordination boundaries, not as existing documents.

## 3. Findings

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| R-01 | Minor | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` §3.2, line 99 | The required “Path architecture/geometry” dimension is a flat enumeration that mixes Catalog path-architecture classes with modes/geometries and does not cite `CON-PATH-*`. | The line lists “direct/LOS, ground-wave, skywave/single/multi-hop, trans-horizon, scatter, Earth-space, active relay, passive object, astronomical-body, mixed/hybrid” as the dimension content. Catalog §6.1/§6.4 treat LOS, ground wave, skywave and direct Earth-space as modes/mechanisms inside `CON-PATH-DIRECT`, not as peer architectures; volume scatter, passive object, active relay, astronomical body and mixed/hybrid are the specialized classes. §1.3–§1.4 correctly say the framework does not own taxonomy, so this is imprecise scope wording, not an explicit redefinition. | Before operational use of the claim template, qualify the list as examples and require claims to record Catalog §6 `CON-PATH-*` architecture separately from mode/geometry, segment/whole-path scope and motion/time dependence. Not a blocker for considering the draft. |
| R-02 | Minor | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` §5.2 lines 156–158; §11 lines 255–259; §14.1 lines 282–284 | Status separation is incomplete relative to the approved outline and the review checklist. Knowledge status is not named, and the relationship between proposed `EV-*` levels and Catalog `EVIDENCE-*` is only “do not replace,” not an explicit non-inference rule or open decision. | Outline §3 requires `EVIDENCE-*`, implementation/integration/runtime statuses and Catalog knowledge status (`Established` / `Research-pending` / `Provisional` / `pending` / `research_pending`) not to be inferred from one another. Catalog §10.1 already separates `pending` and `research_pending` from `EVIDENCE-NOT-ASSESSED`. Outline §7 listed “how validation levels map to Catalog `EVIDENCE-*` without redefining it” as a Product Owner clarification. The draft forbids auto-population (§11) and global badges (§5.1) but §14.1 item 1 does not record the mapping/non-inference question. `CLAIM-*` tokens do not collide with Catalog tokens and do not grant reviewer approval. | Record, as a condition of any vocabulary approval, that `CLAIM-*` / `EV-*` / `VERIFY-*` do not change knowledge status and that no `EV-*` level implies an `EVIDENCE-*` value. Leave the mapping undecided rather than inventing one. |
| R-03 | Minor | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` §6 line 184 and §11 line 257 | “Unavailable” is used both as an allowed absence label and as a label forbidden for unreviewed capability cells. | §6 Availability says absence is shown as “unavailable/not assessed/not supplied.” §11 says absence of review is never “unavailable,” matching Catalog §9.1 (`EVIDENCE-NOT-ASSESSED` must not be read as unavailable). The next §6 bullet correctly keeps Catalog §9.4 runtime states separate, so the sentences can be reconciled, but the first bullet is loose enough that a later view could cite §6 to label an unassessed cell unavailable. | In an authorized editorial pass, restrict “unavailable” in §6 to reachability/runtime failure, and point capability-cell absence only at `EVIDENCE-NOT-ASSESSED` / not assessed. |
| R-04 | Minor | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` Appendix C line 337; execution report §2 line 38 | Appendix C citation versions are stale or unspecific, so the QA claim that references point to existing documents is only partly precise. | Appendix C cites “Family 02 v0.1” beside current “Family 01 v0.4.” The repository Family 02 file is accepted v0.2 (manifest hash matched). It also cites “Phase 2.3.5–2.3.8 historical audit/remediation records” with no paths. `docs/drafts/PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md`, `PHASE_2_3_6_REMEDIATION_REPORT.md` and `PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` exist; no `PHASE_2_3_8*` file is in the tree (same limit previously recorded for Family 01 review). `PD-F01-002` path does exist. | On the next authorized edit, cite Family 02 v0.2 (or explicitly label v0.1 as the historical reviewed draft) and cite existing Phase 2.3.5–2.3.7 paths, noting that no Phase 2.3.8 file was found. Do not treat the execution-report sentence as proof of reference resolution. |

No Critical or Major findings.

### Informational notes (not defects requiring correction)

- **IN-01:** §3.1 line 89, “each cited source(s),” is editorial only.
- **IN-02:** §5.1 `EV-4` “disagreements reconciled or explicitly bounded” is safe only because of the “or explicitly bounded” alternative and §4.4’s no-false-consensus rule. “Reconciled” alone would be too strong; the current sentence does not force consensus.
- **IN-03:** Current `docs/PROJECT_BACKLOG.md` §A.2 still calls the framework planned and Family 02 a v0.1 draft in `REVIEW`, while later backlog sections and `docs/README.md` correctly describe framework draft v0.1 and accepted Family 02 v0.2. Family 02 §1.1 still says the framework remains planned and not created. These are index/coordination drifts outside the frozen framework text. This review did not modify them and does not treat them as framework defects.
- **IN-04:** Proposed `VERIFY-*`, `EV-0`–`EV-4`, `CLAIM-*`, the validation-metric register and review cadence are marked proposed or left open in §14.1. This review does not approve them. §14.1 items 1–6 remain Product Owner decisions. No invented fixed review period, numeric confidence or validation result was found.
- **IN-05:** Class-specific validation protocols for prediction versus observation versus detection versus explanation are governance-level (non-conversion, presentation, metric families) rather than detailed scientific protocols. That is appropriate: R5 remains open, and inventing per-class performance rules would have violated evidence honesty.

## 4. Disposition of prior findings

No prior Scientific Evidence Framework review findings exist. Family 01/02 pilot lessons (source-verification limits, acceptance versus editorial separation, metadata-only versus targeted inspection) are context only. They are reflected in the proposed `VERIFY-*` labels and in the draft’s verification limitations. Not applicable as prior framework findings to close.

## 5. Verification limits

- No external scientific sources, ITU-R texts or PDFs were retrieved or verified. This review does not validate any concept, model, provider or numeric claim.
- SHA-256 matches prove the frozen bytes were unchanged at review time. They do not prove scientific adequacy.
- Family 01 and Family 02 were hash-checked and not re-reviewed for scientific content.
- The framework has no Markdown hyperlinks; link integrity was not demonstrated by resolving rendered links.
- Phase 2.3.8 was not re-audited from a source file because no such file is in the workspace.
- Author QA was not treated as proof. Corrections were not implemented. Nothing was committed or pushed.
- This session executed the package prompt directly. It is a separate session from authoring, with a different model. It is not Product Owner acceptance.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`**

The draft fulfills the approved `PD-EVID-001` outline and the README/Product Brief scope for a governance framework. It does not redefine Catalog taxonomy or status vocabularies, does not override the Product Brief, does not invent validation results, thresholds or confidence scores, and does not let reviewers or agents approve claims. Proposed vocabularies are visibly unapproved. R-01–R-04 are clarification and citation issues, not blocking governance failures.

Recommendation to the Product Owner:

1. This report is input only. It is not acceptance of `PD-EVID-002`, `PD-EVID-003`, the framework or any proposed vocabulary.
2. The reviewer does not approve `VERIFY-*`, `EV-0`–`EV-4`, `CLAIM-*`, the validation-metric register or a review-cadence rule. Decide §14.1 items explicitly. If those vocabularies are approved, record the R-02 non-inference condition in the same decision: claim/evidence levels do not set knowledge status and do not assign `EVIDENCE-*`.
3. R-01, R-03 and R-04 can be an authorized editorial follow-up. They need not block acceptance if the Product Owner records them as conditions and does not treat §3.2 as a competing path-architecture vocabulary.
4. Do not treat acceptance of this draft as scientific validation, provider support, implementation status or closure of R2, R5, R8 or OD7.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
