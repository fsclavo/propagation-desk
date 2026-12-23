# Propagation Desk

**Status: Product definition and discovery stage.** No application code exists
yet. No technology stack, architecture or MVP has been selected, and no
provider integrations exist. Capabilities described in this README are planned
product direction, not implemented functionality.

Propagation Desk is an open-source desktop workbench for amateur radio
propagation. It is intended to help amateur radio operators explore, predict,
monitor, compare and understand radio propagation for any relevant
communication path — between fixed or moving locations, directly or through
intermediate objects, volumes or astronomical bodies, across time and across
mixed propagation mechanisms and amateur frequency bands — with provenance,
uncertainty and scientific honesty visible at the point of use.

## Product vision

> **Propagation Desk is an open-source desktop workbench that helps amateur
> radio operators explore, predict, monitor, compare and understand radio
> propagation for any relevant communication path — between fixed or moving
> locations, directly or through intermediate objects, volumes or astronomical
> bodies, across time and across mixed propagation mechanisms and amateur
> frequency bands — with provenance, uncertainty and scientific honesty visible
> at the point of use.**

The product is intended to connect four things that are often separated:

1. **What models and methods estimate could happen** — predictions.
2. **What is actually reported or measured** — observations.
3. **What appears to be happening now or has happened** — detections derived
   from evidence.
4. **Why it happens and how to interpret it** — contextual, scientifically
   grounded education.

It is neither a prediction calculator alone nor a live spot map alone. It must
accommodate simple direct links and complex, time-dependent, multi-segment
communication paths without assuming every communication is a direct path
between two fixed terrestrial stations.

The canonical product definition is
[`docs/PRODUCT_BRIEF.md`](docs/PRODUCT_BRIEF.md), currently a **Draft for
Product Owner Approval**. The existing canonical taxonomy baseline is
[`docs/PROPAGATION_CATALOG.md`](docs/PROPAGATION_CATALOG.md); detailed catalog
family documents remain planned and not yet created.

## Main objectives

- Explore any relevant path or scenario: fixed or moving endpoints, direct or
  multi-segment paths, intermediate objects, scattering/reflection volumes,
  astronomical bodies, time ranges, bands and mechanisms or phenomena of
  interest.
- Predict possibilities across bands where prediction capabilities exist, with
  assumptions, scope, uncertainty, coverage and limitations — never presented
  as guarantees.
- Monitor actual conditions through live and historical observations with
  source identity, freshness, quality, coverage and known bias.
- Detect and investigate candidate events/openings from evidence, clearly
  separated from raw observations and predictions.
- Compare prediction with reality over time and by path segment, including
  agreement, disagreement and insufficient evidence.
- Explain the physics and interpretation of mechanisms, phenomena, modes, path
  types, metrics and limitations at multiple depths.
- Remain useful when providers fail, with explicit stale, partial and
  unavailable states and no silent source substitution or mixing.
- Add, replace, update, disable or remove providers without changing unrelated
  providers or the application core.
- Preserve trust and reproducibility of saved analyses and comparisons.
- Cover the whole propagation domain progressively while representing complex
  paths honestly and keeping evidence classes visibly distinct everywhere.

## Planned capabilities

These capability areas are product-level plans, not existing features:

- **Path and scenario building, geometry and time controls** for direct,
  multi-segment, mixed-mechanism, moving-endpoint and
  intermediate-object/volume/astronomical-body scenarios.
- **Propagation catalog and band/concept exploration** across the
  multi-dimensional catalog, definitions, relationships, applicability,
  sources and independent capability/evidence statuses.
- **Prediction workspace** for running, inspecting and comparing prediction
  providers with scope, inputs, assumptions, version, uncertainty, freshness
  and limitations.
- **Observation monitor** for live and historical observations with source,
  timestamp, scope, quality, delay, bias and freshness.
- **Detection and event workspace** for inspectable candidate events/openings
  with method, evidence, confidence/uncertainty, spatial/temporal scope and
  caveats.
- **Comparison and assessment** of predictions, observations and detections
  aligned by path/segment/band/time, without averaging away disagreement.
- **Contextual education and structured learning**, including a concept
  library, glossary, guided tours, lessons, experiments and case studies.
- **Visualization and mapping** for maps, complex paths, moving-object and
  astronomical geometry, volumes, terrain profiles, timelines, uncertainty and
  source overlays.
- **Station and site context**, **planning, watchlists and alerts**,
  **provider and data-source management**, **projects, snapshots, journal and
  replay**, **reports, export and interoperability**, and **search, help and
  diagnostics**.
- **Provider/content authoring support** with open scope and timing.

## Full propagation-domain ambition

Propagation Desk must support all propagation mechanisms relevant to amateur
radio communications across amateur frequency ranges — LF/MF through HF, VHF,
UHF, SHF and microwave/EHF allocations, with regional and national band-plan
context. The conceptual catalog and domain model must cover the full domain
from the start; implementation is progressive and is not limited to any
initial MVP.

The catalog is explicitly multi-dimensional and keeps these six dimensions
distinct:

- **D1 — Propagation mechanisms** — physical processes that transfer, redirect,
  absorb or alter the wave.
- **D2 — Named propagation phenomena** — recognizable, named propagation
  conditions, events or regimes.
- **D3 — Propagation modes and path geometries** — segment-level propagation
  forms and geometric/clearance concepts.
- **D4 — Communication path architectures** — what is connected to what,
  through which intermediate actor or volume.
- **D5 — Media, environmental and reception context** — physical media and
  structures, external drivers, ambient conditions and station/reception
  context.
