# Phase 2.2.1 — Final Taxonomy Reconciliation Proposal

**Status:** Final taxonomy proposal for Product Owner approval before creating `docs/PROPAGATION_CATALOG.md`.  
**Scope:** Resolves the Phase 2.2 review adjustments while preserving all substantive findings from Phase 2.1 and 2.2. No repository files were created or modified.  
**Research/access date:** 2026-12-22; source corrections verified against original NOAA and ITU-R publications.

---

## 1. Approved dimensions and linked entities

### 1.1 Six conceptual dimensions

| Dimension | Namespace(s) | Final responsibility and boundary |
| --- | --- | --- |
| **1. Propagation Mechanisms** | `MECH` | Physical processes that transfer, redirect, absorb or alter radio energy (e.g., refraction, reflection, diffraction, scattering, absorption, surface-wave guidance, magneto-ionic propagation). Not named phenomena, outcomes, path topologies or environmental states. |
| **2. Named Propagation Phenomena** | `PHEN` | Recognized named conditions/events/regimes with physical extent and usually multiple mechanisms (e.g., sporadic E, TEP, equatorial spread F, sudden ionospheric disturbance, polar cap absorption, auroral absorption, geomagnetic storm effects). |
| **3. Propagation Modes and Path Geometries** | `MODE`, `GEOM` | Segment-level propagation form (`MODE`) and geometrical/clearance concepts (`GEOM`: LOS condition, Fresnel zone, radio horizon, skip zone, high-angle geometry, scatter geometry). Not end-to-end path architectures. |
| **4. Communication Path Architectures** | `PATH` | Compositional connectivity of endpoints, ordered segments and intermediate actor/volume roles. Does not define physical mechanism or mode; those are linked records. |
| **5. Media, Environmental and Reception Context** | `MED`, `ENV` | `MED` = physical propagation media/structures/bodies; `ENV` = external drivers, ambient conditions, site and station/reception context. |
| **6. Channel Effects and Impairments** | `EFF` | Intrinsic propagation-channel effects/characteristics: basic transmission loss, multipath, fading/enhancement, attenuation, depolarization, noise environment, interference. Not receiver/modulation-specific link metrics (`MET`). |

### 1.2 Linked knowledge entities retained and added

| Entity category | Namespace | Responsibility |
| --- | --- | --- |
| Observables and Signatures | `SIG` | Measurable evidence patterns extracted from observations/data (e.g., ionogram range spread, foEs, S4 exceedance, beacon-spot presence, field-strength observation signature). |
| Observation Methods and Sources | `OBS` | Instrument, network, dataset or source, with measurement principle, processing/algorithm lineage, coverage, latency, quality, provenance and terms. |
| Models and Prediction Methods | `MOD` | Scientific/computational model or prediction method, with version/date, inputs, scope, validity limits, assumptions and limitations. |
| Scientific Evidence and Validation Claims | `EVD` | Claim-level evidence record: source, method/version, scope, metric, independence, results, limitations, review status/date. |
| **Derived Link and Reception Metrics** | `MET` | **Retained as approved.** Metric definitions/boundaries that depend on link/reception context; values still carry their provenance category and source/method. |
| **Capability identifiers** | `CAP-*` | **New explicit capability namespace** for assessment questions (section 3); distinct from linked entity namespaces (`OBS`, `MOD`, `EVD`, `MET`, `SIG`). |

**Capability identifiers are not entity types.** For example, `CAP-OBSERVATION` asks whether an observation capability exists for a scope; it links to `OBS` records. `CAP-STATISTICAL` asks whether a statistical/climatological prediction method exists; it links to `MOD` and `EVD` records.

### 1.3 Identifier rules — final

- **Stable concept IDs:** use neutral **`CON-<concept-slug>`** (e.g., `CON-FREE-SPACE`, `CON-IONOSPHERIC-REFRACTION`, `CON-SPORADIC-E`, `CON-EME`). IDs identify conceptual entities, not current dimension labels. Once approved, an ID is immutable; preferred-name changes become aliases.
- **Role/classification namespaces** (`MECH`, `PHEN`, `MODE`, `GEOM`, `PATH`, `MED`, `ENV`, `EFF`) are controlled role vocabulary, not permanent ID prefixes. A concept may have multiple roles and typed relationships without duplicate records.
- **Linked entity IDs** retain stable type prefixes: `SIG-*`, `OBS-*`, `MOD-*`, `EVD-*`, `MET-*`. They are immutable and never reassigned.
- **Capability IDs** use `CAP-*` names from section 3; they are assessment-question identifiers, not concept/entity IDs.
- **Ambiguous concepts remain provisional:** use `id_status: provisional`, `review_status: ambiguous/open`; do not freeze IDs for unresolved boundaries (e.g., ionospheric ducting vs chordal hop, long-delayed echoes, lunar-surface propagation specifics).
- **No classification-driven duplication:** create separate entities only when the underlying conceptual object differs (e.g., `CON-SCATTERING` vs `CON-TROPOSCATTER` vs `CON-RAIN-SCATTER` vs `CON-RAIN-ATTENUATION`), not merely because roles differ.

---

## 2. Passive object-assisted paths — final restriction

### 2.1 Rule

`PATH-PASSIVE-OBJECT`-type architecture is restricted to **identifiable discrete intermediate passive objects** that redirect/scatter energy without active processing — for example, an aircraft or a similar discrete object. It is **not** a generic category for terrain or environmental obstacles.

