# PD-DISC-001 — User Research Plan and Protocol

> **Task:** `PD-DISC-001` — User research plan and validation of assumptions A2/A3  
> **Epic:** EPIC-04 — Product and Technical Discovery  
> **Priority:** P2  
> **Status:** Plan and protocol prepared 2026-12-29 — submitted in `REVIEW` with evidence-limited findings report; **not `ACCEPTED`** (only the Product Owner accepts deliverables). Actual participant research has **not** been executed: no participants contacted/interviewed/surveyed, no data collected, no findings invented.  
> **Authorization:** Product Owner instruction “continua” on 2026-12-29, continuing after `PD-PROV-003` acceptance/commit/push, for `PD-DISC-001` as the next task after the provider-integration block.  
> **Dependencies:** None. Downstream `PD-DISC-002` depends on this task and `PD-PROV-001` (`ACCEPTED`); `PD-DISC-003` depends on this task, `PD-DISC-002` and `PD-PROV-003` (`ACCEPTED`).  
> **Deliverables:** This research plan/protocol and companion evidence-limited findings report `docs/drafts/PD-DISC-001_USER_RESEARCH_FINDINGS_REPORT.md`.  
> **Authority:** `docs/PRODUCT_BRIEF.md` (Draft for Product Owner Approval; §2 target users `[Recommendation to validate]`, §3 scenarios, §12.2–§12.3 MVP candidates/criteria, §15 A2/A3/OD2/R6/R10 and related open items); `AGENTS.md` research/evidence and product-decision rules; `docs/PROJECT_BACKLOG.md` §D/§H; `docs/SCIENTIFIC_EVIDENCE_FRAMEWORK.md` v0.2 evidence/verification- honesty reference where relevant (this is user research, not scientific validation). No authoritative document is modified by this task.  
> **Boundary:** No MVP selection, product-scope change, feature implementation, technical stack/architecture choice, or Product Brief rewrite. No participant data/results/citations are fabricated. Research findings remain evidence-limited until real participant research is authorized and executed.

## 1. Purpose and research objectives

This plan defines how to gather, analyze and report real user evidence to test product needs, workflows and assumptions **A2** (“Users value local-first/offline-capable desktop operation”) and **A3** (“Users want provenance and comparison rather than a single opaque propagation score”), and to inform open decision **OD2** (primary user segment and first workflows) and research topic **R6** (validated personas, workflows, trust expectations and comprehension of predictions/observations/detections/explanations), feeding **R10** (evidence-backed MVP selection evaluation) without selecting an MVP.

**Research goals:**

1. **G1 — A2 validation:** Understand actual/recalled connectivity, field and desktop workflows, offline data needs, freshness/staleness expectations, storage/bandwidth/device constraints and privacy trade-offs; gather evidence that supports, contradicts or leaves unresolved A2.
2. **G2 — A3 validation:** Understand how target users currently judge trustworthiness/provenance of propagation information, use or compare multiple sources, interpret disagreement/uncertainty/missing data, and respond to transparent evidence versus a single opaque score; gather evidence that supports, contradicts or leaves unresolved A3.
3. **G3 — OD2/R6 segmentation and workflows:** Identify which user groups/segments and workflows have strongest needs, pain points, barriers and learning expectations; distinguish segment differences and accessibility/regional/language considerations without declaring a primary segment (OD2 remains Product Owner decision).
4. **G4 — Trust/comprehension and education (R6):** Explore how users interpret predictions, observations, detections, comparisons and explanations, including uncertainty/limitations and category-5 operational reports; identify misconceptions and explanation needs.
5. **G5 — R10/MVP-candidate input (advisory only):** Understand user-perceived value, confusion, accessibility and adoption barriers for the Product Brief §12.2 candidate directions **A–D** at a scenario level; provide evidence inputs for later `PD-DISC-002`/`PD-DISC-003` and Product Owner decision. Do not select or rank an MVP in this task.

**Non-goals:** Proving a market size; statistical prevalence estimation; selecting MVP/OD2; choosing stack/architecture/providers; designing final UI; validating scientific models/capability cells; resolving OD1/OD4/OD5/OD6/OD8/OD9/OD11/OD12/OD13/OD14; replacing Catalog/SEF governance.

## 2. Inputs reviewed and baseline status

