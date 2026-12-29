# PD-PROV-001 — Provider Integration Discovery and Due-Diligence Plan

> **Task:** `PD-PROV-001` — Provider integration discovery and due-diligence plan  
> **Epic:** EPIC-03 — Provider Integration  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-29 — submitted in `REVIEW` for Product Owner approval of the plan approach; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “commitea y pushea, y sigamos con PD-PROV-001” on 2026-12-29, after Family 07 v0.2 acceptance was committed and pushed as `c0ac2f2`.  
> **Dependencies:** None.  
> **Deliverable:** Reviewable provider discovery and due-diligence plan and checklist for the planned `docs/PROVIDER_INTEGRATION.md`; this task does **not** create that strategy document.  
> **Authority:** `docs/PRODUCT_BRIEF.md` (Draft for Product Owner Approval); `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy, linked entities, status vocabularies and source governance); `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 (accepted); `docs/README.md` (documentation index/source of truth for existence status); `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D.6 and §G. No authoritative document was modified by this task.  
> **Scope boundary:** Discovery/planning only. No provider is selected, endorsed or declared supported; no provider dossier with unverified claims is created; no technology stack, architecture, dependency, application code, MVP or provider-contract implementation is decided. Independent review is **not mandatory** for `PD-PROV-001` under backlog §D.6; Product Owner approval of the plan approach is required before `PD-PROV-002`.

## 1. Purpose and boundary of this task

This task reviews the existing authoritative baseline and defines a reviewable plan for provider discovery, capability declaration and due diligence supporting the planned `docs/PROVIDER_INTEGRATION.md` (to be drafted under `PD-PROV-002`) and its due-diligence evaluation and independent review (`PD-PROV-003`).

The plan covers:

1. **Provider categories** and the capability-declaration expectations that candidate providers/sources must eventually satisfy;
2. **Due-diligence dimensions and checklist** covering verified access, licensing/terms, caching/redistribution/export rights, coverage, latency, history, stability, costs and associated provenance, quality, privacy/security and lifecycle questions;
3. **Evaluation approach** for evidence-based, criterion-by-criterion assessment without numeric scores, rankings, selection or endorsement;
4. **Status/attribute separation** preserving Catalog `INTEGRATION-*`, `RUNTIME-*`, `EVIDENCE-*`, `IMPL-*`, knowledge status, provider multiplicity/coverage and provider health as independent concepts;
5. **A proposed outline and handoff plan** for `PD-PROV-002` / `PD-PROV-003` and a **gap/open-questions register**.

Out of scope and explicitly not performed:

- Creating `docs/PROVIDER_INTEGRATION.md`, `docs/TECHNICAL_DISCOVERY.md` or any other planned document;
- Identifying, naming, researching or evaluating specific candidate providers/sources, creating provider dossiers, testing provider access, fetching provider documentation/terms/URLs or declaring provider fitness;
- Declaring any provider supported, selected, recommended for selection or integrated; changing Catalog `INTEGRATION-*`/`RUNTIME-*` or any other status vocabulary or source register;
- Selecting an MVP, technology stack, architecture, libraries, dependencies, protocols or implementation approach; writing application/provider code;
- Changing Catalog, Product Brief, Scientific Evidence Framework, Family Documents, AGENTS or LICENSE;
- Providing legal advice; licensing/terms compatibility requires legal review.

Method and evidence limits: this plan is derived from the repository's authoritative documents only. No external web search, provider access test, legal review or primary-source verification was performed. Product Brief labels (`[Confirmed]`, `[Recommendation]`, `[Open]`, `[Research]`) are preserved; recommendations and open questions are not promoted to confirmed decisions.

## 2. Inputs reviewed

- **Product Brief:** §0.1–§0.2 authority/companion-document boundaries; §1.3 non-goals; §2.1 contributor needs; §4.1/§4.4 linked entities and independent status facets; §5 complex paths; §6 scope/honest coverage; §7–§8 product capabilities, evidence classes and presentation rules; **§9 provider integration philosophy**; §10 education/visual rules; §12 MVP/philosophy and selection criteria; §13 non-functional requirements; §14 principles, constraints and provisional non-goals; §15 assumptions A2/A3, open decisions (especially OD4/OD5/OD6/OD8/OD11/OD12) and research topics **R3/R7** (plus related R8/R9/R10).
- **Catalog v1.0:** §1.2–§1.3 authority/non-equivalence; §4.1–§4.4 linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`); §5 relationships; §7 value-origin/evidence categories and category-5 caveats; §8 capability assessment methodology; **§9 independent status vocabularies** (including §9.3 Provider Integration Status, §9.4 runtime availability/freshness, §9.5 six facets); §10–§12 knowledge status, uncertainties and source register; §13 source/citation/governance rules.
- **Scientific Evidence Framework v0.2:** evidence-class separation, verification-scope honesty, provenance, uncertainty/quality/freshness separation, missing/unknown handling, comparison criteria, claim-approval governance and its explicit boundary that provider contracts/due diligence are owned by the planned `PROVIDER_INTEGRATION.md`, not by the framework.
- **Documentation index:** `docs/README.md` source-of-truth table and planned-document scopes for `docs/PROVIDER_INTEGRATION.md` and `docs/TECHNICAL_DISCOVERY.md`; existing accepted Family 06/07 documents as reference boundaries.
- **Backlog and governance:** `docs/PROJECT_BACKLOG.md` §D (statuses, execution governance, §D.6 independent-review applicability including `PD-PROV-003` but not `PD-PROV-001`), §G (`PD-PROV-001`–`PD-PROV-003`), downstream `PD-DISC-002`/`PD-DISC-003`/`PD-DEV-001`; `AGENTS.md` provider-independence, evidence, licensing and stage rules.

## 3. Existing baseline the plan must inherit and not contradict

### 3.1 Confirmed Product Brief requirements and constraints

These are binding inputs; this plan does not redefine them:

- **Provider independence and common contract:** providers are independent components with a common contract and provider-owned internals; adding, replacing, updating, disabling or removing a provider must not require changes to unrelated providers or the application core [Product Brief §9, §14.1 principles 1–2; Confirmed].
- **Capability declaration and explicit unsupported requests:** capabilities are declared per mechanism/phenomenon/mode/path type/band/region/time range and quality/scope; unsupported requests are explicit [§9; Confirmed]. The plan operationalizes this as a due-diligence expectation, not a new Catalog vocabulary.
- **Tolerance of degraded providers:** unavailable providers, partial results, timeouts, rate limits and malformed data are tolerated while remaining information continues; live/cached/stale/partial/failed/unavailable states are explicit; no silent fallback or source mixing [§9, §13.3, §14.1 principle 3; AGENTS].
- **Provenance and reproducibility:** provenance, timestamps, source identity, quality, versions and limitations are preserved in data, visuals, exports and snapshots; historical predictions are not rewritten [§8, §9, §13, §14.1 principle 4; Confirmed].
- **Evidence-class separation:** prediction, observation, detection, comparison/assessment, explanation and validation remain distinct; no status facet implies another [§4.4, §8, §12.1; Confirmed].
- **Open-source/GPL-3.0 constraint:** GPL-3.0 licensing and compatible dependencies/contributions; provider data/model terms may restrict caching, export, bundling or redistribution and require legal review; separate license/attribution distinctions are needed for code, content, data and models [§13, §14.1 principle 11, §14.3; Confirmed constraints].
- **No premature technology/MVP decisions:** no stack, architecture, dependencies or MVP are selected in this phase [§0.1, §12.1, §14.1 principle 11; AGENTS current-stage rules].

