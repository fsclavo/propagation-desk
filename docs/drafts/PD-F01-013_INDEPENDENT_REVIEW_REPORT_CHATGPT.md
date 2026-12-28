# PD-F01-013 — Independent Review Report

**Project:** Propagation Desk  
**Artifact reviewed:** Family 01 — Fundamentals, Terrestrial and Built Environment  
**Artifact version:** Draft v0.3  
**Review date:** 2026-12-28  
**Reviewer:** ChatGPT (independent reviewer; not the remediation author)  
**Prior review:** PD-F01-011, Draft v0.2, verdict `REQUIRES CORRECTIONS`  
**Remediation task:** PD-F01-013  
**Verdict:** **APPROVED WITH MINOR FINDINGS** — for the remediation response, not final Family Document acceptance.

## 1. Executive verdict

The v0.3 remediation adequately resolves the three Major findings from PD-F01-011 at the level of documentation, source attribution and model-applicability explanation required by that review. The corrections are traceable in the draft and register, and the relevant ITU-R source clauses were independently checked for this review.

No remaining Critical or Major content finding was identified in F-01–F-03. Findings F-04–F-11 are also substantively resolved. Two minor editorial/verification-clarity observations remain:

- The `CON-OBSTACLE-GAIN` source-reference line says that B9 “states no propagation mechanism”. The definition and education text correctly say B9 **does not specify** a mechanism. The source-reference wording should be aligned so it does not imply that B9 establishes the non-existence of a mechanism.
- The heading “Full-text remediation verification record” and the phrase “full-text check confirms” could be read as claiming a comprehensive recommendation-wide review. The document elsewhere correctly describes targeted clause inspection and explicitly says the annex/equation audit is incomplete. The heading and G-13 wording should be made consistent with that narrower verification class.

These are minor and do not undo the scientific corrections. They should be recorded for editorial cleanup in an authorized revision or acceptance handoff.

This verdict is **not** acceptance of the final Family 01 document, does not close G-01–G-13, does not amend the canonical Catalog, and does not authorize PD-F01-012. Product Owner authority remains unchanged.

## 2. Scope, evidence and limitations

Reviewed the six supplied artifacts:

1. Family 01 draft v0.3.
2. PD-F01-013 remediation register.
3. PD-F01-013 remediation QA report.
4. PD-F01-013 execution report.
5. PD-F01-013 frozen review package.
6. PD-F01-011 independent review report for v0.2.

Also consulted the canonical Propagation Catalog v1.0 in the Library for Family 01 row comparison.

The six supplied artifacts' SHA-256 hashes were independently recomputed from the uploaded files and all matched the hashes declared in the frozen package:

| Artifact | Recomputed SHA-256 | Result |
|---|---|---|
| Family 01 v0.3 | `d7f5dfeeb31d7660b246b392080bc7d8fe41733ad40e4fed6f15f0a0589ae4a3` | MATCH |
| Remediation register | `fcc33b5171b10a758c8fc03c60693ae1fc5e81a57a9834f7519db18ffe0c567a` | MATCH |
| Remediation QA report | `3934d5cbf232b4d0342a8c295b121949c1c7bf656500a496f0a7c24f54bbf28f` | MATCH |
| Execution report | `11c4b69db4652fbe940dc25be29d2439a064364d1ab4ceaca3065c6300ef9cc1` | MATCH |
| Frozen review package | `6cb423a09184f2668bd9ef14697f988dd3aecbe3300de6857964d1030bfb7f79` | MATCH |
| PD-F01-011 review report | `9aad61d2ef0f194d2e9db650e7e9e24ab7a7ea29cc85901c70fccb6cb29ed52e` | MATCH |

The v0.2 source artifact itself was not supplied and has been overwritten at its former path by v0.3. Its historic hash therefore could not be independently recomputed, and no byte-level v0.2-to-v0.3 diff was possible. This limits historical integrity verification but does not invalidate review of the supplied v0.3 artifact.

The review independently checked relevant official ITU-R clauses for P.368-10, P.341-7, P.684-8, P.2108-2, P.310-11, P.525-5, P.833-10 and P.531-16. It did not conduct an exhaustive audit of every clause, annex, equation or all 26 registered sources. G-01 remains open. No claim of validation for amateur-radio paths or of model suitability beyond the sources' stated scopes is made.

## 3. Major findings F-01–F-03

### F-01 — Ground-wave component list and direct-wave contribution

**Disposition: RESOLVED at the draft-documentation level.**

The v0.3 `CON-GROUND-WAVE` entry now distinguishes the Catalog's inherited scope summary from a complete physical component taxonomy. It correctly characterizes P.368-10 as a ground-wave field-strength prediction method with stated assumptions and operating conditions, not as a definitive component list. It explicitly avoids claiming that P.368-10 establishes the full decomposition.

The added direct/space-wave note is clearly labelled as a research note rather than a new definition. P.341-7 §1.2 and Annex 3 provide relevant contextual support for direct-ray and reflected-ray interference for antennas on or near the ground. That is a suitably limited use of P.341-7: it supports the existence/relevance of direct and reflected rays in the stated near-ground case, not a universal or exhaustive ground-wave taxonomy.