- **Product Brief §2:** eight proposed user groups `[Recommendation to validate]` — HF operators/DXers/contesters; VHF/UHF/SHF weak-signal operators; satellite operators; portable/field operators; learners/new operators/SWLs/educators; experimenters/propagation researchers; club/DXpedition/event planners; provider/content contributors — and ten user needs (decide, plan, monitor, detect, understand, compare, trust, operate in field, learn, extend).
- **Product Brief §3:** scenarios S1–S12 (assess direct path, plan ahead, monitor conditions, chase rare event, assess complex path, compare prediction/reality, replay past, understand concept, learn by doing, prepare field operation, evaluate/add provider, share finding).
- **Product Brief §10/§13/§14:** education/accessibility, provenance/reproducibility, privacy/security, local-first/offline direction, evidence/status separation and constraints.
- **Product Brief §12.2–§12.3:** candidate directions MVP-A (HF Skywave Path Workbench), MVP-B (VHF/UHF Terrestrial Path & Terrain Workbench), MVP-C (Moving-Object / Earth-Space Path Workbench), MVP-D (EME Workbench), all `[Open]`; selection criteria include user value, core product semantics, complex-path coverage, provider/licensing feasibility, scientific validation feasibility, technical uncertainty reduction, coherent scope and education content. No MVP is confirmed.
- **Product Brief §15:** **A1** confirmed greenfield baseline; **A2/A3** assumptions to validate; **A4** progressive full-domain catalog direction; **OD2** primary user segment/first workflows open; **OD4/OD5/OD6/OD8/OD9/OD10/OD11/OD12/OD13/OD14** open (only those relevant to interview probes are explored; none resolved here); **R6** user research; **R10** MVP selection evaluation; related R1–R10 remain open.
- **AGENTS.md:** research/evidence requirements; no fabricated data/results; no unapproved product decisions; record methods, limitations, uncertainty and disagreement; no MVP/stack/architecture selection; English documentation; no external contributions/license wording decided.
- **Current evidence status:** no user research data, transcripts, interviews, survey responses, citations, prior findings or external user evidence exist in the repository for this task. Product Brief user groups are explicitly `[Recommendation to validate]`; A2/A3 are unvalidated assumptions; OD2/R6/R10 remain open. This plan treats all baseline user statements as hypotheses to test, not evidence.

## 3. Research questions, hypotheses and evidence criteria

### 3.1 Research questions (RQs)

| RQ ID | Linked input | Research question | What counts as useful evidence (support / contradiction / nuance) | Minimum evidence status to claim validation |
| --- | --- | --- | --- | --- |
| **RQ1 — A2** | A2, §2 portable/field/other groups, §14.2 local-first `[Recommendation]` | In which real operating/planning contexts do target users lack reliable connectivity or need local/offline desktop operation? What offline data/freshness/quality/storage/sync/privacy trade-offs do they face, and what would make offline/local-first valuable or unacceptable? | Specific past/current behavior, examples, constraints and trade-offs; distinctions between portable/field and home/desk users; explicit disconfirming cases (e.g., users who prefer online/cloud-only or do not need offline data); no leading “do you like offline?” evidence alone | Diverse direct behavioral evidence across relevant segments plus negative/nuanced cases; qualitative convergence and documented gaps; Product Owner review; no claim of population prevalence |
| **RQ2 — A3** | A3, §2.2 trust/compare needs, §8 semantic classes | How do target users currently judge trust in propagation predictions/observations/detections? Do they seek provenance, multiple-source comparison, uncertainty/limitations and disagreement, or do they prefer a single simple score/recommendation? Under what conditions? | Accounts of actual tools/workarounds, examples of trust failures/misjudgments, reactions to neutral scenario cards showing opaque score vs transparent provenance/comparison/disagreement; disconfirming evidence where users prefer simplicity/opaque scores | Direct evidence across multiple segments/users; comprehension tests and concrete examples; explicit disconfirming cases; Product Owner review; no overgeneralization |
| **RQ3 — OD2/R6** | OD2, §2 user groups/needs, §3 scenarios | Which user segments and first workflows have the strongest unmet needs, willingness to use a local desktop workbench, and learning/accessibility requirements? How do needs differ by role, band/mode, experience, region, connectivity and accessibility? | Concrete workflow stories, current alternatives/frustrations, frequency/importance in users' own words, segment-specific variation; evidence of neglected/low-priority segments; accessibility/regional barriers | Segment-comparison evidence matrix with gaps and bias log; no selection of primary segment by researchers (Product Owner decides OD2) |
| **RQ4 — R6 trust/education** | R6, §8, §10, S8/S9 | How do users interpret and explain predictions, observations, detections, comparisons, explanations, uncertainty, missing data and category-5 reports? What misconceptions and educational supports emerge? | Think-aloud/task responses using neutral examples, explanation of terms/limitations in users' own words, observed confusion/misconceptions, requests for explanation depth/format | Evidence of comprehension/misconception patterns across participants and segments; documented limits; no invented comprehension scores or statistical claims |
| **RQ5 — R10 candidate inputs** | §12.2 candidates A–D, §12.3 criteria, R10 | At a scenario/need level, which candidate directions (A HF skywave, B VHF/UHF terrain, C moving-object/Earth-space, D EME) resonate with which workflows/segments, what value/confusion/barriers do users perceive, and what user-value evidence is missing? | Reactions to consistent scenario descriptions, questions about workflow fit/trust/learning/offline needs, segment differences, reasons for interest/disinterest, accessibility concerns; no mockup-driven stack/UI bias | User-value input matrix per candidate/segment with limitations; explicit “no MVP selection/recommendation” by researchers; inputs available to `PD-DISC-002`/`PD-DISC-003`/Product Owner |

