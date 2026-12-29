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
selected. The canonical taxonomy and cross-family concept index exist as
documentation in `docs/PROPAGATION_CATALOG.md`; the Family 01 final document v0.4
(accepted by the Product Owner 2026-12-28 under `PD-F01-012`, with open research
limitations G-01–G-13) exists at
`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`; the Family 02
document exists at
`docs/catalog/02-troposphere-and-atmosphere.md` (v0.2 final accepted by the
Product Owner 2026-12-28 following independent review `PD-F02-002`, verdict
`APPROVED WITH MINOR FINDINGS`, and authorized editorial cleanup R-01/IN-02/IN-03;
open limitations F02-G-01–F02-G-14); the Family 03 final document v0.2 exists at
`docs/catalog/03-ionosphere.md` (accepted by the Product Owner 2026-12-28 under
`PD-F03-001`/`PD-F03-002`; independent review `PD-F03-002` v0.1 and follow-up v0.2
reports verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-03/R-04/R-05 closed; R-02
partially closed with V2-01 Minor residual recorded non-blocking, not applied;
V2-02/V2-03 informational; open gaps F03-G-01–F03-G-18); the Family 04 final
document v0.1 exists at `docs/catalog/04-transient-and-object-assisted.md`
(accepted by the Product Owner 2026-12-28 under `PD-F04-001`/`PD-F04-002`;
independent review `PD-F04-002` report delivered 2026-12-28, verdict
`APPROVED WITH MINOR FINDINGS`; R-01/R-02 Minor recorded non-blocking, not
applied; R-03 informational; open gaps F04-G-01–F04-G-13); the Family 05 final
document v0.1 exists at `docs/catalog/05-space-and-astronomical-paths.md`
(accepted by the Product Owner 2026-12-28 under `PD-F05-001`/`PD-F05-002`;
independent review `PD-F05-002` report delivered 2026-12-28, verdict
`APPROVED WITH MINOR FINDINGS`; R-01/R-02/R-03 Minor recorded non-blocking, not
applied; R-04/R-05 informational; open gaps F05-G-01–F05-G-14); the Family 06 final document v0.2 exists at
`docs/catalog/06-effects-impairments-and-metrics.md` (accepted by the Product
Owner 2026-12-29 under `PD-F06-001`/`PD-F06-002`; reviewed v0.1 baseline
SHA-256 `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`;
reviewed v0.2 editorial baseline `5a2f3ccc766fbd0d26ab574549018350131aa61880e2f6371c822962d0cb1a98`;
final accepted baseline SHA-256 `563314b4190d44358615c1af129962d198f97d0f8babdac88a26fabfb1469ee8`;
post-acceptance metadata update 2026-12-29 only, current metadata-updated
SHA-256 `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946`;
applies `PD-F06-002` R-01/R-02/R-03; R-04 metadata synchronized; R-05
informational; follow-up independent review report delivered 2026-12-29
(verdict `APPROVED`; V2-01 informational addressed by metadata update;
R-01/R-02/R-03 closed; no v0.2 corrections required; acceptance unchanged);
open gaps F06-G-01–F06-G-16); and
the remaining family document (Family 07) is planned and not yet created.
The Scientific Evidence and Validation Framework final v0.2 (accepted by the
Product Owner 2026-12-28) exists at `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`
(`PD-EVID-002`/`PD-EVID-003` `ACCEPTED`; applies R-01–R-04 from the independent
review; §14.1 vocabularies and decisions approved; R2/R5/R8/open research
remain open).

## Document status labels

- **Existing** — present in the repository and authoritative within its stated
  scope, subject to its own status.
- **Draft for Product Owner Approval** — canonical content prepared for
  approval; status labels inside the document still distinguish confirmed
  content from recommendations, open questions and research topics.
- **Family document draft (review)** — detailed per-family draft created under
  an authorized backlog task; subject to author QA, independent review and
  Product Owner acceptance, and must remain consistent with the Catalog's
  taxonomy, IDs and rules.
- **Family document (accepted)** — final per-family document accepted by the
  Product Owner; open evidence/verification limitations remain explicit and do
  not imply scientific validation or capability assessment.
- **Planned — not yet created** — reserved document with a defined intended
  scope; it must not be treated as available.
- **Historical** — discovery/research material retained unchanged for
  provenance; not current guidance and not authoritative for new decisions.
- **Remediation record** — documentation of an audit remediation; records
  decisions and changes but is not authoritative over the canonical catalog or
  product documents.
- **Task execution output** — deliverable produced by an authorized backlog task,
  with its task status recorded in `docs/PROJECT_BACKLOG.md` (e.g. `REVIEW` or
  `ACCEPTED`); not authoritative over the Catalog, Product Brief or other
  canonical documents.
- **Project work-management source of truth** — authoritative project work
  plan and tracker (epics, stable task IDs, statuses, priorities, dependencies,
  acceptance criteria and execution governance); tracks work, not product
  requirements, taxonomy or scientific definitions.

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
| **Agent Instructions** | `AGENTS.md` | Project-wide instructions for OpenCode agents: current-stage rules, confirmed principles, evidence-class separation, provider isolation, scientific integrity, documentation governance, research requirements, authoring/QA/independent review cycle and workflow. | Existing |
| **License** | `LICENSE` | GNU General Public License v3.0 license text. Legal source for project licensing. Do not modify. | Existing |

### Product and catalog documentation