- **Mountains, ridges, hills, buildings, walls, vegetation, ground and sea surface** are normally represented through:
  - **Environmental/media context** (`MED-TERRAIN`, `MED-BUILT-ENVIRONMENT`, `MED-VEGETATION`, `MED-SEA-SURFACE`),
  - **Path geometry** (`GEOM` concepts such as obstruction, clearance, Fresnel zone, reflection geometry),
  - **Propagation mechanisms** (`MECH-DIFFRACTION`, `MECH-REFLECTION`, `MECH-SCATTERING`), and
  - **Channel effects** (`EFF-MULTIPATH`, attenuation, etc.).
- A mountain ridge does not automatically become an intermediate “passive relay object.” A building does not automatically become a passive object-assisted architecture; building reflection/scattering is part of the environment and mechanisms on a direct/terrain path.
- **Astronomical bodies** (Moon) remain in their own **astronomical-body path** architecture, not under generic passive object-assisted paths.
- **Meteor trails, rain cells, tropospheric common volumes, ionospheric irregularity regions** are **volume-scatter** paths, not passive objects.
- If an actual engineered passive reflector/relay is a discrete object specifically deployed as an intermediate node (e.g., a passive reflector installation), it may be recorded as a passive object-assisted path with explicit evidence; ordinary terrain features are not treated that way by default.

### 2.2 Representative examples

| Scenario | Correct representation | Why not passive object-assisted architecture |
| --- | --- | --- |
| VHF/UHF path over a mountain ridge | **Direct path** with terrain obstruction/diffraction; `MED-TERRAIN` + `GEOM` + `MECH-DIFFRACTION`; possible `MECH-REFLECTION`/multipath where evidence supports. | Ridge is a terrain/environmental obstruction, not a discrete deployed intermediate object. |
| Urban VHF/UHF link with building reflections | **Direct path** with `MED-BUILT-ENVIRONMENT` + `MECH-REFLECTION`/`MECH-SCATTERING` + `EFF-MULTIPATH`; building clutter/building entry as applicable. | Building is environmental context/obstacle; reflection is a mechanism on the path. |
| HF path with sea-surface reflection | **Direct path** with `MED-SEA-SURFACE` + `MECH-REFLECTION`/`MECH-SEA-SURFACE-SCATTER` + multipath effect. | Sea surface is a medium boundary, not an intermediate object. |
| VHF signal scattered by an aircraft | **Passive object-assisted path** (`CON-PATH-PASSIVE-OBJECT`, subtype aircraft), with `MODE-FORWARD-SCATTER`/scatter geometry and scattering/reflection mechanisms. | Aircraft is an identifiable discrete passive intermediate object; this is the intended category. |
| VHF/UHF signal reflected by the Moon | **Astronomical-body path** (`CON-PATH-ASTRONOMICAL-BODY`, EME). | Moon is astronomical body; separate from generic passive object and separate from lunar-surface propagation. |
| Meteor-trail contact | **Volume-scatter path** (`CON-PATH-VOLUME-SCATTER`, transient meteor trail subtype). | Distributed transient ionized trail, not a discrete passive object. |
| Rain-scatter contact | **Volume-scatter path** with hydrometeor volume; `MECH-HYDROMETEOR-SCATTERING`; separate `EFF-RAIN-ATTENUATION`. | Distributed hydrometeor volume, not a discrete object. |
| Path via an aircraft carrying an active transponder/relay | **Active relay path** if the aircraft actively receives/retransmits; otherwise passive object-assisted. | Active processing makes it an active relay; role depends on actual system behavior. |

---

## 3. Observation provenance model — final five categories

### 3.1 Five provenance categories

The four approved categories are retained, plus the new fifth category:

| Category | Definition | Examples |
| --- | --- | --- |
| **1. Direct measurement** | Raw or calibrated instrument output at the measurement point, before geophysical retrieval/scaling. | Raw ionosonde sounder echoes/IQ or calibrated echo power vs delay/frequency; GOES X-ray irradiance; GOES proton flux; magnetometer field components; GNSS pseudorange/carrier phase; surface/radiosonde temperature, humidity, wind; radar reflectivity; riometer sky-noise power; calibrated receiver power (where fully documented). |
| **2. Scaled or interpreted measurement parameter** | Parameter extracted from direct measurements by documented scaling/retrieval/inversion; depends on calibration, algorithm/version and assumptions. | Ionogram-scaled foF2, foF1, foEs, M(3000)F2, h′F; GNSS-derived slant/vertical TEC; scintillation indices S4/σφ; Kp/Ap/Dst; radar-derived rain rate; cloud liquid-water retrieval; solar-wind plasma moments; flare class from X-ray flux. |
| **3. Derived quantity** | Computed from scaled/interpreted parameters and/or geometry using explicit definitions/formulas; not directly observed as such. | MUF(3000)F2 = foF2 × M(3000)F2; NmF2 from foF2; path bearing/distance; derived availability/worst-month statistics from time series; composite geomagnetic indices. |
| **4. Model-generated estimate** | Output of a scientific/empirical/numerical model, including climatology, data assimilation, nowcast or forecast. | IRI-2026 electron density; ITU-R P.533 HF performance; P.618 rain-attenuation statistics; D-RAP absorption maps; GloTEC TEC maps; OVATION aurora; NWP forecasts; propagated orbital ephemerides. |
| **5. Reported / Decoded Operational Observation** | Operational reports produced by automated decoding software or by human operators/logs; not calibrated physical measurements. Includes automated software-derived measurements, manual subjective reports, and contact/log records. | **WSPR spots** (automated decoder SNR/frequency/callsign/time reports); **Reverse Beacon Network (RBN)** spots (automated skimmer/decoder reports); **PSK Reporter** records; **operator-submitted signal reports**; **RST reports**; **DX cluster/operator reports**; **contact/QSO/log records** (ADIF/log entries). |

