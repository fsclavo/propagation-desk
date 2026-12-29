# PD-F06-002 — Frozen Independent Review Package (Family 06)

> **Task:** `PD-F06-002` — Independent review of Family 06 document  
> **Review package status:** Frozen 2026-12-29; read-only for the reviewer.  
> **Authoring session/model:** OpenCode authoring session for `PD-F06-001` drafting and `PD-F06-002` package preparation; DeepSeek V4.1 Flash 1214 (`opencode-go`) per environment; session identifier not stored in project files.  
> **Prepared by:** OpenCode authoring agent (not the reviewer), under Product Owner instruction “autorizado” (2026-12-29), authorizing preparation of the frozen package and self-contained prompt for independent review in a separate OpenCode session.  
> **Authority:** `AGENTS.md` (“Authoring, QA and independent review”); `docs/PROJECT_BACKLOG.md` §D.6 and task `PD-F06-002`; `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.  
> **Reviewer output path:** `docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (the only file the reviewer may create/update).

## 1. Task and review identification

- **Task ID / review ID:** `PD-F06-002` / independent review of Family 06 draft v0.1 (`docs/catalog/06-effects-impairments-and-metrics.md`) and its execution/QA record.
- **Review type:** Independent technical/documentation review of Family 06 draft against Catalog authority, `MET` metric-catalog boundaries, Doppler/noise/solar-burst distinctions, template, source traceability and pending/evidence honesty, with severity-classified findings and recommendation. Not Product Owner acceptance.
- **Authorization:** Product Owner instruction “autorizado” (2026-12-29) authorizing preparation of the frozen package/prompt for manual independent review in a separate OpenCode session; reviewer session/report not yet executed at package freeze.
- **Review report path:** `docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- **Expected reviewer verdict vocabulary:** `APPROVED` | `APPROVED WITH MINOR FINDINGS` | `REQUIRES CORRECTIONS` (never `ACCEPTED`).
- **Review is not:** Product Owner acceptance; remediation; scientific validation; a full primary-source/PDF audit unless explicitly evidenced; authorization to modify Family 06 draft/Catalog/Product Brief/Family 01–05/Scientific Evidence Framework/backlog/README or commit/push.

## 2. Author and reviewer identity

- **Author / authoring session:** OpenCode authoring agent for `PD-F06-001` (Family 06 draft v0.1) and package preparation; session identifier not stored in repository; environment model noted above.
- **Reviewer:** <to be completed by reviewer>
- **Reviewer model:** <provider/model; to be completed by reviewer>
- **Reviewer session:** <session identifier if available; to be completed by reviewer>
- **Model-difference statement:** <state whether a different model from the author was used; if not, record limitation explicitly>
- **Independence declaration (reviewer completion required):** “I am not the author of the reviewed deliverables. I did not rely on the author's conversation, private notes or conclusions outside this frozen package and the authoritative documents it references. I have not modified any reviewed deliverable, backlog or governance file, and I wrote only the authorized review report.”

## 3. Independence and freeze/change-control declaration

- The artifacts listed in §4 are **frozen as of 2026-12-29** with the SHA-256 values recorded below. The package is frozen; its own SHA-256 is reported externally because a file cannot contain its own final digest.
- The reviewer must not modify any reviewed artifact, Catalog, Product Brief, Family 01–05, Scientific Evidence Framework, backlog, README, governance file or other project deliverable; the reviewer may create/update only `docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- The reviewer must not commit or push.
- Any discrepancy between declared and recomputed SHA-256 hashes must be reported as a finding; where tools are unavailable, record the verification limitation.
- Frozen artifacts must not be edited during review. Any subsequent correction requires an authorized follow-up/version increment with preserved traceability.
- If OpenCode Desktop cannot coordinate the second session automatically, the Product Owner runs the self-contained prompt in §7 manually in a new OpenCode session using the `propagation-reviewer` agent; the author agent must not self-review or self-certify.

## 4. Artifact manifest, paths, versions and SHA-256

