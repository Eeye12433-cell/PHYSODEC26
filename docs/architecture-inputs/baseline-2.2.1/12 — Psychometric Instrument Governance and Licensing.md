# PsychoContext V8 — Psychometric Instrument Governance and Licensing

**Version:** 2.2-proposed | **Package baseline:** 2.2.1 | **Last aligned:** 9 December 2026 | **Status:** Proposed governance policy; no named scale is approved by this baseline

## 1. Purpose

Govern instruments throughout measurement evolution. Screening is not diagnosis; measurement is not formulation; formulation does not modify a validated score; treatment remains clinician-led. No arbitrary composites; DASS-21 subscales remain separate. Public availability does not grant rights to reproduce, translate, digitize, score or administer.

## 2. Instrument admission dossier

For exact form/version record: original source and purpose; construct; intended population/setting/exclusions; form language and translation/adaptation path; Arabic and Egypt-specific evidence (if any) with sample/year/method/limits; reliability/validity evidence appropriate to use; norms/cutoffs and provenance; administration/timeframe; scoring/subscales/missing rules; original author/publisher/rightsholder; reproduction, translation, digital administration, storage and scoring permissions; training/qualification; item confidentiality; clinical limitations; reviewer; approval status; effective/review dates.

## 3. Distinguish evidence and permission

Status dimensions are separate: international evidence, Arabic validation, Egyptian validation, translation-only, evidence unknown; item rights; digital administration rights; scoring rights; user qualification; target use. One approval cannot imply another. Do not infer Egyptian norms from Arabic translation or another country's sample. Do not reproduce restricted item text without appropriate permission.

## 4. Review and release workflow

Candidate → source check → scientific/psychometric appraisal → language/population review → rights/legal clearance → clinical suitability and safety review → scoring implementation/test vectors → privacy/security review → approval for bounded use → monitoring. Unknown critical data blocks activation. Screening/research/clinician-administered/restricted instruments are tagged distinctly. Any altered items or scoring create a new form needing separate review.

## 5. Scoring and interpretation controls

Implement deterministic server-side scoring with immutable specification/version and authoritative test vectors. Verify reverse coding, subscales, boundaries, missing values, timeframe and output labels. Preserve raw scores. Context is separately displayed. Do not combine unlike scores, create a universal score, infer diagnosis from cutoff, or modify scoring based on CBDNA. Display language/form/population basis and limitations.

## 6. Ongoing monitoring

Track permission expiry/terms, source updates, scoring issues, user/clinician complaints, population drift, subgroup performance and safety events. Suspend when rights uncertain, scoring defective, evidence withdrawn, use exceeds approved purpose or harm risk emerges. Preserve version history and identify impacted records.

## 7. Candidate status

PHQ-9, BDI-II, DASS-21, GDS-15, GAD-7, ISI, PSS-10, C-SSRS, PCL-5, WHO-5 and other measures mentioned in prior materials are candidates only. MIL-PREP must not be represented as official or predictive; the applicant program may use only measures cleared for its developmental purpose. Islamic psychology measures also require construct, validity and licensing review. This policy itself does not validate or license any tool.

## 8. Approvals and traceability

Psychometric reviewer, clinical owner, rights/legal reviewer, privacy/security and implementation test owner sign the instrument record as applicable. Link the core instrument-admission evidence to RTM-04 and the applicable decisions ADR-002 (instrument set) and ADR-003 (contextual interpretation); use ADR-010 and RTM-51 where privacy/retention is the subject. The additional psychometric/adaptive requirements RTM-39–50 and instrument-evidence retrieval/privacy requirements RTM-51–52 are **proposed and pending ratification**, not approved release requirements. Legal references and license terms must be verified against original documentation before use; this document makes no unverified legal claim.

## Proposed additions — lifecycle, development and psychometric interpretation (pending approval)

Use lifecycle states `Discovered`, `Under Review`, `Evidence Reviewed`, `Rights Verified`, `Language Validated`, `Approved`, `Suspended`, `Retired`; define allowed transitions, reviewers, evidence and date. Approval is bound to exact instrument version, language, population, context and intended purpose. Maintain distinct version records for original, published translation, cultural adaptation, psychometrically evaluated form and digital PsychoContext form. Record change reason, author, reviewer, approval, impact and rollback for every change to items, administration, scoring or interpretation.

For a new measure, require: documented unmet need; operational construct definition; literature and existing-measure review; rights review; content development/review; cognitive, linguistic and cultural testing; pilot; appropriate reliability and validity studies; target-population suitability; interpretation boundaries; independent review/approval; and ongoing monitoring/revalidation. Cronbach’s alpha alone is not sufficient evidence of validity or overall measure quality; select evidence methods appropriate to the construct and use. No new form is approved merely by completing this checklist; expert review and fit-for-purpose evidence are required.

## Baseline 2.2 state-transition and runtime contract (proposed)

| Transition | Required authority/evidence | System effect |
|---|---|---|
| Discovered → Under Review | Curator; source identity and intended-use candidate | Internal discovery only; not orderable |
| Under Review → Evidence Reviewed | Psychometric reviewer; complete dossier and limitations | Still not orderable |
| Evidence Reviewed → Rights Verified | Rights reviewer; exact reproduction/digital/scoring permissions | Unknown right blocks item display, administration and scoring |
| Rights Verified → Language Validated | Language/cultural/psychometric review of exact form | Scope limited to reviewed version/language/population |
| Language Validated → Approved | Required psychometric, clinical, rights and privacy/security sign-offs; tests and exact scope | Server-issued approval; exact scope alone can be ordered |
| Approved → Suspended | Authorized reviewer or incident response; reason/effective time | Blocks new orders/scoring; preserves historical results and audit |
| Approved/Suspended → Retired | Governance authority; impact/retention/successor plan | Blocks future use; preserves history |

No direct `Discovered → Approved`, UI-only approval or wildcard scope. State events append actor/role/time/evidence/rationale/scope/prior/new state and supersession link. Any item, translation, digital form, administration, scoring, cutoff or interpretation change creates a new immutable version. Suspension blocks prospective use but does not rewrite past results. Negative tests cover unauthorized transitions, stale scope, expiry and concurrent state changes (RTM-39–41).