The Catalog's existing component summary remains unchanged, and the draft records that a separate Catalog-governance decision plus further source verification is required before amending it. This is consistent with the scope boundary and does not silently change the registered source-role string.

Residuals: the complete component decomposition remains a research/governance question; G-01 and G-11 remain open. This is not a claim that the underlying physical taxonomy has been exhaustively established.

### F-02 — P.684-8 waveguide-mode versus wave-hop selection

**Disposition: RESOLVED.**

The v0.3 entries now separate the Recommendation's overall below-about-150-kHz scope from the method-selection rules:

- Waveguide-mode treatment: VLF paths over approximately 1,000 km, with the method's frequency scope extending up to about 60 kHz.
- Wave-hop treatment: LF and VLF paths below approximately 1,000 km; the Recommendation discusses the above-about-60-kHz region, LF applicability around 60–150 kHz, and a large-distance extension down to 10 kHz using multiple paths.
- Use above 150 kHz is not recommended by P.684-8; the reference to P.1147 is reported as a referral, not represented as independently reviewed.

The document labels these as method/model selection conditions, not physical boundaries. It preserves the distinction between the Earth–ionosphere waveguide environment, the waveguide-mode representation and the wave-hop representation. The remaining unreviewed equations, examples and higher-frequency methods are disclosed under G-01.

### F-03 — P.2108-2 clutter-loss model ranges

**Disposition: RESOLVED.**

The v0.3 text no longer presents P.2108-2 as one uniform 30-MHz–100-GHz clutter-loss method. It distinguishes the Recommendation's overall scope envelope from its three terminal-geometry-specific model scopes:

- §3.1: height-gain correction for a terminal below representative clutter height, 0.03–3 GHz.
- §3.2: terrestrial terminal within clutter, 0.5–67 GHz, with path-length, terminal-height and percentage conditions.
- §3.3: Earth-space/aeronautical/elevated-terminal scenario, 0.5–100 GHz, with its own elevation, ground-station-height and scenario conditions.

The draft appropriately keeps these as model applicability ranges rather than physical frequency limits. It also preserves `CON-NEAR-GROUND-PROPAGATION` as Research-pending and treats P.2108-2 §3.1 as context rather than a direct definition of near-ground propagation. The equations and full coefficient/uncertainty details remain outside this targeted review and under G-01.

## 4. Minor findings F-04–F-11

| Finding | Review result | Comment |
|---|---|---|
| F-04 Obstacle gain | Substantively resolved; minor wording cleanup remains | B9's comparative enhancement definition is correctly used and the education note no longer attributes scattering/diffraction as a defined mechanism. One source-reference sentence should say “B9 does not specify a propagation mechanism”, not “B9 states no propagation mechanism”. See R-01. |
| F-05 Site shielding | Resolved | B10/B11 are correctly restricted to reduction of interfering radio signals at a near-ground antenna; B11's factor is described as a dB ratio. It is not generalized to wanted-signal path loss. |
| F-06 Free-space | Resolved | The infinite-extent condition is restored, and free-space is kept distinct from LOS geometry and from a complete real-path prediction. |
| F-07 Vegetation | Resolved | P.833-10's 30-MHz–100-GHz overall model scope is included, with explicit warning that individual models have narrower, geometry-specific ranges. No universal physical bound or constant vegetation loss is inferred. |
| F-08 Absorption / P.531-16 | Resolved | P.531-16 is scoped to Earth-space satellite-planning absorption, including auroral and polar-cap sections, not a general absorption definition or Family 03 HF/MF D-region absorption. G-06/G-13 remain open. |
| F-09 Antenna-medium coupling | Resolved | P.310-11 C33 and P.341-7 §1.2 are used for scatter-related antenna-gain degradation/coupling, without unsupported ionospheric or sea-surface examples; polarization mismatch remains distinct. |
| F-10 P.368-10 frequency wording | Resolved | The title/Recommends/Annex 1 range 10 kHz–30 MHz is stated; the Scope's “less than 30 MHz” and Catalog `<30 MHz` shorthand are acknowledged without converting them into a separate physical limit. |
| F-11 P.684-8 wording | Resolved | The ambiguous sentence is replaced with a clear statement that the Recommendation's below-about-150-kHz scope is neither a physical cutoff nor permission to apply the Recommendation above its scope. |

## 5. New minor observations

### R-01 — Obstacle-gain source-reference wording

**Severity:** Minor.  
**Location:** `CON-OBSTACLE-GAIN`, “Source references and role labels” line in v0.3.

The definition and education paragraphs say that P.310-11 B9 does not specify a mechanism. The source-reference line instead says “B9 states no propagation mechanism”. The latter can imply that B9 affirmatively establishes that no mechanism exists, which is stronger than the evidence. B9 provides a comparative definition of field enhancement relative to the obstacle-removed case; it leaves the physical mechanism unspecified.

**Recommended wording:** “P.310-11 full text retrieved; B9 enhancement definition verified; B9 does not specify a propagation mechanism; G-01 remains open for evidence beyond the definition.”