| Artifact | Path | Role in this review | Version/date | SHA-256 | Verified by reviewer? |
| --- | --- | --- | --- | --- | --- |
| Family 06 draft | `docs/catalog/06-effects-impairments-and-metrics.md` | Primary artifact under review | v0.1 / 2026-12-28 | `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03` | <yes/no + note> |
| `PD-F06-001` execution/QA report | `docs/drafts/PD-F06-001_FAMILY06_DRAFT_EXECUTION_REPORT.md` | Author QA/traceability claim; not proof of correctness | 2026-12-28 | `fbd7cee17fe957bce87fc4a726f83bccd2a94c4b2ff788a6763ed62829480202` | <yes/no + note> |
| Propagation Catalog v1.0 | `docs/PROPAGATION_CATALOG.md` | Authoritative taxonomy/IDs/roles/sources/status/source-role rules and `MET` metric-catalog definitions; must be unchanged | v1.0 | `52591afb78b235b7ec74abf1326349034b1a6a39c3728fa2d4bed9d7948b25a2` | <yes/no + note> |
| Product Brief | `docs/PRODUCT_BRIEF.md` | Authoritative product requirements/principles; must be unchanged | Draft for Product Owner Approval | `5547a7386d3ba2645f686c44907ffb16921c0295a7d0ae529448b1ca2b2bc2e8` | <yes/no + note> |
| Family 01 final document v0.4 | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Reference for template/structure and baseline boundaries; must be unchanged | v0.4 / 2026-12-28 | `475d60e8bd46d8b56a1b92e1b6e2ff316c17d87b1618233bc2545a63d922b33f` | <yes/no + note> |
| Family 02 final document v0.2 | `docs/catalog/02-troposphere-and-atmosphere.md` | Reference for atmospheric effects/template and cross-family boundaries; must be unchanged | v0.2 / 2026-12-28 | `15f630300e7c90a9129aac067970e9216ad61f50bc0a372f009aa0a4b9ddae0f` | <yes/no + note> |
| Family 03 final document v0.2 | `docs/catalog/03-ionosphere.md` | Reference for ionospheric Doppler/Faraday/absorption cross-family boundaries; must be unchanged | v0.2 / 2026-12-28 | `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a` | <yes/no + note> |
| Family 04 final document v0.1 | `docs/catalog/04-transient-and-object-assisted.md` | Reference for transient/path boundaries and template; must be unchanged | v0.1 / 2026-12-28 | `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204` | <yes/no + note> |
| Family 05 final document v0.1 | `docs/catalog/05-space-and-astronomical-paths.md` | Reference for space-path boundaries and template; must be unchanged | v0.1 / 2026-12-28 | `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465` | <yes/no + note> |
| Scientific Evidence Framework final v0.2 | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Accepted evidence/status non-inference governance reference; must be unchanged | v0.2 / 2026-12-28 | `70d1c6bb78e5be5dda4067d1ddde915bc9550b0f461b1e1ed9795dfb6a65ff4c` | <yes/no + note> |
| `PD-F01-002` template/QA conventions | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Approved template/conventions reference | accepted 2026-12-23 | `e6ae2cf82df0eac6c14eb2d925a11530dcfb6a7bfaf07bbbc826ed4882252a38` | <yes/no + note> |
| `PD-F01-012` acceptance/template handoff | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Approved pilot handoff/template reference | 2026-12-28 | `b19da1f7d8360c1e3423a1cd8f38afbe03921833e8fc3cde7ab74fd7dd2476b9` | <yes/no + note> |
| Independent Review Template | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Governance reference for review report/verdicts | 2026-12-28 | `3cce8d55cb1c326ea8abd3e1f3e79c7da427f646a3099abec5e3b04c844ec875` | <yes/no + note> |

