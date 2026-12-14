# PsychoContext V8 — Documentation Master Index

**Package status:** Documentation & Architecture Baseline 2.2.1 — proposed / owner and specialist review required; not implementation or clinical authorization | **Package revision:** 2.2.1-proposed | **Revision date:** 9 December 2026  
**Version policy:** Package revision is independent of each document's own version; retain document-level versions, statuses and approval evidence in their respective files.

## Authority and source policy

This is a versioned 20-document package copied from the 12 November 2.1 proposal and updated for the owner's final audit. It does not overwrite the earlier seven-file baseline or previous merged artifact. OD-001–OD-008 remain approved only as explicitly stated in the supplied owner prompt; other recommendations remain Proposed/Open until approved by their identified owners. Read-only repository observations are recorded in 04/19, not as runtime or security certification. Pre-existing Git deletions/untracked materials are preserved; no cleanup was performed.

| ID | Document | Authority and purpose | Dependencies / related docs | Status |
|---|---|---|---|---|
| 01 | [Master Architecture](01%20%E2%80%94%20Master%20Architecture.md) | Product identity, complete vision, capability maturity and system-wide clinical/AI authority | 08, 11, 13, 15 | Proposed reconciled version |
| 02 | [Knowledge Architecture](02%20%E2%80%94%20Knowledge%20Architecture.md) | Multi-axial taxonomy, registries, evidence and separate knowledge/memory domains | 08, 09, 12, 16, 17 | Proposed reconciled version |
| 03 | [Technical Implementation Blueprint](03%20%E2%80%94%20Technical%20Implementation%20Blueprint.md) | Python/TS/PostgreSQL responsibilities, APIs, security, operations, testing, migration | 11, 14, 16, 17 | Proposed reconciled version |
| 04 | [Conversation Audit & Gap Analysis](04%20%E2%80%94%20Conversation%20Audit%20%26%20Gap%20Analysis.md) | Chronology, source classification, historical claims and limitations | 18, evidence inventory | Proposed reconciled version; transcript incomplete |
| 05 | [Enhancement Roadmap](05%20%E2%80%94%20Enhancement%20Roadmap.md) | Workstreams, progressive capability maturity, gates and acceptance outcomes | 06, 07, 18, 19 | Proposed; preserves full scope |
| 06 | [Decision Register](06%20%E2%80%94%20Decision%20Register.md) | Eight owner decisions plus remaining genuinely open decisions | 07, 18, 19 | Eight classified as owner-approved per supplied prompt; others open/proposed |
| 07 | [Requirement Traceability Matrix](07%20%E2%80%94%20Requirement%20Traceability%20Matrix.md) | Stable requirements linked to architecture, data, UI/API, test, ADR and status | All documents | Proposal; acceptance criteria require review |
| 08 | [CBDNA Research & Technical Specification](08%20%E2%80%94%20CBDNA%20Research%20and%20Technical%20Specification.md) | Core engine purpose, candidate mathematical approaches, limits and validation | 11, 16, 07 | Research/design specification; not validated clinical model |
| 09 | [Knowledge Evolution & Learning Governance](09%20%E2%80%94%20Knowledge%20Evolution%20and%20Learning%20Governance.md) | Evidence authority, memory separation, research transformation, AI-assisted updates | 02, 12, 16, 17 | Proposed governance |
| 10 | [Architecture Reconciliation Matrix](10%20%E2%80%94%20Architecture%20Reconciliation%20Matrix.md) | Contradictions, sources, decisions, resolutions, owners and tests | 04, 06, 07 | Reconciliation proposal |
| 11 | [Clinical Governance & AI Authority Framework](11%20%E2%80%94%20Clinical%20Governance%20and%20AI%20Authority%20Framework.md) | Human clinical authority, safety, oversight, workflows and incident response | 03, 08, 13, 18 | For clinical/operational/legal review |
| 12 | [Psychometric Instrument Governance & Licensing](12%20%E2%80%94%20Psychometric%20Instrument%20Governance%20and%20Licensing.md) | Measure admission, evidence, permissions, scoring and monitoring | 02, 07, 11 | No instrument approved by this document |
| 13 | [Military Applicant Psychological Readiness Program](13%20%E2%80%94%20Military%20Applicant%20Psychological%20Readiness%20Program.md) | Free, civilian, non-official applicant wellbeing/preparation service | 01, 11, 12, 14 | Owner scope adopted; operations/evidence pending |
| 14 | [Privacy, Security & Data Governance](14%20%E2%80%94%20Privacy%20Security%20and%20Data%20Governance.md) | Data classes, consent, security, provider processing, retention and research | 03, 09, 11, 13 | Jurisdiction review required |
| 15 | [Product Scope & Capability Maturity](15%20%E2%80%94%20Product%20Scope%20and%20Capability%20Maturity.md) | Unified services/populations with Level 1–4 maturity; no domain silently dropped | 01, 05, 13 | Owner decision 7 reflected |
| 16 | [CBDNA Data Dictionary & Entity Model](16%20%E2%80%94%20CBDNA%20Data%20Dictionary%20and%20Entity%20Model.md) | CBDNA entities, many-to-many links, provenance, time, uncertainty, versions | 02, 08, 03 | Conceptual model pending validation |
| 17 | [Advanced Adaptive RAG Specification](17%20%E2%80%94%20Advanced%20Adaptive%20RAG%20Specification.md) | Adaptive retrieval architecture, ingestion, security, Arabic evaluation, cost/latency | 02, 03, 09, 14 | Working architecture name; not a formal RAG-version claim |
| 18 | [Proposed Updates to Original Seven & Evidence Limits](18%20%E2%80%94%20Proposed%20Updates%20to%20Original%20Seven%20and%20Evidence%20Limits.md) | Section-level corrections/additions for unchanged baseline and missing-source inventory | 04, 06, 10 | Proposal; originals preserved |
| 19 | [Consistency, Validation Gaps & Implementation Plan](19%20%E2%80%94%20Consistency%20Validation%20Gaps%20and%20Implementation%20Plan.md) | Cross-document QC, scientific/clinical/privacy gaps, next steps and release gates | All | Review report; no implementation certification |