### 3.2 Distinctions inside category 5

| Report type | Production mode | Interpretation | Required provenance/caveats |
| --- | --- | --- | --- |
| WSPR spots | Automated decoding by WSJT-X/other software; SNR is a software-derived report, not calibrated field strength. | Indicates a successful decode under that receiver/software/band/mode/time; useful for path/closure statistics. | Network/source, receiver callsign/locator, software and version, band/frequency, mode, timestamp, reported SNR, decoder thresholds; no raw IQ necessarily; activity/mode bias; decoder changes affect longitudinal comparability. |
| RBN reports | Automated skimmers/decoders report callsign/frequency/SNR. | Automated operational reception reports; receiver/antenna/skimmer dependent. | Skimmer callsign/location, band, frequency, mode, SNR, timestamp, software/version, receiver/antenna context; not calibrated field strength; network coverage bias. |
| PSK Reporter records | Automated digital-mode reception reports from participating software. | Indicates decode/reception event; software/receiver/band/mode dependent. | Reporter callsign/locator, software/version, band/frequency, mode, SNR if present, timestamp; same caveats as WSPR/RBN. |
| Operator-submitted signal reports / RST | Manual, subjective human report (Readability, Strength, Tone; S component is operator-estimated). | Qualitative/subjective operational observation; not an objective propagation metric. | Reporter identity/role, band/mode, timestamp, receiver/antenna context, report wording, whether RST/RS/other; record uncertainty/subjectivity explicitly. |
| Contact/QSO/log records | Human and/or logging-software operational record. | Evidence that a contact was claimed/logged; not a calibrated measurement; duplicate/error/mode/band/contest exchange issues. | Log source, callsigns/locators, band, mode, timestamp, confirmation status (QSL/LoTW/confirmation), uncertainty; distinguish logged vs independently confirmed. |

**Rules:**

- Category 5 values are **operational observations/claims**, not objective measurements and not model estimates.
- Automated decoding output is **software-derived**; record software/algorithm/version and decoder settings where known.
- Manual reports (RST, “59”, subjective S-meter reading, QSO logs) are **subjective/operational** and must not be ranked alongside calibrated measurements without clear labels.
- Calibrated measurements (category 1/2) require calibration/measurement-chain evidence; do not label WSPR/RBN/operator reports as calibrated field strength, SNR in absolute terms, or scientific validation.
- Detection is still separate: an algorithm deriving an “opening” or “event” from spots is `CAP-DETECTION` with method/version/evidence and false-positive caveats, even if inputs are category 5 reports.

### 3.3 Ionogram visualization clarification

- The raw instrument measurement is the sounder’s received echo data (power/phase/delay/frequency samples or calibrated echo trace before display processing).
- An **ionogram visualization** (plot of virtual height vs frequency) is a **processed representation derived from instrument measurements** — not necessarily raw measurement data. Processing may include calibration, polarization selection, filtering, scaling, display interpolation, thresholding and rendering.
- Record the processing chain: instrument ID, raw data availability/reference, calibration, polarization/mode, scaling algorithm/software/version, display/imaging transformations, operator/automatic scaling.
- `foF2`, `foEs`, `h′F`, `M(3000)F2` scaled from the ionogram are **category 2 scaled/interpreted parameters**; `MUF(3000)F2 = foF2 × M(3000)F2` is **category 3 derived quantity**. An ionogram visualization itself should not be presented as a direct measurement entity without noting its processing lineage.

---

## 4. Capability namespaces and status vocabularies — final

### 4.1 Explicit capability identifiers

| Capability ID | Question | Typical linked entities |
| --- | --- | --- |
| `CAP-GEOMETRY` | Can the relevant geometry be calculated deterministically from stated inputs? | `GEOM`, `MOD`, ephemeris/topography/weather/ionosphere inputs |
| `CAP-PHYSICAL` | Is there a documented physical/empirical calculation of a propagation quantity for this scope? | `MOD`, `EVD` |
| `CAP-STATISTICAL` | Are statistical/climatological predictions available for this scope? | `MOD`, `EVD` |
| `CAP-NOWCAST` | Are short-term forecast/nowcast products available, with lead time/skill? | `MOD`, `OBS`, `EVD` |
| `CAP-DETECTION` | Is there a documented method deriving an event/condition assertion from evidence? | `SIG`, `OBS`, `EVD` |
| `CAP-OBSERVATION` | Can the concept/signature be observed or retrieved, with provenance/quality? | `OBS`, `SIG` |
| `CAP-VALIDATION` | Is there independent evidence for a specified claim/method/scope/metric? | `EVD` |
| `CAP-EDUCATION` | Is reviewed explanatory content available/feasible? | Educational content links; product status facet |

**Capability IDs are assessment dimensions/questions**, not entity namespaces. `CAP-OBSERVATION` does not replace `OBS`; it is an assessment cell linking to `OBS` records. `CAP-VALIDATION` is not `EVD`; it is the assessment of validation evidence recorded in `EVD` records.

