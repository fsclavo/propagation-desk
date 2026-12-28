# Propagation Desk — Scientific Evidence and Validation Framework

> **Status:** Final framework document (v0.2) — accepted by the Product Owner on 2026-12-28; incorporates `PD-EVID-003` minor findings R-01–R-04 and the Product Owner's approval of the §14.1 evidence/validation vocabularies and decisions (2026-12-28). Acceptance is not scientific validation or closure of R2/R5/R8/open research topics.  
> **Authority relationship:** This document, once accepted, owns detailed evidence vocabulary, validation scope, method and data quality rules, uncertainty/confidence semantics, comparison criteria, scientific review and citation policy, detailed validation procedures, evidence levels, validation metric definitions (distinct from Catalog `MET` metric definitions), review workflow and claim-approval rules. `docs/PROPAGATION_CATALOG.md` owns taxonomy, stable `CON-*` IDs, linked entity definitions (`SIG`, `OBS`, `MOD`, `EVD`, `MET`), `CAP-*` capability identifiers, minimal evidence/status methodology, status vocabularies and source/version governance; `docs/PRODUCT_BRIEF.md` owns product definition/requirements; `docs/README.md` is the documentation index. This draft must not redefine those sources.  
> **Date:** 2026-12-28 (v0.2)  
> **Source tasks:** `PD-EVID-001` approved outline (`docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md`); `PD-EVID-002` drafting task (execution/QA record `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`); `PD-EVID-003` independent review (`docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`); v0.2 editorial revision authorized by Product Owner 2026-12-28.  
> **Basis:** Product Brief §4.4, §8, §15 (R2, R5, R8, OD7); Catalog v1.0 §1.3, §4.1–4.4, §6, §7, §8, §9, §11–§13; Family 01/02 pilot learnings (`PD-F01-012`, `PD-F02-001`/`PD-F02-002`); Phase 2.3.5–2.3.7 source-verification limitations (no separate Phase 2.3.8 file in repository); `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D.6; `PD-EVID-003` independent review report.  
> **Review and verification limitations:** This document defines evidence/validation governance only; it creates no validation results, no `EVD`/`MOD`/`SIG`/`OBS`/`MET` instance records and no capability assessment cells. No external scientific sources were newly retrieved or verified. Independent review `PD-EVID-003` completed with verdict `APPROVED WITH MINOR FINDINGS`; v0.2 applies the authorized editorial clarifications R-01–R-04 and records the Product Owner's approval of the §14.1 vocabularies/decisions; it has not been independently re-reviewed after those editorial changes. R2, R5, R8, OD7 tracking in the Product Brief and open research topics remain as recorded (§14.2); framework acceptance is not scientific validation or provider/implementation support.

## 1. Purpose, authority, scope and boundaries

### 1.1 Purpose

This framework defines how Propagation Desk records, reviews, scopes, compares, communicates and governs scientific evidence and validation claims so that:

- predictions, observations, detections, comparisons/assessments and explanations remain visibly distinct (Product Brief §8.1);
- evidence and validation claims are traceable to sources, methods/models, scopes, inputs, limitations and dates;
- uncertainty, coverage, freshness, quality and limitations are not collapsed or fabricated;
- validation applies to a specified claim/method/scope/date, never as a global concept badge;
- independent scientific review and explicit Product Owner claim approval are recorded before a validation claim is approved;
- missing or unavailable evidence is represented as missing/unavailable/not assessed.

### 1.2 What this framework owns

- Detailed evidence vocabulary, including evidence levels and validation-claim statuses (proposed in §2/§5).
- Validation claim structure, scope dimensions and lifecycle, including `EVD` governance detail consistent with Catalog §4.1/§4.4.
- Detailed source/citation integrity, verification-scope terminology and scientific review policy (§4, §10).
- Uncertainty/confidence/quality semantics (§6); method and data quality rules (§7); comparison criteria (§8).
- Validation metric definitions/procedures distinct from Catalog `MET-*` definitions (§9).
- Capability assessment application rules that reference `CAP-*`/`EVIDENCE-*` without redefining Catalog §8/§9 (§11).
- Evidence presentation requirements in product views/exports/snapshots (§12).
- Coordination and open decisions (§13–§14).

### 1.3 What this framework does not own

- Taxonomy dimensions, `CON-*` IDs/definitions/relationships, linked entity namespaces/fields, `CAP-*` IDs, `MET-*` definitions, provenance classes, status vocabularies (`EVIDENCE-*`, `IMPL-*`, `INTEGRATION-*`, `RUNTIME-*`), source keys/roles/register and Catalog change control: owned by `docs/PROPAGATION_CATALOG.md`.
- Product scope, principles, user needs, capabilities, non-functional requirements and product decisions: owned by `docs/PRODUCT_BRIEF.md`.
- Provider contracts, due diligence, licensing/caching, provider health and integration status: owned by planned `docs/PROVIDER_INTEGRATION.md` and EPIC-03.
- MVP feasibility/MVP selection evidence: `docs/TECHNICAL_DISCOVERY.md` / EPIC-04; implementation specifics: future Functional Specification/Architecture/ADRs.
- Per-concept/family detailed entries and education content: Family Documents; `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records and observation lineage: Family 07/EPIC-02 coordination.
- Validation results or claims about any specific concept, model or provider: created only through scoped `EVD` records and the claim workflow in §10.