**Out-of-package authoritative references (consult in place; do not copy/duplicate):** `AGENTS.md`, `docs/PROJECT_BACKLOG.md`, `docs/README.md`, `docs/PROPAGATION_CATALOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.

## 5. Scope and acceptance criteria

- **Objective:** Independently verify that Family 06 draft v0.1 covers all 13 canonical Family 06 concepts within Catalog taxonomy/template/source/status rules, preserves Doppler shift/spread, `MET` vs `EFF`, field-strength, noise/interference/receiver-noise, radio-noise source-hierarchy, solar-burst/SID and depolarization/polarization-mismatch boundaries, honestly preserves research-pending and source/model limitations, and avoids invented effects/metric values or validation claims; identify defects by severity with a recommendation.
- **In scope (required checks):**
  1. **Coverage and authority:** all 13 Family 06 canonical `CON-*` IDs from Catalog §10.2 appear exactly once as primary entries; preferred names, roles, knowledge statuses and source/role strings match Catalog §10.2; verify status partition **12 rows beginning `Established`** (including `CON-BASIC-TRANSMISSION-LOSS` as `Established definition`, qualified established rows and Doppler attribution/context limits) and **1 Research-pending** (`CON-SOLAR-RADIO-BURST`); no taxonomy/ID/definition/source-register/`MET` changes.
  2. **Source resolution and traceability:** **19 unique canonical Family 06 source keys** resolve in Catalog §12 (`ITU-P.1238-13`, `ITU-P.1407-8`, `ITU-P.1853-2`, `ITU-P.2001-6`, `ITU-P.310-11`, `ITU-P.341-7`, `ITU-P.372-18`, `ITU-P.452-18`, `ITU-P.525-5`, `ITU-P.530-19`, `ITU-P.531-16`, `ITU-P.533-14`, `ITU-P.618-14`, `ITU-P.619-6`, `ITU-P.620-7`, `ITU-P.678-3`, `ITU-P.841-7`, `NOAA-GOES-XRAY`, `WMO-No.8`); no new/unregistered row source key; §10 table has exactly 19 rows matching Catalog metadata/URLs; `IARU-BAND-PLANS` mentioned in gap F06-G-13 is a registered Catalog key but not a Family 06 row source key; per-entry source strings match Catalog; no invented citations, ranges or validation claims.
  3. **Template compliance:** every entry has all required label groups (Catalog identity with explicit alias statement; roles/dimensions; typed relationships/boundaries; definition/physical explanation; four-way applicability with 4 explicit items; geographic/geomagnetic/temporal/environmental conditions; media/environmental drivers; observables/signatures; observation methods/provenance; detection possibilities; models/prediction methods; capability cells; source references/role labels; knowledge status/limitations; education notes with plain-language, accessible-science, technical-layer, misconception and accessibility labels; open questions; review metadata; separate implementation/provider/runtime fields); 13 entries and 13 anchors/index links present.
  4. **Capability and status separation:** 13×8=104 capability cells are `EVIDENCE-NOT-ASSESSED`; no capability/validation inference; `pending`/`research_pending`/`EVIDENCE-NOT-ASSESSED` and Catalog knowledge statuses kept distinct; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records or values created; Catalog §10.3 seed identifiers treated as illustrative only, not registered records.
  5. **Doppler/multipath/loss boundaries (Catalog §2.3/§5/§10.2 and §4.2):** `CON-DOPPLER-SHIFT` vs `CON-DOPPLER-SPREAD` are `contrasts_with`; ionospheric spectral broadening assessed under spread with ionospheric context, not as a shift subtype; `CON-IONOSPHERIC-DOPPLER` `specializes` `CON-DOPPLER-SHIFT`; P.1407-8/P.531-16 public-excerpt/public-scope limits preserved; `CON-MULTIPATH` is multiple-ray propagation, not synonymous with Doppler or fading and not a universal path predictor, with P.310-11 C31 direct terminology and P.1407-8 parameterization/model sources P.530-19/P.533-14/P.1238-13; `CON-BASIC-TRANSMISSION-LOSS` belongs to `EFF` per P.341-7 (isotropic matched antennas, obstacles near antennas disregarded), distinct from `MET-TRANSMISSION-LOSS` (actual antenna directivity gains), `MET-SYSTEM-LOSS` (includes TX/RX antenna/feed losses) and received-power metrics; electric field strength is an objective physical quantity outside `MET`, not a receiver metric; no numeric loss/Doppler/multipath values invented.
  6. **`MET` metric-catalog and category-5 boundaries (Catalog §4.2):** metric definitions/values are separate; groups reproduced as notes only—calibrated/defined link quantities, link-performance ratios (`MET-SNR`/`MET-CN`/`MET-SINAD`/`MET-BER`), receiver-dependent non-calibrated indicators (`MET-RSSI`/`MET-SMETER-READING`), availability/reliability metrics (`MET-RELIABILITY-AVAILABILITY`, outage/worst-month/risk/fade margin), polarization/coupling metrics (`MET-POLARIZATION-MISMATCH-LOSS`), and objective field quantities outside `MET`; category-5 operational reports (`OBS-WSPR-SPOT`, `OBS-RBN-SPOT`, `OBS-PSK-REPORTER`, `OBS-OPERATOR-REPORT` incl. RST/RS, `OBS-QSO-LOG`) are not `MET` metrics, belong to `OBS`/`SIG` with provenance category 5 and may feed `CAP-OBSERVATION`/`CAP-DETECTION` only with bias/caveats; no `MET` values/records, formulas, thresholds or scope changes.
  7. **Noise/interference/solar-burst and depolarization boundaries:** `CON-NOISE` is the external radio-noise environment/effect, distinct from `CON-INTERFERENCE` (unwanted signal from transmitters/services/scatter) and from receiver-generated noise (station/reception characteristic outside `CON-NOISE`); `CON-RADIO-NOISE-SOURCES` is a representative non-exhaustive parent with `composed_of`/`part_of` children `CON-LIGHTNING-SFERICS`, `CON-GALACTIC-COSMIC-NOISE`, `CON-MAN-MADE-NOISE` and `CON-SOLAR-RADIO-BURST`; atmospheric gas/cloud/rain/Earth emission noise remains under `CON-NOISE`, not a child; `CON-SOLAR-RADIO-BURST` is Research-pending with direct solar radio-burst source required, distinct from `CON-SUDDEN-IONOSPHERIC-DISTURBANCE` absorption; NOAA-GOES-XRAY is flare/X-ray context only, not direct burst measurement; no invented noise/interference/burst flux/rate/impact values; `CON-DEPOLARIZATION` is medium-induced polarization change distinct from `MET-POLARIZATION-MISMATCH-LOSS` (link/reception metric involving antenna/feed polarization and medium coupling); P.310-11 A4/A6 and P.341-7 distinctions preserved; no XPD/depolarization values; `CON-FADING-ENHANCEMENT` is an effect, not a single attenuation mechanism, with availability/reliability metric boundaries preserved; no fade/enhancement/worst-month statistics or margins invented; `CON-INTERFERENCE` service/coordination methods P.452-18/P.619-6/P.620-7 are not direct amateur link forecasts; no protection ratios/coordination distances invented.
  8. **Model/source scope and applicability honesty:** four-way separation in all entries; numeric source/model ranges kept in applicability item 4 and labeled model/service scope, not physical boundaries or amateur validation—P.341-7 terminology only; P.525-5 free-space only; P.1238-13 indoor/RLAN 300 MHz–450 GHz; P.1407-8 parameterization/public excerpt only; P.310-11 non-ionized-media definitions only; P.530-19 fixed terrestrial LOS design; P.533-14 HF monthly-median planning (ray up to 7000 km/composite >9000 km; equatorial evening instabilities not fully accounted; not real-time); P.531-16 satellite planning 0.1–12 GHz or above critical to tens GHz, short-term scintillation limits; P.1853-2 model-dependent impairment synthesis; P.2001-6 terrestrial 30 MHz–50 GHz, 0–100% time, 3–≥1000 km; P.618-14 Earth-space design with annex/phenomenon-dependent validity; P.678-3 statistical rain/attenuation variability; P.841-7 annual-to-worst-month conversion; P.372-18 background noise 0.1 Hz–100 GHz, statistical background, local man-made variable, not receiver model; P.452-18 interference above about 100 MHz; P.619-6 space-surface interference 100 MHz–100 GHz, 0.001–50% time; P.620-7 coordination distances 100 MHz–105 GHz; NOAA-GOES-XRAY context only; WMO-No.8 meteorological observation context; no invented accuracy/confidence/validation claims. Amateur allocations/regional band plans and `IARU-BAND-PLANS` not verified (F06-G-13).
  9. **Open limitations/gaps:** F06-G-01–F06-G-16 present/open with no silent closures; metadata-only source verification in `PD-F06-001` clearly stated; no full-text/PDF verification claimed; P.1407-8/P.531-16 full-text limits retained; research-pending solar-burst source gap preserved; no invented closures.
  10. **Markdown/structure/links:** index/anchors/entry headings/table columns/internal links valid; coverage counts consistent (13 entries, 19 source keys, 12 Established incl. definitional row + 1 Research-pending, 104 capability cells, 16 gaps, 13 anchors/index rows); §10 table has 19 rows; no malformed tables or stale status contradictions; Family 06 remains draft/review/not accepted.
  11. **Execution report/QA claims and scope of changes:** verify QA/traceability claims and declared hashes in `PD-F06-001_FAMILY06_DRAFT_EXECUTION_REPORT.md` against actual draft/Catalog; confirm no modifications to Catalog/Product Brief/Family 01–05/Scientific Evidence Framework/historical reports relative to frozen hashes; no out-of-scope task acceptance or self-acceptance.
- **Out of scope / must not do:**
  - Do not perform an exhaustive scientific re-evaluation or claim primary ITU-R/NOAA/WMO full-text/PDF/annex verification (none are included; metadata-only limitation applies). If any external source is consulted, record it and its limits; do not claim unperformed verification.
  - Do not modify Family 06 draft, `PD-F06-001` report, Catalog, Product Brief, Family 01–05, Scientific Evidence Framework, backlog, README, governance or other deliverables.
  - Do not implement corrections or commit/push.
  - Do not accept `PD-F06-001`/`PD-F06-002` or any document on the Product Owner's behalf.
- **Recommended checks (read-only):** `sha256sum` on §4 files; structural counts (13 primary entries, 19 unique source keys, 12 Established incl. definitional row + 1 Research-pending, 104 `EVIDENCE-NOT-ASSESSED` capability cells, 13 anchors/index links, 16 gaps F06-G-01–F06-G-16, 19-row §10 table); compare names/roles/statuses/source strings/scope text against Catalog §10.2/§12; targeted checks of Catalog §2.3/§4.2/§5/§10.2 Doppler/`MET`/noise/Polarization boundaries; Markdown table/link checks; verify author QA claims. Author QA claims are claims to verify, not proof.
- **Recommendation requested:** State whether Family 06 draft v0.1 is `APPROVED`, `APPROVED WITH MINOR FINDINGS` or `REQUIRES CORRECTIONS` for Product Owner consideration, with findings and limits.

## 6. Evidence, sources consulted and verification limits

- **Evidence included:** All files listed in §4 in the repository; the frozen package; authoritative references consulted in place. The `PD-F06-001` report is treated as an author claim.
- **Source verification limits:** No primary ITU-R/NOAA/WMO full texts, PDFs or annexes are included; the draft explicitly states metadata/register-only source verification (`PD-F06-001`). Reviewers may verify consistency against Catalog §12 register metadata and source scope text; they must not claim full-text verification or scientific validation. Phase 2.3.5–2.3.7 limitations and P.1407-8/P.531-16 public-excerpt/public-scope limits apply.
- **Hash/state limits:** Hash matching verifies file integrity only. Package self-digest is reported externally. Any inability to run hash/link/table checks must be recorded honestly.
- **Repository state limitation:** Frozen artifacts/hashes in §4 are authoritative for this review; package prepared 2026-12-29 before reviewer execution. Family 06 draft v0.1 and execution report are untracked/new deliverables at freeze; Family 05 acceptance is committed/pushed (`bee7a36`); Family 06 draft and execution report are not committed/not accepted at freeze.

## 7. Self-contained reviewer prompt (second OpenCode session)

Copy the prompt below into a **new OpenCode session** using the `propagation-reviewer` agent (preferably with a different model from the author; record if unavailable). Do not include the author's private conversation or conclusions outside this frozen package.

```text
You are the independent reviewer for Propagation Desk task `PD-F06-002`
(independent review of the Family 06 draft v0.1,
docs/catalog/06-effects-impairments-and-metrics.md).
You are not the author. Work only from the frozen review package and the
authoritative repository documents it references; do not rely on the author's
conversation, private notes or conclusions outside the package.

