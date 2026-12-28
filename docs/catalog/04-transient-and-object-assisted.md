# Propagation Desk — Family 04: Transient and Object-Assisted Paths

> **Status:** Final Family Document (v0.1) — accepted by the Product Owner on 2026-12-28; independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational). Open limitations F04-G-01–F04-G-13 remain; no scientific validation or capability assessment is claimed.  
> **Document scope:** Detailed Family 04 concept entries, applicability, source references/limitations, capability/evidence cells, education notes and open questions for the 8 canonical Family 04 concepts in Catalog §10.2.  
> **Authority relationship:** [`docs/README.md`](../README.md) is the documentation index; [`docs/PROPAGATION_CATALOG.md`](../PROPAGATION_CATALOG.md) (Catalog v1.0) remains authoritative for taxonomy, dimensions, stable `CON-*` IDs, roles, source keys/roles, relationships, path architecture model, status vocabularies and governance; [`docs/PRODUCT_BRIEF.md`](../PRODUCT_BRIEF.md) owns product scope and principles. This document owns detailed Family 04 exposition only within Catalog scope and must not redefine the Catalog.  
> **Date:** 2026-12-28 (v0.1)  
> **Source task:** `PD-F04-001` — Family 04 document development; execution output and QA record `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md`; independent review `PD-F04-002` report `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; acceptance 2026-12-28. Uses approved Family 01/02/03 template conventions (`PD-F01-002`, `PD-F01-012`) and the accepted Scientific Evidence Framework v0.2 where applicable.  
> **Basis:** Catalog v1.0 (§2.3, §4, §5, §6, §7, §8, §9, §10.1–§10.4, §11, §12, §13.2–§13.4); `PD-F01-002`; Family 01/02/03 documents and review outcomes; `PD-F04-002` independent review report; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; Product Brief §4.3/§4.4.  
> **Verification and review limitations:** `PD-F04-001` is an authoring task based on Catalog v1.0 and registered source metadata; primary texts/PDFs for the 9 Family 04 source keys were not retrieved/verified in this task. Source scope/limitations are carried from Catalog §12 and Phase 2.3.5–2.3.7 limitations. All 8×8 capability cells remain `EVIDENCE-NOT-ASSESSED`. Amateur/regional band-plan applicability is not verified. No scientific validation, amateur suitability, provider integration or implementation status is claimed. Open gaps F04-G-01–F04-G-13 remain visible; independent review `PD-F04-002` completed 2026-12-28 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by the Product Owner on 2026-12-28. Acceptance is administrative and is not scientific validation, capability assessment or closure of open gaps.

## 1. Front matter, scope and reading conventions

### 1.1 Purpose and scope

This document assembles the initial Family 04 draft for the **8** canonical concepts assigned in Catalog §10.2: meteor scatter; meteor trail (underdense/overdense); meteoroid flux/radiant/showers; meteor forward scatter; meteor backscatter; aircraft scatter; aircraft as discrete passive object; and forward/side/backscatter geometry.

- **In scope:** Detailed entries for all 8 Family 04 concepts; applicability; source references/limitations; capability/evidence cells; education notes; open questions; cross-concept and path-architecture boundaries; review traceability.
- **Out of scope / boundaries:** Other Family 01–03/05–07 concepts; changing Catalog IDs, taxonomy, roles, definitions, relationships, path architecture classes, source register, statuses or validation governance; creating providers/implementation/architecture/MVP; claiming primary-source/PDF verification, validation, amateur suitability or capability assessment without reviewed evidence; claims about uncreated planned documents as existing.
- **Planned related documents:** Families 05–07 documents, `docs/PROVIDER_INTEGRATION.md` and implementation/architecture documents remain planned and not created. Scientific Evidence Framework v0.2 is accepted and is referenced where applicable; it supplies no capability evidence for this draft.

### 1.2 How to read this document

- **Knowledge status:** `Established` means a genuine `direct` source supports the stated Catalog scope; qualifiers (`prediction limited`, `trail physics limited`, `statistical prediction`, `amateur prediction limited`, etc.) are meaningful limitations. `Research-pending`/`research_pending` marks source/parameterization gaps and is not a capability verdict.
- **Source roles (exact Catalog vocabulary):** `direct`, `context`, `model`, `pending` as defined in Catalog §10.1/§10.2. No new source key or source-role change is introduced.
- **Status separation:** `pending` (source gap), `research_pending` (knowledge/source status), Catalog knowledge status and `EVIDENCE-NOT-ASSESSED` (capability cell not reviewed) are distinct; the Scientific Evidence Framework v0.2 non-inference rules apply.
- **Four-way applicability:** Physical frequency applicability, typical operating ranges, amateur allocations/regional band plans and model validity/applicability ranges are separate; model ranges are not physical boundaries.
- **Evidence classes and linked entities:** Prediction, observation, detection, comparison, explanation and validation remain distinct. No `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*` or `MET-*` record is created. Catalog §10.3 seed identifiers are illustrative, not registered records in this draft.
- **Source access:** All source keys are canonical Catalog §12 keys. `PD-F04-001` used Catalog register metadata/scope summaries only; no primary PDF/full-text verification. Source versions/status/URLs are reproduced in §10. Phase 2.3.5–2.3.7 limitations apply.
- **Path architecture:** Catalog §6 path classes remain authoritative (`CON-PATH-PASSIVE-OBJECT`, `CON-PATH-VOLUME-SCATTER`, `CON-PATH-ACTIVE-RELAY`, `CON-PATH-ASTRONOMICAL-BODY`, `CON-PATH-DIRECT`, `CON-PATH-MIXED-HYBRID`); architecture labels do not replace mechanism/mode attribution.
- **Capability cells:** All 8 concepts × 8 `CAP-*` cells = 64 are `EVIDENCE-NOT-ASSESSED`; see §6.
- **Open questions:** Gaps F04-G-01–F04-G-13 in §8 remain open; no Catalog status/source change.

## 2. Concept index and coverage

All **8** canonical Family 04 IDs from Catalog §10.2 are quoted unchanged and appear exactly once as primary entries in §3: **4 Established** (`CON-METEOR-SCATTER`; `CON-METEOR-TRAIL`; `CON-METEOR-FORWARD-SCATTER`; `CON-METEOR-BACKSCATTER`) and **4 Research-pending** rows (`CON-METEOROID-FLUX` scope-limited/research_pending for shower data; `CON-AIRCRAFT-SCATTER` operational/amateur-documented, direct source/validation required; `CON-AIRCRAFT` direct RCS/object evidence required; `CON-SCATTER-GEOMETRY` direct geometry source required). The 8 concepts use **9 unique canonical source keys**, all resolving in Catalog §12. Grouping into §3.1–§3.3 is for readability and does not alter Catalog ownership or relationships.

| # | Canonical ID (link to entry) | Preferred name | Roles | Catalog knowledge status | Entry section |
| --- | --- | --- | --- | --- | --- |
| 1 | [CON-METEOR-SCATTER](#con-meteor-scatter) | Meteor scatter | PHEN/MODE | Established phenomenon; prediction limited | §3.1 |
| 2 | [CON-METEOR-TRAIL](#con-meteor-trail) | Meteor trail (underdense/overdense) | MED | Established; trail physics limited | §3.1 |
| 3 | [CON-METEOROID-FLUX](#con-meteoroid-flux) | Meteoroid flux/radiant/showers | ENV | Research-pending; scope-limited; `research_pending` for shower data | §3.1 |
| 4 | [CON-METEOR-FORWARD-SCATTER](#con-meteor-forward-scatter) | Meteor forward scatter | MODE | Established; statistical prediction | §3.1 |
| 5 | [CON-METEOR-BACKSCATTER](#con-meteor-backscatter) | Meteor backscatter | MODE | Established; amateur prediction limited | §3.1 |
| 6 | [CON-AIRCRAFT-SCATTER](#con-aircraft-scatter) | Aircraft scatter | PHEN/MODE | Research-pending; `research_pending` (operational/amateur-documented; direct source/validation required) | §3.2 |
| 7 | [CON-AIRCRAFT](#con-aircraft) | Aircraft as discrete passive object | MED | Research-pending; `research_pending` (direct RCS/object evidence required) | §3.2 |
| 8 | [CON-SCATTER-GEOMETRY](#con-scatter-geometry) | Forward/side/backscatter geometry | GEOM | Research-pending; `research_pending` (direct geometry source required) | §3.3 |

## 3. Concept entries

Each entry follows the approved template fields. Source verification is metadata-only in `PD-F04-001`; all capability cells are `EVIDENCE-NOT-ASSESSED`.

### 3.1 Meteor scatter, trails, flux and forward/backscatter modes

<a id="con-meteor-scatter"></a>

#### `CON-METEOR-SCATTER` — Meteor scatter

- **Catalog identity:** `concept_id` `CON-METEOR-SCATTER`; `id_status` stable; preferred English name **Meteor scatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/MODE`. Catalog scope: Scattering/reflection from transient meteor trails; underdense/overdense regimes.
- **Typed relationships (Catalog §5 vocabulary):** Catalog §2.3/§6.5 describes meteor scatter as a named propagation phenomenon/mode (with forward/backscatter modes) using transient `CON-METEOR-TRAIL` volume scatter, represented in path decomposition by `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype). `CON-METEOR-BURST-COMMUNICATION` is an application/service pattern (store-and-forward/burst scheduling), not a propagation mechanism or architecture class. No explicit typed relationship edge for this concept row is recorded in Catalog v1.0; these are prose/boundary statements.
- **Definition and physical explanation:** Scattering/reflection of radio waves from transient ionized meteor trails, including the underdense and overdense regime descriptions present in the registered sources. Catalog scope does not supply numeric regime thresholds, real-time guarantees or an operational amateur predictor.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a bounded physical frequency property in verified sources; meteor-scatter relevance depends on trail regime/geometry and source scope, not a hard frequency cutoff.
  2. **Typical operating frequency ranges:** Catalog scope for `CON-METEOR-FORWARD-SCATTER` records amateur VHF/UHF context; no specific operating frequency range or universal band boundary is established here, and no range is invented.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.843-1 meteor-burst propagation/link method (old fixed meteor-burst service method; sporadic flux month variation; underdense/overdense trails; spatial flux unquantified; not shower-specific/real-time; not modern decoder validation); SUGAR-1964 classic peer-reviewed meteor-trail reflection/scattering physics (underdense/overdense echoes; historical/foundational, not current shower/real-time prediction); ARRL-WEAK-SIGNAL amateur operational context only (not peer-reviewed validation).
- **Geographic, geomagnetic, temporal and environmental conditions:** Transient and event-driven; depends on meteoroid flux/radiant/showers, trail formation/decay and path geometry. ITU-P.843-1 covers month variation of sporadic flux; Catalog records spatial distribution incomplete and shower forecasts requiring external astronomical data not registered in §12; geomagnetic dependence is not established in the registered scope.
- **Media and environmental drivers:** `CON-METEOR-TRAIL` (transient ionized volume) and `CON-METEOROID-FLUX` (environmental source/radiant context); `CON-SCATTER-GEOMETRY` as a contextual geometry cross-reference (no explicit typed edge recorded for this row).
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0. Catalog §10.3 lists `SIG-METEOR-ECHO` only as an illustrative seed index entry, not a registered record; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered. Catalog §10.3 lists `OBS-METEOR-RADAR` only as an illustrative seed index entry; no observation method/provenance category is claimed here.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered; `CAP-DETECTION` is not evidence-bearing.
- **Models and prediction methods:** ITU-P.843-1 meteor-burst link/planning method (service-oriented, old, not shower-specific/real-time; not modern decoder validation); SUGAR-1964 foundational physical description/results; ARRL-WEAK-SIGNAL context only. No dedicated real-time amateur prediction model is registered, and no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: SUGAR-1964 (peer-reviewed meteor-trail physics), ITU-P.843-1 (meteor-burst propagation); model: ITU-P.843-1; context: ARRL-WEAK-SIGNAL`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Established phenomenon; prediction limited**. Prediction limited; no quantitative regime thresholds, polarisation/Doppler/decay model or validation claim is established in this metadata-only draft.
- **Education notes:** *Plain language:* meteor scatter uses brief ionized trails left by meteoroids to reflect or scatter radio signals, mainly over relatively short VHF/UHF paths. *Technical layer:* scattering/reflection from transient trails in underdense/overdense regimes; ITU-P.843-1 is an old meteor-burst planning method and SUGAR-1964 is foundational trail physics. *Misconception:* meteor scatter is a permanent layer or a continuous service; meteor-burst communication is an application pattern using this propagation, not a separate mechanism or path architecture. *Accessibility:* text summary with a simple time-line of trail event → reflection/scatter → decay.
- **Open questions:** (1) Verify SUGAR-1964 and ITU-P.843-1 clauses for underdense/overdense regimes without inventing thresholds; (2) identify/register a direct external astronomical shower-data source through Catalog governance; (3) coordinate path representation (§6.5) and Family 05/06 boundaries without conflating meteor-burst application context with architecture.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-meteor-trail"></a>