### 1.4 Non-duplication rule

Where this framework references Catalog vocabularies/IDs, it uses stable IDs and states rules for their use; it does not copy or silently revise Catalog definitions/source roles/status values. If a conflict is found, the Catalog remains authoritative until changed through Catalog §13.1/§13.2 governance.

## 2. Core definitions and evidence vocabulary

### 2.1 Existing semantic classes (Product Brief §8.1)

- **Prediction:** output of a model, method, physical calculation, climatology or forecast provider for a path/time/band/region; requires method/provider/version, scope, time, inputs/assumptions, uncertainty (or “not supplied”) and limitations.
- **Observation:** reported or measured record from a real source; requires source, observation time, retrieval time, location/scope, quality/freshness and known bias/caveats.
- **Detection:** derived assertion from a documented rule/algorithm that an event/opening/condition/pattern exists; requires method/version, supporting evidence, time/space scope, confidence/uncertainty, false-positive caveats and automatic/user-confirmed status. (Receiver-level signal detection remains a separate potential capability per Product Brief §8.1/OD4.)
- **Comparison/assessment:** derived relationship between evidence classes; requires matching rules, eligibility, sparsity/bias and outcome distinction (agreement vs disagreement vs insufficient evidence vs not comparable).
- **Explanation:** educational/interpretive content; must distinguish simplified teaching models from live predictions and show references/review metadata.

These classes are never silently converted into one another; a validation claim is a separate governance record, not a substitute for an observation or model output.

### 2.2 Additional framework terms

- **Evidence:** scoped information supporting or contradicting a claim, including sources, methods/models, observations, analyses, reviews or documented negative search results.
- **Claim:** a bounded statement about what a method/model/provider or source can support for a declared scope, date and metric(s).
- **Method/model:** a documented calculation, empirical/statistical/climatological method, nowcast/forecast procedure or physical model; see `MOD` record expectations in Catalog §4.3.
- **Validation:** the documented, scoped assessment of a claim against independent evidence; never a property of a concept in general.
- **Verification:** confirmation of source/document identity, hashes, values, clauses or consistency; distinct from validation of a claim.
- **Verification scope (approved controlled labels, 2026-12-28):** describes how deeply a source/document was inspected; it does not by itself confer scientific validation.
  - `VERIFY-METADATA-ONLY` — source identity/version/status/URL/scope checked from Catalog register or metadata only.
  - `VERIFY-TARGETED-CLAUSE` — specific clauses/annexes/scope sections inspected; record exact clause list and boundaries; do not label as exhaustive.
  - `VERIFY-EXHAUSTIVE` — complete inspection of the explicitly named document/edition/clauses/annexes/equations; record exclusions; never inferred from targeted inspection.
  - `VERIFY-NOT-PERFORMED` — no source-text verification performed or verification unavailable.
- **Uncertainty, confidence, quality, freshness, coverage:** separate attributes defined in §6; none is a substitute for another.
- **Independent evidence:** evidence produced/reported by a source not controlled by the method author/proposer and not merely the same dataset/model re-labelled; independence is assessed per claim and recorded (see §4.4/§10).
- **Provenance category:** one of the five Catalog §7 value-origin/evidence classes (direct measurement; scaled/interpreted measurement parameter; derived quantity; model-generated estimate; reported/decoded operational observation).

## 3. Validation claim model and scope dimensions

### 3.1 Claim structure (aligned with Catalog `EVD` fields)

Every validation claim must carry, at minimum:

- unique claim/EVD identifier consistent with Catalog namespace/governance (no ad-hoc ID assigned in this draft);
- claim text in bounded, testable terms;
- linked concept(s) `CON-*` and method/provider/model `MOD-*` (where registered) or documented unregistered research method;
- source keys/identities (canonical Catalog §12 keys where registered; otherwise provisional research citation marked not Catalog-registered);
- predicate/metric(s), reference/evidence class and target quantity;
- scope dimensions (§3.2);
- inputs, assumptions, geometry/conditions and time windows;
- evidence type, provenance class(es), independence assessment, results/summary, limitations and uncertainty (or explicit “not supplied/unknown”);
- verification scope of each cited source(s) (§2.2) and access limitations;
- author, author session/date, reviewer(s) and review date, Product Owner decision/status/date;
- status and next-review/revalidation date or explicit rationale for open review cadence;
- supersession/retraction link if amended.

