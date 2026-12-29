# Product Brief — Propagation Desk

> **Status:** Draft for Product Owner Approval  
> **Date:** 2026-12-22  
> **License:** GPL-3.0 [Confirmed; exact “only” vs “or-later” wording Open]  
> **Source:** Canonicalized from [`docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`](drafts/PRODUCT_BRIEF_PROPOSAL.md), which is retained unchanged as historical discovery material.  
> **Documentation index:** `docs/README.md`  
> **Revision:** Incorporates the Phase 1 review refinements and the approved Phase 2.2.1/2.3 taxonomy: six conceptual dimensions (including channel effects and impairments), `MET` linked entity, `CAP-*` capability identifiers, Provider Integration Status terminology, five value-origin/evidence provenance classes, complex propagation paths, full-domain coverage, MVP as an open decision, canonical catalog authority, and planned companion/family documents.

**Labels used throughout**

- **[Confirmed]** — required by the product vision, the established architectural principles, or the Phase 1 review.
- **[Recommendation]** — proposed for discussion and approval.
- **[Open]** — requires a product decision or stakeholder agreement.
- **[Research]** — requires scientific, technical, provider, legal or user evidence before becoming a decision.

**Revision summary**

1. The propagation catalog is now explicitly **multi-dimensional** with **six conceptual dimensions** (mechanisms; named phenomena; modes and path geometries; communication path architectures; media, environmental and reception context; channel effects and impairments) and does not equate them.
2. The product must conceptually support **complex, time-dependent and multi-segment paths** involving moving objects, scattering/reflection volumes and astronomical bodies.
3. Full propagation-domain coverage is preserved, with six **independent status facets** per catalog concept: catalogued, explained, observable, detectable, predictable and scientifically validated; linked `MET` metrics and observation provenance classes remain separate from the six dimensions.
4. **HF Skywave Path Workbench remains a candidate MVP, not a confirmed decision.** Alternative candidates and selection criteria are retained.
5. The Product Brief remains authoritative for vision, scope, principles and requirements; `docs/PROPAGATION_CATALOG.md` is the canonical existing catalog baseline for taxonomy, stable identifiers, linked entities, capability methodology, status vocabularies and source/version governance, while planned detailed family and companion documents extend it without contradiction.
6. **MVP selection criteria revised (2026-12-29):** §12.3 separates selection, build and public release; requires only proportionate minimums at selection; uses GO, GO WITH CONDITIONS and HOLD selection outcomes; and preserves the Catalog/scientific integrity boundaries. That revision alone selected no MVP.
7. **MVP direction selected (2026-12-29):** following the revised §12.3 criteria, the Product Owner selected **MVP-A — HF Skywave Path Workbench** as the initial MVP direction with outcome **GO WITH CONDITIONS**. No stack, architecture, provider or implementation is selected; conditions are recorded in `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`.

---

## 0. Document authority and companion documents

### 0.1 Purpose of the Product Brief [Confirmed]

`PRODUCT_BRIEF.md` is the authoritative document for:

- Product vision, objectives and scope.
- Target users, needs and main usage scenarios.
- The conceptual foundations of the propagation domain.
- High-level functional capabilities and product modules.
- Product principles, constraints and non-goals.
- MVP philosophy and candidate directions.
- Non-functional product requirements.
- Product-level open decisions and research topics.

It is **not** the implementation specification. It must not select a technology stack, define software architecture, design persistence or APIs, or commit to implementation details.

### 0.2 Companion documents [Recommendation]

`docs/PROPAGATION_CATALOG.md` is the **existing canonical Propagation Catalog v1** (baseline; detailed family research is developed progressively). The planned Functional Specification, Provider Integration Strategy and Scientific Evidence and Validation Framework have **not been created yet**; their filenames are reserved in the documentation index (`docs/README.md`). The planned catalog family documents under `docs/catalog/` are also not yet created.