#### `CON-METEOR-TRAIL` — Meteor trail (underdense/overdense)

- **Catalog identity:** `concept_id` `CON-METEOR-TRAIL`; `id_status` stable; preferred English name **Meteor trail (underdense/overdense)**; no separate aliases or abbreviations recorded beyond the preferred-name parenthetical; no prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Ionized transient trail; line-density regimes.
- **Typed relationships (Catalog §5 vocabulary):** Ionized transient volume medium for `CON-METEOR-SCATTER` and its forward/backscatter modes (`CON-METEOR-FORWARD-SCATTER`, `CON-METEOR-BACKSCATTER`); Catalog §6.5 represents meteor scatter as `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype) using `CON-METEOR-TRAIL`. No explicit typed edge is recorded for this concept row.
- **Definition and physical explanation:** Transient ionized meteor trail, described in registered sources by line-density and underdense/overdense regimes. Catalog scope does not supply numerical regime thresholds, decay constants or detailed trail chemistry in the row.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a bounded physical frequency property in verified sources; trail regimes are medium/event properties, not frequency cutoffs.
  2. **Typical operating frequency ranges:** Not established in verified sources as a trail-specific frequency range; VHF/UHF context appears in the meteor-scatter mode entries, not as a universal trail frequency boundary.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** SUGAR-1964 peer-reviewed meteor-trail physics/regimes; ITU-P.843-1 meteor-trail physics/regimes in a 1997 meteor-burst service method (spatial flux unquantified; not shower-specific/real-time; not modern decoder validation). No dedicated current trail-decay/chemistry model is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Transient/event-driven; occurrence and regime depend on meteoroid flux/radiant and trail formation/decay; month and spatial variability follow registered flux limitations; geomagnetic dependence is not established.
- **Media and environmental drivers:** `CON-METEOROID-FLUX` (source/radiant context) and transient ionized-trail regimes; upper-atmosphere interaction context is noted without registering new sources or detailed atmospheric models.
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0; `SIG-METEOR-ECHO` appears only as an illustrative seed index entry in Catalog §10.3 and is not claimed as a registered signature.
- **Observation methods and provenance:** No `OBS-*` record is registered; `OBS-METEOR-RADAR` appears only as an illustrative seed index entry in Catalog §10.3; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** SUGAR-1964 and ITU-P.843-1 provide physical/regime context; no operational trail-decay or event-forecast model is registered, and no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: SUGAR-1964, ITU-P.843-1 (meteor-trail physics/regimes)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Established; trail physics limited**. Trail physics limited; no numeric line-density threshold, decay constants, composition/chemistry or validation claim is established in this metadata-only draft.
- **Education notes:** *Plain language:* when a meteoroid enters the upper atmosphere it can leave a brief ionized trail that reflects or scatters radio waves. *Technical layer:* line-density/underdense/overdense regimes appear in the registered sources, but this draft asserts no numeric thresholds; ITU-P.843-1 is a 1997 service method and SUGAR-1964 is foundational. *Misconception:* every meteor trail is identical or permanent; trail regime/decay matters and numerical limits are not established here. *Accessibility:* described in text/table form without reliance on color.
- **Open questions:** (1) Verify SUGAR-1964 and ITU-P.843-1 regime terminology and limits in a source-clause pass; (2) coordinate trail medium with ionospheric/neutral-atmosphere boundaries without taxonomy changes; (3) identify direct observation/decay evidence without inventing values.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-meteoroid-flux"></a>

#### `CON-METEOROID-FLUX` — Meteoroid flux/radiant/showers

- **Catalog identity:** `concept_id` `CON-METEOROID-FLUX`; `id_status` stable; preferred English name **Meteoroid flux/radiant/showers**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `ENV`. Catalog scope: Sporadic/shower flux; ITU-P.843-1 month variation; spatial distribution incomplete; shower forecasts require external astronomical data not registered in §12.
- **Typed relationships (Catalog §5 vocabulary):** Environmental driver/source context for meteor scatter/trail occurrence; Catalog §2.3/§6.5 ties meteor-scatter event-driven flux and trail decay to this context in prose. External astronomical shower data source is pending/not registered; no explicit typed edge is recorded for this row.
- **Definition and physical explanation:** Meteoroid flux, radiant and shower environment as the transient source context for meteor trails. Catalog scope records sporadic/shower flux, ITU-P.843-1 month variation, incomplete spatial distribution and shower forecasts that require external astronomical data not registered in Catalog §12.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a bounded physical frequency property; this is an environmental flux/source concept, not a frequency-bounded propagation mode.
  2. **Typical operating frequency ranges:** Not a typical radio operating frequency range; no frequency range is invented for an environmental flux concept.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.843-1 sporadic flux month variation/planning (old fixed meteor-burst service method; spatial flux unquantified; not shower-specific/real-time; not modern decoder validation); external astronomical shower-data source not registered in §12 (pending). No local shower-forecast model is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Sporadic vs shower flux; ITU-P.843-1 month variation; spatial distribution incomplete; shower forecasts require external astronomical data not registered; geomagnetic dependence is not established in the registered scope.
- **Media and environmental drivers:** Meteoroid flux, radiant and showers as environmental inputs; transient trail generation context (`CON-METEOR-TRAIL`) in prose; external astronomical data required for shower forecasts is not registered.
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record or external astronomical observation source is registered for this concept; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** ITU-P.843-1 provides only registered model context for sporadic flux month variation; external astronomical shower data and any operational shower forecast are pending/not registered; no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `model: ITU-P.843-1 (sporadic flux month variation/planning); pending: external astronomical shower data source not registered`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Research-pending; scope-limited; `research_pending` for shower data**. Research-pending; scope-limited; `research_pending` for shower data. No rates, radiant coordinates, shower dates, spatial fields or validation values are invented.
- **Education notes:** *Plain language:* meteoroids arrive as a sporadic background and sometimes as named showers; the flux and radiant affect how often trails appear. *Technical layer:* ITU-P.843-1 provides month-variation planning context for sporadic flux, while spatial distribution is incomplete and shower forecasts need external astronomical data not in the Catalog register. *Misconception:* a shower forecast or monthly curve is a guaranteed local link prediction; no shower dates/rates are invented here. *Accessibility:* explain with a text list separating sporadic flux, radiant/showers and missing external data.
- **Open questions:** (1) Identify/register an external astronomical shower-data source through Catalog governance; (2) verify ITU-P.843-1 month-variation limits in a source-clause pass; (3) coordinate event-driven time/geometry context with Families 05/06 without inventing values.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-meteor-forward-scatter"></a>

#### `CON-METEOR-FORWARD-SCATTER` — Meteor forward scatter

- **Catalog identity:** `concept_id` `CON-METEOR-FORWARD-SCATTER`; `id_status` stable; preferred English name **Meteor forward scatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: Bistatic scattering toward separated stations; amateur VHF/UHF.
- **Typed relationships (Catalog §5 vocabulary):** Forward-scatter (bistatic) meteor-scatter mode toward separated stations; Catalog §2.3/§6.5 describes meteor scatter with forward/backscatter modes and `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype) path representation. Distinct from `CON-METEOR-BACKSCATTER` and from the ionospheric scatter/backscatter concepts; no explicit typed edge is recorded for this row.
- **Definition and physical explanation:** Bistatic forward scattering from transient meteor trails toward separated stations; Catalog scope records amateur VHF/UHF context and statistical-prediction status.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a universal physical frequency boundary; Catalog scope records amateur VHF/UHF context for this mode, which is applicability context rather than a hard physical cutoff.
  2. **Typical operating frequency ranges:** Catalog scope records amateur VHF/UHF context; specific operating bands, allocations or a universal range are not verified and no invented range is given.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** SUGAR-1964 and ITU-P.843-1 meteor-scatter geometry/physics; ITU-P.843-1 is a 1997 meteor-burst service/planning method (spatial flux unquantified; not shower-specific/real-time; not modern decoder validation); ARRL-WEAK-SIGNAL is amateur operational context only. No dedicated real-time/amateur path predictor is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Transient/event-driven; requires a suitable meteor trail and bistatic geometry between separated stations; flux/radiant/showers, month variation and spatial variability apply; not a continuous or guaranteed path; geomagnetic dependence is not established in scope.
