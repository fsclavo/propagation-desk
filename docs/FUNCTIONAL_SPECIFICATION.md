# Propagation Desk — Functional Specification (MVP-A HF Skywave Path Workbench)

> **Status:** Final accepted v0.1 — accepted by the Product Owner on 2026-12-29 (“aceptada”); `PD-DEV-003` `ACCEPTED`; acceptance metadata update 2026-12-29 only. Functional behavior specification only: no implementation, code, technology stack, library, framework, platform, architecture, API/protocol/schema, persistence or provider is selected. No provider is declared supported/integrated; no scientific validation is claimed. Acceptance is administrative and does not authorize implementation, architecture, stack, provider or planned downstream documents.
> **Document scope:** Detailed capability behavior for the bounded **MVP-A — HF Skywave Path Workbench** initial slice: user flows, views, semantic/evidence states, empty/error/partial/degraded behavior, validation rules, accessibility, education and export/report behavior, and acceptance criteria. Does not select MVP scope changes, architecture, stack, providers, formats or validation claims; open decisions remain visible.  
> **Authority relationship:** [`docs/README.md`](README.md) is the documentation index and existence source of truth; [`docs/PRODUCT_BRIEF.md`](PRODUCT_BRIEF.md) owns product vision, scope, capabilities, principles, non-goals, NFRs, MVP selection criteria and open decisions/research; [`docs/PROPAGATION_CATALOG.md`](PROPAGATION_CATALOG.md) owns taxonomy/IDs/linked entities/status vocabularies/source-role/scientific governance; [`docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`](SCIENTIFIC_EVIDENCE_FRAMEWORK.md) v0.2 owns evidence/validation governance; [`docs/PROVIDER_INTEGRATION.md`](PROVIDER_INTEGRATION.md) v0.1 owns provider contract/product-level integration expectations; this document owns detailed functional behavior within those authorities and does not redefine them.  
> **Date:** 2026-12-29 (v0.1)  
> **Basis:** Product Brief §2–§4, §6–§10, §11–§15 (including revised §12.3 and OD1 decision); accepted `PD-DISC-003` report and `docs/drafts/PD-DISC-003_MVP_DECISION_RECORD.md` (MVP-A, `GO WITH CONDITIONS`, 2026-12-29); accepted `PD-DEV-001` readiness assessment; accepted Catalog v1.0 and Families 01–07; Scientific Evidence Framework v0.2; Provider Integration Strategy v0.1; `PD-DISC-001` evidence-limited findings (0 participants; A2/A3/OD2/R6/R10 open); `docs/TECHNICAL_DISCOVERY.md`; `docs/PROJECT_BACKLOG.md`; `AGENTS.md`.  
> **Verification and limits:** Document/requirements synthesis and author QA only; no user participants, provider access/API tests, legal/licensing review, benchmarks/prototypes, implementation code or validation results. No provider is named/selected/supported; single-source capability is allowed under revised §12.3 with explicit disclosure. Open decisions (`OD2`, `OD4`–`OD14`, A2/A3, `R3`/`R5`/`R7`/`R8`/`R9`/`R10`) and conditions from the MVP decision record remain as stated; this draft does not silently resolve them. No planned Architecture/ADRs/Roadmap/Development Backlog is created.

## 1. Scope, users and MVP-A slice boundary

### 1.1 Proposed MVP-A vertical slice (for Product Owner approval)

This draft proposes a bounded first vertical slice consistent with the recorded MVP-A direction (`fixed terrestrial endpoints`, HF bands, ionospheric skywave modes, space-weather context, prediction, observations/comparison where feasible, minimal transparent detection and contextual education). **The precise slice and exclusions remain subject to Product Owner approval; open decisions are not resolved by this draft.**