| Document | Location | Authoritative for | Status |
| --- | --- | --- | --- |
| **Product Brief** | `docs/PRODUCT_BRIEF.md` | Product vision, objectives, scope, target users and needs, usage scenarios, conceptual foundations of the propagation domain, high-level functional capabilities and product modules, product principles, constraints and non-goals, MVP philosophy and candidate directions, non-functional product requirements, and product-level open decisions and research topics. Not an implementation specification. | Existing — **Draft for Product Owner Approval** |
| **Documentation Index** | `docs/README.md` | Documentation map, source-of-truth ownership per topic, existing-vs-planned status, and documentation governance rules. | Existing |
| **Propagation Catalog v1** | `docs/PROPAGATION_CATALOG.md` | Six conceptual dimensions and classification boundaries; stable concept identifiers (`CON-*`); linked entities (`SIG`, `OBS`, `MOD`, `EVD`, `MET`); capability identifiers (`CAP-*`); typed relationships; communication path architectures; five observation provenance categories; capability assessment methodology; independent status vocabularies; cross-family concept index; scientific uncertainties; bibliography/source-version register; review/governance rules; planned family-document scopes. | Existing — **Canonical catalog baseline (v1.0)** |
| **Family 01 Document** | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` | Detailed Family 01 document for 30 canonical concepts (geometry, guided waves/mechanisms, ground/terrain/vegetation, built environment/shielding/obstacles, sea surface/coupling/beam) with applicability, source references/limitations, capability cells, education notes and open questions. v0.2 (author-QA baseline accepted 2026-12-23, `PD-F01-010`) was reviewed by `PD-F01-011` (verdict `REQUIRES CORRECTIONS`, unchanged); v0.3 applied `PD-F01-013` remediation (accepted by Product Owner 2026-12-28 after independent review verdict `APPROVED WITH MINOR FINDINGS`; 26 official ITU-R PDFs retrieved with targeted clause inspection recorded in §5.1); v0.4 applies R-01/R-02 editorial cleanup and is the **final Family 01 Document accepted by the Product Owner 2026-12-28 under `PD-F01-012`**. G-01–G-13 remain open; acceptance is not scientific validation or capability assessment. | Existing — **Family document (accepted, v0.4)** |
| **Family 02 Document** | `docs/catalog/02-troposphere-and-atmosphere.md` | Family 02 document for 24 canonical troposphere/atmosphere concepts (atmosphere/refractivity/refraction/weather; ducts/layers/trans-horizon/troposcatter; turbulence/water vapour/hydrometeors/rain/cloud/fog/solid precipitation; hydrometeor/precipitation/rain scattering, gas/cloud/rain attenuation and tropospheric scintillation). 24/24 IDs, 20 source keys, 24×8 `EVIDENCE-NOT-ASSESSED` capability cells, F02-G-01–F02-G-14 open, no Catalog changes. v0.1 accepted by the Product Owner 2026-12-28 following independent review `PD-F02-002` (`APPROVED WITH MINOR FINDINGS`, R-01 recorded non-blocking); v0.2 editorial revision applies R-01 (`realized_by`), IN-02 and IN-03 and was accepted by the Product Owner 2026-12-28. | Existing — **Family document (accepted, v0.2)** |
| **Family 03 Document** | `docs/catalog/03-ionosphere.md` | Family 03 final document v0.2 for 45 canonical ionosphere/space-weather concepts (regions/topside/plasmasphere; geomagnetic/solar drivers and magneto-ionic effects; refraction/absorption; skywave single/multi-hop, high-angle/NVIS, Es/TEP; chordal-hop/ducting/path geometries/greyline/skip zone/LDE; aurora, SID, PCA, storms, TID, ESF/EPB/FAI, ionospheric scatter/backscatter/scintillation, equatorial HF scattering, horizontal gradients). 45/45 IDs, 37 source keys, 360 `EVIDENCE-NOT-ASSESSED` capability cells, F03-G-01–F03-G-18 open, no Catalog changes. v0.1 independently reviewed by `PD-F03-002` (verdict `APPROVED WITH MINOR FINDINGS`, no Critical/Major); v0.2 applies R-01–R-05 editorially; follow-up independent review of v0.2 report delivered 2026-12-28 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-03/R-04/R-05 closed, R-02 partially closed with V2-01 Minor residual; V2-02/V2-03 informational); v0.2 accepted by the Product Owner 2026-12-28 with V2-01 recorded non-blocking, not applied (final accepted SHA-256 `40ba7631c210f09f2040150195cbc8e6529dc07a5cb42ee6d2949b8fd46aa46a`; reviewed v0.2 baseline `eb5c455442676726b7c72d59de829e214d0e91dfaebb52cffc563d45e1275699`; acceptance metadata update only; metadata-only source verification). | Existing — **Family document (accepted, v0.2)** |
| **Family 04 Document** | `docs/catalog/04-transient-and-object-assisted.md` | Family 04 final document v0.1 for 8 canonical transient/object-assisted concepts (meteor scatter; meteor trail underdense/overdense; meteoroid flux/radiant/showers; meteor forward scatter; meteor backscatter; aircraft scatter; aircraft as discrete passive object; forward/side/backscatter geometry). 8/8 IDs, 9 source keys, 4 Established + 4 Research-pending preserved, 8×8=64 `EVIDENCE-NOT-ASSESSED` capability cells, F04-G-01–F04-G-13 open, path-architecture/passive-object boundaries preserved, no Catalog changes. Independent review `PD-F04-002` report delivered 2026-12-28 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02 Minor, R-03 informational; no Critical/Major; all 11 hashes matched); v0.1 accepted by the Product Owner 2026-12-28 with R-01/R-02 recorded non-blocking, not applied (final accepted SHA-256 `9093bebd1fbbdde4cca8ecb2edf86106d1ca933d65a206a71912b85e53b96204`; reviewed baseline `243afe4cc993aa923af4f2e0f1a58ba5772168458ff9ee6ab118a96840a09f7e`; acceptance metadata update only; metadata-only source verification). | Existing — **Family document (accepted, v0.1)** |
| **Family 05 Document** | `docs/catalog/05-space-and-astronomical-paths.md` | Family 05 final document v0.1 for 9 canonical space/astronomical path concepts (satellite relay path; direct Earth-space path; airborne/HAPS path; EME; lunar-surface/near-lunar propagation; Moon; lunar reflection/scattering; lunar regolith/bedrock/exosphere; satellites/orbital objects). 9/9 IDs, 12 source keys, 6 Established-start rows including mixed-scope EME + 1 Provisional/future + 2 Research-pending preserved, 9×8=72 `EVIDENCE-NOT-ASSESSED` capability cells, F05-G-01–F05-G-14 open, EME/lunar-surface/P.2170-0/path-architecture boundaries preserved, no Catalog changes. Independent review `PD-F05-002` report delivered 2026-12-28 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02/R-03 Minor, R-04/R-05 informational; no Critical/Major; all 12 hashes matched); v0.1 accepted by the Product Owner 2026-12-28 with R-01/R-02/R-03 recorded non-blocking, not applied (final accepted SHA-256 `ba932321da58feb8fc79b8d8f1730ba5d36b8ebfaf64064dc64889ee11756465`; reviewed baseline `cc347885a6f3db75d9e9a48bc55b3e1dbeffa8b2c3293897d4bfc1ba66bc4d29`; acceptance metadata update only; metadata-only source verification). | Existing — **Family document (accepted, v0.1)** |
| **Family 06 Document** | `docs/catalog/06-effects-impairments-and-metrics.md` | Family 06 final document v0.2 for 13 canonical effects/impairments/metrics concepts (basic transmission loss; multipath; Doppler spread; Doppler shift; fading/enhancement; depolarization; radio noise; interference; radio-noise sources; lightning sferics; galactic/cosmic noise; man-made noise; solar radio burst interference) plus Catalog §4.2 `MET` metric-catalog boundary notes. 13/13 IDs, 19 source keys, 12 Established (incl. definitional row) + 1 Research-pending preserved, 13×8=104 `EVIDENCE-NOT-ASSESSED` capability cells, F06-G-01–F06-G-16 open, Doppler/MET/noise/solar-burst boundaries preserved, no Catalog changes; metadata-only source verification; v0.2 editorial revision 2026-12-29 (`5a2f3ccc766fbd0d26ab574549018350131aa61880e2f6371c822962d0cb1a98`; reviewed v0.1 baseline `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`) applied `PD-F06-002` R-01/R-02/R-03; R-04 metadata synchronized; R-05 informational; independent review `PD-F06-002` report delivered 2026-12-29 on v0.1 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02/R-03 Minor applied in v0.2; R-04/R-05 informational; no Critical/Major; v0.2 not independently re-reviewed before acceptance); accepted by the Product Owner 2026-12-29 (final accepted baseline SHA-256 `563314b4190d44358615c1af129962d198f97d0f8babdac88a26fabfb1469ee8`; reviewed v0.2 baseline `5a2f3ccc766fbd0d26ab574549018350131aa61880e2f6371c822962d0cb1a98`); post-acceptance metadata update 2026-12-29 only (current metadata-updated SHA-256 `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946`); follow-up independent review report delivered 2026-12-29, verdict `APPROVED` (V2-01 informational addressed by metadata update; R-01/R-02/R-03 closed; R-04 metadata addressed; R-05 informational retained; no Critical/Major/Minor v0.2 findings; no correction required; acceptance unchanged). | Existing — **Family document (accepted, v0.2)** |
| **Project Backlog** | `docs/PROJECT_BACKLOG.md` | Authoritative project work-management source of truth: epics, stable task IDs, statuses, priorities, dependencies, deliverables, acceptance criteria and execution governance. Tracks work, not product requirements, taxonomy or scientific definitions. | Existing — **Project work-management source of truth** |
| **Independent Review Template** | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Reusable template for frozen independent-review packages, reviewer identity/independence declarations, SHA-256 artifact manifests, scope/evidence/limits, findings and verdict vocabulary (`APPROVED`, `APPROVED WITH MINOR FINDINGS`, `REQUIRES CORRECTIONS`; never `ACCEPTED`), and the self-contained prompt for a second OpenCode session. Supports the OpenCode-default review cycle in `AGENTS.md` and backlog §D.6; not a review report or acceptance record. | Existing — **Governance template** |
| **Product Brief Proposal** | `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md` | Historical discovery record: the reviewed Phase 1 Product Brief proposal used as the authoritative input for the canonical Product Brief. Retained unchanged. Not current guidance and not authoritative for new decisions. | Existing — **Historical** |
| **Phase 2.1 Taxonomy Discovery** | `docs/drafts/PHASE_2_1_TAXONOMY_DISCOVERY.md` | Historical research record: broad propagation taxonomy discovery, concept inventory, preliminary capability exploration, bibliography and uncertainties that informed the approved taxonomy. Retained unchanged; not current catalog authority. | Existing — **Historical research** |
| **Phase 2.2.1 Final Taxonomy Reconciliation** | `docs/drafts/PHASE_2_2_1_FINAL_TAXONOMY_RECONCILIATION.md` | Historical research record: approved consolidated taxonomy reconciliation preserving the substantive findings of Phases 2.1 and 2.2. Retained unchanged; used as the approved basis for `PROPAGATION_CATALOG.md`. | Existing — **Historical research** |
| **Phase 2.3.2 Remediation Report** | `docs/drafts/PHASE_2_3_2_REMEDIATION_REPORT.md` | Audit remediation record for Catalog v1, updated by the Phase 2.3.4 and Phase 2.3.6 remediations and Phase 2.3.8 documentation cleanup: findings addressed, final concept/property/context identifier decisions, source-role normalization and gaps, scientific corrections, deferred items and remaining ambiguities; includes correction of earlier direct-support overstatement and cumulative file-list annotation. Not authoritative over the catalog. | Existing — **Remediation record** |
| **Phase 2.3.5 Independent Final Catalog Audit** | `docs/drafts/PHASE_2_3_5_INDEPENDENT_FINAL_CATALOG_AUDIT.md` | Independent audit record of the post-Phase 2.3.4 catalog: counts, source metadata verification, 129-row evidence matrix, MAJ-1–MAJ-3 and MIN-1–MIN-8 findings, verification limitations and open uncertainties. Retained unchanged as historical audit evidence; not authoritative over the catalog. | Existing — **Independent audit record** |
| **Phase 2.3.6 Remediation Report** | `docs/drafts/PHASE_2_3_6_REMEDIATION_REPORT.md` | Final evidence and taxonomy remediation record: finding-by-finding disposition of MAJ-1–MAJ-3 and MIN-1–MIN-8 (MIN-8 sequence corrected for Phase 2.3.8), affected concept status/source-role changes, source verification limitations, open questions and QA results. Not authoritative over the catalog. | Existing — **Remediation record** |
| **Phase 2.3.7 Final Catalog Closure Audit** | `docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` | Independent final closure audit of the post-Phase 2.3.6 catalog: MAJ-1–MAJ-3 closure, prior MIN statuses, P.1407-8/P.531-16/change-control/historical-report assessments, structural QA and final verdict ACCEPTED WITH MINOR FINDINGS. Retained unchanged as historical audit evidence; not authoritative over the catalog. | Existing — **Independent audit record** |
| **PD-F01-001 Execution Output** | `docs/drafts/PD-F01-001_FAMILY01_VERIFICATION_AND_RESEARCH_PLAN.md` | Family 01 scope/ID/source verification table (30 concepts), source-key/role inventory, research gaps/plan and verification limits for backlog task `PD-F01-001`; accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-002 Execution Output** | `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` | Family 01 document skeleton, per-concept entry template, evidence/applicability/education conventions and QA checklist for backlog task `PD-F01-002`; accepted by Product Owner 2026-12-23. Not a Family Document and not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-003 WP-01 Output** | `docs/drafts/PD-F01-003_FAMILY01_WP01_GEOMETRY_BASELINE.md` | Draft research entries and source/applicability notes for six Family 01 geometry concepts (`CON-FREE-SPACE`, `CON-LINE-OF-SIGHT`, `CON-FRESNEL-ZONE`, `CON-RADIO-HORIZON`, `CON-EARTH-CURVATURE`, `CON-EFFECTIVE-EARTH-RADIUS`); accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-004 WP-02 Output** | `docs/drafts/PD-F01-004_FAMILY01_WP02_GUIDED_WAVES_MECHANISMS.md` | Draft research entries and source/applicability notes for nine Family 01 guided-wave/mechanism concepts (`CON-GROUND-WAVE`, `CON-SURFACE-WAVE`, `CON-EARTH-IONOSPHERE-WAVEGUIDE`, `CON-WAVEGUIDE-GUIDED-PROPAGATION`, `CON-WAVE-HOP-PROPAGATION`, `CON-REFLECTION`, `CON-DIFFRACTION`, `CON-SCATTERING`, `CON-ABSORPTION`); accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-005 WP-03 Output** | `docs/drafts/PD-F01-005_FAMILY01_WP03_GROUND_TERRAIN_VEGETATION.md` | Draft research entries and source/applicability notes for six Family 01 ground/terrain/near-ground/vegetation concepts (`CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-TERRAIN`, `CON-TERRAIN-ROUGHNESS`, `CON-NEAR-GROUND-PROPAGATION`, `CON-VEGETATION`, `CON-VEGETATION-ATTENUATION`); pending status preserved; accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-006 WP-04 Output** | `docs/drafts/PD-F01-006_FAMILY01_WP04_BUILT_ENVIRONMENT_SHIELDING.md` | Draft research entries and source/applicability notes for five Family 01 built-environment/shielding/obstacle concepts (`CON-BUILT-ENVIRONMENT`, `CON-BUILDING-ENTRY-LOSS`, `CON-CLUTTER-LOSS`, `CON-SITE-SHIELDING`, `CON-OBSTACLE-GAIN`); accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-007 WP-05 Output** | `docs/drafts/PD-F01-007_FAMILY01_WP05_SEA_SURFACE_COUPLING.md` | Draft research entries and source/applicability notes for four Family 01 sea-surface/coupling/beam concepts (`CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-BEAM-SPREADING`, `CON-ANTENNA-MEDIUM-COUPLING`); accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-008 Integration Output** | `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` | Consolidated Family 01 evidence/applicability/reference matrix for all 30 concepts, consolidated gap register G-01–G-13, cross-WP consistency findings and integration QA for backlog task `PD-F01-008`; accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-009 Execution Report** | `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md` | Execution report and traceability/QA for complete Family 01 draft v0.1 (`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`): 30 concept IDs, sources, template completeness, limitations and remaining review tasks for backlog task `PD-F01-009`; accepted by Product Owner 2026-12-23. Not authoritative over the Catalog. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-010 Author QA Report** | `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md` | Author-QA checklist, defect log QA-01–QA-09 and residual record for Family 01 draft v0.2; corrected `IARU-BAND-PLANS` source statement, table/roles, typed relationship statements, metadata and stale references for backlog task `PD-F01-010`; accepted by Product Owner 2026-12-23. Not independent review or validation. | Existing — **Task execution output (ACCEPTED)** |
| **PD-F01-011 Independent Review Report** | `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` | Independent review report for Family 01 draft v0.2: verdict **REQUIRES CORRECTIONS** (Major F-01–F-03, Minor F-04–F-11, informational F-12–F-14), evidence, source-verification limits and reviewer-independence note. Audit deliverable accepted by Product Owner 2026-12-28; v0.2 technical verdict remains `REQUIRES CORRECTIONS`. Process exception: Grok 4.7 ratified as independent technical reviewer for that cycle. Not acceptance of Family 01 v0.2 or scientific validation. | Existing — **Independent review report (audit deliverable ACCEPTED 2026-12-28)** |
| **PD-F01-013 Family 01 Remediation Register** | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_REGISTER.md` | Finding-by-finding remediation traceability for F-01–F-14 against `PD-F01-011`: dispositions, revised v0.3 locations, source clauses inspected, verification limits, F-12–F-14 dispositions and open governance items. Not Catalog amendment. | Existing — **Remediation output (ACCEPTED 2026-12-28)** |
| **PD-F01-013 Remediation QA Report** | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_QA_REPORT.md` | Author-side remediation QA and reproducible checks for Family 01 draft v0.3: baseline/final SHA-256, 30/30 ID/name/role/status/source consistency, 26/26 source-key resolution, 30×8 capability cells, G-01–G-13 open, F-01–F-14 traceability, Markdown/table/link checks and residual limits. Not independent review or validation. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F01-013 Remediation Execution Report** | `docs/drafts/PD-F01-013_FAMILY01_REMEDIATION_EXECUTION_REPORT.md` | Execution report for Family 01 remediation: pre-edit baseline verification and discrepancy log D-01–D-05, 26-source retrieval log with targeted clauses, F-01–F-14 disposition summary, files/diff scope, SHA-256 integrity summary, QA results and remaining review/acceptance steps. | Existing — **Task execution report (ACCEPTED 2026-12-28)** |
| **PD-F01-013 Frozen Review Package** | `docs/drafts/PD-F01-013_FAMILY01_REVIEW_PACKAGE.md` | Frozen package for a new independent review of Family 01 draft v0.3 and remediation outputs: frozen manifest, freeze/change-control statement, review focus/checklist, residual limits/open decisions and output expectations; commissioning/acceptance reserved to Product Owner. | Existing — **Frozen review package (ACCEPTED 2026-12-28)** |
| **PD-F01-013 SHA-256 Record** | `docs/drafts/PD-F01-013_FAMILY01_SHA256_RECORD.md` | Final SHA-256 integrity manifest for baseline v0.2, revised v0.3 and remediation/QA/execution/package artifacts, with recomputation record and file-scope note. Its own digest is reported externally because a file cannot contain its own final SHA-256. | Existing — **Integrity record (ACCEPTED 2026-12-28)** |
| **PD-F01-013 Independent Review Report (ChatGPT)** | `docs/drafts/PD-F01-013_INDEPENDENT_REVIEW_REPORT_CHATGPT.md` | Independent review of Family 01 remediation v0.3 (reviewer ChatGPT, not the remediation author): verdict **APPROVED WITH MINOR FINDINGS**; F-01–F-11 resolved/dispositioned, non-blocking editorial observations R-01/R-02, independent hash/source-clause checks and limits. Not final Family Document acceptance or scientific validation. | Existing — **Independent review report (ACCEPTED 2026-12-28)** |
| **PD-F01-012 Acceptance and Template Handoff** | `docs/drafts/PD-F01-012_FAMILY01_ACCEPTANCE_AND_TEMPLATE_HANDOFF.md` | Recorded Product Owner decision accepting Family 01 v0.4 as final Family Document, applied R-01/R-02 editorial cleanup, approved pilot template handoff notes/checklist for Families 02–07, integrity record (v0.3 baseline/v0.4 final SHA-256), QA and residual items. Task accepted by Product Owner 2026-12-28 following independent OpenCode review (verdict `APPROVED WITH MINOR FINDINGS`; IR-01/IR-02 recorded as non-blocking). | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F01-012 Frozen Review Package** | `docs/drafts/PD-F01-012_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the OpenCode-default independent review of the `PD-F01-012` acceptance/handoff deliverable in a separate session: manifest/SHA-256, integrity/traceability scope, verification limits, findings/verdict expectations and self-contained prompt. Review report path `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; review executed 2026-12-28; not acceptance. | Existing — **Frozen review package (PD-F01-012 ACCEPTED)** |
| **PD-F01-012 Independent Review Report (OpenCode)** | `docs/drafts/PD-F01-012_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of the `PD-F01-012` acceptance/handoff deliverable in a separate session (reviewer model Grok 4.7, not the author; author model DeepSeek V4.1 Flash 1214): verdict **`APPROVED WITH MINOR FINDINGS`**; hashes matched; R-01/R-02 resolved; 30 concepts/IDs/roles, 26 source keys and 240 capability states preserved; G-01–G-13 open; minor non-blocking IR-01/IR-02; no Critical/Major. Report is not itself Product Owner acceptance; `PD-F01-012` was accepted 2026-12-28 with IR-01/IR-02 recorded; not new scientific acceptance of Family 01. | Existing — **Independent review report (ACCEPTED as part of PD-F01-012 2026-12-28)** |
| **PD-F02-001 Execution Report** | `docs/drafts/PD-F02-001_FAMILY02_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for Family 02 draft v0.1 (`docs/catalog/02-troposphere-and-atmosphere.md`): task scope, 24/24 ID/name/role/status/source checks, 20 source keys, 192 `EVIDENCE-NOT-ASSESSED` capability cells, gap register F02-G-01–F02-G-14, SHA-256 record, limitations and next gates. Task accepted by Product Owner 2026-12-28 following independent review `PD-F02-002` (`APPROVED WITH MINOR FINDINGS`; R-01 minor recorded non-blocking; Family 02 v0.2 editorial cleanup applies R-01/IN-02/IN-03 and was accepted 2026-12-28). | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F03-001 Execution Report** | `docs/drafts/PD-F03-001_FAMILY03_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for Family 03 draft v0.1 (`docs/catalog/03-ionosphere.md`): task scope, 45/45 ID/name/role/status/source checks, 37 source keys, 360 `EVIDENCE-NOT-ASSESSED` capability cells, gap register F03-G-01–F03-G-18, SHA-256 record, limitations and next gates. Task accepted by Product Owner 2026-12-28 with Family 03 v0.2 and V2-01 recorded non-blocking, not applied. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F04-001 Execution Report** | `docs/drafts/PD-F04-001_FAMILY04_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for Family 04 draft v0.1 (`docs/catalog/04-transient-and-object-assisted.md`): task scope, 8/8 ID/name/role/status/source checks, 9 source keys, 4 Established + 4 Research-pending, 64 `EVIDENCE-NOT-ASSESSED` capability cells, gap register F04-G-01–F04-G-13, SHA-256 record, path-architecture/passive-object boundaries, limitations and next gates. Task accepted by Product Owner 2026-12-28 with Family 04 v0.1 and R-01/R-02 recorded non-blocking, not applied. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F04-002 Family 04 Review Package** | `docs/drafts/PD-F04-002_FAMILY04_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the independent review of Family 04 draft v0.1 in a separate OpenCode session: manifest/SHA-256 for 11 artifacts, review scope/checklist, verification limits, findings/verdict expectations and self-contained reviewer prompt. Prepared under Product Owner instruction “autorizo PD-F04-002. Dame el prompt para revisar en otra sesión”; review executed 2026-12-28; report indexed below; accepted as review deliverable with Family 04 v0.1 under `PD-F04-002` 2026-12-28; report is not itself Product Owner acceptance. (SHA-256 `3612a6f019ecbd9472d3bb87b44fc72e0a6e3002b8afbd0cf0888d5052b686ee`.) | Existing — **Frozen review package (PD-F04-002 ACCEPTED)** |
| **PD-F04-002 Family 04 Independent Review Report (OpenCode)** | `docs/drafts/PD-F04-002_FAMILY04_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of Family 04 draft v0.1 in a separate session (reviewer model Grok 4.7, not author; author model DeepSeek V4.1 Flash 1214; session `ses_d413c09f2ffdd9C3wTWdAk1cyW`): verdict **`APPROVED WITH MINOR FINDINGS`**; all 11 frozen §4 hashes recomputed and match; package self-digest matches external digest; **R-01 Minor** (meteor-scatter education note adds unsupported “mainly over relatively short VHF/UHF paths”), **R-02 Minor** (§9 claims accessible-science layer not labeled in the 8 entry education notes), **R-03 Informational** (README/backlog `PD-F04-002` wording drift; synchronized during report recording); no Critical/Major; 8 entries, 9 source keys, 4+4 status partition, 64 capability cells, 13 gaps and path/passive-object boundaries verified; findings R-01/R-02 recorded non-blocking, not applied; report is not itself Product Owner acceptance; accepted as review deliverable with Family 04 v0.1 under `PD-F04-002` 2026-12-28. (SHA-256 `68a0c916724a73581d3dfcc39ba178eb5853d88b68a627222ca90b9ea5ebd3ac`.) | Existing — **Independent review report (ACCEPTED as part of PD-F04-002 2026-12-28)** |
| **PD-F05-001 Execution Report** | `docs/drafts/PD-F05-001_FAMILY05_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for Family 05 draft v0.1 (`docs/catalog/05-space-and-astronomical-paths.md`): task scope, 9/9 ID/name/role/status/source checks, 12 source keys, 6 Established-start rows incl. mixed-scope EME + 1 Provisional/future + 2 Research-pending, 72 `EVIDENCE-NOT-ASSESSED` capability cells, gap register F05-G-01–F05-G-14, SHA-256 record, EME/lunar-surface/P.2170-0/path boundaries, limitations and next gates. Task accepted by Product Owner 2026-12-28 with Family 05 v0.1 and R-01/R-02/R-03 recorded non-blocking, not applied. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-F05-002 Family 05 Review Package** | `docs/drafts/PD-F05-002_FAMILY05_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the independent review of Family 05 draft v0.1 in a separate OpenCode session: manifest/SHA-256 for 12 artifacts, review scope/checklist, verification limits, findings/verdict expectations and self-contained reviewer prompt. Prepared under Product Owner instruction “adelante”; review executed 2026-12-28; report indexed below; accepted as review deliverable with Family 05 v0.1 under `PD-F05-002` 2026-12-28; report is not itself Product Owner acceptance. (SHA-256 `9ffd7193918f662648b6b25c2a8c7ede0bb95d21bb60f9505d99f104e8f7f1d7`.) | Existing — **Frozen review package (PD-F05-002 ACCEPTED)** |
| **PD-F05-002 Family 05 Independent Review Report (OpenCode)** | `docs/drafts/PD-F05-002_FAMILY05_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of Family 05 draft v0.1 in a separate session (reviewer model Grok 4.7, not author; author model DeepSeek V4.1 Flash 1214; session ID unavailable due permission denial): verdict **`APPROVED WITH MINOR FINDINGS`**; all 12 frozen §4 hashes recomputed and match; package self-digest matches external digest; **R-01 Minor** (F05-G-04 gap cell shortens P.2170-0 general scope to “1–37 GHz” vs “1 MHz–37 GHz”, omits “lossless” qualifier and compresses point-to-area/point-to-point), **R-02 Minor** (§9 claims accessible-science layer not labeled in the 9 entry education notes), **R-03 Minor** (reserved source-role word “context” used colloquially for model/direct roles in two entries), **R-04 Informational** (CON-EME source-string inner backtick rendering issue), **R-05 Informational** (stale PD-F05-002 wording in frozen draft/execution report and backlog; backlog synchronized during report recording); no Critical/Major; 9 entries, 12 source keys, 6+1+2 status partition, 72 capability cells, 14 gaps and EME/lunar/P.2170-0/path boundaries verified; findings R-01–R-03 recorded non-blocking, not applied; report is not itself Product Owner acceptance; accepted as review deliverable with Family 05 v0.1 under `PD-F05-002` 2026-12-28. (SHA-256 `112168d7e4f356901d2ebdf7eed7bf726274ac1ad1aede8914992af43d4bbe0c`.) | Existing — **Independent review report (ACCEPTED as part of PD-F05-002 2026-12-28)** |
| **PD-F06-001 Execution Report** | `docs/drafts/PD-F06-001_FAMILY06_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for Family 06 draft v0.1 (`docs/catalog/06-effects-impairments-and-metrics.md`): task scope, 13/13 ID/name/role/status/source checks, 19 source keys, 12 Established (incl. definitional row) + 1 Research-pending, 104 `EVIDENCE-NOT-ASSESSED` capability cells, gap register F06-G-01–F06-G-16, SHA-256 record, Doppler/MET/noise/solar-burst boundaries, limitations and next gates. Task accepted by the Product Owner 2026-12-29 with Family 06 v0.2; independent review `PD-F06-002` report delivered 2026-12-29 on v0.1 (verdict `APPROVED WITH MINOR FINDINGS`; R-01/R-02/R-03 Minor applied in v0.2 editorial revision; R-04 metadata synchronized; R-05 informational; no Critical/Major); v0.2 editorial baseline SHA-256 `5a2f3ccc766fbd0d26ab574549018350131aa61880e2f6371c822962d0cb1a98` (reviewed v0.1 baseline `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`); final accepted baseline SHA-256 `563314b4190d44358615c1af129962d198f97d0f8babdac88a26fabfb1469ee8`; current post-acceptance metadata-updated SHA-256 `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946`; v0.2 not independently re-reviewed before acceptance; follow-up independent review report delivered 2026-12-29, verdict `APPROVED` (V2-01 informational addressed by metadata update; R-01/R-02/R-03 closed; no v0.2 correction required; acceptance unchanged). (Reviewed v0.1 baseline SHA-256 `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`; execution report SHA-256 `fbd7cee17fe957bce87fc4a726f83bccd2a94c4b2ff788a6763ed62829480202`.) | Existing — **Task execution output (ACCEPTED 2026-12-29)** |
| **PD-F06-002 Family 06 Review Package** | `docs/drafts/PD-F06-002_FAMILY06_REVIEW_PACKAGE.md` | Frozen package (2026-12-29) for the independent review of Family 06 draft v0.1 in a separate OpenCode session: manifest/SHA-256 for 13 artifacts, review scope/checklist, verification limits, findings/verdict expectations and self-contained reviewer prompt. Prepared under Product Owner instruction “autorizado” (2026-12-29); all 13 manifest hashes verified at preparation; authorized report path `docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; review executed 2026-12-29 on v0.1; report indexed below; package/report remain frozen v0.1 historical records; v0.2 editorial revision applied 2026-12-29; accepted as review deliverable with Family 06 v0.2 under `PD-F06-002` 2026-12-29; report is not itself Product Owner acceptance. (SHA-256 `feef24f65fb9f3a43488190963526fa018fe0fb5adb66db44ec6011c0bdcfc7f`.) | Existing — **Frozen review package (PD-F06-002 ACCEPTED)** |
| **PD-F06-002 Family 06 Independent Review Report (OpenCode)** | `docs/drafts/PD-F06-002_FAMILY06_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of Family 06 draft v0.1 in a separate session (reviewer model Grok 4.7, not author; author model DeepSeek V4.1 Flash 1214; session `ses_d3e606ba5ffdIj0e54GHZ5M00k`): verdict **`APPROVED WITH MINOR FINDINGS`**; all 13 frozen §4 hashes independently recomputed and match; package self-digest matches external digest; **R-01 Minor** (`CON-NOISE` models line uses malformed `ITU-ITU-P.372-18`), **R-02 Minor** (`CON-GALACTIC-COSMIC-NOISE` education asserts unsupported VHF/UHF emphasis), **R-03 Minor** (`CON-DOPPLER-SHIFT` education mislabels P.531-16 as public excerpt vs public scope), **R-04/R-05 Informational** (frozen review metadata wording; doubled “basic” faithful to Catalog §12); no Critical/Major; 13 entries, 19 source keys, 12+1 status partition, 104 capability cells, 16 gaps and boundaries verified; findings R-01–R-03 applied in authorized v0.2 editorial revision (R-04 metadata synchronized; R-05 informational retained aligned with Catalog §12); v0.2 not independently re-reviewed before acceptance; report is not itself Product Owner acceptance; accepted as review deliverable with Family 06 v0.2 under `PD-F06-002` 2026-12-29; follow-up independent review report delivered 2026-12-29, verdict `APPROVED`; R-01/R-02/R-03 closed; V2-01 informational addressed by post-acceptance metadata update; acceptance unchanged. (SHA-256 `f818a1f950f4f470d5e8962ba49a93252c9930da32d8c7ae2421136dd9e0838e`.) | Existing — **Independent review report (ACCEPTED as part of PD-F06-002 2026-12-29)** |
| **PD-F06-002 Family 06 v0.2 Follow-up Review Package** | `docs/drafts/PD-F06-002_FAMILY06_V0_2_REVIEW_PACKAGE.md` | Frozen follow-up package (2026-12-29) for independent review of accepted Family 06 v0.2 in a separate OpenCode session: manifest/SHA-256 for 15 artifacts (all hashes verified at preparation), closure checks for prior findings R-01–R-03, R-04/R-05 disposition, v0.1/v0.2 invariants, acceptance metadata/README/backlog consistency, verification limits and self-contained reviewer prompt. For Product Owner instruction “1) aceptado 2) autorizado” (2026-12-29); authorized report path `docs/drafts/PD-F06-002_FAMILY06_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md`; follow-up review executed 2026-12-29 on accepted v0.2 baseline; report indexed below; post-acceptance metadata update 2026-12-29; not acceptance. (SHA-256 `b26f270d92a0c162b7ece9d6bb61828cd2567d3275a47ad9114722708d286580`.) | Existing — **Frozen follow-up review package (PD-F06-002 ACCEPTED; follow-up review executed)** |
| **PD-F06-002 Family 06 v0.2 Follow-up Independent Review Report (OpenCode)** | `docs/drafts/PD-F06-002_FAMILY06_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Follow-up independent OpenCode review of final accepted Family 06 v0.2 in a separate session (reviewer model Grok 4.7, not author; session ID unavailable due permission rejection): verdict **`APPROVED`**; all 15 frozen §4 hashes independently recomputed and match; package self-digest matches external digest; R-01/R-02/R-03 **closed**; R-04 addressed in v0.2 metadata; R-05 retained informational aligned with Catalog §12; **V2-01 Informational** (post-report “pending/not executed” metadata became historically stale; addressed by authorized post-acceptance metadata update 2026-12-29 only; not a scientific correction or new acceptance decision); no Critical/Major/Minor v0.2 findings; no correction required; acceptance unchanged; report advisory and not acceptance/revocation; `PD-F06-001`/`PD-F06-002` remain `ACCEPTED`; current metadata-updated document SHA-256 `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946`. (SHA-256 `e8f5daa72e9ec01413f8713c1acb7d03a2a83c2b66557105c821358b01c75569`.) | Existing — **Follow-up review report (APPROVED; advisory; acceptance unchanged)** |
| **PD-F03-002 Family 03 Review Package** | `docs/drafts/PD-F03-002_FAMILY03_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the independent review of Family 03 draft v0.1 in a separate OpenCode session: manifest/SHA-256 for 10 artifacts, review scope/checklist, verification limits, findings/verdict expectations and self-contained reviewer prompt. Prepared under Product Owner instruction “dame el prompt que lo hago”; review executed 2026-12-28; report indexed below; accepted as review deliverable with Family 03 v0.2 under `PD-F03-002` 2026-12-28; report is not itself Product Owner acceptance. | Existing — **Frozen review package (PD-F03-002 ACCEPTED)** |
| **PD-F03-002 Independent Review Report (OpenCode)** | `docs/drafts/PD-F03-002_FAMILY03_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of Family 03 draft v0.1 in a separate session (reviewer model Grok 4.7, not author; author model DeepSeek V4.1 Flash 1214): verdict **`APPROVED WITH MINOR FINDINGS`**; R-01–R-05 Minor findings (editorial/traceability; applied in authorized v0.2 editorial revision 2026-12-28), R-06–R-10 informational; no Critical/Major; 45 entries, 37 source keys, 37+8 status partition, 360 capability cells and 18 gaps verified; reviewer did not recompute manifest hashes due shell permission denied (recorded limit); author-side recomputation confirmed all 10 frozen v0.1 §4 hashes match. Report is not itself Product Owner acceptance; accepted as review deliverable with Family 03 v0.2 under `PD-F03-002` 2026-12-28; frozen v0.1 package/report remain historical. | Existing — **Independent review report (ACCEPTED as part of PD-F03-002 2026-12-28)** |
| **PD-F03-002 Family 03 v0.2 Review Package** | `docs/drafts/PD-F03-002_FAMILY03_V0_2_REVIEW_PACKAGE.md` | Frozen follow-up package (2026-12-28) for independent review of Family 03 v0.2 editorial revision in a separate OpenCode session: manifest/SHA-256 for 12 artifacts, prior-findings R-01–R-05 closure checklist, v0.1 invariant checks, verification limits and self-contained reviewer prompt. Prepared under Product Owner instruction “hacemos el review en otra sesion? me das el prompt?” (SHA-256 `30f207d4936ddd69ab85b44145169c026374c40fe4b6d13a637ff1538273e8fb`); review executed 2026-12-28; report indexed below; accepted as review deliverable with Family 03 v0.2 under `PD-F03-002` 2026-12-28. | Existing — **Frozen review package (PD-F03-002 ACCEPTED)** |
| **PD-F03-002 Family 03 v0.2 Independent Review Report (OpenCode)** | `docs/drafts/PD-F03-002_FAMILY03_V0_2_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Follow-up independent OpenCode review of Family 03 draft v0.2 in a separate session (reviewer model Grok 4.7, not author; session `ses_d41584e4cffdYwGXRiVAOTrTjb`, new session not reuse of v0.1 review): verdict **`APPROVED WITH MINOR FINDINGS`**; all 12 frozen §4 hashes independently recomputed and match; package self-digest matches external digest; R-01/R-03/R-04/R-05 closed; R-02 partially closed with **V2-01 Minor** residual (§4 scatter body omits shared-parent caution/imprecise joint status parenthetical; detailed entries preserve Catalog wording); **V2-02 Informational** (backlog §A.2 aligned during report recording); **V2-03 Informational** (optional Faraday wording); no Critical/Major; prior v0.1 report/package/execution report unchanged; V2-01 not applied; accepted as review deliverable with Family 03 v0.2 under `PD-F03-002` 2026-12-28 with V2-01 recorded non-blocking; report is not itself Product Owner acceptance. (SHA-256 `f7b31776b41f165273d5613202e88254bcd6aa8042817d26b3b8c117a3a0eb8d`.) | Existing — **Independent review report (ACCEPTED as part of PD-F03-002 2026-12-28)** |
| **PD-EVID-001 Discovery Outline** | `docs/drafts/PD-EVID-001_EVIDENCE_FRAMEWORK_DISCOVERY_OUTLINE.md` | Evidence framework discovery/outline/gap analysis (EVID-G-01–EVID-G-13) and drafting plan for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md`; scope cross-check against Product Brief/README/Catalog. Outline approved and task accepted by Product Owner 2026-12-28; `PD-EVID-002`/`PD-EVID-003` subsequently accepted with final framework v0.2. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **Scientific Evidence Framework** | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Final framework v0.2 (accepted by the Product Owner 2026-12-28) for evidence vocabulary, validation claim scope/evidence levels/statuses, verification scope, citation/review/claim-approval workflow, uncertainty/quality/comparison rules, validation metric definitions (distinct from Catalog `MET`), capability application and presentation requirements. Independent review `PD-EVID-003` verdict `APPROVED WITH MINOR FINDINGS`; R-01–R-04 applied in v0.2; §14.1 vocabularies/decisions approved (including non-inference condition); R2/R5/R8/open research remain open; no validation results/instances created. | Existing — **Final framework document (accepted, v0.2)** |
| **PD-EVID-002 Execution Report** | `docs/drafts/PD-EVID-002_EVIDENCE_FRAMEWORK_DRAFT_EXECUTION_REPORT.md` | Execution and QA record for `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1: scope/QA checks, SHA-256 record, limitations, proposed decisions/next gates. Task accepted by Product Owner 2026-12-28 following independent review `PD-EVID-003` and framework v0.2 acceptance/§14.1 approvals. | Existing — **Task execution output (ACCEPTED 2026-12-28)** |
| **PD-EVID-003 Scientific Evidence Framework Review Package** | `docs/drafts/PD-EVID-003_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the independent review of `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1 in a separate OpenCode session: manifest/SHA-256, review scope/checklist, verification limits, findings/verdict expectations and self-contained prompt. Review executed 2026-12-28; report indexed below; not acceptance. | Existing — **Frozen review package (PD-EVID-003 ACCEPTED)** |
| **PD-EVID-003 Independent Review Report (OpenCode)** | `docs/drafts/PD-EVID-003_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` draft v0.1 in a separate session (reviewer model Grok 4.7, not author; author model DeepSeek V4.1 Flash 1214): verdict **`APPROVED WITH MINOR FINDINGS`**; all 8 manifest hashes matched; R-01–R-04 Minor findings applied in framework v0.2; no Critical/Major; IN-01–IN-05 informational. Report is not itself Product Owner acceptance; accepted as review deliverable with framework v0.2 on 2026-12-28. | Existing — **Independent review report (ACCEPTED as part of PD-EVID-003 2026-12-28)** |
| **PD-F02-002 Family 02 Review Package** | `docs/drafts/PD-F02-002_FAMILY02_REVIEW_PACKAGE.md` | Frozen package (2026-12-28) for the independent review of Family 02 draft v0.1 in a separate OpenCode session: manifest/SHA-256, review scope/checklist, verification limits, findings/verdict expectations and self-contained prompt. Review executed 2026-12-28; report indexed below; not acceptance. | Existing — **Frozen review package (PD-F02-002 ACCEPTED)** |
| **PD-F02-002 Independent Review Report (OpenCode)** | `docs/drafts/PD-F02-002_FAMILY02_INDEPENDENT_REVIEW_REPORT_OPENCODE.md` | Independent OpenCode review of Family 02 draft v0.1 in a separate session (reviewer model Grok 4.7, not the author; author model DeepSeek V4.1 Flash 1214): verdict **`APPROVED WITH MINOR FINDINGS`**; all manifest hashes matched; 24/24 concepts, 20 source keys, 192 `EVIDENCE-NOT-ASSESSED` capability cells and F02-G-01–F02-G-14 verified; minor non-blocking R-01 (`realizes_by` vs `realized_by` in one education note; not applied); no Critical/Major; IN-01–IN-05 informational. Report is not itself Product Owner acceptance; `PD-F02-002` and Family 02 v0.1 were accepted 2026-12-28 with R-01 recorded as non-blocking. | Existing — **Independent review report (ACCEPTED as part of PD-F02-002 2026-12-28)** |
| **Research source pack note** | `docs/drafts/README.md` | Note describing the two required research source reports for Phase 2.3. | Existing — **Historical research** |

## Source of truth by topic

| Topic | Authoritative source | Status |
| --- | --- | --- |
| Product vision, objectives, scope, users, scenarios, principles, constraints, non-goals, NFRs | `docs/PRODUCT_BRIEF.md` | Existing (Draft for Product Owner Approval) |
| Product-level open decisions, assumptions and research questions | `docs/PRODUCT_BRIEF.md` §15 | Existing (Draft for Product Owner Approval) |
| Propagation taxonomy: six dimensions, classification rules, `CON-*` identifiers, linked entity definitions, `CAP-*` capability IDs, relationships, path architecture model, observation provenance, capability assessment methodology, independent status vocabularies, cross-family concept index, scientific uncertainties, source/version register, governance | `docs/PROPAGATION_CATALOG.md` | Existing (Canonical catalog baseline v1.0) |
| Project work planning and tracking: epics, task IDs, statuses, priorities, dependencies, deliverables, acceptance criteria, execution governance | `docs/PROJECT_BACKLOG.md` | Existing (project work-management source of truth) |
| Independent-review package structure, reviewer prompt and review-report format | `docs/INDEPENDENT_REVIEW_TEMPLATE.md` | Existing (reusable governance template) |
| Authoring, QA and independent-review operative rules; OpenCode-default cycle; optional external review policy | `AGENTS.md` ("Authoring, QA and independent review") and `docs/PROJECT_BACKLOG.md` §D.6 | Existing (agent instructions; work-management and governance rules) |
| Detailed per-concept scientific research, applicability, evidence, capability assessment cells and educational notes for each propagation family | Family 01: `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (final accepted v0.4); Family 02: `docs/catalog/02-troposphere-and-atmosphere.md` (final accepted v0.2); Family 03: `docs/catalog/03-ionosphere.md` (final accepted v0.2, `PD-F03-001`/`PD-F03-002` `ACCEPTED`); Family 04: `docs/catalog/04-transient-and-object-assisted.md` (final accepted v0.1, `PD-F04-001`/`PD-F04-002` `ACCEPTED`; R-01/R-02 Minor recorded non-blocking, not applied); Family 05: `docs/catalog/05-space-and-astronomical-paths.md` (final accepted v0.1, `PD-F05-001`/`PD-F05-002` `ACCEPTED`; R-01/R-02/R-03 Minor recorded non-blocking, not applied); Family 06: `docs/catalog/06-effects-impairments-and-metrics.md` (final accepted v0.2 under `PD-F06-001`/`PD-F06-002`, accepted 2026-12-29; reviewed v0.1 baseline `a80d10902a294f6c86c89a18188e1a8ef9909df5509890b6c35241f6ad7dea03`, reviewed v0.2 editorial baseline `5a2f3ccc766fbd0d26ab574549018350131aa61880e2f6371c822962d0cb1a98`, final accepted baseline SHA-256 `563314b4190d44358615c1af129962d198f97d0f8babdac88a26fabfb1469ee8`; post-acceptance metadata update 2026-12-29 only, current metadata-updated SHA-256 `3999e44c198331b2a63e0afe71683c4cdeb7ae4ccff525d23ac041bc57e78946`; applies `PD-F06-002` R-01/R-02/R-03; R-04 metadata synchronized; R-05 informational; 13/13 concepts, 19 source keys, 104 `EVIDENCE-NOT-ASSESSED` capability cells, F06-G-01–F06-G-16; independent review `PD-F06-002` report delivered 2026-12-29 on v0.1, verdict `APPROVED WITH MINOR FINDINGS`; no Critical/Major; v0.2 not independently re-reviewed before acceptance; follow-up independent review report delivered 2026-12-29, verdict `APPROVED` (V2-01 informational addressed by metadata update; R-01/R-02/R-03 closed; no v0.2 correction required; acceptance unchanged)); remaining planned `docs/catalog/` family document (Family 07, see below) | Existing (Family 01/02/03/04/05/06 accepted); Family 07 planned — not yet created |
| Detailed capability behavior, user flows, views, states, error/degraded behavior, accessibility, export/report behavior, acceptance criteria | `docs/FUNCTIONAL_SPECIFICATION.md` | Planned — not yet created |
| Provider categories, contract expectations, lifecycle, capability declaration, provenance, licensing/attribution, caching/offline policy, health/error semantics, evaluation, extension model | `docs/PROVIDER_INTEGRATION.md` | Planned — not yet created |
| Scientific evidence vocabulary, validation scope, method/data quality rules, uncertainty/confidence semantics, comparison criteria, review and citation policy, detailed validation procedures, evidence levels, validation metric definitions and claim-approval governance | `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` | Existing — Final framework v0.2 accepted 2026-12-28 (`PD-EVID-002`/`PD-EVID-003` accepted; §14.1 vocabularies/decisions approved) |
| Technical and provider discovery findings, feasibility analysis and evidence supporting MVP/architecture decisions | `docs/TECHNICAL_DISCOVERY.md` | Planned — not yet created |
| Software architecture once decided | `docs/ARCHITECTURE.md` and `docs/adr/` | Planned — not yet created |
| Significant architecture and technology decisions | `docs/adr/` (ADRs) | Planned — not yet created |
| Product/release roadmap and implementation sequencing | `docs/ROADMAP.md` | Planned — not yet created |
| Planned detailed implementation-work breakdown, subordinate to `docs/PROJECT_BACKLOG.md` once approved specs/architecture/roadmap exist | `docs/DEVELOPMENT_BACKLOG.md` | Planned — not yet created |
| Agent working rules and workflow | `AGENTS.md` | Existing |
| Repository overview | `README.md` | Existing |
| Project licensing text | `LICENSE` | Existing (GPL-3.0) |
| Documentation map and governance | `docs/README.md` | Existing |

