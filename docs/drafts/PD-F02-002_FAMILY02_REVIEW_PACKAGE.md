# PD-F02-002 — Frozen Independent Review Package (Family 02)

> **Task:** `PD-F02-002` — Independent review of Family 02 document  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F02-001`/`PD-F02-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner authorization “2) autorizado” (2026-12-28).  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F02-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F02-002` / independent review of the Family 02 draft v0.1 and its QA record.
- **Review type:** Independent technical/documentation review of Family 02 draft against Catalog authority, template, source traceability and governance, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner authorization “2) autorizado” (2026-12-28) for preparation of this frozen package and independent review execution; reviewer session/report not yet executed at package freeze.
- **Review report path:** `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit unless explicitly evidenced; authorization to modify Family 02 draft/Catalog/backlog or commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F02-001` (Family 02 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 02 draft | `docs/catalog/02-troposphere-and-atmosphere.md` | Primary artifact under review | v0.1 / 2026-12-28 | `400e4181659e21f822241735d701357e75531fe639c4fcfa230ebb42c0756109` | <yes/no + note> |
| `PD-F02-001` execution/QA report | `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `61d60ee5f8c470a2088b11602e5144315f47534dc151ebf408583b5824a0d61d` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status rules; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure/boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that the Family 02 draft v0.1 covers all 24 canonical Family 02 concepts within Catalog scope/template/source/status rules, with honest limitations, traceable evidence and valid Markdown, and identify defects or unsupported claims by severity.
- **In scope (required checks):**
  1. **Coverage and authority:** all 24 Family 02 canonical `CON-*` IDs from Catalog §10.2 appear exactly once as primary entries; preferred names, roles, knowledge statuses and source/role strings match Catalog §10.2 (including `CON-ATMOSPHERIC-TURBULENCE` Research-pending/`research_pending` and `CON-SOLID-PRECIPITATION` Provisional/`research_pending`); no taxonomy/ID/definition/source-register change.
  2. **Source resolution and traceability:** 20 unique canonical Family 02 source keys resolve in Catalog §12; no new/unregistered key; §10 reference table and source-scope statements are consistent with Catalog metadata; no invented citations/ranges/validation.
  3. **Template compliance:** every entry has all 17 required label groups (Catalog identity; roles/boundaries; typed relationships; definition/physical explanation; four-way applicability with 4 explicit items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; separate implementation/provider/runtime fields).
  4. **Capability and status separation:** 24×8=192 capability cells are `EVIDENCE-NOT-ASSESSED`; no capability/validation inference; `pending`/`research_pending`/`EVIDENCE-NOT-ASSESSED` kept distinct; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records created.
  5. **Boundaries and disambiguation:** verify Catalog §2.3 boundaries are respected: `CON-ATMOSPHERE` vs ionosphere; `CON-ATMOSPHERIC-REFRACTION` vs ducts/sub/super-refraction; `CON-TROPOSPHERIC-RADIO-DUCT` (medium) vs `CON-TROPOSPHERIC-DUCTED` (mode/forecast-limited); `CON-TRANS-HORIZON-PROPAGATION` umbrella excludes ducting; `CON-TROPOSCATTER` realized by scattering/specializes trans-horizon; layer reflection realized by reflection; `CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER`/`CON-HYDROMETEOR-SCATTERING` vs `CON-RAIN-ATTENUATION` (contrasts, both can occur); `CON-TROPOSPHERIC-SCINTILLATION` vs ionospheric scintillation; rain-scatter vs attenuation; `CON-SOLID-PRECIPITATION` provisional/research-pending; no invented typed relationships beyond Catalog.
  6. **Applicability/model scope honesty:** four-way separation present; model ranges labeled model/service scope, not physical frequency/elevation boundaries; amateur allocations/regional applicability explicitly not verified; service-model suitability not equated with amateur validation; no fabricated accuracy/confidence/validation claims.
  7. **Open limitations/gaps:** F02-G-01–F02-G-14 present/open with no silent closures; source verification limitation (metadata-only in `PD-F02-001`, no primary text verification) clearly stated; provisional/research-pending gaps preserved; no invented closure of `CON-ATMOSPHERIC-TURBULENCE` or `CON-SOLID-PRECIPITATION`.
  8. **Markdown/structure/links:** index/anchors/entry headings/table columns/internal links valid; §2 coverage counts consistent with 24 entries and groups 7 + 5 + 5 + 7; source table/key counts consistent; no malformed tables or stale status contradictions.
  9. **Execution report/QA claims:** verify the QA claims in `PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md` against the actual draft/Catalog; note any unsupported claim or discrepancy (including hashes).
  10. **Scope of changes:** confirm no modifications to Catalog/Product Brief/Family 01/historical reports relative to frozen hashes; no out-of-scope task acceptance or self-acceptance; Family 02 remains draft/review, not accepted.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary-source/PDF verification (none are included; metadata-only limitation applies). If you consult any external source, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 02 draft, `PD-F02-001` report, Catalog, Product Brief, Family 01, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F02-001`/`PD-F02-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (24 primary entries, 20 unique keys, 192 capability cells, 24 anchors/index rows, 14 gaps F02-G-01–F02-G-14); compare names/roles/statuses/source strings and Catalog §10.2/§12; Markdown table/link checks. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 02 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F02-001` report is treated as an author claim.
- **Source verification limits:** No primary ITU-R/WMO/BABIN full texts or PDFs are included; the draft explicitly states metadata/register-only source verification (`PD-F02-001`). Reviewers may verify consistency against Catalog §12 register metadata and source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.7/2.3.8 limitations apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package was prepared 2026-12-28 before reviewer execution.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F02-002`
(independent review of the Family 02 draft v0.1).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and the report structure in
docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a documentation/traceability
review, not an exhaustive primary-source scientific validation; no ITU/WMO/BABIN
PDFs are included. Record verification limits honestly; do not claim checks not
performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available (24 entries, 20 unique source keys, 192 capability cells,
   24 anchors/index, 14 gaps); record any verification limitation.
4. Review all 24 Family 02 entries against Catalog §10.2/§12 and the
   template/conventions: IDs, names, roles, statuses, source strings, four-way
   applicability, boundaries/relationships, pending/provisional preservation,
   gaps F02-G-01–F02-G-14, Markdown/tables/links, and QA claims in the
   execution report. Treat author QA as claims, not proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Family 01,
   backlog, README, governance file or other deliverable. Do not implement
   corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
8. State explicitly that the report is not Product Owner acceptance and that
   the reviewer cannot accept tasks or documents.
9. Write the complete report only to the authorized output path above, following
   docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 02 review; note if any); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement.

## 9. Prior findings and decision context

- Family 02 is a new draft; there are no prior Family 02 review findings. Family 01 pilot lessons (R-01/R-02 verification-scope wording, IR-01/IR-02 minor observations, source-verification limits) are quality context, not findings against this draft.
- Product Owner accepted Family 01 and handoff `PD-F01-012`; authorized Family 02 development (`PD-F02-001`, executed/submitted `REVIEW`) and evidence discovery (`PD-EVID-001`, outline approved/accepted); authorized preparation of this package and independent review `PD-F02-002` (“2) autorizado”).
- `PD-F02-001` remains `REVIEW`; Product Owner acceptance of Family 02 is pending this independent review and an explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
