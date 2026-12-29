# PD-PROV-003 — Frozen Independent Review Package (Provider Integration Strategy and Due-Diligence Findings Matrix)

> **Task:** `PD-PROV-003` — Provider due-diligence evaluation and independent review toward acceptance  
> **Review package status:** Frozen 2026-12-29; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-PROV-001` plan, `PD-PROV-002` strategy/QA and `PD-PROV-003` package/matrix preparation; environment model DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “1 aceptado 2 autorizad, si necesito prompt pasamelo” (2026-12-29), accepting `PD-PROV-002` and authorizing `PD-PROV-003` and a self-contained independent-review prompt.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-PROV-003`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-PROV-003` — independent review of the accepted Provider Integration Strategy v0.1 (`docs/PROVIDER_INTEGRATION.md`) and the evidence-limited due-diligence findings matrix (`docs/drafts/PD-PROV-003_PROVIDER_DUE_DILIGENCE_FINDINGS_MATRIX.md`), with recommendation to the Product Owner.
- **Review type:** Independent documentation/strategy compliance review and due-diligence evidence-status verification: verify manifest integrity, task scope/acceptance criteria, Product Brief/Catalog/SEF/`PD-PROV-001` conformance, status/attribute separation, absence of unsupported provider claims, evidence-limited matrix accuracy, and completeness of traceability/limitations. Not an external provider due-diligence audit and not Product Owner acceptance.
- **Authorization:** Product Owner instruction “1 aceptado 2 autorizad, si necesito prompt pasamelo” (2026-12-29): accepted `PD-PROV-002`/Provider Integration Strategy and authorized `PD-PROV-003`; review package and prompt prepared 2026-12-29; reviewer session not yet executed at freeze.
- **Review report path:** `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; revocation of the already-recorded `PD-PROV-002` acceptance; remediation; provider selection/support decision; legal review; scientific validation; external provider research/access testing; authorization to modify the strategy, QA report, matrix, plan, any Catalog/Product Brief/SEF/Family document, AGENTS, README/backlog or other deliverable; authorization to commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-PROV-001`–`PD-PROV-003` preparation; environment model DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, matrix, strategy, plan, QA report, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-29** with the SHA-256 values recorded below. The package itself is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, `docs/PROVIDER_INTEGRATION.md`, QA report, matrix, `PD-PROV-001` plan, Product Brief, Catalog, Scientific Evidence Framework, Family documents, `AGENTS.md`, README, backlog, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push, must not perform external provider research/access/terms/legal verification, and must not create provider dossiers or assign provider statuses.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation honestly.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- The Provider Integration Strategy v0.1 was accepted by the Product Owner on 2026-12-29 before this independent review; this review is advisory and does not itself revoke or constitute acceptance. The reviewer cannot accept tasks/documents on the Product Owner's behalf.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Provider Integration Strategy (accepted final v0.1) | `docs/PROVIDER_INTEGRATION.md` | Primary strategy under review; accepted by Product Owner 2026-12-29; reviewed draft baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502` | v0.1 / 2026-12-29 (acceptance metadata update) | `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6` | <yes/no + note> |
| `PD-PROV-002` QA/traceability report | `docs/drafts/PD-PROV-002_PROVIDER_INTEGRATION_STRATEGY_QA_REPORT.md` | Author QA/traceability claims for strategy draft; historical report (not updated on acceptance); claims to verify, not proof | 2026-12-29 | `9deda8424964d28ca480f3372ededbd91f28c4cadfb1c6590cc2da481a4b94c5` | <yes/no + note> |
| `PD-PROV-001` accepted discovery/due-diligence plan | `docs/drafts/PD-PROV-001_PROVIDER_INTEGRATION_DISCOVERY_AND_DUE_DILIGENCE_PLAN.md` | Approved scope/categories/DD-01–DD-21 checklist/PROV-G-01–PROV-G-15 and handoff baseline | accepted 2026-12-29 | `2c2b201713ce7b27bbecd0333933bb0cfdaa141ebca56c86989eab0b1e80f16d` | <yes/no + note> |
| Evidence-limited provider due-diligence findings matrix | `docs/drafts/PD-PROV-003_PROVIDER_DUE_DILIGENCE_FINDINGS_MATRIX.md` | Author due-diligence findings matrix deliverable: 0 candidate providers authorized/evaluated; evidence/limitations; no provider support claims | author prep 2026-12-29 | `307aa39c946f4e4db7626c92a9dd59f0ab32b10bb62acf779c991aa21aeae9d2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Product requirements/provider principles/constraints/open decisions/research; Draft for Product Owner Approval; must be unchanged | current baseline | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Canonical taxonomy, linked entities, status vocabularies (`INTEGRATION-*`, `RUNTIME-*`, `EVIDENCE-*`, `IMPL-*`), provenance/source governance; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Scientific Evidence Framework v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Evidence/validation governance boundary and verification-scope/uncertainty/comparison non-inference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| Family 07 final document v0.2 | `docs/catalog/07-observations-models-and-evidence.md` | Linked-entity/evidence/provenance boundary reference; must be unchanged | v0.2 / accepted 2026-12-29 | `f71d3558353fdae9094ca6026fad3307e0dee4401fd14250c324be2bc43c01a7` | <yes/no + note> |
| Agent operative rules | `AGENTS.md` | Governance/authoring/QA/independent-review and provider requirements; must be unchanged | current | `3e8bb65fe29fa0a0d39f50dac210633c4296475f345dc90a040a82baee2f0dc9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Required report format/verdict vocabulary; must be unchanged | current | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**External package digest (not in the table because a file cannot contain its own final digest):** the SHA-256 of `docs/drafts/PD-PROV-003_REVIEW_PACKAGE.md` is reported externally to the reviewer and recorded in README/backlog. Hash matching is integrity only.