### 3.2 Required scope dimensions

Every claim must explicitly state applicability or "not established/not applicable" for:

1. **Frequency/bands:** physical band/frequency range or discrete frequencies; model frequency range vs physical validity distinction.
2. **Path architecture/geometry (Catalog §6):** record the Catalog §6 path architecture `CON-PATH-*` class separately from the mode(s)/mechanism(s)/geometry. Examples of architecture classes are `CON-PATH-DIRECT`, `CON-PATH-MULTI-SEGMENT`, `CON-PATH-ACTIVE-RELAY`, `CON-PATH-PASSIVE-OBJECT`, `CON-PATH-VOLUME-SCATTER`, `CON-PATH-ASTRONOMICAL-BODY` and `CON-PATH-MIXED-HYBRID`; modes/geometries/mechanisms such as `CON-LINE-OF-SIGHT`, ground wave, skywave single/multi-hop, trans-horizon, scatter, direct Earth-space or ducted paths are not peer architecture classes (Catalog §6.1/§6.4). Also state segment/whole-path scope, intermediate actor/volume/body role, endpoints fixed/moving, geometry and motion/time dependence.
3. **Region/geomagnetic/climate:** geographic/geomagnetic latitude sector, regional/climatic zone, terrain/sea/urban or other environment context.
4. **Time:** epoch/date of evidence; time horizon (nowcast/forecast/climatology); time-of-day/seasonal; temporal resolution and window; lead time for forecasts.
5. **Environment/conditions:** weather, space weather, hydrometeors, atmosphere/ionosphere conditions, noise/interference context as applicable.
6. **Inputs/assumptions:** required data/profile/topography/ephemeris inputs, uncertainty and missing-data assumptions; station/antenna/receiver context where relevant.
7. **Metric(s)/reference:** what quantity is compared, units, measurement point/bandwidth, metric definition/version and reference standard.
8. **Evidence/independence:** evidence class(es), sources, independence and comparison design.

### 3.3 Complex, moving, multi-segment and time-dependent paths

- Evidence and claims must state whether applicability is to a whole path, a segment, a region/volume, a time interval or a generic mechanism class.
- For moving endpoints/intermediate objects/astronomical bodies, geometry is time-dependent and claims must state epoch/time window, ephemeris/orbit source/version/accuracy and propagation assumptions for each segment.
- Mixed/hybrid/multi-segment paths require segment-level evidence and explicit statement of how segments are composed; no claim may implicitly transfer whole-path validity from one segment or one mode to all modes/bands.
- No unified end-to-end model is presumed; absence of evidence is not evidence of absence.

## 4. Evidence sources, citation integrity and verification scope

### 4.1 Source credibility and roles

- **Catalog-registered source keys** carry roles (`direct`, `context`, `model`, `pending`) and scope/limitations in Catalog §12. This framework does not change roles or register new sources; changing/adding Catalog sources follows Catalog §13.2 governance.
- Credible source types include ITU-R Recommendations (exact series/number/edition/relevant clauses), peer-reviewed scientific literature, official standards/agency documentation for narrowly scoped official products/observations, WMO-aligned meteorological documentation and established amateur-radio technical references for operational interpretation (not as sole scientific authority).
- Primary sources are preferred for precise clause/formula/scope claims; secondary/technical references may provide context/interpretation but must be labelled and not presented as primary proof.
- Operational reports and category-5 sources (WSPR/RBN/PSK Reporter/operator/RST/QSO logs) are evidence of reported/decoded operational observations, not calibrated measurements; they must carry network/software/version/station/bias caveats (Catalog §7.2). Absence of spots/reports never implies absence of propagation.

### 4.2 Citation record requirements

Each cited source/citation entry must record: canonical key (if registered) or full citation for research/provisional source; title/issuer/authors; version/edition/date/status; URL/DOI/access date; relevant scope/clauses/annexes; role in the claim; limitations; verification scope (§2.2); and any access/licensing restrictions relevant to display/export. Unregistered/provisional sources must be explicitly marked as not Catalog-registered and cannot be used to claim Catalog `direct` role/status without governance.

### 4.3 Verification scope and honesty

- Verification scope is recorded per source/claim evidence and must match what was actually inspected; "full text retrieved" is not equivalent to "all clauses/annexes/equations verified."
- A reviewer/author must list inspected clauses/annexes/equations and verification boundaries; targeted inspection cannot be labelled exhaustive.
- Hash/file-integrity checks verify document identity/integrity only, not scientific truth.
- Source version changes require re-checking affected claims; superseded editions/versions stay traceable in history.