| Product Brief capability | Treatment in this MVP-A draft | Boundary / open dependency |
| --- | --- | --- |
| **F1 Path and scenario builder** | Included limited: create/open one fixed terrestrial HF path scenario; edit endpoints and time window; no multi-segment/moving-object/volume/astronomical scenarios in MVP-A | Complex-path support remains product scope but later; `MVP-A` is not a domain limit |
| **F2 Location and geometry workspace** | Included: endpoints from coordinates or grid locator, great-circle short/long path, bearing/distance, day/night/greyline geometry; path summary | Input/resolution details/accuracy limits open; numeric bounds not fabricated |
| **F3 Time and scenario controls** | Included: choose an analysis time or bounded time window within available source scope; UTC canonical/local display; distinguish issue/valid/observed/retrieved times | Historical/future range depends on source/model capability; no invented horizon |
| **F4 Catalog explorer** | Included limited: contextual lookup of relevant HF skywave concepts, definitions, applicability and limitations from Catalog/Family references | Full catalog explorer/browsing across all dimensions deferred; no Catalog edits |
| **F5 Band and concept explorer** | Included limited: view HF band/path concept context relevant to the active scenario | Full all-domain/band explorer deferred; band-plan content validation open |
| **F6 Prediction workspace** | Included: configure/select one available HF prediction method/source and run/inspect a prediction for the scenario; display provenance, scope, assumptions, version, uncertainty or “not supplied”, limitations and experimental/single-source label | Method/source selection (`OD5`/G3), terms review and provider configuration remain open; multiple providers not required |
| **F7 Observation monitor** | Conditional/minimal: if a permitted observation source is configured, show observations relevant to path/band/time with source, observation/retrieval time, location/scope, quality/freshness, bias/caveats; if none/unavailable, show explicit unavailable/empty state | Observation source/terms not verified; empty/unavailable must never mean “no propagation”; full live/history monitor deferred |
| **F8 Detection and event workspace** | Conditional minimal: if `OD4` approves minimal derived detection, show documented-rule derived condition notices with method/version, supporting evidence, time/space scope, confidence/uncertainty or “not supplied”, false-positive caveat and automatic/user-confirmed status; otherwise clearly unavailable | Exact detection scope is `OD4` open; no receiver-level SDR detection, no watchlists/alerts in MVP-A |
| **F9 Comparison and assessment** | Included only when prediction and compatible observation/detection evidence exist; show outcomes agreement / disagreement / insufficient evidence / not comparable with matching rules, eligibility, sparsity/bias and limitations; no averaging away disagreement or global score | Observation availability and OD4 condition; no fabricated comparisons |
| **F10 Contextual education** | Included: contextual explanation panel for concepts, values, assumptions, limits and evidence classes; layered depth (plain language → accessible science → detail); references/review metadata; text/data alternatives | Reuses accepted Catalog/Family education seeds; no new unreviewed scientific claims; full structured courses not included |
| **F11 Structured learning** | Excluded from MVP-A slice (deferred) | Outside current vertical slice; education still woven through F10 |
| **F12 Visualization and mapping** | Included limited: path map with endpoints/great-circle/day-night/greyline, path summary, prediction time/band display and observation/detection markers where present; accessible tables/text alternatives | Advanced maps/layers/3-D/complex-path visuals deferred; no invented coordinates/precision |
| **F13 Station, site and reception context** | Included optional: local station/site profile (location, elevation, bands, antenna/mode/bandwidth/power/noise assumptions as fields) with assumptions visible in results/reports | All fields optional except scenario-required location; profile storage/lifecycle and platform details open; no remote station service |
| **F14 Planning, watchlists and alerts** | Excluded from MVP-A slice (deferred) | No background monitoring/alerts; not part of bounded slice |
| **F15 Provider and data-source center** | Included minimal: view configured source identity/attribution/terms notice, enable/disable, availability/freshness/health and local diagnostics for MVP-A sources; no public provider marketplace/authoring | No provider selected; credentials optional/open; terms/caching rules await due diligence |
| **F16 Projects, snapshots, journal and replay** | Included limited: save/reopen local analysis/snapshot with inputs, geometry, time window, method/provider versions, retrieval times, transformations and limitations; replay saved snapshot without rewriting historical data | No account/cloud/sharing; retention/expiry policy open (`OD12`); exact storage/format implementation not specified |
| **F17 Reports, export and interoperability** | Included local export/report content with provenance, units/time/coordinates, evidence class, assumptions and limitations; privacy controls; exact file formats open | No network sharing; format decisions open; external content licensing/attribution must travel |
| **F18 Search, help and diagnostics** | Included minimal: search/help for available concepts/views plus local plain-language diagnostics for source/data failures/cache age | No global search engine/architecture prescribed; diagnostics must not leak secrets |
| **F19 Provider/content authoring support** | Excluded from MVP-A slice (deferred) | Internal provider capability behavior remains guided by Provider Integration Strategy; public authoring out of scope |

### 1.2 Target users and workflows (proposed; `OD2`/`R6`/`R10` unvalidated)

- **Proposed primary users for this slice:** HF operators (e.g., DX/contesters, portable/field operators, learners) with fixed station/path planning or learning needs. These are Product Brief §2.1 hypotheses, not validated personas; `PD-DISC-001` has 0 participants and Product Owner records no practical participant channel.
- **Proposed core workflows:**
  1. **WF-01 — Plan an HF path/time:** enter two fixed endpoints, choose time/time window and HF band(s), view path geometry and day/night/greyline context.
  2. **WF-02 — Run and inspect a prediction:** choose an available HF method/source, run prediction, inspect values with source/model/version, scope, inputs/assumptions, uncertainty or “not supplied”, limitations and experimental/single-source status.
  3. **WF-03 — Inspect observations/comparison where available:** view relevant observations if configured; compare prediction vs observation only when both are eligible; understand agreements/disagreements/insufficient evidence/not comparable.
  4. **WF-04 — Inspect minimal derived notice (conditional):** if `OD4`/source allows, view a documented derived condition notice with supporting evidence and caveats.
  5. **WF-05 — Understand/learn:** open contextual explanation/glossary/references for concepts, values, assumptions and limitations at chosen depth.
  6. **WF-06 — Save/export/reopen:** save reproducible snapshot locally; reopen and inspect identical inputs/provenance; export local report/data with limitations and privacy controls.
- **Assumptions recorded:** A2 (local-first/offline) and A3 (provenance/comparison preferred over opaque score) remain unvalidated; this draft specifies transparent provenance/degraded behavior but does not claim user validation. User feedback during MVP is desired; no fabricated substitute evidence.

## 2. Cross-cutting semantic, provenance and display rules

These rules apply to every view, value, visual, report and saved snapshot.