### 3.2 Working hypotheses and falsifiability

These are hypotheses to test, not findings. “Support” means multiple participants describe behavior/needs consistent with the assumption; “contradict” means credible behavioral/priority evidence against it or preference for the opposite; “mixed/insufficient” means ambiguous/inadequate evidence. Product Owner decides whether A2/A3 are validated, revised or remain open.

| ID | Working hypothesis (from Product Brief) | Probes / observables | What would support | What would contradict or qualify | Current status |
| --- | --- | --- | --- | --- | --- |
| **H-A2** | Target users value local-first/offline-capable desktop operation in their real workflows | Past connectivity failures/field work; current offline workflows; data freshness/staleness handling; device/storage constraints; trade-offs vs online services; scenario response to field/offline tasks | Users describe concrete field/low-connectivity contexts where offline access matters and trade-offs they accept; offline/freshness indicators requested/valued; repeated behavior across segments | Users work only where connectivity is reliable; offline is low priority; users distrust/avoid stale offline data or prefer always-fresh online service; privacy/storage/update burden outweighs value | **Unvalidated assumption** — no evidence collected |
| **H-A3** | Users want provenance and comparison rather than a single opaque propagation score | How users judge predictions/observations; current multi-source checks; trust failures; reaction to neutral side-by-side “opaque score vs provenance/comparison/uncertainty” scenario; desired explanation depth | Users ask for source/time/version/uncertainty and compare sources; reject unexplained single scores for consequential decisions; examples of trust/verification behavior | Users prefer a simple single score/recommendation; provenance/comparison adds confusion or is ignored in practice; trust comes from brand/social proof instead of provenance; only a niche wants detail | **Unvalidated assumption** — no evidence collected |
| **H-OD2/R6** | Multiple user groups/workflows exist with differing trust/education/accessibility needs; no primary segment confirmed | Segment/workflow mapping; current tools/pain points; accessibility/regional/experience differences; explanation comprehension | Distinct, well-evidenced workflows/needs and barriers; differences across segments; some segments with stronger evidence than others | Segments are not meaningfully distinct for the product; needs are uniform; evidence shows other groups outside proposed list or barriers dominate | **Open** — no evidence collected |
| **H-R10** | Candidate MVP directions A–D differ in user value/readiness depending on segment/workflow | Neutral scenario descriptions; value/confusion/barrier probes; comparison across candidates; missing-evidence questions | Concrete user-value/need evidence differentiating candidates and workflows, with limitations/gaps | Candidates equally/indistinctly valued or not understandable without concrete product interaction; no candidate clearly better on user value | **Open** — no user evidence; no selection |

### 3.3 Evidence-quality rules

- Separate **observed/reported evidence** (what participants actually said/did, with consent and anonymized context), **researcher interpretation** (themes/patterns) and **hypotheses/recommendations** (open questions/proposed next steps). Never present hypothesis as finding or participant quote as representative of all users.
- Do not fabricate participants, quotes, counts, percentages, statistical tests, citations, market sizes, confidence intervals or “validation” claims. Do not cite external sources unless actually retrieved and recorded with source/date/version; this plan performs no external retrieval.
- Report negative/disconfirming cases and missing segments as prominently as supporting cases. Qualitative evidence cannot establish population proportions; use hedged qualitative language (“several participants in segment X described…”, not “most users…” unless a defensible count exists with denominator).
- Comprehension exercises, if run, are formative qualitative probes—not psychometric validation; do not assign numerical comprehension scores unless a defensible instrument is approved and documented; no universal score of user trust.
- Evidence from participants is not scientific validation of propagation models (`EVIDENCE-*`/SEF unaffected); users’ beliefs about propagation are not scientific evidence. No MVP/OD2 decision is made by the research activity.
- If evidence is insufficient or recruitment cannot occur, the findings report must state `insufficient evidence / assumptions remain unvalidated` — never fill with assumptions or fabricated data.