- **Media and environmental drivers:** `CON-METEOR-TRAIL`, `CON-METEOROID-FLUX` and `CON-SCATTER-GEOMETRY` contextual cross-reference; geometry between separated stations; no explicit typed edge recorded for this row.
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0; `SIG-METEOR-ECHO` is only an illustrative seed index entry in Catalog §10.3; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered; `OBS-METEOR-RADAR` is only an illustrative seed index entry; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** Catalog status records statistical prediction; ITU-P.843-1 and SUGAR-1964 provide method/physics context only; no dedicated validated real-time amateur prediction model is registered; no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: SUGAR-1964, ITU-P.843-1 (meteor-scatter geometry/physics); context: ARRL-WEAK-SIGNAL`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Established; statistical prediction**. Statistical prediction; no real-time guarantee, numerical rates/thresholds or amateur validation claim is established in this draft.
- **Education notes:** *Plain language:* a signal from one station can scatter from a meteor trail and be heard at another station when the trail geometry is suitable. *Technical layer:* bistatic forward-scatter mode of meteor scatter; ITU-P.843-1 is an old meteor-burst planning method and SUGAR-1964 provides classic trail physics; only statistical-prediction scope is recorded. *Misconception:* forward scatter is continuous or identical to backscatter/ionospheric scatter. *Accessibility:* simple two-station sketch described in text plus bullets.
- **Open questions:** (1) Verify ITU-P.843-1 scenario/scoping limits and statistical-prediction claims in a source-clause pass; (2) distinguish forward vs backscatter and ionospheric scatter boundaries; (3) coordinate path/geometry with Family 06 and avoid real-time guarantees.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-meteor-backscatter"></a>

#### `CON-METEOR-BACKSCATTER` — Meteor backscatter

- **Catalog identity:** `concept_id` `CON-METEOR-BACKSCATTER`; `id_status` stable; preferred English name **Meteor backscatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MODE`. Catalog scope: Return toward transmitter/same site; radar-like geometry.
- **Typed relationships (Catalog §5 vocabulary):** Meteor-scatter mode with return toward transmitter/same-site geometry; Catalog §2.3/§6.5 describes meteor-scatter forward/backscatter modes and `CON-PATH-VOLUME-SCATTER` (transient meteor-trail subtype). Distinct from `CON-METEOR-FORWARD-SCATTER` and not synonymous with `CON-IONOSPHERIC-BACKSCATTER`; no explicit typed edge is recorded for this row.
- **Definition and physical explanation:** Return of scattered radio energy from transient meteor trails toward the transmitter or same site (radar-like geometry). Catalog status records amateur prediction limited.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a universal physical frequency boundary in verified sources; no hard cutoff or invented range.
  2. **Typical operating frequency ranges:** Not established in verified sources as a specific operating frequency range; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** SUGAR-1964 and ITU-P.843-1 meteor-scatter geometry/physics context; ITU-P.843-1 is a 1997 meteor-burst service/planning method (not shower-specific/real-time; not modern decoder validation); no dedicated validated amateur prediction model is registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Transient/event-driven; depends on a suitable trail and return geometry toward the transmitter/same site; flux/radiant/showers, month and spatial variability apply; not a continuous path; geomagnetic dependence is not established in scope.