Frozen review package: docs/drafts/PD-F06-002_FAMILY06_REVIEW_PACKAGE.md
Authorized review report output path:
docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md
(you may write only this file)

Read the package first, especially §4 (manifest/hashes), §5 (scope/checklist),
§6 (verification limits) and docs/INDEPENDENT_REVIEW_TEMPLATE.md §8. This is a
documentation/traceability review, not an exhaustive primary-source scientific
validation; no ITU-R/NOAA/WMO PDFs or annexes are included. Record verification
limits honestly; do not claim checks not performed.

Instructions:
1. Read the frozen package and listed artifacts directly.
2. Complete and state your identity/model/session (if available) and the
   independence declaration from package §2.
3. Verify SHA-256 hashes and required structural checks using read-only tools
   where available: 13 primary entries, 19 unique canonical source keys from
   Family 06 rows (IARU-BAND-PLANS is only mentioned in gap F06-G-13 and is not
   a row source key), 12 rows beginning Established (including the definitional
   CON-BASIC-TRANSMISSION-LOSS) + 1 Research-pending (CON-SOLAR-RADIO-BURST),
   104 capability cells all EVIDENCE-NOT-ASSESSED, 13 anchors/index links,
   16 gaps F06-G-01–F06-G-16, and §10 source table with 19 rows. Record any
   verification limitation.