## Reading order

Read 00 → 01/15 for vision and capability maturity → 04/10/18 for history and reconciliation → 06/07 for decisions and traceability → 02/08/09/12/16/17 for knowledge and technical science → 11/13/14 for service and safeguards → 03 for target technology → 05/19 for gates and next steps.

## Global interpretation rules

1. The complete long-term vision is retained; capability maturity governs sequencing, not whether a domain matters.
2. Owner decisions 1–8 are recorded as approved **because the owner-provided prompt explicitly states they are authoritative**; exact operational details still require the specified scientific/legal/clinical reviews.
3. No raw psychometric score is context-adjusted without exact-purpose validation and approval.
4. AI remains advisory; qualified clinician is authoritative for clinical diagnosis and treatment.
5. CBDNA is a core architectural engine but not a diagnosis or autonomous decision-maker; clinical deployment of any derived construct remains gated.
6. The military applicant program is a free, civilian psychological wellbeing/readiness service; not physical preparation, rehabilitation, official assessment, or admission preparation authority.
7. No “Built” claim becomes verified without repository/runtime evidence.

## Baseline 2.2.1 terminology and status conventions

The package revision is **2.2.1-proposed**. Document versions remain independently controlled; each document declares its compatible package baseline. This revision aligns terminology, version lineage and decision status only. It does not change owner-approved scope or authorize implementation or clinical use.

Canonical terms: **CBDNA** means *Cognitive Behavioral DNA* and names the architectural engine, not a diagnosis, personality type or score; **CBT** means *Cognitive Behavioral Therapy* and is distinct from CBDNA. Use **PsychoContext Advanced Adaptive RAG Architecture** as the working name; "RAG 5" is not a formal version or standard. Use **Documentation Baseline** for the document package, **document version** for an individual file, and a separate product/application release version for software.