### 4.4 Independence and disagreement

- Independence considers who produced the method/model, who produced the reference evidence/data, funding/institutional conflicts, dataset overlap and whether validation reuses training/calibration data.
- Self-reported performance/validation by a method's author is not independent validation; it may be recorded as author evidence with labels.
- Multiple sources/methods must be assessed individually; disagreements/alternative definitions are recorded explicitly and not forced into false consensus. Contradictory evidence may support a bounded claim only with the disagreement and scope limits stated.

## 5. Evidence levels, validation claim statuses and `EVD` governance

### 5.1 Evidence levels (approved 2026-12-28)

Evidence levels describe the strength/type of evidence for a **scoped claim**, not a global rank of a concept or provider:

| Level | Meaning (for the specified claim/scope) | Minimum considerations |
| --- | --- | --- |
| `EV-0` | No usable evidence or only undocumented/anecdotal assertion | Record gap; cannot support approval |
| `EV-1` | Documented method/model/theory or operational reports/claims without independent verification | State limitations; category-5/operational reports alone cannot claim calibrated validation |
| `EV-2` | Documented method with internal consistency/theoretical derivation or limited-scope empirical check, but no adequate independent validation | Service/planning context must be stated; not independent validation |
| `EV-3` | Independent observation/experiment comparison for the declared scope (single independent source/design) within stated uncertainty | Record design, scope, limitations and independence |
| `EV-4` | Multiple independent evidence sources/designs/methods agreeing for the declared scope, with disagreements reconciled or explicitly bounded | Independence and limits recorded; no universal transfer outside scope |

Levels are ordinal evidence descriptors, not probability/confidence percentages, and never replace `EVIDENCE-*` capability status or become a global badge. Disagreement or sparse/biased evidence cannot be accumulated into EV-4 without meeting independence and coverage requirements. The names/criteria were approved by the Product Owner on 2026-12-28; refinements follow the framework change-control process (§10/§14.1).

### 5.2 Validation-claim status vocabulary (approved 2026-12-28)

Distinct from Catalog capability status `EVIDENCE-*` and from `IMPL-*`/`INTEGRATION-*`/`RUNTIME-*`:

- `CLAIM-PROPOSED` — claim drafted; evidence package not yet independently reviewed.
- `CLAIM-UNDER-REVIEW` — evidence package submitted for independent review/remediation.
- `CLAIM-APPROVED-SCOPED` — Product Owner approved the bounded claim for the recorded scope/date/metric after independent review; limitations/uncertainty attached.
- `CLAIM-CONDITIONAL` — Product Owner approved with explicit recorded conditions/limits (e.g., restricted scope, additional evidence required, review expiry).
- `CLAIM-REJECTED` — claim not supported by reviewed evidence for the declared scope.
- `CLAIM-SUPERSEDED` — replaced by a newer version/claim with traceability link.
- `CLAIM-RETRACTED` — withdrawn due to error/new evidence; reason/date recorded.
- `CLAIM-REVIEW-DUE` — previously approved/conditional claim whose next-review/revalidation date has passed or whose source/method version changed; must not be presented as current approved evidence without that caveat.

Rules:
- Only Product Owner approval can move a claim to `CLAIM-APPROVED-SCOPED` or `CLAIM-CONDITIONAL`; reviewers/agents cannot approve claims or tasks.
- Status is always tied to the claim's scope/version/date; changing scope, method/model version, source edition or input assumptions requires re-review or explicit re-scoping.
- Approval does not transfer to other bands/paths/regions/metrics or imply amateur suitability.
- Open questions/limitations remain visible; approval does not close them silently.

### 5.3 `EVD` record governance

- `EVD` records use Catalog §4.1 fields; this framework adds workflow/status/verification-scope/review-cadence detail without creating a competing namespace.
- Lifecycle: propose → evidence package (sources, verification scope, scope dimensions, metrics, independence, limitations, uncertainty) → author QA → independent review (separate session/reviewer; OpenCode-default per AGENTS/§D.6; external review only by Product Owner request) → remediation if needed → Product Owner decision → recorded status/date/scope → periodic revalidation/expiry or supersession/retraction.
- `EVD` history is append/traceable; previous versions are not silently overwritten. Family 07 coordinates instance records and source/version links (see §13); this framework defines governance, not concrete EVD instances.
- No `EVD` record may claim validation without identifying source/method/scope/metric/evidence/reviewer/date; no validation claims are inferred from catalog inclusion, model availability or provider integration status.

## 6. Uncertainty, confidence, quality, freshness and coverage semantics