4. Review all 13 Family 06 entries against Catalog §10.2/§12 and Catalog
   §2.3/§4.2/§5/§10.2 `MET`/Doppler/noise/polarization rules and the approved
   template/conventions: IDs, names, roles, statuses, source strings, four-way
   applicability, typed relationships/boundaries, MET boundary notes and
   category-5 operational reports, Doppler shift/spread, multipath, basic loss
   vs MET transmission/system loss, field strength outside MET, external noise
   vs interference vs receiver-noise, radio-noise source hierarchy, solar
   bursts vs SID and NOAA-GOES-XRAY context-only (direct source pending),
   depolarization vs MET polarization-mismatch-loss, fading/enhancement vs
   availability metrics, model/service scope cautions (P.341/P.525/P.1238/
   P.1407/P.310/P.530/P.533/P.531/P.1853/P.2001/P.618/P.678/P.841/P.372/P.452/
   P.619/P.620, NOAA-GOES-XRAY, WMO-No.8), Markdown/tables/links, and the QA
   claims in the execution report. Treat author QA as claims, not proof.
5. Do not modify any reviewed artifact, Catalog, Product Brief, Family 01–05,
   Scientific Evidence Framework, backlog, README, governance file or other
   deliverable. Do not implement corrections. Do not commit or push.
