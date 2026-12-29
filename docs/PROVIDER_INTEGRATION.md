# Propagation Desk — Provider Integration Strategy

> **Status:** Final Provider Integration Strategy (v0.1) — accepted by the Product Owner on 2026-12-29 (“1 aceptado”); prepared under `PD-PROV-002` from the approved `PD-PROV-001` discovery/due-diligence plan; acceptance metadata update and R-01 metadata-only correction applied 2026-12-29; acceptance unchanged. No provider is selected, endorsed, researched or declared supported; no candidate provider dossiers are included in this document. `PD-PROV-003` independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS` (R-01 Minor applied metadata-only; R-02/R-03 informational synchronized in README/backlog; R-04 informational unchanged; no Critical/Major; reviewer hash recomputation limitation recorded; author-side 10/10 hashes and package digest verified); `PD-PROV-003` `ACCEPTED` 2026-12-29; post-acceptance metadata update 2026-12-29 after R-01 metadata-only corrected baseline `10e1256a8659c51ed355671571a5372d769e7ba353115e3204ca584c097cc2a4`; acceptance unchanged; acceptance does not complete provider due diligence or imply provider support; not scientific validation or legal advice.  
> **Document scope:** Product-level Provider Integration Strategy: provider categories, product-level contract expectations, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, credentials/privacy, health/error/degraded semantics, conformance/evaluation, extension model and due-diligence/evidence expectations. It is not an architecture, API specification, technology-stack choice, implementation plan or scientific validation document.  
> **Authority relationship:** [`docs/README.md`](README.md) is the documentation index and source of truth for document existence; [`docs/PRODUCT_BRIEF.md`](PRODUCT_BRIEF.md) (Draft for Product Owner Approval) owns product vision, principles, constraints, provider integration philosophy and open decisions/research; [`docs/PROPAGATION_CATALOG.md`](PROPAGATION_CATALOG.md) v1.0 remains authoritative for taxonomy, dimensions, stable `CON-*` IDs, linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`), `CAP-*` assessment questions, provenance categories, status vocabularies, source register and governance; [`docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`](SCIENTIFIC_EVIDENCE_FRAMEWORK.md) v0.2 owns evidence/validation vocabulary, verification scope, uncertainty/quality/comparison rules and claim-approval governance; Family 07 final document v0.2 owns linked-entity/evidence exposition within Catalog/SEF authority. This document owns provider integration strategy within those authorities and must not redefine Catalog/SEF definitions, choose a stack/architecture/MVP, create linked-entity records or declare a provider supported.  
> **Date:** 2026-12-29 (v0.1; acceptance metadata update and R-01 metadata-only correction 2026-12-29; `PD-PROV-003` acceptance metadata update 2026-12-29)  
> **Source task:** `PD-PROV-002` — Draft Provider Integration Strategy; authorized by Product Owner 2026-12-29 (“autorizado”); based on accepted `PD-PROV-001` plan `docs/drafts/PD-PROV-001_PROVIDER_INTEGRATION_DISCOVERY_AND_DUE_DILIGENCE_PLAN.md` (SHA-256 `2c2b201713ce7b27bbecd0333933bb0cfdaa141ebca56c86989eab0b1e80f16d`). Companion QA/traceability report: `docs/drafts/PD-PROV-002_PROVIDER_INTEGRATION_STRATEGY_QA_REPORT.md`; independent review `PD-PROV-003` report `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `635dfddaadc98f86116381c4fc61696ec698796d8eb0287ea1f876b4e159e3fc`); Product Owner acceptance 2026-12-29.  
> **Basis:** Product Brief §0.1–§0.2, §1.3, §2.1, §4.1/§4.4, §5–§10, §12–§15 (including §9 provider philosophy, §14 constraints, §15 R3/R7/OD5/OD6/OD8/OD11/OD12); Catalog v1.0 §1.2–§1.3, §4.1–§4.4, §5, §7, §8, §9, §12, §13; Scientific Evidence Framework v0.2; Family 06/07 final documents as boundary references; `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D/§G; accepted `PD-PROV-001` plan; independent review `PD-PROV-003` report; Product Owner acceptance 2026-12-29; `PD-PROV-003` acceptance 2026-12-29.  
> **Verification and review limitations:** No provider documentation, terms, licenses, APIs, URLs or candidate services were accessed or tested; no provider is named/researched/evaluated in this document; no provider dossiers or provider-by-provider terms/coverage assessments are included (to be added only after authorized due diligence); no legal review was performed; no stack, architecture, dependencies, protocol or implementation is selected; Product Brief remains Draft for Product Owner Approval; R3/R7/R8/R9/R10 and OD5/OD6/OD8/OD11/OD12/OD4 remain open; open gaps PROV-G-01–PROV-G-15 remain tracked. `PD-PROV-003` independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS` (R-01 Minor metadata-only correction applied 2026-12-29; R-02/R-03 informational synchronized in README/backlog; R-04 informational unchanged; no Critical/Major; reviewer could not recompute hashes due shell permission denial, recorded limitation; author-side recomputation confirms all 10 frozen §4 hashes and package digest match); `PD-PROV-003` `ACCEPTED` 2026-12-29 (post-acceptance metadata update 2026-12-29; acceptance of the strategy/task does not complete provider due diligence or imply provider support); due-diligence matrix is evidence-limited (0 candidate providers/no provider-specific evidence). Accepted by the Product Owner on 2026-12-29 (“1 aceptado”); reviewed draft v0.1 baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`; final accepted baseline SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; R-01 metadata-only corrected baseline SHA-256 `10e1256a8659c51ed355671571a5372d769e7ba353115e3204ca584c097cc2a4`; acceptance metadata update and R-01 metadata-only correction 2026-12-29; `PD-PROV-003` acceptance metadata update 2026-12-29; current metadata-updated document SHA-256 recorded in README/backlog; acceptance unchanged. Acceptance is administrative and is not scientific validation, capability assessment, provider due diligence, provider support or legal advice.

## 1. Purpose, authority and boundaries

### 1.1 Purpose

This strategy defines how Propagation Desk will govern external providers/sources across the product lifecycle: what categories exist, what a provider must declare, how integration status and independent attributes must be represented, what product-level contract behavior is expected, how provenance/licensing/caching/privacy/degraded behavior are handled, how providers are evaluated/conformed and how new providers can be added or removed without unrelated changes.

It implements the Product Brief provider-integration philosophy and the accepted approach in `PD-PROV-001`, without selecting any provider, provider default set, technology stack, architecture, dependencies or MVP.

### 1.2 Authority and non-duplication boundaries