### 4.2 Four separate controlled vocabularies

**Do not reuse terms across these vocabularies.** For example, “supported” in implementation maturity must not be confused with evidence support.

#### A. Evidence / capability assessment status

- `EVIDENCE-SUPPORTED` — documented method/source and adequate evidence for the declared scope, with limitations recorded.
- `EVIDENCE-PARTIAL` — method/evidence exists but restricted in scope, indirect, incomplete, service-mismatched or only partially validated.
- `EVIDENCE-RESEARCH-ONLY` — research methods/studies only; no operational validated capability for the declared scope.
- `EVIDENCE-NONE-IDENTIFIED` — documented search performed; no suitable method/source found for the declared scope.
- `EVIDENCE-NOT-ASSESSED` — no review performed for this cell; must not be read as “unavailable.”
- `EVIDENCE-NOT-APPLICABLE` — capability type not meaningful for this concept (with explanation).

#### B. Implementation maturity

- `IMPL-CATALOG-ONLY` — catalogued knowledge only; no implementation.
- `IMPL-EXPERIMENTAL` — experimental implementation, not stable/general.
- `IMPL-SUPPORTED` — supported implementation in the product.
- `IMPL-DEPRECATED` — deprecated implementation.
- `IMPL-NOT-APPLICABLE` / `IMPL-NOT-ASSESSED` — as applicable.

#### C. Provider availability

- `PROVIDER-NONE`
- `PROVIDER-CANDIDATE`
- `PROVIDER-INTEGRATED`
- `PROVIDER-MULTIPLE`
- `PROVIDER-NOT-ASSESSED` / `PROVIDER-NOT-APPLICABLE`

#### D. Runtime availability / freshness

- `RUNTIME-LIVE`
- `RUNTIME-CACHED`
- `RUNTIME-STALE`
- `RUNTIME-PARTIAL`
- `RUNTIME-FAILED`
- `RUNTIME-UNAVAILABLE`
- `RUNTIME-NOT-APPLICABLE` / `RUNTIME-NOT-ASSESSED`

**Independence rule:** evidence/capability assessment, implementation maturity, provider availability and runtime freshness are independent. No value in one vocabulary may be inferred from another. `EVIDENCE-SUPPORTED` does not mean `IMPL-SUPPORTED` or `PROVIDER-INTEGRATED`; `RUNTIME-LIVE` does not mean `EVIDENCE-SUPPORTED`.

### 4.3 Required assessment record (unchanged core, now with CAP IDs)

Each cell records:

- `concept_id`, `capability_id` (`CAP-*`), scope (frequency/bands, path architecture, mode, region/geomagnetic context, time horizon/lead time, inputs/assumptions).
- Assessment status from vocabulary A.
- `method_or_source_id` linking `MOD`/`OBS`/`SIG`/`EVD` with version/date.
- Evidence type, independence, metrics, scope, limitations and `Not assessed` where not reviewed.
- Reviewer, review date, next review.
- No universal numeric score; no aggregation that hides provider/model disagreement.

---

## 5. Updated metric catalog (`MET`) and operational reports

### 5.1 Decision on new candidate metrics

| Candidate | Include in `MET`? | Classification and explanation |
| --- | --- | --- |
| **Electric field strength** | **No — not as a receiver metric.** | Objective physical quantity of the incident field at a location (e.g., V/m or dBµV/m), dependent on frequency/bandwidth, polarization and antenna/measurement calibration. Classify as an objective channel/field observable under `OBS`/`SIG` (measurement) or `MOD` output (model estimate), with links to `EFF`. It can be converted to received power using antenna effective aperture/coupling, but that derived received value enters `MET`/link budget. |
| **RSSI** (Received Signal Strength Indicator) | **Yes, as a receiver-dependent indicator** (`MET-RSSI`). | Receiver/vendor/algorithm-dependent indication; often arbitrary or loosely dBm-mapped; depends on receiver gain/bandwidth/AGC/calibration and antenna. Not equivalent to calibrated received signal level or electric field strength. Record receiver model/firmware/calibration/bandwidth/mode. |
| **S-meter reading** | **Yes, as a receiver-dependent operator-read indicator** (`MET-SMETER-READING`), with provenance caveat. | Receiver display reading (S-units or dB over S9); depends on receiver calibration/AGC/band/mode/antenna; not a calibrated propagation measurement. When logged by an operator, the value also carries provenance category 5 (reported observation). Do not aggregate with calibrated signal levels. |
| **RST report** | **No — not a MET propagation metric.** | Subjective manual operator report (Readability, Strength, Tone); stored as category 5 operational report (`OBS-OPERATOR-REPORT`/report subtype RST). The “S” component is subjective; “Tone” is CW-specific; “Readability” is operator judgment. Not an objective metric. |
| **Contact/log record** | **No.** | Operational event/log claim (category 5), not a propagation quality metric. Useful as path-viability evidence with logging/confirmation caveats. |

### 5.2 Final `MET` metric groups

