# Propagation Desk — Documentation Index

This index is the entry point for project documentation. It identifies the
authoritative source of truth for each topic, explains the purpose and scope of
existing and planned documents, and records which documents do **not** exist
yet.

**Only documents listed under "Existing documents" exist in the repository.**
Documents listed under "Planned documents" are not created, and no placeholder
files exist for them. Do not link to planned documents as if they were
available.

Propagation Desk is currently in product definition and discovery. No
application code exists, and no technology stack, architecture or MVP has been
selected.

## Document status labels

- **Existing** — present in the repository and authoritative within its stated
  scope, subject to its own status.
- **Draft for Product Owner Approval** — canonical content prepared for
  approval; status labels inside the document still distinguish confirmed
  content from recommendations, open questions and research topics.
- **Planned — not yet created** — reserved document with a defined intended
  scope; it must not be treated as available.

Product-level content labels used in the Product Brief: **[Confirmed]** (part
of the required product definition), **[Recommendation]** (proposed for
discussion and approval), **[Open]** (requires a product decision or
stakeholder agreement), **[Research]** (requires scientific, technical,
provider, legal or user evidence).

## Existing documents

### Repository-level documents

| Document | Location | Purpose and scope | Status |
| --- | --- | --- | --- |
| **Repository README** | `README.md` | Public project overview: vision, objectives, planned capabilities, full-domain ambition, education, provider philosophy, current development status, documentation entry point and license. Not authoritative for detailed requirements. | Existing |
| **Agent Instructions** | `AGENTS.md` | Project-wide instructions for OpenCode agents: current-stage rules, confirmed principles, evidence-class separation, provider isolation, scientific integrity, documentation governance, research requirements and workflow. | Existing |
| **License** | `LICENSE` | GNU General Public License v3.0 license text. Legal source for project licensing. Do not modify. | Existing |

### Product documentation

| Document | Location | Authoritative for | Status |
| --- | --- | --- | --- |
| **Product Brief** | `docs/PRODUCT_BRIEF.md` | Product vision, objectives, scope, target users and needs, usage scenarios, conceptual foundations of the propagation domain, high-level functional capabilities and product modules, product principles, constraints and non-goals, MVP philosophy and candidate directions, non-functional product requirements, and product-level open decisions and research topics. Not an implementation specification. | Existing — **Draft for Product Owner Approval** |
| **Documentation Index** | `docs/README.md` | Documentation map, source-of-truth ownership per topic, existing-vs-planned status, and documentation governance rules. | Existing |
| **Product Brief Proposal** | `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md` | Historical discovery record: the reviewed Phase 1 Product Brief proposal used as the authoritative input for the canonical Product Brief. Retained unchanged. Not current guidance and not authoritative for new decisions. | Existing — **Historical** |

## Source of truth by topic

| Topic | Authoritative source | Status |
| --- | --- | --- |
| Product vision, objectives, scope, users, scenarios, principles, constraints, non-goals, NFRs | `docs/PRODUCT_BRIEF.md` | Existing (Draft for Product Owner Approval) |
| Product-level open decisions, assumptions and research questions | `docs/PRODUCT_BRIEF.md` §15 | Existing (Draft for Product Owner Approval) |
| Multi-dimensional propagation catalog: concepts, definitions, relationships, applicability, source references, coverage matrix, independent capability/evidence statuses | `docs/PROPAGATION_CATALOG.md` | Planned — not yet created |
| Detailed capability behavior, user flows, views, states, error/degraded behavior, accessibility, export/report behavior, acceptance criteria | `docs/FUNCTIONAL_SPECIFICATION.md` | Planned — not yet created |
| Provider categories, contract expectations, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, health/error semantics, evaluation, extension model | `docs/PROVIDER_INTEGRATION.md` | Planned — not yet created |
| Scientific evidence vocabulary, validation scope, method/data quality rules, uncertainty/confidence semantics, comparison criteria, review and citation policy | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Planned — not yet created |
| Technical and provider discovery findings, feasibility analysis and evidence supporting MVP/architecture decisions | `docs/TECHNICAL_DISCOVERY.md` | Planned — not yet created |
| Software architecture once decided | `docs/ARCHITECTURE.md` and `docs/adr/` | Planned — not yet created |
| Significant architecture and technology decisions | `docs/adr/` (ADRs) | Planned — not yet created |
| Product/release roadmap and implementation sequencing | `docs/ROADMAP.md` | Planned — not yet created |
| Ordered implementation work | `docs/DEVELOPMENT_BACKLOG.md` | Planned — not yet created |
| Agent working rules and workflow | `AGENTS.md` | Existing |
| Repository overview | `README.md` | Existing |
| Project licensing text | `LICENSE` | Existing (GPL-3.0) |
| Documentation map and governance | `docs/README.md` | Existing |

## Planned documents

None of the documents in this section has been created. Do not create empty
placeholder files for them; each should be written when its phase and evidence
are ready.