- **Availability:** whether a value/evidence/source/method exists/is reachable; distinguish reachability/runtime failure (`unavailable`, e.g. Catalog `RUNTIME-UNAVAILABLE`) from capability-cell absence, which is `EVIDENCE-NOT-ASSESSED`/not assessed, not “unavailable”; absence of supplied data shown as not supplied/not assessed, never zero/none/good.
- **Freshness:** age/latency relative to observation/retrieval/issue/valid time; live/cached/stale/partial/failed/unavailable runtime states (Catalog §9.4) remain separate.
- **Coverage:** spatial/temporal/band/path scope and completeness of data/evidence; sparse coverage/incomplete sampling explicitly stated.
- **Quality:** calibration, lineage, processing, station/instrument/software factors, known bias, error sources; qualitative or quantitative only when supported.
- **Uncertainty:** documented bounds/distributions/missingness/limitations provided by source or derived by documented method; distinguish missing/unquantified from zero.
- **Confidence:** only when a documented scientific/statistical basis exists; preserve qualitative provider statements separately from derived numeric uncertainty; never fabricate numeric confidence.
- **Limitations:** explicit scope/assumption/validity/suitability constraints, including service-model vs amateur-use mismatch.

Rules: do not average provider/model disagreement away; show disagreement; no fabricated confidence scores/accuracy/validation badges; distinguish calibration/bias; uncertainty display must be accessible (text/table, not color-only); validation claim uncertainty uses the same separation.

## 7. Method and data quality rules

### 7.1 Models/prediction methods

- Every `MOD` record references a Catalog source key/version or documented research method (unregistered marked), exact version/edition/approval date/status, method type, required inputs, outputs, scope (frequency/path/region/time/inputs), assumptions, limitations, service-design context and amateur-suitability status (not assumed).
- Model validation/approval applies only to the recorded version/scope/inputs; version changes, source edition changes or scope changes require revalidation or explicit `CLAIM-CONDITIONAL` limits.
- Deterministic geometry outputs (e.g., ephemeris) are not RF/path-quality validation; separate capability cells and claims.
- Empirical/statistical/climatological/nowcast distinctions are explicit; local real-time vs climatology limits recorded.

### 7.2 Observations and datasets

- Record provenance category (Catalog §7), lineage/processing (raw → scaled → derived → model), algorithm/software/version, calibration/quality flags, spatial/temporal coverage/resolution, latency, missingness and known bias.
- Category-5 operational reports/decoded observations (WSPR/RBN/PSK Reporter/operator/RST/QSO logs) are not calibrated measurements; record source/network/software/station/band/mode/time and activity/geography/threshold bias; absence of spots is not absence of propagation.
- Observations are sparse/biased in places and are not ground truth; comparisons account for sampling/bias and instrument offsets.

### 7.3 Reproducibility and data handling

Saved analyses/claims/exports record inputs, method/provider/model version, geometry, time windows, retrieval time, transformations and limitations sufficient for replay/audit. Historical predictions/observations are never rewritten; superseding records link to earlier versions.

## 8. Comparison and assessment criteria

- **Matching/eligibility:** compare only items with compatible quantity/metric definition, units, reference conditions, frequency/band, geometry/path architecture, space-time overlap, method/observation class and physically compatible scope. Incompatible items are `not comparable`; do not force a numeric comparison.
- **Required documentation:** matching rules, eligibility/ineligibility reasons, sampling/sparsity/bias, uncertainty and reference choice, time/space alignment method and any pre-registered comparison plan/metric.
- **Outcomes:** distinguish `agreement`, `disagreement`, `insufficient evidence` and `not comparable`. Agreement requires consistency within documented combined uncertainty/decision criteria for the matched scope; disagreement requires demonstrable inconsistency beyond stated criteria; insufficient evidence covers sparse/missing/biased/unquantified cases; not comparable covers incompatible scope/metrics.
- No invented universal thresholds/scores: decision criteria are claim/metric-specific and documented; provider/model disagreement is displayed, not averaged away; no single universal propagation score.

## 9. Validation metric definitions and procedures (distinct from Catalog `MET-*`)

- Catalog `MET-*` defines link/reception metrics and boundaries; this framework defines **validation metrics** used to evaluate claims about methods/models/evidence. Validation metric names/records must not reuse or redefine `MET-*`.
- Validation metric record fields: metric name/id (framework register; naming to be finalized with Product Owner), definition, formula/algorithm, units/range, target/claim scope, reference truth description, sample requirements, uncertainty/missing-data handling, caveats and distinctness from related `MET-*` metrics.
- Metric families to define/approve as used:
  - error/bias/dispersion metrics (difference between predicted and reference values: signed bias, absolute error, error distribution/spread) with explicit reference/units;
  - calibration/reliability metrics (observed vs predicted frequency/quantile agreement; uncertainty interval coverage);
  - detection/classification skill metrics (e.g., event hit/miss/false-alarm rates or derived skill scores) for event-detection claims, including false-positive caveats and automatic/user-confirmed status;
  - temporal/lead-time and availability/reliability metrics tied to declared forecast horizon/validation window/path/band.
