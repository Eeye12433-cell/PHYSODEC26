# PsychoContext V8 — Proposed Updates to Original Seven Documents and Evidence Limits

**Version:** 2.2-proposed | **Package baseline:** 2.2.1 | **Last aligned:** 9 December 2026| **Purpose:** Change map for the versioned 20-document baseline; earlier source documents and merged artifact remain preserved

## 1. Why a proposed update package is needed

The seven baseline files were written before the owner clarifications in the supplied prompt. Some recommendations—especially treating CBDNA only as future research, narrowing service scope by deferring whole domains, leaving the military program generic, and treating “RAG 5” as wholly undefined—need updating. This report tells an editor what to revise in future versioned copies; it does not overwrite baseline files or convert additional recommendations into owner approval.

## 2. Section-level proposed updates

| Original file/section | Existing statement or omission | Problem after owner clarification | Proposed addition/replacement | Source/status | Related docs |
|---|---|---|---|---|---|
| Master Architecture, vision/scope | Broad platform; earlier synthetic prototype might imply domain deferral | Owner decision 7 says preserve full vision using maturity levels | Add four maturity levels; state domain sequencing is not deletion; add CBDNA independent core engine and precise free applicant program | Owner-approved decisions 1,7,8 | Revised 01,08,13,15 |
| Knowledge Architecture, taxonomy | Hierarchy may suggest one branch | Owner decision 2 approves multi-axial many-to-many | Add relation semantics and explicit non-equivalence/non-aggregation rule | Owner-approved decision 2 | Revised 02,10,16 |
| Knowledge Architecture, CBDNA | Research/design-only language may understate engine role | Owner decision 1 adopts independent core engine | Distinguish engine status from model/feature validation maturity; incorporate 08/16 | Owner-approved decision 1 | 08,16 |
| Knowledge Architecture, “RAG 5” | Phrase undefined | Owner clarifies intended future-generation practices but rejects formal-standard status | Rename working architecture Advanced Adaptive RAG; evaluate methods and nonfunctional criteria | Owner-approved decision 6 | 17, revised 02/03 |
| Technical Blueprint, architecture boundaries | Technical framework mentioned but engine/module division incomplete | CBDNA and three evolution tracks require explicit technical boundaries | Add CBDNA domain service, independent memory/research stores, API and failure isolation; enforce clinician authority | Owner decisions 1,3–5 | Revised 03,08,09,11,16 |
| Conversation Audit, military scope | Earlier MIL-PREP/generic civilian readiness description | Owner clarifies actual service and corrects prior interpretation | Add corrected chronology, free service, target population, purpose and exclusions; retain old terms as history | Owner-approved decision 8 | Revised 04,13 |
| Conversation Audit, CBDNA | Concept recorded as proposal | Now owner-approved engine concept; science still pending | Reclassify concept architecture as owner-approved; distinguish model evidence/implementation status | Owner-approved decision 1 | Revised 04,08,16 |
| Enhancement Roadmap | Narrow MVP sequencing could appear to postpone major domains indefinitely | Owner decision 7: maturity, not importance/deletion | Rebuild backlog around all domains mapped to L1–L4; maintain gates per capability | Owner-approved decision 7 | Revised 05,15 |
| Decision Register | Previous owner decisions unresolved/proposed | Eight decisions now explicitly provided as authoritative | Mark decisions 1–8 OWNER APPROVED with source prompt/date; keep remaining provider/legal/first-live-slice decisions open | Supplied prompt §§4.1–4.8 | Revised 06 |
| Requirement Traceability Matrix | Older rows may not capture engine/maturity/program boundaries fully | Need system-wide technical acceptance and tests | Preserve stable legacy IDs via crosswalk; add multi-axial, maturity, applicant program, clinician authority, memory pipeline, RAG and CBDNA safety requirements | Supplied prompt + current conversation | Revised 07 |

## 3. Required change in military service terminology

Replace any statement that implies “MIL-PREP” is the owner’s actual service, an official test, physical preparation or military rehabilitation. Preserve MIL-PREP as a historical label only if the audit needs it. The actual intended service is the free civilian **Military Applicant Psychological Readiness Program** for Egyptian applicants, with boundaries in 13. Do not promise admissions benefit or coach test deception.