## Planned documents

None of the documents in this section has been created. Do not create empty
placeholder files for them; each should be written when its phase and evidence
are ready.

### Remaining planned catalog family documents (Family 07)

The final Family 01 document v0.4 exists at
`docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`, the
Family 02 document v0.2 (accepted) exists at
`docs/catalog/02-troposphere-and-atmosphere.md`, the Family 03 final
document v0.2 (accepted 2026-12-28) exists at
`docs/catalog/03-ionosphere.md` (V2-01 Minor residual recorded non-blocking, not applied), the Family 04 final document v0.1 (accepted 2026-12-28 with R-01/R-02 recorded non-blocking, not applied) exists at
`docs/catalog/04-transient-and-object-assisted.md`, and the Family 05 final document v0.1 (accepted 2026-12-28 with R-01/R-02/R-03 recorded non-blocking, not applied) exists at
`docs/catalog/05-space-and-astronomical-paths.md` (see "Existing documents"); the Family 06 final document v0.2 (accepted 2026-12-29) exists at `docs/catalog/06-effects-impairments-and-metrics.md` (see "Existing documents"), applying `PD-F06-002` R-01/R-02/R-03 (R-04 metadata synchronized; R-05 informational; v0.2 not independently re-reviewed before acceptance; follow-up independent review report delivered 2026-12-29, verdict `APPROVED`; V2-01 informational addressed by post-acceptance metadata update 2026-12-29 only; R-01/R-02/R-03 closed; no v0.2 correction required; acceptance unchanged; see "Existing documents"). The remaining family-specific document listed below is planned under `docs/catalog/` and is not yet created. They will own detailed concept entries (definitions,
applicability, observations, models, capability assessments, evidence and
education) within the taxonomy, IDs and rules defined by
`docs/PROPAGATION_CATALOG.md`. They must not duplicate or contradict the main
catalog; detailed validation governance is owned by the
`docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` final framework v0.2 (accepted 2026-12-28).

