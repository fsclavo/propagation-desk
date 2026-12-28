# Agent Instructions — Propagation Desk

Propagation Desk is an open-source (GPL-3.0) desktop workbench for amateur
radio propagation. The project is currently in **product definition and
discovery**: there is no application code, selected technology stack,
confirmed MVP or approved software architecture.

## Read first

- `docs/PRODUCT_BRIEF.md` — authoritative product definition (vision,
  objectives, scope, principles, constraints, non-goals, MVP philosophy and
  candidates, product-level open decisions and research topics). It is
  currently a Draft for Product Owner Approval; status labels inside it define
  what is confirmed.
- `docs/PROPAGATION_CATALOG.md` — existing canonical Propagation Catalog v1
  baseline: six conceptual dimensions, stable `CON-*` identifiers, linked
  entities, capability methodology, status vocabularies, cross-family concept
  index, scientific uncertainties and source/version governance. The Family 01
  final document v0.4 exists at
  `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`;
  remaining `docs/catalog/` family documents (Families 02–07) are planned and
  not yet created.
- `docs/README.md` — documentation index and single source of truth for each
  topic. It distinguishes existing documents from planned ones.
- `AGENTS.md` — these instructions.
- `docs/INDEPENDENT_REVIEW_TEMPLATE.md` — reusable template for frozen
  independent-review packages, self-contained reviewer prompts and review
  reports.
- `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md` — historical discovery material
  only. Never treat it as current guidance and never edit it to reflect new
  decisions.
- ADRs (`docs/adr/`, planned) and companion documents once they exist and are
  marked as approved or current.

If a document is listed as planned but does not exist, do not treat it as
available and do not create placeholder files.

## Current stage rules

- Do not write application code, choose a technology stack, select libraries
  or frameworks, design architecture, create architecture diagrams or write
  technical implementation specifications unless the Product Owner explicitly
  asks for that phase.
- Do not install dependencies.
- Do not select an MVP. Candidates MVP-A to MVP-D in the Product Brief §12
  remain open; selection requires the evidence and criteria in §12.3.
- Do not scaffold the whole roadmap or create empty capability shells.
- Do not present planned capabilities, providers, integrations or documents as
  existing.
- Preserve `LICENSE` unchanged.
- Keep `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md` unchanged as historical
  material.
- Do not commit or push unless the user explicitly asks.

## Product vision and scope

The vision is an open-source desktop workbench that helps amateur radio
operators **explore, predict, monitor, compare and understand** radio
propagation for any relevant communication path — between fixed or moving
locations, directly or through intermediate objects, volumes or astronomical
bodies, across time and across mixed propagation mechanisms and amateur
frequency bands — with provenance, uncertainty and scientific honesty visible
at the point of use.

- **Full propagation domain:** cover all propagation mechanisms, named
  phenomena, modes/path geometries, communication path architectures, media,
  environmental and reception context, and channel effects and impairments
  relevant to amateur radio across LF/MF through HF, VHF, UHF, SHF and
  microwave/EHF allocations, subject to regional band plans and scientific
  maturity. The conceptual catalog and domain model must not be limited by any
  MVP; implementation is progressive.
- **Multi-dimensional catalog:** never flatten mechanisms, named phenomena,
  modes/geometries, path architectures, media/environmental/reception context
  and channel effects/impairments into one equivalent list. Concepts may
  belong to several dimensions; keep stable identities and explicit
  relationships rather than duplicating definitions. Linked knowledge entities
  (`SIG`, `OBS`, `MOD`, `EVD`, `MET`) and capability identifiers (`CAP-*`) are
  separate from the six dimensions.
- **Complex paths are first-class:** never assume two fixed terrestrial
  endpoints. Conceptually support direct and multi-segment paths, fixed and
  moving endpoints, intermediate moving objects (e.g. satellites, aircraft),
  scattering/reflection volumes, astronomical bodies (e.g. the Moon),
  time-dependent geometry, mixed mechanisms and evidence scoped to a whole
  path, segment, region/volume or time interval.
- **Regional honesty:** equatorial, mid-latitude, auroral/high-latitude and
  polar contexts must remain representable; applicability is not globally
  uniform.
