# PD-F01-002 — Family 01 Document Skeleton, Entry Template and Conventions

> **Task:** `PD-F01-002` — Family 01 document skeleton, entry template and evidence/applicability conventions  
> **Epic:** EPIC-01 — Propagation Family Documents  
> **Status:** Execution completed 2026-12-23 — **ACCEPTED by Product Owner 2026-12-23** (recorded in `docs/PROJECT_BACKLOG.md`; OpenCode did not self-accept).  
> **Date:** 2026-12-23  
> **Authorization:** Product Owner authorized starting `PD-F01-001` and `PD-F01-002` in the session instruction following the backlog proposal.  
> **Acceptance note:** Statements below describing review/remaining work reflect execution-time status; subsequent Product Owner acceptance and authorization for `PD-F01-003`–`PD-F01-007` are recorded in `docs/PROJECT_BACKLOG.md` §B.4.
> **Basis:** `docs/PROPAGATION_CATALOG.md` §2.3, §10.1–§10.4, §13.2–§13.4; `docs/PRODUCT_BRIEF.md` §4.3–§4.4; `docs/PROJECT_BACKLOG.md`; Phase 2.3.7/2.3.8 verification limitations. This is a template/skeleton proposal only; no Family Document, scientific content, taxonomy or source-role change was made.

## 1. Purpose and boundaries

This output provides:

1. A proposed Family 01 document skeleton at the planned path `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (not created by this task).
2. A per-concept entry template covering all Catalog §10.4 and Product Brief §4.3/§4.4 fields.
3. Evidence/source/status, applicability and education conventions for Family 01 and the pilot handoff to Families 02–07.
4. A Family 01 QA and review checklist.

**Out of scope:** Creating or populating the Family 01 document; drafting concept definitions/applicability facts; adding citations/sources as confirmed; modifying Catalog/Product Brief; creating `SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; choosing implementation technology or scope; starting other families.

## 2. Family 01 document skeleton (proposed)

The future document should use this reviewable structure:

