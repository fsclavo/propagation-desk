# PD-EVID-001 — Evidence Framework Discovery and Outline

> **Task:** `PD-EVID-001` — Evidence framework discovery and outline  
> **Epic:** EPIC-02 — Scientific Evidence Framework  
> **Priority:** P2  
> **Status:** Execution completed 2026-12-28 — submitted in `REVIEW` for Product Owner approval of the outline; **not `ACCEPTED`** (only the Product Owner accepts deliverables).  
> **Authorization:** Product Owner instruction “vamos con 1 y 2, en ese orden” on 2026-12-28 (Family 02 `PD-F02-001` first, then EPIC-02 discovery `PD-EVID-001`).  
> **Dependencies:** `PD-F01-012` — accepted 2026-12-28 (Family 01 template/handoff); Family 02 draft `PD-F02-001` executed 2026-12-28 (in `REVIEW`) used as additional pilot learning but not accepted.  
> **Deliverable:** This discovery/outline/gap analysis and drafting plan for the planned `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`. This task does **not** create the framework document or final framework rules.  
> **Authority:** `docs/PRODUCT_BRIEF.md` (Draft for Product Owner Approval); `docs/PROPAGATION_CATALOG.md` v1.0 (canonical taxonomy/IDs/linked entities/CAP methodology/status vocabularies/source governance); `docs/README.md` (documentation index/ownership); `AGENTS.md`; `docs/PROJECT_BACKLOG.md` §D.6 and §F. No authoritative document was modified by this task.

## 1. Purpose and boundary of this task

This task reviews the existing authoritative baseline — the Product Brief requirements, the Catalog's minimal evidence/status methodology, the Family 01/02 pilot learnings and Phase 2.3 source-verification limitations — and proposes:

1. a reviewable **planned outline/scope** for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (to be executed later under `PD-EVID-002`);
2. a **gap analysis** identifying what the Catalog/Product Brief do not yet define in detailed evidence/validation governance;
3. a **drafting plan** for `PD-EVID-002` and the subsequent independent review/acceptance path (`PD-EVID-003`).