1. **Evidence classes remain distinct.** Prediction, observation, detection, comparison/assessment and explanation are always visibly labeled by class (more than color alone), never silently converted or merged. Catalog inclusion, provider integration, implementation maturity, runtime freshness and scientific validation remain separate/non-inferring (Catalog §9/SEF).
2. **Provenance at point of use.** Every prediction shows method/model/provider identity and version (when provided), scope (band/region/path/time), issue/valid time, inputs/assumptions, uncertainty or “not supplied”, and limitations. Every observation shows source, observation time, retrieval time, location/scope, quality/freshness and known bias/caveats. Every value/visual/report carries units, coordinates/time basis and source/status.
3. **Single-source and experimental honesty.** When a prediction depends on a single available source/model, show a clear notice: single-source basis, no independent corroboration where applicable, method/model/provider used, data date/time when available, scope and known limitations. Unvalidated methods/results are labeled experimental estimates; no guarantees; no invented confidence percentages/accuracy metrics. Multiple sources do not automatically mean higher confidence; disagreement is shown, not averaged away.
4. **Missing/unavailable is not zero or “good”.** Empty, unavailable, stale, partial, failed, not assessed, not supplied, unsupported and not comparable states are distinct explicit text labels, never zero/“none”/“good”. “No observation available” never means no propagation. Missing educational content is shown as not available/not reviewed.
5. **No silent fallback/source mixing.** If the selected source is unavailable/fails/times out/malformed/offline, show its state and continue with clearly separate available content only if user explicitly selects/acknowledges another source; never silently substitute or mix providers or average disagreements. Cached/offline data is dated and marked cached/offline (`RUNTIME-*`/product display descriptions per Provider Strategy), never shown as live.
6. **Time and units.** UTC is canonical; local display/time-zone conversion is explicit; issue/valid/observed/retrieved times are distinct when present. Canonical SI units with explicit units everywhere and conversion at presentation boundary; frequency/band labels explicit; no unitless numeric display.
7. **No fabricated data/citations.** Values, timestamps, coverage, uncertainty, references, review metadata and limitations are what sources/documentation supply or explicitly “not supplied/unknown/not assessed”; no invented values, provider claims, validation badges or numbers.
8. **Reproducibility.** Saved analyses/snapshots preserve inputs, geometry, time window, provider/model/method versions, data retrieval times, transformations and limitations; historical predictions/results are immutable and never rewritten by later data (a new run is a new snapshot).
9. **Provider-independent behavior.** Product-level expectations from accepted Provider Integration Strategy apply: capability/scope declaration, explicit unsupported requests, fake cap handling, independence, attribution/terms visibility and degraded states; no provider is selected/supported by this spec.
10. **Privacy/security.** Minimize location/callsign exposure; optional callsign/location fields are user-controlled and redaction applies to exports/snapshots; credentials/secrets never shown in logs/exports/diagnostics; external data treated as untrusted; no silent executable download; no mandatory cloud/accounts/telemetry.

## 3. Views and functional behavior

The following are functional view responsibilities, not screen layouts or architecture. Exact navigation, visual design, platform and technology remain open (`OD9`).

| View | Purpose and required content | Key states (see §5) | Traceability |
| --- | --- | --- | --- |
| **V-01 Workspace / Home** | Start/open a local HF analysis, view recent local analyses/empty state, access help/education and diagnostics; show local-only/privacy notice | Empty, recent list, unavailable/corrupt saved item | F1, F16, F18 |
| **V-02 Path & Time Setup** | Enter/edit two endpoints (coordinates or grid locator), station/location label (optional), time/time window, HF band(s), optional station/site assumptions; show computed great-circle distance/bearings/short-long path and day/night/greyline context; validate inputs | Invalid/empty/unsupported band/time/path, partial endpoint, loading geometry | F1, F2, F3, F13 |
| **V-03 Prediction Results** | Show selected method/source identity/version/scope/assumptions, run/progress/cancel, prediction values/summary by band/time, uncertainty or “not supplied”, limitations, experimental/single-source disclosure; no-results/unsupported/out-of-scope state | Not configured, running/progress, success/partial, stale/cached, timeout/rate-limit/malformed/unavailable, unsupported request, no applicable result | F6, F15, §2 |
| **V-04 Observations** | If configured, show relevant observations with source/observation+retrieval time/scope/quality/freshness/bias/caveat; filters by time/band/source; empty/unavailable/partial states | No source configured, none in window (explicit no observation available), loading, partial/stale/offline, failed | F7, §2 |
| **V-05 Comparison** | When eligible prediction and observation/detection evidence exist, show matching rules, eligibility, sparsity/bias, outcome (agreement/disagreement/insufficient evidence/not comparable), limitations and links to evidence | No comparable evidence, not eligible/not comparable, partial, insufficient evidence, disagreement; never global score | F9, §2 |
| **V-06 Detection Notices (conditional)** | If `OD4` approves minimal detection, list derived condition notices with method/version, evidence, time/space scope, confidence/uncertainty or “not supplied”, false-positive caveat, automatic/user-confirmed status; if not approved/available, explicit unavailable | Disabled by scope, no evidence, source unavailable, partial, user-confirmed/auto; no alerts/watchlists | F8, `OD4` |
| **V-07 Explanation / Education** | Contextual side/panel for selected concept/value/visual: “What does this mean?”, “Why might this be happening?”, “What are the assumptions?”, “What would change it?”, “What does data not tell me?”; layered depth; citations/review metadata; text/data alternatives | Not available/not reviewed, loading, expanded depth, missing citation flagged | F10, §2, §7 |
| **V-08 Station / Site Profile** | Optional local profile: station label/location/elevation, bands/antenna/mode/bandwidth/power/noise assumptions; visible in relevant results/reports; privacy controls/redaction | Empty/optional, invalid values, privacy-redacted export | F13, §2, §8 |
| **V-09 Save / Export** | Save snapshot/reopen; export local report/data with provenance/limitations/units/time/evidence classes; privacy/redaction options; state what is included/excluded | Unsaved changes, save/export success/failure, missing/unavailable data, redaction confirmation | F16, F17, §2, §7 |
| **V-10 Provider / Diagnostics / Settings** | View configured source identity/attribution/terms notice, enable/disable, health/freshness/cache state, local plain-language diagnostics; no provider marketplace/authoring; no secrets in output | None configured, disabled, available/cached/stale/failed/unavailable, partial/malformed, diagnostics available | F15, F18, §2, §6 |