- **D6 — Channel effects and impairments** — intrinsic channel outcomes such as
  basic transmission loss, multipath, fading/enhancement, attenuation,
  depolarization, noise environment and interference.

Linked knowledge entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`) and capability
identifiers (`CAP-*`) are separate from the six dimensions; `MET` defines
link/reception metric concepts and boundaries rather than propagation
dimensions. Concepts may span dimensions and keep a stable identity with
explicit relationships. The conceptual path model accommodates direct and
multi-segment paths, moving objects such as satellites or aircraft,
scattering/reflection volumes, astronomical bodies such as the Moon, moving
endpoints, time-dependent geometry and mixed propagation mechanisms.

For every concept and applicability scope, six status facets remain
independent: **catalog inclusion, explanation availability, observation
capability, event-detection capability, prediction capability and scientific
validation**. Implementation maturity, Provider Integration Status (with
provider multiplicity/coverage as separate attributes) and runtime freshness
are tracked separately. Catalog inclusion never implies that a capability
exists, is available from a provider, or has been scientifically validated.

## Education and visualization

Education is a core product capability, not an optional tutorial section. The
planned product weaves explanations into the knowledge model and views:
concept definitions, physical basis, applicability, limitations and
misconceptions; a glossary and relationship explanations; a contextual
explanation panel available from any value, map, path, event or provider
result; layered depth from plain language to detailed physical explanations;
guided experiments, lessons and case studies; visual explanations with
citations and review metadata; and accessible alternatives such as captions,
data tables and non-visual descriptions.

Planned visual-language rules require predictions, observations, detections,
comparisons and explanations to be distinguishable by more than color alone,
every visual to state what it shows and its limitations, and missing data to
be shown as missing — never as zero or "good".

## Provider-independent integration philosophy

Prediction engines, observation feeds, detection methods,
environmental/geospatial/orbital data and other providers are planned as
independent components with a common contract and provider-owned internals.
Providers would be added, replaced, updated, disabled or removed without
changing unrelated providers or the core. Capabilities would be declared per
concept, path type, band, region, time range and quality scope, with explicit
responses for unsupported requests.

The planned product tolerates unavailable providers, partial results, timeouts,
rate limits and malformed data, continuing with what remains available. It
must not silently fall back to another source or mix sources; provider
disagreement, freshness and limitations stay visible. Provenance, timestamps,
source identity, quality and limitations are intended to travel with data,
visuals, exports and saved snapshots.

No provider is declared supported today. Candidate providers require research
and due diligence covering access, licensing, terms, coverage, latency,
stability, accuracy and fitness.

## Current development status

**Completed:** the first Product Discovery iteration, the initial documentation
baseline, and the canonical Propagation Catalog v1 baseline (taxonomy, stable
concept identifiers, linked entities, capability methodology and cross-family
concept index). Detailed family documents and other companion documents remain
planned.

**Existing documentation:**

- [Product Brief](docs/PRODUCT_BRIEF.md) — canonical product definition,
  currently **Draft for Product Owner Approval**.
- [Propagation Catalog v1](docs/PROPAGATION_CATALOG.md) — existing canonical
  taxonomy and cross-family concept index baseline (v1.0); detailed
  `docs/catalog/` family documents are planned and not yet created.
- [Documentation index](docs/README.md) — authoritative source of truth for
  each topic, with planned documents marked as not yet created.
- [AGENTS.md](AGENTS.md) — project-wide instructions for future OpenCode
  agents.
- [Historical Product Brief proposal](docs/drafts/PRODUCT_BRIEF_PROPOSAL.md) —
  reviewed discovery input retained unchanged as historical material.
- [LICENSE](LICENSE) — GPL-3.0 license text.

**Not started:**

- Detailed `docs/catalog/` family documents and the other planned companion
  documents.
- User research, technical discovery, provider due diligence and scientific
  validation research.
- MVP selection — candidate directions MVP-A to MVP-D remain open in the
  Product Brief; no winner has been selected.
- Software architecture, technology stack, persistence, APIs and application
  code.
- Provider integrations and any application feature.

Open product decisions (OD1–OD14), assumptions and research topics (R1–R10)
are tracked in the Product Brief, §15.

## Documentation

Start with the [documentation index](docs/README.md). It identifies the
authoritative document for each topic and distinguishes existing documents
from planned ones.

The canonical [Propagation Catalog v1](docs/PROPAGATION_CATALOG.md) already
exists as the taxonomy and cross-family concept index baseline. The following
documents are **planned and not yet created**:
`FUNCTIONAL_SPECIFICATION.md`, `PROVIDER_INTEGRATION.md`,
`SCIENTIFIC_EVIDENCE_FRAMEWORK.md`, `TECHNICAL_DISCOVERY.md`,
`ARCHITECTURE.md`, `ROADMAP.md`, `DEVELOPMENT_BACKLOG.md`, ADRs
(`docs/adr/`), and the detailed catalog family documents under `docs/catalog/`.
Their intended scope is described in the documentation index; no placeholder
files exist.

## Related project

[Antenna Desk](https://github.com/fsclavo/antenna-desk) is a separate
open-source desktop application for antenna design and simulation. Any
boundary or integration between Propagation Desk and Antenna Desk is an open
decision (OD3 in the Product Brief); no integration exists.

## License

Propagation Desk is licensed under the **GNU General Public License v3.0
(GPL-3.0)**. See [LICENSE](LICENSE) for the full license text.

The exact license wording (`GPL-3.0-only` versus `GPL-3.0-or-later`) and the
contribution policy remain open (OD8 in the Product Brief) and should be
clarified before external contributions.