- Metric formulas/thresholds/significance tests must be defined per approved validation protocol before interpreting results; no universal thresholds or invented performance values. Validation procedures: define claim/metric/reference/scope → freeze protocol → collect paired evidence with eligibility/missingness → compute metrics with uncertainty → independent review → record results/limitations in EVD.

## 10. Scientific review, citation policy and claim-approval workflow

### 10.1 Roles and independence

- **Author/proposer:** prepares claim/EVD/evidence package, verification-scope record, QA and limitations.
- **Independent reviewer:** not the author; separate OpenCode session per `AGENTS.md`/backlog §D.6; receives frozen self-contained package (manifest/SHA-256, scope, evidence, prompt); preferred different model with limitation recorded; no editing reviewed artifacts; no acceptance authority. External ChatGPT/other reviewer only when Product Owner expressly requests.
- **Product Owner:** sole approver of validation claims and framework/policy changes; records explicit decision, scope/conditions, date and status. Reviewer verdicts (`APPROVED`/`APPROVED WITH MINOR FINDINGS`/`REQUIRES CORRECTIONS`) are review outputs, not Product Owner claim acceptance.
- Reviewers must declare independence/conflicts; author self-review/self-certification is not independent validation.

### 10.2 Claim-approval workflow

1. Proposal: claim, method/model/version, scope dimensions (§3), sources/citations, verification scope and evidence package.
2. Author QA/structural checks (EVD fields, links, scope completeness, source resolution, no unsupported claims).
3. Frozen package and self-contained prompt; independent scientific review (findings/severity/evidence/limits/verdict).
4. Findings recorded; corrections/re-review require authorization/traceability; no silent reopening of closed historical decisions.
5. Product Owner decision: `CLAIM-APPROVED-SCOPED`, `CLAIM-CONDITIONAL`, `CLAIM-REJECTED` (or remain proposed/under review); scope/conditions/date/review-due recorded.
6. Publication/use only within approved scope; display limitations/uncertainty/provenance; review/revalidation or retraction/supersession as due.

### 10.3 Review cadence, expiry and changes

Every approved/conditional claim records a next-review/revalidation date or explicit reason if event-based (e.g., source/model version change). Source/model version change, new contradictory evidence or scope extension triggers review; expired/version-stale claims carry `CLAIM-REVIEW-DUE` caveat. Retraction/supersession preserves history and links affected claims/exports.

## 11. Capability assessment application rules (coordination with Catalog §8/§9)

- `CAP-*` identifiers/questions and `EVIDENCE-*` status vocabulary remain owned by Catalog §8/§9. This framework defines how EVD/validation evidence is applied, not new `CAP-*` IDs.
- Each assessed capability cell records: `concept_id`, `capability_id`, scope dimensions (§3.2), `EVIDENCE-*` status, method/source IDs (`MOD`/`OBS`/`SIG`/`EVD` with version/date), evidence type/independence/metrics/limitations, reviewer/date/next review.
- Default remains `EVIDENCE-NOT-ASSESSED`; absence of review is never "unavailable". `EVIDENCE-RESEARCH-ONLY`, `EVIDENCE-PARTIAL`, `EVIDENCE-SUPPORTED`, `EVIDENCE-NONE-IDENTIFIED` (documented search required), `EVIDENCE-NOT-APPLICABLE` (explanation required) retain Catalog §9.1 meanings.
- `CAP-VALIDATION` links to scoped `EVD`/claim statuses; approval of a claim does not auto-populate other cells or imply amateur suitability/implementation/provider/runtime status. `CAP-EDUCATION` links reviewed content (version/reviewer/date) distinct from predictions/validation.
- **Status non-inference:** proposed `CLAIM-*` statuses, `EV-0`–`EV-4` levels and `VERIFY-*` labels do not change Catalog knowledge status (`Established`, `Research-pending`, `Provisional`, `pending`, `research_pending`), and no `EV-*` level implies or assigns an `EVIDENCE-*` capability status. The mapping between `EV-*` evidence levels and `EVIDENCE-*` capability status remains undecided and requires explicit Product Owner decision; it must not be inferred.
- Implementation maturity (`IMPL-*`), Provider Integration Status (`INTEGRATION-*`), provider multiplicity/coverage and runtime freshness (`RUNTIME-*`) remain separate per Catalog §9; no inference across vocabularies.
- No numeric aggregation/universal score of capability cells; provider/model disagreement shown, not averaged away.

