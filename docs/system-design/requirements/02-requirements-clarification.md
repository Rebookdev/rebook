# Rebook — Requirements Clarification and Decision Register

## Document Control

| Field | Details |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document identifier / title | D-02 / Requirements Clarification and Decision Register |
| Version | 0.1 |
| Created / last updated (Africa/Johannesburg) | 15 December 2026 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Phase | 2.1 — Requirements Clarification |
| Status | Draft — Pending Stakeholder Clarification |
| Source roadmap | [SYSTEM_DESIGN_ROADMAP.md](../SYSTEM_DESIGN_ROADMAP.md), version 0.2 |
| Source audit | [Existing System Audit](../audits/01-existing-system-audit.md), version 0.1, corrected draft |
| Repository / branch | `rebook` / `docs/system-design` |
| Referenced repository commit | `ec8e696a9e67a5add500f6d59df27248e3cad8f2` (1 December 2026 snapshot) |
| Review status | Stakeholder/technical review and agreed requirements baseline outstanding; no general approval recorded |
| Subsequent approval source | System Designer confirmation supplied in this assignment on 15 December 2026: PostgreSQL target engine only; no named original approver, approval mechanism or formal approval document supplied |
| Scope of this revision | Consolidate prepared questions/recommendations and decision dependencies; create D-02 only, without updating roadmap, audit, ADRs, agenda or implementation |

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Purpose and Scope](#2-purpose-and-scope)
3. [Source Documents and Evidence](#3-source-documents-and-evidence)
4. [Existing System Assessment Summary](#4-existing-system-assessment-summary)
5. [Requirements Clarification Methodology](#5-requirements-clarification-methodology)
6. [Decision Classification and Approval Rules](#6-decision-classification-and-approval-rules)
7. [Decision Register Overview](#7-decision-register-overview)
8. [Confirmed Decisions](#8-confirmed-decisions)
9. [Group A — Business Model and Financial Rules](#9-group-a--business-model-and-financial-rules)
10. [Group B — Pilot Scope and Feature Prioritisation](#10-group-b--pilot-scope-and-feature-prioritisation)
11. [Group C — Booking Lifecycle and Dispute Management](#11-group-c--booking-lifecycle-and-dispute-management)
12. [Group D — Identity, Privacy and User Eligibility](#12-group-d--identity-privacy-and-user-eligibility)
13. [Group E — Infrastructure, Budget and Operations](#13-group-e--infrastructure-budget-and-operations)
14. [Group F — Product Behaviour and Integrations](#14-group-f--product-behaviour-and-integrations)
15. [Group G — Governance and Engineering Standards](#15-group-g--governance-and-engineering-standards)
16. [Stakeholder Responsibility Matrix](#16-stakeholder-responsibility-matrix)
17. [Prioritised Virtual Meeting Agenda](#17-prioritised-virtual-meeting-agenda)
18. [Technical Workstream Follow-ups](#18-technical-workstream-follow-ups)
19. [Business Requirements Traceability Matrix](#19-business-requirements-traceability-matrix)
20. [Audit Finding Traceability Matrix](#20-audit-finding-traceability-matrix)
21. [Architecture Decision Dependencies](#21-architecture-decision-dependencies)
22. [Assumptions, Constraints and Outstanding Risks](#22-assumptions-constraints-and-outstanding-risks)
23. [Work That Can Continue Before Stakeholder Confirmation](#23-work-that-can-continue-before-stakeholder-confirmation)
24. [Gate and Iteration Dependencies](#24-gate-and-iteration-dependencies)
25. [Decision Recording and Change Management](#25-decision-recording-and-change-management)
26. [Phase 2.1 Completion Criteria](#26-phase-21-completion-criteria)
27. [Next Steps Towards the SRS](#27-next-steps-towards-the-srs)

- [Appendix A — Consolidated Decision Index](#appendix-a--consolidated-decision-index)
- [Appendix B — Stakeholder Response Recording Template](#appendix-b--stakeholder-response-recording-template)
- [Appendix C — Source and Evidence References](#appendix-c--source-and-evidence-references)
- [Appendix D — Document Validation Summary](#appendix-d--document-validation-summary)

Use the [consolidated index](#appendix-a--consolidated-decision-index) to jump to any decision. Each DEC identifier has exactly one detail record; agenda, dependency and traceability tables are references to those records.

## 1. Executive Summary

This document consolidates the System Designer's completed preparatory analysis, questions and recommendations for all **51 existing decisions**. There is **one scoped approval**, [DEC-044](#dec-044--postgresql-database-engine): **PostgreSQL is the approved target database engine**, as confirmed through the System Designer in this assignment on 15 December 2026. The application still uses SQLite and **has not been migrated**. Version, hosting, region, budget, Docker/Compose, access tooling/ORM, connections/pooling, conversion/migration/rollback, CI and recovery remain open.

The other **50 decisions are outstanding**: **37 PENDING DECISION** and **13 PENDING TECHNICAL EVALUATION**. All have prepared discussion questions; none has a recorded stakeholder answer or approved recommendation. They are organised into seven groups, preserving roadmap identifiers and responsibilities. A proposed initial meeting shortlist contains 15 decisions, technical follow-ups contain 13, and the remaining 22 have product/operational/governance review routes. No meeting is held or agenda file changed by preparing this document.

The completed static audit remains the assessment baseline: 25 functional areas, nine backend domain directories, 109 API method/path combinations, 29 tables including migration tracking, 18 test files/121 statically identified cases and 21 findings. The source contains substantial reusable functionality; its readiness remains **NOT READY FOR PILOT**. No application tests, provider/deployment checks or recovery drills are executed here.

The main clarification gates concern payment/commission meaning, phone/contact delivery and budget, identity/privacy, pilot cohort/media/scope, administrative resolution and decision authority. **BR-06 sandbox held payments remains MUST**; direct-payment recording is an additional recommendation, not a replacement. BR-08 unsuccessful-booking resolution and BR-14 personal-information protection remain mandatory independently of proposed BR-09/10 elevations. PWA/offline/TDD/tooling recommendations and BR-13 elevation are not approved business requirements.

This is a prepared draft for discussion and asynchronous review, not an agreed SRS or completed stakeholder sign-off. Mandatory Gate 1 coverage retains priority; unresolved questions do not prevent independent reviewed design preparation, as Section 23 explains.

## 2. Purpose and Scope

Rebook connects South African creatives with small businesses and individual clients, with the latter's pilot eligibility still to be confirmed. The one-township Johannesburg pilot has a near-zero infrastructure budget and approximately 11 part-time student developers across nine workstreams. The existing hackathon prototype is a reuse baseline, not an assumed rewrite candidate. System Design coordinates architecture and technical dependencies; elective leads retain their evaluation and operational responsibilities.

The purpose is to make each question, current behaviour, realistic option, supplied recommendation and downstream dependency independently reviewable. It consolidates preparation already reported by the System Designer; it does not invent stakeholder interviews, responses, provider availability or approval records.

| Included now | Excluded now |
|---|---|
| Existing DEC-001–DEC-051; Group A–G organisation; one scoped engine confirmation; proposed clarification priorities; review routes and traceability | Additional DEC or BR identifiers, final functional requirements, SRS/business-rules authoring or target architecture |
| Read-only source/document review and document validation | Application changes/tests, migrations, PostgreSQL setup, Docker/PWA/Makefile/scripts/configuration or dependency changes |
| Future authorised follow-up actions and milestone dependencies | Roadmap/checkbox updates, audit/ADR/other-document/HTML-agenda changes, remote infrastructure access or Git publication |

The only authorised output is `docs/system-design/requirements/02-requirements-clarification.md`, plus its necessary `requirements/` parent. Native apps, live payment processing, multiple townships and Academy remain outside current pilot scope. Campaign/cashier redemption and mentored bookings are not currently required; recommendations do not delete existing functionality or approve a new deferral.

## 3. Source Documents and Evidence

### 3.1 Evidence precedence and limitations

| Source | Authority / intended use | Boundary |
|---|---|---|
| Existing code at referenced commit | Primary evidence of current implemented behaviour | Static inspection is not a passing runtime journey |
| [Corrected Phase 1 audit](../audits/01-existing-system-audit.md) v0.1 | Authoritative completed static assessment, counts, findings and preliminary dispositions | Draft pending System Design review; source tests/configuration do not prove operation |
| [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.2 | DEC/SD/BR/ADR/D identifiers, planned outputs, dependencies, milestones and workstream responsibilities | Predates PostgreSQL confirmation; no roadmap task is checked or changed here |
| [PRODUCT.md](../../../PRODUCT.md) | Purpose, intended users, principles, prior MVP positioning/boundaries | Historic feature exclusions/claims can conflict with code; not final pilot policy |
| [DESIGN.md](../../../DESIGN.md) | Brand/design tokens, visual/mobile/accessibility/presentation conventions | Not a runtime accessibility assessment or amended business requirement |
| [README.md](../../../README.md) | Current prototype features, commands and deployment claims | Fictional demos/simulated money; deployment must be independently verified |
| [Existing system design](../../rebook/system-design.md) | Historic stack/request-flow/domain description | Old “decided” labels do not approve a current target architecture |
| [Existing system analysis](../../rebook/system-analysis.md), [pilot proposal](../../rebook/pilot-proposal.md), [demo terms](../../rebook/terms-and-conditions.md) | Historic workflows, unresolved pilot metrics/cohort and operator/privacy context | Supporting evidence with draft/TBD content, not partner/legal/stakeholder approval |
| This assignment | Subsequent PostgreSQL engine confirmation; groups, prepared recommendations, shortlist and current document scope | No other business/technology decision is approved by implication |

Evidence labels used below: **VERIFIED IN CODE**, **VERIFIED IN CONFIGURATION**, **VERIFIED IN TEST SOURCE**, **AUDIT BASELINE**, **DOCUMENTATION CLAIM**, **SUPPLIED CONTEXT/CONFIRMATION**, **RECOMMENDATION — UNAPPROVED**, and **NOT VERIFIED**. “Current behaviour” cites code/audit where applicable; governance unknowns are explicitly documentation/verification gaps.

### 3.2 Discrepancies requiring preservation

| Discrepancy | Treatment / linked decisions |
|---|---|
| Roadmap v0.2 calls PostgreSQL an unapproved proposal; this assignment supplies later approval | Target engine is now PostgreSQL under [DEC-044](#dec-044--postgresql-database-engine); AS-IS SQLite unchanged. Future authorised roadmap/ADR-003 update required; neither edited here |
| Roadmap shows D-02/future phases NOT STARTED; this authorised Phase 2.1 document now consolidates preparation | Record the new artifact here; future authorised progress update must separate draft preparation from stakeholder acceptance |
| PRODUCT excludes public jobs/Academy while README/code include them | [DEC-009](#dec-009--job-posting-inclusion)/[DEC-007](#dec-007--vault-inclusion) scope and shared dependencies; Academy remains excluded by supplied pilot scope; no deletion instruction |
| Supplied original proposal describes 10% total; current code charges 10% per party; PRODUCT emphasises creator deduction | [DEC-002](#dec-002--commission-structure) preserves the discrepancy and illustrative alternatives; no original proposal approval artefact was supplied or independently verified |
| Existing manual ID uploads differ from desired no-document-retention outcome; old system-design text underdescribes manual verification | [DEC-003](#dec-003--identity-verification-model)/[DEC-004](#dec-004--identity-verification-priority)/[DEC-024](#dec-024--personal-data-lifecycle); preserve AUD-005 and mandatory privacy constraints |
| “5 MB” in product/copy versus actual `5 * 1024 * 1024` bytes | [DEC-020](#dec-020--media-formats-and-storage-limits) uses **5 MiB** precisely and asks for realistic workloads; no limit change now |
| README describes hosting as operational, configuration names paid storage/foreign region | [DEC-011](#dec-011--hosting-and-infrastructure-costs)/[DEC-032](#dec-032--deployment-and-environment-verification) require cost/location/deployment evidence; no access or pricing verification here |
| Design/product simulate all money today, while actual pilot direct-payment records are recommended | [DEC-001](#dec-001--payment-model)/[DEC-019](#dec-019--earnings-eligibility) require accurate evidence labels; historic simulation policy remains correct for the current implementation |

## 4. Existing System Assessment Summary

The [audit](../audits/01-existing-system-audit.md), especially Sections 24/28/29 and Appendix F.3, supplies the baseline below. Counts were checked against that document rather than re-auditing runtime behaviour.

| Measure | Confirmed static baseline |
|---|---|
| Functional areas / physical backend domain directories | 25 / 9 |
| API inventory | 109 registered method/path combinations, including loop-expanded actions |
| Database | 29 tables including `schema_migrations` (28 application tables); SQLite remains implemented |
| Tests | 18 files; 121 statically identified cases; presence is not pass evidence |
| Findings | 21: CRITICAL 3, HIGH 7, MEDIUM 9, LOW 1, INFORMATIONAL 1 |
| Component dispositions | KEEP 9 / REFACTOR 25 / REBUILD 2; 36 preliminary, unapproved review inputs |
| Business requirements | IMPLEMENTED 3; PARTIALLY IMPLEMENTED 6; SIMULATED 1; INTERFACE ONLY 0; DOCUMENTED ONLY 1; NOT IMPLEMENTED 3; NOT VERIFIED 0 overall; total 14 |
| Pilot readiness | **NOT READY FOR PILOT**; no readiness percentage |
| Runtime/operational evidence | No new test/build/provider/deployment/mobile/restore evidence produced here |

Reusable strengths include pure booking rules, domain/adaptor seams, private originals and consented public copies, work-based reviews, template/ranking fallbacks, simulated export markers and test/CI sources. Critical gaps concern contact delivery, unsuccessful-booking resolution and sensitive-evidence lifecycle/claims. PostgreSQL selection changes a target boundary, not these findings or implementation classifications.

## 5. Requirements Clarification Methodology

The System Designer reports that initial analysis and question preparation covering all 51 decisions are complete. This document structures those inputs; it does not count prepared questions as stakeholder answers.

1. Retain the audit/code baseline for current behaviour and roadmap IDs for planning traceability.
2. Apply only the subsequently supplied PostgreSQL engine confirmation; flag conflicting older text.
3. Group each decision once, assign a **proposed** clarification priority, preserve role-based ownership and identify review routes.
4. State uncertainty, non-leading questions, realistic options, unapproved System Designer recommendation and affected future design.
5. Capture actual responses later using Appendix B, including authority, conditions/evidence, unresolved sub-questions and consequences.
6. Review changes across BR/namespace/AUD/ADR/task dependencies before an agreed requirements baseline or SRS is authorised.

Questions remain open even when an option is recommended. Multiple sub-questions use the same existing DEC ID. Further questions belong to the closest decision or an unnumbered additional-clarification note for review; no extra decision or business-requirement IDs are created. Source references are repository-relative; no personal paths or real personal records belong in this register.

## 6. Decision Classification and Approval Rules

### 6.1 Status and authority

| Permitted status | Meaning / initial use |
|---|---|
| APPROVED | Recorded authorised outcome with scope/evidence; initially only DEC-044's **engine selection** |
| PENDING DECISION | Stakeholder scope, policy, authority or acceptance response outstanding; 37 records |
| PENDING TECHNICAL EVALUATION | Lead options/feasibility/recommendation and any affected product approval outstanding; 13 records |
| PARTIALLY CONFIRMED | Reserved for a later supported partial outcome; no initial record uses it |
| DEFERRED | Requires an actual approved postponement and reconsideration trigger; recommendations to defer are not this status |
| SUPERSEDED | Requires a traceable later replacement and retained history; no initial record uses it |

DEC-044 displays **APPROVED — DATABASE ENGINE ONLY**, a scope-qualified APPROVED status. Remaining implementation sub-questions stay pending inside that same record; they are not a second record or counted among the other 50. Formal ADR-003 authoring/approval evidence is still pending. This assignment reports no named original approver or mechanism; do not fabricate one.

Owners are the roadmap's responsible **roles**, requiring confirmation of named individuals where needed. Founders decide expenditure/business policy; product owner decides product scope/acceptance; PM coordinates capacity/ownership/gate arrangements; elective leads evaluate technical choices; System Design prepares recommendations and coordinates dependencies. Technical evaluation does not alone approve a product-policy change or spending.

### 6.2 Proposed clarification priorities

| Priority | Meaning |
|---|---|
| P0 | Required to establish a critical Gate 1 design boundary |
| P1 | Required before dependent implementation or integration |
| P2 | Can be resolved during subsequent detailed design |
| P3 | Optional enhancement or future consideration |

These priorities are **proposed discussion order**, not MoSCoW changes, audit severity or invented individual deadlines. P0 includes technical boundary questions outside the initial virtual meeting shortlist (notably recovery/environment); route them promptly to leads. Gate 1 targets 24 January 2027, end of Iteration 1 has no supplied date, and Gate 2 targets 21 March 2027; PM confirms iteration/assessment-week effects.

Confirmed BR-09 SHOULD, BR-10 SHOULD and BR-13 COULD priorities remain unchanged; proposed MUST/basic MUST/SHOULD elevations need confirmation. BR-14 privacy and BR-08 resolution constraints apply independently. BR-06 sandbox held payments remains MUST; its removal needs an explicitly approved scope change. Proposed PWA/engineering requirements are not approved amendments to the fourteen BRs.

## 7. Decision Register Overview

| Group | Subject | Detail records | Initial position |
|---|---|---:|---|
| A | Business model and financial rules | 4 | PENDING DECISION |
| B | Pilot scope and feature prioritisation | 9 | PENDING DECISION |
| C | Booking lifecycle and dispute management | 5 | PENDING DECISION |
| D | Identity, privacy and user eligibility | 6 | PENDING DECISION |
| E | Infrastructure, budget and operations | 7 | Three PENDING DECISION / four PENDING TECHNICAL EVALUATION |
| F | Product behaviour and integrations | 11 | Seven PENDING DECISION / four PENDING TECHNICAL EVALUATION |
| G | Governance and engineering standards | 8 | Three PENDING DECISION / five PENDING TECHNICAL EVALUATION |
| Approved | PostgreSQL database engine | 1 | APPROVED — DATABASE ENGINE ONLY |
| **Total** | **51 unique existing DEC IDs** | **51** | **One scoped approval / 50 outstanding** |

The three review routes are mutually exclusive for counting: 15 initial shortlist + 13 focused technical follow-ups + 22 other product/operations/governance routes = 50 open decisions. The approved engine record has a separate technical implementation follow-up under DEC-044, without duplicating the record.

## 8. Confirmed Decisions

This section contains the single scoped approval supplied after roadmap v0.2. It is a recorded boundary, not a PostgreSQL migration or full ADR decision.

### DEC-044 — PostgreSQL Database Engine

| Field | Details |
|---|---|
| Status | APPROVED — DATABASE ENGINE ONLY |
| Clarification priority | P0 — proposed |
| Decision category | Approved architecture boundary / remaining technical planning |
| Responsible stakeholder | Data Engineering/Integration/Cloud evaluate; PM feedback/coordination; approval via DEC-035; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Data / Integration / Cloud / QA / Frontend / System Design; PM feedback; founders for expenditure only |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-006, AUD-010, AUD-019 |
| Related ADRs | ADR-003, ADR-009, ADR-012, ADR-015 |
| Affected roadmap tasks | SD-04-008, SD-05-023, SD-05-017, SD-05-019, SD-08-026 |
| Required milestone | Gate 1 database evaluation/model assumptions; approval before migration or provider commitments; PM confirms dates/capacity |

#### Current behaviour

AS-IS persistence uses `DatabaseSync` from `node:sqlite`, SQLite PRAGMAs/migrations and a `rebook.sqlite` file (`api/adapters/db.ts:3-16,21-47`; `api/config.mjs:18-28`). The application remains implemented with SQLite; migration has not been performed.

#### Problem or uncertainty

This assignment reports System Designer confirmation on 15 December 2026 that PostgreSQL is the approved target engine. Roadmap v0.2 still calls it an unapproved proposal; that source predates confirmation and is intentionally unchanged. Approval is limited to the engine.

#### Questions for discussion

1. Which PostgreSQL version, SQL/access strategy, driver/query tooling and connection/pooling behaviour should technical leads evaluate?
2. What local Docker/Compose, managed hosting/provider/region/budget and development/CI consistency arrangements are feasible?
3. How should schema/type/SQLite-SQL conversion, migration/validation/rollback and PostgreSQL/media backup/restore be planned and reviewed?

#### Options and trade-offs

- Within approved PostgreSQL, evaluate host/container development and managed/self-operated deployment trade-offs; no provider/region/budget is selected.
- Evaluate direct SQL/driver, query tooling or an ORM against existing SQL, team capacity and transactions; Prisma, TypeORM and all other access choices remain unapproved.

#### System Designer recommendation

**APPROVED ENGINE BOUNDARY; REMAINING RECOMMENDATIONS UNAPPROVED.** Use approved PostgreSQL as the target modelling/evaluation baseline. Evaluate the remaining technical choices with Data/Integration/Cloud/QA and PM; perform no migration. Arrange future authorised ADR-003/roadmap updates to reflect this confirmation.

#### Design implications

Target data/migration planning, SQL/type compatibility, concurrency/transactions, connections/pooling, hosting/CI, backups/restore and technical learning remain pending; approved engine does not imply implementation or readiness.

#### Decision outcome

- Confirmed outcome: **PostgreSQL approved as target database engine only**; SQLite remains AS-IS and migration has not occurred.
- Decision owner confirmation: Confirmation supplied by the System Designer in this assignment; original named approver and approval mechanism not supplied. Technical-role responsibilities above concern remaining planning.
- Decision/confirmation date: **15 December 2026**, the supplied confirmation date; no original approval timestamp is invented.
- Supporting evidence: **SUPPLIED CONFIRMATION — this assignment**; no formal approval document, transcript or implemented PostgreSQL environment supplied.
- Follow-up actions: Pending technical evaluation of version, Docker-local PostgreSQL, Compose, managed provider, production region/budget, ORM/database access, connection management/pooling, schema/SQL/type conversion, data migration/validation/rollback, development/CI consistency and backup/restore.
- Authorised-document follow-up: Future authorised updates must reflect this confirmation in **ADR-003 and the roadmap decision register**. Neither file is created/modified here; no infrastructure/access strategy or migration approval follows automatically.

## 9. Group A — Business Model and Financial Rules

4 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-001 — Payment model

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Business policy / financial scope |
| Responsible stakeholder | Founders / product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner/founders; Integration / Data / Frontend / QA / Cloud / System Design |
| Related business requirements | BR-06, BR-11 |
| Related audit findings | AUD-004, AUD-007, AUD-011 |
| Related ADRs | ADR-005 |
| Affected roadmap tasks | SD-02-021, SD-06-011, SD-06-020, SD-07-014 |
| Required milestone | Gate 1 scope/contracts; final financial model by end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

Acceptance sets a simulated secured hold; settlement and earnings are calculations, not payment execution (`api/domains/marketplace/booking.ts:300-307`; `api/domains/payments/settlement.mjs:1-31`). The audit finds no complete provider sandbox lifecycle (AUD-004).

#### Problem or uncertainty

BR-06 already requires sandbox initiation, hold, release, refund and failure handling. The meaning of direct payments, confirmation and genuine earnings is not agreed; live processing remains excluded.

#### Questions for discussion

1. Which sandbox journeys must be demonstrated while preserving BR-06, and is direct-payment recording also in pilot scope?
2. For outside-platform payments, what may the payer record, what evidence is permitted, and how does the creator confirm or contest receipt?
3. How should unknown, partial, duplicated or disputed payment reports affect booking completion and earnings eligibility?
4. Which sandbox-provider capabilities and failure evidence should Integration evaluate under ADR-005, within the approved scope and budget, before a provider is selected?

#### Options and trade-offs

- Retain sandbox held payments alone: satisfies the required demonstration once built, but records no genuine outside-platform income.
- Retain sandbox plus separate direct-payment recording: supports actual pilot work with additional confirmation/privacy rules. Direct recording alone would require an explicit approved change to BR-06; it cannot silently replace the MUST.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Retain sandbox held payments as a required design outcome and support direct-payment recording for actual pilot work. Let the payer record payment and the creator confirm receipt, accurately label evidence, and separate simulations from genuine earnings. This is a recommendation, not an approved payment model.

#### Design implications

Business rules, financial data/history, payment/booking APIs, truthful UI/exports, confirmation authorisation, reconciliation and QA depend on the selected scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-002 — Commission structure

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Business policy / financial rules |
| Responsible stakeholder | Founders / product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Founders / product owner; Data / Integration / Frontend / QA / System Design |
| Related business requirements | BR-06, BR-11 |
| Related audit findings | AUD-007, AUD-008, AUD-011 |
| Related ADRs | ADR-005 |
| Affected roadmap tasks | SD-02-021, SD-06-014, SD-05-010, SD-09-007 |
| Required milestone | Gate 1 assumptions; approved rule before detailed financial acceptance; PM confirms dates/capacity |

#### Current behaviour

`simulatedSettlement` deducts rounded 10% from the creator and adds the same amount to the requester charge, giving 20% of the base fee to the platform before optional bonuses (`api/domains/payments/settlement.mjs:1-26`). PRODUCT.md describes a creator deduction; the supplied original proposal describes 10% total.

#### Problem or uncertainty

Neither a real pilot commission nor sandbox configuration, collection, rounding or historical rule preservation is approved. Mentor and campaign branches exist but are outside current required pilot scope.

#### Questions for discussion

1. Should actual pilot transactions be commission-free, and which sandbox fee models should be demonstrated?
2. If a total fee applies, who bears it, on what base, and when/how would it be collected for direct payments?
3. What rounding/refund treatment and transaction-level rule evidence are required, and do campaign/mentor rules have any approved pilot relevance?

#### Options and trade-offs

- Current 10% per party simulates 20% combined, which conflicts with a 10%-total description.
- Creator-only, client-only or 5% per party each produce 10% total on the base fee; burden and disclosure differ.
- Commission-free real work avoids pilot fee collection; configurable sandbox rules can still demonstrate alternatives. Illustrative figures follow this record's discussion.

All following figures are **illustrative/simulated**, for a hypothetical **R1,000 service fee**, without mentor/campaign amounts. They are neither actual charges nor approved policy.

| Model | Client pays | Creator receives | Platform amount |
|---|---:|---:|---:|
| Current 10% per party | R1,100 | R900 | R200 |
| Creator-only 10% | R1,000 | R900 | R100 |
| Client-only 10% | R1,100 | R1,000 | R100 |
| 5% per party | R1,050 | R950 | R100 |
| Commission-free | R1,000 | R1,000 | R0 |

The current example follows `Math.round(feeCents / 10)`, `businessChargeCents` and `platformFeeCents` in `api/domains/payments/settlement.mjs:4-26`; other rows are supplied alternatives, not implemented configurations. Rounding, collection, refund treatment, policy versioning and applicability of deferred mentor/campaign rules remain questions.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend commission-free real pilot transactions, configurable sandbox commissions and evaluation of 10% total split equally between parties. Preserve the applicable commission rule for each transaction. None of these options is approved policy.

#### Design implications

Agreement snapshots, integer-cent arithmetic/rounding, refunds/net earnings, financial events, fee disclosures and regression tests need the approved rule and effective version.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-018 — Refund policy

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Business policy / financial exceptions |
| Responsible stakeholder | Product owner / founders; Integration contributes; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / founders; Integration / Data / Frontend / QA / operations owner / System Design |
| Related business requirements | BR-06, BR-08, BR-11 |
| Related audit findings | AUD-003, AUD-004, AUD-007, AUD-009 |
| Related ADRs | ADR-005 |
| Affected roadmap tasks | SD-03-018, SD-06-015, SD-06-022, SD-07-014, SD-09-103 |
| Required milestone | Before refund design approval; end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

No implemented refund action/provider flow is present; approval currently enables simulated settlement (`api/domains/marketplace/booking.ts:300-307`; `api/domains/payments/settlement.mjs:1-31`; audit Appendices A–B and AUD-004).

#### Problem or uncertainty

Refund eligibility/amounts, authority and failures must be defined for both the required sandbox and records of payments made outside Rebook.

#### Questions for discussion

1. What full/partial refund rules apply to client/creator cancellation, no-shows, non-delivery, partially completed work and disputes?
2. Who may request/approve/record a refund, what evidence is required and how are disagreements handled?
3. How are failed/unknown refunds retried or escalated, and how do payer/creator confirm an outside-platform refund?

#### Options and trade-offs

- Sandbox refund operations can demonstrate provider-like outcomes under BR-06 without live money.
- Recording an external refund supports real pilot bookkeeping but does not mean Rebook transferred funds or independently verified them; both may coexist under separate evidence rules.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Separate sandbox refund operations from recording refunds made outside Rebook. Confirm eligibility, partial treatment, approval and failed-refund handling rather than treating recording as execution.

#### Design implications

Refund lifecycle/events, authorisation, reconciliation/idempotency, net earnings, notifications and failure tests depend on policy and payment model.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-019 — Earnings eligibility

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Business policy / financial credibility |
| Responsible stakeholder | Product owner / founders; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / founders; Data / Integration / Frontend / QA / System Design |
| Related business requirements | BR-07, BR-11 |
| Related audit findings | AUD-007, AUD-008, AUD-011 |
| Related ADRs | ADR-005 |
| Affected roadmap tasks | SD-06-019, SD-06-020, SD-05-010, SD-09-106 |
| Required milestone | End of Iteration 1 design; before earnings record implementation; PM confirms dates/capacity |

#### Current behaviour

Earnings derive from approved bookings using current settlement arithmetic; CSV includes simulated status and simulated payout fields (`api/domains/payments/settlement.mjs:37-64,103-114`). There is no provider-confirmed payment record or stable transaction-level commission policy (AUD-007).

#### Problem or uncertainty

Completed work alone does not establish confirmed payment. Direct reports, provider evidence, refunds and historical changes need truthful statement meanings.

#### Questions for discussion

1. Which completion and payment confirmations make a job eligible for genuine earnings, and how are external reports labelled?
2. What information is shareable/exportable, and how are sandbox/demo amounts excluded from genuine statements?
3. How should confirmed refunds, disputes/corrections and historical rule versions affect net and previously exported earnings?

#### Options and trade-offs

- Keep simulated exports explicitly separate as demonstrations only.
- Record completed and confirmed outside-platform payments with clear self-reported/party-confirmed labels; provider-confirmed evidence, if ever in scope, remains a different assurance level.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Require completed work and confirmed payment; exclude sandbox amounts from genuine exports, distinguish self-reported direct from provider-confirmed records, preserve history and reflect confirmed refunds in net earnings. Self-reported earnings must not be presented as independently verified proof of income.

#### Design implications

Eligibility rules, immutable financial history, refund adjustments, UI/export labels, access/privacy and reconciliation tests depend on the agreed evidence model.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 10. Group B — Pilot Scope and Feature Prioritisation

9 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-004 — Identity verification priority

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / MoSCoW priority |
| Responsible stakeholder | Product owner / PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / PM; privacy owner / Integration / Data / Frontend / QA / System Design |
| Related business requirements | BR-09, BR-14 |
| Related audit findings | AUD-005 |
| Related ADRs | ADR-006 |
| Affected roadmap tasks | SD-02-005, SD-02-010, SD-08-004, SD-09-105 |
| Required milestone | Gate 1 scope acceptance; PM confirms dates/capacity |

#### Current behaviour

The code gates creator publishing through identity checks and implements manual review; BR-09's confirmed priority is SHOULD, with proposed MUST unconfirmed (audit Section 24; `api/domains/creators/hub.ts:185-194`; `api/domains/trust/verification.ts:206-220`).

#### Problem or uncertainty

A launch gate cannot be inferred from existing gates or this recommendation. Privacy protection remains mandatory even if BR-09 stays SHOULD.

#### Questions for discussion

1. Should BR-09 become MUST for the pilot, and which users/actions would require verification?
2. Does the launch requirement include the desired no-ID-document-storage outcome and how is that term defined with DEC-003?
3. Who accepts any exceptions and the resulting scope/capacity implications?

#### Options and trade-offs

- Retain SHOULD while agreeing permitted pilot actions and mandatory privacy controls.
- Approve MUST with a defined verification/no-storage launch condition, requiring provider/manual feasibility and operational evidence.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend elevating verification and the desired no-ID-document-storage outcome to a pilot launch requirement, subject to stakeholder confirmation. Do not change BR-09's original SHOULD here.

#### Design implications

Pilot acceptance, publish/book eligibility, identity backlog capacity, privacy review and conditional launch blockers depend on an explicit priority/scope decision.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-005 — Administration dashboard priority

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / MoSCoW priority |
| Responsible stakeholder | Product owner / PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner / PM; Integration / Frontend / Data / QA / Cloud / System Design |
| Related business requirements | BR-10, BR-08 |
| Related audit findings | AUD-009 |
| Related ADRs | ADR-001, ADR-010 |
| Affected roadmap tasks | SD-02-010, SD-03-021, SD-08-003, SD-09-104 |
| Required milestone | Gate 1 scope acceptance; PM confirms dates/capacity |

#### Current behaviour

Trust/report queues exist, but the audit identifies missing global booking/dispute/refund oversight and ordinary privileged provisioning (`api/routes/trust.mjs:35-51`; audit AUD-009). BR-10 is SHOULD; proposed basic MUST is unconfirmed.

#### Problem or uncertainty

The dashboard priority and minimum tool scope are separate decisions. Mandatory BR-08 unsuccessful-booking resolution cannot be deferred solely because BR-10 remains SHOULD.

#### Questions for discussion

1. Should basic BR-10 become MUST, and which minimum capabilities define that priority elevation?
2. What can be handled through a documented manual process and what needs controlled application tooling?
3. Who approves acceptance and staffs oversight independently of interface scope?

#### Options and trade-offs

- Retain SHOULD with explicitly supported mandatory operational resolution; manual work still needs access/audit arrangements.
- Elevate a defined basic dashboard to MUST; improves oversight but adds UI/API/authorisation and staffing acceptance work.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend prioritising minimum administration for booking oversight, disputes, verification and operational intervention. The proposed elevation remains unconfirmed; DEC-013 defines tool scope.

#### Design implications

Actor permissions, staff navigation, booking/dispute/refund APIs, auditability and launch acceptance must align with DEC-013/017/037.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-006 — Pilot analytics priority

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product scope / MoSCoW priority |
| Responsible stakeholder | Product owner / PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / PM; Data / QA / privacy owner / System Design |
| Related business requirements | BR-13, BR-14 |
| Related audit findings | AUD-018 |
| Related ADRs | ADR-011 |
| Affected roadmap tasks | SD-02-010, SD-05-014, SD-09-109 |
| Required milestone | Gate 1 scope acceptance; before analytics implementation; PM confirms dates/capacity |

#### Current behaviour

BR-13 is COULD, proposed SHOULD unconfirmed. The pilot proposal leaves metrics unresolved and no dedicated analytics implementation was found (audit AUD-018; `docs/rebook/pilot-proposal.md:52-64`).

#### Problem or uncertainty

The team needs a scope decision before analytics becomes an acceptance dependency; aggregate reporting alone does not define collection purposes or metrics.

#### Questions for discussion

1. Should BR-13 become SHOULD, and which minimum learning questions justify collection?
2. What anonymous or appropriately aggregated reporting is sufficient, for whom and how often?
3. What consent/minimisation and exclusion of fictional/demo activity are required?

#### Options and trade-offs

- Keep COULD and prioritise core journeys, accepting reduced pilot learning evidence.
- Approve SHOULD for a small defined metric set and reporting method; adds event/data/privacy and QA obligations.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend minimum measurable pilot analytics with anonymous or appropriately aggregated reporting. Confirm priority separately from DEC-023 metric definitions.

#### Design implications

Event purposes, reporting/data minimisation, metric acceptance and implementation sequencing depend on confirmed scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-007 — Vault inclusion

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / asset ownership |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Frontend / Data / Integration / Cloud / QA / System Design |
| Related business requirements | BR-02, BR-11, BR-14 |
| Related audit findings | AUD-006, AUD-017, AUD-020 |
| Related ADRs | ADR-004, ADR-018 |
| Affected roadmap tasks | SD-02-005, SD-04-016, SD-05-001, SD-04-050 |
| Required milestone | Gate 1 scope/boundaries; PM confirms dates/capacity |

#### Current behaviour

Vault stores private originals, provides owner access/export, and supplies publication/delivery assets (`api/domains/vault/vault.ts:94-179`; `api/domains/creators/hub.ts:158-169`; `api/routes/bookings.mjs:174-187`). Standalone Vault visibility is a product decision; the shared dependency is implemented.

#### Problem or uncertainty

Removing a screen does not remove storage/ownership needs or isolate shared backend references. Pilot scope must protect portability without assuming every Vault UI feature is required.

#### Questions for discussion

1. Is the standalone Vault interface needed for pilot users, and which asset tasks must remain accessible if it is hidden?
2. Which original/export/publication-consent guarantees must survive any scope reduction?
3. What retention, quota and delivery dependencies need agreement with media/storage decisions?

#### Options and trade-offs

- Include standalone Vault: directly exposes archive/export value with mobile/data and onboarding costs.
- Limit standalone UI while preserving required private originals, consent, delivery and creator export; needs explicit access paths and dependency review.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Preserve essential original protection, publication consent, delivery dependencies and creator export. Evaluate the standalone interface separately; do not delete shared functionality.

#### Design implications

Navigation/scope isolation, shared data/assets, exports, retention, storage costs and mobile acceptance depend on the agreed boundary.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-008 — Studio AI inclusion

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product scope / AI |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / privacy owner; Integration / Frontend / Cloud / QA / System Design |
| Related business requirements | BR-04, BR-14 |
| Related audit findings | AUD-020, AUD-021 |
| Related ADRs | ADR-001, ADR-002 |
| Affected roadmap tasks | SD-02-005, SD-04-012, SD-07-015, SD-08-013 |
| Required milestone | Gate 1 scope/boundaries; PM confirms dates/capacity |

#### Current behaviour

Studio provides production-plan/business-brief drafts, template fallback, editable draft state and explicit approval (`api/domains/studio/studio.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`). Marketplace matching has a separate deterministic/AI path (`api/domains/marketplace/matching.ts`).

#### Problem or uncertainty

Optional Studio drafting, AI provider use and mandatory BR-04 marketplace recommendations are distinct. Provider availability, privacy and budget are not established by a template fallback.

#### Questions for discussion

1. Is Studio drafting needed at launch, and would editable templates meet the initial need?
2. Which provider-backed generation uses, data classes, quotas and costs may be evaluated?
3. How is human approval shown and what should happen when AI is disabled or unavailable?

#### Options and trade-offs

- Include templates/approval without provider calls: lower cost/sharing burden, fewer generation capabilities.
- Enable approved optional AI with template fallback after privacy/cost review, or omit Studio UI while retaining independent matching.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Retain editable templates and human approval; evaluate provider use, privacy, quotas and cost separately. Preserve BR-04 recommendations independently of Studio AI.

#### Design implications

Optional modules/navigation, AI adapter/fallback contracts, user disclosures, third-party processing and no-AI tests depend on scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-009 — Job posting inclusion

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / discovery model |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Integration / Frontend / Data / QA / System Design |
| Related business requirements | BR-03, BR-05, BR-08 |
| Related audit findings | AUD-014, AUD-020 |
| Related ADRs | ADR-001 |
| Affected roadmap tasks | SD-02-005, SD-03-022, SD-04-016, SD-05-001 |
| Required milestone | Gate 1 scope and Iteration 1 contracts; PM confirms dates/capacity |

#### Current behaviour

PRODUCT.md excludes business job posts, whereas README.md and job/application/invitation/hiring code include them (`PRODUCT.md:43-52`; `README.md:13-21`; `api/domains/marketplace/jobs.ts:226-262`). Hiring creates a requested booking and updates job/application state.

#### Problem or uncertainty

Direct service booking and competitive public applications create different user journeys and failure/reopening responsibilities. Older documentation is not authoritative approval of either pilot scope.

#### Questions for discussion

1. Do pilot businesses need competitive public applications, direct bookings, private briefs/matching, or a defined combination?
2. If jobs are included, what are application/invitation/hiring and failed-booking reopening expectations?
3. If deferred, which UI/routes must be isolated without breaking shared records or discovery?

#### Options and trade-offs

- Prioritise direct service bookings/briefs/search/matching: simpler pilot onboarding and operations.
- Include public posts/applications where cohort demand justifies added authorisation, moderation and recovery paths; retain existing code even if not exposed.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Prioritise direct service bookings, briefs, search and matching. Recommend deferring applications/public posts unless competitive applications are required. This is not an approved deferral or deletion instruction.

#### Design implications

Pilot actors/workflows, data dependencies, API exposure, job/booking consistency, navigation and QA scope depend on the decision.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-026 — Pilot geographical boundaries

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / geography and cohort |
| Responsible stakeholder | Product owner / PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / PM; Frontend / Integration / Data / QA / System Design |
| Related business requirements | BR-02, BR-03, BR-05 |
| Related audit findings | AUD-017 |
| Related ADRs | ADR-001 |
| Affected roadmap tasks | SD-02-005, SD-03-002, SD-04-016, SD-07-009 |
| Required milestone | Gate 1 discovery/scope baseline; PM confirms dates/capacity |

#### Current behaviour

Profiles/discovery use location/service-category fields, but enforceable pilot township/cohort policy is not established; proposal participant details are unresolved (audit Sections 9/32; `api/domains/creators/hub.ts:490-520`; `docs/rebook/pilot-proposal.md`).

#### Problem or uncertainty

The one-township target does not identify the township, allowed delivered-work locations, participant residence or exceptions. Precise address collection also affects privacy.

#### Questions for discussion

1. Which Johannesburg township/service area and approximate pilot cohort are intended?
2. Should eligibility follow work-delivery location, creator/client location or both, and how are service areas represented?
3. Who approves geographic exceptions and which minimum location information is necessary?

#### Options and trade-offs

- Use one agreed work-delivery area with explicit exceptions: matches service delivery but needs understandable location rules.
- Restrict participant residence or multiple overlapping criteria: may simplify recruitment yet exclude suitable local delivery; multiple townships remain outside pilot scope.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate eligibility by the location where work is delivered, using one agreed pilot service area. Confirm cohort, creator/client eligibility and exceptions rather than choosing a township here.

#### Design implications

Discovery filters, actor eligibility, location fields/privacy, booking validation, analytics cohorts and regional/mobile UI depend on the agreed boundary.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-038 — PWA inclusion

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product scope / proposed mobile capability |
| Responsible stakeholder | Product owner approves scope; PM coordinates capacity; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / PM; Frontend / QA / Cloud / Integration / System Design |
| Related business requirements | BR-01 |
| Related audit findings | AUD-012, AUD-015 |
| Related ADRs | ADR-013 |
| Affected roadmap tasks | SD-02-025, SD-04-025, SD-04-030, SD-09-119 |
| Required milestone | Gate 1 supporting scope recommendation; approved scope before implementation; PM confirms dates/capacity |

#### Current behaviour

The current React/Vite browser application targets phone-sized layouts; roadmap v0.2 records PWA/service-worker/installability work as future proposals, not implemented capability (`web/vite.config.ts:5-23`; roadmap Section 2.2/Phase 4; audit Section 9).

#### Problem or uncertainty

Installability and pilot acceptance scope need product confirmation. PWA is a design priority, not an approved amendment to BR-01–BR-14; native apps remain excluded.

#### Questions for discussion

1. Should an installable PWA be included in pilot acceptance, and which minimum capability is essential?
2. What must work in normal browser mode when installation/background features are unsupported?
3. Which mobile/data/update and accessibility evidence should demonstrate the agreed scope without delaying core mandatory journeys?

#### Options and trade-offs

- Prioritise approved PWA installation and core mobile/offline fallbacks with normal browser access; adds worker/cache/release/device verification.
- Retain responsive browser access while staging installability later if capacity/support cannot meet acceptance; record a product decision rather than assumed deferral.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Prioritise PWA support for budget Android and slow connections while retaining normal browser access. Keep native applications outside pilot scope and final PWA acceptance pending.

#### Design implications

Frontend/worker architecture, offline/privacy/update APIs, cached-client deployment and real-device QA depend on agreed scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-039 — Minimum offline functionality

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product behaviour / proposed offline boundary |
| Responsible stakeholder | Product owner approves behaviour; leads evaluate design; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Frontend / Integration / Data / QA / privacy owner / System Design |
| Related business requirements | BR-01, BR-05, BR-06, BR-14 |
| Related audit findings | AUD-003, AUD-007, AUD-010, AUD-012 |
| Related ADRs | ADR-013, ADR-014 |
| Affected roadmap tasks | SD-02-026, SD-03-025, SD-04-034, SD-06-108, SD-09-120 |
| Required milestone | Gate 1 supporting eligibility; detailed boundaries before dependent implementation; PM confirms dates/capacity |

#### Current behaviour

No service-worker/offline transaction journey is established in the audit; v0.2 proposes shell/public caching and recoverable text drafts with authoritative actions online (roadmap Section 2.2/Phase 4; audit Section 9).

#### Problem or uncertainty

The approved offline feature set, public-cache eligibility, stale indicators and safe draft-to-server conversion remain unresolved. Apparent connectivity is not proof of a completed transaction.

#### Questions for discussion

1. Which shell/static/public content and job/portfolio/booking text drafts should remain available offline?
2. Which actions must explicitly require online authority, and how are stale/limited views communicated?
3. What draft persistence, quota/eviction warning, user-controlled retry and cleanup are acceptable on shared devices?

#### Options and trade-offs

- A small offline shell/fallback/text-draft scope lowers complexity while helping poor connections.
- Limited approved public caching extends usefulness but requires expiry/visibility/privacy review; authoritative bookings, identity, administration and payments must not be silently executed from generic offline queues.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend offline shell/fallback, recoverable text drafts, connectivity indicators, user-controlled retry and limited approved public caching. Keep identity, admin, payment operations and binding booking transitions online.

#### Design implications

Client storage/worker fetch boundaries, eligibility UX, sync/retry/idempotency contracts, privacy and interruption tests depend on the selected matrix.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 11. Group C — Booking Lifecycle and Dispute Management

5 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-014 — Booking acceptance time limits

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Business policy / booking time windows |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Integration / Data / Frontend / QA / System Design |
| Related business requirements | BR-05, BR-08 |
| Related audit findings | AUD-003 |
| Related ADRs | ADR-001, ADR-008 |
| Affected roadmap tasks | SD-02-021, SD-06-005, SD-03-017, SD-07-018 |
| Required milestone | Before lifecycle/contract baseline; detailed end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

Bookings remain requested until the creator accepts; the current state list has no decline/expired state or scheduled acceptance expiry (`api/domains/marketplace/booking.ts:14-19,124-131,300-307`; audit AUD-003).

#### Problem or uncertainty

The response window, urgent work, reminders and recovery after no response are undefined. A proposed duration is not an approved rule.

#### Questions for discussion

1. What response window suits ordinary versus urgent requests and scheduled service starts?
2. Who receives reminders, how often, and what should expiry communicate to each party?
3. Can an expired request be reopened/reissued, with what price/availability checks and job implications?

#### Options and trade-offs

- Evaluate a 24-hour response window ending earlier where necessary before service start; requires scheduling/notification and clear expiry behaviour.
- Evaluate service-specific or explicit agreed deadlines; greater flexibility increases rule/UI complexity. Current indefinite requests avoid expiry work but do not resolve BR-08 expiration.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate a 24-hour creator response window that ends earlier when needed before the scheduled start. Treat this as a proposed duration, not an approved business rule.

#### Design implications

Booking states, deadline representation, reminders/jobs, API error/status, user expectations and time-boundary tests depend on approved windows.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-015 — Delivery approval and revision limits

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Business policy / delivery review |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner; Integration / Data / Frontend / QA / System Design |
| Related business requirements | BR-05, BR-06, BR-08 |
| Related audit findings | AUD-003, AUD-004 |
| Related ADRs | ADR-005, ADR-008 |
| Affected roadmap tasks | SD-02-021, SD-06-005, SD-06-007, SD-09-006 |
| Required milestone | Before lifecycle/financial acceptance; end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

Delivery permits approval or changes requested, with redelivery back into review; there are no review deadlines or unsuccessful escalation states in the audited lifecycle (`api/domains/marketplace/booking.ts:124-131`; audit Section 15).

#### Problem or uncertainty

Client non-response, revision acknowledgement, reminder frequency and escalation must be agreed. Silence is not approval or an automatic release instruction.

#### Questions for discussion

1. What period should clients have for reviewing delivery and what starts/resets that period?
2. What acknowledgement/deadline and revision limits apply to change requests, including multiple cycles?
3. What reminders and administrative escalation should follow non-response without assuming automatic approval or payment release?

#### Options and trade-offs

- Evaluate 72-hour delivery review and 24-hour revision-request acknowledgement, with reminders and escalation.
- Alternative agreed/per-service windows may suit variable work but must remain visible in accepted terms. Automatic approval/release is not assumed and would require explicit policy review.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate 72 hours for delivery review and 24 hours to acknowledge revision requests, reminders and administrative escalation after deadlines. Do not infer approval or release from client silence.

#### Design implications

Agreement terms, deadline/state handling, notifications, operator queues and financial release preconditions/tests need explicit timeout and non-response rules.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-016 — Cancellation, expiration and no-shows

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Business policy / unsuccessful bookings |
| Responsible stakeholder | Product owner / operations owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner; Integration / Data / Frontend / QA / System Design |
| Related business requirements | BR-05, BR-08 |
| Related audit findings | AUD-003, AUD-010 |
| Related ADRs | ADR-001, ADR-005 |
| Affected roadmap tasks | SD-03-017, SD-06-008, SD-06-009, SD-09-104 |
| Required milestone | Before exception design approval; end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

The booking transition table has only the positive/revision path; hired jobs and accepted applications are stored separately (`api/domains/marketplace/booking.ts:124-131`; `api/domains/marketplace/jobs.ts:257-262`). Cancellation, no-show and expiry resolution are missing (AUD-003).

#### Problem or uncertainty

Actor rights before/after acceptance and started work, evidence, payment effects and hired-job reopening need consistent policies.

#### Questions for discussion

1. Who may cancel at each stage, what reasons/notices are needed and how is work already started treated?
2. How are no-shows/expiration reported, evidenced, challenged and reviewed?
3. What financial consequences and job/application reopening outcomes follow each approved result?

#### Options and trade-offs

- Stage-dependent rules with reasons and reviewed no-show outcomes preserve context but need more explicit permissions/alternatives.
- A simpler common cancellation rule lowers complexity but still needs safeguards for accepted/in-progress work and alignment with refunds; no-show allegations should not automatically decide money.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Use stage-dependent cancellation rules, recorded reasons and reviewed no-show outcomes. Align payment and job recovery consequences with DEC-018 and DEC-009.

#### Design implications

Booking/financial states, dispute evidence, job consistency, notifications, permissions and negative/concurrent-path tests depend on agreed outcomes.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-017 — Dispute management

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Business policy / operational resolution |
| Responsible stakeholder | Product owner / operations owner; PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner / PM; Integration / Data / Frontend / QA / privacy owner / System Design |
| Related business requirements | BR-08, BR-10, BR-14 |
| Related audit findings | AUD-003, AUD-005, AUD-009 |
| Related ADRs | ADR-001, ADR-005, ADR-010 |
| Affected roadmap tasks | SD-03-019, SD-06-009, SD-06-022, SD-09-104 |
| Required milestone | Before dispute design approval; end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

Profile/portfolio reports can be reviewed, but these are not booking disputes; the booking API/state inventory lacks dispute/refund resolution (audit AUD-003/AUD-009; `api/domains/trust/verification.ts:301-380`; `api/domains/marketplace/booking.ts:124-131`).

#### Problem or uncertainty

Mandatory BR-08 needs a responsible resolution route, evidence controls and authority regardless of dashboard priority.

#### Questions for discussion

1. Who may open a booking dispute, within which stage/windows, and what evidence is acceptable/minimal?
2. Who reviews, resolves, escalates and handles conflicts of interest or an appropriate independent appeal?
3. Which outcomes may affect bookings, reviews, earnings and sandbox/outside-platform refunds, and who communicates them?

#### Options and trade-offs

- Authorised reviewer with recorded evidence/reasons and an independent appeal/escalation path improves accountability, with staffing/privacy cost.
- Founder/operator escalation may be proportionate for a small pilot if authority, conflicts, evidence access and response expectations are explicit; current profile reports are insufficient substitutes.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Assign an authorised reviewer, record evidence and resolution reasons, and permit appropriate independent appeal or escalation. Do not invent named staff or time commitments.

#### Design implications

Operational ownership, least-privilege evidence access, dispute APIs/data, refund authority, communications and acceptance depend on the approved process.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-028 — Booking agreement preservation

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Business rules / historical agreement integrity |
| Responsible stakeholder | Product owner; System Design / Data advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; System Design / Data / Integration / Frontend / QA |
| Related business requirements | BR-05, BR-08, BR-11 |
| Related audit findings | AUD-007, AUD-010, AUD-016 |
| Related ADRs | ADR-001, ADR-003, ADR-005 |
| Affected roadmap tasks | SD-06-004, SD-05-010, SD-07-004, SD-09-006 |
| Required milestone | Gate 1 agreement/data/contract assumptions; detailed end of Iteration 1; PM confirms dates/capacity |

#### Current behaviour

Booking terms preserve fee/currency/scope/rights/deadline and lock after acceptance, but direct booking passes the service title as scope instead of exact deliverables/description; jobs include deliverables (AUD-016; `api/domains/marketplace/booking.ts:47-54,284-297`; `api/routes/bookings.mjs:129-132`; `api/domains/marketplace/jobs.ts:250-251`).

#### Problem or uncertainty

Disputes and earnings need the accepted version rather than mutable service data. Amendment agreement and history rules are unspecified.

#### Questions for discussion

1. Which service/deliverable/price/commission/currency/date/rights/revision/cancellation terms must each party see and accept?
2. What timestamp/version evidence establishes acceptance, including direct versus job-based bookings?
3. How may terms change after acceptance and what explicit party consent/change history is needed?

#### Options and trade-offs

- Preserve a complete accepted agreement/version with explicit amendments: improves dispute/history evidence at modest data/UX cost.
- Referencing current service data is simpler but loses the accepted detail after edits/deletion; the audit identifies this as inadequate for direct bookings.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Preserve accepted service description, exact deliverables, price, commission, currency, delivery date, rights, revision/cancellation terms and acceptance timestamp. Require explicit agreement and retained history for subsequent amendments.

#### Design implications

PostgreSQL model/history, API schemas/concurrency, accept/amend UI, release/refund rules and agreement consistency tests depend on the approved content.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 12. Group D — Identity, Privacy and User Eligibility

6 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-003 — Identity verification model

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product / trust / privacy |
| Responsible stakeholder | Product owner / privacy owner; Integration contributes; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product/privacy owner; Integration / Data / Cloud / Frontend / QA / System Design |
| Related business requirements | BR-09, BR-14 |
| Related audit findings | AUD-005, AUD-009, AUD-011 |
| Related ADRs | ADR-006, ADR-010 |
| Affected roadmap tasks | SD-02-020, SD-03-009, SD-08-004, SD-08-012, SD-07-013 |
| Required milestone | Gate 1 privacy/boundaries; before identity implementation or real evidence collection; PM confirms dates/capacity |

#### Current behaviour

Personal verification checks an SA ID and age, retains legal name/DOB/masked number/hash, stores ID/selfie evidence for manual review and deletes documents at a decision (`api/domains/trust/verification.ts:206-220,235-298`). No established external verification provider is integrated in the audited adapter/API inventory.

#### Problem or uncertainty

The desired no-document-retention outcome is not met by temporary uploads. External verification versus an approved manual alternative, including whether temporary receipt/proxying is allowed, remains unresolved independently of BR-09 priority.

#### Questions for discussion

1. What assurance is needed and does no storage also prohibit temporary receipt, proxying, backups and provider copies?
2. Which verification outcomes/references and minimum personal fields may Rebook retain, and for what purposes?
3. If an external service is unaffordable/unavailable, is any manual alternative acceptable after privacy/retention assessment, and who approves exceptions and appeals?

#### Options and trade-offs

- Evaluate an established provider returning only necessary outcome/reference: reduces Rebook's document handling but needs provider/cost/privacy review.
- Manual review preserves existing workflow investment but requires explicit acceptable evidence, access, retention, cleanup and capacity arrangements; current behaviour is not automatically acceptable.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate an established provider permitting Rebook to retain only necessary outcome/reference. Any manual alternative requires agreed privacy and retention assessment. Select no provider; maintain mandatory BR-14 regardless of DEC-004.

#### Design implications

Identity/API trust boundaries, data minimisation, staff access, notices/third parties, onboarding failures, cost and privacy/security acceptance depend on the selected model.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-021 — Informal business eligibility

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product / trust / eligibility |
| Responsible stakeholder | Product owner / privacy owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / privacy owner; Integration / Data / Frontend / QA / System Design |
| Related business requirements | BR-03, BR-05, BR-09, BR-14 |
| Related audit findings | AUD-005 |
| Related ADRs | ADR-006, ADR-010 |
| Affected roadmap tasks | SD-02-020, SD-03-009, SD-08-004, SD-07-013 |
| Required milestone | Gate 1 trust/eligibility scope; PM confirms dates/capacity |

#### Current behaviour

Business verification requires a manager membership, the manager's identity check, registered name and a CIPC-format registration number plus evidence (`api/domains/trust/verification.ts:223-233`; `PRODUCT.md:25-29`).

#### Problem or uncertainty

Company-registration evidence may exclude legitimate intended township traders. Trading activity and management authority are different assurances from formal company registration.

#### Questions for discussion

1. May informal businesses without CIPC registration join/book, and what risks need proportionate verification?
2. What minimal evidence of actual trading and management authority is acceptable, who reviews it and what can be retained?
3. How should verification labels, appeals and changes in business management distinguish trading confirmation from registration?

#### Options and trade-offs

- Require formal registration for the cohort: simpler existing rule but narrows intended participation.
- Evaluate a separate informal-trading/authority route with clear assurance labels, privacy controls and reviewer capacity; no evidence type is pre-approved here.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate an alternative route using appropriate trading-activity and management-authority evidence. Distinguish formal company registration from trading-activity confirmation.

#### Design implications

Business eligibility, trust data/labels, contact/booking gates, reviewer workflow, retention and inclusion tests depend on product/privacy confirmation.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-022 — Individual client eligibility

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product scope / actor eligibility |
| Responsible stakeholder | Product owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Frontend / Integration / Data / QA / System Design |
| Related business requirements | BR-01, BR-03, BR-05, BR-14 |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | ADR-001, ADR-010 |
| Affected roadmap tasks | SD-02-012, SD-03-001, SD-06-001, SD-09-004 |
| Required milestone | Gate 1 actor/scope baseline; PM confirms dates/capacity |

#### Current behaviour

An individual client role and client-owned booking path exist alongside business-manager bookings (`api/domains/marketplace/booking.ts:96-99,150-154,236-244`; `PRODUCT.md:12-13`). Code support does not confirm the pilot cohort.

#### Problem or uncertainty

Whether individual clients are included, in what numbers and with which contact/identity gates and reporting remains a product decision.

#### Questions for discussion

1. Should the pilot include individual clients, and what participation limits or geographic rules apply?
2. Which contact/identity checks and booking/support obligations differ from business managers?
3. How should individual versus business activity be reported without exposing personal data?

#### Options and trade-offs

- Business-only pilot narrows support/measurement scope but would defer an existing supported actor path.
- Limited individual-client cohort tests the existing path with explicit verification, support and reporting boundaries.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Include a limited group of individual clients with appropriate contact verification and separate reporting, subject to product confirmation.

#### Design implications

Actor/use-case scope, signup/navigation, booking permissions, analytics categories and acceptance datasets depend on agreed eligibility.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-024 — Personal data lifecycle

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Mandatory privacy constraint / data lifecycle |
| Responsible stakeholder | Privacy/operator owner / product owner; Data / Cloud advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Privacy/operator owner / product owner; Data / Cloud / Integration / Frontend / QA / System Design |
| Related business requirements | BR-14, BR-09, BR-11 |
| Related audit findings | AUD-005, AUD-006, AUD-015 |
| Related ADRs | ADR-004, ADR-006, ADR-010, ADR-012, ADR-014 |
| Affected roadmap tasks | SD-02-022, SD-05-015, SD-05-027, SD-08-009, SD-08-010, SD-08-028, SD-09-105 |
| Required milestone | Gate 1 inventory constraints; before real personal-data collection; PM confirms dates/capacity |

#### Current behaviour

Code retains account/contact, identity metadata (including DOB and ID hash), evidence until review, originals/bookings/reviews and terms acceptance. No complete account closure, pending-evidence expiry or cross-store lifecycle was found (audit Sections 20/29; `api/domains/trust/verification.ts:218-220,235-298`). Fingerprints here include file/ID hashes, not evidence of a collected biometric fingerprint.

#### Problem or uncertainty

Collection purposes, access/correction/export/deletion, retention and backup/offline cleanup need approved rules per category; no legal duration can be inferred from the code.

#### Questions for discussion

1. For each category, what purpose/minimum fields, user access/correction/export and retention trigger/period are justified?
2. What must happen to identity documents, abandoned verification, DOB/hashes, originals, bookings/reviews/consent and backups on withdrawal, expiry or account closure?
3. Which offline caches/drafts are permitted, and how will shared devices, logout/account switching, expiration and sensitive-persistence exceptions be reviewed?

#### Options and trade-offs

- Approve a category-by-category lifecycle with explicit responsible owners and verification; preserves necessary records while limiting unnecessary retention.
- A broad delete-all/keep-all policy is simpler to state but fails to distinguish evidence, ownership/history and backup dependencies; retention conflicts need privacy/operational review rather than guessed legal periods.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish an approved lifecycle for every data category before collecting real personal data. Do not invent legal retention periods or certify POPIA compliance.

#### Design implications

Personal-data inventory, storage/database deletion/retention, consent/notices, access/export/correction APIs, offline cleanup, backups and privacy tests require the approved lifecycle.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-027 — Publishing review

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product behaviour / trust and moderation |
| Responsible stakeholder | Product owner / operations owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner; Frontend / Integration / Data / QA / privacy owner / System Design |
| Related business requirements | BR-02, BR-09, BR-14 |
| Related audit findings | AUD-005, AUD-009, AUD-020 |
| Related ADRs | ADR-006, ADR-010 |
| Affected roadmap tasks | SD-03-011, SD-02-020, SD-08-002, SD-07-007 |
| Required milestone | Gate 1 trust/publication scope; PM confirms dates/capacity |

#### Current behaviour

Publication requires permission and publishes a separate copy; optional creator review uses configured reviewer IDs, separate from identity/admin checks (`api/domains/creators/hub.ts:180-194,356-377`; `api/config.mjs:21-22`; `api/routes/creator-review.mjs:39-45`).

#### Problem or uncertainty

Whether every submission needs additional review, who staffs it and what an identity badge versus quality review means is unresolved.

#### Questions for discussion

1. Should verified creators publish with consent or must every creator/submission pass an additional review?
2. What may reviewers assess, what evidence is retained and how are reports/removal/republication/appeals handled?
3. How should public claims distinguish identity/trading checks from creative quality assessment?

#### Options and trade-offs

- Verified-creator publication with explicit consent and report-based moderation reduces queue delay but needs effective reports/appeals.
- Additional manual approval can review specific risks but increases staffing, private evidence and potential exclusion; existing flag is not automatic pilot policy.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate verified-creator publication with explicit consent, report-based moderation and appropriate appeal. Distinguish identity verification from creative quality assessment.

#### Design implications

Publication permissions/queues, consent/private copies, reports/reviewer roles, truthful badges, retention and moderation tests depend on scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-030 — Privacy and operational responsibility

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Organisational responsibility / privacy |
| Responsible stakeholder | Founders / privacy/operator owner; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Founders / privacy/operator owner; product owner / Cloud / Data / Integration / QA / System Design |
| Related business requirements | BR-14 |
| Related audit findings | AUD-005, AUD-006, AUD-013, AUD-021 |
| Related ADRs | ADR-006, ADR-009, ADR-011, ADR-012 |
| Affected roadmap tasks | SD-08-009, SD-08-012, SD-08-013, SD-09-016 |
| Required milestone | Gate 1 personal-data inventory review; before collection/provider commitment; PM confirms dates/capacity |

#### Current behaviour

Demo terms leave production operator/contact details pending; code contains identity/media/AI processing and configured foreign hosting, but organisational/provider agreements are not established by repository content (`docs/rebook/terms-and-conditions.md`; `render.yaml:7-14`; audit Sections 20/32).

#### Problem or uncertainty

Named privacy, third-party/cross-border, incident, backup and user-communication responsibilities need confirmation before real onboarding; technical controls are not legal certification.

#### Questions for discussion

1. Who is the responsible privacy/operator contact and who owns backups, incidents and participant communications?
2. Which purposes/notices/provider agreements and hosting/data locations require an appropriate privacy review?
3. Who reviews cross-border processing, authorises collection/sharing and handles user access/correction/deletion and incident escalation?

#### Options and trade-offs

- Assign accountable operator/privacy and technical backup roles with documented review/communication paths proportionate to the pilot.
- Distribute tasks across leads only with clear escalation/backup ownership; otherwise organisational gaps remain even with functioning code.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Assign named responsibilities and require an appropriate privacy review before onboarding actual participants. Do not invent contacts, agreements or legal conclusions.

#### Design implications

Personal-data inventory, notices/third parties, privileged access, incident/backup operations and Gate 1/Gate 2 privacy acceptance require responsible authority.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 13. Group E — Infrastructure, Budget and Operations

7 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-010 — Messaging budget

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Budget / essential delivery |
| Responsible stakeholder | Founders; Integration / Cloud advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Founders; Integration / Cloud / QA / Frontend / System Design |
| Related business requirements | BR-01, BR-05, BR-12 |
| Related audit findings | AUD-001, AUD-002 |
| Related ADRs | ADR-007 |
| Affected roadmap tasks | SD-02-004, SD-04-010, SD-07-013, SD-08-023 |
| Required milestone | Gate 1 feasibility; before delivery integration commitments; PM confirms dates/capacity |

#### Current behaviour

Email/password and Google sign-in exist; phone is a later contact check. Messenger exposes email/phone delivery but only logs codes (`api/routes/auth.mjs:32-68`; `api/adapters/messaging.ts:6-24`). WhatsApp and operational delivery are not implemented in the audit.

#### Problem or uncertainty

Ordinary onboarding requires real contact delivery. An email-only path does not satisfy phone registration BR-01, and an interface/log entry is not sent SMS/email.

#### Questions for discussion

1. What verification and booking message volumes, retries and fallback channels should be costed?
2. What monthly cap, payer, approval threshold and over-budget escalation apply?
3. Which essential messages must remain deliverable if a channel/provider or budget limit fails?

#### Options and trade-offs

- Evaluate SMS plus email with documented volumes/fallback: supports essential delivery but needs affordable limits and integration.
- A restricted channel plan may lower spend but must still satisfy BR-01/05; logging/demo codes are development behaviour only.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Estimate verification codes, booking messages and retries; agree a monthly spending cap and escalation. Do not assume email-only registration meets BR-01 or select a provider.

#### Design implications

Phone onboarding/contact API, delivery retries/status, rate/cost limits, operations and integration acceptance require the approved budget/channel boundary.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-011 — Hosting and infrastructure costs

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Budget / infrastructure |
| Responsible stakeholder | Founders; Cloud advises; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Founders; Cloud / Data / Integration / QA / System Design |
| Related business requirements | BR-14 |
| Related audit findings | AUD-006, AUD-013, AUD-017 |
| Related ADRs | ADR-004, ADR-009, ADR-011, ADR-012 |
| Affected roadmap tasks | SD-08-016, SD-08-023, SD-04-050 |
| Required milestone | Gate 1 feasibility; before provisioning; PM confirms dates/capacity |

#### Current behaviour

Render declares a starter service, persistent disk and Frankfurt region, while Vercel forwards to a configured backend; these are configuration, not verified deployed resources or current pricing (`render.yaml:3-14`; `vercel.json:4-11`; audit AUD-013).

#### Problem or uncertainty

The approved PostgreSQL engine adds hosting/recovery needs but approves no provider, region or spend. Media transfer, backups and observability may exceed near-zero budget assumptions.

#### Questions for discussion

1. What budget ceiling, account ownership and expenditure approval process cover web/API/PostgreSQL/media/backups/monitoring/data transfer?
2. Which free-tier constraints and costed fallback would be acceptable if limits or service availability change?
3. Which geography, retention, reliability and storage-volume assumptions must Cloud evaluate before commitments?

#### Options and trade-offs

- Evaluate free-tier-compatible options against persistence, data location and recovery needs; limits require verification.
- Prepare a costed fallback for founder review rather than treating configured paid hosting or PostgreSQL approval as spending authorisation.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate free-tier infrastructure and a costed fallback covering web, API, approved PostgreSQL, media, backups, monitoring and transfer. Quote no unverified current provider prices.

#### Design implications

Hosting/storage boundaries, recovery, media quotas, third-party privacy, capacity/cost controls and provisioning ownership depend on budget and regional review.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-025 — Operational ownership

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Operations / responsibility |
| Responsible stakeholder | PM / Cloud lead / founders; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | PM / Cloud / founders; operations owner / Data / Integration / QA / System Design |
| Related business requirements | BR-08, BR-10, BR-14 |
| Related audit findings | AUD-006, AUD-009, AUD-013 |
| Related ADRs | ADR-009, ADR-011, ADR-012 |
| Affected roadmap tasks | SD-09-016, SD-08-019, SD-08-021, SD-09-108 |
| Required milestone | Gate 1 responsibility agreement; before provisioning/operational handoff; PM confirms dates/capacity |

#### Current behaviour

Deployment configuration and application queues exist, but repository evidence does not establish named support/backup/incident owners or operational service hours (audit Sections 22/31/32; `render.yaml:3-14`).

#### Problem or uncertainty

A small pilot still needs someone authorised to respond to failed onboarding, disputes, outages, delivery failures and recovery; nine workstreams do not imply nine staffed on-call services.

#### Questions for discussion

1. What pilot support hours, primary/backup owners and escalation contacts are feasible for the part-time team?
2. Who may pause a service, handle a dispute, restore data or communicate an interruption?
3. How are responsibilities handed over and capacity/absence conflicts escalated?

#### Options and trade-offs

- Define a small shared operations rota with primary/backup roles and escalation matching working hours.
- Centralise selected duties in an agreed operator if capacity permits; avoid unowned tasks or unsupported 24-hour commitments.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish pilot support hours, primary and backup owners, incident escalation and service-interruption procedures. Confirm people through PM/operations rather than assigning them here.

#### Design implications

Monitoring/alerts, admin permissions, incident/recovery runbooks, notifications, handover and Gate 2 acceptance depend on ownership.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-031 — Backup and recovery objectives

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P0 — proposed |
| Decision category | Technical evaluation / recoverability |
| Responsible stakeholder | Cloud / Data / QA leads propose; PM/operator approves; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Cloud / Data / QA propose; PM/operator approves; Integration / System Design |
| Related business requirements | BR-14 |
| Related audit findings | AUD-006, AUD-013 |
| Related ADRs | ADR-003, ADR-004, ADR-012 |
| Affected roadmap tasks | SD-08-020, SD-08-021, SD-08-022, SD-09-013 |
| Required milestone | Gate 1 recovery assumptions; before deployment; verify by Gate 2; PM confirms dates/capacity |

#### Current behaviour

SQLite and uploads share the configured data location; no demonstrated coordinated backup/restore job or drill is present (`api/config.mjs:18-28`; `api/adapters/storage.ts:18-35`; audit AUD-006). PostgreSQL is the approved target, not the current runtime.

#### Problem or uncertainty

Acceptable data loss, recovery duration, ownership, media consistency and backup protection/retention must inform intervals and infrastructure, not follow an assumed schedule.

#### Questions for discussion

1. What data loss and service recovery duration are acceptable during pilot working hours?
2. Which PostgreSQL/media/metadata copies, consistency checks, encryption/access, retention and restore location are needed?
3. Who runs and verifies recovery, with which isolated drill evidence before Gate 2 and escalation for failure?

#### Options and trade-offs

- Set objectives first, then evaluate engine/media backup approaches against budget and restore feasibility.
- Choosing intervals or a managed backup feature before objectives may be cheaper to plan but does not prove recoverability or include associated media.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Agree recovery objectives before selecting backup intervals, and require tested recovery of PostgreSQL plus associated media before Gate 2. Approve no RPO/RTO numbers or provider here.

#### Design implications

Backup infrastructure/cost, database/media consistency, retention/privacy, restoration/rollback procedures and QA drills depend on objectives and owners.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-032 — Deployment and environment verification

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P0 — proposed |
| Decision category | Technical evaluation / deployment facts |
| Responsible stakeholder | Cloud lead; Integration for OAuth/provider settings; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Cloud; Integration for OAuth/providers; Data / QA / System Design |
| Related business requirements | BR-14 |
| Related audit findings | AUD-006, AUD-013, AUD-015 |
| Related ADRs | ADR-009, ADR-010, ADR-012 |
| Affected roadmap tasks | SD-08-015, SD-08-016, SD-08-017, SD-09-108 |
| Required milestone | Gate 1 feasibility constraints; before integration/deployment validation; PM confirms dates/capacity |

#### Current behaviour

README describes Vercel/Render; repository configs declare routing, disk and a health endpoint. Deployment, actual flags/origins and provider settings were not checked (`README.md`; `render.yaml:3-14`; `vercel.json:4-11`; audit Section 22).

#### Problem or uncertainty

Configuration must be distinguished from a deployed resource. PostgreSQL target hosting, staging separation and authorised verification access remain undecided.

#### Questions for discussion

1. What is actually deployed, under which accounts/environments, and who is authorised to verify it?
2. How should development/staging/production separate data/storage/secrets and provider/OAuth origins?
3. What safe evidence, health/smoke checks and rollback/configuration ownership are needed without exposing credentials?

#### Options and trade-offs

- Authorised read-only configuration review followed by separately approved isolated deployment checks establishes facts before changes.
- Retaining documented assumptions avoids access work temporarily but cannot establish deployment or pilot readiness.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Confirm the existing deployed environment and plan development/staging/production separation. Record approved verification responsibility and evidence without credentials; do not access infrastructure in this assignment.

#### Design implications

Hosting/security boundaries, origins/callbacks, environment data isolation, CI/release and operational acceptance depend on actual facts and allowed verification.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-033 — Isolated testing environment

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / QA environment |
| Responsible stakeholder | QA / Cloud leads; PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | QA / Cloud / PM; Data / Integration / Frontend / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-015 |
| Related ADRs | ADR-009, ADR-012, ADR-015, ADR-016, ADR-017 |
| Affected roadmap tasks | SD-09-003, SD-09-020, SD-09-118, SD-09-122 |
| Required milestone | Before any runtime verification; evidence required by Gate 2; PM confirms dates/capacity |

#### Current behaviour

Unit/HTTP fixtures and browser server configuration exist; Playwright writes artifacts and starts a seeded server (`tests/helpers/fixtures.mjs:12-49`; `tests/e2e/playwright.config.ts:5-28`; audit Section 21). Existing sources were not executed in the audit or here.

#### Problem or uncertainty

QA needs approved isolated data/storage, provider sandboxes, reset procedures and access; production/personal data or a shared development database should not be implicit test fixtures.

#### Questions for discussion

1. Which isolated local/CI/staging resources and disposable data are authorised for each test layer?
2. How will PostgreSQL, files, provider sandbox accounts, deterministic seed/reset and artifacts stay separate from real participants?
3. Who owns verification access, cleanup, failures and evidence retention?

#### Options and trade-offs

- Reproducible isolated local/CI fixtures with separate storage/provider sandboxes reduce contamination and facilitate replay.
- A shared QA environment may support cross-device work but requires ownership/reset scheduling and privacy controls; it cannot replace deterministic tests.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Use isolated test data, separate storage and provider sandboxes; define reset procedures and verification access. This document executes no tests or resets.

#### Design implications

Testing strategy, CI database parity, contract/E2E/PWA/restore fixtures, secret access and result credibility depend on environment approval.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-043 — Local development environment

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / developer environment |
| Responsible stakeholder | Technical leads evaluate/recommend; PM coordinates support/capacity; approval via DEC-035; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Cloud / Data / Integration / Frontend / QA / System Design; PM coordinates support/capacity |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | ADR-003, ADR-015, ADR-017 |
| Affected roadmap tasks | SD-04-048, SD-08-026, SD-09-118 |
| Required milestone | Gate 1 supporting recommendation; before dependent onboarding; PM confirms dates/capacity |

#### Current behaviour

Node 24/npm scripts start API/Vite and seed demo data; the repository Dockerfile is a deployment build, not proof of approved Compose development orchestration (`package.json:5-20`; `scripts/dev.mjs:6-32`; `Dockerfile:4-21`; roadmap Section 2.5). SQLite is still implemented; PostgreSQL target engine is now approved.

#### Problem or uncertainty

Developer OS/hardware/support, application host/container mix and reproducible local PostgreSQL need lead/PM feedback. Docker/Compose configuration and version are not approved by engine selection.

#### Questions for discussion

1. What Windows/WSL/Linux constraints and tooling support do the developers have?
2. Should PostgreSQL run in Docker Compose locally, and which application services should stay host-based versus containerised?
3. What ports/env templates/persistence/health/startup/shutdown/seeding/troubleshooting and clean setup evidence are required?

#### Options and trade-offs

- Evaluate Docker Compose for PostgreSQL with host-run app: isolates the DB while retaining existing fast workflows.
- A fuller container workflow may improve consistency but adds resources/portability complexity; host-based alternatives need equivalent reproducibility and supported OS guidance.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate local PostgreSQL through Docker Compose, support Windows with WSL and Linux, and compare host/container application workflows. Docker adoption remains pending technical confirmation.

#### Design implications

Development/CI database parity, setup/run/seed automation, secret/data separation, onboarding ownership and reproducibility tests depend on the approved approach.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 14. Group F — Product Behaviour and Integrations

11 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-013 — Minimum administration capabilities

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product behaviour / operations |
| Responsible stakeholder | Product owner / operations owner; PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner / PM; Integration / Frontend / Data / Cloud / QA / System Design |
| Related business requirements | BR-08, BR-09, BR-10, BR-14 |
| Related audit findings | AUD-003, AUD-005, AUD-009 |
| Related ADRs | ADR-001, ADR-006, ADR-010 |
| Affected roadmap tasks | SD-03-021, SD-06-009, SD-08-003, SD-09-104 |
| Required milestone | Gate 1 operational scope; before dependent implementation; PM confirms dates/capacity |

#### Current behaviour

Trust/report/course review surfaces exist; global booking oversight, disputes/refunds and a regular admin-provisioning path are absent in the audit (`api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; audit AUD-009). Creator-reviewer grants differ from global admin.

#### Problem or uncertainty

Required operational intervention under BR-08 persists independently of BR-10's priority. Exact minimum tools, staff access, reports/refund decisions and audit evidence need definition.

#### Questions for discussion

1. Which booking, verification, report, dispute and refund tasks must operators perform during the pilot?
2. Which roles may view evidence, intervene or approve outcomes, and which controls avoid self-review/conflicts?
3. What manual steps are acceptable with a recorded decision trail and accessible user support?

#### Options and trade-offs

- Define a small controlled administrative surface for essential tasks; adds explicit permissions and history requirements.
- Use documented manual support for selected tasks only where secure access/auditability and mandatory BR-08 outcomes remain demonstrable; current gaps cannot be assumed resolved.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Define minimum operational tools for booking oversight, verification, reports, disputes and refund decisions. Resolve scope with DEC-005/017/037 rather than treating a full dashboard as automatically required.

#### Design implications

Administration APIs/UI, permissions, evidence access, audit data, staffing and operational acceptance depend on the confirmed minimum.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-020 — Media formats and storage limits

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product behaviour / media feasibility |
| Responsible stakeholder | Product owner; Frontend / Integration / Cloud advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Frontend / Integration / Cloud / Data / QA / System Design |
| Related business requirements | BR-01, BR-02, BR-05, BR-14 |
| Related audit findings | AUD-006, AUD-017, AUD-020 |
| Related ADRs | ADR-004, ADR-018 |
| Affected roadmap tasks | SD-02-031, SD-04-050, SD-07-012, SD-08-030, SD-09-121 |
| Required milestone | Gate 1 assumptions; before upload contracts/implementation; PM confirms dates/capacity |

#### Current behaviour

Code limits assets to 5 MiB and each Vault to 50 MiB/100 files, with image-based public portfolios (`api/domains/vault/vault.ts:6-9,118-124`; `api/domains/creators/hub.ts:237-241`). PRODUCT.md calls this 5 MB, a less precise unit description.

#### Problem or uncertainty

Representative photography/video/audio workloads, private original versus public preview needs, mobile data and affordable quotas are unvalidated. Hosting video/audio is not approved.

#### Questions for discussion

1. What formats, typical/maximum sizes and per-account volumes occur in representative pilot work?
2. Which limits and transformations should differ for private originals, previews and delivered work, and what happens at quota?
3. Is video/audio required or can previews/external delivery arrangements meet scope after consent/access review, and what bandwidth budget is feasible?

#### Options and trade-offs

- Keep small raster-image previews and separately evaluate private originals/deliverables: may reduce mobile cost but needs explicit export and delivery limits.
- Support larger/video/audio media only if workflow demand, ownership/access, recovery, storage/transfer cost and device feasibility justify it.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish realistic media requirements from representative workloads, separate portfolio previews from private originals and evaluate the current 5 MiB cap (often described as 5 MB). Assume no video/audio hosting approval.

#### Design implications

Media APIs/limits, derivative/storage design, ownership/consent, uploads/exports, mobile performance and backup/cost acceptance depend on scope and samples.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-023 — Analytics definitions

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product behaviour / measurement |
| Responsible stakeholder | Product owner / PM; Data Engineering proposes; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / PM; Data / QA / privacy owner / System Design |
| Related business requirements | BR-13, BR-14 |
| Related audit findings | AUD-018 |
| Related ADRs | ADR-011 |
| Affected roadmap tasks | SD-05-014, SD-02-019, SD-09-014, SD-09-109 |
| Required milestone | Gate 1 measurement scope; before event contracts/implementation; PM confirms dates/capacity |

#### Current behaviour

Pilot metrics are unresolved in the proposal; no dedicated funnel/repeat/dispute event implementation was found (audit AUD-018; `docs/rebook/pilot-proposal.md:52-64`). Existing counts and fictional seeds do not establish conversion measurement.

#### Problem or uncertainty

Definitions, denominators, timestamps/cohorts, reporting purpose/cadence and exclusion of demo data need agreement independently of DEC-006's priority.

#### Questions for discussion

1. How are requests, completed bookings, conversion, repeat clients, time to first booking and disputes defined, including time windows and exclusions?
2. Who receives which aggregate reports and would weekly reporting meet pilot learning needs?
3. Which minimum events/data and anonymous or aggregated outputs are sufficient, with what retention/access limits?

#### Options and trade-offs

- Define a small weekly aggregate report from agreed events/records; reduces instrumentation and personal-data exposure.
- More detailed funnel/event tracking may explain drop-off but adds purpose, retention, cost and interpretation obligations; avoid collecting without defined questions.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish consistent definitions for the six requested measures, evaluate weekly reporting and exclude fictional/demo data. Do not approve BR-13 elevation by defining metrics.

#### Design implications

Event/data requirements, timestamp semantics, aggregates, reporting permissions, seed exclusions and metric tests depend on definitions.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-029 — AI permissions and usage

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Product behaviour / AI governance |
| Responsible stakeholder | Product owner / privacy owner / founders; Integration advises; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / privacy owner / founders for cost; Integration / Cloud / Frontend / QA / System Design |
| Related business requirements | BR-04, BR-14 |
| Related audit findings | AUD-021 |
| Related ADRs | ADR-001, ADR-002 |
| Affected roadmap tasks | SD-04-012, SD-07-015, SD-08-013, SD-09-009 |
| Required milestone | Gate 1 boundary/cost assumptions; before enabling provider processing; PM confirms dates/capacity |

#### Current behaviour

Studio has draft approval/template fallback; matching can send free text/public profile/review context and display generated reasons, while opted-in private review video has another provider path (audit AUD-021; `api/domains/marketplace/matching.ts:171-194,240-255`; `api/routes/creator-review.mjs:106-120`).

#### Problem or uncertainty

Advisory matching reasons, published drafts and private evidence have different approval/sharing needs. Cost/quotas/notice and unavailable-provider behaviour require confirmation.

#### Questions for discussion

1. Which information may be sent for each AI use, with what user notice/consent and provider/privacy review?
2. What human approval is required for advisory recommendations versus content approved for use/publication?
3. What quotas/cost limits and fallback/error behaviour are acceptable, while preventing AI from controlling prices, settlement or payouts?

#### Options and trade-offs

- Retain deterministic/template paths without provider processing: lower sharing/cost but less generative help.
- Enable approved optional AI uses with minimised inputs, human control, limits and fallback; schema validity alone cannot guarantee factual reasons.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Require human approval, appropriate sharing boundaries, cost limits and fallback; distinguish advice from approved content. AI must never control pricing or payouts. No model/provider use is newly approved.

#### Design implications

Prompt/provider contracts, permission/consent UI, minimisation/third parties, quota observability and no-AI/advisory tests depend on the allowed use.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-036 — Notification events and channels

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product behaviour / messaging integration |
| Responsible stakeholder | Product owner / operations owner; Integration / Cloud advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner; Integration / Cloud / Frontend / Data / QA / System Design |
| Related business requirements | BR-01, BR-05, BR-08, BR-12 |
| Related audit findings | AUD-002, AUD-003 |
| Related ADRs | ADR-007, ADR-008 |
| Affected roadmap tasks | SD-04-010, SD-06-006, SD-07-016, SD-09-102 |
| Required milestone | Gate 1 contracts/feasibility; before notification implementation; PM confirms dates/capacity |

#### Current behaviour

The messenger abstraction supports email/phone and defaults to logging contact codes; no operational booking-notification delivery or WhatsApp provider exists in the audited inventory (`api/adapters/messaging.ts:6-24`; audit Sections 13/25).

#### Problem or uncertainty

Essential verification/booking events, recipients, timeliness, fallback/status/retry and privacy must be distinguished from optional WhatsApp and proposed browser push.

#### Questions for discussion

1. Which verification/request/accept/decline/expiry/delivery/revision/dispute events need delivery, to whom and through which initial channels?
2. What user-visible pending/failed delivery state, retry/fallback and operator escalation is required?
3. What message content/preferences and retention minimise personal information while preserving essential communications?

#### Options and trade-offs

- Evaluate SMS/email first under approved budget and operational failure rules.
- WhatsApp remains BR-12 COULD and NOT IMPLEMENTED; browser push is separate DEC-042. Neither an interface nor logs provide operational delivery.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Prioritise verification, booking requests, acceptance/decline, expiration, delivery, revision requests and disputes; evaluate SMS/email first. Keep WhatsApp COULD and browser push separately proposed.

#### Design implications

Notification contracts/outbox-attempt evaluation, contact gates, UI delivery status, privacy/cost, operations and failure tests depend on agreed events/channels.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-037 — Account recovery and privileged access

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Product behaviour / security and operations |
| Responsible stakeholder | Product owner / operations owner; Integration / Cloud / QA advise; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner / operations owner; Integration / Cloud / Frontend / QA / System Design |
| Related business requirements | BR-01, BR-10, BR-14 |
| Related audit findings | AUD-001, AUD-009 |
| Related ADRs | ADR-010 |
| Affected roadmap tasks | SD-08-001, SD-08-003, SD-07-006, SD-09-008 |
| Required milestone | Gate 1 auth/admin scope; before account/privileged implementation; PM confirms dates/capacity |

#### Current behaviour

Email/password/Google login and current-session logout exist, with hashed session tokens; the audit found no complete recovery/contact-correction or ordinary admin provisioning/revocation journey (`api/routes/auth.mjs:32-83`; `api/domains/accounts/accounts.ts:140-145,226-239`; audit Sections 14/29).

#### Problem or uncertainty

Recovery assurance, session invalidation and controlled staff grant/removal need confirmation without relying on fictional demo admins or reviewer configuration as a complete access process.

#### Questions for discussion

1. How should users recover access or correct contacts, and which evidence/verification is appropriate?
2. When must sessions be revoked after recovery/contact change or suspected compromise?
3. Who provisions/reviews/removes staff/admin/reviewer access and records approvals/emergency removal?

#### Options and trade-offs

- Define verified recovery/contact correction plus audited staff provisioning/revocation with least privilege.
- Manual support may be an initial route if authority/evidence and anti-impersonation safeguards are approved; demo login is not operational recovery or administration.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Define approved recovery, contact correction, session revocation, staff provisioning and access removal procedures.

#### Design implications

Auth/session contracts, roles/grants UI, recovery data/notifications, audit/privacy controls and permission/recovery tests depend on the approved process.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-040 — Browser and device support

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / mobile acceptance |
| Responsible stakeholder | Frontend/QA leads recommend; product owner agrees acceptance; PM coordinates devices; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Frontend / QA with product acceptance; PM coordinates devices; Cloud / Integration / System Design |
| Related business requirements | BR-01, BR-02 |
| Related audit findings | AUD-012, AUD-015, AUD-017 |
| Related ADRs | ADR-013, ADR-016 |
| Affected roadmap tasks | SD-02-028, SD-04-045, SD-09-011, SD-09-119 |
| Required milestone | Gate 1 objectives/support assumptions; device evidence before Gate 2; PM confirms dates/capacity |

#### Current behaviour

Playwright emulates Pixel 7 at 390×844 in Chromium; this is browser simulation rather than physical-device evidence (`tests/e2e/playwright.config.ts:5-28`). No measured device/browser matrix or accessibility/performance results were established in the audit.

#### Problem or uncertainty

Budget Android, OS/browser versions, mobile data, memory limits and installed/PWA restrictions need acceptance scope and independent-device access.

#### Questions for discussion

1. Which representative budget Android devices/OS/browsers and normal/installed modes should be supported?
2. How can physical devices access an approved environment over mobile data independently of USB or a developer's machine?
3. What compatibility/degradation, slow-network, low-memory and accessibility evidence is necessary, without inventing performance targets?

#### Options and trade-offs

- Agree a small representative physical-device matrix plus responsive automation; proportionate but cannot claim every browser.
- A broader matrix increases confidence/cost and support effort; select by real participant devices and include unsupported-feature fallbacks.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Identify a minimum supported device matrix and require real budget Android testing over mobile data independently of USB/development-machine connections.

#### Design implications

Mobile/PWA/browser architecture, support guidance, QA environments, accessibility/performance methods and Gate 2 evidence depend on the agreed matrix.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-041 — Offline synchronisation and conflicts

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / consistency and recovery |
| Responsible stakeholder | Product owner agrees user outcomes; Frontend/Data/Integration leads evaluate; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Frontend / Data / Integration; product user outcomes / QA / Cloud / privacy owner / System Design |
| Related business requirements | BR-05, BR-06, BR-14 |
| Related audit findings | AUD-007, AUD-010, AUD-016 |
| Related ADRs | ADR-014 |
| Affected roadmap tasks | SD-03-027, SD-05-024, SD-05-025, SD-06-109, SD-07-020, SD-09-120 |
| Required milestone | End of Iteration 1 details where needed; before dependent contracts/implementation; PM confirms dates/capacity |

#### Current behaviour

Current APIs operate on server state; the audit identifies unconditional booking saves and related-write/upload coordination gaps, not an implemented offline sync protocol (`api/domains/marketplace/store.ts:10-16`; `api/routes/bookings.mjs:174-187`; audit AUD-010).

#### Problem or uncertainty

Draft conflicts, stale agreements, lost acknowledgements and retries must not overwrite work or create duplicate authoritative transactions.

#### Questions for discussion

1. How should local and server drafts/versions be compared and conflicts presented without discarding either copy?
2. Which operations may retry, with what identifiers/status checks/expiry and user confirmation after reconnect?
3. How are account/session/version changes, partial success and irrecoverable failures explained and recovered?

#### Options and trade-offs

- Preserve conflicting drafts and ask users to choose/review: safer meaning and ownership, with extra UI/state handling.
- Automatic merging may suit limited text cases only after explicit rules; silent last-write-wins or blind transaction replay risks lost work and duplicates.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Preserve conflicts until the user selects an outcome; prevent silent overwrites and duplicate authoritative actions. Require reconnect and explicit confirmation where appropriate.

#### Design implications

Sync identifiers/versioning, idempotency/concurrency, transaction authority, draft UI/privacy cleanup and failure tests need agreed rules.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-042 — Browser push notifications

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P3 — proposed |
| Decision category | Technical evaluation / optional notification channel |
| Responsible stakeholder | Product owner approves scope; Integration/Frontend/Cloud evaluate; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner; Frontend / Integration / Cloud / QA / privacy owner / System Design |
| Related business requirements | BR-05, BR-12, BR-14 |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | ADR-007, ADR-013 |
| Affected roadmap tasks | SD-04-046, SD-07-013, SD-09-119 |
| Required milestone | Before optional push design commitment; must not delay mandatory Gate 1 contracts; PM confirms dates/capacity |

#### Current behaviour

SMS/email interfaces with development logging exist; no browser push implementation is established by the audited integrations. Roadmap DEC-042 proposes push separately from WhatsApp and essential delivery (`api/adapters/messaging.ts:6-24`; audit Section 13; roadmap Section 9.1).

#### Problem or uncertainty

User demand, permission/support/privacy, subscriptions and delivery limitations need evaluation. Optional push cannot stand in for mandatory essential-event delivery without approved evidence.

#### Questions for discussion

1. Which user need would push solve beyond approved essential channels, and is it needed for this pilot?
2. What browsers/OS/install/permission restrictions, opt-in/revocation and shared-device subscription cleanup must be verified?
3. What delivery/fallback, cost and privacy obligations would justify inclusion?

#### Options and trade-offs

- Keep push optional pending demand/support evaluation; rely on approved essential channels.
- Evaluate opt-in push as a supplementary channel with fallback; assume neither universal availability nor approval of a provider.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Treat browser push as optional until demand, privacy, support and delivery needs are confirmed. This is not an approved DEFERRED outcome or a change to BR-12 COULD.

#### Design implications

Notification permission/subscription data, PWA/provider boundaries, cleanup, fallback operations and device tests depend on a later scope decision.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-050 — Media upload recovery

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / media reliability |
| Responsible stakeholder | Product owner agrees recovery outcomes; Frontend/Integration/Data/Cloud evaluate; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner user outcomes; Frontend / Integration / Data / Cloud / QA / privacy owner / System Design |
| Related business requirements | BR-02, BR-05, BR-14 |
| Related audit findings | AUD-010, AUD-017 |
| Related ADRs | ADR-004, ADR-014, ADR-018 |
| Affected roadmap tasks | SD-03-029, SD-04-038, SD-07-022, SD-09-121 |
| Required milestone | Before upload contracts/implementation; Gate 1 feasibility, rolling details; PM confirms dates/capacity |

#### Current behaviour

Current upload handlers read a bounded body and save assets; delivery awaits upload before storing a booking, without a documented resumable session protocol (audit AUD-010/AUD-017; `api/routes/vault.mjs:8-20`; `api/routes/bookings.mjs:174-187`).

#### Problem or uncertainty

Progress/cancel/retry/resume, duplicate/integrity detection and incomplete upload expiry must suit data costs, privacy and storage limits, not merely a faster network.

#### Questions for discussion

1. What recovery behaviour is needed after dropped connections, reopening, cancellation or lost acknowledgement?
2. Which resumable/checkpoint/integrity/duplicate guarantees are feasible for representative media and storage budget?
3. What incomplete/local upload expiry, cleanup and user visibility prevent silent data loss or private-media leakage?

#### Options and trade-offs

- Explicit progress/cancel/retry with clear integrity/status may be sufficient for small assets.
- Resumable transfer can reduce repeated data for large files but adds server/session/expiry complexity and privacy/storage obligations; evaluate before selecting a protocol/provider.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate progress, cancellation, retries, duplicate prevention, resumable transfers and incomplete-upload expiration.

#### Design implications

Upload contracts/storage metadata, local privacy, media lifecycle, API idempotency, costs and real-device interruption tests depend on approved recovery requirements.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-051 — Localisation

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P2 — proposed |
| Decision category | Product behaviour / regional conventions |
| Responsible stakeholder | Product owner approves product scope; technical leads recommend representations; PM coordinates; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Product owner scope; Frontend / Data / Integration / QA / System Design |
| Related business requirements | BR-01, BR-02, BR-03, BR-06, BR-11 |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | ADR-003, ADR-005 |
| Affected roadmap tasks | SD-02-030, SD-06-014, SD-07-005, SD-09-007 |
| Required milestone | Gate 1 supporting scope/representation assumptions; before affected contracts; PM confirms dates/capacity |

#### Current behaviour

Services/fees use cent fields and ZAR; money/date helpers format rand/en-ZA dates but dateTime relies on the browser locale/timezone context (`api/domains/marketplace/booking.ts:47-54,166-185`; `web/src/lib/format.ts:1-26`). South African contact validation exists (`api/domains/trust/checks.ts`).

#### Problem or uncertainty

Storage/presentation timezone, rounding/phone normalisation, accessible dates and township/service area representation need consistent contracts; additional languages are not approved.

#### Questions for discussion

1. Which currency/rounding and timestamp storage versus Africa/Johannesburg user-facing conventions should be standardised?
2. How should South African/international phone numbers, dates/times, addresses and township/service areas be normalised/presented?
3. What accessible plain-language baseline is needed, and which multilingual enhancements are future considerations rather than pilot commitments?

#### Options and trade-offs

- Use consistent ZAR integer-cent calculations, explicit timestamp/timezone conventions and SA phone/area formatting with plain language.
- Additional languages can be designed for later extensibility, but introduce translation/content/testing obligations only after scope approval.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend ZAR, integer cents, Africa/Johannesburg user-facing time, consistent timestamps, South African mobile formats, accessible local dates and township/service-area representation. Plan future multilingual support without assuming pilot approval.

#### Design implications

Financial/API/data representations, phone/contact validation, discovery/location privacy, UI wording and timezone/rounding tests depend on reviewed conventions.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 15. Group G — Governance and Engineering Standards

8 existing decision records; prepared questions and recommendations do not establish approval.

### DEC-012 — Repository visibility

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P1 — proposed |
| Decision category | Governance / repository publication |
| Responsible stakeholder | Founders / PM; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Founders / PM; technical leads / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | No dedicated ADR; governance/input to relevant reviewed records |
| Affected roadmap tasks | SD-02-004, SD-02-006, SD-10-002 |
| Required milestone | Before any visibility/publication change; confirm at Gate 1; PM confirms dates/capacity |

#### Current behaviour

Local Git branch/HEAD and documentation can be inspected; remote visibility, organisational ownership and publication authority were not verified. The audit records this as an outstanding governance question (audit Section 32; roadmap DEC-012).

#### Problem or uncertainty

Intended Rebook organisation ownership/transfer, visibility and audience cannot be inferred from a local checkout. Publishing internal design or operational information needs confirmed authority.

#### Questions for discussion

1. Who owns the repository and is transfer to the Rebook organisation intended?
2. Who should access source/design documentation and who may change visibility or approve publication?
3. What review is needed before publishing operational, personal-data or release information?

#### Options and trade-offs

- Keep present remote settings pending verification and authority confirmation.
- Evaluate private collaboration or approved public publication/organisation transfer with ownership/access continuity; no change is authorised here.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Confirm the intended audience and publication approval process before changing visibility. Preserve current settings until the authorised stakeholders decide.

#### Design implications

Repository access, contribution/review controls, documentation audience and future publication procedures depend on governance; no application architecture choice follows automatically.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-034 — Iteration calendar and workstream ownership

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Governance / schedule and coordination |
| Responsible stakeholder | PM / technical leads; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | PM / technical leads; product owner / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | No dedicated ADR; governance/input to relevant reviewed records |
| Affected roadmap tasks | SD-02-006, SD-09-016, SD-09-017, SD-10-108 |
| Required milestone | Iteration 0 planning and Gate 1; rolling reconfirmation; PM confirms dates/capacity |

#### Current behaviour

The supplied brief fixes planning targets for Iteration 0, Gate 1 and Gate 2; repository planning does not establish confirmed iteration boundaries, assessment weeks, module owners or individual capacity (roadmap Sections 5/10; audit Section 32).

#### Problem or uncertainty

Approximately 11 part-time students across nine workstreams is not a committed implementation schedule. Unconfirmed handovers can block otherwise independent design slices.

#### Questions for discussion

1. What assessment weeks/capacity and iteration boundaries affect the supplied milestone targets?
2. Who owns modules/contracts/migrations/operations, who is the backup and which handovers are needed?
3. Which scope/order adjustments and review dates protect mandatory Gate 1 and Iteration 1 dependencies?

#### Options and trade-offs

- Confirm capacity/owners and rolling dependency handovers around existing milestones; permits parallel work without invented stream deadlines.
- Detailed dates before capacity confirmation appear precise but create unreliable commitments; record provisional assumptions explicitly.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Prioritise mandatory Gate 1 deliverables and Iteration 1 dependencies. Have PM confirm calendars, workstream/backup ownership and required handovers rather than inventing dates or named assignments.

#### Design implications

Planning/milestone acceptance, review sequencing, implementation handoffs and operational capacity require PM coordination; technical architecture can continue in reviewed slices.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-035 — Architectural decision authority

| Field | Details |
|---|---|
| Status | PENDING DECISION |
| Clarification priority | P0 — proposed |
| Decision category | Governance / approval and escalation |
| Responsible stakeholder | PM / System Design leads / founders as applicable; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | PM / System Design leads / founders as applicable; product owner / elective leads / QA |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-014, AUD-015 |
| Related ADRs | ADR-001 |
| Affected roadmap tasks | SD-02-008, SD-04-023, SD-09-016, SD-10-105 |
| Required milestone | Before Gate 1 design acceptance; PM confirms dates/capacity |

#### Current behaviour

The audit and roadmap are draft/review inputs and do not record a formal approval mechanism; this assignment supplies only PostgreSQL engine confirmation (roadmap Sections 8/9/17; audit Document Control/Section 32).

#### Problem or uncertainty

Architecture review, ADR acceptance, disagreement resolution, scope changes and expenditure authority must be distinct; a recommendation or prepared question is not approval.

#### Questions for discussion

1. Who reviews and approves architecture/ADRs and what evidence/quorum records acceptance?
2. How are elective-lead technology disagreements and cross-workstream conflicts resolved?
3. Who authorises scope/priority changes and expenditure, and how are consequences and appeals/escalation recorded?

#### Options and trade-offs

- A documented proportionate review/escalation process provides traceability without enterprise governance overhead.
- Informal discussions are faster but need a clear route to an attributable recorded outcome; silence cannot approve a decision.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish a documented decision and escalation process, preserving lead technical input, product scope authority and founder spending approval.

#### Design implications

ADR/review status, SRS baselining, change control, milestone sign-off and unresolved-risk acceptance depend on confirmed authority.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-045 — Package manager and runtime standardisation

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / reproducibility |
| Responsible stakeholder | Technical leads evaluate; PM coordinates standardisation; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Technical leads / PM; Integration / Frontend / Data / Cloud / QA / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | None directly; planning input, not a new audit finding |
| Related ADRs | ADR-015, ADR-017 |
| Affected roadmap tasks | SD-02-029, SD-04-049, SD-09-118, SD-09-122 |
| Required milestone | Before tooling/onboarding changes; Gate 1 supporting recommendation; PM confirms dates/capacity |

#### Current behaviour

Root package scripts, `package-lock.json`, Node `24.x` engine and CI's Node 24/locked npm install are current conventions (`package.json:5-20,42-44`; `.github/workflows/ci.yml:27-37`). No package-manager migration is approved.

#### Problem or uncertainty

Exact supported versions/runtime management, lockfile ownership and reproducible developer/CI installation require confirmation across OS environments.

#### Questions for discussion

1. Are current npm/Node conventions suitable and how should supported versions be pinned/managed on Windows/WSL/Linux?
2. What lockfile update/review policy and installation checks ensure local/CI parity?
3. What concrete benefit would justify any alternative package manager and transition cost?

#### Options and trade-offs

- Retain/evaluate npm and current lockfile with clearer version/onboarding controls: maximises reuse.
- Evaluate alternatives only with evidence of team/CI benefits, compatibility and migration cost; none is selected here.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate current package manager, runtime and lockfile conventions first and require reproducible developer/CI installations. Assume no package-manager migration.

#### Design implications

Onboarding/CI, dependency updates, container builds, automation/prerequisites and developer support depend on the agreed version/install policy.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-046 — Test-driven development

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / engineering methodology |
| Responsible stakeholder | QA and implementation leads evaluate; PM coordinates methodology; approval via DEC-035; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | QA / all implementation leads / System Design; PM coordinates methodology/capacity |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-015, AUD-019 |
| Related ADRs | ADR-016 |
| Affected roadmap tasks | SD-09-111, SD-09-112, SD-09-001, SD-09-122 |
| Required milestone | Gate 1 supporting proposal; detailed strategy end of Iteration 1 before dependent implementation; PM confirms dates/capacity |

#### Current behaviour

Node unit/HTTP and Playwright sources plus CI exist; their presence does not prove a TDD practice or current pass status (audit Section 21; `.github/workflows/ci.yml:39-52`). Roadmap v0.2 lists TDD as proposed.

#### Problem or uncertainty

Proportional adoption, existing-behaviour coverage, expected red failures and non-automated methods need team agreement; a coverage percentage is not supplied.

#### Questions for discussion

1. For which new/changed rules/features/bugs should Red-Green-Refactor be required or adapted?
2. How will characterisation precede significant refactoring and distinguish a valid expected failure from environment/test defects?
3. How are exploratory, accessibility, user acceptance and physical-device checks retained without contrived automated tests or arbitrary coverage targets?

#### Options and trade-offs

- Adopt proportionate TDD with characterisation for under-covered existing behaviour; needs coaching and clear evidence.
- A test-after-only practice may be familiar but should be compared against prevention/testability benefits, particularly booking, finance, permissions and transactions.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Recommend Red-Green-Refactor for appropriate engineering activities, characterisation before significant refactoring, and preserved exploratory/accessibility/physical-device testing. Formal adoption remains pending.

#### Design implications

Testing strategy, engineering Ready/Done/review evidence, fixture isolation, regression and QA ownership depend on agreed methodology.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-047 — Engineering automation and quality standards

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / automation and standards |
| Responsible stakeholder | Technical leads evaluate/recommend; QA reviews gate evidence; PM coordinates ownership; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Technical leads / QA / PM; System Design coordinates standards; Cloud for operational separation |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-014, AUD-015, AUD-019 |
| Related ADRs | ADR-016, ADR-017 |
| Affected roadmap tasks | SD-09-113, SD-09-114, SD-09-115, SD-09-122 |
| Required milestone | Gate 1 supporting standards; detailed automation end of Iteration 1 appropriate to schedule; PM confirms dates/capacity |

#### Current behaviour

Existing npm/scripts/CI support typechecking, unit/API tests, Vite build and Chromium E2E; roadmap v0.2 inventories Makefile/contribution/format/lint/script additions as candidates (`package.json:5-20`; `.github/workflows/ci.yml:33-52`; roadmap Sections 2.4/2.5).

#### Problem or uncertainty

Agreed verification scope, command safety/portability, standards/maintainers and source-safe local/CI parity need review; listing a tool does not implement or adopt it.

#### Questions for discussion

1. Which existing commands should a Makefile/scripts interface expose, and what should a non-source-mutating make verify aggregate?
2. Which formatting/lint/type/contract/migration/test/build/docs/architecture checks and isolated prerequisites/artifacts are proportionate?
3. Who maintains CONTRIBUTING.md/engineering guidance and command errors/exit codes, and how are destructive setup/DB/backup operations kept separate?

#### Options and trade-offs

- Wrap existing conventions with documented Makefile/verification utilities and agreed quality gates; lowers workflow variation without replacing working checks.
- Retain npm-only entry points if sufficiently reproducible/portable; evaluate extra tooling against maintenance burden and student OS constraints.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate Makefile/make verify, scripts utilities, local/CI consistency, formatting/lint/type/contracts/migrations/tests/build validation, CONTRIBUTING.md and engineering documentation. Implement none; AGENTS.md additions are explicitly excluded.

#### Design implications

Engineering standards, automation/CI/environment isolation, review criteria, documentation checks and maintenance ownership depend on approved scope.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-048 — Git workflow and contribution standards

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / governance workflow |
| Responsible stakeholder | Technical leads/PM agree workflow under repository governance authority; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Technical leads / PM under repository governance; QA / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-014, AUD-015 |
| Related ADRs | ADR-017 |
| Affected roadmap tasks | SD-09-115, SD-09-116, SD-10-111 |
| Required milestone | Before workflow changes/dependent engineering; no assumed merge strategy; PM confirms dates/capacity |

#### Current behaviour

GitHub Actions is configured for main-branch PR/push checks; a full confirmed branching/review/merge/ownership convention is not established by repository documentation (audit Section 6; `.github/workflows/ci.yml:3-17`; roadmap Section 2.5).

#### Problem or uncertainty

Branch/commit naming, templates, review/protection, merge strategy, Ready/Done and cross-stream ownership need a practical team agreement, not inference from current branch names.

#### Questions for discussion

1. What feature/fix/docs branch and commit conventions, PR templates and required reviews fit the team?
2. Which merge strategy and conflict resolution responsibilities should be compared, with what branch protections and exceptions?
3. How should Definitions of Ready/Done and code ownership support cross-workstream contracts and changes?

#### Options and trade-offs

- Document an agreed lightweight workflow preserving existing practice pending review; clear ownership reduces conflicts.
- Compare squash, merge commits and rebasing on review/history/conflict needs; no strategy is approved or performed here.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Establish branch/commit/PR/review/merge/Ready/Done and cross-workstream ownership conventions. Select no unapproved merge strategy.

#### Design implications

Repository standards/templates/protection, CI review gates, handovers, contributor documentation and release compatibility require governance agreement.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

### DEC-049 — Release and versioning strategy

| Field | Details |
|---|---|
| Status | PENDING TECHNICAL EVALUATION |
| Clarification priority | P1 — proposed |
| Decision category | Technical evaluation / release operations |
| Responsible stakeholder | Cloud/technical leads recommend procedure; PM confirms ownership; product owner accepts release scope; named decision owner/authority confirmation pending where not supplied |
| Contributing workstreams | Cloud / technical leads / PM; QA / Data / Integration / Frontend / product acceptance / System Design |
| Related business requirements | Cross-cutting planning/engineering; no separate BR or priority change |
| Related audit findings | AUD-006, AUD-013, AUD-015 |
| Related ADRs | ADR-009, ADR-012, ADR-013, ADR-014, ADR-017 |
| Affected roadmap tasks | SD-09-117, SD-08-031, SD-07-021, SD-10-111 |
| Required milestone | Before first affected release; rolling preparation, evidence by Gate 2; PM confirms dates/capacity |

#### Current behaviour

Deployment/build configuration and CI exist, but no agreed changelog/release/tag/approval/rollback procedure is established; PWA updates are planned only (audit Section 22; `Dockerfile:4-21`; `.github/workflows/ci.yml:33-52`; roadmap Section 2.6).

#### Problem or uncertainty

Versioning/release ownership, staging/production/emergency approvals, database and stale cached-client compatibility need definition before releases.

#### Questions for discussion

1. Which changelog/version conventions, release tags/notes and ownership/approval process fit the pilot?
2. What staging acceptance, production/post-deploy checks and emergency escalation/rollback evidence are required?
3. How will PostgreSQL migrations, API versions, feature flags and older cached PWA clients remain compatible or recover safely?

#### Options and trade-offs

- Evaluate CHANGELOG.md/Keep a Changelog and Semantic Versioning with a lightweight owned release checklist.
- Other numbering/history conventions may be adequate if compatibility/approvals are explicit; automated release tooling is not automatically necessary.

#### System Designer recommendation

**RECOMMENDATION — UNAPPROVED.** Evaluate CHANGELOG.md, Semantic Versioning, release owners/tags, staging/production approvals, emergencies, database/cached-PWA compatibility and rollback. No release/tag/version policy is approved here.

#### Design implications

Release/CI procedures, migration/worker-cache compatibility, monitoring/smoke/rollback and operator handover depend on the agreed process.

#### Decision outcome

- Confirmed outcome: Pending.
- Decision owner confirmation: Pending.
- Decision date: Pending.
- Supporting evidence: Pending stakeholder/technical confirmation; repository evidence above establishes current behaviour only.
- Follow-up actions: Pending response, reviewed consequences and authorised downstream updates; no implementation action authorised by this record.

## 16. Stakeholder Responsibility Matrix

Responsibilities below preserve roadmap roles; named owners, deputies, review authority and capacity still need confirmation. System Design coordinates, rather than unilaterally choosing each elective lead's tooling or operating responsibilities.

| Stakeholder / workstream | Clarification responsibility | Key review inputs / outputs | Authority / boundary |
|---|---|---|---|
| Founders | Payment/commission business policy, spend, operator/repository governance | DEC-001/002/010/011/012/018/019/030; costed choices and escalation | Approve expenditure/business policy; no routine technical choice automatically escalates to founders |
| Product owner | Pilot cohort/scope/priorities, eligibility, booking/financial/media/offline user outcomes | Group A–D/F questions, especially DEC-003–009/013–024/026–029/036–042/050/051 | Confirms product scope/rules/acceptance; recommendations are not approvals |
| Project management | Calendar/assessment weeks, lead/backup ownership, review/decision routes, handover/gate disposition | DEC-025/034/035, environment/devices/methodology/release coordination | Confirms schedule/capacity/responsibilities; does not invent provider/technical acceptance |
| System Design / Tlhompho Ratlhogo | Maintain traceability, prepare options/recommendations and present dependencies | This draft; roadmap tasks; future SRS/business rules/ADRs/design handoffs | Custodian/coordinator; PostgreSQL confirmation reported as supplied, not claimed as approval authority for other matters |
| Data Engineering | PostgreSQL conversion/consistency/history, retention, metrics and data definitions | DEC-002/019/023/024/028/031/041/044/045/050/051; ADR-003 inputs | Leads data recommendations; no migration/access strategy approval inferred from engine choice |
| Systems Integration | Phone/contact/providers, auth, payment/notification contracts and failure/retry | DEC-001/003/010/018/036/037/041/044/050; future D-21–D-23 | Evaluates integration/runtime options with consumers, approved budgets/model/privacy |
| Frontend | Mobile/PWA/offline/drafts/media/localisation, truthful states and accessibility | DEC-007–009/013/020/027/036/038–042/050/051 | Proposes UI/client architecture, co-reviews API contracts; no authoritative transaction confirmation from local state |
| Quality Assurance | Testability/acceptance, isolated reproducible data, device/failure/financial/privacy/recovery evidence | DEC-031/033/040/041/046/047/049/050; future D-28/D-29 | Reviews verification methods; reports pass/fail/skipped/incomplete honestly; no tests executed here |
| Cloud | Hosting/region/cost, storage, observability, environment/CI, backups/releases | DEC-011/025/030–033/043/044/047/049/050 | Evaluates feasibility/operations; needs budget/privacy/ownership approval before provisioning |
| Privacy/operator role (to confirm) | Purposes/notices/evidence minimisation, retention/access/export/deletion, providers/incidents | DEC-003/021/024/027/029/030/039/041/042 | Appropriate privacy review and operational accountability; no technical self-certification of legal compliance |

Only six technical workstream names are supplied; the other three names/individual technical assignments remain PM-confirmed. Clarification requests should go through the recorded owners; this document sends no messages or schedules meetings.

## 17. Prioritised Virtual Meeting Agenda

The separate interactive HTML meeting agenda is **supplied context, not modified or regenerated**. Preserve the following 15-item initial shortlist in its supplied order. Priorities below are proposed clarification priorities, not a timed agenda or evidence that any meeting occurred. Use each linked record for full questions/options/recommendation; record answers separately using Appendix B.

| Decision | Priority | Initial discussion focus / desired clarification |
|---|---|---|
| [DEC-001](#dec-001--payment-model) — Payment model | P0 | Retain required sandbox scope and clarify direct-recording/payment evidence. |
| [DEC-002](#dec-002--commission-structure) — Commission structure | P0 | Agree actual pilot fees versus sandbox demonstration and historical rules. |
| [DEC-003](#dec-003--identity-verification-model) — Identity verification model | P0 | Agree identity assurance/no-document boundary and provider/manual evaluation. |
| [DEC-005](#dec-005--administration-dashboard-priority) — Administration dashboard priority | P0 | Confirm proposed basic BR-10 priority and minimum operational dependency. |
| [DEC-009](#dec-009--job-posting-inclusion) — Job posting inclusion | P0 | Choose direct discovery/booking versus competitive public applications. |
| [DEC-010](#dec-010--messaging-budget) — Messaging budget | P0 | Confirm essential contact/booking volumes, budget ceiling and escalation. |
| [DEC-011](#dec-011--hosting-and-infrastructure-costs) — Hosting and infrastructure costs | P0 | Approve budget evaluation boundaries for PostgreSQL/media/recovery/hosting. |
| [DEC-017](#dec-017--dispute-management) — Dispute management | P0 | Confirm reviewer/resolution/appeal ownership and evidence access. |
| [DEC-020](#dec-020--media-formats-and-storage-limits) — Media formats and storage limits | P0 | Agree representative media workloads, limits and affordable support. |
| [DEC-021](#dec-021--informal-business-eligibility) — Informal business eligibility | P0 | Clarify informal trading and management-authority verification. |
| [DEC-026](#dec-026--pilot-geographical-boundaries) — Pilot geographical boundaries | P0 | Identify one pilot delivery area, cohort and eligibility exceptions. |
| [DEC-034](#dec-034--iteration-calendar-and-workstream-ownership) — Iteration calendar and workstream ownership | P0 | Confirm capacity, assessment weeks, iterations and lead/backup handovers. |
| [DEC-035](#dec-035--architectural-decision-authority) — Architectural decision authority | P0 | Establish review/ADR/scope/spend authority and escalation evidence. |
| [DEC-038](#dec-038--pwa-inclusion) — PWA inclusion | P1 | Confirm whether PWA installation belongs in pilot acceptance; supporting priority. |
| [DEC-039](#dec-039--minimum-offline-functionality) — Minimum offline functionality | P1 | Agree minimum offline/draft/caching boundaries; authoritative actions online. |

Seek attributable decisions and unresolved sub-questions, not a blanket “approve the architecture” outcome. DEC-004 identity priority, DEC-024 lifecycle and DEC-030 privacy authority are not silently approved by discussing DEC-003; route them explicitly through Section 18.2. P0 technical boundary questions outside this shortlist, including DEC-031/032, need lead follow-up before the affected Gate 1 boundary is finalised.

## 18. Technical Workstream Follow-ups

### 18.1 Thirteen focused technical discussions

These 13 existing decisions are classified PENDING TECHNICAL EVALUATION for routing; affected product/privacy/PM acceptance remains necessary. A technical recommendation is not automatic stakeholder approval. No technical discussion or verification is claimed to have occurred.

| Decision | Priority | Lead discussion / evidence to prepare | Additional review |
|---|---|---|---|
| [DEC-031](#dec-031--backup-and-recovery-objectives) — Backup and recovery objectives | P0 | Cloud/Data/QA: objectives-led PostgreSQL/media recovery and drill plan. | PM/operator accepts recovery objectives; founder spend via DEC-011. |
| [DEC-032](#dec-032--deployment-and-environment-verification) — Deployment and environment verification | P0 | Cloud/Integration: authorised facts, origins and environment separation. | PM/environment owner authorises access; privacy handles actual locations. |
| [DEC-033](#dec-033--isolated-testing-environment) — Isolated testing environment | P1 | QA/Cloud/Data: isolated DB/files/sandbox fixtures, reset and access. | PM confirms authorised environment and ownership. |
| [DEC-040](#dec-040--browser-and-device-support) — Browser and device support | P1 | Frontend/QA: supported physical Android/browser/OS/PWA matrix. | Product owner agrees acceptance, PM arranges access. |
| [DEC-041](#dec-041--offline-synchronisation-and-conflicts) — Offline synchronisation and conflicts | P1 | Frontend/Data/Integration: draft conflicts, reconnect/idempotency and unknown outcomes. | Product owner confirms user outcomes; privacy reviews local data. |
| [DEC-042](#dec-042--browser-push-notifications) — Browser push notifications | P3 | Frontend/Integration/Cloud: optional push demand, support/privacy/fallback. | Product owner approves optional scope; privacy/budget still pending. |
| [DEC-043](#dec-043--local-development-environment) — Local development environment | P1 | Cloud/Data/Integration with all leads: local PostgreSQL/Compose and host app alternatives. | PM coordinates support/capacity; Docker adoption unconfirmed. |
| [DEC-045](#dec-045--package-manager-and-runtime-standardisation) — Package manager and runtime standardisation | P1 | All technical leads: current npm/Node/lockfile reproducibility before changes. | PM coordinates team consistency; no package migration assumed. |
| [DEC-046](#dec-046--test-driven-development) — Test-driven development | P1 | QA/implementation leads: proportionate TDD/characterisation and manual methods. | PM coordinates capacity/methodology and DEC-035 authority. |
| [DEC-047](#dec-047--engineering-automation-and-quality-standards) — Engineering automation and quality standards | P1 | All leads/QA: Makefile/scripts/source-safe local-CI checks and maintainers. | PM confirms ownership; AGENTS.md additions excluded. |
| [DEC-048](#dec-048--git-workflow-and-contribution-standards) — Git workflow and contribution standards | P1 | Technical leads/PM: branch/commit/PR/review/merge/ownership conventions. | Repository authority and PM agree governance; no merge strategy selected. |
| [DEC-049](#dec-049--release-and-versioning-strategy) — Release and versioning strategy | P1 | Cloud/QA/technical leads: release/changelog/version/cached-client/migration rollback. | Product/PM confirm acceptance/ownership; founders only business/spend. |
| [DEC-050](#dec-050--media-upload-recovery) — Media upload recovery | P1 | Frontend/Integration/Data/Cloud: upload integrity/retry/resume/expiry feasibility. | Product accepts recovery expectations; privacy/cost/media scope review. |

**DEC-044 implementation planning is an additional follow-up within the already approved engine record**, not a fourteenth open-decision entry or a new ID. Data/Integration/Cloud/QA must evaluate its version/access/connections/migration/hosting/CI/recovery sub-questions without reopening or overstating engine approval.

### 18.2 Remaining 22 open decisions and review routes

Each remaining decision has an accountable role-based review route. Names, responses and dates remain pending. These are not extra records or a requirement to wait for one large meeting.

| Decision | Review route / expected next response | Timing dependency |
|---|---|---|
| [DEC-004](#dec-004--identity-verification-priority) — Identity verification priority | Product owner/PM with privacy/Integration: BR-09 elevation separately from provider choice. | Gate 1 scope acceptance |
| [DEC-006](#dec-006--pilot-analytics-priority) — Pilot analytics priority | Product owner/PM with Data: minimum analytics priority and learning scope. | Gate 1 scope acceptance; before analytics implementation |
| [DEC-007](#dec-007--vault-inclusion) — Vault inclusion | Product owner with Frontend/Data/Cloud: standalone Vault versus protected shared functions. | Gate 1 scope/boundaries |
| [DEC-008](#dec-008--studio-ai-inclusion) — Studio AI inclusion | Product owner/privacy with Integration/Cloud: Studio/templates/AI scope independent of matching. | Gate 1 scope/boundaries |
| [DEC-012](#dec-012--repository-visibility) — Repository visibility | Founders/PM and repository authority: ownership/organisation transfer/audience/publication. | Before any visibility/publication change; confirm at Gate 1 |
| [DEC-013](#dec-013--minimum-administration-capabilities) — Minimum administration capabilities | Product/operations/PM with Frontend/Integration: minimum booking/report/dispute/refund tools. | Gate 1 operational scope; before dependent implementation |
| [DEC-014](#dec-014--booking-acceptance-time-limits) — Booking acceptance time limits | Product owner with Integration/QA: response/urgent/expiry windows. | Before lifecycle/contract baseline; detailed end of Iteration 1 |
| [DEC-015](#dec-015--delivery-approval-and-revision-limits) — Delivery approval and revision limits | Product/operations with Integration/QA: review/revision/non-response rules, no silent release. | Before lifecycle/financial acceptance; end of Iteration 1 |
| [DEC-016](#dec-016--cancellation-expiration-and-no-shows) — Cancellation, expiration and no-shows | Product/operations with Data/Integration: stage-dependent cancellation/no-show/job recovery. | Before exception design approval; end of Iteration 1 |
| [DEC-018](#dec-018--refund-policy) — Refund policy | Product/founders with Integration/Data: sandbox/external refund policy and authority. | Before refund design approval; end of Iteration 1 |
| [DEC-019](#dec-019--earnings-eligibility) — Earnings eligibility | Product/founders with Data/QA: completion/payment evidence and honest earnings. | End of Iteration 1 design; before earnings record implementation |
| [DEC-022](#dec-022--individual-client-eligibility) — Individual client eligibility | Product owner with Frontend/Integration/Data: individual-client eligibility and separate reporting. | Gate 1 actor/scope baseline |
| [DEC-023](#dec-023--analytics-definitions) — Analytics definitions | Product/PM with Data/QA/privacy: metrics, exclusions, audience and cadence. | Gate 1 measurement scope; before event contracts/implementation |
| [DEC-024](#dec-024--personal-data-lifecycle) — Personal data lifecycle | Privacy/operator/product with Data/Cloud/Frontend: per-category lifecycle/offline cleanup. | Gate 1 inventory constraints; before real personal-data collection |
| [DEC-025](#dec-025--operational-ownership) — Operational ownership | PM/Cloud/founders with operations/technical leads: primary/backup support/escalation. | Gate 1 responsibility agreement; before provisioning/operational handoff |
| [DEC-027](#dec-027--publishing-review) — Publishing review | Product/operations with privacy/Frontend/Integration: publication/reports/reviewer/appeals. | Gate 1 trust/publication scope |
| [DEC-028](#dec-028--booking-agreement-preservation) — Booking agreement preservation | Product with System Design/Data/Integration: preserved accepted terms and amendments. | Gate 1 agreement/data/contract assumptions; detailed end of Iteration 1 |
| [DEC-029](#dec-029--ai-permissions-and-usage) — AI permissions and usage | Product/privacy with Integration/Cloud and founder budget: allowed AI sharing/approval/fallback. | Gate 1 boundary/cost assumptions; before enabling provider processing |
| [DEC-030](#dec-030--privacy-and-operational-responsibility) — Privacy and operational responsibility | Founders/privacy/operator with Cloud/Data: accountable contacts, agreements and incident review. | Gate 1 personal-data inventory review; before collection/provider commitment |
| [DEC-036](#dec-036--notification-events-and-channels) — Notification events and channels | Product/operations with Integration/Cloud: essential event/channel/failure policy. | Gate 1 contracts/feasibility; before notification implementation |
| [DEC-037](#dec-037--account-recovery-and-privileged-access) — Account recovery and privileged access | Product/operations with Integration/Cloud/QA: recovery, sessions and staff access. | Gate 1 auth/admin scope; before account/privileged implementation |
| [DEC-051](#dec-051--localisation) — Localisation | Product with Frontend/Data/Integration/QA: regional conventions and future language boundary. | Gate 1 supporting scope/representation assumptions; before affected contracts |

Counting check: 15 shortlist + 13 technical + 22 remaining = **50 distinct open decisions**, with no overlap. Prepared questions exist for every open record; no response is implied by assigning a route.

## 19. Business Requirements Traceability Matrix

### 19.1 Fourteen original business requirements

Priorities below remain the original confirmed MoSCoW priorities. Proposed changes are shown separately and remain unconfirmed. The implementation column reproduces the audit's overall **static** classification, not an acceptance result or an implementation change caused by this document.

| BR ID | Requirement | Original priority | Proposed priority | Current implementation | Related decisions | Clarification required | Design impact |
|---|---|---|---|---|---|---|---|
| BR-01 | Phone registration / mobile access | MUST | No change proposed | NOT IMPLEMENTED | DEC-010/036/037/040/045/051; DEC-038/039 supporting mobile proposals | Phone-first flow, contact/recovery/budget and supported devices; email alone insufficient | Auth/contact/API/mobile/notification acceptance |
| BR-02 | Public profile, portfolio, services, prices, areas served | MUST | No change proposed | PARTIALLY IMPLEMENTED | DEC-007/020/026/027/050/051 | Media/areas/consent/publication/export and realistic quotas | Hub/Vault/media data, delivery/UI/contracts |
| BR-03 | Describe need and discover by service/area | MUST | No change proposed | IMPLEMENTED | DEC-009/021/022/026/051 | Jobs versus direct briefs; pilot area/cohort and informal/client eligibility | Discovery workflows, filters/location/privacy |
| BR-04 | Relevant suggestions with explanations | MUST | No change proposed | IMPLEMENTED | DEC-008/026/029 | Advisory approval/sharing/geography/fallback; independent of Studio scope | Matching/no-AI contracts, explanations and QA |
| BR-05 | Request/accept/decline/confirm and relevant notifications | MUST | No change proposed | PARTIALLY IMPLEMENTED | DEC-013–017/028/036/037/039/041 | Time windows, preserved agreement, online authority and delivery events | Booking lifecycle, permissions/retry/UI/data |
| BR-06 | Sandbox initiation/hold/release/refund/failure | MUST | No change proposed; removal requires explicit approved scope change | SIMULATED | DEC-001/002/015/018/019/028/041 | Full sandbox/provider model, commissions, failures/refunds/events; direct recording supplementary | Financial lifecycle, history/idempotency/contracts/tests |
| BR-07 | Eligible completed-booking reviews | MUST | No change proposed | IMPLEMENTED | DEC-015–019/028 | Eligibility after unsuccessful/refund/dispute outcomes; approved work is not independently paid proof | Review/business rules, permissions and history |
| BR-08 | No-shows/non-approval/cancel/expire/dispute/refund | MUST | No change proposed | NOT IMPLEMENTED | DEC-013–018/025/028/036 | Outcomes, authority/evidence/escalation and communication regardless of BR-10 priority | Exception state/data/API/operations/financial tests |
| BR-09 | Identity verification | SHOULD | Proposed MUST — unconfirmed | PARTIALLY IMPLEMENTED | DEC-003/004/021/024/027/030 | Provider/manual acceptability, no-document definition, launch gate | Trust/privacy/vendor/reviewer contracts |
| BR-10 | Administration | SHOULD | Proposed basic MUST — unconfirmed | PARTIALLY IMPLEMENTED | DEC-005/013/017/018/025/027/037 | Minimum tools/staff grants, resolution/refund oversight | Admin permissions/UI/audit; BR-08 independent |
| BR-11 | Shareable/exportable completed paid-work record | SHOULD | No change proposed | PARTIALLY IMPLEMENTED | DEC-001/002/007/018/019/024/028 | Payment/completion evidence, labels, historical rules/refund netting | Financial records/export/privacy and QA |
| BR-12 | WhatsApp notifications | COULD | No change proposed | NOT IMPLEMENTED | DEC-010/036; DEC-042 distinct optional browser push | WhatsApp scope/provider unimplemented; SMS/email abstraction INTERFACE ONLY and logging development behaviour, operational delivery absent | Optional channel distinct from required contact/booking delivery |
| BR-13 | Pilot analytics | COULD | Proposed SHOULD — unconfirmed | DOCUMENTED ONLY | DEC-006/022/023/024 | Agreed metrics/cohorts/demo exclusions/privacy/cadence | Event/report definitions and testable measurement |
| BR-14 | Personal information protection | MUST / CONSTRAINT | No change proposed | PARTIALLY IMPLEMENTED | DEC-003/021/024/025/027/029–033/037/039/041/042/050 | Purposes, lifecycle/consent/access/provider/location/backup/offline controls | Mandatory privacy boundary independent of BR-09 priority; no legal certification |

Totals remain **14**: IMPLEMENTED 3 (03/04/07), PARTIALLY IMPLEMENTED 6 (02/05/09/10/11/14), SIMULATED 1 (06), INTERFACE ONLY 0, DOCUMENTED ONLY 1 (13), NOT IMPLEMENTED 3 (01/08/12), NOT VERIFIED 0 overall. Sub-behaviour/device/provider verification can remain outstanding within those classifications.

### 19.2 Planned requirement namespaces

These categories organise future requirements; no final functional requirement IDs, acceptance targets or complete SRS are assigned here. They do not add or amend business requirements. Source: roadmap Section 15.1 and this assignment.

| Namespace | Planned clarification coverage | Related BR context | Key decisions | Future design / validation dependency |
|---|---|---|---|---|
| FR-PWA | Install/manifest/icons/worker/update/push scope | BR-01 mobile objective | DEC-038/040/042 | ADR-013; D-32; SD-09-119 |
| FR-OFFLINE | Eligibility, drafts/sync/recovery and online authority | BR-01/05/06/14 | DEC-024/039/041 | ADR-014; D-32; SD-09-120 |
| FR-MEDIA | Format/original/preview/upload/recovery/lifecycle | BR-02/05/14 | DEC-007/020/024/050 | ADR-004/018; D-36; SD-09-121 |
| NFR-PERF | Load/revisit/bundle/data/images/low-memory/network budgets | BR-01/02 | DEC-020/038/040 | D-03/28/32/36; SD-09-010 |
| NFR-PRIV | Local/server minimisation/lifecycle/sharing/logs | Mandatory BR-14 | DEC-003/024/029/030/039/041/042 | D-24/25/32; SD-09-009/105 |
| NFR-ACCESS | Plain accessible flows/keyboard/mobile/status/update | BR-01/02 | DEC-038/040/051 | D-03/28/32; SD-09-012/119 |
| NFR-RELIABILITY | Unknown outcomes/idempotency/recovery/observability | BR-05/06/08/14 | DEC-025/031/032/041/049/050 | D-19/26/27/32; SD-09-007/123 |
| NFR-LOC | Money/time/phone/date/service-area/language scope | BR-01/02/03/06/11 | DEC-002/021/026/051 | D-03/04/15/21; SD-09-007 |
| ER-DEV | Runtime/OS/package/DB/host-container/onboarding | Cross-cutting engineering | DEC-043/044/045 | ADR-003/015; D-33; SD-09-118 |
| ER-AUTO | Source-safe Makefile/scripts/local-CI parity | Cross-cutting engineering | DEC-043/045/047 | ADR-017; D-34; SD-09-122 |
| ER-TEST | TDD/characterisation/isolation/device/negative tests | All relevant BRs | DEC-033/040/046/047 | ADR-016; D-28/29; SD-09-111/112 |
| ER-GIT | Branch/commit/PR/review/merge/protection | Cross-cutting governance | DEC-012/034/035/048 | D-34; SD-09-116 |
| ER-RELEASE | Version/changelog/approval/compatibility/rollback | Cross-cutting operations | DEC-025/031/049 | D-35; SD-09-117/108 |
| ER-DOC | Contribution/onboarding/security/change guidance | Cross-cutting documentation | DEC-035/047/048/049 | D-33–D-35; SD-10-110/111/114 |

## 20. Audit Finding Traceability Matrix

All 21 original findings and severity labels below come from the corrected audit Section 29. This matrix identifies relevant clarification dependencies without fabricating new findings or claiming clarification itself remediates code. Technical verification/remediation requirements remain explicit.

| Audit finding | Severity | Related decisions | Clarification required | Future design dependency |
|---|---|---|---|---|
| AUD-001 — Phone-first registration is absent | HIGH | [DEC-010](#dec-010--messaging-budget), [DEC-036](#dec-036--notification-events-and-channels), [DEC-037](#dec-037--account-recovery-and-privileged-access) | Clarify phone registration/contact/recovery and affordable channels; missing phone registration is an implementation gap, not resolved by selecting email. | D-03/21/24/28; auth/mobile integration before pilot. |
| AUD-002 — Ordinary onboarding depends on undelivered contact codes | CRITICAL | [DEC-010](#dec-010--messaging-budget), [DEC-036](#dec-036--notification-events-and-channels) | Agree essential delivery/events/cost/failure handling; development logger already exists but sends no operational notifications. | ADR-007; contact/booking delivery implementation and negative-path evidence. |
| AUD-003 — Unsuccessful bookings have no supported resolution path | CRITICAL | [DEC-013](#dec-013--minimum-administration-capabilities), [DEC-014](#dec-014--booking-acceptance-time-limits), [DEC-015](#dec-015--delivery-approval-and-revision-limits), [DEC-016](#dec-016--cancellation-expiration-and-no-shows), [DEC-017](#dec-017--dispute-management), [DEC-018](#dec-018--refund-policy), [DEC-028](#dec-028--booking-agreement-preservation) | Clarify unsuccessful outcomes/windows/authority/agreement. Mandatory BR-08 remains regardless of BR-10 priority. | D-18–D-20; booking/refund/dispute state/data/API design and operational acceptance. |
| AUD-004 — Payment simulation is not the required sandbox lifecycle | HIGH | [DEC-001](#dec-001--payment-model), [DEC-018](#dec-018--refund-policy) | Retain mandatory sandbox scope and define model/refund/failure/provider evaluation. Direct recording cannot silently replace BR-06. | ADR-005; D-19/20/22; payment events/idempotency and sandbox evidence. |
| AUD-005 — Sensitive evidence retention and consent claims are incomplete | CRITICAL | [DEC-003](#dec-003--identity-verification-model), [DEC-004](#dec-004--identity-verification-priority), [DEC-021](#dec-021--informal-business-eligibility), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-027](#dec-027--publishing-review), [DEC-030](#dec-030--privacy-and-operational-responsibility) | Confirm minimal identity data/retention/no-docs/consent and privacy accountability; BR-14 is mandatory regardless of BR-09 elevation. | D-24/25; identity/media lifecycle and appropriate privacy review before real collection. |
| AUD-006 — No demonstrated database-and-file recovery process | HIGH | [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-025](#dec-025--operational-ownership), [DEC-031](#dec-031--backup-and-recovery-objectives), [DEC-032](#dec-032--deployment-and-environment-verification) | Agree objectives/budget/owners and actual environment. Engine selection alone supplies no recovery process. | ADR-012; coordinated PostgreSQL/media backup/restore planning and executed drill. |
| AUD-007 — Historical financial projections are not stable financial records | HIGH | [DEC-001](#dec-001--payment-model), [DEC-002](#dec-002--commission-structure), [DEC-018](#dec-018--refund-policy), [DEC-019](#dec-019--earnings-eligibility), [DEC-028](#dec-028--booking-agreement-preservation) | Clarify stable agreement/financial policy/evidence/refund meanings; correct history requires engineering even after policy answers. | D-14/17/19; immutable transaction meanings, reconciliation/history tests. |
| AUD-008 — Campaign restart loses attribution and bonus totals | MEDIUM | [DEC-002](#dec-002--commission-structure) | Determine whether campaign/mentor financial branches have any pilot applicability; campaigns are not currently required. Persistence issue remains if later exposed. | D-12/14/19 scope isolation/history; no campaign redesign or deletion here. |
| AUD-009 — Administration cannot operate core exception workflows | HIGH | [DEC-005](#dec-005--administration-dashboard-priority), [DEC-013](#dec-013--minimum-administration-capabilities), [DEC-017](#dec-017--dispute-management), [DEC-025](#dec-025--operational-ownership), [DEC-037](#dec-037--account-recovery-and-privileged-access) | Clarify minimum tools, privileged access and dispute operators; confirmed BR-08 gap is independent of proposed BR-10 elevation. | D-18/20/24 and administration contracts/permissions/operations. |
| AUD-010 — Related writes and uploads lack complete coordination | HIGH | [DEC-028](#dec-028--booking-agreement-preservation), [DEC-041](#dec-041--offline-synchronisation-and-conflicts), [DEC-050](#dec-050--media-upload-recovery) | Clarify agreement/conflict/retry/upload outcomes; atomicity/concurrency coordination still requires design/engineering verification, not a vote on data integrity. | D-14/16/21/32/36; transaction/idempotency/fault/concurrency tests; approved PostgreSQL boundary via DEC-044. |
| AUD-011 — Some product copy exceeds implementation | MEDIUM | [DEC-001](#dec-001--payment-model), [DEC-019](#dec-019--earnings-eligibility), [DEC-027](#dec-027--publishing-review), [DEC-029](#dec-029--ai-permissions-and-usage) | Confirm record/badge/approval meanings. Existing overstated copy also requires truthful engineering/content review without waiting for every policy answer. | D-03/04/21; UI/export/copy acceptance and simulation labels. |
| AUD-012 — Mobile navigation and accessibility need task verification | MEDIUM | [DEC-038](#dec-038--pwa-inclusion), [DEC-039](#dec-039--minimum-offline-functionality), [DEC-040](#dec-040--browser-and-device-support), [DEC-051](#dec-051--localisation) | Confirm device/mobile/accessibility/offline support objectives; measured outcomes require physical/browser/manual verification. | D-03/28/32; responsive and physical-device/accessibility evidence. |
| AUD-013 — Declared hosting requires budget and location decisions | MEDIUM | [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-030](#dec-030--privacy-and-operational-responsibility), [DEC-032](#dec-032--deployment-and-environment-verification) | Confirm budget/region/privacy/evidence and authorised environment verification; no price/provider availability inferred. | ADR-009; D-26 cost/location/deployment feasibility. |
| AUD-014 — Product and architecture documentation conflict | LOW | [DEC-009](#dec-009--job-posting-inclusion), [DEC-035](#dec-035--architectural-decision-authority) | Resolve product scope/approval sources and document inconsistencies; subsequent engine confirmation also requires future authorised DEC-044/ADR-003/roadmap alignment. | Documentation ownership/change control and cross-document review; no old files edited now. |
| AUD-015 — Acceptance evidence is incomplete despite useful test sources | MEDIUM | [DEC-033](#dec-033--isolated-testing-environment), [DEC-040](#dec-040--browser-and-device-support), [DEC-046](#dec-046--test-driven-development), [DEC-047](#dec-047--engineering-automation-and-quality-standards) | Clarify isolated QA/methods/gates; this finding independently requires executed evidence, not merely stakeholder confirmation. | D-28/29; actual test/restore/device results with pass/fail/skipped/incomplete and limitations. |
| AUD-016 — Direct-booking deliverable detail is not snapshotted | HIGH | [DEC-028](#dec-028--booking-agreement-preservation) | Confirm accepted deliverable detail, rights/version/amendments and historical fee terms; exact direct-booking omission is code evidenced. | D-14/18/21; consistent direct/job agreement snapshots and acceptance tests. |
| AUD-017 — Media limits and export cost are unvalidated for target services | MEDIUM | [DEC-007](#dec-007--vault-inclusion), [DEC-020](#dec-020--media-formats-and-storage-limits), [DEC-040](#dec-040--browser-and-device-support), [DEC-050](#dec-050--media-upload-recovery) | Agree representative media/limits/recovery and devices. Measurement/cost feasibility remains technical work. | ADR-004/018; D-32/36; data-light upload/export/media/device acceptance. |
| AUD-018 — Pilot learning metrics are not implemented | MEDIUM | [DEC-006](#dec-006--pilot-analytics-priority), [DEC-022](#dec-022--individual-client-eligibility), [DEC-023](#dec-023--analytics-definitions), [DEC-024](#dec-024--personal-data-lifecycle) | Confirm priority, cohort/definitions/demo exclusion, purposes and reporting cadence; collection is not implemented by this register. | D-17/28/29; minimal event/reporting and metric validation. |
| AUD-019 — Reusable modular and honesty controls exist | INFORMATIONAL | None required; strength preservation | No independent stakeholder decision is required to preserve reusable pure rules/adaptor seams/honesty controls. This is a strength; DEC-044's approved engine change should retain useful behaviour. | D-10/12/28; options/reuse/characterisation and regression evidence, not a mandatory rewrite. |
| AUD-020 — Excluded features lack complete pilot isolation switches | MEDIUM | [DEC-007](#dec-007--vault-inclusion), [DEC-008](#dec-008--studio-ai-inclusion), [DEC-009](#dec-009--job-posting-inclusion), [DEC-027](#dec-027--publishing-review) | Confirm exposure of optional modules/gates; shared asset/badge/domain dependencies need engineering isolation review even if links are hidden. | D-12/14/30; reviewed scope isolation, records preserved; excluded functionality not deleted. |
| AUD-021 — AI/data/cost and advisory approval semantics remain open | MEDIUM | [DEC-008](#dec-008--studio-ai-inclusion), [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-029](#dec-029--ai-permissions-and-usage), [DEC-030](#dec-030--privacy-and-operational-responsibility) | Clarify provider sharing, human advisory/published approval, quotas/budget and responsibility; AI remains outside monetary authority. | D-22/24/25; no-AI fallback, permitted-provider and privacy/cost verification. |

AUD-005 remains CRITICAL under mandatory BR-14 regardless of identity priority/model; AUD-009 remains HIGH with mandatory BR-08 resolution independent of BR-10 priority. Decisions can define an acceptable outcome, but closure also needs reviewed design and implemented/verified evidence where relevant. No severity or preliminary disposition is changed.

## 21. Architecture Decision Dependencies

This is a dependency index for **18 planned ADRs**, not ADR authoring or target design. Except the scoped engine outcome under DEC-044, no ADR or target technology/provider choice is approved. Formal ADR-003 still needs a future authorised document/update; target-engine confirmation does not approve migration or operations.

| ADR | Topic | Related decisions | Current position | Outstanding dependency | Responsible workstream |
|---|---|---|---|---|---|
| ADR-001 | Application Architecture | [DEC-007](#dec-007--vault-inclusion), [DEC-008](#dec-008--studio-ai-inclusion), [DEC-009](#dec-009--job-posting-inclusion), [DEC-013](#dec-013--minimum-administration-capabilities), [DEC-026](#dec-026--pilot-geographical-boundaries), [DEC-035](#dec-035--architectural-decision-authority), [DEC-038](#dec-038--pwa-inclusion), [DEC-039](#dec-039--minimum-offline-functionality) | Options/design pending; useful current modules remain a reuse baseline. | Reviewed scope, boundaries, lead constraints and approval authority. | System Design + technical leads |
| ADR-002 | Backend Framework | [DEC-035](#dec-035--architectural-decision-authority), [DEC-043](#dec-043--local-development-environment), [DEC-045](#dec-045--package-manager-and-runtime-standardisation), [DEC-047](#dec-047--engineering-automation-and-quality-standards) | NOT STARTED; current custom node:http router is AS-IS, no replacement chosen. | Runtime/reuse/testability and elective-lead evaluation. | Integration / System Design / Data / QA / Cloud |
| ADR-003 | Database Engine | [DEC-044](#dec-044--postgresql-database-engine), [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-031](#dec-031--backup-and-recovery-objectives), [DEC-032](#dec-032--deployment-and-environment-verification), [DEC-043](#dec-043--local-development-environment), [DEC-045](#dec-045--package-manager-and-runtime-standardisation) | PostgreSQL engine APPROVED; formal ADR documentation, migration and implementation pending; SQLite still runs. | Version, driver/access/ORM, pooling/SQL/schema/data validation/rollback, hosting/region/budget/CI and recovery outstanding. | Data / Integration / Cloud / QA / System Design; PM coordination |
| ADR-004 | File Storage | [DEC-007](#dec-007--vault-inclusion), [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-020](#dec-020--media-formats-and-storage-limits), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-031](#dec-031--backup-and-recovery-objectives), [DEC-050](#dec-050--media-upload-recovery) | NOT STARTED; local filesystem AS-IS, provider/durability target unselected. | Private/public ownership, media volumes/cost, retention and restore needs. | Cloud / Data / Integration / Frontend / System Design |
| ADR-005 | Payment Integration | [DEC-001](#dec-001--payment-model), [DEC-002](#dec-002--commission-structure), [DEC-015](#dec-015--delivery-approval-and-revision-limits), [DEC-017](#dec-017--dispute-management), [DEC-018](#dec-018--refund-policy), [DEC-019](#dec-019--earnings-eligibility), [DEC-028](#dec-028--booking-agreement-preservation) | NOT STARTED; required sandbox lifecycle incomplete, live payments excluded. | Payment model/provider, commission/refund/confirmation/history rules; no provider approved. | Integration / Data / System Design / Frontend / QA; product/founders |
| ADR-006 | Identity Verification | [DEC-003](#dec-003--identity-verification-model), [DEC-004](#dec-004--identity-verification-priority), [DEC-021](#dec-021--informal-business-eligibility), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-027](#dec-027--publishing-review), [DEC-030](#dec-030--privacy-and-operational-responsibility) | NOT STARTED; manual workflow current, external provider unselected. | No-document definition, priorities/manual acceptability, evidence lifecycle/provider/privacy/budget. | Integration / Data / Cloud / System Design; product/privacy |
| ADR-007 | Notification Delivery | [DEC-010](#dec-010--messaging-budget), [DEC-036](#dec-036--notification-events-and-channels), [DEC-042](#dec-042--browser-push-notifications) | NOT STARTED; email/SMS abstraction/logger exists, operational delivery/WhatsApp absent. | Essential channels/events/failure/cost; optional push separate from WhatsApp. | Integration / Cloud / Frontend / QA / System Design |
| ADR-008 | Background Processing | [DEC-014](#dec-014--booking-acceptance-time-limits), [DEC-015](#dec-015--delivery-approval-and-revision-limits), [DEC-016](#dec-016--cancellation-expiration-and-no-shows), [DEC-018](#dec-018--refund-policy), [DEC-025](#dec-025--operational-ownership), [DEC-036](#dec-036--notification-events-and-channels), [DEC-041](#dec-041--offline-synchronisation-and-conflicts), [DEC-047](#dec-047--engineering-automation-and-quality-standards) | NOT STARTED; no operational worker mechanism established by audit. | Timeout/event/retry/monitoring ownership and justified server/background mechanism; browser sync support separate. | Integration / Data / Cloud / QA / System Design |
| ADR-009 | Hosting and Environments | [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-025](#dec-025--operational-ownership), [DEC-030](#dec-030--privacy-and-operational-responsibility), [DEC-032](#dec-032--deployment-and-environment-verification), [DEC-033](#dec-033--isolated-testing-environment), [DEC-043](#dec-043--local-development-environment), [DEC-044](#dec-044--postgresql-database-engine), [DEC-049](#dec-049--release-and-versioning-strategy) | NOT STARTED; configured hosts do not verify actual deployment or approve PostgreSQL hosting. | Approved spend/region/account/env ownership and isolated deployment/release feasibility. | Cloud / System Design / Data / QA; founders spend |
| ADR-010 | Authentication Strategy | [DEC-003](#dec-003--identity-verification-model), [DEC-013](#dec-013--minimum-administration-capabilities), [DEC-022](#dec-022--individual-client-eligibility), [DEC-027](#dec-027--publishing-review), [DEC-037](#dec-037--account-recovery-and-privileged-access), [DEC-039](#dec-039--minimum-offline-functionality) | NOT STARTED; sessions/global roles/memberships/reviewer grants are current evidence. | Phone/recovery, staff provisioning/revocation, conditional identity and offline shared-device access. | Integration / Frontend / Cloud / QA / System Design |
| ADR-011 | Observability | [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-023](#dec-023--analytics-definitions), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-025](#dec-025--operational-ownership), [DEC-030](#dec-030--privacy-and-operational-responsibility), [DEC-036](#dec-036--notification-events-and-channels), [DEC-041](#dec-041--offline-synchronisation-and-conflicts), [DEC-049](#dec-049--release-and-versioning-strategy) | NOT STARTED; no target monitoring/provider selected. | Metric/log minimisation, incident ownership, correlation/health/failed delivery/jobs/payments/sync and budget. | Cloud / QA / Integration / Data / System Design |
| ADR-012 | Backup and Recovery | [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-025](#dec-025--operational-ownership), [DEC-031](#dec-031--backup-and-recovery-objectives), [DEC-032](#dec-032--deployment-and-environment-verification), [DEC-044](#dec-044--postgresql-database-engine), [DEC-049](#dec-049--release-and-versioning-strategy) | NOT STARTED; PostgreSQL target engine known, recovery not demonstrated. | Objectives/owners, protected coordinated media/DB copies, restore/rollback and executed evidence. | Cloud / Data / QA / System Design |
| ADR-013 | PWA Architecture | [DEC-038](#dec-038--pwa-inclusion), [DEC-039](#dec-039--minimum-offline-functionality), [DEC-040](#dec-040--browser-and-device-support), [DEC-042](#dec-042--browser-push-notifications), [DEC-049](#dec-049--release-and-versioning-strategy) | NOT STARTED; supporting proposed capability, not an approved BR amendment. | Pilot scope/install/device/worker/update/push boundary and API/cache compatibility. | Frontend / Integration / Cloud / QA / System Design |
| ADR-014 | Offline Storage and Synchronisation | [DEC-024](#dec-024--personal-data-lifecycle), [DEC-028](#dec-028--booking-agreement-preservation), [DEC-038](#dec-038--pwa-inclusion), [DEC-039](#dec-039--minimum-offline-functionality), [DEC-040](#dec-040--browser-and-device-support), [DEC-041](#dec-041--offline-synchronisation-and-conflicts), [DEC-049](#dec-049--release-and-versioning-strategy), [DEC-050](#dec-050--media-upload-recovery) | NOT STARTED; local drafts versus online authority remain proposed. | Cache eligibility/account cleanup, storage/eviction, conflicts/version/retry/duplicates and old-client safety. | Frontend / Data / Integration / QA / Cloud / System Design; privacy |
| ADR-015 | Development Environment and Docker | [DEC-033](#dec-033--isolated-testing-environment), [DEC-043](#dec-043--local-development-environment), [DEC-044](#dec-044--postgresql-database-engine), [DEC-045](#dec-045--package-manager-and-runtime-standardisation), [DEC-047](#dec-047--engineering-automation-and-quality-standards) | NOT STARTED; PostgreSQL approved engine only, Docker/Compose not approved. | Host/container/OS/resources/version/lock/data/CI parity, startup/health/shutdown and onboarding. | Cloud / Integration / Data / Frontend / QA / System Design; PM |
| ADR-016 | Testing Methodology and TDD | [DEC-033](#dec-033--isolated-testing-environment), [DEC-040](#dec-040--browser-and-device-support), [DEC-046](#dec-046--test-driven-development), [DEC-047](#dec-047--engineering-automation-and-quality-standards) | NOT STARTED; TDD recommendation prepared, adoption pending. | Characterisation/test layers/fixtures, expected failures, manual methods and evidence ownership. | QA / implementation leads / System Design; PM |
| ADR-017 | Build Automation and Verification | [DEC-043](#dec-043--local-development-environment), [DEC-045](#dec-045--package-manager-and-runtime-standardisation), [DEC-046](#dec-046--test-driven-development), [DEC-047](#dec-047--engineering-automation-and-quality-standards), [DEC-048](#dec-048--git-workflow-and-contribution-standards), [DEC-049](#dec-049--release-and-versioning-strategy) | NOT STARTED; existing npm/scripts/CI preserved. | Portable Makefile/scripts/source-safe verify, quality gates/docs/contracts/migrations and workflow owners. | Integration / Frontend / Data / QA / Cloud / System Design |
| ADR-018 | Media Processing and Delivery | [DEC-007](#dec-007--vault-inclusion), [DEC-011](#dec-011--hosting-and-infrastructure-costs), [DEC-020](#dec-020--media-formats-and-storage-limits), [DEC-024](#dec-024--personal-data-lifecycle), [DEC-040](#dec-040--browser-and-device-support), [DEC-050](#dec-050--media-upload-recovery) | NOT STARTED; current raster/cap limits not approval of audio/video hosting. | Originals/previews/derivatives, recovery/quota/consent/bandwidth/durability affordability. | Frontend / Data / Integration / Cloud / QA / System Design; product |

The decisions above feed future target architecture (D-11/D-12), PostgreSQL data/migration planning (D-14–D-17), booking/payment/refund design (D-18–D-20), API/integration contracts (D-21–D-23), privacy/infrastructure (D-24–D-27), QA/engineering (D-28–D-35), PWA/offline (D-32) and media design (D-36). These remain planned outputs; none is created here.

## 22. Assumptions, Constraints and Outstanding Risks

| Assumption / constraint | Evidence position | Risk / clarification dependency |
|---|---|---|
| One Johannesburg township, tens initially, approximately 11 part-time students/nine workstreams | SUPPLIED CONTEXT; actual area/cohort/capacity/calendar unconfirmed | DEC-021/022/026/034; avoid multiple-township scope or invented lead deadlines |
| Near-zero budget and founder expenditure approval | Confirmed planning constraint; current provider costs/free-tier fitness NOT VERIFIED | DEC-010/011/031/043/044; include PostgreSQL/media/backups/transfer and a costed fallback |
| PostgreSQL target engine | SUPPLIED CONFIRMATION on 15 December 2026; engine only | DEC-044; version, driver/ORM, pooling, Docker/provider/region/budget, migration/CI/recovery still open; AS-IS SQLite unchanged |
| BR-09/10/13 proposed priority elevations | PENDING DECISION; original SHOULD/SHOULD/COULD remain | DEC-004/005/006; mandatory BR-08/14 constraints never depend on approval of these elevations |
| Sandbox held payments | Existing BR-06 MUST; current implementation only simulated | DEC-001/002/018/019; do not substitute direct-recording, promise live processing or count simulations as genuine earnings |
| Identity and personal-data handling | AUD-005 confirmed gaps; appropriate organisational privacy/retention review outstanding | DEC-003/024/030; resolve before real data collection; no invented legal periods/compliance certification |
| PWA/offline/push | Proposed supporting design priorities; pilot acceptance/browser/OS support unconfirmed | DEC-038–DEC-042; native apps excluded; no guaranteed background sync/push/durable browser storage |
| Sensitive local data | General offline caches must not default to identity documents, authentication secrets, private media or sensitive financial records | DEC-024/039/041; explicit design justification/privacy review for any sensitive persistence, account separation/logout cleanup and eviction/recovery limitations |
| Media formats/quota and mobile fit | Current 5 MiB cap/raster portfolios verified; representative workload/device/data costs NOT VERIFIED | DEC-007/020/040/050; do not assume video/audio hosting affordable or approved |
| Conflicts/retries/financial confirmation | AUD-007/010/016 confirm history/coordination gaps | DEC-028/041; preserve drafts, online authority, idempotency and stale-state handling; questions alone do not fix data integrity |
| Actual deployment, QA access and recovery | Configuration/test sources exist, runtime/deployment/restore not verified | DEC-025/031/032/033; require authorised isolated checks and real operator evidence |
| Responsible people and approvals | Roles documented; names/backup owners/formal decision authority mostly unconfirmed | DEC-025/030/034/035; do not infer staffed 24-hour operations or acceptance from drafted documents |

Original findings/severities remain in Section 20. New engineering/mobile needs originate in roadmap v0.2/clarification inputs, not fabricated audit findings. Logs/analytics must minimise personal data and exclude private documents, authentication secrets and financial credentials; operational responsibility and review remain decisions rather than a tooling purchase.

## 23. Work That Can Continue Before Stakeholder Confirmation

The rows below are **future work eligibility**, not work executed or additional file authorisation in this assignment. Once separately authorised, relevant slices can proceed without waiting for all 50 answers; explicit unresolved assumptions must remain visible and must not be treated as acceptance.

| Can progress independently of every answer | Safe boundary / input | Roadmap tasks / future output |
|---|---|---|
| Requirements decomposition of confirmed BRs | Preserve existing MUST/SHOULD/COULD and separate policy alternatives | SD-02-010–016; future D-03, not created here |
| Existing actor / AS-IS process modelling | Describe current roles/memberships/grants and actual workflows without choosing future permissions | SD-03-001/002/022; future D-05/D-06 |
| Existing entity identification and gap review | Reuse audit tables, constraints and missing-behaviour evidence | SD-05-001/002; future D-09/D-14 |
| PostgreSQL target modelling preparation | Engine fixed; conceptual/logical requirements and conversion risks may be explored while access/version/hosting remain open | SD-05-002/003/023; future D-14–D-16, no schemas/migrations now |
| Architecture options assessment | Evaluate reuse/maintainability/team/cost within approved engine boundary; do not finalise unsettled scope/providers | SD-04-001–004/023; future D-10 |
| API inventory/refinement and integration boundaries | Begin with 109 current patterns; mark provisional contracts and consumer dependencies | SD-07-001/002; future D-21/D-22 |
| Preliminary personal-data inventory | List actual current categories/purposes/access/unknowns; do not invent retention policy | SD-08-009; future D-25 |
| Testing strategy and evidence planning | Use source inventory/gaps, isolation and proposed methods; do not execute tests or change assertions | SD-09-001–014/111/112; future D-28/D-29 |

| Work needing conditional assumptions | What may be prepared | What cannot be finalised by assumption |
|---|---|---|
| Commissions / financial history | Compare illustrative models and rule-version requirements | Actual fees/collection/rounding/refund allocations: DEC-001/002/018/019 |
| Detailed booking windows | Compare supplied 24-hour/72-hour/24-hour proposals and state alternatives | Approved deadlines, reminders/expiry/non-response: DEC-014–DEC-016 |
| Refunds/disputes/payment confirmation | Identify event/audit/idempotency/evidence requirements | Eligibility/authority/provider/confirmed-payment meaning: DEC-001/017–DEC-019 |
| Identity verification | Evaluate outcome-only service/manual alternatives and privacy boundary | Provider/manual approval, document retention and launch priority: DEC-003/004/024/030 |
| PWA/offline | Assess shell/draft/online-only/compatibility options | Pilot acceptance, caching/sync/conflict/privacy/push: DEC-024/038–DEC-042 |
| Media | Identify original/preview/upload/bandwidth/retention candidate needs | Quotas, formats/audio/video/recovery and affordability: DEC-011/020/024/050 |
| Hosting/development | Evaluate PostgreSQL environment/connection/SQL compatibility and feasible hosting alternatives | Provider/region/spend/version/Docker/ORM/migration/recovery approval: DEC-011/031/032/043/044/045 |

Final target scope/rules, provider contracts, priority elevations, authoritative payment/refund agreement, privacy collection/retention, deployment spend and pilot acceptance require actual decisions and applicable verification. “Can progress” never means implementing against a hidden assumption or approving all design options.

## 24. Gate and Iteration Dependencies

Iteration 0 begins **11 January 2027**; **Gate 1 targets 24 January 2027**; **Gate 2 targets 21 March 2027**. PM confirms calendar, assessment weeks, capacity and iteration boundaries. No end-of-Iteration-1 date or individual stream deadlines are invented.

### 24.1 Gate 1 — critical design boundaries

| Required gate coverage | Decisions / known input | What must be explicit for review |
|---|---|---|
| Existing audit and preliminary dispositions | Completed static audit; DEC-035 reviewer authority | Acceptance/review status and reuse rationale, not assumed implementation readiness |
| Pilot scope / target context and container architecture | DEC-001/003–009/013/021/022/026/034/035; BR-08/14 constraints | Actors, included/deferred exposure, manual/provider boundaries and outstanding conditions; supporting PWA decisions distinguished |
| PostgreSQL pilot data model and migration plan | DEC-044 engine approved; DEC-002/019/024/028/031/041; remaining DEC-044 technical work | Agreement/history/privacy/consistency needs and migration validation/rollback dependencies; no ORM/provider chosen by inference |
| Major ADRs | ADR-001–ADR-012 as applicable; approved engine boundary only for ADR-003 | Options/review/approval authority and unresolved consequences; payment detail still due end of Iteration 1 |
| Iteration 1 API contracts | DEC-001/010/013/014/021/022/028/036/037 and selected feature scope | Producer/consumer auth/roles/validation/errors, agreement and essential delivery; provisional financial details visible |
| Personal data inventory | DEC-003/024/030/031/032; BR-14 mandatory | Actual categories/purposes/access/recipients/unknowns, responsible review and collection gates |
| Workstream dependencies and handover | DEC-025/034/035; elective lead technical inputs | Named confirmation process, capacity/review/escalation and ownership rather than unilateral technology choices |

**Supporting priorities, not additional approved mandatory Gate 1 documents:** PWA/offline eligibility/mobile objectives (DEC-038–DEC-041), environment/database implementation evaluation (DEC-043–DEC-045), standards/TDD/automation proposals (DEC-046–DEC-048) and media scope/storage feasibility (DEC-020/050). These may inform architecture/data/contracts but must not require completing every D-32–D-36 document or optional push before Gate 1.

### 24.2 End of Iteration 1 — booking and financial detail

| Required design outcome | Decision dependency | Evidence / unresolved boundary |
|---|---|---|
| Detailed booking lifecycle/agreement/time windows | DEC-014–DEC-017/028/036 | Actor transitions, unsuccessful outcomes, reminders/escalation and preserved accepted terms; supplied durations remain proposals |
| Payment lifecycle and provider/model ADR | DEC-001/002/018/019; ADR-005 | Retain sandbox MUST; evaluate provider and direct-recording model, initiation/hold/release/failure/confirmation; no live provider selected here |
| Commission calculations and earnings/refunds | DEC-002/018/019/028 | Approved rule/version/rounding, net refunds and honest completed-paid evidence |
| Disputes/refund responsibility | DEC-013/017/018/025/037 | Authorised reviewers/appeals/evidence, sandbox execution versus outside-platform records |
| Financial event history/idempotency and consistency | DEC-001/018/019/028/041/044 | Payment event/order/unknown outcome/reconciliation and duplicate/stale booking handling; engine approval alone does not deliver it |
| Needed sync/retry and engineering/test detail | DEC-033/041/046/047/050 | Scope-dependent reconnect/upload contracts and source-safe isolated validation strategy before affected implementation |

Provider selection, confirmation authority and explicit business policies must be recorded before final financial designs/contracts; early data/event requirements can proceed as candidate constraints.

### 24.3 Subsequent iterations

Rolling API contracts and architecture reviews precede dependent feature implementation. Resolve detailed PWA/media/client-version/release decisions as their slices approach, especially DEC-039–DEC-043/045–DEC-051 and remaining DEC-044 operational choices. Refinements need approved scope and consumer/lead review; documentation filenames do not impose new gate deadlines.

### 24.4 Gate 2 — implementation and verification evidence

| Readiness area | Decisions / responsible evidence | Acceptance boundary |
|---|---|---|
| Working regular-user journeys / unsuccessful outcomes | DEC-010/013–DEC-018/021/022/026/036/037; Integration/Frontend/Data, QA verifies | Phone/contact, discovery/booking/review and BR-08 paths actually work; do not count demo personas as real onboarding evidence |
| Financial correctness / truthful records | DEC-001/002/018/019/028/041; Data/Integration/Frontend/QA | Sandbox lifecycle/failure/refund, event/idempotency/reconciliation and genuine versus simulated earnings separation |
| Privacy readiness / staff operations | DEC-003/024/025/027/029/030/037; privacy/operator/technical leads | Approved handling/purposes, controlled evidence/access/lifecycle and incident ownership before real participant collection |
| PostgreSQL/media recoverability and release | DEC-011/025/031/032/044/049; Cloud/Data/Integration, QA verifies | Actual migration/validation/rollback, protected backup and tested restoration of associated data/media; provider/version/operations decisions resolved |
| Mobile / approved PWA/media support | DEC-020/038–DEC-042/050/051; Frontend/Cloud/Integration/QA | Real budget Android/mobile-data/device evidence, approved installation/offline/recovery/updates/accessibility and accurate support limits |
| Quality gates / operational acceptance | DEC-033/034/035/045–DEC-049; QA/Cloud/PM/product/technical leads | Actual test/build/contract/migration/deploy/rollback results, unresolved risks, owners and authorised pilot decision |

Documentation completion or database-engine selection does **not** establish pilot readiness. QA must report actual passed/failed/skipped/incomplete verification, environment/commit and limitations; authorised product/PM/founder acceptance and operational ownership remain necessary. Audit NOT READY FOR PILOT is not changed here.

## 25. Decision Recording and Change Management

### 25.1 Recording an actual response

Use Appendix B for each existing DEC. Record the authorised respondent/role, date, evidence, selected outcome and scope, conditions, rejected options, rationale, unresolved sub-questions, affected BR/namespace/AUD/ADR/task/document/API/data/QA dependencies and required follow-ups. Keep original preparation and subsequent responses distinguishable.

1. Validate the response's authority using DEC-035 and the appropriate business/technical/spending owner.
2. Limit any APPROVED outcome to the actual confirmed scope; leave unresolved sub-questions explicit.
3. Record proposed priority changes only as confirmed when the product/PM authority provides evidence; do not silently amend MUST scope.
4. Trace consequences and review cross-stream consistency before authorised SRS/rules/ADR/design baselining.
5. Request separate authorisation before modifying roadmap checkboxes, ADR-003 or other source documents; reference this DEC-044 confirmation rather than editing history here.
6. Preserve prior outcomes and mark DEFERRED/SUPERSEDED only with real authority/evidence and reconsideration/replacement references.

For DEC-044, retain the supplied 15 December 2026 engine confirmation and unknown original approval mechanism. Do not relabel every remaining implementation choice APPROVED, or count its open sub-questions as a second decision. No other decision receives an invented date or named approval.

### 25.2 Additional clarification handling

Attach newly discovered questions to the nearest existing decision. Examples: sandbox-provider capabilities under DEC-001, identity temporary transit under DEC-003/024, private media/offline storage under DEC-020/024/039/050, or tooling ownership under DEC-047/048/049. If no existing decision fits, record an unnumbered additional-clarification note for later review; do not allocate new DEC or BR identifiers in this assignment.

No responses are recorded beyond the supplied engine confirmation. Prepared recommendations, route assignments and a proposal to defer functionality do not count as APPROVED, DEFERRED or SUPERSEDED decisions.

## 26. Phase 2.1 Completion Criteria

### 26.1 Completed preparatory activities

| Activity | Evidence / completion boundary |
|---|---|
| Existing system static audit | Existing corrected D-01; review/runtime limitations preserved |
| Initial clarification question preparation and all 51 decisions identified | SUPPLIED CONTEXT from the System Designer; existing roadmap IDs retained |
| Group A–G organisation and 50 open-question sets | This assignment's grouping and this prepared D-02 |
| System Designer recommendations prepared | Supplied recommendations consolidated per record, not approved requirements |
| Review roles/routes identified | Roadmap role responsibilities and Sections 16–18; named ownership/acceptance still pending |
| PostgreSQL target engine confirmation recorded | DEC-044, confirmation supplied on 15 December 2026; engine only |
| D-02 preparation and source/document validation | This draft and Appendix D; document preparation is not stakeholder sign-off |

### 26.2 Outstanding before an agreed Phase 2.1 baseline

- Stakeholder discussions and focused technical evaluations.
- Actual attributable responses, named owner/authority confirmation and evidence.
- Confirmation or rejection of BR-09/10/13 proposed elevations and scope recommendations.
- Resolution or explicit authorised disposition of critical Gate 1 design dependencies.
- Formal ADR status and roadmap checkpoint updates through future authorised work.
- Remaining PostgreSQL implementation/environment/access/migration/recovery decisions.
- Reviewed, agreed requirements baseline with open conditions and responsibilities visible.

**Phase 2.1 is not declared formally approved or fully complete while required decisions remain outstanding.** Preparation/consolidation is complete for review; 50 decisions remain open and DEC-044's technical details remain pending. Phase 2.2 and Phase 2.3 are not executed or marked complete; the SRS and business rules document are not created.

## 27. Next Steps Towards the SRS

After separate authorisation, route the 15 initial discussion items, 13 focused technical follow-ups and remaining 22 owner reviews; record genuine responses and validate effects on confirmed BRs, namespaces, models/contracts and privacy/financial constraints. In parallel, progress eligible preparation from Section 23 without treating provisional assumptions as approved.

Before writing an agreed SRS, establish actors/eligibility, selected scope, accepted rules/alternative outcomes and measurable acceptance methods with owners; retain open decisions visibly where only a slice can be baselined. Use the approved PostgreSQL target engine while separately evaluating remaining technical choices. Plan the authorised roadmap/ADR-003 alignment and maintain audit-to-requirement-to-design-to-test traceability.

Future outputs remain planned inline paths: `requirements/03-software-requirements-specification.md` (D-03) and `requirements/04-business-rules.md` (D-04), plus relevant ADR/design updates. **Neither is created here.** No later design phase, target diagram, schema, migration, implementation, test execution or provider selection is performed by this assignment.

## Appendix A — Consolidated Decision Index

Exactly 51 unique detail records appear in Sections 8–15. This index repeats references for navigation only, not outcomes or additional records. Group counts are A 4, B 9, C 5, D 6, E 7, F 11, G 8 and Approved 1.

| Decision | Topic | Group | Priority | Status | Review route |
|---|---|---|---|---|---|
| [DEC-001](#dec-001--payment-model) | Payment model | A | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-002](#dec-002--commission-structure) | Commission structure | A | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-003](#dec-003--identity-verification-model) | Identity verification model | D | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-004](#dec-004--identity-verification-priority) | Identity verification priority | B | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-005](#dec-005--administration-dashboard-priority) | Administration dashboard priority | B | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-006](#dec-006--pilot-analytics-priority) | Pilot analytics priority | B | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-007](#dec-007--vault-inclusion) | Vault inclusion | B | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-008](#dec-008--studio-ai-inclusion) | Studio AI inclusion | B | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-009](#dec-009--job-posting-inclusion) | Job posting inclusion | B | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-010](#dec-010--messaging-budget) | Messaging budget | E | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-011](#dec-011--hosting-and-infrastructure-costs) | Hosting and infrastructure costs | E | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-012](#dec-012--repository-visibility) | Repository visibility | G | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-013](#dec-013--minimum-administration-capabilities) | Minimum administration capabilities | F | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-014](#dec-014--booking-acceptance-time-limits) | Booking acceptance time limits | C | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-015](#dec-015--delivery-approval-and-revision-limits) | Delivery approval and revision limits | C | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-016](#dec-016--cancellation-expiration-and-no-shows) | Cancellation, expiration and no-shows | C | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-017](#dec-017--dispute-management) | Dispute management | C | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-018](#dec-018--refund-policy) | Refund policy | A | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-019](#dec-019--earnings-eligibility) | Earnings eligibility | A | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-020](#dec-020--media-formats-and-storage-limits) | Media formats and storage limits | F | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-021](#dec-021--informal-business-eligibility) | Informal business eligibility | D | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-022](#dec-022--individual-client-eligibility) | Individual client eligibility | D | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-023](#dec-023--analytics-definitions) | Analytics definitions | F | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-024](#dec-024--personal-data-lifecycle) | Personal data lifecycle | D | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-025](#dec-025--operational-ownership) | Operational ownership | E | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-026](#dec-026--pilot-geographical-boundaries) | Pilot geographical boundaries | B | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-027](#dec-027--publishing-review) | Publishing review | D | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-028](#dec-028--booking-agreement-preservation) | Booking agreement preservation | C | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-029](#dec-029--ai-permissions-and-usage) | AI permissions and usage | F | P1 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-030](#dec-030--privacy-and-operational-responsibility) | Privacy and operational responsibility | D | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-031](#dec-031--backup-and-recovery-objectives) | Backup and recovery objectives | E | P0 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-032](#dec-032--deployment-and-environment-verification) | Deployment and environment verification | E | P0 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-033](#dec-033--isolated-testing-environment) | Isolated testing environment | E | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-034](#dec-034--iteration-calendar-and-workstream-ownership) | Iteration calendar and workstream ownership | G | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-035](#dec-035--architectural-decision-authority) | Architectural decision authority | G | P0 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-036](#dec-036--notification-events-and-channels) | Notification events and channels | F | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-037](#dec-037--account-recovery-and-privileged-access) | Account recovery and privileged access | F | P0 | PENDING DECISION | Owner review (Section 18.2) |
| [DEC-038](#dec-038--pwa-inclusion) | PWA inclusion | B | P1 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-039](#dec-039--minimum-offline-functionality) | Minimum offline functionality | B | P1 | PENDING DECISION | Initial shortlist (Section 17) |
| [DEC-040](#dec-040--browser-and-device-support) | Browser and device support | F | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-041](#dec-041--offline-synchronisation-and-conflicts) | Offline synchronisation and conflicts | F | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-042](#dec-042--browser-push-notifications) | Browser push notifications | F | P3 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-043](#dec-043--local-development-environment) | Local development environment | E | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-044](#dec-044--postgresql-database-engine) | PostgreSQL Database Engine | Approved | P0 | APPROVED — DATABASE ENGINE ONLY | Approved engine; remaining technical follow-up in DEC-044 |
| [DEC-045](#dec-045--package-manager-and-runtime-standardisation) | Package manager and runtime standardisation | G | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-046](#dec-046--test-driven-development) | Test-driven development | G | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-047](#dec-047--engineering-automation-and-quality-standards) | Engineering automation and quality standards | G | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-048](#dec-048--git-workflow-and-contribution-standards) | Git workflow and contribution standards | G | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-049](#dec-049--release-and-versioning-strategy) | Release and versioning strategy | G | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-050](#dec-050--media-upload-recovery) | Media upload recovery | F | P1 | PENDING TECHNICAL EVALUATION | Technical follow-up (Section 18.1) |
| [DEC-051](#dec-051--localisation) | Localisation | F | P2 | PENDING DECISION | Owner review (Section 18.2) |

## Appendix B — Stakeholder Response Recording Template

This is an **unpopulated future response template**, not a meeting record. Copy it within the relevant existing decision on an authorised update; do not create new DEC IDs or overwrite historical evidence.

| Response field | What to record when actually supplied |
|---|---|
| Existing decision ID / sub-question | Link to one of the 51 detail records; identify scope of the response |
| Respondent / role / authority | Actual name/role and evidence of decision authority under DEC-035; no assumed named approver |
| Discussion / confirmation date | Actual date/time and timezone where relevant; not the document preparation date by default |
| Response source / review route | Meeting note, written response or supported confirmation reference; restrict personal/confidential material |
| Selected outcome / status | One permitted status with exact approved scope and conditions; distinguish recommendations and unresolved sub-questions |
| Rationale / options not selected | Actual reason, constraints/trade-offs and material objections; do not invent consensus |
| Proposed versus confirmed BR priority | Original priority plus authorised change evidence if any |
| Affected requirements / findings | BRs, planned namespaces and existing AUD references; no fabricated findings |
| Affected design / implementation | ADR/D/task/API/data/UI/security/privacy/QA/infra/operations consequences |
| Owner / backup / follow-up | Confirmed responsible role/person, required checkpoint, review date if genuinely agreed and evidence needed |
| Remaining uncertainty / assumption | Unanswered technical/business points and gate impact; an approved slice is not approval of the whole record |
| Approval / change evidence | Who/what/when for actual acceptance; scope-change/spend authority where relevant |
| Authorised source-document updates | Planned roadmap/ADR/SRS/rule changes requiring separate authorisation; do not imply automatic file changes |
| Verification needed | Relevant tests/drills/reviews/device/provider evidence and current NOT VERIFIED limits |

For DEC-044, preserve the recorded confirmation source/date and engine-only boundary; add evaluated implementation responses without inventing an original approval mechanism.

## Appendix C — Source and Evidence References

### C.1 Repository evidence index

Code paths below are **repository-relative evidence**, not user-machine paths. Line ranges were checked for file existence/bounds during document validation; semantic conclusions remain source/audit-based and subject to review. No secrets, real personal records or provider calls are needed for these references.

| Area | Evidence | Meaning / limitation |
|---|---|---|
| Accounts / sessions | `api/routes/auth.mjs:32-83`; `api/domains/accounts/accounts.ts:107-113,140-163,226-239` | Email/Google/current-session logout and current registration/session boundary; missing phone/recovery findings through audit. |
| Contact delivery | `api/adapters/messaging.ts:6-24`; `api/server.mjs:81` | Email/phone interface and development logger; operational delivery not established. |
| Identity / business verification | `api/domains/trust/verification.ts:206-298` | SA ID/age/metadata/manual evidence/review; CIPC-based business gate and deletion at decision. |
| Reports / moderation | `api/domains/trust/verification.ts:301-380`; `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45` | Profile reports/trust admins and separate configured creator reviewers; not booking-dispute tools. |
| Booking states / terms / simulation | `api/domains/marketplace/booking.ts:14-19,47-54,124-131,166-185,284-307` | Actual states, immutable accepted terms fragment, validation and simulated secured flag. |
| Direct/job agreement | `api/routes/bookings.mjs:129-132`; `api/domains/marketplace/jobs.ts:250-262`; `api/domains/marketplace/store.ts:10-16` | Direct scope versus job deliverables and independent updates/unconditional booking storage. |
| Financial calculations / export | `api/domains/payments/settlement.mjs:1-31,37-114` | Two-sided commission, dynamic simulated earnings and labelled CSV, not provider transactions. |
| Assets / upload limits | `api/domains/vault/vault.ts:6-9,94-179`; `api/routes/vault.mjs:8-20`; `api/routes/bookings.mjs:174-187` | 5 MiB/50 MiB/100 limits, owner/export path and body/upload/delivery coordination. |
| Public/private copies / discovery | `api/domains/creators/hub.ts:158-194,237-241,356-377,490-520` | Publication consent/copies/review gate and coarse geography; shared dependencies. |
| Studio / AI | `api/domains/studio/studio.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; `api/domains/marketplace/matching.ts:171-194,240-255`; `api/routes/creator-review.mjs:106-120` | Draft approval/fallback and actual provider-data/advisory boundaries; no provider invoked. |
| SQLite AS-IS | `api/adapters/db.ts:3-16,21-47`; `api/config.mjs:18-28` | node:sqlite, PRAGMAs/migration transactions, current file/storage configuration; engine approval changes only TO-BE. |
| Storage / deployment declaration | `api/adapters/storage.ts:18-35`; `Dockerfile:4-21`; `render.yaml:3-14`; `vercel.json:4-11` | Local blobs, configured image/disk/region/proxy; no deployment or current-price verification. |
| Developer commands / CI | `package.json:5-20,42-44`; `scripts/dev.mjs:6-32`; `.github/workflows/ci.yml:3-52` | Current runtime/scripts/locked install/typecheck/tests/build/E2E configuration, not execution results. |
| Test fixtures / mobile simulation | `tests/helpers/fixtures.mjs:12-49`; `tests/e2e/playwright.config.ts:5-28` | Fixtures/seeded browser server/artifacts and emulated viewport; not physical-device evidence. |
| Regional presentation | `web/src/lib/format.ts:1-26`; `api/domains/trust/checks.ts` | Money/date formatting and SA validation context; explicit target timezone policy remains clarification. |
| Static inventories / missing capability boundaries | Audit Sections 9–25, 29 and Appendices A/B/D/F | Authoritative prior search boundaries for absent routes, analytics, providers, lifecycle and verification evidence; no new exploit/active testing. |
| Supplied confirmations / recommendations | This assignment; no invented file or transcript | Engine confirmation/date, groups, prepared recommendations, shortlist and review priorities are supplied project inputs. |

### C.2 Source-document navigation and negative-search scope

The required [roadmap](../SYSTEM_DESIGN_ROADMAP.md), [audit](../audits/01-existing-system-audit.md), [PRODUCT](../../../PRODUCT.md), [DESIGN](../../../DESIGN.md), [README](../../../README.md) and [historic system design](../../rebook/system-design.md) were read in full. Supporting system analysis, pilot proposal and demo terms were also read. Applicable on-disk instruction searches found no AGENTS.md in repository/checked ancestors; conversation-supplied instructions apply. No AGENTS.md work is planned or performed.

For absence claims, rely on the audit's complete endpoint/schema/adapter/test inventories and Appendix F.2 search boundaries, supplemented by read-only relevant code/config inspection. “Not found in the audited repository” does not certify an external organisation lacks a service or prove deployed configuration. Repository visibility, live provider behaviour, infrastructure prices/resources and real retained datasets remain NOT VERIFIED; no production/cloud dashboard is accessed.

## Appendix D — Document Validation Summary

| Validation area | Result / boundary |
|---|---|
| Structure | Document Control/contents, 27 numbered main sections and Appendices A–D; 51 decision detail sections use consistent fields and seven discussion/design/outcome blocks |
| Decision IDs / counts | DEC-001–DEC-051 exactly once as detail headings; A 4/B 9/C 5/D 6/E 7/F 11/G 8/approved 1; no additional decision IDs |
| Approval/status | One APPROVED engine-only record; 37 PENDING DECISION and 13 PENDING TECHNICAL EVALUATION = 50 open records; remaining DEC-044 technical work is not double-counted |
| Review routing | Exactly 15 shortlist, 13 technical and 22 remaining open-decision routes, mutually exclusive and exhaustive; all have prepared questions, no actual responses |
| BR / namespace traceability | All 14 original BRs/priorities and audit classifications preserved; 14 planned namespaces only; sandbox MUST and independent BR-08/14 intact |
| Audit / ADR traceability | All 21 original findings/severities and all 18 ADRs represented; technical verification/strength preservation need not invent stakeholder decisions |
| Roadmap references | All cited SD/ADR/D/DEC identifiers checked against v0.2; new engine confirmation explicitly noted without editing that source |
| Markdown / navigation | Heading hierarchy, table column counts, internal anchors, existing local links and balanced fences checked directly; no target diagrams generated |
| Technical evidence | Cited repository files/line bounds checked; no runtime tests/builds/provider/deployment/restore/mobile measurements performed |
| Sensitive content | No personal absolute paths or credential/secret values intentionally included; source snippets use variable/configuration names and file references rather than credentials; no legal/security certification |
| File boundary / Git | Only D-02 and required parent created; pre-existing roadmap/audit/user changes preserved; branch/HEAD unchanged, no staged/committed/pushed changes |
| Completion limit | Prepared D-02 is Draft — Pending Stakeholder Clarification; Phase 2.1 not formally approved/fully complete, SRS/business rules and subsequent design/implementation not executed |

The direct document inspection is necessary because it is untracked and ordinary Git diff excludes it. Source validation establishes document integrity, not application correctness, provider availability, approved business policies or pilot acceptance. No roadmap checkbox or review state is updated by this document's existence.