### 3.2 Recommendations, research topics and open decisions (not promoted)

The plan must preserve these as recommendations/open/research until Product Owner decision:

- **Recommendations:** no silent fallback/source mixing/implied endorsement [§9]; progressive provider categories [§9]; the planned `PROVIDER_INTEGRATION.md` owns provider lifecycle, caching/offline behavior, credentials/privacy, licensing/attribution, health/diagnostics, conformance testing and extension model [§9, §0.2]; local-first/offline, privacy-by-default, diagnostics and offline-state honesty [§13, §14.2].
- **Research:** candidate providers/sources are not declared supported; access, licensing, coverage, accuracy and fitness require due diligence [§9; Research]. **R3** requires verified access, licensing/terms, caching/redistribution, coverage, latency, history, stability and costs, with provider dossiers. **R7** requires a legal-compatibility matrix for providers, content, maps/terrain, orbital data and user data (including location/callsign privacy). R8/R9/R10 concern uncertainty representation, performance/data-volume feasibility and MVP selection evaluation.
- **Open decisions:** **OD5** provider strategy/default set (curated defaults subject to due diligence; extension seam; no unsupported claims); **OD6** which deterministic capabilities live in product vs providers; **OD8** exact license wording (`GPL-3.0-only` vs `or-later`) and contribution policy; **OD11** public provider/content extension model/timing; **OD12** offline/data retention and user-data lifecycle; **OD4** exact detection scope; **OD1** MVP selection; Product Brief remains **Draft for Product Owner Approval**; A2/A3 remain unvalidated.

### 3.3 Independent status vocabularies and non-inference (Catalog §9)

The plan must keep these exact Catalog vocabularies independent; no value in one may be inferred from another:

| Facet / vocabulary | Exact values | Provider-plan implication |
| --- | --- | --- |
| Knowledge status (Catalog §10.1/§10.2) | `Established`, `Scope-limited`, `Provisional`, `Research/contested`, `Research-pending` (`research_pending`); plus `pending` source gap | Provider inclusion/use never changes catalog knowledge status; due diligence is not scientific validation |
| Evidence / capability status (§9.1) | `EVIDENCE-SUPPORTED`, `EVIDENCE-PARTIAL`, `EVIDENCE-RESEARCH-ONLY`, `EVIDENCE-NONE-IDENTIFIED`, `EVIDENCE-NOT-ASSESSED`, `EVIDENCE-NOT-APPLICABLE` | Provider outputs do not imply capability evidence; no cell changes without SEF-governed review |
| Implementation maturity (§9.2) | `IMPL-CATALOG-ONLY`, `IMPL-EXPERIMENTAL`, `IMPL-SUPPORTED`, `IMPL-DEPRECATED`, `IMPL-NOT-ASSESSED`, `IMPL-NOT-APPLICABLE` | External provider availability is not implementation maturity of the product |
| **Provider Integration Status (§9.3)** | **`INTEGRATION-NONE`, `INTEGRATION-CANDIDATE`, `INTEGRATION-INTEGRATED`, `INTEGRATION-NOT-ASSESSED`, `INTEGRATION-NOT-APPLICABLE`** | Only these values; **there is no `INTEGRATION-MULTIPLE` status**; provider multiplicity, coverage and overlapping capabilities are separate attributes on provider/source records |
| Runtime availability/freshness (§9.4) | `RUNTIME-LIVE`, `RUNTIME-CACHED`, `RUNTIME-STALE`, `RUNTIME-PARTIAL`, `RUNTIME-FAILED`, `RUNTIME-UNAVAILABLE`, `RUNTIME-NOT-ASSESSED`, `RUNTIME-NOT-APPLICABLE` | Runtime state is per request/result/observation and independent of integration status |
| Six Product Brief facets (§4.4; Catalog §9.5) | Catalog inclusion, explanation availability, observation capability, event-detection capability, prediction capability, scientific validation | Each is independent; none implies integration, implementation or runtime status |

Missing/unknown/not-collected evidence must be shown as missing/unknown/`not assessed`, never as zero, “none”, “good” or “supported”. Provider multiplicity/coverage/overlap must not be encoded as `INTEGRATION-MULTIPLE` or another invented status; they are separate attributes with their own scope/date/evidence.

### 3.4 Evidence classes, provenance, quality and presentation

- **Five provenance categories (Catalog §7):** `Direct measurement`; `Scaled or interpreted measurement parameter`; `Derived quantity`; `Model-generated estimate`; `Reported / Decoded Operational Observation`. Every stored value/record must carry one category and processing lineage; category 5 (WSPR/RBN/PSK Reporter spots, operator/RST reports, QSO logs) is not calibrated measurement, and absence of spots/reports never proves absence of propagation.
- **Semantic presentation requirements (Product Brief §8; accepted SEF):** prediction results state method/provider/version, scope, time, inputs/assumptions, uncertainty (or “not supplied”) and limitations; observations state source, observation/retrieval time, location/scope, quality/freshness, bias/caveats; detections state method/version, supporting evidence, time/space scope, confidence/uncertainty, false-positive caveats and automatic/user-confirmed status; comparisons state matching rules, eligibility, sparsity/bias and distinguish agreement/disagreement/insufficient evidence/not comparable. Provider-supplied uncertainty is preserved; no numeric confidence or provider quality score is fabricated.
- **Complex-path scope:** provider/result declarations must identify whether output applies to the whole path, a segment, a region/volume or a time interval; moving-object/ephemeris/location/time-frame/error context and UTC/time semantics are part of scope/provenance.
- **Reproducibility and provenance:** saved analyses and exports retain provider/source version, data vintage, retrieval time, inputs, transformations and limitations; historical outputs are not rewritten.
- **No provider endorsement:** provider identity/attribution must be visible; display/use of a provider source does not imply endorsement or validation.

### 3.5 Document-ownership boundaries