Out of scope: creating `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; defining final validation rules/metrics/statuses in this task; modifying Catalog `MET` definitions, `CON-*` taxonomy, `EVD`/`MOD` records or source register; creating any `SIG`/`OBS`/`MOD`/`EVD`/`MET` instance records; selecting implementation/providers/stack; approving product decisions; claiming validation of any concept.

## 2. Inputs reviewed

- **Product Brief:** §0.2 companion document authority; §4.4 independent capability and evidence statuses (six facets); §5/§6 complex paths/domain scope; §8 semantic classes (Prediction, Observation, Detection, Comparison/assessment, Explanation) and cross-cutting requirements; §10 education; §14 principles/constraints; §15 assumptions/open decisions/research topics (especially R2 scientific reference baseline, R5 validation feasibility, R8 uncertainty representation; OD7 approval of evidence vocabulary/validation policy).
- **Catalog v1.0:** §1.3 authority/non-equivalence; §4.1–4.4 linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`) and the explicit delegation boundary to the planned framework; §7 five value-origin/evidence classes and category-5 caveats; §8 capability assessment methodology (`CAP-*`, assessment record, status use, worked separation examples); §9 independent status vocabularies (`EVIDENCE-*`, `IMPL-*`, `INTEGRATION-*`, `RUNTIME-*`, mapping to Product Brief six facets); §11 scientific uncertainties; §12 source/version register; §13.2 source/citation integrity and §13 governance; planned Family 07 scope.
- **Documentation index:** `docs/README.md` row and planned-document definition for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`.
- **Family 01 pilot (accepted v0.4, `PD-F01-012`):** `PD-F01-002` template/QA conventions; all 30 Family 01 entries have 240 `EVIDENCE-NOT-ASSESSED` cells; G-01–G-13 remain open; no `MOD`/`EVD` records created; source-verification limitations and targeted-clause-vs-full-text clarity lessons (R-02); review/acceptance history `PD-F01-011`/`PD-F01-013`/`PD-F01-012`/OpenCode independent review.
- **Family 02 draft (v0.1, `PD-F02-001`, `REVIEW`):** 24 concepts, 192 `EVIDENCE-NOT-ASSESSED` cells, 20 source keys, F02-G-01–F02-G-14 open, metadata-only source verification in `PD-F02-001`; reinforces the need for explicit evidence/verification-scope vocabulary and separation of source claims vs validation claims.
- **Phase 2.3.5/2.3.6/2.3.7/2.3.8 records (historical):** source-verification limits, scoped validation claims, no invented confidence/validation; Product Owner acceptance of Catalog not recorded separately (backlog §K).
- **OpenCode operational governance:** `AGENTS.md` (“Authoring, QA and independent review”); backlog §D.6; `docs/INDEPENDENT_REVIEW_TEMPLATE.md` (review report/verdict vocabulary is distinct from Product Owner acceptance).

## 3. Existing baseline that the framework must not duplicate or contradict

The planned framework must inherit, not redefine, these existing authoritative elements:

- **Catalog taxonomy/IDs:** six dimensions, stable `CON-*` IDs, `SIG`/`OBS`/`MOD`/`EVD`/`MET` namespaces, `CAP-*` capability IDs, typed relationships, path architecture, provenance categories and status vocabularies remain Catalog-owned. The framework defines detailed validation/evidence governance **within** those structures (Catalog §4.4).
- **`MET` vs validation metrics:** `MET-*` link/reception metric definitions/boundaries belong to Catalog §4.2; validation metric definitions (how a claim is evaluated/validated) belong to the planned framework. Do not create or redefine `MET-*` in the framework.
- **Five provenance classes:** category 1 direct measurement; 2 scaled/interpreted measurement parameter; 3 derived quantity; 4 model-generated estimate; 5 reported/decoded operational observation. Category 5 is not calibrated measurement (WSPR/RBN/PSK Reporter/operator reports/QSO logs); absence of spots/reports never implies absence of propagation (Catalog §7; Product Brief §4.4/§8).
- **Status separation:** `EVIDENCE-*` capability assessment status (Catalog §9.1), `IMPL-*` implementation maturity, `INTEGRATION-*` provider integration status, `RUNTIME-*` availability/freshness and Catalog knowledge status (`Established`/`Research-pending`/`Provisional`/`pending`) are independent and must not be inferred from one another. The framework may define detailed rules for applying `EVIDENCE-*`/`EVD`/validation claims, but must not collapse these vocabularies.
- **Six independent product facets:** catalog inclusion, explanation availability, observation capability, event-detection capability, prediction capability, scientific validation (Product Brief §4.4); validation applies to a specified claim/method/scope/date, never a global concept badge.
- **Evidence-class separation:** prediction, observation, detection, comparison/assessment and explanation remain distinct; no silent conversion; missing data shown as missing/not assessed.
- **Source governance:** canonical §12 source keys/roles (`direct`, `context`, `model`, `pending`) and source update/citation rules remain Catalog-owned; the framework defines detailed citation/evidence review/validation-claim rules without silently changing source keys/roles/statuses.
- **Validation claim discipline:** every claim scoped to claim text, method/provider/version, scope (bands, regions, path types, time horizon, metrics), inputs/assumptions, date, evidence and limitations; no fabricated numeric confidence/accuracy/validation badges; service-model applicability is not amateur-radio validation.
- **Review/acceptance separation:** independent review (OpenCode-default per AGENTS/§D.6; external optional only by Product Owner request) produces findings/verdicts; only the Product Owner accepts tasks/documents/decision records. This operational governance is not replaced by the framework.

## 4. Pilot learnings and gaps to address

### 4.1 Pilot learnings (Family 01/02)

- All capability cells in Family 01 (240) and Family 02 (192) remain `EVIDENCE-NOT-ASSESSED`; no capability assessment method has yet been applied to family entries.
- No `MOD-*`, `EVD-*`, `SIG-*` or `OBS-*` instance records exist in Catalog v1.0; family documents correctly avoid inventing them.
- Source-verification limits need precise labels: Family 01 R-02 showed that “full-text verification record” can overstate targeted clause inspection; future framework should define verification-scope terms and evidence records that distinguish metadata-only, targeted clause/scope inspection, and exhaustive/complete verification.
- Review/QA separation works best when author QA, remediation, independent review and Product Owner acceptance are traceable separately; Family 01 source limitations (G-01) remained open rather than being silently closed.
- Family 02 metadata-only draft (F02-G-01) and source-clause limits reinforce the need for explicit verification-status metadata and honest limits in evidence records.
- Family 01 R-01/R-02 and IR-01/IR-02 show that editorial wording can affect interpretation of evidence; framework should define precise terminology for verification scope, evidence sufficiency and claim status.
- Family 01/02 template conventions provide reusable fields for applicability, sources, education and capability cells; framework rules must fit those fields, not force family rework.

### 4.2 Gap analysis (what is not yet defined in detail)

| Gap ID | Gap in existing baseline | Where detailed governance is needed |
| --- | --- | --- |
| EVID-G-01 | No detailed vocabulary/levels for evidence sufficiency vs validation claim status beyond Catalog minimal `EVIDENCE-*` and EVD fields | Framework evidence levels/status semantics and relationship to `EVIDENCE-*`/EVD |
| EVID-G-02 | No detailed source hierarchy/credibility, independence and disagreement-handling rules | Framework source/citation integrity policy (building on Catalog §13.2) |
| EVID-G-03 | No defined validation claim lifecycle (proposal, evidence package, review, approval, scope, expiry/revalidation, retraction/supersession) | Framework claim-approval governance and EVD workflow |
| EVID-G-04 | No detailed uncertainty/confidence representation rules (provider-supplied vs derived vs absent; no fabricated scores) | Framework uncertainty/confidence semantics |
| EVID-G-05 | No detailed comparison/assessment matching, eligibility, sparsity/bias and agreement/disagreement/insufficient/not-comparable criteria | Framework comparison criteria |
| EVID-G-06 | No validation metric definitions or rules for choosing claim-specific metrics (distinct from `MET-*`) | Framework validation metric definitions/procedures |
| EVID-G-07 | No explicit verification-scope vocabulary distinguishing metadata-only, targeted clause/scope, and exhaustive verification | Framework evidence record and source-inspection terminology |
| EVID-G-08 | No detailed rules for applying `CAP-*` cells/`EVIDENCE-*` statuses with scope, reviewer/date, expiry/review cadence and evidence links | Framework capability-assessment application rules in coordination with Catalog §8/§9 |
| EVID-G-09 | No detailed scientific review/citation/reviewer-independence policy for validation claims (separate from task review workflow) | Framework scientific review workflow and citation policy |
| EVID-G-10 | No defined rules for scoped validation of prediction vs observation/detection/comparison/explanation classes and their non-conversion | Framework class-specific evidence requirements and presentation rules |
| EVID-G-11 | No explicit handoff/coordination protocol with Family 07 (`SIG`/`OBS`/`MOD`/`EVD`/`MET`/`CAP` records and source versions) | Framework–Family 07 coordination section |
| EVID-G-12 | No detailed rules for validation claims about complex/moving/multi-segment/astronomical-body/time-dependent paths and evidence scoping to path/segment/volume/time interval | Framework scope/applicability and complex-path evidence rules |
| EVID-G-13 | Open product/research decisions R2, R5, R8 and OD7 lack an explicit evidence decision log/approval route in the planned framework | Framework open-decisions/research register and drafting plan |

## 5. Proposed outline/scope for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`

