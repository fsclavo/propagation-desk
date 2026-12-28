# PD-F03-002 — Frozen Follow-up Independent Review Package (Family 03 v0.2 editorial revision)

> **Task:** `PD-F03-002` — Independent review of Family 03 document (follow-up review of v0.2 editorial revision)  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F03-001` drafting, `PD-F03-002` prior review coordination and v0.2 editorial correction; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “hacemos el review en otra sesion? me das el prompt?” (2026-12-28), authorizing a follow-up independent review of Family 03 v0.2 in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F03-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F03-002` / follow-up independent review of Family 03 draft v0.2 editorial revision (`docs/catalog/03-ionosphere.md`), verifying closure of prior findings R-01–R-05 and preservation of invariants from Family 03 v0.1.
- **Review type:** Follow-up independent documentation/editorial-closure review: verify declared v0.2 edits, source/status/template invariants, integrity hashes and absence of unintended changes; severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “hacemos el review en otra sesion? me das el prompt?” (2026-12-28), following the Product Owner's option “2” authorization for the editorial v0.2 correction of `PD-F03-002` findings R-01–R-05. Package prepared; reviewer session/report not yet executed at freeze.
- **Review report path:** `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit; authorization to modify the Family 03 draft, prior v0.1 package/report, execution/QA report, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance files or to commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F03-001`, `PD-F03-002` package preparation and the v0.2 editorial correction; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, prior v0.1 package/report, execution report, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- The prior v0.1 review report/package are historical frozen records for the v0.1 review; this package does not authorize rewriting them. This follow-up review must not be treated as a self-review or acceptance.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 03 draft v0.2 editorial revision | `docs/catalog/03-ionosphere.md` | Primary artifact under review (current v0.2) | v0.2 / 2026-12-28 | `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699` | <yes/no + note> |
| Prior v0.1 independent review report | `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Prior-round findings R-01–R-05/R-06–R-10 and verdict `APPROVED WITH MINOR FINDINGS`; historical record, must remain unchanged | 2026-12-28 | `677ea63b26e31dbe98791b901e819e22fea3abc954c2a081ae55ce27b82e05af` | <yes/no + note> |
| Prior v0.1 frozen review package | `docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md` | Prior-round frozen manifest/scope/context; historical record, must remain unchanged | 2026-12-28 | `e821cd3026e776154b595a918a4b0f0fe9389f292e4249d2f892f4b718cdf115` | <yes/no + note> |
| `PD-F03-001` execution/QA report | `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim for v0.1; historical record, not proof of correctness; must remain unchanged | 2026-12-28 | `ead6fb186bd4f595e1c9a8998eb0316fe056eb10f8d3e7aa8a6244da617c7f37` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure/boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for template/structure/boundaries and editorial-cleanup precedent; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Accepted evidence/status non-inference governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Historical v0.1 baseline note:** the frozen v0.1 draft bytes (`5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0`) were replaced in place by the authorized v0.2 editorial correction and are not retained as a separate file. The reviewer can verify the claimed v0.2 changes against prior findings R-01–R-05, the v0.2 revision record, and current invariants against Catalog, but cannot perform a byte-level v0.1↔v0.2 diff. Record this limitation honestly.

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 03 v0.2 correctly applies the authorized editorial corrections R-01–R-05 from the prior `PD-F03-002` review report, preserves all v0.1 Catalog/status/source/template invariants, updates version/review metadata honestly, and introduces no unintended or unsupported changes, so the Product Owner can decide on acceptance.
- **In scope (required checks):**
  1. **Integrity manifest:** recompute SHA-256 for all 12 §4 artifacts; verify v0.2 equals `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699`; verify prior v0.1 package/report/execution report, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework and template match frozen declares; record inability to byte-diff against overwritten v0.1 draft as a limitation.
  2. **Prior finding R-01 closure:** §4 "Ionospheric vs atmospheric/tropospheric" bullet replaces the garbled “Power/refraction/absorption/scintillation” phrase with the intended neutral-atmosphere mechanisms (refraction/absorption/scintillation) while preserving the Catalog §2.3 boundaries and examples; no new relationship or unsupported claim introduced.
  3. **Prior finding R-02 closure:** §4 ionospheric-scatter bullet is retitled to ionospheric scatter/backscatter/equatorial HF scattering (no residual “Precipitations/scattering hierarchies” heading); body still covers `CON-IONOSPHERIC-SCATTER` umbrella, backscatter and equatorial HF scattering specialization and scope cautions.
  4. **Prior finding R-03 closure:** `CON-CHORDAL-HOP` typed-relationship line keeps `contrasts_with` / `disputed_with` only for the chordal-hop/ducting boundary; it no longer attaches `CON-LONG-DELAYED-ECHO` mechanisms to chordal hop; the LDE entry retains its own contested-mechanism `disputed_with` statement and the ducting entry retains its chordal-hop/ducting boundary statement.
  5. **Prior finding R-04 closure:** `CON-FARADAY-ROTATION` item 1 no longer contains the P.531-16 numeric service range or the unverified “lower frequencies stronger rotation” claim; item 4 carries the P.531-16 satellite-planning scope (`0.1–12 GHz or above critical to tens GHz`) explicitly labeled model/service scope, not a physical boundary; no other unsupported rotation-frequency claim or changed source/status/scope claim was introduced; item 2/3 and knowledge/limitations remain consistent.
  6. **Prior finding R-05 closure:** all 45 `Catalog identity` lines replace the old “aliases as recorded in Catalog v1.0 (where any)” boilerplate with explicit alias/abbreviation/prior-working-label statements: `CON-IONOSPHERIC-REFRACTION` notes the preferred-name parenthetical traditional alias “ionospheric reflection”; entries with other preferred-name parentheticals note no separate aliases/abbreviations beyond that parenthetical; entries without parentheticals state no aliases/abbreviations/prior working labels; no invented aliases or preferred-name changes.
  7. **Invariants preserved:** all 45 primary `CON-*` IDs from Catalog §10.2 appear exactly once; preferred names, roles, knowledge statuses and source-role strings match Catalog §10.2; 37 unique canonical source keys resolve in Catalog §12; 37 Established + 8 provisional/research-pending/scope-limited rows preserved; 45×8=360 capability cells `EVIDENCE-NOT-ASSESSED`; gaps F03-G-01–F03-G-18 remain open; 45 anchors/index rows and tables valid; §10 source table 37 rows; no new/modified scientific definitions or claims, status upgrades, source changes, capability/validation claims or linked-entity records beyond the authorized editorial edits.
  8. **Version/review metadata and cross-document consistency:** front matter (v0.2 status/date/source task/basis/limitations), per-entry `Review metadata`, §11.1 revision history (v0.1 retained + v0.2 row), §11.2 review/approval record, Appendix A and footer accurately state: v0.1 reviewed with verdict `APPROVED WITH MINOR FINDINGS`; v0.2 applies R-01–R-05 editorially; v0.2 not independently re-reviewed; Product Owner acceptance pending/not accepted. Check README/backlog in place for no claim of acceptance, no stale status contradiction and correct hashes.
  9. **Prior review report/package and execution report preserved:** confirm v0.1 prior report/package and v0.1 execution report are unchanged and that the prior verdict/findings remain historical; this follow-up review report must be independent and must not overwrite the prior report.
  10. **Markdown/tables/links/report completeness:** verify headings, tables, anchors/internal links, no malformed tables, no stale boilerplate; report findings with severity/location/evidence/recommendation; state verification limits; use exactly one verdict and non-acceptance statement.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NOAA/journal full-text/PDF/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 03 draft, prior v0.1 package/report, execution report, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F03-001`/`PD-F03-002` or any document on the Product Owner's behalf; do not overwrite the prior v0.1 report.
- **Recommended checks (read-only):** `sha256sum` on §4 artifacts; structural/QA script or direct enumeration for 45 entries, 37 source keys, 37/8 status partition, 360 capability cells, 45 anchors/links, 18 gaps, 37-row §10 table; targeted grep/read for R-01–R-05 locations and residuals; compare names/roles/statuses/source strings/scope text against Catalog §10.2/§12; Markdown table/link check; verify front matter/§11 metadata and README/backlog consistency. Author QA/report claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 03 v0.2 editorial revision is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits; note whether R-01–R-05 are closed and whether invariants remain intact.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; this frozen package; out-of-package authoritative references consulted in place. Prior review report, prior package and v0.1 execution report are historical/author claims to verify but not edit.
- **Source verification limits:** No primary ITU-R/NOAA/journal full texts, PDFs or annexes are included; the draft states metadata/register-only source verification. Reviewers may verify consistency against Catalog §12 register metadata/source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations apply (including P.531-16 public-excerpt/full-clause and Doppler attribution limits).
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. The v0.1 draft bytes were overwritten by authorized v0.2; no byte-level v0.1↔v0.2 diff is possible from repository files alone; v0.1 hash remains a historical record in the prior package/report/backlog. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-28 before reviewer execution. Family 03 draft v0.2, v0.1 review report/package and v0.1 execution report are untracked/new deliverables at freeze; their integrity is verified by §4 hashes, not commit history.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F03-002`
(follow-up independent review of the Family 03 draft v0.2 editorial revision,
docs/catalog/03-ionosphere.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package:
docs/drafts/PD-F03-002_FAMILY03_V0_2_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file; do not overwrite the prior v0.1 report)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
follow-up documentation/editorial-closure review, not an exhaustive
primary-source scientific validation; no ITU-R/NOAA/journal PDFs or annexes are
included. Record verification limits honestly; do not claim checks not
performed. Note that v0.1 draft bytes were replaced by the authorized v0.2
revision; verify current v0.2 against prior findings and invariants and record
that byte-level v0.1↔v0.2 diff is not possible.