### 3.1 Flow WF-01 — Define HF path and time

- **Preconditions:** local workspace available; no account required.
- **Main flow:** open/create analysis → enter endpoint A and B (coordinates or grid locator; allow other location identifier forms only if later decided) → validate identifiers/coordinates → select analysis time or window → select HF band(s) (from available/product list; regional band-plan content subject to verification) → optionally enter station/site profile → display computed geometry, short/long path, bearings/distance, day/night/greyline context and any calculation assumptions → user can edit before prediction.
- **Validation/edge behavior:** required fields missing → field-level accessible error + disabled prediction action with reason; invalid coordinate/grid locator/order/time/unsupported band → explicit validation message; identical or ambiguous endpoints (e.g., same location/antipodal cases) → allow only if geometry remains meaningful and explain limitation or require different endpoints; no geographic/route precision invented; coordinate datum/grid conventions stated in assumptions.
- **Acceptance:** user can create, edit and reopen a valid fixed-endpoint HF scenario; geometry values display with units/time/coordinate basis and are stable on reopen.

### 3.2 Flow WF-02 — Run and inspect prediction

- **Preconditions:** valid scenario; at least one configured/enabled HF method/source supporting requested scope; otherwise explicit unavailable/not configured state with guidance (no silent source).
- **Main flow:** choose available method/source (single or one of multiple if configured) → show capability declaration/scope, terms/attribution notice, expected inputs/assumptions and limitations → run with visible progress/cancel for long operations → display results with class label **Prediction**, method/provider/version, issue/valid/observed/retrieved times when available, scope/band/time, inputs/assumptions, uncertainty or “not supplied”, limitations, experimental/single-source notice if applicable → link to contextual explanation for values/concepts → allow save/export.
- **Edge/error:** unsupported request (band/time/path outside declared scope) → explicit “unsupported by this source/model” message; provider unavailable/timeout/rate limit/malformed/partial → show state and what remains available; never silently retry with another source; no partial result presented as complete; if cached/offline data used, show age/source and dated cached state; missing uncertainty shown “not supplied” not omitted or guessed.
- **Acceptance:** successful prediction shows all required provenance/limitations/evidence-class/experimental disclosures; unsupported/unavailable/partial cases surface explicit non-misleading states; no automatic fallback/mixing.

### 3.3 Flow WF-03 — Observations

- **Preconditions:** an observation source is configured/enabled and supports the requested scope; otherwise view shows explicit not configured/unavailable state.
- **Main flow:** view/filter observations relevant to current path/band/time window → each record shows **Observation**, source, observation time, retrieval time, location/scope, quality/freshness, known bias/caveats → link to explanation/detailed metadata → optionally select eligible observation(s) for comparison view → save/export.
- **Edge:** no source/empty window/unavailable/partial/stale/failed/malformed → explicit label; empty window text clarifies “no observation available in this source/window” not “no propagation”; observation records are not converted to predictions/detections silently.
- **Acceptance:** observation view renders all required metadata/class labels; no fabricated observations; clear empty/unavailable distinction.

### 3.4 Flow WF-04 — Minimal transparent detection (conditional on OD4)

- **Status:** **conditional/Open (`OD4`)**; the exact meaning/scope of “detection” is unresolved. This draft proposes only a minimal, documented, transparent derived-condition notice if the Product Owner approves it; if not, the view is absent/unavailable and not represented as silence meaning no event.
- **Behavior if included:** derived notice is labeled **Detection** and includes method/rule + version, supporting evidence (linked/visible), time/space scope, confidence/uncertainty or “not supplied”, false-positive caveats, automatic/user-confirmed status; does not claim receiver-level signal detection/SDR; no unverified confidence numbers; users can inspect supporting evidence/explanation and mark user-confirmed or dismiss/annotate as applicable; no automatic alerts/watchlists in MVP-A.
- **Edge:** insufficient evidence → “insufficient evidence”, no notice; rule/source unavailable → unavailable; disagreement with observation → shown, not hidden.
- **Acceptance (if OD4 approves inclusion):** every notice shows method/version/evidence/scope/uncertainty-or-not-supplied/false-positive/status; no detection overclaims; else explicit disabled/unavailable scope.

### 3.5 Flow WF-05 — Compare prediction and observation/detection