## 12. Evidence presentation and product implications

- Every view/export/snapshot carrying evidence states what it shows, time/units/coordinates, source/status, scope, uncertainty (or not supplied) and limitations; missing/unavailable/not-assessed shown explicitly, never zero/none/good.
- Prediction, observation, detection, comparison and explanation are visibly distinguishable by more than color alone; comparisons show matching/eligibility/sparsity/bias and outcome categories; explanations distinguish teaching simplifications from live predictions and show references/review metadata.
- Provenance travels at point of use and through exports/snapshots (source, method/provider/model version, inputs/assumptions, geometry, time windows, retrieval times, transformations, limitations, claim scope/date/review-due caveat).
- Accessibility: text/table alternatives, non-color cues, screen-reader/keyboard access, captions/alt descriptions for visuals; provider disagreement and missing data have textual equivalents.
- Historical snapshots/replays preserve original scope/version/evidence; subsequent revalidation/supersession does not rewrite historical outputs silently.

## 13. Coordination and boundaries with other documents

- **Catalog v1.0:** taxonomy/IDs/roles/status/source register/`MET` remain authoritative; source updates through Catalog §13.2 governance; framework violations are fixed here not by rewriting Catalog/Family docs.
- **Family documents:** apply this framework’s evidence/verification/uncertainty rules within Catalog scope; do not redefine framework vocabularies or invent `EVD`/`MOD` records; family gaps remain open until separately evidenced/approved.
- **Family 07 (`docs/catalog/07-observations-models-and-evidence.md`, planned):** coordinates `SIG`/`OBS`/`MOD`/`EVD`/`MET`/`CAP` instance records, five provenance categories and validation-claim references; framework owns detailed governance, Family 07 owns per-family instance organization within approved governance; no duplicate instance records.
- **`docs/PROVIDER_INTEGRATION.md` (planned):** provider contracts/capabilities/licensing/caching/impl/runtime; framework validation claims may inform provider capability evidence but never imply provider support/integration; provider due diligence not duplicated here.
- **`docs/TECHNICAL_DISCOVERY.md` (planned):** MVP feasibility/selection evidence; framework rules apply to evidence quality there but technical discovery does not create approved validation claims automatically.
- **`docs/FUNCTIONAL_SPECIFICATION.md`, Architecture/ADR/Roadmap (planned):** consume framework requirements; framework does not choose implementation/UI/stack.
- **`docs/PRODUCT_BRIEF.md`:** owns six facets/product requirements; framework implements detailed governance within them without altering product scope/principles.

## 14. Decisions and research register

### 14.1 Decisions approved by the Product Owner (2026-12-28)

1. **Approved:** verification-scope vocabulary (§2.2), `EV-0`–`EV-4` evidence levels (§5.1) and `CLAIM-*` validation statuses (§5.2). Explicitly recorded condition: `CLAIM-*`/`EV-*`/`VERIFY-*` do not change Catalog knowledge status, and no `EV-*` level implies or assigns an `EVIDENCE-*` capability status; the mapping between `EV-*` and `EVIDENCE-*` remains undecided and requires a separate Product Owner decision (§11).
2. **Approved approach:** `EVD` workflow/status fields are represented operationally within Catalog §4.1 `EVD` fields and coordinated with Family 07; no Catalog definitions are changed by this framework. Any detailed operational schema belongs to Family 07/future framework amendment under change control.
3. **Approved:** validation metric register is framework-owned; metric definitions/protocols and any thresholds are claim-specific, documented before interpretation and subject to independent review/Product Owner approval; no universal thresholds or `MET-*` redefinition. Naming conventions may be established under framework change control.
4. **Approved:** every `CLAIM-APPROVED-SCOPED`/`CLAIM-CONDITIONAL` claim records a claim-specific next-review/revalidation date or an explicit event-based trigger (e.g. source/model version change); no fixed default maximum period is invented in this framework.
5. **Approved:** category-5 operational reports (WSPR/RBN/PSK Reporter/operator/RST/QSO logs) may be used only as supporting evidence, never as the sole basis for validation, with required bias/caveat disclosure under §4/§7.
6. **Approved:** framework amendments are proposed with rationale/scope, independently reviewed under the OpenCode-default review workflow (`AGENTS.md`/backlog §D.6; external review optional only at Product Owner request), and explicitly approved by the Product Owner; Catalog source/taxonomy changes still follow Catalog §13 governance. Product Brief OD7 tracking remains external to this document; its evidence vocabulary/validation policy proposals are approved here as recorded in the backlog.

### 14.2 Research/open topics

