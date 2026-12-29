# PD-F07-002 — Frozen Follow-up Independent Review Package (Family 07 v0.2 editorial revision)

> **Task:** `PD-F07-002` — Independent review of Family 07 document (follow-up review of v0.2 editorial revision)  
> **Review package status:** Frozen 2026-12-29; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F07-001` drafting, `PD-F07-002` prior review coordination and v0.2 editorial correction; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “autorizo revision independiente, ¿me das el prompt?” (2026-12-29), authorizing a follow-up independent review of Family 07 v0.2 in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F07-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F07-002_FAMILY07_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update; do not overwrite the prior v0.1 report).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F07-002` / follow-up independent review of Family 07 v0.2 editorial revision (`docs/catalog/07-observations-models-and-evidence.md`), verifying closure of prior findings R-01–R-02 and preservation of invariants from Family 07 v0.1.
- **Review type:** Follow-up independent documentation/editorial-closure review: verify declared v0.2 edits, source/status/template invariants, integrity hashes, version/review metadata and absence of unintended changes; severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “autorizo revision independiente, ¿me das el prompt?” (2026-12-29), after the v0.2 editorial correction applying `PD-F07-002` findings R-01–R-02. Package prepared; reviewer session/report not yet executed at freeze.
- **Review report path:** `docs/drafts/PD-F07-002_FAMILY07_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF/URL audit; authorization to modify Family 07 v0.2 draft, prior v0.1 package/report, execution/QA report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06, backlog, README, governance files or to commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F07-001`, `PD-F07-002` package preparation and v0.2 editorial correction; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-29** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, prior v0.1 package/report, execution report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F07-002_FAMILY07_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- The prior v0.1 review report/package are historical frozen records for the v0.1 review; this package does not authorize rewriting them. This follow-up review must not be treated as a self-review or acceptance.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 07 draft v0.2 editorial revision | `docs/catalog/07-observations-models-and-evidence.md` | Primary artifact under review (current v0.2) | v0.2 / 2026-12-29 | `7a9146e86d3b9b91b0488c99013c925ca7813b516827dfe60353567875dcfcde` | <yes/no + note> |
| Prior v0.1 independent review report | `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Prior-round findings R-01–R-02/R-03–R-04 and verdict `APPROVED WITH MINOR FINDINGS`; historical record, must remain unchanged | 2026-12-29 | `ba70011c018957757320468e1f89732c0049b3c7e0dd70db02515bb70f0be2d6` | <yes/no + note> |
| Prior v0.1 frozen review package | `docs/drafts/PD-F07-002_FAMILY07_REVIEW_PACKAGE.md` | Prior-round frozen manifest/scope/context; historical record, must remain unchanged | 2026-12-29 | `5b65c3c3b9199ad30fc686b28d2e8f5eb95a82b12ff11018dc89e9c6d14433dc` | <yes/no + note> |
| `PD-F07-001` execution/QA report | `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim for v0.1; historical record, not proof of correctness; must remain unchanged | 2026-12-29 | `644a07354f847e539d045b3764fea128511d71104ec1d6bc6351a39c625aa816` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules, linked-entity definitions, provenance and `MET` catalog; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Authoritative evidence/validation governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure/boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for template/observational context; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Family 03 final document v0.2 | `docs/catalog/03-ionosphere.md` | Reference for ionospheric observation/model context; must be unchanged | v0.2 / 2026-12-28 | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | <yes/no + note> |
| Family 04 final document v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | Reference for transient/object observation context; must be unchanged | v0.1 / 2026-12-28 | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | <yes/no + note> |
| Family 05 final document v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | Reference for ephemeris/space-path context; must be unchanged | v0.1 / 2026-12-28 | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | <yes/no + note> |
| Family 06 final document v0.2 (metadata-updated) | `docs/catalog/06-effects-impairments-and-metrics.md` | Reference for MET/field-strength/category-5/status boundary context; must be unchanged | v0.2 / 2026-12-29 | `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Historical v0.1 baseline note:** the frozen v0.1 draft bytes (`3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4`) were replaced in place by the authorized v0.2 editorial correction and are not retained as a separate file. The reviewer can verify the claimed v0.2 changes against prior findings R-01–R-02, the v0.2 revision metadata and current invariants against Catalog/SEF, but cannot perform a byte-level v0.1↔v0.2 diff. Record this limitation honestly.

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 07 v0.2 correctly applies the authorized editorial corrections R-01–R-02 from the prior `PD-F07-002` review report, preserves all v0.1 Catalog/SEF/template invariants, updates version/review metadata honestly, and introduces no unintended or unsupported changes, so the Product Owner can decide on acceptance.
- **In scope (required checks):**
  1. **Integrity manifest:** recompute SHA-256 for all 16 §4 artifacts; verify current v0.2 equals `7a9146e86d3b9b91b0488c99013c925ca7813b516827dfe60353567875dcfcde`; verify prior v0.1 package/report/execution report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06 and template/handoff references match frozen declares; record inability to byte-diff overwritten v0.1 draft as a limitation.
  2. **Prior finding R-01 closure:** category-5 seed rows no longer carry `(category 5)` in the theme column; all five (`OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT`, `OBS-QSO-LOG`) state Catalog §7.2 classifies the report type as category 5 while this draft assigns no stored provenance category and creates no record; §3.5 text uses Catalog §7.2 type-classification/`OBS`/`SIG` membership wording plus no-record statement rather than “remain category-5 records”; §4.1, F07-G-12 and Appendix A remain consistent that no stored category is assigned to a record/seed; no new record/value/provenance assignment introduced.
  3. **Prior finding R-02 closure:** §3.3 `ITU-P.531-16` parenthetical uses Catalog §12 applicability limits (`satellite network planning; not all effects equal at all frequencies; scintillation short-term limits`) rather than `public-scope limits`; binding §10 row still matches Catalog §12; no source role/status/scope change.
  4. **R-03/R-04 disposition:** version/review metadata in v0.2 records v0.1 review report/verdict and v0.2 editorial revision honestly; v0.2 not independently re-reviewed and not accepted; R-03 metadata synchronized; R-04 informational retained with `OBS-FIELD-STRENGTH` only in the MET-boundary row (not an extra seed, 16/17/12 seed counts unchanged); findings applied/disposition consistent across front matter, §11.1–§11.2, Appendix A/footer and README/backlog.
  5. **Invariants preserved:** **0** Family 07 §10.2 physical/domain `CON-*` entries/headings; **16/16** `SIG-*` seeds, **17/17** `OBS-*` seed examples and **12/12** `MET-*` metric seeds quoted from Catalog §10.3; **8/8** `CAP-*` question IDs; **5** provenance categories; **0** concrete `MOD-*`/`EVD-*` IDs or instance records; **27** §10 context rows matching Catalog §12 metadata; **15** gaps F07-G-01–F07-G-15 open; **0** instance records/MET values/claims/capability cells/new source keys/roles/statuses; Markdown/tables/relative links valid; no Catalog/SEF/Product Brief/Family 01–06 changes.
  6. **SEF v0.2/status boundaries and QA claims:** references to `VERIFY-*`/`EV-0`–`EV-4`/`CLAIM-*`/EVD workflow/comparison/validation metrics remain accurate and non-inferential; no invented validation/confidence/performance values; author execution report claims treated as claims, not proof; no self-acceptance.
  7. **Markdown/tables/links/report completeness:** verify headings/tables/relative links; report findings with severity/location/evidence/recommendation; state verification limits; use exactly one verdict and non-acceptance statement.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NOAA/WMO/agency/journal full-text/PDF/URL/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 07 draft, prior v0.1 package/report, execution report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06, backlog, README, governance file or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F07-001`/`PD-F07-002` or any document on the Product Owner's behalf; do not overwrite the prior v0.1 report.