## 4. Participant and segment approach

### 4.1 Target segments

The sample targets the Product Brief §2.1 proposed groups `[Recommendation to validate]` without treating them as confirmed personas:

| Segment code | Proposed group (validate/refine) | Why included | Target voices in discovery wave (proposal) |
| --- | --- | --- | --- |
| **SEG-A** | HF operators, DXers, contesters | Core HF skywave workflows, trust in predictions/observations, contest/DX planning | 3–5 |
| **SEG-B** | VHF/UHF/SHF weak-signal operators | Event windows, geometry, mechanism attribution, freshness/observations | 3–5 |
| **SEG-C** | Portable/field operators (POTA/SOTA/EMCOMM/QRP) | Strong A2/offline/field relevance, connectivity constraints | 3–5 |
| **SEG-D** | Satellite operators | Moving-path geometry, pass windows, multi-segment links | 2–4 (if accessible) |
| **SEG-E** | Learners, new operators, SWLs, educators | Learning, explanation/trust/comprehension, accessibility | 3–5 |
| **SEG-F** | Experimenters and propagation researchers | Comparison, provenance, reproducibility, raw observations | 2–4 |
| **SEG-G** | Club, DXpedition and event planners | Multi-location/team planning, reports, field preparation | 2–3 (if accessible) |
| **SEG-H** | Provider/content contributors | Extension/contract needs (secondary; not primary product user research) | Optional 1–2 |

**Proposed discovery wave:** initial target **12–18 participants** (minimum 12 if feasible; adjust only with rationale recorded) across at least SEG-A, SEG-B, SEG-C, SEG-E and at least two of SEG-D/F/G; aim for variation in experience, region, primary bands/modes, accessibility needs and connectivity contexts. This is a purposeful/maximum-variation qualitative sample, not a representative probabilistic sample; no population prevalence estimates will be claimed. Optional follow-up wave (6–10 participants or targeted gaps) if saturation/gaps warrant. Do not trade quality/consent for speed; do not count pilot sessions in main sample unless protocol unchanged and consent covers use.

### 4.2 Inclusion/exclusion and accessibility

- **Inclusion:** adults (18+) with relevant amateur-radio/SWL/education/planning experience or use context; able to give informed consent; willing/able to participate in a 45–60 min interview (remote or in-person) in available language/format; no minimum license class/band count required; non-licensed SWL/learner/educator experiences are valuable.
- **Exclusion:** individuals unable to provide consent; anyone where participation creates confidentiality/conflict risk without management; no exclusion based on gender, ethnicity, disability, region or license class. Minors not included in this plan (would require separate guardian/ethics process).
- **Accessibility:** offer remote options with captions/transcripts, flexible timing/time zones, screen-reader-compatible materials, plain-language summaries, optional written/async responses, language support where feasible; record accommodation needs/limits; do not require video; no cost to participants; compensation/reimbursement policy requires Product Owner decision/budget (not assumed in this plan).
- **Region/language:** recruit across regions/time zones, including non-English speakers where feasible; document language coverage/gaps; do not treat one region/club as globally representative.

### 4.3 Recruitment, screening and bias controls

**Channels (proposed; no outreach executed):** amateur-radio clubs and repeater nets; recognized specialty communities/forums/email lists for HF/VHF/UHF/SHF/portable/satellite/EME/research/education; conferences/events; accessible/community groups; opt-in snowball referrals; avoid recruiting only from the researcher’s immediate club/network. Do not scrape private data or contact people without consent/terms compliance. Follow channel rules and privacy rules.

**Screener (short, before invitation; store minimally):**

1. Age 18+ confirmation and willingness/ability to consent.
2. Primary role/segment(s) (multi-select; include “other/outside listed groups” open field to catch unlisted needs).
3. Years of experience and approximate activity frequency; bands/modes normally used (optional, no callsign required at screening).
4. Typical operating/planning context: home/desk, field/portable, club/event, mobile, online vs offline; connectivity reliability during relevant activities.
5. Current tools/sources used for propagation planning/monitoring/learning (generic categories + optional names; no provider endorsement).
6. Accessibility/format/language/time-zone accommodation needs (optional).
7. Willingness to be contacted, recording/notes consent preference, follow-up availability.
8. Self-reported familiarity with predictions/observations/uncertainty/comparison/education (for facilitating language; not a prerequisite or scoring gate).
9. Conflict/relationship with Propagation Desk/study organizer (optional; helps bias awareness).
10. Open field: anything important about your radio/propagation work we did not ask.