- **Boundaries:** provisional non-goals and out-of-scope boundaries in the
  Product Brief §1.3 and §14.4 remain open or provisional. Do not silently
  narrow or broaden scope.

## Confirmed product principles

1. Provider independence with a common contract and provider-owned internals.
2. Add, replace, update, disable or remove providers without unrelated or core
   changes.
3. Tolerate unavailable providers and continue with remaining information.
4. Preserve provenance, timestamps, source identity, quality and limitations.
5. Keep predictions, observations, detections, comparisons and explanations
   visibly distinct everywhere.
6. Education is a core capability.
7. Design for the complete propagation domain with progressive implementation.
8. Use a multi-dimensional catalog with stable concept identities.
9. Conceptually accommodate complex, moving, multi-segment, volume-based,
   astronomical-body, time-dependent and mixed-mechanism paths.
10. Never imply equivalence between catalog inclusion, explanation,
    observation, detection, prediction and scientific validation.
11. Remain an open-source desktop application under GPL-3.0; MVP is not a scope
    limit; make no final stack or premature architecture decision in this
    phase.

The recommended principles in Product Brief §14.2 are **recommendations until
approved** — do not restate them as confirmed requirements.

## Keep evidence classes separate

| Class | Meaning | Required presentation |
| --- | --- | --- |
| **Prediction** | Model, method, physical calculation, climatology or forecast output. | Method/provider/version, scope, time, inputs/assumptions, uncertainty (or "not supplied"), limitations. |
| **Observation** | Reported or measured record from a real source. | Source, observation and retrieval time, location/scope, quality/freshness, known bias and caveats. |
| **Detection** | Derived assertion from a documented rule/algorithm that an event, opening, condition or pattern exists. | Method/version, supporting evidence, time/space scope, confidence/uncertainty, false-positive caveats, automatic/user-confirmed status. |
| **Comparison / assessment** | Derived relationship between evidence classes. | Matching rules, eligibility, sparsity/bias, and agreement vs disagreement vs insufficient evidence vs not comparable. |
| **Explanation** | Educational/interpretive content. | Distinguish simplified teaching models from live predictions; show references and review metadata. |

- Detection means derived propagation-event/condition detection. Receiver-level
  signal detection (e.g. via SDR) is a separate potential capability whose
  scope is open (OD4 in the Product Brief).
- Never silently convert one class into another. Observation ≠ detection ≠
  prediction ≠ explanation ≠ validation.
- Missing or unavailable data must be shown as missing/unavailable — never as
  zero, "none" or "good". "No observation available" never means "no
  propagation".

## Scientific integrity, provenance and reproducibility

- Do not invent data, reference values, numerical confidence scores, accuracy
  claims or validation badges. No unsupported scientific claims.
- Every scientific claim, definition or validation statement must be traceable
  to a credible independent source, with scope and limitations recorded.
- Scientific validation applies to a specified claim, method/provider, scope
  (bands, regions, path types, time horizon, metrics) and date — never to a
  whole concept as a global badge.
- Predictions are model- and scope-dependent and never guarantees. Observations
  are sparse and biased in places and are not ground truth.
- Uncertainty honesty: never fabricate numeric confidence; keep availability,
  freshness, coverage, quality, uncertainty and limitations separate.
- Provenance travels at the point of use and through exports and snapshots:
  source, provider/model/method version, inputs, assumptions, geometry, time
  windows, retrieval times, transformations and limitations.
- Saved analyses must be reproducible; historical predictions are never
  rewritten.
- Use explicit units and time semantics. UTC is canonical; distinguish issue,
  valid, observed and retrieved times.
- Track catalog status facets independently for each concept and applicability
  scope: catalog inclusion, explanation availability, observation capability,
  event-detection capability, prediction capability and scientific validation.
  Keep implementation maturity, Provider Integration Status (with provider
  multiplicity/coverage as separate attributes) and runtime freshness
  separate as well. Respect the non-equivalence and visibility rules in Product
  Brief §4.4.

## Provider independence and isolation

- Providers (prediction engines, observation feeds, detection methods,
  environmental/geospatial/orbital data, and potentially content sources) are
  independent components with a common contract and provider-owned internals.