Use **L1 Foundational**, **L2 Enhanced**, **L3 Advanced**, and **L4 Research-grade** for capability maturity only; none implies approval or live status. For psychometrics, name the exact `InstrumentVersion` and `ScopedApproval` scope. Keep raw scores, contextual formulation, and any separately validated composite distinct. Use **Possible Safety Indicator → Human Safety Assessment → Safety Action** for the three human-governed safety stages.

Use `patient` only for clinical-care context; use `applicant-program participant` for the applicant service; use a neutral `Person/Subject` only in shared technical entities with role and service scope represented separately. Store names are **Patient Clinical Memory**, **Clinician Working Memory**, **AI Session Context**, **Candidate Research Pattern**, **Approved Research Knowledge**, **Clinical Evidence Repository**, and **Platform Knowledge Base**.

Decision statuses are **Owner-approved**, **Proposed**, **Open**, **Blocked**, **Deferred**, and **Superseded**. Capability runtime states are separate: **Planned**, **Design**, **Synthetic-only**, **Pilot-approved**, **Live-approved**, **Suspended**, and **Retired**. Neither set is interchangeable with L1–L4 maturity.

## Update note — psychometric proposal integration (11 November 2026)

The latest proposal supplied as `pasted_content_5.txt` is **PROPOSED / PENDING OWNER APPROVAL**. PDA-001–005 and RTM-39–52 remain proposed; no implementation is claimed.

## Baseline 2.2 historical change and status register

This revision corrects known misreferences: ADR-017 removed because it does not exist; ADR-015 excluded from CBDNA/safety because it concerns future Fitrah; first-release scope mapped to ADR-001, not ADR-009; RTM-02 linked to OD-005; RTM-42 retained as a stable legacy umbrella and decomposed into RTM-53–55. It adds engine/module/API/data ownership, fail-closed instrument states, safety and privacy operations gates, and Current → Target → Migration handoff. No unapproved item is upgraded to approved.

| File | Status / purpose | Baseline 2.2 focus |
|---|---|---|
| 00 | Reference | Package authority, status and change control |
| 01 | Proposed | Engine ownership and interaction boundaries |
| 02 | Proposed | Knowledge source-of-truth and relation semantics |
| 03 | Proposed | API/entity/role/test/migration contract |
| 04 | Evidence / Reference | Conversation and repository facts with confidence limits |
| 05 | Proposed | Dependency-ordered gates and exit evidence |
| 06 | Mixed: OD approved; ADR/PDA mixed | Decision status and corrected cross-references |
| 07 | Proposed | Stable RTM plus independently testable RTM-53–55 |
| 08 | Proposed | CBDNA contracts and safety/failure boundary |
| 09 | Proposed | Governance authority and release/review proposal |
| 10 | Proposed | Reconciliation and traceability correction |
| 11 | Proposed | Human-owned indicator-to-action workflow |
| 12 | Proposed | Instrument lifecycle and exact scoped approval |
| 13 | Mixed: service boundary approved; operations open | Eligibility, separation and safety gate |
| 14 | Proposed | Data-flow, purpose and privacy gates |
| 15 | Proposed | Maturity-to-module/enablement mapping |
| 16 | Proposed | Entity ownership, cardinality and lineage |
| 17 | Proposed | Retrieval benchmarks, abstention and security gates |
| 18 | Reference | Source update map and preservation history |
| 19 | Proposed | Documentation-to-repository baseline transition |

No code changes, schema migrations, dependency installation or deployment are authorized here. Build/lint/tests were not run; implementation conformance remains unverified.

## Baseline 2.2.1 change note

This revision preserves the 2.2 source package and records editorial/version alignment, a canonical terminology and status glossary, and corrections to ADR-006, ADR-012 and RTM-08 in the revised copies. No implementation, clinical, scientific or legal approval is implied.