- R2 scientific reference baseline/source hierarchy specifics and evidence requirements per domain.
- R5 validation feasibility/independent observation availability/metrics by concept/band/path; what “validated” can mean per claim.
- R8 uncertainty representation (provider-supplied vs absent; display/UX research); accessibility validation.
- Coordination details with Family 07 and future Functional Specification/Provider Integration/Technical Discovery.
- No validation results/claims are created or presumed by this framework draft; no thresholds/numeric confidence are asserted without claim-specific protocols/evidence.

## Appendix A — Traceability to PD-EVID-001 gaps (EVID-G-01–EVID-G-13)

| Gap ID | Addressed in section(s) |
| --- | --- |
| EVID-G-01 | §5 (evidence levels/claim statuses), §11 |
| EVID-G-02 | §4 (source credibility/citation/independence) |
| EVID-G-03 | §5.2–5.3, §10 (lifecycle/workflow/approval) |
| EVID-G-04 | §6 (uncertainty/confidence/quality/freshness/coverage) |
| EVID-G-05 | §8 (comparison/assessment criteria) |
| EVID-G-06 | §9 (validation metric definitions, distinct from `MET`) |
| EVID-G-07 | §2.2, §4.3 (verification-scope vocabulary) |
| EVID-G-08 | §11 (CAP/EVIDENCE application rules) |
| EVID-G-09 | §4, §10 (citation/reviewer independence/review workflow) |
| EVID-G-10 | §2.1, §3, §10, §12 (class separation/presentation) |
| EVID-G-11 | §13 (Family 07/coordination) |
| EVID-G-12 | §3.2–3.3 (complex/time-dependent path scope) |
| EVID-G-13 | §14 (decisions/research register) |

## Appendix B — Draft QA / claim package checklist

- [ ] Claim/EVD IDs, linked `CON-*`/`MOD-*`, claim text and scope dimensions complete (§3).
- [ ] Sources/citations/versions/roles/verification scope/licensing recorded; no unregistered source treated as Catalog-registered (§4).
- [ ] Method/model version/inputs/assumptions/scope/limitations/amateur-suitability status recorded (§7.1).
- [ ] Evidence class/provenance/category-5 caveats/independence/disagreement recorded (§4, §7).
- [ ] Uncertainty/confidence/quality/freshness/coverage separated; no fabricated numbers (§6).
- [ ] Comparison/eligibility/outcome/sparsity/bias documented where applicable (§8).
- [ ] Validation metric/protocol defined; distinct from `MET-*`; no invented thresholds (§9).
- [ ] Independent review in separate session, findings/severity/limits/verdict recorded; author QA not proof (§10).
- [ ] Product Owner decision/status/scope/date/review-due recorded with history; no reviewer self-acceptance (§5.2, §10).
- [ ] Presentation/export/snapshot fields and accessibility alternatives included (§12).

## Appendix C — References

- `docs/PRODUCT_BRIEF.md` §4.4, §8, §15.
- `docs/PROPAGATION_CATALOG.md` §1.3, §4.1–4.4, §6, §7, §8, §9, §11–§13.
- `docs/PROJECT_BACKLOG.md` §D.6, §F (`PD-EVID-001`–`PD-EVID-003`).
- `docs/INDEPENDENT_REVIEW_TEMPLATE.md`; `AGENTS.md`.
- `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md`.
- `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md`.
- `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md`; `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`; `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (Family 01 v0.4); `docs/catalog/02-troposphere-and-atmosphere.md` (Family 02 v0.2); `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`.
- Historical Phase 2.3 audit/remediation records: `docs/drafts/PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md`, `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md`, `docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` (no separate Phase 2.3.8 file exists in the repository; Phase 2.3.8 cleanup is recorded in Catalog/backlog documentation).

## Appendix D — Document revision history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-28 | Draft for review | Initial Scientific Evidence Framework draft under `PD-EVID-002`; proposed vocabularies/rules marked [Proposed]; no validation results or instance records | `PD-EVID-001` approved outline; `PD-EVID-002`; Product Brief/Catalog |
| 0.2 | 2026-12-28 | Final framework document — accepted by Product Owner 2026-12-28 | Applied `PD-EVID-003` minor findings: R-01 path-architecture/`CON-PATH-*` separation in §3.2; R-02 status non-inference rule in §11/§14.1; R-03 availability vs `EVIDENCE-NOT-ASSESSED` clarification in §6; R-04 reference corrections in Appendix C; added revision history; recorded Product Owner approval of the §14.1 vocabularies/decisions (VERIFY labels, EV levels, CLAIM statuses, EVD/metric register/cadence/category-5/change-control decisions) and removed pending-[Proposed] labels accordingly; no validation results, no Catalog/Product Brief changes | `PD-EVID-003` independent review report; Product Owner authorization for v0.2 editorial revision and approval of §14.1 decisions 2026-12-28 |