1. **Calibrated / defined link quantities:** received signal level (with calibration/measurement boundary), system loss, transmission loss, fade margin, received power; values may be direct measurement (category 1), scaled/interpreted, derived, or model estimate depending on origin.
2. **Link-performance ratios:** SNR, C/N, SINAD, BER. Define measurement/demodulation point, bandwidth, modulation/coding, integration time, receiver settings. These are system/receiver-dependent, never pure propagation metrics.
3. **Receiver-dependent indicators (non-calibrated):** RSSI, S-meter reading; kept clearly separate from calibrated quantities.
4. **Availability/reliability metrics:** availability/unavailability, outage probability, reliability, worst-month statistics, risk/fade margin; depend on performance threshold/time/location averaging; link to P.581-3/P.841-7/P.678-3/P.533-14 and EVD.
5. **Objective field quantities outside MET:** electric field strength belongs to `OBS`/`SIG`/`MOD`/`EFF`-linked physical field records, not to receiver metrics. Keep units, bandwidth, polarization, antenna calibration and measurement location explicit.

**Subjective/operational reports:** RST reports, operator-submitted reports, WSPR/RBN/PSK Reporter spots and QSO logs live under `OBS`/`SIG` category 5 (with report subtype and provenance), not in `MET` as equivalent quality metrics. They may be used as evidence inputs to `CAP-DETECTION`/`CAP-OBSERVATION` with explicit bias/caveats.

---

## 6. Source corrections and terminology alignment

### 6.1 NOAA solar-wind and DSCOVR status

**Verified current arrangement (NOAA SWPC news “Solar Wind Data and Display Changes,” published 2026-06-30 21:35 UTC):**

- **SOLAR-1** is now the **primary** operational real-time solar-wind source.
- **ACE** is the **backup** until **IMAP I-ALiRT** has 24/7 coverage.
- **DSCOVR real-time ingest and processing have been stopped** (June 2026); the legacy RTSW plot has been removed and the DSCOVR tracking plot removed.
- **Historical DSCOVR data** remain a separate historical archive matter where preserved (NOAA points to NCEI for the complete solar-wind data archive); historical DSCOVR data must not be treated as a current real-time operational feed.
- The NOAA Solar Wind product page still lists available spacecraft starting dates, notes primary selection via the “active” tag, notes possible data interruptions, and notes the new display lacks legacy-quality flags for suspect/error data. Use this current context, not the older Phase 2.2 description listing DSCOVR as current.

### 6.2 ITU-R P.2170-0 — general scope vs individual method limits

**General scope:** P.2170-0 (09/2025) provides methods for planning networks/systems operating **on or near the lunar surface**, 1 MHz–37 GHz. It is **not** Earth–Moon–Earth (EME) propagation.

**Method-specific limits within the Recommendation:**

| Part | Scope/limits |
| --- | --- |
| Part A — Irregular Lunar Model point-to-area | Predicts attenuation relative to free space for lunar systems **20 MHz–37 GHz** (not the full 1–37 GHz general scope); inputs include distance range 0.5–500 km per table, antenna structural heights <3 km and elevation angle limit; assumes lossless linearly polarized isotropic antennas, receive antenna matched to incident polarization; narrowbeam systems may be outside scope; circularly polarized antennas are outside scope. |
| Part B — Irregular Lunar Model point-to-point | Point-to-point mode for lunar systems **20 MHz–37 GHz**; terrain-specific; similar antenna/scope assumptions. |
| Part C — Electrical characteristics of the lunar surface | Regolith/rock complex permittivity and temperature/depth relationships **1 MHz–37 GHz**; regolith loss tangent depends on frequency/bulk density/TiO₂+FeO; no empirical/theoretical model for lunar rock density. |
| Part D — Free-space and other losses | Free-space loss per P.525 for unobstructed, no-reflection line-of-sight between lunar surface/orbit and lunar/Earth orbit systems; Earth-atmosphere losses per P.618 may be added for Moon/Earth unobstructed no-reflection links. It does **not** model lunar-reflection EME paths. |

**Catalog rule:** cite P.2170-0 with method-specific scope. Do not use it to support EME echo prediction or general lunar-reflection propagation; keep `CON-EME` and `CON-LUNAR-SURFACE-PROPAGATION` distinct.

### 6.3 Consistent ITU-R P.310-11 terminology

Use the following P.310-11 terms consistently (it covers propagation in **non-ionized media**; ionospheric terms come from P.531/P.373/P.1239/P.1240):

| Concept | Use P.310-11 terminology |
| --- | --- |
| Free-space propagation | **Free-space propagation** (B1) — homogeneous ideal dielectric medium, infinite extent. |
| LOS propagation | **Line-of-sight propagation** (B2) — direct ray sufficiently clear that diffraction is negligible; **radio horizon** (B3) differs from geometric horizon due to refraction. |
| Refraction regimes | **Sub-refraction** (C13), **super-refraction** (C14) relative to standard refractivity gradient; **standard refractivity gradient** (C10); **effective radius/factor** (C16/C17). |
| Duct structure | **Tropospheric radio-duct** (C19); **ducting layer** (C18); **ground-based duct (surface duct)** (C20); **elevated duct** (C21); **duct thickness/height/intensity** (C22–C24). |
| Ducting process | **Ducting** (C25) = guided propagation of radio waves inside a tropospheric radio-duct. Prefer `CON-TROPOSPHERIC-DUCTED` mode plus `MED-TROPOSPHERIC-RADIO-DUCT` structure; do not use “ducting” as an unqualified mechanism. |
| Trans-horizon | **Trans-horizon propagation** (C26) may be due to diffraction, scattering, reflection from tropospheric layers; **ducting is not included** because in a duct there is no radio horizon. |
| Tropospheric scatter | **Tropospheric-scatter propagation** (C27) due to scattering from many refractive-index inhomogeneities/discontinuities. |
| Hydrometeor/precipitation scatter | **Hydrometeors** (C28: rain, fog, clouds, snow, hail); **precipitation-scatter propagation** (C30) due to scattering mainly by rain. |
| Multipath/scintillation | **Multipath propagation** (C31); **scintillation** (C32) caused by refractive-index fluctuations in non-ionized transmission medium; keep distinct from ionospheric scintillation (P.531). |
| Polarization | **Depolarization** (A4), **co-polarization** (A5), **polarization mismatch loss** (A6). |
| Surface/terrain terms | **Smooth/specular surface** (B5), **rough surface** (B6), **diffuse reflection coefficient** (B7), **terrain irregularity** (B8), **obstacle gain** (B9), **site shielding** (B10/B11). |
| Coupling/beam | **Beam spreading loss** (C15), **gain degradation / antenna-to-medium coupling loss** (C33). |
| Rain rate | **Precipitation rate / rainfall rate / rain rate** (C34). |