| Document                                         | Authoritative for                                                                                                                                                                                               | Not duplicated in the Product Brief                                                                                             |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Propagation Catalog** (`docs/PROPAGATION_CATALOG.md`) — **existing baseline** | Six conceptual dimensions and classification boundaries; stable concept identifiers (`CON-*`); linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`); capability identifiers (`CAP-*`); typed relationships; communication path architectures; five observation provenance categories; capability assessment methodology; independent status vocabularies; cross-family concept index; scientific uncertainties; source/version register; governance; planned family-document scopes. | Full per-family concept entries, applicability matrices and educational detail belong to the planned family documents; the Brief retains vision, scope and product requirements. |
| **Catalog family documents** (`docs/catalog/01…07`, **planned**) | Detailed per-family scientific concept research, applicability, evidence, capability assessment cells and educational notes within the catalog taxonomy/IDs/rules. | Detailed per-concept definitions, frequency/region applicability matrices, source-by-source scientific detail and review status. |
| **Functional Specification** (`FUNCTIONAL_SPECIFICATION.md`, planned) | Detailed capability behavior, user flows, views, states, empty/error/degraded behavior, accessibility requirements, export/report behaviors and acceptance criteria.                                            | Detailed screen flows, field behavior, validation rules, UI states and capability acceptance criteria.                          |
| **Provider Integration Strategy** (`PROVIDER_INTEGRATION.md`, planned) | Provider categories, product-level contract expectations, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, health/error semantics, evaluation and extension model. | Detailed provider contract, candidate provider dossier, provider-by-provider terms/coverage assessment, integration evaluation. |
| **Scientific Evidence and Validation Framework** (`SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, planned) | Evidence vocabulary, validation scope, method/data quality rules, uncertainty/confidence semantics, comparison criteria, scientific review and citation policy, detailed validation procedures, evidence levels, validation metric definitions (distinct from the Catalog's `MET` metric definitions), review workflow and claim-approval rules. | Detailed validation procedures, evidence levels, validation metric definitions, review workflow and claim-approval rules. |

Additional planned planning and technical documents — `TECHNICAL_DISCOVERY.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `DEVELOPMENT_BACKLOG.md` and ADRs (`docs/adr/`) — are indexed in `docs/README.md`; none has been created yet.

**Authority relationship:** The Product Brief owns *what* the product is, *why* it exists and its approved product scope/principles/requirements. `docs/PROPAGATION_CATALOG.md` owns the approved propagation taxonomy, stable identifiers, linked entity definitions, capability assessment methodology, independent status vocabularies, cross-family concept index and source/version governance; it is authoritative for those topics and must not contradict the Product Brief. Planned `docs/catalog/` family documents own detailed per-family concept entries within that taxonomy and must reference catalog IDs rather than redefining them. Planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` owns detailed evidence/validation governance; the catalog records minimal `EVD`/evidence-status methodology and source references and must not pre-empt that framework. The Catalog owns `MET` metric definitions/boundaries; the framework owns validation metric definitions and procedures. Cross-reference stable identifiers rather than copying definitions between documents. [Recommendation]

---

## 1. Product vision and objectives

### 1.1 Vision [Confirmed core; refined wording Recommendation]

> **Propagation Desk is an open-source desktop workbench that helps amateur radio operators explore, predict, monitor, compare and understand radio propagation for any relevant communication path — between fixed or moving locations, directly or through intermediate objects, volumes or astronomical bodies, across time and across mixed propagation mechanisms and amateur frequency bands — with provenance, uncertainty and scientific honesty visible at the point of use.**

Propagation Desk connects four things that are often separated:

1. **What models and methods estimate could happen** — predictions.
2. **What is actually reported or measured** — observations.
3. **What appears to be happening now or has happened** — detections derived from evidence.
4. **Why it happens and how to interpret it** — contextual, scientifically grounded education.

It is neither a prediction calculator alone nor a live spot map alone. It must accommodate simple direct links and complex, time-dependent, multi-segment communication paths without assuming every communication is a direct path between two fixed terrestrial stations.

### 1.2 Objectives

| ID  | Objective                                            | Desired outcome                                                                                                                                                                                                   |
| --- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| O1  | **Explore any relevant path or scenario**            | Define fixed or moving endpoints, direct or multi-segment paths, intermediate objects, scattering/reflection volumes or astronomical bodies, a time or time range, bands and mechanisms or phenomena of interest. |
| O2  | **Predict possibilities across bands**               | Where prediction capabilities exist, obtain per-band/per-path/per-mechanism outlooks with assumptions, scope, uncertainty, coverage and limitations — never presented as guarantees.                              |
| O3  | **Monitor actual conditions**                        | View live and historical observations from multiple source types with source identity, freshness, quality, coverage and known bias.                                                                               |
| O4  | **Detect and investigate events**                    | Derive, inspect and explain candidate openings/events from evidence, clearly separated from raw observations and predictions.                                                                                     |
| O5  | **Compare prediction with reality**                  | Align predictions, observations and detections over time and path segments, inspect agreement and disagreement, and save the comparison reproducibly.                                                             |
| O6  | **Understand the physics**                           | Explain mechanisms, phenomena, modes, path types, metrics and limitations at multiple depths, with diagrams, examples and scientific grounding.                                                                   |
| O7  | **Remain useful when providers fail**                | Continue operating with available data, clearly label stale/partial/unavailable states, and never silently substitute or mix sources.                                                                             |
| O8  | **Be extensible without core changes**               | Add, replace, update, disable or remove prediction, observation, detection, environmental or other providers without changing unrelated providers or the core.                                                    |
| O9  | **Preserve trust and reproducibility**               | Revisit any analysis with its path geometry, time window, inputs, provider versions, data vintage, provenance and limitations intact.                                                                             |
| O10 | **Cover the whole propagation domain progressively** | The conceptual catalog and knowledge model cover all relevant mechanisms, phenomena, modes, path types and factors from the start, even while implementations arrive in stages.                                   |
| O11 | **Represent complex paths honestly**                 | Model direct, multi-segment, moving-object, volume-scattering, astronomical-body, time-dependent and mixed-mechanism paths; show which mechanism applies where and when.                                          |
| O12 | **Distinguish evidence classes everywhere**          | Predictions, observations, detections, comparisons and explanations remain visibly distinct in data, visuals, exports and education.                                                                              |

### 1.3 Provisional non-goals [Open]

- Antenna design, simulation, matching and construction — Antenna Desk’s domain; any integration boundary is open.
- Transmitter/rig/SDR control, contest logging or general station automation — unless user research establishes a need and scope.
- Safety-critical or certified operational forecasting.
- A social network, mandatory cloud account or telemetry service.
- Claims of scientific accuracy beyond documented evidence and scope.

---

## 2. Target users and user needs

### 2.1 User groups [Recommendation to validate]

| User group                                    | Context                                                                                                          | Core needs                                                                                                                                                       |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HF operators, DXers, contesters**           | Daily operating, DX hunting, contest planning                                                                    | Current and forecast path conditions, band/time choice, evidence versus prediction, explanation of uncertainty.                                                  |
| **VHF/UHF/SHF weak-signal operators**         | Sporadic E, tropospheric ducting, troposcatter, meteor scatter, aurora, TEP, aircraft scatter, rain scatter, EME | Short-lived event windows, geometry, mechanism attribution, source freshness, alerts, comparison with observed activity.                                         |
| **Satellite operators**                       | LEO/MEO/HEO/amateur satellites, relay/transponder paths                                                          | Moving-path geometry, pass windows, segment/band links, orbit-data provenance, station context.                                                                  |
| **Portable/field operators**                  | POTA, SOTA, EMCOMM, QRP; intermittent or no connectivity                                                         | Offline data with dated freshness, terrain/horizon context, quick path assessment, low-bandwidth presentation.                                                   |
| **Learners, new operators, SWLs, educators**  | Self-study, club training, classroom use                                                                         | Plain-language explanation, visual intuition, guided experiments, trustworthy references, clear distinction between teaching simplification and live prediction. |
| **Experimenters and propagation researchers** | Model comparison, event analysis, source evaluation                                                              | Reproducible snapshots, historical replay, raw observations where possible, provider/model identity, export.                                                     |
| **Club, DXpedition and event planners**       | Team planning, site selection, scheduled operations                                                              | Multi-location scenarios, watchlists, planning windows, reports, site context.                                                                                   |
| **Provider/content contributors**             | Adding models, feeds, detection methods or learning material                                                     | Clear contracts, diagnostics, fixtures, attribution rules, no unrelated changes.                                                                                 |

### 2.2 User needs

1. **Decide** — “Can this path work, on which band, when and with what confidence?”
2. **Plan** — “What are the candidate windows for this path, phenomenon, satellite pass or event?”
3. **Monitor** — “What is actually being observed now, where, by what source and how fresh?”
4. **Detect** — “Is this an opening or event, what evidence supports it and what are the false-positive caveats?”
5. **Understand** — “Why is this happening? Which mechanism, phenomenon or mode applies where and when?”
6. **Compare** — “Do prediction and observation agree, and why might they differ?”
7. **Trust** — “Where did this value come from, what is its scope and what does it not tell me?”
8. **Operate in the field** — “What is available offline, and how old is it?”
9. **Learn** — “Explain this at my level, with a diagram and scientific grounding.”
10. **Extend** — “Can I add or replace a source without changing the whole application?”

---

## 3. Main usage scenarios

| ID  | Scenario                                | User intent                                                                                                                                                                 |
| --- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| S1  | **Now: assess a direct path on a band** | Define two locations and a band; see path geometry, relevant predictions, recent observations, candidate detections and contextual explanation.                             |
| S2  | **Plan ahead**                          | Explore future windows or periods for a path/region; compare bands, mechanisms and providers; save a watch or plan.                                                         |
| S3  | **Monitor current conditions**          | Watch observations and detections across a region/path/band, filtered by source, freshness, quality and mechanism or phenomenon.                                            |
| S4  | **Chase a rare event**                  | Watch for Sporadic E, aurora, meteor activity, TEP, ducting, EME windows, satellite passes or other events, with evidence-based alerts.                                     |
| S5  | **Assess a complex path**               | Define a satellite relay, aircraft-assisted path, EME path, multi-segment path or mixed-mechanism path; inspect segment geometry, time dependence and per-segment evidence. |
| S6  | **Compare prediction with reality**     | Align prediction(s) and observations by path/segment/band/time, inspect agreement/disagreement, and save the comparison.                                                    |
| S7  | **Review or replay the past**           | Replay a historical period with its predictions, observations, detections and explanations; produce a reproducible report or journal entry.                                 |
| S8  | **Understand a concept in context**     | From any value, map, path or event, open explanations of the relevant mechanism, phenomenon, mode, path type, factor, assumption or limitation.                             |
| S9  | **Learn by doing**                      | Follow a guided experiment or lesson using real or clearly labeled illustrative data.                                                                                       |
| S10 | **Prepare a field operation**           | Preload data, inspect terrain/horizon, keep working offline with explicit freshness indicators.                                                                             |
| S11 | **Evaluate or add a provider**          | Inspect provider capabilities, coverage, limitations and evidence; add or replace a source without changing unrelated features.                                             |
| S12 | **Share a finding**                     | Export a reproducible analysis with path geometry, provenance, time window, visuals and educational context.                                                                |

---

## 4. Conceptual foundation: the multi-dimensional propagation catalog

### 4.1 Core requirement [Confirmed]

The catalog must **not** flatten propagation into one list where physical mechanisms, named phenomena, modes/geometries, path architectures, media/environmental/reception context and channel effects/impairments appear equivalent. These are distinct conceptual dimensions. Concepts may belong to multiple dimensions where appropriate. No concept is discarded because it is not a “physical mechanism.”

The catalog is a **controlled, multi-faceted body of knowledge** with stable concept identities and explicit relationships. It is not a single hierarchy and not a single “mechanism” list. [Recommendation]

**Linked knowledge entities (separate from the six dimensions):** Observables and Signatures (`SIG`), Observation Methods and Sources (`OBS`), Models and Prediction Methods (`MOD`), Scientific Evidence and Validation Claims (`EVD`) and Derived Link and Reception Metrics (`MET`). `MET` defines link/reception metric concepts and boundaries that depend on system/reception context (for example SNR, C/N, SINAD, BER, received signal level, RSSI, S-meter reading, reliability/availability, system/transmission loss, fade margin and polarization mismatch loss). `MET` values carry a provenance category and source/method; objective electric field strength is an observation/model field quantity rather than a `MET` receiver metric, and RST reports/QSO logs are reported operational observations, not `MET` metrics. Capability identifiers (`CAP-*`) are assessment questions distinct from entity namespaces. Detailed definitions and rules are owned by `docs/PROPAGATION_CATALOG.md`.

### 4.2 Dimensions [Approved six-dimension taxonomy; detailed contents in Catalog]

| Dimension                                            | What it answers                                                                        | Illustrative concepts — non-exhaustive                                                                                                                                                                                                                                                                                                                      | Relationship examples                                                                                                                   |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **D1 — Propagation mechanisms**                      | What physical process transfers or alters the wave?                                    | Refraction, diffraction, reflection, scattering, surface wave, absorption, magneto-ionic propagation, and other processes accepted by scientific review.                                                                                                                                                                                                    | Mechanism entries describe physical processes and link to phenomena, modes and environments where they occur.                           |
| **D2 — Named propagation phenomena**                 | What recognizable, named propagation condition or event occurs?                        | Sporadic E, TEP, auroral ionization, meteor scatter, ionospheric storms, sudden ionospheric disturbances/polar cap absorption/auroral absorption, equatorial spread F/plasma bubbles, long-delayed echoes, and other scientifically supported phenomena.                                                                                                      | A phenomenon links to underlying mechanisms, applicable modes/geometries, path types, environmental drivers and observable signatures.  |
| **D3 — Propagation modes and path geometries**       | What path form or geometric configuration describes how the signal travels?            | Ground wave, free-space/line-of-sight, single-hop/multi-hop skywave, high-angle/NVIS, chordal hop, long/short/round-the-world path, greyline geometry, ducted propagation, trans-horizon/troposcatter, scatter-volume path, backscatter/sidescatter, skip-zone and Fresnel/radio-horizon geometry.                                                          | Modes/geometries link mechanisms and phenomena to path types and environmental conditions.                                              |
| **D4 — Communication path architectures**            | What is connected to what, through which intermediate actor or volume?                 | Direct path, generic multi-segment parent, active relay (e.g., satellite/terrestrial repeater), passive object-assisted path (identifiable discrete objects such as aircraft), distributed volume-scatter path, astronomical-body path (EME), mixed/hybrid composition. Moving endpoints/time-dependent geometry are cross-cutting properties, not architecture classes. | Path architectures link to segments, endpoints, intermediate actors/volumes, astronomical bodies, modes, mechanisms and factors. |
| **D5 — Media, environmental and reception context** | What media, structures, drivers or link-end factors influence propagation?             | Physical media/structures (`MED`): ionospheric regions, neutral atmosphere, tropospheric radio-ducts, hydrometeors, terrain/sea/vegetation/built structures, meteor trails, Moon/regolith. Environmental/reception factors (`ENV`): solar/geomagnetic drivers, weather-state variables, site/station/receiver/antenna context, noise sources and time context. | Media and drivers influence mechanisms/phenomena in time and space and define the context of observations and predictions.               |
| **D6 — Channel effects and impairments**             | What measurable channel outcome or impairment results?                                  | Basic transmission loss, multipath, multipath/delay/Doppler spread, fading/enhancement, gas/cloud/rain/vegetation/building/clutter attenuation, ionospheric absorption loss, Faraday rotation, depolarization, noise environment, interference. | Effects link to causal mechanisms/environment; receiver/link-specific performance metrics belong to linked `MET`, not D6 itself.          |

**Notes on membership**

- “Absorption” is a physical mechanism; “attenuation” is an effect/outcome. Both relationships are recorded rather than conflated.
- Names such as “meteor scatter” or “tropospheric rain scatter” contain mechanism language; the catalog links them to underlying scattering/refraction mechanisms rather than duplicating definitions. Rain scatter and rain attenuation are distinct effects/outcomes.
- “Satellite relay” is a communication path architecture (active relay), not a propagation mechanism; its segments use Earth-space/free-space modes and atmospheric/ionospheric factors.
- “EME” is an astronomical-body path architecture involving the Moon; it is not a propagation mechanism and is distinct from lunar-surface/near-lunar propagation (ITU-R P.2170-0).
- “Greyline” is a time-dependent path geometry/condition, not a physical mechanism.
- Terrain, buildings, ridges, vegetation, ground and sea surface are normally media/environment plus geometry and mechanisms; they are not automatically passive object-assisted path architectures. Only identifiable discrete passive objects (e.g., aircraft) use that architecture.
- Concepts that span dimensions must keep one stable `CON-*` identity and explicit multi-dimensional links. [Recommendation]

### 4.3 Catalog entries and scientific refinement [Recommendation / Research]

Each catalog concept entry in the planned family documents should record at least:

- Stable `CON-*` identifier, preferred term, aliases and plain-language summary; role(s) and explicit relationships to other concepts/entities.
- Scientific definition and physical basis (where applicable); distinction from confusable concepts.
- Applicability separated explicitly into: physical frequency applicability; typical operating frequency ranges; amateur allocations and band plans including regional/national differences; and model validity/applicability ranges and limitations. Geographic, geomagnetic, temporal and environmental conditions are recorded separately.
- Typical observables/signatures, observation methods/sources and typical limitations or misconceptions.
- Source references using canonical catalog source keys with role (direct scientific support, contextual/background, model applicability) or an explicit research/evidence-pending status where adequate support is unavailable.
- Capability assessment cells (`CAP-*`) with independent evidence status (section 4.4) and `EVIDENCE-NOT-ASSESSED` where not reviewed.
- Review status, reviewer and last review date; links to capability/status facets.

**Scientific basis [Research]:** The taxonomy and definitions must be refined against scientifically credible references, including as appropriate:

- ITU-R Recommendations, especially the propagation P-series (e.g., diffraction, HF prediction, troposcatter, atmospheric gas/rain/cloud attenuation and wide-range terrestrial models — exact relevant recommendations to be verified per concept).
- Ionospheric references such as IRI/COSPAR documentation and peer-reviewed literature.
- Meteorological definitions and datasets (e.g., WMO-aligned terminology).
- Astronomical/orbital references for Sun, Moon, satellites and meteor geometry (e.g., IAU/JPL ephemerides and orbital standards).
- Peer-reviewed radio propagation literature.
- Established amateur-radio technical references for operational interpretation, not as sole scientific authority.

Where credible sources disagree or define terms differently, the catalog should record the disagreement rather than force false consensus. [Recommendation]

### 4.4 Independent capability and evidence statuses [Confirmed requirement]

For every concept and its applicability scope, track these six facets **independently**:

| Facet                             | Meaning                                                                                                                                                | Does not imply                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| **1. Catalog inclusion**          | The concept is defined in the catalog with relationships and at least provisional scope/sources.                                                       | Any implemented or validated capability.                              |
| **2. Explanation availability**   | Reviewed educational content exists (possibly at some depth levels).                                                                                   | Observation, detection, prediction or validation.                     |
| **3. Observation capability**     | The product can ingest and display relevant observations for a declared scope, with provenance and quality.                                            | Detection, prediction or validation.                                  |
| **4. Event-detection capability** | A documented method exists to derive a specific event/condition assertion from evidence, with inspectable results and caveats.                         | Raw observation, prediction or validation.                            |
| **5. Prediction capability**      | At least one prediction method/provider is integrated for a declared scope, with assumptions and limitations.                                          | Observation, detection, accuracy or validation.                       |
| **6. Scientific validation**      | Documented independent evidence exists for a **specified claim**, method/provider, scope (bands, regions, path types, time horizon, metrics) and date. | A global “validated concept” badge or validity of other capabilities. |

**Additional statuses that must remain separate [Recommendation]:**

- Implementation maturity: Catalog-only / Experimental / Supported / Deprecated (plus not assessed/not applicable).
- **Provider Integration Status:** none / candidate / integrated / not assessed / not applicable. Provider multiplicity, provider coverage and overlapping capabilities are **separate attributes**, not integration-status values (there is no “multiple providers” status).
- Runtime availability/freshness: live / cached / stale / partial / failed / unavailable (plus not assessed/not applicable).

Capability assessment uses the catalog's `CAP-*` identifiers (`CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION`) and an independent evidence/assessment status vocabulary (`EVIDENCE-*`), distinct from implementation maturity, Provider Integration Status, provider coverage/multiplicity and runtime state. Observation/model values use the catalog's five **value-origin/evidence classes** (not mandatory sequential processing stages): direct measurement; scaled or interpreted measurement parameter; derived quantity; model-generated estimate; reported/decoded operational observation. Reported/decoded operational observations (WSPR/RBN/PSK Reporter spots, operator reports, RST, QSO logs) are not calibrated measurements. Detailed definitions and rules live in `docs/PROPAGATION_CATALOG.md`.

**Non-equivalence rules [Confirmed]**

- A catalogued concept may have no explanation, observation, detection or prediction capability.
- An explanation may exist for a concept with no live data capability.
- A prediction capability may exist without observations, detection or scientific validation.
- An observation capability does not imply event detection.
- Scientific validation applies to a defined claim and scope, not to a whole concept or all bands/regions.
- “No observation available” never means “no propagation.”
- Absence of a capability must be visible as unavailable/not implemented/not researched — not silently shown as zero or “none.”

---

## 5. Complex propagation paths

### 5.1 Requirement [Confirmed]

The product must conceptually accommodate all of the following without assuming every communication is a direct path between two fixed terrestrial stations:

- Direct paths between two locations.
- Multi-segment paths.
- Paths involving intermediate moving objects such as satellites or aircraft.
- Paths involving scattering or reflection volumes.
- Paths involving astronomical bodies such as the Moon.
- Time-dependent path geometry and moving endpoints.
- Mixed propagation mechanisms within a single communication path.

No technical implementation is defined here.

### 5.2 Conceptual path model [Recommendation]

A **path scenario** is the product-level object or concept that describes a communication path. It must be able to represent:

- **Endpoints:** one or more fixed or moving stations/locations/regions; station, portable, mobile or space-based endpoints.
- **Segments:** one or more ordered links or propagation segments; a segment may have its own band/frequency, geometry and applicable concepts.
- **Intermediate actors and media:** active relays (e.g., satellite transponder), passive objects (e.g., aircraft, Moon), scattering/reflection volumes (e.g., common tropospheric/ionospheric volume, meteor trail region), or no intermediate actor.
- **Time dependence:** static or evolving geometry, validity intervals, moving endpoints/objects and time-varying mechanism applicability.
- **Mechanism composition:** a single mechanism, multiple alternatives, or multiple simultaneous/sequential mechanisms per segment or entire path.
- **Geometry and source provenance:** coordinates/altitudes, ephemeris/orbit/aircraft data provenance, volume definitions, uncertainty and timestamps.
- **Evidence association:** predictions, observations and detections may apply to the whole path, a segment, a region/volume, or a time interval; their scope must be explicit.

### 5.3 Product implications [Recommendation]

- **Vision and scenarios:** the product supports path types beyond fixed point-to-point terrestrial links, including satellite relay, EME, aircraft-assisted, volume-scatter and mixed-mechanism paths.
- **Catalog:** communication path types are a distinct dimension; mechanisms, phenomena and modes link to them rather than being conflated with them.
- **Prediction:** prediction requests and outputs identify their path topology, segments, time dependency and assumptions.
- **Observation:** observations state whether they refer to a whole path, a segment, a region or a generic path class; matching rules must account for that.
- **Detection:** detections identify the segment/time/region they concern and the mechanism(s) they attribute or leave unresolved.
- **Comparison:** comparison aligns evidence by segment and time, not only by two endpoint callsigns.
- **Visualization:** path graphics can display segments, moving objects, volumes, astronomical bodies, timelines and uncertainty; not only two points on a map.
- **Education:** explanations distinguish the whole path from individual segments and explain mixed-mechanism composition.
- **Snapshots/replay:** saved analyses preserve time-dependent geometry and the source/version of moving-object data so replay is meaningful.
- **MVP:** even if an MVP focuses on a simpler path type, the domain model and catalog must already accommodate these complex path concepts, and MVP selection should consider whether to test them.

---

## 6. Propagation domain and scope

### 6.1 Scope [Confirmed]

- Propagation Desk must support **all propagation mechanisms relevant to amateur radio communications across amateur frequency ranges**, not only HF or ionospheric propagation.
- The implementation is progressive; the **conceptual catalog and domain model must not be limited by the initial MVP**.
- The scope includes all relevant concepts across the **six dimensions**, including LF/MF through VHF/UHF/SHF/EHF and higher amateur allocations, subject to regional band plans and scientific maturity.
- The product must distinguish catalog inclusion, explanation, observation capability, event-detection capability, prediction capability and scientific validation for every concept and scope. [Confirmed]

### 6.2 Domain breadth [Recommendation]

- **Bands:** amateur allocations from LF/MF through HF, VHF, UHF, SHF and microwave/EHF allocations, with regional/national band-plan metadata.
- **Path types:** direct and multi-segment terrestrial, Earth-space, satellite relay, aircraft/object-assisted, volume scattering/reflection, EME and mixed paths; fixed and moving endpoints.
- **Mechanisms/phenomena/modes:** all scientifically relevant concepts, including ground/surface wave, line-of-sight, terrain/obstacle effects, atmospheric refraction/ducting, troposcatter, atmospheric absorption/rain/cloud effects, ionospheric skywave, Sporadic E, TEP, auroral propagation, meteor scatter, ionospheric scatter/irregularities/backscatter/sidescatter, aircraft scatter, EME, satellite links, noise/interference and others validated by catalog research.
- **Factors:** space weather, ionospheric and atmospheric conditions, terrain/surface, time/season, geomagnetic context, noise/interference and station/reception factors.
- **Regional differences:** equatorial, mid-latitude, auroral/high-latitude and polar contexts must be representable; mechanism applicability is not globally uniform.

### 6.3 Boundaries and honest coverage [Confirmed / Recommendation]

- The catalog is intended to be comprehensive; capability status is not.
- “Included in the catalog” never implies “implemented,” “available from a provider,” “observable,” “detectable,” “predictable” or “scientifically validated.”
- Some concepts may remain explanation-only or research-only for a long time; this is a legitimate catalog state.
- The product must expose applicability and maturity per concept × applicability scope, not assign a single global score to a mechanism.

---

## 7. Main functional capabilities

These are product capabilities, not software modules or architecture.

| ID  | Capability                                  | Product outcome                                                                                                                                                                 |
| --- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | **Path and scenario builder**               | Define direct, multi-segment, mixed-mechanism, moving-endpoint and intermediate-object/volume/astronomical-body scenarios; represent segments, time dependence and geometry.    |
| F2  | **Location and geometry workspace**         | Coordinates, grid locators or other identifiers; great-circle short/long paths, bearings/distances, profiles, horizon, volumes and moving-object geometry.                      |
| F3  | **Time and scenario controls**              | Explore now, future windows, historical periods and what-if time; clear valid/issue/observed/retrieved time semantics and UTC/local handling.                                   |
| F4  | **Propagation catalog explorer**            | Browse the multi-dimensional catalog, definitions, relationships, applicability, sources and independent capability/evidence statuses for any concept.                          |
| F5  | **Band and concept explorer**               | View any path/band against relevant mechanisms, phenomena, modes, path types and factors; see what is applicable, unavailable, unimplemented or unknown and why.                |
| F6  | **Prediction workspace**                    | Run, inspect and compare prediction providers with scope, inputs, assumptions, version, uncertainty, freshness and limitations.                                                 |
| F7  | **Observation monitor**                     | View live and historical observations from multiple source types with source, timestamp, scope, quality, delay, bias and freshness.                                             |
| F8  | **Detection and event workspace**           | Derive and inspect candidate events/openings with method/version, evidence, confidence/uncertainty, spatial/temporal scope and caveats.                                         |
| F9  | **Comparison and assessment**               | Align predictions, observations and detections by path/segment/band/time; compare sources/models; record agreement, disagreement and “not comparable/insufficient evidence.”    |
| F10 | **Contextual education**                    | Explain every concept, metric, view, assumption and limitation from the relevant product context at multiple depths.                                                            |
| F11 | **Structured learning**                     | Mechanism/phenomenon library, glossary, guided tours, lessons/experiments, case studies and learning paths.                                                                     |
| F12 | **Visualization and mapping**               | Maps, path/segment diagrams, moving-object and lunar/satellite geometry, volumes, terrain/vertical profiles, timelines, time series, heatmaps, uncertainty and source overlays. |
| F13 | **Station, site and reception context**     | Optional station/site profile (location, elevation, bands, antenna, mode/bandwidth, power/noise assumptions) used to frame path feasibility; assumptions always visible.        |
| F14 | **Planning, watchlists and alerts**         | Watch paths, regions, bands, concepts, providers or events; notify with evidence, freshness and limitations.                                                                    |
| F15 | **Provider and data-source center**         | Browse, enable, configure, disable, inspect health/status, coverage, attribution/terms and caching/offline state for providers.                                                 |
| F16 | **Projects, snapshots, journal and replay** | Save analyses, scenarios, comparisons, notes and educational state; reopen and replay with provenance and time-dependent geometry intact.                                       |
| F17 | **Reports, export and interoperability**    | Human-readable and machine-readable outputs with provenance/limitations; import/export portable analysis bundles; exact formats [Open].                                         |
| F18 | **Search, help and diagnostics**            | Find concepts, locations, providers and saved work; inspect local diagnostics and provider failures in plain language.                                                          |
| F19 | **Provider/content authoring support**      | Documented way for contributors to add providers, detection methods or content without changing unrelated code. [Open scope/timing]                                             |

---

## 8. Prediction, observation, detection, comparison and explanation

### 8.1 Semantic classes [Confirmed]

| Class                       | Definition                                                                                                                      | Required presentation                                                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Prediction**              | Output of a model, method, physical calculation, climatology or forecast provider for a path/time/band/region.                  | Always labeled with method/provider/version, scope, time, inputs/assumptions, uncertainty (or “not supplied”) and limitations.                       |
| **Observation**             | A reported or measured record from a real source.                                                                               | Always labeled with source, observation time, retrieval time, location/scope, quality/freshness and known bias/caveats.                              |
| **Detection**               | A derived assertion that an event, opening, condition or pattern exists, produced by a documented rule/algorithm from evidence. | Must show method/version, supporting evidence, time/space scope, confidence/uncertainty, false-positive caveats and automatic/user-confirmed status. |
| **Comparison / assessment** | A derived relationship between evidence classes (e.g., prediction vs observation, provider disagreement).                       | Must state matching rules, data eligibility, sparsity/bias, and distinguish agreement, disagreement, insufficient evidence and not comparable.       |
| **Explanation**             | Educational/interpretive content explaining concepts, metrics, assumptions or limitations.                                      | Must distinguish simplified teaching models from live predictions and show references/review metadata.                                               |

*Clarification [Open]:* “Detection” here means derived propagation-event/condition detection. Receiver-level signal detection (e.g., via SDR) is a separate potential capability requiring explicit scope and data contracts.

### 8.2 Cross-cutting requirements [Recommendation]

- **Provenance at the point of use:** source, version, time, applicability scope, quality and limitations travel with values and visuals.
- **Uncertainty honesty:** never fabricate numeric confidence; show provider-supplied or explicitly documented derived uncertainty; separate availability, freshness, coverage, quality, uncertainty and limitations.
- **Complex-path scope:** evidence carries whether it applies to a whole path, segment, region/volume or generic class; time-dependent geometry is part of comparison and replay.
- **No silent fallback or mixing:** unavailable providers are shown as unavailable; cached/stale data is labeled; provider disagreement is shown, not average-away.
- **Reproducibility:** saved analyses preserve inputs, provider versions, data retrieval metadata, path geometry and time windows.
- **No equivalence:** observation ≠ detection ≠ prediction ≠ explanation ≠ validation.

---

## 9. Provider integration philosophy

The confirmed architectural principles apply at product level:

- Prediction engines, observation feeds, detection methods, environmental/geospatial/orbital data and other providers are **independent components** with a **common contract** and provider-owned internals.
- Providers can be **added, replaced, updated, disabled or removed** without changes to unrelated providers or the application core.
- Provider capabilities are declared per mechanism/phenomenon/mode/path type/band/region/time range and quality/scope; unsupported requests are explicit.
- The product **tolerates unavailable providers**, partial results, timeouts, rate limits and malformed data, continuing with what remains available.
- **Provenance, timestamps, source identity, quality and limitations** are preserved in data, visuals, exports and saved snapshots.
- **No silent fallback, no silent source mixing, no implied endorsement.** [Recommendation]
- Provider lifecycle, caching/offline behavior, credentials/privacy, licensing/attribution, health/diagnostics, conformance testing and extension models are governed by the planned **Provider Integration Strategy** (`PROVIDER_INTEGRATION.md`), not detailed here. [Recommendation]
- Candidate provider/source names are not declared supported in this brief. Provider existence, API access, licensing, coverage, accuracy and fitness require **research and due diligence** in the planned Provider Integration Strategy (`PROVIDER_INTEGRATION.md`) and Phase 2 discovery. [Research]

**Provider categories to support progressively [Recommendation]:** prediction methods/engines; observation feeds; detection methods; environmental/geospatial datasets; astronomical/orbital data; station/site data; and potentially content sources under the same provenance/attribution rules.

---

## 10. Education and visualization

### 10.1 Education as a core capability [Confirmed]

Education is not an optional tutorial section; it is woven into the product’s knowledge model and views.

**Recommended capabilities:**

- **Mechanism/phenomenon/concept library:** definitions, physical basis, applicability, typical operational meaning, limitations and misconceptions for every catalog concept.
- **Glossary and relationship explanations:** consistent terminology across all dimensions; clarifies why e.g. Sporadic E is a phenomenon, scattering a mechanism and NVIS a mode/geometry.
- **Contextual explanation panel:** from any value, map, path, event, provider result or visual, open “What does this mean?”, “Why might this be happening?”, “What are the assumptions?”, “What would change it?”, “What does the data not tell me?”
- **Layered depth:** at-a-glance plain language → accessible scientific explanation → deeper physical/technical detail with assumptions and references.
- **Guided experiments and lessons:** real or clearly labeled illustrative data; learning paths for beginners and advanced users.
- **Case studies and replay:** historical events annotated with what was predicted, observed, detected and explained.
- **Visual explanations:** ray/path diagrams, layer/altitude profiles, geometry sketches, terrain cross-sections, day/night/greyline diagrams, volume/moving-object illustrations and complex-path schematics.
- **Citations and review metadata:** references, author/reviewer, review date, version, corrections.
- **Accessibility alternatives:** text, captions, data tables and non-visual descriptions.
- **Content governance:** reviewed, versioned, non-promotional, scientifically honest content; stable concept IDs linked to the catalog; no invented data; clear distinction between simplified teaching models and live predictions.

### 10.2 Visualization capabilities [Recommendation]

- Maps with day/night, grey line, short/long great-circle path and mechanism/observation layers.
- Complex path views: multi-segment paths, moving satellites/aircraft, Moon/astronomical geometry, scattering/reflection volumes and timelines.
- Terrain/elevation/horizon cross-sections and line-of-sight/Fresnel-zone views where relevant.
- Vertical ionospheric/atmospheric profiles and space-weather context where supported.
- Band × time heatmaps, availability matrices, time series with uncertainty/quality bands and observation markers.
- Detection/event timelines with evidence drill-down.
- Model/provider comparison and spread views without hiding disagreement.
- Link/loss-budget summaries with explicit assumptions where data supports them.
- Replay/time-cursor synchronized views.
- Exportable report figures preserving units, time, provenance and limitations.

### 10.3 Visual-language rules [Recommendation]

- Prediction, observation, detection, comparison and explanation are distinguishable by more than color alone.
- Every visual states what it shows, time/units/coordinates, data source/status and limitations.
- Missing data is shown as missing, never as zero or “good.”
- Progressive disclosure prevents chart overload; each view answers a stated question.
- Accessibility: keyboard navigation, screen-reader descriptions, color-independent encoding, scalable text, high contrast and text/data alternatives.

---

## 11. High-level functional modules

*Product capabilities grouped for discussion; not software architecture.*

| Module                                           | Purpose                                                                                                    | Main capabilities |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ----------------- |
| **M1 — Path, Time & Scenario Workspace**         | Define locations, endpoints, segments, moving objects, volumes, bodies, time ranges and complex scenarios. | F1, F2, F3        |
| **M2 — Propagation Catalog & Coverage Explorer** | Navigate dimensions, concepts, relationships, applicability and independent statuses.                      | F4, F5            |
| **M3 — Prediction Center**                       | Run, inspect and compare prediction providers for whole paths or segments.                                 | F6, F9            |
| **M4 — Observation Center**                      | Inspect, filter and replay observations with scope, quality, bias and freshness.                           | F7, F9            |
| **M5 — Detection & Events**                      | Derive, inspect, annotate and alert on candidate events/openings.                                          | F8, F14           |
| **M6 — Compare & Assess**                        | Structured comparison across predictions, observations, providers and time/segments.                       | F9, F17           |
| **M7 — Learn & Explain**                         | Concept library, glossary, contextual explanation, guided experiments and case studies.                    | F10, F11          |
| **M8 — Maps & Visual Analytics**                 | Shared visual workspace for maps, paths, volumes, timelines, charts and replay.                            | F12               |
| **M9 — Station, Site & Reception Context**       | Optional station/site/reception profiles and explicit link assumptions.                                    | F13               |
| **M10 — Planner, Watchlists & Alerts**           | Plan windows, watch paths/events and notify with evidence.                                                 | F14               |
| **M11 — Provider & Data Source Center**          | Provider catalog, status, configuration, caching/offline data, attribution and diagnostics.                | F15, F18, F19     |
| **M12 — Projects, Snapshots & Replay**           | Save research/operating sessions, notes, snapshots and replayable analyses.                                | F16               |
| **M13 — Reports, Export & Interoperability**     | Reproducible reports, data exports and portable bundles.                                                   | F17               |
| **M14 — Search, Help & Diagnostics**             | Cross-product search, contextual help and local diagnostics.                                               | F18               |

---

## 12. MVP philosophy and candidate directions

### 12.1 Philosophy [Confirmed / Recommendation]

- **MVP is a vertical product slice, not the product boundary or domain limit.** [Confirmed]
- The conceptual catalog and domain model cover the full propagation domain from the start; implementation is selective. [Confirmed]
- Each MVP or later slice must exercise the core loop — explore → predict/observe → detect/compare → understand — and make provenance, uncertainty, limitations, provider behavior and education real. [Recommendation]
- Every release slice is usable on its own with tests, documentation, limitations and education for what it adds. [Recommendation]
- Do not scaffold the whole roadmap or build empty capability shells. [Recommendation]
- Implementation maturity, Provider Integration Status (with provider multiplicity/coverage as separate attributes), runtime availability/freshness and scientific validation remain separate and visible. [Confirmed]
- **MVP decision:** **MVP-A — HF Skywave Path Workbench** was selected by the Product Owner on 2026-12-29 as the initial MVP direction under §12.3 with outcome **GO WITH CONDITIONS** (decision record: `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`). Other candidates remain possible future directions. No stack, architecture, provider or implementation is selected; selection does not authorize implementation. [Product Owner decision 2026-12-29]

### 12.2 Candidate MVP directions [MVP-A selected as initial direction 2026-12-29; GO WITH CONDITIONS]

| Candidate                                                                               | Indicative focus                                                                                                                                                                                                                                                 | What it would prove                                                                                                                                           | Main unknowns                                                                                                                        |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **MVP-A — HF Skywave Path Workbench** (previously proposed; retained only as candidate) | Fixed terrestrial endpoints, HF bands, ionospheric skywave modes (single/multi-hop, NVIS, short/long path, greyline), space-weather context, one or more prediction providers, observations, minimal transparent detection, comparison and contextual education. | Time-dependent prediction, uncertainty, sparse/biased observations, provider independence, core semantic separation, contextual education.                    | Provider/observation licensing and technical feasibility; validation availability; whether it under-represents complex path support. |
| **MVP-B — VHF/UHF Terrestrial Path & Terrain Workbench**                                | Fixed endpoints, line-of-sight/free-space, terrain/horizon/diffraction, one phenomenon or domain (e.g., tropospheric ducting or Sporadic E) with relevant environmental/observational context.                                                                   | Deterministic geometry/terrain reasoning, environmental factor integration, visualization, path cross-sections, provider/environment data quality.            | Data availability for terrain/weather; event observation/detection sparsity; regulatory/band-plan detail.                            |
| **MVP-C — Moving-Object / Earth-Space Path Workbench**                                  | Satellite relay or aircraft-assisted path with moving intermediate object(s), multiple segments and time-dependent geometry.                                                                                                                                     | Complex path model, moving geometry/time windows, multiple segments/bands, ephemeris/position provenance, path-level prediction/observation association.      | Orbit/aircraft data licensing/quality; provider feasibility; observation sources; user priority.                                     |
| **MVP-D — EME Workbench**                                                               | Moon as astronomical body, Earth-space segments, lunar geometry, high-loss link context, window planning, noise/station assumptions and education.                                                                                                               | Astronomical-body path type, time-dependent geometry, link-budget context, clear separation of prediction vs capability vs measurement, specialist education. | Narrower audience; data/model availability; validation; station context requirements.                                                |

**Decision (2026-12-29):** Product Owner selected **MVP-A — HF Skywave Path Workbench** as the initial MVP direction with outcome **GO WITH CONDITIONS** under §12.3 (see `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`). MVP-B–MVP-D remain possible future directions, not rejected or ranked. Selection is not a decision on stack, architecture, providers or implementation.

### 12.3 Selection criteria and process [Product Owner-approved revision 2026-12-29]

Propagation Desk is a practical application for radio amateurs, not an institutional scientific platform or certified operational forecasting service. It must remain technically honest and transparent about sources, methods and limitations while being able to offer experimental, partial or single-source functionality. The absence of multiple providers, complete scientific validation, formal user research or exhaustive architecture must not automatically prevent selecting and building an MVP. The governing principle is: **do not reduce scientific honesty; reduce the maturity demanded before development.** This revision itself selected no MVP; the subsequent Product Owner selection decision (2026-12-29) is recorded in §12.2/§15 OD1 and `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`.

**Three distinct decision stages.** Apply requirements at the stage where they are needed; do not move stage C requirements into stage A.

- **A. MVP selection:** decide whether a candidate direction is worth selecting and dedicating effort to. Use the selection gates and minimums below.
- **B. MVP build:** determine whether the minimum technical means exist to implement and test the selected use case. Resolve build-blocking conditions and perform legal/technical checks proportionate to the concrete use; not every release requirement applies yet.
- **C. Public release / operational use:** determine whether the product and its sources are sufficiently ready to distribute and use with appropriate warnings. Confirm the licences/permissions needed for the intended use, caching, storage and redistribution; operational stability, quality and any validation claims; and honest presentation of limitations. Requirements that are not yet met must be resolved, mitigated, restricted or disclosed as appropriate before release; never assume redistribution is permitted when terms are unclear or disallow it.

**Selection gates at MVP selection (minimums).** Evaluate G1–G5 using the three outcomes below. A gate does not need complete mature-product closure to pass selection if any remaining condition is manageable during the MVP and does not block the central use case.

1. **G1 — Catalog availability.** The Propagation Catalog must provide the conceptual foundation: it must allow the relevant concepts for the candidate to be identified, delimited and understood. It is not necessary for every family to be exhaustively developed or every prior administrative decision to be closed at selection time, unless a concrete conflict affects the candidate. Catalog scientific criteria and status vocabularies remain authoritative and are not relaxed by this section.
2. **G2 — User need and segment definition.** No formal user research with a predetermined number of participants is required before selection. The minimum is to: (a) identify the target user or segment; (b) describe the problem or need; (c) explain the practical utility the candidate would offer; and (d) identify assumptions not yet validated. Research with radio amateurs may be part of MVP learning and validation rather than a precondition for selection. Open `OD*` and `R*` identifiers must be classified by their actual impact on the decision; an open decision is not an automatic blocker.
3. **G3 — Technical and provider discovery (proportionate).** For a candidate whose central function is prediction, at least one technically credible method, model or prediction source must exist with sufficient documentation to evaluate its use. Do **not** require in advance: two or more independent sources; an additional observation source; an additional environmental source when it is not needed for the selected case; complete operational integration of all providers; or exhaustive diligence on caching, redistribution, latency, SLA and stability before selection. Distinguish explicitly between (i) the prediction method/model, (ii) the provider implementing or offering that method, (iii) the input/context data the method needs, and (iv) observation sources used to compare or validate results; do not assume these four are equivalent or must come from different providers. A single credible prediction source may be sufficient for an MVP. In that case the application must clearly tell the user that the prediction is based on the single available source/model, that independent corroboration is absent where applicable, and must identify the method/model/provider used, show data date/time when available, and state the scope of application and known limitations. The number of sources must not be confused with scientific quality; do not automatically assign low confidence to a single source or high confidence to multiple sources. Observation sources may be added when the use case requires observing, comparing or validating. Environmental sources are required only when necessary for the chosen model's operation; manual data, user-supplied data or other reasonable alternatives may be used. Review terms and licences proportionally: at selection, identify a plausible access path and perform a preliminary review of conditions; at integration, verify the conditions applying to the concrete use of data/services; at publication, confirm the permissions for the intended use, caching, storage and redistribution. Never assume data may be redistributed if its conditions do not permit it or are unclear; in such cases evaluate alternatives such as contacting the provider, user-entered data, test datasets, or excluding that source.
4. **G4 — Scientific evidence and validation (minimum).** Complete scientific validation is not required before selecting an MVP. The minimum is: (a) a method with an identifiable technical or scientific basis; (b) known scope of application and assumptions sufficient to understand what is being calculated; (c) documented known limitations; and (d) a reasonable possibility of performing basic coherence tests or comparing against reference cases. Rigorous scientific validation may be a later activity or an objective of the MVP itself. Distinguish between a published or technically founded method, an experimental implementation, a result checked through basic tests, and empirical or scientific validation within a defined scope. Do not infer validation from the existence of a standard, publication, provider or well-known method. If a method is not yet validated for the concrete use, the application must say so and present its results as experimental estimates without implying guarantees. Do not invent confidence percentages or accuracy metrics without an adequate calibration basis.
5. **G5 — Architectural readiness (minimum).** The entire domain architecture does not need to be resolved before selecting an MVP. The minimum is an architecture sufficiently reasonable to implement the selected case without introducing unnecessary constraints that prevent later extension. Prioritize: reasonable separation between models and providers; ability to identify the provenance of data and results; explicit representation of inputs, outputs and limitations; ability to substitute or add other models and sources; and documentation of decisions and technical debt. Do not require resolving all complex paths, propagation mechanisms, geometries, integrations and future scenarios in advance; the complete architecture must evolve with the product.

**Selection decision outcomes.** Replace any requirement that every gate be completely satisfied with three selection outcomes:

- **GO:** the minimums necessary to advance are covered.
- **GO WITH CONDITIONS:** assumptions or limitations remain, but they can be managed during the MVP.
- **HOLD:** a concrete impediment makes reasonably developing the central case impossible.

For every pending condition, identify: what is missing; whether it is truly blocking; what risk it introduces; how it can be mitigated; and at which stage (selection, build or public release) it must be resolved. These three outcomes are selection decisions, not task statuses; do not create new backlog states unless strictly necessary. A GO WITH CONDITIONS selection may become a HOLD if a tracked condition proves to be a concrete blocker during build or release. Conditions and accepted assumptions must remain visible in the selection record and be tracked to their resolution stage.

**Selection criteria:** compare candidates qualitatively, with evidence and limitations, using: user value; ability to exercise core product semantics; coverage of complex-path/domain-model requirements; provider and licensing feasibility; scientific validation feasibility; technical uncertainty reduction; reasonable scope for a coherent release; and availability of education content. Do not fabricate scores, probabilities, confidence percentages or precision metrics without an adequate basis.

**Preserved scientific and integrity boundaries (non-negotiable).** This flexibility does not authorize: fabricating sources or attributions; presenting estimates as measurements; presenting unvalidated predictions as scientifically validated results; hiding limitations of coverage, frequency, distance, geometry, environmental conditions or time horizon; ignoring terms of use or licences; confusing provider integration with scientific validity; confusing the number of sources with evidence quality; or reducing the quality criteria for scientific claims in the Propagation Catalog. Catalog v1.0 scientific criteria, source roles (`direct`/`context`/`model`/`pending`), evidence statuses and the distinction among knowledge, capability, implementation and integration must be preserved. This flexibility affects MVP selection and build decisions, not the truth of Catalog scientific claims; do not modify the Propagation Catalog to obtain this flexibility.

### 12.4 Progressive implementation themes after MVP [Recommendation, not commitments]

1. Deepen the chosen MVP mechanism/path family and its observations, detections, comparisons and education.
2. Broaden across HF and ionospheric phenomena; then VHF/UHF terrestrial and weak-signal phenomena.
3. Add moving-object and astronomical path types (satellites, aircraft, EME), mixed-mechanism paths and multi-segment scenarios.
4. Add SHF/microwave mechanisms and factors: atmospheric absorption, rain/cloud/hydrometeor effects, scintillation, noise.
5. Add detection framework depth, alerts, historical replay, offline packs, provider authoring and content governance.
6. Expand accessibility, localization, exports and interoperability.

Each slice requires a **Definition of Done**: product outcome, catalog updates, capability status updates, provider contract conformance, provenance/limitations, tests/fixtures, education content, documentation, evidence status, accessibility and explicit exclusions.

---

## 13. Non-functional product requirements

*Numeric targets remain [Open] until research and benchmarking.*

| Area                                    | Requirements [Recommendation]                                                                                                                                                                                                                                        |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scientific integrity**                | No invented data, confidence scores or accuracy claims. Every value is traceable with time, units, scope, assumptions and limitations. Preserve provider/model/method versions.                                                                                      |
| **Reproducibility and auditability**    | Saved analyses record path geometry, inputs, time window, provider/data versions, retrieval times, transformations and limitations. Historical predictions are never rewritten.                                                                                      |
| **Semantic integrity**                  | Keep predictions, observations, detections, comparisons and explanations visibly distinct; never convert one class silently into another.                                                                                                                            |
| **Resilience and graceful degradation** | Remain usable when providers fail or data is partial/stale. Explicit unavailable/cached/partial/failed states. No silent fallback or source mixing.                                                                                                                  |
| **Local-first and offline capability**  | Usable without mandatory accounts/connectivity; cached/offline data clearly dated. No mandatory cloud or hidden telemetry. [Recommendation pending confirmation]                                                                                                     |
| **Privacy and security**                | Minimize location/callsign exposure; explicit sharing/redaction; secure credential handling; treat external data as untrusted; no executable code downloaded silently.                                                                                               |
| **Performance and responsiveness**      | Non-blocking provider calls/computation; progress, cancellation, bounded concurrency, progressive loading and bounded memory. Budgets [Open].                                                                                                                        |
| **Data volume and lifecycle**           | Bounded storage for observations, time series, maps, grids, raw payloads and offline packs; user-controlled retention/deletion; size estimation before large operations; visible degradation.                                                                        |
| **Time and units**                      | UTC canonical with local display and time-zone handling; clear issue/valid/observed/retrieved times; canonical SI units, presentation conversion at boundary; explicit units everywhere.                                                                             |
| **Accessibility**                       | Keyboard operation, screen-reader alternatives, scalable fonts, high contrast, color-independent encoding, text/data alternatives for charts/maps; light/dark/font-scale verification.                                                                               |
| **Internationalization**                | Localization-ready strings and content; locale-aware dates, numbers, units and band naming; initial languages [Open].                                                                                                                                                |
| **Interoperability and portability**    | Documented open exports/imports and portable analysis bundles; no lock-in of user work. Exact formats [Open].                                                                                                                                                        |
| **Extensibility and maintainability**   | Providers and content can be added/removed independently; stable concept identifiers; testable boundaries; adding a provider does not require unrelated changes.                                                                                                     |
| **Testability and evidence gates**      | Provider contract tests, recorded fixtures, deterministic geometry/time/unit tests, optional live integration tests, scientific validation tests, accessibility tests and attribution checks. Test coverage supports quality but does not prove scientific validity. |
| **Observability and diagnostics**       | Local user-readable diagnostics for provider status, failures, data age, parsing and cache state, without leaking secrets.                                                                                                                                           |
| **Legal and licensing**                 | GPL-3.0 compliance; separate registry for code, content, data and model licenses; attribution; respect provider terms and caching/redistribution limits.                                                                                                             |
| **Desktop expectation**                 | Desktop application [Confirmed]. Operating systems, packaging and minimum hardware [Open].                                                                                                                                                                           |

---

## 14. Product principles, constraints and non-goals

### 14.1 Confirmed principles

1. **Provider independence** with a common contract and provider-owned internals.
2. **Add/replace/update/disable/remove providers** without unrelated or core changes.
3. **Tolerate unavailable providers** and continue with remaining information.
4. **Preserve provenance, timestamps, source identity, quality and limitations**.
5. **Distinguish predictions, actual observations, detections, comparisons and educational explanations** everywhere.
6. **Education is a core capability**, using accessible language, scientific principles, diagrams and contextual visualizations.
7. **Design for the complete propagation domain** with progressive implementation.
8. **Multi-dimensional catalog** distinguishing mechanisms, named phenomena, modes/geometries, communication path architectures, media/environmental/reception context and channel effects/impairments; concepts may span dimensions and keep stable identities.
9. **Conceptually accommodate complex, moving, multi-segment, volume-based, astronomical-body, time-dependent and mixed-mechanism paths**.
10. **Never imply equivalence** between catalog inclusion, explanation, observation, detection, prediction and scientific validation.
11. **Open-source desktop application under GPL-3.0**, MVP is not a scope limit, and no final stack or premature architecture decision is made in this phase.

### 14.2 Recommended product principles

1. **Truth over completeness:** show unknown, unavailable, stale, experimental or not comparable rather than filling gaps.
2. **Provenance at the point of use.**
3. **Complex paths are first-class:** never assume two fixed terrestrial endpoints.
4. **Mechanism/phenomenon/mode/path/factor clarity:** use catalog concepts consistently in data, visuals, education and exports.
5. **Station context is explicit:** distinguish generic path potential from station-specific feasibility; show assumptions.
6. **Evidence over assertion:** comparisons, detections and validation claims have documented methods and scope.
7. **Local-first, user-owned, private by default.**
8. **Reproducible by default.**
9. **No silent fallback or source mixing.**
10. **Progressive disclosure and accessibility.**
11. **Catalog completeness, honest maturity.**
12. **Scientific humility and traceable references.**

### 14.3 Constraints

- GPL-3.0 licensing and compatible dependencies/contributions.
- Provider data/model terms may restrict caching, export, bundling or redistribution; legal review required.
- Scientific maturity is uneven across mechanisms, phenomena, bands and regions; parity is not promised.
- Observations are biased and sparse in places; they are not ground truth.
- Predictions are model- and scope-dependent; they are not guarantees.
- Real-time/historical data availability and freshness may change; offline data is inherently dated.
- Desktop product definition; platforms not selected.
- Educational content needs scientific review and ongoing maintenance.
- The application must not be used as the sole basis for safety-critical or regulatory decisions.

### 14.4 Provisional out-of-scope boundaries [Open]

- Antenna design/simulation/building (Antenna Desk domain unless integration is explicitly defined).
- Live rig/SDR control and transmission automation initially.
- General logging/contest suite.
- Social/cloud community platform or mandatory accounts.
- Certified operational forecasting or liability-bearing advice.
- Public third-party provider marketplace initially [Open timing].

---

## 15. Assumptions, open decisions and research topics

### 15.1 Assumptions

| ID  | Assumption                                                                                                           | Status                                                         |
| --- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| A1  | Propagation Desk is greenfield; only the provided vision, principles, review refinements and GPL-3.0 license exist.  | Confirmed by repository inspection.                            |
| A2  | Users value local-first/offline-capable desktop operation.                                                           | Assumption/recommendation; to validate.                        |
| A3  | Users want provenance and comparison rather than a single opaque propagation score.                                  | Assumption; to validate.                                       |
| A4  | The full-domain catalog can be built progressively without requiring every concept to have implemented capabilities. | Confirmed direction; execution depends on governance/research. |

### 15.2 Open product decisions [Open — except OD1 decided 2026-12-29]

| ID   | Decision                                                               | Recommendation / notes                                                                                          |
| ---- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| OD1  | **MVP candidate selection**                                            | **Decided by Product Owner 2026-12-29:** MVP-A — HF Skywave Path Workbench selected as initial MVP direction under revised §12.3 with outcome GO WITH CONDITIONS; no stack/architecture/provider/implementation selected; conditions recorded in `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md`. |
| OD2  | Primary user segment and first workflows                               | Validate through user research.                                                                                 |
| OD3  | Boundary and possible integration with Antenna Desk                    | Keep separate first; define optional interchange only after domain modeling.                                    |
| OD4  | Exact meaning and scope of “detection”                                 | Currently derived event/condition detection; receiver-level signal detection separate unless decided otherwise. |
| OD5  | Provider strategy and default provider set                             | Curated defaults subject to due diligence; extension seam; no unsupported claims.                               |
| OD6  | Which deterministic capabilities live in the product vs providers      | Product owns canonical semantics/time/geometry/catalog; decide compute ownership later.                         |
| OD7  | Approval of evidence vocabulary and validation policy                  | Detailed framework in the planned `SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.                                           |
| OD8  | License wording (`GPL-3.0-only` vs `or-later`) and contribution policy | Clarify before external contributions.                                                                          |
| OD9  | Platforms, UI languages and accessibility standards                    | Decide after user research.                                                                                     |
| OD10 | Sharing/collaboration model                                            | Start with local portable exports; optional network services later.                                             |
| OD11 | Public provider/content extension model and timing                     | Internal seam first; public authoring later.                                                                    |
| OD12 | Offline/data retention policy and user data lifecycle                  | Define tiers, expiry, export and deletion expectations.                                                         |
| OD13 | Catalog governance model and ownership                                 | Who maintains taxonomy, content review and statuses.                                                            |
| OD14 | Provisional non-goals confirmation                                     | Confirm boundaries in §14.4.                                                                                    |

### 15.3 Topics requiring scientific, technical or legal research [Research]

| ID  | Research topic                              | Needed output                                                                                                                          |
| --- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| R1  | **Scientific taxonomy validation**          | Family-level scientific review and validation of Catalog v1 concepts with definitions, relationships, applicability and citations; resolve terminology disagreements. |
| R2  | **Scientific reference baseline**           | Traceable source policy and reference list per concept; evidence requirements for validation claims.                                   |
| R3  | **Provider/source due diligence**           | Verified access, licensing/terms, caching/redistribution, coverage, latency, history, stability and costs; provider dossiers.          |
| R4  | **Complex-path coverage assessment**        | Concept-level coverage of moving objects, volumes, astronomical bodies, time dependence and mixed mechanisms; identify gaps.           |
| R5  | **Validation feasibility**                  | Available independent observations/references and methods for MVP candidates; define what “validated” can mean per claim.              |
| R6  | **User research**                           | Validated personas, workflows, trust expectations and comprehension of predictions/observations/detections/explanations.               |
| R7  | **Data licensing and privacy**              | Legal compatibility matrix for providers, content, maps/terrain, orbital data and user data; location/callsign privacy.                |
| R8  | **Uncertainty representation**              | Scientifically defensible vocabulary and display approach for provider-supplied vs absent uncertainty.                                 |
| R9  | **Performance and data-volume feasibility** | Bounded budgets for maps, time series, history, offline packs and replay.                                                              |
| R10 | **MVP selection evaluation**                | Evidence-backed comparison of candidates A–D against §12.3 criteria.                                                                   |

---

**End of Product Brief.** This document is a draft pending Product Owner approval. `docs/PROPAGATION_CATALOG.md` exists as the canonical catalog v1 baseline; the planned catalog family documents and other companion documents referenced here have not been created. The reviewed proposal remains available unchanged at `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md` as historical discovery material.
