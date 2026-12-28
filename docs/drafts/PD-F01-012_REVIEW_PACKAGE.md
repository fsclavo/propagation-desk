# PD-F01-012 — Frozen Independent Review Package (OpenCode internal review)

> **Task:** `PD-F01-012` — Product Owner Family 01 acceptance and pilot template handoff  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent for `PD-F01-012` review preparation (not the reviewer), under Product Owner authorization “2) Autorizado”.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F01-012`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F01-012` / internal independent review of the acceptance and template handoff deliverable.
- **Review type:** Integrity and traceability review of the `PD-F01-012` deliverable and authorized v0.3→v0.4 editorial changes. It is **not** a new scientific review or new acceptance of Family 01.
- **Authorization:** Product Owner authorization of `PD-F01-012` (2026-12-28) and authorization “2) Autorizado” for preparing this frozen package. The review itself has not been executed and requires a second OpenCode session.
- **Review report path:** `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; scientific validation; authorization to remediate, commit or push; reopening of `PD-F01-011`/`PD-F01-013` historical reviews; a new acceptance of Family 01 v0.4.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F01-012` execution and acceptance/handoff record; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package itself is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, backlog, governance document or other project file; the reviewer may create/update only `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| `PD-F01-012` acceptance/template handoff record | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Primary deliverable under review | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Document subject to integrity/traceability verification (not new scientific acceptance) | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 01 v0.3 baseline | Git object `802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (path `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`) | Baseline for v0.3→v0.4 correspondence | v0.3 / commit `802ab29` | `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` (verify via `git show 802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md \| sha256sum`) | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product document; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| `PD-F01-011` independent review report | `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` | Historical review record; must be unchanged | 2026-12-23 | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | <yes/no + note> |
| `PD-F01-013` remediation register | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` | Traceability origin for F-01–F-14 and remediation; unchanged | 2026-12-23 | `fcc33b5171b10a758c8fc03c60693ae1fc5e81a57a9834f7519db18ffe0c567a` | <yes/no + note> |
| `PD-F01-013` remediation QA report | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` | Historical QA evidence; unchanged | 2026-12-23 | `3934d5cbf232b4d0342a8c295b121949c1c7bf656500a496f0a7c24f54bbf28f` | <yes/no + note> |
| `PD-F01-013` independent review (ChatGPT) | `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` | Historical review origin of R-01/R-02; unchanged | 2026-12-28 | `924f73e98515dcfe479102b3b56d7b1fc3853eb02892cce99314df54762b6d7e` | <yes/no + note> |
| `PD-F01-010` author QA report | `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` | Historical author-QA baseline; unchanged | 2026-12-23 | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/INDEPENDENT_REVIEW_TEMPLATE.md`, `.opencode/agents/propagation-reviewer.md`.

**Historical note:** baseline v0.2 was overwritten in place during the earlier remediation cycle; its historical hash (`88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7`) cannot be recomputed from available bytes. This is a known historical limitation, not a defect of `PD-F01-012`; v0.3 is available at commit `802ab29` and is the baseline for the v0.4 editorial diff.

## 5. Scope and acceptance criteria

- **Objective:** Verify that the `PD-F01-012` deliverable and the v0.3→v0.4 editorial changes are complete, authorized, integrity-preserving and coherent across the acceptance record, README and backlog, without reopening Family 01 scientific acceptance or re-evaluating its science.
- **In scope (required checks):**
  1. **R-01 and R-02 application:** Verify R-01 is applied to `CON-OBSTACLE-GAIN` source-reference wording (“B9 does not specify a propagation mechanism” / no remaining “B9 states no propagation mechanism”) and the §4.3 consistency wording; verify R-02 renamed §5.1 to “Targeted source-clause verification record (PD-F01-013)” and aligned G-13 and the §10 note to targeted clause review (no remaining “Full-text remediation verification record” or “full-text check confirms”).
  2. **Family 01 v0.4 integrity:** Recompute SHA-256 of `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` and match `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f`; confirm the recorded Family 01 acceptance is not reopened and no new scientific acceptance is implied.
  3. **Baseline correspondence and authorized changes:** Compare v0.4 against v0.3 at commit `802ab29` (`git show 802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md | sha256sum` and `git diff 802ab29 0bc3acb -- docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` or equivalent). Confirm changes are limited to R-01/R-02 and the status/front-matter, per-entry review metadata, §5.1/G-13/§10 wording, §11 version/review record, Appendix A and footer/heading updates recorded in `PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` §2 and Family 01 §11.1; no unauthorized content, definition, role, status, source or capability changes.
  4. **30 canonical concepts, identifiers and roles:** Confirm all 30 Family 01 primary `CON-*` entries are present exactly once; names, roles, knowledge statuses and source/role strings match `docs/PROPAGATION_CATALOG.md` §10.2 (including `CON-NEAR-GROUND-PROPAGATION` remaining `Research-pending`/`research_pending`).
  5. **Source keys and capability states:** Confirm the 26 unique canonical Family 01 source keys resolve in Catalog §12 and are unchanged; confirm all 30 concepts × 8 `CAP-*` cells (240 states) remain `EVIDENCE-NOT-ASSESSED`.
  6. **Open gaps G-01–G-13:** Confirm all G-01–G-13 remain open in Family 01 §8.1 unless a documented Product Owner decision states otherwise (none should be silently closed).
  7. **Acceptance record, README and backlog coherence:** Confirm `PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`, `docs/README.md` and `docs/PROJECT_BACKLOG.md` consistently state: Family 01 v0.4 is accepted as final; `PD-F01-012` remains `REVIEW`; administrative acceptance of `PD-F01-012` awaits this independent internal review and explicit Product Owner decision; Families 02–07 are planned/not created.
  8. **Hashes and manifests:** Verify the hashes in §4 and confirm handoff/backlog/README hash references are consistent; record any tooling limitation.
  9. **Absence of out-of-scope modifications:** Confirm Propagation Catalog and Product Brief hashes matching §4; historical reports listed in §4 are unchanged; no Family 01/Catalog/Product Brief modifications exist outside the authorized v0.4 editorial scope; no `PD-F01-014` was created; no task statuses changed except descriptive updates recorded in §B.4.
- **Out of scope / must not do:**
  - Do not exhaustively re-evaluate the science of Family 01 or re-review the ITU-R evidence; this is not a scientific review.
  - Do not reopen or re-adjudicate `PD-F01-011`, `PD-F01-013` or the recorded Family 01 v0.4 acceptance.
  - Do not modify Family 01 v0.3/v0.4, Catalog, Product Brief, historical reports, backlog, README, governance documents or any other deliverable.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F01-012` or Family 01 in the Product Owner's name.