**Selection/bias log:** record recruitment source counts, refusals/non-responses (aggregate), segment/region/language/accessibility coverage, who was hard to reach, and any incentives. Track deviations from target; do not silently replace missing voices. Balance compensating for dominant voices with targeted recruitment of underrepresented/field/learner/accessibility participants. Accept that self-selection/selection bias remains a limitation; do not claim representativeness.

## 5. Research methods and session protocol

### 5.1 Methods (proposed primary + optional)

1. **Semi-structured interviews (primary, 45–60 minutes):** remote video/audio or phone/in-person, using the §5.4 guide; conduct in accessible language; capture notes/transcript with consent. Ask about actual past/current behavior and artifacts (redacted) first; concept/scenario reactions later.
2. **Task/scenario probes (embedded):** discuss real examples using neutral scenario cards/descriptions (no final UI/stack); compare opaque single-score vs transparent provenance/comparison/uncertainty examples; note comprehension and reactions. No leading “wouldn’t you want provenance?” questions; ask what users would actually do and why.
3. **Optional artifact walk-through:** participant shows/describes a redacted tool/report/workflow they use (no credentials/callsigns/secrets; no forced screen share; stop whenever desired).
4. **Optional diary/follow-up (secondary):** short async note or follow-up interview after a real planning/field session if participant consents; not required for minimum wave; compensates for recall limits. Record method/context.
5. **Optional pilot (2–3 sessions):** test guide timing/clarity/accessibility; pilot data used only with consent and documented protocol changes; pilot sessions not silently merged if protocol materially changes.

### 5.2 Session structure (typical 60 min)

| Phase | Minutes | Content |
| --- | --- | --- |
| **0. Consent/setup** | 5 | Confirm consent, recording/notes choice, confidentiality, right to withdraw, accessibility; explain research purpose and no sales/test |
| **1. Context/background** | 10 | Role/segment, experience, bands/modes, typical planning/operating/learning contexts, connectivity/field situations |
| **2. Current workflow and pain points** | 15 | Walk through a recent real planning/monitoring/field/learning task; tools/sources, workarounds, trust/verification, comparison, offline/freshness/staleness, failures, privacy/accessibility |
| **3. Neutral scenario/provocation probes** | 15 | A2/A3 probes using neutral examples: offline/freshness trade-offs; opaque score vs provenance/comparison/uncertainty/missing data; prediction/observation/detection/explanation distinctions; candidate directions A–D scenario cards |
| **4. Candidate/MVP-candidate reactions** | 10 | Discuss perceived value/confusion/barriers for candidate scenarios A–D; segment/workflow fit, learning/accessibility; no “pick a winner” pressure; capture reasons/evidence gaps |
| **5. Wrap-up** | 5 | Most important unmet need; missing questions; misconception check; follow-up/recruitment consent; thank/compensation if approved; data handling reminder |

### 5.3 Interviewer conduct rules

- Open, neutral, non-leading questions; ask “what did you do / what happened” before opinions; avoid pitching the product or explaining expected answers.
- Probing: “Can you give a recent example?”, “What did you do next?”, “What made that hard/easy?”, “How did you decide?”, “What would have made the information trustworthy/untrustworthy?”, “What did you expect would happen?” Ask both value and downside/cost.
- Do not ask participants to validate scientific claims or provide model/provider endorsements; do not collect unnecessary personal/callsign/location data; do not record secrets/credentials.
- If participant asks what product will do, state product decisions are not made and research is exploring needs; do not promise features/roadmap/MVP.
- Manage distress/withdrawal: stop if uncomfortable; no penalty; delete data on request per consent. Do not include vulnerable/minor participants in this plan.
- Record interviewer identity/date/mode/language/duration/segment; note interruptions/technical issues and protocol deviations.

### 5.4 Draft interview guide (to be piloted/adapted; no findings implied)

**Opening/consent:** “Thank you. We’re exploring how radio operators and learners plan, monitor, learn about and trust propagation information. This is research, not a product demo or test; there are no right answers and you can skip questions/stop anytime. We’ll take notes/record only with your permission; quotes will be anonymized. We’re not evaluating your knowledge or station.”

**Section A — Background/current work:**
1. Tell me a little about your radio/learning work: bands/modes you use or follow, typical locations (home/field/club/remote), and how long you’ve been doing it.
2. Walk me through the last time you planned a contact/activity or checked propagation conditions—what did you want to know, what did you do, and where did you look?
3. How do you usually learn about or decide what propagation might be happening? What tools/sources/reports do you use? What works well; what is frustrating?

