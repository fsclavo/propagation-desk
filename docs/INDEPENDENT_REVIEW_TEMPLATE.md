# Propagation Desk — Independent Review Package and Prompt Template

> **Purpose:** Reusable template for a frozen independent-review package, reviewer output structure and self-contained prompt for a second OpenCode session.  
> **Status:** Existing governance template.  
> **Authority:** The operative review rules are owned by `AGENTS.md` (“Authoring, QA and independent review”). Backlog applicability, traceability and state transitions are owned by `docs/PROJECT_BACKLOG.md` §D.6. This template owns the reusable package/prompt/report layout only. It is not a review report, acceptance record or project-status tracker.  
> **Independence rule:** The reviewer must work in a session separate from the authoring session, must rely only on the frozen package and authoritative documents it references, must not modify the reviewed deliverables, must not accept tasks or documents and must not use `ACCEPTED` as a review verdict.

## 1. Reviewer verdicts (exact vocabulary)

Use only one of these verdicts in the review report:

- `APPROVED` — no blocking findings.
- `APPROVED WITH MINOR FINDINGS` — no blocking findings; minor/editorial observations recorded.
- `REQUIRES CORRECTIONS` — one or more Critical/Major findings require correction before acceptance.

Do **not** use `ACCEPTED` as a reviewer verdict. `ACCEPTED` is reserved for the administrative task/document state decided by the Product Owner.

## 2. Package sections

Copy and complete the following sections for each authorized review. Replace placeholders in angle brackets. Write the package file in `docs/drafts/` using the task's authorized file name.

```markdown
# <TASK-ID> — Frozen Independent Review Package

> **Task:** `<TASK-ID>` — <task title>  
> **Review package status:** Frozen `<YYYY-MM-DD>`; read-only for the reviewer.  
> **Authoring session/model:** <agent/session identifier and model if available>  
> **Prepared by:** <author agent/session; not the reviewer>  
> **Authority:** `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D.6 and task `<TASK-ID>`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`; <other authoritative documents>.  
> **Reviewer output path:** `<docs/drafts/..._INDEPENDENT_REVIEW_REPORT...md>` (only file the reviewer may write).

## 1. Task and review identification

- **Task ID / review ID:** `<TASK-ID>` / `<REVIEW-ID if different>`
- **Review type:** <independent technical review / integrity and traceability review / other authorized review>
- **Authorization:** <Product Owner authorization reference and date>
- **Review report path:** `<path>`
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`)
- **Review is not:** Product Owner acceptance; scientific validation unless explicitly in scope; authorization to remediate or commit.

## 2. Author and reviewer identity

- **Author / authoring session:** <agent, session identifier if available, model if available>
- **Reviewer:** <name/agent; to be filled by reviewer>
- **Reviewer model:** <provider/model; to be filled by reviewer>
- **Reviewer session:** <session identifier if available; to be filled by reviewer>
- **Model-difference statement:** <different model available? If not, record limitation explicitly>
- **Independence declaration (reviewer fills):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are frozen as of `<YYYY-MM-DD>` with the SHA-256 values recorded below.
- The reviewer must not modify any reviewed artifact, backlog, governance document or other project file; the reviewer may create/update only the authorized review report path.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; if hashing tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up task/version increment and preserved traceability.
- If OpenCode Desktop cannot coordinate a second session automatically, the Product Owner executes the self-contained prompt (§7) in a separate OpenCode session; the author agent must not self-review or self-certify.

## 4. Artifact manifest, routes, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| <primary deliverable> | `<path>` | Primary artifact under review | <vX / date> | `<64-hex>` | `<yes/no + note>` |
| <baseline> | `<path or git object>` | Baseline for change/scope comparison | <vY / date> | `<64-hex>` | `<yes/no + note>` |
| <QA report> | `<path>` | Author QA claim; not proof of correctness | <date/version> | `<64-hex>` | `<yes/no + note>` |
| <manifest / change record> | `<path>` | Manifest or traceability evidence | <date/version> | `<64-hex>` | `<yes/no + note>` |
| <other artifact> | `<path>` | <role> | <date/version> | `<64-hex>` | `<yes/no + note>` |

**Out-of-package authoritative references (consult in place, do not copy/duplicate):** `<docs/PROPAGATION_CATALOG.md>`, `<docs/PRODUCT_BRIEF.md>`, `<AGENTS.md>`, `<docs/README.md>`, `<docs/PROJECT_BACKLOG.md>`, `<other>`.