Instructions:
1. Read the frozen package, the current Family 03 v0.2 draft, the prior v0.1
   report/package, the v0.1 execution/QA report, and the authoritative
   Catalog/Product Brief/Family 01/02/Scientific Evidence Framework/template
   artifacts listed in §4.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes of all 12 §4 artifacts with read-only tools where
   available; verify v0.2 equals eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699
   and that all other §4 artifacts match their declared hashes.
4. Verify closure of prior findings R-01–R-05 in v0.2:
   - R-01: §4 neutral-atmosphere boundary wording fixed; no garbled "Power/..."
     text; boundaries intact.
   - R-02: §4 heading retitled to ionospheric scatter/backscatter/equatorial HF
     scattering hierarchy; no "Precipitations/scattering" residual; body intact.
   - R-03: CON-CHORDAL-HOP disputed_with/contrasts_with limited to chordal-hop/
     ducting boundary; no chordal-hop↔LDE attribution; LDE and ducting entries
     retain their own correct statements.
   - R-04: CON-FARADAY-ROTATION item 1 has no P.531-16 numeric range and no
     unverified "lower frequencies stronger rotation"; item 4 carries P.531-16
     satellite-planning scope 0.1–12 GHz or above critical to tens GHz labeled
     model/service scope, not a physical boundary; no unsupported replacement.
   - R-05: all 45 Catalog identity lines have explicit alias/abbreviation/prior-
     working-label statements; CON-IONOSPHERIC-REFRACTION notes the preferred-
     name parenthetical traditional alias; no boilerplate or invented aliases.
