# PD-F07-002 — Frozen Independent Review Package (Family 07)

> **Task:** `PD-F07-002` — Independent review of Family 07 document  
> **Review package status:** Frozen 2026-12-29; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F07-001` drafting and `PD-F07-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “adelante, autorizado y pasame el prompt” (2026-12-29), authorizing preparation of the frozen package and self-contained prompt for independent review in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F07-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F07-002` / independent review of Family 07 draft v0.1 (`docs/catalog/07-observations-models-and-evidence.md`) and its execution/QA record.
- **Review type:** Independent technical/documentation review of Family 07 draft against Catalog authority, Scientific Evidence Framework v0.2 boundaries, linked-entity/seed coverage, provenance and operational-history accuracy, source traceability and status/non-inference honesty, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “adelante, autorizado y pasame el prompt” (2026-12-29) authorizing preparation of the frozen package/prompt for manual independent review in a separate OpenCode session; reviewer session/report not yet executed at package freeze.
- **Review report path:** `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF/URL audit unless explicitly evidenced; authorization to modify Family 07 draft/Catalog/Product Brief/Scientific Evidence Framework/Family 01–06/backlog/README or commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F07-001` (Family 07 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-29** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 07 draft | `docs/catalog/07-observations-models-and-evidence.md` | Primary artifact under review | v0.1 / 2026-12-29 | `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4` | <yes/no + note> |
| `PD-F07-001` execution/QA report | `docs/drafts/PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-29 | `644a07354f847e539d045b3764fea128511d71104ec1d6bc6351a39c625aa816` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules, linked entity definitions, provenance, capability IDs and `MET` catalog; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Authoritative evidence/validation governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure and baseline boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for template/observational context; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Family 03 final document v0.2 | `docs/catalog/03-ionosphere.md` | Reference for ionospheric observation/model context; must be unchanged | v0.2 / 2026-12-28 | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | <yes/no + note> |
| Family 04 final document v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | Reference for transient/object observation context; must be unchanged | v0.1 / 2026-12-28 | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | <yes/no + note> |
| Family 05 final document v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | Reference for oracle/ephemeris/space-path context; must be unchanged | v0.1 / 2026-12-28 | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | <yes/no + note> |
| Family 06 final document v0.2 (metadata-updated) | `docs/catalog/06-effects-impairments-and-metrics.md` | Reference for MET/field-strength/category-5/status boundary context; must be unchanged | v0.2 / 2026-12-29 | `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 07 draft v0.1 covers the Catalog §13.3/§4/§7/§8/§9/§10.3/§12 linked-entity/evidence organization without inventing §10.2 concepts, instance records, validation claims or capability assessments; preserves Catalog and Scientific Evidence Framework v0.2 boundaries; handles seed coverage, provenance/lineage, category-5 reports, GOES/L1 history, model/source scope and status non-inference honestly; identify defects by severity with a recommendation.
- **In scope (required checks):**
  1. **Catalog boundary and coverage:** Catalog §10.2 assigns **0 physical/domain concepts** to Family 07; verify no `#### CON-*` concept entries, no invented Family 07 concept count and no claim of a new §10.2 family. Verify catalog §10.3 coverage: all **16 `SIG-*` seed identifiers**, **17 `OBS-*` seed examples** and **12 `MET-*` metric seed examples** quoted exactly, with no missing/extra seed IDs; **8 `CAP-*`** assessment-question IDs present as questions not entity namespaces; **0 concrete `MOD-*`/`EVD-*` IDs** or instance records created.
  2. **Seed/record honesty:** seed identifiers are consistently treated as illustrative Catalog §10.3 identifiers, not registered records; no definitions, units, calibration/quality values, formal concept links, record IDs or validation status are invented for seeds; all `MOD-*`/`EVD-*` boundaries are requirements/governance only and no records/claims are created.
  3. **Provenance and observation lineage:** all **five** Catalog §7.1 provenance categories represented accurately; categories assigned per value/record, not concept; category-5 operational reports (WSPR/RBN/PSK Reporter/operator-RST/QSO log) are not calibrated measurements, require caveats, absence of spots/reports never implies absence of propagation, and category-5 may not be sole validation basis (SEF §14.1 item 5); ionogram raw measurement vs processed visualization distinction, processing-chain fields and category 2 (foF2/foEs/h′F/M(3000)F2) vs category 3 (MUF(3000)F2) preserved; no raw data/values created.
  4. **GOES vs L1/operational history and bias:** GOES X-ray/proton are geostationary near-Earth products, not ionospheric absorption/L1/IMF; D-RAP is a separate model using GOES input; L1 solar-wind/IMF current arrangement is SOLAR-1 primary, ACE backup until IMAP I-ALiRT has 24/7 coverage, DSCOVR real-time ingest/processing stopped June 2026 with historical archive distinct; `NOAA-SOLAR-WIND-CHANGES` notice date/role preserved; observation network coverage/bias/quality cautions present; no live-feed/runtime/provider claim.
  5. **MOD/EVD/MET/CAP boundaries:** `MOD` required fields match Catalog §4.1/§4.3 + SEF §7.1 (version/date/status, method type, inputs/outputs, scope, assumptions/limitations, service vs amateur suitability, source key/linked entities, change/revalidation, geometry not RF validation); no MOD records/version approval/model ranking/validation claim; EVD/claim fields and governance match Catalog §4.1/§4.4 + SEF v0.2 (§2.2/§3/§5/§10), including `VERIFY-*`/`EV-0`–`EV-4`/`CLAIM-*` vocabularies referenced but not applied, no claim/EVD record or Product Owner approval, no EV→EVIDENCE mapping; `MET` definitions/boundaries match Catalog §4.2/Family 06 boundaries, 12 seed metrics grouped, no values/formulas/thresholds or metric definitions changed, field strength outside `MET`; `CAP-*` are assessment questions; no capability cells created or existing Family 01–06 cells changed.
  6. **SEF v0.2 coordination and non-inference:** evidence classes (prediction/observation/detection/comparison/explanation/validation) distinct; verification scope, evidence levels, claim statuses, uncertainty/confidence/quality/freshness/coverage, comparison outcomes and validation metrics vs `MET` referenced without redefining; no status inference between Catalog knowledge status, `EVIDENCE-*`, `EV-*`, `CLAIM-*`, `VERIFY-*`, `IMPL-*`, `INTEGRATION-*`, `RUNTIME-*`; Product Owner sole claim approver; no validation/confidence/performance values or thresholds invented.
  7. **Source/citation traceability:** no new source keys/roles/statuses; §10 context table has 27 rows matching Catalog §12 title/version/status/supports/limits/URL metadata; `VERIFY-METADATA-ONLY` only; no primary text/PDF/URL verification claimed; source version/revalidation limits and governance references distinguished from Catalog source keys; no source-row/role assignment invented because Family 07 has no §10.2 concept rows.
  8. **Gaps/scope/change boundaries:** F07-G-01–F07-G-15 present/open with no silent closures; no new instance records/MET values/validation claims/capability assessments/source keys/roles/statuses; no Catalog/Product Brief/SEF/Family 01–06 modification; no provider/implementation/stack/architecture/MVP/product requirement claims; README/backlog status accurately `REVIEW`/`IN_PROGRESS` not acceptance.
  9. **Markdown/structure/QA claims:** headings/tables/relative links valid; counts consistent (0 §10.2 concepts, 16 SIG, 17 OBS, 12 MET, 8 CAP, 5 provenance categories, 0 MOD/EVD concrete IDs, 27 context source keys, 15 gaps); §10 metadata table valid; verify QA/traceability claims and declared hashes in `PD-F07-001_FAMILY07_DRAFT_EXECUTION_REPORT.md` against actual draft/Catalog/SEF; no self-acceptance.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NOAA/WMO/agency/journal full-text/PDF/URL/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 07 draft, `PD-F07-001` report, Catalog, Product Brief, Scientific Evidence Framework, Family 01–06, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F07-001`/`PD-F07-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (0 CON headings; 16/17/12 seeds; 8 CAP IDs; 5 provenance categories; 0 MOD/EVD concrete records; 27 source-table rows; 15 gaps F07-G-01–F07-G-15); compare seed IDs against Catalog §10.3; compare §10 rows against Catalog §12 metadata; verify no `SIG`/`OBS`/`MOD`/`EVD`/`MET` records/values/claims/capability cells created; check relative links/tables; verify QA claims. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 07 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F07-001` report is treated as an author claim. Family 07 has no physical/domain concept entries or instance records; verification is documentation/traceability, not scientific validation of propagation models.
- **Source verification limits:** No primary ITU-R/NOAA/WMO/agency/journal full texts, PDFs, URLs or annexes are included; the draft explicitly states metadata/register-only source verification. Reviewers may verify consistency against Catalog §12 register metadata and SEF v0.2 wording; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations and SEF verification-scope honesty apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-29 before reviewer execution. Family 06 acceptance is committed/pushed (`19c69d6`); Family 07 draft v0.1 and execution report are untracked/new deliverables at freeze; README/backlog are modified working-tree records; README/backlog are out-of-package references and must not be edited by the reviewer.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F07-002`
(independent review of the Family 07 draft v0.1,
docs/catalog/07-observations-models-and-evidence.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F07-002_FAMILY07_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F07-002_FAMILY07_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
documentation/traceability review, not an exhaustive primary-source scientific
validation; no ITU-R/NOAA/WMO/journal PDFs, URLs or annexes are included.
Record verification limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 0 §10.2 physical/domain `CON-*` entries (no concept
   headings); 16 `SIG-*` seed identifiers, 17 `OBS-*` seed examples and
   12 `MET-*` metric seed examples from Catalog §10.3; 8 `CAP-*` assessment
   question IDs; 5 provenance categories; 0 concrete `MOD-*`/`EVD-*` IDs or
   instance records; 27-row §10 context source table matching Catalog §12
   metadata; 15 gaps F07-G-01–F07-G-15. Record any verification limitation.
4. Review Family 07 against Catalog §4/§7/§8/§9/§10.2/§10.3/§12/§13.3 and
   Scientific Evidence Framework v0.2 and the approved template/conventions:
   seed/record honesty; five provenance categories; category-5 report caveats;
   ionogram raw-vs-visualization processing lineage and category 2 vs 3;
   GOES vs L1/SOLAR-1/ACE/IMAP/DSCOVR operational/historical status; network
   bias/coverage; MOD/EVD/MET/CAP boundaries; SEF v0.2 claim/verification/
   evidence-level/status non-inference; source metadata and `VERIFY-METADATA-
   ONLY` limits; no invented records/values/claims/capability cells; Markdown/
   tables/links; QA claims and declared hashes in the execution report. Treat
   author QA as claims, not proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Scientific
   Evidence Framework, Family 01–06, backlog, README, governance file or other
   deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings if any (no prior Family 07 review
   findings exist; Family 01–06/SEF lessons are quality context only).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 07 review; Family 01–06/SEF lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Family 07 is a new draft; there are no prior Family 07 review findings. Family 01–06 review lessons and accepted Scientific Evidence Framework v0.2 non-inference/evidence-honesty rules are quality context, not findings against this draft.
- Product Owner instruction “adelante” 2026-12-29 advanced to Family 07 document development (`PD-F07-001`) after Family 06 acceptance/commit/push; execution created `docs/catalog/07-observations-models-and-evidence.md` draft v0.1 (SHA-256 `3490ea71fd574343b98e3af8f65d92f444742238811365aeb2a08b18956626a4`) and execution/QA report (`644a07354f847e539d045b3764fea128511d71104ec1d6bc6351a39c625aa816`); `PD-F07-001` is `REVIEW`, not accepted.
- Product Owner instruction “adelante, autorizado y pasame el prompt” 2026-12-29 authorized preparation of the frozen package/prompt for `PD-F07-002`; reviewer execution/report pending.
- `PD-F07-002` is `IN_PROGRESS`; acceptance of Family 07 v0.1 and `PD-F07-002` is pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