## 5. Scope and acceptance criteria

- **Objective of review:** <what the reviewer must establish>
- **In scope (checklist):**
  1. <criterion 1>
  2. <criterion 2>
  3. <criterion 3>
- **Out of scope / must not do:** <e.g. do not re-evaluate settled science; do not accept the document; do not remediate; do not modify backlog or other files; do not reopen closed historical tasks>.
- **Required checks and reproducible commands/scripts:** <commands, structural checks, ID counts, link/table checks; where relevant state expected results>.
- **Acceptance recommendation requested:** <whether the reviewer should recommend acceptance, minor findings or corrections to the Product Owner>.

## 6. Evidence, sources consulted and verification limits

- **Evidence included in package:** <paths/files or excerpts>
- **External sources / references:** <source key, citation, URL, ITU-R Recommendation/clause or document section; how accessible>
- **Source access and verification limits:** <what cannot be verified, e.g. paywalled/offline sources, unavailable baseline bytes, tool/hash limitations, unverified annexes/equations>.
- **Repository/state limitations:** <e.g. uncommitted working tree, untracked files, unresolved historical discrepancy>.
- **Rules:** Author QA reports and remediation registers are claims to verify, not proof of correctness. Do not claim verification not actually performed; distinguish scientific defects, evidence limitations, documentation inconsistencies and legitimate open questions.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** (preferably using a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside the frozen package.

```text
You are the independent reviewer for Propagation Desk task/review `<TASK-ID>`.
You are not the author. You must work only from the frozen review package and the
authoritative documents it references; do not rely on the author's conversation,
private notes or conclusions not included in the package.

Frozen review package: `<path>`
Authorized review report output path: `<path>` (you may write only this file)
Authorized task scope and acceptance criteria: see package §5.

Instructions:
1. Read the frozen review package and the artifacts listed in its manifest directly.
2. State your identity/model/session if available and provide the independence declaration.
3. Verify the SHA-256 manifest and required structural checks using read-only means where
   available; record any verification limitation honestly.
4. Verify findings against the package evidence and authoritative documents. Do not treat
   the author's QA report as proof of correctness.
5. Do not modify any reviewed deliverable, backlog, governance document or other file.
   Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational), location
   (file/section/line), evidence, and recommended action. Distinguish defects from
   evidence limitations and legitimate open questions.
7. Disposition any prior findings listed in the package.
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES CORRECTIONS.
   Never use ACCEPTED; that state belongs to the Product Owner.
9. State explicitly that this review report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete review report to the authorized output path only, following the
    report structure in docs/INDEPENDENT_REVIEW_TEMPLATE.md.
```

## 8. Review report structure (required fields)

The reviewer report must include:

1. **Header:** task/review ID; report date; reviewer identity/agent, model and session if available; author/session identity if available; independence declaration; verdict.
2. **Artifacts and hashes checked:** manifest paths, versions and recomputed SHA-256 results (match/mismatch/not available).
3. **Scope and verification performed:** checks executed, evidence examined, sources consulted, commands/results.
4. **Findings:** table or list with ID, severity (`Critical`, `Major`, `Minor`, `Informational`), location (exact file/section/line), description, evidence, recommendation. Use stable finding IDs (e.g. `R-01`, `R-02`); do not omit limitations to favor acceptance.
5. **Disposition of prior findings:** if applicable, finding-by-finding resolved/partially resolved/not resolved/not applicable with evidence.
6. **Verification limits:** what was not checked or could not be verified, and why.
7. **Verdict and recommendation:** exactly one of `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS`; recommendation to the Product Owner, without substituting for Product Owner acceptance.
8. **Explicit non-acceptance statement:** “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Template usage notes

- The author agent prepares the package; the reviewer only fills the report per §8. The package and report are distinct files; a reviewer must not edit the package.
- Where a task/definition authorizes a specific report path, that exact path governs; if the review agent permission pattern allows only review-report-named files under `docs/drafts/`, the prompt still restricts writing to the single authorized path.
- If the review finds a Critical/Major defect, do not silently reopen historical accepted records; record the finding and let the Product Owner decide on a separately authorized remediation task.
- The Product Owner records the explicit acceptance/remediation decision in `docs/PROJECT_BACKLOG.md`; only the Product Owner may mark a task `ACCEPTED`.
