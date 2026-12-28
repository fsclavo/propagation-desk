# PD-EVID-003 — Frozen Independent Review Package (Scientific Evidence Framework)

> **Task:** `PD-EVID-003` — Independent review and Product Owner acceptance of Scientific Evidence Framework  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-EVID-002` drafting and `PD-EVID-003` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “adelante” (2026-12-28) authorizing progress on `PD-EVID-003` package preparation.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-EVID-003`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-EVID-003` / independent review of `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1 and its execution/QA report.
- **Review type:** Independent governance/documentation review of the proposed Scientific Evidence Framework against Product Brief, Catalog authority boundaries, README scope, approved `PD-EVID-001` outline and evidence honesty; findings by severity, limitations and recommendation.
- **Authorization:** Product Owner instruction “adelante” (2026-12-28) following the recommendation to proceed with `PD-EVID-003` package preparation and independent review; reviewer session/report not yet executed at freeze.
- **Review report path:** `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; scientific validation of any concept/model; a primary-source literature/PDF audit; authorization to modify framework/Catalog/Product Brief/Family docs/backlog; authorization to approve the proposed vocabularies/decisions (those require Product Owner decision).

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-EVID-002` framework drafting and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Family document, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Scientific Evidence Framework draft | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Primary artifact under review | v0.1 / 2026-12-28 | `175b5c58bbb02ba59487e80d0d0d736e445d89777c14366a89c07b2cf5286e4b` | <yes/no + note> |
| `PD-EVID-002` execution/QA report | `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `630f3dbaffb28f2e0058859948d16bf731314f667cff78ad3c8f865a16e684b7` | <yes/no + note> |
| `PD-EVID-001` approved outline | `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` | Approved scope/outline baseline | 2026-12-28 | `ffaf26cda95de1111249ca9d135bcc6cd28a0a1442b6b4ae3bf942a9c9a939a6` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/entities/status/source governance; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Pilot reference; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Pilot reference; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that the framework draft fulfills the approved `PD-EVID-001` outline and README/Product Brief scope, respects Catalog/Product Brief authority boundaries, marks proposed policies honestly, contains no invented validation results/rules/thresholds/confidence, and is internally consistent and usable for future evidence/validation governance.
- **In scope (required checks):**
  1. **Authority/boundary discipline:** framework does not redefine Catalog taxonomy/`CON-*`/`CAP-*`/`MET-*`/`EVIDENCE-*`/`IMPL-*`/`INTEGRATION-*`/`RUNTIME-*`/source register/provenance classes; does not override Product Brief; boundaries with Family docs/Family 07/Provider Integration/Technical Discovery/future Functional Spec/Architecture are explicit; no duplication conflicts.
  2. **Scope completeness vs `PD-EVID-001` outline/README/Product Brief:** evidence vocabulary; validation scope; method/data quality rules; uncertainty/confidence semantics; comparison criteria; scientific review/citation policy; detailed validation procedures; evidence levels; validation metric definitions distinct from Catalog `MET`; review workflow; claim-approval rules; complex/moving/multi-segment/time-dependent path scope; five provenance classes/category-5 caveats; six facets/non-equivalence; provenance/reproducibility/presentation.
  3. **Proposed policies/vocabularies:** `VERIFY-*`, `EV-0`–`EV-4`, `CLAIM-*`, validation metric register approach and review cadence are explicitly marked **[Proposed]**/open for Product Owner approval and are not presented as already approved; check for internal contradictions or ambiguous status semantics; check that proposed `CLAIM-*` statuses do not collide with Catalog status vocabularies or grant reviewer/agent approval authority.
  4. **Evidence honesty/no invention:** no fabricated validation results, numeric confidence/thresholds/accuracy claims, source claims or new scientific sources; no `EVD`/`MOD`/`SIG`/`OBS`/`MET` instance records created; validation vs verification vs capability/knowledge statuses kept distinct; no universal validation badge.
  5. **Workflow/governance consistency:** independent review (OpenCode-default per AGENTS/§D.6; external optional by Product Owner request), reviewer independence, separation from author QA, Product Owner-only approval of claims/framework, review/revalidation/retraction/supersession traceability, source-governance coordination with Catalog.
  6. **Safety against misuse:** claim scope dimensions/no implicit generalization; service-model vs amateur suitability caution; category-5/operational report limits; missing evidence not zero/none/good; provider/model disagreement not averaged; no aggregation into universal score.
  7. **Traceability/QA:** EVID-G-01–EVID-G-13 mapping in Appendix A matches sections; execution report QA claims match actual draft; Manifest hashes match; no unauthorized modifications to Catalog/Product Brief/Family 01/02 or other files.
  8. **Markdown/links/tables/readability:** headings/tables/lists/code ticks/local links valid; no broken references/contradictory statements; terminology consistent with Catalog/Product Brief.
- **Out of scope / must not do:**
  - Do not perform primary-source scientific validation or claim external literature/PDF verification (no external sources were retrieved for this draft; metadata/reference only).
  - Do not decide/approve proposed vocabularies or framework on behalf of Product Owner; do not modify any artifact, backlog, README or governance file; do not implement corrections; do not commit/push.
  - Do not accept `PD-EVID-002`/`PD-EVID-003` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural checks (sections 1–14 + appendices, EVID-G-01–13 mapping, prohibited-status/duplication searches); cross-check Product Brief §4.4/§8/§15 and Catalog §4.4/§8/§9/§13.2/§13.3; author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether framework draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, plus any conditions/recommended decisions on proposed vocabularies.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-EVID-002` report is an author claim.
- **Source/verification limits:** No external scientific sources/PDFs/ITU-R texts were retrieved or verified for this task; framework is proposed governance, not validation results. Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run checks must be recorded.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-28 before reviewer execution.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-EVID-003`
(independent review of `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
governance/documentation review, not primary-source scientific validation;
no external ITU/WMO/PDF/literature sources are included or were verified.
Record verification limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural/traceability checks using
   read-only means where available; record any verification limitation.
4. Review framework §§1–14/appendix against Product Brief, Catalog authority
   boundaries, README scope and approved PD-EVID-001 outline: completeness,
   non-duplication/non-redefinition, [Proposed] marking, no invented
   results/thresholds/confidence, status separation, workflow/independence,
   evidence honesty, Markdown/links/tables and QA claims in the execution
   report. Treat author QA as claims, not proof.
5. Do not modify the framework, Catalog, Product Brief, Family documents,
   backlog, README, governance or other deliverables. Do not implement
   corrections. Do not commit or push. Do not approve proposed vocabularies
   or accept anything on the Product Owner's behalf.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence/governance limitations and legitimate open questions.
7. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
8. State explicitly that the report is not Product Owner acceptance and that
   the reviewer cannot accept tasks/documents or approve proposed policies.
9. Write the complete report only to the authorized output path above,
   following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (checks/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Scientific Evidence Framework review; family pilot lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner (including whether proposed vocabularies need conditions/decisions); explicit non-acceptance statement.

## 9. Prior findings and decision context

- No prior Scientific Evidence Framework review findings; `PD-EVID-002` draft is new. Family 01/02 pilot lessons (source-verification limits, acceptance/editorial separation) are quality context, not findings.
- Product Owner approved `PD-EVID-001` outline and accepted task; authorized `PD-EVID-002` drafting; draft v0.1 is in `REVIEW`; Product Owner instruction “adelante” (2026-12-28) authorized progress on `PD-EVID-003` package preparation/independent review.
- `PD-EVID-002` remains `REVIEW`; framework acceptance and all proposed vocabularies/decisions remain pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
