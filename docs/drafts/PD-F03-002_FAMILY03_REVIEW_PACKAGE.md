# PD-F03-002 — Frozen Independent Review Package (Family 03)

> **Task:** `PD-F03-002` — Independent review of Family 03 document  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F03-001` drafting and `PD-F03-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “dame el prompt que lo hago” (2026-12-28), authorizing preparation of the frozen package/prompt for manual execution in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F03-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F03-002` / independent review of the Family 03 draft v0.1 and its execution/QA record.
- **Review type:** Independent technical/documentation review of Family 03 draft against Catalog authority, template, source traceability, boundary/uncertainty honesty and governance, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “dame el prompt que lo hago” (2026-12-28) requesting the self-contained prompt for manual execution in a separate OpenCode session; package prepared, reviewer session/report not yet executed at freeze.
- **Review report path:** `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit; authorization to modify the Family 03 draft, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance files or to commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F03-001` (Family 03 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 03 draft | `docs/catalog/03-ionosphere.md` | Primary artifact under review | v0.1 / 2026-12-28 | `5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0` | <yes/no + note> |
| `PD-F03-001` execution/QA report | `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `ead6fb186bd4f595e1c9a8998eb0316fe056eb10f8d3e7aa8a6244da617c7f37` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure/boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for template/structure/boundaries; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Accepted evidence/status non-inference governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 03 draft v0.1 covers all 45 canonical Family 03 concepts within Catalog scope/template/source/status rules, with honest limitations, traceable evidence, correct provisional/research-pending preservation, valid Markdown and no unsupported capability/validation claims; identify defects by severity and provide a recommendation to the Product Owner.
- **In scope (required checks):**
  1. **Coverage and authority:** all 45 Family 03 canonical `CON-*` IDs from Catalog §10.2 appear exactly once as primary entries; preferred names, roles, knowledge statuses and source/role strings match Catalog §10.2; verify the stated partition **37 Established** (with qualifiers) + **8 provisional/research-pending/scope-limited**, including `CON-CHORDAL-HOP`/`CON-IONOSPHERIC-DUCTING` Provisional/research-limited, `CON-ROUND-THE-WORLD-PROPAGATION` Scope-limited/research; `CON-AURORAL-SCATTER`/`CON-IONOSPHERIC-SCATTER` Research-pending; `CON-IONOSPHERIC-BACKSCATTER`/`CON-IONOSPHERIC-HORIZONTAL-GRADIENT` Provisional/research_pending; `CON-LONG-DELAYED-ECHO` Research/contested; no taxonomy/ID/definition/source-register/status change.
  2. **Source resolution and traceability:** 37 unique canonical Family 03 source keys resolve in Catalog §12; no new/unregistered key; §10 reference table has exactly 37 keys with no `NOT FOUND`/spurious tokens and matches Catalog metadata/URLs; per-entry source strings match Catalog; no invented citations, ranges or validation claims; §7 model/source scope summaries consistent with Catalog register and applicable limitations.
  3. **Template compliance:** every entry has all required label groups (Catalog identity; roles/dimensions; typed relationships; definition/physical explanation; four-way applicability with 4 explicit items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; separate implementation/provider/runtime fields); 45 entries and 45 anchors/index links present.
  4. **Capability and status separation:** 45×8=360 capability cells are `EVIDENCE-NOT-ASSESSED`; no capability/validation inference; `pending`/`research_pending`/`EVIDENCE-NOT-ASSESSED` and Catalog knowledge statuses kept distinct per accepted Scientific Evidence Framework v0.2 non-inference rules; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records created; illustrative Catalog §5 examples not treated as registered records.
  5. **Boundaries and disambiguation:** verify Catalog §2.3/§5 boundaries are respected: ionospheric vs neutral-atmosphere refraction/absorption/scintillation/ducting; ionospheric refraction (mechanism) vs skywave modes; “ionospheric reflection” alias/scope note; general ionospheric absorption vs auroral/CAP/SID effects; geomagnetic activity driver vs ionospheric storm response; chordal hop vs ionospheric ducting (including `contrasts_with`/`disputed_with`); ionospheric scatter umbrella vs backscatter/equatorial HF scattering (`specializes`); TEP vs low-latitude Es; Doppler shift vs Doppler spread; geomagnetic field vs external storm fields; P.533/P.534/P.531 model scopes; no invented typed relationships beyond Catalog §5 examples/§2.3/§10.2.
  6. **Applicability/model scope honesty:** four-way separation in all entries; model/service ranges (P.531-16 0.1–12 GHz or above critical up to tens GHz; P.533-14 monthly-median planning/ray limits; P.1147-4 150–1700 kHz/paths 50–12,000 km; P.534-6 ±60° geomagnetic latitude/up to 4000 km; P.1240-2/P.1239-4 monthly reference maps; IRI climatology; NOAA/GOES/L1 product scope; GLOTEC data-assimilative coverage limits; OVATION proxy/Kp fallback; DSCOVR historical vs current operational feeds) labeled model/service scope, not physical frequency/elevation boundaries; amateur allocations/regional applicability explicitly not verified; no service-model/amateur validation conflation; no fabricated accuracy/confidence/validation claims; P.531-16 public-excerpt/full-clause and Doppler attribution limits preserved.
  7. **Open limitations/gaps:** F03-G-01–F03-G-18 present/open with no silent closures; metadata-only source verification in `PD-F03-001` clearly stated; provisional/research-pending/scope-limited statuses preserved; P.531/P.533/P.534/Doppler/EME-related caveats handled explicitly; source-clause/ancillary verification gaps remain visible; no invented closure of research gaps.
  8. **Markdown/structure/links:** index/anchors/entry headings/table columns/internal links valid; coverage counts consistent (45 entries; 37 Established + 8 other; 37 source keys; 360 capability cells; 18 gaps; 45 anchors/index rows); §10 table has 37 rows; no malformed tables or stale status contradictions; no unsupported “accepted”/validation claims.
  9. **Execution report/QA claims:** verify the QA/traceability claims in `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` against the actual draft and Catalog; verify its declared SHA-256 hashes; note any unsupported claim or discrepancy. Treat author QA as claims, not proof.
  10. **Scope of changes:** confirm no modifications to Catalog/Product Brief/Family 01/02/Scientific Evidence Framework/historical reports relative to frozen hashes; confirm Family 03 remains draft/review, not accepted; reviewer must not self-accept or modify files.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NOAA/journal full-text/PDF/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 03 draft, `PD-F03-001` report, Catalog, Product Brief, Family 01/02, Scientific Evidence Framework, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F03-001`/`PD-F03-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (45 primary entries, 37 unique source keys, 37 Established + 8 other, 360 `EVIDENCE-NOT-ASSESSED` capability cells, 45 anchors/index links, 18 gaps F03-G-01–F03-G-18); compare names/roles/statuses/source strings/scope text against Catalog §10.2/§12; Markdown table/link checks; verify author QA claims. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 03 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F03-001` report is treated as an author claim.
- **Source verification limits:** No primary ITU-R/NOAA/journal full texts, PDFs or annexes are included; the draft explicitly states metadata/register-only source verification (`PD-F03-001`). Reviewers may verify consistency against Catalog §12 register metadata and source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations apply (including P.531-16 public excerpt/full clause limits and Doppler attribution limits).
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; the package was prepared 2026-12-28 before reviewer execution. The Family 03 draft v0.1 and execution report are untracked/new draft deliverables at freeze; their integrity is verified by §4 hashes, not by commit history.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F03-002`
(independent review of the Family 03 draft v0.1, docs/catalog/03-ionosphere.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
documentation/traceability review, not an exhaustive primary-source scientific
validation; no ITU-R/NOAA/journal PDFs or annexes are included. Record
verification limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 45 primary entries, 37 unique source keys, 37 Established +
   8 provisional/research-pending/scope-limited rows, 360 capability cells all
   EVIDENCE-NOT-ASSESSED, 45 anchors/index links, and 18 gaps F03-G-01–F03-G-18.
   Record any verification limitation.
4. Review all 45 Family 03 entries against Catalog §10.2/§12 and the approved
   template/conventions: IDs, names, roles, statuses, source strings, four-way
   applicability, typed relationships/boundaries, provisional/research-pending
   preservation, model/service-scope honesty, P.531/P.533/P.534/Doppler limits,
   gaps F03-G-01–F03-G-18, Markdown/tables/links, and the QA claims in the
   execution report. Treat author QA as claims, not proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Family 01/02,
   Scientific Evidence Framework, backlog, README, governance file or other
   deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings if any (no prior Family 03 review
   findings exist; Family 01/02/SEF lessons are quality context only).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 03 review; Family 01/02/SEF lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Family 03 is a new draft; there are no prior Family 03 review findings. Family 01/02 review lessons and accepted Scientific Evidence Framework v0.2 non-inference/evidence-honesty rules are quality context, not findings against this draft.
- Product Owner instructed “avanza” 2026-12-28, and `PD-F03-001` created `docs/catalog/03-ionosphere.md` draft v0.1 (SHA-256 `5e52d06a3efc58051717e37a7ac1648b8be31f0028de5c89cec8cca012e63dc0`) and its execution/QA report; `PD-F03-001` is `REVIEW`, not accepted.
- Product Owner instructed “dame el prompt que lo hago” 2026-12-28, authorizing preparation of this frozen package and self-contained prompt for manual execution in a separate OpenCode session; review not yet executed.
- `PD-F03-001` remains `REVIEW`; acceptance of Family 03 and `PD-F03-002` is pending independent review and an explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