- **Media and environmental drivers:** `CON-METEOR-TRAIL`, `CON-METEOROID-FLUX` and `CON-SCATTER-GEOMETRY` contextual cross-reference; return geometry; no explicit typed edge recorded for this row.
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0; `SIG-METEOR-ECHO` is only an illustrative seed index entry in Catalog §10.3; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered; `OBS-METEOR-RADAR` is only an illustrative seed index entry; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** SUGAR-1964 and ITU-P.843-1 provide physics/planning context only; no dedicated operational or validated amateur backscatter predictor is registered; no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `direct: SUGAR-1964, ITU-P.843-1 (meteor-scatter geometry/physics)`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Established; amateur prediction limited**. Amateur prediction limited; no radar-equation validation, cross-section values or real-time guarantee is established in this metadata-only draft.
- **Education notes:** *Plain language:* with backscatter the signal returns toward the transmitter from a meteor trail, similar to radar geometry. *Technical layer:* meteor-scatter backscatter mode using transient trails; distinct from forward-scatter and from ionospheric backscatter; ITU-P.843-1 is an old meteor-burst method. *Misconception:* meteor backscatter is the same as ionospheric backscatter or provides continuous coverage. *Accessibility:* text comparison table of forward vs backscatter geometry.
- **Open questions:** (1) Verify SUGAR-1964/ITU-P.843-1 return-geometry scope and limits; (2) distinguish from `CON-IONOSPHERIC-BACKSCATTER`/auroral scatter/sea-surface scattering; (3) coordinate observation/detection possibilities without inventing radar performance.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.2 Aircraft scatter and the aircraft passive object

<a id="con-aircraft-scatter"></a>

#### `CON-AIRCRAFT-SCATTER` — Aircraft scatter

- **Catalog identity:** `concept_id` `CON-AIRCRAFT-SCATTER`; `id_status` stable; preferred English name **Aircraft scatter**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `PHEN/MODE`. Catalog scope: Operational VHF–SHF passive-object forward scatter using `CON-PATH-PASSIVE-OBJECT` subtype aircraft. Adjacent-service sources ITU-P.528-5/ITU-P.2041-1 are not direct support for ground-to-ground aircraft scatter; no dedicated ITU-R/peer-reviewed amateur predictor identified in 2026-12-22 review (scoped research finding, not universal fact).
- **Typed relationships (Catalog §5 vocabulary):** Path-architecture relation (Catalog §2.3/§6.2/§6.5 prose): represented by `CON-PATH-PASSIVE-OBJECT` subtype aircraft. Complex-object scattering/reflection from a discrete identifiable passive object; not an ideal specular mirror and not a category for terrain or buildings. If an aircraft actively receives/retransmits, classify it as `CON-PATH-ACTIVE-RELAY`; only passive scatter/reflection uses `CON-PATH-PASSIVE-OBJECT`. Catalog §5 gives `CON-PATH-PASSIVE-OBJECT` `uses_mode` `CON-SCATTER-GEOMETRY` as an illustrative architecture-mode edge, not a direct typed edge from this row. ITU-P.528-5 and ITU-P.2041-1 are context only (adjacent services), not direct support for ground-to-ground aircraft scatter.
- **Definition and physical explanation:** Operational VHF–SHF passive-object forward scatter using an identifiable aircraft as a `CON-PATH-PASSIVE-OBJECT` subtype aircraft. Catalog scope records adjacent-service sources only and no dedicated ITU-R/peer-reviewed amateur predictor identified in the 2026-12-22 review (scoped research finding, not a universal fact); direct evidence/validation is pending.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Catalog scope describes an operational VHF–SHF passive-object forward-scatter context; no verified universal physical frequency boundary or cutoff is established.
  2. **Typical operating frequency ranges:** Catalog scope records VHF–SHF operational context; no specific bands, optimum ranges or universal allocations are verified; no invented numeric range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** ITU-P.528-5 (aeronautical basic transmission loss 100 MHz–30 GHz for aeronautical services; not passive ground-to-ground aircraft scatter) and ITU-P.2041-1 (airborne-space/airborne-surface link attenuation; not ground-ground aircraft scatter) are context only, adjacent services only. No direct aircraft-scatter evidence/validation is registered; no dedicated ITU-R/peer-reviewed amateur predictor was identified in the 2026-12-22 review (scoped research finding, not universal fact).