- **Preconditions:** one prediction result and compatible observation/detection evidence for matching path/segment/band/time; matching rules/eligibility documented visibly.
- **Main flow:** select evidence to compare → display aligned comparison with matching criteria/eligibility → classify outcome as **agreement / disagreement / insufficient evidence / not comparable** (with reason) → show sparsity/bias/coverage caveats and source identities → link to evidence/detail/explanation → save/export comparison.
- **Rules:** never average away provider disagreement or turn comparison into opaque score; no comparison if timestamps/scope/matching rules incompatible; “insufficient evidence” distinct from “not comparable” and from disagreement; comparison labels derived assessment, not validation; do not show success/quality badge without scoped validation claim.
- **Acceptance:** all four outcome states reachable and correctly labeled; no comparison fabricated when evidence absent; matching rules/limitations visible.

### 3.6 Flow WF-06 — Learn/explain

- **Behavior:** from concept labels, prediction values, observation metadata, comparison outcomes or visuals, open contextual explanation with at least three progressive depths where content exists (at-a-glance plain language → accessible scientific explanation → technical detail/references), display assumptions, “what would change it”, “what data does not tell me”, references/review metadata/version, distinguish simplified teaching model from live prediction, provide text/data alternative for visuals, show not-reviewed/unavailable when content absent.
- **Content source:** accepted Catalog/Family education seeds and reviewed additions; no unreviewed claims; external content requires review/licence/attribution; content governance pending `OD13`.
- **Acceptance:** explanation accessible from every key value/result class; layered depth and references/review metadata shown; missing content marked; teaching vs live clearly separated.

### 3.7 Flow WF-07 — Save, reopen, export and replay

- **Save snapshot:** captures analysis metadata, endpoints/geometry, station/site assumptions (with privacy flags), time window, selected band(s), method/source/version, raw/processed inputs or references, retrieval times, transformations, computed results/observation records as applicable, evidence classes, uncertainty/limitations and source attribution. Does not overwrite historical saved snapshot when sources/models update; new run creates new version/snapshot.
- **Reopen/replay:** displays saved snapshot state with original values and provenance; if underlying sources changed/unavailable, shows saved snapshot as historical record and any new/live source state separately; no rewrite of historical results.
- **Export/report:** local user-triggered export (format open) includes report/summary + underlying values/tables where applicable, date/time (UTC + local display if chosen), coordinates/units, evidence-class labels, source/model/provider versions, retrieval/issue/valid/observed times, assumptions, uncertainty or not supplied, limitations, single-source/experimental notices, attribution/licence notices, privacy redaction confirmation. Exports must preserve separation and must not include credentials or unredacted location/callsign unless user explicitly opts in.
- **Failure/edge:** insufficient disk/unsupported format/permission error → accessible error with no partial misrepresentation; corrupt/incompatible saved analysis → clear error, no silent data loss; export without available metadata → mark missing/unavailable rather than invent.
- **Acceptance:** saved/reopened snapshot is reproducible and unchanged; export includes required provenance/limitations/evidence class/privacy controls; no historical rewrite.

### 3.8 Flow WF-08 — Provider/context status and diagnostics

- **Behavior:** show configured method/source identity/attribution/terms summary/coverage declaration relevant to requested scope; allow user enable/disable per source; show availability/freshness/cache/offline/partial/failed status and user-readable local diagnostics without secrets; if no source configured, explain absence and how user may configure one (no provider endorsement); cached/offline data dated; no silent fallback or automatic new provider addition.
- **Context/environment data:** display space-weather/context source, time, freshness, scope and limitations when available; if unavailable show missing/unavailable; context is not prediction/validation by itself.
- **Acceptance:** provider status separate from evidence/validation; no provider claimed supported; attribution/terms/status visible; diagnostics safe/non-secret.

## 4. Input validation rules

| Input / field | Required / optional | Validation and display rule | Open / dependency |
| --- | --- | --- | --- |
| Endpoint A/B coordinates or grid locator | Required | Must parse to a defined location; invalid/ambiguous/out-of-range values rejected with accessible field error; display parsed coordinates and locator; preserve exact user input | Accepted locator formats/precision/datum conventions to be decided; no invented bounds |
| Station label/callsign | Optional | Free text; privacy notice; excluded/redacted from export unless user opts in | Callsign/locale rules open; privacy R7/OD12 |
| Analysis time/time window | Required | Valid date/time parse; UTC canonical, local display; start ≤ end; clear valid/issue/observed/retrieved distinction; unsupported/past/future beyond source scope explicitly flagged not guessed | Available time horizon depends on source/model; `OD5`/R5 |
| HF band(s)/frequency selection | Required for prediction | Selectable from product band list/context; unsupported band/range by selected source → explicit unsupported message; no invented band plan | IARU band-plan verification/licensing open; numeric limits not fabricated |
| Station/site assumptions (elevation, antenna, mode/bandwidth, power, noise) | Optional | If provided, numeric fields validate non-empty/units/plausible range per documented field; preserve units/assumptions; display as assumptions, not measured truth | Field set/units/bounds proposed; no invented values; `OD2`/`R5` |
| Prediction source/method selection | Required to run | Only configured/enabled sources listed with declared capability/scope/terms; unsupported request explicit; no provider preselected/silently substituted | Method/source selection `OD5`; provider terms/caching review |
| Observation source selection/filter | Optional | Only configured sources; filter by time/band/source; empty ≠ no propagation | Source availability/terms |
| Export privacy options | Explicit on export | Default local redaction of location/callsign/credentials; user must confirm inclusion; no secrets ever | `OD10`/`OD12`/R7 |

