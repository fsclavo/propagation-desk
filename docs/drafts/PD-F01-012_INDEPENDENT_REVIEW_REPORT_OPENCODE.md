# PD-F01-012 — Independent Review Report (OpenCode)

> **Task / review ID:** `PD-F01-012` — integrity and traceability review of the Family 01 acceptance and pilot template handoff deliverable.  
> **Report date:** 2026-12-28.  
> **Reviewer:** OpenCode `propagation-reviewer` agent; model **Grok 4.7** (provider `opencode-go`, model ID `grok-4.7`).  
> **Reviewer session:** `ses_d42024569ffd0o62mwEgc8hV8l`.  
> **Author / authoring session:** OpenCode authoring agent for `PD-F01-012`, as identified in the frozen package; environment model DeepSeek V4.1 Flash 1214 (`opencode-go`); authoring session identifier not stored in project files.  
> **Model-difference statement:** A different model from the author was used (reviewer Grok 4.7; author DeepSeek V4.1 Flash 1214).  
> **Frozen package:** `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md`.  
> **Verdict:** `APPROVED WITH MINOR FINDINGS`.

**Independence declaration:** I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.

This review is an integrity and traceability review only. It is not a new scientific review of Family 01, not a reopening of the recorded Family 01 v0.4 acceptance, and not Product Owner acceptance of `PD-F01-012` or of any document.

## 1. Artifacts and hashes checked

Recomputed on 2026-12-28 with `sha256sum` (working-tree files) and `git show 802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md | sha256sum` (v0.3 baseline). All package §4 hashes **match**.

| Artifact | Path / object | Declared SHA-256 | Recomputed | Result |
| --- | --- | --- | --- | --- |
| Acceptance/template handoff record | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | same | Match |
| Family 01 v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | same | Match |
| Family 01 v0.3 baseline | git object `802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` | same | Match |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | same | Match |
| Product Brief | `docs/PRODUCT_BRIEF.md` | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | same | Match |
| `PD-F01-011` review report | `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | same | Match |
| `PD-F01-013` remediation register | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` | `fcc33b5171b10a758c8fc03c60693ae1fc5e81a57a9834f7519db18ffe0c567a` | same | Match |
| `PD-F01-013` remediation QA report | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` | `3934d5cbf232b4d0342a8c295b121949c1c7bf656500a496f0a7c24f54bbf28f` | same | Match |
| `PD-F01-013` ChatGPT review | `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` | `924f73e98515dcfe479102b3b56d7b1fc3853eb02892cce99314df54762b6d7e` | same | Match |
| `PD-F01-010` author QA report | `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` | `b45d11f8181627bac7952cc8feca9127e6b4f23e4ce1dccbce610b579d813bcc` | same | Match |

The frozen package's own digest cannot be embedded in the package. Recomputed externally during this review: `74bdd1282a6c3c853f3bd7f85a0eb86bf1b2bba836d182593b497e71e9381005` for `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md`. This is a recorded external digest, not a manifest mismatch.

Handoff §4 and backlog references to the v0.3 baseline hash `d7f5dfee…` and the v0.4 hash `475d60e8…` match the recomputed values (`docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` line 49; `docs/PROJECT_BACKLOG.md` lines 93, 365, 762 and 800).

## 2. Scope and verification performed

Repository state at review: `git rev-parse HEAD` = `ef3edf1935d3acbfca90abdd76b40b4e8472024a` (`ef3edf1`, “docs: prepare frozen PD-F01-012 independent review package”). `git status --short` was empty. Family 01, Catalog, Product Brief and the historical reports listed in package §4 are unchanged between `0bc3acb` and `HEAD` (`git diff --stat 0bc3acb HEAD` on those paths produced no output). Later commits `cccceeb` and `ef3edf1` changed governance/index files and added the frozen package; they did not change Family 01 v0.4.

Commands and inspections actually performed (read-only):

- `sha256sum` on the package §4 files and the package file.
- `git show 802ab29:docs/catalog/01-fundamentals-terrestrial-and-built-environment.md | sha256sum`.
- `git diff --stat 802ab29 0bc3acb` and `git diff --name-status 802ab29 0bc3acb`.
- `git diff 802ab29 0bc3acb -- docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (full diff read, including the truncated shell capture).
- `git diff --name-status 802ab29 HEAD` and `git diff --name-only 0bc3acb HEAD`.
- `git ls-files docs/catalog docs/drafts/PD-F01-014*` — only the Family 01 catalog file; no `PD-F01-014` path.
- Direct reads of the handoff record, Family 01 index/entries/source tables/gap register/§11/Appendix A, Catalog §10.2 Family 01 rows and §12 source rows, README Family 01/planned-document sections, and backlog `PD-F01-012` / §B.4 / §D.6 / §K passages.
- Literal searches for the retired phrases “B9 states no propagation mechanism”, “Full-text remediation verification record” and “full-text check confirms” in Family 01: **no matches**.