| Topic | Authoritative owner / status | Role of this plan |
| --- | --- | --- |
| Provider categories, contract expectations, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline, health/error semantics, credentials/privacy, conformance, evaluation, extension model, candidate dossiers once researched | `docs/PROVIDER_INTEGRATION.md` — **planned, not yet created** (draft under `PD-PROV-002`) | This plan defines discovery/due-diligence process/checklist and proposed outline; does not create the strategy |
| Technical/provider feasibility evidence for MVP/architecture readiness | `docs/TECHNICAL_DISCOVERY.md` — **planned, not yet created** (`PD-DISC-002`) | This plan defines provider due-diligence inputs; it does not perform technical feasibility or select MVP/stack |
| Scientific evidence/validation governance | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 — accepted | Provider due diligence must not redefine SEF vocabularies or claim scientific validation |
| Catalog taxonomy/entities/status/source register | `docs/PROPAGATION_CATALOG.md` v1.0 — canonical baseline | Exact status vocabularies/entities are inherited, not redefined; no new instance records or source keys created here |
| Product scope/principles/decisions | `docs/PRODUCT_BRIEF.md` — Draft for Product Owner Approval | Requirements/OD/R items are referenced, not resolved; Product Owner remains decision authority |

## 4. Provider categories and capability-declaration expectations

### 4.1 Provider categories (Product Brief §9; progressing progressively)

These categories are the Product Brief's recommended product-level grouping, not Catalog namespaces or claims of provider availability. A candidate provider/service may span several categories; category assignment is not an integration-status claim.

| Category | Typical provider outputs / example evidence class | Catalog / SEF touchpoints | Due-diligence focus |
| --- | --- | --- | --- |
| **Prediction methods/engines** | Model/forecast/climatology/nowcast output (model-generated estimate; class 4) | `MOD`-type declarations, linked concepts, `EVD` scope; SEF validation/claim rules | Method/version/inputs/assumptions/validity; model vs physical applicability; service-design vs amateur suitability; uncertainty; validation evidence and limitations |
| **Observation feeds** | Measurements, derived parameters, operational reports (classes 1–3, 5); `OBS`/`SIG`-type context | `OBS`/`SIG` fields (source, method, lineage, coverage, latency, calibration, terms); Family 07 boundaries | Verified access/terms, calibration/quality/bias, coverage/cadence/latency, retrieval vs observation time, category-5 caveats, persistence/archive |
| **Detection methods** | Derived event/condition assertions with supporting evidence (detection is not measurement/validation) | `CAP-DETECTION`/`EVD`-relevant evidence; SEF detection/validation distinctions; OD4 open | Method/version, supporting evidence, spatial/temporal scope, false positives, uncertainty/confidence, human vs automatic status, evidence provenance |
| **Environmental/geospatial datasets** | Terrain/elevation, land use/clutter, weather/space-weather, geomagnetic, ionospheric maps/products (classes 1–4 depending on product) | `OBS`/`SIG`/`MOD`/`ENV` context; Catalog source/status rules | Spatial/temporal resolution/coverage, datum/coordinate/time frame, update cadence/archive, licensing/redistribution/offline rights, attribution |
| **Astronomical/orbital data** | Ephemerides, orbital elements, Sun/Moon/body geometry (derived/model/operational products) | `OBS-ORBIT-EPHEMERIS`/`SIG-ORBIT-EPHEMERIS` seed context; Catalog §7.4 operational caveats | Time scale/frame, accuracy/age/covariance limits, update cadence, license/terms, historical/current distinction, complex-path scope |
| **Station/site data** | Station coordinates/elevation, equipment/antenna/site context (not necessarily public or provider-supplied) | Future station/site context; provenance/privacy rules | Privacy/location exposure, user ownership/consent, accuracy/source/date, export/retention, license |
| **Content sources (potential)** | Educational/reference/auxiliary content under same provenance/attribution rules | Content/citation/review requirements; not scientific data unless categorized | Authorship/review/version, license/attribution, non-promotional/independence, distinction from catalog/SEF authority |