General validation: all validation errors plain-language, accessible (text + field association), non-blocking to viewing existing content; never replace invalid/missing input with fabricated default values; unsupported scope states explicit.

## 5. States, empty states, errors and degraded behavior

| State ID | State | Required display/behavior |
| --- | --- | --- |
| **ST-01** | Empty/no analysis | Clear welcome/local privacy note; action to create/open analysis; no fabricated sample results presented as live |
| **ST-02** | Invalid/missing input | Field-level errors + summary; disable invalid actions with reason; preserve entered valid data |
| **ST-03** | Loading/computing | Visible progress/indeterminate where appropriate, non-blocking/cancel where feasible; no frozen UI; show what is being fetched/computed |
| **ST-04** | Success with complete data | Results displayed with evidence class/provenance/limitations/units/time; single-source/experimental notice where applicable |
| **ST-05** | Partial result | Explicit “partial” banner/section; state which parts unavailable/unsupported; do not imply complete coverage; keep available evidence distinct |
| **ST-06** | Unavailable provider/source | Explicit source unavailable state + reason if known; no silent fallback/mixing; user sees what can still be viewed |
| **ST-07** | Timeout/rate limit/malformed response | Explicit failure state with retry guidance where appropriate; preserve last valid content clearly dated; no guessing/fabrication; plain-language diagnostics |
| **ST-08** | Offline/cached/stale data | Show cached/offline label, data age/retrieved time, source/version; never present as live; allow viewing preserved data with limitations |
| **ST-09** | Unsupported request | Explicit “unsupported by selected source/model” with scope/limitation reason; no alternative source silently chosen |
| **ST-10** | No observation available | Distinct labels: no source configured / source unavailable / no records in selected window / filtered out; text clarifies not evidence of no propagation |
| **ST-11** | Insufficient evidence / not comparable / disagreement | Comparison-specific explicit outcome and explanation; no score/confidence invented; sparsity/bias shown |
| **ST-12** | Detection unavailable/disabled | Explicit unavailable/not in current scope; no implication no event; no receiver-level claim |
| **ST-13** | Missing uncertainty/limitations/citation/metadata | Show “not supplied”/“not assessed”/“not available/not reviewed” as appropriate; never omit silently or fabricate |
| **ST-14** | Save/export failure or corrupt saved item | Accessible error, reason, retry/recovery guidance; no silent data loss or overwrite; corrupt snapshot marked and original retained if recoverable |
| **ST-15** | Accessibility alternative | Every value/visual/state has text/data/table/screen-reader description; no color-only meaning; keyboard reachable; scales without clipping |

## 6. Provider/source and data interaction behavior

- No provider is named or selected by this document. The behavior below applies to any configured prediction, observation, environmental/space-weather, station or content source under accepted Provider Integration Strategy.
- **Capability/scope check:** before running, display declared scope/capability relevant to request; unsupported requests explicit; declarations are not verified validation or endorsement.
- **Independence/no fallback:** enable/disable sources individually; failure of one never silently invokes another; cached data from a prior run is shown as cached/dated, not live; provider disagreement preserved.
- **Attribution/terms:** show source identity, attribution/licence/terms notice at point of use and in exports; respect caching/offline/redistribution restrictions (terms due diligence pending); do not bundle/redistribute data without permission.
- **Provenance:** preserve identity/version/time/scope/quality/limitations; no provider/model result is converted silently across evidence classes or treated as scientific validation.
- **Credentials/security:** only if a future source requires credentials, store/use without exposing in logs/exports/snapshots; no mandatory accounts for local use; no silent downloads/execution.
- **Diagnostics:** plain-language local status/failure/cache/age info, secret-free; distinguish configuration vs source vs request errors.

## 7. Education, accessibility, privacy and export requirements

### 7.1 Education

- Every concept/value/visual/result class should expose contextual explanation when reviewed content exists, linked to stable Catalog concept IDs where applicable.
- Layered depth: at-a-glance plain language; accessible scientific explanation; deeper technical detail/references; show assumptions/limitations and “what data does not tell me”; distinguish simplified teaching models from live predictions.
- Citations/review metadata: author/reviewer/review date/version where available; missing content/citation/review flagged, never fabricated.
- Accessibility alternatives: text, captions, data tables and non-visual descriptions for charts/maps; explanation keyboard/screen-reader accessible.
- Content governance/OD13 open; MVP uses accepted family education seeds and reviewed additions; no unreviewed external content or invented science.

### 7.2 Accessibility and internationalization

- Keyboard operation for all interactive functions; visible focus; screen-reader names/roles/states and alternatives for visuals; scalable fonts; high contrast/light-dark support where applicable; color-independent encoding plus text/pattern/shape labels; text/data alternatives for maps/charts/timeseries; no information by color alone.
- Localization-ready strings and locale-aware dates/numbers/units/band names; UTC canonical, local display; initial languages/platform/locale standards open (`OD9`). Numeric time/date/unit tests needed; target standard/acceptance criteria subject to OD9 confirmation.
- Every view states what it shows, time/units/coordinates, source/status and limitations; progressive disclosure prevents overload.

### 7.3 Privacy, security and data lifecycle