5. Verify invariants against Catalog §10.2/§12 and the approved template:
   45/45 primary CON-* entries once each; names, roles, knowledge statuses and
   source-role strings match Catalog; 37 unique source keys resolve; 37
   Established + 8 provisional/research-pending/scope-limited rows preserved;
   45×8=360 capability cells all EVIDENCE-NOT-ASSESSED; gaps F03-G-01–F03-G-18
   remain open; 45 anchors/index links and tables valid; §10 source table has
   37 rows; no unintended scientific/status/source/capability changes. Verify
   front matter/review metadata/§11.1–§11.2/Appendix A/footer and README/backlog
   in place for accurate v0.2 status, prior v0.1 review verdict, no acceptance
   claim and no stale contradictions. Verify prior v0.1 report/package and
   execution report remain unchanged.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions. State whether
   each of R-01–R-05 is closed, partially closed or not closed.
7. Report disposition of prior findings R-01–R-05 (and note R-06–R-10 are
   informational only; no need to treat them as closure requirements).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings R-01–R-05 (and note R-06–R-10 informational); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Prior `PD-F03-002` independent review of Family 03 v0.1 (report `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`, SHA-256 `677ea63b26e31dbe98791b901e819e22fea3abc954c2a081ae55ce27b82e05af`) verdict `APPROVED WITH MINOR FINDINGS`: R-01–R-05 Minor (editorial/traceability), R-06–R-10 informational, no Critical/Major; reviewer could not recompute hashes due shell permission denied (recorded limit); author-side recomputation confirmed 10/10 frozen v0.1 manifest hashes match. The report is not Product Owner acceptance.
- Product Owner instruction “2” (2026-12-28) selected option 2: authorize editorial correction v0.2 applying R-01–R-05 before acceptance. `docs/catalog/03-ionosphere.md` was updated to v0.2 with SHA-256 `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699`; v0.2 was marked not independently re-reviewed; `PD-F03-001`/`PD-F03-002` remained `REVIEW`, not accepted.
- Product Owner instruction “hacemos el review en otra sesion? me das el prompt?” (2026-12-28) authorized preparation of this frozen follow-up review package and prompt for manual execution in a separate OpenCode session; follow-up review not yet executed.
- `PD-F03-001` remains `REVIEW`; `PD-F03-002` remains `REVIEW` pending this follow-up review and explicit Product Owner decision; no acceptance of Family 03 v0.2 or tasks is recorded.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
