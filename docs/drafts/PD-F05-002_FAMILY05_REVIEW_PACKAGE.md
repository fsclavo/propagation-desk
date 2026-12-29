# PD-F05-002 — Frozen Independent Review Package (Family 05)

> **Task:** `PD-F05-002` — Independent review of Family 05 document  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F05-001` drafting and `PD-F05-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “adelante” (2026-12-28), advancing on `PD-F05-002` package preparation for independent review in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F05-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F05-002_FAMILY05_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F05-002` / independent review of Family 05 draft v0.1 (`docs/catalog/05-space-and-astronomical-paths.md`) and its execution/QA record.
- **Review type:** Independent technical/documentation review of Family 05 draft against Catalog authority, path architecture model, EME/lunar/P.2170-0 boundaries, template, source traceability and mixed-scope/pending-evidence honesty, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “adelante” (2026-12-28) advancing on `PD-F05-002` frozen package/prompt preparation for manual independent review in a separate OpenCode session; reviewer session/report not yet executed at package freeze.
- **Review report path:** `docs/drafts/PD-F05-002_FAMILY05_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit unless explicitly evidenced; authorization to modify Family 05 draft/Catalog/Product Brief/Family 01–04/Scientific Evidence Framework/backlog/README or commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F05-001` (Family 05 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Family 01/02/03/04, Scientific Evidence Framework, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F05-002_FAMILY05_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 05 draft | `docs/catalog/05-space-and-astronomical-paths.md` | Primary artifact under review | v0.1 / 2026-12-28 | `cc347885a6f3db75d9e9a48bc55b3e1dbeffa8b2c3293897d4bfc1ba66bc4d29` | <yes/no + note> |
| `PD-F05-001` execution/QA report | `docs/drafts/PD-F05-001_FAMILY05_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `8cdffb6433708700ab0bb327ff447eb1281b40fa6e33e08ee91c456cffa0a832` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules and path architecture model; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure and baseline boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for atmospheric segment effects/template; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Family 03 final document v0.2 | `docs/catalog/03-ionosphere.md` | Reference for ionospheric segment effects/template; must be unchanged | v0.2 / 2026-12-28 | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | <yes/no + note> |
| Family 04 final document v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | Reference for aircraft/passive-object boundaries and template; must be unchanged | v0.1 / 2026-12-28 | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Accepted evidence/status non-inference governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 05 draft v0.1 covers all 9 canonical Family 05 concepts within Catalog taxonomy/path-architecture/template/source/status rules, preserves EME vs lunar-surface propagation, ephemeris/geometry vs RF mechanism and P.2170-0 method-limit distinctions, honestly preserves pending/mixed-scope limitations and avoids invented space/lunar/orbital evidence; identify defects by severity with a recommendation.
- **In scope (required checks):**
  1. **Coverage and authority:** all 9 Family 05 canonical `CON-*` IDs from Catalog §10.2 appear exactly once as primary entries; preferred names, roles, knowledge statuses and source/role strings match Catalog §10.2; verify status partition **6 rows beginning `Established`** (including mixed-scope `CON-EME`: path geometry/ephemeris Established; RF lunar mechanism research_pending), **1 Provisional/future** (`CON-LUNAR-SURFACE-PROPAGATION`) and **2 Research-pending** (`CON-SATELLITE-RELAY-PATH`, `CON-LUNAR-REFLECTION-SCATTERING`); no taxonomy/ID/definition/source-register/path-class changes.
  2. **Source resolution and traceability:** **12 unique canonical Family 05 source keys** resolve in Catalog §12 (`ARRL-WEAK-SIGNAL`, `CELESTRAK-GP`, `ITU-P.1409-4`, `ITU-P.2041-1`, `ITU-P.2170-0`, `ITU-P.525-5`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.618-14`, `ITU-P.619-6`, `ITU-P.676-13`, `NASA-JPL-HORIZONS`); no new/unregistered key; §10 table has exactly 12 rows matching Catalog metadata/URLs; no scenario-table token such as `EME` misclassified as a source key; per-entry source strings match Catalog; no invented citations, ranges or validation claims.
  3. **Template compliance:** every entry has all required label groups (Catalog identity with explicit alias statement; roles/dimensions; typed relationships; definition/physical explanation; four-way applicability with 4 explicit items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; separate implementation/provider/runtime fields); 9 entries and 9 anchors/index links present.
  4. **Capability and status separation:** 9×8=72 capability cells are `EVIDENCE-NOT-ASSESSED`; no capability/validation inference; `pending`/`research_pending`/`EVIDENCE-NOT-ASSESSED` and Catalog knowledge statuses kept distinct; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records created; Catalog §10.3 seed identifiers (`SIG-EME-ECHO`, `OBS-EME-ECHO`, `SIG-ORBIT-EPHEMERIS`, `OBS-ORBIT-EPHEMERIS`, etc.) treated as illustrative only, not registered records.
  5. **Path-architecture and EME/lunar/P.2170-0 boundaries (Catalog §2.3/§5/§6):** satellite relay is `CON-PATH-ACTIVE-RELAY` specialization; direct Earth-space is `CON-PATH-DIRECT` with space endpoint; airborne/HAPS path moving geometry distinct from Family 04 passive aircraft scatter and service models not amateur validation; EME is `CON-PATH-ASTRONOMICAL-BODY` specialization with two Earth-space segments via Moon, lunar ephemeris/geometry/visibility/Doppler geometry from JPL Horizons only, RF lunar reflection/scattering/path loss NOT established by ephemeris and research-pending under `CON-LUNAR-REFLECTION-SCATTERING`; no dedicated ITU-R EME recommendation identified in the 2026-12-22 P-series review (scoped finding); P.2170-0 explicitly excludes EME; ARRL context only; lunar-surface propagation provisional/future under P.2170-0 (general 1 MHz–37 GHz; Parts A/B ILM 20–37 GHz, point-to-area/point-to-point, lossless linear isotropic matched polarization, narrowbeam/circular outside scope; Part C regolith/rock 1–37 GHz with rock density model absent; Part D unobstructed/no-reflection free-space/atmospheric; not EME) represented by `CON-PATH-DIRECT` (lunar-surface/space endpoints), not astronomical-body/EME; Moon body vs regolith vs reflection separate; orbital objects GP element-set scope distinct from Moon/aircraft; no invented typed edges beyond Catalog §5/§2.3/§10.2.
  6. **Pending/mixed-scope/evidence honesty:** `CON-SATELLITE-RELAY-PATH` direct architecture source pending; segment models only context; `CON-EME` RF mechanism research-pending separate from Established geometry/ephemeris; `CON-LUNAR-SURFACE-PROPAGATION` provisional/future; `CON-LUNAR-REFLECTION-SCATTERING` quantitative direct source pending; no invented EME scattering/Doppler/libration/polarization model, lunar regolith/rock density/electrical values, orbital covariance/accuracy values, link predictions or validation claims; CELESTRAK-GP age/accuracy/no-covariance-in-legacy-TLE limits preserved; JPL Horizons best-effort/ephemeris-time-frame/own-outputs-only scope preserved.
  7. **Model/source scope and applicability honesty:** four-way separation in all entries; numeric source/model ranges (P.618-14/P.531-16 Earth-space/satellite planning, P.531 0.1–12 GHz or above critical to tens GHz, P.619-6 100 MHz–100 GHz/0.001–50% time, P.528-5 100 MHz–30 GHz aeronautical, P.2041-1 airborne-space/surface, P.1409-4 HAPS/stratospheric above about 700 MHz, P.2170-0 general 1–37 GHz with part limits, P.525-5 free-space only, P.676-13 1–1000 GHz approximate 1–350 GHz gas attenuation) kept in model-scope items and labeled model/service scope, not physical boundaries or amateur validation; ARRL context only; no fabricated accuracy/confidence/validation claims.
  8. **Open limitations/gaps:** F05-G-01–F05-G-14 present/open with no silent closures; metadata-only source verification in `PD-F05-001` clearly stated; no full-text verification claimed; no invented closure of lunar/EME/satellite-relay/geometry/orbital gaps.
  9. **Markdown/structure/links:** index/anchors/entry headings/table columns/internal links valid; coverage counts consistent (9 entries, 6 Established-start + 1 Provisional/future + 2 Research-pending, 12 source keys, 72 capability cells, 14 gaps, 9 anchors/index rows); §10 table has 12 rows; no malformed tables or stale status contradictions; Family 05 remains draft/review/not accepted.
  10. **Execution report/QA claims and scope of changes:** verify QA/traceability claims and declared hashes in `PD-F05-001_FAMILY05_DRAFT_EXECUTION_REPORT.md` against actual draft/Catalog; confirm no modifications to Catalog/Product Brief/Family 01–04/Scientific Evidence Framework/historical reports relative to frozen hashes; no out-of-scope task acceptance or self-acceptance.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NASA/JPL/CelesTrak/ARRL full-text/PDF/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 05 draft, `PD-F05-001` report, Catalog, Product Brief, Family 01–04, Scientific Evidence Framework, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F05-001`/`PD-F05-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (9 primary entries, 12 unique source keys, 6+1+2 status partition, 72 `EVIDENCE-NOT-ASSESSED` capability cells, 9 anchors/index links, 14 gaps F05-G-01–F05-G-14, 12-row §10 table); compare names/roles/statuses/source strings/scope text against Catalog §10.2/§12; targeted checks of Catalog §2.3/§5/§6 path/EME/P.2170-0/lunar rules; Markdown table/link checks; verify author QA claims. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 05 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F05-001` report is treated as an author claim.
- **Source verification limits:** No primary ITU-R/NASA/JPL/CelesTrak/ARRL full texts, PDFs or annexes are included; the draft explicitly states metadata/register-only source verification (`PD-F05-001`). Reviewers may verify consistency against Catalog §12 register metadata and source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-28 before reviewer execution. Family 05 draft v0.1 and execution report are untracked/new deliverables at freeze; acceptance of Family 04 is committed/pushed (`339aca8`) and its final accepted hash is included in §4.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F05-002`
(independent review of the Family 05 draft v0.1,
docs/catalog/05-space-and-astronomical-paths.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F05-002_FAMILY05_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F05-002_FAMILY05_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
documentation/traceability review, not an exhaustive primary-source scientific
validation; no ITU-R/NASA/JPL/CelesTrak/ARRL PDFs or annexes are included.
Record verification limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 9 primary entries, 12 unique source keys (not 13; ensure
   scenario token EME is not counted as a source key), 6 Established-start rows
   including mixed-scope EME + 1 Provisional/future + 2 Research-pending,
   72 capability cells all EVIDENCE-NOT-ASSESSED, 9 anchors/index links,
   14 gaps F05-G-01–F05-G-14, and §10 source table with 12 rows. Record any
   verification limitation.
4. Review all 9 Family 05 entries against Catalog §10.2/§12 and Catalog
   §2.3/§5/§6 path-architecture/EME/lunar/P.2170-0 rules and the approved
   template/conventions: IDs, names, roles, statuses, source strings, four-way
   applicability, typed relationships/boundaries, pending/mixed-scope honesty
   (EME geometry/ephemeris vs RF mechanism, lunar-surface provisional/future,
   lunar reflection/scattering research-pending, satellite-relay architecture
   source pending, orbital GP element-set limits), P.2170-0 part limits and
   not-EME scope, P.618/P.531/P.619/P.528/P.2041/P.1409/P.525/P.676 model limits,
   CELESTRAK-GP/JPL Horizons provenance/scope limits, Markdown/tables/links,
   and the QA claims in the execution report. Treat author QA as claims, not
   proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Family 01–04,
   Scientific Evidence Framework, backlog, README, governance file or other
   deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings if any (no prior Family 05 review
   findings exist; Family 01–04/SEF lessons are quality context only).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 05 review; Family 01–04/SEF lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Family 05 is a new draft; there are no prior Family 05 review findings. Family 01–04 review lessons and accepted Scientific Evidence Framework v0.2 non-inference/evidence-honesty rules are quality context, not findings against this draft.
- Product Owner instruction “commitea, pushea y avanza con family 05” 2026-12-28 committed/pushed Family 04 acceptance (`339aca8`) and advanced to `PD-F05-001`; execution created `docs/catalog/05-space-and-astronomical-paths.md` draft v0.1 (SHA-256 `cc347885a6f3db75d9e9a48bc55b3e1dbeffa8b2c3293897d4bfc1ba66bc4d29`) and execution/QA report; `PD-F05-001` is `REVIEW`, not accepted.
- Product Owner instruction “adelante” 2026-12-28 advanced on `PD-F05-002` package/prompt preparation for manual independent review in a separate OpenCode session; reviewer execution/report pending.
- `PD-F05-002` is `IN_PROGRESS`; acceptance of Family 05 v0.1 and `PD-F05-002` is pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