- **Recommended commands/evidence (read-only):** `sha256sum` on listed files; `git show`/`git diff`/`git status` restricted commands; structural counts (30 primary entries, 26 source keys, 240 capability cells, 13 open gaps); cross-check Catalog §10.2/§12 and Family 01 §5.1/§8/§11/Appendix A. Author QA/report claims are evidence to verify, not proof.
- **Recommendation requested:** State whether the `PD-F01-012` deliverable is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package and `docs/PROJECT_BACKLOG.md` / `docs/README.md` as current repository authorities.
- **Historical traceability sources:** `PD-F01-010` author QA, `PD-F01-011` review, `PD-F01-013` remediation register/QA and ChatGPT independent review report (all unchanged; see §4).
- **Source access and verification limits:** No external PDFs/ITU-R sources are required or included for this integrity/traceability review; if the reviewer consults any source, record it and its limits. Hashes verify file integrity only, not scientific validity. The v0.2 baseline bytes are unavailable as noted in §4. Verification depends on available read-only shell/hash/git tooling; unavailable checks must be stated rather than fabricated. The package's own digest is reported externally and cannot be embedded here.
- **Repository state limitation:** This package was prepared after the governance-update commit `cccceeb` and before execution of the review; the reviewer should record any working-tree differences discovered. The frozen artifact hashes in §4 are authoritative for this review.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F01-012`.
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F01-012_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and §8 expectations. This review is an integrity and
traceability review only; do not re-evaluate Family 01 science, do not reopen
its recorded v0.4 acceptance, and do not treat this activity as a new
acceptance of Family 01.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and the required structural checks using read-only
   means where available; state any verification limitation honestly.
4. Verify R-01/R-02 application, Family 01 v0.4 hash, correspondence with the
   v0.3 baseline at commit 802ab29, preservation of 30 concepts/IDs/roles,
   26 source keys and 240 capability states, G-01–G-13 open, coherence across
   the acceptance record/README/backlog, hashes/manifests, and absence of
   out-of-scope modifications.
5. Do not modify any reviewed artifact, backlog, README, governance file or
   other deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions. Disposition
   R-01/R-02 and prior findings if applicable.
7. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
8. State explicitly that the report is not Product Owner acceptance and that
   the reviewer cannot accept tasks or documents.
9. Write the complete report only to the authorized output path above, following
   the report structure in docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of R-01/R-02 and any prior findings; verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; and explicit non-acceptance statement.

## 9. Prior findings and decision context

- `PD-F01-013` independent review (ChatGPT, 2026-12-28) verdict `APPROVED WITH MINOR FINDINGS` with non-blocking editorial observations **R-01** and **R-02**; both are to be verified as applied in v0.4 under `PD-F01-012`.
- `PD-F01-011` (v0.2 review) verdict `REQUIRES CORRECTIONS` and `PD-F01-013` remediation acceptance remain historical records; F-14 reviewer-identity process exception was recorded by the Product Owner 2026-12-28. Do not re-adjudicate them.
- Product Owner accepted final Family 01 Document v0.4 on 2026-12-28 under `PD-F01-012`; `PD-F01-012` itself remains `REVIEW` pending this independent internal review and explicit Product Owner acceptance decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md` and backlog §D.6; no external ChatGPT review is required for `PD-F01-012`.