- **Geographic, geomagnetic, temporal and environmental conditions:** Time-dependent moving aircraft geometry/trajectory/attitude/RCS; operational VHF–SHF context; ADS-B/tracking provenance is noted for the passive object `CON-AIRCRAFT` but no tracking source is registered; no verified local/path validation; geomagnetic dependence is not established.
- **Media and environmental drivers:** `CON-AIRCRAFT` (discrete passive scatterer), `CON-PATH-PASSIVE-OBJECT` architecture context and `CON-SCATTER-GEOMETRY` contextual geometry cross-reference; no direct evidence source registered.
- **Observables and signatures:** No `SIG-*` record is registered for this concept in Catalog v1.0; ADS-B/tracking provenance is noted in scope as a caveat, not a registered observation/signature record; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered; ADS-B/tracking provenance is a scope caveat without a registered source here; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** No direct aircraft-scatter prediction model/validation is registered; P.528-5 and P.2041-1 are adjacent-service context only; no `MOD-*` record is created.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.528-5, ITU-P.2041-1 (adjacent services only); pending: direct aircraft-scatter evidence/validation`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (operational/amateur-documented; direct source/validation required)**. Research-pending; `research_pending` (operational/amateur-documented; direct source/validation required). RCS/attitude/tracking uncertainty and absence of a dedicated predictor are recorded as Catalog scope findings, not universal proofs.
- **Education notes:** *Plain language:* an aircraft can redirect or scatter a radio signal between two ground stations without carrying a repeater; this depends on the aircraft's position, shape/aspect and path geometry. *Technical layer:* `CON-PATH-PASSIVE-OBJECT` subtype aircraft, complex-object forward scatter; not an ideal mirror; and not terrain/buildings. Adjacent aeronautical models P.528-5/P.2041-1 do not validate ground-to-ground amateur aircraft scatter. *Misconception:* an aircraft is a perfect mirror or an active relay; an active transponder/relay belongs to `CON-PATH-ACTIVE-RELAY`. *Accessibility:* text diagram of ground–aircraft–ground two-segment path with uncertainty labels.
- **Open questions:** (1) Identify/register direct aircraft-scatter evidence and validation; (2) document RCS/attitude/trajectory/Doppler models only from verified sources; (3) coordinate with Family 05 airborne/HAPS/active-relay paths and Family 06 effects/metrics; do not treat P.528-5/P.2041-1 as direct support.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

<a id="con-aircraft"></a>

#### `CON-AIRCRAFT` — Aircraft as discrete passive object

- **Catalog identity:** `concept_id` `CON-AIRCRAFT`; `id_status` stable; preferred English name **Aircraft as discrete passive object**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `MED`. Catalog scope: Aircraft physical shape/RCS/attitude/trajectory/Doppler as passive scatterer; ADS-B/tracking provenance; no direct source in §12.
- **Typed relationships (Catalog §5 vocabulary):** Physical object/medium for `CON-AIRCRAFT-SCATTER` and the aircraft subtype of `CON-PATH-PASSIVE-OBJECT` (Catalog §2.3/§6.2/§6.5 prose). Not terrain/building/vegetation/ground/sea surface and not an astronomical body; actively retransmitting aircraft is `CON-PATH-ACTIVE-RELAY`. No explicit typed edge is recorded for this row.
- **Definition and physical explanation:** Aircraft as a discrete physical passive object: shape, radar cross-section (RCS), attitude, trajectory and Doppler as passive-scatterer properties. Catalog scope notes ADS-B/tracking provenance as a caveat and records no direct source key in §12; direct RCS/object evidence is required.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a bounded physical frequency property; aircraft object/scattering properties are not a frequency boundary.
  2. **Typical operating frequency ranges:** Not established in verified sources; operational VHF–SHF context belongs to `CON-AIRCRAFT-SCATTER`, not a verified frequency range for this object concept; no invented range.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** No direct source key in Catalog §12; no model/validation registered for aircraft RCS/object evidence. ADS-B/tracking provenance is noted as a scope caveat but no tracking standard or source is registered; pending direct RCS/object evidence.
- **Geographic, geomagnetic, temporal and environmental conditions:** Moving/time-dependent object; RCS/attitude/trajectory/Doppler uncertainty; aircraft presence and geometry; ADS-B/tracking provenance caveat; no recorded quantitative bounds or local validation; no direct source.
- **Media and environmental drivers:** Aircraft physical shape/RCS/attitude/trajectory/Doppler; ADS-B/tracking provenance context (not a registered source); `CON-AIRCRAFT-SCATTER` use context in prose.
- **Observables and signatures:** No `SIG-*` record is registered in Catalog v1.0; ADS-B/tracking provenance is noted in scope without a registered OBS/SIG record; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered; ADS-B/tracking provenance is a scope caveat only; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** No direct object/RCS or trajectory model is registered; no `MOD-*` record is created; ADS-B/tracking source pending/not registered.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `pending: no direct source key in §12 — research/evidence assessment required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (direct RCS/object evidence required)**. Research-pending; `research_pending` (direct RCS/object evidence required). No aircraft RCS, dimensions, material, Doppler or tracking accuracy value is invented.
- **Education notes:** *Plain language:* an aircraft is a complex moving object whose shape, orientation and position change how it scatters radio waves. *Technical layer:* physical object/RCS/attitude/trajectory/Doppler are passive-scatterer attributes; ADS-B/tracking is provenance context, not a registered validation source here. *Misconception:* an aircraft behaves like an ideal mirror, is a building/terrain reflector, or can be treated as a validated scattering model without evidence. *Accessibility:* text list of object attributes and uncertainty contributors.
- **Open questions:** (1) Identify/register direct source evidence for aircraft RCS/object properties; (2) document ADS-B/tracking provenance and limits if a source is registered; (3) coordinate with Family 05 airborne/HAPS/active-relay paths and Family 06 Doppler/fading metrics; do not invent object values.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

### 3.3 Scatter geometry

<a id="con-scatter-geometry"></a>

#### `CON-SCATTER-GEOMETRY` — Forward/side/backscatter geometry

- **Catalog identity:** `concept_id` `CON-SCATTER-GEOMETRY`; `id_status` stable; preferred English name **Forward/side/backscatter geometry**; no aliases, abbreviations or prior working labels recorded in Catalog v1.0.
- **Roles / dimensions:** `GEOM`. Catalog scope: Geometry of common-volume/side/back scatter; applies to hydrometeor, ionospheric, meteor, auroral and sea-surface scattering.
- **Typed relationships (Catalog §5 vocabulary):** Cross-cutting geometry applies in prose to hydrometeor, ionospheric, meteor, auroral and sea-surface scattering (Catalog scope). Catalog §5 gives the illustrative typed edge `CON-PATH-PASSIVE-OBJECT` `uses_mode` `CON-SCATTER-GEOMETRY` (architecture-mode relation, not a direct definition source); Catalog §6 path decomposition uses geometry context. No direct general geometry definition source is registered; no explicit typed edge from this concept row is recorded.
- **Definition and physical explanation:** Geometry of forward, side and back scatter, including common-volume/side/back scatter. Catalog scope says it applies to hydrometeor, ionospheric, meteor, auroral and sea-surface scattering; a direct general scatter-geometry definition source is required and context sources are the only registered support.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** Not established as a bounded physical frequency property; geometry is cross-cutting and not inherently frequency-specific in the registered scope.
  2. **Typical operating frequency ranges:** Not a frequency-specific mode or range; no typical operating frequency range is established for this geometry concept, and no range is invented.
  3. **Amateur allocations and regional/national band plans:** not verified in this draft; no allocation claim.
  4. **Model validity/applicability ranges and limitations:** Context only: ITU-P.2146-0 (sea-surface bistatic scattering/coherent reflection coefficients up to 100 GHz, wind 0.5–25 m/s; excludes grazing incidence; sea-state/wind inputs; not a full link model); ITU-P.452-18 (interference prediction including clear-air and hydrometeor scatter; interference/coordination scope, not direct amateur link forecast); ITU-P.620-7 (coordination distances 100 MHz–105 GHz; clear air and hydrometeor/rain scatter; regulatory/coordination method); ITU-P.531-16 (ionospheric effects 0.1–12 GHz or above critical to tens GHz; satellite network planning; not all effects equal at all frequencies; not a geometry definition). Direct general scatter-geometry definition source is pending/not registered.
- **Geographic, geomagnetic, temporal and environmental conditions:** Depends on scattering geometry/path/volume/region and participating medium; varies across hydrometeor, ionospheric, meteor, auroral and sea-surface contexts; no universal geometry, local applicability or single model is established by this draft.
- **Media and environmental drivers:** Common-volume/side/back scattering geometry and participating media in prose cross-family context: hydrometeor/rain (`CON-HYDROMETEORS`/`CON-PRECIPITATION-SCATTER`), ionosphere (`CON-IONOSPHERE`), meteor trail (`CON-METEOR-TRAIL`), aurora (`CON-AURORA`), sea surface (`CON-SEA-SURFACE`); no explicit typed edge from this row.
- **Observables and signatures:** No `SIG-*` record is registered; geometry is not itself a signature in Catalog v1.0; no direct signature mapping is asserted.
- **Observation methods and provenance:** No `OBS-*` record is registered; no observation method/provenance category is claimed.
- **Detection possibilities:** None assessed; no detection method/version or false-positive caveats registered.
- **Models and prediction methods:** No general scatter-geometry model is registered; context sources are ITU-P.2146-0/P.452-18/P.620-7/P.531-16 as scoped above; no `MOD-*` record is created; direct geometry definition source is pending.
- **Capability assessment cells:** `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`, `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION` — all **`EVIDENCE-NOT-ASSESSED`**.
- **Source references and role labels:** `context: ITU-P.2146-0, ITU-P.452-18, ITU-P.620-7, ITU-P.531-16; pending: direct general scatter-geometry definition source required`. Roles/status match Catalog; Catalog §12 metadata used; primary texts not independently verified in `PD-F04-001`.
- **Knowledge status and limitations:** **Research-pending; `research_pending` (direct geometry source required)**. Research-pending; `research_pending` (direct geometry source required). No universal geometry formula, scattering coefficient, frequency boundary or validation claim is invented.
- **Education notes:** *Plain language:* scattering geometry describes where and at what angles a signal is redirected when it hits rain, the ionosphere, a meteor trail, aurora or the sea. *Technical layer:* forward/side/back and common-volume geometry is cross-cutting; shared geometry does not imply shared physics or model; path architecture classes and mechanisms remain separate. *Misconception:* a shared geometry means all scattering media behave the same or that one model predicts all of them. *Accessibility:* text/table comparison of forward/side/back geometry vs medium/mechanism.
- **Open questions:** (1) Identify/register a direct general scatter-geometry definition source through Catalog governance; (2) coordinate cross-family scatter links (Families 01/02/03/04/05/06) without merging mechanisms/models; (3) distinguish geometry from path architecture and mechanism attribution in future education/metrics work.
- **Review metadata:** Drafted under `PD-F04-001` 2026-12-28 (v0.1); independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational); accepted by Product Owner 2026-12-28; metadata-only source verification; residual source/annex verification open.
- **Implementation/provider/runtime fields (separate):** not assessed; no implementation, provider integration or runtime status inferred.