This terminology aligns classification, metric boundaries and path architecture with the actual ITU-R definitions and avoids informal synonyms.

---

## 7. Consolidated classification and path architecture model

### 7.1 Final path architecture classes

| Architecture | Final definition | Intermediate role | Examples | Exclusions/clarifications |
| --- | --- | --- | --- | --- |
| **Direct** (`CON-PATH-DIRECT`) | One endpoint-to-endpoint segment sequence; medium interactions are modes/mechanisms on that segment. | None (medium only). | VHF/UHF LOS; HF single-multi-hop skywave; ground wave; LF/VLF Earth–ionosphere waveguide; direct Earth-space link (space endpoint); tropospheric ducted direct link; terrain-diffracted direct link. | Ground/ionospheric bounces within a skywave mode are part of mode/geometry, not intermediate actors. |
| **Generic multi-segment** (`CON-PATH-MULTI-SEGMENT`) | Structural parent class/container for ≥2 ordered segments joined at one or more intermediate nodes not yet specialized. | Generic/unspecified intermediate node/role; refined by specialized patterns. | Any generic multi-segment route; a planning scenario before intermediate role is classified. | Not a physical mechanism; active/passive/volume/astronomical are specialized multi-segment patterns. |
| **Active relay** (`CON-PATH-ACTIVE-RELAY`) | Multi-segment path through an actor that actively receives and retransmits (amplification/frequency translation/regeneration/processing). | Active intermediate actor. | Terrestrial repeater/gateway; satellite transponder relay; active airborne relay; active store-and-forward relay platform. | Meteor-burst application-level store-and-forward is not an active intermediate propagation actor. |
| **Passive object-assisted** (`CON-PATH-PASSIVE-OBJECT`) | Multi-segment path through an identifiable discrete passive object redirecting/scattering energy. | Passive discrete object. | Aircraft-assisted forward scatter; similar discrete passive objects. | **Not** ordinary mountains, ridges, buildings, terrain, vegetation, ground or sea surface; those are environmental context/geometry/mechanisms. |
| **Volume-scatter** (`CON-PATH-VOLUME-SCATTER`) | Multi-segment path through distributed scattering/reflection volume/region. | Distributed volume/medium. | Tropospheric common-volume troposcatter; rain/hydrometeor cell; meteor trail; ionospheric irregularity region/auroral E region/equatorial structure. | Not discrete object; not layer reflection; not ducting. |
| **Astronomical-body** (`CON-PATH-ASTRONOMICAL-BODY`) | Multi-segment path via natural astronomical body as passive reflector/scatterer with astronomical ephemeris/time-dependent geometry. | Passive astronomical body. | EME (Moon). | Not lunar-surface propagation; not generic aircraft/terrain passive object. |
| **Mixed/hybrid** (`CON-PATH-MIXED-HYBRID`) | Composition pattern/flag combining different architectures/modes/bands/mechanisms in one path. | Inherited from components. | Satellite relay + terrestrial feeder; multi-band repeater chain; mixed-mode direct path. | Not a mutually exclusive physical architecture; record component segments. |

**Cross-cutting properties (not architectures):** endpoint types (fixed/portable/mobile/airborne/space/lunar), moving endpoints, moving intermediate actors, time-dependent geometry, validity interval, geometry provenance (geodesy/terrain/tracking/ephemeris/NWP), segment order/count, per-segment band/frequency/polarization, mixed/hybrid flag, evidence scope. Moving endpoints and time dependence apply to every architecture.

### 7.2 Final classification precedence rules

1. Determine whether the path has a discrete intermediate actor/volume; if none → **Direct**.
2. If ≥2 segments, use **Generic multi-segment** as structural parent, then refine:
   - Active receive/process/retransmit → **Active relay**.
   - Identifiable discrete passive object (aircraft-like) → **Passive object-assisted**.
   - Distributed volume (rain/meteor/troposphere/ionosphere irregularity/aurora) → **Volume-scatter**.
   - Astronomical body (Moon) → **Astronomical-body**.
3. If different architectures/modes/mechanisms compose → flag **Mixed/hybrid** and retain segment records.
4. Terrain/buildings/ridges/ground/sea are environmental context + geometry + mechanisms unless explicitly deployed discrete passive object evidence exists.
5. Mechanisms/modes/effects remain linked separately; architecture labels never substitute for mechanism/mode attribution.