### 2.1 R-01 and R-02

**R-01 applied.** Family 01 line 788 now reads: “B9 does not specify a propagation mechanism; G-01 remains open for evidence beyond the definition.” The role string `direct: ITU-P.310-11 (B9)` is unchanged. §4.3 line 927 now reads “B9 does not specify a mechanism.” The definition (line 775) and education note already used the non-affirmative wording and were not altered by the v0.3→v0.4 diff. The retired phrase is absent.

**R-02 applied.** §5.1 heading (line 986) is “Targeted source-clause verification record (PD-F01-013)”. G-13 (line 1108) begins “Targeted review of P.531-16 Annex §6…” and still says the gap remains open. §10 source note (line 1176) uses “Targeted source-clause remediation notes”. The retired heading and “full-text check confirms” are absent. The §10 note still correctly says that P.684-8 “full text gives” method-selection conditions; that is a retained factual clause statement, not the retired verification-record label.

### 2.2 v0.3→v0.4 correspondence

`git diff --name-status 802ab29 0bc3acb` shows only:

- `M docs/PROJECT_BACKLOG.md`
- `M docs/README.md`
- `M docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`
- `A docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md`

That matches handoff §2. Catalog and Product Brief were not in the execution diff and their current hashes match the frozen manifest.

The Family 01 diff consists of:

- status/front-matter, date, source-task and basis updates recording v0.4 acceptance and prior task dispositions;
- one §1.2 wording change, “this draft” → “this document”, in the open-decisions bullet (gaps still stated open);
- identical per-entry review-metadata updates on all 30 entries;
- the R-01 source-reference sentence and §4.3 alignment;
- §5 verification-limitation label updated to “v0.3 remediation; unchanged in v0.4” without changing the limitation text;
- §5.1 rename, G-13 wording, and §10 note prefix (R-02);
- §11.1 v0.4 row, §11.2 status table, closing paragraph, Appendix A result rows, and footer.

No definition, preferred name, role, knowledge status, source/role string, capability cell, or gap-open/closed state changed. The only source-reference line that changed preserved `direct: ITU-P.310-11 (B9)` and changed the editorial mechanism sentence required by R-01.

### 2.3 Concepts, roles, sources and capability states

- **30 primary entries, exactly once.** §2 index rows 1–30 and 30 `#### \`CON-*\`` headings / anchors. IDs, preferred names, roles and knowledge statuses in the §2 index match Catalog §10.2 lines 482–511, including `CON-NEAR-GROUND-PROPAGATION` remaining `Research-pending; \`research_pending\` (site-dependent; direct source required)`. Catalog row order differs (site shielding / obstacle gain vs sea-surface grouping); that is pre-existing family grouping, not a v0.4 identity change.
- **Source/role strings.** All 30 “Source references and role labels” backtick strings match the Catalog §10.2 role column. The v0.4 diff did not alter any role string.
- **26 unique source keys.** Family 01 §5 table lines 955–980 list exactly these keys: `ITU-P.310-11`, `ITU-P.341-7`, `ITU-P.525-5`, `ITU-P.526-16`, `ITU-P.368-10`, `ITU-P.684-8`, `ITU-P.527-6`, `ITU-P.832-4`, `ITU-P.1058-2`, `ITU-P.1511-3`, `ITU-P.833-10`, `ITU-P.2040-4`, `ITU-P.2109-2`, `ITU-P.2108-2`, `ITU-P.1238-13`, `ITU-P.1546-6`, `ITU-P.1812-8`, `ITU-P.528-5`, `ITU-P.452-18`, `ITU-P.834-9`, `ITU-P.676-13`, `ITU-P.530-19`, `ITU-P.617-6`, `ITU-P.372-18`, `ITU-P.531-16`, `ITU-P.2146-0`. Each appears as a Catalog §12 row (confirmed at Catalog lines 717–739 and 748, 755–757, 764, 777, 783). No extra Family 01 key was introduced.
- **240 capability states.** §6 matrix lines 1011–1040 are 30 concept rows; each displayed row contains eight `EVIDENCE-NOT-ASSESSED` cells (240). Each of the 30 per-entry capability lines also declares all eight `CAP-*` cells `EVIDENCE-NOT-ASSESSED`. No cell was upgraded. Those lines still say “draft date 2026-12-23”, which is consistent with no capability reassessment in v0.4.