## 4. Cross-concept relationships and boundaries

- **Meteor scatter, trail and modes:** `CON-METEOR-SCATTER` is the named propagation phenomenon/mode using transient `CON-METEOR-TRAIL` volume scatter; `CON-METEOR-FORWARD-SCATTER` and `CON-METEOR-BACKSCATTER` distinguish bistatic/separated-station forward geometry from return/same-site radar-like geometry. Catalog §2.3/§6.5 keeps these as propagation concepts, not application workflows.
- **Meteor-burst application boundary:** `CON-METEOR-BURST-COMMUNICATION` is an application/service pattern (store-and-forward/burst scheduling) using meteor-trail propagation; it is not a propagation mechanism/mode or path architecture class, and application-level store-and-forward is not an active intermediate propagation actor (Catalog §6.1/§6.5).
- **Meteor path representation:** Catalog §6.5 represents meteor scatter as `CON-PATH-VOLUME-SCATTER` with a transient meteor-trail subtype via `CON-METEOR-TRAIL`; it is not `CON-PATH-PASSIVE-OBJECT` and not an astronomical body. The trail is a distributed/transient volume medium.
- **Passive-object restriction:** `CON-PATH-PASSIVE-OBJECT` is restricted to identifiable discrete passive objects redirecting/scattering without active processing; aircraft is its documented subtype (`CON-AIRCRAFT-SCATTER`). Mountains, ridges, buildings, walls, vegetation, ground and sea surface are environment + geometry + mechanisms, not passive objects; astronomical bodies remain `CON-PATH-ASTRONOMICAL-BODY`; meteor trails/rain cells/tropospheric common volumes/ionospheric irregularity regions remain `CON-PATH-VOLUME-SCATTER` (Catalog §6.2/§6.4).
- **Aircraft passive object vs active relay:** `CON-AIRCRAFT` is the discrete physical object/medium; `CON-AIRCRAFT-SCATTER` is the operational VHF–SHF passive-object forward-scatter phenomenon/mode using the aircraft subtype. If an aircraft actively receives/retransmits, classify `CON-PATH-ACTIVE-RELAY`; passive scatter/reflection alone maps to `CON-PATH-PASSIVE-OBJECT` (Catalog §6.2).
- **Aircraft evidence boundary:** ITU-P.528-5 and ITU-P.2041-1 are adjacent-service context only, not direct support for ground-to-ground aircraft scatter; no dedicated ITU-R/peer-reviewed amateur predictor was identified in the 2026-12-22 review (scoped research finding, not a universal fact). RCS/attitude/trajectory/tracking uncertainty and ADS-B/tracking provenance are explicit caveats; no aircraft RCS/Doppler values or validation claim are invented.
- **Scatter geometry cross-family:** `CON-SCATTER-GEOMETRY` describes common-volume/side/back and forward/side/back geometry applicable to hydrometeor, ionospheric, meteor, auroral and sea-surface scattering. Shared geometry does not imply identical physics, models or capabilities; connect to Family 02 precipitation/rain scatter (`CON-PRECIPITATION-SCATTER`/`CON-RAIN-SCATTER` vs `CON-RAIN-ATTENUATION`), Family 03 ionospheric/auroral scatter/backscatter, Family 01 sea-surface scattering and Family 06 metrics without merging concepts.
- **Missing evidence and status:** `CON-METEOROID-FLUX` external astronomical shower data is pending/not registered; `CON-AIRCRAFT-SCATTER`, `CON-AIRCRAFT` and `CON-SCATTER-GEOMETRY` are Research-pending with their specific required direct sources; no status is upgraded and no new source key is invented.

## 5. Source and evidence summary

- **Coverage:** 8/8 concepts; **9 unique canonical source keys** resolve in Catalog §12 (`ARRL-WEAK-SIGNAL`, `ITU-P.2041-1`, `ITU-P.2146-0`, `ITU-P.452-18`, `ITU-P.528-5`, `ITU-P.531-16`, `ITU-P.620-7`, `ITU-P.843-1`, `SUGAR-1964`); no new source key/role change.
- **Role/status usage:** **4 Established** (with qualifiers) and **4 Research-pending** rows preserved exactly as Catalog §10.2; no status upgraded or downgraded; `pending` missing-source aspect for `CON-METEOROID-FLUX` and no-direct-source rows preserved.
- **Verification limitation:** `PD-F04-001` used Catalog register metadata/scope summaries only; no primary full-text/PDF verification; Phase 2.3.5–2.3.7 limitations apply. No scientific validation/amateur suitability claim.
- **Model/service scope caution:** P.843-1 (1997 meteor-burst service method; not shower-specific/real-time/modern decoder validation); SUGAR-1964 (foundational physics, not current prediction); P.528-5/P.2041-1 (aeronautical/airborne adjacent services, not ground-ground aircraft scatter); P.2146-0/P.452-18/P.620-7/P.531-16 (sea-surface/interference/coordination/ionospheric satellite context, not general geometry definition or amateur validation); ARRL-WEAK-SIGNAL (amateur operational context only, not peer-reviewed validation).

## 6. Capability/evidence status matrix

All 8 concepts × 8 `CAP-*` capabilities = **64 cells** are `EVIDENCE-NOT-ASSESSED` (no capability review performed in `PD-F04-001`). No capability, provider integration or runtime status is inferred.

| `CON-*` | `CAP-GEOMETRY` | `CAP-PHYSICAL` | `CAP-STATISTICAL` | `CAP-NOWCAST` | `CAP-DETECTION` | `CAP-OBSERVATION` | `CAP-VALIDATION` | `CAP-EDUCATION` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CON-METEOR-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-METEOR-TRAIL` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-METEOROID-FLUX` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-METEOR-FORWARD-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-METEOR-BACKSCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-AIRCRAFT-SCATTER` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-AIRCRAFT` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |
| `CON-SCATTER-GEOMETRY` | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED | EVIDENCE-NOT-ASSESSED |

## 7. Applicability overview

### 7.1 Four-way separation and global cautions

Physical frequency applicability, typical operating ranges, amateur/regional band plans and model validity are separated in every entry. Model/service ranges and scopes (P.843-1 1997 meteor-burst planning; SUGAR-1964 foundational physics; P.528-5 aeronautical 100 MHz–30 GHz; P.2041-1 airborne-space/surface; P.2146-0 sea-surface bistatic up to 100 GHz/wind 0.5–25 m/s excluding grazing; P.452-18/P.620-7 interference/coordination incl. hydrometeor scatter; P.531-16 satellite planning) are model/service scopes, not physical boundaries or amateur validation. Amateur allocations/regional band plans and `IARU-BAND-PLANS` were not verified in this draft.

### 7.2 Registered model/source scopes to preserve (not physical boundaries)