- Location/callsign exposure minimized by default; optional station identity and location fields clearly explained; user controls redaction before share/export; no hidden telemetry/mandatory cloud accounts.
- Credentials/secrets (if any future provider) never included in exports/snapshots/logs/diagnostics; untrusted external content handled safely; no silent executable download.
- Saved analyses local by default; retention/deletion/expiry and backup policy open (`OD12`); user can delete saved items; deletion/retention behavior must be explicit when implemented.
- External content/data attribution/licence obligations travel with values/exports where required; privacy/legal review (`R7`) remains open.

### 7.4 Reports and exports

Required export/report content (formats/tech open, not chosen here):
- Report/snapshot identity, creation date/time (UTC), application version placeholders (to be defined later);
- Scenario: endpoints/locations (redaction applied unless opted in), geometry/bearings/distances, station/site assumptions (with user permission), band(s), analysis time/window, time basis/coordinates/units;
- For every included result: evidence class, source/method/model/provider identity/version when supplied, issue/valid/observed/retrieved times, scope, assumptions, uncertainty or “not supplied”, limitations, single-source/experimental/validation notices;
- Observations: source, observation/retrieval time, location/scope, quality/freshness, bias/caveats;
- Detection (if included): method/version, evidence, scope, confidence/uncertainty or not supplied, false-positive caveat, automatic/user-confirmed;
- Comparison: matching rules, eligibility, sparsity/bias, outcome category and limitations;
- Explanation excerpts: references/review metadata and distinction from live prediction;
- Attribution/licence/terms notices for embedded data/content;
- Explicit list of missing/unavailable/omitted items and privacy redactions.
Export must preserve the snapshot without silently rewriting historical values; formats/exports interoperability exact formats open (`F17`/Product Brief §13).

## 8. Acceptance criteria for the MVP-A slice (proposed; approval pending)

| AC ID | Acceptance criterion (functional, testable behavior; no implementation/stack specified) | Capability/requirement |
| --- | --- | --- |
| **AC-01** | User can create/edit/open a fixed-endpoint HF path scenario with valid endpoints, time window and band(s); geometry/bearings/distance/time basis/units displayed; invalid inputs rejected with accessible errors and no fabricated substitutions | F1–F3, WF-01, §4 |
| **AC-02** | With a configured HF prediction source, user can run/cancel/inspect a prediction showing **Prediction** class, method/provider/version, scope, inputs/assumptions, times, uncertainty or “not supplied”, limitations and single-source/experimental notice when applicable | F6, WF-02, §2 |
| **AC-03** | Unsupported request, provider unavailable, timeout/rate-limit/malformed, partial, offline/cached and stale states are explicit; no silent fallback/source mixing; cached data never shown as live | F6, F7, F15, ST-03/05–09 |
| **AC-04** | If an observation source is configured, observations show required source/time/scope/quality/freshness/bias/caveats; no-source/none-in-window/unavailable/partial states are distinct and empty is not presented as no propagation | F7, WF-03, ST-10 |
| **AC-05** | If `OD4` approves minimal detection, every derived notice shows method/version/evidence/time-space scope/confidence-or-not-supplied/false-positive caveat/automatic-or-user-confirmed status; otherwise detection is explicitly unavailable/out of scope | F8, WF-04, ST-12 |
| **AC-06** | Comparison occurs only with eligible matched evidence; outcomes agreement/disagreement/insufficient evidence/not comparable are visually distinct and explained; matching rules/eligibility/sparsity/bias/limitations visible; no averaging-away/global score | F9, WF-05, ST-11 |
| **AC-07** | Contextual explanation is reachable from key values/views with layered depth, assumptions, limitations, references/review metadata and teaching-vs-live distinction; missing content is flagged, not fabricated; accessible alternatives exist for visuals | F10, WF-06, §7.1/§7.2 |
| **AC-08** | Optional station/site profile fields display assumptions visibly and validate input; privacy redaction/consent behavior works; no credentials/secrets appear in UI/logs/exports/diagnostics | F13, §4, §7.3 |
| **AC-09** | Save/reopen produces a reproducible snapshot preserving inputs/geometry/time/method/version/retrieval times/transformations/limitations; historical snapshot is never rewritten; export/report includes required provenance/limitations/units/evidence classes/attribution/redaction | F16/F17, WF-07, §7.4 |
| **AC-10** | Provider/context view shows configured source identity/attribution/terms notice, capability/scope, enable/disable, availability/freshness/cache/offline/partial/failed states and secret-free diagnostics; no provider declared supported/validated | F15/F18, WF-08, §6 |
| **AC-11** | Keyboard navigation, screen-reader alternatives/names/roles/states, scalable text, high contrast/color-independent encoding and text/data alternatives for maps/charts are verified across all MVP-A views/states | §7.2, ST-15 |
| **AC-12** | No view/result/export silently converts evidence classes, invents confidence/accuracy/metrics, hides unknown/not supplied/not assessed, or presents unvalidated results as validated; unsupported/unavailable/missing states remain visible | §2, §5, all flows |
| **AC-13** | End-to-end MVP-A flow (path → prediction → optional observation/comparison → explanation → snapshot/export) works using at least one credible documented HF method/source under recorded conditions; no features outside proposed slice are required | WF-01–WF-08, §1.1 |

**Acceptance note:** criteria are proposed for the bounded slice and require Product Owner approval; `OD2`/`OD4`/`OD5`–`OD14` and `R3`/`R5`/`R7`/`R8`/`R9` dependencies must be resolved or explicitly accepted before implementation acceptance; no numeric performance/coverage/accuracy target is invented here.