6. Report findings with severity (Critical / Major / Minor / Informational),
   exact location (file/section/line), evidence and recommendation. Distinguish
   defects, evidence limitations and legitimate open questions.
7. Report disposition of prior findings if any (no prior Family 06 review
   findings exist; Family 01–05/SEF lessons are quality context only).
8. Use exactly one verdict: APPROVED, APPROVED WITH MINOR FINDINGS, or REQUIRES
   CORRECTIONS. Never use ACCEPTED; ACCEPTED is reserved for the Product Owner.
9. State explicitly that the report is not Product Owner acceptance and that the
   reviewer cannot accept tasks or documents.
10. Write the complete report only to the authorized output path above,
    following docs/INDEPENDENT_REVIEW_TEMPLATE.md §8.
```

## 8. Review report required structure and verdicts

The reviewer report must include: header (task/review ID, date, reviewer identity/model/session if available, author identity, independence declaration); artifacts/hashes checked with match/mismatch/unavailable notes; scope and verification performed (commands/counts/results); findings table with ID, severity, exact location, description, evidence, recommendation; disposition of prior findings (none from prior Family 06 review; Family 01–05/SEF lessons as context only); verification limits; exactly one verdict from `APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS` (never `ACCEPTED`); recommendation to the Product Owner; explicit non-acceptance statement: “This independent review report is not Product Owner acceptance of any task or document. The reviewer cannot accept deliverables and did not modify the reviewed artifacts.”

## 9. Prior findings and decision context

- Family 06 is a new draft; there are no prior Family 06 review findings. Family 01–05 review lessons and accepted Scientific Evidence Framework v0.2 non-inference/evidence-honesty rules are quality context, not findings against this draft.
- Product Owner instruction “commitea, pushea y segui con family 06” 2026-12-28 committed/pushed Family 05 acceptance (`bee7a36`) and advanced to `PD-F06-001`; execution created `docs/catalog/06-effects-impairments-and-metrics.md` draft v0.1 (SHA-256 `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`) and execution/QA report (`fbd7cee17fe957bce87fc4a726f83bccd2a94c4b2ff788a6763ed62829480202`); `PD-F06-001` is `REVIEW`, not accepted.
- Product Owner instruction “autorizado” 2026-12-29 advanced on `PD-F06-002` package/prompt preparation for manual independent review in a separate OpenCode session; reviewer execution/report pending.
- `PD-F06-002` is `IN_PROGRESS`; acceptance of Family 06 v0.1 and `PD-F06-002` is pending independent review and explicit Product Owner decision.
- This package was prepared under the OpenCode-default review workflow in `AGENTS.md`/backlog §D.6; external ChatGPT review is not required.