- `SUGAR-1964`: classic peer-reviewed meteor-trail reflection/scattering physics and underdense/overdense echoes; foundational, not current shower/real-time prediction.
- `ITU-P.843-1`: 1997 fixed meteor-burst service method; sporadic flux month variation and trail regimes; spatial flux unquantified; not shower-specific/real-time; not modern decoder validation.
- `ITU-P.528-5`: aeronautical basic transmission loss 100 MHz–30 GHz for aeronautical services; not passive ground-to-ground aircraft scatter.
- `ITU-P.2041-1`: airborne-space/airborne-surface link attenuation; not ground-to-ground aircraft scatter.
- `ITU-P.2146-0`: sea-surface bistatic scattering/coherent reflection up to 100 GHz, wind 0.5–25 m/s; excludes grazing incidence; sea-state/wind inputs; not full link model.
- `ITU-P.452-18`/`ITU-P.620-7`: interference/coordination and hydrometeor scatter context; not direct amateur link forecast or general scatter-geometry definition.
- `ITU-P.531-16`: ionospheric satellite-network effects 0.1–12 GHz or above critical to tens GHz; not all effects equal at all frequencies; not direct geometry definition.
- `ARRL-WEAK-SIGNAL`: amateur operational context (meteor scatter/EME/troposcatter); not peer-reviewed validation.

## 8. Open research questions and limitations

### 8.1 Consolidated gap register (F04-G-01–F04-G-13)

| Gap ID | Gap / limitation | Scope | Current status/evidence (Catalog-based) | Action/constraint |
| --- | --- | --- | --- | --- |
| **F04-G-01** | Primary source texts/annexes not verified in PD-F04-001 | All 8 concepts / 9 source keys | Catalog §12 metadata/scope only; Phase 2.3.5–2.3.7 limitations | No full-text/PDF verification claim; independent review must check completeness/honesty |
| **F04-G-02** | Direct aircraft-scatter evidence/validation missing | CON-AIRCRAFT-SCATTER | Research-pending; P.528-5/P.2041-1 adjacent-service context only; no dedicated ITU-R/peer-reviewed amateur predictor identified in 2026-12-22 review (scoped finding) | Keep research_pending; register direct evidence via Catalog governance; do not treat P.528-5/P.2041-1 as direct support |
| **F04-G-03** | Direct aircraft RCS/object evidence missing; ADS-B/tracking provenance source not registered | CON-AIRCRAFT; CON-AIRCRAFT-SCATTER | No direct source key in §12; ADS-B/tracking provenance noted as caveat only; RCS/attitude/trajectory/Doppler uncertainty | Do not invent RCS/object/tracking values; direct source required via governance |
| **F04-G-04** | Direct general scatter-geometry definition source missing | CON-SCATTER-GEOMETRY | Context only: P.2146-0, P.452-18, P.620-7, P.531-16; pending direct general source | Keep research_pending; no universal geometry formula/model invented; coordinate cross-family |
| **F04-G-05** | External astronomical shower data source not registered; spatial distribution incomplete | CON-METEOROID-FLUX | ITU-P.843-1 month variation only; shower forecasts require external astronomical data not in §12; research_pending for shower data | Do not invent fluxes/radiant/showers/dates; identify/register external source via governance |
| **F04-G-06** | P.843-1 1997 service-method limits | CON-METEOR-SCATTER; CON-METEOR-TRAIL; CON-METEOR-FORWARD-SCATTER; CON-METEOR-BACKSCATTER; CON-METEOROID-FLUX | Old fixed meteor-burst method; spatial flux unquantified; not shower-specific/real-time; not modern decoder validation | Preserve service-model limits; do not claim modern/real-time/amateur validation |
| **F04-G-07** | Meteor-burst application vs propagation/architecture boundary | CON-METEOR-SCATTER and related; CON-METEOR-BURST-COMMUNICATION | Catalog §2.3/§6.1/§6.5; application-level store-and-forward is not active intermediate actor or architecture class | Keep propagation concepts separate from application/service context; no taxonomy change |
| **F04-G-08** | Aircraft passive reflection/forward-scatter/passive-object/active-relay/terrain boundaries | CON-AIRCRAFT-SCATTER, CON-AIRCRAFT; CON-PATH-PASSIVE-OBJECT/ACTIVE-RELAY/DIRECT | Catalog §2.3/§6.2/§6.4/§6.5; aircraft not ideal mirror; terrain/buildings/sea not passive objects; active relay distinct | Preserve architecture/mechanism distinctions; no premature validation or architecture change |
| **F04-G-09** | Cross-family scatter links (hydrometeor, ionospheric, auroral, sea surface) | CON-SCATTER-GEOMETRY and scatter concepts in Families 01–04/06 | Catalog §2.3 scope; shared geometry applies across media but physics/models differ | Coordinate without merging; preserve each family’s scope/status; no typed edges invented beyond Catalog examples |
| **F04-G-10** | Model/source scopes vs physical frequency boundaries | All 8 concepts; P.843-1, P.528-5, P.2041-1, P.2146-0, P.452-18, P.620-7, P.531-16 | Source register scopes/limitations in §12 and §7.2; no physical cutoff established | Keep numeric model/service ranges out of physical-frequency claims; label as model/applicability scope only |
| **F04-G-11** | Amateur allocations/regional band-plan applicability not verified | All 8 concepts | IARU-BAND-PLANS registered in Catalog but not used; VHF/UHF and VHF–SHF context in Catalog scope only | Product Owner decision whether to authorize band-plan verification; no allocation claim |
| **F04-G-12** | No capability evidence review / no linked entity records | 8×8 = 64 CAP cells; no SIG/OBS/MOD/EVD/MET records | All EVIDENCE-NOT-ASSESSED; Catalog §10.3 seed identifiers illustrative only | Coordinate Family 07/SEF v0.2; do not invent capability or linked-entity records |
| **F04-G-13** | Cross-family path architecture and effects/metrics boundaries | Family 05 airborne/HAPS/satellite/active-relay/EME; Family 06 Doppler/fading/scatter metrics; Families 01–03 scatter links | Catalog §6/§8; no explicit validation of combined paths or effects in Family 04 | Coordinate without taxonomy changes; keep geometry/mechanism/mode/architecture/effect distinct |

### 8.2 Consolidated open research questions

- **Source verification (F04-G-01):** Authorized verification must state targeted vs exhaustive scope; no primary-text verification was performed in `PD-F04-001`.
- **Aircraft-scatter evidence (F04-G-02/F04-G-03/F04-G-08):** direct aircraft-scatter and aircraft RCS/object sources are pending; P.528-5/P.2041-1 are adjacent services; keep RCS/attitude/tracking caveats and passive/active architecture boundaries visible.
- **Scatter geometry (F04-G-04/F04-G-09/F04-G-13):** direct general geometry definition source pending; coordinate hydrometeor/ionospheric/meteor/auroral/sea-surface links without merging mechanisms or models.
- **Meteoroid flux and shower data (F04-G-05/F04-G-06):** external astronomical shower source not registered; ITU-P.843-1 month-variation/service-method limits; no invented rates/radiant/shower dates.
- **Meteor-burst boundary (F04-G-07):** keep application/service pattern separate from propagation phenomenon/mode and path architecture.
- **Amateur applicability (F04-G-11):** allocations/regional band plans unverified; decide separately whether to authorize band-plan verification.
- **Capabilities/linked entities (F04-G-12):** all 64 cells unassessed; no SIG/OBS/MOD/EVD/MET records; coordinate Family 07/SEF v0.2.

## 9. Education notes

Each entry includes plain-language, accessible-science, technical-layer, misconception and accessibility guidance. Teaching simplifications must remain distinct from live predictions; evidence/uncertainty/limitations must be visible; do not rely on color alone; missing/unreviewed evidence is shown as not assessed.

Cross-concept misconceptions: meteor scatter is not a permanent ionospheric layer and meteor-burst is an application pattern, not an architecture; forward scatter, backscatter and ionospheric scatter/backscatter are distinct; an aircraft is a complex moving passive object, not an ideal mirror, not terrain/buildings and not necessarily an active relay; P.528-5/P.2041-1 are adjacent services; shared scatter geometry does not mean shared physics/models; model/source frequency ranges are not physical boundaries; capability cells are not validation badges.

## 10. References and source register

All 9 source keys below are canonical Catalog §12 keys used by Family 04 rows; no new sources registered. Metadata reproduced from Catalog v1.0 §12; `PD-F04-001` did not independently re-verify primary texts/URLs.