- **Recommended checks (read-only):** `sha256sum` on §4 artifacts; structural/QA script or direct enumeration for 0 CON headings, 16/17/12 seed coverage, 8 CAP IDs, 5 provenance categories, 0 MOD/EVD concrete records, 27-row §10 table, 15 gaps F07-G-01–F07-G-15; targeted grep/read for R-01/R-02 locations and residuals; compare names/roles/statuses/source/scope text against Catalog §10.2/§10.3/§12; Markdown table/link check; verify version/review metadata and README/backlog consistency. Author QA/reports are claims to verify, not proof.
- **Recommendation requested:** State whether Family 07 v0.2 editorial revision is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits; note whether R-01/R-02 are closed and whether invariants remain intact.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; this frozen package; out-of-package authoritative references consulted in place. Prior review report, prior package and v0.1 execution report are historical/author claims to verify but not edit.
- **Source verification limits:** No primary ITU-R/NOAA/WMO/agency/journal full texts, PDFs, URLs or annexes are included; the draft states metadata/register-only source verification. Reviewers may verify consistency against Catalog §12 register metadata/scope text and SEF v0.2 wording; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations and SEF verification-scope honesty apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. The v0.1 draft bytes were overwritten by authorized v0.2; no byte-level v0.1↔v0.2 diff is possible from repository files alone; v0.1 hash remains a historical record in the prior package/report/backlog. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-29 before reviewer execution. Family 07 v0.2, prior v0.1 review package/report and v0.1 execution report are untracked/new deliverables at freeze; README/backlog are modified working-tree records and out-of-package references that must not be edited by the reviewer; Family 06 acceptance is committed/pushed (`19c69d6`).

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F07-002`
(follow-up independent review of the Family 07 v0.2 editorial revision,
docs/catalog/07-observations-models-and-evidence.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package:
docs/drafts/PD-F07-002_FAMILY07_V0_2_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F07-002_FAMILY07_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file; do not overwrite the prior v0.1 report)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
follow-up documentation/editorial-closure review, not an exhaustive
primary-source scientific validation; no ITU-R/NOAA/WMO/journal PDFs, URLs or
annexes are included. Record verification limits honestly; do not claim checks
not performed. Note that v0.1 draft bytes were replaced by the authorized v0.2
revision; verify current v0.2 against prior findings and invariants and record
that byte-level v0.1↔v0.2 diff is not possible.

Instructions:
1. Read the frozen package, the current Family 07 v0.2 draft, the prior v0.1
   report/package, the v0.1 execution/QA report, and the authoritative
   Catalog/Product Brief/Scientific Evidence Framework/Family 01–06/template
   artifacts listed in §4.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 0 §10.2 physical/domain `CON-*` entries (no concept
   headings); 16 `SIG-*` seed identifiers, 17 `OBS-*` seed examples and
   12 `MET-*` metric seed examples from Catalog §10.3; 8 `CAP-*` assessment
   question IDs; 5 provenance categories; 0 concrete `MOD-*`/`EVD-*` IDs or
   instance records; 27-row §10 context source table matching Catalog §12
   metadata; 15 gaps F07-G-01–F07-G-15. Record any verification limitation.
4. Verify closure of prior findings R-01–R-02 and disposition of R-03/R-04 in
   the current v0.2: category-5 seed rows have no per-seed stored category
   assignment and use Catalog §7.2 type-classification/OBS-SIG wording;
   ITU-P.531-16 parenthetical matches Catalog §12 applicability limits;
   version/review metadata; OBS-FIELD-STRENGTH MET-boundary mention retained
   without becoming an extra seed; 16/17/12 seed counts and all invariants
   preserved. Review against Catalog §4/§7/§8/§9/§10.2/§10.3/§12/§13.3 and
   Scientific Evidence Framework v0.2 and the approved template/conventions;
   check SEF non-inference/source metadata/`VERIFY-METADATA-ONLY` limits, no
   invented records/values/claims/capability cells, Markdown/tables/links,
   version/review metadata and README/backlog consistency. Treat author QA and
   prior review reports as claims, not proof.
5. Do not modify any reviewed artifact, prior v0.1 report/package, execution
   report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06,
   backlog, README, governance file or other deliverable. Do not implement
   corrections. Do not commit or push. Do not overwrite the prior report.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings R-01/R-02 as closed/partially closed/not
   resolved and R-03/R-04 informationally with evidence; no other prior Family 07
   findings exist. Family 01–06/SEF lessons are quality context only.
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8; do not overwrite
    docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings R-01–R-02/R-03–R-04 with evidence; verification limits (including inability to byte-diff overwritten v0.1 baseline); exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Prior Family 07 v0.1 review `PD-F07-002` report (`ba70011c018957757320468e1f89732c0049b3c7e0dd70db02515bb70f0be2d6`) verdict `APPROVED WITH MINOR FINDINGS`: R-01 Minor (category-5 seed-table orientation labels vs no stored assignment; line 139 “category-5 OBS/SIG records”), R-02 Minor (`ITU-P.531-16` parenthetical “public-scope limits” vs Catalog §12 applicability limits), R-03/R-04 informational (freeze-time review status wording; `OBS-FIELD-STRENGTH` MET-boundary mention not extra seed); no Critical/Major.
- Product Owner instruction “autorizo correccion editorial” 2026-12-29 authorized v0.2 editorial correction: `docs/catalog/07-observations-models-and-evidence.md` v0.2 applies R-01/R-02, synchronizes R-03 review/report metadata, retains R-04 informational, and changes no §10.2 concepts/records/values/claims/capability cells/source keys/statuses; reviewed v0.1 baseline SHA-256 `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4`; v0.2 SHA-256 `7a9146e86d3b9b91b0488c99013c925ca7813b516827dfe60353567875dcfcde`; v0.2 not independently re-reviewed.
- Product Owner instruction “autorizo revision independiente, ¿me das el prompt?” 2026-12-29 authorized this follow-up independent review of v0.2; package prepared 2026-12-29; reviewer session/report pending. `PD-F07-001`/`PD-F07-002` remain `REVIEW`, not accepted; acceptance of Family 07 v0.2 and `PD-F07-002` is pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