### `docs/PROPAGATION_CATALOG.md` — Propagation Catalog (planned)

Authoritative for the complete multi-dimensional catalog of propagation
concepts across mechanisms, phenomena, modes/path geometries, communication
path types and environmental/reception factors. Includes definitions,
explicit relationships, applicability (bands, regions, path types, time/season
conditions, required inputs), assumptions, typical observables and
limitations, source references, review metadata, coverage matrix and the six
independent capability/evidence status facets per concept and applicability
scope. Must preserve the distinction between catalog inclusion and
implementation/validation, and record scientific disagreement rather than
forcing consensus.

### `docs/FUNCTIONAL_SPECIFICATION.md` — Functional Specification (planned)

Authoritative for detailed capability behavior corresponding to the Product
Brief capabilities: user flows, views, states, empty/error/degraded behavior,
validation rules, accessibility requirements, export/report behaviors and
acceptance criteria. Must preserve the separation of predictions, observations,
detections, comparisons and explanations, and must not contradict the Product
Brief.

### `docs/PROVIDER_INTEGRATION.md` — Provider Integration Strategy (planned)

Authoritative for provider categories; product-level contract expectations;
provider lifecycle; capability declaration; provenance; licensing and
attribution; caching/offline policy; health and error semantics; credential
and privacy handling; conformance testing; evaluation; and the extension
model. Includes candidate provider dossiers and provider-by-provider
terms/coverage assessment once researched. Must not declare a provider
supported before due diligence.

### `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` — Scientific Evidence and Validation Framework (planned)

Authoritative for evidence vocabulary, validation scope, method and data
quality rules, uncertainty/confidence semantics, comparison criteria,
scientific review and citation policy, detailed validation procedures,
evidence levels, metric definitions, review workflow and claim-approval rules.
Validation claims must be scoped to a specified claim, method/provider, scope
and date.

### `docs/TECHNICAL_DISCOVERY.md` — Technical Discovery (planned)

Authoritative record of technical and provider discovery evidence needed for
MVP selection and architecture readiness: candidate provider/source
feasibility (access, licensing, terms, caching/redistribution, coverage,
latency, stability, costs), candidate technical approaches and constraints,
and evaluation against the MVP selection criteria in Product Brief §12.3 and
relevant research topics (R1–R10). Reports findings and trade-offs; it does
not by itself select an MVP, technology stack or architecture.

### `docs/ARCHITECTURE.md` — Architecture (planned)

Authoritative description of the approved software architecture once that
phase is reached: system structure and component boundaries, provider
isolation, data ownership and persistence boundaries, contract boundaries and
cross-cutting concerns. Must be derived from approved decisions and ADRs and
must not pre-empt open stack or architecture decisions.

### `docs/adr/` — Architecture Decision Records (planned directory)

Numbered records of significant architecture and technology decisions. Each
ADR should state context, the decision, alternatives considered, consequences,
status and date. Accepted ADRs become authoritative for their specific
decision; proposed ADRs must not be presented as accepted. This directory has
not been created.

### `docs/ROADMAP.md` — Roadmap (planned)

Authoritative for the approved product/release roadmap and progressive
implementation themes after MVP selection. Items are not commitments until
approved; the roadmap must not limit the conceptual propagation domain.

### `docs/DEVELOPMENT_BACKLOG.md` — Development Backlog (planned)

Authoritative for the ordered, actionable implementation work derived from
approved specifications, architecture and roadmap. Does not replace the
Product Brief, Functional Specification or ADRs.

## Documentation governance rules

- **One source of truth per topic.** Each topic has exactly one authoritative
  document as listed above. Other documents cross-reference stable identifiers
  instead of copying definitions or decisions.
- **Distinguish existing from planned.** Never present a planned document or
  its content as available. Never create empty placeholder documents.
- **Update this index** whenever a document is created, moved or changes
  status.
- **Respect content labels.** [Confirmed], [Recommendation], [Open] and
  [Research] in the Product Brief are meaningful. Do not silently convert
  recommendations, assumptions or open questions into confirmed requirements;
  changes to confirmed scope require Product Owner approval.
- **Historical material is not guidance.** `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`
  is retained unchanged for provenance. Do not edit it to reflect later
  decisions.
- **Track open work explicitly.** Product-level decisions (OD1–OD14),
  assumptions (A1–A4) and research topics (R1–R10) stay tracked in the Product
  Brief §15 until resolved and recorded in the appropriate authoritative
  document or ADR.
- **Stable identifiers.** Reference objectives (O1–O12), scenarios (S1–S12),
  capabilities (F1–F19), modules (M1–M14), decisions, research topics and
  future catalog concept IDs rather than duplicating their text.
- **Documented decisions.** Significant architecture and technology decisions
  belong in ADRs once that phase begins; unresolved matters must not be
  recorded as accepted.