**Section B — Connectivity/offline/local-first (A2):**
4. Where do you do this work—home desk, field/portable, club/event, mobile? What is connectivity like in those situations?
5. Tell me about a recent time connectivity was unreliable/absent or you worked away from home. What did you need, how did you handle it, and what failed or was difficult? (If none: what do you expect in the field/remote situations you work in?)
6. When using information away from connectivity, what freshness/age of data is acceptable/not acceptable? How do you know if data is old? What would you do if you couldn't tell? What about storage/bandwidth/device limits?
7. What data or functions would you want available offline, and what would you *not* want stored offline/on a local desktop (privacy/storage/security/terms)? What trade-offs matter?
8. What would make a local-first/offline desktop tool valuable to you? What would make it unusable or not worth it? (Probe actual past behavior rather than agreement.)

**Section C — Provenance, comparison and trust (A3):**
9. When you see a propagation prediction or condition report, how do you decide whether to trust it or how to use it? Tell me about a time it was right and a time it misled you.
10. Do you check more than one source? If yes, why/how; if no, why not? What do you do when sources disagree? What information do you need to judge disagreement?
11. What do you want to know about where a value came from (source, time, version, method, limitations/uncertainty)? Show what you currently look at (if any). What happens when uncertainty/missing data/limitations are absent?
12. *(Show neutral scenario A: unexplained single “best band/score” result; Scenario B: result showing source/time/version, uncertainty/limitations, competing prediction/observation and why they differ.)* What would you do with A versus B? What is helpful/overwhelming/confusing? Why? Which parts would you actually use?
13. When you see operational reports/spots or observations, how do you interpret them? Are there times they differ from predictions or are sparse/biased? What would you want to know? (Do not turn into a quiz; record comprehension/misconceptions.)
14. How should predictions, observations, detections and explanations be shown so you can tell them apart? What would make you trust/not trust a result? What does “not enough evidence” mean to you?

**Section D — Scenarios/candidate directions (R10/R6/R4 context, no selection):**
15. Read/listen to these four short scenario descriptions (A: fixed HF skywave path planning with models/observations/comparison/education; B: VHF/UHF terrestrial terrain/LOS/diffraction and environmental context; C: satellite/aircraft moving path with segments/time windows; D: Moon/EME path with lunar geometry/link context/education). For your own work: what is interesting/useful, confusing, or missing in each? Which workflow would you actually use, when, and why? What would stop you?
16. Are there workflows or user groups we did not mention that need propagation information? Who is missing?
17. How do you prefer to learn/understand propagation information (plain language, diagrams, tables, references, guided experiments, depth on demand)? What accessibility features/alternatives matter? What explanations are misleading/untrustworthy?
18. What would make you choose one tool over another? What is the most important problem you want solved? Anything we should have asked?

**Closing:** Summarize one or two key points back for correction (“Did I understand that correctly?”); ask permission for follow-up/questions; remind data handling/withdrawal; thank participant; provide compensation/contact process if approved.

## 6. Data capture, privacy and consent

- **Informed consent (required before data capture):** purpose, voluntary participation, procedures/duration, recording/notes options (separately for audio/video/screen/notes), data storage/anonymization/quote use, retention/deletion, withdrawal, contact, complaint/accessibility; participant may decline recording and still participate with notes. Consent record stored separately from raw data; do not fabricate consent. Use plain language/accessible format; verbal consent documented if appropriate; comply with applicable privacy/data-protection requirements (legal review/privacy requirements noted as product external constraint; no jurisdiction-specific legal claim made).
- **Minimization:** avoid collecting callsigns, exact addresses, coordinates or other direct identifiers unless participant volunteers and it is necessary; use participant codes (`P-01`, segment code, context); redact callsigns/locations in transcripts/quotes; do not collect credentials, API keys, sensitive station details or affect radio operation during sessions. Store raw recordings/transcripts outside public repository in access-controlled location with defined retention/delete date; repository outputs only anonymized synthesis/aggregate context. No raw personal data in `docs/drafts/`.
- **Data handling:** separate consent/contact sheet from research data; restrict access to research team; record processing/analysis steps; delete recordings/transcripts when permitted/required or per consent; if data cannot be safely stored, use notes-only/anonymized summary and document limitation. Do not use real participant data in examples/training/products without separate consent.
- **Ethics/bias:** recruitment not exploitative; no pressure/misleading incentives; respect channel rules; no vulnerable/minors; accessible participation; no participant compensation promise without Product Owner approval. Researcher positionality/bias declared; note conflicts/assumptions and how mitigated.

## 7. Analysis and synthesis plan