The framework (to be drafted under `PD-EVID-002`) should contain the following sections. Proposed section numbers are indicative; final structure requires Product Owner approval of this outline.

1. **Purpose, authority, scope and boundaries**
   - Own: detailed evidence vocabulary, validation scope, method/data quality rules, uncertainty/confidence semantics, comparison criteria, citation/review policy, detailed validation procedures, evidence levels, validation metric definitions, review workflow, claim-approval rules.
   - Do not own: Catalog taxonomy/IDs/`CON-*`/`SIG`/`OBS`/`MOD`/`EVD`/`MET`/`CAP` definitions, source register updates, product scope/principles, family-specific entries, provider contracts, implementation/architecture.
   - Relation to Product Brief §4.4/§8, Catalog §4.4/§7/§8/§9/§13, Family documents, Family 07, Provider Integration, Technical Discovery.
2. **Core definitions and evidence vocabulary**
   - Keep Prediction/Observation/Detection/Comparison/Explanation distinct; define terms precisely within existing Catalog vocabularies; distinguish evidence, source, claim, method/model, validation, verification, uncertainty, confidence, quality, freshness, coverage, limitations.
   - Define verification-scope vocabulary (e.g., metadata/register only; targeted clause/scope inspection; exhaustive/complete inspection) as proposed terminology, without claiming an ITU/source verification result.