- The core and unrelated providers must not depend on a provider's internal
  formats, assumptions or availability. Providers declare capabilities per
  concept, mechanism/phenomenon/mode/path type, band, region, time range and
  quality/scope; unsupported requests are explicit.
- Handle unavailable providers, partial results, timeouts, rate limits and
  malformed data without breaking the rest of the product. Show
  live/cached/stale/partial/failed/unavailable states explicitly.
- No silent fallback, no silent source mixing, no implied endorsement of a
  provider or source.
- Respect provider terms and licensing, including restrictions on caching,
  export, bundling or redistribution; verify GPL-3.0 compatibility.
- Do not name any provider as supported without completed due diligence (R3,
  R7 in the Product Brief).
- Provider lifecycle, contracts, caching/offline policy, credentials/privacy,
  diagnostics, conformance and extension models are governed by the planned
  `PROVIDER_INTEGRATION.md`. Do not pre-empt it in other documents.

## Education as a core capability

- Treat education as woven into the knowledge model and views, not as an
  optional add-on.
- Educational content must be reviewed, versioned, scientifically grounded,
  non-promotional and linked to stable catalog concept IDs, with references,
  reviewer and review date.
- Distinguish simplified teaching models from live predictions. Support
  layered depth (plain language → accessible science → deeper technical detail)
  and accessible alternatives (text, captions, data tables, non-visual
  descriptions).
- Visual rules: evidence classes distinguishable by more than color alone;
  every visual states what it shows, time/units/coordinates, source/status and
  limitations; missing data shown as missing; keyboard and screen-reader
  accessibility preserved.

## Documentation governance and source of truth