1. **Transcript/notes preparation:** anonymize, clean, timestamp/label with participant code/segment/context/method; verify accuracy if transcribed; track missing/ambiguous data; no fabricated reconstruction of missing recordings.
2. **Coding:** deductive code frame from RQ1–RQ5/A2/A3/OD2/R6/R10 plus inductive codes for emergent themes; codebook with definitions/examples; tag evidence type (behavior/report/opinion/artifact/direct observation), segment/context, and disconfirming/negative cases; record coding decisions; optionally second coder/peer check if available (document if single coder limitation).
3. **Thematic synthesis:** compare within/between segments and contexts (field vs home, HF vs VHF/UHF/SHF, newcomer vs expert, accessibility/region/language); look for convergence, divergence, contradictions and exceptions; avoid flattening all users into one; no “most users” unless defensible denominator; no numeric prevalence/confidence intervals.
4. **Assumption assessment (A2/A3):** evidence ledger per RQ/hypothesis with anonymized supporting and contradicting citations/notes, strengths/limitations, segment coverage; classify qualitatively as `supported (within sample/scope)`, `partially supported`, `mixed/contradicted`, `insufficient evidence/remains unvalidated` with rationale; no absolute “validated for all users.” Product Owner decides A2/A3 status.
5. **MVP candidate input (R10/OD2):** synthesize perceived value/confusion/barriers per candidate/segment into a user-evidence matrix (not selection/ranking); note gaps/questions for `PD-DISC-002`/`PD-DISC-003`; do not imply provider/licensing/scientific feasibility; no recommendation of MVP unless Product Owner separately asks? Even then task says advisory only; keep clearly advisory/gap list.
6. **Traceability/audit:** maintain matrix linking RQ/hypothesis → evidence/quote/participant code → theme/finding → limitations → implication/next question; attach anonymized evidence excerpts only when consent allows; preserve raw/analysis version dates; record protocol deviations (guide changes/pilot changes/sample differences).
7. **Findings report structure (future updated version):** executive summary with evidence strength/limits; sample/method/recruitment/bias table; per-RQ findings with evidence vs interpretation vs hypothesis; disconfirming cases/missing segments; A2/A3 assessment; OD2/R6 implications; candidate input for R10; open gaps; next research; consent/privacy statement; limitations. If actual findings are absent, report “no evidence/insufficient; hypotheses unvalidated” as in companion evidence-limited report.

## 8. Roles, timeline and gates

| Stage | Action | Owner | Gate/output |
| --- | --- | --- | --- |
| **G0 — Plan/approval** | Review/approve plan/protocol, scope, target segments, interview guide, consent/privacy approach, recruitment channels, compensation/budget, language/accessibility and conflict rules | Product Owner (approval) + research lead | Product Owner approval of plan/protocol; explicit authorization to execute participant research; no participants contacted before approval |
| **G1 — Recruitment/preparation** | Set up consent/secure storage, recruit/screen per criteria, schedule, pilot 2–3 sessions if approved and revise guide with change log | Research lead | Screener/recruitment log, consent records (separate), pilot notes/deviations; no data fabrication |
| **G2 — Interview wave** | Conduct sessions per protocol; capture/notes/transcripts securely; track coverage/refusals/gaps | Research lead/facilitator | 12–18 target sessions or documented shortfall; anonymized evidence base |
| **G3 — Analysis** | Transcribe/anonymize/code/synthesize; evidence ledger per RQ/hypotheses; peer/QA review if available | Research lead + QA reviewer | Draft findings with evidence/limitations; no fabricated/overstated claims |
| **G4 — Findings review/decision** | Publish findings report (separate from Product Brief); Product Owner reviews, decides A2/A3/OD2 implications and next steps; no automatic product change | Product Owner + research lead | Findings report reviewed; Product Owner decision recorded; Product Brief edits only via separately authorized governance |
| **G5 — Handoff** | Provide user-evidence inputs to `PD-DISC-002`/`PD-DISC-003`/Product Owner; update backlog/README; close/continue task | Research lead + Product Owner | Traceable handoff; open decisions remain; no MVP/stack/architecture chosen by research |

**Estimated effort (planning only, not commitment):** preparation/pilot ~1–2 weeks; 12–18 interviews ~3–6 weeks depending recruitment; analysis/report ~1–2 weeks; flexible. No dates/deadlines fabricated; Product Owner sets schedule/authorization.

## 9. Bias, limitations and mitigation