3. **Validation claim model and scope dimensions**
   - Claim identity/text, linked `CON-*`/`MOD-*`/`EVD`, method/version, source/version/date, applicability dimensions (bands/frequencies, path architecture/geometry, region/geomagnetic context, time horizon/time windows, environment/weather/space-weather conditions, inputs/assumptions), metric(s), evidence class/provenance, independence, limitations, reviewer/date, status.
   - Complex/moving/multi-segment/volume/astronomical-body/time-dependent path scope: claim applies to whole path/segment/region-volume/time interval as declared; no implicit generalization.
4. **Evidence sources, citation integrity and verification scope**
   - Source types/credibility (peer-reviewed, standards/ITU-R, official operational products only for own scope, technical references), primary vs secondary, version/date/status/URL/DOI identity, terms/licensing link.
   - Independence, conflicts of interest, disagreements/alternative definitions; do not force false consensus.
   - Verification scope/metadata (metadata-only vs targeted vs exhaustive; record inspected clauses/annexes/equations; avoid overclaiming “full-text”).
5. **Evidence levels / validation statuses and `EVD` governance**
   - Proposal for scoped evidence/validation statuses consistent with Catalog `EVIDENCE-*`/EVD (distinguish claim-level validation status from capability-cell status and knowledge status).
   - `EVD` record fields and lifecycle: proposal, evidence package, review, approval/conditional approval/rejection, scope/date, review cadence/expiry/revalidation, supersession/retraction, linkage to `MOD`/`CON`/`CAP`.
   - No `EVD`/`MOD` instance records created by the framework itself; Family 07 owns instance coordination.
6. **Uncertainty, confidence and quality semantics**
   - Separate availability, freshness, coverage, quality, uncertainty, confidence and limitations; provider-supplied vs derived vs absent/unknown; no fabricated numeric confidence; how to display absent uncertainty; ensemble/model disagreement; calibration/bias; no silent averaging.
7. **Method and data quality rules**
   - Model scope/version/inputs/assumptions/limitations; model type vs capability; empirical/statistical/climatological/nowcast distinction; service-design vs amateur-use suitability.
   - Observation quality, processing lineage, category-5 bias/caveats, missing data, spatial/temporal resolution, calibration, reproducibility/snapshot provenance (inputs, provider versions, geometry, time windows).
8. **Comparison and assessment criteria**
   - Matching rules, eligibility, sparsity/bias, uncertainty handling; outcomes agreement/disagreement/insufficient evidence/not comparable; provider disagreement shown not averaged; no universal propagation score.
9. **Validation metric definitions and procedures** (distinct from Catalog `MET-*`)
   - How validation metrics are defined per claim/scope, metric naming (framework-owned), computation/aggregation rules, validation samples, independence, skill/error measures, thresholds/decision criteria only when justified by method/evidence (no invented universal thresholds).
   - Explicit separation from `MET-*` link/reception metrics.
10. **Scientific review, citation and claim-approval workflow**
    - Proposal/evidence package, author/QA separation, independent review (OpenCode-default per AGENTS/§D.6; external review optional only on Product Owner request), finding/severity handling, claim approval/conditional/rejection, reviewer identity/date/independence, scope/limitations record.
    - Only Product Owner approves claims/documents/policy; reviewer verdicts are not acceptance; change-control and revalidation.
11. **Capability assessment application rules (coordination with Catalog §8/§9)**
    - How `CAP-*` cells reference `EVD`/`MOD`/`OBS`/`SIG`, scope and `EVIDENCE-*` status; reviewer/date; no inference from catalog inclusion/model availability; default `EVIDENCE-NOT-ASSESSED`; separate `IMPL-*`/`INTEGRATION-*`/`RUNTIME-*`; `EVIDENCE-NOT-APPLICABLE` explanation.
12. **Evidence presentation and product implications**
    - Required presentation at point of use/exports/snapshots for each evidence class; provenance, time/units/coordinates, status, limitations; missing data shown as missing/not assessed; accessibility/text alternatives; no equivalence badges; teaching explanations distinguished from live predictions; comparison presentation.
13. **Coordination and boundaries with other planned/documents**
    - `docs/catalog/07-observations-models-and-evidence.md`; Family documents; `docs/PROVIDER_INTEGRATION.md` (provider contracts/due diligence not duplicated); `docs/TECHNICAL_DISCOVERY.md` (MVP feasibility evidence); `docs/FUNCTIONAL_SPECIFICATION.md`/architecture (when created); Catalog source register changes via Catalog governance.