## 4. Required source classifications

- Decisions 1–8: OWNER-APPROVED DECISION **as stated in the attached owner prompt**.
- Model-family choices, exact CBDNA constructs, selected RAG techniques and first live release: PROPOSED or OPEN pending evidence/choice.
- Historical “Built” statements and prior defect findings: HISTORICAL/LOVABLE CLAIM or UNVERIFIED IMPLEMENTATION until re-tested.
- Instrument validity, rights and local norms: SCIENTIFIC VALIDATION REQUIRED / LEGAL REVIEW REQUIRED until instrument dossier exists.

## 5. Evidence limitations

Available source set lacks a full verbatim conversation export, deployment/runtime/test results, clinical operations, provider contracts, instrument licenses and local validation studies. The application repository and last observed commit have now been located and a limited read-only source inventory is recorded in 04/19; this does not constitute implementation verification. These limitations prevent exhaustive historical traceability, scientific validation and legal conclusions. Do not imply they disappear because documents have been reconciled.

## 6. Original-file preservation and migration

Keep original files immutable. Create versioned proposed copies (e.g., `v2-proposed`) only after owner review. Compare each copy against original and record changes, author/date, source decision, impact, approval and rollback. Update RTM/decision IDs with a crosswalk; do not silently renumber existing IDs.

## Addendum — November 11 psychometric enhancement proposal

Source `pasted_content_5.txt` explicitly identifies the material as a proposal pending owner approval and notes that its text ends during section 12. Integrate the specific recommendations only as proposed changes, never as owner-approved decisions. Main changes: instrument state/version/scope governance (02/12); explainable human-controlled recommendations (03); evidence-informed cross-measure formulation distinct from unsupported score aggregation or causality (01/08); new-measure development gates and source/decision provenance (09/11); new acceptance criteria (07); authorized exact-version evidence retrieval (17). Limited related changes are documented in 13–16. The source gives no additional detailed change specification for later documents; no unsupported content has been attributed to it. Preserve original files, prior IDs and decision statuses.

## Baseline 2.2 change map (final audit integration)

| Finding from final audit | 2.2 disposition | Files |
|---|---|---|
| Package still described as 2.1 and had no distinct status map | Index now identifies 2.2-proposed, owner/specialist review required, no implementation authorization | 00 |
| Engine ownership and cross-engine write authority implicit | Named owns/reads/writes/prohibitions and safe flow added | 01,02,03,08,11,16 |
| RTM-02 linked to wrong decision; ADR-015 used for CBDNA/safety; ADR-017 nonexistent | Corrected with OD-005/OD-001/ADR-008; Fitrah and signature semantics kept subject-specific | 06,07,10,11,14 |
| RTM-42 combined three logically separate acceptance questions | Stable RTM-42 retained as historical umbrella; RTM-53/54/55 split context synthesis, composite score, causality | 07,10,19 |
| Instrument lifecycle lacked operational permission state effects | Added allowed transition reviewers, exact scope, suspension/retirement effects and fail-closed tests | 12,03,07 |
| Safety description lacked state transitions and operational configuration | Added indicator → qualified human assessment → operational action, role/config prerequisites, fail-closed state and test cases | 11,13,14,07 |
| Repository described as unavailable | Limited read-only repo facts added; runtime, build/test/security remain unverified | 04,19 |
| Current-to-target route/data migration not actionable | Added domain API/entity/role contract and per-artifact Keep/Adapt/Replace/Retire + rollback requirement | 03,19 |
| RAG/CBDNA release thresholds could be interpreted as implied | Require reviewers to freeze thresholds before tests; hard security controls fail closed; validation remains use-specific | 08,17,07 |

All changes above are proposals/target controls except the already sourced OD-001–OD-008. The earlier merged 00–19 file and 2.1 documents are not overwritten by this new folder; 2.2 is a separately versioned copy. Historical originals listed in the package remain unchanged. The repository's pre-existing deleted/untracked files are explicitly preserved. No code, schema, package lock, dependency or deployment was changed.