| Planned document | Intended scope | Status |
| --- | --- | --- |
| `docs/catalog/07-observations-models-and-evidence.md` | `SIG`, `OBS`, `MOD`, `EVD`, `MET` and `CAP-*` records; five provenance categories; ionogram/processing lineage; GOES vs L1/SOLAR-1/ACE/DSCOVR history; observation network bias; model scope/validity; source versions and scoped validation claims; coordinate with `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (final framework v0.2 accepted 2026-12-28). | Planned — not yet created |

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
supported before due diligence. Provider integration status is separate from
provider multiplicity/coverage and from runtime availability/freshness.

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

Subordinate to `docs/PROJECT_BACKLOG.md` (the project work-management source of truth). Authoritative for the ordered, detailed implementation-work breakdown derived from approved specifications, architecture and roadmap once those exist. Does not replace the Product Brief, Functional Specification, ADRs or `docs/PROJECT_BACKLOG.md`.

## Documentation governance rules

- **One source of truth per topic.** Each topic has exactly one authoritative
  document as listed above. Other documents cross-reference stable identifiers
  instead of copying definitions or decisions.
- **Catalog authority and delegation.** `docs/PROPAGATION_CATALOG.md` owns the
  taxonomy, identifiers, linked entity definitions (including `MET` metric
  definitions/boundaries), capability methodology, status vocabularies,
  cross-family index and source/version register. Family documents own detailed
  per-family concept entries once created and accepted; the Family 01 document
  v0.4 is accepted (2026-12-28) with G-01–G-13 open. Detailed validation governance, including validation metric
  definitions, belongs to `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` (final
  framework v0.2, accepted 2026-12-28).
- **Distinguish existing from planned.** Never present a planned document or
  its content as available. Never create empty placeholder documents.
- **Update this index** whenever a document is created, moved or changes
  status.
- **Respect content labels.** [Confirmed], [Recommendation], [Open] and
  [Research] in the Product Brief are meaningful. Do not silently convert
  recommendations, assumptions or open questions into confirmed requirements;
  changes to confirmed scope require Product Owner approval.
- **Historical material is not guidance.** `docs/drafts/PRODUCT_BRIEF_PROPOSAL.md`
  and the Phase 2.1/2.2.1 research reports under `docs/drafts/` are retained
  unchanged for provenance. Do not edit them to reflect later decisions.
- **Track open work explicitly.** Product-level decisions (OD1–OD14),
  assumptions (A1–A4) and research topics (R1–R10) stay tracked in the Product
  Brief §15 until resolved and recorded in the appropriate authoritative
  document or ADR.
- **Stable identifiers.** Reference objectives (O1–O12), scenarios (S1–S12),
  capabilities (F1–F19), modules (M1–M14), decisions, research topics, catalog
  concept IDs (`CON-*`), linked entity IDs (`SIG`, `OBS`, `MOD`, `EVD`, `MET`)
  and capability IDs (`CAP-*`) rather than duplicating their text.
- **Project work management.** `docs/PROJECT_BACKLOG.md` is the project
  work-management source of truth for epics, task IDs, statuses, priorities,
  dependencies, acceptance criteria and execution governance. OpenCode
  executes only explicitly Product Owner-authorized tasks and never marks a
  task `ACCEPTED`; only the Product Owner accepts deliverables. Do not create
  competing roadmaps, trackers or status documents. Planned
  `docs/DEVELOPMENT_BACKLOG.md` is a future subordinate implementation-work
  breakdown once approved specs/architecture/roadmap exist.
- **Independent review (OpenCode default).** OpenCode is the primary
  environment for authoring, QA and independent review. The operative cycle
  and reviewer-independence conditions are in `AGENTS.md` (“Authoring, QA and
  independent review”); applicability, traceability and `REVIEW` state
  transitions are in `docs/PROJECT_BACKLOG.md` §D.6; the frozen package,
  prompt and report format are in `docs/INDEPENDENT_REVIEW_TEMPLATE.md`.
  Reviewer verdicts are `APPROVED`, `APPROVED WITH MINOR FINDINGS` or
  `REQUIRES CORRECTIONS` and never equal Product Owner acceptance. ChatGPT is
  an optional external reviewer only when the Product Owner expressly requests
  it; historical ChatGPT/Grok designations remain historical records and are
  not the default for future tasks.
- **Documented decisions.** Significant architecture and technology decisions
  belong in ADRs once that phase begins; unresolved matters must not be
  recorded as accepted.