- **Non-probability self-selected sample:** cannot generalize to all operators; club/network recruitment may overrepresent active/connected users. Mitigate with varied channels/segments, include quiet/portable/newcomer/accessibility voices, document recruitment gaps/refusals; report scope/sample only.
- **Social desirability/leading probes:** users may agree that provenance/offline is good when asked abstractly. Mitigate behavior-first questions, neutral scenario comparison, explicit downsides/trade-offs, avoid pitching, record disconfirming cases; present hypotheses as uncertain.
- **Recall/context gap:** interviews rely on memory; optional artifact/diary/follow-up mitigate; note absence of field observation as limitation.
- **Interviewer/researcher bias:** expectations/interpretation may bias coding/theme selection. Mitigate pilot/guide neutrality, codebook, negative-case search, peer/QA check if feasible, positionality note; record single-coder limitation if applicable.
- **Language/region/accessibility gaps:** plan may not cover all languages/regions/disabilities; document actual coverage; accessibility accommodations may alter method; do not claim global validity.
- **Segment/label instability:** Product Brief user groups are proposed; participants may fit multiple/none; allow open fields/reclassification and report overlap/new segments; do not force participants into categories.
- **Zero-evidence risk:** if recruitment fails, report `no evidence/insufficient`; do not substitute assumptions, personal experience, literature without citations or invented participants; A2/A3 remain unvalidated.
- **Privacy/ethics risks:** minimize identifiers/consent/secure storage; report only anonymized evidence; no raw participant data in repository; no claims requiring legal review beyond documented plan.
- **Downstream misuse risk:** findings are qualitative user evidence only; cannot validate propagation science, capability cells, provider support or MVP feasibility/architecture; Product Owner and later discovery tasks interpret with all other evidence.

## 10. Traceability matrix (requirements → protocol → findings report)

| Requirement/Source | Requirement | Plan/protocol section | Findings report section/status |
| --- | --- | --- | --- |
| Backlog scope | Research plan, participant/segment approach, interview/protocol design | §3–§5, §8 | Plan referenced; no execution yet |
| Backlog scope | Evidence synthesis and implications for MVP criteria | §7, §10 | §2–§5 evidence-limited: no data/no findings; R10 inputs pending |
| Backlog scope | Truthful limitations/bias recording | §4.3, §9 | §3–§4 limitations recorded |
| Acceptance criteria | Research questions/assumptions explicit | §1, §3.1–§3.2 | §2 maps A2/A3/OD2/R6/R10; all unvalidated |
| Acceptance criteria | Methodology/recruitment/limitations documented | §4–§7, §9 | Plan referenced; limitations §3–§4 |
| Acceptance criteria | Findings distinguish evidence from hypotheses | §3.3, §7 | §1–§5 explicitly no evidence; hypotheses/assumptions not presented as findings |
| Acceptance criteria | No unapproved product decision | §1/§2/§7/§8 G4 | No MVP/OD2/A2/A3/product decision recorded |
| Product Brief A2 | Validate local-first/offline assumption | RQ1/H-A2, §5.4 B, §9 | No evidence; A2 remains unvalidated/unknown |
| Product Brief A3 | Validate provenance/comparison vs opaque score assumption | RQ2/H-A3, §5.4 C, §9 | No evidence; A3 remains unvalidated/unknown |
| Product Brief OD2/R6/R10 | Primary segment/workflows, personas/comprehension, MVP evaluation input | RQ3–RQ5, §4–§5, §7 | No evidence; OD2/R6/R10 remain open; no MVP selection |
| AGENTS research requirements | No fabricated data/results/citations; truthful limitations; no MVP/stack/architecture | §3.3, §6–§9 | §3–§4 confirm 0 participants/no data/no citations; QA checks documented |
| Verification/QA | Traceability to A2/A3/OD2/R6/R10; no fabricated results/citations; documentation QA | §10 | §5 QA/traceability table in findings report |

## 11. Review status and next decisions

- **Status:** Plan/protocol and evidence-limited findings report submitted in `REVIEW` 2026-12-29; not `ACCEPTED`; actual research not executed.
- **Next Product Owner decisions:** approve/revise plan/protocol (including segment targets, recruitment channels, consent/privacy handling, language/accessibility, compensation/budget, timeline), authorize actual execution/recruitment, and review evidence-limited findings report acknowledging A2/A3/OD2/R6/R10 remain open/unvalidated. Until then, no participant outreach, no data collection and no product/MVP/stack decision occurs.
- **After actual execution:** update findings report with anonymized real evidence and limitations; record Product Owner decisions separately; feed `PD-DISC-002`/`PD-DISC-003`; never modify historical raw data/consent records or Product Brief silently.

*End of PD-DISC-001 research plan/protocol (2026-12-29, `REVIEW`; not accepted). No participants contacted; no data collected or fabricated; A2/A3/OD2/R6/R10 remain unvalidated/open; no product/MVP/stack decision made.*
