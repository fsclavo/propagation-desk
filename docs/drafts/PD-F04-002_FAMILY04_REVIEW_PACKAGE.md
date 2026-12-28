# PD-F04-002 — Frozen Independent Review Package (Family 04)

> **Task:** `PD-F04-002` — Independent review of Family 04 document  
> **Review package status:** Frozen 2026-12-28; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F04-001` drafting and `PD-F04-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “autorizo PD-F04-002. Dame el prompt para revisar en otra sesión” (2026-12-28), authorizing preparation of the frozen package/prompt for independent review in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F04-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F04-002` / independent review of Family 04 draft v0.1 (`docs/catalog/04-transient-and-object-assisted.md`) and its execution/QA record.
- **Review type:** Independent technical/documentation review of Family 04 draft against Catalog authority, path architecture model, template, source traceability, pending-evidence honesty and governance, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “autorizo PD-F04-002. Dame el prompt para revisar en otra sesión” (2026-12-28) authorizing the independent review and preparation of this frozen package/prompt for manual execution in a separate OpenCode session; reviewer session/report not yet executed at package freeze.
- **Review report path:** `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit unless explicitly evidenced; authorization to modify Family 04 draft/Catalog/Product Brief/Family 01–03/Scientific Evidence Framework/backlog/README or commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F04-001` (Family 04 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-28** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Family 01/02/03, Scientific Evidence Framework, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 04 draft | `docs/catalog/04-transient-and-object-assisted.md` | Primary artifact under review | v0.1 / 2026-12-28 | `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e` | <yes/no + note> |
| `PD-F04-001` execution/QA report | `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `f502eb9b5d5e9652a30222605c6c52fd9297f13c8aaec63e33a39e0aad32988a` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules and path architecture model; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure/scatter-basics boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for hydrometeor/rain scatter vs attenuation and template; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Family 03 final document v0.2 | `docs/catalog/03-ionosphere.md` | Reference for ionospheric/auroral scatter boundaries and template; must be unchanged | v0.2 / 2026-12-28 | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Accepted evidence/status non-inference governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 04 draft v0.1 covers all 8 canonical Family 04 concepts within Catalog taxonomy/path-architecture/template/source/status rules, honestly preserves Research-pending and adjacent-service limitations, avoids invented aircraft/meteor/geometry evidence, and is structurally valid; identify defects by severity with a recommendation.
- **In scope (required checks):**
  1. **Coverage and authority:** all 8 Family 04 canonical `CON-*` IDs from Catalog §10.2 appear exactly once as primary entries; preferred names, roles, knowledge statuses and source/role strings match Catalog §10.2; verify the partition **4 Established** (`CON-METEOR-SCATTER`, `CON-METEOR-TRAIL`, `CON-METEOR-FORWARD-SCATTER`, `CON-METEOR-BACKSCATTER`) + **4 Research-pending** (`CON-METEOROID-FLUX` scope-limited/`research_pending` for shower data; `CON-AIRCRAFT-SCATTER` operational/amateur-documented, direct source/validation required; `CON-AIRCRAFT` direct RCS/object evidence required; `CON-SCATTER-GEOMETRY` direct geometry source required); no taxonomy/ID/definition/source-register/path-class changes.
  2. **Source resolution and traceability:** **9 unique canonical Family 04 source keys** resolve in Catalog §12 (`ARRL-WEAK-SIGNAL`, `ITU-P.2041-1`, `ITU-P.2146-0`, `ITU-P.452-18`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.620-7`, `ITU-P.843-1`, `SUGAR-1964`); no new/unregistered key; §10 reference table has exactly 9 keys matching Catalog metadata/URLs; per-entry source strings match Catalog; no invented citations, ranges or validation claims.
  3. **Template compliance:** every entry has all required label groups (Catalog identity; roles/dimensions; typed relationships; definition/physical explanation; four-way applicability with 4 explicit items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes; open questions; review metadata; separate implementation/provider/runtime fields); 8 entries and 8 anchors/index links present; Catalog identity alias statements explicit.
  4. **Capability and status separation:** 8×8=64 capability cells are `EVIDENCE-NOT-ASSESSED`; no capability/validation inference; `pending`/`research_pending`/`EVIDENCE-NOT-ASSESSED` and Catalog knowledge statuses kept distinct; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records created; Catalog §10.3 seed identifiers (`SIG-METEOR-ECHO`, `OBS-METEOR-RADAR`, etc.) treated as illustrative only, not registered records.
  5. **Path-architecture and boundary discipline (Catalog §2.3/§5/§6):** meteor scatter is a propagation phenomenon/mode using transient `CON-METEOR-TRAIL` volume scatter, with forward/backscatter modes; `CON-METEOR-BURST-COMMUNICATION` is an application/service pattern (store-and-forward/burst scheduling), not a mechanism/architecture class or active relay actor; meteor scatter path representation is `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype). Aircraft scatter is operational VHF–SHF passive-object forward scatter using `CON-PATH-PASSIVE-OBJECT` subtype aircraft; complex-object scattering, not ideal mirror; terrain/buildings/vegetation/ground/sea excluded from passive-object architecture; astronomical bodies remain `CON-PATH-ASTRONOMICAL-BODY`; active aircraft receives/retransmits → `CON-PATH-ACTIVE-RELAY`; `CON-AIRCRAFT` object vs `CON-AIRCRAFT-SCATTER` phenomenon/mode; Catalog §5 illustrative `CON-PATH-PASSIVE-OBJECT` `uses_mode` `CON-SCATTER-GEOMETRY` treated as illustrative architecture-mode edge, not a direct typed edge from a concept row. Verify no invented typed relationships beyond Catalog §5/§2.3/§10.2.
  6. **Pending/evidence honesty:** `CON-AIRCRAFT-SCATTER` and `CON-AIRCRAFT` Research-pending with no direct source key in §12; ITU-P.528-5/P.2041-1 are adjacent-service context only, not direct support for ground-to-ground aircraft scatter; no dedicated ITU-R/peer-reviewed amateur predictor identified in 2026-12-22 review (dated scoped finding, not universal fact); no invented aircraft RCS/size/attitude/tracking/Doppler values; ADS-B/tracking provenance treated as caveat without registered source; `CON-METEOROID-FLUX` external astronomical shower data pending/not registered, spatial distribution incomplete, no invented rates/radiant/shower dates; `CON-SCATTER-GEOMETRY` direct general definition source pending, context sources only, no invented geometry formula/coefficient/universal boundary.
  7. **Model/source scope and applicability honesty:** four-way separation in all entries; numeric source/model ranges (P.843-1 1997 meteor-burst service method; SUGAR-1964 foundational physics; P.528-5 100 MHz–30 GHz aeronautical services; P.2041-1 airborne-space/airborne-surface; P.2146-0 up to 100 GHz/wind 0.5–25 m/s excluding grazing; P.452-18/P.620-7 interference/coordination; P.531-16 satellite planning 0.1–12 GHz or above critical to tens GHz) labeled model/service scope, not physical boundaries or amateur validation; amateur allocations/regional band plans not verified; ARRL-WEAK-SIGNAL amateur context only, not peer-reviewed validation; no fabricated accuracy/confidence/validation claims.
  8. **Open limitations/gaps:** F04-G-01–F04-G-13 present/open with no silent closures; metadata-only source verification in `PD-F04-001` clearly stated; no primary-text verification claimed; no invented closure of aircraft/scatter/geometry/shower-data gaps.
  9. **Markdown/structure/links:** index/anchors/entry headings/table columns/internal links valid; coverage counts consistent (8 entries, 4 Established + 4 Research-pending, 9 source keys, 64 capability cells, 13 gaps, 8 anchors/index rows); §10 table has 9 rows; no malformed tables or stale status contradictions; Family 04 remains draft/review/not accepted.
  10. **Execution report/QA claims and scope of changes:** verify QA/traceability claims and declared hashes in `PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md` against actual draft/Catalog; confirm no modifications to Catalog/Product Brief/Family 01/02/03/Scientific Evidence Framework/historical reports relative to frozen hashes; no out-of-scope task acceptance or self-acceptance.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/ARRL/SUGAR full-text/PDF/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 04 draft, `PD-F04-001` report, Catalog, Product Brief, Family 01/02/03, Scientific Evidence Framework, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F04-001`/`PD-F04-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (8 primary entries, 9 unique source keys, 4 Established + 4 Research-pending, 64 `EVIDENCE-NOT-ASSESSED` capability cells, 8 anchors/index links, 13 gaps F04-G-01–F04-G-13); compare names/roles/statuses/source strings/scope text against Catalog §10.2/§12; targeted checks of Catalog §2.3/§5/§6 path/passive-object rules; Markdown table/link checks; verify author QA claims. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 04 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F04-001` report is treated as an author claim.
- **Source verification limits:** No primary ITU-R/ARRL/SUGAR full texts, PDFs or annexes are included; the draft explicitly states metadata/register-only source verification (`PD-F04-001`). Reviewers may verify consistency against Catalog §12 register metadata and source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-28 before reviewer execution. Family 04 draft v0.1 and execution report are untracked/new deliverables at freeze; their integrity is verified by §4 hashes, not commit history. Family 03 v0.2 final accepted state is recorded in `docs/README.md`/`docs/PROJECT_BACKLOG.md`; its frozen hash is included in §4.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F04-002`
(independent review of the Family 04 draft v0.1,
docs/catalog/04-transient-and-object-assisted.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F04-002_FAMILY04_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
documentation/traceability review, not an exhaustive primary-source scientific
validation; no ITU-R/ARRL/SUGAR PDFs or annexes are included. Record
verification limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 8 primary entries, 9 unique source keys, 4 Established +
   4 Research-pending rows preserved, 64 capability cells all
   EVIDENCE-NOT-ASSESSED, 8 anchors/index links, 13 gaps F04-G-01–F04-G-13,
   and §10 source table with 9 rows. Record any verification limitation.
4. Review all 8 Family 04 entries against Catalog §10.2/§12 and Catalog
   §2.3/§5/§6 path-architecture/passive-object rules and the approved
   template/conventions: IDs, names, roles, statuses, source strings, four-way
   applicability, typed relationships/boundaries, pending/Research-pending
   honesty (aircraft scatter, aircraft RCS/object, scatter geometry, shower
   data), P.528-5/P.2041-1 adjacent-service limits, P.843-1/SUGAR-1964 limits,
   meteor-burst application vs propagation/architecture boundary, passive
   object vs volume/active relay/astronomical-body boundaries, Markdown/
   tables/links, and the QA claims in the execution report. Treat author QA as
   claims, not proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Family 01/02/03,
   Scientific Evidence Framework, backlog, README, governance file or other
   deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings if any (no prior Family 04 review
   findings exist; Family 01/02/03/SEF lessons are quality context only).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 04 review; Family 01/02/03/SEF lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Family 04 is a new draft; there are no prior Family 04 review findings. Family 01/02/03 review lessons and accepted Scientific Evidence Framework v0.2 non-inference/evidence-honesty rules are quality context, not findings against this draft.
- Product Owner instruction “Family 04” 2026-12-28 advanced to `PD-F04-001`; execution created `docs/catalog/04-transient-and-object-assisted.md` draft v0.1 (SHA-256 `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e`) and execution/QA report; `PD-F04-001` is `REVIEW`, not accepted.
- Product Owner instruction “autorizo PD-F04-002. Dame el prompt para revisar en otra sesión” 2026-12-28 authorized preparation of this frozen package and self-contained prompt for manual execution in a separate OpenCode session; reviewer execution/report pending.
- `PD-F04-002` is `IN_PROGRESS`; acceptance of Family 04 v0.1 and `PD-F04-002` is pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