| Source key | Title, version/date, status | Registered supports (Catalog §12) | Registered applicability limits (Catalog §12) | URL (Catalog §12) |
| --- | --- | --- | --- | --- |
| `ARRL-WEAK-SIGNAL` | ARRL, *Weak Signal — VHF-DX, Meteor Scatter, EME-Moonbounce*, updated 2024-02-06 | Amateur operational context for EME/meteor scatter/troposcatter | Amateur technical overview; not peer-reviewed validation | https://www.arrl.org/weak-signal-vhf-dx-meteor-scatter-eme-moonbounce |
| `ITU-P.2041-1` | *Prediction of path attenuation on links between an airborne platform and Space and between an airborne platform and the surface of the Earth*, P.2041-1 (09/2026), in force | Airborne-space/airborne-surface link attenuation | Airborne platform links; not ground-ground aircraft scatter | https://www.itu.int/rec/R-REC-P.2041/en |
| `ITU-P.2146-0` | *Sea surface bistatic scattering*, P.2146-0 (08/2022), in force | Bistatic scattering/coherent reflection coefficients for sea surface up to 100 GHz, wind 0.5–25 m/s | Excludes grazing incidence; sea-state/wind inputs; not full link model | https://www.itu.int/rec/R-REC-P.2146/en |
| `ITU-P.452-18` | *Prediction procedure for the evaluation of interference between stations on the surface of the Earth at frequencies above about 100 MHz*, P.452-18 (10/2023), in force | Interference prediction incl. clear-air and hydrometeor scatter | Interference/coordination; not direct amateur link forecast | https://www.itu.int/rec/R-REC-P.452/en |
| `ITU-P.528-5` | *A propagation prediction method for aeronautical mobile and radionavigation services using the VHF, UHF and SHF bands*, P.528-5 (09/2021), in force | Basic transmission loss 100 MHz–30 GHz for aeronautical services | Aeronautical model; not passive ground-ground aircraft scatter | https://www.itu.int/rec/R-REC-P.528/en |
| `ITU-P.531-16` | *Ionospheric propagation data and prediction methods required for the design of satellite networks and systems*, P.531-16 (09/2025), in force | Faraday rotation, TEC group delay/phase advance, scintillation, refraction, Doppler; ionospheric effects 0.1–12 GHz or above critical to tens GHz; references GISM report P.2097 | Satellite network planning; not all effects equal at all frequencies; scintillation short-term limits | https://www.itu.int/rec/R-REC-P.531/en |
| `ITU-P.620-7` | *Propagation data required for the evaluation of coordination distances in the frequency range 100 MHz to 105 GHz*, P.620-7 (06/2017), in force | Coordination area, clear air and hydrometeor/rain scatter | Regulatory/coordination method | https://www.itu.int/rec/R-REC-P.620/en |
| `ITU-P.843-1` | *Communication by meteor-burst propagation*, P.843-1 (08/1997), in force | Meteor-burst propagation, sporadic flux month variation, underdense/overdense trails, link method | Old fixed meteor-burst service method; spatial flux unquantified; not shower-specific/real-time | https://www.itu.int/rec/R-REC-P.843/en |
| `SUGAR-1964` | Sugar (1964), “Radio Propagation by Reflection from Meteor Trails,” *Proceedings of the IEEE* 52(2):116–136 | Meteor trail reflection/scattering physics, underdense/overdense echoes | Classic foundational; not current shower/real-time prediction | https://doi.org/10.1109/PROC.1964.2801 |

**Source version/access notes:** Versions/status/URLs from Catalog v1.0 §12 as of 2026-12-22. `PD-F04-001` used metadata-only; re-verification required before claims beyond Catalog scope or source editing under Catalog §13.1/§13.2. No URL is presented as validation/amateur suitability.

## 11. Review and change record

### 11.1 Version and change history

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-28 | Draft for review; accepted by Product Owner 2026-12-28 with R-01/R-02 recorded non-blocking, not applied | Initial complete Family 04 draft for all 8 canonical concepts, template fields, four-way applicability, 9 source keys, capability matrix (64 `EVIDENCE-NOT-ASSESSED`), gap register F04-G-01–F04-G-13 and education notes; no Catalog/path-architecture/source/status changes; independent review `PD-F04-002` verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational; no Critical/Major); acceptance metadata update 2026-12-28 only (reviewed baseline SHA-256 `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e`; final accepted hash recorded in backlog/README) | `PD-F04-001`; `PD-F01-002`/Family 01–03 conventions; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2; Catalog v1.0; `PD-F04-002` review report; Product Owner acceptance 2026-12-28 |

### 11.2 Review and approval record

| Stage | Task | Status | Notes |
| --- | --- | --- | --- |
| Draft development | `PD-F04-001` | `ACCEPTED` (Product Owner, 2026-12-28) | Initial v0.1 draft and execution/QA report `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md`; accepted with R-01/R-02 recorded non-blocking, not applied |
| Independent review | `PD-F04-002` | Completed 2026-12-28 — verdict `APPROVED WITH MINOR FINDINGS`; `ACCEPTED` (Product Owner, 2026-12-28) | Report `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` (SHA-256 `68a0c916724a73581d3dfcc39ba178eb5853d88b68a627222ca90b9ea5ebd3ac`); reviewer Grok 4.7 in separate OpenCode session (not author; session `ses_d413c09f2ffdd9C3wTWdAk1cyW`); all 11 frozen §4 hashes independently recomputed and matched; R-01/R-02 Minor, R-03 informational, no Critical/Major; findings R-01/R-02 recorded, not applied |
| Product Owner acceptance | `PD-F04-001`/`PD-F04-002` path | `ACCEPTED` 2026-12-28 (“1”) | Family 04 v0.1 accepted with R-01/R-02 recorded non-blocking, not applied; acceptance metadata update only after reviewed baseline `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e`; only Product Owner accepts; no Catalog changes |

Open questions/limitations are recorded in §8 (F04-G-01–F04-G-13). Family 04 v0.1 was independently reviewed with verdict `APPROVED WITH MINOR FINDINGS` (R-01/R-02 Minor recorded as non-blocking, not applied; R-03 informational) and was accepted by the Product Owner on 2026-12-28. Acceptance is administrative, not scientific validation or capability assessment. The document is not authoritative over the Catalog; changes require traceable version entries and preserve stable IDs/source governance.

## Appendix A — Coverage and QA verification for this document

| Check | Result |
| --- | --- |
| Canonical Family 04 IDs as primary entries | **8/8 exactly once** |
| Preferred names / roles / knowledge statuses | **8/8 match Catalog §10.2** |
| Source/role strings | **8/8 match Catalog §10.2**; 9 unique keys resolve in Catalog §12; no unknown/extra source |
| Template fields per entry | All required label groups present per entry |
| Capability cells | 8 concepts × 8 `CAP-*` = 64 all `EVIDENCE-NOT-ASSESSED` |
| Pending/research-pending preserved | 4 Research-pending rows preserved as Catalog; no status upgraded |
| Independent review | `PD-F04-002` report delivered 2026-12-28; verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02 Minor recorded non-blocking, not applied; R-03 informational; all 11 frozen §4 hashes independently recomputed and matched |
| Path architecture/passive-object boundaries | Catalog §2.3/§6 distinctions preserved; no taxonomy/path-class changes |
| Taxonomy/IDs/source changes | None; no Catalog or Product Brief modification |
| Markdown structure/links | Tables/headings/local anchors verified; no broken local link |
| Known limitations | Source texts not full-text verified; F04-G-01–F04-G-13 visible; no validation/amateur-suitability claim |

*End of Family 04 document (v0.1, `PD-F04-001`). Independent review `PD-F04-002` completed with verdict APPROVED WITH MINOR FINDINGS; v0.1 was accepted by the Product Owner on 2026-12-28 with R-01/R-02 recorded non-blocking, not applied; all 64 capability cells remain EVIDENCE-NOT-ASSESSED; no Catalog changes.*
