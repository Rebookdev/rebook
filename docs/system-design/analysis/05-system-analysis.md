# Rebook — System Analysis

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document / version | D-05 / 0.1 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Created / last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Product and Workstream Review |
| Source baseline | [Roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.5 was the planning baseline when these drafts were authored; v0.6 is the current roadmap, synchronised with their Phase 3 status (IN PROGRESS; stakeholder acceptance and Phase 3 completion remain pending); [D-01 audit](../audits/01-existing-system-audit.md) corrected v0.1; [D-02](../requirements/02-requirements-clarification.md) v0.1; [D-03](../requirements/03-software-requirements-specification.md) v0.2; [D-04](../requirements/04-business-rules.md) v0.2 |
| Repository / branch / referenced HEAD | rebook / docs/system-design / ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Review boundary | Author source/model consistency checks only; stakeholder/lead walkthrough, formal acceptance and runtime evidence pending |
| Database boundary | SQLite remains implemented; DEC-044 approves PostgreSQL target engine only; no migration or access/provider choice |

## Table of Contents

1. [Purpose and analysis boundary](#1-purpose-and-analysis-boundary)
2. [Evidence and method](#2-evidence-and-method)
3. [Compact analysis overview](#3-compact-analysis-overview)
4. [Actors and authority boundaries](#4-actors-and-authority-boundaries)
5. [Capabilities and pilot boundary](#5-capabilities-and-pilot-boundary)
6. [External parties and manual operations](#6-external-parties-and-manual-operations)
7. [Assumptions, constraints and pending decisions](#7-assumptions-constraints-and-pending-decisions)
8. [Analysis handoffs and review](#8-analysis-handoffs-and-review)
9. [Validation and limitations](#9-validation-and-limitations)

## 1. Purpose and analysis boundary

Rebook connects South African creatives with small businesses and potentially individual clients. The pilot context is one Johannesburg township, initially tens of participants, approximately 11 part-time student developers across nine workstreams and near-zero spending. System Design coordinates meaning and dependencies; it does not grant policy, expenditure or operational access.

This phase describes actors, information transformations, normal/exception processes and gaps. It does not choose a target architectural style, framework, provider, ORM, deployment topology or physical data model. A DFD process is a business information transformation, not a proposed service; a logical store is an information category, not a table or technology choice. Detailed booking/payment states belong to Phase 6.

Iteration 0 remains **11 January 2027**, Gate 1 **24 January 2027**, Gate 2 **21 March 2027**. PM confirms assessment weeks and iteration boundaries; no new deadline is inferred.

## 2. Evidence and method

| Basis | Use and limit |
|---|---|
| AS-IS — VERIFIED IN CODE / audit | Current behaviour is based on D-01 and relevant source inspection; deployment/runtime/provider/device behaviour is not established by source |
| CONFIRMED | Original BR priorities and source-backed constraints; PostgreSQL engine selection DEC-044 only is newly approved technology |
| PROPOSED | System Designer recommendation or supporting mechanism; no approval inferred from a model |
| CONDITIONAL | Flow is active only under its cited scope/policy/authority decision; unknown parameters remain visible |
| NOT VERIFIED | Missing runtime, rendering, deployment, device or organisational evidence; no invented pass |

The complete baseline documents were read. D-03 defines capabilities, per-operation actors and criteria; D-04 defines governing conditions. Models retain their distinction between feature inclusion and safeguards within an enabled feature. [PRODUCT](../../../PRODUCT.md), [DESIGN](../../../DESIGN.md), [README](../../../README.md) and [historical analysis](../../rebook/system-analysis.md)/[design](../../rebook/system-design.md) are supporting context, not superior decision authority.

Known conflicts are retained: PRODUCT excludes public jobs although code/README include them (DEC-009); existing payments/earnings are simulated rather than the mandatory BR-06 sandbox lifecycle (DEC-001); manual ID evidence differs from the proposed outcome-only approach (DEC-003/024); old SQLite design text does not override approved target PostgreSQL (DEC-044). Visual/mobile conventions stay Rebook's existing design baseline.

### Principal implementation evidence

| Concern | Evidence |
|---|---|
| Accounts and business memberships | `api/domains/accounts/accounts.ts:5-19,33-50,107-113,139-196,225-239`; `api/routes/auth.mjs:32-83` |
| Contact delivery and proof | `api/adapters/messaging.ts:6-24`; `api/domains/trust/verification.ts:165-204`; `api/routes/trust.mjs:9-18` |
| Manual verification and evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-51`; `db/migrations/004_trust.sql:20-46` |
| Originals, publication and delivery | `api/domains/vault/vault.ts:6-9,94-179`; `api/domains/creators/hub.ts:158-194,356-391`; `api/routes/bookings.mjs:174-210`; `api/domains/creators/hub.ts:158-194,283-391,398-480,489-555`; `api/routes/creator-review.mjs:39-45,83-145` |
| Discovery, optional AI and jobs | `api/domains/marketplace/matching.ts:207-260`; `api/domains/studio/studio.ts`; `api/routes/studio.mjs:10-23`; `api/domains/marketplace/jobs.ts:126-300`; `db/migrations/005_marketplace.sql:8-42`; `db/migrations/007_job_invites.sql:2-9` |
| Work agreement and history | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |
| Financial projections/reviews | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226`; `api/domains/marketplace/reviews.ts:43-88`; `api/routes/bookings.mjs:155-170` |
| Current operations and validation limits | `api/routes/trust.mjs:33-51`; `api/routes/creator-review.mjs:83-145`; D-01 Appendix A and AUD-009; `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; D-01 Sections 9/23/25 and AUD-012/015/017/020; `render.yaml`; `vercel.json`; `Dockerfile`; D-01 Section 22/AUD-006/013/015 |

Absence statements rely on D-01's complete endpoint/schema/search inventories and relevant modules. They do not assert that an external deployed service was probed. Current counts remain 25 functional areas/nine backend directories, 109 method/path combinations, 29 tables including migration tracking, 18 test files/121 static cases and 21 findings. The audit's **NOT READY FOR PILOT** conclusion and preliminary KEEP 9/REFACTOR 25/REBUILD 2 remain unchanged.

## 3. Compact analysis overview

| Question | Current and requirements-level answer | Detailed analysis |
|---|---|---|
| Who interacts? | Visitor, creator, business-specific manager, conditional individual client, distinct reviewers/operators, configured providers and scoped system processes | Section 4; [use cases](06-use-case-specification.md) |
| What crosses the boundary? | Account/proof, owned media/permission, search/briefs, work agreements/deliveries/reviews, financial evidence and private case decisions | [DFD catalogue and balancing](07-data-flow-diagrams.md) |
| What works now? | Email/Google sessions, private originals/exports, consented public copies/services, discovery/matching, positive booking/revision/review loop and simulated CSV | [AS-IS workflow comparison](08-business-workflows.md#2-as-is-journey-and-requirements-boundaries) |
| What is absent or unsafe to infer? | Phone-only signup, real message delivery, required sandbox attempts/events/refunds, unsuccessful booking resolution, full privacy/recovery/administrative evidence | [gap analysis](09-gap-analysis.md) |
| What remains a choice? | Scope, financial/verification/retention/authority policies, providers and engineering options; one approved engine does not settle implementation | Section 7; D-02 |
| What is produced? | Draft analysis and behavioural models, not an accepted target architecture or implementation | Section 8 |

The intended Vault → Hub → Studio → Marketplace → Earnings journey exists as connected pieces with gaps: portfolio publication uses Vault copies, Studio content can supply an approved brief, booking delivery uses private Vault assets, and approved bookings drive **simulated** earnings. Standalone Vault/Studio/job inclusion is pending; shared original protection/portability must not be silently removed. Matching is mandatory independently of Studio. A completed booking is not proof of paid work.

## 4. Actors and authority boundaries

Actor classes below reuse D-03 Section 7, not new global roles. Per-operation initiating versus affected actors are specified in D-06 and D-03 Section 12.1.

| Actor/context | Initiation and responsibility | Required relationship / restriction |
|---|---|---|
| Guest/public visitor | Read permitted public content; search within the route's actual authentication boundary | No private originals, verification evidence, work decisions or staff actions |
| Creator | Own profile/assets/offers; accept/decline assigned requests; submit/revise work; export owned records | Ownership and assigned-booking identity; cannot approve as requester or decide their own verification |
| Business manager | Represent the particular business for requests, work review and adopted hiring | Current membership in that business; global manager role does not grant another business |
| Individual client | Own personal request/review/payment-report actions if pilot participation approved | DEC-022/026 contact/eligibility policy; no business authority without separate membership |
| Identity reviewer | Review permitted identity cases under the selected assurance model | Separate purpose/case grant; no creative-quality or financial authority |
| Business-verification reviewer | Decide permitted business representation/trading cases | Business case purpose, not any publication-review grant; exact target allocation pending |
| Publication reviewer/moderator | Review permitted creative samples/reports and visibility | Configured AS-IS creator-review gate differs from identity admin; target policy DEC-027/037 |
| Administrative/operational support | Purpose-scoped oversight, review/referral and permitted grant management | Minimum/grants/owners DEC-005/013/025/035/037 pending; read-only oversight grants no refund execution |
| External provider | Supply accepted auth/AI evidence today, or future delivery/sandbox/identity evidence under adopted interfaces | Provider evidence is not human approval, party consent or unrestricted data processing |
| System process | Validate, record an attributable result, detect approved deadlines, reconcile evidence and enforce privacy | No impersonation, invented business policy or AI-set price; adopted automation/ownership still required |
| Cashier | Existing business-scoped campaign redemption context | Not currently required for pilot; no normal financial authority inferred |
| Learner/instructor | Existing Academy learning and instructor-grant contexts | Academy excluded from pilot; instructor is a capability/grant, not an automatic creator/global role |
| Mentor | Existing booking-assigned mentorship hooks | Mentored bookings not currently required; no normal payout/review assumption |

Current global roles are creator, manager, client, cashier, learner and admin (`api/domains/accounts/accounts.ts:5-19,33-50,107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`). Business memberships distinguish manager/cashier in a specific business. Creator-publication reviewers are configuration-dependent; instructors and mentors have domain-specific contexts. Multi-role accounts retain every resource/membership/state boundary. Target grants are analysis dependencies, not approved provisioning decisions.

## 5. Capabilities and pilot boundary

| Treatment | Capability boundary | Model route |
|---|---|---|
| Confirmed core | Phone registration/mobile access, owned public portfolios/services/areas, discovery/reasons, booking, sandbox lifecycle, eligible reviews, unsuccessful outcomes and privacy | D-06 UC-001/002/007–010/013–022/024/025/027/028; D-09 BR matrix |
| Original SHOULD | Identity assurance, administration and earnings; BR-09/10 elevations not approved | UC-005/006/029/030; mandatory privacy/exception duties independent |
| Original COULD | WhatsApp and analytics; BR-13 elevation unconfirmed | UC-031/032 |
| Conditional pilot scope | Individual participation, standalone Vault interface, Studio, public jobs, direct reports, PWA/offline, media hosting/resumption and extra languages | UC-006/007/011/012/023/026/033–035; D-02 decision gates |
| Explicit exclusions | Live platform payments, multiple townships, native apps and Academy | Do not create live financial or native/learning pilot flows |
| Not currently required | Campaign redemption/cashier and mentored bookings | Preserve existing code/evidence by reference; no deletion or normal pilot bonus/mentor allocation assumed |

Exact original priorities and all fourteen BRs are traced once in [D-09 Section 3](09-gap-analysis.md#3-business-requirements-gap-matrix). No additional business requirement or decision identifier is created.

## 6. External parties and manual operations

Existing integrations are configured Google authentication and optional Gemini; availability/credentials/deployment were not exercised. The SMS/email messenger is an interface with development logging, not an operational provider. No payment sandbox, WhatsApp or external identity-verification integration is implemented in the audited code.

Manual AS-IS work includes admin identity/business evidence review, optional creator publication review and profile-report resolution. Log-based extraction of a contact code is development/manual intervention, not safe operational message delivery. Booking disputes/refunds/expiry are not supplied by the existing report screens.

Target analysis permits an unselected sandbox and operational delivery interface, and an external or approved manual identity route, all constrained by D-02. Staff allocation, evidence audience, refund authority, escalation/appeal and support hours require explicit agreement. No person is assigned a new grant by being listed in a flow.

## 7. Assumptions, constraints and pending decisions

| Analysis assumption | Validation owner role / decision | Consequence if false |
|---|---|---|
| Confirmed BRs permit drafting before every parameter is answered | Product/PM/System Design; DEC-034/035 | Affected target models stay provisional until accepted; do not silently freeze recommendations |
| One service area and tens of participants remain the context | Product/PM; DEC-021/022/026/034 | Revisit actors, coverage, media volumes and measurement conditions |
| Correct business/case grants will be defined | Operations/product/Integration; DEC-013/025/027/037 | No final privileged workflow/implementation approval without authority |
| Real personal data has an approved category lifecycle | Privacy owner/Data/Cloud; DEC-003/024/030/031 | Evidence collection/retention and shared-device exceptions remain gated |
| Financial evidence models can distinguish sandbox and real outside records | Product/Integration/Data/QA; DEC-001/002/018/019/028 | Do not finalise genuine earnings, refund or release assertions |
| PWA/storage/background features vary by device | Frontend/QA/product; DEC-038–042 | Retain ordinary-browser and foreground/manual paths; no universal support/durability promise |
| Real media fits an affordable permitted delivery model | Product/Cloud/Frontend/Data/Integration; DEC-007/011/020/050 | Video/audio, resumption, quotas and data budgets remain conditional |
| PostgreSQL is target only, not migrated | Data/Integration/Cloud/QA; DEC-044 | AS-IS models remain SQLite; detailed migration/access/recovery design belongs later |

D-02 contains exactly 51 decisions: one approved engine outcome, 37 pending stakeholder decisions and 13 pending technical evaluations. Group counts A 4/B 9/C 5/D 6/E 7/F 11/G 8 plus engine 1 remain unchanged. [D-02 meeting routes](../requirements/02-requirements-clarification.md#17-prioritised-virtual-meeting-agenda) are prepared, not meetings held. The initial shortlist is not the complete Gate 1 dependency set; identity priority, shared assets, admin minimum, client eligibility, privacy lifecycle/owners, operations, agreement snapshots, recovery/environment and notification/access boundaries remain pending.

No fixed response/review/refund deadline, commission model, privacy period, hosting region/provider, ORM, PWA cache technology or final state set is adopted.

## 8. Analysis handoffs and review

| Workstream/stakeholder | Analysis input and required review |
|---|---|
| Product/founders | Scope/eligibility, financial/identity/administration policies and spending approval where required |
| PM | Calendar/capacity, authority, review routes and named/backup operational ownership |
| System Design | Cross-model meaning, boundary/balancing and traceability; no unilateral policy/provider selection |
| Data Engineering | Logical information/history/ownership and migration implications; no physical schema supplied here |
| Systems Integration | Provider/actor/event/failure boundaries and required information exchanges; final contracts later |
| Frontend | Initiator/affected actor views, honest pending/stale/error/draft states and permission/consent usability |
| QA | Use-case alternatives, concurrency/replay and decision-bound acceptance conditions; runtime tests separately authorised |
| Cloud | Environment/storage/recovery/location/cost assumptions; no resources accessed or selected |

Gate 1 needs reviewed scope/boundaries and early agreement, financial and privacy information for architecture/model/contracts, not every optional feature. End of Iteration 1 retains detailed booking/payment/refund/dispute/event design requirements. Phase 3 authoring does not finish those Phase 6 designs or satisfy Gate 2 operational evidence.

Review checkpoints remain product/lead walkthroughs, DFD balancing with the relevant leads, unresolved DEC disposition and formal acceptance of selected slices. An actor-to-use-case table is used instead of claiming Mermaid supplies formal UML use-case notation; the roadmap's literal UML-diagram task is not claimed complete.

## 9. Validation and limitations

Cross-checks cover identifiers, explicit AS-IS/target scope, balanced information boundaries, rule/requirement links, BR/AUD coverage, tables/fences and preservation of unchanged sources. Graph rendering and runtime/provider/deployment/mobile/restore verification are **NOT VERIFIED**; no renderer or application services/tests are run.

Sources and diagrams show information/process meaning, not a target runtime topology or final booking/payment state machine. Initial independent Phase 2 document review does not establish stakeholder acceptance of this analysis. D-01 remains NOT READY FOR PILOT; no existing defect is resolved by specifying a workflow.