**Out-of-package mutable bookkeeping consulted in place (not frozen in this manifest; do not edit):** `docs/README.md` (document existence/status/index), `docs/PROJECT_BACKLOG.md` (task status `PD-PROV-002` `ACCEPTED`, `PD-PROV-003` `IN_PROGRESS`; authorization/package records; `PD-PROV-003` acceptance/decision pending), `LICENSE` (GPL-3.0 text). Reviewer may verify consistency of these in-place records but must not modify them and must not treat their hashes as frozen.

## 5. Scope and acceptance criteria for review

- **Objective:** Independently verify that the accepted Provider Integration Strategy v0.1 and the evidence-limited due-diligence findings matrix satisfy the `PD-PROV-003` task scope, the approved `PD-PROV-001` approach, Product Brief/Catalog/SEF boundaries and the acceptance criteria; identify any defect/omission/overreach; and give the Product Owner an advisory verdict/recommendation for `PD-PROV-003` completion/acceptance consideration.
- **In scope (required checks):**
  1. **Integrity manifest:** recompute SHA-256 for all 10 §4 artifacts; verify declared hashes match; verify package digest external match where recorded in README/backlog; note any unavailable check honestly. Verify `PD-PROV-003` matrix is present and accurately states 0 candidate providers/no provider-specific evidence.
  2. **Strategy scope/acceptance coverage:** verify `docs/PROVIDER_INTEGRATION.md` covers provider categories; contract/lifecycle; capability declaration; provenance; licensing/attribution; caching/offline policy; credentials/privacy; health/error/degraded semantics; conformance/evaluation; extension model; due-diligence/evidence expectations; status/multiplicity/coverage/freshness distinctions preserved; no unsupported provider claims; license/terms/attribution boundaries explicit; links/tables valid; no required scope missing from `PD-PROV-002` task contract and `PD-PROV-001` plan handoff.
  3. **Exact status/attribute semantics:** verify use of all five Catalog values `INTEGRATION-NONE`, `INTEGRATION-CANDIDATE`, `INTEGRATION-INTEGRATED`, `INTEGRATION-NOT-ASSESSED`, `INTEGRATION-NOT-APPLICABLE`; explicit prohibition on using `INTEGRATION-MULTIPLE` as a status; multiplicity/coverage/overlap separate attributes; all eight `RUNTIME-*` values exact; `EVIDENCE-*`/`IMPL-*`/knowledge status separated and non-inferential; no undescribed status vocabulary introduced; diagnostic/working evidence fields clearly not Catalog status.
  4. **Boundaries and non-claims:** verify no provider is named, researched, selected, endorsed, ranked/recommended, integrated or declared supported; no provider dossiers or provider-by-provider terms/coverage assessments are included; no external access/terms/legal review/scientific validation claimed; no stack/language/framework/architecture/API/protocol/schema/database/plugin/MVP/implementation code chosen or created; no Catalog/Product Brief/SEF/Family/AGENTS/LICENSE modification; planned documents remain uncreated; Product Brief labels `[Confirmed]`/`[Recommendation]`/`[Open]`/`[Research]` preserved; open decisions OD5/OD6/OD8/OD11/OD12/OD4/OD1, research R3/R7/R8/R9/R10 and A2/A3 remain open; PROV-G-01–PROV-G-15 remain open.
  5. **Evidence-limited due-diligence matrix:** verify the matrix accurately discloses zero candidate provider/source authorized/evaluated and zero provider-specific evidence/dossiers; no DD-01–DD-21 result is invented; all provider-specific checklist outcomes are not executed/no provider evidence; no `INTEGRATION-*` status assigned; no provider marked supported; limitations distinguish “no evidence/evaluation in this task” from “no providers exist”; recommendation correctly defers provider-specific due diligence to separate Product Owner authorization; matrix has traceable evidence/limitations and no unsupported claims.
  6. **QA/traceability and bookkeeping:** verify QA report claims against current strategy/matrix; treat QA/author claims as claims not proof; check acceptance metadata for `PD-PROV-002` (final accepted document SHA-256 `3a1e...`, reviewed draft baseline `ef6d...`; acceptance recorded 2026-12-29; acceptance metadata update only) and README/backlog consistency (`PD-PROV-002` `ACCEPTED`; `PD-PROV-003` `IN_PROGRESS` package prepared, review pending, not accepted; no provider support claim); no acceptance by reviewer.
  7. **Report completeness/verdict:** verify Markdown/tables/relative links; report findings with severity (Critical/Major/Minor/Informational), exact location (file/section/line), description, evidence and recommendation; state verification limits; exactly one verdict from allowed vocabulary; explicit non-acceptance statement; recommendation to Product Owner.