1. **Front matter**
   - Title/status (`Draft for review` / version/date), authority and relationship to `docs/PROPAGATION_CATALOG.md` (canonical taxonomy/IDs/rules) and `docs/PRODUCT_BRIEF.md` (product scope/principles); link to `docs/README.md`.
   - Scope: Family 01 = 30 canonical concepts; explicit exclusions (no redefinition of Catalog IDs/taxonomy; detailed validation governance belongs to future `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; implementation/providers out of scope).
   - How to read: evidence/status vocabulary, source-role labels, applicability four-way separation, notation/IDs and caveats.
   - Known limitations: full-text verification limitation, pending concepts/sources, regional/band-plan uncertainty, not scientific validation.
2. **Concept index and coverage**
   - Complete 30-ID table mapped to five work-package groups (or a single canonical order matching Catalog §10.2), with role/status summary and cross-links to entries.
   - Explicit statement that the 30 IDs are quoted unchanged from Catalog §10.2 and counted once.
3. **Concept entries grouped for readability** (all 30 canonical IDs once):
   - 3.1 Geometry and propagation baseline (6 IDs: `CON-FREE-SPACE`, `CON-LINE-OF-SIGHT`, `CON-FRESNEL-ZONE`, `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE`, `CON-EFFECTIVE-EARTH-RADIUS`).
   - 3.2 Guided waves and fundamental mechanisms (9 IDs: `CON-GROUND-WAVE`, `CON-SURFACE-WAVE`, `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`).
   - 3.3 Ground, terrain, near-ground and vegetation (6 IDs: `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-NEAR-GROUND-PROPAGATION`, `CON-VEGETATION`, `CON-VEGETATION-ATTENUATION`).
   - 3.4 Built environment, shielding and obstacles (5 IDs: `CON-BUILT-ENVIRONMENT`, `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN`).
   - 3.5 Sea surface, coupling and beam effects (4 IDs: `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-BEAM-SPREADING`, `CON-ANTENNA-MEDIUM-COUPLING`).
4. **Cross-concept relationships and boundaries**
   - Typed relationships with canonical IDs (e.g., free-space/LOS/radio-horizon/curvature/effective radius distinctions; ground-wave/surface-wave; reflection/diffraction/scattering/absorption; terrain/clutter vs passive-object architecture; sea-surface scope/deferral; general mechanisms vs effects/attenuation).
   - Explicit conflict/disagreement/terminology notes; do not force consensus.
5. **Source and evidence summary**
   - Canonical source key table/role usage; source-version/access limitations; full-text verification status notes; pending/provisional entries; new sources only with full record if approved.
6. **Capability/evidence status matrix**
   - Per concept (`CON-*`) × `CAP-*` cells; default `EVIDENCE-NOT-ASSESSED` unless reviewed evidence exists; separate implementation/provider/runtime facets and `MET` boundaries as applicable.
7. **Applicability overview**
   - Four-way applicability (physical frequency, typical operating, amateur allocations/band plans/regional differences, model validity/limits) plus geography/geomagnetic/time/environmental conditions; explicit “not a physical boundary” notes for model ranges.
8. **Open research questions and limitations**
   - Family 01 gaps (e.g., near-ground pending direct source, terrain scope, sea-surface deferral, model/representation limitations) and source-access limitations.
9. **Education notes**
   - Layered explanations (plain language → accessible science → technical detail), diagrams/tables, misconceptions, distinction between teaching simplifications and live predictions; references/review metadata.
10. **References and source register**
    - Canonical §12 keys/URLs/versions/status/scope/limitations used; new sources only if separately verified/approved; full-text verification note.
11. **Review and change record**
    - Author/reviewer/date, open comments, disposition of findings, version/amendment log; Product Owner acceptance status distinct from independent review.
12. **Appendix (optional): glossary/abbreviations and coverage/QA evidence** — only if useful; no placeholder claims.

## 3. Per-concept entry template

Every canonical concept entry should include the following sections. Fields that cannot be supported must state the limitation/pending status rather than being filled by invention.

```markdown
### `CON-<ID>` — <Preferred name>

- **Catalog identity:** `concept_id`; `id_status`; preferred English name; aliases/abbreviations;
  prior working labels/link to Catalog.
- **Roles / dimensions:** Catalog role set (`MECH`, `PHEN`, `MODE`, `GEOM`, `PATH`, `MED`,
  `ENV`, `EFF`) and canonical relationships (typed vocabulary and target IDs).
- **Definition and physical explanation:** definition within Catalog scope; physical
  basis (where applicable); explicit boundary/contrast with confusable concepts.
- **Applicability (four-way separation):**
  1. **Physical frequency applicability:** supported only where verified; unknown/not
     established where evidence is insufficient.
  2. **Typical operating frequency ranges:** source-backed ranges or explicit unknown.
  3. **Amateur allocations and regional/national band plans:** reference IARU/national
     regulators where relevant; note regional differences; do not invent exact limits.
  4. **Model validity/applicability ranges and limitations:** per model/source; never
     presented as physical boundaries.
- **Geographic, geomagnetic, temporal and environmental conditions:** latitudinal/
  geomagnetic context, solar/seasonal/diurnal/weather/space-weather conditions; unknown
  where not established.
- **Media and environmental drivers:** linked `MED`/`ENV` concept IDs; source scope limits.
- **Observables and signatures:** `SIG-*`-style observable descriptions/IDs (seed only
  where canonical) and measurement basis; no invented instrument/data claims.
- **Observation methods and provenance:** possible `OBS`-type methods, provenance category
  (1–5), calibration/processing lineage, bias/sparsity/coverage caveats.
- **Detection possibilities:** `CAP-DETECTION`-level assessment only if documented method/
  evidence exists; method/version, false-positive caveats; otherwise not assessed.
- **Models and prediction methods:** model/method names/source keys, scope, inputs,
  assumptions, validity limits, service-vs-amateur suitability; no validation claim
  without scoped evidence.
- **Capability assessment cells:** for `CAP-GEOMETRY`, `CAP-PHYSICAL`, `CAP-STATISTICAL`,
  `CAP-NOWCAST`, `CAP-DETECTION`, `CAP-OBSERVATION`, `CAP-VALIDATION`, `CAP-EDUCATION`:
  explicit status (`EVIDENCE-*`; default `EVIDENCE-NOT-ASSESSED` unless reviewed),
  scope, evidence/limitations, reviewer/date.
- **Source references and role labels:** canonical §12 source keys with roles
  (`direct`, `context`, `model`, `pending`); version/date/scope/limitations; public-
  excerpt/full-text verification flag; `pending`/research gaps where adequate support
  is absent.
- **Knowledge status and limitations:** established/scope-limited/provisional/
  research-pending/contested status consistent with Catalog; explicit scope limits.
- **Education notes:** plain-language summary, accessible explanation, technical detail;
  misconceptions; distinction of teaching simplifications from live predictions;
  diagrams/tables/accessible alternatives.
- **Open questions:** unresolved scientific/terminology/applicability questions; no
  forced closure.
- **Review metadata:** author/reviewer/date, review status, sources checked/limited.
- **Implementation/provider/runtime fields (separate):** keep separate and do not
  infer them from scientific/capability status; record only when applicable under
  the future governance documents.
```

### 3.1 Template rules

- **Do not change Catalog taxonomy/IDs:** quote canonical `CON-*` IDs/names/roles/statuses; any proposed taxonomy/source/status change is raised as a separate backlog item, not silently edited in the Family Document.
- **Do not duplicate Catalog definitions:** reference canonical concept IDs and expand detail within the Catalog scope; avoid conflicting definitions.
- **No unsupported claims:** unknown/unavailable/not-assessed must remain explicit; never fabricate ranges, mechanisms, data, citations or validation.
- **Keep evidence classes and status facets distinct:** prediction, observation, detection, comparison, explanation; capability status; implementation/provider/runtime status.

## 4. Evidence, source and status conventions

1. **Canonical source discipline:** use only Catalog §12 keys with canonical roles (`direct`, `context`, `model`, `pending`). If a new source is proposed, record complete source identity (title, institution/author, version/date/status, URL/DOI, scope, limitations) and obtain approval under Catalog governance before treating it as registered.
2. **Role discipline:** `direct` requires source support matching the actual definition/scope (standards/peer-reviewed literature, or narrowly scoped official operational product/ephemeris documentation only for its own outputs); `context` is background/terminology/application; `model` is model applicability/algorithm/limitation; `pending` marks missing adequate source. Never relabel context/model as direct merely to satisfy `Established`.
3. **Knowledge status alignment:** `Established` requires at least one genuine `direct` supporting the stated scope; `Scope-limited` is a qualifier, not automatic validation; `Provisional`/`Research-pending` preserved for unresolved boundaries or evidence gaps; mixed-scope entries state Established and research-pending aspects separately.
4. **Full-text limitation:** cite whether support comes from primary full text, public excerpt or metadata/register only; never claim full-clause verification that did not occur. Catalog/Phase 2.3.7/2.3.8 verification limitations must be carried into entry notes and references.
5. **Capability/evidence statuses:** separate `EVIDENCE-*` status from `pending`/`research_pending` and `EVIDENCE-NOT-ASSESSED`; default to `EVIDENCE-NOT-ASSESSED` where no review was done; never infer capability/validation from catalog inclusion or model availability.
6. **Source-version/date discipline:** record versions/dates and access/verification limits; identify changed standards/limitations; do not silently update source claims.
7. **No validation inflation:** do not convert observations/operational products/model outputs into physical mechanism proof or amateur-radio validation; no universal numeric scores or confidence values without documented method.

## 5. Applicability and frequency conventions

- Always use the four-way separation from Catalog §10.4 and Product Brief §4.3:
  1. physical frequency applicability;
  2. typical operating frequency ranges;
  3. amateur allocations and regional/national band-plan differences;
  4. model validity/applicability ranges and limitations.
- Explicitly label model/recommendation frequency ranges as model scope, not physical boundaries (e.g., P.684-8 below ~150 kHz representation, P.2109-2 80 MHz–100 GHz statistical model, P.2108-2 30 MHz–100 GHz statistical model, P.2146-0 ≤100 GHz/0.5–25 m/s/non-grazing).
- Do not invent exact ranges; write “not established in verified sources / research required” where support is absent.
- Record geographic/geomagnetic context, solar/seasonal/diurnal/weather/space-weather and environmental/site conditions separately from frequency.
- Distinguish typical amateur use from model-range scope and from station/site-specific applicability.
- Preserve cross-family boundaries (e.g., sea-surface deferral to Family 02 per Catalog row; terrain/clutter vs passive-object architecture; ground-wave/surface-wave distinction).

## 6. Education and accessibility conventions

- Provide layered depth: plain-language summary, accessible scientific explanation, technical detail; use consistent canonical terminology and IDs.
- State assumptions, scope, uncertainty and limitations; distinguish simplified teaching models from live predictions/observations and validated claims.
- Include diagram/table descriptions and non-visual alternatives; do not encode meaning by color alone.
- Link citations/review metadata; no promotional or invented claims; note open questions/misconceptions.
- Accessibility and Markdown readability: valid headings, tables, alt/descriptions where applicable, links resolving; no raw unsupported data.

## 7. Family 01 QA and review checklist

### 7.1 Coverage and authority

- [ ] All **30 Family 01 canonical IDs** from Catalog §10.2 appear exactly once as primary entries; no omitted/extra/duplicated IDs.
- [ ] Names/aliases/roles/knowledge statuses match Catalog or have an explicitly approved change record (none expected in Family 01 authoring).
- [ ] No taxonomy dimensions, stable IDs, definitions or source roles were changed without separate governance.
- [ ] Family Document links to Catalog/Product Brief/README correctly; no claimed existence of uncreated planned documents/implementations.

### 7.2 Sources and evidence

- [ ] Every concept entry has canonical §12 source keys and roles; every key resolves; no unknown/invented source.
- [ ] `Established` entries have genuine direct support for their stated scope; pending/provisional/scope-limited entries are preserved.
- [ ] `pending`, `research_pending` and `EVIDENCE-NOT-ASSESSED` are distinct and correct.
- [ ] Source versions/dates/scope/limitations and full-text/public-excerpt/metadata-only verification state are recorded.
- [ ] No unsupported validation/accuracy/amateur-suitability claims; no inferred validation from catalog inclusion/model availability.
- [ ] No new source key is treated as registered without complete record and approval.

### 7.3 Applicability and content

- [ ] Four-way applicability separation is explicit for every concept where applicable; model ranges not presented as physical boundaries.
- [ ] Geographic/geomagnetic/temporal/environmental context and regional/band-plan differences are explicit where applicable.
- [ ] Cross-concept boundaries/relationships are correct (geometry distinctions; ground/surface wave; reflection/diffraction/scattering/absorption; terrain/shielding; sea-surface scope).
- [ ] Named pending/scope-limited entries (e.g., `CON-NEAR-GROUND-PROPAGATION`, `CON-TERRAIN`, `CON-SEA-SURFACE`, model-dependent/empirical entries) retain their limitations.
- [ ] Education layers/accessibility alternatives present; misconceptions separated from established content.

### 7.4 Capability and review

- [ ] Capability cells include all `CAP-*` assessments; unassessed cells explicitly `EVIDENCE-NOT-ASSESSED`; no invented evidence/confidence scores.
- [ ] Reviewer/date, status, limitations and open questions recorded; independent review distinct from Product Owner acceptance.
- [ ] Implementation/provider/runtime fields remain separate and are not inferred from scientific/capability status.
- [ ] Markdown links/tables/heading structure valid; diff limited to authorized Family Document/output files.
- [ ] Product Owner acceptance decision explicitly recorded; OpenCode does not self-accept.

## 8. Pilot handoff requirements for Families 02–07

Before later family work is authorized, Family 01 should yield:

- An approved-per-Product-Owner template/skeleton after `PD-F01-012`.
- Verified conventions for source/evidence statuses, four-way applicability, capability/evidence cells, education and review metadata.
- A list of Family 01 decisions/limitations that may require template refinement; do not blindly generalize Family 01 scientific content to other families.
- Explicit backlog updates: only after `PD-F01-012` may Family 02–07 development tasks become eligible for review/refinement; their initial statuses remain `BACKLOG` until authorized.

## 9. Execution report

- **Deliverable:** This template/skeleton and conventions report (`docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md`).
- **Modified files:** Created this report; updated `docs/PROJECT_BACKLOG.md` task status to `REVIEW` and added execution output reference; updated `docs/README.md` index entry. No Catalog, Product Brief, Family Document, taxonomy, source or historical audit file changed.
- **QA performed:** Cross-checked template against Catalog §10.4 and Product Brief §4.3/§4.4; verified all 30 Family 01 IDs match the backlog coverage table; Markdown/links/tables checked.
- **Limitations:** This is a template/conventions proposal, not Family 01 content; no scientific definitions or source claims were drafted or independently validated. Full-text verification limitations carried forward from Catalog/Phase 2.3.7/2.3.8.
- **Remaining work:** Product Owner review/decision on template conventions (`PD-F01-002`); then authorize Family 01 work packages `PD-F01-003`–`PD-F01-007` after `PD-F01-001`/`PD-F01-002` review.
