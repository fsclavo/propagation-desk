# PD-F01-011 — Independent Review Report

> **Task:** `PD-F01-011` — Independent review of Family 01 document  
> **Artifact reviewed:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`  
> **Artifact version reviewed:** Draft v0.2 (author-QA review baseline; not final Family Document acceptance)  
> **Review date:** 2026-12-23  
> **Reviewer:** Grok 4.7 (`opencode-go` / `grok-4.7`), this session  
> **Designated-reviewer note:** `docs/PROJECT_BACKLOG.md` records the designated independent reviewer as ChatGPT, external to OpenCode authorship/QA. This report was produced by Grok 4.7 in a session that did not author the Family 01 draft. It is an independent technical review of the frozen artifact. It is **not** a Product Owner acceptance, not a substitution of the designated-reviewer condition, and not a start of `PD-F01-012`. The Product Owner decides whether this reviewer identity satisfies the commissioning condition.  
> **Verdict:** **REQUIRES CORRECTIONS**  
> **Acceptance authority:** The Product Owner retains final acceptance authority. This reviewer does not accept the Family Document.

## 1. Reviewer identification and independence

- This session did not author `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`, the Family 01 work packages, or the author QA report.
- Author QA (`docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`) was read as a claim to be checked, not as proof. Coverage, source-role, and status statements were re-checked against Catalog §10.2 and, where possible, against public ITU texts.
- No project file other than this report was created or modified. The Family 01 draft, Catalog, Product Brief, backlog, and prior drafts were not edited. No commit or push was performed. `PD-F01-012` was not started.
- The review is not fully exhaustive. ITU PDF full texts could not be ingested as complete documents in this environment (PDF fetch returned an unsupported content type). Verification below is limited to public page metadata, recommendation scope/TOC excerpts, and searchable PDF text extracts. Clause-level claims not retrieved are marked unverified.

## 2. Artifact version and integrity

| Item | Record |
| --- | --- |
| Path | `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` |
| Declared version | Draft v0.2, 2026-12-23 (front matter lines 1–9; change history §11.1) |
| Expected SHA-256 (backlog / review package) | `88b09d2681914fc01dd8369f22a20405c685edc3c1893684283756653d60a4a7` |
| Hash recomputed in this review | **Not performed.** This review runtime has no approved local hashing tool, and the file was not uploaded to an external hasher. Integrity against the expected digest is **unverified**, not confirmed. |
| Freeze | The draft was read as frozen. Stale review-status wording in §11.2 is recorded as informational (F-12) and was not “corrected” by editing the artifact. |
| Length inspected | The full draft was read, including §§1–11, the capability matrix, the gap register, the source register, and Appendix A (through the end marker). |

## 3. Methodology and materials inspected

### 3.1 Materials read

- Primary artifact: `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md` (all 30 entries and §§1–11, Appendix A).
- Authority: `docs/PROPAGATION_CATALOG.md` §10.2 Family 01 (lines 478–511) and related Family 02/03 rows used for boundary checks; Catalog §4.2 polarization-metric link.
- Product/task constraints: `docs/PRODUCT_BRIEF.md` principles as already embodied in `AGENTS.md`; `docs/PROJECT_BACKLOG.md` `PD-F01-011` definition (lines 301–312) and status history.
- Template: `docs/drafts/PD-F01-002_FAMILY01_TEMPLATE_AND_QA_CONVENTIONS.md` §3–§7.
- Author QA, used only as a claim set: `docs/drafts/PD-F01-010_FAMILY01_AUTHOR_QA_REPORT.md`.
- Integration/execution context sampled, not treated as evidence of scientific correctness: `docs/drafts/PD-F01-008_FAMILY01_INTEGRATION_MATRIX_AND_QA.md` and `docs/drafts/PD-F01-009_FAMILY01_DRAFT_EXECUTION_REPORT.md` were located; they were not used to close scientific questions.
- `docs/drafts/PHASE_2_3_7_FINAL_CATALOG_CLOSURE_AUDIT.md` was identified as present. No file matching `docs/drafts/PHASE_2_3_8*` was present in the workspace. Phase 2.3.8 limitations were therefore taken only as referenced by the Catalog/backlog/draft, not re-audited from a 2.3.8 report.

### 3.2 What was checked independently

1. All 30 canonical IDs, preferred names, roles, and knowledge statuses against Catalog §10.2.
2. Source-role strings and the claimed totals (26 keys; `direct` 29, `context` 20, `model` 14, `pending` 1).
3. Template field groups on every entry (identity through implementation/provider separation).
4. Four-way applicability, evidence-class separation, and `EVIDENCE-NOT-ASSESSED` discipline.
5. Deeper public-source checks for equations/limits, material properties, surface interaction, terrain diffraction, ground conductivity, and scattering, as far as excerpts allowed.
6. G-01–G-13 for concealment or misrepresentation, not for the mere fact that they remain open.

### 3.3 Source-verification classes used in this report

| Class | Meaning in this review |
| --- | --- |
| Full-text verification | Complete recommendation read and clause-checked. **Not achieved for any source.** |
| Public excerpt verification | Scope, TOC, definition table, or searchable PDF extract retrieved and quoted in substance. |
| Abstract/metadata verification | ITU catalogue page: number, title, date, in-force status, sometimes scope sentence only. |
| Unverified | Cited by the draft/Catalog but not independently retrieved in this review. |

## 4. Concept-by-concept review

Legend: **OK** = stated claims are consistent with Catalog and with excerpts checked, with disclosed limits. **OK-pending** = research-pending status correctly preserved. **Correct** = a finding below requires a wording/applicability correction before acceptance. “Excerpt” means public excerpt, not full text.

| ID | Result | Basis of this reviewer’s check |
| --- | --- | --- |
| `CON-FREE-SPACE` | OK, with F-06 | P.310-11 B1 excerpt matches the ideal homogeneous dielectric baseline and the not-LOS boundary. “Infinite extent” is in the definition and is omitted (Minor). No free-space formula is stated; that omission is disclosed (G-01), not a fabricated equation. |
| `CON-LINE-OF-SIGHT` | OK | P.310-11 B2 excerpt: direct ray sufficiently clear that diffraction is negligible. P.530-19 kept as context. No clearance threshold invented. |
| `CON-FRESNEL-ZONE` | OK | Ellipsoidal clearance geometry is standard and Catalog-scoped. P.526-16/P.530-19 Fresnel formulas were **not** full-text verified. P.310-11 B5 Note 1 (excerpt) does tie the practical smooth-surface size to the first Fresnel zone and the Rayleigh criterion; the entry does not use that cross-link. Omission is inside G-01, not a false claim. |
| `CON-RADIO-HORIZON` | OK | P.310-11 B3 excerpt matches the tangent-ray locus and the refraction distinction from the geometric horizon. No universal distance invented. |
| `CON-EARTH-CURVATURE` | OK, source-use unverified | Boundary versus radio horizon and effective radius is correct and important. Whether P.526-16/P.530-19 *define* curvature rather than *use* curved-Earth geometry was not clause-verified. No numeric Earth radius invented. |
| `CON-EFFECTIVE-EARTH-RADIUS` | OK | P.310-11 excerpt confirms C16 = effective radius and C17 = factor k (numbering shifted relative to P.310-10, where these were C15/C16). The draft’s C16/C17 citation is therefore right for P.310-11. Note 2 in the excerpt gives the standard-atmosphere reference of about 4/3 and about 8 500 km, with an angle limitation. The draft correctly refuses to assert a universal k. |
| `CON-GROUND-WAVE` | **Correct (F-01, F-10)** | P.368-10 title/scope excerpt supports a ground-wave field-strength method from 10 kHz to 30 MHz with ground dependence. It does **not**, in the excerpts reviewed, establish the component list “surface-wave/ground-reflected/diffracted” or the omission of the direct wave. |
| `CON-SURFACE-WAVE` | **Correct (F-01)** | Interface-guided versus ground-reflected space wave is a sound physical distinction, but the same P.368-10 direct role is a prediction method, not a retrieved definition of the mechanism. Distinction from `CON-GROUND-WAVE` is correctly preserved. |
| `CON-EARTH-IONOSPHERE-WAVEGUIDE` | OK, with F-02 context | P.684-8 excerpt supports an Earth–ionosphere waveguide/wave-hop prediction recommendation below about 150 kHz, with D-region/ground-conductivity inputs. Not a tropospheric duct: correctly stated. |
| `CON-WAVEGUIDE-GUIDED-PROPAGATION` | **Correct (F-02)** | Excerpt gives a waveguide-mode method below about 60 kHz and for VLF distances greater than about 1 000 km. The entry collapses applicability to “below ~150 kHz”. |
| `CON-WAVE-HOP-PROPAGATION` | **Correct (F-02)** | Excerpt: wave-hop for frequencies above about 60 kHz, used at LF and for VLF distances less than about 1 000 km; geometric representation, not proof of classical specular hops. The “not a physical boundary” caution is right and should be kept. The recommendation also says not to use the information above 150 kHz (P.1147). |
| `CON-REFLECTION` | OK | P.310-11 B5–B7 excerpts define smooth/specular surface, rough surface, and diffuse reflection coefficient, not a free-standing “reflection” article. The paraphrase is fair. Rayleigh criterion and Fresnel-zone note are not copied (G-01). P.2146-0 is correctly kept out of general surfaces. |
| `CON-DIFFRACTION` | OK, model text unverified | Mechanism versus LOS/Fresnel/curvature is correctly separated. P.526-16 obstacle-model assumptions and frequency limits were **not** full-text verified. P.1812-8 kept as context. No knife-edge parameter or loss formula invented. |
| `CON-SCATTERING` | OK, G-06 remains open | Direct citations are specific terminology (C27/C30). C27/C30 wording in P.310-11 was **not** retrieved. The entry does not equate service models with a universal scattering predictor. Generality remains an open governance question, correctly disclosed. |
| `CON-ABSORPTION` | OK with F-08 | P.676-13 excerpt supports gaseous attenuation as absorption-dominated molecular loss, 1–1 000 GHz line-by-line and approximate 1–350 GHz. P.531-16 TOC has §6 Absorption (auroral and polar cap) on Earth–space paths. That supports a scoped direct citation, not general or HF sky-wave absorption. G-06 remains legitimate. |
| `CON-GROUND-ELECTRICAL-PROPERTIES` | OK | P.527-6 excerpt: complex permittivity up to 1 000 GHz for water, sea water, ice, soil, and vegetation; conductivity derivable from permittivity as a function of frequency and temperature; below-30 MHz permittivity/conductivity values retained in an attachment because of P.368/P.832. “Below-30 MHz attachment” and local variability are accurate. No conductivity number invented. |
| `CON-TERRAIN` | OK | Topographic-data scope versus obstruction physics is the right boundary (G-03). P.1058-2 and P.1511-3 texts were not re-read. No claim that terrain data includes buildings or vegetation. |
| `CON-TERRAIN-ROUGHNESS` | OK | P.310-11 B8 excerpt: statistical ground-height variation along part or all of a path; example Δh is the 10%–90% interdecile range. The draft correctly asserts no numerical parameterization. |
| `CON-NEAR-GROUND-PROPAGATION` | OK-pending | Research-pending / `research_pending` / `pending` direct source preserved. Context sources are not relabeled direct. P.2108-2 §3.1 is a height-related clutter correction, which makes it relevant context and still not a definition (see F-03). |
| `CON-VEGETATION` | OK, with F-07 | P.833-10 TOC includes attenuation, depolarization (§4), fade dynamics, and delay spread. Depolarization mention is excerpt-supported. Medium versus effect boundary is correct. |
| `CON-VEGETATION-ATTENUATION` | **Correct (F-07)** | P.833-10 recommends clause states models from 30 MHz to 100 GHz. The entry says no frequency range is established. That was honest relative to Catalog §12 and G-01; it is no longer the best statement after excerpt verification. |
| `CON-BUILT-ENVIRONMENT` | OK, with F-03 on the P.2108-2 model role | P.2040-4 title/status verified: in force, 1 MHz to 450 GHz, material/structure effects, not a full building stock. Passive-object exclusion preserved. |
| `CON-BUILDING-ENTRY-LOSS` | OK, range not re-derived | Statistical, not site-specific, 80 MHz–100 GHz kept as method scope. The 80 MHz–100 GHz bounds were **not** re-read from P.2109-2 in this review (metadata/Catalog inheritance). No house-specific loss invented. |
| `CON-CLUTTER-LOSS` | **Correct (F-03)** | P.2108-2 (11/2026) exists and is in force. Its model table is not one 30 MHz–100 GHz method. |
| `CON-SITE-SHIELDING` | OK, with F-05 | P.310-11 B10 excerpt is specifically reduction of **interfering** signals at an antenna near the ground. B11 is a dB ratio. No universal factor invented. |
| `CON-OBSTACLE-GAIN` | OK, with F-04 | P.310-11 B9 excerpt: field increase at a path end with an isolated obstacle, relative to the field at the same point if the obstacle were removed. Education note adds “scattering”, which B9 does not state. |
| `CON-SEA-SURFACE` | OK | P.2146-0 excerpt: bistatic scattering and coherent reflection, up to 100 GHz, wind 0.5–25 m/s, any elevation except grazing, not a full link model. Family 02 deferral is explicit (G-04). |
| `CON-SEA-SURFACE-BISTATIC-SCATTERING` | OK | Same P.2146-0 domain. Coherent plus diffuse components are in the recommendation procedure (excerpt/TOC). Grazing exclusion preserved. |
| `CON-BEAM-SPREADING` | OK | P.310-11 C15 excerpt: non-ohmic loss from vertical beam spreading caused by refractive-index variation with height. Distinct from free-space spreading. P.341-7 excerpt lists it as a loss component, not a propagation model. |
| `CON-ANTENNA-MEDIUM-COUPLING` | OK, with F-09 | P.341-7 excerpt lists aperture-to-medium coupling / antenna gain degradation as a scatter-related loss component, distinct from polarization coupling loss. C33 text was not retrieved. Extension toward sea-surface bistatic and ionospheric paths is not excerpt-supported. Separation from `MET-POLARIZATION-MISMATCH-LOSS` matches Catalog §4.2. |

### 4.1 Deeper scrutiny: equations, limits, materials, surfaces, terrain, conductivity, scattering

No equation, unit system, conductivity value, reflection coefficient, Fresnel radius, knife-edge parameter, or confidence score is fabricated. That is a real scientific-integrity strength.

The same caution produces a real applicability gap once public excerpts are consulted. The excerpts contain model-selection rules and sub-model frequency ranges that the draft either collapses or marks “not established”. Those are the Major/Minor corrections below. They are not a reason to invent values that were not retrieved (standard-atmosphere k, Δh formula, Rayleigh criterion, P.525 free-space formula). Those remain open under G-01 until a full-text pass records them with units and assumptions.

Terrain diffraction: the draft does not claim a validated amateur diffraction predictor. P.526-16 model coverage was not full-text verified. No contrary numerical claim was found in the draft.

Ground conductivity: P.527-6 excerpt supports frequency- and temperature-dependent complex permittivity, with conductivity calculated from it, plus a legacy below-30 MHz attachment. The draft’s refusal to treat P.832-4 as a site value is correct.

Scattering: general-mechanism status is wider than the retrieved direct terminology. The draft says so (G-06). Sea-surface bistatic limits match the P.2146-0 excerpt.

## 5. Disposition of G-01 through G-13

Existence of these gaps is **not** treated as a defect. Each is judged only on whether the draft conceals, misstates, or silently closes it.

| Gap | Disposition |
| --- | --- |
| **G-01** | Open and visible (front matter, every entry, §8, §10). Not concealed. This review partially reduces it for the clauses listed in §7. It does not close G-01. Full texts were not reviewed. |
| **G-02** | Correctly kept research-pending. Context sources, including P.2108-2, are not promoted. No defect. |
| **G-03** | Terrain topographic-data scope versus obstruction context is preserved. No defect. |
| **G-04** | Sea-surface deferral to Family 02 is explicit. P.2146-0 limits match the excerpt. No defect. Ownership still needs later family coordination; that is an open decision, not a draft error. |
| **G-05** | Model ranges are generally labeled as model scope. F-02 and F-03 show two places where the recorded model scope is coarser than the retrieved recommendation text. That is a correction to the applicability statement, not a silent conversion of a model range into a physical cutoff. |
| **G-06** | Disclosed. Still a legitimate open research/governance question. Excerpt checks do not prove a universal scattering or absorption mechanism. Do not close it by assumption. |
| **G-07** | The author-QA correction is accurate: `IARU-BAND-PLANS` is registered in Catalog §12.4, is not one of the 26 Family 01 row keys, and was not used. No allocation claim. Gap remains open. Not a defect. |
| **G-08** | All 30 × 8 cells inspected in §6 are `EVIDENCE-NOT-ASSESSED`. Not inferred from catalog inclusion. No defect. |
| **G-09** | No `SIG`/`OBS`/`MOD`/`EVD` record invented. `SIG-FIELD-STRENGTH` is named only as a seed, not a mapping. No defect. |
| **G-10** | Cross-family boundaries are stated and left open. No unilateral taxonomy change. No defect. |
| **G-11** | Main disambiguations (free space/LOS, horizon/curvature/k, ground/surface wave, mechanism quartet, clutter versus entry loss versus site shielding) are held. F-01 and F-04 are local wording defects inside that discipline, not a collapse of the taxonomy. |
| **G-12** | Service, statistical, indoor, aeronautical, and satellite-planning scopes are repeatedly marked as not amateur validation. No defect. |
| **G-13** | Not concealed. Public TOC verification **partially answers** it: P.531-16 Annex §6 is “Absorption”, with §6.1 auroral and §6.2 polar cap. The concept-row citation is therefore not empty. Catalog §12’s summary still omits the word absorption. The Family 01 entry should name the auroral/PCA Earth–space limit (F-08) and should not be read as support for Family 03 HF/MF D-region absorption. G-13 should stay open as a Catalog register inconsistency until governance updates §12. |

## 6. Findings

### 6.1 Critical

None.

No invented validation badge, no silent status upgrade, no concealed pending row, no ID/role change, and no claim that a model range is a physical law were found. The defects below are correctable scientific and source-precision defects.

### 6.2 Major

#### F-01 — Ground-wave component list is incomplete and not established by the cited direct-source excerpts

- **Severity:** Major.
- **Location:** `docs/catalog/01-fundamentals-terrestrial-and-built-environment.md`, `CON-GROUND-WAVE` lines 252–254 and education note line 269; cross-concept restatement line 919. Same component wording is the Catalog §10.2 scope summary (Catalog line 488), which this draft must not silently rewrite.
- **Description:** The entry teaches ground wave as surface-wave, ground-reflected, and diffracted components, and the education note repeats that list as accessible science. Standard ground-wave decomposition also includes the **direct** (space-wave) component. The reviewed P.368-10 excerpts describe a field-strength prediction method for terminals on or near a smooth homogeneous spherical Earth, 10 kHz–30 MHz, with local ground data important. They do not establish the three-component list or justify omitting the direct wave.
- **Evidence:** P.368-10 title and scope excerpts retrieved 2026-12-23 from the ITU recommendation page and searchable PDF text. Catalog line 488 is the inherited wording. This review did not full-text P.368-10, so the finding is “not supported by retrieved excerpts”, not “the recommendation text was proved to lack any component discussion”.
- **Why it matters:** Ground wave is a core amateur MF/HF concept. Teaching an incomplete component list as the physical explanation will confuse direct-wave/space-wave behavior at short range with surface-wave and diffracted beyond-horizon behavior.
- **Recommended correction:** Keep the Catalog sentence visible as Catalog scope. In the physical explanation and education note, state that the component list is unverified Catalog wording; do not present it as a complete P.368 decomposition. Record, as a research note rather than a new definition, that classical ground-wave treatments include a direct wave, and that a Catalog governance item is required before the canonical scope summary is changed. Do not relabel source roles.
- **Blocks acceptance:** Yes, until corrected or explicitly accepted by the Product Owner with that rationale. Does not justify rejection of the draft.

#### F-02 — Waveguide-mode and wave-hop applicability omits the retrieved method-selection rules

- **Severity:** Major.
- **Location:** `CON-EARTH-IONOSPHERE-WAVEGUIDE` lines 309–313; `CON-WAVEGUIDE-GUIDED-PROPAGATION` lines 335–340 and 348–350; `CON-WAVE-HOP-PROPAGATION` lines 362–367 and 375–377; §4.2 line 920.
- **Description:** The draft correctly says that “below about 150 kHz” is P.684-8 model scope, not a physical cutoff of the Earth–ionosphere waveguide. It then assigns that same model range to both the waveguide-mode concept and the wave-hop concept. The retrieved P.684-8 text is more specific.
- **Evidence:** Public PDF excerpt of Recommendation ITU-R P.684-8 (English), retrieved 2026-12-23. Substance of the excerpt: the recommendation predicts field strength below about 150 kHz by waveguide and wave-hop methods; a wave-hop treatment is described for frequencies above about 60 kHz and is to be used at LF and, for distances less than about 1 000 km, at VLF; a waveguide-mode method is described for frequencies below about 60 kHz and is to be used for VLF at distances greater than about 1 000 km; use of the information above 150 kHz is not recommended, with P.1147 indicated for higher frequencies. Chinese/Spanish excerpts agree on the distance/frequency split. This is excerpt verification, not a full annex read.
- **Why it matters:** These two concepts exist to keep the representations distinct. A reader who applies “both methods, below 150 kHz” will miss the recommendation’s own selection rule. The true statement “150 kHz is not a physical boundary” must not be read as “the method is endorsed above 150 kHz”.
- **Recommended correction:** In the model-validity fields, add the excerpt-verified selection conditions and the recommendation’s own “do not use above 150 kHz” caution, labeled as public-excerpt verification, model guidance, and not a physical cutoff. Keep G-01 open for the annex equations and D-region assumptions. Do not change Catalog status.
- **Blocks acceptance:** Yes, until corrected or explicitly accepted by the Product Owner with rationale.

#### F-03 — P.2108-2 is not one 30 MHz–100 GHz clutter method

- **Severity:** Major.
- **Location:** `CON-CLUTTER-LOSS` lines 721–726 and 734–735; `CON-BUILT-ENVIRONMENT` line 672; §5 line 968; §7.2 line 1052. Related context only: `CON-NEAR-GROUND-PROPAGATION` line 587 and `CON-VEGETATION` line 614.
- **Description:** The draft states P.2108-2 as a statistical clutter-loss method from 30 MHz to 100 GHz. The in-force P.2108-2 model table retrieved in this review has different frequency ranges by terminal geometry.
- **Evidence:** ITU page confirms P.2108-2 (11/2026) in force, approved 2026-11-09. Searchable PDF extract of the model summary, retrieved 2026-12-23, gives in substance: §3.1 terminal below representative clutter height, 0.03–3 GHz, an end-loss/height correction; §3.2 terrestrial terminal within clutter, 0.5–67 GHz; §3.3 one terminal in clutter and the other a satellite, aircraft, or other elevated platform, 0.5–100 GHz. An older scope sentence of “30 MHz to 100 GHz” may still describe the recommendation envelope. It does not describe each model.
- **Why it matters:** Amateur paths are mostly terrestrial, not Earth–space. A single 30 MHz–100 GHz label overstates HF clutter-method coverage and hides the height-related 0.03–3 GHz model that is relevant context for near-ground propagation. That context still must not be upgraded to a direct height-gain definition (G-02).
- **Recommended correction:** Replace the single range with the excerpt-verified sub-model ranges, state that 30 MHz–100 GHz is at most an envelope if a scope sentence says so, and keep every range labeled as model scope. Leave `CON-NEAR-GROUND-PROPAGATION` research-pending.
- **Blocks acceptance:** Yes, until corrected or explicitly accepted by the Product Owner with rationale.

### 6.3 Minor

#### F-04 — Obstacle-gain education adds scattering

- **Severity:** Minor.
- **Location:** `CON-OBSTACLE-GAIN` education note, line 790. Definition at lines 773–775 is closer to the source.
- **Description:** B9, in the French/English extracts, is field enhancement relative to the same point with the obstacle removed. The education note says enhancement can come from “diffraction/scattering”. Scattering is not in the retrieved definition.
- **Evidence:** P.310-11 B9 public excerpt.
- **Why it matters:** It blurs `CON-OBSTACLE-GAIN`, `CON-DIFFRACTION`, and `CON-SCATTERING`, which the rest of the draft carefully separates.
- **Recommended correction:** Limit the education mechanism hint to the B9 comparison, or mark any diffraction interpretation as a teaching hypothesis pending the full clause.
- **Blocks acceptance:** No, if the Major findings are resolved. Should still be corrected in the same pass.

#### F-05 — Site shielding is broadened from interfering signals to signals generally

- **Severity:** Minor.
- **Location:** `CON-SITE-SHIELDING` lines 746–748 and education line 763.
- **Description:** Retrieved B10 is reduction of interfering radio signals at an antenna near the ground by nearby natural or artificial obstacles. The entry says “signals or interference”.
- **Evidence:** P.310-11 B10/B11 excerpts.
- **Why it matters:** Site shielding in this vocabulary is an interference/reception-context factor, not a general wanted-signal loss model. Conflating it with clutter loss is exactly the misconception the entry otherwise warns against.
- **Recommended correction:** Use the interference-specific definition. Keep B11 as a dB ratio with no universal value.
- **Blocks acceptance:** No.

#### F-06 — Free-space definition omits infinite extent

- **Severity:** Minor.
- **Location:** `CON-FREE-SPACE` lines 86–88.
- **Description:** Retrieved B1 is propagation in a homogeneous ideal dielectric medium which may be considered of infinite extent in all directions. The entry has the homogeneous dielectric baseline and correctly excludes LOS, but drops “infinite extent”.
- **Evidence:** P.310-11 B1 Arabic/Russian/English extracts.
- **Why it matters:** Infinite extent is what excludes boundaries, ground, and atmosphere from the baseline. Without it, “no obstacles” is a weaker statement.
- **Recommended correction:** Restore the infinite-extent condition as definitional text, still without inventing a P.525 formula.
- **Blocks acceptance:** No.

#### F-07 — Vegetation model frequency range is established in the direct source and omitted

- **Severity:** Minor.
- **Location:** `CON-VEGETATION` lines 611–614; `CON-VEGETATION-ATTENUATION` lines 638–641.
- **Description:** The entry says typical ranges are not established and that Catalog §12 gives no P.833-10 frequency range, so none is invented. That process statement was accurate. The recommendation’s own recommends clause, retrieved here, says Annex 1 models address 30 MHz to 100 GHz. Individual models inside the annex have narrower measurement bases (for example woodland data discussed to about 30 GHz).
- **Evidence:** P.833-10 English recommends clause and TOC, including §4 Depolarization, §5 Dynamic effects, §6 Delay-spread. Excerpt, not full annex.
- **Why it matters:** Vegetation attenuation is one of the few Family 01 effects with a direct model recommendation. Leaving the model range as unknown understates a verified source limit and invites readers to treat “not established” as “the source has no range”.
- **Recommended correction:** Record 30 MHz–100 GHz as P.833-10 model scope, not a physical boundary, with the excerpt-verification flag and the site/species/season/weather limit already present. Do not copy individual empirical coefficients from this review.
- **Blocks acceptance:** No. It should be corrected with the Major applicability fixes.

#### F-08 — Ionospheric absorption citation is directionally supported but underspecified

- **Severity:** Minor.
- **Location:** `CON-ABSORPTION` lines 470 and 475; §5 line 979; G-13 line 1089.
- **Description:** The entry says P.531-16 is direct for an “ionospheric absorption aspect”. The retrieved TOC supports absorption only as Annex §6, auroral (§6.1) and polar cap (§6.2), inside an Earth–space satellite-planning recommendation. It does not support general absorption or the Family 03 HF/MF D-region absorption concept, which has different direct sources.
- **Evidence:** P.531-16 English TOC page and scope excerpts. Scope bullets retrieved (Faraday, group delay/phase, scintillation, refraction, Doppler) do not themselves name absorption; the annex TOC does. G-13 correctly flagged the register mismatch.
- **Why it matters:** Without the auroral/PCA Earth–space limit, Family 01 appears to own ionospheric absorption that Family 03 already scopes differently.
- **Recommended correction:** Name the TOC-verified absorption sections and path class. Keep G-06 open. Leave Catalog §12 wording unchanged until a governance edit.
- **Blocks acceptance:** No.

#### F-09 — Antenna-to-medium coupling is extended beyond the retrieved loss-component wording

- **Severity:** Minor.
- **Location:** `CON-ANTENNA-MEDIUM-COUPLING` lines 885–894.
- **Description:** P.341-7 lists aperture-to-medium coupling loss or antenna gain degradation as a loss component that may arise from substantial scatter on the path, distinct from polarization coupling loss. The entry also points the concept at sea-surface bistatic scattering and the ionosphere. C33’s P.310-11 wording was not retrieved, so this review cannot confirm or refute the clause number.
- **Evidence:** P.341-7 excerpt. C33: unverified.
- **Why it matters:** The term is a scatter-link loss component. Treating it as a general ionospheric or sea-surface coupling loss, even with “where applicable”, is an unsupported broadening.
- **Recommended correction:** Keep the P.341-7 loss-component statement. Mark sea-surface and ionospheric applications as not established until C33 or another direct clause is verified. Keep the metric distinction.
- **Blocks acceptance:** No.

#### F-10 — Ground-wave upper bound is written both as “<30 MHz” and as “10 kHz–30 MHz”

- **Severity:** Minor.
- **Location:** `CON-GROUND-WAVE` line 260 versus lines 259 and 1133.
- **Description:** The P.368-10 title retrieved here is “between 10 kHz and 30 MHz”. The entry also says the scope “notes <30 MHz”, which can be read as excluding 30 MHz.
- **Evidence:** ITU recommendation page for P.368-10 (08/2022).
- **Why it matters:** Small, but this is exactly the class of numerical-limit statement the review was asked to check.
- **Recommended correction:** Use the title bounds as the method scope and drop the bare “<30 MHz” or define it as the Catalog limitation phrase, not a new bound.
- **Blocks acceptance:** No.

#### F-11 — Ambiguous “do not extend below-~150 kHz” sentence

- **Severity:** Minor.
- **Location:** `CON-EARTH-IONOSPHERE-WAVEGUIDE` line 310.
- **Description:** “Do not extend below-~150 kHz source scope into a universal physical cutoff” can be misread as “do not extend the concept below 150 kHz”.
- **Evidence:** Sentence as written. Related to F-02 but independently a wording defect.
- **Why it matters:** The intended caution is important; the syntax undermines it.
- **Recommended correction:** Rewrite as: the recommendation’s below-about-150 kHz scope must not be restated as a physical cutoff, and must also not be read as permission to apply the method above that scope.
- **Blocks acceptance:** No.

### 6.4 Informational

#### F-12 — Frozen §11.2 review status lags the authorization

- **Severity:** Informational.
- **Location:** Draft §11.2 line 1173 says independent review is “Not authorized / `BACKLOG`”. Front matter line 3 says the review is pending. Backlog records `PD-F01-011` as `IN_PROGRESS` under an explicit Product Owner authorization, with the draft frozen.
- **Description:** This is expected freeze lag, not concealment of the review. It should not be fixed by editing the frozen artifact during review.
- **Blocks acceptance:** No. Update the status row only when a later authorized edit is made.

#### F-13 — Equations and reference values are absent by design, and some are now excerpt-available

- **Severity:** Informational. Not a defect under the approved template rule “do not invent”, and not a concealed gap (G-01 and the open-question lists).
- **Location:** Geometry, diffraction, effective-radius, Fresnel, reflection, and free-space entries generally; especially `CON-EFFECTIVE-EARTH-RADIUS` lines 223–237 and `CON-FRESNEL-ZONE` lines 142–156.
- **Description:** Retrieved excerpts include, and the draft correctly does not assert: C17 relation \(1/k = 1 + a\,dn/dh\); standard-atmosphere note of about 4/3 and about 8 500 km with an angle limit; B8 interdecile Δh example; B5 Rayleigh criterion and first-Fresnel-zone note. A later full-text pass can add these as sourced statements with units and assumptions. This review does not supply them as new draft text.
- **Blocks acceptance:** No. It does mean v0.2 is not yet a stand-alone computational teaching reference.

#### F-14 — Designated-reviewer identity is a process fact, not a draft defect

- **Severity:** Informational.
- **Location:** Backlog designation versus this report’s reviewer line.
- **Description:** The backlog names ChatGPT. This report’s author is Grok 4.7. Scientific findings do not depend on that label. Product Owner confirmation of reviewer identity is outside this reviewer’s authority.
- **Blocks acceptance:** Not a content block. It is a commissioning question for the Product Owner.

## 7. Source-verification limitations

No recommendation was full-text verified. PDF downloads were not readable as complete files in this environment. The table records only what this review actually retrieved.

| Source key | Verification class | What was checked | Not checked |
| --- | --- | --- | --- |
| `ITU-P.310-11` | Public excerpt | B1, B2, B3, B5–B11 titles/definitions in EN/FR/ES/AR/ZH extracts; C15 beam spreading; C16/C17 numbering and k relation; C15 insertion relative to P.310-10 | C27, C30, C33 wording; full notes |
| `ITU-P.341-7` | Public excerpt | Loss-component list including beam spreading and aperture-to-medium coupling, distinct from polarization coupling loss | Full recommendation |
| `ITU-P.525-5` | Unverified this review | Catalog role only | Formula, units, frequency notes |
| `ITU-P.526-16` | Unverified this review | Not retrieved as v16 text | Obstacle models, frequency assumptions, Fresnel formulas |
| `ITU-P.368-10` | Public excerpt / metadata | Title, in-force 08/2022, 10 kHz–30 MHz, terminals on/near ground, ground dependence | Component taxonomy, curves, mixed-path annex |
| `ITU-P.684-8` | Public excerpt | Scope, 60 kHz and 1 000 km method split, 150 kHz recommendation limit, D-region/ground inputs mentioned | Annex equations and accuracy attachment |
| `ITU-P.527-6` | Public excerpt | 1 000 GHz complex-permittivity scope; conductivity from permittivity; below-30 MHz attachment | Material parameter tables and numerical values |
| `ITU-P.832-4` | Unverified this review | Catalog “coarse atlas” not re-checked against the atlas | Map resolution |
| `ITU-P.1058-2`, `ITU-P.1511-3` | Unverified this review | — | Resolution/accuracy clauses |
| `ITU-P.833-10` | Public excerpt | Recommends 30 MHz–100 GHz; TOC includes depolarization, dynamics, delay spread | Individual model coefficients |
| `ITU-P.2040-4` | Metadata plus limited excerpt | In force 09/2025; title 1 MHz–450 GHz; material/structure guidance | Material table and uncertainty clauses |
| `ITU-P.2109-2` | Unverified this review | 80 MHz–100 GHz and “not site-specific” not re-read | Statistical assumptions |
| `ITU-P.2108-2` | Public excerpt / metadata | In force 11/2026; sub-model ranges 0.03–3, 0.5–67, and 0.5–100 GHz | Full equations |
| `ITU-P.1238-13` | Unverified this review | — | 300 MHz–450 GHz clause |
| `ITU-P.1546-6`, `ITU-P.1812-8`, `ITU-P.528-5`, `ITU-P.452-18`, `ITU-P.617-6`, `ITU-P.834-9` | Unverified this review | Catalog scopes only | Distance, percentage, and service limits |
| `ITU-P.676-13` | Public excerpt | 1–1 000 GHz line-by-line; approximate method 1–350 GHz; profile/map dependence | Spectroscopy uncertainty annex |
| `ITU-P.530-19` | Unverified this review | — | Fresnel clearance criteria |
| `ITU-P.372-18` | Metadata plus scope excerpt | In force 09/2026; background noise 0.1 Hz–100 GHz; not a receiver model in the scope note | Noise figures |
| `ITU-P.531-16` | Public excerpt / TOC | Earth–space scope 0.1–12 GHz or above critical frequency to tens of GHz; Annex §6 auroral and polar-cap absorption | Absorption calculation and magnitude tables |
| `ITU-P.2146-0` | Public excerpt | ≤100 GHz, wind 0.5–25 m/s, grazing excluded, coherent and diffuse procedure, not a full link model | Coefficient equations and sea-state assumptions |

Catalog version/date claims that were metadata-checked and matched the ITU pages retrieved: P.310-11 (09/2025), P.2040-4 (09/2025), P.2108-2 (11/2026), P.368-10 (08/2022), P.372-18 (09/2026), P.527-6 (09/2021), P.833-10 (09/2021), P.2146-0 (08/2022), P.684-8 (08/2022), P.676-13 (08/2022). Unlisted version strings were not independently confirmed.

## 8. Positive findings

These are affirmations from inspection, not from the author QA report.

1. All 30 Catalog §10.2 IDs appear once, with preferred names, roles, and knowledge statuses matching the Catalog table. The research-pending row is not upgraded.
2. Independent recount of role segments matches the draft’s totals: 26 unique §12 keys; `direct` 29; `context` 20; `model` 14; `pending` 1.
3. All eight capability cells for all 30 concepts are `EVIDENCE-NOT-ASSESSED`. `pending`, `research_pending`, and `EVIDENCE-NOT-ASSESSED` are not substituted for one another.
4. No validation, amateur-suitability, provider, or runtime claim is made. Missing evidence is not written as zero or “no propagation”.
5. Model ranges that the draft does state are repeatedly labeled as model scope (P.684-8, P.2109-2, P.2146-0, P.2040-4, P.676-13). The failures are omitted internal splits (F-02, F-03), not a general confusion of model scope with physics.
6. Effective-Earth-radius numbering C16/C17 is correct for P.310-11, including the shift from P.310-10. Refusing to publish k = 4/3 as universal is scientifically right.
7. Beam-spreading C15 matches the retrieved definition and is correctly separated from free-space spreading.
8. P.2146-0 sea-surface limits in the draft match the retrieved scope, including grazing exclusion and the wind bounds.
9. P.527-6 “below-30 MHz attachment” is a real attachment/appendix, not a garbled phrase. No conductivity atlas value is treated as a site measurement.
10. P.833-10 depolarization is a real annex section, so the vegetation-medium mention is not an invented mechanism.
11. P.531-16 does contain an absorption section, so G-13 was a fair consistency flag rather than a false citation. The needed correction is scope (F-08), not deletion.
12. Cross-family exclusions (`CON-PATH-PASSIVE-OBJECT`, Family 02 sea-surface deferral, Family 03 absorption boundary, Family 06 metrics) are stated as boundaries, not redefined.
13. Education misconceptions in §9.2 are the right set. Accessibility notes do not rely on color alone. They are outlines, and `CAP-EDUCATION` is honestly unassessed.
14. Template field groups required by `PD-F01-002` are present on the entries read (all 30). Typed relationships are not invented where Catalog records none.

Concepts sufficiently supported for acceptance **of their current hedged text**, subject to the corrections above and to remaining G-01 limits: `CON-LINE-OF-SIGHT`, `CON-RADIO-HORIZON`, `CON-EFFECTIVE-EARTH-RADIUS`, `CON-BEAM-SPREADING`, `CON-SEA-SURFACE`, `CON-SEA-SURFACE-BISTATIC-SCATTERING`, `CON-GROUND-ELECTRICAL-PROPERTIES`, `CON-NEAR-GROUND-PROPAGATION` (as pending), `CON-TERRAIN` (as topographic-data scoped), `CON-TERRAIN-ROUGHNESS`, `CON-BUILT-ENVIRONMENT` except the P.2108-2 range wording, and `CON-BUILDING-ENTRY-LOSS` at the level of “statistical, not site-specific”, with the 80 MHz–100 GHz numbers still not re-verified here.

## 9. Overall recommendation

**REQUIRES CORRECTIONS**

The draft is a disciplined pilot: IDs, roles, statuses, source keys, evidence-class separation, and open gaps are handled carefully, and it does not invent physics to fill G-01. It is not rejected.

It is not ready for Product Owner acceptance as the Family 01 document until F-01, F-02, and F-03 are corrected or explicitly accepted with rationale. F-04 through F-11 should be corrected in the same authorized edit. G-01 through G-13 should remain open except where this report’s excerpt checks are adopted as partial verification notes. No Catalog status, ID, or source-register change is recommended as part of the correction; F-01 and F-08 may later need a separate governance item.

This recommendation is not acceptance. `PD-F01-012` remains the Product Owner’s decision. The expected SHA-256 was not recomputed here. Full-text verification was not performed.

## 10. Files and actions

- Created: `docs/drafts/PD-F01-011_INDEPENDENT_REVIEW_REPORT.md` (this file).
- Not modified: the Family 01 draft, Catalog, Product Brief, backlog, author QA report, or any other project file.
- Not performed: corrections, `PD-F01-012`, commit, or push.