- **Out of scope / must not do:**
  - Do not perform external provider research, contact providers, test APIs/access, retrieve terms/licenses/URLs, create dossiers or conduct legal/privacy/scientific review; no candidate provider evidence exists in package and none is authorized in this review.
  - Do not modify any reviewed artifact, strategy, QA report, matrix, plan, Product Brief, Catalog, SEF, Family document, AGENTS, README, backlog, governance file or other deliverable; do not implement corrections; do not commit/push.
  - Do not accept/revoke tasks or documents on Product Owner's behalf; review verdict is advisory and does not replace Product Owner decision; do not treat this review as provider selection/support/validation.
- **Recommended checks (read-only):** `sha256sum` on §4 artifacts and package; Markdown heading/table/link check; grep/enumeration for exact status vocabularies and `INTEGRATION-MULTIPLE` only in explicit prohibition; inspect no provider names/provider support claims (illustrative Provider X/Y wording if present must be clearly non-real/illustrative); verify open decision/gap references; compare against Product Brief §9/§14/§15, Catalog §7/§9, SEF v0.2 and PD-PROV-001 plan; inspect `docs/README.md` and `docs/PROJECT_BACKLOG.md` in place for status/acceptance consistency. Author QA/report claims are not proof.
- **Recommendation requested:** State whether the accepted Provider Integration Strategy v0.1 and evidence-limited due-diligence matrix are `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration; note whether any finding affects strategy acceptance or only `PD-PROV-003` completion; state whether `PD-PROV-003` is ready for Product Owner decision/recommendation (including any conditions); note independently verified limits and continuing open gaps/decisions. Explicitly distinguish this advisory review from Product Owner acceptance/revocation and provider support decisions.

## 6. Evidence, sources consulted and verification limits

- **Included evidence:** The artifacts in §4 and this frozen package; authoritative repository documents referenced in place; no external provider documents, terms, URLs, APIs, datasets, legal advice or scientific primary sources are included.
- **Source/provider limits:** No provider findings matrix entries exist because no candidate provider/source was authorized/researched; strategy/dossier content is process/contract/governance only; no provider existence, access, license, coverage, latency, stability, cost, quality, privacy or fitness verified. No legal review; no scientific validation; no implementation/architecture/API/protocol/schema choice.
- **Hash/state limits:** Hash matching verifies integrity only. Package self-digest reported externally. Out-of-package README/backlog are mutable bookkeeping and not frozen; their consistency can be checked in place but their own file hashes are not in §4.
- **Acceptance/status context:** `PD-PROV-001` and `PD-PROV-002` are `ACCEPTED`; `PD-PROV-003` is `IN_PROGRESS` (package/matrix prepared; independent review report pending; not accepted); solution/recommendation remains advisory; any change to the accepted strategy requires authorized version increment/traceability; review findings may recommend corrections/conditions for Product Owner decision.
- **Repository state limitation:** All artifacts in §4 are repository files at freeze 2026-12-29; `PD-PROV-002` acceptance metadata update and `PD-PROV-003` matrix/package are working-tree deliverables at freeze (no commit/push of these changes recorded at package freeze); README/backlog updated for status/bookkeeping. Any inability to run hash/table/link checks must be recorded honestly.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-PROV-003`
(independent review of the accepted Provider Integration Strategy v0.1 and
the evidence-limited provider due-diligence findings matrix).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package:
docs/drafts/PD-PROV-003_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file; do not modify any other file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is an
independent documentation/strategy compliance review and evidence-status
verification, not external provider due diligence, legal review, scientific
validation or Product Owner acceptance. No candidate provider/source evidence
exists in the package and no provider research/access/terms verification is
authorized; record verification limits honestly and do not claim checks not
performed.