| Topic | Authoritative owner / status | Boundary for this strategy |
| --- | --- | --- |
| Product scope, provider principles, constraints, open decisions and research topics | `docs/PRODUCT_BRIEF.md` — Draft for Product Owner Approval | Inherit; do not promote `[Recommendation]`, `[Open]` or `[Research]` items to confirmed requirements; do not resolve OD/R items silently |
| Catalog taxonomy, `CON-*`/`CAP-*`/linked-entity namespaces/fields, provenance categories, `EVIDENCE-*`/`IMPL-*`/`INTEGRATION-*`/`RUNTIME-*` status vocabularies, source register | `docs/PROPAGATION_CATALOG.md` v1.0 — canonical baseline | Use exact vocabularies; do not add/rename/remove values (notably no `INTEGRATION-MULTIPLE`); do not create instance records or source keys |
| Evidence levels, verification scope, uncertainty/quality/comparison, claim approval and validation governance | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 — accepted | Provider strategy does not redefine SEF or claim scientific validation; provider availability/conformance is not validation |
| Linked-entity/evidence organization, provenance boundaries and observation/lineage cautions | Family 07 final document v0.2 (`docs/catalog/07-observations-models-and-evidence.md`) — accepted | Reference boundaries; do not create `SIG`/`OBS`/`MOD`/`EVD`/`MET` records or redefine provenance/status |
| Documentation existence/ownership index | `docs/README.md` | Strategy status and planned-document existence are governed there; no placeholder/planned doc is treated as existing |
| Provider integration strategy, contract expectations, lifecycle, due-diligence evidence expectations | This document — Provider Integration Strategy v0.1, accepted by Product Owner 2026-12-29 (`PD-PROV-002`) | Owns product-level strategy within authorities above; no provider selection/support or scientific/legal validation claim |
| Provider due-diligence evidence, candidate dossiers and independent review of this strategy | `PD-PROV-003` — `ACCEPTED` 2026-12-29 (authorized 2026-12-29; independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS`; acceptance does not complete provider due diligence or imply provider support); due-diligence findings matrix `docs/drafts/PD-PROV-003_PROVIDER_DUE_DILIGENCE_FINDINGS_MATRIX.md`; checklist baseline in accepted `PD-PROV-001` plan | Due-diligence matrix is evidence-limited: 0 candidate providers authorized/evaluated; no provider-specific evidence/dossiers/recommendations; no provider selected/supported; candidate due diligence requires separate Product Owner authorization |
| Technical discovery, functional spec, architecture, ADRs, roadmap, implementation backlog | Planned documents (`docs/TECHNICAL_DISCOVERY.md`, `docs/FUNCTIONAL_SPECIFICATION.md`, `docs/ARCHITECTURE.md`, `docs/adr/`, `docs/ROADMAP.md`, `docs/DEVELOPMENT_BACKLOG.md`) — not created | This strategy does not select stack/architecture/dependencies/UI/API/protocol/schema or write implementation/code |

### 1.3 In scope and out of scope

- **In scope:** Product-level provider categories; definitions and boundaries; exact status/attribute separation; provider contract expectations; lifecycle and add/replace/update/disable/remove behavior; capability declaration; provenance/timestamps/reproducibility; licensing/attribution/GPL-3.0 boundary; caching/offline/export/retention policy requirements; credentials/privacy/security requirements; health/error/degraded semantics; conformance/evaluation expectations; extension-model requirements; due-diligence process/evidence/dossier requirements; open decisions/gaps and traceability.
- **Out of scope:** Naming, researching, selecting, ranking, recommending or declaring any provider/source supported or default; creating provider dossiers or provider-by-provider terms/coverage assessments (deferred to authorized due diligence/`PD-PROV-003`); provider access/API/terms/legal tests; selecting technology stack, language, libraries, frameworks, protocols, file formats, API schemas, database/persistence, plugin/download mechanism, UI design or deployment architecture; application/provider code; creating linked-entity `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records, source keys or status values; MVP selection; modifying Product Brief/Catalog/SEF/Family Documents/AGENTS/LICENSE; scientific validation or legal advice.

### 1.4 Label convention used in this document

- Product Brief labels `[Confirmed]`, `[Recommendation]`, `[Open]` and `[Research]` keep their Product Brief meanings when cited.
- Requirements explicitly derived from confirmed Product Brief principles or Catalog/SEF authorities are marked **“Derived requirement”**.
- Strategy choices in this accepted document were prepared as proposals for Product Owner acceptance and independent review within `PD-PROV-003`; acceptance 2026-12-29 adopts the strategy within the authorities above without promoting Product Brief `[Recommendation]`/`[Open]`/`[Research]` items to confirmed product decisions. Product Brief open decisions remain open and are referenced by ID.

## 2. Provider categories and terms

### 2.1 Terms and boundaries

| Term | Meaning in this strategy | Non-equivalence / boundary |
| --- | --- | --- |
| **Provider** | External (or separately governed) prediction engine, observation feed, detection method, environmental/geospatial dataset, astronomical/orbital data source, station/site data source, content source or composite service supplying data/model/output through an integration | Not a Catalog dimension or entity namespace; not automatically an `OBS`/`MOD`/`SIG`/`EVD` record; not “supported” merely by being named or listed |
| **Provider/source record** | Governance record for provider identity, ownership, category, declarations, terms, evidence, lifecycle and status | Contains separate attributes (status, multiplicity, coverage, runtime, evidence, limits); no single aggregate score |
| **Capability declaration** | Provider statement of what it can supply per declared scope, inputs/outputs and limitations | Declared ≠ verified; declaration does not create Catalog records or validation claims |
| **Provider integration** | Product-level integration of a provider under this strategy and common contract | Independent of scientific validation, capability evidence, implementation maturity and runtime state; requires verified due diligence and Product Owner decision |
| **Candidate provider/source** | Provider/source proposed for due-diligence evaluation | `INTEGRATION-CANDIDATE` does not mean supported, integrated, recommended or available |
| **Due-diligence dossier** | Evidence record for a candidate/source using the accepted `PD-PROV-001` checklist, sources/dates, verification state, limitations and recommendation | Not included in this v0.1 draft; no unverified provider dossier is created |

### 2.2 Provider categories

The Product Brief's provider categories are `[Recommendation]` for progressive support; this document adopts them as the accepted strategy taxonomy while preserving the Product Brief `[Recommendation]` status; acceptance does not promote it to a confirmed product decision. A provider/source may span multiple categories; category assignment is not an integration-status or capability claim, and not all categories are equally mature or available.

| Category | Typical outputs / evidence class | Contract/declaration emphasis | Catalog/SEF touchpoints (reference only, not record creation) |
| --- | --- | --- | --- |
| **Prediction methods/engines** | Model-produced estimates/forecasts/climatology/nowcast outputs; prediction evidence class | Method/model/version, inputs, assumptions, frequency/path/region/time validity, uncertainty/limitations, validation claim scope, service-design vs amateur suitability | `MOD`-type declarations, `CON-*` references, `EVD` scope; no `EV→EVIDENCE` inference |
| **Observation feeds** | Direct measurements, scaled/interpreted parameters, derived quantities, category-5 operational reports; observation evidence class | Source/institution, method/principle, processing chain/algorithm/version, coverage/cadence/latency, calibration/quality/bias, retrieval vs observation time, terms/attribution, absence-is-not-no-propagation caveat | `OBS`/`SIG`-type fields, Catalog §7 provenance categories; detailed processing lineage required |
| **Detection methods** | Derived event/condition assertions with supporting evidence (detection evidence class; OD4 open) | Method/version, supporting evidence, time/space scope, confidence/uncertainty or “not supplied”, false-positive caveats, automatic/user-confirmed status, bias/limits | `CAP-DETECTION`/`EVD` scope; SEF comparison/validation rules; no receiver-level SDR signal detection scope assumed |
| **Environmental/geospatial datasets** | Terrain/elevation, land cover/clutter, weather/climate, space-weather, geomagnetic/ionospheric maps/products (provenance category depends on actual origin) | Spatial/temporal resolution, datum/coordinate/time frame, coverage/update cadence/history, provenance/version, license/redistribution/offline rights, attribution, known bias/limits | `ENV`/`OBS`/`MOD` references; Catalog §12 source/status rules; no automatic schema/mapping |
| **Astronomical/orbital data** | Ephemerides, orbital element sets, Sun/Moon/body geometry and related outputs | Time scale/frame, accuracy/age/covariance limits, cadence/archive, historical vs current operational status, terms/attribution, complex-path scope | Catalog §7.4 operational caveats; `OBS-ORBIT-EPHEMERIS`/`SIG-ORBIT-EPHEMERIS` seed context only |
| **Station/site data** | Station location/elevation, antenna/equipment/site context or similar user-owned/third-party context | Consent/ownership, privacy/minimization, accuracy/source/date, export/retention, license/attribution, user control | Station context is not Catalog taxonomy; privacy/lifecycle requirements apply |
| **Content sources (potential)** | Educational/reference/auxiliary content under the same provenance/attribution rules (not automatically scientific data) | Authorship/review/version, license/attribution, non-promotional independence, distinction from Catalog/SEF authority, corrections process | Content must remain distinct from catalog/SEF/validation claims; `CAP-EDUCATION` context only |

No provider is named in this document. Future provider/source records and Candidate dossiers require separate authorization and verified evidence; no `SIG`/`OBS`/`MOD`/`EVD`/`MET` record or Catalog source key is created by this strategy.

## 3. Status vocabularies and independent attributes

### 3.1 Provider Integration Status (Catalog §9.3; exact values)

Only the five Catalog §9.3 values may be used on provider integration records. There is **no `INTEGRATION-MULTIPLE` status**. Proposed operational usage notes below are for Product Owner acceptance; they do **not** change Catalog's authoritative value set:

| Value | Proposed strategy usage (for Product Owner confirmation; not a Catalog redefinition) |
| --- | --- |
| `INTEGRATION-NONE` | No provider integration exists for the declared provider/source scope (or an evaluated decision recorded no integration); not a statement about provider quality |
| `INTEGRATION-CANDIDATE` | Provider/source is recorded as a candidate for evaluation or preparation; not supported, not integrated, not available, not validated |
| `INTEGRATION-INTEGRATED` | Provider/source integration has completed the required governance/conformance path and Product Owner decision for the declared scope; it does not imply `RUNTIME-LIVE`, coverage, evidence support or validation |
| `INTEGRATION-NOT-ASSESSED` | Integration status has not been assessed; not a negative finding or assertion of unavailability |
| `INTEGRATION-NOT-APPLICABLE` | Integration concept is not meaningful for this provider/scope, with recorded explanation |

No provider integration status is assigned by this document. Any future assignment requires evidence and Product Owner governance; OpenCode/reviewers do not self-assign `INTEGRATION-INTEGRATED`.

### 3.2 Independent attributes and vocabularies

| Attribute / vocabulary | Exact values or fields | Separation rule |
| --- | --- | --- |
| **Provider multiplicity** | Separate attribute: count/list of providers/sources covering a scope/capability | Must not be encoded as an integration status; multiple providers do not imply integration, agreement or validation |
| **Provider coverage / capability overlap** | Separate declaration per mechanism/phenomenon/mode/path type/band/region/time range/quality with scope/evidence/limits | May overlap; shown with limitations; not a score or status; no universal “coverage” badge |
| **Runtime availability/freshness** | `RUNTIME-LIVE`, `RUNTIME-CACHED`, `RUNTIME-STALE`, `RUNTIME-PARTIAL`, `RUNTIME-FAILED`, `RUNTIME-UNAVAILABLE`, `RUNTIME-NOT-ASSESSED`, `RUNTIME-NOT-APPLICABLE` | Per request/result/observation; independent of integration status and coverage; cached/offline data never shown as `RUNTIME-LIVE`; stale/partial explicit |
| **Evidence / capability status** | `EVIDENCE-SUPPORTED`, `EVIDENCE-PARTIAL`, `EVIDENCE-RESEARCH-ONLY`, `EVIDENCE-NONE-IDENTIFIED`, `EVIDENCE-NOT-ASSESSED`, `EVIDENCE-NOT-APPLICABLE` | Owned by Catalog/SEF governance; never inferred from provider integration, runtime state or availability |
| **Implementation maturity** | `IMPL-CATALOG-ONLY`, `IMPL-EXPERIMENTAL`, `IMPL-SUPPORTED`, `IMPL-DEPRECATED`, `IMPL-NOT-ASSESSED`, `IMPL-NOT-APPLICABLE` | Product implementation status; external provider availability does not imply it |
| **Catalog knowledge status** | `Established`, `Scope-limited`, `Provisional`, `Research/contested`, `Research-pending`/`research_pending`; source gaps `pending` | Catalog-owned; provider use does not change it and is not validation |
| **Quality / uncertainty / limitations** | Provider-supplied and/or documented derived values or explicit `not supplied`/`unknown`/`not assessed`; scope/conditions/limitations recorded | Separate from availability, freshness and coverage; never fabricate numeric confidence or universal accuracy |
| **Conformance / evaluation results** | Recorded evidence/check outcomes, limitations and dates per scope | Not a scientific validation badge; not a substitute for Catalog/SEF statuses; no numeric provider score |
| **Due-diligence verification state** | Working evidence fields such as evidence recorded/verification pending/verified/not applicable/blocked (definition in `PD-PROV-001`/below) | Planning/record field only; not a Catalog provider status and never used to bypass Product Owner acceptance |

### 3.3 Non-inference and display requirements

- No status in one vocabulary implies any value in another: `INTEGRATION-INTEGRATED` does not imply `RUNTIME-LIVE`, `EVIDENCE-SUPPORTED`, `IMPL-SUPPORTED`, coverage completeness or scientific validation.
- `INTEGRATION-MULTIPLE` is never used; multiplicity, coverage and overlap are separate attributes with dates/scope/evidence.
- Missing/unavailable/unknown data is explicitly shown as unavailable/not assessed/not supplied, never as zero, “none”, “good” or “no propagation”.
- No silent fallback, silent source mixing or implied endorsement; provider disagreement is displayed, not averaged away; cached/stale/partial/failed/unavailable states remain visible.
- Provider identity, source/version, retrieval/observation/valid times and limitations travel with results, exports and saved snapshots; provider terms/attribution and caching/offline status remain visible at point of use.

Illustrative wording only (not real providers): “Provider X and Provider Y both declare capability for scope S; multiplicity is 2 and each provider's coverage/limitations are recorded separately. Provider X is `INTEGRATION-INTEGRATED` only if that status was evidence-verified and approved; its result is `RUNTIME-LIVE`, while Provider Y's result is `RUNTIME-STALE`. Neither status implies the other, capability evidence, scientific validation or endorsement.” Never write “`INTEGRATION-MULTIPLE`”.

## 4. Product-level contract expectations and lifecycle

### 4.1 Common contract expectations (product-level, not technical API/protocol)

The common contract is a product-governance/behavior contract; its representation, transport, schema, protocol, packaging and implementation are deliberately not specified here. Requirements below are derived from confirmed Product Brief principles (provider independence, common contract, explicit capabilities, tolerance, provenance, no silent fallback recommendation) and are proposals for strategy acceptance where product-level behavior must be defined.

| Contract facet | Expected provider/product behavior | Basis / boundary |
| --- | --- | --- |
| **Identity and ownership** | Provider identity, owning institution/operator, service/product/version, category, authoritative documentation/contact, date/status and conflict/independence disclosure are recorded | Derived requirement; no provider named/selected in draft |
| **Capability declaration** | Declares capabilities per mechanism/phenomenon/mode/path type/band/region/time range/quality/scope; unsupported requests are explicit; scope gaps/limitations stated | Derived from confirmed §9; declaration ≠ verification; see §8 |
| **Inputs, outputs and semantics** | Required inputs, assumptions, output quantities/evidence class, units, coordinate/time frame (UTC canonical; issue/valid/observed/retrieved times distinguished), spatial/temporal resolution, and whole-path/segment/region-volume/time-interval scope stated | Derived from confirmed provenance/time/evidence separation; no protocol/schema selected |
| **Provenance and lineage** | Source/institution/upstream origin, method/algorithm/software version, direct/derived/processing chain, transformations, data vintage and retrieval time are preserved; source mixing/aggregation is disclosed | Derived from confirmed §9/§14.1 and Catalog §7; category 1–5 per stored value/record preserved |
| **Quality, uncertainty and limitations** | Provider-supplied quality/uncertainty/flags or explicit “not supplied” are preserved; known bias/sparsity/coverage/calibration limits documented; validation evidence and scope not implied; no fabricated confidence | Derived from Product Brief §8/§13 and SEF v0.2 |
| **Status and health** | Runtime availability/freshness uses exact `RUNTIME-*` values and remains separate from integration/coverage/evidence; health/diagnostics are readable and truthful; missing/partial/failed explicit | Derived from Catalog §9.4 and confirmed tolerance/visibility requirements |
| **Error and degraded behavior** | Timeouts, rate limits, malformed payloads, partial results and provider unavailability are tolerated, isolated and surfaced; remaining capabilities continue; **no silent fallback, no silent source mixing, no implied endorsement** | Confirmed tolerance principle; no-silent-fallback is Product Brief `[Recommendation]` and adopted strategy requirement for acceptance; no specific retry/backoff implementation prescribed |
| **Lifecycle/versioning** | Provider/service/method/output versions and changes are recorded; breaking changes, deprecation/maintenance/status changes communicated; historical snapshots preserve original version/date | Derived from reproducibility/versioning requirements; no versioning scheme selected |
| **Licensing/attribution** | License/terms per asset type (code/content/data/model) and attribution requirements recorded before integration; restrictions on caching/offline/export/bundling/redistribution declared and enforced; legal review escalated | Derived from confirmed constraints §13/§14.3 and R7; OD8 wording open |
| **Caching/offline/export** | Cache/offline/export use only where terms allow; cached/offline data clearly dated and labeled; retention/expiry/delete controls and saved-snapshot provenance preserved | See §7; OD12 open |
| **Privacy/security/credentials** | Credential handling is secure and never placed in logs/exports/snapshots; location/callsign/personal data minimized/consented; external data treated as untrusted; no silent executable download; diagnostics do not leak secrets | Derived from Product Brief §13 and R7; implementation mechanisms not designed here |
| **Isolation and replaceability** | Providers are independent components with provider-owned internals; add/replace/update/disable/remove a provider must not change unrelated providers or the core; capabilities unsupported are explicit | Confirmed §9/§14.1; architecture/implementation delegated to later authorized phase |
| **Conformance and testability** | Provider-specific behavior can be checked against this contract through recorded fixtures/checks, attribution/licensing checks, provenance/status checks and degraded-state scenarios; test coverage does not prove scientific validity | Requirement/approach only; see §9; no test framework chosen |

### 4.2 What this contract does not define

No technology stack, dependency, framework, API endpoint, wire format, serialization, transport protocol, authentication mechanism, database/persistence model, plugin/package format, event system, concurrency model or deployment architecture is chosen here. Future authorized `FUNCTIONAL_SPECIFICATION.md`, `TECHNICAL_DISCOVERY.md`, `ARCHITECTURE.md`, ADRs and implementation tasks decide those within approved constraints.

### 4.3 Provider lifecycle (governance process, proposed)

Lifecycle phases below are product-governance gates, not a new persisted status vocabulary and not a substitute for Catalog `INTEGRATION-*` values. Product Owner governance records decisions/evidence.

| Phase / event | Entry/required evidence | Product behavior / gate |
| --- | --- | --- |
| **1. Identification/intake** | Provider/source lead, identity/category, initial public documentation, conflict disclosure; no support claim | May be logged as an intake item; no provider supported/integrated; no unverified dossier claims; candidate scope requires authorization |
| **2. Due diligence** | Accepted `PD-PROV-001` checklist DD-01–DD-21, evidence records with sources/dates/limitations, legal/privacy flags, capability/scope/contract evaluation; `PD-PROV-003` independent review for strategy/due-diligence when authorized | Findings and gaps recorded; unresolved items remain unknown/not verified; no provider support claim |
| **3. Product Owner decision** | Independent review report/recommendation (when `PD-PROV-003` applies), evidence matrix, proposed conditions/licensing limitations | Product Owner decides next step; no automatic status/acceptance; only PO accepts strategy/provider decisions |
| **4. Integration/conformance** | Authorized implementation/integration task(s) outside this document; conformance evidence per §9; capability declaration/terms/attribution verified | Only after required governance/conformance may a provider record become integrated with PO decision; conformance is not scientific validation |
| **5. Operation/monitoring** | Runtime state/health, freshness, failure diagnostics, user-visible limitations, provider status changes | Explicit `RUNTIME-*` states; no silent fallback/mixing; users can inspect coverage/limitations/terms/attribution/cache state; failures degrade gracefully |
| **6. Change/revalidation** | Notified/observed change (terms, license, API/schema/version, coverage/latency/quality, outage, ownership, cost, security, Catalog/SEF/Product Brief scope change) | Re-run affected due-diligence/conformance checks; preserve history/versions; update decisions/limitations with dates; no silent status mutation |
| **7. Deprecation/disable/removal** | Deprecation/removal decision/notice, terms/export constraints, user impact, retained provenance | Disable/remove without unrelated/core changes; no silent substitution/fallback; saved analyses/snapshots retain original source/version/provenance and limitations; cached/offline data clearly dated; export/user data handled per terms/OD12 |

### 4.4 Add/replace/update/disable/remove requirements

- Providers can be added, replaced, updated, disabled or removed without changes to unrelated providers or the application core [confirmed principle]. The contract must keep provider-owned internals separated from core behavior; integration-specific logic must not leak into unrelated features.
- Updating/replacing a provider version must not rewrite historical predictions/observations/snapshots or silently change displayed provenance/limitations; new results identify version/retrieval metadata.
- Disabling/removing a provider must be explicit to users; it must not silently fall back to another source or blend sources; affected live capabilities may become unavailable with clear state, while historical saved data remains traceable.
- Provider failure/tolerance requirements apply at every lifecycle phase: timeout, rate limit, partial response, malformed data and unavailability do not break unrelated product functionality; diagnostics are user-readable and secret-free.

## 5. Provenance, timestamps and reproducibility

### 5.1 Required provenance metadata

Every provider result/value/record, saved analysis, export and snapshot must preserve, as applicable:

- Provider/source identity, owning institution/upstream origin, service/version, method/model/algorithm/software version and date;
- Inputs, assumptions, configuration/scope context and requested capability/mechanism/path/band/region/time range/quality;
- Issue time, valid time, observation time, retrieval time and system/cache time where relevant, in UTC with clear semantics;
- Units, coordinate reference system/geodetic or time frame, spatial/temporal resolution, altitude/reference conventions and complex-path scope (whole path, segment, region/volume, time interval);
- Raw vs processed/derived status, processing/transformation lineage and algorithm/version;
- Provenance category (Catalog §7.1–§7.4) for stored values/records: direct measurement; scaled/interpreted measurement parameter; derived quantity; model-generated estimate; reported/decoded operational observation;
- Quality/uncertainty/bias/coverage/limitations (or “not supplied”/“not assessed”), validation claim scope if any (never inferred);
- License/terms/attribution reference and caching/offline/runtime state;
- Conflict/disagreement/alternative-source context where multiple providers or sources are shown.

### 5.2 Timestamp, units and time semantics

- UTC is canonical; local display may convert but must not lose UTC/context. Issue, valid, observed, retrieved and cached times are distinct and clearly labeled; do not conflate retrieval time with observation/valid time.
- Units, coordinate/time frames, resolutions and calibration/quality flags are explicit; missing metadata is shown as unknown/not supplied and limits interpretation.
- Operational-report (category-5) data is not calibrated measurement; absence of reports/spots never implies absence of propagation. Category-5 caveats and network/activity bias remain visible.

### 5.3 Reproducibility and non-rewriting

- Saved analyses/exports/snapshots preserve provider/source/version, data vintage/retrieval metadata, inputs/assumptions/geometry/time windows, transformations and limitations; historical predictions/results are never rewritten in place.
- Offline/cached snapshots clearly identify source date/version/cache state; users can distinguish historical snapshot content from current live/provider state.
- Export/report artifacts carry required attribution, terms/restrictions and provenance; if provider terms restrict export/redistribution, the product must reflect and respect that boundary (no export claimed/allowed beyond terms).
- Provider disagreement is shown with sources/scope/limitations and is not averaged away into a synthetic universal result; provided uncertainty/limitations remain attached to the originating result.

## 6. Licensing, attribution and legal boundaries

### 6.1 Constraints and unresolved decisions

- Propagation Desk is GPL-3.0; compatible dependencies/contributions are required. Exact license wording (`GPL-3.0-only` vs `or-later`, OD8) and contribution policy remain `[Open]`; this strategy does not resolve OD8 and must not state a final compatibility conclusion without legal review.
- Provider data/model/content terms may restrict caching, export, bundling, redistribution, offline storage or derivative use; legal review is required. GPL-3.0 compatibility applies to code/dependencies/contributions; data/content/models may have separate terms/licenses and must be tracked separately.
- No provider is named/verified in this document; no provider license/terms have been reviewed; no legal advice is given.

### 6.2 Separate asset registry and attribution requirements

Before a provider may be considered for integration, record a separate asset-type license/terms registry entry for at least:

| Asset type | Required records / checks | Product/strategy requirement |
| --- | --- | --- |
| **Code / integration code / dependencies** | License(s), version, compatibility with GPL-3.0 and project policy, attribution/notices, modification/redistribution terms | No incompatible/unknown code dependency assumed allowed; legal review required; no dependency/stacks chosen here |
| **Data** | Source license/terms, access conditions, caching/offline/export/redistribution rights, retention/expiry, attribution, modification/derivative rules | Rights verified before use; product behavior constrained by terms; attribution preserved in data/exports |
| **Models / predictions / outputs** | Terms of use, output ownership/use/redistribution restrictions, retention/caching/export rights, attribution, validation claim limits | Provider output use/export only within terms; model/version/provenance preserved; output availability not validation |
| **Content / reference / educational material** | License/attribution, modification/redistribution terms, review/correction metadata, non-promotional independence | Citation/attribution and review metadata preserved; content remains distinct from Catalog/SEF authority |
| **User/station data** | Privacy/consent/location/callsign handling, export/deletion rights, provider sharing rules, retention (OD12 open) | Minimize exposure; explicit consent/sharing; secure handling; no hidden telemetry; user-controlled deletion/export as decided |

### 6.3 Attribution, terms change and restrictions

- Attribution and license notices must appear where required and travel through exports/snapshots; provider identity/branding must not imply endorsement, and product displays must not remove required notices.
- Terms/license version, source URL/document, retrieval date and reviewer are recorded; unclear terms escalate for legal review; if terms conflict with required product behavior/caching/export/offline, that provider/scope is marked conditional/not viable rather than assumed permitted.
- Terms/license/privacy changes trigger revalidation (§10.4); historical records retain which terms/version applied; future caching/export/use must be reassessed; no silent relicensing or retroactive claim.

## 7. Caching, offline data, export and retention

### 7.1 Policy requirements

- Cache/store/offline/export only where provider licenses/terms permit; the permission basis and scope are recorded per provider/asset; if unknown or forbidden, caching/offline/export for that scope is disabled/not offered and shown as such.
- Cached/offline data is clearly dated: source/version, data vintage, retrieval time, cache age and state (`RUNTIME-CACHED`/`RUNTIME-STALE`/`RUNTIME-PARTIAL` as applicable) are visible; never label cached/offline content `RUNTIME-LIVE`; stale/partial is explicit.
- No silent fallback from live to cache/other provider: if live is unavailable, show `RUNTIME-UNAVAILABLE`/`RUNTIME-FAILED` or offline/cached state and related limitations; users can see what is live, cached, stale or unavailable.
- Offline packs/cached stores carry provenance, license/attribution/restriction metadata, source/version/date, coverage/limitations and integrity/size context; only content permitted to be cached/offline is included.
- Saved analyses/snapshots retain provider/source identity/version/retrieval/terms/attribution/provenance even if provider later changes/disappears; they are not rewritten to current data; snapshots containing restricted/export-forbidden data must reflect those restrictions and not be presented as permitted beyond terms.
- Retention/expiry/deletion: per-provider terms and user controls must be respected; offline/cached data must be deletable/refreshable under user control; local-first/privacy requirements from Product Brief §13/§14.2 (`[Recommendation]`/assumption A2) are design direction pending confirmation. Specific retention tiers/durations, expiry rules and lifecycle details remain `[Open]` (OD12) and must not be invented in this document.
- Data volume/bounded storage/performance budgets (R9/§13) are `[Recommendation]`/`[Open]`; strategy requires explicit storage/age/coverage visibility and no hidden unbounded collection, without choosing implementation or numeric budgets.

### 7.2 Provider unavailability and offline behavior

- Local-first/offline capability is a product direction (`[Recommendation]`/A2 to validate), not a guarantee that every provider's data can be used offline; provider terms take precedence for each asset.
- When offline or provider unavailable, core catalog/education/explanations/previous saved analyses remain usable as applicable; provider-dependent results show unavailable/stale/cached states and missing data; no fabricated placeholder values or silent substitution.
- Historical snapshots preserve the provider version/data vintage used at the time; users can see that newer provider state may differ.

## 8. Capability declaration and due-diligence evaluation

### 8.1 Capability declaration record (required fields)

The declaration is a product-level governance record, not an implementation schema. Required fields (explicitly `unknown`/`not supplied`/`not assessed` where unknown):

| Field group | Required content | Evidence/verification rule |
| --- | --- | --- |
| **Identity/ownership** | Provider/service name, owning institution/operator, version/product ID, authoritative docs/contact, status/date, conflict/independence disclosure | Verify against official documentation/recorded source; unverified claims marked |
| **Category/role** | One or more §2.2 categories; raw/processed/model/prediction/detection/content role; upstream owner if distinct | Category is grouping, not integration/validation claim |
| **Capability scope** | Declared mechanism/phenomenon/mode/path type/band/frequency/region/geomagnetic context/time range/quality and output quantities; explicit unsupported/out-of-scope requests | Evidence from official docs/test; gaps/limitations recorded; no Catalog record creation implied |
| **Method/inputs/outputs** | Method/model/product type, required inputs/assumptions, output form/evidence class, units, resolution, deterministic/statistical/climatological/nowcast/event nature, whole-path/segment/volume/time-interval scope | Verify scope/assumptions; service-design models not presented as amateur validated; OD4/OD6 boundaries respected |
| **Provenance/lineage** | Source institution/network, direct/derived processing chain, algorithm/software/version, transformations, retrieval time, original vs derived | Record evidence/version; no hidden mixing; category 1–5 preserved per value/record |
| **Coverage/history** | Spatial/regional/band/path/time coverage, resolution/gaps, cadence/latency, history depth/archive, historical vs current status | Verify claims; unknown/gaps explicit; no implied global coverage |
| **Quality/uncertainty/limits** | Calibration/quality flags, uncertainty or “not supplied”, known bias/sparsity, validation evidence/scope/independence, limitations | Preserve provider-supplied or documented; never infer/fabricate confidence or validation |
| **Capability/terms/access** | License/terms URLs/versions/dates, attribution, caching/offline/export/redistribution rights, access/auth method, quota/rate limits, cost/commitment | Verified before integration; legal review flags; no purchase/access commitment in draft |
| **Operational/health** | Availability/SLA/status history, error/degraded behavior, support/maintenance/deprecation policy, diagnostics/privacy/security notes | Evidence/limits recorded; no silent fallback/mixing; credential/privacy requirements |
| **Complex-path applicability** | Whether outputs apply to whole path/segment/region-volume/time interval; moving-object/ephemeris/accuracy/time-frame limits | Declared scope preserved; no overgeneralization |
| **Review/evidence metadata** | Source URLs/doc titles/versions/clauses, retrieval dates, reviewer, verification state, limitations, next review trigger | Traceable evidence; declared vs verified distinguished; record version/date |

### 8.2 Due-diligence evaluation requirements

The accepted `PD-PROV-001` plan's checklist **DD-01–DD-21** is the working checklist baseline; it covers, at minimum:

- **Identity/access:** provider identity/conflict (DD-01), verified access/auth/terms of access (DD-02);
- **Legal/licensing:** licenses/terms for code/content/data/model (DD-03), caching/offline/export/redistribution/retention rights (DD-04), GPL-3.0/asset-license separation and legal review (DD-05);
- **Provenance/quality/scope:** provenance/attribution (DD-06), coverage/scope (DD-07), capability/quality/uncertainty/validation evidence (DD-08), formats/units/time semantics (DD-15), history/archive/reproducibility (DD-17);
- **Operations/cost/lifecycle:** latency/freshness (DD-09), stability/reliability/lifecycle (DD-10), costs/quota (DD-11), change notification/revalidation (DD-18), support/docs (DD-19), exit/removal/continuity (DD-21);
- **Security/privacy/behavior/governance:** privacy/security/credentials (DD-12), errors/degraded/no-fallback (DD-13), scientific validity/limitations (DD-14), provider independence/contract testability (DD-16), non-endorsement/attribution (DD-20).

Evaluation is evidence-first and criterion-by-criterion; no numeric score, weight, ranking, leaderboard or invented confidence. It records citations (document/version/date/clause), provider claim vs independently verified/observed evidence, findings, limitations, gaps and conditions. Legal/privacy/security blockers are escalated; unresolved items remain `unknown/not verified`. Recommendation options are advisory non-binding phrases (e.g., proceed with conditions, hold pending specific evidence, do not pursue for this scope) — not Catalog status values and not provider support claims. Only Product Owner accepts the strategy/decisions; `PD-PROV-003` is the authorized independent review and due-diligence evaluation path.

### 8.3 Candidate provider dossiers (deferred content)

No candidate provider/source has been identified, contacted, tested or evaluated in `PD-PROV-002`; no dossiers are included. When authorized, provider dossiers must record the fields/template below, verified evidence, dated retrieval/terms versions, limitations/conflicts, findings and conditions. A dossier is not a provider endorsement, not a support declaration and not scientific validation.

| Dossier field | Content |
| --- | --- |
| Identity/scope/version | Provider/service identity, owner, category, declared capability scope, date/reviewer |
| Evidence entries | Source title/URL/version/clause, retrieval date, verification result, provider claim vs verified evidence, limitations |
| Checklist results | DD-01–DD-21 outcomes using the accepted working fields (`Evidence not collected`, `Evidence recorded — verification pending`, `Verified`, `Not applicable`, `Blocked — reason`) with rationale/evidence |
| Findings/risks/conditions | Gaps, legal/privacy/security flags, licensing/caching/export restrictions, operational/quality limits, required conditions |
| Recommendation/status | Advisory recommendation to Product Owner, conditions, open items, next review trigger; no automatic Catalog `INTEGRATION-*` assignment |
| Change record | Dossier/evidence version/date/reviewer; terms/API/coverage/status changes and revalidation history |

## 9. Conformance, testing and extension model

### 9.1 Conformance and evaluation requirements

Conformance is evidence that an integration behaves per this strategy and declared capabilities; it is **not** scientific validation, capability evidence (`EVIDENCE-*`) or a guarantee of correctness/fitness. Product-level conformance expectations:

1. **Capability/scope:** outputs match declared capability scope; unsupported requests are explicit; limitations/unknowns visible.
2. **Status/attribute integrity:** exact `INTEGRATION-*`/`RUNTIME-*` values and separations are respected; no `INTEGRATION-MULTIPLE`; multiplicity/coverage/quality/uncertainty/limitations separate; no status inference.
3. **Provenance/time/units:** source/provider/method/version, timestamps (UTC/issue/valid/observed/retrieved), units, coordinate/time frame, scope/geometry, quality/uncertainty/limitations and terms/attribution present as applicable.
4. **Degraded behavior:** timeouts/rate limits/malformed/partial/unavailable are tolerated and surfaced; no silent fallback/source mixing/averaging; diagnostics readable and secret-free; no broken unrelated functionality.
5. **License/terms/caching/offline:** asset license/terms/attribution records, caching/offline/export restrictions and dated cache/offline labels enforced as applicable; no unauthorized redistribution.
6. **Privacy/security:** credentials not exposed in logs/exports/snapshots; untrusted payload handled safely; location/callsign/privacy minimization; no silent executable download.
7. **Reproducibility/snapshots:** saved analyses preserve provider/source/version/inputs/retrieval/provenance/limitations and are not rewritten; provider update/removal does not silently replace them.
8. **Isolation and replaceability:** add/replace/update/disable/remove operations do not require unrelated/provider-specific core changes; provider-owned internals remain isolated; contract/fixtures/attribution checks are feasible.
9. **Evidence hygiene:** conformance findings, checks/fixtures/results, environment/date and limitations are recorded; conformance findings do not change Catalog/SEF statuses.

Conformance checks/tests are planned/defined in future authorized technical/functional/implementation tasks; none are executed or claimed in this document. Recorded fixtures/contract tests/attribution checks are expectations, not a selected test framework.

### 9.2 Extension model requirements (open timing/format)

- **Internal seam first:** extension/provider mechanisms must preserve provider independence, common contract, declared capabilities and provider-owned internals without unrelated changes; external/public extension authoring timing is `[Open]` (OD11) and public provider/content marketplace is a provisional out-of-scope boundary (`[Open]`, Product Brief §14.4).
- Any future provider/content extension must pass the same identity/due-diligence/licensing/attribution/conformance/status/privacy requirements; no extension can declare itself supported/validated or bypass Product Owner/governance.
- No plugin/package format, download channel, executable-code loading mechanism, dependency policy or public extension API is chosen in this document. Product Brief privacy/security requires external data as untrusted and no silent executable code download; extension design must satisfy that when later authorized.
- Content-source extensions follow the same provenance/attribution/licensing/review rules; educational/content material remains distinct from Catalog/SEF authority and scientific validation.
- Provider compute/ownership boundary (which deterministic capabilities are product-owned vs provider-supplied) remains `[Open]` (OD6); this strategy defines contract metadata/behavior without deciding that boundary.

## 10. Due-diligence process, evidence records and revalidation

### 10.1 Process (from accepted `PD-PROV-001` plan)

1. **Scope/candidate authorization:** Product Owner authorizes categories/candidates/assessment scope; no provider is implied supported by being considered.
2. **Intake/pre-screen:** collect identity/category/docs/terms; screen obvious blockers (missing identity/access, terms incompatible with intended use, license conflicts); record rationale.
3. **Evidence collection:** official docs/terms/licenses/API/data docs/status/history/samples with title/version/date/clause; authorized limited access tests only, respecting terms/credentials rules; no unverified claims.
4. **Checklist completion:** DD-01–DD-21 per candidate/scope with evidence references/verification state; record unknown/not verified gaps.
5. **Legal/licensing/privacy review:** asset-license registry, compatibility/privacy/security notes, legal review flags; resolve or escalate OD8/OD12/terms issues.
6. **Capability/scope/contract verification:** map declared capabilities to scope/Catalog references without creating records/validation claims; verify provenance/time/format/degraded/caching/attribution/contract-test feasibility; record limitations/conditions.
7. **Independent review and Product Owner decision:** `PD-PROV-003` frozen-package independent review and due-diligence findings/recommendation; Product Owner accepts/conditions/rejects; no OpenCode/reviewer acceptance or provider support claim; statuses/decisions recorded with evidence.
8. **Publish/update records:** only authorized changes; provider status/attributes/multiplicity/runtime separate; dossiers distinguish facts/claims/open questions/legal flags; no secrets/restricted data in public docs.

### 10.2 Evidence/record template (working fields, not Catalog status)

| Field | Requirement |
| --- | --- |
| Record identity/revision | Provider/source reference (scheme to be decided later), category/scope, record version/date/author/reviewer |
| Evidence entry | Source title/URL/version/clause, retrieval/access date, provider claim vs verified/observed evidence, direct quote/paraphrase/location, limitations |
| Checklist result | DD ID, working verification field (`Evidence not collected`/`Evidence recorded — verification pending`/`Verified`/`Not applicable`/`Blocked — reason`), rationale, gaps/conflicts, owner/next action |
| Risk/escalation log | Legal/licensing/privacy/security/operational/quality findings, conditions, required Product Owner/legal decisions |
| Recommendation/decision | Advisory recommendation, conditions/limitations, Product Owner decision reference/date, no automatic status assignment |
| Revalidation | Triggers/next review date/status (where approved), change history/version/date, preserved past evidence |

### 10.3 Dossier admission and non-endorsement

- No dossier/candidate provider content is admissibility evidence by itself; only verified, dated evidence reviewed under this strategy counts; unverified claims remain clearly labelled.
- Provider naming/display must not imply product endorsement; attribution/branding terms verified; provider disagreement/limitations visible; no provider declared supported before completed due diligence and Product Owner decision.
- Candidate dossiers/provider-by-provider terms/coverage matrices will be added only after authorized research/due diligence (`PD-PROV-003` or separately authorized work) and acceptance; this document contains none.

### 10.4 Revalidation triggers

Revalidation is required when any of the following occur (not exhaustive; no fixed review interval is set in this document; cadence/date approval is `[Open]`):

- Provider terms/license/privacy policy or attribution/branding requirements change;
- API/schema/version/format/units/time-frame changes or breaking changes/deprecation/maintenance;
- Significant coverage/latency/freshness/quality/availability/outage/ownership/cost/security changes or observed degradation;
- Provider discontinued, replaced, disabled or removed;
- Catalog/SEF/Product Brief scope, status vocabulary, provenance or evidence rules change affecting declared scope;
- Product Owner-approved review date/trigger or legal/regulatory requirement;
- A saved analysis is reproduced and depends on a provider/source whose version/terms/availability has changed.

Revalidation updates the evidence/decision records with dates/versions and preserves prior history; historical snapshots/labels are not rewritten. Cached/offline data affected by terms changes must be reassessed against current terms; export/retention behavior follows verified rights.

## 11. Open decisions, risks and gaps

### 11.1 Product Brief decisions/research mapped to this strategy

| ID | Status in Product Brief | Impact / strategy treatment (not resolved here) |
| --- | --- | --- |
| **OD5** Provider strategy and default provider set | `[Open]` | Strategy defines governance/contract; default provider set/selection not chosen; curated defaults only after due diligence/Product Owner decision; extension seam preserved; no unsupported claims |
| **OD6** Compute ownership (product vs providers) | `[Open]` | Contract metadata/behavior defined without deciding which deterministic capabilities product owns vs provider supplies; must be decided before scope-specific claims |
| **OD8** License wording (`GPL-3.0-only` vs `or-later`) and contribution policy | `[Open]` | Compatibility analysis/legal review remains conditional; no final licensing decision; asset registry tracks separate licenses |
| **OD11** Public provider/content extension model/timing | `[Open]` | Internal provider separation common contract required; public extension format/marketplace/timing not decided; internal seam first |
| **OD12** Offline/data retention and user lifecycle | `[Open]` | Strategy requires explicit cache/offline labels/user controls/terms compliance; retention tiers/expiry/deletion details require Product Owner decision |
| **OD4** Detection scope | `[Open]` | Strategy uses derived propagation-event/condition detection framing; receiver-level signal detection scope not assumed or decided |
| **OD1** MVP selection | `[Open]` | No MVP/provider default selected; provider evaluation feeds later discovery/MVP decision |
| **R3** Provider/source due diligence | `[Research]` | No candidate research/access/terms verification done; DD-01–DD-21 checklist governs future evidence |
| **R7** Data licensing and privacy | `[Research]` | Legal compatibility matrix, privacy/location/callsign/data handling remain open; no legal advice |
| **R8/R9/R10** uncertainty/data-volume/MVP evaluation | `[Research]` | Provider-supplied uncertainty/data volume and MVP criteria feed later discovery; no invented confidence/budgets/scores |
| **A2/A3** local-first/offline and provenance/comparison assumptions | To validate | Strategy supports local-first/provenance requirements as product direction; user validation remains outstanding |

### 11.2 Open gaps and risks

The open gaps **PROV-G-01–PROV-G-15** from the accepted `PD-PROV-001` plan remain open and apply to this strategy (no candidate provider researched; legal/licensing review and OD8 unresolved; provider-specific terms/caching/offline/export unknown; no access/API/quota tests; capability/multiplicity/coverage schema refinement; credential/privacy/security mechanisms undecided; contract/conformance/extension details open; pricing/budget unknown; operational SLA/deprecation/revalidation cadence open; compute ownership open; retention policy OD12 open; attribution/non-endorsement terms unknown; dossier template proposed; Product Brief/user/MVP evidence incomplete; privacy/legal review outstanding). No gap is silently closed by this document.

Key strategy risks (to manage, not resolved claims):

- **Licensing/terms conflict:** a provider's terms may prohibit caching/offline/export/bundling/redistribution required for some product use; must be verified before integration and reflected as restriction/conditional availability; no assumption of permission.
- **Unverified provider claims:** provider documentation/marketing may overstate coverage, latency, quality or validation; due diligence distinguishes declared vs verified and records limitations.
- **Status/attribute conflation:** confusing integration status with multiplicity, coverage, runtime, evidence or implementation could imply unsupported capability/validation; exact separation/display rules in §3 are mandatory.
- **Silent fallback/source mixing:** could hide failure/staleness or disguise disagreement; explicit states/provenance/limitations and user-visible diagnostics required.
- **Provider lifecycle/change:** API/version/terms/ownership/outage changes may invalidate prior evidence/cached data; revalidation and historical snapshot preservation required.
- **Privacy/security:** credentials, location/callsign/personal data and untrusted external payloads require secure/minimized handling; no implementation mechanism selected; legal/privacy review open.
- **Conformance mistaken for validation:** passing contract checks/tests does not prove scientific validity/capability; evidence remains governed by Catalog/SEF.
- **Open decisions blocking finalization:** OD5/OD6/OD8/OD11/OD12 and legal review may change provider scope/contract details; draft maintains open markers rather than inventing decisions.

### 11.3 Product Owner acceptance and remaining decisions

The Provider Integration Strategy v0.1 was accepted by the Product Owner on 2026-12-29 (“1 aceptado”); acceptance is administrative and does not resolve open decisions, authorize provider selection/support or complete provider due diligence.

1. Provider categories/definitions and product-level contract expectations in §2/§4 are part of the accepted strategy within confirmed Product Brief boundaries; proposed operational usage notes for `INTEGRATION-*` and status/attribute display (§3) remain subject to Catalog/Product Owner governance where applicable.
2. Licensing/attribution, caching/offline/retention, privacy/security, provenance/reproducibility, health/degraded, conformance/evaluation and extension-governance requirements in §4–§10 are part of the accepted strategy, subject to the open decisions/legal review listed in §11.
3. OD5/OD6/OD8/OD11/OD12/OD4/OD1 and R3/R7/R8/R9/R10 remain open unless separately decided; acceptance is not provider selection, legal advice, scientific validation or authorization for any provider integration.
4. `PD-PROV-003` independent review/due-diligence evaluation was authorized 2026-12-29; independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS` (R-01 Minor applied metadata-only; R-02/R-03 informational synchronized in README/backlog; R-04 informational unchanged; no Critical/Major; reviewer hash recomputation limitation recorded; author-side 10/10 hashes/package digest match); evidence-limited matrix records 0 candidate providers/no provider-specific evidence; `PD-PROV-003` is `ACCEPTED` 2026-12-29 (acceptance does not complete provider due diligence or imply provider support); candidate provider dossiers/provider-by-provider assessments require separate verified research and Product Owner authorization.

## 12. Review and change record

### 12.1 Version and change history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-29 | Accepted by Product Owner 2026-12-29 (“1 aceptado”); R-01 metadata-only correction 2026-12-29 after `PD-PROV-003` independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS`; `PD-PROV-003` `ACCEPTED` 2026-12-29; post-acceptance metadata update 2026-12-29; acceptance unchanged; not provider due diligence/support | Initial Provider Integration Strategy: provider categories; status/attribute separation; product-level contract/lifecycle expectations; provenance/timestamps/reproducibility; licensing/attribution/GPL-3.0 boundaries; caching/offline/export/retention policy; capability declaration; due-diligence/evaluation requirements; conformance/extension requirements; open decisions/gaps; no provider named/selected/supported; no provider dossiers; no stack/architecture/MVP/implementation; reviewed draft v0.1 baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`; final accepted baseline SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; R-01 metadata-only corrected baseline SHA-256 `10e1256a8659c51ed355671571a5372d769e7ba353115e3204ca584c097cc2a4`; acceptance metadata update 2026-12-29; R-01 metadata-only correction 2026-12-29 (§1.2/§1.4/§3.1/§11.3/§12/Appendix A/header/footer; no policy/content/scope/status change); `PD-PROV-003` acceptance metadata update 2026-12-29 (§1.2/§11.3/§12.1–§12.2/Appendix A/header/footer; no policy/content/provider status change); current metadata-updated document SHA-256 recorded in README/backlog | `PD-PROV-002`; accepted `PD-PROV-001` plan; Product Brief §9/§14/§15; Catalog v1.0 §4/§7/§8/§9/§12/§13; Scientific Evidence Framework v0.2; Family 07 v0.2 boundaries; Product Owner acceptance 2026-12-29; `PD-PROV-003` independent review report and acceptance 2026-12-29 |

### 12.2 Review and approval record

| Stage | Task | Status | Notes |
| --- | --- | --- | --- |
| Draft development | `PD-PROV-002` | `ACCEPTED` (Product Owner, 2026-12-29) | Draft v0.1 and QA/traceability report `docs/drafts/PD-PROV-002_PROVIDER_INTEGRATION_STRATEGY_QA_REPORT.md`; authorized by Product Owner 2026-12-29 (“autorizado”) after `PD-PROV-001` acceptance; accepted with Provider Integration Strategy v0.1 |
| Product Owner review/acceptance | `PD-PROV-002` | `ACCEPTED` 2026-12-29 (“1 aceptado”); R-01 metadata-only correction applied 2026-12-29; acceptance unchanged | Provider Integration Strategy v0.1 and task `PD-PROV-002` accepted; reviewed draft v0.1 baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`; final accepted baseline SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; acceptance metadata update 2026-12-29; R-01 metadata-only correction 2026-12-29 (metadata synchronization only; no policy/content/scope/provider status change); R-01 metadata-corrected baseline SHA-256 `10e1256a8659c51ed355671571a5372d769e7ba353115e3204ca584c097cc2a4`; `PD-PROV-003` `ACCEPTED` 2026-12-29; post-acceptance metadata update 2026-12-29; current metadata-updated document SHA-256 recorded in README/backlog; no provider selected/supported; no provider dossiers; acceptance does not complete provider due diligence or imply provider support; only Product Owner accepts; no scientific validation/legal advice |
| Independent review / due diligence evaluation | `PD-PROV-003` | Completed independent review report 2026-12-29 — verdict `APPROVED WITH MINOR FINDINGS`; `PD-PROV-003` `ACCEPTED` 2026-12-29 (report advisory; acceptance does not complete provider due diligence or imply provider support) | Report `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `635dfddaadc98f86116381c4fc61696ec698796d8eb0287ea1f876b4e159e3fc`), reviewer Grok 4.7 in separate OpenCode session (not author; session ID unavailable due shell permission denial); reviewer could not recompute manifest hashes (shell permission denial; recorded limitation); author-side recomputation confirms all 10 frozen §4 hashes and package self-digest match; R-01 Minor (metadata sync applied 2026-12-29 under authorized metadata-only correction; acceptance unchanged), R-02/R-03 Informational (bookkeeping synchronized in README/backlog), R-04 Informational (matrix heading unchanged); no Critical/Major; 0 candidate providers/no provider-specific evidence; report is advisory and not acceptance/provider support/legal/scientific validation; `PD-PROV-003` accepted 2026-12-29; acceptance does not complete provider due diligence or imply provider support |

Open decisions/limitations are recorded in §11 and Product Brief §15. This document is not authoritative over the Catalog, Scientific Evidence Framework or Product Brief; changes require traceable version entries and preserve stable IDs/source/status governance. No provider support, scientific validation, capability assessment or legal conclusion is claimed; acceptance is administrative and does not close open decisions/gaps.

## Appendix A — Coverage and QA verification for this document

| Check | Result |
| --- | --- |
| Provider categories and terminology | §2 covers all Product Brief §9 categories (prediction, observation, detection, environmental/geospatial, astronomical/orbital, station/site, content potential) and boundaries; no provider named/selected |
| Status/multiplicity/coverage/runtime separation | §3/§7 use exact Catalog `INTEGRATION-*` (no `INTEGRATION-MULTIPLE`), `RUNTIME-*`, `EVIDENCE-*`, `IMPL-*`, knowledge status and separate multiplicity/coverage/quality/uncertainty attributes |
| Product-level contract/lifecycle | §4 contract facets, degraded/error behavior, add/replace/update/disable/remove and lifecycle gates covered; no stack/architecture/API/protocol/schema selected |
| Provenance/timestamps/reproducibility | §5 covers source/version/method/inputs/assumptions/UTC issue-valid-observed-retrieved times, units/coords, complex-path scope, category 1–5, saved-analysis immutability and provider disagreement |
| Licensing/attribution/legal boundaries | §6 covers separate asset license registry (code/content/data/model), GPL-3.0, OD8 open, terms restrictions, legal review, attribution/non-endorsement; no provider terms verified/legal advice |
| Caching/offline/export/retention | §7 covers terms-limited caching/offline/export, dated cached/offline states, no live mislabel, no silent fallback, snapshots/provenance, user controls, OD12/R9 open |
| Capability declaration and evaluation | §8 covers required fields, DD-01–DD-21 reference/minimum domains, evidence-first non-score evaluation, dossier template, no unverified dossiers/provider claims |
| Conformance and extension model | §9 covers conformance expectations (not scientific validation), provider isolation/testability, internal-seam/OD11 open, no plugin/format/stack chosen |
| Due-diligence process/revalidation | §10 covers workflow, evidence/record template, dossier admission/non-endorsement, change/revalidation triggers |
| Open decisions/risks/gaps | §11 maps OD5/OD6/OD8/OD11/OD12/OD4/OD1, R3/R7/R8/R9/R10, A2/A3 and PROV-G-01–PROV-G-15; no decision silently resolved |
| Authority/existence boundaries | No Catalog/Product Brief/SEF/Family/AGENTS/LICENSE changes by this task; no `docs/TECHNICAL_DISCOVERY.md`/other planned doc created; no linked-entity records/source keys/statuses created |
| Markdown/tables/links | Tables/headings/relative links checked; no broken local link; accepted v0.1 |
| Product Owner acceptance and R-01 metadata correction | Provider Integration Strategy v0.1 accepted by Product Owner 2026-12-29 (“1 aceptado”); reviewed draft v0.1 baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`; final accepted baseline SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; acceptance metadata update 2026-12-29; R-01 metadata-only correction applied 2026-12-29 (no policy/content/provider status change; acceptance unchanged); current metadata-corrected hash in README/backlog; task `PD-PROV-002` `ACCEPTED`; no provider support/scientific validation/legal advice |
| Independent review (PD-PROV-003) | Report `docs/drafts/PD-PROV-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `635dfddaadc98f86116381c4fc61696ec698796d8eb0287ea1f876b4e159e3fc`) delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS`; R-01 Minor applied metadata-only 2026-12-29; R-02/R-03 informational synchronized in README/backlog; R-04 informational unchanged; no Critical/Major; reviewer could not recompute hashes (recorded limitation); author-side 10/10 hashes and package digest match; 0 candidate providers/no provider-specific evidence; `PD-PROV-003` `ACCEPTED` 2026-12-29; report not acceptance/provider support/legal/scientific validation; acceptance does not complete provider due diligence or imply provider support |
| Known limitations | No provider research/access/terms/legal/scientific review; no candidate dossiers; Product Brief Draft; open decisions/gaps remain; `PD-PROV-003` independent review report delivered and task `ACCEPTED` 2026-12-29; acceptance does not complete provider due diligence or imply provider support; not scientific validation/capability assessment |

*End of Provider Integration Strategy (v0.1, `PD-PROV-002`). Accepted by the Product Owner on 2026-12-29; reviewed draft baseline SHA-256 `ef6d2c829379246b5bfffee0678d9f69d4cd0171890df0943b7e35ec6cf56502`; final accepted baseline SHA-256 `3a1e8b3c4f8a900f80d5ee295c9759f3d2c3fb827c13aeb7f55d3e8ad03f21d6`; acceptance metadata update and R-01 metadata-only correction 2026-12-29; R-01 metadata-corrected baseline SHA-256 `10e1256a8659c51ed355671571a5372d769e7ba353115e3204ca584c097cc2a4`; `PD-PROV-003` acceptance metadata update 2026-12-29; current metadata-updated document SHA-256 recorded in README/backlog; acceptance unchanged. No provider is selected, named, endorsed or declared supported; no provider dossiers are included; all Catalog/SEF/Product Brief authorities remain unchanged; `PD-PROV-003` independent review report delivered 2026-12-29, verdict `APPROVED WITH MINOR FINDINGS`, task `ACCEPTED` 2026-12-29; acceptance does not complete provider due diligence or imply provider support; open decisions and gaps PROV-G-01–PROV-G-15 remain open.*