---

## 8. Remaining scientific uncertainties

Preserve these explicitly unresolved items; do not force closure:

1. **Ionospheric ducting vs chordal hop:** Toman (1979) reviews HF ionospheric ducting and Albrecht (1958) describes chordal-hop ray geometry; boundaries/terminology and operational relevance remain research-limited. Keep provisional IDs, no operational amateur prediction claim.
2. **TEP:** documented VHF/HF phenomenon but mechanisms (equatorial F-region irregularities, plasma bubbles, refraction/scattering, conjugate geometry) and day-to-day predictability remain open; no dedicated ITU-R amateur TEP model found.
3. **Sporadic E:** P.534-6 statistical method restricted to ±60° geomagnetic latitude and warns low-latitude Es vs TEP; mechanisms still researched (Mathews 1998); day-to-day variability remains.
4. **Equatorial spread F / plasma bubbles / ionospheric scintillation:** day-to-day variability and short-term forecasting remain scientific challenges (Bhattacharyya 2022; Patil et al. 2023); P.531/P.618 statistical methods remain scope-limited.
5. **Tropospheric duct/layer-reflection prediction:** P.310-11 definitions and P.834-9/P.453-14/P.617-6 methods exist, but local duct occurrence/intensity prediction depends on vertical atmospheric profiles and mesoscale weather; evaporation-duct models (Babin et al. 1997) require marine inputs.
6. **Solid precipitation/mixed-phase hydrometeors:** snow/hail/graupel attenuation/scatter/depolarization are not uniformly parameterized by P.837/P.838/P.839/P.840; research gap for SHF/EHF.
7. **Aircraft scatter:** complex-object scattering/RCS/forward-scatter enhancement is physically plausible and amateur-documented, but no dedicated ITU-R/peer-reviewed broadly validated amateur prediction model found; P.528-5/P.2041-1 are adjacent services; RCS/attitude/tracking uncertainty dominates.
8. **EME lunar scattering and P.2170-0 scope:** no dedicated ITU-R EME recommendation found; P.2170-0 covers lunar-surface/near-lunar links with method-specific limits (20 MHz–37 GHz for Parts A/B, antenna/polarization scope), not EME. Lunar roughness/regolith scattering, libration/Doppler/polarization remain empirical/validation-limited.
9. **Meteor flux/trail modeling:** P.843-1 notes incomplete spatial flux information; shower forecasts need external astronomical data; modern digital decoder detection efficiency differs from older planning assumptions.
10. **Long-delayed echoes:** rare/contested mechanisms (Vidmar & Crawford 1985); research-only; no prediction.
11. **Multi-segment/mixed-path composition:** no unified end-to-end model; segment correlations, relay behavior, interference and evidence scoping open.
12. **Observation category 5 bias/processing:** WSPR/RBN/PSK Reporter/operator reports are valuable but biased by activity, mode, band, receiver/software/algorithm/version, geography and internet infrastructure; longitudinal comparisons require decoder/software version awareness. Absence of spots ≠ absence of propagation.
13. **Metric boundaries:** SNR/C/N/SINAD/BER/received level/availability depend on bandwidth, measurement point, modulation/coding, receiver and thresholds; RSSI/S-meter are non-calibrated receiver-dependent; RST is subjective. No universal propagation score.
14. **Service-model suitability:** ITU-R P.533/P.1147/P.530/P.617/P.618/P.1546/P.1812/P.2001/P.452/P.619/P.620 are service-oriented; amateur low-power/small-antenna/portable use requires separate evidence.
15. **NOAA solar-wind operational continuity:** SOLAR-1 primary/ACE backup/IMAP I-ALiRT pending 24/7 coverage; DSCOVR real-time ingest stopped June 2026 and historical archive is distinct; primary-source/quality-flag changes require provenance tracking.

---

## 9. Recommended documentation organization

### 9.1 `docs/PROPAGATION_CATALOG.md` — main catalog

Authoritative for:

1. Approved taxonomy: six dimensions, namespaces, role vocabulary, identifier rules (`CON-*`, `SIG`, `OBS`, `MOD`, `EVD`, `MET`, `CAP-*`), provisional-ID policy.
2. Classification rules, disambiguation precedents and terminology alignment (including P.310-11 terms and passive-object restriction).
3. Path architecture model (Direct, Generic multi-segment parent, Active relay, Passive object-assisted, Volume-scatter, Astronomical-body, Mixed/hybrid composition; cross-cutting properties).
4. Observation provenance model (five categories including Reported/Decoded Operational Observation; ionogram visualization processing lineage).
5. Capability assessment methodology (`CAP-*`, separate status vocabularies, evidence records, no universal numeric score).
6. Cross-family concept index with links to family modules (only when created).
7. Coverage summary generated from assessment records; open issues and source-version register.
8. Review metadata and links to planned companion files (no placeholders).

### 9.2 Proposed family companion documents (planned; not created)