No candidate provider is named in this task. No `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance record is created; future linked-entity records require separate governance (Family 07/Scientific Evidence Framework).

### 4.2 Capability-declaration expectations (due-diligence requirements for provider dossiers)

Every candidate provider/source declaration must be recorded with evidence and verification state; **declared** is not **verified** until evidence is checked. A dossier must cover, as applicable:

1. **Identity and contact:** provider/service name, owning institution/legal entity, version/service identifier, public documentation/contact, date/status of record, conflict-of-interest declaration.
2. **Category and role:** one or more §4.1 categories; whether the provider supplies raw data, processed/derived data, models, predictions, detections or content; distinction between provider operator and upstream data owner.
3. **Capability scope:** declared mechanisms/phenomena/modes/path types/bands/frequencies/regions/geomagnetic contexts/time ranges/qualities and output quantities; supported vs unsupported requests explicit; known gaps and limitations. Mapping to Catalog `CON-*`/entity namespaces is a reference, not an automatic record creation or validation claim.
4. **Method and inputs/outputs:** method/model/product type, required inputs, assumptions, units, coordinate/time reference (UTC canonical; issue/valid/observed/retrieved times), spatial/temporal resolution, deterministic vs statistical/climatological/nowcast/event-driven nature, and whether output is whole path/segment/region-volume/time interval.
5. **Provenance and lineage:** source institution/network, original measurement/processing chain, algorithm/software/version, transformations, retrieval timestamp, upstream data license and attribution, historical vs current operational status.
6. **Quality, uncertainty, bias and limitations:** provider-supplied quality flags/uncertainty or “not supplied”; calibration status; known bias/sparsity/coverage gaps; category-5 operational-report caveats; validation evidence and its scope/independence (never assumed from marketing or existence).
7. **Coverage and history:** spatial/regional/band/path/time coverage, resolution, update cadence/latency, history depth/archive availability, latency from observation to availability, historical status changes.
8. **Access:** authentication mechanism, credentials/registration process, API/data access formats, rate limits/quotas, test-access availability, terms/prohibitions relevant to intended product use; actual access test result if authorized (not performed in this task).
9. **Licensing/terms/attribution:** terms of service, code/content/data/model licenses, attribution/citation requirements, caching/offline/export/bundling/redistribution rights and restrictions, derivative-work/redistribution conditions, termination/audit/sublicense clauses, separate asset-license registry entry.
10. **Operational behavior:** availability/SLA observed or stated, error formats, timeouts/partial responses/malformed data behavior, deprecation/change-notice policy, maintenance windows, known outages/stability history and support status.
11. **Costs/commercial:** pricing tiers, quota overages, paid features, renewal/termination cost exposure, budget/commitment implications; no purchase commitment is made by this plan.
12. **Privacy/security:** personal data/location/callsign/telemetry handling, credential storage/privacy requirements, untrusted payload handling, no executable code downloaded silently, no secrets in diagnostics or repository artifacts.
13. **Reference links/evidence metadata:** official URLs/document titles/versions/publication or access dates, applicable clauses/sections, retrieval date, reviewer and verification status; if not verified, record `unknown / not verified`.

## 5. Due-diligence checklist

Each check is recorded with a check ID, evidence reference (document/URL, version, retrieval date, clause/field), assessment result (proposed working fields: `Evidence not collected`, `Evidence recorded — verification pending`, `Verified`, `Not applicable`, `Blocked — reason`), limitations/conflicts, reviewer and next action. These are due-diligence workflow fields, **not** Catalog status values; they do not replace `INTEGRATION-*`, `RUNTIME-*`, `EVIDENCE-*` or `IMPL-*`.

| ID | Due-diligence dimension | Required checks / questions | Required evidence and record | Red flags / escalation |
| --- | --- | --- | --- | --- |
| **DD-01** | Provider/source identity and contact | Who owns/operates the service? Legal entity, official site/contact, version, status/conflicts, independence from Propagation Desk | Official about/contact/terms page, version/date, provenance record, conflict declaration | Ambiguous ownership; impersonation; undisclosed affiliation/commercial interest; no authoritative source |
| **DD-02** | Verified access | Can the provider actually be accessed for the intended use? Auth/registration, API/data access, test request/response, limits, availability | Access test date/method/result (if authorized), auth/requirements documentation, status/health page, error samples; no credentials stored in repo/report | Cannot obtain lawful access; undocumented/restricted access; access only via unapproved workaround; credentials required in unsafe way |
| **DD-03** | Licensing and terms | What licenses govern code, content, data and model outputs? Attribution, modification, derivative works, redistribution, commercial/operational restrictions, liability, termination | License texts/ToS URLs with version/access date, clause notes, asset-license registry entries (code/content/data/model), open questions for legal review | Missing/unclear license; terms prohibit required use; attribution impossible; uncontrollable redistribution; legal incompatibility risk |
| **DD-04** | Caching, offline, export and redistribution rights | Are caching, offline storage/packs, export/report use, snapshot sharing, bundling and redistribution allowed? Retention/expiry limits? | Terms clauses per use mode; explicit permissions/restrictions; product-scope mapping; conditional risks | Terms forbid a product-required use; caching/offline ambiguous; export restrictions not enforceable/exposed; retention conflict |
| **DD-05** | GPL-3.0 compatibility and asset license separation | Is integration compatible with GPL-3.0 and compatible dependencies/contributions? Separate code/content/data/model licenses and attribution? OD8 wording open? | Legal compatibility checklist/matrix (R7), license-compatibility notes, separate asset registry, legal-review flag where needed; do not treat as legal opinion | Incompatible/unknown license; viral/attribution conflict; mixed assets under one assumed license; unresolved OD8 affects compatibility analysis |
| **DD-06** | Provenance and attribution | Source institution, upstream owner, version/date, retrieval time, transformations, citation/attribution format, historical vs current status | Provenance record template, citation format, source identity/version anchor, transformation log; no unverifiable provenance claims | Unattributed data; hidden upstream source; version/date unknown; historical treated as live |
| **DD-07** | Coverage and scope | Geographic/regional/geomagnetic/band/frequency/mechanism/mode/path-type/time coverage, resolution, gaps, unsupported requests | Coverage matrix per declared dimension, documented scope/limitations, explicit unsupported list, verification notes | Broad/unsupported claims; hidden regional/band gaps; ambiguous applicability; claims contradicted by docs |
| **DD-08** | Capability and quality | Does declared capability match evidence? Outputs/inputs, method type, calibration, quality flags, uncertainty, known bias, validation evidence and scope | Capability declaration table, method documentation, quality/bias/uncertainty notes, independent/references validation evidence; mark “not supplied/not assessed” | Marketing claims without method/evidence; no uncertainty/limitations; service-design model presented as amateur-validated; category-5 reports treated as calibrated measurement |
| **DD-09** | Latency and freshness | Cadence, delivery latency, time units/time scales, issue/valid/observed/retrieved times, stale/partial behavior | Stated/observed schedule/latency, timestamp examples, update/status history; supported offline/cached metadata | Undefined timestamps/latency; stale data indistinguishable from live; time-zone/time-scale ambiguity |
| **DD-10** | Stability, reliability and lifecycle | Uptime/SLA, outage/maintenance history, breaking-change policy, deprecation notice, long-term availability/support | Public status/history, SLA/terms, changelog/deprecation policy, version/change samples; uncertainty declared | No notice policy; frequent breaking changes/outages; single point of failure; abandoned project/service |
| **DD-11** | Costs and quota | Free/paid tiers, subscription/fees, API quotas/rate limits, overage costs, renewal/termination, budget exposure | Pricing/limits documentation with date, expected usage assumptions (no purchase commitment), cost-risk note | Unbounded/opaque cost; restrictive quota incompatible with scope; license fee blocks use; no cheap exit |
| **DD-12** | Privacy, security and credentials | User location/callsign/personal data handling, telemetry/tracking, credential requirements/storage, untrusted input/external payload handling, no silent executable download | Privacy policy/terms summary, credential-flow/security requirements, data-flow notes, redaction/minimization checklist; no secrets in files | Location/callsign exposure; hidden telemetry; plaintext/unbounded credentials; executable downloads; unsafe untrusted input handling |
| **DD-13** | Error/degraded semantics and non-fallback | Timeout, rate-limit, malformed, partial, unavailable behavior; explicit runtime states; no silent fallback/source mixing | Documented/tested error behavior, mapping to `RUNTIME-*` states, diagnostics expectations, no-fallback rule | Silent substitution/mixing; failure indistinguishable from valid/empty; errors leak secrets; rate limits not respected |
| **DD-14** | Scientific validity and limitations | What evidence supports model/data/claims? Independence, scope, validation status, limitations, operational vs research status; no validation inferred from provider presence | Evidence references with scope/date/limitations; distinction between vendor claim, independent source and SEF-governed validation claim; open gaps | Unsupported scientific claims; scope overreach; vendor-only validation; no limitations; conflation of catalog inclusion or availability with validation |
| **DD-15** | Formats, units and time semantics | Data/model formats/schema/version, units, coordinates/time frames, UTC/issue/valid/observed/retrieved semantics, malformed-data handling | Format/schema samples/docs, units/time/coordinate notes, example payload/metadata, schema/version change note | Undefined units/time frames; undocumented schema changes; malformed data handling unclear; UTC/valid-time ambiguity |
| **DD-16** | Provider independence and contract testability | Can provider be added/replaced/disabled without core/unrelated changes? Clear contract/fixtures/conformance approach? Provider-owned internals respected? | Contract facet checklist, fixture/recorded-sample feasibility, attribution/conformance test notes; no stack/dependency choice | Core/provider-specific coupling; no reproducible fixtures; unclear contract boundary; dependency requires unrelated changes |
| **DD-17** | History, archive and reproducibility | Historical depth, archive/retrieval availability, saved-analysis provenance/versioning, offline-vs-current labeling, data-volume/lifecycle implications | Archive policy/coverage, version/retrieval metadata samples, storage/export constraints, dated offline notes; OD12 open | No history/versioning; historical availability unstated; offline data undated; retention/volume limits incompatible with reproducibility |
| **DD-18** | Change notification and revalidation | How terms/license/API/coverage/cost/version changes are notified; review triggers; contact for changes; revalidation evidence | Change/status communication channels, version/notice policy, revalidation checklist/triggers | No notice channel; terms change without notice; stale due-diligence record; no revalidation mechanism |
| **DD-19** | Support, documentation and community | Quality of official docs, support channels, issue response, community/maintenance signals (with limitations) | Documentation links/versions, support/contact info, observed maintenance status/date | No usable docs/support; abandoned/undocumented service; reliance on unofficial methods |
| **DD-20** | Independence, attribution, non-endorsement | Attribution/trademark/branding requirements; no implied endorsement; separation of provider identity from product recommendation; conflict disclosure | Attribution/branding clauses, non-endorsement statement, citation format, conflict/independence record | Required branding implying endorsement; attribution conflict; undisclosed sponsorship/conflict |
| **DD-21** | Exit, removal and user continuity | What happens if provider removed/disabled/discontinued? Export/user data accessibility, migration/archival constraints, no silent fallback | Terms/governance clauses on termination/data access, removal/export notes, migration risks | Data lock-in/no export; abrupt termination risk; removal makes saved analyses non-reproducible; required fallback conflicts with rules |

Mandatory coverage for every provider considered: DD-01–DD-18 and DD-20–DD-21 unless clearly `Not applicable` with reason; DD-19 recorded with limitations. No candidate provider may be treated as verified until every critical item has evidence and any legal/licensing or privacy/security blocker is resolved or explicitly escalated to the Product Owner. Unresolved items remain `unknown / not verified`; they are not inferred or rounded up.

## 6. Evaluation approach

The evaluation approach is proposed for Product Owner approval and must not select or rank providers as a product decision.

1. **Evidence-first, criterion-by-criterion:** complete the §5 checklist per candidate/source scope with citations (document/clause/version/access date) and recorded verification state. Separate provider declarations from independently checked/observed evidence; never present one as the other.
2. **No numeric scores, weighted rankings, confidence fabrication or leaderboards:** do not aggregate heterogeneous dimensions (licensing, coverage, latency, quality, cost, stability) into a universal score. Report per-criterion evidence, gaps, risks and trade-offs; use qualitative descriptions and explicit uncertainty/limitations. If a future Product Owner requests a comparison matrix, show criteria separately and do not hide gaps via averaging.
3. **Scope binding:** evaluate against the declared intended product scope (categories, mechanisms/paths/bands/regions/time ranges/quality) and Product Brief §12.3 criteria (credible prediction, observation and environmental/context source with access, licensing, caching/redistribution rights, coverage, latency and stability). A provider may be adequate for a narrow scope and inadequate/unknown for another; no global “best provider” conclusion.
4. **Gate/readiness structure (proposed):**
   - **Gate A — eligibility and hard constraints:** identity/ownership clear; lawful access path; license/terms compatible with intended use and GPL-3.0 constraints (conditional on legal review/OD8); privacy/security and caching/export/offline blockers identified; no Go/No-Go decision by OpenCode.
   - **Gate B — evidence sufficiency:** required §5 dimensions have traceable evidence or explicit unresolved gaps; unsupported/limits recorded; no critical unverified claims presented as facts.
   - **Gate C — capability/scope/technical validation:** declared capabilities mapped to evidence and scope; reproducibility, contract-test/fixture feasibility and degraded-state semantics assessed; remaining risks/limitations listed.
   - **Gate D — independent review and Product Owner decision:** `PD-PROV-002` strategy draft and due-diligence findings go through `PD-PROV-003` independent review; recommendation only; Product Owner decides selection/status/next steps.
5. **Recommendation outputs (non-binding):** for each candidate scope, record a clear recommendation to the Product Owner such as “proceed to strategy/contract planning with conditions”, “hold pending specific evidence/legal review”, or “do not pursue for this scope”, with reasons/evidence/gaps. These are advisory working phrases for the due-diligence record, not new Catalog status values and not provider support claims. Only the Product Owner may accept a provider strategy/decision; Catalog `INTEGRATION-*` values are assigned only per Catalog governance with recorded evidence/decision (never inferred from a dossier alone).
6. **Legal/licensing and privacy escalation:** legal review is required where terms/licenses are ambiguous or restrict caching/export/offline/bundling/redistribution; privacy/security concerns (location/callsign exposure, credentials, telemetry) are escalated. This plan is not legal advice and does not resolve OD8. If legal compatibility cannot be established, the candidate remains unverified/conditional and cannot be treated as supported.
7. **Independence/conflicts:** disclose provider relationships/sponsorship/conflicts; reviewers do not treat provider documentation/marketing as independent validation; independent review is required for the strategy in `PD-PROV-003`.
8. **No commitment:** evaluation creates no purchase, contract, API usage commitment, provider integration or public endorsement. External test access occurs only if separately authorized and within provider terms.
9. **No source mixing/averaging:** provider disagreement, partial coverage, stale/failed states and limitations remain visible; no averaging of provider estimates or silent fallback; missing provider results are shown as unavailable/not assessed.

## 7. Status and attribute separation (required display model)

The strategy and product must maintain the following distinct fields/behaviors; table is a design requirement for future `PROVIDER_INTEGRATION.md`/product behavior, not implementation design:

| Concept | Source/owner | Separation rule |
| --- | --- | --- |
| Provider Integration Status | Catalog §9.3 (`INTEGRATION-NONE`, `INTEGRATION-CANDIDATE`, `INTEGRATION-INTEGRATED`, `INTEGRATION-NOT-ASSESSED`, `INTEGRATION-NOT-APPLICABLE`) | Only these values; no `INTEGRATION-MULTIPLE`; not derived from runtime/evidence/implementation/coverage |
| Provider multiplicity | Separate attribute on provider/source records (count/listing of providers) | Count/list providers separately; never a status value; multi-provider coverage does not imply integration/validation |
| Provider coverage / capability overlap | Separate attribute/declaration per scope (concept/mechanism/path/band/region/time/quality) | Display declared coverage/overlaps with scope/evidence/limitations; do not collapse into status or universal score |
| Provider health / runtime availability/freshness | Catalog §9.4 `RUNTIME-*` per request/result/observation | Shown separately as live/cached/stale/partial/failed/unavailable/not assessed; never inferred from integration status; cached/stale labeled |
| Capability evidence status | Catalog §9.1 `EVIDENCE-*` | Independent of provider integration and availability; provider output does not change capability cell without governed review |
| Implementation maturity | Catalog §9.2 `IMPL-*` | Independent; external provider availability does not imply product implementation |
| Catalog knowledge status | Catalog §10.1/§10.2 | Independent; provider use does not establish scientific validity |
| Quality, uncertainty, limitations | Provider-supplied or documented derived values, SEF rules | Separate from availability/freshness/coverage; no fabricated numeric confidence; missing/not supplied explicit |
| Provenance/timestamps/source identity | Product-level confirmed requirement | Always carried in data/visuals/exports/snapshots; source/provider version/retrieval time preserved |

Illustrative wording (not real provider records): “Provider A and Provider B both declare coverage of capability X for scope S (multiplicity = 2; per-provider scope/limitations recorded); Provider A result is `RUNTIME-LIVE`, Provider B `RUNTIME-STALE`; integration status is `INTEGRATION-INTEGRATED` for Provider A only if verified/approved, not because coverage/multiplicity exists.” Do not write `INTEGRATION-MULTIPLE`. For cached/offline data, show `RUNTIME-CACHED`/dated state, not `RUNTIME-LIVE`, and preserve the original retrieval/valid times.

## 8. Due-diligence process and workflow

### 8.1 Proposed workflow steps

1. **Scope and candidate authorization:** Product Owner authorizes the scope/categories/candidate set to examine (no candidate list is created in `PD-PROV-001`). `PD-PROV-003`/future authorized work identifies candidates per this plan; no provider is named as supported beforehand.
2. **Intake and pre-screen:** collect identity/category/positioning and public terms/docs; quick check for obvious blockers (missing identity, unavailable/closed service, terms clearly prohibiting required use, license incompatibility risk). Record decision and reason; no deep evaluation claims yet.
3. **Evidence collection:** obtain official documentation, terms, license texts, API/data docs, status/history and samples; record URL/document title/version/access date/clause; if authorized, perform limited test access/request (never store credentials in repo; respect terms/rate limits). Do not rely only on vendor marketing; note third-party evidence/limitations.
4. **Checklist completion:** complete §5 DD-01–DD-21 per candidate/scope with evidence references and verification state; record unresolved/gaps explicitly; mark `unknown`/`not verified` where evidence missing.
5. **Legal/licensing/privacy review:** compile asset-license registry and legal-compatibility notes; flag OD8/GPL-3.0 wording, terms restrictions, caching/export/offline, attribution, privacy/credentials and required legal review. Legal approval is separate from OpenCode/Product Owner task acceptance.
6. **Capability/scope and contract verification:** map declared capabilities to scope/Catalog references without creating instance records or validation claims; compare against §4.2/§5; evaluate technical access/provenance/format/timestamps, error/degraded behavior, stability/history, cost/quota, and contract-test/fixture feasibility; record gaps/risks.
7. **Independent review and Product Owner decision:** `PD-PROV-002` strategy draft and due-diligence findings are reviewed independently under `PD-PROV-003` (frozen package/SHA-256, separate OpenCode session; see AGENTS/§D.6); only Product Owner accepts the strategy/task and any provider decision/status. Record outcome, conditions, limitations and open items; do not mark provider supported before verified due diligence and explicit Product Owner decision.
8. **Publish/record update:** update authoritative strategy/dossier records and backlog only through authorized tasks; provider status/attribute/multiplicity/coverage/runtime remain separate; provider dossiers distinguish verified facts, provider claims, open questions and legal notes. No sensitive credentials or restricted data are stored in public docs.

### 8.2 Evidence record and dossier template (proposed)

Each due-diligence finding should record:

- **Record identity/scope:** candidate/provider/service ID (future namespace/slug to be decided in `PD-PROV-002`; no IDs assigned now), category/capability scope, product scope, author/date/version, status (`not started`/`in progress`/`review`/`accepted` only as work-management state—not Catalog provider status).
- **Evidence entry:** source/URL/document title/version/clause, retrieval/access date, reviewer, direct quote/paraphrase location, provider claim vs verified/observed evidence, limitations/uncertainty.
- **Checklist result:** DD ID, proposed working assessment field (§5), rationale, gaps/conflicts, next action/owner, escalation (legal/privacy/security/product).
- **Decision/limitation log:** recommendation to Product Owner, conditions, accepted risks/limitations, related Product Brief OD/R/A IDs, revalidation triggers/date; no invented legal conclusion or score.

### 8.3 Revalidation triggers

No fixed review interval is set here (proposal needing Product Owner approval). Revalidation is event-driven at minimum when: terms/license/privacy policy changes; API/schema/version/breaking change; significant coverage/latency/outage/quality change; provider discontinued/replaced/ownership change; cost/pricing change; security incident; Catalog/SEF/Product Brief change affecting scope; or at a Product Owner–approved review date. Old snapshots preserve historical provider versions/data provenance; they are never rewritten.

## 9. Proposed outline for planned `docs/PROVIDER_INTEGRATION.md` (`PD-PROV-002`)

Indicative section structure for Product Owner approval before drafting; final numbering may change:

1. **Purpose, authority, scope and boundaries** — provider strategy ownership vs Catalog/SEF/Product Brief/Technical Discovery; no provider support claims; relation to product principles and open decisions.
2. **Provider categories and terminology** — §4.1 categories; provider/source identity; distinction from Catalog dimensions/entity records; capability scope and explicit unsupported requests.
3. **Status and attribute model** — exact Catalog `INTEGRATION-*`, separate multiplicity/coverage/overlap, runtime `RUNTIME-*`, evidence/capability, implementation, knowledge status; no `INTEGRATION-MULTIPLE`; no inference; display/presentation rules.
4. **Provider contract expectations and lifecycle** — provider independence/common contract/provider-owned internals; add/replace/update/disable/remove; capability declaration fields; availability/timeout/rate-limit/malformed/partial/degraded semantics; no silent fallback/source mixing; diagnostics; health; version/change notification/deprecation.
5. **Provenance, timestamps and reproducibility** — source identity, provider/model/method version, retrieval/observation/issue/valid times (UTC), inputs/assumptions, transformations, snapshot/export preservation, provider disagreement not averaged.
6. **Licensing, attribution and legal boundaries** — separate asset-license registry for code/content/data/model; GPL-3.0 compatibility/OD8 open; attribution/citation; terms restrictions for caching/export/offline/bundling/redistribution; legal review requirement/escalation; privacy/security/credentials; untrusted external data.
7. **Caching, offline data and retention** — allowed caching/offline modes by provider/terms, stale/dated labeling, retention/expiry/export/deletion/OD12 open, data volume/archive limits, no implied live status for offline.
8. **Capability declaration and evaluation** — declaration template per category/scope; distinction declared vs verified; mapping/reference to Catalog/SEF entities without automatic record creation; quality/uncertainty/limitations; category-5 caveats; no validation inference.
9. **Conformance, testing and extension** — contract/conformance expectations, recorded fixtures, deterministic checks, attribution checks, optional live tests, provider isolation; extension model internal seam first/OD11 open; no stack/dependencies selected.
10. **Due-diligence process, checklist, evidence records and dossiers** — §5–§8 process/checklist; candidate dossiers only after verified research; recommended decisions and Product Owner gates; revalidation triggers.
11. **Open decisions, risks and gaps** — OD5/OD6/OD8/OD11/OD12/OD4 and R3/R7/R8/R9/R10 links; PROV-G register; assumptions/limitations; pending legal/PO decisions; no silently resolved open questions.

`PD-PROV-002` must create `docs/PROVIDER_INTEGRATION.md` and update `docs/README.md` index/status in the same change; it must not pre-empt `TECHNICAL_DISCOVERY.md`, `FUNCTIONAL_SPECIFICATION.md`, architecture or MVP.

## 10. Drafting and handoff plan (`PD-PROV-002` / `PD-PROV-003`)

1. **Product Owner reviews this plan** and approves the approach/scope (`PD-PROV-001` acceptance) or requests changes; resolves or explicitly defers the decisions listed in §10.2.
2. **Authorize `PD-PROV-002`** (`BACKLOG` → `IN_PROGRESS` → `REVIEW`): draft `docs/PROVIDER_INTEGRATION.md` within §9 outline and approved scope; include provider categories/contract/lifecycle/status/provenance/licensing/caching/credentials/conformance/evaluation/extension model and due-diligence expectations; author QA (cross-reference, terminology/status consistency, Markdown/link QA, no unsupported provider claims); update `docs/README.md` when created; no provider selected/supported; no stack/architecture/dependencies.
3. **Authorize `PD-PROV-003`** (`BACKLOG` → `IN_PROGRESS` → `REVIEW`): prepare frozen independent-review package/SHA-256 manifest for `docs/PROVIDER_INTEGRATION.md` draft and evidence records; conduct candidate provider due-diligence evaluation matrix with evidence/limitations per this plan; independent OpenCode review in separate session (`docs/INDEPENDENT_REVIEW_TEMPLATE.md`, backlog §D.6); findings recorded; recommendation to Product Owner; independent review is mandatory for `PD-PROV-003`; only Product Owner accepts strategy/tasks and any provider decision.
4. **Handoff downstream:** once `PD-PROV-002`/`PD-PROV-003` and `PD-DISC-001` are accepted, `PD-DISC-002` can use provider feasibility/due-diligence evidence without prematurely choosing providers/MVP/stack; `PD-DISC-003` and `PD-DEV-001` remain later dependent tasks; `PD-DEV-002` stays `DEFERRED`.
5. **Bookkeeping:** record status transitions and decisions in `docs/PROJECT_BACKLOG.md`; update `docs/README.md` when authoritative docs are created/change status; no acceptance by OpenCode/reviewer; no commit/push unless Product Owner explicitly authorizes.

### 10.2 Decisions/inputs needed before or during drafting

- Product Owner approval of this plan and scope; confirmation of category list/priorities and whether candidate identification/dossier work is authorized under `PD-PROV-003`.
- **OD8** license wording (`GPL-3.0-only` vs `or-later`) and contribution policy — needed for licensing-compatibility conclusions; until resolved, due diligence must record conditional/legal-review status.
- **OD5** provider strategy/default-set expectations and **OD11** extension-model timing; **OD6** compute ownership boundary between product and providers; **OD12** offline/data-retention policy; **OD4** detection scope; **OD1** MVP remains open.
- Legal review availability/criteria; privacy/security/credential handling requirements; budget/cost approval process for paid tiers/API quotas; candidate access-test authorization/terms; revalidation cadence/date approval.
- Inputs from `PD-DISC-001` (user research) and later `PD-DISC-002` (feasibility) as applicable; no invented user evidence.

## 11. Gap and open-questions register (`PROV-G-*`)

These gaps/limitations are visible and open; none is silently resolved. They are planning/traceability IDs for EPIC-03, not Catalog concepts or provider claims.

| Gap ID | Open gap / limitation | Why it matters | Where it must be handled |
| --- | --- | --- | --- |
| **PROV-G-01** | No candidate provider/source identified, researched, contacted or evaluated; provider existence/access/licensing/coverage/accuracy/fitness unknown | Cannot declare any provider supported/selected; plan is process only | `PD-PROV-003` authorized due diligence; Product Owner candidate scope |
| **PROV-G-02** | Legal/licensing compatibility not reviewed; GPL-3.0 wording OD8 open; separate asset-license/attribution registry not yet defined | Terms/licensing may block caching/export/bundling/redistribution/contributions | `PD-PROV-002`/`003`, legal review, Product Owner OD8 decision |
| **PROV-G-03** | Provider-specific terms on caching/offline/export/snapshot redistribution/retention unknown for all candidates | Product scope requires explicit offline/export/provenance; restrictions affect feasibility | Dossier due diligence DD-03/DD-04/DD-17; `PD-PROV-002` policy |
| **PROV-G-04** | No API/data access tests, credentials, quota tests or rate-limit measurements performed | Access/latency/limits/stability remain declared/unknown | Authorized `PD-PROV-003` testing within terms; `PD-DISC-002` |
| **PROV-G-05** | Provider capability declaration schema, exact category mapping, multiplicity/coverage/overlap attribute definitions not yet finalized | Must avoid status conflation and incompatible dossiers | `PD-PROV-002` draft using §4/§7 boundary |
| **PROV-G-06** | Credential storage, privacy/security architecture and location/callsign minimization not designed (implementation/architecture out of stage) | Provider integration requires secure/private handling; current-stage rules forbid architecture choice | `PD-PROV-002` product-level requirements; future authorized architecture/Functional Spec; privacy/legal review |
| **PROV-G-07** | Contract conformance/fixture approach and extension model details open (OD11); no stack/dependencies chosen | Needed for testability/extension without core changes | `PD-PROV-002`; later architecture/ADR phase |
| **PROV-G-08** | Pricing tiers, API quotas, paid features and budget/commitment limits unknown/unapproved | Costs may constrain candidate viability; no purchase commitment allowed | Due diligence DD-11; Product Owner commercial/budget decision |
| **PROV-G-09** | Operational SLA/uptime history, deprecation notice, support commitments and revalidation cadence/date not fixed | Stability/lifecycle affects user trust and maintenance | Due diligence DD-10/DD-18; `PD-PROV-002` policy; PO approval |
| **PROV-G-10** | Compute ownership between product and providers (OD6) open; deterministic capabilities boundary unresolved | Affects contract scope/provider category boundaries | Product Owner later decision; referenced in strategy |
| **PROV-G-11** | Offline/data retention/user-data lifecycle (OD12) open; storage/export/deletion tiers undefined | Affects caching/offline/archive/revalidation requirements | Product Owner decision; `PD-PROV-002`/`PD-DISC-002` |
| **PROV-G-12** | Provider attribution/non-endorsement/trademark/branding requirements unknown until each dossier | Attribution/independence could require specific display/terms | Due diligence DD-20; legal review; strategy |
| **PROV-G-13** | Due-diligence dossier/record template and working assessment fields proposed only, not finalized; no dossier exists | Must be consistent in `PD-PROV-002`/`003` and traceable to evidence | `PD-PROV-002` strategy appendix/template; `PD-PROV-003` use |
| **PROV-G-14** | Product Brief approval status (Draft for Product Owner Approval), user research A2/A3, and MVP/technical feasibility evidence remain incomplete/open | Provider priorities/candidate scope and downstream MVP depend on these | Product Owner decisions; `PD-DISC-001`/`PD-DISC-002`; coordinate without selecting MVP |
| **PROV-G-15** | Privacy/legal review of location/callsign/user data and provider telemetry (R7) not performed; no data-protection/legal advice given | User privacy and provider terms/legal compliance required before integration | Legal/privacy review and Product Owner decisions; future authorized work |

## 12. Scope coverage and verification/QA

### 12.1 Scope coverage cross-check

| Requirement source | Requirement | Covered in this plan |
| --- | --- | --- |
| Backlog `PD-PROV-001` scope | Plan provider categories | §4.1 (Product Brief §9 categories; no provider selection) |
| Backlog `PD-PROV-001` scope | Capability declaration expectations | §4.2 |
| Backlog `PD-PROV-001` scope | Due-diligence checklist: verified access | DD-02; §8.1 |
| Backlog `PD-PROV-001` scope | licensing/terms | DD-03/DD-05; §3.1/§3.2/§6/§9 |
| Backlog `PD-PROV-001` scope | caching/redistribution rights | DD-04/DD-17; §3/§9 |
| Backlog `PD-PROV-001` scope | coverage, latency, history, stability, costs | DD-07, DD-09, DD-17, DD-10, DD-11 |
| Backlog `PD-PROV-001` scope | Evaluation approach | §6 |
| Backlog acceptance criteria | Covers required due-diligence dimensions | DD-01–DD-21; §5/§12.1 |
| Backlog acceptance criteria | Separates Provider Integration Status from multiplicity/coverage/runtime state | §3.3, §7 |
| Backlog acceptance criteria | No provider endorsement/selection | §1, §4.1, §6, §11 PROV-G-01; no provider names/research |
| Backlog acceptance criteria | Limitations/open questions clear | §3.2, §10.2, §11; PROV-G-01–PROV-G-15 |
| Product Brief §9 / §14 / §15 | Provider independence/common contract, capability declarations, tolerance/no silent fallback, provenance, licensing/GPL-3.0, categories, research/due diligence, R3/R7/OD5/OD8 | §3.1–§3.4, §4, §5, §6, §7, §8, §9, §10.2, §11 |
| Catalog §4/§9 | Linked entities/status vocabularies; `INTEGRATION-*`; no `INTEGRATION-MULTIPLE`; `RUNTIME-*`/`EVIDENCE-*`/`IMPL-*` independent | §3.3, §7 |
| Catalog §7/§10–§13 | Provenance categories, source/key governance, non-equivalence, status/non-inference | §3.3–§3.4, §4.2, §7, §9 |
| README planned scope | `PROVIDER_INTEGRATION.md` topics and `TECHNICAL_DISCOVERY.md` boundary; no planned document/placeholder created | §3.5, §9, §10; no strategy file created |
| AGENTS.md | Evidence/status separation, provider independence/licensing due diligence, no premature stack/architecture/MVP/code, labels, no self-acceptance | Whole plan; §1/§6/§10; see §12.2 |

### 12.2 Author verification and QA performed

- Reviewed `docs/PRODUCT_BRIEF.md` §0.1–§0.2, §4.4, §8, §9, §12–§15; `docs/PROPAGATION_CATALOG.md` §4/§7/§8/§9/§10–§13; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` provider boundaries/uncertainty/comparison/verification scope; `docs/README.md` planned/provider scope; `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D/§G and downstream tasks.
- Confirmed exact Catalog provider status vocabulary `INTEGRATION-NONE`/`INTEGRATION-CANDIDATE`/`INTEGRATION-INTEGRATED`/`INTEGRATION-NOT-ASSESSED`/`INTEGRATION-NOT-APPLICABLE`; confirmed no `INTEGRATION-MULTIPLE`; kept multiplicity/coverage/overlap separate from status and runtime/evidence/implementation/knowledge status.
- Confirmed no provider is named, selected, endorsed, supported or evaluated; no provider dossier with unverified claims; no external URLs/provider access/terms/API test/legal review performed or claimed.
- Confirmed no `docs/PROVIDER_INTEGRATION.md`, provider code, architecture, stack, dependency, MVP or application code was created; Catalog/Product Brief/SEF/Family/AGENTS/LICENSE untouched; no new Catalog IDs/source keys/instance records/statuses created.
- Markdown heading/table/link check and `git diff --check` run; relative links in this document point to existing repository files only (if any); no placeholder links added.
- Limitations: this is a planning/discovery deliverable based on metadata/document review only; Product Brief remains Draft for Product Owner Approval; R3/R7 evidence, legal review, provider access tests and all PROV-G items remain open; independent review is not required by backlog §D.6 for `PD-PROV-001` but may be requested by Product Owner under separate authorization.

### 12.3 Files changed and handoff status

- **Created:** `docs/drafts/PD-PROV-001_PROVIDER_INTEGRATION_DISCOVERY_AND_DUE_DILIGENCE_PLAN.md` (this plan/checklist; draft output, not authoritative over Catalog/Product Brief/SEF).
- **Updated bookkeeping:** `docs/PROJECT_BACKLOG.md` (`PD-PROV-001` status `BACKLOG` → `IN_PROGRESS` → `REVIEW`; authorization/execution record; task index/summary) and `docs/README.md` (task execution output row/status). No other files modified.
- **Status:** `PD-PROV-001` is **`REVIEW`**, not `ACCEPTED`; Product Owner approval of this plan approach is required before `PD-PROV-002`. `PD-PROV-002`/`PD-PROV-003` remain `BACKLOG`; `PD-DISC-002` remains `BACKLOG` (also depends on `PD-DISC-001`); no provider claim/selection is made. No commit/push of this `PD-PROV-001` work was performed (Family 07 acceptance was committed/pushed separately as `c0ac2f2` under the same Product Owner instruction).
- **Next Product Owner decision:** approve this plan/checklist as the approach for `PD-PROV-002` (with or without requested changes), resolve/record any decisions in §10.2 (notably OD8/OD5/OD11/OD12 and legal/privacy review approach), and explicitly authorize `PD-PROV-002`.