This is an editorial clarification, not a remaining scientific defect in the main definition or education explanation.

### R-02 — Verification heading and G-13 phrase

**Severity:** Minor / clarity.  
**Locations:** §5.1 heading “Full-text remediation verification record (PD-F01-013)” and G-13's “full-text check confirms” wording.

The draft accurately discloses elsewhere that only relevant clauses/scope were inspected and that exhaustive clause-by-clause, annex and equation verification was not completed. Section 5.1 also lists the exact clauses inspected and a verification boundary. However, the heading and the G-13 phrase may be read as implying a complete recommendation-wide full-text verification.

**Recommended wording:** Rename §5.1 to “Targeted source-clause verification record (PD-F01-013)” and change G-13 to “Targeted review of P.531-16 Annex §6…” (or equivalent). Keep the existing scope/annex limitations and G-01 status.

This is a terminology clarification; it does not invalidate the clause-level evidence actually checked.

## 6. Informational findings F-12–F-14

- **F-12 — Status record:** Resolved in v0.3. Front matter, version history and review/approval table correctly identify PD-F01-011 as `REVIEW` / `REQUIRES CORRECTIONS`, PD-F01-013 as completed but `REVIEW`, and PD-F01-012 as `BACKLOG` / not started. The v0.2 baseline is not retroactively rewritten.
- **F-13 — Missing equations/reference values:** Correctly dispositioned as intentional for this draft. No unsupported formulas or values were introduced. G-01 remains open for a future authorized, sourced technical pass.
- **F-14 — Reviewer designation:** Remains a Product Owner process decision. The PD-F01-011 report identifies Grok 4.7 as its reviewer, while the preceding backlog designation named ChatGPT. The current review of v0.3 is performed by ChatGPT and is independent of the remediation author; this does not retroactively change who performed PD-F01-011 or settle whether that earlier assignment satisfied the original designation. The Product Owner should explicitly record the disposition of F-14.

## 7. Taxonomy, evidence and governance controls

The current Catalog v1.0 rows were consulted for Family 01. The v0.3 document preserves the canonical names, IDs, roles and registered source/role strings, including the distinction between `CON-GROUND-WAVE` and `CON-SURFACE-WAVE`, and the research-pending status of `CON-NEAR-GROUND-PROPAGATION`.

The supplied QA and integrity review report that:

- All 30 Family 01 concepts appear exactly once as primary entries.
- The 26 registered Family 01 source keys resolve in Catalog §12.
- All 240 capability cells (30 concepts × 8 capabilities) remain `EVIDENCE-NOT-ASSESSED`.
- G-01–G-13 remain open.
- No unauthorized `SIG`, `OBS`, `MOD`, `EVD` or `MET` records were created.
- The canonical Catalog and Product Brief were not modified.

The structural comparisons and hash checks are consistent with the supplied evidence. The 30×8 count, source-key count and unresolved-gap discipline are also visible in the draft and author QA. These checks do not constitute scientific validation or a complete audit of all source claims.

## 8. Source verification and residual limitations

For this independent review, official ITU-R materials were consulted for the clauses central to F-01–F-11, particularly:

- P.368-10: Scope, Recommends 1–4 and Annex 1 conditions; the 10 kHz–30 MHz method scope, near-surface conditions and vertical far-field component.
- P.341-7: §1.2 loss components and Annex 3 direct/reflected-ray near-ground discussion.
- P.684-8: overall scope, §1.1–1.3 method selection/distance conditions, above-150-kHz caution, and Annex 2 frequency/accuracy discussion.
- P.2108-2: Scope, Table 1 and §§3.1–3.3 model-specific frequency/terminal conditions.
- P.310-11: B1, B9–B11 and C33 definitions relevant to free-space, obstacle gain, site shielding and antenna-medium coupling.
- P.525-5: Annex free-space definition.
- P.833-10: Recommends/Annex 1 overall model scope and narrower individual models.
- P.531-16: Earth-space scope and Annex §6.1/§6.2 absorption sections.

Not all 26 registered source documents, every clause, every annex, or every equation was independently examined. The source PDFs were not included in the frozen package. The v0.2 bytes are unavailable, so no historic v0.2 hash recomputation or direct diff was possible. Those limits are retained under G-01 and the historical-baseline note.

## 9. Final recommendation to the Product Owner

**Verdict: APPROVED WITH MINOR FINDINGS.**

The three Major findings and the substantive content of F-04–F-11 are resolved in v0.3. Two minor editorial clarifications (R-01 and R-02) remain. The Product Owner may accept PD-F01-013 with those observations recorded, or require the small wording cleanup in an authorized follow-up revision before acceptance.

This report does not:

- accept the final Family 01 document;
- close G-01–G-13;
- amend Catalog v1.0;
- resolve F-14 on behalf of the Product Owner;
- authorize PD-F01-012;
- authorize commits or pushes.

**Required governance state pending Product Owner decision:** PD-F01-013 remains `REVIEW` until the Product Owner records acceptance or requests further work. PD-F01-012 remains `BACKLOG` and not started.