- `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` — free-space/LOS geometry, ground wave/surface wave, diffraction/reflection/terrain, Earth–ionosphere waveguide, ground/vegetation/built/sea environment, site shielding/obstacle gain.
- `docs/catalog/02-troposphere-and-atmosphere.md` — refraction, super/sub-refraction, radio-ducts/ducting/layer reflection, troposcatter, gas/cloud/fog/rain attenuation, atmospheric scintillation, weather/media drivers, solid precipitation research.
- `docs/catalog/03-ionosphere.md` — D/E/F1/F2/topside/plasmasphere, solar/geomagnetic drivers, skywave/NVIS/high-angle/chordal/long path/greyline, absorption, SID/PCA/auroral absorption, Es, TEP, aurora scatter, storms/TID/ESF/EPB/FAI, ionospheric scatter/scintillation, Faraday/TEC/Doppler, provisional ionospheric ducting.
- `docs/catalog/04-transient-and-object-assisted.md` — meteor scatter/trails/flux/meteor-burst application context, aircraft passive object-assisted paths, rain scatter, other transient volumes; explicit terrain/buildings exclusion from passive object architecture.
- `docs/catalog/05-space-and-astronomical-paths.md` — direct Earth-space, active satellite relay, astronomical-body/EME, provisional lunar-surface propagation, moving/time-dependent geometry, Moon/orbital objects/ephemeris provenance.
- `docs/catalog/06-effects-impairments-and-metrics.md` — `EFF` and `MET`; basic/transmission/system loss; multipath/delay/Doppler; fading/enhancement; depolarization/polarization mismatch; noise/interference; SNR/C/N/SINAD/BER/received level/RSSI/S-meter/reliability/availability; field-strength boundary note.
- `docs/catalog/07-observations-models-and-evidence.md` — `SIG`, `OBS`, `MOD`, `EVD`, `CAP-*` records, five provenance categories, GOES vs L1/ACE/SOLAR-1/DSCOVR history, source versions and validation claims; coordinate with planned `SCIENTIFIC_EVIDENCE_FRAMEWORK.md` to avoid duplicate authority.

### 9.3 Approval gate

Approve this final taxonomy reconciliation (including passive-object restriction, fifth provenance category, `CAP-*` namespace, four status vocabularies, revised MET/report classifications, source corrections and terminology) before creating the main catalog. No repository files were modified in this task.

---

### Verified source notes for this reconciliation

| Source | Current verified detail | Scope/use |
| --- | --- | --- |
| NOAA SWPC, “Solar Wind Data and Display Changes,” published **2026-06-30 21:35 UTC** — https://swpc.noaa.gov/news/solar-wind-data-and-display-changes | SOLAR-1 now primary solar-wind source with ACE backup until IMAP I-ALiRT has 24/7 coverage; DSCOVR ingest/processing stopped; legacy RTSW plot and DSCOVR tracking removed. | Current operational solar-wind arrangement and DSCOVR real-time stop. |
| NOAA SWPC, “Solar Wind” — https://www.swpc.noaa.gov/products/real-time-solar-wind | Data available for SOLAR-1 (starting 2026), IMAP I-ALiRT (starting 2026), DSCOVR (starting 7/27/2016), ACE (starting 2/16/1998); primary via active tag; occasional interruptions; new display lacks legacy quality flags for suspect/error data. | Distinguish current primary, backup, historical/archived data, quality caveats. |
| NOAA SWPC, “ACE Real-Time Solar Wind” — https://www.swpc.noaa.gov/products/ace-real-time-solar-wind | ACE at L1 ~1,500,000 km forward of Earth; up to ~1 h warning; real-time since 1998. | ACE backup/current role and L1 lead-time context. |
| NOAA SWPC, “GOES Proton Flux” — https://www.swpc.noaa.gov/products/goes-proton-flux | GOES 5-min averaged integral proton fluxes (≥10/≥50/≥100/≥500 MeV plotted; more thresholds in JSON); S-scale thresholds; protons access polar D region. | Direct GOES measurement vs derived alerts/model impact. |
| ITU-R P.2170-0 (09/2025), in force — https://www.itu.int/rec/R-REC-P.2170/en | General scope: on/near lunar surface 1 MHz–37 GHz; Part A/B ILM 20 MHz–37 GHz with antenna/geometry/polarization assumptions/limits; Part C regolith/rock 1–37 GHz; Part D free-space/atmospheric losses, unobstructed/no-reflection; not EME. | Method-specific applicability limits. |
| ITU-R P.310-11 (09/2025), in force — https://www.itu.int/rec/R-REC-P.310/en | Definitions for free-space/LOS/radio horizon, sub/super-refraction, tropospheric radio-duct/ground-based (surface)/elevated duct, ducting, trans-horizon, tropospheric-scatter, hydrometeors, precipitation-scatter, multipath, scintillation, polarization/site/beam terms. | Consistent terminology. |
| ITU-R P.341-7 (08/2019); P.373-9 (09/2013); P.1239-4 (08/2023); P.1240-2 (07/2015); P.531-16 (09/2025) | Transmission/basic/system loss definitions; basic/operational MUF; foF2/M(3000)F2; MUF/ray-path methods; ionospheric Faraday/TEC/scintillation/refraction definitions. | Metric and observation taxonomy. |
| Frissell et al. (2023), DOI 10.3389/fspas.2023.1184171; P.843-1 (08/1997) | Amateur networks WSPR/RBN/PSKReporter and citizen-science context; meteor-burst method/underdense/overdense trail physics. | Category 5 operational reports and meteor classification. |
| WMO-No. 8 (2024 edition); WMO International Cloud Atlas (2017 edition) | Meteorological observations, fog/cloud/hydrometeor definitions; lightning detection guidance. | Media/environment and observation provenance. |