- `docs/README.md` is the index and single source of truth for which document
  owns each topic. Never duplicate authoritative content across documents;
  cross-reference stable identifiers (O1–O12, S1–S12, F1–F19, M1–M14, A1–A4,
  OD1–OD14, R1–R10 and catalog concept IDs (`CON-*`), linked entity IDs
  (`SIG`, `OBS`, `MOD`, `EVD`, `MET`) and capability IDs (`CAP-*`) instead of
  copying definitions.
- Respect the Product Brief labels: **[Confirmed]**, **[Recommendation]**,
  **[Open]** and **[Research]**. Never promote a recommendation, assumption or
  open question to a confirmed requirement without explicit Product Owner
  approval. Record the approval when given.
- Open decisions and research topics are tracked in Product Brief §15. Do not
  resolve them silently in code or docs; if a task requires an unresolved
  decision, stop and ask.
- Planned documents listed in `docs/README.md` are not created. Do not link to
  them as if available and do not create empty placeholder documents. When a
  planned document is created, update `docs/README.md` with its status and
  authoritative scope in the same change.
- Historical material (for example `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`,
  the Phase 2.1/2.2.1 research reports and archives, if any) is never current
  guidance. Task execution and review outputs under `docs/drafts/` are work
  products governed by their backlog task status and scope; they are not
  authoritative over the Catalog, Product Brief or other current documents.
- Record significant architecture or technology decisions in ADRs once that
  phase begins. Use statuses honestly (proposed/accepted); never record an
  undecided matter as accepted.
- Documentation is in English to match the existing baseline unless the Product
  Owner approves a language policy.
- GPL-3.0 applies to the project. Keep the exact license wording question
  (`only` vs `or-later`, OD8) open until decided. Maintain license/attribution
  distinctions for code, content, data and models when those assets are added.

## Research and evidence requirements

- Decisions that require scientific, technical, provider, legal or user
  evidence must be supported by recorded research (Product Brief §15.3,
  R1–R10), not assumptions.
- Use credible sources: ITU-R Recommendations (verify the exact relevant
  recommendation per concept, e.g. P-series), IRI/COSPAR documentation,
  WMO-aligned meteorological definitions and datasets, IAU/JPL ephemerides and
  orbital standards, peer-reviewed radio propagation literature, and
  established amateur-radio technical references for operational
  interpretation (not as sole scientific authority).
- Record source, version/date, applicability, limitations and disagreements
  between sources; do not force false consensus.
- Provider due diligence must cover verified access, licensing/terms,
  caching/redistribution rights, coverage, latency, history, stability and
  costs before any provider claim or selection.
- Assumptions A2 and A3 remain unvalidated until user research supports them.
- When evidence is insufficient, state "unknown / open / research required"
  rather than asserting a conclusion.

## Working incrementally

- Work on one coherent deliverable at a time and implement the minimum scope;
  do not scaffold future phases.
- When implementation is authorized, every slice/release must be usable on its
  own with tests, documentation, limitations and education for what it adds.
  Its Definition of Done includes product outcome, catalog and capability
  status updates, provider contract conformance, provenance/limitations,
  tests/fixtures, education content, documentation, evidence status,
  accessibility and explicit exclusions.
- Keep implementation maturity, Provider Integration Status and scientific
  validation separate and visible.
- Add dependencies only with justified cost, license and benefit in the
  relevant phase.
- Update affected documentation whenever behavior, scope, concepts or statuses
  change; documentation drift is a defect.

## Authoring, QA and independent review

OpenCode is the default environment for authoring, QA and independent review.
The normal work cycle for deliverables that require review is:

1. Authoring by an author agent.
2. QA and automated or structural validations.
3. Preparation of a frozen review package.
4. Independent review in a separate OpenCode session.
5. Recording of findings and corrections.
6. Preparation of the acceptance package.
7. Explicit Product Owner decision.
8. Backlog update.

Independent review must satisfy all of the following:

- It runs in a session separate from the authoring session.
- The reviewer does not use the author's conversation, private notes or
  conclusions not included in the review package.
- It uses a frozen, self-sufficient review package with a SHA-256 manifest.
- A different model from the author is preferred. If this is not possible,
  record that limitation explicitly.
- The reviewer verifies the evidence directly and does not merely trust the
  author's QA.
- The reviewer must not modify the reviewed deliverables.
- The reviewer may write only the review report at the authorized output path.
- The reviewer cannot accept tasks or documents on behalf of the Product
  Owner.

If OpenCode Desktop cannot coordinate another session automatically, the author
agent must prepare the frozen package and a self-contained prompt for the
Product Owner to run manually in a second session. A subagent or self-review
within the same session does not count as independent review unless effective
session and context separation exists and that separation is documented.

ChatGPT may be used only when the Product Owner expressly requests it for a
second external opinion, a critical audit or a transversal evaluation. No
future task depends on ChatGPT as mandatory reviewer unless the Product Owner
expressly designates it.

Use `docs/INDEPENDENT_REVIEW_TEMPLATE.md` for package structure, reviewer prompt
and report format. Backlog applicability, traceability and state transitions
are governed by `docs/PROJECT_BACKLOG.md` §D.6. The Product Owner remains the
only authority for acceptance; reviewer verdicts are never Product Owner
acceptance.

## Workflow

1. Read `docs/PRODUCT_BRIEF.md`, `docs/README.md`, this file, and any relevant
   existing document or ADR.
2. Classify the task (documentation, research, or authorized implementation)
   and check it against the current stage rules.
3. Identify affected topics, source-of-truth documents, assumptions, open
   decisions and research questions.
4. State a short plan and the files to change. Ask the user when a decision is
   open, evidence is missing or requirements conflict.
5. Make the smallest coherent change; preserve status labels and historical
   material.
6. Verify cross-references, planned-vs-existing claims, terminology, license
   references and consistency across documents.
7. Update `docs/README.md` when documents are added, moved or change status.
8. For tasks requiring independent review, follow “Authoring, QA and
   independent review” and record review/acceptance states per
   `docs/PROJECT_BACKLOG.md` §D.6; never self-accept.
9. Report created/modified files, verification performed, and any issues or
   decisions still requiring Product Owner approval.
10. Do not commit or push unless explicitly asked.

## Related reference project

[Antenna Desk](https://github.com/fsclavo/antenna-desk) is a separate
open-source antenna design and simulation desktop application. It is useful as
a reference for project discipline and documentation practices only. Do not
copy its antenna-specific domain rules, technology choices or architecture.
Any integration boundary between the projects is open (OD3 in the Product
Brief).