### 2.4 Gaps and coherence

G-01–G-13 are all present in Family 01 §8.1 (lines 1096–1108). Each remains an open gap. None is marked closed. G-13’s disposition column still says it remains open until separate Catalog governance.

Coherence of the required statements:

- Family 01 v0.4 is recorded as the Product Owner-accepted final Family Document: handoff §1; Family 01 front matter line 3 and §11.2; README lines 16–17, 75 and 138; backlog lines 20, 45, 93 and 354–365.
- `PD-F01-012` remains `REVIEW`: handoff lines 6 and 20; README line 102; backlog task header line 354 and summary table line 731. It is not marked `ACCEPTED`.
- Administrative acceptance is still pending this independent review and an explicit Product Owner decision: backlog §D.6 lines 182–184 and task lines 359–364. README line 103 and backlog lines 184, 762 and 800 say the review had not yet been executed. That was accurate for the frozen package and for `HEAD` before this report. Those sentences will be stale once this report exists; updating them is a Product Owner-authorized bookkeeping step, not a defect of the frozen deliverable.
- Families 02–07 are planned and not created: README lines 20, 116 and 136–154; backlog line 20; `git ls-files` shows no other `docs/catalog/` family file. No `PD-F01-014` file exists.

### 2.5 Out-of-scope modifications

No Catalog, Product Brief, or historical-report byte change was found relative to the frozen hashes. No Family 01 change exists outside the v0.4 editorial diff described above. Task status of `PD-F01-012` in the execution commit moved `READY` → `IN_PROGRESS` → `REVIEW`, which is the transition recorded in backlog §B.4. Subsequent governance commits did not change that status. This review did not modify any reviewed artifact.

## 3. Findings

| ID | Severity | Location | Description | Evidence | Recommendation |
| --- | --- | --- | --- | --- | --- |
| IR-01 | Minor | `docs/PROJECT_BACKLOG.md` §K, line 798 | The `PD-F01-013` planning-QA bullet still says the editorial observations were “not executed”. That wording is now misleading. R-01 and R-02 were applied in Family 01 v0.4 under `PD-F01-012`. | Line 798: “Non-blocking editorial observations, not executed: R-01 … and R-02 …”. The next bullet, line 800, correctly says “R-01/R-02 applied in v0.4”. Family 01 lines 788, 927, 986, 1108 and 1176 confirm application. The task definition (lines 356 and 365) is also correct. | Do not block acceptance. On the next authorized backlog edit, qualify line 798 as “not executed in `PD-F01-013`” or point to the v0.4 application, so §K does not contradict line 800. |
| IR-02 | Minor | Family 01 Appendix A heading, line 1202 | The appendix title still says “Coverage and QA verification for this draft” after the document status was changed to a final accepted Family Document. | Heading at line 1202. Front matter line 3, §11.1 line 1187, §11.2 and the footer at line 1219 correctly say final v0.4 accepted by the Product Owner. Many other “this draft” phrases are preserved scientific-limitation wording from v0.3 and were not status claims; they were not changed by the authorized diff and are not treated as defects. | Optional editorial retitle on a later authorized version increment. Not required before Product Owner consideration of `PD-F01-012`, and not a reason to reopen Family 01 scientific acceptance. |

No Critical or Major findings.

### Informational notes (not findings requiring correction)