## 9. Explicit exclusions, assumptions and open decisions

### 9.1 Out of scope for this MVP-A slice (proposed)

- Multi-segment/complex paths, moving objects, volumes, astronomical bodies, non-HF mechanisms/phenomena (product scope remains full-domain; these are later slices).
- Structured courses/lessons/case-study replay library (F11), watchlists/alerts/planning notifications (F14), public provider/content authoring (F19), collaboration/cloud/accounts/network sharing.
- Antenna design/simulation/building; rig/SDR control; general logging/contest suite; certified operational forecasting; mandatory sync/telemetry.
- Implementation/architecture: no stack, libraries, framework, platform, code, database/persistence design, API/protocol/schema, UI visual design, architecture diagrams or deployment; exact export/storage/file formats open.

### 9.2 Assumptions and open decisions affecting this draft

| ID | Status relevant to this functional spec | Effect on spec / required action |
| --- | --- | --- |
| **OD2 / R6 / R10 / A2 / A3** | Open/unvalidated; `PD-DISC-001` 0 participants; no practical participant channel recorded | Proposed HF-operator workflows/assumptions are not user-validated; local-first/offline behavior remains `[Recommendation pending confirmation]`; validate/record assumptions during MVP where feasible without fabricating evidence |
| **OD4** | Open | V-06/WF-04 minimal detection is conditional; exact detection meaning/scope must be approved or excluded before implementation acceptance |
| **OD5 / G3** | Open; no provider/method selected | Flow requires ≥1 credible documented HF method/source (single source allowed with disclosure); preliminary terms/licensing review needed; no provider named/supported |
| **OD6** | Open | Deterministic geometry/time/catalog/units behavior is specified as product behavior; product-vs-provider compute ownership remains open for later architecture/ADR phase |
| **OD8** | Open | GPL-3.0 wording/contribution policy and third-party content/data/model licences must be resolved before dependencies/contributions/release |
| **OD9** | Open | Accessibility/desktop/platform/languages standards: MVP behavior requirements proposed from Product Brief §13; final target standard/locales/platform open |
| **OD10** | Open | MVP local export/report only; exact formats and any later sharing/collaboration remain open |
| **OD11** | Open | Public provider/content extension/authoring out of scope; internal provider behavior follows accepted strategy |
| **OD12** | Open | Retention/deletion/expiry/backup user data lifecycle not fixed; privacy/deletion behavior explicit when implemented |
| **OD13** | Open | Education/content governance/ownership not fixed; MVP uses accepted seeds; no Catalog edits |
| **OD14** | Open | Proposed exclusions/boundaries require Product Owner confirmation |
| **R3 / R7 / R5 / R8 / R9** | Open/not complete | Provider due diligence/legal/licensing/privacy, validation feasibility, uncertainty presentation and performance/data-volume budgets remain conditions; no provider/validation/benchmark claims |

## 10. Traceability, QA and review record

- **Product Brief capability coverage:** §1.1 maps F1–F19 to included/conditional/excluded treatment; no Product Brief capability/scope definition changed.
- **Evidence/semantic boundaries:** §2 maps Catalog/SEF/Provider Strategy rules; §7/§8 preserve class separation and accessibility/privacy/export constraints.
- **Acceptance criteria:** AC-01–AC-13 correspond to flows/views/states; proposed pending Product Owner approval.
- **Author QA summary:** 7 tables validated with consistent columns; local links resolve; `git diff --check` clean; no code/stack/architecture/provider selected; no planned Architecture/ADRs/Roadmap/Development Backlog created; see companion QA report `docs/drafts/PD-DEV-003_FUNCTIONAL_SPECIFICATION_QA_REPORT.md`.
- **Review path:** `PD-DEV-003` accepted by Product Owner 2026-12-29 (“aceptada”); acceptance metadata update 2026-12-29 only; independent review optional/if designated; acceptance administrative and does not authorize architecture/stack/implementation/provider or planned downstream documents.

| Version | Date | Status | Change | Basis |
| --- | --- | --- | --- | --- |
| 0.1 | 2026-12-29 | Accepted by Product Owner 2026-12-29 (“aceptada”); `PD-DEV-003` `ACCEPTED`; acceptance metadata update 2026-12-29 only | Initial MVP-A functional specification draft: proposed bounded slice, workflows, views, semantic/provenance rules, validation, states/errors/degraded behavior, provider interactions, education/accessibility/privacy/export, acceptance criteria, exclusions/open decisions; reviewed draft baseline SHA-256 `5bbff3253405300d6c83f4d31c5f8eff97d591d02a4af14bef260fe1e55fe56e`; final metadata-updated accepted SHA-256 recorded in README/backlog | `PD-DEV-003`; Product Brief §7/§8/§10/§11/§12.2–§12.4/§13/§14/§15; MVP decision record; `PD-DEV-001`; Catalog/Families; SEF v0.2; Provider Strategy; `PD-DISC-001`; Technical Discovery; AGENTS/backlog/README; Product Owner acceptance 2026-12-29 |

*End of Functional Specification (v0.1, `PD-DEV-003`, MVP-A slice) — accepted by the Product Owner 2026-12-29 (“aceptada”); acceptance metadata update 2026-12-29 only; no implementation, stack, architecture or provider selected; open decisions/conditions remain as recorded.*