Instructions:
1. Read the frozen package, docs/PROVIDER_INTEGRATION.md (accepted v0.1),
   docs/drafts/PD-PROV-002_PROVIDER_INTEGRATION_STRATEGY_QA_REPORT.md,
   docs/drafts/PD-PROV-001_PROVIDER_INTEGRATION_DISCOVERY_AND_DUE_DILIGENCE_PLAN.md,
   docs/drafts/PD-PROV-003_PROVIDER_DUE_DILIGENCE_FINDINGS_MATRIX.md and the
   Product Brief/Catalog/SEF/Family 07/AGENTS/template artifacts listed in §4.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes of all §4 artifacts with read-only tools where
   available and record match/mismatch/unavailable notes; verify the package
   self-digest where recorded in README/backlog; record any limitation.
4. Verify strategy scope/acceptance-criteria coverage against the PD-PROV-002
   task contract and PD-PROV-001 plan: provider categories; contract/lifecycle;
   capability declaration; provenance; licensing/attribution; caching/offline;
   credentials/privacy; health/error/degraded semantics; conformance/evaluation;
   extension model; due-diligence/evidence expectations; links/tables valid.
5. Verify exact Catalog status/attribute separation and non-inference:
   all five INTEGRATION-* values; explicit no INTEGRATION-MULTIPLE status;
   multiplicity/coverage/overlap separate; all eight RUNTIME-* values;
   EVIDENCE-*/IMPL-*/knowledge status separate; no invented status vocabulary;
   no provider status assigned.
6. Verify no provider is named/researched/selected/endorsed/supported and no
   provider dossiers/provider terms/coverage claims are present; verify the
   evidence-limited matrix accurately discloses zero candidate providers/
   provider-specific evidence, no DD-01–DD-21 provider result is invented, no
   provider is marked supported, and limitations do not claim no providers
   exist; verify this is consistent with strategy/plan.
7. Verify boundaries/no premature decisions: no stack/architecture/API/protocol/
   schema/database/plugin/MVP/code selected; no Catalog/Product Brief/SEF/
   Family/AGENTS/LICENSE changes; planned docs remain uncreated; Product Brief
   labels preserved; OD5/OD6/OD8/OD11/OD12/OD4/OD1, R3/R7/R8/R9/R10, A2/A3 and
   PROV-G-01–PROV-G-15 remain open; PD-PROV-002 acceptance metadata and
   README/backlog consistency (PD-PROV-002 ACCEPTED; PD-PROV-003 IN_PROGRESS,
   package prepared, review pending, not accepted; no provider support).
   Treat author QA/report claims as claims, not proof; README/backlog are
   mutable in-place references not frozen in manifest; do not edit them.
8. Do not modify any reviewed artifact, strategy, QA report, matrix, plan,
   Catalog, Product Brief, SEF, Family document, AGENTS, README, backlog,
   governance file or other deliverable. Do not implement corrections. Do not
   commit or push. Do not create provider dossiers or assign statuses.
9. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions. State prior
   findings from prior PD-PROV-003 review: none exist; no prior PD-PROV-003
   review report exists. Family/SEF/strategy lessons are quality context only.
10. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or
    REQUIRES CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the
    Product Owner.
11. State explicitly that the report is not Product Owner acceptance or
    revocation and that the reviewer cannot accept tasks/documents or modify
    reviewed artifacts; note this review does not decide provider support or
    close open gaps/decisions.
12. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope/verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; due-diligence matrix evidence-status verification; verification limits (including no external provider research/legal/scientific review; zero candidate provider evidence; README/backlog not frozen); exactly one verdict from `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner including whether any finding affects strategy acceptance or only `PD-PROV-003` completion; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance or revocation of any task or document, nor a provider selection/support decision. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Decision context

- **Product Owner instructions (2026-12-29):** “autorizado” authorized `PD-PROV-002`; “1 aceptado” accepted `PD-PROV-002` and Provider Integration Strategy v0.1 (accepted final document SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; reviewed draft baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`); “2 autorizad, si necesito prompt pasamelo” authorized `PD-PROV-003` and this frozen package/prompt.
- **Due-diligence scope:** no candidate provider/source list was provided or authorized; no provider research/access/terms/legal review performed; evidence-limited matrix records zero candidate providers and open gaps/decisions. `PD-PROV-003` independent review report is advisory and pending; provider-specific due diligence would require separate Product Owner authorization/candidate scope; only Product Owner decides provider support/selection.
- **Governance:** review workflow follows OpenCode-default under `AGENTS.md`/backlog §D.6 and `docs/INDEPENDENT_REVIEW_TEMPLATE.md`; external ChatGPT review is not required.
