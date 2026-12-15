# Rebook — Software Requirements Specification

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Identifier / version | D-03 / 0.2 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Created (Africa/Johannesburg) | 15 December 2026 |
| Last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Requirements Review |
| Source roadmap | [Master Roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.4 baseline; v0.5 synchronisation records this refinement |
| Source audit / clarification | [D-01](../audits/01-existing-system-audit.md) corrected v0.1; [D-02](02-requirements-clarification.md) v0.1 |
| Repository / branch / commit | `rebook` / `docs/system-design` / `ec8e696a9e67a5add500f6d59df27248e3cad8f2` |
| Companion rules | [D-04](04-business-rules.md) v0.2, refined after the initial independent document-quality review |
| Review status | v0.2 follows an initial independent document-quality review; current refinement self-checked, with formal stakeholder/technical/privacy review still pending |
| Approval boundary | PostgreSQL target engine confirmed 15 December 2026 through System Designer; no other new policy/provider/tooling choice approved |

## Table of Contents

1. [Introduction](#1-introduction)
2. [Purpose and Scope](#2-purpose-and-scope)
3. [Project Background and Product Objectives](#3-project-background-and-product-objectives)
4. [Source Documents and Requirements Authority](#4-source-documents-and-requirements-authority)
5. [Definitions, Acronyms and Terminology](#5-definitions-acronyms-and-terminology)
6. [Product Perspective and System Boundaries](#6-product-perspective-and-system-boundaries)
7. [Stakeholders and User Classes](#7-stakeholders-and-user-classes)
8. [Operating Environment](#8-operating-environment)
9. [Assumptions, Constraints and Dependencies](#9-assumptions-constraints-and-dependencies)
10. [Requirement Classification and Identification](#10-requirement-classification-and-identification)
11. [Original Business Requirements](#11-original-business-requirements)
12. [Actor and Permission Requirements](#12-actor-and-permission-requirements)
13. [Functional Requirements](#13-functional-requirements)
14. [Progressive Web Application and Offline Requirements](#14-progressive-web-application-and-offline-requirements)
15. [Media Management Requirements](#15-media-management-requirements)
16. [Non-Functional Requirements](#16-non-functional-requirements)
17. [Data Requirements](#17-data-requirements)
18. [External Interface Requirements](#18-external-interface-requirements)
19. [Security and Privacy Requirements](#19-security-and-privacy-requirements)
20. [Engineering and Development Requirements](#20-engineering-and-development-requirements)
21. [Business Rule Dependencies](#21-business-rule-dependencies)
22. [Acceptance Criteria and Verification Strategy](#22-acceptance-criteria-and-verification-strategy)
23. [Requirements Traceability Matrix](#23-requirements-traceability-matrix)
24. [Outstanding Decisions and Conditional Requirements](#24-outstanding-decisions-and-conditional-requirements)
25. [Pilot Scope and Exclusions](#25-pilot-scope-and-exclusions)
26. [Requirements Review and Change Control](#26-requirements-review-and-change-control)
27. [Completion and Approval Criteria](#27-completion-and-approval-criteria)

- [Appendix A — Functional Requirements Index](#appendix-a--functional-requirements-index)
- [Appendix B — Non-Functional Requirements Index](#appendix-b--non-functional-requirements-index)
- [Appendix C — Data and Engineering Requirements Index](#appendix-c--data-and-engineering-requirements-index)
- [Appendix D — Decision Dependency Index](#appendix-d--decision-dependency-index)
- [Appendix E — Source References and Validation Summary](#appendix-e--source-references-and-validation-summary)

## 1. Introduction

This SRS defines **what** Rebook must accomplish for a one-township pilot, with observable criteria and explicit pending parameters. D-03 defines capabilities and qualities; D-04 defines business conditions. It does not select a target architecture, provider, ORM or data schema.

Identifiable atomic obligations, source/rationale, conditions, verification and traceability are used as practical requirements-engineering principles. [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html) describes requirements-process/information-item guidance; its public description was consulted. No clause-by-clause assessment, standards certification or formal compliance is claimed.

## 2. Purpose and Scope

The audiences are founders/product owner, PM, System Design, Frontend, Integration, Data Engineering, QA and Cloud. The specification supports reviewable Gate 1 slices and later implementation work; authoring is not acceptance or pilot readiness.

| Included | Boundary |
|---|---|
| Original BR-01–BR-14 and detailed FR/NFR/DR/ER/EI requirements | Original priorities preserved; no new original BR |
| Current optional functionality | Classified separately from confirmed target scope |
| PostgreSQL target constraint | Engine only approved; SQLite remains implemented |
| PWA/offline, direct records, Studio, jobs and standalone Vault | Proposed/conditional scope and policy decisions remain explicit |
| Data/interface requirements | Logical/observable only; no SQL, schema, ERD, DFD, UML, OpenAPI or endpoint contracts |
| Financial demonstration | BR-06 sandbox held payments remains MUST; direct recording does not replace it; live platform processing excluded |

## 3. Project Background and Product Objectives

Rebook connects South African creatives to small businesses and potentially individual clients (DEC-022). The hackathon prototype contains substantial reusable functionality; this SRS is not a rewrite directive. Context: one Johannesburg township, tens of initial creatives/businesses, approximately 11 part-time students across nine workstreams and near-zero infrastructure spending with founder approval.

The principles are truth over hype, creator ownership/portability, work-based credibility, mobile/data-light use and human approval of AI content. AI never determines financial prices, settlements or payouts. [DESIGN.md](../../../DESIGN.md) remains the visual identity/token/presentation baseline; unrelated project preferences are not requirements.

Milestones remain Iteration 0 **11 January 2027**, Gate 1 **24 January 2027**, Gate 2 **21 March 2027**. PM confirms assessment weeks and iteration/handovers; no end-of-Iteration-1 date or new lead deadlines are invented.

## 4. Source Documents and Requirements Authority

| Source | Authority / limit |
|---|---|
| Confirmed BRs and supplied confirmations | Target obligations/priorities; PostgreSQL engine is the only newly approved technology boundary |
| [D-02](02-requirements-clarification.md) | Existing 51 decisions/recommendations/roles/routes: one engine outcome, 37 pending decisions and 13 technical evaluations; questions are not answers |
| [Roadmap v0.4 refinement baseline](../SYSTEM_DESIGN_ROADMAP.md) | Stable tasks/ADRs/deliverables/milestones; progress does not imply acceptance |
| [D-01](../audits/01-existing-system-audit.md) and code | Authoritative static assessment/current behaviour; implementation does not automatically approve target policy |
| [PRODUCT](../../../PRODUCT.md) / [README](../../../README.md) | Product principles versus current prototype claims; historical scope/fee inconsistencies remain visible |
| [DESIGN](../../../DESIGN.md) | Existing visual/mobile/accessibility conventions, not test results |
| [Historic design](../../rebook/system-design.md) / [analysis](../../rebook/system-analysis.md) | Supporting AS-IS context; old SQLite “decided” text does not override PostgreSQL target confirmation |
| Current assignment | Documentation/requirements authority, not responses to remaining business questions |

Audit baseline: 25 functional areas/nine physical backend directories; 109 method/path combinations; 29 tables including `schema_migrations`; 18 test files/121 statically identified cases; 21 findings; KEEP 9/REFACTOR 25/REBUILD 2. Readiness remains **NOT READY FOR PILOT**. No source count establishes a passing runtime test.

Preserved conflicts: sandbox MUST versus conditional direct recording (DEC-001); 10%-total proposal versus current 10% per party (DEC-002); manual ID uploads versus no-document objective (DEC-003/024); jobs excluded by PRODUCT but implemented (DEC-009); missing exact direct-booking deliverable snapshot (AUD-016/DEC-028); simulations versus genuine earnings (DEC-019); and current SQLite versus approved PostgreSQL (DEC-044). D-02 Section 3.2 records both positions.

## 5. Definitions, Acronyms and Terminology

| Term | Meaning |
|---|---|
| BR / FR / NFR / DR / ER / EI | Original business / functional / quality / logical data / engineering / interface requirement |
| RULE / AC | Business condition in D-04 / acceptance or verification criterion; neither is an executed test |
| DEC / ADR / AUD | Existing clarification decision / planned architecture record / original audit finding |
| Sandbox / simulated | Adopted non-live interface demonstration / current local secured flag or arithmetic; these are not equivalent |
| Confirmed payment | Evidence meeting the approved model; booking approval is not payment proof |
| Direct reported / acknowledged | Payer report / creator response outside Rebook; neither automatically provider-verified income |
| Original / public derivative | Private owned source bytes / separately permitted public representation |
| Local draft / authoritative action | Recoverable preparation / server-authorised business result; drafts do not accept/book/pay |
| Verification / quality | Identity/trading assurance is not proof of talent, authorship or a refund guarantee |
| TBC | Unconfirmed target/parameter; no final pass or policy claim until resolved |
| Static status | Code/config/test-source evidence only, not runtime acceptance |

## 6. Product Perspective and System Boundaries

The intended journey is Vault → Creator Hub → optional Studio preparation → discovery/booking → earnings. Shared original protection/publication/delivery/export must survive any standalone Vault UI reduction. BR-04 matching is independent of Studio; implemented job/application routes remain conditional DEC-009.

D-01 documents AS-IS web/API/SQLite/files/adaptors. No target container/module or data-flow diagrams are produced here. Section 18 specifies observable exchanges; exact contracts/architecture follow later.

Authoritative actions require current permission/state and an attributable result. Cached content, a local draft, pending upload, logged code or approved booking is not proof of a payment/provider or other server transaction.

## 7. Stakeholders and User Classes

D-02 Sections 16–18 preserve responsibilities: founders approve spending/business policy, product owner scope, PM capacity/authority, elective leads technology/operations evaluation, System Design coordination. Names/backup owners and formal authority remain DEC-025/034/035. Actor records describe current context and target conditions, not newly approved global roles.

### ACT-GUEST — Guest / unauthenticated visitor

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Browse permitted public creator/service information |
| Eligibility | No account required for approved public views |
| Responsibilities / permitted actions | Search/view eligible public content |
| Restricted actions | No private originals, participant work or admin actions |
| Authentication | No session for public read; protected actions require approved authentication |
| Verification | No default verification requirement for public read |
| Membership / capability model | No business membership implied |
| Relevant capabilities | Public discovery; request onboarding |
| Scope status | CONFIRMED public capability; exact guest action boundary conditional DEC-022/027 |

### ACT-CREATOR — Creator

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Maintain owned professional records and undertake paid work |
| Eligibility | Eligible account/cohort; target identity/publication gates DEC-003/004/027 |
| Responsibilities / permitted actions | Edit own Hub/services, manage owned assets, respond/deliver/review reply where adopted |
| Restricted actions | No other creator's assets or requester/financial/operator powers by default |
| Authentication | Authenticated for private/authoring actions |
| Verification | Identity/contact/publication policy pending; prototype manual gates are AS-IS |
| Membership / capability model | Global creator role; may hold other scoped capabilities |
| Relevant capabilities | FR-HUB/SERVICE/VAULT/BOOK/DELIVERY/EARN |
| Scope status | Confirmed user class; detailed eligibility/grants CONDITIONAL |

### ACT-MANAGER — Business manager

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Represent a business for discovery/booking/work approval |
| Eligibility | Approved business/manager eligibility including informal route DEC-021 |
| Responsibilities / permitted actions | Act only for businesses with approved membership |
| Restricted actions | Global manager label alone cannot access another business or private creator data |
| Authentication | Authenticated with current scoped membership |
| Verification | Contact/identity/business gates DEC-003/021/037 |
| Membership / capability model | Business-specific manager membership plus current global account role |
| Relevant capabilities | FR-MATCH/BOOK/DELIVERY/PAY and conditional JOB |
| Scope status | Confirmed intended class; exact gates/grant process CONDITIONAL |

### ACT-CLIENT — Individual client

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Request creative work in a personal capacity |
| Eligibility | Pilot participation pending DEC-022/026 |
| Responsibilities / permitted actions | Own eligible requests, review/confirm/dispute according to policy |
| Restricted actions | No business-manager powers without separate membership |
| Authentication | Authenticated for protected work |
| Verification | Contact/identity requirements DEC-003/022/037 |
| Membership / capability model | Current global client role; personal bookings not shared business authority |
| Relevant capabilities | FR-MATCH/BOOK/DELIVERY/REVIEW |
| Scope status | Existing implemented class; pilot inclusion CONDITIONAL |

### ACT-ADMIN — Administrator

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Perform approved verification/oversight/moderation operations |
| Eligibility | Provisioned non-demo staff under DEC-013/037 |
| Responsibilities / permitted actions | Only granted, purpose-bound administrative actions |
| Restricted actions | No blanket private access or self-interested decisions from a role label |
| Authentication | Approved privileged authentication; proposed MFA remains DEC-037 |
| Verification | Staff proof/provisioning policy TBC |
| Membership / capability model | Current global admin exists; no ordinary provisioning flow found |
| Relevant capabilities | FR-ADMIN/REPORT, scoped TRUST/DISPUTE/REFUND |
| Scope status | BR-10 SHOULD; minimum tools/MUST elevation and grants pending |

### ACT-ID-REVIEW — Identity verification reviewer

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Decide permitted assurance cases |
| Eligibility | Explicit approved assurance/reviewer grant |
| Responsibilities / permitted actions | View minimum case evidence and record reasoned outcome |
| Restricted actions | No self-review/unapproved document retention or creative-quality claims |
| Authentication | Privileged authenticated human or approved service result |
| Verification | Approved reviewer/provider assurance DEC-003/013/037 |
| Membership / capability model | Prototype identity review uses admin role; target is a capability, not a newly approved global role |
| Relevant capabilities | FR-TRUST |
| Scope status | CONDITIONAL reviewer assignment/assurance model |

### ACT-PUB-REVIEW — Creator publication reviewer

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Review publication where an additional gate is approved |
| Eligibility | Explicit target grant and DEC-027 scope |
| Responsibilities / permitted actions | Approved publication/reports review only |
| Restricted actions | Not automatically global admin, identity verifier or financial resolver |
| Authentication | Authenticated scoped reviewer |
| Verification | Prototype configured non-demo reviewer IDs; target rules pending |
| Membership / capability model | Configured grant is distinct from global roles/business memberships |
| Relevant capabilities | FR-HUB/REPORT/ADMIN |
| Scope status | Existing optional capability; pilot policy CONDITIONAL |

### ACT-SUPPORT — Operational support

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Handle support/escalation and coordinated recovery |
| Eligibility | Confirmed operator/backup and granted purpose DEC-025/037 |
| Responsibilities / permitted actions | Approved support/incident case actions |
| Restricted actions | No implicit unrestricted account impersonation, money or evidence access |
| Authentication | Approved staff/service authentication |
| Verification | Provisioning/assurance/revocation pending |
| Membership / capability model | No new global support role is approved; duties use reviewed grants |
| Relevant capabilities | FR-ACCOUNT/ADMIN/DISPUTE plus operational requirements |
| Scope status | CONDITIONAL responsibilities; names/hours pending |

### ACT-PROVIDER — External service provider

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Supply approved identity/auth/message/AI/storage/sandbox outcomes |
| Eligibility | Chosen only under later scope/privacy/budget review |
| Responsibilities / permitted actions | Permitted technical exchanges and attributable outcomes |
| Restricted actions | No user role, unauthorised data sharing or autonomous AI financial approval |
| Authentication | Approved service credentials/callback/source assurance, never values in documents |
| Verification | Provider verification/contract boundaries pending |
| Membership / capability model | Adapter identity/capability, not business membership |
| Relevant capabilities | EI-AUTH/MSG/PAY/TRUST/AI/STORAGE/OBS |
| Scope status | CONDITIONAL provider choices; none selected here |

### ACT-PROCESS — Background/system process

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Perform adopted scheduled/retry/lifecycle work |
| Eligibility | Mechanism justified later under ADR-008 |
| Responsibilities / permitted actions | Approved operation classes using bounded service authority |
| Restricted actions | No synthetic human consent, payment approval or universal browser sync guarantee |
| Authentication | Scoped service identity if adopted |
| Verification | Process authority/configuration review required |
| Membership / capability model | Not a new human/global role; worker mechanism NOT STARTED |
| Relevant capabilities | Lifecycle/retry/notification/retention requirements |
| Scope status | CONDITIONAL implementation mechanism; requirements do not deploy a worker |

### ACT-CASHIER — Cashier

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Existing campaign purchase/redemption activity |
| Eligibility | Current business-scoped cashier context |
| Responsibilities / permitted actions | Only existing scoped campaign duties when activated |
| Restricted actions | No manager/global financial privileges by membership name alone |
| Authentication | Authenticated/current relevant membership |
| Verification | Pilot applicability not currently required |
| Membership / capability model | Cashier membership/global label distinction from audit |
| Relevant capabilities | Existing campaign/cashier context only |
| Scope status | Outside current required pilot; no deletion or new activation approval |

### ACT-LEARNER — Learner

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Existing Academy enrolment/submission activity |
| Eligibility | Current learner/Academy eligibility |
| Responsibilities / permitted actions | Existing owned learning/submission functions |
| Restricted actions | No creator/business/admin privileges merely as learner |
| Authentication | Authenticated for owned Academy actions |
| Verification | Academy rules are AS-IS, not new pilot requirements |
| Membership / capability model | Global learner may coexist with creator |
| Relevant capabilities | Existing Academy only |
| Scope status | DEFERRED — Academy explicitly outside pilot |

### ACT-INSTRUCTOR — Instructor

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Existing course/review capability |
| Eligibility | Current instructor grant/capability |
| Responsibilities / permitted actions | Existing own course and assigned learner review actions |
| Restricted actions | Not a global instructor role or general admin |
| Authentication | Authenticated scoped grant |
| Verification | Existing Academy gate context only |
| Membership / capability model | Capability/grant, not a global role |
| Relevant capabilities | Existing Academy only |
| Scope status | DEFERRED — Academy explicitly outside pilot |

### ACT-MENTOR — Mentor

| Actor attribute | Definition / boundary |
|---|---|
| Purpose | Existing assigned mentorship approvals/share calculations |
| Eligibility | Current booking assignment if present |
| Responsibilities / permitted actions | Only assigned existing mentor approval functions |
| Restricted actions | Not a global role or unrestricted booking-party access |
| Authentication | Authenticated assignment check |
| Verification | No new pilot eligibility approved |
| Membership / capability model | Booking-specific assignment; not business membership/global mentor role |
| Relevant capabilities | Existing mentored-booking context |
| Scope status | Not required for current pilot; applicability conditional DEC-002/009/028 |


Existing-role evidence: D-01 Section 14/Appendix C; `api/domains/accounts/accounts.ts:33-50`; `api/domains/marketplace/booking.ts:140-158,437-448`; `api/routes/creator-review.mjs:39-45`. Instructor/mentor are capabilities, not global roles.

## 8. Operating Environment

| Layer / condition | AS-IS / target boundary |
|---|---|
| Browser/runtime | React/TypeScript/Vite and Node 24 declared AS-IS; changes require lead evaluation, not automatically approved |
| Relational data | SQLite/`node:sqlite` AS-IS; PostgreSQL engine APPROVED by System Designer confirmation on 15 December 2026 |
| Remaining PostgreSQL choices | Version, driver/direct SQL/ORM, Docker/Compose, provider/region/budget, pooling, schema/SQL conversion, migration/validation/rollback/CI/backups PENDING; implementation NOT STARTED |
| Devices/network | Budget Android/slow unreliable mobile data; 390px is existing design context, not measured acceptance; matrix/targets DEC-040 |
| Developer hosts | Windows/WSL/Linux and host/container evaluation DEC-043; no configuration written |
| Media/storage | Local filesystem and 5 MiB per file/50 MiB/100 assets AS-IS; target quota/format/durability/cost DEC-020/024/031 |
| Providers/environments | Google/Gemini code exists, messaging logger only; actual deployment, sandbox/identity/WhatsApp/analytics delivery and recovery unverified; no provider chosen |

## 9. Assumptions, Constraints and Dependencies

Validation-owner **roles**, affected requirements and consequences are explicit below, derived from D-02 responsibilities. Individual assignment/owner agreement, answers and targets remain pending.

| Assumption / constraint | Validation owner role | Affected requirements / decisions | Consequence / handling if false |
|---|---|---|---|
| Confirmed BRs and one target engine suffice for a draft; policies remain unresolved | System Design / product owner | All BRs; DEC-001–DEC-051 | Freeze only confirmed scope; if policy changes, revise impacted requirements/rules and criteria before baselining |
| Initial cohort is one township and tens of participants; exact eligibility/load unknown | PM / product owner; Data/QA validate workload | BR-01/02/03/05; DEC-021/022/026/034 | Wrong area/cohort changes actor/discovery/media/load acceptance; no enterprise workload assumed |
| Near-zero budget can support essential delivery/storage/recovery | Founders / Cloud / Integration | BR-01/05/06/14; DEC-010/011/031 | If infeasible, escalate cost/scope options; do not silently replace mandatory phone/sandbox or lose recoverability |
| PostgreSQL engine fixed, operational/access/migration design still open | Data / Integration / Cloud / QA; PM coordinates | DEC-044; ADR-003; NFR-INTEGRITY-001 | Compatibility or cost issues require documented design/consequence review, not an unauthorised switch or ORM selection |
| Identity assurance can meet approved minimisation and participant eligibility | Product/privacy owner / Integration | BR-09/14; DEC-003/004/021/024/030 | If provider/manual route unacceptable, real identity collection remains gated; privacy remains mandatory irrespective of priority |
| Booking/refund/dispute/earnings policies can be agreed without silent transaction assumptions | Product/operations / Data / Integration / QA | BR-05–BR-08/11; DEC-001/002/014–019/028/041 | Until agreed, mark policy-dependent acceptance blocked/conditional; no automatic money release or genuine earnings claim |
| Actor grants and support ownership will be explicitly agreed | PM / operations / Integration / privacy owner | BR-08/10/14; DEC-013/025/035/037 | Without grants/owners, no safe operational sign-off; do not equate demo admin with production provisioning |
| PWA/browser/offline features are supportable on representative physical devices | Frontend / QA; product scope acceptance | BR-01 context; DEC-024/038–042 | Unsupported sync/push/storage needs graceful fallback and honest data-loss limits; no implicit native-app scope |
| Realistic assets fit an approved affordable data-light workflow | Product / Frontend / Cloud / Integration / Data | BR-02/05/14; DEC-007/020/024/050 | If sizes/types exceed current cap or budget, review previews/delivery/limits; video/audio hosting is not automatically required |
| Metrics and language additions are scoped separately from core journeys | Product/PM / Data / Frontend | BR-13; DEC-006/023/051 | No analytics elevation/additional languages inferred; avoid fictional participation and unnecessary personal data |
| Current sources are static implementation evidence only | QA / technical leads / Cloud | All BRs; AUD-015; DEC-031/032/033/040 | If runtime/deployment/device behaviour differs, record defect/environment/scope evidence and update authorised documents without fabricating passing results |

No new DEC IDs are allocated. The 15 initial meeting, 13 technical and 22 other D-02 routes remain open; DEC-044 retains technical sub-questions without being counted again.

## 10. Requirement Classification and Identification

| Dimension | Interpretation |
|---|---|
| Approval | CONFIRMED from BR/explicit decision/project constraint; PROPOSED recommendation; CONDITIONAL decision-dependent; DEFERRED explicit exclusion; SUPERSEDED confirmed replacement |
| Priority | MUST/SHOULD/COULD/WONT FOR THIS PILOT; inherited BR or independent proposed priority stated separately. Conditional priority is not scope approval |
| Implementation | IMPLEMENTED/PARTIALLY IMPLEMENTED/SIMULATED/INTERFACE ONLY/DOCUMENTED ONLY/NOT IMPLEMENTED/NOT VERIFIED refer only to static current evidence |
| Wording | Confirmed “shall” is binding at stated scope. Proposed/conditional “shall” is expressly guarded by adoption/approval, not binding now |
| Policy dependencies | Confirmed capability does not approve linked conditional actor/rate/window/content rules; those remain review parameters |
| IDs | Sequential per namespace. FR-DATA covers rights functions; DR covers logical information. AC-<requirement ID>-01/02 identifies criteria |
| Authoritative definitions | One requirement definition; indexes/matrices reference it. Rules are defined once in D-04 |
| Verification | Future test/inspection/demonstration/analysis in authorised isolated contexts; no criterion claimed passing |

Family evidence/workstream and verification-method defaults are shared; each FR names its own initiating and affected actors. Its criteria, rather than a generic postcondition, state the observable successful/refused/incomplete result. No schema/endpoint/algorithm is implied.

For compact definitions, the normative reading is: for each CONFIRMED NFR, **the system shall achieve that record’s Required outcome** under its stated measurement conditions and target status; for each CONFIRMED DR, **the system shall handle the identified information for its stated purpose within that record’s access, integrity and lifecycle boundaries**; for each CONFIRMED EI, **the system shall perform the stated exchange within that record’s authority, failure and data-protection boundaries**. These templates are part of each identified definition, not additional requirements. For PROPOSED or CONDITIONAL records the same obligation applies only after the cited adoption/scope/policy approval; TBC values remain unresolved. An ER describes an engineering-workflow obligation only if its proposed adoption is approved. This wording neither approves unknown parameters nor permits a final acceptance pass before they are resolved.


### 10.1 Approval, applicability and priority provenance

| Approval | Applicability | Interpretation |
|---|---|---|
| CONFIRMED | Pilot capability or agreed project requirement | Source BR/decision/principle establishes the obligation; its original MUST/SHOULD/COULD remains independent |
| CONFIRMED | Within an enabled capability | Truth, ownership, privacy and authoritative-state constraints apply whenever the capability operates; they do not approve inclusion of optional direct records/PWA/analytics |
| CONDITIONAL | Pending scope or policy | The cited decision must establish applicable behaviour/parameters; capability priority is proposed unless directly required by an original BR |
| PROPOSED | Recommendation or implementation approach | Existing code or a D-02 recommendation is not approval; any priority expresses a recommendation until adopted |
| DEFERRED | Explicit pilot exclusion | Existing functionality may remain; no deletion or new stakeholder deferral is inferred |

A mandatory parent does not elevate every linked feature. “MUST within an enabled capability” means the safeguard cannot be bypassed if that capability is used; it does not make that capability pilot-wide mandatory. Binding geographic support is distinct from undecided area semantics. Mandatory BR-08/14 outcomes survive the identity/admin priority decisions. Appendix E records every classification and priority-provenance correction from v0.1.

## 11. Original Business Requirements

| BR ID | Requirement | Original confirmed priority | Proposed change | Audit implementation | Decomposition |
|---|---|---|---|---|---|
| BR-01 | Phone registration and mobile accessibility | MUST | None | NOT IMPLEMENTED | FR-AUTH/ACCOUNT; NFR-PERF/ACCESS; PWA/offline separately proposed |
| BR-02 | Creator profile and portfolio | MUST | None | PARTIALLY IMPLEMENTED | FR-HUB/SERVICE/VAULT/MEDIA |
| BR-03 | Creative discovery | MUST | None | IMPLEMENTED | FR-MATCH; conditional FR-JOB |
| BR-04 | Recommendations and explanations | MUST | None | IMPLEMENTED | FR-MATCH; AI guards independent of Studio |
| BR-05 | Booking management and notifications | MUST | None | PARTIALLY IMPLEMENTED | FR-BOOK/DELIVERY/NOTIFY |
| BR-06 | Sandbox held payments | MUST | Removal needs approved scope change | SIMULATED | FR-PAY/REFUND; direct recording conditional |
| BR-07 | Eligible completed-booking reviews | MUST | None | IMPLEMENTED | FR-REVIEW |
| BR-08 | Unsuccessful outcomes | MUST | None | NOT IMPLEMENTED | FR-BOOK/DELIVERY/DISPUTE/REFUND |
| BR-09 | Identity verification | SHOULD | Proposed MUST — unconfirmed | PARTIALLY IMPLEMENTED | FR-TRUST; BR-14 privacy independent |
| BR-10 | Administration dashboard | SHOULD | Proposed basic MUST — unconfirmed | PARTIALLY IMPLEMENTED | FR-ADMIN/REPORT; BR-08 resolution independent |
| BR-11 | Earnings records | SHOULD | None | PARTIALLY IMPLEMENTED | FR-EARN/PAY |
| BR-12 | WhatsApp notifications | COULD | None | NOT IMPLEMENTED | FR-NOTIFY-007; SMS/email interface/push distinct |
| BR-13 | Pilot analytics | COULD | Proposed SHOULD — unconfirmed | DOCUMENTED ONLY | FR-ANALYTICS |
| BR-14 | Personal information protection | MUST / CONSTRAINT | None | PARTIALLY IMPLEMENTED | FR-DATA; NFR-SEC/PRIV and controlled data/media lifecycle |

Audit totals remain 3 IMPLEMENTED / 6 PARTIALLY IMPLEMENTED / 1 SIMULATED / 0 INTERFACE ONLY / 1 DOCUMENTED ONLY / 3 NOT IMPLEMENTED; 14 original BRs. Granular record statuses below do not amend this baseline.

## 12. Actor and Permission Requirements

This is a requirements-level boundary, not a new approved RBAC/grant design. Exact actor/verification/grant conditions are pending; server-side checks remain authoritative regardless of UI visibility.

| Actor | Own/private access | Business/booking scope | Privileged actions | Requirement/policy boundary |
|---|---|---|---|---|
| Guest | Public permitted subset only | No protected commitment | None | FR-HUB-007; RULE-ROLE-001 |
| Creator | Own permitted assets/profile/records | Assigned creator work only | No implicit staff powers | FR-BOOK-018; DEC-003/027/037 |
| Manager | Own account and specific membership | Particular business, not all businesses | No implicit global oversight | RULE-ROLE-002; DEC-021/037 |
| Individual client | Own eligible personal work | Conditional pilot inclusion | None without separate approved grant | DEC-022/037 |
| Administrator | Purpose/resource scope only | Oversight if explicitly granted | Audited approved capability; not every private record | DEC-013/017/018/037 |
| Identity reviewer | Minimum permitted case evidence | No implicit payment authority | Approved assurance decision only | DEC-003/013/024 |
| Publication reviewer | Permitted samples/report cases | No manager/financial authority | Separate grant/capability | DEC-027/037 |
| Support/process | Approved task purpose only | No implicit impersonation | Scoped identity/audit; no synthetic consent | DEC-025/035/037; ADR-008 |

Multi-role combinations retain every ownership, membership and lifecycle boundary. Cashier/learner/instructor/mentor contexts in Section 7 do not expand pilot privileges. Requirements distinguish confirmed private-access constraints from conditional target grants.


### 12.1 Operation-specific responsibility boundaries

The primary actor in each FR is authoritative for modelling. An affected actor has no operational authority merely by receiving an outcome. Providers supply evidence; scoped system processes enforce approved rules; neither supplies human consent. The following matrix is a compact review aid, not an approved grant design.

| Capability | Initiator → affected participants | Required relationship / verification boundary | Requirement and decision references |
|---|---|---|---|
| Create request | Eligible client or business manager → booked creator | Own personal request or current membership of the booking business; adopted contact/cohort gates | FR-BOOK-001/002; DEC-003/009/021/022/026/037 |
| Accept / decline | Booked creator → requester | Assigned creator and eligible requested/current agreement; no requester acceptance power | FR-BOOK-003/004; DEC-014/016/028 |
| Confirm / expire | Authorised system process → both parties | Recorded acceptance/current confirmation prerequisites or adopted expiry condition; no synthetic party consent | FR-BOOK-005/006/013; DEC-014/016 |
| Cancel / report no-show | Eligible booking party → other party / authorised reviewer | Participation plus approved stage/evidence/reason policy; not automatic fault/refund | FR-BOOK-012/014; DEC-016/017/018 |
| Submit / redeliver | Booked creator → authorised requester | Assigned creator, eligible work state, permitted files; completed upload before delivery | FR-DELIVERY-001/006; DEC-015/028 |
| Approve / request changes | Authorised requester → booked creator | Individual owns request or manager has the particular business membership; current delivered version | FR-DELIVERY-004/005; DEC-015/022/028 |
| Submit / resolve dispute | Eligible party submits; granted reviewer resolves → parties | Separate party participation and case-resolution grant; assignment/conflicts remain conditional | FR-DISPUTE-001/004/005; DEC-013/017/025/037 |
| Initiate / process sandbox payment | Eligible payer initiates; authorised processor handles provider result → parties | Eligible booking/amount and attributable sandbox evidence; creator acceptance is not provider proof | FR-PAY-001–007; DEC-001/015/017 |
| Report / acknowledge outside payment | Payer reports; intended creator responds → other party | Only if direct recording adopted; own booking, separate identities, no independent verification implied | FR-PAY-010/011; DEC-001/019 |
| Request / approve / execute refund | Eligible party requests; granted reviewer decides; authorised processor executes → parties | Distinct authority at each stage; direct returns are reports/acknowledgements only if adopted | FR-REFUND-001–007; DEC-001/016/018 |
| Apply / decide identity or business verification | Subject/representative submits; correctly granted assurance process decides → subject | Own case or approved representation; correct identity/business-purpose authority, not publication grant | FR-TRUST-001–011; DEC-003/004/021/024/037 |
| Publish / review creative samples | Creator permits publication; publication reviewer only if selected → public audience | Owned/permitted sample and adopted publication gate; identity assurance is not quality review | FR-HUB-004/005; FR-SERVICE-003; DEC-003/027 |
| Retrieve original / delivery / public preview | Owner / permitted requester / public viewer respectively | Distinct audiences; public sample does not disclose original or grant owner permission | FR-VAULT-003; FR-DELIVERY-003; FR-HUB-007; BR-14 |
| Grant / remove staff access | Explicit staff-access authority → affected reviewer/operator | Approved provisioning purpose and resource scope; no self-grant or implicit demo authority | FR-ADMIN-006/008; DEC-013/027/037 |
| Recover local draft | Same-account owner → sync/server process only on explicit submission | Approved offline scope, retained eligible draft, current authentication before authoritative submission | FR-OFFLINE-001–005; DEC-024/038–041 |

## 13. Functional Requirements

### Family defaults and interpretation

Each FR states its own primary actor, affected participants and required relationship; family actor lists are context, not permission grants. The requirement-specific criteria define observable success/failure and retained state. Family workstream/evidence context is inherited; unresolved parameters remain linked decisions. Authority/relationship fields state required conditions, not evidence that a pending policy or grant is approved.

IMPLEMENTED means a located current behaviour, not a pass or automatic equivalence with every proposed target parameter. All capability classes and current-status labels are independent.

### FR-AUTH — Registration and authentication

| Shared family field | Value |
|---|---|
| Actors / workstreams | Account applicant or authenticated account owner; Integration / Frontend / QA |
| Source purpose | BR-01, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); ADR-010 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Subject/contact/session fixtures and client-visible authentication results; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; current restrictions are not automatic target policy approval |

#### FR-AUTH-001 — Phone registration

**Approval / priority:** CONFIRMED; MUST — Derived from BR-01 at the capability's stated scope.  
**Primary / initiating actor:** Account applicant. **Affected / secondary participants:** Account owner once registered; messaging service.  
**Authority / relationship:** Applicant supplies a phone number they can verify; cohort gates remain DEC-026/037.
**Requirement:** The system shall provide an account-registration path using a phone number without requiring an email address.  
**Preconditions:** approved eligible pilot applicant, phone syntax policy available. **Trigger:** applicant submits phone registration.
**Source / dependencies:** BR-01, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility), [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-001-01 | An eligible applicant supplies a valid phone number and required non-email details. Registration creates an attributable account or pending-registration reference; the applicant can continue phone verification without entering an email address. |
| AC-FR-AUTH-001-02 | Submitting a phone number that fails the adopted normalisation rules produces a field-specific correction message and no new account. |

#### FR-AUTH-002 — Contact challenge issue

**Approval / priority:** CONFIRMED; MUST — Derived from BR-01 at the capability's stated scope.  
**Primary / initiating actor:** Applicant or account owner requesting contact verification. **Affected / secondary participants:** Messaging service.  
**Authority / relationship:** Challenge belongs to the requesting subject/contact; sending does not grant identity verification.
**Requirement:** The system shall create an attributable verification challenge for an authorised contact-verification request.  
**Preconditions:** contact belongs to requesting account under approved contact policy. **Trigger:** owner requests verification.
**Source / dependencies:** BR-01, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-002-01 | A verification request for the subject's permitted contact produces a challenge associated with that contact and a pending verification state. The response states the delivery-attempt outcome without declaring the contact verified. |
| AC-FR-AUTH-002-02 | A request to issue a challenge for another account without recovery authority is refused; no challenge is associated with that other account. |

#### FR-AUTH-003 — Contact verification

**Approval / priority:** CONFIRMED; MUST — Derived from BR-01 at the capability's stated scope.  
**Primary / initiating actor:** Subject submitting a contact code. **Affected / secondary participants:** Authentication component; account owner.  
**Authority / relationship:** Proof must belong to this subject/contact and meet the approved code policy.
**Requirement:** The system shall mark a contact verified only after successful challenge validation.  
**Preconditions:** matching active challenge exists. **Trigger:** owner submits a challenge response.
**Source / dependencies:** BR-01, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-003-01 | A pending subject enters the correct unused code within its approved validity window. Only the corresponding contact changes to verified; identity/business verification status is unchanged. |
| AC-FR-AUTH-003-02 | An incorrect code leaves that contact unverified and returns a verification-failed message; account access is not granted by the failed proof. |
| AC-FR-AUTH-003-03 | An otherwise correct code submitted after its approved expiry is rejected as expired; obtaining a fresh challenge remains subject to DEC-010/037. |
| AC-FR-AUTH-003-04 | Reusing a previously consumed code does not verify a replacement contact or create a new authenticated session. |

#### FR-AUTH-004 — Email registration option

**Approval / priority:** CONDITIONAL; COULD — Existing optional method; independent proposed retention priority.  
**Primary / initiating actor:** Applicant choosing retained email/password signup. **Affected / secondary participants:** Account owner.  
**Authority / relationship:** Optional method requires retention under DEC-037; phone-based signup remains independently required.
**Requirement:** Only if the cited scope/policy is approved, the system shall offer email/password registration only if retained in the approved authentication scope.  
**Preconditions:** DEC-037 retains this method and applicant meets eligibility policy. **Trigger:** applicant chooses email signup.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-004-01 | If email signup is retained, valid required details create an email-based registration with the recorded contact state. Phone-only registration remains accessible as a separate supported path. |
| AC-FR-AUTH-004-02 | An email registration conflict does not silently link to the existing account; the applicant sees the approved conflict/recovery route without its private details. |

#### FR-AUTH-005 — Google authentication option

**Approval / priority:** CONDITIONAL; COULD — Existing optional method; independent proposed retention priority.  
**Primary / initiating actor:** User choosing retained Google authentication. **Affected / secondary participants:** Google identity provider; account owner.  
**Authority / relationship:** Only enabled provider proofs meeting approved issuer/audience/linking checks are accepted.
**Requirement:** Only if the cited scope/policy is approved, the system shall authenticate a Google identity only under an approved provider/method configuration.  
**Preconditions:** DEC-037 retains Google and allowed identity verification succeeds. **Trigger:** applicant chooses Google sign-in.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-005-01 | If Google login is retained, an accepted provider proof establishes access to the correctly linked account and identifies the enabled login method. |
| AC-FR-AUTH-005-02 | A proof for the wrong configured audience grants no session and does not create or merge an account. |

#### FR-AUTH-006 — Login

**Approval / priority:** PROPOSED; MUST — Proposed MUST for authenticated access within the selected login/session strategy; BR-14 access protection is mandatory, but DEC-037 method adoption remains pending.  
**Primary / initiating actor:** Account holder signing in. **Affected / secondary participants:** Authentication component.  
**Authority / relationship:** Enabled authentication method, correct proof and current account access permission.
**Requirement:** Only if the cited proposal is adopted, the system shall establish an authenticated session after an enabled method successfully verifies the user.  
**Preconditions:** method enabled, account permitted and credentials/identity validated. **Trigger:** user submits valid login.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-003](04-business-rules.md#rule-auth-003--session-validity), [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-006-01 | Successful authentication through an enabled method makes the account's permitted workspace available in an attributable session; actions still use current roles and memberships. |
| AC-FR-AUTH-006-02 | An invalid password or equivalent proof produces a non-disclosing sign-in failure and no authenticated session. |

#### FR-AUTH-007 — Logout

**Approval / priority:** CONFIRMED; MUST — BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037.  
**Primary / initiating actor:** Signed-in account holder. **Affected / secondary participants:** Authentication component; any later user of the same device.  
**Authority / relationship:** Only the current session is revoked unless a separately authorised wider revocation is requested.
**Requirement:** The system shall invalidate the current authenticated session on sign-out.  
**Preconditions:** active session. **Trigger:** owner signs out.
**Source / dependencies:** BR-01, BR-14; No open decision changes this invariant. **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-007-01 | After sign-out, a protected request using the former session requires authentication; returning to a protected page does not display the previous account's private response. |
| AC-FR-AUTH-007-02 | Signing out again with the already revoked session does not restore access or revoke an unrelated account's session. |

#### FR-AUTH-008 — Session expiry

**Approval / priority:** PROPOSED; MUST — Mandatory validity guard within an enabled session mechanism under BR-14; proposed lifetime/renewal design and DEC-037 parameters remain unapproved.  
**Primary / initiating actor:** System enforcing session validity. **Affected / secondary participants:** Account holder.  
**Authority / relationship:** Session validity/revocation policy is DEC-037; client display alone is not authority.
**Requirement:** Only if the cited proposal is adopted, the system shall deny protected access after session validity ends.  
**Preconditions:** missing, expired or revoked session. **Trigger:** protected operation attempted.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-003](04-business-rules.md#rule-auth-003--session-validity).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-008-01 | At the approved session-expiry boundary, a protected operation requires reauthentication and performs no protected mutation. |
| AC-FR-AUTH-008-02 | A client retaining a previously loaded private page cannot use the expired session to retrieve additional private information. |

#### FR-AUTH-009 — Duplicate account conflicts

**Approval / priority:** CONDITIONAL; MUST — BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037.  
**Primary / initiating actor:** Applicant encountering a registration conflict. **Affected / secondary participants:** Existing account holder; authorised recovery support if adopted.  
**Authority / relationship:** Uniqueness/linking policy DEC-037; unverified matching data cannot grant ownership.
**Requirement:** Only if the cited scope/policy is approved, the system shall handle registration conflicts according to the confirmed identity-uniqueness/linking policy.  
**Preconditions:** policy for phone/email/provider identity is approved. **Trigger:** duplicate registration submitted.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-005](04-business-rules.md#rule-auth-005--duplicate-registration), [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-009-01 | Under the approved conflict policy, repeating registration for an existing verified identity yields the specified conflict/recovery response rather than a second authoritative account. |
| AC-FR-AUTH-009-02 | Presenting a matching but unverified contact does not merge the applicant with the existing account or expose that account's records. |

#### FR-AUTH-010 — Recovery request

**Approval / priority:** CONDITIONAL; SHOULD — Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route.  
**Primary / initiating actor:** Account holder seeking recovery. **Affected / secondary participants:** Authorised recovery support or enabled proof service.  
**Authority / relationship:** Recovery route and proof are DEC-037; support is not automatically an impersonator.
**Requirement:** Only if the cited scope/policy is approved, the system shall provide the approved account-recovery initiation and status workflow.  
**Preconditions:** DEC-037 recovery policy active. **Trigger:** user requests recovery.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-004](04-business-rules.md#rule-auth-004--recovery-assurance).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-010-01 | If recovery is adopted, a valid recovery request receives the approved next-step/status response and an attributable case or challenge reference; access remains restricted until proof succeeds. |
| AC-FR-AUTH-010-02 | Failure to deliver recovery proof does not reset credentials or sign the claimant in; a retry/support route is identified under the approved policy. |

#### FR-AUTH-011 — Recovery completion

**Approval / priority:** CONDITIONAL; SHOULD — Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route.  
**Primary / initiating actor:** Claimant completing recovery. **Affected / secondary participants:** Authentication component; authorised support where permitted.  
**Authority / relationship:** Only the approved proof and recovery authority may restore the specified account.
**Requirement:** Only if the cited scope/policy is approved, the system shall replace access credentials or restore access only after the approved recovery proof succeeds.  
**Preconditions:** active recovery case and authorised proof process. **Trigger:** recovery proof submitted.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-004](04-business-rules.md#rule-auth-004--recovery-assurance).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-011-01 | Accepted recovery proof restores the intended account through the adopted credential/session procedure and records the recovery outcome. |
| AC-FR-AUTH-011-02 | Expired recovery proof produces no credential replacement and no new session; the claimant is directed to obtain fresh proof. |

#### FR-AUTH-012 — Registration restrictions

**Approval / priority:** CONDITIONAL; MUST — Mandatory eligibility enforcement within the cohort policy actually adopted under DEC-021/022/026/037; no age/document/geographic restriction approved by BR-01 alone.  
**Primary / initiating actor:** Applicant subject to pilot eligibility checks. **Affected / secondary participants:** Authorised eligibility reviewer if approved.  
**Authority / relationship:** Cohort/age/geographic parameters require DEC-021/022/026/037; existing SA-adult checks are not new policy.
**Requirement:** Only if the cited scope/policy is approved, the system shall enforce the approved cohort and account eligibility restrictions before enabling restricted functions.  
**Preconditions:** eligibility policy agreed. **Trigger:** registration/onboarding action submitted.
**Source / dependencies:** BR-01, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-012-01 | Once eligibility rules are approved, an applicant who satisfies them can proceed to the corresponding permitted account functions; the eligibility decision is distinguishable from contact and identity proof. |
| AC-FR-AUTH-012-02 | An applicant failing a required cohort condition receives the applicable restriction/next-step notice and cannot use that restricted function through another entry point. |

#### FR-AUTH-013 — Verification delivery failure

**Approval / priority:** CONFIRMED; MUST — Derived from BR-01 at the capability's stated scope.  
**Primary / initiating actor:** System handling a verification delivery outcome. **Affected / secondary participants:** Applicant; messaging provider; authorised support.  
**Authority / relationship:** Only attributable successful proof can verify a contact; log entries are development evidence.
**Requirement:** The system shall keep contact verification pending when challenge delivery has failed or is unknown.  
**Preconditions:** challenge issue requested. **Trigger:** delivery failure/unknown result reported.
**Source / dependencies:** BR-01, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity), [RULE-NOTIFY-003](04-business-rules.md#rule-notify-003--delivery-truth).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-AUTH-013-01 | A failed contact-message attempt leaves the contact pending and displays a delivery problem with the approved retry/support action. |
| AC-FR-AUTH-013-02 | A timed-out delivery attempt remains unknown/pending rather than delivered or verified; the existing challenge/account state is not fabricated as successful. |

### FR-ACCOUNT — Account management

| Shared family field | Value |
|---|---|
| Actors / workstreams | Authenticated account owner or authorised recovery support; Integration / Frontend / QA |
| Source purpose | BR-01, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); ADR-010 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Owner/contact/revocation permission and persisted-state comparisons; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/routes/auth.mjs:76-93`; `api/domains/accounts/accounts.ts:225-239`; audit Section 14; current restrictions are not automatic target policy approval |

#### FR-ACCOUNT-001 — Account details

**Approval / priority:** CONFIRMED; MUST — Derived from BR-01 at the capability's stated scope.  
**Primary / initiating actor:** Authenticated account holder. **Affected / secondary participants:** Authorised support only for a separate granted purpose.  
**Authority / relationship:** Own account; support access requires DEC-037 authority.
**Requirement:** The system shall allow the owner to inspect the account/contact state relevant to access.  
**Preconditions:** valid owner session. **Trigger:** owner opens account settings.
**Source / dependencies:** BR-01, BR-14; No open decision changes this invariant. **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ACCOUNT-001-01 | The holder opens account details and sees their own recorded contact/verification/access state, with no authentication secrets included. |
| AC-FR-ACCOUNT-001-02 | Requesting another account's private details without an applicable grant is refused and returns none of that account's private fields. |

#### FR-ACCOUNT-002 — Contact replacement

**Approval / priority:** CONDITIONAL; SHOULD — Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route.  
**Primary / initiating actor:** Account holder requesting contact replacement. **Affected / secondary participants:** Authentication component; approved recovery support.  
**Authority / relationship:** Own account plus approved replacement proof under DEC-037.
**Requirement:** Only if the cited scope/policy is approved, the system shall replace a contact using the approved verification/recovery procedure.  
**Preconditions:** DEC-037 proof and correction policy applies. **Trigger:** owner requests contact change.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-004](04-business-rules.md#rule-auth-004--recovery-assurance).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ACCOUNT-002-01 | After the adopted replacement proof succeeds, the new contact and its verification state are shown on the intended account; the resulting access/session treatment follows the approved policy. |
| AC-FR-ACCOUNT-002-02 | Supplying a new contact without its required proof leaves the existing verified contact unchanged. |

#### FR-ACCOUNT-003 — Session revocation

**Approval / priority:** CONDITIONAL; MUST — BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037.  
**Primary / initiating actor:** Account holder or explicitly authorised recovery/security operator. **Affected / secondary participants:** Affected session holders; authentication component.  
**Authority / relationship:** Only sessions within the approved revocation scope; support grant DEC-037.
**Requirement:** Only if the cited scope/policy is approved, the system shall revoke the sessions specified by approved recovery/contact/security policy.  
**Preconditions:** DEC-037 revocation scope confirmed. **Trigger:** authorised revocation requested.
**Source / dependencies:** BR-01, BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-AUTH-003](04-business-rules.md#rule-auth-003--session-validity), [RULE-AUTH-004](04-business-rules.md#rule-auth-004--recovery-assurance).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ACCOUNT-003-01 | A revocation covering specified sessions makes subsequent protected use of those sessions require reauthentication; the owner can distinguish completed from pending revocation. |
| AC-FR-ACCOUNT-003-02 | An operator lacking the revocation grant cannot revoke another account's sessions or obtain their session secrets. |

#### FR-ACCOUNT-004 — Access restriction notice

**Approval / priority:** PROPOSED; SHOULD — Proposed account-guidance interface under DEC-037; no false-success/private-disclosure guard is weakened, and BR-01 does not mandate this particular notice mechanism.  
**Primary / initiating actor:** System presenting an account restriction. **Affected / secondary participants:** Restricted account holder; authorised support.  
**Authority / relationship:** Restriction reflects the recorded state; details disclosed must not expose another subject.
**Requirement:** Only if the cited proposal is adopted, the system shall show a truthful reason/action route when an account capability is restricted.  
**Preconditions:** applicable approved restriction. **Trigger:** restricted action attempted.
**Source / dependencies:** BR-01, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ACCOUNT-004-01 | A restricted capability shows the relevant pending/rejected/disabled reason and the approved next action instead of an apparently successful operation. |
| AC-FR-ACCOUNT-004-02 | A support message does not itself remove the restriction; protected actions remain denied until an authorised change is recorded. |

### FR-DATA — User data rights and lifecycle functions

| Shared family field | Value |
|---|---|
| Actors / workstreams | Authenticated data subject and authorised privacy operator; Data / Integration / privacy owner / QA |
| Source purpose | BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); ADR-004, ADR-006, ADR-010, ADR-012, ADR-014 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Subject request/export/correction and copy-lifecycle inspection; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | Audit Sections 19–20; `api/domains/vault/vault.ts:165-179`; `api/domains/accounts/terms.mjs:1-17`; current restrictions are not automatic target policy approval |

#### FR-DATA-001 — Personal data access request

**Approval / priority:** CONFIRMED; MUST — Derived from BR-14 at the capability's stated scope.  
**Primary / initiating actor:** Data subject requesting access. **Affected / secondary participants:** Authorised privacy operator.  
**Authority / relationship:** Subject identity/representation and permitted disclosure scope under DEC-024/030.
**Requirement:** The system shall provide an authorised route to request access to the user's personal information.  
**Preconditions:** identity/representation verified under approved policy. **Trigger:** subject requests information.
**Source / dependencies:** BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation), [RULE-PRIV-002](04-business-rules.md#rule-priv-002--user-accesscorrectionexport).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DATA-001-01 | An authenticated subject requests access and receives an attributable request reference/status. The resulting disclosure contains the subject's permitted information categories and identifies any approved exclusions. |
| AC-FR-DATA-001-02 | An unproven representative receives no subject data; the request remains awaiting proof or is refused with a recorded reason. |

#### FR-DATA-002 — Personal data correction request

**Approval / priority:** CONFIRMED; MUST — Derived from BR-14 at the capability's stated scope.  
**Primary / initiating actor:** Data subject requesting correction. **Affected / secondary participants:** Authorised privacy operator; downstream authorised users.  
**Authority / relationship:** Correction authority and retained-history exceptions follow DEC-024.
**Requirement:** The system shall record a subject's correction request and expose its attributable outcome.  
**Preconditions:** identified subject and correction policy. **Trigger:** subject submits correction.
**Source / dependencies:** BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-PRIV-002](04-business-rules.md#rule-priv-002--user-accesscorrectionexport).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DATA-002-01 | A correction request identifies the contested value. The subject can see its review outcome and the corrected current value when accepted, with prior agreement/financial evidence preserved where required. |
| AC-FR-DATA-002-02 | A rejected correction retains the existing value and exposes the attributable decision/reason without presenting the request as completed correction. |

#### FR-DATA-003 — Personal data export

**Approval / priority:** CONFIRMED; MUST — Derived from BR-14 at the capability's stated scope.  
**Primary / initiating actor:** Data subject exporting owned records. **Affected / secondary participants:** Authorised export processor.  
**Authority / relationship:** Own permitted data; exclude other subjects' private data and authentication secrets.
**Requirement:** The system shall provide an authorised portable export of permitted owned personal records.  
**Preconditions:** approved identity and export scope. **Trigger:** subject requests export.
**Source / dependencies:** BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-PRIV-002](04-business-rules.md#rule-priv-002--user-accesscorrectionexport).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DATA-003-01 | The exported package contains the agreed categories for the requesting subject, an identifiable format/export time and provenance needed to interpret records; a reviewer can match its contents to the permitted source records. |
| AC-FR-DATA-003-02 | An export interrupted before completion is identified as incomplete and is not offered as a complete record; no other account's data appears in the partial result. |

#### FR-DATA-004 — Account closure request

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-14 at the capability's stated scope.  
**Primary / initiating actor:** Data subject requesting closure. **Affected / secondary participants:** Authorised privacy operator; relevant operational record stewards.  
**Authority / relationship:** Closure/deletion scope and retained obligations require DEC-024/031.
**Requirement:** Only if the cited scope/policy is approved, the system shall record and report the outcome of an authorised account-closure/deletion request.  
**Preconditions:** DEC-024/037 procedure agreed. **Trigger:** owner requests closure.
**Source / dependencies:** BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-PRIV-007](04-business-rules.md#rule-priv-007--account-closure).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DATA-004-01 | Under the adopted closure policy, the subject receives an attributable outcome distinguishing account closure, eligible deletion, retained categories/reasons and unfinished cleanup. |
| AC-FR-DATA-004-02 | A retained booking or legal/operational exception is disclosed as retained under the approved policy; signing out is not reported as deletion of that record. |

#### FR-DATA-005 — Retention execution

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-14 at the capability's stated scope.  
**Primary / initiating actor:** System applying an approved retention instruction. **Affected / secondary participants:** Authorised privacy operator; affected data subject; backup/storage steward.  
**Authority / relationship:** Category-specific trigger/period/exceptions approved under DEC-024; no invented statutory duration.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved per-category retention/deletion instructions to eligible records and copies.  
**Preconditions:** DEC-024/031 lifecycle approved. **Trigger:** retention trigger occurs.
**Source / dependencies:** BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives). **Rules:** [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DATA-005-01 | For a record whose approved deletion trigger has fired, eligible primary and derivative copies become unavailable under that policy and the authorised operator can see completed versus pending cleanup. |
| AC-FR-DATA-005-02 | When one copy cannot be removed, cleanup remains partial/failed with its location/category and recovery responsibility visible to the permitted operator; no complete-erasure claim is issued. |

### FR-TRUST — Identity and business verification

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible creator/business manager; authorised identity reviewer; Integration / Data / Frontend / privacy owner / QA |
| Source purpose | BR-09, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility); ADR-006, ADR-010 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Applicant/case/reviewer fixtures and evidence-lifecycle review; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005; current restrictions are not automatic target policy approval |

#### FR-TRUST-001 — Verification initiation

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Creator or business manager applying for identity assurance. **Affected / secondary participants:** Identity reviewer or provider under the selected model.  
**Authority / relationship:** Only the subject or approved representative initiates their case; DEC-003/004.
**Requirement:** The system shall support an identity-verification initiation for the eligible subject.  
**Preconditions:** approved assurance model and eligible subject. **Trigger:** subject starts verification.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority). **Rules:** [RULE-TRUST-001](04-business-rules.md#rule-trust-001--verification-capability).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-001-01 | The subject starts verification and receives the requirements and a case reference for the adopted route; their contact verification is not mislabelled as identity approval. |
| AC-FR-TRUST-001-02 | A subject with missing required information sees what is incomplete and remains unverified rather than approved. |

#### FR-TRUST-002 — Business manager assurance

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Business manager applying on behalf of a specific business. **Affected / secondary participants:** Identity reviewer; business reviewer.  
**Authority / relationship:** Specific management membership plus the assurance gate approved under DEC-003/021.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved manager-identity assurance gate before restricted business verification actions.  
**Preconditions:** business membership and DEC-003/021 policy. **Trigger:** manager requests verification.
**Source / dependencies:** BR-09, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority). **Rules:** [RULE-ROLE-002](04-business-rules.md#rule-role-002--business-membership), [RULE-TRUST-001](04-business-rules.md#rule-trust-001--verification-capability).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-002-01 | If the approved business process requires manager assurance, a manager meeting that gate may submit for their own business; the recorded case identifies both manager and business. |
| AC-FR-TRUST-002-02 | A global manager role with no membership of the selected business cannot submit or inspect its verification case. |

#### FR-TRUST-003 — Business verification

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Authorised business applicant. **Affected / secondary participants:** Business verification reviewer; business members.  
**Authority / relationship:** Trading/registration route and representation evidence require DEC-021.
**Requirement:** Only if the cited scope/policy is approved, the system shall record the approved business trading/registration verification outcome.  
**Preconditions:** authorised representative and approved route. **Trigger:** business submission made.
**Source / dependencies:** BR-09, BR-14; [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-003-01 | The approved business-review outcome identifies the business, assurance route and status; a trading-activity outcome is distinguishable from confirmed CIPC registration. |
| AC-FR-TRUST-003-02 | A business lacking CIPC registration is not labelled CIPC-verified; any alternative route remains pending DEC-021 adoption. |

#### FR-TRUST-004 — Verification submission

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Verification applicant. **Affected / secondary participants:** Assigned identity or business reviewer; external provider if adopted.  
**Authority / relationship:** Own case; only evidence permitted by DEC-003/021/024 is accepted.
**Requirement:** Only if the cited scope/policy is approved, the system shall submit a complete verification application for the approved review process.  
**Preconditions:** required permitted fields/evidence supplied. **Trigger:** subject submits application.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-004-01 | A complete application submitted through the adopted route becomes available to its authorised review process and its subject sees pending review. |
| AC-FR-TRUST-004-02 | An incomplete application lists the missing items and does not acquire an approved outcome or unrestricted publication eligibility. |

#### FR-TRUST-005 — Verification status

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Verification subject viewing their case. **Affected / secondary participants:** Reviewer/process supplying the outcome.  
**Authority / relationship:** Own case; another subject's evidence is excluded.
**Requirement:** The system shall show the subject an accurate collecting/pending/decided status and required next action.  
**Preconditions:** owned verification case. **Trigger:** subject checks status.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-TRUST-001](04-business-rules.md#rule-trust-001--verification-capability), [RULE-TRUST-002](04-business-rules.md#rule-trust-002--identity-is-not-quality).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-005-01 | The subject sees the current collecting/pending/approved/rejected outcome and required next action consistent with the recorded case. |
| AC-FR-TRUST-005-02 | A pending case is never shown as approved merely because its evidence upload completed. |

#### FR-TRUST-006 — Verification approval

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Authorised identity/business reviewer or accepted verification provider process. **Affected / secondary participants:** Applicant; publication eligibility process.  
**Authority / relationship:** Correct case-purpose grant and adopted assurance proof; no creative-quality authority implied.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an attributable approval from the authorised assurance/review process.  
**Preconditions:** permitted reviewer/provider and eligible submitted case. **Trigger:** approval result received.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-006-01 | A permitted approval records the reviewed case, approving actor/process and outcome time/reference; the applicant's displayed status agrees with that result. |
| AC-FR-TRUST-006-02 | A publication reviewer without identity/business approval authority cannot approve the verification case. |

#### FR-TRUST-007 — Verification rejection

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Authorised identity/business reviewer or accepted verification provider process. **Affected / secondary participants:** Applicant.  
**Authority / relationship:** Correct review grant; rejection reason must be usable and privacy-safe.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a usable rejection reason and permissible next step.  
**Preconditions:** authorised assurance/review process. **Trigger:** rejection result received.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-007-01 | A rejection is attributed to the permitted review authority and shows the applicant the recorded reason and approved resubmission/escalation option. |
| AC-FR-TRUST-007-02 | An unauthorised reviewer cannot reject another case or disclose its identity evidence in the attempted decision. |

#### FR-TRUST-008 — Resubmission

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Applicant resubmitting their case. **Affected / secondary participants:** Assigned reviewer or provider.  
**Authority / relationship:** Rejected/incomplete/expired-case recovery policy DEC-003/021/024.
**Requirement:** Only if the cited scope/policy is approved, the system shall permit resubmission under the agreed incomplete/rejected/expired-case policy.  
**Preconditions:** DEC-003/024 resubmission/expiry rules agreed. **Trigger:** subject retries verification.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-008-01 | If resubmission is permitted, a corrected submission is identifiable as a new review attempt and the subject sees its pending status without a false approval. |
| AC-FR-TRUST-008-02 | If the current case is not eligible for resubmission, the application states the applicable restriction and preserves its existing decision. |

#### FR-TRUST-009 — Pending evidence handling

**Approval / priority:** CONFIRMED; MUST — Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records.  
**Primary / initiating actor:** System controlling verification evidence. **Affected / secondary participants:** Applicant; authorised case reviewer; privacy operator.  
**Authority / relationship:** Minimum-purpose case access and approved retention instructions; mandatory BR-14 whenever evidence is received.
**Requirement:** The system shall enforce the approved access/lifecycle conditions for pending verification evidence.  
**Preconditions:** approved privacy process permits this evidence. **Trigger:** evidence is received or remains pending.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-TRUST-004](04-business-rules.md#rule-trust-004--pending-evidence-lifecycle), [RULE-PRIV-004](04-business-rules.md#rule-priv-004--private-evidence-control).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-009-01 | Pending evidence is visible only to the subject and purpose-authorised review process; case withdrawal/decision/expiry invokes the approved lifecycle rather than leaving an unexplained permanent copy. |
| AC-FR-TRUST-009-02 | A reviewer for a different case cannot retrieve the evidence; no image, identity number or selfie is returned by that denied access. |

#### FR-TRUST-010 — Outcome-only identity option

**Approval / priority:** PROPOSED; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Applicant using the proposed outcome-only route. **Affected / secondary participants:** External identity service; authorised reviewer.  
**Authority / relationship:** DEC-003/004 approval required; provider not selected.
**Requirement:** Only if the cited proposal is adopted, the system shall support an outcome/reference-only verification approach if that model is approved.  
**Preconditions:** DEC-003/004/024 no-document boundary approved. **Trigger:** verification result recorded.
**Source / dependencies:** BR-09, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-TRUST-003](04-business-rules.md#rule-trust-003--no-document-storage-objective).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-010-01 | If the outcome-only route is selected, Rebook receives and retains only the approved outcome/reference fields and no identity document image in the ordinary application record. |
| AC-FR-TRUST-010-02 | If a provider returns an unsolicited document, the application follows the approved minimisation/exception procedure and does not silently retain it as normal evidence. |

#### FR-TRUST-011 — Informal business route

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-09 at the capability's stated scope.  
**Primary / initiating actor:** Representative of an informal business. **Affected / secondary participants:** Business reviewer.  
**Authority / relationship:** Alternative trading/authority evidence and eligibility require DEC-021.
**Requirement:** Only if the cited scope/policy is approved, the system shall provide the alternative trading-activity/authority route if approved.  
**Preconditions:** DEC-021 route approved. **Trigger:** informal business applies.
**Source / dependencies:** BR-09, BR-14; [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-TRUST-005](04-business-rules.md#rule-trust-005--informal-business-evidence).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-TRUST-011-01 | If the informal-business route is approved, accepted trading/representation evidence can yield the separately labelled business-assurance outcome without requiring a CIPC claim. |
| AC-FR-TRUST-011-02 | Insufficient trading/representation evidence leaves the case incomplete/rejected under policy; it does not grant verified management or formal-company status. |

### FR-VAULT — Private originals and portability

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator/asset owner or explicitly authorised participant; Integration / Data / Cloud / Frontend / QA |
| Source purpose | BR-02, BR-11, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); ADR-004, ADR-018 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Owned-byte/download/export fixtures and storage/access checks; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020; current restrictions are not automatic target policy approval |

#### FR-VAULT-001 — Private upload

**Approval / priority:** CONFIRMED; MUST — Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007.  
**Primary / initiating actor:** Creator uploading an original. **Affected / secondary participants:** Private storage processor.  
**Authority / relationship:** Own creator account; recipient rights are separate from asset ownership.
**Requirement:** The system shall store an authorised upload as a private owned asset.  
**Preconditions:** asset scope and target limits approved. **Trigger:** owner uploads permitted content.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion). **Rules:** [RULE-VAULT-001](04-business-rules.md#rule-vault-001--original-ownership), [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-001-01 | A valid permitted upload completes with an owned private asset reference, original bytes and metadata retrievable by that creator; it is absent from public portfolio responses until separately published. |
| AC-FR-VAULT-001-02 | An interrupted upload is not listed as a complete retrievable original and is not presented as delivered work. |

#### FR-VAULT-002 — Original preservation

**Approval / priority:** CONFIRMED; MUST — Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007.  
**Primary / initiating actor:** System preserving an uploaded original. **Affected / secondary participants:** Original owner; public-preview processor.  
**Authority / relationship:** Transformation may operate on a derivative only; owner retains the source bytes.
**Requirement:** The system shall preserve the original bytes separately from any public transformation.  
**Preconditions:** owned original accepted for storage. **Trigger:** original upload accepted.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits). **Rules:** [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-002-01 | After a preview is generated, downloading the owner's original returns byte-for-byte the uploaded fixture, including any original metadata retained by the asset policy. |
| AC-FR-VAULT-002-02 | A failed preview transformation leaves the original retrievable and does not replace it with a truncated or re-encoded file. |

#### FR-VAULT-003 — Owned download

**Approval / priority:** CONFIRMED; MUST — Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007.  
**Primary / initiating actor:** Original asset owner. **Affected / secondary participants:** Authorised delivery recipient only through a separate delivery permission.  
**Authority / relationship:** Owner-scoped original access; a public portfolio link is not original permission.
**Requirement:** The system shall allow the owner to retrieve permitted original bytes.  
**Preconditions:** owned asset available and retention permits access. **Trigger:** owner requests download.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-VAULT-003](04-business-rules.md#rule-vault-003--portable-owned-records).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-003-01 | The owner selects a stored original and downloads the matching content and filename; the retrieved byte length/content agree with the completed upload. |
| AC-FR-VAULT-003-02 | A signed-in user who is neither owner nor an authorised recipient is refused private content even if they know the asset reference. |

#### FR-VAULT-004 — Asset export

**Approval / priority:** CONFIRMED; MUST — Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007.  
**Primary / initiating actor:** Creator exporting their owned archive. **Affected / secondary participants:** Export processor.  
**Authority / relationship:** Creator ownership/portability principle; standalone Vault UI remains DEC-007.
**Requirement:** The system shall export the creator's permitted owned assets/metadata through the agreed portable interface.  
**Preconditions:** authorised owner and approved export format/limits. **Trigger:** owner requests export.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-VAULT-003](04-business-rules.md#rule-vault-003--portable-owned-records).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-004-01 | The archive contains the requesting creator's permitted asset metadata and originals in the agreed portable format; sampled exported bytes agree with the stored originals. |
| AC-FR-VAULT-004-02 | A missing original is reported as an export omission/failure rather than silently yielding a complete-archive claim. |

#### FR-VAULT-005 — Fingerprint check

**Approval / priority:** PROPOSED; COULD — PRODUCT positioning/README and existing Vault integrity feature; proposed pilot exposure under DEC-007, not an obligation of BR-02.  
**Primary / initiating actor:** Asset owner requesting the proposed integrity comparison. **Affected / secondary participants:** Integrity-checking component.  
**Authority / relationship:** Pilot exposure is proposed under DEC-007; comparison has no authorship/ownership authority.
**Requirement:** If fingerprint checking is included under DEC-007, the system shall expose the byte-integrity comparison with its limits; match/mismatch does not prove authorship or ownership.
**Preconditions:** Fingerprint pilot exposure adopted; owner has an available original and recorded fingerprint. **Trigger:** Owner requests comparison.
**Source / dependencies:** BR-02, BR-11, BR-14; No open decision changes this invariant. **Rules:** [RULE-VAULT-005](04-business-rules.md#rule-vault-005--fingerprint-meaning).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-005-01 | If fingerprint checking is included, comparing the owner's available original against its recorded fingerprint reports a match for unchanged bytes and identifies the record being compared. |
| AC-FR-VAULT-005-02 | A changed-byte fixture reports a mismatch; neither match nor mismatch is described as proof of authorship, copyright or legal ownership. |

#### FR-VAULT-006 — Asset deletion

**Approval / priority:** CONDITIONAL; MUST — Mandatory owner/privacy lifecycle outcome for retained assets under BR-14; DEC-024 sets deletion/reference exceptions, not approval of the standalone Vault UI.  
**Primary / initiating actor:** Original asset owner requesting deletion. **Affected / secondary participants:** Storage processor; authorised privacy operator; permitted delivery participants.  
**Authority / relationship:** Approved reference/retention/deletion policy DEC-007/024.
**Requirement:** Only if the cited scope/policy is approved, the system shall process asset deletion with the approved reference/retention/derivative policy.  
**Preconditions:** DEC-024 lifecycle and authority permit action. **Trigger:** owner requests deletion.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-VAULT-004](04-business-rules.md#rule-vault-004--deletion-and-retained-records).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-006-01 | Eligible deletion removes the asset from the owner's available originals and reports the policy treatment of linked public/delivery copies or retained evidence. |
| AC-FR-VAULT-006-02 | If a retained booking reference prevents full removal, the result names the permitted retention reason and does not claim all copies were erased. |

#### FR-VAULT-007 — Quota feedback

**Approval / priority:** CONDITIONAL; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Creator preparing an upload. **Affected / secondary participants:** Storage quota component.  
**Authority / relationship:** Target file/count/byte limits require DEC-020; existing limits are AS-IS only.
**Requirement:** Only if the cited scope/policy is approved, the system shall show storage usage and enforce approved file/account limits before accepting an upload.  
**Preconditions:** DEC-020 target limits set. **Trigger:** upload exceeds approved quota.
**Source / dependencies:** BR-02, BR-11, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits). **Rules:** [RULE-MEDIA-001](04-business-rules.md#rule-media-001--formats-and-quotas).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-VAULT-007-01 | With approved limits configured, the owner sees current usage and a new eligible upload updates that usage by its recorded bytes/count. |
| AC-FR-VAULT-007-02 | An upload exceeding an approved account or file limit is refused with the applicable limit and current usage; no complete asset is added. |

### FR-HUB — Creator profiles and portfolio

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator; guest/public viewer; authorised moderator; Frontend / Integration / QA |
| Source purpose | BR-02, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); ADR-001, ADR-004 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Creator-editor/public-response/permission comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; current restrictions are not automatic target policy approval |

#### FR-HUB-001 — Profile creation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator creating their profile. **Affected / secondary participants:** Permitted public viewers after publication.  
**Authority / relationship:** Own creator profile; verification/publication gates apply separately.
**Requirement:** The system shall create an owned creator profile from valid supplied profile information.  
**Preconditions:** eligible authenticated creator. **Trigger:** creator saves a new profile.
**Source / dependencies:** BR-02, BR-14; No open decision changes this invariant. **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-001-01 | Valid profile details create a profile owned by the signed-in creator; reopening the editor shows those saved details. |
| AC-FR-HUB-001-02 | A request to create/replace a profile for another creator is refused and that creator's profile is unchanged. |

#### FR-HUB-002 — Profile editing

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator editing their profile. **Affected / secondary participants:** Public viewers of permitted fields.  
**Authority / relationship:** Owner-scoped edit; protected verification/reputation fields are not self-awarded.
**Requirement:** The system shall save an authorised profile edit without changing another creator's profile.  
**Preconditions:** owned profile exists. **Trigger:** creator edits owned profile.
**Source / dependencies:** BR-02, BR-14; No open decision changes this invariant. **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-002-01 | A creator changes an editable profile field, saves and reloads it; the new value appears in the permitted editor/public subset. |
| AC-FR-HUB-002-02 | An attempted edit to another creator's profile leaves that profile unchanged. |

#### FR-HUB-003 — Portfolio management

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator managing their portfolio. **Affected / secondary participants:** Public viewers when permitted; media processor.  
**Authority / relationship:** Samples must be owned/authorised; publication remains a distinct act.
**Requirement:** The system shall let a creator associate permitted owned samples and descriptions with its portfolio.  
**Preconditions:** owned supported sample and metadata. **Trigger:** creator adds/edits a sample.
**Source / dependencies:** BR-02, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion). **Rules:** [RULE-VAULT-001](04-business-rules.md#rule-vault-001--original-ownership).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-003-01 | A creator adds an owned sample with its description and sees it associated with their portfolio in the editor. |
| AC-FR-HUB-003-02 | Selecting another creator's private original is refused and creates no portfolio association or public copy. |

#### FR-HUB-004 — Publication permission

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator granting publication permission. **Affected / secondary participants:** Public viewer; publication processor.  
**Authority / relationship:** Explicit permission for the specified asset/use; identity approval is not consent.
**Requirement:** The system shall require explicit publication permission before exposing a portfolio sample.  
**Preconditions:** owned sample and approved eligibility gates. **Trigger:** creator requests publication.
**Source / dependencies:** BR-02, BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-001](04-business-rules.md#rule-hub-001--publication-consent).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-004-01 | Publishing an eligible sample records the creator's affirmative permission for that item before it becomes publicly accessible. |
| AC-FR-HUB-004-02 | Without the required permission, a publication request leaves the sample private and creates no accessible public representation. |

#### FR-HUB-005 — Public derivative

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** System generating a permitted public sample. **Affected / secondary participants:** Creator; public viewer.  
**Authority / relationship:** Current publication permission; no private-original metadata exposure.
**Requirement:** The system shall provide a public sample representation without disclosing protected original metadata/content outside permission.  
**Preconditions:** consented currently public item/profile. **Trigger:** public media requested.
**Source / dependencies:** BR-02, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits); [FR-HUB-004](#fr-hub-004--publication-permission), [FR-VAULT-002](#fr-vault-002--original-preservation). **Rules:** [RULE-HUB-002](04-business-rules.md#rule-hub-002--public-copy-boundary), [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-005-01 | The public sample can be viewed without exposing its private original reference, private metadata or unpublished neighbouring assets. |
| AC-FR-HUB-005-02 | If derivative creation fails, the item is not shown as successfully published and the original remains private. |

#### FR-HUB-006 — Unpublishing

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator withdrawing an item's publication. **Affected / secondary participants:** Public viewers; cache/storage processor.  
**Authority / relationship:** Owner permission withdrawal; approved propagation/retention policy remains DEC-024.
**Requirement:** The system shall withdraw the public representation of an owned sample when publication is revoked.  
**Preconditions:** owned currently published sample. **Trigger:** creator unpublishes item.
**Source / dependencies:** BR-02, BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-HUB-001](04-business-rules.md#rule-hub-001--publication-consent), [RULE-MEDIA-005](04-business-rules.md#rule-media-005--derivative-deletion-propagation).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-006-01 | After unpublishing, the authoritative public profile no longer includes the sample and its served public copy is unavailable under the approved removal policy. |
| AC-FR-HUB-006-02 | Unpublishing one item does not delete the creator's private original or another separately permitted portfolio item. |

#### FR-HUB-007 — Public profile view

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Guest or signed-in public-profile viewer. **Affected / secondary participants:** Creator whose permitted profile is viewed.  
**Authority / relationship:** Public eligibility/visibility only; viewer acquires no private asset permission.
**Requirement:** The system shall show only the public creator/service/portfolio information permitted for that visitor.  
**Preconditions:** eligible currently public profile. **Trigger:** visitor opens profile.
**Source / dependencies:** BR-02, BR-14; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-002](04-business-rules.md#rule-hub-002--public-copy-boundary), [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-007-01 | A visitor opens an eligible public profile and sees its permitted profile, samples and services without signing in for private access. |
| AC-FR-HUB-007-02 | A hidden/unpublished profile returns the permitted unavailable view and does not reveal private originals, verification evidence or hidden sample data. |

#### FR-HUB-008 — Reputation display

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Public viewer inspecting work credibility. **Affected / secondary participants:** Creator; eligible reviewers.  
**Authority / relationship:** Only attributable completed-work/review evidence; no invented quality/earnings assurance.
**Requirement:** The system shall present completed-work/review credibility with accurate provenance rather than follower counts.  
**Preconditions:** eligible public work/reviews exist. **Trigger:** visitor views reputation.
**Source / dependencies:** BR-02, BR-14; [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REVIEW-001](04-business-rules.md#rule-review-001--completed-work-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-008-01 | The displayed review count/rating and completed-work references reconcile with the eligible recorded evidence for that creator. |
| AC-FR-HUB-008-02 | Fictional, uncompleted or unrelated work is not represented as genuine completed-booking credibility or independently verified income. |

#### FR-HUB-009 — Visibility control

**Approval / priority:** CONDITIONAL; SHOULD — Proposed visibility/moderation mechanism under DEC-027 and BR-10 context; ownership, consent withdrawal and hidden-profile protection remain mandatory.  
**Primary / initiating actor:** Creator controlling permitted own visibility, or explicitly authorised moderator acting on a case. **Affected / secondary participants:** Creator; public viewers.  
**Authority / relationship:** Distinct owner/moderation grants and reasons; DEC-027 policy remains open.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved creator/moderator profile-visibility decision.  
**Preconditions:** DEC-027 actor/gate policy approved. **Trigger:** authorised publication/moderation action.
**Source / dependencies:** BR-02, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-HUB-009-01 | An adopted visibility action changes only the identified profile/item's public eligibility and records the authorised owner or moderator action. |
| AC-FR-HUB-009-02 | A guest or ungranted publication reviewer cannot hide another creator's profile through a moderation action. |

### FR-SERVICE — Services and human-set pricing

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator/service owner; eligible browsing client; Frontend / Integration / Data / QA |
| Source purpose | BR-02, BR-05; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-051](02-requirements-clarification.md#dec-051--localisation); ADR-001, ADR-003 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Owner/service/accepted-booking fixture comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; current restrictions are not automatic target policy approval |

#### FR-SERVICE-001 — Service creation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator creating a service. **Affected / secondary participants:** Prospective requester after publication.  
**Authority / relationship:** Own service; no publication authority inferred from draft creation.
**Requirement:** The system shall save a creator-owned service with required descriptive information.  
**Preconditions:** eligible owner and valid service fields. **Trigger:** creator submits service.
**Source / dependencies:** BR-02, BR-05; No open decision changes this invariant. **Rules:** [RULE-SERVICE-001](04-business-rules.md#rule-service-001--human-price-authority), [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-001-01 | Saving valid required service information produces a creator-owned service that reopens with the saved description and human-supplied price. |
| AC-FR-SERVICE-001-02 | Missing required service information is identified before completion; no apparently bookable incomplete service is published. |

#### FR-SERVICE-002 — Service editing

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator editing an owned service. **Affected / secondary participants:** Future requesters; parties to existing bookings.  
**Authority / relationship:** Edits affect the current service, not accepted historical agreements.
**Requirement:** The system shall save an authorised current-service edit without rewriting accepted booking terms.  
**Preconditions:** owned service. **Trigger:** owner edits service.
**Source / dependencies:** BR-02, BR-05; [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-SERVICE-002](04-business-rules.md#rule-service-002--service-edits-do-not-rewrite-agreements).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-002-01 | Changing the published description/price updates the current service shown to future requesters; an existing accepted booking retains its earlier agreed values. |
| AC-FR-SERVICE-002-02 | Another creator's attempted edit is refused; neither the service nor any associated agreement is changed. |

#### FR-SERVICE-003 — Service publication

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator publishing their service. **Affected / secondary participants:** Prospective requester; verification/publication reviewer if required.  
**Authority / relationship:** Approved publication/verification gates DEC-003/004/027; creator owns service.
**Requirement:** Only if the cited scope/policy is approved, the system shall publish a service when approved publication/verification gates are satisfied.  
**Preconditions:** DEC-003/027 gates and owner permission apply. **Trigger:** owner publishes service.
**Source / dependencies:** BR-02, BR-05; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-SERVICE-003](04-business-rules.md#rule-service-003--service-publication-eligibility), [RULE-TRUST-007](04-business-rules.md#rule-trust-007--publication-trust-gate).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-003-01 | An owned complete service satisfying the adopted gates becomes visible for permitted discovery and selection. |
| AC-FR-SERVICE-003-02 | A missing required verification/review outcome prevents publication and identifies the outstanding gate without claiming creative-quality certification. |

#### FR-SERVICE-004 — Service availability

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Creator declaring service availability. **Affected / secondary participants:** Prospective requester; discovery/booking processes.  
**Authority / relationship:** Proposed availability policy and controls; owner cannot retrospectively change agreed work.
**Requirement:** Only if the cited proposal is adopted, the system shall expose the service's current bookable/unavailable state to discovery and booking selection.  
**Preconditions:** approved availability model. **Trigger:** availability changes or service selected.
**Source / dependencies:** BR-02, BR-05; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-SERVICE-003](04-business-rules.md#rule-service-003--service-publication-eligibility).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-004-01 | If the proposed availability control is adopted, marking the service unavailable removes its new-booking eligibility while existing bookings retain their histories. |
| AC-FR-SERVICE-004-02 | A requester viewing an older available copy cannot commit a new booking after authoritative revalidation finds the service unavailable. |

#### FR-SERVICE-005 — Human-set price

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator setting the service price. **Affected / secondary participants:** Requester; booking calculation component.  
**Authority / relationship:** Authorised human price owner; AI has no price-setting authority.
**Requirement:** The system shall record service prices supplied by the authorised human price owner.  
**Preconditions:** approved currency/validation policy. **Trigger:** owner sets price.
**Source / dependencies:** BR-02, BR-05; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-SERVICE-001](04-business-rules.md#rule-service-001--human-price-authority), [RULE-COM-003](04-business-rules.md#rule-com-003--rounding-and-collection).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-005-01 | The creator's valid price is displayed with currency on the service and is the basis presented for an ensuing agreement. |
| AC-FR-SERVICE-005-02 | An AI-generated suggestion or unauthorised user's value cannot replace the service price or become an approved payout. |

#### FR-SERVICE-006 — Service category

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** Creator categorising a service. **Affected / secondary participants:** Discovering visitor.  
**Authority / relationship:** Owned service; approved category vocabulary remains a reviewed parameter.
**Requirement:** The system shall associate a service with an approved discoverable category.  
**Preconditions:** catalogue policy available. **Trigger:** owner chooses category.
**Source / dependencies:** BR-02, BR-05; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-006-01 | Saving an allowed category makes the service discoverable under that category without altering another service's classification. |
| AC-FR-SERVICE-006-02 | An unsupported category value is identified as invalid and does not appear as an approved discovery category. |

#### FR-SERVICE-007 — Service areas

**Approval / priority:** CONFIRMED; MUST — BR-02 explicitly requires areas served; DEC-026/051 determine representation/eligibility parameters, not whether coverage exists.  
**Primary / initiating actor:** Creator declaring areas served. **Affected / secondary participants:** Discovering requester.  
**Authority / relationship:** BR-02 requires service areas; geography/normalisation/exception semantics remain DEC-026/051.
**Requirement:** The system shall record and display the creator's areas served using the representation adopted under DEC-026/051.
**Preconditions:** DEC-026/051 representation agreed. **Trigger:** owner supplies areas.
**Source / dependencies:** BR-02, BR-05; [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-051](02-requirements-clarification.md#dec-051--localisation). **Rules:** [RULE-SERVICE-004](04-business-rules.md#rule-service-004--geographical-eligibility).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-007-01 | An authorised area change is retained on the creator/service record and shown in the public service-area information using the adopted representation. |
| AC-FR-SERVICE-007-02 | A requester cannot change another creator's coverage; an ambiguous or out-of-policy area is returned for correction rather than silently mapped into the pilot area. |

#### FR-SERVICE-008 — Usage rights

**Approval / priority:** CONFIRMED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Creator defining offered usage rights. **Affected / secondary participants:** Requester reviewing the offer.  
**Authority / relationship:** Rights vocabulary/terms need DEC-028; changes cannot rewrite accepted rights.
**Requirement:** The system shall make the service's stated usage rights available before booking agreement.  
**Preconditions:** published eligible service. **Trigger:** service viewed/selected.
**Source / dependencies:** BR-02, BR-05; [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure). **Rules:** [RULE-BOOK-003](04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](04-business-rules.md#rule-book-004--agreement-content).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-SERVICE-008-01 | If the proposed rights specification is adopted, the offered rights are readable before acceptance and the accepted rights are retained with the booking. |
| AC-FR-SERVICE-008-02 | A later service-rights edit does not silently change a previously accepted booking's permissions. |

### FR-STUDIO — Conditional Studio AI drafting

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator or business brief author; Integration / Frontend / privacy owner / QA |
| Source purpose | BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility); ADR-001, ADR-002 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Human draft/version approval and provider/template failure fixtures; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021; current restrictions are not automatic target policy approval |

#### FR-STUDIO-001 — Business brief draft

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Business manager or eligible individual author requesting a brief draft. **Affected / secondary participants:** AI service or template engine.  
**Authority / relationship:** Studio scope DEC-008; specific-business membership where acting for a business.
**Requirement:** Only if the cited scope/policy is approved, the system shall produce an editable business brief draft when Studio is included.  
**Preconditions:** DEC-008/029 scope/data sharing active. **Trigger:** business author requests brief.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-AI-002](04-business-rules.md#rule-ai-002--editable-draft-lifecycle), [RULE-AI-004](04-business-rules.md#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](04-business-rules.md#rule-ai-005--unavailable-ai).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-001-01 | If Studio is included, the author supplies job information and receives an editable brief labelled draft; it is not yet an approved booking input. |
| AC-FR-STUDIO-001-02 | A manager without membership of the specified business cannot create or read a brief on its behalf. |

#### FR-STUDIO-002 — Creative planning

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Creator requesting a production plan. **Affected / secondary participants:** AI service or template engine.  
**Authority / relationship:** Own plan; Studio/provider inputs limited by DEC-008/029.
**Requirement:** Only if the cited scope/policy is approved, the system shall produce an editable production/shoot planning draft when Studio is included.  
**Preconditions:** permitted inputs/provider or template available. **Trigger:** creator requests plan.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-AI-002](04-business-rules.md#rule-ai-002--editable-draft-lifecycle), [RULE-AI-004](04-business-rules.md#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](04-business-rules.md#rule-ai-005--unavailable-ai).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-002-01 | A permitted planning request returns editable outline/checklist/schedule content associated with the requesting creator and labelled draft. |
| AC-FR-STUDIO-002-02 | Provider failure leaves the author an identified failure or adopted template fallback, not a claim that an AI plan was generated successfully. |

#### FR-STUDIO-003 — Content drafting

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Creator or business author requesting content suggestions. **Affected / secondary participants:** AI service or template engine.  
**Authority / relationship:** Approved content purpose and permitted input classes; no pricing authority.
**Requirement:** Only if the cited scope/policy is approved, the system shall produce editable captions/content suggestions within approved data/use limits.  
**Preconditions:** approved Studio capability and inputs. **Trigger:** author requests content.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-AI-002](04-business-rules.md#rule-ai-002--editable-draft-lifecycle), [RULE-AI-004](04-business-rules.md#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](04-business-rules.md#rule-ai-005--unavailable-ai).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-003-01 | A permitted caption/content request produces editable suggestions identified as generated drafts and does not publish them automatically. |
| AC-FR-STUDIO-003-02 | A generated price, fee or payout is not applied to any service, agreement or financial record. |

#### FR-STUDIO-004 — Draft editing and rejection

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Draft author editing or discarding their draft. **Affected / secondary participants:** Later authorised content recipient.  
**Authority / relationship:** Own unapproved draft; approved-content amendment policy remains separate.
**Requirement:** Only if the cited scope/policy is approved, the system shall allow the author to edit or discard an unapproved draft.  
**Preconditions:** owned draft still editable. **Trigger:** author edits/rejects draft.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-AI-002](04-business-rules.md#rule-ai-002--editable-draft-lifecycle).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-004-01 | Saving an edit preserves the author's chosen draft text; discarding an unapproved draft leaves it unavailable for approved use. |
| AC-FR-STUDIO-004-02 | An unrelated user cannot change the draft or turn it into approved content. |

#### FR-STUDIO-005 — Human approval

**Approval / priority:** CONFIRMED; MUST — Inherited product principle: human approval, applicable whenever AI is used.  
**Primary / initiating actor:** Human author explicitly approving a generated draft. **Affected / secondary participants:** Approved-content consumer; generation service has no approval authority.  
**Authority / relationship:** Recorded author permission for the identified draft version.
**Requirement:** The system shall record explicit human approval before a generated draft is treated as approved content.  
**Preconditions:** owned reviewed draft; approval meaning DEC-029. **Trigger:** author approves draft.
**Source / dependencies:** BR-14; [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion). **Rules:** [RULE-AI-001](04-business-rules.md#rule-ai-001--human-content-approval), [RULE-AI-003](04-business-rules.md#rule-ai-003--no-ai-financial-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-005-01 | Explicit approval identifies the human approver and draft version; only that approved version becomes eligible for the permitted downstream use. |
| AC-FR-STUDIO-005-02 | Generating or saving a draft without that explicit approval does not make it approved, public or an accepted booking term. |

#### FR-STUDIO-006 — AI fallback

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** System handling an unavailable or invalid AI response. **Affected / secondary participants:** Draft author; template engine.  
**Authority / relationship:** Adopted Studio fallback; BR-04 matching is a separate capability.
**Requirement:** Only if the cited scope/policy is approved, the system shall provide the adopted labelled editable fallback when AI is unavailable/invalid/limited.  
**Preconditions:** Studio included and fallback policy approved. **Trigger:** generation fails or exceeds agreed limit.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-AI-005](04-business-rules.md#rule-ai-005--unavailable-ai).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-006-01 | If Studio fallback is adopted, an unavailable/invalid response yields the editable labelled template, with no fabricated AI-source claim. |
| AC-FR-STUDIO-006-02 | Switching to the template leaves the author's existing saved draft intact until the author chooses a replacement. |

#### FR-STUDIO-007 — Provider usage boundary

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** System enforcing adopted AI-use policy. **Affected / secondary participants:** Author; AI provider; authorised usage operator.  
**Authority / relationship:** Permitted input categories, sharing purpose and usage/cost bounds DEC-024/029.
**Requirement:** Only if the cited scope/policy is approved, the system shall limit Studio provider processing to approved input classes and usage/cost limits.  
**Preconditions:** DEC-024/029/030 permissions/limits agreed. **Trigger:** provider request prepared.
**Source / dependencies:** BR-14; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-AI-004](04-business-rules.md#rule-ai-004--permitted-provider-sharing).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-STUDIO-007-01 | A request within the adopted limits sends only the permitted fields and records an attributable allowed/denied usage outcome. |
| AC-FR-STUDIO-007-02 | A request exceeding the approved limit or containing prohibited identity/private evidence is blocked from provider submission and offers the permitted fallback. |

### FR-MATCH — Discovery and explanations

| Shared family field | Value |
|---|---|
| Actors / workstreams | Business manager or eligible individual client; public visitor where approved; Integration / Frontend / QA |
| Source purpose | BR-03, BR-04; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage); ADR-001, ADR-002 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Known candidate/category/area fixtures and displayed recommendation reasons; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/creators/hub.ts:489-555`; `api/domains/marketplace/matching.ts:76-145,171-194,224-259`; current restrictions are not automatic target policy approval |

#### FR-MATCH-001 — Creator search

**Approval / priority:** CONFIRMED; MUST — Derived from BR-03 at the capability's stated scope.  
**Primary / initiating actor:** Visitor searching for creatives. **Affected / secondary participants:** Eligible public creators.  
**Authority / relationship:** Public visibility and current service eligibility; no private-original access.
**Requirement:** The system shall return eligible public creators matching an entered search.  
**Preconditions:** public discovery permitted. **Trigger:** visitor searches.
**Source / dependencies:** BR-03, BR-04; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-001-01 | Searching a fixture term returns relevant permitted public creators/services, with references that open their eligible public views. |
| AC-FR-MATCH-001-02 | A hidden creator matching the same term is absent from the returned public results. |

#### FR-MATCH-002 — Category discovery

**Approval / priority:** CONFIRMED; MUST — Derived from BR-03 at the capability's stated scope.  
**Primary / initiating actor:** Visitor selecting a service category. **Affected / secondary participants:** Creators in the selected category.  
**Authority / relationship:** Only eligible public services in the adopted category representation.
**Requirement:** The system shall filter discovery by the selected service category.  
**Preconditions:** eligible public catalogue. **Trigger:** visitor selects category.
**Source / dependencies:** BR-03, BR-04; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-002-01 | Selecting photography returns eligible photography services; changing the selection changes the result set accordingly. |
| AC-FR-MATCH-002-02 | A creator with only unrelated service categories is not shown as matching the selected category without an explicit separate recommendation reason. |

#### FR-MATCH-003 — Geographic discovery

**Approval / priority:** CONFIRMED; MUST — BR-03 explicitly requires geographical discovery; DEC-026/051 define area semantics and exceptions.  
**Primary / initiating actor:** Visitor selecting a service area. **Affected / secondary participants:** Creators serving that area.  
**Authority / relationship:** BR-03 mandates area discovery; exact geography and exceptions DEC-026/051.
**Requirement:** The system shall support geographic discovery using the service-area semantics adopted under DEC-026/051.
**Preconditions:** DEC-026/051 area definition available. **Trigger:** visitor selects location/area.
**Source / dependencies:** BR-03, BR-04; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-051](02-requirements-clarification.md#dec-051--localisation). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery), [RULE-SERVICE-004](04-business-rules.md#rule-service-004--geographical-eligibility).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-003-01 | Selecting an agreed pilot-area fixture returns creatives whose recorded service coverage satisfies the approved area rule. |
| AC-FR-MATCH-003-02 | A creator outside that coverage is not labelled an in-area match merely because both records share a province. |

#### FR-MATCH-004 — Business need description

**Approval / priority:** CONFIRMED; MUST — Derived from BR-03 at the capability's stated scope.  
**Primary / initiating actor:** Prospective requester describing a job need. **Affected / secondary participants:** Recommendation process.  
**Authority / relationship:** Description is a discovery input, not a public job or binding booking.
**Requirement:** The system shall accept a user's description of the job need for discovery.  
**Preconditions:** approved text/data-sharing constraints. **Trigger:** eligible requester supplies need.
**Source / dependencies:** BR-03, BR-04; [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility). **Rules:** [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions), [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-004-01 | Submitting a valid need makes that text available to the discovery/recommendation request and returns a search outcome without creating a booking or public job. |
| AC-FR-MATCH-004-02 | Missing/invalid need text prompts correction without submitting a fabricated recommendation request. |

#### FR-MATCH-005 — Relevant recommendations

**Approval / priority:** CONFIRMED; MUST — Inherited BR-04 relevance and explanation obligation; public eligibility also BR-03.  
**Primary / initiating actor:** Prospective requester seeking recommendations. **Affected / secondary participants:** Eligible creators; recommendation process.  
**Authority / relationship:** BR-04 relevance plus public/category/area eligibility; provider optional.
**Requirement:** The system shall suggest eligible creators relevant to the supplied need.  
**Preconditions:** eligible candidate set and valid need. **Trigger:** requester requests suggestions.
**Source / dependencies:** BR-03, BR-04; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery), [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-005-01 | For a need with known relevant fixture creators, the returned suggestions correspond to their permitted services/coverage and can be selected for further review. |
| AC-FR-MATCH-005-02 | A suspended/private candidate is not offered as an eligible booking recommendation despite a high computed score. |

#### FR-MATCH-006 — Recommendation explanations

**Approval / priority:** CONFIRMED; MUST — Inherited BR-04 relevance and explanation obligation; public eligibility also BR-03.  
**Primary / initiating actor:** Requester reading a recommendation. **Affected / secondary participants:** Recommended creator; explanation process.  
**Authority / relationship:** Reasons must be supported by available relevant public/work evidence.
**Requirement:** The system shall show understandable reasons supporting each suggested creator.  
**Preconditions:** recommendations generated. **Trigger:** suggestions displayed.
**Source / dependencies:** BR-03, BR-04; [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-006-01 | Each recommendation includes an understandable reason such as matching service/area or eligible work evidence; the reviewer can trace that reason to the candidate's recorded attributes. |
| AC-FR-MATCH-006-02 | A reason does not invent a qualification, completed booking or independent identity/quality assurance absent from the record. |

#### FR-MATCH-007 — No-AI ranking

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** System responding to optional AI unavailability. **Affected / secondary participants:** Requester; deterministic ranking component if adopted.  
**Authority / relationship:** Fallback implementation remains proposed; core discovery/matching cannot depend on Studio inclusion.
**Requirement:** Only if the cited proposal is adopted, the system shall provide the adopted non-AI ranking or explicit degraded-discovery outcome when optional AI fails.  
**Preconditions:** approved fallback behaviour. **Trigger:** AI unavailable or disabled.
**Source / dependencies:** BR-03, BR-04; [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-MATCH-003](04-business-rules.md#rule-match-003--no-ai-discovery-fallback).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-007-01 | If the proposed fallback ranking is adopted, an unavailable AI service still yields eligible ranked suggestions with labelled non-AI reasons. |
| AC-FR-MATCH-007-02 | If ranking cannot be produced, the requester sees an explicit degraded/no-result outcome rather than fabricated AI recommendations. |

#### FR-MATCH-008 — Unavailable candidate handling

**Approval / priority:** CONFIRMED; MUST — Derived from BR-03 at the capability's stated scope.  
**Primary / initiating actor:** System revalidating a selected discovery candidate. **Affected / secondary participants:** Requester; creator.  
**Authority / relationship:** Current authoritative visibility/service eligibility before new commitment.
**Requirement:** The system shall prevent selecting a candidate/service that is no longer eligible for a new booking.  
**Preconditions:** candidate visibility/availability changed. **Trigger:** requester selects stale recommendation.
**Source / dependencies:** BR-03, BR-04; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-008-01 | A creator/service made unavailable after the search is identified as unavailable when selected/revalidated; no booking confirmation is produced from the stale result. |
| AC-FR-MATCH-008-02 | A cached profile does not bypass the current visibility/eligibility check or reveal a newly private original. |

#### FR-MATCH-009 — No-results guidance

**Approval / priority:** CONFIRMED; MUST — Derived from BR-03 at the capability's stated scope.  
**Primary / initiating actor:** Visitor whose search has no eligible matches. **Affected / secondary participants:** Discovery process.  
**Authority / relationship:** No synthetic users or offers presented as genuine alternatives.
**Requirement:** The system shall show a truthful empty state and permitted next search action when discovery finds no candidate.  
**Preconditions:** valid search. **Trigger:** search produces zero matches.
**Source / dependencies:** BR-03, BR-04; [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage). **Rules:** [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MATCH-009-01 | An empty fixture search returns an explicit no-matches view and permits editing the need/category/area. |
| AC-FR-MATCH-009-02 | The empty state does not insert fictional creators or imply that a booking request was sent. |

### FR-JOB — Conditional jobs and applications

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible business representative; eligible creator; Integration / Data / Frontend / QA |
| Source purpose | BR-03, BR-05, BR-08; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); ADR-001, ADR-003 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Business/applicant/hire fixtures with linked booking-state comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/marketplace/jobs.ts:126-300`; `api/routes/jobs.mjs:33-93`; AUD-014/020; current restrictions are not automatic target policy approval |

#### FR-JOB-001 — Job creation

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Business manager creating a job for a specific business. **Affected / secondary participants:** Potential applicants after publication.  
**Authority / relationship:** DEC-009 scope approval and current membership of that business.
**Requirement:** Only if the cited scope/policy is approved, the system shall create an owned job draft/post only when pilot job scope is approved.  
**Preconditions:** DEC-009 inclusion and approved business eligibility. **Trigger:** business representative submits job.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion). **Rules:** [RULE-JOB-001](04-business-rules.md#rule-job-001--job-scope-guard).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-001-01 | If job posting is included, valid job information is saved as an owned draft with an attributable business/manager reference. |
| AC-FR-JOB-001-02 | A manager for a different business cannot create a job under the selected business's identity. |

#### FR-JOB-002 — Job publication

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Job's authorised business manager. **Affected / secondary participants:** Eligible public applicants.  
**Authority / relationship:** DEC-009 included; approved publication audience and current job eligibility.
**Requirement:** Only if the cited scope/policy is approved, the system shall expose an eligible open job to its approved audience.  
**Preconditions:** owned job meets approved publication policy. **Trigger:** author publishes job.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion). **Rules:** [RULE-JOB-001](04-business-rules.md#rule-job-001--job-scope-guard).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-002-01 | Publishing an eligible owned job makes its brief, permitted terms and open status visible to the approved audience. |
| AC-FR-JOB-002-02 | A closed/unapproved job is not presented as open for new applications. |

#### FR-JOB-003 — Application submission

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Creator applying to an open job. **Affected / secondary participants:** Job's authorised hiring manager.  
**Authority / relationship:** DEC-009 included; eligible creator and application/quote requirements.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an eligible creator's application and human quote for an open job.  
**Preconditions:** open eligible job and approved applicant policy. **Trigger:** creator applies.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-JOB-002](04-business-rules.md#rule-job-002--application-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-003-01 | A valid application associates that creator's proposal and human quote with the selected open job and is visible to its hiring manager. |
| AC-FR-JOB-003-02 | Applying after the job closes yields an ineligible-job outcome and no new active application. |

#### FR-JOB-004 — Application withdrawal

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Creator withdrawing their application. **Affected / secondary participants:** Job's hiring manager.  
**Authority / relationship:** Own eligible application; post-hire recovery is a separate policy.
**Requirement:** Only if the cited scope/policy is approved, the system shall withdraw the applicant's eligible application under the agreed lifecycle.  
**Preconditions:** owned application and permitted stage. **Trigger:** applicant withdraws.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-JOB-002](04-business-rules.md#rule-job-002--application-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-004-01 | An eligible withdrawal is visible to the applicant and hiring manager and removes the application from actionable candidates under the adopted lifecycle. |
| AC-FR-JOB-004-02 | An unrelated creator cannot withdraw the application or modify its quoted terms. |

#### FR-JOB-005 — Shortlisting

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised manager shortlisting for the job's business. **Affected / secondary participants:** Selected applicant.  
**Authority / relationship:** Current membership of owning business; shortlisted is not hired.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an authorised business representative's shortlist action.  
**Preconditions:** owned open job and eligible application. **Trigger:** representative shortlists.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-JOB-002](04-business-rules.md#rule-job-002--application-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-005-01 | A shortlist action marks the selected eligible application for further consideration without creating a booking. |
| AC-FR-JOB-005-02 | A manager of another business cannot shortlist or retrieve private applications for this job. |

#### FR-JOB-006 — Invitations

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised manager inviting a creator. **Affected / secondary participants:** Intended creator.  
**Authority / relationship:** Job scope adopted; owning-business membership and approved recipient eligibility.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an eligible creator invitation and expose it to its intended recipient.  
**Preconditions:** open owned job and eligible public candidate. **Trigger:** representative invites creator.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-JOB-002](04-business-rules.md#rule-job-002--application-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-006-01 | A valid invitation is linked to the selected job and visible to its intended creator with its current response state. |
| AC-FR-JOB-006-02 | An unrelated creator cannot read a private invitation addressed to someone else. |

#### FR-JOB-007 — Hiring

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised manager hiring a selected applicant. **Affected / secondary participants:** Selected creator; booking process.  
**Authority / relationship:** DEC-009 included; eligible application and agreed quote/terms.
**Requirement:** Only if the cited scope/policy is approved, the system shall create one consistent requested booking from the agreed selected application.  
**Preconditions:** job/application eligible and selection authorised. **Trigger:** representative hires.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-JOB-003](04-business-rules.md#rule-job-003--hiring-authority).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-007-01 | Hiring the eligible selected application creates one linked requested booking with the intended creator and agreed terms; the application/job view identifies that booking. |
| AC-FR-JOB-007-02 | Repeating the same completed hire request does not create a second booking or leave two conflicting hired applicants. |

#### FR-JOB-008 — Application declining

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised hiring manager declining an application. **Affected / secondary participants:** Affected applicant.  
**Authority / relationship:** Current job/business authority and adopted application lifecycle.
**Requirement:** Only if the cited scope/policy is approved, the system shall record the approved declined outcome for eligible applications.  
**Preconditions:** DEC-009 decline policy applicable. **Trigger:** authorised decline/competing hire/close.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows). **Rules:** [RULE-JOB-004](04-business-rules.md#rule-job-004--job-recovery).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-008-01 | A permitted decline is shown on the intended application to both manager and applicant without changing another application. |
| AC-FR-JOB-008-02 | Declining an application cannot silently cancel an already accepted booking; recovery follows the separate approved booking/job policy. |

#### FR-JOB-009 — Job closure

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised manager closing the business's job. **Affected / secondary participants:** Applicants and invitees.  
**Authority / relationship:** DEC-009 included; closure consequences still policy-bound.
**Requirement:** Only if the cited scope/policy is approved, the system shall close an owned open job with the approved application consequences.  
**Preconditions:** owned eligible job. **Trigger:** representative closes job.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows). **Rules:** [RULE-JOB-004](04-business-rules.md#rule-job-004--job-recovery).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-009-01 | A permitted close action makes the job unavailable for new applications and exposes the approved consequences for existing applicants/invitees. |
| AC-FR-JOB-009-02 | Job closure does not delete or relabel an already completed booking as unpaid or unsuccessful. |

#### FR-JOB-010 — Unsuccessful hire recovery

**Approval / priority:** CONDITIONAL; COULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** Authorised job manager applying an approved unsuccessful-hire recovery. **Affected / secondary participants:** Former applicant/creator; booking participants.  
**Authority / relationship:** DEC-009/016 approved reopen/reissue policy; old agreement history retained.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved job/application recovery after a declined/cancelled/failed hired booking.  
**Preconditions:** DEC-009/016 recovery policy approved. **Trigger:** linked booking becomes unsuccessful.
**Source / dependencies:** BR-03, BR-05, BR-08; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows). **Rules:** [RULE-JOB-004](04-business-rules.md#rule-job-004--job-recovery).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-JOB-010-01 | If reopening is permitted after an unsuccessful hire, the job/application view identifies the recovery state and any new booking is distinct from the earlier unsuccessful one. |
| AC-FR-JOB-010-02 | Recovery does not silently reactivate the old accepted agreement or overwrite its cancellation/decline history. |

### FR-BOOK — Booking requests, agreements and unsuccessful outcomes

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible booking requester, booked creator and authorised operator; System Design / Integration / Data / Frontend / QA |
| Source purpose | BR-05, BR-08, BR-11; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); ADR-001, ADR-003, ADR-005 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Actor/state/version fixtures, concurrent/replay outcomes and party/history comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016; current restrictions are not automatic target policy approval |

#### FR-BOOK-001 — Direct service request

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Eligible client or manager acting for a specific business. **Affected / secondary participants:** Selected creator.  
**Authority / relationship:** Own personal request or current management membership; current contact/service gates.
**Requirement:** The system shall record a booking request for an eligible selected published service.  
**Preconditions:** authenticated eligible requester, live service and required agreement input. **Trigger:** requester submits request.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management); [FR-AUTH-003](#fr-auth-003--contact-verification), [FR-SERVICE-008](#fr-service-008--usage-rights). **Rules:** [RULE-BOOK-001](04-business-rules.md#rule-book-001--booking-eligibility), [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-001-01 | A valid request for an eligible published service creates one requested booking linked to the intended requester, creator and presented terms; both authorised parties can retrieve it. |
| AC-FR-BOOK-001-02 | A global manager without membership of the selected business cannot create its booking; no authoritative booking or financial attempt is added. |

#### FR-BOOK-002 — Conditional job request

**Approval / priority:** CONDITIONAL; COULD — Proposed job-based scope under DEC-009; ordinary BR-05 booking remains MUST.  
**Primary / initiating actor:** Authorised job-hiring manager. **Affected / secondary participants:** Selected applicant/creator; booking process.  
**Authority / relationship:** Job scope DEC-009 and selected application eligibility; business membership required.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a job-based request consistently with an approved hire.  
**Preconditions:** DEC-009 scope, eligible hiring actor/application and terms. **Trigger:** approved job hire submitted.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); [FR-JOB-007](#fr-job-007--hiring). **Rules:** [RULE-JOB-003](04-business-rules.md#rule-job-003--hiring-authority), [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-002-01 | If job-based booking is included, an approved hire yields a requested booking linked to the application and its agreed human quote. |
| AC-FR-BOOK-002-02 | A stale/withdrawn application cannot produce a new booking merely because an older hire screen remains open. |

#### FR-BOOK-003 — Creator acceptance

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booked creator accepting the request. **Affected / secondary participants:** Requester.  
**Authority / relationship:** Assigned creator; requested state and current agreement version.
**Requirement:** The system shall record the authorised booked creator's acceptance of the identified agreement.  
**Preconditions:** request still eligible, agreed version current. **Trigger:** creator accepts request.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-003-01 | The booked creator accepts the current eligible requested booking. Both parties subsequently see acceptance of the same agreement version; the accepted terms remain identifiable. |
| AC-FR-BOOK-003-02 | A requester or different creator attempting acceptance is refused; booking and payment state remain unchanged. |
| AC-FR-BOOK-003-03 | Acceptance based on a superseded agreement version receives a stale/conflict outcome and cannot lock the obsolete terms. |

#### FR-BOOK-004 — Creator decline

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booked creator declining the request. **Affected / secondary participants:** Requester.  
**Authority / relationship:** Assigned creator; decline permitted at the current stage by DEC-014/016.
**Requirement:** The system shall record an authorised decline and expose the resulting unsuccessful outcome.  
**Preconditions:** eligible pending request under approved policy. **Trigger:** creator declines request.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-004-01 | A permitted decline records an attributable unsuccessful outcome and reason if required; both parties can distinguish it from pending acceptance or completion. |
| AC-FR-BOOK-004-02 | Repeating the same decline does not create another history outcome, confirm work completion or trigger an additional financial effect. |

#### FR-BOOK-005 — Booking confirmation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System recording the authoritative booking confirmation. **Affected / secondary participants:** Requester; booked creator.  
**Authority / relationship:** Only after approved acceptance/confirmation prerequisites; no independent user confirmation grant.
**Requirement:** The system shall make authoritative confirmation visible after the approved acceptance prerequisites succeed.  
**Preconditions:** online confirmed outcome and current eligibility. **Trigger:** acceptance/confirmation completes.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-005-01 | After the permitted confirmation prerequisites succeed, both parties see the same confirmed booking reference, agreement and service date/conditions. |
| AC-FR-BOOK-005-02 | If processing times out before confirmation is known, the view remains pending/unknown and supports status recovery instead of showing confirmed or paid. |

#### FR-BOOK-006 — Acceptance deadline

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System applying the adopted acceptance deadline. **Affected / secondary participants:** Booked creator; requester; notification service.  
**Authority / relationship:** DEC-014 window and service-start cutoff approved; no fixed duration inferred.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved response deadline and reminder/expiry boundary.  
**Preconditions:** DEC-014 deadline policy active. **Trigger:** response deadline reached.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-BOOK-008](04-business-rules.md#rule-book-008--acceptance-window).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-006-01 | With an approved window configured, the request view exposes its applicable response deadline and the authorised process identifies requests that exceed it. |
| AC-FR-BOOK-006-02 | A late response is assessed against the current deadline/state rather than a stale screen; no acceptance is committed if the approved policy makes it ineligible. |

#### FR-BOOK-007 — Agreement snapshot

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System preserving the parties' accepted agreement. **Affected / secondary participants:** Requester; booked creator.  
**Authority / relationship:** Accepted agreement exists; exact expanded content still DEC-028.
**Requirement:** The system shall retain the identifiable accepted booking agreement despite later service edits.  
**Preconditions:** parties accept an identified version. **Trigger:** agreement accepted.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-BOOK-003](04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-SERVICE-002](04-business-rules.md#rule-service-002--service-edits-do-not-rewrite-agreements).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-007-01 | After acceptance, editing or removing the associated published service leaves the booking's accepted version and stored historical terms unchanged and readable to its parties. |
| AC-FR-BOOK-007-02 | Generating a later booking/earnings view does not substitute the service's new title, price or rights for the values agreed in the earlier booking. |

#### FR-BOOK-008 — Agreement content

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Requester and booked creator reviewing the proposed full agreement content. **Affected / secondary participants:** Agreement-recording process.  
**Authority / relationship:** DEC-028 content approval; each party must see the same version before acceptance.
**Requirement:** Only if the cited proposal is adopted, the system shall present and retain the proposed full agreed content before acceptance.  
**Preconditions:** DEC-028 content policy approved. **Trigger:** parties review/accept terms.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [FR-BOOK-007](#fr-book-007--agreement-snapshot). **Rules:** [RULE-BOOK-004](04-business-rules.md#rule-book-004--agreement-content).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-008-01 | If the full-content proposal is adopted, the acceptance view and retained version include the approved deliverables, quantity, fee/commission/currency, dates, rights, revisions and cancellation terms. |
| AC-FR-BOOK-008-02 | An unresolved or missing required agreement field is surfaced before acceptance; the system does not fill it from a later edited service without the parties' agreement. |

#### FR-BOOK-009 — Agreement amendment

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Requester and booked creator agreeing a proposed amendment. **Affected / secondary participants:** Agreement-recording process.  
**Authority / relationship:** DEC-028 amendment method approved; neither party alone may replace an accepted version.
**Requirement:** Only if the cited proposal is adopted, the system shall record explicitly agreed amendments as a new attributable version.  
**Preconditions:** DEC-028 amendment policy agreed. **Trigger:** parties propose/accept amendment.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-BOOK-005](04-business-rules.md#rule-book-005--amendment-consent).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-009-01 | If amendments are adopted, explicit agreement records a new identifiable version with consenting parties/time and retains the previous accepted version. |
| AC-FR-BOOK-009-02 | One party's proposed change remains unaccepted and does not silently replace the governing price, deadline or deliverables. |

#### FR-BOOK-010 — Price consistency

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System presenting/calculating the accepted booking price. **Affected / secondary participants:** Requester; creator; financial component.  
**Authority / relationship:** Use accepted human-agreed amount/currency, not mutable current service values.
**Requirement:** The system shall use the accepted human-agreed price/currency for booking history rather than a changed current service price.  
**Preconditions:** valid agreement and applicable fee policy. **Trigger:** booking terms are accepted/read.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-SERVICE-001](04-business-rules.md#rule-service-001--human-price-authority), [RULE-SERVICE-002](04-business-rules.md#rule-service-002--service-edits-do-not-rewrite-agreements).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-010-01 | Changing the service price after acceptance leaves the booking's displayed agreed amount and currency unchanged. |
| AC-FR-BOOK-010-02 | A client-supplied price different from the authoritative offer/accepted agreement cannot silently become the booking price. |

#### FR-BOOK-011 — Booking history

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booking participant viewing history. **Affected / secondary participants:** Other participant; authorised operator where granted.  
**Authority / relationship:** Party/resource-scoped history access; operator grant separate.
**Requirement:** The system shall show authorised participants an attributable booking action history.  
**Preconditions:** authorised participant and existing booking. **Trigger:** booking action committed/read.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-BOOK-007](04-business-rules.md#rule-book-007--booking-history).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-011-01 | An authorised participant sees an ordered attributable history of the booking's recorded actions and outcomes, including unsuccessful actions that became authoritative outcomes. |
| AC-FR-BOOK-011-02 | An unrelated business manager cannot retrieve that private booking history using only a global manager role. |

#### FR-BOOK-012 — Cancellation

**Approval / priority:** CONFIRMED; MUST — BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy.  
**Primary / initiating actor:** Booking party requesting cancellation where policy permits. **Affected / secondary participants:** Other party; authorised cancellation reviewer/process.  
**Authority / relationship:** DEC-016 stage/actor/reason policy; any refund is a separate outcome.
**Requirement:** The system shall support a cancellation request and attributable outcome under the approved stage policy.  
**Preconditions:** DEC-016 actor/stage policy controls applicability. **Trigger:** eligible party requests cancellation.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-009](04-business-rules.md#rule-book-009--stage-dependent-cancellation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-012-01 | A party eligible at the approved stage submits cancellation and can see its accepted/pending/refused outcome and retained reason/history. |
| AC-FR-BOOK-012-02 | A party ineligible at that stage receives a refusal or the approved dispute route; no cancellation or refund is silently applied. |

#### FR-BOOK-013 — Expiration

**Approval / priority:** CONFIRMED; MUST — BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy.  
**Primary / initiating actor:** System applying an approved expiration outcome. **Affected / secondary participants:** Requester; booked creator.  
**Authority / relationship:** DEC-014/016 expiry rule and current booking state; process cannot impersonate a party.
**Requirement:** The system shall support the approved expiration outcome and communicate request recovery options.  
**Preconditions:** approved deadline/expiry policy. **Trigger:** eligible request expires.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-010](04-business-rules.md#rule-book-010--expiration-outcome).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-013-01 | A request meeting the approved expiry condition gains the attributable expired/unsuccessful outcome and parties receive the approved reissue/recovery information. |
| AC-FR-BOOK-013-02 | An already accepted/completed booking is not expired using an outdated pending-request timer. |

#### FR-BOOK-014 — No-show reporting

**Approval / priority:** CONFIRMED; MUST — BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy.  
**Primary / initiating actor:** Booking participant reporting a no-show. **Affected / secondary participants:** Other party; authorised reviewer.  
**Authority / relationship:** Participation and reporting/evidence conditions DEC-016/017.
**Requirement:** The system shall record a no-show report for an authorised participant and route it for approved handling.  
**Preconditions:** booking eligible under DEC-016. **Trigger:** party reports no-show.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-011](04-business-rules.md#rule-book-011--no-show-outcome).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-014-01 | A permitted no-show report is linked to the booking and reporting party, retains its evidence/reason and is visible in the approved review route. |
| AC-FR-BOOK-014-02 | A report alone does not establish fault, create an automatic refund or convert the work to successful completion. |

#### FR-BOOK-015 — Concurrent transitions

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booked creator and eligible cancelling requester acting concurrently. **Affected / secondary participants:** Other booking participant; authoritative transition process.  
**Authority / relationship:** Each action independently eligible; cancellation policy adopted; conflict mechanism not prescribed.
**Requirement:** The system shall prevent conflicting concurrent booking actions from both becoming authoritative.  
**Preconditions:** same booking/current version. **Trigger:** two conflicting actions submitted.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-015-01 | For a requested booking, concurrent eligible creator acceptance and requester cancellation produce only one authoritative transition. The losing action receives a clear conflict outcome; later reads by both parties show the same state. |
| AC-FR-BOOK-015-02 | Replaying the losing action after the winner commits does not add a second authoritative transition or duplicate booking-history/financial effect. |

#### FR-BOOK-016 — Duplicate requests

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Requester resubmitting the same logical booking request. **Affected / secondary participants:** Creator; booking process.  
**Authority / relationship:** Logical submission identity per future contract; distinct intentional requests remain distinguishable.
**Requirement:** The system shall avoid duplicate authoritative bookings/effects for repeated logical submissions.  
**Preconditions:** same logical request identity under agreed contract. **Trigger:** request retried/replayed.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-016-01 | Replaying one logical booking submission after a lost response returns/reveals its original outcome rather than creating a second booking. |
| AC-FR-BOOK-016-02 | If a replay carries conflicting agreed terms, the requester receives a conflict/review outcome and the original booking's terms are unchanged. |

#### FR-BOOK-017 — Invalid transitions

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booking party invoking a lifecycle action. **Affected / secondary participants:** Other participant; transition process.  
**Authority / relationship:** Correct actor still needs an eligible current lifecycle state.
**Requirement:** The system shall reject a booking action outside its approved lifecycle preconditions.  
**Preconditions:** existing booking and proposed action. **Trigger:** invalid-state action submitted.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-017-01 | An action permitted for the current state records its one resulting outcome and makes the next permitted actions consistent with that state. |
| AC-FR-BOOK-017-02 | Attempting acceptance on a completed booking is refused; completion, agreement and recorded payment evidence are unchanged. |

#### FR-BOOK-018 — Action permissions

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Actor attempting a specific booking action. **Affected / secondary participants:** Other party; authorised operator only with its separate grant.  
**Authority / relationship:** Creator accepts/declines/delivers; authorised requester approves/requests changes; other actions policy-bound.
**Requirement:** The system shall enforce approved participant/resource permissions for every booking action.  
**Preconditions:** authenticated actor and policy-scoped booking. **Trigger:** booking read/action attempted.
**Source / dependencies:** BR-05, BR-08, BR-11; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership), [RULE-ROLE-002](04-business-rules.md#rule-role-002--business-membership).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-BOOK-018-01 | The action matrix permits the assigned creator to accept/deliver and the authorised requester to review the delivered version, subject to the recorded state. |
| AC-FR-BOOK-018-02 | A different creator or a manager from a different business cannot execute either party's action; no private booking content or changed state is returned. |

### FR-DELIVERY — Deliverables, review and completion

| Shared family field | Value |
|---|---|
| Actors / workstreams | Booked creator; approved requesting party; authorised operator; Integration / Data / Frontend / QA |
| Source purpose | BR-05, BR-06, BR-08, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels); ADR-004, ADR-005 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Creator/requester file/version fixtures and work-review state comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010; current restrictions are not automatic target policy approval |

#### FR-DELIVERY-001 — Deliverable submission

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booked creator submitting deliverables. **Affected / secondary participants:** Authorised requester; storage processor.  
**Authority / relationship:** Assigned creator, eligible accepted/revision state and permitted asset ownership.
**Requirement:** The system shall record an authorised deliverable submission linked to the booking/version.  
**Preconditions:** eligible booking, owned permitted asset and approved submission policy. **Trigger:** creator submits deliverable.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-002](04-business-rules.md#rule-delivery-002--delivery-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-001-01 | A completed submission associates the intended files/version with the booking and makes the delivered review state available to its authorised requester. |
| AC-FR-DELIVERY-001-02 | A transfer interrupted before commitment leaves the booking without a false completed delivery and identifies the incomplete file/submission. |

#### FR-DELIVERY-002 — Delivery visibility

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System exposing a recorded delivery for review. **Affected / secondary participants:** Authorised requester; booked creator.  
**Authority / relationship:** Committed booking-linked delivery; notifications are separately evidenced.
**Requirement:** The system shall expose the committed delivery/version and its review status to the authorised client.  
**Preconditions:** authorised requester. **Trigger:** delivery committed/viewed.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-DELIVERY-001](04-business-rules.md#rule-delivery-001--private-delivery-access).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-002-01 | The authorised requester sees the submitted version, permitted file list and current review status matching the booking record. |
| AC-FR-DELIVERY-002-02 | A notification failure does not erase a committed delivery or falsely claim that the requester received the notification. |

#### FR-DELIVERY-003 — Private deliverable access

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Authorised requester retrieving the private delivery. **Affected / secondary participants:** Creator; file-access component.  
**Authority / relationship:** Current booking participation/approved delivery audience; no public-original entitlement.
**Requirement:** The system shall provide only authorised delivery access under the approved audience.  
**Preconditions:** approved party/reviewer and retained asset. **Trigger:** participant requests deliverable.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-DELIVERY-001](04-business-rules.md#rule-delivery-001--private-delivery-access).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-003-01 | A requester with the correct booking relationship can open the agreed delivered files associated with that booking/version. |
| AC-FR-DELIVERY-003-02 | A visitor with no booking/delivery permission is refused and receives no private file bytes even if the reference is known. |

#### FR-DELIVERY-004 — Client approval

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Authorised requester approving the delivery. **Affected / secondary participants:** Booked creator; booking/financial processes.  
**Authority / relationship:** Current delivered version; business approval requires membership of that booking's business.
**Requirement:** The system shall record explicit authorised approval of the identified delivered version.  
**Preconditions:** eligible requester and delivered version. **Trigger:** client approves delivery.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-003](04-business-rules.md#rule-delivery-003--approval-authority).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-004-01 | Approval of the identified delivered version is attributed to the authorised requester and both parties see that version as approved under the work lifecycle. |
| AC-FR-DELIVERY-004-02 | A manager of another business cannot approve this delivery or initiate its resulting release eligibility. |

#### FR-DELIVERY-005 — Change request

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Authorised requester requesting changes. **Affected / secondary participants:** Booked creator.  
**Authority / relationship:** Current reviewable delivery and adopted revision/scope conditions.
**Requirement:** The system shall record an authorised change request with actionable feedback.  
**Preconditions:** delivered version and agreed revision policy. **Trigger:** client requests changes.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-004](04-business-rules.md#rule-delivery-004--revision-allowance).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-005-01 | A valid change request records the requester's feedback against the delivered version and shows the creator what response is required. |
| AC-FR-DELIVERY-005-02 | A request outside the agreed revision/scope conditions receives the approved refusal/amendment/escalation route rather than silently expanding the accepted scope. |

#### FR-DELIVERY-006 — Revised delivery

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** Booked creator submitting a revision. **Affected / secondary participants:** Authorised requester.  
**Authority / relationship:** Eligible change request and permitted new files; prior version preserved.
**Requirement:** The system shall record a new submitted delivery version responding to an eligible change request.  
**Preconditions:** eligible change-request state and approved allowance. **Trigger:** creator redelivers.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-004](04-business-rules.md#rule-delivery-004--revision-allowance).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-006-01 | Redelivery records a new identifiable version linked to the change request and presents it for requester review while earlier delivery evidence remains available as permitted. |
| AC-FR-DELIVERY-006-02 | An unrelated creator cannot replace the delivery or remove the previous submitted evidence. |

#### FR-DELIVERY-007 — Revision allowance

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System applying the accepted revision conditions. **Affected / secondary participants:** Requester; booked creator; reviewer if escalation adopted.  
**Authority / relationship:** Allowance/response parameters DEC-015/028; not an invented fixed revision count.
**Requirement:** Only if the cited scope/policy is approved, the system shall enforce the accepted revision allowance/response conditions.  
**Preconditions:** DEC-015/028 allowance agreed. **Trigger:** revision-related action attempted.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-004](04-business-rules.md#rule-delivery-004--revision-allowance).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-007-01 | With an accepted allowance configured, the review flow distinguishes an eligible revision request from one beyond that allowance using the booking's retained terms. |
| AC-FR-DELIVERY-007-02 | Reaching the agreed limit does not itself approve delivery or release money; excess requests follow the approved amendment/dispute policy. |

#### FR-DELIVERY-008 — Non-response escalation

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System detecting overdue responses. **Affected / secondary participants:** Requester; creator; authorised operational reviewer.  
**Authority / relationship:** DEC-015 response window/reminders/escalation approved.
**Requirement:** Only if the cited scope/policy is approved, the system shall expose overdue client/creator responses for the approved reminder/operator process.  
**Preconditions:** DEC-015 window and ownership agreed. **Trigger:** review/acknowledgement deadline passes.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-DELIVERY-004](04-business-rules.md#rule-delivery-004--revision-allowance), [RULE-DELIVERY-005](04-business-rules.md#rule-delivery-005--silence-is-not-financial-approval).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-008-01 | When an adopted delivery-review or revision-response window elapses, the overdue state and responsible next action are exposed to the approved participants/operator. |
| AC-FR-DELIVERY-008-02 | Client silence, including after the proposed 72-hour window, does not by itself approve work or release funds; that duration is not adopted by this draft. |

#### FR-DELIVERY-009 — Disputed delivery

**Approval / priority:** CONFIRMED; MUST — BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy.  
**Primary / initiating actor:** Eligible booking party objecting to delivery. **Affected / secondary participants:** Other party; authorised dispute reviewer.  
**Authority / relationship:** DEC-017 participation/evidence policy and private delivery context.
**Requirement:** The system shall route an eligible delivery objection into the approved dispute process.  
**Preconditions:** DEC-017 eligibility applies. **Trigger:** party disputes delivery.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-DISPUTE-001](04-business-rules.md#rule-dispute-001--dispute-eligibility).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-009-01 | An eligible objection opens or links the approved dispute review against the identified delivery and preserves the submitted evidence. |
| AC-FR-DELIVERY-009-02 | Opening a dispute does not remove the earlier delivered version or present the disputed outcome as an agreed completion. |

#### FR-DELIVERY-010 — Completion outcome

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System recording the approved work-completion outcome. **Affected / secondary participants:** Requester; creator; financial/earnings processes.  
**Authority / relationship:** Approved completion prerequisites and identified work version; payment evidence independent.
**Requirement:** The system shall identify booking completion only after the approved work-approval prerequisites.  
**Preconditions:** valid approved delivery/lifecycle preconditions. **Trigger:** completion action/result occurs.
**Source / dependencies:** BR-05, BR-06, BR-08, BR-14; [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-DELIVERY-003](04-business-rules.md#rule-delivery-003--approval-authority).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DELIVERY-010-01 | After the approved work-completion conditions succeed, both parties see the completed-work outcome and its attributable agreement/delivery reference. |
| AC-FR-DELIVERY-010-02 | A completed booking without qualifying payment evidence remains ineligible for a genuine paid-work statement. |

### FR-PAY — Sandbox financial operations and conditional external-payment records

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible payer/creator; authorised financial operator; sandbox adapter; Integration / Data / QA / Cloud |
| Source purpose | BR-06, BR-11; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); ADR-003, ADR-005, ADR-008 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Sandbox-adapter evidence/replay/failure fixtures and financial-history reconciliation; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007; current restrictions are not automatic target policy approval |

#### FR-PAY-001 — Sandbox initiation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Eligible payer initiating a sandbox attempt. **Affected / secondary participants:** Sandbox provider; authorised payment-processing component; creator.  
**Authority / relationship:** Booking/payment prerequisites, agreed amount/currency and sandbox environment only.
**Requirement:** The system shall initiate an attributable sandbox payment attempt for an eligible booking.  
**Preconditions:** approved sandbox interface/model and current agreement. **Trigger:** authorised payer initiates sandbox payment.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model). **Rules:** [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-001-01 | The payer starts payment for an eligible booking and sees an attributable sandbox attempt reference and pending/result state tied to that booking's agreed amount/currency. |
| AC-FR-PAY-001-02 | If the sandbox is unavailable, initiation is shown as failed/unknown without a held-funds or paid claim. |
| AC-FR-PAY-001-03 | A payer-supplied amount differing from the applicable accepted agreement is refused or returned for agreement review before a new attempt is accepted. |

#### FR-PAY-002 — Sandbox authorisation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component receiving a sandbox authorisation outcome. **Affected / secondary participants:** Sandbox provider; payer; creator.  
**Authority / relationship:** Trusted attributable sandbox response for the existing attempt, not a user-edited booking status.
**Requirement:** The system shall record the sandbox-supported authorisation/equivalent attempt outcome.  
**Preconditions:** valid correlatable sandbox attempt. **Trigger:** sandbox attempt result received.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model). **Rules:** [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-002-01 | A supported sandbox authorisation/equivalent response is associated with the intended attempt and shown with its sandbox provenance. |
| AC-FR-PAY-002-02 | A failed or unrecognised authorisation outcome does not mark the attempt as held or released. |

#### FR-PAY-003 — Sandbox held status

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component recording a hold. **Affected / secondary participants:** Payer; creator; sandbox provider.  
**Authority / relationship:** Attributable sandbox hold/equivalent evidence; local secured flag insufficient.
**Requirement:** The system shall represent held funds only from the agreed sandbox outcome.  
**Preconditions:** eligible attributable authorisation/equivalent. **Trigger:** sandbox hold result received.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model). **Rules:** [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation).
**Current implementation:** SIMULATED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-003-01 | A confirmed sandbox hold for the correct attempt changes its displayed financial status to held with the corresponding evidence/reference and amount. |
| AC-FR-PAY-003-02 | Accepting the booking without sandbox hold evidence does not create a held-funds claim. |

#### FR-PAY-004 — Payment confirmation

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component classifying payment confirmation. **Affected / secondary participants:** Payer; creator; provider or direct-report participants where adopted.  
**Authority / relationship:** Evidence type must match the adopted payment model; no booking-status inference.
**Requirement:** The system shall record payment confirmation separately from booking approval with evidence provenance.  
**Preconditions:** valid payment attempt and approved confirmation source. **Trigger:** authoritative sandbox result or approved confirmation arrives.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence).
**Current implementation:** SIMULATED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-004-01 | The payment record identifies whether confirmation came from sandbox/provider evidence or a separately adopted party-acknowledgement process; the booking view uses the same provenance label. |
| AC-FR-PAY-004-02 | Changing work approval alone does not change unknown or reported-only payment evidence into provider-confirmed payment. |

#### FR-PAY-005 — Payment failure

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component handling failure. **Affected / secondary participants:** Payer; creator; operational reviewer where granted.  
**Authority / relationship:** Outcome must be linked to its attempt; recovery follows DEC-001.
**Requirement:** The system shall retain and expose a failed/unknown sandbox payment outcome and permitted recovery.  
**Preconditions:** attributable attempt. **Trigger:** attempt fails or result is unknown.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-005-01 | A declined sandbox attempt remains recorded as failed and offers the permitted retry/review action; no release or earnings success is shown for it. |
| AC-FR-PAY-005-02 | When the provider result is unknown after timeout, the attempt remains unknown/pending reconciliation rather than being silently retried as a new settled payment. |

#### FR-PAY-006 — Approval-linked release

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component executing an eligible sandbox release. **Affected / secondary participants:** Sandbox provider; payer; creator; authorised reviewer where required.  
**Authority / relationship:** Approved work/release conditions, current authority and attributable sandbox hold; dispute consequences DEC-017.
**Requirement:** The system shall release sandbox-held funds only when the approved work/release prerequisites succeed.  
**Preconditions:** held sandbox funds and required approval. **Trigger:** authorised release requested.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits); [FR-DELIVERY-004](#fr-delivery-004--client-approval), [FR-PAY-003](#fr-pay-003--sandbox-held-status); [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-PAY-003](04-business-rules.md#rule-pay-003--approval-linked-sandbox-release).
**Current implementation:** SIMULATED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-006-01 | With the required approval/hold conditions satisfied, one authorised release attempt records its sandbox outcome and updates the parties' financial view only when that outcome is known. |
| AC-FR-PAY-006-02 | A non-responsive client alone does not satisfy explicit approval or create a released-funds outcome. |
| AC-FR-PAY-006-03 | A user without release authority cannot initiate release; the recorded hold and payment history remain unchanged. |
| AC-FR-PAY-006-04 | If the approved dispute policy prevents release for the current case, release remains blocked/pending that policy's authorised resolution rather than bypassing the dispute. |

#### FR-PAY-007 — Duplicate payment events

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised payment-processing component handling financial event delivery. **Affected / secondary participants:** Sandbox provider; payer; creator; reconciliation reviewer.  
**Authority / relationship:** Same logical event identity; no provider-specific protocol assumed.
**Requirement:** The system shall process repeated logical payment/refund events without repeated financial effect.  
**Preconditions:** identifiable event and applicable attempt. **Trigger:** event redelivered/replayed.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-PAY-004](04-business-rules.md#rule-pay-004--idempotent-financial-events).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-007-01 | Re-delivery of an already recorded successful logical event leaves the original charge/refund/earnings effect unchanged and identifies the prior processing outcome. |
| AC-FR-PAY-007-02 | A repeated event with a conflicting amount/status is exposed for authorised reconciliation without overwriting the original event or applying a second financial effect. |

#### FR-PAY-008 — Financial event history

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Authorised payment-processing component recording the proposed event history. **Affected / secondary participants:** Participants; scoped financial reviewer.  
**Authority / relationship:** Proposed financial-history specification; privacy and historical-integrity guards apply.
**Requirement:** Only if the cited proposal is adopted, the system shall retain an attributable history of financial attempts/outcomes independent of mutable booking views.  
**Preconditions:** permitted source and valid correlation. **Trigger:** financial event accepted.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-PAY-005](04-business-rules.md#rule-pay-005--reconciliation-evidence), [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-008-01 | If adopted, the history lets an authorised reviewer follow an attempt from initiation through known outcomes using linked booking/event references, actors/processes and times. |
| AC-FR-PAY-008-02 | A later failed attempt does not erase the earlier success/failure evidence or recalculate its recorded amount from a new service price. |

#### FR-PAY-009 — Reconciliation

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Authorised financial reviewer reconciling a mismatch. **Affected / secondary participants:** Payment-processing component; sandbox provider; relevant parties.  
**Authority / relationship:** Proposed reconciliation workflow; scoped review authority and approved evidence source.
**Requirement:** Only if the cited proposal is adopted, the system shall identify unmatched/conflicting financial records for authorised review.  
**Preconditions:** approved evidence/model and operator scope. **Trigger:** reconciliation requested/triggered.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-PAY-005](04-business-rules.md#rule-pay-005--reconciliation-evidence).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-009-01 | If reconciliation is adopted, an unmatched/conflicting fixture event appears in the permitted review set with the competing references/amounts and unresolved status. |
| AC-FR-PAY-009-02 | Recording a review note alone does not invent provider success, release funds or replace a party-reported payment with independently verified evidence. |

#### FR-PAY-010 — Direct payment report

**Approval / priority:** CONDITIONAL; SHOULD — Proposed SHOULD for payer reporting under DEC-001; BR-06 mandates sandbox, not direct-payment records.  
**Primary / initiating actor:** Payer reporting a payment made outside Rebook. **Affected / secondary participants:** Creator; authorised record processor.  
**Authority / relationship:** Conditional DEC-001 direct-recording scope; own booking/payer relationship.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a payer's outside-platform payment report if adopted.  
**Preconditions:** DEC-001 model approved and eligible booking. **Trigger:** payer reports direct payment.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility); [FR-PAY-011](#fr-pay-011--creator-receipt-acknowledgement). **Rules:** [RULE-PAY-006](04-business-rules.md#rule-pay-006--direct-payment-recording).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-010-01 | If direct recording is adopted, a payer report records booking, amount/currency, report time and allowed evidence with status clearly marked reported; it initiates no platform transfer. |
| AC-FR-PAY-010-02 | The payer's report alone does not mark creator receipt confirmed, produce provider verification or qualify an otherwise ineligible record as genuine earnings. |

#### FR-PAY-011 — Creator receipt acknowledgement

**Approval / priority:** CONDITIONAL; SHOULD — Conditional recipient acknowledgement under DEC-001 and DEC-019; SHOULD is proposed, the confirmation method remains unapproved, and BR-06 requires sandbox payments rather than direct-payment recording.  
**Primary / initiating actor:** Booked creator acknowledging or disputing reported receipt. **Affected / secondary participants:** Reporting payer; record processor.  
**Authority / relationship:** Conditional DEC-001/019 receipt workflow; only the relevant creator may respond.
**Requirement:** Only if the cited scope/policy is approved, the system shall record the creator's attributable confirmation/disagreement about a direct report.  
**Preconditions:** DEC-001/019 acknowledgement policy approved. **Trigger:** creator responds to direct payment report.
**Source / dependencies:** BR-06, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-PAY-007](04-business-rules.md#rule-pay-007--receipt-confirmation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-011-01 | If the acknowledgement model is adopted, the intended creator's response is attributable to them and the payer can distinguish acknowledged receipt from disputed/pending receipt. |
| AC-FR-PAY-011-02 | A payer or another creator cannot submit that receipt response on the intended creator's behalf; party acknowledgement is never labelled provider-verified. |

#### FR-PAY-012 — Commission calculation

**Approval / priority:** CONDITIONAL; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** System calculating an adopted transaction's fees. **Affected / secondary participants:** Payer; creator; authorised human fee-policy owner.  
**Authority / relationship:** DEC-002 model/base/rounding/collection approved; calculations use retained transaction rules.
**Requirement:** Only if the cited scope/policy is approved, the system shall calculate and disclose financial amounts using the agreed transaction rule and rounding.  
**Preconditions:** DEC-002 rule/base/currency/collection policy approved. **Trigger:** sandbox/eligible financial record calculated.
**Source / dependencies:** BR-06, BR-11; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-051](02-requirements-clarification.md#dec-051--localisation). **Rules:** [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version), [RULE-COM-003](04-business-rules.md#rule-com-003--rounding-and-collection), [RULE-COM-004](04-business-rules.md#rule-com-004--currency-precision), [RULE-COM-006](04-business-rules.md#rule-com-006--fee-disclosure).
**Current implementation:** SIMULATED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-012-01 | For an adopted fee rule, the displayed client charge, creator amount and platform allocation reconcile to that transaction's agreed base/currency and recorded rounding rule. |
| AC-FR-PAY-012-02 | A configuration change does not recalculate historical transactions; an unapproved rate is not silently applied to the next one. |

#### FR-PAY-013 — Live-processing exclusion

**Approval / priority:** CONFIRMED; MUST — Supplied explicit pilot scope constraint.  
**Primary / initiating actor:** System enforcing the pilot's payment boundary. **Affected / secondary participants:** Payer; creator; payment operator.  
**Authority / relationship:** Live platform processing excluded; sandbox/direct records kept distinct.
**Requirement:** The system shall prevent the pilot from presenting or initiating live platform payment processing.  
**Preconditions:** pilot application and financial interface. **Trigger:** user selects a financial operation.
**Source / dependencies:** BR-06; No open decision changes this invariant. **Rules:** [RULE-PAY-008](04-business-rules.md#rule-pay-008--no-live-platform-payments).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-013-01 | Every enabled platform payment attempt in the pilot is identified as sandbox; direct reports remain evidence records rather than platform transfers. |
| AC-FR-PAY-013-02 | A request to initiate live platform money movement is refused and cannot be made eligible by changing a client-side label. |

#### FR-PAY-014 — Sandbox commission configuration

**Approval / priority:** PROPOSED; SHOULD — Independent proposed sandbox demonstration priority.  
**Primary / initiating actor:** Authorised sandbox demonstrator configuring the proposed fee model. **Affected / secondary participants:** Payer/creator demonstration views; fee calculator.  
**Authority / relationship:** DEC-002 configuration proposal only; no authority to set real pilot tariffs.
**Requirement:** Only if the cited proposal is adopted, the system shall support an adopted configurable sandbox fee model without altering historic records.  
**Preconditions:** DEC-002 configuration scope/rule authority approved. **Trigger:** authorised sandbox rule configuration requested.
**Source / dependencies:** BR-06; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-COM-002](04-business-rules.md#rule-com-002--sandbox-configuration), [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PAY-014-01 | If configurable sandbox fees are adopted, a new demonstration uses the chosen labelled sandbox configuration while retaining the configuration/rule reference for that attempt. |
| AC-FR-PAY-014-02 | Changing the sandbox configuration does not alter previously recorded demonstration amounts or apply a fee to real direct-payment records. |

### FR-REFUND — Refund operations and external refund records

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible requester; authorised refund reviewer/operator; sandbox adapter; Integration / Data / Frontend / QA |
| Source purpose | BR-06, BR-08, BR-11; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility); ADR-005 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Request/reviewer/execution fixtures and refund-balance/history comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found; current restrictions are not automatic target policy approval |

#### FR-REFUND-001 — Refund request

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Eligible booking party requesting a refund. **Affected / secondary participants:** Other party; authorised refund reviewer.  
**Authority / relationship:** DEC-016/018 stage/reason/eligibility policy; request is not execution.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a refund request with its reason and attributable status.  
**Preconditions:** DEC-018 eligibility/policy applies. **Trigger:** eligible party requests refund.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REFUND-001](04-business-rules.md#rule-refund-001--refund-eligibility).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-001-01 | A permitted request records the booking/payment reference, requested amount/reason and an attributable pending/refused/accepted-for-review outcome visible to its authorised participants. |
| AC-FR-REFUND-001-02 | A request against an unrelated booking is refused without changing the financial record or exposing private payment evidence. |

#### FR-REFUND-002 — Refund decision

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised refund reviewer deciding a request. **Affected / secondary participants:** Requesting party; other party; execution processor.  
**Authority / relationship:** Approved decision authority DEC-018, separate from making a request or confirming provider completion.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an authorised refund approval/refusal and reason.  
**Preconditions:** approved reviewer and eligible evidence. **Trigger:** reviewer decides request.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-REFUND-004](04-business-rules.md#rule-refund-004--refund-authority).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-002-01 | A permitted approval/refusal records reviewer, reason and authorised amount/outcome; the requester can distinguish the decision from actual refund completion. |
| AC-FR-REFUND-002-02 | A requesting party lacking reviewer authority cannot approve their own refund by submitting an approval field. |

#### FR-REFUND-003 — Full sandbox refund

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised refund-processing component executing a full sandbox refund. **Affected / secondary participants:** Sandbox provider; payer; creator; approving reviewer.  
**Authority / relationship:** Eligible sandbox transaction and approved full amount/authority.
**Requirement:** The system shall demonstrate an authorised full sandbox refund with attributable outcome.  
**Preconditions:** agreed policy approves full amount and valid refundable sandbox record. **Trigger:** full sandbox refund executed.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-REFUND-005](04-business-rules.md#rule-refund-005--failed-refund-truth).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-003-01 | A successful full sandbox refund is linked to the original payment and its known sandbox outcome; the financial view distinguishes refunded from merely approved. |
| AC-FR-REFUND-003-02 | If execution fails, the transaction is not shown as successfully refunded and eligible recovery remains visible. |

#### FR-REFUND-004 — Partial sandbox refund

**Approval / priority:** CONDITIONAL; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Authorised refund-processing component executing an adopted partial refund. **Affected / secondary participants:** Sandbox provider; parties; authorised reviewer.  
**Authority / relationship:** Partial-refund scope, amount/base/fees and eligibility require DEC-018/002.
**Requirement:** Only if the cited scope/policy is approved, the system shall support an authorised partial sandbox refund if the approved policy/model requires it.  
**Preconditions:** DEC-018 partial eligibility/amount policy approved. **Trigger:** partial refund executed.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REFUND-002](04-business-rules.md#rule-refund-002--full-or-partial-amounts), [RULE-REFUND-003](04-business-rules.md#rule-refund-003--no-duplicate-refund-effect).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-004-01 | If partial refunds are adopted, a permitted amount below the refundable balance records that amount and remaining balance without implying a full refund. |
| AC-FR-REFUND-004-02 | An amount exceeding the remaining refundable balance is refused; neither cumulative refunds nor earnings adjustments exceed the permitted outcome. |

#### FR-REFUND-005 — Failed refund handling

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** System handling failed or unknown refund execution. **Affected / secondary participants:** Authorised financial operator; payer; creator.  
**Authority / relationship:** Execution evidence differs from approval; approved retry/escalation required.
**Requirement:** The system shall expose failed/unknown sandbox refunds for retry or approved escalation.  
**Preconditions:** attributable sandbox refund attempt. **Trigger:** refund result fails/is unknown.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REFUND-005](04-business-rules.md#rule-refund-005--failed-refund-truth).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-005-01 | A failed refund attempt remains visible as failed with its payment/request reference and the permitted retry/escalation route. |
| AC-FR-REFUND-005-02 | A timeout with unknown outcome is not marked refunded or blindly duplicated; its status is reconciled under the approved recovery policy. |

#### FR-REFUND-006 — Refund event uniqueness

**Approval / priority:** CONFIRMED; MUST — Derived from BR-06 at the capability's stated scope.  
**Primary / initiating actor:** Authorised refund-processing component receiving a repeated refund event. **Affected / secondary participants:** Sandbox provider; parties.  
**Authority / relationship:** Logical refund identity and original recorded outcome.
**Requirement:** The system shall avoid a repeated logical refund producing a second financial effect.  
**Preconditions:** same refund identity or already-refunded amount. **Trigger:** refund request/event repeated.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REFUND-003](04-business-rules.md#rule-refund-003--no-duplicate-refund-effect).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-006-01 | Replaying a previously completed logical refund returns/reveals the existing outcome without increasing total refunded value or adding another earnings deduction. |
| AC-FR-REFUND-006-02 | A conflicting replay is held for the approved conflict/reconciliation route and does not replace the original refund amount. |

#### FR-REFUND-007 — External refund report

**Approval / priority:** CONDITIONAL; SHOULD — Conditional recording of a refund made outside Rebook under DEC-001 and DEC-018; SHOULD is proposed, the record does not reverse or transfer money, and BR-06 requires sandbox refunds rather than external-refund recording.  
**Primary / initiating actor:** Party reporting a refund made outside Rebook. **Affected / secondary participants:** Other party acknowledging where adopted; record processor.  
**Authority / relationship:** DEC-001/018 direct-recording policy; platform cannot reverse an external payment.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a refund reportedly made outside Rebook when direct recording is adopted.  
**Preconditions:** DEC-001/018/019 evidence/confirmation policy approved. **Trigger:** party reports external refund.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-REFUND-006](04-business-rules.md#rule-refund-006--external-refund-record).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-007-01 | If direct refunds are recorded, the report identifies the related payment, amount/currency and permitted evidence, labelled reported/acknowledged according to the approved model. |
| AC-FR-REFUND-007-02 | A refund approval/report in Rebook does not claim that Rebook reversed an external transfer or that independent provider confirmation exists. |

#### FR-REFUND-008 — Refund history access

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Booking party or explicitly authorised financial reviewer reading refund history. **Affected / secondary participants:** Other permitted party.  
**Authority / relationship:** Own booking or scoped review grant; proposed history presentation.
**Requirement:** Only if the cited proposal is adopted, the system shall provide authorised users the refund decision/attempt history relevant to their work.  
**Preconditions:** owned/authorised booking and approved data policy. **Trigger:** authorised party/operator views history.
**Source / dependencies:** BR-06, BR-08, BR-11; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-PAY-005](04-business-rules.md#rule-pay-005--reconciliation-evidence).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REFUND-008-01 | If the history view is adopted, the viewer can distinguish request, decision, execution attempts and confirmed adjustments for that booking. |
| AC-FR-REFUND-008-02 | An operator without the corresponding case/business grant cannot retrieve another party's private refund evidence. |

### FR-DISPUTE — Dispute submission, review and closure

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible booking parties; approved reviewer/operator; Integration / Data / Frontend / operations / QA |
| Source purpose | BR-08, BR-10, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); ADR-001, ADR-005, ADR-010 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Case/evidence/reviewer fixtures and attributable-resolution inspection; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain; current restrictions are not automatic target policy approval |

#### FR-DISPUTE-001 — Dispute submission

**Approval / priority:** CONFIRMED; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Eligible booking party raising a dispute. **Affected / secondary participants:** Other party; authorised dispute reviewer.  
**Authority / relationship:** DEC-017 eligible actor/stage/window/evidence; BR-08 resolution remains mandatory.
**Requirement:** The system shall record an eligible booking dispute and expose its review status.  
**Preconditions:** approved actor/stage/evidence eligibility. **Trigger:** eligible party submits dispute.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-DISPUTE-001](04-business-rules.md#rule-dispute-001--dispute-eligibility).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-001-01 | A permitted dispute identifies its booking, reporting party and reason and exposes the approved review status without presenting the disputed matter as settled. |
| AC-FR-DISPUTE-001-02 | An unrelated user cannot create a dispute on that booking or gain access to its private delivery/payment record. |

#### FR-DISPUTE-002 — Dispute evidence

**Approval / priority:** CONFIRMED; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Dispute party submitting evidence. **Affected / secondary participants:** Authorised reviewer; other party only within approved audience.  
**Authority / relationship:** Own/permitted evidence and case participation; no default public publication.
**Requirement:** The system shall attach permitted attributable private evidence to a dispute.  
**Preconditions:** approved evidence types/ownership/retention policy. **Trigger:** party submits evidence.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-DISPUTE-002](04-business-rules.md#rule-dispute-002--evidence-ownership-and-access).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-002-01 | An accepted evidence submission is associated with the intended case and submitting party, with its permitted source/ownership information retained. |
| AC-FR-DISPUTE-002-02 | Unsupported/unowned private evidence is refused and does not become publicly accessible through the case. |

#### FR-DISPUTE-003 — Evidence access control

**Approval / priority:** CONFIRMED; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Permitted case participant or assigned reviewer requesting evidence. **Affected / secondary participants:** Evidence owner; access-control component.  
**Authority / relationship:** Case-purpose audience and current grant; membership of another business is insufficient.
**Requirement:** The system shall restrict dispute evidence to the approved purpose-bound audience.  
**Preconditions:** authorised case participant/reviewer. **Trigger:** evidence requested.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-DISPUTE-002](04-business-rules.md#rule-dispute-002--evidence-ownership-and-access).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-003-01 | The assigned permitted reviewer can access the case evidence needed for review without access to unrelated cases. |
| AC-FR-DISPUTE-003-02 | A reviewer assigned only to another case is refused the evidence and receives no private document/file content. |

#### FR-DISPUTE-004 — Review assignment

**Approval / priority:** PROPOSED; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Authorised review allocator under the proposed assignment process. **Affected / secondary participants:** Assigned reviewer; dispute parties.  
**Authority / relationship:** Assignment grant and conflict-of-interest policy DEC-013/017/037.
**Requirement:** Only if the cited proposal is adopted, the system shall assign an approved non-conflicted reviewer through the agreed process.  
**Preconditions:** DEC-013/017/025 role/assignment policy approved. **Trigger:** case routed for review.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-DISPUTE-003](04-business-rules.md#rule-dispute-003--impartial-review), [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-004-01 | If assignment is adopted, the case identifies its authorised reviewer and records reassignment where required by the approved conflict policy. |
| AC-FR-DISPUTE-004-02 | An ungranted staff account cannot assign itself case authority merely by knowing the dispute reference. |

#### FR-DISPUTE-005 — Dispute resolution

**Approval / priority:** CONFIRMED; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Authorised dispute reviewer recording a resolution. **Affected / secondary participants:** Booking parties; authorised refund/booking processors.  
**Authority / relationship:** Correct case assignment/authority and approved resolution policy; financial execution separate.
**Requirement:** The system shall record an authorised reasoned dispute resolution and permitted consequences.  
**Preconditions:** DEC-017/018 resolution authority and evidence complete. **Trigger:** reviewer resolves case.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-DISPUTE-004](04-business-rules.md#rule-dispute-004--resolution-authority), [RULE-DISPUTE-005](04-business-rules.md#rule-dispute-005--resolution-history).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-005-01 | A valid resolution records the reviewer, reason, time and permitted outcome; both parties see the attributable result within the approved disclosure scope. |
| AC-FR-DISPUTE-005-02 | An unapproved financial consequence is not executed solely because it appears in a reviewer note; the applicable refund/payment prerequisites still apply. |

#### FR-DISPUTE-006 — Escalation

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Assigned reviewer or party invoking an approved escalation route. **Affected / secondary participants:** Authorised escalation owner; dispute parties.  
**Authority / relationship:** DEC-017/025 authority and unresolved/conflicted-case conditions.
**Requirement:** Only if the cited scope/policy is approved, the system shall route unresolved/conflicted disputes to the approved escalation authority.  
**Preconditions:** agreed operator/backup policy. **Trigger:** case requires escalation.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-DISPUTE-004](04-business-rules.md#rule-dispute-004--resolution-authority).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-006-01 | If escalation is adopted, an eligible case records the referral and responsible review route while its earlier evidence/decisions remain retained. |
| AC-FR-DISPUTE-006-02 | Where no escalation authority is agreed, the case shows pending responsibility rather than an invented resolved outcome or response deadline. |

#### FR-DISPUTE-007 — Appeal

**Approval / priority:** CONDITIONAL; COULD — Independent proposed optional policy/capability; no parent BR mandates this extension.  
**Primary / initiating actor:** Eligible party appealing a resolution. **Affected / secondary participants:** Independent reviewer if approved; original reviewer; other party.  
**Authority / relationship:** Appeal eligibility/window/authority DEC-017; not automatically part of BR-08.
**Requirement:** Only if the cited scope/policy is approved, the system shall record a permitted appeal and its attributable outcome if approved.  
**Preconditions:** DEC-017 appeal route/window approved. **Trigger:** eligible party appeals.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management). **Rules:** [RULE-DISPUTE-006](04-business-rules.md#rule-dispute-006--appeals).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-007-01 | If appeals are adopted, a permitted appeal is linked to the prior resolution and its new outcome is distinguishable from the original decision. |
| AC-FR-DISPUTE-007-02 | An appeal submission alone does not delete or rewrite the prior resolution or trigger an automatic refund. |

#### FR-DISPUTE-008 — Dispute closure history

**Approval / priority:** CONFIRMED; MUST — Derived from BR-08 at the capability's stated scope.  
**Primary / initiating actor:** Authorised case reviewer/process closing a dispute. **Affected / secondary participants:** Booking parties; authorised records steward.  
**Authority / relationship:** Approved closure conditions and retention policy; preserve reasons/history.
**Requirement:** The system shall preserve and expose authorised closure reasons and earlier resolution history.  
**Preconditions:** authorised valid closure. **Trigger:** case closed/viewed.
**Source / dependencies:** BR-08, BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-DISPUTE-005](04-business-rules.md#rule-dispute-005--resolution-history).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-DISPUTE-008-01 | A permitted closure identifies the final recorded reason/outcome and leaves earlier resolution and booking/payment references accessible to authorised review. |
| AC-FR-DISPUTE-008-02 | Closing a dispute does not erase the associated financial evidence or falsely turn a failed refund into a completed one. |

### FR-REVIEW — Completed-work reviews and reputation

| Shared family field | Value |
|---|---|
| Actors / workstreams | Eligible review author; creator; authorised moderation reviewer; Integration / Frontend / QA |
| Source purpose | BR-07, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); ADR-001, ADR-003 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Completed-booking/author fixtures and review/rating-count comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07; current restrictions are not automatic target policy approval |

#### FR-REVIEW-001 — Completed-booking eligibility

**Approval / priority:** CONFIRMED; MUST — Derived from BR-07 at the capability's stated scope.  
**Primary / initiating actor:** Prospective reviewer of a completed booking. **Affected / secondary participants:** Booked creator; review-eligibility process.  
**Authority / relationship:** Eligible completed booking required BR-07; exact dispute/refund eligibility DEC-017/018.
**Requirement:** The system shall accept a review only when the booking meets approved completed-work eligibility.  
**Preconditions:** eligible completed booking and authorised review author. **Trigger:** review submitted.
**Source / dependencies:** BR-07, BR-14; [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy); [FR-DELIVERY-010](#fr-delivery-010--completion-outcome). **Rules:** [RULE-REVIEW-001](04-business-rules.md#rule-review-001--completed-work-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-001-01 | An author meeting the adopted completed-booking eligibility rule is offered the review action for that specific booking. |
| AC-FR-REVIEW-001-02 | A requested/accepted but uncompleted booking cannot produce a genuine completed-booking review. |

#### FR-REVIEW-002 — Reviewer identity

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-07 at the capability's stated scope.  
**Primary / initiating actor:** Requester or approved business representative submitting a review. **Affected / secondary participants:** Creator; represented business.  
**Authority / relationship:** Exact author/representation policy DEC-037/017/018; no unrelated-business authority.
**Requirement:** Only if the cited scope/policy is approved, the system shall attribute a review to its eligible actual author/represented business.  
**Preconditions:** approved reviewer/representation policy. **Trigger:** review accepted.
**Source / dependencies:** BR-07, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-REVIEW-002](04-business-rules.md#rule-review-002--reviewer-policy).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-002-01 | Under the approved reviewer policy, the review identifies its attributable author and the booking/business represented. |
| AC-FR-REVIEW-002-02 | A manager with no membership/representation authority for that booking's business cannot review it on the business's behalf. |

#### FR-REVIEW-003 — Review submission

**Approval / priority:** CONFIRMED; MUST — Derived from BR-07 at the capability's stated scope.  
**Primary / initiating actor:** Eligible booking reviewer. **Affected / secondary participants:** Booked creator; permitted public viewers.  
**Authority / relationship:** Completion/author checks plus valid review content under adopted fields.
**Requirement:** The system shall record a valid eligible rating/comment against its completed booking.  
**Preconditions:** valid approved rating/comment policy. **Trigger:** eligible author submits review.
**Source / dependencies:** BR-07, BR-14; [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REVIEW-001](04-business-rules.md#rule-review-001--completed-work-eligibility).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-003-01 | A valid eligible review is stored against the correct completed booking and appears in the creator's permitted review view with the corresponding author/provenance. |
| AC-FR-REVIEW-003-02 | Invalid review content is returned for correction without creating a review or changing the creator's rating. |

#### FR-REVIEW-004 — Duplicate prevention

**Approval / priority:** CONFIRMED; MUST — Derived from BR-07 at the capability's stated scope.  
**Primary / initiating actor:** Eligible reviewer retrying the same booking review. **Affected / secondary participants:** Creator; review-recording component.  
**Authority / relationship:** Review identity/uniqueness policy; repeated transmission is not a second work event.
**Requirement:** The system shall avoid duplicate review entries from a repeated logical author/booking submission.  
**Preconditions:** same eligible author and booking. **Trigger:** review retried.
**Source / dependencies:** BR-07, BR-14; No open decision changes this invariant. **Rules:** [RULE-REVIEW-003](04-business-rules.md#rule-review-003--uniqueness).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-004-01 | A repeated submission for an already reviewed booking preserves one review and one contribution to the creator's rating/count. |
| AC-FR-REVIEW-004-02 | A second conflicting submission follows the approved conflict/edit rule and does not silently double the review weight. |

#### FR-REVIEW-005 — Creator response

**Approval / priority:** PROPOSED; COULD — Independent proposed optional policy/capability; no parent BR mandates this extension.  
**Primary / initiating actor:** Booked creator responding to their review. **Affected / secondary participants:** Original reviewer; public viewers where permitted.  
**Authority / relationship:** Proposed response scope/edit/count policy; own creator response only.
**Requirement:** Only if the cited proposal is adopted, the system shall allow an authorised creator response if that reputation capability is adopted.  
**Preconditions:** existing review and approved response/edit policy. **Trigger:** creator responds.
**Source / dependencies:** BR-07, BR-14; [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-REVIEW-004](04-business-rules.md#rule-review-004--creator-reply).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-005-01 | If replies are adopted, the creator's permitted response is attached to the intended review and labelled as a creator response rather than another customer review. |
| AC-FR-REVIEW-005-02 | Another creator cannot publish the response or overwrite the original reviewer's words. |

#### FR-REVIEW-006 — Reported review handling

**Approval / priority:** CONDITIONAL; SHOULD — Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply.  
**Primary / initiating actor:** Permitted reporter raising a review concern. **Affected / secondary participants:** Authorised moderator; review author; creator.  
**Authority / relationship:** Approved moderation/report policy DEC-013/027; report alone is not adjudication.
**Requirement:** Only if the cited scope/policy is approved, the system shall route reported reviews through the approved moderation process.  
**Preconditions:** DEC-027 reporting/visibility policy approved. **Trigger:** user reports review.
**Source / dependencies:** BR-07, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-006-01 | A submitted eligible review report enters the authorised review route with the reason and target review identified. |
| AC-FR-REVIEW-006-02 | The report itself does not remove the review, decide fault or erase its completed-booking provenance without an authorised moderation outcome. |

#### FR-REVIEW-007 — Dispute and refund effects

**Approval / priority:** CONDITIONAL; MUST — Derived from BR-07 at the capability's stated scope.  
**Primary / initiating actor:** System evaluating review eligibility after a dispute or refund outcome. **Affected / secondary participants:** Review author; creator; authorised moderator.  
**Authority / relationship:** DEC-017/018 eligibility/visibility effect explicitly approved.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply the approved effect of disputes/refunds on review eligibility/visibility.  
**Preconditions:** DEC-017/018 review policy approved. **Trigger:** booking dispute/refund outcome changes.
**Source / dependencies:** BR-07, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-REVIEW-005](04-business-rules.md#rule-review-005--disputed-or-refunded-work).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REVIEW-007-01 | With an approved outcome policy, the review's permitted visibility/eligibility reflects that dispute/refund outcome and the record retains its reason/provenance. |
| AC-FR-REVIEW-007-02 | Absent an agreed policy, the system does not assume either automatic review deletion or automatic continued eligibility; the affected acceptance scenario remains decision-dependent. |

### FR-EARN — Earnings history, provenance and exports

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator record owner; authorised statement recipient; Data / Integration / Frontend / QA |
| Source purpose | BR-11, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); ADR-003, ADR-005 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Mixed-provenance earning fixtures and row/total/export reconciliation; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011; current restrictions are not automatic target policy approval |

#### FR-EARN-001 — Completed paid-work record

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** Creator viewing eligible earnings. **Affected / secondary participants:** Financial record/classification process.  
**Authority / relationship:** Creator-owned completed work plus payment evidence meeting DEC-019; BR-11 SHOULD.
**Requirement:** The system shall show eligible completed paid work in the creator's earnings history.  
**Preconditions:** completed work and approved payment evidence eligibility. **Trigger:** owner views earnings.
**Source / dependencies:** BR-11, BR-14; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility); [FR-PAY-004](#fr-pay-004--payment-confirmation), [FR-DELIVERY-010](#fr-delivery-010--completion-outcome). **Rules:** [RULE-EARN-001](04-business-rules.md#rule-earn-001--genuine-paid-work-eligibility).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-001-01 | A qualifying completed-and-paid fixture appears in the creator's earnings history with its booking and payment-evidence provenance. |
| AC-FR-EARN-001-02 | An approved booking with unknown/unconfirmed payment does not appear as genuine paid work. |

#### FR-EARN-002 — Simulated separation

**Approval / priority:** CONFIRMED; MUST — Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records.  
**Primary / initiating actor:** Creator generating a genuine earnings statement. **Affected / secondary participants:** Permitted statement recipient; export processor.  
**Authority / relationship:** Truth principle applies whenever any statement is generated; sandbox/demo never genuine.
**Requirement:** The system shall exclude sandbox/simulated amounts from genuine shareable earnings totals.  
**Preconditions:** record classified by real/sandbox/simulated provenance. **Trigger:** statement/export generated.
**Source / dependencies:** BR-11, BR-14; No open decision changes this invariant. **Rules:** [RULE-EARN-002](04-business-rules.md#rule-earn-002--simulated-separation).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-002-01 | In a mixed fixture history, genuine totals and exported/shareable figures exclude every sandbox/simulated amount while retaining accurate provenance for eligible genuine records. |
| AC-FR-EARN-002-02 | If the history contains only simulated transactions, the genuine statement shows no qualifying earnings rather than a positive genuine total. |

#### FR-EARN-003 — Direct-payment labels

**Approval / priority:** CONFIRMED; MUST — Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records.  
**Primary / initiating actor:** System labelling a direct-payment record in earnings output. **Affected / secondary participants:** Creator; permitted statement recipient; reporting payer.  
**Authority / relationship:** If DEC-001/019 direct records are enabled, truth is mandatory; acknowledgement method still conditional.
**Requirement:** Whenever adopted direct-payment records are displayed, the system shall distinguish payer reports, creator acknowledgement and independent provider confirmation; truthful labelling does not approve that recording workflow.
**Preconditions:** DEC-001/019 recording adopted. **Trigger:** direct record displayed/exported.
**Source / dependencies:** BR-11, BR-14; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-EARN-003](04-business-rules.md#rule-earn-003--evidence-labels).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-003-01 | A statement containing an eligible direct record explicitly distinguishes payer-reported, creator-acknowledged and independently provider-confirmed evidence using the adopted provenance categories. |
| AC-FR-EARN-003-02 | Creator acknowledgement alone never yields a provider-verified or certified-proof-of-income label. |

#### FR-EARN-004 — Gross and fee breakdown

**Approval / priority:** PROPOSED; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** Creator inspecting the proposed financial breakdown. **Affected / secondary participants:** Payer where permitted; calculation process.  
**Authority / relationship:** Adopted disclosure model and transaction-time commission rules DEC-002.
**Requirement:** Only if the cited proposal is adopted, the system shall show agreed gross amounts and applicable fee deductions separately.  
**Preconditions:** approved currency/commission record. **Trigger:** owner views financial record.
**Source / dependencies:** BR-11, BR-14; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version), [RULE-COM-006](04-business-rules.md#rule-com-006--fee-disclosure).
**Current implementation:** SIMULATED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-004-01 | If the breakdown is adopted, each eligible entry separately shows its agreed gross, applicable fees and resulting creator amount with currency; the arithmetic reconciles to its retained rule. |
| AC-FR-EARN-004-02 | A new commission configuration does not change a previously recorded entry's displayed historical deductions. |

#### FR-EARN-005 — Refund-adjusted net

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** System applying an eligible confirmed refund adjustment. **Affected / secondary participants:** Creator; authorised financial reviewer.  
**Authority / relationship:** DEC-018/019 adjustment/evidence policy and retained original events.
**Requirement:** Only if the cited scope/policy is approved, the system shall show net earnings reflecting confirmed eligible refund adjustments.  
**Preconditions:** DEC-018/019 net/correction policy approved. **Trigger:** refund adjustment confirmed.
**Source / dependencies:** BR-11, BR-14; [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure). **Rules:** [RULE-EARN-005](04-business-rules.md#rule-earn-005--net-refund-effect), [RULE-COM-005](04-business-rules.md#rule-com-005--refund-adjustments).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-005-01 | A confirmed eligible refund produces the approved linked adjustment in net earnings while the original gross/payment record remains identifiable. |
| AC-FR-EARN-005-02 | A failed or unconfirmed refund report does not silently reduce settled net earnings as though the money had been returned. |

#### FR-EARN-006 — Earnings export

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** Creator exporting their permitted earnings. **Affected / secondary participants:** Permitted recipient; export processor.  
**Authority / relationship:** Own record access; genuine/simulated separation and provenance labels mandatory.
**Requirement:** The system shall export the creator's permitted earnings history with accurate provenance labels.  
**Preconditions:** authorised owner and approved field/eligibility policy. **Trigger:** owner exports statement.
**Source / dependencies:** BR-11, BR-14; [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-EARN-006](04-business-rules.md#rule-earn-006--owner-export-and-sharing).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-006-01 | The downloaded statement reconciles its qualifying booking rows, currency-specific totals and evidence labels to the creator's authorised source records. |
| AC-FR-EARN-006-02 | Another creator cannot obtain that private statement; an incomplete export is not offered as a complete verified income record. |

#### FR-EARN-007 — Shareable record

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** Creator sharing an adopted earnings record. **Affected / secondary participants:** Chosen recipient; sharing-access process.  
**Authority / relationship:** DEC-019/024 sharing audience/revocation model; no default public exposure.
**Requirement:** Only if the cited scope/policy is approved, the system shall provide the approved owner-controlled sharing mechanism for eligible earnings.  
**Preconditions:** DEC-019/024 audience/fields/link-or-file model approved. **Trigger:** creator requests sharing.
**Source / dependencies:** BR-11, BR-14; [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives). **Rules:** [RULE-EARN-006](04-business-rules.md#rule-earn-006--owner-export-and-sharing), [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-007-01 | If sharing is adopted, the owner chooses the permitted audience and receives a statement/link whose visible content matches the eligible labelled records. |
| AC-FR-EARN-007-02 | A person outside that approved audience cannot retrieve private earnings using a guessed or withdrawn sharing reference. |

#### FR-EARN-008 — Historical integrity

**Approval / priority:** PROPOSED; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** System preserving historical financial meaning. **Affected / secondary participants:** Creator; permitted financial reviewer.  
**Authority / relationship:** Proposed historical representation; mandatory no-silent-rewrite integrity guard.
**Requirement:** Only if the cited proposal is adopted, the system shall preserve transaction-time earning/agreement/rule provenance in later statements.  
**Preconditions:** approved history/correction policy. **Trigger:** historic record viewed after rule/service change.
**Source / dependencies:** BR-11, BR-14; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-EARN-004](04-business-rules.md#rule-earn-004--historical-preservation), [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-008-01 | If adopted, regenerating a past statement after current prices/rates change preserves the transaction-time agreement, amounts and rule provenance. |
| AC-FR-EARN-008-02 | A correction is distinguishable from the original event and does not conceal a previous amount by silently overwriting it. |

#### FR-EARN-009 — No eligible earnings

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-11 at the capability's stated scope.  
**Primary / initiating actor:** Creator with no qualifying earnings. **Affected / secondary participants:** Statement/export processor.  
**Authority / relationship:** No fictional data may fill a genuine record.
**Requirement:** The system shall show a truthful empty/ineligible record state when no qualifying paid work exists.  
**Preconditions:** no eligible completed paid work. **Trigger:** owner requests earnings.
**Source / dependencies:** BR-11, BR-14; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility). **Rules:** [RULE-EARN-001](04-business-rules.md#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-002](04-business-rules.md#rule-earn-002--simulated-separation).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-EARN-009-01 | The genuine earnings view states that no work meets the current eligibility/payment criteria and shows no positive genuine total. |
| AC-FR-EARN-009-02 | Demo profiles or approved-but-unpaid bookings do not populate the empty view as genuine earnings. |

### FR-NOTIFY — Operational notifications and optional channels

| Shared family field | Value |
|---|---|
| Actors / workstreams | Intended recipient; authorised event producer/operator; Integration / Cloud / Frontend / QA |
| Source purpose | BR-05, BR-01, BR-08, BR-12, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications); ADR-007, ADR-008 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Event/recipient/provider-result fixtures and delivery/retry history; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent; current restrictions are not automatic target policy approval |

#### FR-NOTIFY-001 — Essential event notification

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System handling an eligible booking/operational event. **Affected / secondary participants:** Intended booking participant; messaging service.  
**Authority / relationship:** Event/recipient/channel policy DEC-036 and contact budget DEC-010.
**Requirement:** The system shall deliver the agreed essential notification for an eligible business event to its intended recipient.  
**Preconditions:** DEC-036 event/channel/recipient policy and delivery service available. **Trigger:** eligible verification/booking/delivery/dispute/refund event occurs.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-NOTIFY-001](04-business-rules.md#rule-notify-001--eventrecipient-policy).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-001-01 | An adopted booking request, acceptance/decline, expiration/cancellation, delivery/revision/approval, dispute or refund event creates the corresponding intended-recipient notification outcome under the approved event policy. |
| AC-FR-NOTIFY-001-02 | A manager from another business is not selected as the recipient of private booking details merely because they have a manager role. |

#### FR-NOTIFY-002 — Contact verification notification

**Approval / priority:** CONFIRMED; MUST — Derived from BR-05 at the capability's stated scope.  
**Primary / initiating actor:** System issuing a contact-verification message requested by its subject. **Affected / secondary participants:** Applicant/account holder; messaging service.  
**Authority / relationship:** Correct verification purpose/contact; code lifecycle belongs to FR-AUTH.
**Requirement:** The system shall deliver the approved contact-verification message without disclosing other private data.  
**Preconditions:** approved phone/email route and message budget. **Trigger:** verification challenge issued.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-NOTIFY-001](04-business-rules.md#rule-notify-001--eventrecipient-policy), [RULE-NOTIFY-002](04-business-rules.md#rule-notify-002--recipient-minimisation), [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity).
**Current implementation:** INTERFACE ONLY.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-002-01 | A verification notification is addressed to the subject's requested permitted contact and refers to the current challenge; delivery status is distinguishable from successful proof. |
| AC-FR-NOTIFY-002-02 | A logging-only development implementation is not displayed as operational SMS/email receipt or as verified contact. |

#### FR-NOTIFY-003 — Delivery status

**Approval / priority:** PROPOSED; SHOULD — Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST.  
**Primary / initiating actor:** System recording an adopted notification-delivery outcome. **Affected / secondary participants:** Intended recipient; authorised delivery operator; provider.  
**Authority / relationship:** Proposed status workflow; truthful evidence labels apply regardless of channel.
**Requirement:** Only if the cited proposal is adopted, the system shall expose attributable pending/sent/failed/unknown notification status to approved audiences.  
**Preconditions:** approved status/recipient access policy. **Trigger:** delivery attempt result received.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-NOTIFY-003](04-business-rules.md#rule-notify-003--delivery-truth).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-003-01 | If delivery-status tracking is adopted, a confirmed provider acceptance/delivery response is associated with the correct message and shown at its actual assurance level. |
| AC-FR-NOTIFY-003-02 | A failed/unknown provider result remains failed/unknown rather than being labelled delivered because the notification was queued or logged. |

#### FR-NOTIFY-004 — Retry and escalation

**Approval / priority:** PROPOSED; SHOULD — Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST.  
**Primary / initiating actor:** System retrying under an adopted message policy. **Affected / secondary participants:** Recipient; authorised support operator.  
**Authority / relationship:** Approved attempt limits/escalation and logical message identity DEC-036.
**Requirement:** Only if the cited proposal is adopted, the system shall apply the approved bounded retry/fallback/escalation process after notification failure.  
**Preconditions:** DEC-036/010 retry/cost policy agreed. **Trigger:** attempt fails or expires.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards). **Rules:** [RULE-NOTIFY-004](04-business-rules.md#rule-notify-004--retries-and-duplicates).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-004-01 | If retries are adopted, a failed eligible message is retried within the agreed budget/limit and its attempt history remains tied to the original event. |
| AC-FR-NOTIFY-004-02 | After the configured limit is reached, further automatic attempts stop and the approved failure/escalation state is visible; no infinite retry is implied. |

#### FR-NOTIFY-005 — Duplicate notification control

**Approval / priority:** PROPOSED; SHOULD — Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST.  
**Primary / initiating actor:** System handling a repeated notification event. **Affected / secondary participants:** Intended recipient; messaging service.  
**Authority / relationship:** Adopted logical-message identity; notification handling has no independent booking/financial authority.
**Requirement:** Only if the cited proposal is adopted, the system shall preserve logical notification identity across repeated event/attempt processing.  
**Preconditions:** approved event/recipient scope. **Trigger:** same event redelivered.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards). **Rules:** [RULE-NOTIFY-004](04-business-rules.md#rule-notify-004--retries-and-duplicates).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-005-01 | If duplicate control is adopted, replaying one notification event does not create another logical business event or another payment/booking transition. |
| AC-FR-NOTIFY-005-02 | A changed recipient/content under the same logical identity is surfaced as a conflict under the agreed policy rather than silently sending private content to the new destination. |

#### FR-NOTIFY-006 — Preferences

**Approval / priority:** CONDITIONAL; COULD — Independent proposed optional policy/capability; no parent BR mandates this extension.  
**Primary / initiating actor:** Account holder setting adopted communication preferences. **Affected / secondary participants:** Notification selection process.  
**Authority / relationship:** DEC-036 essential versus optional channels; preferences cannot authorise privacy disclosure.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply permitted notification preferences without suppressing required essential communications by accident.  
**Preconditions:** DEC-036 essential/optional preference policy approved. **Trigger:** recipient changes preferences.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-NOTIFY-001](04-business-rules.md#rule-notify-001--eventrecipient-policy).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-006-01 | If preferences are adopted, a permitted change is retained for that account and applied to subsequent eligible optional notifications. |
| AC-FR-NOTIFY-006-02 | Disabling an optional channel does not falsely satisfy an essential verification step or send private messages to an unverified replacement contact. |

#### FR-NOTIFY-007 — WhatsApp option

**Approval / priority:** CONDITIONAL; COULD — Inherited BR-12.  
**Primary / initiating actor:** System sending an approved optional WhatsApp notification. **Affected / secondary participants:** Intended recipient; WhatsApp adapter/provider if adopted.  
**Authority / relationship:** BR-12 COULD and DEC-010/036 scope/budget/privacy approval; no provider selected.
**Requirement:** Only if the cited scope/policy is approved, the system shall support WhatsApp notifications only under an approved optional integration scope.  
**Preconditions:** BR-12 COULD channel adopted with budget/privacy review. **Trigger:** eligible optional message requested.
**Source / dependencies:** BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels). **Rules:** [RULE-NOTIFY-005](04-business-rules.md#rule-notify-005--optional-channels).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-007-01 | If WhatsApp is adopted, a permitted message has its own channel-specific delivery evidence and failure outcome. |
| AC-FR-NOTIFY-007-02 | If WhatsApp is not configured/adopted, the product identifies it as unavailable; the SMS/email abstraction is not treated as evidence of WhatsApp delivery. |

#### FR-NOTIFY-008 — Browser push option

**Approval / priority:** CONDITIONAL; COULD — Independent proposed priority; DEC-042.  
**Primary / initiating actor:** Account holder opting into proposed browser push. **Affected / secondary participants:** System push dispatcher; browser service.  
**Authority / relationship:** DEC-042 adoption, supported device and explicit permission; separate from BR-12.
**Requirement:** Only if the cited scope/policy is approved, the system shall offer opted-in browser push only where approved and supported.  
**Preconditions:** DEC-042/038 scope and device permission/support. **Trigger:** user opts in or push event occurs.
**Source / dependencies:** BR-05, BR-01, BR-08, BR-12, BR-14; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality). **Rules:** [RULE-NOTIFY-005](04-business-rules.md#rule-notify-005--optional-channels), [RULE-OFFLINE-003](04-business-rules.md#rule-offline-003--account-isolation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-NOTIFY-008-01 | If push is adopted and supported, an opted-in user receives the permitted notification through the approved subscription with its attributable status. |
| AC-FR-NOTIFY-008-02 | A browser denying or lacking push support retains the ordinary approved notification/recovery path and is not represented as subscribed. |

### FR-ADMIN — Administration, verification and oversight

| Shared family field | Value |
|---|---|
| Actors / workstreams | Explicitly authorised administrator/reviewer or support operator; Integration / Frontend / Cloud / QA |
| Source purpose | BR-10, BR-08, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-005](02-requirements-clarification.md#dec-005--administration-dashboard-priority), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); ADR-010, ADR-011 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Scoped staff/case fixtures and administrative action/audit comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009; current restrictions are not automatic target policy approval |

#### FR-ADMIN-001 — Verification queue

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised identity or business verification reviewer. **Affected / secondary participants:** Applicant; administrative queue process.  
**Authority / relationship:** Correct review grant and case purpose; publication reviewer is a separate capability.
**Requirement:** The system shall show authorised staff the eligible verification cases and permitted review actions.  
**Preconditions:** approved review grant and case scope. **Trigger:** reviewer opens queue.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants), [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-001-01 | The granted reviewer sees only their permitted verification cases, current statuses and evidence needed to act under the adopted model. |
| AC-FR-ADMIN-001-02 | A publication-only reviewer cannot obtain identity documents or approve business identity by opening the verification queue. |

#### FR-ADMIN-002 — Booking oversight

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised booking-oversight operator. **Affected / secondary participants:** Booking parties.  
**Authority / relationship:** Explicit oversight scope under DEC-013/037; not implicit authority to transact for a party.
**Requirement:** The system shall provide authorised oversight of pilot bookings and their exception states.  
**Preconditions:** DEC-013 minimum scope/grants agreed. **Trigger:** operator inspects bookings.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-002-01 | The permitted oversight view identifies bookings and their current work/payment/exception states without conflating booking approval with payment. |
| AC-FR-ADMIN-002-02 | Opening oversight does not itself grant acceptance, release or refund powers; an ungranted operator sees no private booking record. |

#### FR-ADMIN-003 — Refund oversight

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised refund-oversight reviewer. **Affected / secondary participants:** Booking parties; refund execution component.  
**Authority / relationship:** Approved refund decision/monitoring scope; execution evidence separate.
**Requirement:** The system shall show authorised staff refund status/decision evidence and permitted interventions.  
**Preconditions:** DEC-013/018 authority agreed. **Trigger:** operator reviews refund.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy). **Rules:** [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege), [RULE-REFUND-004](04-business-rules.md#rule-refund-004--refund-authority).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-003-01 | The reviewer can distinguish pending refund requests, decisions and failed/confirmed execution outcomes for permitted cases. |
| AC-FR-ADMIN-003-02 | A read-only oversight permission cannot approve or execute a refund. |

#### FR-ADMIN-004 — Report oversight

**Approval / priority:** CONFIRMED; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised report moderator. **Affected / secondary participants:** Reporter; subject of report.  
**Authority / relationship:** Report-purpose grant and approved moderation policy.
**Requirement:** The system shall provide the authorised moderation report queue and decision status.  
**Preconditions:** approved report/reviewer scope. **Trigger:** reviewer opens reports.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-004-01 | The moderator sees permitted reports, target references/reasons and their review state, with private evidence limited to case purpose. |
| AC-FR-ADMIN-004-02 | A moderator cannot read unrelated reports or infer financial access from moderation authority. |

#### FR-ADMIN-005 — Administrative audit records

**Approval / priority:** PROPOSED; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** System recording the proposed administrative audit trail. **Affected / secondary participants:** Authorised audit reviewer; affected subject.  
**Authority / relationship:** Adopted actor/purpose/outcome fields and privacy-safe retention.
**Requirement:** Only if the cited proposal is adopted, the system shall retain attributable audit evidence for privileged interventions.  
**Preconditions:** approved audit purpose/fields/retention. **Trigger:** privileged action committed.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ADMIN-002](04-business-rules.md#rule-admin-002--administrative-audit-evidence).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-005-01 | If the audit trail is adopted, a sampled privileged action can be traced to its actor, purpose, time, target and outcome. |
| AC-FR-ADMIN-005-02 | Private document bytes, session secrets and financial credentials are absent from the administrative audit output. |

#### FR-ADMIN-006 — Reviewer assignment

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Explicitly authorised review allocator. **Affected / secondary participants:** Assigned identity/publication/dispute reviewer; affected applicant/parties.  
**Authority / relationship:** Separate allocation grant and case type; DEC-013/017/027/037.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply approved distinct identity/publication/dispute review grants and assignments.  
**Preconditions:** DEC-013/027/037 process approved. **Trigger:** staff grant/assignment changes.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-006-01 | A permitted assignment identifies the reviewer, case type and resulting scope; reassignment updates the accessible case set under the adopted policy. |
| AC-FR-ADMIN-006-02 | Assignment to a publication case does not grant identity, payment or dispute-resolution powers. |

#### FR-ADMIN-007 — Operational escalation

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised support operator invoking the adopted escalation process. **Affected / secondary participants:** Assigned operational owner; affected parties.  
**Authority / relationship:** DEC-025/035 responsibilities, support window and backup route still pending.
**Requirement:** Only if the cited scope/policy is approved, the system shall route unresolved operational cases to confirmed primary/backup responsibility.  
**Preconditions:** DEC-025/035 ownership/escalation approved. **Trigger:** case cannot be resolved normally.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-007-01 | If operational escalation is adopted, an unresolved permitted case records its referral, next responsible role and unresolved status. |
| AC-FR-ADMIN-007-02 | An unassigned incident is shown as awaiting ownership rather than resolved, and no response-time commitment is invented. |

#### FR-ADMIN-008 — Privilege removal

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised staff-access administrator. **Affected / secondary participants:** Affected staff/reviewer; access-control process.  
**Authority / relationship:** Approved provisioning/removal authority DEC-037; no self-grant.
**Requirement:** Only if the cited scope/policy is approved, the system shall remove granted access through the approved revocation process.  
**Preconditions:** DEC-037 provisioning policy agreed. **Trigger:** authorised access removal requested.
**Source / dependencies:** BR-10, BR-08, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access). **Rules:** [RULE-ADMIN-003](04-business-rules.md#rule-admin-003--provisioning-and-removal).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ADMIN-008-01 | After removal of a staff/reviewer grant, subsequent protected actions requiring that grant are refused under the approved revocation policy. |
| AC-FR-ADMIN-008-02 | A user without staff-access authority cannot remove or extend another person's grant, and no remaining unrelated business membership is silently changed. |

### FR-REPORT — Reporting and moderation

| Shared family field | Value |
|---|---|
| Actors / workstreams | Authenticated reporter; authorised moderation reviewer; Integration / Frontend / privacy owner / QA |
| Source purpose | BR-10, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); ADR-006, ADR-010 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Reporter/moderator/visibility fixtures and private-evidence access; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/trust/verification.ts:301-380`; `api/routes/trust.mjs:33-51`; audit portfolio-report domain; current restrictions are not automatic target policy approval |

#### FR-REPORT-001 — Profile and media report

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Permitted signed-in reporter. **Affected / secondary participants:** Creator/profile subject; authorised moderator.  
**Authority / relationship:** Approved report categories/identity policy DEC-013/027; no public accusation as outcome.
**Requirement:** Only if the cited scope/policy is approved, the system shall record an eligible report of a profile/portfolio concern.  
**Preconditions:** approved reporting policy and valid target. **Trigger:** reporter submits reason/evidence.
**Source / dependencies:** BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REPORT-001-01 | An eligible report identifies the target profile/media and reason and gives the reporter the permitted acknowledgement/review reference. |
| AC-FR-REPORT-001-02 | Reporting does not itself hide the profile, transfer asset ownership or publicly disclose private evidence. |

#### FR-REPORT-002 — Report evidence access

**Approval / priority:** CONFIRMED; MUST — Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records.  
**Primary / initiating actor:** Authorised case moderator or permitted evidence participant. **Affected / secondary participants:** Reporter; evidence subject.  
**Authority / relationship:** Case-specific minimum-purpose access, not global admin/private-file access.
**Requirement:** The system shall restrict report details/evidence to approved purpose-bound reviewers.  
**Preconditions:** approved reviewer scope. **Trigger:** report evidence requested.
**Source / dependencies:** BR-10, BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-PRIV-004](04-business-rules.md#rule-priv-004--private-evidence-control).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REPORT-002-01 | An assigned permitted moderator can inspect the report evidence needed for the case without exposing it on the public profile. |
| AC-FR-REPORT-002-02 | A person unrelated to the case cannot retrieve the private evidence by its reference. |

#### FR-REPORT-003 — Visibility intervention

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Authorised visibility moderator. **Affected / secondary participants:** Creator; public viewers.  
**Authority / relationship:** Approved moderation/visibility authority DEC-013/027; decision reasons preserved.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply an authorised hide/block/dismiss decision with reason.  
**Preconditions:** approved moderation policy and eligible case. **Trigger:** reviewer decides report.
**Source / dependencies:** BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REPORT-003-01 | A permitted hide/restore outcome changes the target's public eligibility and records who made the decision and the approved reason. |
| AC-FR-REPORT-003-02 | An unauthorised report submission or guessed moderator action does not change visibility. |

#### FR-REPORT-004 — Appeal or correction route

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Affected creator invoking an approved correction/appeal route. **Affected / secondary participants:** Authorised independent reviewer if adopted; original moderator.  
**Authority / relationship:** DEC-027 appeal/representation policy; no automatic reopening.
**Requirement:** Only if the cited scope/policy is approved, the system shall provide the adopted moderation appeal/reinstatement route.  
**Preconditions:** DEC-027 appeal/powers approved. **Trigger:** affected user challenges moderation.
**Source / dependencies:** BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REPORT-004-01 | If the route is adopted, the creator's permitted correction/appeal is linked to the moderation decision and exposes its attributable outcome. |
| AC-FR-REPORT-004-02 | Submitting an appeal does not silently restore hidden content or erase the original moderation decision. |

#### FR-REPORT-005 — Reported review routing

**Approval / priority:** CONDITIONAL; SHOULD — Derived from BR-10 at the capability's stated scope.  
**Primary / initiating actor:** Permitted user reporting a review. **Affected / secondary participants:** Review author; creator; authorised moderator.  
**Authority / relationship:** Adopted review-report and privacy policy.
**Requirement:** Only if the cited scope/policy is approved, the system shall associate a permitted review report with the approved review-moderation process.  
**Preconditions:** DEC-027 review-report scope approved. **Trigger:** review report submitted.
**Source / dependencies:** BR-10, BR-14; [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review). **Rules:** [RULE-HUB-003](04-business-rules.md#rule-hub-003--visibility-and-moderation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-REPORT-005-01 | A review report references the specific booking review and reason and enters the permitted moderation queue. |
| AC-FR-REPORT-005-02 | Report processing preserves the review's author/work provenance and does not create another rating or automatically decide a related refund. |

### FR-ANALYTICS — Conditional pilot measurement

| Shared family field | Value |
|---|---|
| Actors / workstreams | Authorised pilot analyst/operator; data event producer; Data / Product / QA |
| Source purpose | BR-13, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); ADR-011 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Known event/cohort/window fixtures and aggregate/privacy reconciliation; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `docs/rebook/pilot-proposal.md:52-64`; audit AUD-018; no dedicated analytics route/entity/test found; current restrictions are not automatic target policy approval |

#### FR-ANALYTICS-001 — Booking measures

**Approval / priority:** CONDITIONAL; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** Authorised pilot analyst requesting a report. **Affected / secondary participants:** Aggregate-report process.  
**Authority / relationship:** BR-13 COULD scope/metric definitions DEC-006/023; no real cohort data assumed.
**Requirement:** Only if the cited scope/policy is approved, the system shall produce agreed booking-request and completion counts for a specified reporting period.  
**Preconditions:** DEC-006/023 definitions and analytics scope approved. **Trigger:** authorised report requested.
**Source / dependencies:** BR-13, BR-14; [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-004](04-business-rules.md#rule-analytics-004--reporting-periods).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-001-01 | If analytics is included, a fixture report separates booking requests from completed bookings using the approved event/cohort/window definitions and reconciles each count to eligible fixture events. |
| AC-FR-ANALYTICS-001-02 | A rejected/duplicate request is not counted as an additional completed booking. |

#### FR-ANALYTICS-002 — Conversion

**Approval / priority:** CONDITIONAL; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** Authorised pilot analyst measuring conversion. **Affected / secondary participants:** Aggregate-report process.  
**Authority / relationship:** Approved numerator, denominator, cohort/window DEC-023.
**Requirement:** Only if the cited scope/policy is approved, the system shall calculate conversion using the agreed eligible numerator/denominator/cohort window.  
**Preconditions:** DEC-023 funnel definitions approved. **Trigger:** conversion report requested.
**Source / dependencies:** BR-13, BR-14; [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-002-01 | For a fixture with known eligible starts and conversions, the reported conversion numerator, denominator and resulting value match the approved definition. |
| AC-FR-ANALYTICS-002-02 | A zero or unavailable denominator is labelled undefined/not available under the agreed rule rather than yielding an invented conversion rate. |

#### FR-ANALYTICS-003 — Repeat usage

**Approval / priority:** CONDITIONAL; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** Authorised pilot analyst measuring repeat usage. **Affected / secondary participants:** Aggregate-report process.  
**Authority / relationship:** Approved repeat participant/client identity/window definition.
**Requirement:** Only if the cited scope/policy is approved, the system shall measure repeat participation using agreed identity/cohort/privacy rules.  
**Preconditions:** DEC-023 definitions and approved data purpose. **Trigger:** repeat report requested.
**Source / dependencies:** BR-13, BR-14; [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-003-01 | The repeat-usage result reconciles to the qualifying repeat participants in the fixture and identifies the definition/report period used. |
| AC-FR-ANALYTICS-003-02 | Two events from one replayed operation are not treated as a repeat client visit or booking. |

#### FR-ANALYTICS-004 — Time to first booking

**Approval / priority:** CONDITIONAL; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** Authorised pilot analyst measuring time to first booking. **Affected / secondary participants:** Aggregate-report process.  
**Authority / relationship:** Approved start/end events, timezone interpretation and cohort DEC-023.
**Requirement:** Only if the cited scope/policy is approved, the system shall measure the agreed interval to a participant's first eligible booking.  
**Preconditions:** DEC-023 start/end/exclusion policy approved. **Trigger:** time-to-first report requested.
**Source / dependencies:** BR-13, BR-14; [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-004-01 | The fixture report derives elapsed time from the agreed eligible start to first qualifying booking and identifies the applicable cohort. |
| AC-FR-ANALYTICS-004-02 | A participant with no qualifying booking is represented as not yet booked, not as zero elapsed time. |

#### FR-ANALYTICS-005 — Dispute frequency

**Approval / priority:** CONDITIONAL; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** Authorised pilot analyst measuring disputes. **Affected / secondary participants:** Aggregate-report process.  
**Authority / relationship:** Approved dispute counting/window and repeat-event semantics.
**Requirement:** Only if the cited scope/policy is approved, the system shall report eligible dispute frequency under agreed booking/cohort definitions.  
**Preconditions:** DEC-023 dispute denominator/period approved. **Trigger:** dispute report requested.
**Source / dependencies:** BR-13, BR-14; [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-005-01 | The dispute result reconciles to eligible case/event records under the approved definition and period. |
| AC-FR-ANALYTICS-005-02 | A duplicate delivery of the same dispute event does not appear as another independent dispute. |

#### FR-ANALYTICS-006 — Aggregated reporting

**Approval / priority:** CONFIRMED; MUST — Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records.  
**Primary / initiating actor:** System producing an authorised aggregate report. **Affected / secondary participants:** Pilot analyst; permitted report audience.  
**Authority / relationship:** Privacy/minimisation applies whenever analytics is enabled; no automatic public access.
**Requirement:** Whenever pilot analytics is enabled, the system shall restrict its reports to the authorised minimised/aggregate information; this privacy constraint does not approve analytics inclusion or its priority elevation.
**Preconditions:** analytics included and privacy scope approved. **Trigger:** pilot report shared.
**Source / dependencies:** BR-13, BR-14; [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-ANALYTICS-003](04-business-rules.md#rule-analytics-003--aggregate-privacy).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-006-01 | The report includes only the approved aggregate categories and audience-permitted detail required for the metric. |
| AC-FR-ANALYTICS-006-02 | A public/ungranted viewer cannot obtain identifiable underlying booking, earnings or verification records through the report. |

#### FR-ANALYTICS-007 — Demo exclusion

**Approval / priority:** PROPOSED; COULD — Derived from BR-13 at the capability's stated scope.  
**Primary / initiating actor:** System excluding demonstration activity from adopted pilot reporting. **Affected / secondary participants:** Analyst; report audience.  
**Authority / relationship:** Proposed exclusion definition DEC-023; truth-over-hype constraint remains binding.
**Requirement:** Only if the cited proposal is adopted, the system shall exclude fictional/demo/test activity from genuine pilot metrics.  
**Preconditions:** approved event eligibility definitions. **Trigger:** metric calculated.
**Source / dependencies:** BR-13, BR-14; [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions). **Rules:** [RULE-ANALYTICS-002](04-business-rules.md#rule-analytics-002--demo-exclusion).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-ANALYTICS-007-01 | If the exclusion rule is adopted, adding marked fictional/demo/test events to a fixture leaves genuine pilot metric totals unchanged. |
| AC-FR-ANALYTICS-007-02 | A report using demonstration activity is labelled as demonstration and is not presented as observed real pilot adoption. |

## 14. Progressive Web Application and Offline Requirements

PWA is a proposed design priority, not an approved BR amendment/native-app commitment. Scope/acceptance/browser/OS/install/storage/background/push limitations require DEC-038–DEC-042. Local preparation never constitutes an authoritative transaction.

| Capability | Proposed offline behaviour | Authority/privacy condition |
|---|---|---|
| Application shell | Available | After prior successful loading; first-ever offline limits verified later |
| Static assets | Cached | Approved bounded/versioned public/static policy |
| Previously cached public profiles | Limited | Mark stale; expiry/visibility/privacy policy applies |
| Job description drafting | Available | Local text only; job scope also DEC-009 |
| Portfolio description drafting | Available | Owned draft, not publication |
| Booking request drafting | Available | No reservation/acceptance/confirmation |
| Upload preparation | Conditional | Quota/eviction/private-media/recovery policy |
| Booking confirmation | Online required | Authoritative current terms/permission/result |
| Booking acceptance | Online required | Current state/version and eligible party |
| Payment processing | Online required | Approved sandbox; no generic offline financial queue |
| Payment confirmation | Online required | Evidence/reconciliation, not cached success |
| Refund processing | Online required | Approved authority/model; external recording not reversal |
| Identity verification | Online required | No default identity/document cache |
| Administrative actions | Online required | Current grant/state/audit authority |

Private identity documents, secrets, private media and sensitive financial records are excluded from general caches by default; exceptions need explicit justification/privacy review. Account separation, cleanup, eviction/expiry, conflicts/retries and app-version compatibility remain observable constraints. Background sync/push are not universally available.

### FR-PWA — Proposed installable web application

| Shared family field | Value |
|---|---|
| Actors / workstreams | Guest or signed-in mobile/browser user; Frontend / Cloud / QA |
| Source purpose | BR-01; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy); ADR-013, ADR-014 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Supported physical/browser installation/update/network/storage observations; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; roadmap PWA architecture tasks remain NOT STARTED; current restrictions are not automatic target policy approval |

#### FR-PWA-001 — Installability

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** User choosing the proposed installation flow. **Affected / secondary participants:** Browser/OS installation service.  
**Authority / relationship:** DEC-038 inclusion and supported device matrix DEC-040; browser access retained.
**Requirement:** Only if the cited proposal is adopted, the system shall offer the approved installable web-app experience on supported devices.  
**Preconditions:** DEC-038/040 scope/platform eligibility approved. **Trigger:** user elects installation.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-001-01 | If PWA installation is included and supported, the user can complete the agreed installation flow and launch Rebook from the installed entry. |
| AC-FR-PWA-001-02 | On an unsupported browser, the user receives accurate capability guidance and can continue through the normal browser. |

#### FR-PWA-002 — Install metadata and icons

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** Browser evaluating the adopted application identity. **Affected / secondary participants:** User; application delivery component.  
**Authority / relationship:** Manifest/icons/display metadata subject to ADR-013 design; no implementation prescribed here.
**Requirement:** Only if the cited proposal is adopted, the system shall provide the agreed app identity/icons/display metadata needed for supported installation.  
**Preconditions:** PWA scope adopted. **Trigger:** browser evaluates installability.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-002-01 | If install metadata is adopted, supported installation surfaces display the agreed Rebook name/icon and launch entry; configured metadata passes the selected browser's validation. |
| AC-FR-PWA-002-02 | A missing/invalid icon or metadata entry is reported as an installation-readiness failure rather than an assertion that all clients can install. |

#### FR-PWA-003 — Standalone launch

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** User launching the installed application. **Affected / secondary participants:** Browser/OS; authentication and routing processes.  
**Authority / relationship:** Adopted installed-mode scope; session/private-access rules unchanged.
**Requirement:** Only if the cited proposal is adopted, the system shall open the adopted installed app into its permitted standalone/browser-compatible entry flow.  
**Preconditions:** successful installation and supported mode. **Trigger:** user launches installed app.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-003-01 | A supported installed launch opens the intended application entry and uses the same current account/session permissions as normal-browser access. |
| AC-FR-PWA-003-02 | An expired session or first-ever offline launch displays the appropriate sign-in/offline limitation rather than a blank screen or another account's private content. |

#### FR-PWA-004 — Application update detection

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System detecting an adopted application update. **Affected / secondary participants:** Current user; browser update service.  
**Authority / relationship:** Version compatibility/update policy DEC-049; no universal lifecycle assumption.
**Requirement:** Only if the cited proposal is adopted, the system shall notify the user when an adopted compatible update is available.  
**Preconditions:** approved update/version policy. **Trigger:** new application version available.
**Source / dependencies:** BR-01; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-004-01 | If update detection is adopted, the user is informed of an available compatible update without losing their active unsent draft. |
| AC-FR-PWA-004-02 | A download or activation failure does not display the application as successfully updated. |

#### FR-PWA-005 — User-controlled activation

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** User choosing update activation. **Affected / secondary participants:** Browser update process; draft-storage process.  
**Authority / relationship:** Approved activation/recovery policy DEC-038/041/049.
**Requirement:** Only if the cited proposal is adopted, the system shall allow approved update activation with preservation/recovery of pending drafts.  
**Preconditions:** supported update and agreed urgent-update exception policy. **Trigger:** user chooses update.
**Source / dependencies:** BR-01; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-005-01 | If user-controlled activation is adopted, applying the available update preserves or explicitly recovers eligible pending drafts and identifies the active version. |
| AC-FR-PWA-005-02 | Declining/postponing an update does not discard drafts or silently commit queued booking/payment actions. |

#### FR-PWA-006 — Offline fallback

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System presenting the adopted offline fallback. **Affected / secondary participants:** User.  
**Authority / relationship:** Content unavailable under current connectivity/cache state; no false server result.
**Requirement:** Only if the cited proposal is adopted, the system shall show the approved accessible fallback when requested content cannot be reached offline.  
**Preconditions:** PWA/offline scope adopted. **Trigger:** offline unavailable route requested.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-006-01 | When previously loaded eligible offline scope cannot retrieve the requested content, an accessible fallback identifies the limitation and the approved reconnect/retry action. |
| AC-FR-PWA-006-02 | The fallback does not display a booking acceptance, payment confirmation or verification success that has not been authoritatively recorded. |

#### FR-PWA-007 — Connectivity indication

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System showing connectivity and staleness. **Affected / secondary participants:** User.  
**Authority / relationship:** Browser online flag alone does not prove API reachability.
**Requirement:** Only if the cited proposal is adopted, the system shall distinguish offline/degraded/unknown-server state and stale content to the user.  
**Preconditions:** adopted connectivity behaviour. **Trigger:** network/request state changes.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-007-01 | On losing server reachability, the user can distinguish disconnected/degraded or unknown status and identify information whose freshness cannot be checked. |
| AC-FR-PWA-007-02 | A browser returning an online signal does not change a pending transaction to successful before the authoritative result is recovered. |

#### FR-PWA-008 — Cache lifecycle

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System maintaining adopted public/static caches. **Affected / secondary participants:** User; public-content owner.  
**Authority / relationship:** Eligible categories/version/expiry policy DEC-024/039/049.
**Requirement:** Only if the cited proposal is adopted, the system shall apply approved public/static cache version/expiry/invalidation eligibility.  
**Preconditions:** DEC-024/039/049 cache policy approved. **Trigger:** cache read/update/expiry occurs.
**Source / dependencies:** BR-01; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](04-business-rules.md#rule-offline-006--sensitive-cache-exclusions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-008-01 | If caching is adopted, a resource outside the agreed cache eligibility/expiry is not served as current; the user sees stale/fallback information as appropriate. |
| AC-FR-PWA-008-02 | Private identity documents or account secrets are not added to general application caches while refreshing public/static content. |

#### FR-PWA-009 — Compatibility and degradation

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System selecting supported client capabilities. **Affected / secondary participants:** User; browser/OS.  
**Authority / relationship:** Agreed device/capability matrix DEC-040; push/background sync optional.
**Requirement:** Only if the cited proposal is adopted, the system shall retain a documented normal-browser fallback when optional install/sync/push is unsupported.  
**Preconditions:** approved device/support matrix. **Trigger:** unsupported capability detected.
**Source / dependencies:** BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-009-01 | A device lacking optional installation/background sync/push can still use the adopted normal-browser/foreground recovery path. |
| AC-FR-PWA-009-02 | Unsupported background behaviour is not advertised as available or necessary for financial correctness. |

#### FR-PWA-010 — Storage and account cleanup

**Approval / priority:** PROPOSED; SHOULD — Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST.  
**Primary / initiating actor:** System applying adopted local storage and cleanup policy. **Affected / secondary participants:** Account holder; next user of the device.  
**Authority / relationship:** Account-scoped storage, quota/eviction and approved logout/switch handling.
**Requirement:** Only if the cited proposal is adopted, the system shall apply adopted quota/eviction/logout/account-switch cleanup for cached user data.  
**Preconditions:** DEC-024/039 storage policy and account context. **Trigger:** storage pressure/logout/account switch occurs.
**Source / dependencies:** BR-01; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support). **Rules:** [RULE-OFFLINE-003](04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](04-business-rules.md#rule-offline-006--sensitive-cache-exclusions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-PWA-010-01 | With user data cached under an adopted policy, logout or account switching removes or makes inaccessible the prior user's private cached material under that policy. |
| AC-FR-PWA-010-02 | When storage is exhausted/evicted, the user is told which local data is unavailable; the app does not claim the lost unsynchronised draft was safely saved. |

### FR-OFFLINE — Conditional drafts, synchronisation and online authority

| Shared family field | Value |
|---|---|
| Actors / workstreams | Authenticated draft owner; eligible browsing user; Frontend / Integration / Data / QA / privacy owner |
| Source purpose | BR-01, BR-05, BR-06, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery); ADR-014 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Device/account/version/disconnection fixtures and local-versus-server state comparison; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented; current restrictions are not automatic target policy approval |

#### FR-OFFLINE-001 — Owned text drafts

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** Authenticated author saving a permitted local draft. **Affected / secondary participants:** Local draft-storage process; later booking/job/profile recipients.  
**Authority / relationship:** DEC-038/039/041 drafting scope and storage policy approved; no binding action.
**Requirement:** Only if the cited scope/policy is approved, the system shall preserve recoverable job/portfolio/booking text drafts within approved local limits.  
**Preconditions:** offline drafting adopted, eligible account and scope. **Trigger:** owner edits text while disconnected.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-002](04-business-rules.md#rule-offline-002--drafts-are-not-transactions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-001-01 | With offline drafting enabled, losing connectivity while preparing a booking/job/portfolio description still permits a labelled owner-scoped text draft to be recovered under the approved storage policy. |
| AC-FR-OFFLINE-001-02 | Saving that offline booking draft creates no authoritative booking, acceptance, payment or public post. |

#### FR-OFFLINE-002 — Draft recovery

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** Draft owner reopening an eligible saved draft. **Affected / secondary participants:** Local storage/recovery process.  
**Authority / relationship:** Same account, policy-eligible unexpired draft; browser eviction limits disclosed.
**Requirement:** Only if the cited scope/policy is approved, the system shall restore the eligible owner's preserved draft after reopening or reconnection.  
**Preconditions:** same permitted account and recoverable retained storage. **Trigger:** owner reopens draft.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion). **Rules:** [RULE-OFFLINE-003](04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-002-01 | After reopening in the permitted account/context, the owner can retrieve the saved eligible text and its unsent/conflict status. |
| AC-FR-OFFLINE-002-02 | A missing/evicted draft is reported unavailable rather than reconstructed from another account's data or claimed to be durably saved. |

#### FR-OFFLINE-003 — Reconnection review

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** Draft owner choosing submission after reconnection. **Affected / secondary participants:** Authoritative booking/job/profile process; affected counterparty.  
**Authority / relationship:** Current session, service/agreement version and feature eligibility rechecked online.
**Requirement:** Only if the cited scope/policy is approved, the system shall revalidate pending drafts against authoritative current state before submission.  
**Preconditions:** approved retry/sync contract and valid session. **Trigger:** network reconnects and owner submits.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion). **Rules:** [RULE-OFFLINE-002](04-business-rules.md#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-004](04-business-rules.md#rule-offline-004--conflict-preservation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-003-01 | After reconnection, submission presents/revalidates current authoritative terms and permissions before committing the permitted server operation. |
| AC-FR-OFFLINE-003-02 | A service or agreement changed while offline requires review/correction; the stale draft is not silently accepted as the new authoritative terms. |

#### FR-OFFLINE-004 — Conflict handling

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** Draft owner resolving divergent versions. **Affected / secondary participants:** Local/server draft processes.  
**Authority / relationship:** Adopted version/conflict policy DEC-041; no destructive implicit selection.
**Requirement:** Only if the cited scope/policy is approved, the system shall preserve divergent local/server draft versions until the adopted resolution choice.  
**Preconditions:** DEC-041 conflict policy approved. **Trigger:** conflicting version detected.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality). **Rules:** [RULE-OFFLINE-004](04-business-rules.md#rule-offline-004--conflict-preservation).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-004-01 | When the local and server draft differ, both versions remain recoverable to the owner until an explicit resolution choice under policy. |
| AC-FR-OFFLINE-004-02 | Retry/reconnection alone does not silently overwrite the server version or create two authoritative bookings as a conflict-resolution strategy. |

#### FR-OFFLINE-005 — Explicit authoritative actions

**Approval / priority:** CONDITIONAL; SHOULD — Proposed scope priority; cited DEC governs inclusion.  
**Primary / initiating actor:** User attempting a binding action while disconnected. **Affected / secondary participants:** Authoritative transaction process; counterparty.  
**Authority / relationship:** Online authority required for booking acceptance/confirmation, money, identity and admin actions.
**Requirement:** Only if the cited scope/policy is approved, the system shall require online authoritative confirmation for binding booking/payment/refund/identity/admin actions.  
**Preconditions:** approved offline matrix active. **Trigger:** user attempts a binding action offline.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); [FR-BOOK-016](#fr-book-016--duplicate-requests), [FR-PAY-007](#fr-pay-007--duplicate-payment-events). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-002](04-business-rules.md#rule-offline-002--drafts-are-not-transactions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-005-01 | Without authoritative connectivity, these binding actions show online-required/pending status and do not display committed success. |
| AC-FR-OFFLINE-005-02 | Replaying a queued binding action after reconnection does not bypass current permission/state checks or create duplicate effects. |

#### FR-OFFLINE-006 — Stale public content

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** User reading an adopted cached public profile. **Affected / secondary participants:** Creator; public-content cache process.  
**Authority / relationship:** Approved public cache scope/expiry; no private-original cache entitlement.
**Requirement:** Only if the cited scope/policy is approved, the system shall label approved cached public profile information as limited/stale when current state cannot be verified.  
**Preconditions:** DEC-039 public-cache eligibility/retention active. **Trigger:** cached profile viewed offline.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-006-01 | A previously eligible cached public profile is marked limited/stale when freshness cannot be established. |
| AC-FR-OFFLINE-006-02 | Selecting a cached service still requires current online eligibility checks before booking and does not expose private or withdrawn original content. |

#### FR-OFFLINE-007 — Retry state

**Approval / priority:** CONDITIONAL; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** Draft owner retrying an adopted failed synchronisation. **Affected / secondary participants:** Synchronisation process; authoritative service.  
**Authority / relationship:** Permitted operation class, logical identity and adopted retry policy.
**Requirement:** Only if the cited scope/policy is approved, the system shall show failed/pending synchronisation and user-controlled permitted retry status.  
**Preconditions:** adopted foreground/background/manual fallback. **Trigger:** sync/request fails.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion). **Rules:** [RULE-OFFLINE-002](04-business-rules.md#rule-offline-002--drafts-are-not-transactions).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-007-01 | A failed sync remains visibly pending/failed with a permitted user retry; a known successful retry resolves that same logical operation. |
| AC-FR-OFFLINE-007-02 | If the prior outcome is unknown, recovery checks/reconciles it before a duplicate commitment is created. |

#### FR-OFFLINE-008 — Sensitive storage restriction

**Approval / priority:** CONFIRMED; MUST — Inherited BR-14 privacy constraint.  
**Primary / initiating actor:** System deciding what may enter general offline storage. **Affected / secondary participants:** Account holder; privacy reviewer for any exception.  
**Authority / relationship:** Mandatory BR-14 restriction applies if any local caching is used.
**Requirement:** The system shall exclude private identity documents/secrets/private media/sensitive financial records from general offline caches by default.  
**Preconditions:** any offline storage used. **Trigger:** content considered for local cache.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-OFFLINE-006](04-business-rules.md#rule-offline-006--sensitive-cache-exclusions).
**Current implementation:** NOT VERIFIED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-008-01 | Inspection of general offline caches after permitted tasks finds no identity document, authentication secret, private original or sensitive financial record stored by default. |
| AC-FR-OFFLINE-008-02 | A requested sensitive-cache exception remains blocked until its explicit purpose/access/retention justification and privacy review are approved. |

#### FR-OFFLINE-009 — Background support fallback

**Approval / priority:** PROPOSED; SHOULD — Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used.  
**Primary / initiating actor:** System using proposed optional background synchronisation. **Affected / secondary participants:** Draft owner; browser background service.  
**Authority / relationship:** Supported browser/OS and adopted eligible operation classes only.
**Requirement:** Only if the cited proposal is adopted, the system shall use supported background sync only for approved operation classes with foreground/manual recovery.  
**Preconditions:** DEC-039/041 capability adopted. **Trigger:** background scheduling unavailable/fails.
**Source / dependencies:** BR-01, BR-05, BR-06, BR-14; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts). **Rules:** [RULE-OFFLINE-001](04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-005](04-business-rules.md#rule-offline-005--local-cleanup-and-eviction).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-OFFLINE-009-01 | If background sync is adopted on a supported device, only the permitted draft/recovery operation is attempted and its attributable outcome is visible on return. |
| AC-FR-OFFLINE-009-02 | Where background execution is unsupported, the same permitted task can recover through the approved foreground/manual path without automatic financial processing. |

## 15. Media Management Requirements

Current limits are **5 MiB per asset, 50 MiB/100 assets per Vault**, raster public portfolios, original previews and buffered/base64 export (`api/domains/vault/vault.ts:6-9,165-179`; AUD-017). These are AS-IS, not approved target caps. Formats/quotas/video/audio, resumability and cost remain DEC-020/050/011.

Originals, previews and deliveries have different ownership/audiences/lifecycles. Preview/orientation/metadata outcomes do not select a processing library or storage architecture. Representative workload/device validation remains pending.

### FR-MEDIA — Media preparation, delivery and lifecycle

| Shared family field | Value |
|---|---|
| Actors / workstreams | Creator/media owner; permitted recipient/operator; Frontend / Integration / Data / Cloud / QA |
| Source purpose | BR-02, BR-14; optional domains do not become mandatory merely by association |
| Decision parameters / future ADRs | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery); ADR-004, ADR-018 remain future records (ADR-003 engine boundary only approved) |
| Verification method | Representative upload/byte/integrity/recovery and public/private-access fixtures; test, demonstration or inspection as appropriate to the criterion, in authorised isolated contexts |
| Current implementation evidence | `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017; current restrictions are not automatic target policy approval |

#### FR-MEDIA-001 — Format and limit validation

**Approval / priority:** CONDITIONAL; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** Media owner selecting content for upload. **Affected / secondary participants:** Media validation/storage process.  
**Authority / relationship:** Format/file/account policy DEC-020; existing 5 MiB setting is not target approval.
**Requirement:** Only if the cited scope/policy is approved, the system shall enforce the approved format/file-size/account-quota policy with actionable feedback.  
**Preconditions:** DEC-020 target policy agreed. **Trigger:** upload prepared/submitted.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits). **Rules:** [RULE-MEDIA-001](04-business-rules.md#rule-media-001--formats-and-quotas).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-001-01 | Once limits are approved, an allowed representative file within those limits is accepted with its declared/validated type and recorded size. |
| AC-FR-MEDIA-001-02 | An unsupported type or file above the approved limit is refused with the applicable reason; no complete asset or delivery is created. |

#### FR-MEDIA-002 — Original integrity

**Approval / priority:** CONFIRMED; MUST — Derived from BR-02 at the capability's stated scope.  
**Primary / initiating actor:** System retaining an original during media processing. **Affected / secondary participants:** Original owner; preview/delivery consumers.  
**Authority / relationship:** Private source bytes independent of derivative orientation/compression.
**Requirement:** The system shall retain verifiable original content independently from generated previews.  
**Preconditions:** owned eligible original. **Trigger:** original accepted/preview prepared.
**Source / dependencies:** BR-02, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits). **Rules:** [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity).
**Current implementation:** IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-002-01 | After orientation/compression/thumbnail processing, retrieving the permitted original returns the uploaded byte fixture unchanged. |
| AC-FR-MEDIA-002-02 | A failed media transformation does not replace the original or falsely expose a partial preview as the original. |

#### FR-MEDIA-003 — Data-light previews

**Approval / priority:** PROPOSED; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** System delivering an adopted public preview. **Affected / secondary participants:** Public viewer; creator.  
**Authority / relationship:** Responsive/compression/thumbnail policy subject to ADR-018; only permitted public content.
**Requirement:** Only if the cited proposal is adopted, the system shall deliver adopted responsive/compressed/thumbnail previews without exposing private originals.  
**Preconditions:** DEC-020/027 preview policy approved. **Trigger:** permitted public preview requested.
**Source / dependencies:** BR-02, BR-14; [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); [FR-HUB-004](#fr-hub-004--publication-permission), [FR-VAULT-002](#fr-vault-002--original-preservation). **Rules:** [RULE-HUB-002](04-business-rules.md#rule-hub-002--public-copy-boundary), [RULE-MEDIA-002](04-business-rules.md#rule-media-002--ownerpublic-permissions).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-003-01 | If preview delivery is adopted, a supported device receives the appropriate public preview and its measured transfer size/dimensions can be compared with the agreed media budget. |
| AC-FR-MEDIA-003-02 | A missing preview uses the approved unavailable/fallback presentation and never substitutes a private original URL. |

#### FR-MEDIA-004 — Upload progress

**Approval / priority:** PROPOSED; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** System reporting adopted upload progress. **Affected / secondary participants:** Uploading owner.  
**Authority / relationship:** Progress must be attributable to the intended transfer; completion requires recorded success.
**Requirement:** Only if the cited proposal is adopted, the system shall show attributable progress/status for adopted media upload workflows.  
**Preconditions:** DEC-050 progress contract adopted. **Trigger:** upload starts/progress changes.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery). **Rules:** [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-004-01 | If progress reporting is adopted, the owner can distinguish transferring, incomplete/failed and completed states for the selected upload. |
| AC-FR-MEDIA-004-02 | Loss of connection does not advance the progress indicator to a successful completed/delivered state. |

#### FR-MEDIA-005 — Upload cancellation

**Approval / priority:** PROPOSED; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** Uploading owner cancelling a permitted transfer. **Affected / secondary participants:** Upload/cleanup process.  
**Authority / relationship:** Approved cancellation and partial-upload policy DEC-050/024.
**Requirement:** Only if the cited proposal is adopted, the system shall cancel an eligible in-progress upload under the adopted cleanup policy.  
**Preconditions:** DEC-050 cancellation policy active. **Trigger:** owner cancels upload.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery). **Rules:** [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-005-01 | If cancellation is adopted, the owner sees that the intended transfer stopped and whether partial cleanup is complete or pending. |
| AC-FR-MEDIA-005-02 | Cancellation of an incomplete transfer does not delete a separately completed original with a different operation/reference. |

#### FR-MEDIA-006 — Interrupted upload recovery

**Approval / priority:** PROPOSED; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** System detecting an interrupted upload; owner choosing approved recovery. **Affected / secondary participants:** Storage/integrity process; delivery recipient if applicable.  
**Authority / relationship:** DEC-050 retry policy; interruption precedes committed completion.
**Requirement:** Only if the cited proposal is adopted, the system shall recover or retry an interrupted upload under the adopted integrity/identity policy.  
**Preconditions:** DEC-050 recovery policy agreed. **Trigger:** connection fails during transfer.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery). **Rules:** [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-006-01 | Interrupting a permitted upload before completion leaves an explicit incomplete outcome and no successfully delivered media claim. |
| AC-FR-MEDIA-006-02 | If retry is adopted, recovering that upload yields one complete asset with matching expected content and no duplicate completed asset from the same logical retry. |

#### FR-MEDIA-007 — Resumable transfer

**Approval / priority:** CONDITIONAL; COULD — Conditional optional resumability/video/audio scope under DEC-020/050/011.  
**Primary / initiating actor:** Owner resuming an adopted transfer. **Affected / secondary participants:** Upload/session processor.  
**Authority / relationship:** Resumability protocol, expiry, size/privacy support require DEC-050 technical approval.
**Requirement:** Only if the cited scope/policy is approved, the system shall resume an interrupted media transfer if the evaluated protocol/support is approved.  
**Preconditions:** DEC-050 resumability adopted and retained session eligible. **Trigger:** owner resumes transfer.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle). **Rules:** [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery), [RULE-MEDIA-004](04-business-rules.md#rule-media-004--incomplete-upload-lifecycle).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-007-01 | If resumability is adopted, an eligible interrupted transfer continues from the permitted retained progress and the completed content agrees with the original fixture. |
| AC-FR-MEDIA-007-02 | An expired or incompatible upload session cannot append to another user's file; the owner receives the approved restart/recovery option. |

#### FR-MEDIA-008 — Duplicate media operation

**Approval / priority:** PROPOSED; SHOULD — Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory.  
**Primary / initiating actor:** System processing repeated media completion/retry. **Affected / secondary participants:** Uploading owner.  
**Authority / relationship:** Logical upload identity and content integrity; identical bytes do not establish ownership.
**Requirement:** Only if the cited proposal is adopted, the system shall avoid a retry producing duplicate media/upload records or misattributed integrity evidence.  
**Preconditions:** approved operation/fingerprint contract. **Trigger:** same logical upload repeated.
**Source / dependencies:** BR-02, BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery). **Rules:** [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery), [RULE-VAULT-005](04-business-rules.md#rule-vault-005--fingerprint-meaning).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-008-01 | If duplicate protection is adopted, repeating the same logical upload completion resolves to one completed asset/record. |
| AC-FR-MEDIA-008-02 | A conflicting retry with different content does not silently overwrite the prior completed original or claim common legal ownership based on a fingerprint. |

#### FR-MEDIA-009 — Deletion propagation

**Approval / priority:** CONDITIONAL; MUST — Mandatory approved privacy/consent withdrawal outcome for enabled media under BR-14; DEC-024/050 specifies copy/cache/retained-evidence treatment.  
**Primary / initiating actor:** System applying approved media deletion/withdrawal propagation. **Affected / secondary participants:** Owner; permitted public/delivery audience; privacy operator.  
**Authority / relationship:** DEC-024/050 retention/removal policy; historical evidence exceptions explicit.
**Requirement:** Only if the cited scope/policy is approved, the system shall apply approved removal to eligible public copies/caches and abandoned uploads.  
**Preconditions:** DEC-024/050 scope and retention policy agreed. **Trigger:** deletion/unpublish/expiry trigger occurs.
**Source / dependencies:** BR-02, BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation). **Rules:** [RULE-MEDIA-004](04-business-rules.md#rule-media-004--incomplete-upload-lifecycle), [RULE-MEDIA-005](04-business-rules.md#rule-media-005--derivative-deletion-propagation).
**Current implementation:** PARTIALLY IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-009-01 | Eligible removal makes the corresponding public derivatives unavailable under the agreed policy and identifies any retained private/evidential copy and reason. |
| AC-FR-MEDIA-009-02 | A cache/storage removal failure remains visible as incomplete propagation; the application does not claim every copy was erased. |

#### FR-MEDIA-010 — Video/audio eligibility

**Approval / priority:** CONDITIONAL; COULD — Conditional optional resumability/video/audio scope under DEC-020/050/011.  
**Primary / initiating actor:** Owner uploading a conditionally supported video/audio sample. **Affected / secondary participants:** Storage/delivery service; permitted viewer/recipient.  
**Authority / relationship:** DEC-020/011 format/use/cost approval; category alone gives no hosting entitlement.
**Requirement:** Only if the cited scope/policy is approved, the system shall accept video/audio for the specific adopted private/public use only if approved and affordable.  
**Preconditions:** DEC-020/011 format/delivery/budget approval. **Trigger:** non-raster asset selected.
**Source / dependencies:** BR-02, BR-14; [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits). **Rules:** [RULE-MEDIA-006](04-business-rules.md#rule-media-006--videoaudio-scope).
**Current implementation:** NOT IMPLEMENTED.

| Acceptance ID | Observable criterion |
|---|---|
| AC-FR-MEDIA-010-01 | If a specific video/audio use is approved, its representative file within agreed limits can be uploaded and viewed/delivered only to the permitted audience. |
| AC-FR-MEDIA-010-02 | Unapproved audio/video use is rejected with clear supported-format guidance; the application does not promise streaming or storage outside the approved budget. |

## 16. Non-Functional Requirements

Quality obligations are individually identifiable below. **No new numerical performance, availability, recovery, quota or coverage target is approved.** TBC targets identify owner/decision and measurement conditions; results cannot be marked passing until the parameter is confirmed. A zero-unauthorised-access or no-duplicate-effect condition is a correctness invariant, not a fabricated performance benchmark. WCAG 2.2 AA and 390px remain supplied project/design objectives, not measured compliance.

Expected workload is a one-area pilot with tens of participants. Exact verification load and future growth triggers are separate assumptions to confirm; no enterprise concurrency is invented. Current implementation evidence for these quality claims is D-01 Sections 19–23/29; code/control presence is not measured performance or recovery.

### NFR-PERF-001 — Initial usable load

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | define and meet the agreed initial usable-load objective |
| Metric | time to usable core screen plus transferred bytes |
| Target / target status | TBC — DEC-040/038 |
| Measurement conditions | Milliseconds and bytes; Empty cache; representative public profile and portfolio fixture, network profile/workload TBC |
| Verification / responsible workstream | Physical-device/browser measurement / Frontend / QA / Cloud |
| Threshold / acceptance authority | Frontend/QA propose; product owner/PM confirm pilot objective under DEC-040; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-001-01 | Record navigation-to-usable-profile time and total transferred bytes for a cold first visit. Evidence identifies the physical budget Android model, OS/browser, agreed mobile network profile, content fixture and environment/build; compare with the threshold once approved. | Physical-device timing and network-transfer capture |

### NFR-PERF-002 — Repeat-load efficiency

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | meet the agreed repeat-visit latency/data budget |
| Metric | repeat usable-load time and bytes |
| Target / target status | TBC — DEC-040 |
| Measurement conditions | Milliseconds and bytes; Same device/network/fixture as initial-load case; eligible warm cache |
| Verification / responsible workstream | Device measurement/analysis / Frontend / QA |
| Threshold / acceptance authority | Frontend/QA; product objective confirmation DEC-040; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-002-01 | Repeat the same approved profile journey after a successful first visit. Report usable-content time and newly transferred bytes separately from the cold run, including cache state and content version; use the approved repeat-visit budget for the verdict. | Paired cold/warm physical-device measurements |

### NFR-PERF-003 — API responsiveness

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | meet reviewed core-operation response objectives without false success on timeout |
| Metric | response latency distribution and error/unknown-outcome rate |
| Target / target status | TBC — technical leads/DEC-033/040 |
| Measurement conditions | Milliseconds per operation; failed/unknown count and proportion; Isolated production-like test environment; pilot cohort/load mix and repetitions TBC under DEC-033/040 |
| Verification / responsible workstream | API performance analysis / Integration / Data / QA |
| Threshold / acceptance authority | Integration/QA/Data propose latency/workload; product/PM confirm acceptance budget; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-05; [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-003-01 | For the agreed search, booking-read and booking-write workload, report response-time distribution and failed/unknown operation counts; separate server processing/provider wait where measurable. A timed-out booking write must not be reported to the user as confirmed. | Isolated API workload timing and outcome reconciliation |

### NFR-PERF-004 — Frontend bundle budget

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | meet a reviewed JavaScript/asset transfer budget |
| Metric | compressed/uncompressed initial and deferred payload sizes |
| Target / target status | TBC — Frontend/QA |
| Measurement conditions | Compressed/uncompressed bytes per entry and deferred route; Production build inspected in authorised isolated environment; route/cache profiles agreed with Frontend |
| Verification / responsible workstream | Build inspection plus device measurement / Frontend / QA |
| Threshold / acceptance authority | Frontend/QA propose bundle budget; PM coordinates acceptance; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-004-01 | For the agreed production entry routes, record initial and deferred JavaScript/static transfer sizes, compression and build identifier. Identify which initial resources exceed the subsequently approved budget instead of treating a successful build as performance acceptance. | Build-artifact inventory and browser transfer inspection |

### NFR-PERF-005 — Image and bandwidth delivery

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | meet reviewed image/mobile-data consumption objectives |
| Metric | preview bytes, image dimensions and completed-task data use |
| Target / target status | TBC — DEC-020/040 |
| Measurement conditions | Bytes per preview and task; pixel dimensions; Approved media samples/formats/counts and slow mobile profile TBC DEC-020/040 |
| Verification / responsible workstream | Device/media analysis / Frontend / Cloud / QA |
| Threshold / acceptance authority | Frontend/Cloud/QA propose; product confirms media scope and data objective; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01, BR-02; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-005-01 | Use representative approved portfolio/delivery fixtures to record preview bytes, rendered dimensions and total bytes for the agreed mobile task. Check that private originals are not downloaded as a public-preview fallback and compare measured use with approved media/data budgets. | Physical-device network capture and asset-response inspection |

### NFR-PERF-006 — Low-memory operation

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / PROPOSED |
| Required outcome | complete agreed journeys without unreported data loss under the reviewed device-memory profile |
| Metric | journey completion, crashes/reloads and recovered drafts |
| Target / target status | TBC — supported physical-device matrix |
| Measurement conditions | Task completions; crashes/reloads/data-loss cases; Physical device/memory profile and realistic asset workload TBC DEC-020/040; independent of USB/dev host |
| Verification / responsible workstream | Physical-device acceptance / Frontend / QA |
| Threshold / acceptance authority | Frontend/QA with product/PM acceptance; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-006-01 | Run the agreed browse/upload/export journey on the selected low-memory Android device and record crashes, reloads, task completion and recovered unsent work. Any lost local work is reported as lost/incomplete rather than silently successful. | Physical low-memory journey and recovery observation |

### NFR-PERF-007 — Offline startup and reconnection

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PERF / CONDITIONAL |
| Required outcome | meet reviewed startup/recovery objectives where offline scope is adopted |
| Metric | offline-start/reconnect recovery time and failed-sync outcomes |
| Target / target status | TBC — DEC-038–DEC-041 |
| Measurement conditions | Milliseconds to offline fallback/usable shell and reconnection recovery; failed-sync count; Approved device/network/storage state; first-ever offline and evicted-cache cases reported separately DEC-038–DEC-041 |
| Verification / responsible workstream | Device/network interruption measurement / Frontend / Integration / QA |
| Threshold / acceptance authority | Frontend/QA/Integration propose; product confirms offline objective; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PERF-007-01 | If offline scope is adopted, measure installed/browser startup after prior successful loading and recovery after a controlled disconnection. Evidence distinguishes a recovered draft, stale content and authoritative transaction outcome; timing thresholds remain awaiting approval. | Physical-device offline/reconnect timing and state comparison |

### NFR-SCALE-001 — Pilot-scale workload

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SCALE / PROPOSED |
| Required outcome | support the agreed initial pilot workload and record a growth-review trigger |
| Metric | cohort/active workload, data volumes, contention and failure rate |
| Target / target status | Context: tens initially; exact verification workload TBC |
| Measurement conditions | Participants/operations; data bytes; concurrent actions; failures; Isolated representative pilot dataset; exact activity/concurrency profile TBC DEC-026/033/034 |
| Verification / responsible workstream | Load/data-volume analysis / Data / Integration / Cloud / QA |
| Threshold / acceptance authority | PM/product confirm cohort; Data/Integration/Cloud/QA propose verification workload; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-05; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SCALE-001-01 | Exercise the agreed single-township pilot dataset and concurrent task mix, recording completion/error rates, data volumes and conflicting operations. Keep the expected tens-of-participants cohort separate from the proposed test concurrency and any future growth estimate. | Controlled pilot-workload analysis |

### NFR-SCALE-002 — Growth assumptions

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SCALE / PROPOSED |
| Required outcome | document when growth invalidates approved pilot capacity assumptions |
| Metric | recorded workload/capacity assumptions and review trigger |
| Target / target status | TBC — owner/trigger DEC-025/034 |
| Measurement conditions | Recorded assumptions and measurable growth-trigger value/unit; Actual growth review trigger and workload forecast TBC DEC-025/034 |
| Verification / responsible workstream | Design/operations review / Cloud / Data / PM |
| Threshold / acceptance authority | PM and operational owner with technical leads; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SCALE-002-01 | A reviewed capacity record identifies the current cohort/media/activity assumptions, observable growth trigger, reviewing owner and required action. Presenting a larger synthetic workload does not silently replace the approved pilot assumption. | Capacity-assumption and handover review |

### NFR-AVAIL-001 — Working-hours availability

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | AVAIL / PROPOSED |
| Required outcome | define and meet the pilot working-hours availability objective |
| Metric | availability during agreed support window; outage intervals |
| Target / target status | TBC — DEC-025/031 |
| Measurement conditions | Available minutes / scheduled minutes; outage duration in minutes; Approved environment, monitoring source and pilot hours TBC DEC-025/031 |
| Verification / responsible workstream | Operational monitoring/review / Cloud / operations / QA |
| Threshold / acceptance authority | Operational owner/Cloud propose; PM/product confirm working-hours objective; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-AVAIL-001-01 | An availability report names the approved pilot support window, observation period, probe definition and counted outage intervals. Calculate availability only over that window and compare with the approved objective; no 24-hour or measured uptime claim precedes evidence. | Monitoring-record analysis and outage reconciliation |

### NFR-RELIABILITY-001 — Recoverable failures

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RELIABILITY / CONFIRMED |
| Required outcome | return a truthful recoverable outcome for failed/unknown external operations |
| Metric | observed status/provenance and retry/recovery path for fault cases |
| Target / target status | No false successful authoritative outcome; latency/retry budget TBC |
| Measurement conditions | False-success cases and retained authoritative outcomes; Isolated provider-outage/timeout fixtures for enabled critical integrations |
| Verification / responsible workstream | Fault/integration testing / Integration / QA |
| Threshold / acceptance authority | Integration/QA; product reviews customer-facing recovery; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-05 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-05, BR-06; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Business-rule dependency | [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RELIABILITY-001-01 | For a simulated unavailable dependency, observe the affected operation's failed/unknown status and approved retry/support action; compare the resulting booking/payment record with its pre-call value. No fabricated success is permitted when the dependency result is unknown. | Fault-injection fixture tests or authorised demonstration |

### NFR-RELIABILITY-002 — Bounded retry

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RELIABILITY / PROPOSED |
| Required outcome | use approved bounded/idempotent retry rules for requests/jobs/messages |
| Metric | attempt identity/count, duplicate effect and exhausted-path visibility |
| Target / target status | Limits TBC — DEC-036/041/047 |
| Measurement conditions | Attempt count; logical-effect count; time between attempts; Isolated retry/replay fixture; limits/backoff/restart policy TBC DEC-036/041/047 |
| Verification / responsible workstream | Fault/replay testing / Integration / Data / Cloud / QA |
| Threshold / acceptance authority | Integration/QA/Frontend; Cloud for workers; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-05, BR-06; [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | [RULE-NOTIFY-004](04-business-rules.md#rule-notify-004--retries-and-duplicates) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RELIABILITY-002-01 | If bounded retry is adopted, repeat a failed logical request/event across reconnection or process restart; evidence lists attempts under one identity, stops at the approved limit and shows the exhausted recovery state without a repeated business effect. | Replay/restart and failure-state verification |

### NFR-RELIABILITY-003 — Background work accountability

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RELIABILITY / PROPOSED |
| Required outcome | make adopted background jobs observable and recoverable |
| Metric | job status, failed attempts, restart recovery and operator visibility |
| Target / target status | TBC — ADR-008 evaluation/DEC-025/047 |
| Measurement conditions | Unresolved jobs; duplicate effects; recovery duration; Only adopted server/browser job classes; mechanisms and response thresholds TBC ADR-008/DEC-025/047 |
| Verification / responsible workstream | Integration/fault/operations review / Integration / Cloud / QA |
| Threshold / acceptance authority | Integration/Cloud/QA; Frontend for browser tasks; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RELIABILITY-003-01 | For any adopted background mechanism, interrupt an in-flight fixture task, restart its authorised processor and inspect its recovered pending/completed/failed outcome. The operator can identify unresolved work; browser background support is reported per supported device. | Job restart and operator-view inspection |

### NFR-SEC-001 — Private authentication boundary

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / CONFIRMED |
| Required outcome | deny protected access without valid authentication/authority |
| Metric | negative role/ownership/session cases and disclosed fields |
| Target / target status | Zero unauthorised permitted cases in agreed negative matrix |
| Measurement conditions | Unauthorised successful cases and private fields disclosed; Isolated synthetic role/session fixtures, not active probing of deployed services |
| Verification / responsible workstream | Permission/session tests plus inspection / Integration / Frontend / QA |
| Threshold / acceptance authority | Integration/QA review the access matrix; authority DEC-037; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership), [RULE-ROLE-004](04-business-rules.md#rule-role-004--multiple-roles-preserve-scope) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-001-01 | The agreed protected-action matrix includes unauthenticated, expired-session and unrelated-resource cases. Each denied case returns no protected content and performs no protected mutation; a permitted control case still succeeds. | Defensive permission tests and source review |

### NFR-SEC-002 — Business and grant least privilege

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / CONFIRMED |
| Required outcome | preserve resource/business/reviewer scope for every granted capability |
| Metric | cross-business and grant-revocation negative cases |
| Target / target status | Zero unauthorised allowed cases; exact grants TBC |
| Measurement conditions | Cross-scope allowed cases and post-revocation allowed cases; Synthetic two-business/two-case fixtures; exact target grants DEC-013/027/037 |
| Verification / responsible workstream | Authorisation tests/inspection / Integration / QA |
| Threshold / acceptance authority | Integration/QA with product/operations grant confirmation; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership), [RULE-ROLE-004](04-business-rules.md#rule-role-004--multiple-roles-preserve-scope) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-002-01 | A manager assigned only to business A cannot act for business B, and a reviewer assigned only to case A cannot read case B. Removing the applicable grant makes later protected actions fail without removing unrelated valid roles. | Membership/grant permission matrix verification |

### NFR-SEC-003 — Credential/session protection

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / PROPOSED |
| Required outcome | meet the reviewed credential/session storage/transport/revocation requirements |
| Metric | secret/token exposure, expiry/revocation and security-control evidence |
| Target / target status | TBC — DEC-037; existing salted scrypt/hashed tokens are AS-IS |
| Measurement conditions | Secret disclosures; invalid-session acceptance cases; Approved auth/recovery methods and environments; detailed controls TBC DEC-037 |
| Verification / responsible workstream | Defensive configuration/code and negative tests / Integration / Cloud / QA |
| Threshold / acceptance authority | Integration/security reviewer and QA; Cloud for transport/secrets; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Mandatory secret/session protection within enabled authentication under BR-14; detailed proposed controls and expiry/transport/recovery parameters require review |
| Source / dependencies | BR-14; [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-AUTH-003](04-business-rules.md#rule-auth-003--session-validity) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-003-01 | Review the adopted credential/session controls with synthetic credentials: stored/returned/logged data must not expose reusable plaintext secrets, and the approved expiry/revocation/transport cases must behave as specified. Existing scrypt/token hashing remains implementation evidence, not a chosen replacement design. | Defensive configuration/code review and isolated session tests |

### NFR-SEC-004 — Administrative MFA

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / PROPOSED |
| Required outcome | require the adopted second-factor assurance for privileged access if approved |
| Metric | privileged login bypass/recovery outcomes |
| Target / target status | TBC — MFA method/scope/recovery DEC-037/013 |
| Measurement conditions | Privileged sessions established without required proof; Synthetic privileged accounts; method/scope/recovery TBC DEC-013/037 |
| Verification / responsible workstream | Auth/recovery acceptance / Integration / Cloud / QA |
| Threshold / acceptance authority | Product/operations and Integration/QA confirm privileged assurance; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-004-01 | If administrator MFA is adopted, a privileged login lacking the required second proof is refused; successful proof admits only the granted privileges. The approved recovery process is separately reviewed for equivalent authority and recorded evidence. | Privileged authentication/recovery demonstration |

### NFR-SEC-005 — Secrets and sensitive logging

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / CONFIRMED |
| Required outcome | keep secrets/private documents/financial credentials out of source and diagnostic output |
| Metric | targeted source/config/log inspection and failed-path disclosures |
| Target / target status | No prohibited secret/document values in agreed evidence set |
| Measurement conditions | Prohibited marker occurrences; Development/CI/staging/deployment evidence samples, not real credentials/documents |
| Verification / responsible workstream | Inspection/redaction tests / Cloud / Integration / QA |
| Threshold / acceptance authority | Integration/Cloud/QA and privacy owner; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | [RULE-PRIV-008](04-business-rules.md#rule-priv-008--safe-logging) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-005-01 | Using synthetic marker values, inspect relevant source/configuration and diagnostic outputs from normal/error paths. Authentication secrets, private documents and financial credentials do not appear in logs, exports or client errors; permitted redacted correlation data remains useful. | Redaction and disclosure inspection |

### NFR-SEC-006 — Input and file validation

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / PROPOSED |
| Required outcome | reject unapproved malformed input and unauthorised file access without partial false success |
| Metric | invalid field/type/size/path/role cases and resulting state |
| Target / target status | All agreed invalid cases rejected with state/integrity preserved |
| Measurement conditions | Invalid cases accepted; partial mutation/content disclosure cases; Agreed form/API/upload/read case matrix and target limits DEC-020/037 |
| Verification / responsible workstream | Negative tests/inspection / Integration / Frontend / QA |
| Threshold / acceptance authority | Integration/Frontend/QA; Data integrity review; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Mandatory input/resource protection within enabled operations under BR-14 and integrity principles; exact proposed validation limits/case matrix await review |
| Source / dependencies | BR-14; [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-MEDIA-002](04-business-rules.md#rule-media-002--ownerpublic-permissions) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-006-01 | Under the adopted validation rules, submit an invalid required field/type or unpermitted file to an isolated fixture operation. The response identifies the invalid input and the original authorised record/content remains unchanged; no partial success is displayed. | Negative validation and resource-access checks |

### NFR-SEC-007 — Administrative auditability

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | SEC / PROPOSED |
| Required outcome | retain attributable privileged decisions without unnecessary sensitive content |
| Metric | actor/purpose/time/outcome completeness and access controls |
| Target / target status | TBC fields/retention — DEC-013/024/037 |
| Measurement conditions | Required audit fields present; forbidden disclosures; Approved privileged case samples; fields/retention TBC DEC-013/024/037 |
| Verification / responsible workstream | Audit inspection/permission tests / Integration / Data / QA |
| Threshold / acceptance authority | Operations/privacy owner and Integration/QA; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Inherited BR-10 objective; detailed engineering criterion proposed |
| Source / dependencies | BR-10, BR-14; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-ADMIN-002](04-business-rules.md#rule-admin-002--administrative-audit-evidence) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-SEC-007-01 | If privileged auditing is adopted, trace a sampled verification/moderation/dispute/refund decision from actor and target through purpose/time/outcome. Unauthorised audit access is denied and the audit entry contains no copy of the private evidence. | Audit provenance and access review |

### NFR-PRIV-001 — Purpose/minimisation

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONFIRMED |
| Required outcome | limit personal data to documented necessary purposes and controlled recipients |
| Metric | category-purpose-owner/access inventory completeness |
| Target / target status | Each collected category has reviewed purpose/minimum/access; approval pending |
| Measurement conditions | Categories/fields with approved purpose and access mapping; All enabled account/evidence/media/work/financial/offline/provider flows |
| Verification / responsible workstream | Inventory/privacy review / Data / privacy owner / Integration |
| Threshold / acceptance authority | Privacy owner/product confirm purpose; System Design/Data/Integration/QA review DEC-024/030; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Business-rule dependency | [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-001-01 | For each collected personal-information category, reviewers can identify its necessary purpose, responsible steward, minimum fields and permitted audience. A field without a documented approved purpose is excluded or held for a recorded privacy decision before collection. | Personal-data inventory and field-flow review |

### NFR-PRIV-002 — User information rights

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONFIRMED |
| Required outcome | provide authorised access/correction/export/closure request outcomes under agreed policy |
| Metric | request traceability, audience and outcome completeness |
| Target / target status | Response periods/retention exceptions TBC — DEC-024 |
| Measurement conditions | Requests with traceable outcomes; third-party disclosures; Synthetic subject/representative records and permitted history/retention exceptions DEC-024 |
| Verification / responsible workstream | Process/permission/export tests / Data / Integration / privacy owner / QA |
| Threshold / acceptance authority | Privacy owner/operations with Integration/QA; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Business-rule dependency | [RULE-PRIV-002](04-business-rules.md#rule-priv-002--user-accesscorrectionexport) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-002-01 | A proved subject's fixture access/correction/export/closure request has an attributable outcome and allowed disclosure. An unproved third-party request discloses none of that subject's private data; response periods remain a separately approved parameter. | Subject-rights workflow and export review |

### NFR-PRIV-003 — Retention/deletion

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONDITIONAL |
| Required outcome | apply approved category-specific retention/deletion and exception handling |
| Metric | eligible records/copies deleted/retained with reason; failed cleanup visibility |
| Target / target status | TBC periods/triggers — DEC-024/031; no statutory durations invented |
| Measurement conditions | Eligible copies removed/retained; unresolved cleanup count; Pending evidence/originals/history/consent/reviews/cache/backup sample; periods/triggers TBC DEC-024/031 |
| Verification / responsible workstream | Lifecycle/fault inspection/testing / Data / Cloud / privacy owner / QA |
| Threshold / acceptance authority | Privacy owner approves periods; Data/Cloud/Frontend/Integration/QA verify; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion conditional |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) |
| Business-rule dependency | [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-003-01 | Once category policies are approved, compare eligible deletion/retention fixtures across primary records, derivatives, local copies and backup lifecycle. Each retained copy has its approved exception; failed cleanup is identifiable rather than reported as completed erasure. | Lifecycle and cleanup-failure evidence review |

### NFR-PRIV-004 — Notices/permission evidence

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONFIRMED |
| Required outcome | present accurate notices and retain applicable permission/consent evidence |
| Metric | notice/version/purpose/withdrawal traceability |
| Target / target status | Content/review TBC — DEC-024/030 |
| Measurement conditions | Notice/permission/withdrawal records linked to the specified purpose; Production notices require review; demo terms not accepted as production approval DEC-024/030 |
| Verification / responsible workstream | Content/process review and tests / Product / privacy owner / Frontend / QA |
| Threshold / acceptance authority | Privacy owner/product with Frontend/Integration/QA; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Business-rule dependency | [RULE-PRIV-005](04-business-rules.md#rule-priv-005--permission-and-consent-evidence) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-004-01 | At a permitted collection/publication action, the user sees the reviewed notice/purpose and the recorded permission identifies the subject, version and use. Withdrawal follows the approved lifecycle and does not leave new public use falsely consented. | Notice-content and consent-flow review |

### NFR-PRIV-005 — Processors and hosting locations

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONDITIONAL |
| Required outcome | restrict third-party processing to reviewed purpose/data/location arrangements |
| Metric | approved recipient/location inventory and blocked unapproved flows |
| Target / target status | TBC — DEC-003/011/029/030/032 |
| Measurement conditions | Unapproved fields/recipients; arrangement records; Auth/AI/messaging/identity/payment/storage/monitoring flows DEC-003/011/029/030/032 |
| Verification / responsible workstream | Privacy/interface/configuration review / Cloud / Integration / privacy owner |
| Threshold / acceptance authority | Privacy owner and relevant leads; founders approve spend only; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion conditional |
| Source / dependencies | BR-14; [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-032](02-requirements-clarification.md#dec-032--deployment-and-environment-verification) |
| Business-rule dependency | [RULE-PRIV-006](04-business-rules.md#rule-priv-006--processors-and-location) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-005-01 | For each enabled external processor, compare sent fixture fields and destination/location against the approved purpose/recipient arrangement. A prohibited private-evidence field is not sent; unknown hosting/cross-border arrangements remain pending before real-data use. | Processor boundary and privacy review |

### NFR-PRIV-006 — Offline/shared-device privacy

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | PRIV / CONFIRMED |
| Required outcome | prevent cross-account or sensitive general-cache exposure where local storage is used |
| Metric | account-switch/logout/eviction/cache eligibility negative cases |
| Target / target status | No unauthorised cross-account/prohibited-default-cache exposures; retention TBC |
| Measurement conditions | Cross-account private reads; forbidden default cached items; Adopted browser/installed versions, storage eviction and logout/switch states DEC-024/039/041 |
| Verification / responsible workstream | Device/storage/privacy tests / Frontend / privacy owner / QA |
| Threshold / acceptance authority | Privacy owner reviews exceptions; Frontend/QA verify; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-14 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Business-rule dependency | [RULE-OFFLINE-003](04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-006](04-business-rules.md#rule-offline-006--sensitive-cache-exclusions) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-PRIV-006-01 | On a supported shared device, save eligible user A drafts/cache, log out and sign in as B. B cannot read A's private content; general caches contain none of the prohibited sensitive categories. Evidence includes any approved exception and its cleanup policy. | Device-storage/account-switch acceptance |

### NFR-ACCESS-001 — WCAG objective

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | ACCESS / CONFIRMED |
| Required outcome | meet the project's WCAG 2.2 AA accessibility objectives for approved pilot journeys |
| Metric | criterion-based contrast/keyboard/focus/screen-reader/form error assessment |
| Target / target status | WCAG 2.2 AA project objective; exceptions need review, no certification |
| Measurement conditions | Applicable WCAG criteria satisfied/failed/not evaluated; Agreed pages, browser/assistive-tech matrix and content states |
| Verification / responsible workstream | Manual accessibility review plus appropriate automated checks / Frontend / QA |
| Threshold / acceptance authority | Frontend/QA with product accessibility review; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-01 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-01; [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-ACCESS-001-01 | Review each agreed pilot task against the applicable WCAG 2.2 AA criteria, recording criterion-level evidence for contrast, keyboard path, focus, screen reader and form errors, including loading/offline/admin states. Unresolved failures are logged individually rather than hidden by an aggregate score. | Manual accessibility assessment plus appropriate automated checks |

### NFR-ACCESS-002 — Touch/readability/motion

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | ACCESS / PROPOSED |
| Required outcome | meet reviewed touch/readability/reduced-motion expectations without blocking tasks |
| Metric | task completion, visible focus, motion setting and target/readability checks |
| Target / target status | TBC detailed touch/text criteria; existing design tokens retained |
| Measurement conditions | Task completions; focus/touch/text/motion failures; 390px design context plus agreed real devices/text settings; detailed thresholds TBC |
| Verification / responsible workstream | Physical/manual accessibility acceptance / Frontend / QA |
| Threshold / acceptance authority | Frontend/QA propose touch/readability criteria; product reviews; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-ACCESS-002-01 | Using the adopted device/text/touch criteria, complete the task with visible focus, readable errors and reduced-motion preference enabled. Evidence identifies any unreachable or obscured control and whether enlarged text changes task completion. | Physical-device and manual accessibility observation |

### NFR-MAINT-001 — Proportional reusable design

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | MAINT / PROPOSED |
| Required outcome | preserve reusable tested behaviour and document module/contract boundaries for a part-time team |
| Metric | reviewed ownership/boundary/compatibility and regression evidence |
| Target / target status | TBC — lead standards DEC-034/047 |
| Measurement conditions | Reviewed boundary/ownership/compatibility records and regression evidence; Part-time team and retained prototype; exact conventions DEC-034/047 |
| Verification / responsible workstream | Code/design review and characterisation plan / System Design / all leads |
| Threshold / acceptance authority | Technical leads/PM with System Design/QA; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-MAINT-001-01 | A changed-module review identifies its responsibilities, owner, permitted dependencies and impacted contracts; preserved behaviour is covered by the agreed regression/characterisation evidence. A framework preference alone does not justify replacing useful code. | Maintainability and reuse review |

### NFR-RECOVERY-001 — Recovery objectives

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RECOVERY / PROPOSED |
| Required outcome | set explicit approved recovery-point/time objectives before choosing intervals |
| Metric | RPO/RTO and recovery evidence against objectives |
| Target / target status | TBC — DEC-031 |
| Measurement conditions | RPO data-loss interval and RTO duration in minutes/hours as agreed; Approved environment/data/media scope; values TBC DEC-031 |
| Verification / responsible workstream | Restore drill/operations review / Cloud / Data / QA |
| Threshold / acceptance authority | Operational owner/Cloud/Data propose; PM/product approve objectives; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RECOVERY-001-01 | The recovery record names a data-loss bound, service-restoration bound and their owners, then compares a later authorised restore drill against those bounds. Backup interval selection is justified only after these objectives are agreed. | Recovery-objective review and later drill comparison |

### NFR-RECOVERY-002 — Protected coordinated backups

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RECOVERY / PROPOSED |
| Required outcome | back up relational data and associated files consistently with controlled access/retention |
| Metric | backup consistency, access/protection, copy lifecycle and coverage |
| Target / target status | Intervals/retention/location TBC — DEC-024/031 |
| Measurement conditions | Covered records/files; missing associations; access/retention exceptions; Approved PostgreSQL/media backup scope/location/interval TBC DEC-024/031/044 |
| Verification / responsible workstream | Backup/restore/failure verification / Cloud / Data / QA |
| Threshold / acceptance authority | Cloud/Data and privacy/operational owners; QA evidence review; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Independent proposed MUST recovery objective from pilot recoverability needs; BR-14 constrains backup protection, not approval of a backup mechanism or interval |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) |
| Business-rule dependency | [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RECOVERY-002-01 | Inspect a coordinated database-and-media backup fixture for coverage, recoverable association, protected access and approved copy retention. Possession of a SQLite/database-only file is not accepted as proof of recoverable PostgreSQL plus media. | Coordinated backup-manifest/access review and restoration check |

### NFR-RECOVERY-003 — Tested restoration

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | RECOVERY / PROPOSED |
| Required outcome | demonstrate restored PostgreSQL/media integrity before Gate 2 acceptance |
| Metric | completed restore, agreement/financial/asset consistency and recovery duration |
| Target / target status | Agreed objectives TBC; executed evidence required by Gate 2 |
| Measurement conditions | Restore duration; missing/mismatched records/files; recovered event range; No operational overwrite; protected representative restore set; objectives TBC DEC-031 |
| Verification / responsible workstream | Restore drill and integrity checks / Cloud / Data / QA |
| Threshold / acceptance authority | Cloud/Data execute when authorised; QA/operations accept; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-RECOVERY-003-01 | An authorised isolated restore reconstructs the selected PostgreSQL data and matching files; sampled agreement, financial-event and media references resolve consistently. Report measured loss/restoration time against approved objectives and retain drill evidence before Gate 2. | Isolated database-and-media restore drill |

### NFR-OBS-001 — Structured correlation

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | OBS / PROPOSED |
| Required outcome | produce reviewed redacted structured logs correlating requests/jobs/events |
| Metric | correlation coverage and prohibited-value exposure |
| Target / target status | TBC fields/access/retention; no secrets/private documents |
| Measurement conditions | Correlatable events; prohibited log disclosures; Normal/error request, worker and provider paths; fields/access/retention TBC DEC-024/047 |
| Verification / responsible workstream | Inspection/observability acceptance / Integration / Cloud / QA |
| Threshold / acceptance authority | Integration/Cloud/QA with privacy owner; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed structured-correlation mechanism under operational design; BR-14 requires safe diagnostic content but does not mandate structured logging/correlation tooling |
| Source / dependencies | BR-14; [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Business-rule dependency | [RULE-PRIV-008](04-business-rules.md#rule-priv-008--safe-logging) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-OBS-001-01 | If structured correlation is adopted, a sampled request/event can be followed across permitted logs using its non-secret correlation reference and recorded outcome; injected synthetic sensitive markers are redacted. | Correlated-event and redaction inspection |

### NFR-OBS-002 — Health/readiness/availability

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | OBS / PROPOSED |
| Required outcome | expose agreed health/readiness signals and monitored pilot service availability |
| Metric | signal accuracy under dependency failure and uptime reporting |
| Target / target status | TBC — DEC-025/032 |
| Measurement conditions | Signal accuracy and probe failure intervals; Approved environments/dependency set and support hours DEC-025/032 |
| Verification / responsible workstream | Failure/monitoring review / Cloud / Integration / QA |
| Threshold / acceptance authority | Cloud/Integration/QA; operational owner confirms response; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-032](02-requirements-clarification.md#dec-032--deployment-and-environment-verification) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-OBS-002-01 | If health/readiness monitoring is adopted, an unavailable required dependency produces the documented readiness/service signal and the operator can distinguish it from a healthy ready service; probes reveal no private record or credential. | Dependency-failure signal and monitoring review |

### NFR-OBS-003 — Operational failure visibility

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | OBS / PROPOSED |
| Required outcome | surface agreed notification/job/payment/storage/database/sync failures to owners |
| Metric | failed/unknown case detection, alerts and acknowledgement |
| Target / target status | TBC — DEC-025/031/036/041 |
| Measurement conditions | Detected failures; delivery/acknowledgement duration/count; Approved incident classes and monitored environments; alert thresholds/owners TBC DEC-025/031/036/041 |
| Verification / responsible workstream | Fault/incident exercise and monitoring review / Cloud / Integration / Data / QA |
| Threshold / acceptance authority | Cloud/Integration/Frontend and operational owner; QA reviews; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-OBS-003-01 | For adopted notification/job/payment/storage/database/sync monitoring, trigger one isolated representative failure and verify its attributable unresolved status reaches the designated owner through the agreed escalation path. | Failure-to-operator evidence exercise |

### NFR-COST-001 — Budget-controlled operations

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | COST / CONFIRMED |
| Required outcome | evaluate free-tier-compatible options and prevent unapproved expenditure commitments |
| Metric | cost/usage estimates, limits and approval evidence |
| Target / target status | Near-zero constraint; caps/pricing/provider decisions TBC |
| Measurement conditions | Cost/usage estimates and recorded spending approvals; No invented provider prices; caps/current quotations TBC DEC-010/011 |
| Verification / responsible workstream | Cost review, not provider pricing claims / Cloud / founders / Integration |
| Threshold / acceptance authority | Founders approve spend; Cloud/PM/Integration prepare estimates; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Supplied founder-spend/near-zero-budget constraint |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-COST-001-01 | A reviewed cost record includes hosting/database/media/backup/monitoring/data-transfer assumptions, free-tier limits and a fallback estimate. Any spending commitment beyond the approved cap has founder approval evidence before activation. | Budget and approval-evidence review |

### NFR-LOC-001 — Money representation

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | LOC / PROPOSED |
| Required outcome | use the adopted ZAR integer-cent display/calculation and rounding conventions |
| Metric | currency/precision/boundary-case arithmetic and formatted values |
| Target / target status | TBC rounding — DEC-002/051; current cents/ZAR AS-IS |
| Measurement conditions | Integer cents; displayed currency/precision and arithmetic differences; Service/payment/refund/earnings fixtures; rounding/collection policy still DEC-002/051 |
| Verification / responsible workstream | Arithmetic/format inspection and tests / Data / Integration / Frontend / QA |
| Threshold / acceptance authority | Product/financial-policy owner with Data/Integration/QA; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Proposed MUST precision objective within enabled monetary calculations; integer-cent context is retained while DEC-002/051 rounding/locale policy stays pending |
| Source / dependencies | BR-06; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Business-rule dependency | [RULE-LOC-001](04-business-rules.md#rule-loc-001--currency-and-precision), [RULE-COM-004](04-business-rules.md#rule-com-004--currency-precision) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-LOC-001-01 | For each adopted monetary example, integer-cent inputs and displayed ZAR values reconcile without mixing currency or silently changing rounding. Boundary and refund adjustments are assessed against the rule approved under DEC-002; the current Math.round behaviour is identified separately. | Arithmetic and currency-format review |

### NFR-LOC-002 — Timestamp meaning

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | LOC / PROPOSED |
| Required outcome | use consistent stored-event meaning and adopted Africa/Johannesburg user-facing time |
| Metric | same event interpreted across clients/date boundaries |
| Target / target status | TBC representation/format — DEC-051 |
| Measurement conditions | Instant difference; displayed local date/time; Day-boundary/locale/client-timezone fixtures; representation policy DEC-051 |
| Verification / responsible workstream | Date-boundary/format tests / Data / Integration / Frontend / QA |
| Threshold / acceptance authority | Data/Integration/Frontend/QA with product confirmation; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Independent proposed engineering priority |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Business-rule dependency | [RULE-LOC-002](04-business-rules.md#rule-loc-002--regional-time) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-LOC-002-01 | Represent the same recorded event on two client-timezone fixtures and verify the adopted Africa/Johannesburg user-facing date/time describes the same instant. Report storage precision/format separately from display policy. | Timestamp conversion and presentation checks |

### NFR-LOC-003 — Regional phone/area/language

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | LOC / CONDITIONAL |
| Required outcome | meet adopted phone/date/area/plain-language conventions without assuming extra pilot languages |
| Metric | normalisation/format/eligibility and readable errors |
| Target / target status | TBC — DEC-026/051; multilingual conditional |
| Measurement conditions | Normalised contact equality; format/eligibility failures; Accepted/invalid phone/area/date fixtures; geographic boundary DEC-026 and locale DEC-051 |
| Verification / responsible workstream | Validation/content/device review / Frontend / Integration / QA |
| Threshold / acceptance authority | Product/Frontend/Integration/Data/QA; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed regional formatting/area/language convention under DEC-026/051; mandatory BR-01 phone support does not elevate every localisation enhancement |
| Source / dependencies | BR-01; [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Business-rule dependency | [RULE-LOC-003](04-business-rules.md#rule-loc-003--phone-and-service-areas), [RULE-LOC-004](04-business-rules.md#rule-loc-004--language-scope) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-LOC-003-01 | With the regional policy adopted, equivalent approved South African phone representations resolve consistently and permitted area/date/plain-language formats are used. Ambiguous numbers/areas require correction; no additional language is implied. | Regional validation and content review |

### NFR-COMPAT-001 — Supported client capability matrix

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | COMPAT / PROPOSED |
| Required outcome | operate/degrade according to the agreed browser/OS/device and cached-client matrix |
| Metric | journey/capability results per supported client/version |
| Target / target status | TBC — DEC-038/040/049 |
| Measurement conditions | Journey results per client/version/capability; Physical Android/mobile-data tests separate from viewport simulation; scope DEC-038/040/049 |
| Verification / responsible workstream | Physical-device/browser/update acceptance / Frontend / QA / Cloud |
| Threshold / acceptance authority | Frontend/QA propose matrix; product/PM accept scope; unapproved targets in the target-status field remain TBC |
| Priority | SHOULD — Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| Source / dependencies | BR-01; [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-COMPAT-001-01 | For every agreed browser/OS/device and supported cached-client version, record the required journey result and unsupported optional capabilities. Normal-browser or foreground fallbacks remain usable where installation/push/background support is absent. | Physical-device/browser/version compatibility assessment |

### NFR-INTEGRITY-001 — Approved relational engine

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | INTEGRITY / CONFIRMED |
| Required outcome | support the target relational data requirements using PostgreSQL |
| Metric | documented target-engine boundary and later migration evidence |
| Target / target status | PostgreSQL engine APPROVED only; version/access/provider/migration pending |
| Measurement conditions | Target-engine consistency; actual implementation/migration evidence; Documentation inspection now; future isolated migration evidence not supplied |
| Verification / responsible workstream | Requirements/ADR inspection; later migration validation / Data / Integration / Cloud |
| Threshold / acceptance authority | Data/System Design/Integration/Cloud/QA; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Confirmed DEC-044 engine constraint |
| Source / dependencies | Independent engineering/interface/project constraint; not an additional BR; [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) |
| Business-rule dependency | No direct business-rule dependency; project quality/engineering/interface source and decisions govern |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-INTEGRITY-001-01 | Requirements and later ADR/data-design evidence identify PostgreSQL as the target engine under DEC-044. A deployment/migration is not marked implemented until separately authorised migration validation exists; current SQLite remains accurately documented. | Engine-boundary inspection and later migration validation |

### NFR-INTEGRITY-002 — Agreement and financial history

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | INTEGRITY / CONFIRMED |
| Required outcome | preserve accepted agreement and transaction evidence across changes/corrections |
| Metric | unchanged historic meaning and attributable versions/events |
| Target / target status | No silent historical rewrite; detailed content/rules TBC |
| Measurement conditions | Historical values changed without agreement; attributable corrections; Accepted agreement/financial fixtures, policy-version changes and restored data |
| Verification / responsible workstream | History/concurrency/restore testing / Data / Integration / QA |
| Threshold / acceptance authority | Data/Integration/QA; product confirms expanded agreement content DEC-028; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-05 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-05, BR-11; [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Business-rule dependency | [RULE-BOOK-003](04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-PAY-004](04-business-rules.md#rule-pay-004--idempotent-financial-events) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-INTEGRITY-002-01 | Regenerate an accepted booking/financial view after editing current service/rate data. Its retained historical meaning remains unchanged; a permitted correction identifies the original value and correction provenance rather than hiding it. | History-change and restore consistency checks |

### NFR-INTEGRITY-003 — Duplicate/concurrent transaction safety

| Field | Requirement / verification boundary |
|---|---|
| Quality attribute / approval | INTEGRITY / CONFIRMED |
| Required outcome | avoid duplicate or contradictory authoritative booking/financial effects |
| Metric | logical effects per request/event and conflict outcomes |
| Target / target status | One logical effect per accepted logical operation; contract identity TBC |
| Measurement conditions | Authoritative effects per logical operation; contradictory final states; Isolated lost-acknowledgement/replay/concurrency fixtures; future identity contract open |
| Verification / responsible workstream | Concurrency/fault/replay tests / Data / Integration / QA |
| Threshold / acceptance authority | Data/Integration/QA; Frontend observes outcomes; unapproved targets in the target-status field remain TBC |
| Priority | MUST — Inherited BR-05 objective; detailed engineering criterion confirmed |
| Source / dependencies | BR-05, BR-06; [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) |
| Business-rule dependency | [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions), [RULE-PAY-004](04-business-rules.md#rule-pay-004--idempotent-financial-events) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-NFR-INTEGRITY-003-01 | Deliver one logical booking/payment/refund operation repeatedly and submit conflicting eligible transitions concurrently. The final records show at most one authoritative effect per logical operation and an explicit outcome for the losing/conflicting request. | Replay/concurrency/fault verification |

## 17. Data Requirements

These records specify **logical information** and access/integrity/lifecycle needs, not tables, columns, keys, indexes, SQL, final relationships or migrations. PostgreSQL is the approved target relational engine; SQLite remains AS-IS. Data “owner” means the subject/creator/business stakeholder or accountable steward for requirements review, not a legal ownership determination. Per-category periods/fields/exceptions remain DEC-024; no statutory periods are invented.

A DR applies only where its parent capability/approved process uses the category. Highly sensitive verification evidence is **not a requirement to retain ID documents**: its record is conditional on approved receipt/retention. Conditional information models remain candidates for Phase 5. Current evidence: D-01 Section 12/Appendix B plus domain paths in functional families; SQLite records do not establish PostgreSQL implementation.

### DR-ACCOUNT-001 — Account information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | identify an account and its permitted access/contact state |
| Approval / priority | CONFIRMED; MUST — BR-01, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Subject; operator steward |
| Access | Owner and approved support only |
| Integrity | Stable identity; no unintended duplicates or takeover |
| Sensitivity | Personal/account information; technical classification for privacy review |
| Retention dependency | DEC-024/037; approved purposes/periods remain pending |
| Export | Authorised subject export |
| Deletion considerations | Closure and linked history handled by approved lifecycle |
| Historical preservation | Preserve attributable corrections |
| Decisions / rules | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation), [RULE-AUTH-005](04-business-rules.md#rule-auth-005--duplicate-registration) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-ACCOUNT-001-01 | For two synthetic subjects, the permitted account view/export associates each contact and access state with the correct subject. Neither account sees the other's private fields or reusable authentication secrets; correction/closure treatment follows DEC-024. | Account/export comparison with two-subject fixtures |

### DR-ROLE-001 — Roles and grants

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | express approved capabilities without treating all labels as universal authority |
| Approval / priority | PROPOSED; SHOULD — Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| Data owner / steward | Operator/grant authority to confirm |
| Access | Approved grant administrators; subject sees relevant scope |
| Integrity | Distinct global roles, memberships, reviewer and assigned capabilities |
| Sensitivity | Security-sensitive; technical classification for privacy review |
| Retention dependency | DEC-024/037; approved purposes/periods remain pending |
| Export | Only authorised subject/grant reporting |
| Deletion considerations | Revoke access without losing justified audit history |
| Historical preservation | Grant/revocation provenance |
| Decisions / rules | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-ROLE-001-01 | Inspect a multi-role fixture and its grant change: the recorded capabilities identify their scope and source, and removing one grant cannot leave that capability active through an unrelated global role. Exact grant model remains proposed. | Role/grant provenance and revocation inspection |

### DR-MEMBER-001 — Business memberships

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent authority for the particular business |
| Approval / priority | CONDITIONAL; MUST — BR-05, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Business/account stakeholders; operator steward |
| Access | Specific business and authorised grant reviewers |
| Integrity | A global role is not proof of cross-business membership |
| Sensitivity | Personal/organisational confidential; technical classification for privacy review |
| Retention dependency | DEC-024/037; approved purposes/periods remain pending |
| Export | Authorised scope only |
| Deletion considerations | Membership removal updates permission checks |
| Historical preservation | Attributable changes without silent cross-business authority |
| Decisions / rules | [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); [RULE-ROLE-002](04-business-rules.md#rule-role-002--business-membership) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-MEMBER-001-01 | A fixture manager belonging only to business A has that relationship recorded separately from their global roles. Business B records remain inaccessible; removing the A membership changes subsequent business-A access according to the approved policy. | Two-business membership/data-access checks |

### DR-CONTACT-001 — Contact verification information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | establish proof/status for the approved contact route |
| Approval / priority | CONFIRMED; MUST — BR-01, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Subject/operator |
| Access | Owner and authorised authentication service |
| Integrity | Challenge expiry/replay/attempt integrity; no raw secrets in exports/logs |
| Sensitivity | Personal/security-sensitive; technical classification for privacy review |
| Retention dependency | DEC-024/037; approved purposes/periods remain pending |
| Export | Status/own contact; exclude challenge secrets |
| Deletion considerations | Expire/revoke under approved policy |
| Historical preservation | Minimal status/provenance, not perpetual codes |
| Decisions / rules | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-CONTACT-001-01 | A pending contact's challenge belongs to that subject/contact and records the adopted validity/consumption state. Successful proof changes only that contact; exports/logs omit the reusable code or token. | Challenge lifecycle and permitted-export inspection |

### DR-TRUST-001 — Verification outcomes

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | retain necessary identity/business assurance outcome/reference |
| Approval / priority | CONFIRMED; SHOULD — BR-09, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Subject/business and approved assurance steward |
| Access | Approved subject/reviewer purpose |
| Integrity | Outcome provenance/model differs from creative quality |
| Sensitivity | Sensitive personal/assurance information; technical classification for privacy review |
| Retention dependency | DEC-003/024/030; approved purposes/periods remain pending |
| Export | Permitted outcome/reference only |
| Deletion considerations | Policy-reviewed correction/expiry/revocation |
| Historical preservation | Attributable reviewed outcomes |
| Decisions / rules | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility); [RULE-TRUST-001](04-business-rules.md#rule-trust-001--verification-capability), [RULE-TRUST-002](04-business-rules.md#rule-trust-002--identity-is-not-quality) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-TRUST-001-01 | A verification outcome identifies the correct subject/business, assurance model and permitted provider/reviewer reference. Its displayed/exported status distinguishes identity/trading assurance from creative quality and exposes no prohibited evidence. | Outcome/provenance field review |

### DR-TRUST-002 — Conditional verification evidence

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | handle only evidence whose temporary receipt/retention is approved |
| Approval / priority | CONDITIONAL; SHOULD — Conditional evidence-receipt/retention model DEC-003/024; mandatory BR-14 minimisation/access applies to any evidence received |
| Data owner / steward | Subject; privacy/operator steward |
| Access | Strictly approved verification reviewer/service |
| Integrity | No default demand to store ID documents; completeness/ownership tracked if receipt permitted |
| Sensitivity | Highly sensitive identity/private documents; technical classification for privacy review |
| Retention dependency | DEC-003/024; no invented period; approved purposes/periods remain pending |
| Export | Only approved rights/process; never generic public export |
| Deletion considerations | Abandoned/withdrawn/reviewed cleanup, derivative/backup review |
| Historical preservation | Retain only approved minimal decision evidence |
| Decisions / rules | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility); [RULE-TRUST-003](04-business-rules.md#rule-trust-003--no-document-storage-objective), [RULE-TRUST-004](04-business-rules.md#rule-trust-004--pending-evidence-lifecycle) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-TRUST-002-01 | Only if evidence receipt/retention is approved, a pending case retains the authorised evidence category with restricted case access and the approved deletion trigger. Rejected/withdrawn-case fixtures show deletion or a recorded permitted exception. | Conditional evidence-access and lifecycle inspection |

### DR-BUSINESS-001 — Business representation

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | describe permitted business/trading identity and authorised management |
| Approval / priority | CONDITIONAL; SHOULD — BR-09, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Business participants/operator steward |
| Access | Approved representatives/reviewers; public fields only if eligible |
| Integrity | Registered company and trading confirmation distinguished |
| Sensitivity | Personal/business confidential; technical classification for privacy review |
| Retention dependency | DEC-021/024; approved purposes/periods remain pending |
| Export | Approved business/subject scope |
| Deletion considerations | Correct/close with linked booking/authority policy |
| Historical preservation | Management/assurance provenance |
| Decisions / rules | [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-TRUST-005](04-business-rules.md#rule-trust-005--informal-business-evidence) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-BUSINESS-001-01 | The business representation record distinguishes formal registration from any adopted informal-trading outcome and identifies authorised representation. No inferred CIPC registration is added when only trading evidence exists. | Business identity/representation evidence review |

### DR-PROFILE-001 — Creator profile

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | describe public identity, service area and owned portfolio linkage |
| Approval / priority | CONFIRMED; MUST — BR-02, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Creator/operator steward |
| Access | Owner edit; eligible public subset |
| Integrity | Handle/public visibility controlled; no private metadata leak |
| Sensitivity | Public-by-permission plus private profile information; technical classification for privacy review |
| Retention dependency | DEC-024/027; approved purposes/periods remain pending |
| Export | Creator's permitted record |
| Deletion considerations | Unpublish/remove public copies under lifecycle |
| Historical preservation | Accepted agreements do not depend on mutable profile text |
| Decisions / rules | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); [RULE-HUB-002](04-business-rules.md#rule-hub-002--public-copy-boundary) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-PROFILE-001-01 | The creator's editor and public response agree on permitted profile values, while private account/verification fields are absent publicly. An authorised edit remains attached to that creator rather than a similarly named account. | Owner/public profile comparison |

### DR-SERVICE-001 — Services and prices

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | describe human-priced offered work and approved availability/rights |
| Approval / priority | CONFIRMED; MUST — BR-02, BR-05 context, conditional on parent scope and policy parameters |
| Data owner / steward | Creator |
| Access | Owner edit; eligible public view |
| Integrity | Current edits do not rewrite accepted work |
| Sensitivity | Public-by-permission commercial information; technical classification for privacy review |
| Retention dependency | DEC-024/028; approved purposes/periods remain pending |
| Export | Owner service/accepted work scope |
| Deletion considerations | Removal blocks new use but preserves agreed evidence |
| Historical preservation | Preserved agreement references/versions |
| Decisions / rules | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [RULE-SERVICE-001](04-business-rules.md#rule-service-001--human-price-authority), [RULE-SERVICE-002](04-business-rules.md#rule-service-002--service-edits-do-not-rewrite-agreements) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-SERVICE-001-01 | A service record retains owner, permitted offer information and human-set price/currency. Editing it changes the current offer without rewriting the linked accepted booking fixture's stored terms. | Service-versus-booking history comparison |

### DR-PORTFOLIO-001 — Portfolio samples

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent permissioned samples separately from originals |
| Approval / priority | CONFIRMED; MUST — BR-02, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Creator; rights subjects where applicable |
| Access | Owner/private; public derivative only when consent/gates permit |
| Integrity | Consent/audience/public-copy integrity |
| Sensitivity | Creative content; may contain personal information; technical classification for privacy review |
| Retention dependency | DEC-024/027; approved purposes/periods remain pending |
| Export | Authorised creator/rights process |
| Deletion considerations | Withdraw public copy/caches according to policy |
| Historical preservation | Retain minimal justified consent/moderation evidence |
| Decisions / rules | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); [RULE-HUB-001](04-business-rules.md#rule-hub-001--publication-consent), [RULE-HUB-002](04-business-rules.md#rule-hub-002--public-copy-boundary) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-PORTFOLIO-001-01 | Each published fixture sample traces to an owned/permitted original and recorded publication permission. The public representation excludes the private original reference/metadata; withdrawal is distinguishable from original deletion. | Portfolio ownership/permission trace |

### DR-MEDIA-001 — Private originals

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | retain owned original content and integrity information |
| Approval / priority | CONFIRMED; MUST — BR-02, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Creator/authorised owner |
| Access | Owner and explicitly authorised delivery purpose |
| Integrity | Byte-integrity preservation; hash not authorship |
| Sensitivity | Private creative/personal media; technical classification for privacy review |
| Retention dependency | DEC-007/020/024; approved purposes/periods remain pending |
| Export | Permitted original/metadata export |
| Deletion considerations | Approved deletion/reference/copy/backup propagation |
| Historical preservation | Original provenance and justified work references |
| Decisions / rules | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-VAULT-001](04-business-rules.md#rule-vault-001--original-ownership), [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-MEDIA-001-01 | Downloading an owned original after a derivative transformation reproduces the fixture bytes; another account's request returns none of them. The associated metadata identifies the correct owner and approved retained context. | Original-byte and owner-access comparison |

### DR-BOOK-001 — Booking record

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent requested/accepted/unsuccessful/completed work and parties |
| Approval / priority | CONFIRMED; MUST — BR-05, BR-08, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Booking parties; operator steward |
| Access | Approved participants/operators by purpose |
| Integrity | Valid transitions, actor and duplicate/concurrency integrity |
| Sensitivity | Personal/commercial; technical classification for privacy review |
| Retention dependency | DEC-024/028; approved purposes/periods remain pending |
| Export | Permitted party/creator work record |
| Deletion considerations | Do not silently delete agreement/financial evidence |
| Historical preservation | Attributable lifecycle/history |
| Decisions / rules | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-BOOK-001-01 | A direct and, if adopted, job-based fixture booking each identifies the correct requester context, creator and authoritative work state. No payment confirmation is inferred from the work-state field. | Booking-party/state consistency inspection |

### DR-BOOK-002 — Agreement versions

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | retain the identifiable accepted terms and amendments |
| Approval / priority | CONFIRMED; MUST — BR-05, BR-11 context, conditional on parent scope and policy parameters |
| Data owner / steward | Agreement parties |
| Access | Parties/approved reviewer |
| Integrity | No later service edit silently alters accepted scope/price |
| Sensitivity | Personal/commercial; private rights/work content; technical classification for privacy review |
| Retention dependency | DEC-024/028; approved purposes/periods remain pending |
| Export | Party's permitted accepted version |
| Deletion considerations | Retain/correct under approved evidence policy |
| Historical preservation | Accepted and amended version/consent provenance |
| Decisions / rules | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [RULE-BOOK-003](04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](04-business-rules.md#rule-book-004--agreement-content) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-BOOK-002-01 | Compare the accepted agreement before and after a service edit: its version/retained agreed values remain the same. Expanded exact-deliverable content is validated only once DEC-028 identifies the required fields. | Accepted-version preservation comparison |

### DR-BOOK-003 — Booking history

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent attributable booking actions and outcomes |
| Approval / priority | CONFIRMED; MUST — BR-05, BR-08 context, conditional on parent scope and policy parameters |
| Data owner / steward | Parties/operator steward |
| Access | Approved participant/operator purpose |
| Integrity | Chronology/actor/outcome consistent with committed state |
| Sensitivity | Personal/operational; technical classification for privacy review |
| Retention dependency | DEC-024; approved purposes/periods remain pending |
| Export | Permitted party work record |
| Deletion considerations | Policy-controlled retention/correction |
| Historical preservation | No unexplained overwrite of earlier accepted outcomes |
| Decisions / rules | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-BOOK-007](04-business-rules.md#rule-book-007--booking-history) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-BOOK-003-01 | From the authorised history, a reviewer can reconstruct which actor/process recorded each authoritative booking outcome and when. A refused conflicting action cannot appear as a second successful transition. | History attribution and concurrency trace review |

### DR-DELIVERY-001 — Delivery versions

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | associate submitted work and review responses with booking/agreement |
| Approval / priority | CONFIRMED; MUST — BR-05, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Creator/parties |
| Access | Approved booking audience |
| Integrity | Successful content and committed delivery consistent; previous versions retained as permitted |
| Sensitivity | Private creative/personal; technical classification for privacy review |
| Retention dependency | DEC-015/024/028; approved purposes/periods remain pending |
| Export | Authorised creator/party record |
| Deletion considerations | Policy protects original ownership and justified evidence |
| Historical preservation | Submission/revision/approval provenance |
| Decisions / rules | [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [RULE-DELIVERY-001](04-business-rules.md#rule-delivery-001--private-delivery-access), [RULE-DELIVERY-002](04-business-rules.md#rule-delivery-002--delivery-eligibility) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-DELIVERY-001-01 | A revised-delivery fixture links each submitted version to the correct booking/creator and preserves the earlier evidence for its authorised audience. Approval identifies the version reviewed rather than the latest mutable file by inference. | Delivery-version/approval linkage inspection |

### DR-PAY-001 — Payment event information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | trace sandbox attempts/outcomes and any adopted external reports |
| Approval / priority | CONFIRMED; MUST — BR-06, BR-11 context, conditional on parent scope and policy parameters |
| Data owner / steward | Parties; financial operator steward |
| Access | Authorised parties/operator; secrets excluded |
| Integrity | Event identity, provenance, ordering and duplicate-effect protection |
| Sensitivity | Sensitive financial/personal; technical classification for privacy review |
| Retention dependency | DEC-001/019/024; approved purposes/periods remain pending |
| Export | Permitted financial history with assurance labels |
| Deletion considerations | Do not destroy justified reconciliation/history; policy TBC |
| Historical preservation | Original attempts, failures and corrections distinguished |
| Decisions / rules | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence), [RULE-PAY-004](04-business-rules.md#rule-pay-004--idempotent-financial-events) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-PAY-001-01 | For successful, failed, unknown and repeated sandbox-event fixtures, the record retains the intended attempt/event reference and evidence type; a repeat creates no second effect and a direct report is not relabelled provider confirmation. | Event provenance and replay inspection |

### DR-FINANCE-001 — Financial amounts and policy evidence

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | preserve agreed gross/fees/refunds/net and rule provenance |
| Approval / priority | PROPOSED; SHOULD — Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| Data owner / steward | Parties/creator; financial steward |
| Access | Permitted participants/operator |
| Integrity | Currency/rule-time historical consistency; simulations separated |
| Sensitivity | Sensitive financial/personal; technical classification for privacy review |
| Retention dependency | DEC-002/019/024; approved purposes/periods remain pending |
| Export | Owner export with accurate labels |
| Deletion considerations | Corrections/retention not silent recalculation |
| Historical preservation | Transaction-time policy and adjustments |
| Decisions / rules | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation); [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version), [RULE-EARN-004](04-business-rules.md#rule-earn-004--historical-preservation) |
| Current implementation | SIMULATED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-FINANCE-001-01 | If the proposed financial record is adopted, a historical fixture retains its gross, currency, fee/rounding rule and known adjustments when current rates change. A reviewer can reconcile the amount breakdown without calculating it from the current service. | Historical financial-record reconciliation |

### DR-REFUND-001 — Refund request/decision/outcome

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | trace refund handling separate from eligibility and money movement |
| Approval / priority | CONDITIONAL; MUST — BR-06, BR-08 context, conditional on parent scope and policy parameters |
| Data owner / steward | Parties/approved refund operator |
| Access | Approved requester/reviewer scope |
| Integrity | No duplicate/overlapping false reversal; external report differs |
| Sensitivity | Sensitive financial/evidence; technical classification for privacy review |
| Retention dependency | DEC-018/024; approved purposes/periods remain pending |
| Export | Permitted party history |
| Deletion considerations | Policy-controlled financial/history retention |
| Historical preservation | Request, decision, attempts, failure and correction |
| Decisions / rules | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-REFUND-001](04-business-rules.md#rule-refund-001--refund-eligibility), [RULE-REFUND-003](04-business-rules.md#rule-refund-003--no-duplicate-refund-effect) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-REFUND-001-01 | A fixture refund record separately identifies its request, authorised decision and execution evidence. A failed execution remains failed despite approval; any retained original/adjustment links follow DEC-018/024. | Refund decision-versus-execution trace |

### DR-DISPUTE-001 — Dispute cases

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent submitted concerns, review and closure |
| Approval / priority | CONFIRMED; MUST — BR-08, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Parties; authorised operator |
| Access | Purpose-limited participant/reviewer |
| Integrity | Reasoned authority, conflict/escalation history |
| Sensitivity | Sensitive personal/commercial; technical classification for privacy review |
| Retention dependency | DEC-017/024; approved purposes/periods remain pending |
| Export | Permitted case/party record |
| Deletion considerations | Approved retained evidence/history; no public disclosure |
| Historical preservation | Resolution, appeal and prior reasons preserved |
| Decisions / rules | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-DISPUTE-005](04-business-rules.md#rule-dispute-005--resolution-history) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-DISPUTE-001-01 | An authorised reviewer can relate the case to its booking, parties, permitted evidence and attributable resolutions. Closing/reopening under policy retains earlier reasons rather than silently replacing them. | Case-resolution history inspection |

### DR-EVIDENCE-001 — Dispute/report evidence

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | retain permitted attributable evidence without changing ownership |
| Approval / priority | CONDITIONAL; MUST — BR-08, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Submitting rights subject/parties; operator steward |
| Access | Explicit approved case audience |
| Integrity | Ownership/integrity and audience match case purpose |
| Sensitivity | Highly sensitive private media/personal information; technical classification for privacy review |
| Retention dependency | DEC-017/024/027; approved purposes/periods remain pending |
| Export | Approved subject/party rights only |
| Deletion considerations | Private copy/backup/withdrawal policy; no perpetual default |
| Historical preservation | Minimal provenance and justified decision linkage |
| Decisions / rules | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); [RULE-DISPUTE-002](04-business-rules.md#rule-dispute-002--evidence-ownership-and-access) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-EVIDENCE-001-01 | A submitted case-evidence fixture retains its source/submitter and allowed audience; an unrelated case reviewer cannot retrieve its content. Approved retention/deletion results remain visible without turning it into public media. | Case-evidence provenance/access review |

### DR-REVIEW-001 — Reviews and creator responses

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | represent eligible completed-work credibility |
| Approval / priority | CONFIRMED; MUST — BR-07, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Author/creator/operator steward |
| Access | Eligible public subset and approved moderation |
| Integrity | Eligible author/booking uniqueness and reasoned moderation |
| Sensitivity | Public-by-permission/personal work history; technical classification for privacy review |
| Retention dependency | DEC-017/018/024/027; approved purposes/periods remain pending |
| Export | Permitted owned/party records |
| Deletion considerations | Policy reconciles correction/removal and history |
| Historical preservation | Attributable submission/reply/moderation |
| Decisions / rules | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review); [RULE-REVIEW-001](04-business-rules.md#rule-review-001--completed-work-eligibility), [RULE-REVIEW-003](04-business-rules.md#rule-review-003--uniqueness) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-REVIEW-001-01 | A visible review traces to one eligible completed booking and its permitted author; the creator response is a distinct attributed contribution. A duplicate submission does not create a second rating/count contribution. | Review-author/booking/response comparison |

### DR-NOTIFY-001 — Notification/attempt information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | trace intended event/recipient and delivery failure |
| Approval / priority | PROPOSED; SHOULD — Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| Data owner / steward | Recipients/operator steward |
| Access | Purpose-limited service/operator/recipient |
| Integrity | Logical identity, true statuses and bounded retries |
| Sensitivity | Personal/security-sensitive message data; technical classification for privacy review |
| Retention dependency | DEC-024/036; approved purposes/periods remain pending |
| Export | Status/evidence only; exclude verification secrets |
| Deletion considerations | Approved minimisation/expiry/attempt cleanup |
| Historical preservation | Sufficient permitted delivery/retry provenance |
| Decisions / rules | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels); [RULE-NOTIFY-002](04-business-rules.md#rule-notify-002--recipient-minimisation), [RULE-NOTIFY-003](04-business-rules.md#rule-notify-003--delivery-truth) |
| Current implementation | INTERFACE ONLY |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-NOTIFY-001-01 | If notification-attempt records are adopted, a failed and retried message can be traced to the same intended event/contact with distinct attempt outcomes; the records contain no unnecessary challenge secret or private document. | Event/attempt/delivery evidence inspection |

### DR-ADMIN-001 — Administrative activity evidence

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | make privileged interventions accountable |
| Approval / priority | PROPOSED; SHOULD — BR-10, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Operator/staff steward |
| Access | Approved audit/reviewer scope |
| Integrity | Actor/purpose/time/outcome; no implicit blanket grants |
| Sensitivity | Security-sensitive/personal; technical classification for privacy review |
| Retention dependency | DEC-013/024/037; approved purposes/periods remain pending |
| Export | Only authorised audit/subject scope |
| Deletion considerations | Approved retention without private-document log copies |
| Historical preservation | Grant/action/revocation reasons preserved |
| Decisions / rules | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access); [RULE-ADMIN-002](04-business-rules.md#rule-admin-002--administrative-audit-evidence) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-ADMIN-001-01 | If administrative activity records are adopted, a sampled moderation or refund decision identifies its permitted actor, purpose, target and outcome. A denied read by an unrelated user returns no private audit content. | Privileged-decision audit/access review |

### DR-CONSENT-001 — Permissions/notices records

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | evidence applicable consent/permission/notice versions and withdrawals |
| Approval / priority | CONFIRMED; MUST — BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Subject/creator/operator steward |
| Access | Purpose-limited subject/reviewer |
| Integrity | What/when/version/purpose accurate; no claim demo terms meet all purposes |
| Sensitivity | Personal/permission evidence; technical classification for privacy review |
| Retention dependency | DEC-024/030; approved purposes/periods remain pending |
| Export | Permitted subject/creator evidence |
| Deletion considerations | Withdrawal/deletion with justified evidence exceptions |
| Historical preservation | Prior permission and later withdrawal distinguished |
| Decisions / rules | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility); [RULE-PRIV-005](04-business-rules.md#rule-priv-005--permission-and-consent-evidence) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-CONSENT-001-01 | For a permitted publication/use fixture, the record identifies who agreed to which version/purpose and when; withdrawal can be related to the affected use. The record does not invent permission for a different asset or processing purpose. | Consent/version/withdrawal trace |

### DR-ANALYTICS-001 — Pilot measurement information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | support agreed aggregate pilot learning |
| Approval / priority | CONDITIONAL; COULD — BR-13, BR-14 context, conditional on parent scope and policy parameters |
| Data owner / steward | Operator/data steward |
| Access | Approved analyst/audience |
| Integrity | Definitions/cohorts/time windows and demo exclusion explicit |
| Sensitivity | Minimised/aggregated; source events may be personal; technical classification for privacy review |
| Retention dependency | DEC-023/024; approved purposes/periods remain pending |
| Export | Only permitted subject/aggregate report scope |
| Deletion considerations | Purpose-bound minimisation/retention |
| Historical preservation | Definitions/version/correction provenance |
| Decisions / rules | [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle); [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-003](04-business-rules.md#rule-analytics-003--aggregate-privacy) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-ANALYTICS-001-01 | If analytics is enabled, a report fixture retains its metric/cohort/window definition and permitted aggregation; marked demo/test events are distinguishable and underlying personal records are not exposed to an ungranted audience. | Metric-definition and report-privacy review |

### DR-OFFLINE-001 — Owned drafts/pending local information

| Information attribute | Requirement / boundary |
|---|---|
| Business purpose | preserve permitted non-binding local work |
| Approval / priority | CONDITIONAL; SHOULD — Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| Data owner / steward | Draft owner |
| Access | Same-account local scope only |
| Integrity | Draft/version/conflict/operation identity; no authority from local state |
| Sensitivity | Potentially private; sensitive general-cache exclusions; technical classification for privacy review |
| Retention dependency | DEC-024/039/041; approved purposes/periods remain pending |
| Export | Owner recovery/export only if approved |
| Deletion considerations | Logout/account-switch/expiry/eviction policy and honest limits |
| Historical preservation | Only approved useful version history, not secret copies |
| Decisions / rules | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts); [RULE-OFFLINE-002](04-business-rules.md#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-003](04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-006](04-business-rules.md#rule-offline-006--sensitive-cache-exclusions) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-DR-OFFLINE-001-01 | If offline drafts are enabled, the saved text belongs to the signed-in owner and retains its local/version/conflict status. Account B cannot recover A's draft, and the draft record is never treated as a booking or payment commitment. | Local-draft/account-switch/state inspection |

## 18. External Interface Requirements

Interface requirements describe information exchange and observable success/failure/security/fallback behaviour, not exact endpoints, schemas, webhooks or a provider selection. Existing Google/Gemini code is AS-IS evidence, not a new target-provider commitment. Sandbox is mandatory; direct-payment recording never claims an outside transfer reversal. All exchanges obey NFR-SEC/PRIV and applicable D-04 rules.

### EI-UI-001 — User interface

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Proposed obligation, binding only if adopted |
| Purpose | present approved journeys with existing Rebook visual/accessibility system |
| Information exchange | role-appropriate forms/status/errors and approved public/private views |
| Authentication / authority | approved session/role/resource checks remain server-authoritative |
| Availability / failure | clear validation/loading/empty/offline/unknown outcomes; actual provider support/availability NOT VERIFIED |
| Fallback | normal browser/manual recovery for adopted optional features |
| Data protection | no private original/identity/financial data in public views |
| Decision dependencies | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-UI-001-01 | A permitted user completes the agreed phone-screen journey with readable states, labelled errors and current role navigation while retaining the Rebook design tokens/identity. | UI journey/permission/accessibility demonstration |
| AC-EI-UI-001-02 | An unauthorised or unavailable action is identified as such; a disabled-looking control is not the only access control and no false success is shown. | UI journey/permission/accessibility demonstration |

### EI-BROWSER-001 — Browser/installed interaction

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | maintain approved normal-browser and conditional installed-app behaviour |
| Information exchange | launch/navigation/connectivity/update/cache permission/status |
| Authentication / authority | account context preserved only under approved session/storage policy |
| Availability / failure | unsupported/evicted/expired/update failures explicit; actual provider support/availability NOT VERIFIED |
| Fallback | graceful browser/foreground recovery; no universal sync/push claim |
| Data protection | account separation and sensitive-cache exclusions |
| Decision dependencies | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-BROWSER-001-01 | If installed/offline scope is adopted, a supported browser exchanges the permitted app/cache/draft version state and can recover through its documented foreground path. | Browser capability/update/recovery demonstration |
| AC-EI-BROWSER-001-02 | An unsupported installation/background/push capability produces accurate guidance and continued normal-browser access instead of a universal support claim. | Browser capability/update/recovery demonstration |

### EI-DEVICE-001 — Mobile device interface

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Proposed obligation, binding only if adopted |
| Purpose | support agreed budget Android input/display/network acceptance |
| Information exchange | touch/keyboard/readable content, files and connection states |
| Authentication / authority | no device possession alone grants account privileges |
| Availability / failure | interrupted network/low-memory/unsupported capability reported; actual provider support/availability NOT VERIFIED |
| Fallback | approved normal-browser/retry/manual support |
| Data protection | no USB/development machine dependence for real-device acceptance |
| Decision dependencies | [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-DEVICE-001-01 | On the agreed physical Android device over mobile data, the required touch/text/upload/download journey works independently of a developer-host connection. | Independent physical-device journey observation |
| AC-EI-DEVICE-001-02 | Connection loss or storage limitation is communicated with the applicable recovery state, without displaying an incomplete transfer or transaction as complete. | Independent physical-device journey observation |

### EI-AUTH-001 — Authentication provider

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; COULD — Independent proposed retention of an optional provider method; DEC-037; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | exchange identity proof for approved optional provider authentication |
| Information exchange | permitted identity proof and verified claim/outcome, no final protocol/endpoint contract |
| Authentication / authority | approved server-side issuer/audience/proof validation and identity-linking policy |
| Availability / failure | invalid/unavailable proof never grants access; actual provider support/availability NOT VERIFIED |
| Fallback | approved retained alternative/recovery only |
| Data protection | minimal approved identity fields and retention; existing Google is AS-IS |
| Decision dependencies | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Current implementation | IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-AUTH-001-01 | If external login is retained, accepted provider identity proof maps to the intended account with only the approved claims disclosed/retained. | Identity-adapter valid/invalid/unavailable proof fixtures |
| AC-EI-AUTH-001-02 | An invalid audience/proof or unavailable provider creates no authenticated session or unintended account merge; the approved alternative/recovery path is shown. | Identity-adapter valid/invalid/unavailable proof fixtures |

### EI-MSG-001 — Messaging provider

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | deliver approved essential/optional notifications |
| Information exchange | permitted destination/content, attempt/correlation/status evidence |
| Authentication / authority | approved service credentials and recipient scope, no values included |
| Availability / failure | failed/unknown/budget-exhausted attempts retained accurately; actual provider support/availability NOT VERIFIED |
| Fallback | approved bounded retry/channel/support escalation |
| Data protection | codes/private message contents not copied into general logs |
| Decision dependencies | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications) |
| Current implementation | INTERFACE ONLY |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-MSG-001-01 | An enabled messaging exchange identifies the intended purpose/contact, logical message and attributable provider result within the adopted data/budget scope. | Messaging-adapter delivery/failure fixture checks |
| AC-EI-MSG-001-02 | Unavailable delivery remains failed/unknown with the approved retry/support route; a log entry or queue acceptance is not labelled recipient delivery. | Messaging-adapter delivery/failure fixture checks |

### EI-PAY-001 — Payment sandbox

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONFIRMED; MUST — Inherited BR-06 sandbox interface obligation; provider/contract choice pending; Required within stated source scope |
| Purpose | demonstrate mandatory sandbox initiation/hold/release/failure/refund |
| Information exchange | agreement/amount/currency references and attributable sandbox attempt/event/outcome |
| Authentication / authority | approved sandbox adapter/callback/actor assurance, not live credentials |
| Availability / failure | unknown/duplicate/conflicting/out-of-order results reconciled without false success; actual provider support/availability NOT VERIFIED |
| Fallback | approved retry/status query/operator path |
| Data protection | isolate sandbox secrets/data and mark simulated provenance |
| Decision dependencies | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-PAY-001-01 | A sandbox exchange ties initiation/hold/release/refund evidence to the correct booking attempt, currency and amount and records its known outcome. | Sandbox-adapter lifecycle/replay/failure fixtures |
| AC-EI-PAY-001-02 | A duplicate/conflicting/unknown sandbox response creates no additional financial effect or fabricated successful transfer; the original record is retained for reconciliation. | Sandbox-adapter lifecycle/replay/failure fixtures |

### EI-TRUST-001 — Identity verification interface

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | obtain the approved verification outcome with minimal evidence handling |
| Information exchange | only approved input classes and assurance outcome/reference |
| Authentication / authority | approved provider/manual reviewer and subject scope |
| Availability / failure | incomplete/rejected/unavailable/pending status truthful; actual provider support/availability NOT VERIFIED |
| Fallback | manual alternative only if privacy/retention acceptance approved |
| Data protection | no-ID-storage objective remains conditional, no provider selected |
| Decision dependencies | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-TRUST-001-01 | If an external identity service is adopted, only approved verification inputs are sent and the permitted outcome/reference is associated with the intended subject/case. | Identity-interface outcome/minimisation fixtures |
| AC-EI-TRUST-001-02 | An unavailable service or unsolicited prohibited document does not yield a verified identity or normal indefinite evidence retention; the approved failure/minimisation route applies. | Identity-interface outcome/minimisation fixtures |

### EI-AI-001 — AI service

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | support approved optional generation/advisory use without financial authority |
| Information exchange | approved prompts/context and labelled validated draft/reasons |
| Authentication / authority | approved provider config/permissions/usage limits |
| Availability / failure | timeout/invalid/over-quota/unavailable output not auto-approved; actual provider support/availability NOT VERIFIED |
| Fallback | adopted editable template/deterministic/manual path |
| Data protection | minimal permitted data, no unapproved private evidence sharing |
| Decision dependencies | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Current implementation | IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-AI-001-01 | An adopted AI request sends only approved input fields and returns attributable generated draft/advisory output subject to human content approval. | AI-adapter schema/fallback/privacy fixtures |
| AC-EI-AI-001-02 | Invalid/unavailable/over-limit AI responses invoke the approved labelled template/failure path and never change prices or financial records. | AI-adapter schema/fallback/privacy fixtures |

### EI-STORAGE-001 — Media storage

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Conditional obligation, binding only if cited scope/policy is approved |
| Purpose | store/retrieve permitted private originals and public derivatives |
| Information exchange | owned content, integrity/status and controlled audience references |
| Authentication / authority | approved owner/participant/service scope |
| Availability / failure | failed/missing/interrupted/partial/delete outcomes explicit; actual provider support/availability NOT VERIFIED |
| Fallback | approved retry/resume/recovery, no durability claim without evidence |
| Data protection | private/public separation, lifecycle/location/cost review |
| Decision dependencies | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-STORAGE-001-01 | An authorised upload/read exchange preserves completed original bytes and ownership while public derivatives use the permitted audience. | Storage/upload/access/integrity fixture checks |
| AC-EI-STORAGE-001-02 | Storage failure or interrupted upload is shown as incomplete and cannot expose a private original publicly or claim a successfully delivered file. | Storage/upload/access/integrity fixture checks |

### EI-OBS-001 — Monitoring/operations

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed interface criterion unless inherited functional obligations apply; Proposed obligation, binding only if adopted |
| Purpose | surface redacted health/failure/correlation evidence to owners |
| Information exchange | approved operational signals, alerts and incident evidence |
| Authentication / authority | approved operator access and service credential handling |
| Availability / failure | monitoring gaps/escalation failure visible; actual provider support/availability NOT VERIFIED |
| Fallback | documented manual support/backup owner path |
| Data protection | no private documents/tokens/financial credentials; purpose-bound access/retention |
| Decision dependencies | [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-OBS-001-01 | If monitoring is adopted, permitted redacted correlation/health/failure signals reach the authorised operator and identify the relevant service/event without private evidence. | Monitoring signal/redaction/failure exercise |
| AC-EI-OBS-001-02 | Monitoring failure is distinguishable from healthy service and no diagnostic payload includes secrets, private documents or financial credentials. | Monitoring signal/redaction/failure exercise |

### EI-ANALYTICS-001 — Analytics/reporting

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONDITIONAL; COULD — BR-13 remains COULD; reporting interface is conditional on DEC-006/023, with mandatory privacy within enabled reporting |
| Purpose | produce agreed minimal pilot learning reports |
| Information exchange | approved event/aggregate/cohort/period data |
| Authentication / authority | approved analyst/report audience |
| Availability / failure | undefined/incomplete metric reported as unavailable; actual provider support/availability NOT VERIFIED |
| Fallback | approved aggregate/manual report, no fabricated counts |
| Data protection | minimisation, demo exclusion, permitted reporting and retention |
| Decision dependencies | [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-ANALYTICS-001-01 | If analytics is included, the permitted report exchange identifies metric definition, period/cohort and aggregate result using approved event inputs. | Aggregate-report contract/privacy fixtures |
| AC-EI-ANALYTICS-001-02 | Missing definitions or an ungranted audience produce no invented metric or exposure of identifiable source bookings/earnings. | Aggregate-report contract/privacy fixtures |

### EI-EXPORT-001 — Data export

| Interface attribute | Required observable boundary |
|---|---|
| Approval / priority | CONFIRMED; MUST — Creator-ownership and BR-14 authorised access/portability constraint; formats/scope pending; Required within stated source scope |
| Purpose | provide owned portable records and accurate financial provenance |
| Information exchange | approved JSON/CSV/other format fields with status/context; exact contracts later |
| Authentication / authority | authorised owner/subject and approved sharing audience |
| Availability / failure | partial/failed/export-too-large result explicit; actual provider support/availability NOT VERIFIED |
| Fallback | approved bounded/support route with original ownership preserved |
| Data protection | exclude unrelated PII/secrets and segregate simulated/genuine statements |
| Decision dependencies | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-EI-EXPORT-001-01 | An owner-authorised export provides the agreed portable records and provenance labels in an interpretable format whose contents reconcile to the permitted source set. | Export completeness/privacy/provenance comparison |
| AC-EI-EXPORT-001-02 | An incomplete/unauthorised export is identified as failed/partial and returns no other subject's private records or fabricated genuine earnings. | Export completeness/privacy/provenance comparison |

## 19. Security and Privacy Requirements

The authoritative requirements are linked here rather than redefined. No vulnerability probing, provider access or legal certification is performed.

| Control / data concern | Authoritative requirements / business boundaries |
|---|---|
| Authentication/session/recovery | [NFR-SEC-001](#nfr-sec-001--private-authentication-boundary), [NFR-SEC-003](#nfr-sec-003--credentialsession-protection); FR-AUTH/ACCOUNT definitions; DEC-037 method/expiry/revocation policy |
| Business/global/reviewer least privilege | [NFR-SEC-002](#nfr-sec-002--business-and-grant-least-privilege); actor matrix; RULE-ROLE/ADMIN definitions in D-04 |
| Proposed administrative MFA | [NFR-SEC-004](#nfr-sec-004--administrative-mfa); unapproved method/recovery/scope, not implemented |
| Secrets/input/file/log protection | [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging), [NFR-SEC-006](#nfr-sec-006--input-and-file-validation); private originals/evidence and sensitive diagnostics |
| Administrative accountability | [NFR-SEC-007](#nfr-sec-007--administrative-auditability); no grant/retention policy assumed |
| Purposes/access/correction/export/closure | [NFR-PRIV-001](#nfr-priv-001--purposeminimisation), [NFR-PRIV-002](#nfr-priv-002--user-information-rights); FR-DATA and relevant DR definitions |
| Retention/notices/consent | [NFR-PRIV-003](#nfr-priv-003--retentiondeletion), [NFR-PRIV-004](#nfr-priv-004--noticespermission-evidence); periods and exceptions pending DEC-024/030 |
| Processors/location/identity | [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations); DEC-003/011/024/029/030/032; no default ID-document storage approval |
| Shared-device/offline handling | [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy), [FR-OFFLINE-008](#fr-offline-008--sensitive-storage-restriction); cleanup and justified exceptions require privacy review |
| Backups and deletion propagation | [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups); approved data/media consistency, protection/retention and tested restoration still pending |

BR-14 remains a mandatory technical protection constraint regardless of BR-09's final priority or external/manual verification choice. Existing manual evidence deletion at decision does not establish a complete pending/withdrawal/backup lifecycle. Consent mechanics do not establish a complete production privacy notice or legal basis for every processing purpose.

## 20. Engineering and Development Requirements

Engineering requirements remain separate from product functionality and preserve DEC-043–DEC-049 adoption/ownership decisions. They do not create tooling or treat proposed practices as implemented. Source context: current `package.json:5-20,42-44`, `scripts/dev.mjs:6-32`, `.github/workflows/ci.yml:3-52` and roadmap engineering candidate inventory. AGENTS.md is excluded from planned additions.

### ER-DEV-001 — Reproducible setup

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | provide a repeatable clean development installation with documented prerequisites |
| Responsible workstream | Cloud / Integration / Frontend / Data / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-001-01 | After adoption, a new developer follows the reviewed clean setup on a supported host and reaches the documented ready state; a missing prerequisite stops with a specific corrective instruction. | Clean-host onboarding demonstration |

### ER-DEV-002 — Runtime/package/lock consistency

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | document and verify supported runtime/package versions and lockfile installation parity |
| Responsible workstream | All technical leads / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-002-01 | The adopted runtime/package-manager versions and lockfile procedure are documented identically for developer setup and CI; a mismatched fixture version is detected before a claimed successful installation. | Runtime/lockfile local-versus-CI review |

### ER-DEV-003 — Supported host workflows

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | document supported Windows/WSL/Linux host/container workflows and resource/port constraints |
| Responsible workstream | Cloud / technical leads / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT VERIFIED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-003-01 | Reviewed instructions show which host/WSL/Linux and container workflows are supported and how each starts/stops required services; unsupported hosts are explicitly identified rather than implied compatible. | Supported-host workflow review |

### ER-DEV-004 — Local PostgreSQL evaluation

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate a reproducible local PostgreSQL environment and CI parity without assuming Docker/Compose/access tooling |
| Responsible workstream | Data / Cloud / Integration / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-004-01 | The proposed local PostgreSQL workflow documents version/access configuration, persistent development data, health/startup order and isolation from deployed data. Approval of PostgreSQL alone is not recorded as Docker/Compose approval. | Local database recommendation review |

### ER-DEV-005 — Configuration and fixtures

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | document safe environment templates, isolated development fixtures and reset/seeding effects |
| Responsible workstream | Integration / Data / Cloud / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-005-01 | Environment instructions distinguish templates from secret values, identify isolated fixture/storage locations and explain seed/reset effects. A developer cannot mistake the proposed fixture reset for an operational-data command. | Environment/fixture safety review |

### ER-DEV-006 — Onboarding/troubleshooting

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | provide maintained onboarding, service shutdown and troubleshooting guidance with owners |
| Responsible workstream | PM / all leads; named ownership/approval process remains pending |
| Dependencies | [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DEV-006-01 | A new contributor can find prerequisites, ports, persistence/shutdown effects, common failures and responsible support roles in the adopted onboarding guide; unconfirmed named owners remain visibly pending. | Onboarding walkthrough and ownership review |

### ER-AUTO-001 — Common command interface

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate a documented Makefile-driven command interface delegating to suitable existing commands |
| Responsible workstream | Integration / Frontend / Cloud / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment), [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-AUTO-001-01 | For every adopted candidate command, reviewed help identifies purpose, prerequisites, mutating versus checking effects and portable invocation; no Makefile target is declared implemented from this requirements record. | Developer command catalogue review |

### ER-AUTO-002 — Source-safe verification

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | define an aggregate verification command that does not silently mutate source |
| Responsible workstream | QA / all leads; named ownership/approval process remains pending |
| Dependencies | [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-AUTO-002-01 | An authorised trial of the adopted aggregate verification command leaves source-file checksums unchanged, reports failing checks through its exit/result, and declares any isolated test/build artifacts separately. | Source-checksum and command-result verification |

### ER-AUTO-003 — Verification utilities

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate reusable scripts for env/contracts/migrations/PWA/docs/architecture checks |
| Responsible workstream | All leads / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-AUTO-003-01 | Each adopted verification utility detects its intended invalid fixture and gives an actionable failure; a valid control passes that check without silently repairing the source or shared database. | Utility-specific valid/invalid fixture review |

### ER-AUTO-004 — Local and CI parity

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | keep agreed local verification semantics aligned with CI |
| Responsible workstream | QA / Cloud / all leads; named ownership/approval process remains pending |
| Dependencies | [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-AUTO-004-01 | Compare adopted local verification and CI on the same revision/fixture inputs: their check definitions and pass/fail meanings agree; environment-only exclusions are documented with owners. | Local/CI check-definition and result comparison |

### ER-AUTO-005 — Operational separation

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | keep backup/restore and destructive setup distinct from ordinary source verification |
| Responsible workstream | Cloud / Data / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-AUTO-005-01 | Operational backup/restore commands require their separately authorised environment/access and cannot be invoked implicitly by ordinary source verification; the command catalogue documents their effects. | Automation dependency and operational-boundary inspection |

### ER-TEST-001 — TDD method

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | adopt Red-Green-Refactor proportionately if approved |
| Responsible workstream | QA / implementation leads; named ownership/approval process remains pending |
| Dependencies | [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-001-01 | If TDD is adopted, a representative change review retains an expected-failing test, minimal passing behaviour, behaviour-preserving refactor and relevant regression evidence tied to an approved requirement. | Red-Green-Refactor change-evidence review |

### ER-TEST-002 — Characterisation

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | characterise under-covered existing behaviour before significant refactoring |
| Responsible workstream | QA / implementation leads; named ownership/approval process remains pending |
| Dependencies | [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-002-01 | Before significant refactoring of under-covered existing behaviour, the adopted plan records characterisation of that behaviour and distinguishes existing defects from approved changed expectations. | Characterisation scope/result review |

### ER-TEST-003 — Layered isolated tests

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | define unit/integration/API-contract/E2E/regression and acceptance evidence with reproducible isolated data |
| Responsible workstream | QA / Data / Integration / Frontend; named ownership/approval process remains pending |
| Dependencies | [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-003-01 | The adopted strategy assigns unit, integration, contract, E2E, acceptance, regression and exploratory checks to appropriate isolated fixtures; it does not require shared operational data or equate present test files with passing runs. | Layered test/fixture isolation review |

### ER-TEST-004 — Financial/state/concurrency tests

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan meaningful financial/event/idempotency/booking-transition/role/transaction/migration tests |
| Responsible workstream | QA / Data / Integration; named ownership/approval process remains pending |
| Dependencies | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine), [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-004-01 | The planned financial/state cases include concurrent booking actions, replayed payment/refund events and transaction failures; each expected result specifies one authoritative effect and retained history rather than a coverage percentage. | Financial/concurrency test-case review |

### ER-TEST-005 — PWA and physical device acceptance

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan approved installation/offline/reconnect/update/storage/account-switch tests on real devices independently of USB/dev-machine connection |
| Responsible workstream | Frontend / QA / Cloud; named ownership/approval process remains pending |
| Dependencies | [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-005-01 | The adopted device plan includes installation/relaunch/offline recovery/account switching/update/storage cases on agreed physical budget Android devices over mobile data, independently of USB/dev-machine access; viewport simulation is labelled separately. | Physical-device/PWA acceptance-plan review |

### ER-TEST-006 — Accessibility/manual methods

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | retain exploratory, user acceptance, keyboard/screen-reader and physical-device methods alongside automation |
| Responsible workstream | Frontend / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-006-01 | The strategy identifies manual keyboard/screen-reader/reduced-motion and user/exploratory acceptance checks alongside suitable automated accessibility checks; results retain criterion-level failures and limits. | Accessibility/manual-method review |

### ER-TEST-007 — Recovery and deployment checks

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan isolated migration/backup/restore/deployment-smoke/rollback evidence with operational owners |
| Responsible workstream | Cloud / Data / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-TEST-007-01 | The adopted verification plan requires an isolated PostgreSQL-plus-media restoration and deployment/rollback smoke evidence with owners and expected integrity results; planning is not labelled an executed drill. | Recovery/deployment verification-plan review |

### ER-GIT-001 — Branch and commit conventions

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate and document branch/commit naming conventions preserving current practice pending agreement |
| Responsible workstream | PM / technical leads; named ownership/approval process remains pending |
| Dependencies | [DEC-012](02-requirements-clarification.md#dec-012--repository-visibility), [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-GIT-001-01 | The adopted contribution guide states branch/commit conventions and approved exceptions; proposed Conventional Commits or a package-manager change is not presented as already agreed. | Contribution convention and authority review |

### ER-GIT-002 — PR and ownership expectations

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | define reviewed PR evidence, code ownership, required reviews and conflict responsibilities |
| Responsible workstream | PM / all leads / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-GIT-002-01 | A pull-request example identifies requirement/owner, changed interfaces/migrations, verification evidence and required reviewers under the approved cross-workstream process. | PR/review ownership walkthrough |

### ER-GIT-003 — Merge/protection choice

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate merge/rebase/squash and branch protection expectations before adoption |
| Responsible workstream | Repository authority / technical leads; named ownership/approval process remains pending |
| Dependencies | [DEC-012](02-requirements-clarification.md#dec-012--repository-visibility), [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-GIT-003-01 | The guide records the actually approved merge/protection policy and responsible maintainer; absent approval remains pending rather than silently choosing squash, merge commits or rebase. | Merge/protection decision-evidence review |

### ER-GIT-004 — Ready and Done

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | define reviewed Definitions of Ready and Done for scoped engineering changes |
| Responsible workstream | PM / QA / technical leads; named ownership/approval process remains pending |
| Dependencies | [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards), [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-GIT-004-01 | Reviewed Ready/Done criteria distinguish approved requirements, reviewed contracts/dependencies, implementation evidence and acceptance; an authored draft alone cannot satisfy an implemented-feature completion criterion. | Ready/Done criterion walkthrough |

### ER-RELEASE-001 — Version and changelog conventions

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | evaluate CHANGELOG.md, Keep a Changelog and Semantic Versioning conventions |
| Responsible workstream | Cloud / PM / technical leads; named ownership/approval process remains pending |
| Dependencies | [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-RELEASE-001-01 | The adopted release record links the chosen version convention and Added/Changed/Deprecated/Removed/Fixed/Security entries to actual changes, with an unreleased area if selected; SemVer/Keep a Changelog remain evaluation choices until agreed. | Version/changelog convention review |

### ER-RELEASE-002 — Release ownership and checks

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | define staging/release/production/emergency approval and smoke verification responsibilities |
| Responsible workstream | Cloud / QA / PM / product; named ownership/approval process remains pending |
| Dependencies | [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-RELEASE-002-01 | The adopted release checklist identifies staging acceptance, approval authority, deployment/post-deployment verification, emergency route and accountable owner before a release may be declared complete. | Release-authority/checklist review |

### ER-RELEASE-003 — Compatibility and rollback

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan database/API/feature-flag/old-PWA-client compatible release and rollback |
| Responsible workstream | Cloud / Data / Integration / Frontend / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-RELEASE-003-01 | For a proposed release/rollback, the plan states compatible database and cached-client versions and how a failed deployment or PWA update recovers without unreported loss of accepted work or drafts. | Compatibility/rollback scenario review |

### ER-DOC-001 — Contribution and README guidance

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan CONTRIBUTING.md/root README maintenance and engineering conventions through authorised future work |
| Responsible workstream | System Design / all leads; named ownership/approval process remains pending |
| Dependencies | [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards), [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DOC-001-01 | The adopted README/contribution guidance identifies setup, tests, review process and owners and links to the maintained source; AGENTS.md remains excluded from the planned additions. | README/contribution-guide review |

### ER-DOC-002 — Consistent navigation and history

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | maintain requirement/rule/decision/ADR/source links and documented change history |
| Responsible workstream | System Design / QA; named ownership/approval process remains pending |
| Dependencies | [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | PARTIALLY IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DOC-002-01 | A documentation change review finds stable IDs, valid internal links and aligned decision/version statuses; historical approval evidence is retained rather than rewritten to match a recommendation. | Documentation history/navigation review |

### ER-DOC-003 — Engineering handover

| Engineering attribute | Proposed requirement |
|---|---|
| Approval / priority | PROPOSED; SHOULD — Independent proposed engineering priority; adoption pending |
| Outcome if adopted | plan maintained onboarding/operations/tooling handover with confirmed owners |
| Responsible workstream | System Design / PM / all leads; named ownership/approval process remains pending |
| Dependencies | [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership), [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards), [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) |
| Preconditions / trigger | Approved engineering adoption and isolated authorised context; proposed setup/change/review/check event |
| Alternatives / postconditions | Unsupported/failed/unapproved practice is reported explicitly; no silent source/database/provider mutation or fabricated pass |
| Current implementation | NOT IMPLEMENTED |

| Acceptance ID | Observable verification criterion | Method |
|---|---|---|
| AC-ER-DOC-003-01 | A handover recipient can locate the adopted requirements, engineering commands, release/recovery procedures and responsible/backup roles; unresolved ownership is explicitly recorded for PM resolution. | Engineering handover walkthrough |

### Candidate automation interface

These are candidates for later DEC-047 evaluation, not existing Makefile targets: `make help`, `setup`, `install`, `dev`, `up`, `down`, `logs`, `db-up`, `db-down`, `migrate`, `seed`, `lint`, `format`, `format-check`, `typecheck`, `test`, `test-unit`, `test-integration`, `test-e2e`, `test-pwa`, `coverage`, `build`, `verify`. Prefix shorthand after the first target means the same proposed `make` interface.

Setup/install/format/migration/seeding/service operations have mutating effects and must be separated from non-source-mutating verification. Isolated test/build artifacts are declared, never operational restore/shared-data changes. Candidate `scripts/verification`, `scripts/development` and `scripts/operations` organisation reuses existing conventions; operational backup/restore is not triggered by ordinary source verification. No scripts/Makefile/configuration are written.

The proposed TDD sequence is approved requirement → acceptance → expected red test/failure confirmation → minimum green behaviour → refactor preserving behaviour → relevant regression → engineering verification → review. This remains methodology adoption pending DEC-046, not evidence of application implementation or a requirement to automate every review/research/manual acceptance activity. Characterisation protects existing behaviour; exploratory, accessibility and physical-device methods remain essential.

## 21. Business Rule Dependencies

D-04 contains the sole rule definitions. Every FR references applicable rule IDs; a rule's class remains independent and is **not upgraded by linking it from a confirmed capability**. Conditional eligibility/rates/windows/exceptions remain parameters for that capability. DR/NFR references carry relevant privacy/history constraints. ER/interface-only criteria may have no distinct business rule: their project/quality source and DEC dependencies are the authority, a documented non-applicability rather than a fabricated rule.

| Rule family / concern | Requirement families / policy dependencies |
|---|---|
| AUTH / ROLE / TRUST / PRIV | Registration/account/data/identity/admin permissions; DEC-003/004/021/024/030/037 |
| VAULT / HUB / SERVICE / MEDIA | Original ownership/public permission/services/delivery/quotas; DEC-007/020/024/027/028/050 |
| MATCH / AI / JOB | Discovery and conditional generation/applications; DEC-008/009/026/029 |
| BOOK / DELIVERY | Accepted agreement, transition authority/windows/unsuccessful outcomes; DEC-014–DEC-017/028 |
| PAY / COM / REFUND / DISPUTE | Sandbox MUST, reported payment evidence, monetary policy and resolution; DEC-001/002/017–DEC-019 |
| REVIEW / EARN | Completed work, reviewer/payment evidence, history/export and refunds; DEC-017–DEC-019/024 |
| NOTIFY / ADMIN | Essential events, review/grant/oversight and operations; DEC-010/013/025/027/036/037 |
| OFFLINE / LOC / ANALYTICS | Draft/authority/privacy, regional and measurement scope; DEC-023/024/026/038–DEC-042/051 |

Direct requirement-to-rule links are authoritative in individual records; D-04's traceability matrix provides the reverse links.

## 22. Acceptance Criteria and Verification Strategy

Every material requirement has named AC criteria at its definition. Each FR has operation-specific success and failure criteria; additional proof/financial edge cases append IDs. Each external interface has separate exchange/failure criteria; other categories have a specific measurement/inspection criterion. Criteria are plans, not pass results. An activation condition or TBC target makes final acceptance pending, even when the check method is specified.

| Scenario class | Verification approach / examples |
|---|---|
| Positive/invalid inputs/permissions | Isolated fixtures, role/owner/membership matrix; FR-AUTH/HUB/BOOK/ADMIN definitions |
| Lifecycle and unsuccessful outcomes | Approved state/action policy and D-04 decision tables; reject invalid transitions, retain reasons/history |
| Replay/concurrency/unknown effects | Duplicate hire/accept/payment/refund/upload with lost acknowledgement/order conflicts; NFR-INTEGRITY |
| Provider failure | Fake/sandbox/authorised failure cases; no network provider invoked here |
| Offline/device/update | Prior successful load versus first-ever offline, low-memory/slow/mobile data, reopen/reconnect/conflict/eviction/account switch; independent physical Android evidence |
| History/financial correctness | Transaction-time rates/scope, refund corrections, simulated/genuine separation; arithmetic tests not live money |
| Privacy/recovery | Controlled data lifecycle/cross-account/export/retention/copy restoration; appropriate privacy review, not compliance certification |
| Accessibility/usability/review | Manual keyboard/screen-reader/touch/reduced-motion and product review plus appropriate automation; no arbitrary coverage percentage |

QA owns verification planning with implementation/Cloud/Data/Frontend leads. Record actual commit/environment/device/data, approved parameters, method, pass/fail/skipped/incomplete, defects and limits when authorised execution occurs. Do not rewrite test expectations to hide defects or count a test source as a pass. Independent requirements, privacy, financial-policy and technical review remain pending.

## 23. Requirements Traceability Matrix

The chain is BR → individually defined requirement → D-04 rule → DEC parameter → AC → future method. FR records supply direct sources/links and individually identified criteria; DR/NFR constrain data/quality, while ER/EI can have a justified project/engineering source without an artificial business rule. Indexes are navigation, not duplicate definitions or executed tests.

### 23.1 Original BR coverage and workstream handoff

| BR | Requirement coverage and related context; not blanket priority inheritance | Representative rule links | Future verification / owner |
|---|---|---|---|
| BR-01 | [FR-AUTH-001](#fr-auth-001--phone-registration)–[FR-AUTH-013](#fr-auth-013--verification-delivery-failure); [FR-ACCOUNT-001](#fr-account-001--account-details)–[FR-ACCOUNT-004](#fr-account-004--access-restriction-notice); [FR-PWA-001](#fr-pwa-001--installability)–[FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts)–[FR-OFFLINE-009](#fr-offline-009--background-support-fallback); [NFR-PERF-001](#nfr-perf-001--initial-usable-load)–[NFR-PERF-002](#nfr-perf-002--repeat-load-efficiency), [NFR-PERF-004](#nfr-perf-004--frontend-bundle-budget)–[NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection); [NFR-ACCESS-001](#nfr-access-001--wcag-objective)–[NFR-ACCESS-002](#nfr-access-002--touchreadabilitymotion); [NFR-LOC-003](#nfr-loc-003--regional-phonearealanguage); [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix); [DR-ACCOUNT-001](#dr-account-001--account-information); [DR-CONTACT-001](#dr-contact-001--contact-verification-information) | [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility), [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation), [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-02 | [FR-VAULT-001](#fr-vault-001--private-upload)–[FR-VAULT-007](#fr-vault-007--quota-feedback); [FR-HUB-001](#fr-hub-001--profile-creation)–[FR-HUB-009](#fr-hub-009--visibility-control); [FR-SERVICE-001](#fr-service-001--service-creation)–[FR-SERVICE-008](#fr-service-008--usage-rights); [FR-MEDIA-001](#fr-media-001--format-and-limit-validation)–[FR-MEDIA-010](#fr-media-010--videoaudio-eligibility); [DR-PROFILE-001](#dr-profile-001--creator-profile); [DR-SERVICE-001](#dr-service-001--services-and-prices); [DR-PORTFOLIO-001](#dr-portfolio-001--portfolio-samples); [DR-MEDIA-001](#dr-media-001--private-originals) | [RULE-VAULT-001](04-business-rules.md#rule-vault-001--original-ownership), [RULE-ROLE-001](04-business-rules.md#rule-role-001--resource-ownership), [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-03 | [FR-MATCH-001](#fr-match-001--creator-search)–[FR-MATCH-009](#fr-match-009--no-results-guidance); [FR-JOB-001](#fr-job-001--job-creation)–[FR-JOB-010](#fr-job-010--unsuccessful-hire-recovery) | [RULE-MATCH-001](04-business-rules.md#rule-match-001--eligible-public-discovery), [RULE-SERVICE-004](04-business-rules.md#rule-service-004--geographical-eligibility), [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-04 | [FR-MATCH-005](#fr-match-005--relevant-recommendations), [FR-MATCH-006](#fr-match-006--recommendation-explanations); [FR-MATCH-007](#fr-match-007--no-ai-ranking) is a proposed supporting mechanism, not mandatory AI/Studio scope | [RULE-MATCH-002](04-business-rules.md#rule-match-002--explain-relevant-suggestions) | Relevant/explained candidate fixtures; Integration/Frontend/QA and product review |
| BR-05 | [FR-BOOK-001](#fr-book-001--direct-service-request)–[FR-BOOK-018](#fr-book-018--action-permissions); [FR-DELIVERY-001](#fr-delivery-001--deliverable-submission)–[FR-DELIVERY-010](#fr-delivery-010--completion-outcome); [FR-NOTIFY-001](#fr-notify-001--essential-event-notification)–[FR-NOTIFY-008](#fr-notify-008--browser-push-option); [NFR-PERF-003](#nfr-perf-003--api-responsiveness); [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload); [NFR-RELIABILITY-001](#nfr-reliability-001--recoverable-failures)–[NFR-RELIABILITY-002](#nfr-reliability-002--bounded-retry); [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history)–[NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety); [DR-MEMBER-001](#dr-member-001--business-memberships); [DR-BOOK-001](#dr-book-001--booking-record)–[DR-BOOK-003](#dr-book-003--booking-history); [DR-DELIVERY-001](#dr-delivery-001--delivery-versions); [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information) | [RULE-BOOK-001](04-business-rules.md#rule-book-001--booking-eligibility), [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-JOB-003](04-business-rules.md#rule-job-003--hiring-authority) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-06 | [FR-PAY-001](#fr-pay-001--sandbox-initiation)–[FR-PAY-014](#fr-pay-014--sandbox-commission-configuration); [FR-REFUND-001](#fr-refund-001--refund-request)–[FR-REFUND-008](#fr-refund-008--refund-history-access); [NFR-LOC-001](#nfr-loc-001--money-representation); [DR-PAY-001](#dr-pay-001--payment-event-information); [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-REFUND-001](#dr-refund-001--refund-requestdecisionoutcome) | [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence), [RULE-PAY-003](04-business-rules.md#rule-pay-003--approval-linked-sandbox-release) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-07 | [FR-REVIEW-001](#fr-review-001--completed-booking-eligibility)–[FR-REVIEW-007](#fr-review-007--dispute-and-refund-effects); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses) | [RULE-REVIEW-001](04-business-rules.md#rule-review-001--completed-work-eligibility), [RULE-REVIEW-002](04-business-rules.md#rule-review-002--reviewer-policy), [RULE-REVIEW-003](04-business-rules.md#rule-review-003--uniqueness) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-08 | [FR-DISPUTE-001](#fr-dispute-001--dispute-submission)–[FR-DISPUTE-008](#fr-dispute-008--dispute-closure-history); [DR-DISPUTE-001](#dr-dispute-001--dispute-cases); [DR-EVIDENCE-001](#dr-evidence-001--disputereport-evidence) | [RULE-DISPUTE-001](04-business-rules.md#rule-dispute-001--dispute-eligibility), [RULE-DISPUTE-002](04-business-rules.md#rule-dispute-002--evidence-ownership-and-access), [RULE-DISPUTE-003](04-business-rules.md#rule-dispute-003--impartial-review) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-09 | [FR-TRUST-001](#fr-trust-001--verification-initiation)–[FR-TRUST-011](#fr-trust-011--informal-business-route); [DR-TRUST-001](#dr-trust-001--verification-outcomes); [DR-BUSINESS-001](#dr-business-001--business-representation) | [RULE-TRUST-001](04-business-rules.md#rule-trust-001--verification-capability), [RULE-ROLE-002](04-business-rules.md#rule-role-002--business-membership), [RULE-TRUST-005](04-business-rules.md#rule-trust-005--informal-business-evidence) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-10 | [FR-ADMIN-001](#fr-admin-001--verification-queue)–[FR-ADMIN-008](#fr-admin-008--privilege-removal); [FR-REPORT-001](#fr-report-001--profile-and-media-report)–[FR-REPORT-005](#fr-report-005--reported-review-routing); [NFR-SEC-007](#nfr-sec-007--administrative-auditability); [DR-ADMIN-001](#dr-admin-001--administrative-activity-evidence) | [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants), [RULE-TRUST-006](04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission), [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-11 | [FR-EARN-001](#fr-earn-001--completed-paid-work-record)–[FR-EARN-009](#fr-earn-009--no-eligible-earnings) | [RULE-EARN-001](04-business-rules.md#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-002](04-business-rules.md#rule-earn-002--simulated-separation), [RULE-EARN-003](04-business-rules.md#rule-earn-003--evidence-labels) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-12 | [FR-NOTIFY-007](#fr-notify-007--whatsapp-option) | [RULE-NOTIFY-005](04-business-rules.md#rule-notify-005--optional-channels) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-13 | [FR-ANALYTICS-001](#fr-analytics-001--booking-measures)–[FR-ANALYTICS-007](#fr-analytics-007--demo-exclusion); [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information) | [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-004](04-business-rules.md#rule-analytics-004--reporting-periods), [RULE-ANALYTICS-003](04-business-rules.md#rule-analytics-003--aggregate-privacy) | Named criteria/methods at each definition; relevant family workstreams and QA review |
| BR-14 | [FR-DATA-001](#fr-data-001--personal-data-access-request)–[FR-DATA-005](#fr-data-005--retention-execution); [FR-STUDIO-001](#fr-studio-001--business-brief-draft)–[FR-STUDIO-007](#fr-studio-007--provider-usage-boundary); [NFR-SEC-001](#nfr-sec-001--private-authentication-boundary)–[NFR-SEC-003](#nfr-sec-003--credentialsession-protection), [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging)–[NFR-SEC-006](#nfr-sec-006--input-and-file-validation); [NFR-PRIV-001](#nfr-priv-001--purposeminimisation)–[NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy); [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups); [NFR-OBS-001](#nfr-obs-001--structured-correlation); [DR-ROLE-001](#dr-role-001--roles-and-grants); [DR-TRUST-002](#dr-trust-002--conditional-verification-evidence); [DR-CONSENT-001](#dr-consent-001--permissionsnotices-records); [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information) | [RULE-PRIV-001](04-business-rules.md#rule-priv-001--purpose-and-minimisation), [RULE-PRIV-002](04-business-rules.md#rule-priv-002--user-accesscorrectionexport), [RULE-PRIV-007](04-business-rules.md#rule-priv-007--account-closure) | Named criteria/methods at each definition; relevant family workstreams and QA review |

Matrix ranges include related optional context, not a claim that every linked capability inherits the parent priority. In particular FR-VAULT-005 is PROPOSED/COULD under DEC-007; direct-recording FR-PAY-010/011 is CONDITIONAL/proposed SHOULD under DEC-001/019 and does not derive from BR-06. BR-14 and truth/ownership safeguards bind enabled capabilities even where their inclusion is conditional. BR-04 now has explicit relevance/explanation coverage. All original BR priorities remain unchanged.

### 23.2 Original audit findings

| Finding / severity | Requirements | Business rules | Treatment / remaining gap |
|---|---|---|---|
| AUD-001 — Phone-first registration is absent; HIGH | [FR-AUTH-001](#fr-auth-001--phone-registration) | [RULE-AUTH-001](04-business-rules.md#rule-auth-001--registration-eligibility) | Addressed by phone-registration requirement; implementation/real delivery still missing. |
| AUD-002 — Ordinary onboarding depends on undelivered contact codes; CRITICAL | [FR-AUTH-013](#fr-auth-013--verification-delivery-failure), [FR-NOTIFY-002](#fr-notify-002--contact-verification-notification) | [RULE-AUTH-002](04-business-rules.md#rule-auth-002--verification-challenge-validity), [RULE-NOTIFY-003](04-business-rules.md#rule-notify-003--delivery-truth) | Delivery/interface truth and failures specified; provider/budget and engineering verification pending. |
| AUD-003 — Unsuccessful bookings have no supported resolution path; CRITICAL | [FR-BOOK-004](#fr-book-004--creator-decline), [FR-BOOK-012](#fr-book-012--cancellation), [FR-BOOK-013](#fr-book-013--expiration), [FR-BOOK-014](#fr-book-014--no-show-reporting), [FR-DISPUTE-001](#fr-dispute-001--dispute-submission) | [RULE-BOOK-002](04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-009](04-business-rules.md#rule-book-009--stage-dependent-cancellation), [RULE-DISPUTE-001](04-business-rules.md#rule-dispute-001--dispute-eligibility) | Mandatory exception capabilities specified; policy parameters open; later workflow/state design and execution required. |
| AUD-004 — Payment simulation is not the required sandbox lifecycle; HIGH | [FR-PAY-001](#fr-pay-001--sandbox-initiation), [FR-PAY-003](#fr-pay-003--sandbox-held-status), [FR-PAY-005](#fr-pay-005--payment-failure), [FR-PAY-006](#fr-pay-006--approval-linked-release), [FR-REFUND-003](#fr-refund-003--full-sandbox-refund) | [RULE-PAY-001](04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-REFUND-005](04-business-rules.md#rule-refund-005--failed-refund-truth) | Sandbox lifecycle specified independently of direct recording; no provider selected or implementation fixed. |
| AUD-005 — Sensitive evidence retention and consent claims are incomplete; CRITICAL | [FR-TRUST-009](#fr-trust-009--pending-evidence-handling), [FR-DATA-005](#fr-data-005--retention-execution), [NFR-PRIV-003](#nfr-priv-003--retentiondeletion) | [RULE-TRUST-004](04-business-rules.md#rule-trust-004--pending-evidence-lifecycle), [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy) | Privacy/evidence/lifecycle requirements; approved per-category policy and privacy review still pending. |
| AUD-006 — No demonstrated database-and-file recovery process; HIGH | [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups), [NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) | [RULE-PRIV-003](04-business-rules.md#rule-priv-003--retention-policy) | Recovery requirement; deferred operational design/drill evidence, PostgreSQL/media scope not implemented. |
| AUD-007 — Historical financial projections are not stable financial records; HIGH | [FR-EARN-008](#fr-earn-008--historical-integrity), [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history) | [RULE-COM-001](04-business-rules.md#rule-com-001--historical-commission-version), [RULE-EARN-004](04-business-rules.md#rule-earn-004--historical-preservation) | History requirements/rules; actual rate/evidence/correction policy and implementation remain open. |
| AUD-008 — Campaign restart loses attribution and bonus totals; MEDIUM | [FR-EARN-002](#fr-earn-002--simulated-separation) | [RULE-COM-002](04-business-rules.md#rule-com-002--sandbox-configuration) | Campaign persistence is deferred to later architecture/engineering if activated; no campaign feature requirement manufactured. Normal pilot excludes unapproved bonus/mentor assumptions. |
| AUD-009 — Administration cannot operate core exception workflows; HIGH | [FR-ADMIN-002](#fr-admin-002--booking-oversight), [FR-ADMIN-003](#fr-admin-003--refund-oversight), [FR-DISPUTE-004](#fr-dispute-004--review-assignment) | [RULE-ADMIN-001](04-business-rules.md#rule-admin-001--administrative-least-privilege), [RULE-ROLE-003](04-business-rules.md#rule-role-003--privileged-capability-grants) | Oversight and scoped intervention specified; BR-08 independent of BR-10 minimum/priority and later staff provisioning. |
| AUD-010 — Related writes and uploads lack complete coordination; HIGH | [FR-BOOK-015](#fr-book-015--concurrent-transitions), [FR-MEDIA-006](#fr-media-006--interrupted-upload-recovery), [NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety) | [RULE-BOOK-006](04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions), [RULE-PAY-004](04-business-rules.md#rule-pay-004--idempotent-financial-events) | Consistency outcomes specified; transaction/coordination architecture and fault/concurrency verification deferred to authorised phases. |
| AUD-011 — Some product copy exceeds implementation; MEDIUM | [FR-EARN-002](#fr-earn-002--simulated-separation), [FR-EARN-003](#fr-earn-003--direct-payment-labels), [FR-TRUST-005](#fr-trust-005--verification-status) | [RULE-PAY-002](04-business-rules.md#rule-pay-002--payment-evidence-independence), [RULE-EARN-003](04-business-rules.md#rule-earn-003--evidence-labels), [RULE-TRUST-002](04-business-rules.md#rule-trust-002--identity-is-not-quality) | Honest labels/assurance boundaries specified; old copy remains unchanged and later content verification needed. |
| AUD-012 — Mobile navigation and accessibility need task verification; MEDIUM | [NFR-ACCESS-001](#nfr-access-001--wcag-objective), [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix) | No separate business rule; quality/review/verification source | Accessibility/mobile task requirements and methods; actual physical/browser/manual verification deferred, no claim of WCAG pass. |
| AUD-013 — Declared hosting requires budget and location decisions; MEDIUM | [NFR-COST-001](#nfr-cost-001--budget-controlled-operations), [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) | [RULE-PRIV-006](04-business-rules.md#rule-priv-006--processors-and-location) | Budget/location constraints and review; actual prices/resources/hosting decisions remain unverified. |
| AUD-014 — Product and architecture documentation conflict; LOW | [ER-DOC-001](#er-doc-001--contribution-and-readme-guidance), [ER-DOC-002](#er-doc-002--consistent-navigation-and-history) | No separate business rule; quality/review/verification source | Documentation consistency/change control and preserved conflicts; no old documentation rewritten; policy responses still required. |
| AUD-015 — Acceptance evidence is incomplete despite useful test sources; MEDIUM | [ER-TEST-003](#er-test-003--layered-isolated-tests), [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance), [ER-TEST-007](#er-test-007--recovery-and-deployment-checks) | No separate business rule; quality/review/verification source | Deferred to engineering verification; criteria/plans do not supply pass results. No business vote needed to fabricate acceptance. |
| AUD-016 — Direct-booking deliverable detail is not snapshotted; HIGH | [FR-BOOK-007](#fr-book-007--agreement-snapshot), [FR-BOOK-008](#fr-book-008--agreement-content) | [RULE-BOOK-003](04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](04-business-rules.md#rule-book-004--agreement-content) | Exact deliverable/agreement preservation requirement; accepted content/version details DEC-028 pending; no snapshot/schema implemented. |
| AUD-017 — Media limits and export cost are unvalidated for target services; MEDIUM | [FR-MEDIA-001](#fr-media-001--format-and-limit-validation), [FR-MEDIA-003](#fr-media-003--data-light-previews), [NFR-PERF-005](#nfr-perf-005--image-and-bandwidth-delivery) | [RULE-MEDIA-001](04-business-rules.md#rule-media-001--formats-and-quotas), [RULE-MEDIA-003](04-business-rules.md#rule-media-003--upload-recovery) | Media/limits/data measurement requirements; representative samples/quotas/cost/physical acceptance still needed. |
| AUD-018 — Pilot learning metrics are not implemented; MEDIUM | [FR-ANALYTICS-001](#fr-analytics-001--booking-measures), [FR-ANALYTICS-006](#fr-analytics-006--aggregated-reporting), [FR-ANALYTICS-007](#fr-analytics-007--demo-exclusion) | [RULE-ANALYTICS-001](04-business-rules.md#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-002](04-business-rules.md#rule-analytics-002--demo-exclusion) | Conditional analytics with definitions/privacy/demo exclusion; priority elevation and measurement not confirmed. |
| AUD-019 — Reusable modular and honesty controls exist; INFORMATIONAL | [FR-VAULT-005](#fr-vault-005--fingerprint-check), [ER-TEST-002](#er-test-002--characterisation) | [RULE-VAULT-002](04-business-rules.md#rule-vault-002--original-integrity), [RULE-VAULT-005](04-business-rules.md#rule-vault-005--fingerprint-meaning) | Existing strength to preserve through reuse/characterisation; no replacement requirement fabricated. |
| AUD-020 — Excluded features lack complete pilot isolation switches; MEDIUM | [FR-VAULT-001](#fr-vault-001--private-upload), [FR-JOB-001](#fr-job-001--job-creation) | [RULE-JOB-001](04-business-rules.md#rule-job-001--job-scope-guard) | Scope guards/shared dependency preservation; detailed isolation mechanisms belong to later architecture, no deletion recommendation. |
| AUD-021 — AI/data/cost and advisory approval semantics remain open; MEDIUM | [FR-STUDIO-007](#fr-studio-007--provider-usage-boundary), [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) | [RULE-AI-001](04-business-rules.md#rule-ai-001--human-content-approval), [RULE-AI-003](04-business-rules.md#rule-ai-003--no-ai-financial-authority), [RULE-AI-004](04-business-rules.md#rule-ai-004--permitted-provider-sharing) | Sharing/approval/cost/fallback guardrails; privacy/provider review and advisory-versus-approved interpretation pending. |

All 21 findings/severities are preserved. Specification is not defect closure. AUD-005 remains under mandatory BR-14 irrespective of verification priority; AUD-009 operational resolution remains relevant irrespective of BR-10 dashboard priority.

### 23.3 Planned ADR dependencies

| ADR / topic | Requirements informing future design | Decision/document boundary |
|---|---|---|
| ADR-001 — Application Architecture | [FR-BOOK-007](#fr-book-007--agreement-snapshot), [NFR-MAINT-001](#nfr-maint-001--proportional-reusable-design) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-002 — Backend Framework | [ER-DEV-002](#er-dev-002--runtimepackagelock-consistency), [NFR-PERF-003](#nfr-perf-003--api-responsiveness) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-003 — Database Engine | [NFR-INTEGRITY-001](#nfr-integrity-001--approved-relational-engine), [ER-DEV-004](#er-dev-004--local-postgresql-evaluation), [DR-BOOK-002](#dr-book-002--agreement-versions) | PostgreSQL engine confirmed; formal ADR/version/access/hosting/migration/recovery design pending |
| ADR-004 — File Storage | [FR-VAULT-002](#fr-vault-002--original-preservation), [FR-MEDIA-003](#fr-media-003--data-light-previews), [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-005 — Payment Integration | [FR-PAY-001](#fr-pay-001--sandbox-initiation), [FR-REFUND-003](#fr-refund-003--full-sandbox-refund), [FR-EARN-001](#fr-earn-001--completed-paid-work-record) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-006 — Identity Verification | [FR-TRUST-001](#fr-trust-001--verification-initiation), [FR-TRUST-010](#fr-trust-010--outcome-only-identity-option), [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-007 — Notification Delivery | [FR-NOTIFY-001](#fr-notify-001--essential-event-notification), [FR-NOTIFY-002](#fr-notify-002--contact-verification-notification) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-008 — Background Processing | [NFR-RELIABILITY-003](#nfr-reliability-003--background-work-accountability), [FR-NOTIFY-004](#fr-notify-004--retry-and-escalation) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-009 — Hosting and Environments | [NFR-COST-001](#nfr-cost-001--budget-controlled-operations), [NFR-AVAIL-001](#nfr-avail-001--working-hours-availability), [ER-RELEASE-002](#er-release-002--release-ownership-and-checks) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-010 — Authentication Strategy | [FR-AUTH-001](#fr-auth-001--phone-registration), [FR-ACCOUNT-003](#fr-account-003--session-revocation), [NFR-SEC-004](#nfr-sec-004--administrative-mfa) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-011 — Observability | [NFR-OBS-001](#nfr-obs-001--structured-correlation), [NFR-OBS-002](#nfr-obs-002--healthreadinessavailability), [NFR-OBS-003](#nfr-obs-003--operational-failure-visibility) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-012 — Backup and Recovery | [NFR-RECOVERY-001](#nfr-recovery-001--recovery-objectives), [NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-013 — PWA Architecture | [FR-PWA-001](#fr-pwa-001--installability), [FR-PWA-005](#fr-pwa-005--user-controlled-activation) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-014 — Offline Storage and Synchronisation | [FR-OFFLINE-003](#fr-offline-003--reconnection-review), [FR-OFFLINE-004](#fr-offline-004--conflict-handling), [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-015 — Development Environment and Docker | [ER-DEV-003](#er-dev-003--supported-host-workflows), [ER-DEV-004](#er-dev-004--local-postgresql-evaluation) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-016 — Testing Methodology and TDD | [ER-TEST-001](#er-test-001--tdd-method), [ER-TEST-002](#er-test-002--characterisation), [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-017 — Build Automation and Verification | [ER-AUTO-001](#er-auto-001--common-command-interface), [ER-AUTO-002](#er-auto-002--source-safe-verification), [ER-AUTO-004](#er-auto-004--local-and-ci-parity) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |
| ADR-018 — Media Processing and Delivery | [FR-MEDIA-003](#fr-media-003--data-light-previews), [FR-MEDIA-006](#fr-media-006--interrupted-upload-recovery), [FR-MEDIA-010](#fr-media-010--videoaudio-eligibility) | Formal ADR NOT STARTED; relevant policy/technical evaluation in D-02 remains pending |

Roadmap trace: this draft supports SD-02-009–SD-02-016 and SD-02-020–SD-02-022 authoring outputs. SD-02-017–SD-02-019 elicitation, SD-02-023 response reconciliation and SD-02-024 submission/review remain separate activities; no completed checkpoint is assumed before the final roadmap assessment.

No ADR/provider choice/target architecture is produced here. Elective leads review their design/operational responsibilities; System Design coordinates consistency rather than selecting technology unilaterally.

## 24. Outstanding Decisions and Conditional Requirements

[D-02](02-requirements-clarification.md) remains the full clarification register: 51 records, one engine-only approval, 37 pending stakeholder decisions and 13 technical evaluations. Appendix D maps every record, including governance/priority choices that create no separate product function. It does not repeat the decision questions or record fabricated responses.

Commission/rounding/collection, windows/revisions, refunds/appeals, genuine paid evidence, identity/provider/manual handling, staff grants, media limits, offline conflict/privacy, device matrix, budgets/hosting/recovery targets, engineering methods and analytics remain pending. Each record identifies relevant parameters; confirmed capability does not approve these details.

| Potential conflict | Consistent position in D-03/D-04 | Pending authority |
|---|---|---|
| BR-06 sandbox / direct records | Sandbox MUST retained; direct recording supplementary/conditional and live platform processing excluded | DEC-001 |
| BR-09 priority / identity model | SHOULD remains; proposed MUST/no-document approach not approved; BR-14 privacy independent | DEC-003/004/024 |
| BR-10 dashboard / BR-08 resolution | SHOULD/basic MUST elevation pending; unsuccessful resolution still mandatory regardless of dashboard scope | DEC-005/013/017 |
| BR-13 analytics priority | COULD remains; proposed SHOULD/definitions require confirmation | DEC-006/023 |
| SQLite / PostgreSQL | SQLite AS-IS; PostgreSQL target engine only approved; no migration/ORM/provider selected | DEC-044 |
| Manual documents / outcome-only assurance | Current uploads evidenced; no-document objective proposed; permission/lifecycle/reviewer controls remain required | DEC-003/024/030 |
| Live service / accepted agreement | Accepted historical scope/price preserved; exact content/amendment rule proposed, not mutable service reference | DEC-028; AUD-016 |
| Booking approval / actual payment | Work completion is not provider payment confirmation or proof of genuine paid earnings | DEC-001/019 |
| Simulated / genuine earnings | Sandbox/simulation excluded from genuine statements; status/provenance never hidden | DEC-019 |
| Direct acknowledgement / independent proof | Party response not provider verification or certified proof of income | DEC-001/019 |
| Timeout / financial release | 24h/72h/24h durations are unconfirmed proposals; no automatic approval/release from silence | DEC-014/015 |
| External refund / money reversal | Record an external reported refund only if adopted; Rebook cannot reverse that outside transfer | DEC-001/018 |
| Identity / creative quality | Assurance does not certify talent/authorship; moderation gates separate | DEC-027 |
| Implemented jobs / intended MVP | Conditional inclusion; no deletion or automatic pilot activation | DEC-009 |
| Standalone Vault / shared assets | UI scope conditional; essential originals/consent/delivery/export dependencies preserved | DEC-007 |
| Studio / creative matching | Optional Studio does not remove mandatory BR-04 explanations/discovery | DEC-008/029 |
| PWA / mobile MUST | PWA/offline proposed, normal browser retained; no new BR or native-app scope | DEC-038–DEC-042 |
| Engineering / technology approvals | TDD/Make/Docker/ORM/Git/release adoption pending; engine approval does not approve them | DEC-043–DEC-049 |

These drafts reconcile wording and authority; they do not answer unresolved business questions. TBC targets have measurement/owner/decision context but cannot be declared passing or binding thresholds.

## 25. Pilot Scope and Exclusions

| Scope | Approval/priority treatment |
|---|---|
| Core BRs | Original MUST/SHOULD/COULD preserved; proposed elevations unconfirmed |
| Live platform payment processing | DEFERRED / WONT FOR THIS PILOT; explicit exclusion, sandbox still MUST |
| Multiple townships, native apps, Academy | DEFERRED / WONT FOR THIS PILOT; explicit exclusions, existing code not deleted |
| Campaign/cashier redemption and mentored bookings | Not currently required; existing context preserved, explicit applicability decision before use; no fabricated approved deferral |
| Standalone Vault, Studio, public jobs | CONDITIONAL DEC-007/008/009; shared assets and mandatory matching remain |
| PWA/offline/push | PROPOSED/CONDITIONAL supporting priorities, no automatic new mandatory Gate 1 deliverable |
| Direct-payment recording/commission changes | CONDITIONAL/PROPOSED DEC-001/002/019, not a live payment service |
| Video/audio hosting and extra languages | CONDITIONAL scope/cost/accessibility decision; not assumed affordable or approved |

## 26. Requirements Review and Change Control

Product/founders/PM, privacy/operator and elective-lead review remains pending DEC-035. Author consistency checks are not independent human review or stakeholder acceptance. Record actual reviewer/authority/date/evidence, accepted scope/conditions, unresolved parameters and effects on BR/requirement/RULE/DEC/ADR/AC before formal baselining.

Preserve stable IDs and historical audit results. Approved changes revise authoritative definitions and criteria through authorised work, rather than rewriting tests or claims to hide defects. Questions attach to existing DEC IDs; no new original BR/DEC is allocated. D-01/D-02/root product/design documents remain unchanged.

## 27. Completion and Approval Criteria

Drafting is complete when both authorised specifications contain required coverage, unique definitions/criteria, resolvable bidirectional references, evidence/classification distinctions, correct illustrative arithmetic and reviewed document integrity, followed by roadmap maintenance. This does not mean approved requirements or implemented functionality.

Formal acceptance still needs stakeholder/technical/privacy review, actual decisions/targets or explicitly accepted conditions and workstream handoffs. Phase 2 remains IN PROGRESS. Phases 3–10 are NOT STARTED; no diagrams, schemas, ADRs, contracts or implementation are created here.

## Appendix A — Functional Requirements Index

Each link resolves to one authoritative record; Original AC-<ID>-01/02 remain defined there; additional criteria append IDs without renumbering. Counts use definitions, not index repetitions.

| Requirement | Title | Approval | Priority | Static implementation |
|---|---|---|---|---|
| [FR-AUTH-001](#fr-auth-001--phone-registration) | Phone registration | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-AUTH-002](#fr-auth-002--contact-challenge-issue) | Contact challenge issue | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-AUTH-003](#fr-auth-003--contact-verification) | Contact verification | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-AUTH-004](#fr-auth-004--email-registration-option) | Email registration option | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-AUTH-005](#fr-auth-005--google-authentication-option) | Google authentication option | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-AUTH-006](#fr-auth-006--login) | Login | PROPOSED | MUST | IMPLEMENTED |
| [FR-AUTH-007](#fr-auth-007--logout) | Logout | CONFIRMED | MUST | IMPLEMENTED |
| [FR-AUTH-008](#fr-auth-008--session-expiry) | Session expiry | PROPOSED | MUST | IMPLEMENTED |
| [FR-AUTH-009](#fr-auth-009--duplicate-account-conflicts) | Duplicate account conflicts | CONDITIONAL | MUST | PARTIALLY IMPLEMENTED |
| [FR-AUTH-010](#fr-auth-010--recovery-request) | Recovery request | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-AUTH-011](#fr-auth-011--recovery-completion) | Recovery completion | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-AUTH-012](#fr-auth-012--registration-restrictions) | Registration restrictions | CONDITIONAL | MUST | PARTIALLY IMPLEMENTED |
| [FR-AUTH-013](#fr-auth-013--verification-delivery-failure) | Verification delivery failure | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-ACCOUNT-001](#fr-account-001--account-details) | Account details | CONFIRMED | MUST | IMPLEMENTED |
| [FR-ACCOUNT-002](#fr-account-002--contact-replacement) | Contact replacement | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-ACCOUNT-003](#fr-account-003--session-revocation) | Session revocation | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice) | Access restriction notice | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-DATA-001](#fr-data-001--personal-data-access-request) | Personal data access request | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-DATA-002](#fr-data-002--personal-data-correction-request) | Personal data correction request | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DATA-003](#fr-data-003--personal-data-export) | Personal data export | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-DATA-004](#fr-data-004--account-closure-request) | Account closure request | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-DATA-005](#fr-data-005--retention-execution) | Retention execution | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-TRUST-001](#fr-trust-001--verification-initiation) | Verification initiation | CONFIRMED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-TRUST-002](#fr-trust-002--business-manager-assurance) | Business manager assurance | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-TRUST-003](#fr-trust-003--business-verification) | Business verification | CONDITIONAL | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-TRUST-004](#fr-trust-004--verification-submission) | Verification submission | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-TRUST-005](#fr-trust-005--verification-status) | Verification status | CONFIRMED | SHOULD | IMPLEMENTED |
| [FR-TRUST-006](#fr-trust-006--verification-approval) | Verification approval | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-TRUST-007](#fr-trust-007--verification-rejection) | Verification rejection | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-TRUST-008](#fr-trust-008--resubmission) | Resubmission | CONDITIONAL | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-TRUST-009](#fr-trust-009--pending-evidence-handling) | Pending evidence handling | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-TRUST-010](#fr-trust-010--outcome-only-identity-option) | Outcome-only identity option | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-TRUST-011](#fr-trust-011--informal-business-route) | Informal business route | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-VAULT-001](#fr-vault-001--private-upload) | Private upload | CONFIRMED | MUST | IMPLEMENTED |
| [FR-VAULT-002](#fr-vault-002--original-preservation) | Original preservation | CONFIRMED | MUST | IMPLEMENTED |
| [FR-VAULT-003](#fr-vault-003--owned-download) | Owned download | CONFIRMED | MUST | IMPLEMENTED |
| [FR-VAULT-004](#fr-vault-004--asset-export) | Asset export | CONFIRMED | MUST | IMPLEMENTED |
| [FR-VAULT-005](#fr-vault-005--fingerprint-check) | Fingerprint check | PROPOSED | COULD | IMPLEMENTED |
| [FR-VAULT-006](#fr-vault-006--asset-deletion) | Asset deletion | CONDITIONAL | MUST | PARTIALLY IMPLEMENTED |
| [FR-VAULT-007](#fr-vault-007--quota-feedback) | Quota feedback | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-HUB-001](#fr-hub-001--profile-creation) | Profile creation | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-002](#fr-hub-002--profile-editing) | Profile editing | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-003](#fr-hub-003--portfolio-management) | Portfolio management | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-HUB-004](#fr-hub-004--publication-permission) | Publication permission | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-005](#fr-hub-005--public-derivative) | Public derivative | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-006](#fr-hub-006--unpublishing) | Unpublishing | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-007](#fr-hub-007--public-profile-view) | Public profile view | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-008](#fr-hub-008--reputation-display) | Reputation display | CONFIRMED | MUST | IMPLEMENTED |
| [FR-HUB-009](#fr-hub-009--visibility-control) | Visibility control | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-SERVICE-001](#fr-service-001--service-creation) | Service creation | CONFIRMED | MUST | IMPLEMENTED |
| [FR-SERVICE-002](#fr-service-002--service-editing) | Service editing | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-SERVICE-003](#fr-service-003--service-publication) | Service publication | CONDITIONAL | MUST | IMPLEMENTED |
| [FR-SERVICE-004](#fr-service-004--service-availability) | Service availability | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-SERVICE-005](#fr-service-005--human-set-price) | Human-set price | CONFIRMED | MUST | IMPLEMENTED |
| [FR-SERVICE-006](#fr-service-006--service-category) | Service category | CONFIRMED | MUST | IMPLEMENTED |
| [FR-SERVICE-007](#fr-service-007--service-areas) | Service areas | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-SERVICE-008](#fr-service-008--usage-rights) | Usage rights | CONFIRMED | SHOULD | IMPLEMENTED |
| [FR-STUDIO-001](#fr-studio-001--business-brief-draft) | Business brief draft | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-STUDIO-002](#fr-studio-002--creative-planning) | Creative planning | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-STUDIO-003](#fr-studio-003--content-drafting) | Content drafting | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-STUDIO-004](#fr-studio-004--draft-editing-and-rejection) | Draft editing and rejection | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-STUDIO-005](#fr-studio-005--human-approval) | Human approval | CONFIRMED | MUST | IMPLEMENTED |
| [FR-STUDIO-006](#fr-studio-006--ai-fallback) | AI fallback | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-STUDIO-007](#fr-studio-007--provider-usage-boundary) | Provider usage boundary | CONDITIONAL | COULD | PARTIALLY IMPLEMENTED |
| [FR-MATCH-001](#fr-match-001--creator-search) | Creator search | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MATCH-002](#fr-match-002--category-discovery) | Category discovery | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MATCH-003](#fr-match-003--geographic-discovery) | Geographic discovery | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-MATCH-004](#fr-match-004--business-need-description) | Business need description | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MATCH-005](#fr-match-005--relevant-recommendations) | Relevant recommendations | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MATCH-006](#fr-match-006--recommendation-explanations) | Recommendation explanations | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MATCH-007](#fr-match-007--no-ai-ranking) | No-AI ranking | PROPOSED | SHOULD | IMPLEMENTED |
| [FR-MATCH-008](#fr-match-008--unavailable-candidate-handling) | Unavailable candidate handling | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-MATCH-009](#fr-match-009--no-results-guidance) | No-results guidance | CONFIRMED | MUST | IMPLEMENTED |
| [FR-JOB-001](#fr-job-001--job-creation) | Job creation | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-002](#fr-job-002--job-publication) | Job publication | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-003](#fr-job-003--application-submission) | Application submission | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-004](#fr-job-004--application-withdrawal) | Application withdrawal | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-005](#fr-job-005--shortlisting) | Shortlisting | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-006](#fr-job-006--invitations) | Invitations | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-007](#fr-job-007--hiring) | Hiring | CONDITIONAL | COULD | PARTIALLY IMPLEMENTED |
| [FR-JOB-008](#fr-job-008--application-declining) | Application declining | CONDITIONAL | COULD | PARTIALLY IMPLEMENTED |
| [FR-JOB-009](#fr-job-009--job-closure) | Job closure | CONDITIONAL | COULD | IMPLEMENTED |
| [FR-JOB-010](#fr-job-010--unsuccessful-hire-recovery) | Unsuccessful hire recovery | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-BOOK-001](#fr-book-001--direct-service-request) | Direct service request | CONFIRMED | MUST | IMPLEMENTED |
| [FR-BOOK-002](#fr-book-002--conditional-job-request) | Conditional job request | CONDITIONAL | COULD | PARTIALLY IMPLEMENTED |
| [FR-BOOK-003](#fr-book-003--creator-acceptance) | Creator acceptance | CONFIRMED | MUST | IMPLEMENTED |
| [FR-BOOK-004](#fr-book-004--creator-decline) | Creator decline | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-BOOK-005](#fr-book-005--booking-confirmation) | Booking confirmation | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-BOOK-006](#fr-book-006--acceptance-deadline) | Acceptance deadline | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-BOOK-007](#fr-book-007--agreement-snapshot) | Agreement snapshot | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-BOOK-008](#fr-book-008--agreement-content) | Agreement content | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-BOOK-009](#fr-book-009--agreement-amendment) | Agreement amendment | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-BOOK-010](#fr-book-010--price-consistency) | Price consistency | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-BOOK-011](#fr-book-011--booking-history) | Booking history | CONFIRMED | MUST | IMPLEMENTED |
| [FR-BOOK-012](#fr-book-012--cancellation) | Cancellation | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-BOOK-013](#fr-book-013--expiration) | Expiration | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-BOOK-014](#fr-book-014--no-show-reporting) | No-show reporting | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-BOOK-015](#fr-book-015--concurrent-transitions) | Concurrent transitions | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-BOOK-016](#fr-book-016--duplicate-requests) | Duplicate requests | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-BOOK-017](#fr-book-017--invalid-transitions) | Invalid transitions | CONFIRMED | MUST | IMPLEMENTED |
| [FR-BOOK-018](#fr-book-018--action-permissions) | Action permissions | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-001](#fr-delivery-001--deliverable-submission) | Deliverable submission | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-002](#fr-delivery-002--delivery-visibility) | Delivery visibility | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-003](#fr-delivery-003--private-deliverable-access) | Private deliverable access | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-004](#fr-delivery-004--client-approval) | Client approval | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-005](#fr-delivery-005--change-request) | Change request | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-006](#fr-delivery-006--revised-delivery) | Revised delivery | CONFIRMED | MUST | IMPLEMENTED |
| [FR-DELIVERY-007](#fr-delivery-007--revision-allowance) | Revision allowance | CONDITIONAL | MUST | PARTIALLY IMPLEMENTED |
| [FR-DELIVERY-008](#fr-delivery-008--non-response-escalation) | Non-response escalation | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-DELIVERY-009](#fr-delivery-009--disputed-delivery) | Disputed delivery | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DELIVERY-010](#fr-delivery-010--completion-outcome) | Completion outcome | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-PAY-001](#fr-pay-001--sandbox-initiation) | Sandbox initiation | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-PAY-002](#fr-pay-002--sandbox-authorisation) | Sandbox authorisation | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-PAY-003](#fr-pay-003--sandbox-held-status) | Sandbox held status | CONFIRMED | MUST | SIMULATED |
| [FR-PAY-004](#fr-pay-004--payment-confirmation) | Payment confirmation | CONFIRMED | MUST | SIMULATED |
| [FR-PAY-005](#fr-pay-005--payment-failure) | Payment failure | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-PAY-006](#fr-pay-006--approval-linked-release) | Approval-linked release | CONFIRMED | MUST | SIMULATED |
| [FR-PAY-007](#fr-pay-007--duplicate-payment-events) | Duplicate payment events | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-PAY-008](#fr-pay-008--financial-event-history) | Financial event history | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PAY-009](#fr-pay-009--reconciliation) | Reconciliation | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PAY-010](#fr-pay-010--direct-payment-report) | Direct payment report | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-PAY-011](#fr-pay-011--creator-receipt-acknowledgement) | Creator receipt acknowledgement | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-PAY-012](#fr-pay-012--commission-calculation) | Commission calculation | CONDITIONAL | SHOULD | SIMULATED |
| [FR-REFUND-001](#fr-refund-001--refund-request) | Refund request | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-REFUND-002](#fr-refund-002--refund-decision) | Refund decision | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-REFUND-003](#fr-refund-003--full-sandbox-refund) | Full sandbox refund | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-REFUND-004](#fr-refund-004--partial-sandbox-refund) | Partial sandbox refund | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-REFUND-005](#fr-refund-005--failed-refund-handling) | Failed refund handling | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-REFUND-006](#fr-refund-006--refund-event-uniqueness) | Refund event uniqueness | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-REFUND-007](#fr-refund-007--external-refund-report) | External refund report | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-REFUND-008](#fr-refund-008--refund-history-access) | Refund history access | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-DISPUTE-001](#fr-dispute-001--dispute-submission) | Dispute submission | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DISPUTE-002](#fr-dispute-002--dispute-evidence) | Dispute evidence | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DISPUTE-003](#fr-dispute-003--evidence-access-control) | Evidence access control | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DISPUTE-004](#fr-dispute-004--review-assignment) | Review assignment | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-DISPUTE-005](#fr-dispute-005--dispute-resolution) | Dispute resolution | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-DISPUTE-006](#fr-dispute-006--escalation) | Escalation | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-DISPUTE-007](#fr-dispute-007--appeal) | Appeal | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-DISPUTE-008](#fr-dispute-008--dispute-closure-history) | Dispute closure history | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-REVIEW-001](#fr-review-001--completed-booking-eligibility) | Completed-booking eligibility | CONFIRMED | MUST | IMPLEMENTED |
| [FR-REVIEW-002](#fr-review-002--reviewer-identity) | Reviewer identity | CONDITIONAL | MUST | IMPLEMENTED |
| [FR-REVIEW-003](#fr-review-003--review-submission) | Review submission | CONFIRMED | MUST | IMPLEMENTED |
| [FR-REVIEW-004](#fr-review-004--duplicate-prevention) | Duplicate prevention | CONFIRMED | MUST | IMPLEMENTED |
| [FR-REVIEW-005](#fr-review-005--creator-response) | Creator response | PROPOSED | COULD | IMPLEMENTED |
| [FR-REVIEW-006](#fr-review-006--reported-review-handling) | Reported review handling | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-REVIEW-007](#fr-review-007--dispute-and-refund-effects) | Dispute and refund effects | CONDITIONAL | MUST | NOT IMPLEMENTED |
| [FR-EARN-001](#fr-earn-001--completed-paid-work-record) | Completed paid-work record | CONFIRMED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-EARN-002](#fr-earn-002--simulated-separation) | Simulated separation | CONFIRMED | MUST | PARTIALLY IMPLEMENTED |
| [FR-EARN-003](#fr-earn-003--direct-payment-labels) | Direct-payment labels | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-EARN-004](#fr-earn-004--gross-and-fee-breakdown) | Gross and fee breakdown | PROPOSED | SHOULD | SIMULATED |
| [FR-EARN-005](#fr-earn-005--refund-adjusted-net) | Refund-adjusted net | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-EARN-006](#fr-earn-006--earnings-export) | Earnings export | CONFIRMED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-EARN-007](#fr-earn-007--shareable-record) | Shareable record | CONDITIONAL | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-EARN-008](#fr-earn-008--historical-integrity) | Historical integrity | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-EARN-009](#fr-earn-009--no-eligible-earnings) | No eligible earnings | CONFIRMED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-NOTIFY-001](#fr-notify-001--essential-event-notification) | Essential event notification | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-NOTIFY-002](#fr-notify-002--contact-verification-notification) | Contact verification notification | CONFIRMED | MUST | INTERFACE ONLY |
| [FR-NOTIFY-003](#fr-notify-003--delivery-status) | Delivery status | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-NOTIFY-004](#fr-notify-004--retry-and-escalation) | Retry and escalation | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-NOTIFY-005](#fr-notify-005--duplicate-notification-control) | Duplicate notification control | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-NOTIFY-006](#fr-notify-006--preferences) | Preferences | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-NOTIFY-007](#fr-notify-007--whatsapp-option) | WhatsApp option | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-NOTIFY-008](#fr-notify-008--browser-push-option) | Browser push option | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ADMIN-001](#fr-admin-001--verification-queue) | Verification queue | CONFIRMED | SHOULD | IMPLEMENTED |
| [FR-ADMIN-002](#fr-admin-002--booking-oversight) | Booking oversight | CONFIRMED | SHOULD | NOT IMPLEMENTED |
| [FR-ADMIN-003](#fr-admin-003--refund-oversight) | Refund oversight | CONFIRMED | SHOULD | NOT IMPLEMENTED |
| [FR-ADMIN-004](#fr-admin-004--report-oversight) | Report oversight | CONFIRMED | SHOULD | IMPLEMENTED |
| [FR-ADMIN-005](#fr-admin-005--administrative-audit-records) | Administrative audit records | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-ADMIN-006](#fr-admin-006--reviewer-assignment) | Reviewer assignment | CONDITIONAL | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-ADMIN-007](#fr-admin-007--operational-escalation) | Operational escalation | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-ADMIN-008](#fr-admin-008--privilege-removal) | Privilege removal | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-REPORT-001](#fr-report-001--profile-and-media-report) | Profile and media report | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-REPORT-002](#fr-report-002--report-evidence-access) | Report evidence access | CONFIRMED | MUST | IMPLEMENTED |
| [FR-REPORT-003](#fr-report-003--visibility-intervention) | Visibility intervention | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-REPORT-004](#fr-report-004--appeal-or-correction-route) | Appeal or correction route | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-REPORT-005](#fr-report-005--reported-review-routing) | Reported review routing | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-001](#fr-analytics-001--booking-measures) | Booking measures | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-002](#fr-analytics-002--conversion) | Conversion | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-003](#fr-analytics-003--repeat-usage) | Repeat usage | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-004](#fr-analytics-004--time-to-first-booking) | Time to first booking | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-005](#fr-analytics-005--dispute-frequency) | Dispute frequency | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-ANALYTICS-006](#fr-analytics-006--aggregated-reporting) | Aggregated reporting | CONFIRMED | MUST | NOT IMPLEMENTED |
| [FR-ANALYTICS-007](#fr-analytics-007--demo-exclusion) | Demo exclusion | PROPOSED | COULD | NOT IMPLEMENTED |
| [FR-PWA-001](#fr-pwa-001--installability) | Installability | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-002](#fr-pwa-002--install-metadata-and-icons) | Install metadata and icons | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-003](#fr-pwa-003--standalone-launch) | Standalone launch | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-004](#fr-pwa-004--application-update-detection) | Application update detection | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-005](#fr-pwa-005--user-controlled-activation) | User-controlled activation | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-006](#fr-pwa-006--offline-fallback) | Offline fallback | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-007](#fr-pwa-007--connectivity-indication) | Connectivity indication | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-008](#fr-pwa-008--cache-lifecycle) | Cache lifecycle | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-009](#fr-pwa-009--compatibility-and-degradation) | Compatibility and degradation | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup) | Storage and account cleanup | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts) | Owned text drafts | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-002](#fr-offline-002--draft-recovery) | Draft recovery | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-003](#fr-offline-003--reconnection-review) | Reconnection review | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-004](#fr-offline-004--conflict-handling) | Conflict handling | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-005](#fr-offline-005--explicit-authoritative-actions) | Explicit authoritative actions | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-006](#fr-offline-006--stale-public-content) | Stale public content | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-007](#fr-offline-007--retry-state) | Retry state | CONDITIONAL | SHOULD | NOT IMPLEMENTED |
| [FR-OFFLINE-008](#fr-offline-008--sensitive-storage-restriction) | Sensitive storage restriction | CONFIRMED | MUST | NOT VERIFIED |
| [FR-OFFLINE-009](#fr-offline-009--background-support-fallback) | Background support fallback | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-MEDIA-001](#fr-media-001--format-and-limit-validation) | Format and limit validation | CONDITIONAL | SHOULD | IMPLEMENTED |
| [FR-MEDIA-002](#fr-media-002--original-integrity) | Original integrity | CONFIRMED | MUST | IMPLEMENTED |
| [FR-MEDIA-003](#fr-media-003--data-light-previews) | Data-light previews | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-MEDIA-004](#fr-media-004--upload-progress) | Upload progress | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-MEDIA-005](#fr-media-005--upload-cancellation) | Upload cancellation | PROPOSED | SHOULD | NOT IMPLEMENTED |
| [FR-MEDIA-006](#fr-media-006--interrupted-upload-recovery) | Interrupted upload recovery | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-MEDIA-007](#fr-media-007--resumable-transfer) | Resumable transfer | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-MEDIA-008](#fr-media-008--duplicate-media-operation) | Duplicate media operation | PROPOSED | SHOULD | PARTIALLY IMPLEMENTED |
| [FR-MEDIA-009](#fr-media-009--deletion-propagation) | Deletion propagation | CONDITIONAL | MUST | PARTIALLY IMPLEMENTED |
| [FR-MEDIA-010](#fr-media-010--videoaudio-eligibility) | Video/audio eligibility | CONDITIONAL | COULD | NOT IMPLEMENTED |
| [FR-PAY-013](#fr-pay-013--live-processing-exclusion) | Live-processing exclusion | CONFIRMED | MUST | IMPLEMENTED |
| [FR-PAY-014](#fr-pay-014--sandbox-commission-configuration) | Sandbox commission configuration | PROPOSED | SHOULD | NOT IMPLEMENTED |

## Appendix B — Non-Functional Requirements Index

| Requirement | Quality/title | Approval | Target state |
|---|---|---|---|
| [NFR-PERF-001](#nfr-perf-001--initial-usable-load) | PERF — Initial usable load | PROPOSED | TBC — DEC-040/038 |
| [NFR-PERF-002](#nfr-perf-002--repeat-load-efficiency) | PERF — Repeat-load efficiency | PROPOSED | TBC — DEC-040 |
| [NFR-PERF-003](#nfr-perf-003--api-responsiveness) | PERF — API responsiveness | PROPOSED | TBC — technical leads/DEC-033/040 |
| [NFR-PERF-004](#nfr-perf-004--frontend-bundle-budget) | PERF — Frontend bundle budget | PROPOSED | TBC — Frontend/QA |
| [NFR-PERF-005](#nfr-perf-005--image-and-bandwidth-delivery) | PERF — Image and bandwidth delivery | PROPOSED | TBC — DEC-020/040 |
| [NFR-PERF-006](#nfr-perf-006--low-memory-operation) | PERF — Low-memory operation | PROPOSED | TBC — supported physical-device matrix |
| [NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection) | PERF — Offline startup and reconnection | CONDITIONAL | TBC — DEC-038–DEC-041 |
| [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload) | SCALE — Pilot-scale workload | PROPOSED | Context: tens initially; exact verification workload TBC |
| [NFR-SCALE-002](#nfr-scale-002--growth-assumptions) | SCALE — Growth assumptions | PROPOSED | TBC — owner/trigger DEC-025/034 |
| [NFR-AVAIL-001](#nfr-avail-001--working-hours-availability) | AVAIL — Working-hours availability | PROPOSED | TBC — DEC-025/031 |
| [NFR-RELIABILITY-001](#nfr-reliability-001--recoverable-failures) | RELIABILITY — Recoverable failures | CONFIRMED | No false successful authoritative outcome; latency/retry budget TBC |
| [NFR-RELIABILITY-002](#nfr-reliability-002--bounded-retry) | RELIABILITY — Bounded retry | PROPOSED | Limits TBC — DEC-036/041/047 |
| [NFR-RELIABILITY-003](#nfr-reliability-003--background-work-accountability) | RELIABILITY — Background work accountability | PROPOSED | TBC — ADR-008 evaluation/DEC-025/047 |
| [NFR-SEC-001](#nfr-sec-001--private-authentication-boundary) | SEC — Private authentication boundary | CONFIRMED | Zero unauthorised permitted cases in agreed negative matrix |
| [NFR-SEC-002](#nfr-sec-002--business-and-grant-least-privilege) | SEC — Business and grant least privilege | CONFIRMED | Zero unauthorised allowed cases; exact grants TBC |
| [NFR-SEC-003](#nfr-sec-003--credentialsession-protection) | SEC — Credential/session protection | PROPOSED | TBC — DEC-037; existing salted scrypt/hashed tokens are AS-IS |
| [NFR-SEC-004](#nfr-sec-004--administrative-mfa) | SEC — Administrative MFA | PROPOSED | TBC — MFA method/scope/recovery DEC-037/013 |
| [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging) | SEC — Secrets and sensitive logging | CONFIRMED | No prohibited secret/document values in agreed evidence set |
| [NFR-SEC-006](#nfr-sec-006--input-and-file-validation) | SEC — Input and file validation | PROPOSED | All agreed invalid cases rejected with state/integrity preserved |
| [NFR-SEC-007](#nfr-sec-007--administrative-auditability) | SEC — Administrative auditability | PROPOSED | TBC fields/retention — DEC-013/024/037 |
| [NFR-PRIV-001](#nfr-priv-001--purposeminimisation) | PRIV — Purpose/minimisation | CONFIRMED | Each collected category has reviewed purpose/minimum/access; approval pending |
| [NFR-PRIV-002](#nfr-priv-002--user-information-rights) | PRIV — User information rights | CONFIRMED | Response periods/retention exceptions TBC — DEC-024 |
| [NFR-PRIV-003](#nfr-priv-003--retentiondeletion) | PRIV — Retention/deletion | CONDITIONAL | TBC periods/triggers — DEC-024/031; no statutory durations invented |
| [NFR-PRIV-004](#nfr-priv-004--noticespermission-evidence) | PRIV — Notices/permission evidence | CONFIRMED | Content/review TBC — DEC-024/030 |
| [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) | PRIV — Processors and hosting locations | CONDITIONAL | TBC — DEC-003/011/029/030/032 |
| [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy) | PRIV — Offline/shared-device privacy | CONFIRMED | No unauthorised cross-account/prohibited-default-cache exposures; retention TBC |
| [NFR-ACCESS-001](#nfr-access-001--wcag-objective) | ACCESS — WCAG objective | CONFIRMED | WCAG 2.2 AA project objective; exceptions need review, no certification |
| [NFR-ACCESS-002](#nfr-access-002--touchreadabilitymotion) | ACCESS — Touch/readability/motion | PROPOSED | TBC detailed touch/text criteria; existing design tokens retained |
| [NFR-MAINT-001](#nfr-maint-001--proportional-reusable-design) | MAINT — Proportional reusable design | PROPOSED | TBC — lead standards DEC-034/047 |
| [NFR-RECOVERY-001](#nfr-recovery-001--recovery-objectives) | RECOVERY — Recovery objectives | PROPOSED | TBC — DEC-031 |
| [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups) | RECOVERY — Protected coordinated backups | PROPOSED | Intervals/retention/location TBC — DEC-024/031 |
| [NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) | RECOVERY — Tested restoration | PROPOSED | Agreed objectives TBC; executed evidence required by Gate 2 |
| [NFR-OBS-001](#nfr-obs-001--structured-correlation) | OBS — Structured correlation | PROPOSED | TBC fields/access/retention; no secrets/private documents |
| [NFR-OBS-002](#nfr-obs-002--healthreadinessavailability) | OBS — Health/readiness/availability | PROPOSED | TBC — DEC-025/032 |
| [NFR-OBS-003](#nfr-obs-003--operational-failure-visibility) | OBS — Operational failure visibility | PROPOSED | TBC — DEC-025/031/036/041 |
| [NFR-COST-001](#nfr-cost-001--budget-controlled-operations) | COST — Budget-controlled operations | CONFIRMED | Near-zero constraint; caps/pricing/provider decisions TBC |
| [NFR-LOC-001](#nfr-loc-001--money-representation) | LOC — Money representation | PROPOSED | TBC rounding — DEC-002/051; current cents/ZAR AS-IS |
| [NFR-LOC-002](#nfr-loc-002--timestamp-meaning) | LOC — Timestamp meaning | PROPOSED | TBC representation/format — DEC-051 |
| [NFR-LOC-003](#nfr-loc-003--regional-phonearealanguage) | LOC — Regional phone/area/language | CONDITIONAL | TBC — DEC-026/051; multilingual conditional |
| [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix) | COMPAT — Supported client capability matrix | PROPOSED | TBC — DEC-038/040/049 |
| [NFR-INTEGRITY-001](#nfr-integrity-001--approved-relational-engine) | INTEGRITY — Approved relational engine | CONFIRMED | PostgreSQL engine APPROVED only; version/access/provider/migration pending |
| [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history) | INTEGRITY — Agreement and financial history | CONFIRMED | No silent historical rewrite; detailed content/rules TBC |
| [NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety) | INTEGRITY — Duplicate/concurrent transaction safety | CONFIRMED | One logical effect per accepted logical operation; contract identity TBC |

## Appendix C — Data and Engineering Requirements Index

| Requirement | Category/title | Approval | Criterion reference |
|---|---|---|---|
| [DR-ACCOUNT-001](#dr-account-001--account-information) | DR — Account information | CONFIRMED | AC-DR-ACCOUNT-001-01 at definition; not executed |
| [DR-ROLE-001](#dr-role-001--roles-and-grants) | DR — Roles and grants | PROPOSED | AC-DR-ROLE-001-01 at definition; not executed |
| [DR-MEMBER-001](#dr-member-001--business-memberships) | DR — Business memberships | CONDITIONAL | AC-DR-MEMBER-001-01 at definition; not executed |
| [DR-CONTACT-001](#dr-contact-001--contact-verification-information) | DR — Contact verification information | CONFIRMED | AC-DR-CONTACT-001-01 at definition; not executed |
| [DR-TRUST-001](#dr-trust-001--verification-outcomes) | DR — Verification outcomes | CONFIRMED | AC-DR-TRUST-001-01 at definition; not executed |
| [DR-TRUST-002](#dr-trust-002--conditional-verification-evidence) | DR — Conditional verification evidence | CONDITIONAL | AC-DR-TRUST-002-01 at definition; not executed |
| [DR-BUSINESS-001](#dr-business-001--business-representation) | DR — Business representation | CONDITIONAL | AC-DR-BUSINESS-001-01 at definition; not executed |
| [DR-PROFILE-001](#dr-profile-001--creator-profile) | DR — Creator profile | CONFIRMED | AC-DR-PROFILE-001-01 at definition; not executed |
| [DR-SERVICE-001](#dr-service-001--services-and-prices) | DR — Services and prices | CONFIRMED | AC-DR-SERVICE-001-01 at definition; not executed |
| [DR-PORTFOLIO-001](#dr-portfolio-001--portfolio-samples) | DR — Portfolio samples | CONFIRMED | AC-DR-PORTFOLIO-001-01 at definition; not executed |
| [DR-MEDIA-001](#dr-media-001--private-originals) | DR — Private originals | CONFIRMED | AC-DR-MEDIA-001-01 at definition; not executed |
| [DR-BOOK-001](#dr-book-001--booking-record) | DR — Booking record | CONFIRMED | AC-DR-BOOK-001-01 at definition; not executed |
| [DR-BOOK-002](#dr-book-002--agreement-versions) | DR — Agreement versions | CONFIRMED | AC-DR-BOOK-002-01 at definition; not executed |
| [DR-BOOK-003](#dr-book-003--booking-history) | DR — Booking history | CONFIRMED | AC-DR-BOOK-003-01 at definition; not executed |
| [DR-DELIVERY-001](#dr-delivery-001--delivery-versions) | DR — Delivery versions | CONFIRMED | AC-DR-DELIVERY-001-01 at definition; not executed |
| [DR-PAY-001](#dr-pay-001--payment-event-information) | DR — Payment event information | CONFIRMED | AC-DR-PAY-001-01 at definition; not executed |
| [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence) | DR — Financial amounts and policy evidence | PROPOSED | AC-DR-FINANCE-001-01 at definition; not executed |
| [DR-REFUND-001](#dr-refund-001--refund-requestdecisionoutcome) | DR — Refund request/decision/outcome | CONDITIONAL | AC-DR-REFUND-001-01 at definition; not executed |
| [DR-DISPUTE-001](#dr-dispute-001--dispute-cases) | DR — Dispute cases | CONFIRMED | AC-DR-DISPUTE-001-01 at definition; not executed |
| [DR-EVIDENCE-001](#dr-evidence-001--disputereport-evidence) | DR — Dispute/report evidence | CONDITIONAL | AC-DR-EVIDENCE-001-01 at definition; not executed |
| [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses) | DR — Reviews and creator responses | CONFIRMED | AC-DR-REVIEW-001-01 at definition; not executed |
| [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information) | DR — Notification/attempt information | PROPOSED | AC-DR-NOTIFY-001-01 at definition; not executed |
| [DR-ADMIN-001](#dr-admin-001--administrative-activity-evidence) | DR — Administrative activity evidence | PROPOSED | AC-DR-ADMIN-001-01 at definition; not executed |
| [DR-CONSENT-001](#dr-consent-001--permissionsnotices-records) | DR — Permissions/notices records | CONFIRMED | AC-DR-CONSENT-001-01 at definition; not executed |
| [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information) | DR — Pilot measurement information | CONDITIONAL | AC-DR-ANALYTICS-001-01 at definition; not executed |
| [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information) | DR — Owned drafts/pending local information | CONDITIONAL | AC-DR-OFFLINE-001-01 at definition; not executed |
| [ER-DEV-001](#er-dev-001--reproducible-setup) | ER — Reproducible setup | PROPOSED | AC-ER-DEV-001-01 at definition; not executed |
| [ER-DEV-002](#er-dev-002--runtimepackagelock-consistency) | ER — Runtime/package/lock consistency | PROPOSED | AC-ER-DEV-002-01 at definition; not executed |
| [ER-DEV-003](#er-dev-003--supported-host-workflows) | ER — Supported host workflows | PROPOSED | AC-ER-DEV-003-01 at definition; not executed |
| [ER-DEV-004](#er-dev-004--local-postgresql-evaluation) | ER — Local PostgreSQL evaluation | PROPOSED | AC-ER-DEV-004-01 at definition; not executed |
| [ER-DEV-005](#er-dev-005--configuration-and-fixtures) | ER — Configuration and fixtures | PROPOSED | AC-ER-DEV-005-01 at definition; not executed |
| [ER-DEV-006](#er-dev-006--onboardingtroubleshooting) | ER — Onboarding/troubleshooting | PROPOSED | AC-ER-DEV-006-01 at definition; not executed |
| [ER-AUTO-001](#er-auto-001--common-command-interface) | ER — Common command interface | PROPOSED | AC-ER-AUTO-001-01 at definition; not executed |
| [ER-AUTO-002](#er-auto-002--source-safe-verification) | ER — Source-safe verification | PROPOSED | AC-ER-AUTO-002-01 at definition; not executed |
| [ER-AUTO-003](#er-auto-003--verification-utilities) | ER — Verification utilities | PROPOSED | AC-ER-AUTO-003-01 at definition; not executed |
| [ER-AUTO-004](#er-auto-004--local-and-ci-parity) | ER — Local and CI parity | PROPOSED | AC-ER-AUTO-004-01 at definition; not executed |
| [ER-AUTO-005](#er-auto-005--operational-separation) | ER — Operational separation | PROPOSED | AC-ER-AUTO-005-01 at definition; not executed |
| [ER-TEST-001](#er-test-001--tdd-method) | ER — TDD method | PROPOSED | AC-ER-TEST-001-01 at definition; not executed |
| [ER-TEST-002](#er-test-002--characterisation) | ER — Characterisation | PROPOSED | AC-ER-TEST-002-01 at definition; not executed |
| [ER-TEST-003](#er-test-003--layered-isolated-tests) | ER — Layered isolated tests | PROPOSED | AC-ER-TEST-003-01 at definition; not executed |
| [ER-TEST-004](#er-test-004--financialstateconcurrency-tests) | ER — Financial/state/concurrency tests | PROPOSED | AC-ER-TEST-004-01 at definition; not executed |
| [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance) | ER — PWA and physical device acceptance | PROPOSED | AC-ER-TEST-005-01 at definition; not executed |
| [ER-TEST-006](#er-test-006--accessibilitymanual-methods) | ER — Accessibility/manual methods | PROPOSED | AC-ER-TEST-006-01 at definition; not executed |
| [ER-TEST-007](#er-test-007--recovery-and-deployment-checks) | ER — Recovery and deployment checks | PROPOSED | AC-ER-TEST-007-01 at definition; not executed |
| [ER-GIT-001](#er-git-001--branch-and-commit-conventions) | ER — Branch and commit conventions | PROPOSED | AC-ER-GIT-001-01 at definition; not executed |
| [ER-GIT-002](#er-git-002--pr-and-ownership-expectations) | ER — PR and ownership expectations | PROPOSED | AC-ER-GIT-002-01 at definition; not executed |
| [ER-GIT-003](#er-git-003--mergeprotection-choice) | ER — Merge/protection choice | PROPOSED | AC-ER-GIT-003-01 at definition; not executed |
| [ER-GIT-004](#er-git-004--ready-and-done) | ER — Ready and Done | PROPOSED | AC-ER-GIT-004-01 at definition; not executed |
| [ER-RELEASE-001](#er-release-001--version-and-changelog-conventions) | ER — Version and changelog conventions | PROPOSED | AC-ER-RELEASE-001-01 at definition; not executed |
| [ER-RELEASE-002](#er-release-002--release-ownership-and-checks) | ER — Release ownership and checks | PROPOSED | AC-ER-RELEASE-002-01 at definition; not executed |
| [ER-RELEASE-003](#er-release-003--compatibility-and-rollback) | ER — Compatibility and rollback | PROPOSED | AC-ER-RELEASE-003-01 at definition; not executed |
| [ER-DOC-001](#er-doc-001--contribution-and-readme-guidance) | ER — Contribution and README guidance | PROPOSED | AC-ER-DOC-001-01 at definition; not executed |
| [ER-DOC-002](#er-doc-002--consistent-navigation-and-history) | ER — Consistent navigation and history | PROPOSED | AC-ER-DOC-002-01 at definition; not executed |
| [ER-DOC-003](#er-doc-003--engineering-handover) | ER — Engineering handover | PROPOSED | AC-ER-DOC-003-01 at definition; not executed |
| [EI-UI-001](#ei-ui-001--user-interface) | EI — User interface | PROPOSED | AC-EI-UI-001-01 and AC-EI-UI-001-02 at definition; not executed |
| [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction) | EI — Browser/installed interaction | CONDITIONAL | AC-EI-BROWSER-001-01 and AC-EI-BROWSER-001-02 at definition; not executed |
| [EI-DEVICE-001](#ei-device-001--mobile-device-interface) | EI — Mobile device interface | PROPOSED | AC-EI-DEVICE-001-01 and AC-EI-DEVICE-001-02 at definition; not executed |
| [EI-AUTH-001](#ei-auth-001--authentication-provider) | EI — Authentication provider | CONDITIONAL | AC-EI-AUTH-001-01 and AC-EI-AUTH-001-02 at definition; not executed |
| [EI-MSG-001](#ei-msg-001--messaging-provider) | EI — Messaging provider | CONDITIONAL | AC-EI-MSG-001-01 and AC-EI-MSG-001-02 at definition; not executed |
| [EI-PAY-001](#ei-pay-001--payment-sandbox) | EI — Payment sandbox | CONFIRMED | AC-EI-PAY-001-01 and AC-EI-PAY-001-02 at definition; not executed |
| [EI-TRUST-001](#ei-trust-001--identity-verification-interface) | EI — Identity verification interface | CONDITIONAL | AC-EI-TRUST-001-01 and AC-EI-TRUST-001-02 at definition; not executed |
| [EI-AI-001](#ei-ai-001--ai-service) | EI — AI service | CONDITIONAL | AC-EI-AI-001-01 and AC-EI-AI-001-02 at definition; not executed |
| [EI-STORAGE-001](#ei-storage-001--media-storage) | EI — Media storage | CONDITIONAL | AC-EI-STORAGE-001-01 and AC-EI-STORAGE-001-02 at definition; not executed |
| [EI-OBS-001](#ei-obs-001--monitoringoperations) | EI — Monitoring/operations | PROPOSED | AC-EI-OBS-001-01 and AC-EI-OBS-001-02 at definition; not executed |
| [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting) | EI — Analytics/reporting | CONDITIONAL | AC-EI-ANALYTICS-001-01 and AC-EI-ANALYTICS-001-02 at definition; not executed |
| [EI-EXPORT-001](#ei-export-001--data-export) | EI — Data export | CONFIRMED | AC-EI-EXPORT-001-01 and AC-EI-EXPORT-001-02 at definition; not executed |

## Appendix D — Decision Dependency Index

All 51 original records remain linked to D-02. This index projects explicit requirement dependencies; priorities/recommendations do not become approvals through their inclusion. DEC-044 confirms the engine only; its implementation questions remain pending.

| Existing decision / status | Requirement or review dependency |
|---|---|
| [DEC-001](02-requirements-clarification.md#dec-001--payment-model) — Payment model; PENDING DECISION | [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-PAY-001](#dr-pay-001--payment-event-information); [DR-REFUND-001](#dr-refund-001--refund-requestdecisionoutcome); [EI-PAY-001](#ei-pay-001--payment-sandbox); [ER-TEST-004](#er-test-004--financialstateconcurrency-tests); [FR-EARN-001](#fr-earn-001--completed-paid-work-record), [FR-EARN-003](#fr-earn-003--direct-payment-labels), [FR-EARN-009](#fr-earn-009--no-eligible-earnings); [FR-PAY-001](#fr-pay-001--sandbox-initiation)–[FR-PAY-011](#fr-pay-011--creator-receipt-acknowledgement); [FR-REFUND-003](#fr-refund-003--full-sandbox-refund), [FR-REFUND-005](#fr-refund-005--failed-refund-handling), [FR-REFUND-007](#fr-refund-007--external-refund-report)–[FR-REFUND-008](#fr-refund-008--refund-history-access); [NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety); [NFR-RELIABILITY-001](#nfr-reliability-001--recoverable-failures) |
| [DEC-002](02-requirements-clarification.md#dec-002--commission-structure) — Commission structure; PENDING DECISION | [DR-BOOK-002](#dr-book-002--agreement-versions); [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-SERVICE-001](#dr-service-001--services-and-prices); [EI-PAY-001](#ei-pay-001--payment-sandbox); [FR-BOOK-008](#fr-book-008--agreement-content); [FR-EARN-004](#fr-earn-004--gross-and-fee-breakdown)–[FR-EARN-005](#fr-earn-005--refund-adjusted-net), [FR-EARN-008](#fr-earn-008--historical-integrity); [FR-PAY-008](#fr-pay-008--financial-event-history), [FR-PAY-012](#fr-pay-012--commission-calculation), [FR-PAY-014](#fr-pay-014--sandbox-commission-configuration); [FR-SERVICE-005](#fr-service-005--human-set-price), [FR-SERVICE-008](#fr-service-008--usage-rights); [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history); [NFR-LOC-001](#nfr-loc-001--money-representation) |
| [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model) — Identity verification model; PENDING DECISION | [DR-TRUST-001](#dr-trust-001--verification-outcomes)–[DR-TRUST-002](#dr-trust-002--conditional-verification-evidence); [EI-TRUST-001](#ei-trust-001--identity-verification-interface); [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice); [FR-ADMIN-001](#fr-admin-001--verification-queue); [FR-BOOK-001](#fr-book-001--direct-service-request); [FR-REPORT-002](#fr-report-002--report-evidence-access); [FR-SERVICE-003](#fr-service-003--service-publication)–[FR-SERVICE-004](#fr-service-004--service-availability); [FR-TRUST-001](#fr-trust-001--verification-initiation)–[FR-TRUST-002](#fr-trust-002--business-manager-assurance), [FR-TRUST-004](#fr-trust-004--verification-submission)–[FR-TRUST-010](#fr-trust-010--outcome-only-identity-option); [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) |
| [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority) — Identity verification priority; PENDING DECISION | [DR-TRUST-001](#dr-trust-001--verification-outcomes); [EI-TRUST-001](#ei-trust-001--identity-verification-interface); [FR-SERVICE-003](#fr-service-003--service-publication)–[FR-SERVICE-004](#fr-service-004--service-availability); [FR-TRUST-001](#fr-trust-001--verification-initiation)–[FR-TRUST-002](#fr-trust-002--business-manager-assurance), [FR-TRUST-005](#fr-trust-005--verification-status), [FR-TRUST-010](#fr-trust-010--outcome-only-identity-option) |
| [DEC-005](02-requirements-clarification.md#dec-005--administration-dashboard-priority) — Administration dashboard priority; PENDING DECISION | BR-10 priority-only confirmation under DEC-005; original SHOULD retained, proposed basic MUST unconfirmed. Sections 11/24 govern; no extra capability invented. |
| [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority) — Pilot analytics priority; PENDING DECISION | [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information); [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting); [FR-ANALYTICS-001](#fr-analytics-001--booking-measures)–[FR-ANALYTICS-005](#fr-analytics-005--dispute-frequency) |
| [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion) — Vault inclusion; PENDING DECISION | [DR-MEDIA-001](#dr-media-001--private-originals); [DR-PORTFOLIO-001](#dr-portfolio-001--portfolio-samples); [EI-EXPORT-001](#ei-export-001--data-export); [EI-STORAGE-001](#ei-storage-001--media-storage); [FR-HUB-003](#fr-hub-003--portfolio-management), [FR-HUB-005](#fr-hub-005--public-derivative); [FR-MEDIA-002](#fr-media-002--original-integrity)–[FR-MEDIA-003](#fr-media-003--data-light-previews); [FR-VAULT-001](#fr-vault-001--private-upload)–[FR-VAULT-004](#fr-vault-004--asset-export), [FR-VAULT-006](#fr-vault-006--asset-deletion) |
| [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion) — Studio AI inclusion; PENDING DECISION | [EI-AI-001](#ei-ai-001--ai-service); [FR-MATCH-007](#fr-match-007--no-ai-ranking); [FR-STUDIO-001](#fr-studio-001--business-brief-draft)–[FR-STUDIO-007](#fr-studio-007--provider-usage-boundary) |
| [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion) — Job posting inclusion; PENDING DECISION | [FR-BOOK-002](#fr-book-002--conditional-job-request); [FR-JOB-001](#fr-job-001--job-creation)–[FR-JOB-010](#fr-job-010--unsuccessful-hire-recovery) |
| [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget) — Messaging budget; PENDING DECISION | [DR-CONTACT-001](#dr-contact-001--contact-verification-information); [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information); [EI-MSG-001](#ei-msg-001--messaging-provider); [FR-AUTH-001](#fr-auth-001--phone-registration)–[FR-AUTH-003](#fr-auth-003--contact-verification), [FR-AUTH-012](#fr-auth-012--registration-restrictions)–[FR-AUTH-013](#fr-auth-013--verification-delivery-failure); [FR-NOTIFY-001](#fr-notify-001--essential-event-notification)–[FR-NOTIFY-003](#fr-notify-003--delivery-status), [FR-NOTIFY-006](#fr-notify-006--preferences)–[FR-NOTIFY-008](#fr-notify-008--browser-push-option); [NFR-COST-001](#nfr-cost-001--budget-controlled-operations) |
| [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs) — Hosting and infrastructure costs; PENDING DECISION | [EI-OBS-001](#ei-obs-001--monitoringoperations); [EI-STORAGE-001](#ei-storage-001--media-storage); [FR-MEDIA-010](#fr-media-010--videoaudio-eligibility); [NFR-AVAIL-001](#nfr-avail-001--working-hours-availability); [NFR-COST-001](#nfr-cost-001--budget-controlled-operations); [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) |
| [DEC-012](02-requirements-clarification.md#dec-012--repository-visibility) — Repository visibility; PENDING DECISION | [ER-GIT-001](#er-git-001--branch-and-commit-conventions), [ER-GIT-003](#er-git-003--mergeprotection-choice) |
| [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities) — Minimum administration capabilities; PENDING DECISION | [DR-ADMIN-001](#dr-admin-001--administrative-activity-evidence); [DR-BOOK-001](#dr-book-001--booking-record), [DR-BOOK-003](#dr-book-003--booking-history); [DR-DISPUTE-001](#dr-dispute-001--dispute-cases); [DR-ROLE-001](#dr-role-001--roles-and-grants); [EI-UI-001](#ei-ui-001--user-interface); [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice); [FR-ADMIN-001](#fr-admin-001--verification-queue)–[FR-ADMIN-008](#fr-admin-008--privilege-removal); [FR-BOOK-011](#fr-book-011--booking-history), [FR-BOOK-018](#fr-book-018--action-permissions); [FR-DELIVERY-002](#fr-delivery-002--delivery-visibility)–[FR-DELIVERY-003](#fr-delivery-003--private-deliverable-access); [FR-DISPUTE-004](#fr-dispute-004--review-assignment)–[FR-DISPUTE-006](#fr-dispute-006--escalation); [FR-HUB-009](#fr-hub-009--visibility-control); [FR-REFUND-002](#fr-refund-002--refund-decision); [FR-REPORT-001](#fr-report-001--profile-and-media-report), [FR-REPORT-003](#fr-report-003--visibility-intervention)–[FR-REPORT-005](#fr-report-005--reported-review-routing); [FR-REVIEW-006](#fr-review-006--reported-review-handling); [FR-TRUST-002](#fr-trust-002--business-manager-assurance), [FR-TRUST-004](#fr-trust-004--verification-submission), [FR-TRUST-006](#fr-trust-006--verification-approval)–[FR-TRUST-008](#fr-trust-008--resubmission); [NFR-ACCESS-001](#nfr-access-001--wcag-objective); [NFR-SEC-001](#nfr-sec-001--private-authentication-boundary)–[NFR-SEC-002](#nfr-sec-002--business-and-grant-least-privilege), [NFR-SEC-004](#nfr-sec-004--administrative-mfa), [NFR-SEC-007](#nfr-sec-007--administrative-auditability) |
| [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits) — Booking acceptance time limits; PENDING DECISION | [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-003](#fr-book-003--creator-acceptance)–[FR-BOOK-006](#fr-book-006--acceptance-deadline), [FR-BOOK-012](#fr-book-012--cancellation)–[FR-BOOK-014](#fr-book-014--no-show-reporting), [FR-BOOK-017](#fr-book-017--invalid-transitions); [FR-DELIVERY-010](#fr-delivery-010--completion-outcome) |
| [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits) — Delivery approval and revision limits; PENDING DECISION | [DR-DELIVERY-001](#dr-delivery-001--delivery-versions); [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-003](#fr-book-003--creator-acceptance)–[FR-BOOK-005](#fr-book-005--booking-confirmation), [FR-BOOK-012](#fr-book-012--cancellation)–[FR-BOOK-014](#fr-book-014--no-show-reporting), [FR-BOOK-017](#fr-book-017--invalid-transitions); [FR-DELIVERY-001](#fr-delivery-001--deliverable-submission), [FR-DELIVERY-004](#fr-delivery-004--client-approval)–[FR-DELIVERY-008](#fr-delivery-008--non-response-escalation), [FR-DELIVERY-010](#fr-delivery-010--completion-outcome); [FR-PAY-006](#fr-pay-006--approval-linked-release) |
| [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows) — Cancellation, expiration and no-shows; PENDING DECISION | [DR-BOOK-001](#dr-book-001--booking-record); [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-003](#fr-book-003--creator-acceptance)–[FR-BOOK-005](#fr-book-005--booking-confirmation), [FR-BOOK-012](#fr-book-012--cancellation)–[FR-BOOK-014](#fr-book-014--no-show-reporting), [FR-BOOK-017](#fr-book-017--invalid-transitions); [FR-DELIVERY-010](#fr-delivery-010--completion-outcome); [FR-HUB-008](#fr-hub-008--reputation-display); [FR-JOB-008](#fr-job-008--application-declining)–[FR-JOB-010](#fr-job-010--unsuccessful-hire-recovery); [FR-REFUND-001](#fr-refund-001--refund-request); [FR-REVIEW-001](#fr-review-001--completed-booking-eligibility), [FR-REVIEW-003](#fr-review-003--review-submission) |
| [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) — Dispute management; PENDING DECISION | [DR-DISPUTE-001](#dr-dispute-001--dispute-cases); [DR-EVIDENCE-001](#dr-evidence-001--disputereport-evidence); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses); [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-003](#fr-book-003--creator-acceptance)–[FR-BOOK-005](#fr-book-005--booking-confirmation), [FR-BOOK-012](#fr-book-012--cancellation)–[FR-BOOK-014](#fr-book-014--no-show-reporting), [FR-BOOK-017](#fr-book-017--invalid-transitions); [FR-DELIVERY-002](#fr-delivery-002--delivery-visibility)–[FR-DELIVERY-003](#fr-delivery-003--private-deliverable-access), [FR-DELIVERY-009](#fr-delivery-009--disputed-delivery)–[FR-DELIVERY-010](#fr-delivery-010--completion-outcome); [FR-DISPUTE-001](#fr-dispute-001--dispute-submission)–[FR-DISPUTE-008](#fr-dispute-008--dispute-closure-history); [FR-HUB-008](#fr-hub-008--reputation-display); [FR-PAY-006](#fr-pay-006--approval-linked-release); [FR-REFUND-001](#fr-refund-001--refund-request), [FR-REFUND-008](#fr-refund-008--refund-history-access); [FR-REPORT-002](#fr-report-002--report-evidence-access), [FR-REPORT-005](#fr-report-005--reported-review-routing); [FR-REVIEW-001](#fr-review-001--completed-booking-eligibility)–[FR-REVIEW-003](#fr-review-003--review-submission), [FR-REVIEW-006](#fr-review-006--reported-review-handling)–[FR-REVIEW-007](#fr-review-007--dispute-and-refund-effects); [FR-TRUST-009](#fr-trust-009--pending-evidence-handling) |
| [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) — Refund policy; PENDING DECISION | [DR-REFUND-001](#dr-refund-001--refund-requestdecisionoutcome); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses); [EI-PAY-001](#ei-pay-001--payment-sandbox); [ER-TEST-004](#er-test-004--financialstateconcurrency-tests); [FR-ADMIN-003](#fr-admin-003--refund-oversight); [FR-BOOK-012](#fr-book-012--cancellation), [FR-BOOK-014](#fr-book-014--no-show-reporting); [FR-DISPUTE-005](#fr-dispute-005--dispute-resolution)–[FR-DISPUTE-006](#fr-dispute-006--escalation); [FR-EARN-005](#fr-earn-005--refund-adjusted-net); [FR-HUB-008](#fr-hub-008--reputation-display); [FR-PAY-012](#fr-pay-012--commission-calculation); [FR-REFUND-001](#fr-refund-001--refund-request)–[FR-REFUND-007](#fr-refund-007--external-refund-report); [FR-REPORT-005](#fr-report-005--reported-review-routing); [FR-REVIEW-001](#fr-review-001--completed-booking-eligibility)–[FR-REVIEW-003](#fr-review-003--review-submission), [FR-REVIEW-006](#fr-review-006--reported-review-handling)–[FR-REVIEW-007](#fr-review-007--dispute-and-refund-effects); [FR-SERVICE-005](#fr-service-005--human-set-price); [NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety) |
| [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) — Earnings eligibility; PENDING DECISION | [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-PAY-001](#dr-pay-001--payment-event-information); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses); [EI-EXPORT-001](#ei-export-001--data-export); [EI-PAY-001](#ei-pay-001--payment-sandbox); [FR-EARN-001](#fr-earn-001--completed-paid-work-record), [FR-EARN-003](#fr-earn-003--direct-payment-labels), [FR-EARN-005](#fr-earn-005--refund-adjusted-net)–[FR-EARN-009](#fr-earn-009--no-eligible-earnings); [FR-PAY-004](#fr-pay-004--payment-confirmation)–[FR-PAY-005](#fr-pay-005--payment-failure), [FR-PAY-008](#fr-pay-008--financial-event-history)–[FR-PAY-011](#fr-pay-011--creator-receipt-acknowledgement); [FR-REFUND-007](#fr-refund-007--external-refund-report)–[FR-REFUND-008](#fr-refund-008--refund-history-access); [FR-REVIEW-002](#fr-review-002--reviewer-identity); [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history) |
| [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits) — Media formats and storage limits; PENDING DECISION | [DR-MEDIA-001](#dr-media-001--private-originals); [EI-DEVICE-001](#ei-device-001--mobile-device-interface); [EI-EXPORT-001](#ei-export-001--data-export); [EI-STORAGE-001](#ei-storage-001--media-storage); [FR-HUB-005](#fr-hub-005--public-derivative); [FR-MEDIA-001](#fr-media-001--format-and-limit-validation)–[FR-MEDIA-008](#fr-media-008--duplicate-media-operation), [FR-MEDIA-010](#fr-media-010--videoaudio-eligibility); [FR-VAULT-002](#fr-vault-002--original-preservation)–[FR-VAULT-004](#fr-vault-004--asset-export), [FR-VAULT-007](#fr-vault-007--quota-feedback); [NFR-PERF-005](#nfr-perf-005--image-and-bandwidth-delivery)–[NFR-PERF-006](#nfr-perf-006--low-memory-operation); [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload); [NFR-SEC-006](#nfr-sec-006--input-and-file-validation) |
| [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility) — Informal business eligibility; PENDING DECISION | [DR-BUSINESS-001](#dr-business-001--business-representation); [DR-MEMBER-001](#dr-member-001--business-memberships); [DR-TRUST-001](#dr-trust-001--verification-outcomes); [EI-TRUST-001](#ei-trust-001--identity-verification-interface); [FR-AUTH-001](#fr-auth-001--phone-registration), [FR-AUTH-012](#fr-auth-012--registration-restrictions); [FR-BOOK-001](#fr-book-001--direct-service-request); [FR-JOB-003](#fr-job-003--application-submission)–[FR-JOB-006](#fr-job-006--invitations); [FR-TRUST-003](#fr-trust-003--business-verification), [FR-TRUST-011](#fr-trust-011--informal-business-route) |
| [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility) — Individual client eligibility; PENDING DECISION | [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information); [DR-BUSINESS-001](#dr-business-001--business-representation); [DR-MEMBER-001](#dr-member-001--business-memberships); [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting); [FR-AUTH-001](#fr-auth-001--phone-registration), [FR-AUTH-012](#fr-auth-012--registration-restrictions); [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-018](#fr-book-018--action-permissions); [FR-TRUST-002](#fr-trust-002--business-manager-assurance) |
| [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions) — Analytics definitions; PENDING DECISION | [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information); [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting); [FR-ANALYTICS-001](#fr-analytics-001--booking-measures)–[FR-ANALYTICS-007](#fr-analytics-007--demo-exclusion) |
| [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) — Personal data lifecycle; PENDING DECISION | [DR-ACCOUNT-001](#dr-account-001--account-information); [DR-ADMIN-001](#dr-admin-001--administrative-activity-evidence); [DR-ANALYTICS-001](#dr-analytics-001--pilot-measurement-information); [DR-BOOK-001](#dr-book-001--booking-record)–[DR-BOOK-003](#dr-book-003--booking-history); [DR-BUSINESS-001](#dr-business-001--business-representation); [DR-CONSENT-001](#dr-consent-001--permissionsnotices-records); [DR-CONTACT-001](#dr-contact-001--contact-verification-information); [DR-DELIVERY-001](#dr-delivery-001--delivery-versions); [DR-DISPUTE-001](#dr-dispute-001--dispute-cases); [DR-EVIDENCE-001](#dr-evidence-001--disputereport-evidence); [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-MEDIA-001](#dr-media-001--private-originals); [DR-MEMBER-001](#dr-member-001--business-memberships); [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information); [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information); [DR-PAY-001](#dr-pay-001--payment-event-information); [DR-PORTFOLIO-001](#dr-portfolio-001--portfolio-samples); [DR-PROFILE-001](#dr-profile-001--creator-profile); [DR-REFUND-001](#dr-refund-001--refund-requestdecisionoutcome); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses); [DR-ROLE-001](#dr-role-001--roles-and-grants); [DR-SERVICE-001](#dr-service-001--services-and-prices); [DR-TRUST-001](#dr-trust-001--verification-outcomes)–[DR-TRUST-002](#dr-trust-002--conditional-verification-evidence); [EI-AI-001](#ei-ai-001--ai-service); [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting); [EI-AUTH-001](#ei-auth-001--authentication-provider); [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [EI-EXPORT-001](#ei-export-001--data-export); [EI-MSG-001](#ei-msg-001--messaging-provider); [EI-OBS-001](#ei-obs-001--monitoringoperations); [EI-STORAGE-001](#ei-storage-001--media-storage); [EI-TRUST-001](#ei-trust-001--identity-verification-interface); [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice); [FR-ADMIN-001](#fr-admin-001--verification-queue), [FR-ADMIN-005](#fr-admin-005--administrative-audit-records); [FR-ANALYTICS-006](#fr-analytics-006--aggregated-reporting); [FR-AUTH-001](#fr-auth-001--phone-registration); [FR-BOOK-011](#fr-book-011--booking-history); [FR-DATA-001](#fr-data-001--personal-data-access-request)–[FR-DATA-005](#fr-data-005--retention-execution); [FR-DISPUTE-002](#fr-dispute-002--dispute-evidence)–[FR-DISPUTE-003](#fr-dispute-003--evidence-access-control), [FR-DISPUTE-005](#fr-dispute-005--dispute-resolution), [FR-DISPUTE-008](#fr-dispute-008--dispute-closure-history); [FR-EARN-006](#fr-earn-006--earnings-export)–[FR-EARN-007](#fr-earn-007--shareable-record); [FR-HUB-004](#fr-hub-004--publication-permission), [FR-HUB-006](#fr-hub-006--unpublishing); [FR-MATCH-004](#fr-match-004--business-need-description); [FR-MEDIA-007](#fr-media-007--resumable-transfer), [FR-MEDIA-009](#fr-media-009--deletion-propagation); [FR-NOTIFY-002](#fr-notify-002--contact-verification-notification), [FR-NOTIFY-008](#fr-notify-008--browser-push-option); [FR-OFFLINE-002](#fr-offline-002--draft-recovery), [FR-OFFLINE-006](#fr-offline-006--stale-public-content), [FR-OFFLINE-008](#fr-offline-008--sensitive-storage-restriction)–[FR-OFFLINE-009](#fr-offline-009--background-support-fallback); [FR-PWA-004](#fr-pwa-004--application-update-detection)–[FR-PWA-005](#fr-pwa-005--user-controlled-activation), [FR-PWA-008](#fr-pwa-008--cache-lifecycle), [FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [FR-REFUND-008](#fr-refund-008--refund-history-access); [FR-REPORT-002](#fr-report-002--report-evidence-access); [FR-STUDIO-001](#fr-studio-001--business-brief-draft)–[FR-STUDIO-003](#fr-studio-003--content-drafting), [FR-STUDIO-007](#fr-studio-007--provider-usage-boundary); [FR-TRUST-003](#fr-trust-003--business-verification)–[FR-TRUST-004](#fr-trust-004--verification-submission), [FR-TRUST-006](#fr-trust-006--verification-approval)–[FR-TRUST-011](#fr-trust-011--informal-business-route); [FR-VAULT-003](#fr-vault-003--owned-download)–[FR-VAULT-004](#fr-vault-004--asset-export), [FR-VAULT-006](#fr-vault-006--asset-deletion); [NFR-OBS-001](#nfr-obs-001--structured-correlation); [NFR-PRIV-001](#nfr-priv-001--purposeminimisation)–[NFR-PRIV-004](#nfr-priv-004--noticespermission-evidence), [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy); [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups); [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging)–[NFR-SEC-007](#nfr-sec-007--administrative-auditability) |
| [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership) — Operational ownership; PENDING DECISION | [EI-OBS-001](#ei-obs-001--monitoringoperations); [ER-AUTO-005](#er-auto-005--operational-separation); [ER-DOC-003](#er-doc-003--engineering-handover); [ER-RELEASE-002](#er-release-002--release-ownership-and-checks); [ER-TEST-007](#er-test-007--recovery-and-deployment-checks); [FR-ADMIN-007](#fr-admin-007--operational-escalation); [FR-DISPUTE-004](#fr-dispute-004--review-assignment); [NFR-AVAIL-001](#nfr-avail-001--working-hours-availability); [NFR-OBS-001](#nfr-obs-001--structured-correlation)–[NFR-OBS-003](#nfr-obs-003--operational-failure-visibility); [NFR-RECOVERY-001](#nfr-recovery-001--recovery-objectives); [NFR-RELIABILITY-003](#nfr-reliability-003--background-work-accountability); [NFR-SCALE-002](#nfr-scale-002--growth-assumptions) |
| [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries) — Pilot geographical boundaries; PENDING DECISION | [DR-PROFILE-001](#dr-profile-001--creator-profile); [DR-SERVICE-001](#dr-service-001--services-and-prices); [FR-AUTH-001](#fr-auth-001--phone-registration), [FR-AUTH-012](#fr-auth-012--registration-restrictions); [FR-MATCH-003](#fr-match-003--geographic-discovery)–[FR-MATCH-006](#fr-match-006--recommendation-explanations), [FR-MATCH-009](#fr-match-009--no-results-guidance); [FR-SERVICE-007](#fr-service-007--service-areas); [NFR-LOC-003](#nfr-loc-003--regional-phonearealanguage); [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload) |
| [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) — Publishing review; PENDING DECISION | [DR-CONSENT-001](#dr-consent-001--permissionsnotices-records); [DR-EVIDENCE-001](#dr-evidence-001--disputereport-evidence); [DR-PORTFOLIO-001](#dr-portfolio-001--portfolio-samples); [DR-PROFILE-001](#dr-profile-001--creator-profile); [DR-REVIEW-001](#dr-review-001--reviews-and-creator-responses); [DR-ROLE-001](#dr-role-001--roles-and-grants); [EI-UI-001](#ei-ui-001--user-interface); [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice); [FR-ADMIN-001](#fr-admin-001--verification-queue), [FR-ADMIN-006](#fr-admin-006--reviewer-assignment), [FR-ADMIN-008](#fr-admin-008--privilege-removal); [FR-DISPUTE-004](#fr-dispute-004--review-assignment); [FR-HUB-004](#fr-hub-004--publication-permission), [FR-HUB-006](#fr-hub-006--unpublishing)–[FR-HUB-007](#fr-hub-007--public-profile-view), [FR-HUB-009](#fr-hub-009--visibility-control); [FR-JOB-003](#fr-job-003--application-submission)–[FR-JOB-006](#fr-job-006--invitations); [FR-MATCH-001](#fr-match-001--creator-search)–[FR-MATCH-003](#fr-match-003--geographic-discovery), [FR-MATCH-005](#fr-match-005--relevant-recommendations), [FR-MATCH-008](#fr-match-008--unavailable-candidate-handling); [FR-MEDIA-003](#fr-media-003--data-light-previews); [FR-REPORT-001](#fr-report-001--profile-and-media-report), [FR-REPORT-003](#fr-report-003--visibility-intervention)–[FR-REPORT-005](#fr-report-005--reported-review-routing); [FR-REVIEW-005](#fr-review-005--creator-response)–[FR-REVIEW-006](#fr-review-006--reported-review-handling); [FR-SERVICE-003](#fr-service-003--service-publication)–[FR-SERVICE-004](#fr-service-004--service-availability), [FR-SERVICE-006](#fr-service-006--service-category); [FR-TRUST-004](#fr-trust-004--verification-submission)–[FR-TRUST-008](#fr-trust-008--resubmission); [NFR-SEC-002](#nfr-sec-002--business-and-grant-least-privilege) |
| [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) — Booking agreement preservation; PENDING DECISION | [DR-BOOK-001](#dr-book-001--booking-record)–[DR-BOOK-002](#dr-book-002--agreement-versions); [DR-DELIVERY-001](#dr-delivery-001--delivery-versions); [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence); [DR-SERVICE-001](#dr-service-001--services-and-prices); [ER-TEST-004](#er-test-004--financialstateconcurrency-tests); [FR-BOOK-002](#fr-book-002--conditional-job-request), [FR-BOOK-007](#fr-book-007--agreement-snapshot)–[FR-BOOK-010](#fr-book-010--price-consistency); [FR-DELIVERY-001](#fr-delivery-001--deliverable-submission), [FR-DELIVERY-004](#fr-delivery-004--client-approval)–[FR-DELIVERY-008](#fr-delivery-008--non-response-escalation), [FR-DELIVERY-010](#fr-delivery-010--completion-outcome); [FR-EARN-004](#fr-earn-004--gross-and-fee-breakdown), [FR-EARN-008](#fr-earn-008--historical-integrity); [FR-HUB-006](#fr-hub-006--unpublishing); [FR-JOB-007](#fr-job-007--hiring); [FR-MEDIA-009](#fr-media-009--deletion-propagation); [FR-PAY-008](#fr-pay-008--financial-event-history), [FR-PAY-012](#fr-pay-012--commission-calculation), [FR-PAY-014](#fr-pay-014--sandbox-commission-configuration); [FR-SERVICE-002](#fr-service-002--service-editing), [FR-SERVICE-008](#fr-service-008--usage-rights); [FR-VAULT-006](#fr-vault-006--asset-deletion); [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history) |
| [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) — AI permissions and usage; PENDING DECISION | [EI-AI-001](#ei-ai-001--ai-service); [FR-MATCH-004](#fr-match-004--business-need-description)–[FR-MATCH-007](#fr-match-007--no-ai-ranking), [FR-MATCH-009](#fr-match-009--no-results-guidance); [FR-STUDIO-001](#fr-studio-001--business-brief-draft)–[FR-STUDIO-007](#fr-studio-007--provider-usage-boundary); [NFR-COST-001](#nfr-cost-001--budget-controlled-operations); [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) |
| [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) — Privacy and operational responsibility; PENDING DECISION | [DR-CONSENT-001](#dr-consent-001--permissionsnotices-records); [DR-TRUST-001](#dr-trust-001--verification-outcomes)–[DR-TRUST-002](#dr-trust-002--conditional-verification-evidence); [EI-AI-001](#ei-ai-001--ai-service); [EI-AUTH-001](#ei-auth-001--authentication-provider); [EI-OBS-001](#ei-obs-001--monitoringoperations); [EI-TRUST-001](#ei-trust-001--identity-verification-interface); [FR-AUTH-001](#fr-auth-001--phone-registration); [FR-DATA-001](#fr-data-001--personal-data-access-request), [FR-DATA-005](#fr-data-005--retention-execution); [FR-EARN-007](#fr-earn-007--shareable-record); [FR-MATCH-004](#fr-match-004--business-need-description); [FR-STUDIO-001](#fr-studio-001--business-brief-draft)–[FR-STUDIO-003](#fr-studio-003--content-drafting), [FR-STUDIO-007](#fr-studio-007--provider-usage-boundary); [FR-TRUST-009](#fr-trust-009--pending-evidence-handling); [NFR-PRIV-001](#nfr-priv-001--purposeminimisation), [NFR-PRIV-003](#nfr-priv-003--retentiondeletion)–[NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations); [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging) |
| [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) — Backup and recovery objectives; PENDING TECHNICAL EVALUATION | [EI-OBS-001](#ei-obs-001--monitoringoperations); [EI-STORAGE-001](#ei-storage-001--media-storage); [ER-AUTO-005](#er-auto-005--operational-separation); [ER-RELEASE-003](#er-release-003--compatibility-and-rollback); [ER-TEST-007](#er-test-007--recovery-and-deployment-checks); [FR-DATA-005](#fr-data-005--retention-execution); [FR-EARN-007](#fr-earn-007--shareable-record); [NFR-AVAIL-001](#nfr-avail-001--working-hours-availability); [NFR-OBS-003](#nfr-obs-003--operational-failure-visibility); [NFR-PRIV-003](#nfr-priv-003--retentiondeletion); [NFR-RECOVERY-001](#nfr-recovery-001--recovery-objectives)–[NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) |
| [DEC-032](02-requirements-clarification.md#dec-032--deployment-and-environment-verification) — Deployment and environment verification; PENDING TECHNICAL EVALUATION | [NFR-OBS-002](#nfr-obs-002--healthreadinessavailability); [NFR-PRIV-005](#nfr-priv-005--processors-and-hosting-locations) |
| [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment) — Isolated testing environment; PENDING TECHNICAL EVALUATION | [ER-AUTO-004](#er-auto-004--local-and-ci-parity); [ER-DEV-004](#er-dev-004--local-postgresql-evaluation)–[ER-DEV-005](#er-dev-005--configuration-and-fixtures); [ER-TEST-003](#er-test-003--layered-isolated-tests)–[ER-TEST-004](#er-test-004--financialstateconcurrency-tests), [ER-TEST-007](#er-test-007--recovery-and-deployment-checks); [NFR-PERF-003](#nfr-perf-003--api-responsiveness); [NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration); [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload) |
| [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership) — Iteration calendar and workstream ownership; PENDING DECISION | [ER-DEV-006](#er-dev-006--onboardingtroubleshooting); [ER-DOC-001](#er-doc-001--contribution-and-readme-guidance), [ER-DOC-003](#er-doc-003--engineering-handover); [ER-GIT-001](#er-git-001--branch-and-commit-conventions)–[ER-GIT-002](#er-git-002--pr-and-ownership-expectations); [NFR-MAINT-001](#nfr-maint-001--proportional-reusable-design); [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload)–[NFR-SCALE-002](#nfr-scale-002--growth-assumptions) |
| [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority) — Architectural decision authority; PENDING DECISION | [ER-DOC-002](#er-doc-002--consistent-navigation-and-history); [ER-GIT-001](#er-git-001--branch-and-commit-conventions)–[ER-GIT-004](#er-git-004--ready-and-done); [ER-RELEASE-002](#er-release-002--release-ownership-and-checks); [NFR-MAINT-001](#nfr-maint-001--proportional-reusable-design) |
| [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) — Notification events and channels; PENDING DECISION | [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information); [EI-MSG-001](#ei-msg-001--messaging-provider); [FR-AUTH-013](#fr-auth-013--verification-delivery-failure); [FR-BOOK-006](#fr-book-006--acceptance-deadline); [FR-NOTIFY-001](#fr-notify-001--essential-event-notification)–[FR-NOTIFY-008](#fr-notify-008--browser-push-option); [NFR-OBS-003](#nfr-obs-003--operational-failure-visibility); [NFR-RELIABILITY-001](#nfr-reliability-001--recoverable-failures)–[NFR-RELIABILITY-002](#nfr-reliability-002--bounded-retry) |
| [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) — Account recovery and privileged access; PENDING DECISION | [DR-ACCOUNT-001](#dr-account-001--account-information); [DR-ADMIN-001](#dr-admin-001--administrative-activity-evidence); [DR-CONTACT-001](#dr-contact-001--contact-verification-information); [DR-MEMBER-001](#dr-member-001--business-memberships); [DR-ROLE-001](#dr-role-001--roles-and-grants); [EI-AUTH-001](#ei-auth-001--authentication-provider); [FR-ACCOUNT-002](#fr-account-002--contact-replacement)–[FR-ACCOUNT-003](#fr-account-003--session-revocation); [FR-ADMIN-001](#fr-admin-001--verification-queue)–[FR-ADMIN-008](#fr-admin-008--privilege-removal); [FR-AUTH-001](#fr-auth-001--phone-registration)–[FR-AUTH-006](#fr-auth-006--login), [FR-AUTH-008](#fr-auth-008--session-expiry)–[FR-AUTH-013](#fr-auth-013--verification-delivery-failure); [FR-BOOK-001](#fr-book-001--direct-service-request), [FR-BOOK-018](#fr-book-018--action-permissions); [FR-DATA-001](#fr-data-001--personal-data-access-request)–[FR-DATA-004](#fr-data-004--account-closure-request); [FR-DISPUTE-004](#fr-dispute-004--review-assignment); [FR-NOTIFY-002](#fr-notify-002--contact-verification-notification); [FR-REFUND-002](#fr-refund-002--refund-decision); [FR-TRUST-002](#fr-trust-002--business-manager-assurance); [NFR-PRIV-002](#nfr-priv-002--user-information-rights); [NFR-SEC-001](#nfr-sec-001--private-authentication-boundary)–[NFR-SEC-004](#nfr-sec-004--administrative-mfa), [NFR-SEC-006](#nfr-sec-006--input-and-file-validation)–[NFR-SEC-007](#nfr-sec-007--administrative-auditability) |
| [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion) — PWA inclusion; PENDING DECISION | [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information); [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [EI-UI-001](#ei-ui-001--user-interface); [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance); [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts)–[FR-OFFLINE-009](#fr-offline-009--background-support-fallback); [FR-PWA-001](#fr-pwa-001--installability)–[FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [NFR-ACCESS-001](#nfr-access-001--wcag-objective); [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix); [NFR-PERF-001](#nfr-perf-001--initial-usable-load), [NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection) |
| [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality) — Minimum offline functionality; PENDING DECISION | [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information); [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance); [FR-NOTIFY-008](#fr-notify-008--browser-push-option); [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts)–[FR-OFFLINE-009](#fr-offline-009--background-support-fallback); [FR-PWA-001](#fr-pwa-001--installability)–[FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [NFR-PERF-002](#nfr-perf-002--repeat-load-efficiency), [NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection); [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy) |
| [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) — Browser and device support; PENDING TECHNICAL EVALUATION | [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [EI-DEVICE-001](#ei-device-001--mobile-device-interface); [EI-UI-001](#ei-ui-001--user-interface); [ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance)–[ER-TEST-006](#er-test-006--accessibilitymanual-methods); [FR-PWA-001](#fr-pwa-001--installability)–[FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [NFR-ACCESS-001](#nfr-access-001--wcag-objective)–[NFR-ACCESS-002](#nfr-access-002--touchreadabilitymotion); [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix); [NFR-PERF-001](#nfr-perf-001--initial-usable-load)–[NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection) |
| [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) — Offline synchronisation and conflicts; PENDING TECHNICAL EVALUATION | [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information); [DR-PAY-001](#dr-pay-001--payment-event-information); [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [EI-PAY-001](#ei-pay-001--payment-sandbox); [ER-RELEASE-003](#er-release-003--compatibility-and-rollback); [ER-TEST-004](#er-test-004--financialstateconcurrency-tests)–[ER-TEST-005](#er-test-005--pwa-and-physical-device-acceptance); [FR-BOOK-002](#fr-book-002--conditional-job-request), [FR-BOOK-015](#fr-book-015--concurrent-transitions)–[FR-BOOK-016](#fr-book-016--duplicate-requests); [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts)–[FR-OFFLINE-009](#fr-offline-009--background-support-fallback); [FR-PAY-007](#fr-pay-007--duplicate-payment-events); [FR-PWA-004](#fr-pwa-004--application-update-detection)–[FR-PWA-005](#fr-pwa-005--user-controlled-activation), [FR-PWA-008](#fr-pwa-008--cache-lifecycle), [FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup); [NFR-INTEGRITY-002](#nfr-integrity-002--agreement-and-financial-history)–[NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety); [NFR-OBS-003](#nfr-obs-003--operational-failure-visibility); [NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection); [NFR-PRIV-006](#nfr-priv-006--offlineshared-device-privacy); [NFR-RELIABILITY-001](#nfr-reliability-001--recoverable-failures)–[NFR-RELIABILITY-003](#nfr-reliability-003--background-work-accountability) |
| [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications) — Browser push notifications; PENDING TECHNICAL EVALUATION | [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [EI-MSG-001](#ei-msg-001--messaging-provider); [FR-NOTIFY-008](#fr-notify-008--browser-push-option) |
| [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment) — Local development environment; PENDING TECHNICAL EVALUATION | [ER-AUTO-001](#er-auto-001--common-command-interface); [ER-DEV-001](#er-dev-001--reproducible-setup)–[ER-DEV-006](#er-dev-006--onboardingtroubleshooting) |
| [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) — PostgreSQL Database Engine; APPROVED — DATABASE ENGINE ONLY | [ER-DEV-004](#er-dev-004--local-postgresql-evaluation); [ER-RELEASE-003](#er-release-003--compatibility-and-rollback); [ER-TEST-004](#er-test-004--financialstateconcurrency-tests), [ER-TEST-007](#er-test-007--recovery-and-deployment-checks); [NFR-INTEGRITY-001](#nfr-integrity-001--approved-relational-engine), [NFR-INTEGRITY-003](#nfr-integrity-003--duplicateconcurrent-transaction-safety); [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups)–[NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) |
| [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation) — Package manager and runtime standardisation; PENDING TECHNICAL EVALUATION | [ER-AUTO-001](#er-auto-001--common-command-interface), [ER-AUTO-004](#er-auto-004--local-and-ci-parity); [ER-DEV-001](#er-dev-001--reproducible-setup)–[ER-DEV-002](#er-dev-002--runtimepackagelock-consistency) |
| [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) — Test-driven development; PENDING TECHNICAL EVALUATION | [ER-GIT-004](#er-git-004--ready-and-done); [ER-TEST-001](#er-test-001--tdd-method)–[ER-TEST-006](#er-test-006--accessibilitymanual-methods) |
| [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) — Engineering automation and quality standards; PENDING TECHNICAL EVALUATION | [ER-AUTO-001](#er-auto-001--common-command-interface)–[ER-AUTO-005](#er-auto-005--operational-separation); [ER-DEV-005](#er-dev-005--configuration-and-fixtures)–[ER-DEV-006](#er-dev-006--onboardingtroubleshooting); [ER-DOC-001](#er-doc-001--contribution-and-readme-guidance)–[ER-DOC-003](#er-doc-003--engineering-handover); [ER-GIT-004](#er-git-004--ready-and-done); [ER-TEST-002](#er-test-002--characterisation)–[ER-TEST-003](#er-test-003--layered-isolated-tests); [FR-NOTIFY-004](#fr-notify-004--retry-and-escalation)–[FR-NOTIFY-005](#fr-notify-005--duplicate-notification-control); [NFR-MAINT-001](#nfr-maint-001--proportional-reusable-design); [NFR-OBS-001](#nfr-obs-001--structured-correlation); [NFR-PERF-004](#nfr-perf-004--frontend-bundle-budget); [NFR-RELIABILITY-002](#nfr-reliability-002--bounded-retry)–[NFR-RELIABILITY-003](#nfr-reliability-003--background-work-accountability); [NFR-SEC-005](#nfr-sec-005--secrets-and-sensitive-logging) |
| [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) — Git workflow and contribution standards; PENDING TECHNICAL EVALUATION | [ER-DOC-001](#er-doc-001--contribution-and-readme-guidance); [ER-GIT-001](#er-git-001--branch-and-commit-conventions)–[ER-GIT-004](#er-git-004--ready-and-done) |
| [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) — Release and versioning strategy; PENDING TECHNICAL EVALUATION | [EI-BROWSER-001](#ei-browser-001--browserinstalled-interaction); [ER-DOC-003](#er-doc-003--engineering-handover); [ER-RELEASE-001](#er-release-001--version-and-changelog-conventions)–[ER-RELEASE-003](#er-release-003--compatibility-and-rollback); [ER-TEST-007](#er-test-007--recovery-and-deployment-checks); [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix); [NFR-RECOVERY-003](#nfr-recovery-003--tested-restoration) |
| [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) — Media upload recovery; PENDING TECHNICAL EVALUATION | [EI-STORAGE-001](#ei-storage-001--media-storage); [FR-MEDIA-004](#fr-media-004--upload-progress)–[FR-MEDIA-009](#fr-media-009--deletion-propagation); [NFR-PERF-005](#nfr-perf-005--image-and-bandwidth-delivery) |
| [DEC-051](02-requirements-clarification.md#dec-051--localisation) — Localisation; PENDING DECISION | [EI-DEVICE-001](#ei-device-001--mobile-device-interface); [EI-UI-001](#ei-ui-001--user-interface); [FR-MATCH-003](#fr-match-003--geographic-discovery); [FR-PAY-012](#fr-pay-012--commission-calculation); [FR-SERVICE-007](#fr-service-007--service-areas); [NFR-ACCESS-002](#nfr-access-002--touchreadabilitymotion); [NFR-LOC-001](#nfr-loc-001--money-representation)–[NFR-LOC-003](#nfr-loc-003--regional-phonearealanguage) |

## Appendix E — Source References and Validation Summary

### E.1 Evidence and search boundaries

The original draft used roadmap v0.3; this refinement read the complete v0.4 roadmap, corrected D-01, all 51 D-02 records, both authoritative specifications, PRODUCT, DESIGN, README and historic design. Relevant domain/migration/test/configuration sources were inspected read-only. No real application records or secrets are needed. Absent features rely on D-01's full API/schema/adaptor/search inventories plus relevant code, not a claim about external deployed systems.

| Area | Repository evidence |
|---|---|
| Accounts/contact | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/adapters/messaging.ts:6-24` |
| Trust/consent | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:33-51`; `api/routes/creator-review.mjs:39-45`; `api/domains/accounts/terms.mjs:1-17` |
| Booking/jobs/reviews | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307,353-448`; `api/domains/marketplace/jobs.ts:126-300`; `api/domains/marketplace/reviews.ts:43-88` |
| Assets/Hub/money | `api/domains/vault/vault.ts:6-9,94-179`; `api/domains/creators/hub.ts:158-194,283-391,398-480,489-555`; `api/domains/payments/settlement.mjs:1-114` |
| SQLite/regional | `api/adapters/db.ts:3-47`; `api/config.mjs:18-28`; `web/src/lib/format.ts:1-26`; `api/domains/trust/checks.ts` |
| Engineering/config/test context | `package.json:5-20,42-44`; `.github/workflows/ci.yml:3-52`; `scripts/dev.mjs:6-32`; `tests/e2e/playwright.config.ts:5-28`; `Dockerfile:4-21` |
| Confirmations | D-02 DEC-044 supplied System Designer confirmation, 15 December 2026; all other outcomes pending |
| Engineering principles | Supplied assignment and [ISO public requirements-engineering description](https://www.iso.org/standard/72089.html); no certification or full-standard claim |

### E.2 Validation and limitations

Inventory counts use unique authoritative requirement headings and AC rows, excluding original BRs, scope exclusions and repeated indexes. All original criteria retain their IDs; six FR and twelve EI cases have appended identifiers. Approval/class and implementation totals are independent. Cross-validation checks requirements/rules/DEC/AUD/ADR/SD references, paths/line bounds, links/anchors, tables/headings/fences and financial examples before roadmap maintenance.

Current v0.2 inventory: **323 requirements** (214 FR, 43 NFR, 26 DR, 28 ER, 12 EI), with **125 CONFIRMED, 99 PROPOSED and 99 CONDITIONAL** classifications. **555 criteria** preserve all 537 original IDs and add six FR proof/financial cases plus separate failure cases for twelve external interfaces. **285 functional requirement/rule relationships** are bidirectional after correcting five irrelevant associations and replacing one overly narrow rule association. Original BR priorities and the 51-decision outcome baseline are unchanged.

Source/document checks are not stakeholder agreement, a measured performance result, privacy certification or defect closure. No acceptance criterion is reported passing. Only D-03/D-04 and roadmap may change; D-01/D-02/root docs/unrelated untracked work and Git branch/HEAD/index are preserved. No application test/build/service/provider/migration or Phase 3 activity is performed.

### E.3 Quality refinement and change history

| Version | Date (Africa/Johannesburg) | Change / review status |
|---|---|---|
| 0.1 | 15 December 2026 | Initial SRS draft and cross-document checks; stakeholder requirements review pending |
| 0.2 | 15 December 2026 | Targeted refinement following the initial independent document-quality review: all 537 original criteria reviewed, specific outcomes/actors, justified priority/approval provenance, shared conventions and repaired semantic mappings; formal acceptance and independent review of this revision remain pending |

#### Approval classification corrections

| Requirement | Previous | Revised | Justification |
|---|---|---|---|
| [FR-VAULT-005](#fr-vault-005--fingerprint-check) | CONFIRMED | PROPOSED | Fingerprint comparison is valuable implemented product context but BR-02 does not independently mandate it; truthful meaning remains binding whenever shown. |
| [FR-SERVICE-007](#fr-service-007--service-areas) | CONDITIONAL | CONFIRMED | Previously conditional capability incorrectly implied service-area support could be omitted despite BR-02. |
| [FR-MATCH-003](#fr-match-003--geographic-discovery) | CONDITIONAL | CONFIRMED | Mandatory geographical discovery remains confirmed while its exact matching policy is unresolved. |

No other requirement approval classification changes. Rule classifications remain 50 CONFIRMED / 21 PROPOSED / 58 CONDITIONAL; safeguards within enabled capabilities do not approve their pilot inclusion.

#### Priority and provenance corrections

Every changed record is listed below. A source-only correction may retain the numeric MoSCoW value; these do not count as priority-value changes. There are **61 changed priority values** and **102 clarified provenance records**. The original fourteen BR priorities are untouched.

| Requirement | Previous priority | Revised priority | Corrected provenance / applicability |
|---|---|---|---|
| [FR-VAULT-005](#fr-vault-005--fingerprint-check) | MUST | COULD | PRODUCT positioning/README and existing Vault integrity feature; proposed pilot exposure under DEC-007, not an obligation of BR-02 |
| [FR-SERVICE-007](#fr-service-007--service-areas) | MUST | MUST | BR-02 explicitly requires areas served; DEC-026/051 determine representation/eligibility parameters, not whether coverage exists |
| [FR-MATCH-003](#fr-match-003--geographic-discovery) | MUST | MUST | BR-03 explicitly requires geographical discovery; DEC-026/051 define area semantics and exceptions |
| [FR-PAY-010](#fr-pay-010--direct-payment-report) | MUST | SHOULD | Proposed SHOULD for payer reporting under DEC-001; BR-06 mandates sandbox, not direct-payment records |
| [FR-PAY-011](#fr-pay-011--creator-receipt-acknowledgement) | MUST | SHOULD | Conditional recipient acknowledgement under DEC-001 and DEC-019; SHOULD is proposed, the confirmation method remains unapproved, and BR-06 requires sandbox payments rather than direct-payment recording. |
| [FR-REFUND-007](#fr-refund-007--external-refund-report) | MUST | SHOULD | Conditional recording of a refund made outside Rebook under DEC-001 and DEC-018; SHOULD is proposed, the record does not reverse or transfer money, and BR-06 requires sandbox refunds rather than external-refund recording. |
| [FR-BOOK-002](#fr-book-002--conditional-job-request) | MUST | COULD | Proposed job-based scope under DEC-009; ordinary BR-05 booking remains MUST |
| [FR-VAULT-007](#fr-vault-007--quota-feedback) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-SERVICE-004](#fr-service-004--service-availability) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-SERVICE-008](#fr-service-008--usage-rights) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-BOOK-008](#fr-book-008--agreement-content) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-BOOK-009](#fr-book-009--agreement-amendment) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-MATCH-007](#fr-match-007--no-ai-ranking) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-PAY-008](#fr-pay-008--financial-event-history) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-PAY-009](#fr-pay-009--reconciliation) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-PAY-012](#fr-pay-012--commission-calculation) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-REFUND-004](#fr-refund-004--partial-sandbox-refund) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-REFUND-008](#fr-refund-008--refund-history-access) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-DISPUTE-004](#fr-dispute-004--review-assignment) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-REVIEW-006](#fr-review-006--reported-review-handling) | MUST | SHOULD | Independent proposed feature/detail priority; cited DEC governs adoption, while parent integrity/exception constraints still apply |
| [FR-DISPUTE-007](#fr-dispute-007--appeal) | MUST | COULD | Independent proposed optional policy/capability; no parent BR mandates this extension |
| [FR-REVIEW-005](#fr-review-005--creator-response) | MUST | COULD | Independent proposed optional policy/capability; no parent BR mandates this extension |
| [FR-NOTIFY-006](#fr-notify-006--preferences) | MUST | COULD | Independent proposed optional policy/capability; no parent BR mandates this extension |
| [FR-NOTIFY-003](#fr-notify-003--delivery-status) | MUST | SHOULD | Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST |
| [FR-NOTIFY-004](#fr-notify-004--retry-and-escalation) | MUST | SHOULD | Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST |
| [FR-NOTIFY-005](#fr-notify-005--duplicate-notification-control) | MUST | SHOULD | Proposed delivery-status/retry implementation under DEC-036/047; BR-05 essential notifications remain MUST |
| [FR-AUTH-010](#fr-auth-010--recovery-request) | MUST | SHOULD | Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route |
| [FR-AUTH-011](#fr-auth-011--recovery-completion) | MUST | SHOULD | Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route |
| [FR-ACCOUNT-002](#fr-account-002--contact-replacement) | MUST | SHOULD | Proposed recovery/contact-management capability under DEC-037; proof/least-privilege safeguards bind any enabled route |
| [FR-PWA-001](#fr-pwa-001--installability) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-002](#fr-pwa-002--install-metadata-and-icons) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-003](#fr-pwa-003--standalone-launch) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-004](#fr-pwa-004--application-update-detection) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-005](#fr-pwa-005--user-controlled-activation) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-006](#fr-pwa-006--offline-fallback) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-007](#fr-pwa-007--connectivity-indication) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-008](#fr-pwa-008--cache-lifecycle) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-009](#fr-pwa-009--compatibility-and-degradation) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-PWA-010](#fr-pwa-010--storage-and-account-cleanup) | SHOULD | SHOULD | Independent proposed PWA priority under DEC-038; BR-01 mobile/browser accessibility remains MUST |
| [FR-OFFLINE-001](#fr-offline-001--owned-text-drafts) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-002](#fr-offline-002--draft-recovery) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-003](#fr-offline-003--reconnection-review) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-004](#fr-offline-004--conflict-handling) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-006](#fr-offline-006--stale-public-content) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-007](#fr-offline-007--retry-state) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-OFFLINE-009](#fr-offline-009--background-support-fallback) | SHOULD | SHOULD | Proposed offline scope under DEC-038/039/041; privacy and online authority remain mandatory where used |
| [FR-MEDIA-001](#fr-media-001--format-and-limit-validation) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-003](#fr-media-003--data-light-previews) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-004](#fr-media-004--upload-progress) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-005](#fr-media-005--upload-cancellation) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-006](#fr-media-006--interrupted-upload-recovery) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-008](#fr-media-008--duplicate-media-operation) | MUST | SHOULD | Proposed media-management mechanism under DEC-020/050; original/privacy/integrity safeguards remain mandatory |
| [FR-MEDIA-007](#fr-media-007--resumable-transfer) | MUST | COULD | Conditional optional resumability/video/audio scope under DEC-020/050/011 |
| [FR-MEDIA-010](#fr-media-010--videoaudio-eligibility) | MUST | COULD | Conditional optional resumability/video/audio scope under DEC-020/050/011 |
| [FR-EARN-002](#fr-earn-002--simulated-separation) | SHOULD | MUST | Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records |
| [FR-EARN-003](#fr-earn-003--direct-payment-labels) | SHOULD | MUST | Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records |
| [FR-ANALYTICS-006](#fr-analytics-006--aggregated-reporting) | COULD | MUST | Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records |
| [FR-REPORT-002](#fr-report-002--report-evidence-access) | SHOULD | MUST | Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records |
| [FR-TRUST-009](#fr-trust-009--pending-evidence-handling) | SHOULD | MUST | Mandatory integrity/privacy constraint within the enabled capability: truth-over-hype and/or BR-14; does not elevate BR-09/10/11/13 or approve direct records |
| [FR-MATCH-005](#fr-match-005--relevant-recommendations) | MUST | MUST | Inherited BR-04 relevance and explanation obligation; public eligibility also BR-03 |
| [FR-MATCH-006](#fr-match-006--recommendation-explanations) | MUST | MUST | Inherited BR-04 relevance and explanation obligation; public eligibility also BR-03 |
| [FR-BOOK-012](#fr-book-012--cancellation) | MUST | MUST | BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy |
| [FR-BOOK-013](#fr-book-013--expiration) | MUST | MUST | BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy |
| [FR-BOOK-014](#fr-book-014--no-show-reporting) | MUST | MUST | BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy |
| [FR-DELIVERY-009](#fr-delivery-009--disputed-delivery) | MUST | MUST | BR-08 unsuccessful booking outcomes; exact eligibility/consequences remain the cited pending policy |
| [FR-AUTH-007](#fr-auth-007--logout) | MUST | MUST | BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037 |
| [FR-ACCOUNT-003](#fr-account-003--session-revocation) | MUST | MUST | BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037 |
| [FR-AUTH-009](#fr-auth-009--duplicate-account-conflicts) | MUST | MUST | BR-14 access/identity integrity within enabled authentication; exact proof/revocation/linking policy DEC-037 |
| [NFR-PERF-001](#nfr-perf-001--initial-usable-load) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-002](#nfr-perf-002--repeat-load-efficiency) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-003](#nfr-perf-003--api-responsiveness) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-004](#nfr-perf-004--frontend-bundle-budget) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-005](#nfr-perf-005--image-and-bandwidth-delivery) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-006](#nfr-perf-006--low-memory-operation) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-PERF-007](#nfr-perf-007--offline-startup-and-reconnection) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-SCALE-001](#nfr-scale-001--pilot-scale-workload) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-RELIABILITY-002](#nfr-reliability-002--bounded-retry) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-ACCESS-002](#nfr-access-002--touchreadabilitymotion) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [NFR-COMPAT-001](#nfr-compat-001--supported-client-capability-matrix) | MUST | SHOULD | Proposed engineering measurement/acceptance objective; BR mobile/accessibility/reliability goals remain confirmed, thresholds and optional scope require review |
| [DR-ROLE-001](#dr-role-001--roles-and-grants) | MUST | SHOULD | Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| [DR-FINANCE-001](#dr-finance-001--financial-amounts-and-policy-evidence) | MUST | SHOULD | Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| [DR-NOTIFY-001](#dr-notify-001--notificationattempt-information) | MUST | SHOULD | Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| [DR-OFFLINE-001](#dr-offline-001--owned-draftspending-local-information) | MUST | SHOULD | Proposed/conditional logical record design supporting its parent scope; protection/integrity constraints apply whenever retained |
| [DR-TRUST-002](#dr-trust-002--conditional-verification-evidence) | MUST | SHOULD | Conditional evidence-receipt/retention model DEC-003/024; mandatory BR-14 minimisation/access applies to any evidence received |
| [EI-ANALYTICS-001](#ei-analytics-001--analyticsreporting) | SHOULD | COULD | BR-13 remains COULD; reporting interface is conditional on DEC-006/023, with mandatory privacy within enabled reporting |
| [FR-VAULT-001](#fr-vault-001--private-upload) | MUST | MUST | Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007 |
| [FR-VAULT-002](#fr-vault-002--original-preservation) | MUST | MUST | Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007 |
| [FR-VAULT-003](#fr-vault-003--owned-download) | MUST | MUST | Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007 |
| [FR-VAULT-004](#fr-vault-004--asset-export) | MUST | MUST | Creator-ownership/original-integrity product principles within shared BR-02/05 assets and BR-14 privacy; standalone Vault UI remains DEC-007 |
| [FR-AUTH-006](#fr-auth-006--login) | MUST | MUST | Proposed MUST for authenticated access within the selected login/session strategy; BR-14 access protection is mandatory, but DEC-037 method adoption remains pending |
| [FR-AUTH-008](#fr-auth-008--session-expiry) | MUST | MUST | Mandatory validity guard within an enabled session mechanism under BR-14; proposed lifetime/renewal design and DEC-037 parameters remain unapproved |
| [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice) | MUST | SHOULD | Proposed account-guidance interface under DEC-037; no false-success/private-disclosure guard is weakened, and BR-01 does not mandate this particular notice mechanism |
| [NFR-SEC-003](#nfr-sec-003--credentialsession-protection) | MUST | MUST | Mandatory secret/session protection within enabled authentication under BR-14; detailed proposed controls and expiry/transport/recovery parameters require review |
| [NFR-SEC-006](#nfr-sec-006--input-and-file-validation) | MUST | MUST | Mandatory input/resource protection within enabled operations under BR-14 and integrity principles; exact proposed validation limits/case matrix await review |
| [NFR-RECOVERY-002](#nfr-recovery-002--protected-coordinated-backups) | MUST | MUST | Independent proposed MUST recovery objective from pilot recoverability needs; BR-14 constrains backup protection, not approval of a backup mechanism or interval |
| [NFR-OBS-001](#nfr-obs-001--structured-correlation) | MUST | SHOULD | Proposed structured-correlation mechanism under operational design; BR-14 requires safe diagnostic content but does not mandate structured logging/correlation tooling |
| [NFR-LOC-001](#nfr-loc-001--money-representation) | MUST | MUST | Proposed MUST precision objective within enabled monetary calculations; integer-cent context is retained while DEC-002/051 rounding/locale policy stays pending |
| [FR-AUTH-012](#fr-auth-012--registration-restrictions) | MUST | MUST | Mandatory eligibility enforcement within the cohort policy actually adopted under DEC-021/022/026/037; no age/document/geographic restriction approved by BR-01 alone |
| [FR-VAULT-006](#fr-vault-006--asset-deletion) | MUST | MUST | Mandatory owner/privacy lifecycle outcome for retained assets under BR-14; DEC-024 sets deletion/reference exceptions, not approval of the standalone Vault UI |
| [FR-MEDIA-009](#fr-media-009--deletion-propagation) | MUST | MUST | Mandatory approved privacy/consent withdrawal outcome for enabled media under BR-14; DEC-024/050 specifies copy/cache/retained-evidence treatment |
| [NFR-LOC-003](#nfr-loc-003--regional-phonearealanguage) | MUST | SHOULD | Proposed regional formatting/area/language convention under DEC-026/051; mandatory BR-01 phone support does not elevate every localisation enhancement |
| [FR-HUB-009](#fr-hub-009--visibility-control) | MUST | SHOULD | Proposed visibility/moderation mechanism under DEC-027 and BR-10 context; ownership, consent withdrawal and hidden-profile protection remain mandatory |

#### Relationship corrections

| Functional requirement | Removed association | Retained/replacement route and reason |
|---|---|---|
| [FR-ACCOUNT-004](#fr-account-004--access-restriction-notice) | RULE-TRUST-006 | RULE-ROLE-001 — An account-access restriction notice is not a verification case decision/resubmission; retain its ownership/access rule. |
| [FR-HUB-008](#fr-hub-008--reputation-display) | RULE-VAULT-005 | RULE-REVIEW-001 — Work/review reputation display is not a byte-fingerprint comparison; completed-review eligibility remains its rule. |
| [FR-TRUST-003](#fr-trust-003--business-verification) | RULE-TRUST-005 | RULE-TRUST-006 — General business review outcomes require the verification-decision rule; informal-route evidence belongs specifically to FR-TRUST-011. |
| [FR-REFUND-008](#fr-refund-008--refund-history-access) | RULE-DISPUTE-005 | RULE-PAY-005 — Refund-history access is not dispute closure/history; retain financial evidence/reconciliation linkage. |
| [FR-REVIEW-006](#fr-review-006--reported-review-handling) | RULE-REVIEW-005 | RULE-HUB-003 — A review report/moderation request differs from a booking's dispute/refund eligibility effect; retain the moderation rule. |
| [FR-REPORT-005](#fr-report-005--reported-review-routing) | RULE-REVIEW-005 | RULE-HUB-003 — Reported-review routing is moderation; dispute/refund eligibility remains FR-REVIEW-007. |

These changes remove six old edges and add one replacement: 290 − 6 + 1 = **285**. Other requirement/rule relationships remain unchanged. Reverse links and decision/index projections are updated from authoritative definitions.

### E.4 Semantic consistency review

All authoritative requirement definitions and criteria were considered, with operation-by-operation review of financial, booking, access, privacy and offline cases and representative review across every remaining domain. Structural checks supplement this review; matching regex counts do not prove policy correctness or stakeholder acceptance.

| Relationship reviewed | Consistent boundary / unresolved decision |
|---|---|
| Phone registration / email authentication | BR-01 phone path mandatory; retained email/Google methods remain conditional DEC-037. |
| Contact / identity verification | Proof of contact changes no identity/trading assurance; DEC-003/004 governs identity route. |
| Identity / publication review | Identity checks are distinct from creative publication/quality review; DEC-027 does not grant identity authority. |
| Membership / global roles | Business-specific and case-purpose relationships survive global/multiple roles; DEC-037 grant details pending. |
| Public samples / private originals | Public derivative permission does not grant original access; BR-14 and ownership apply. |
| Shared assets / standalone Vault | Shared protection/portability retained; UI and fingerprint pilot exposure DEC-007 remain separate. |
| Direct / job-based bookings | BR-05 direct journey retained; job integration conditional DEC-009. |
| Implemented jobs / pilot inclusion | Existing application/hire code is not scope approval; DEC-009 outstanding. |
| Acceptance / payment confirmation | Creator acceptance is a work decision, not provider payment evidence; DEC-001. |
| Completion / genuine earnings | Completed work also needs eligible payment evidence; DEC-019. |
| Editable services / agreements | Accepted historical version preserved; expanded deliverable fields DEC-028. |
| Client inactivity / approval | No silent approval or release; timeouts and escalation DEC-015/025 remain pending. |
| Sandbox / direct records | BR-06 remains MUST; direct reporting supplementary/conditional DEC-001. |
| Confirmation / simulation | Local secured/settlement flags remain simulated; no genuine transfer claim. |
| Release / disputes | Release meets current approved prerequisites, including any adopted dispute restriction; DEC-017 dependency made explicit. |
| Refund approval / completion | Decision is distinct from execution evidence; DEC-018. |
| Commission recommendation / tariff | Five models illustrative; DEC-002 not answered. |
| Self-report / independently verified income | Payer/creator evidence labelled accurately; no certification or provider confirmation inferred. |
| Reviews / unsuccessful work | Completed eligibility retained; dispute/refund consequences DEC-017/018, reported-review moderation separate DEC-027. |
| AI draft / human approval | Human approves identified content version; AI has no financial authority. |
| Matching / Studio inclusion | BR-04 relevant explained discovery independent of DEC-008 Studio scope. |
| PWA / ordinary browser | Installation proposed DEC-038; supported browser access retained. |
| Draft / authoritative action | Local preparation creates no accepted booking/payment/admin result; DEC-039/041. |
| Recovery / logout cleanup | Same-account recovery only within approved retention; no cross-account restoration; DEC-024/041. |
| Partial upload / completed media | Incomplete transfer not delivered; adopted retry produces one intact completed asset; DEC-050. |
| PostgreSQL / migration | Engine only approved DEC-044; SQLite remains implemented, access/hosting/migration pending. |
| Engineering proposal / tooling | Docker/TDD/Make/scripts/release conventions remain DEC-043–049 recommendations, not implementation. |
| Dashboard / mandatory exceptions | BR-10 priority unchanged; BR-08 resolution duty independent of dashboard scope. |
| Privacy / identity route | BR-14 remains mandatory for manual or provider route; retention/privacy responsibilities DEC-024/030. |
| Drafting / stakeholder acceptance | This revision refines authoring; formal review, targets and decisions remain open. |

Quality checks cover observable state/content/evidence, initiating versus affected actor, scope/priority provenance, decision-table alignment and the five illustrative financial models. **Remaining limitations:** unapproved thresholds/workloads/periods/grants and business policies still prevent final acceptance of affected cases; no independently reviewed v0.2 baseline is asserted. No application, provider, device, financial or restoration test is executed by this refinement. No target architecture, physical data design or Phase 3 model is produced.