- **IN-01.** Catalog §10.2 line 478 and Catalog §13.3 still describe the Family 01 path as planned. The Catalog hash matches the freeze and was required to remain unchanged. Updating that register wording is a separate governance item, related in kind to open G-13, not an unauthorized omission of `PD-F01-012`.
- **IN-02.** G-01’s action cell (Family 01 line 1096) still frames a decision “before finalization/new independent review”. That sentence was not changed in the v0.3→v0.4 diff. The gap itself remains open, which is the required state. It is a preserved pre-finalization action phrase, not a silent closure.
- **IN-03.** Per-entry review metadata says “editorial cleanup R-01/R-02 applied in v0.4” on all 30 entries. R-01/R-02 changed specific sections, not every entry’s scientific text. The metadata records document-level editorial cleanup under `PD-F01-012`, which the handoff §2 authorized. This is imprecise if read as “each entry’s science was edited”, but it is not a content defect.
- **IN-04.** v0.2 baseline bytes remain unavailable, as the package states. v0.3 at `802ab29` was the required baseline and was re-hashed successfully.

## 4. Disposition of prior findings

| Prior item | Disposition | Evidence |
| --- | --- | --- |
| R-01 (obstacle-gain source-reference wording) | **Resolved** in v0.4 | Family 01 line 788 matches the recommended sentence. §4.3 line 927 aligned. Retired phrase absent. Role string unchanged. Not re-adjudicated as science. |
| R-02 (§5.1 heading and G-13 / exhaustive-verification phrasing) | **Resolved** in v0.4 | Heading line 986; G-13 line 1108; §10 note line 1176. Retired heading and “full-text check confirms” absent. G-13 remains open. |
| F-01–F-11 | **Not re-adjudicated** | Historical `PD-F01-011` / `PD-F01-013` records. This review confirmed only that v0.4 did not reopen or rewrite their scientific corrections. |
| F-12 status record | **Not re-adjudicated; v0.4 status record is coherent** | §11.2 distinguishes `PD-F01-011` audit acceptance from the unchanged v0.2 verdict `REQUIRES CORRECTIONS`, records `PD-F01-013` accepted, and keeps `PD-F01-012` in `REVIEW`. |
| F-13 missing equations | **Not applicable / not reopened** | No formulas or numerical reference values were added in the v0.4 diff. G-01 remains open. |
| F-14 reviewer-identity process exception | **Not re-adjudicated** | Family 01 §11.2 and backlog record the Product Owner’s 2026-12-28 ratification. This review does not reopen that process decision. |
| Recorded Family 01 v0.4 acceptance | **Not reopened** | Verified as recorded and integrity-preserving. This report does not accept or withdraw it. |

## 5. Verification limits

- ITU-R PDFs and scientific clause evidence were **not** re-reviewed. Hash matches prove file integrity, not scientific validity.
- v0.2 bytes remain unavailable; that limitation is historical and was not treated as a `PD-F01-012` defect.
- Capability-cell confirmation was by direct inspection of the 30 matrix rows and 30 per-entry lines, not by a separate counting script. The reviewer agent shell allowlist does not include general scripting; the row/cell inspection above was performed on the file text.
- Author QA statements in the handoff were treated as claims and checked against the diff, hashes and Catalog rows. They were not accepted as proof.
- README and backlog sentences that say this review “has not yet been executed” were true at freeze and at `HEAD` before this report. They are not evidence that the review failed.
- No external sources were consulted.

## 6. Verdict and recommendation

**Verdict: `APPROVED WITH MINOR FINDINGS`.**

The `PD-F01-012` deliverable and the authorized v0.3→v0.4 editorial changes are complete, hash-consistent and limited to the recorded acceptance/handoff scope. R-01 and R-02 are applied. The 30 concepts, identifiers, roles, source/role strings, 26 source keys and 240 `EVIDENCE-NOT-ASSESSED` capability states are preserved. G-01–G-13 remain open. Catalog, Product Brief and the listed historical reports are unchanged. No blocking integrity or traceability defect was found.

**Recommendation to the Product Owner:** The task deliverable may be considered for administrative acceptance. IR-01 and IR-02 are non-blocking editorial/bookkeeping observations. They do not require reopening Family 01 v0.4 or withholding acceptance unless the Product Owner prefers a separate authorized cleanup of backlog §K line 798 and the Appendix A heading. Accepting `PD-F01-012`, if the Product Owner so decides, would still not be scientific validation, capability assessment, or closure of G-01–G-13. Downstream family tasks remain `BACKLOG` until separately authorized.

## 7. Explicit non-acceptance statement

This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.