14. **Open questions, decisions and research register**
    - Track R2/R5/R8/OD7-related questions; evidence policy decisions needing Product Owner approval; unresolved issues must not be silently resolved.

## 6. Scope coverage cross-check (README/Product Brief requirements)

| Required scope item (README/Product Brief) | Planned framework section | Status in this outline |
| --- | --- | --- |
| Evidence vocabulary | §2, §5 | Covered; wording/statuses need PO approval before drafting |
| Validation scope | §3, §9 | Covered |
| Method and data quality rules | §7 | Covered |
| Uncertainty/confidence semantics | §6 | Covered; R8 research input needed |
| Comparison criteria | §8 | Covered |
| Scientific review and citation policy | §4, §10 | Covered |
| Detailed validation procedures | §9, §10 | Covered; procedures to draft in PD-EVID-002 |
| Evidence levels | §5 | Covered; exact levels/statuses to be decided with PO |
| Validation metric definitions (distinct from Catalog `MET`) | §9 | Covered; no `MET` redefinition |
| Review workflow | §10 | Covered; aligns with OpenCode-default review governance |
| Claim-approval rules | §5, §10 | Covered; PO-only approval |
| Boundary with Catalog minimal methodology/Family docs/Provider Integration/Technical Discovery | §1, §11, §13 | Covered |
| Source verification scope terminology | §2, §4 | Covered; addresses Family 01/02 lessons |
| Open questions/limitations | §14 | Covered; no invented validation rules/results |

## 7. Drafting plan for `PD-EVID-002`

1. Product Owner reviews/approves this outline (and resolves/authorizes any decision on evidence levels/status vocabulary scope before drafting).
2. `PD-EVID-002` drafts `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` within approved scope, using this outline, Product Brief, Catalog v1.0, Family 01/02 pilot learnings and OpenCode review governance.
3. Author QA/structural validation in `PD-EVID-002` (cross-reference/scope/Markdown/link checks; no invented validation results; explicit open questions and limitations).
4. `PD-EVID-003` independent review in a separate OpenCode session using `docs/INDEPENDENT_REVIEW_TEMPLATE.md` and backlog §D.6; findings remediation/registration as authorized; Product Owner explicit acceptance/remediation decision.
5. Update `docs/README.md`/`docs/PROJECT_BACKLOG.md` and relevant coordination notes when the framework is accepted; do not mark framework accepted in advance.

**Dependencies/inputs needed before or during drafting:**
- Product Owner decisions/clarifications: exact framework status/level vocabulary; how validation levels map to Catalog `EVIDENCE-*` without redefining it; whether framework defines new `EVD` workflow statuses/fields vs Catalog entity fields; evidence review cadence/revalidation policy; how validation metrics are named/scoped.
- Research inputs (Product Brief R2/R5/R8/OD7): credible source policy/evidence requirements, validation feasibility/methods, uncertainty representation; no invented conclusions.

## 8. Verification and QA

- Reviewed Product Brief §4.4/§8/§15, Catalog §4.4/§7/§8/§9/§13 and README planned scope; mapping table in §6 covers all listed scope items.
- No authoritative documents were modified; no `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` created; no `EVD`/`MOD`/`SIG`/`OBS`/`MET` instance records created; no Catalog `MET` definitions changed; no validation rules/results invented.
- Markdown headings/tables/links checked; references point to existing documents (`docs/README.md`, `docs/PRODUCT_BRIEF.md`, `docs/PROPAGATION_CATALOG.md`, Family 01/02 documents and reports).
- Limitations: this is a discovery/outline, not final framework content; open questions in §4.2/§7/§14 and Product Owner decisions remain unresolved; no independent review of this outline is required by task scope, but Product Owner approval is required before `PD-EVID-002` drafting.

## 9. Review status and handoff

- **Status:** Submitted in `REVIEW` 2026-12-28; Product Owner approval of the outline is pending. `PD-EVID-002` remains `BACKLOG` and requires explicit authorization after outline approval.
- **Files:** Created this document only (plus backlog/README bookkeeping for task `PD-EVID-001` status/execution output in this change); no other files modified.
- **Next:** Product Owner reviews this outline; if approved, authorizes `PD-EVID-002`; if changes requested, records them in backlog before drafting.
