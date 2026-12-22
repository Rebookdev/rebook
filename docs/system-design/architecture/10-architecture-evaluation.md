# Rebook — Architecture Evaluation

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-10 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Independent draft; dependent finalisation remains gated; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Decision authority and evaluation basis](#1-decision-authority-and-evaluation-basis)
- [2. Existing implementation and reuse](#2-existing-implementation-and-reuse)
- [3. Architecture alternatives](#3-architecture-alternatives)
- [4. Cross-cutting choices and consequences](#4-cross-cutting-choices-and-consequences)
- [5. Dependency gates and allowed independent work](#5-dependency-gates-and-allowed-independent-work)
- [6. Review packet and verification](#6-review-packet-and-verification)

## 1. Decision authority and evaluation basis

The pilot is one Johannesburg township, initially tens of creatives/businesses, approximately 11 part-time student developers across nine workstreams and near-zero infrastructure spend. This is a sizing context, not an approved concurrency target or cohort. Iteration 0 starts 11 January 2027; Gate 1 is 24 January 2027; Gate 2 is 21 March 2027. PM confirms assessment weeks and iteration boundaries.

This assessment supplies technical alternatives from existing evidence. It does not satisfy tasks whose wording requires agreement, joint lead evaluation or review. Proposed evaluation criteria below require SD-04-001 agreement; no weights or numerical scores are invented.

| Criterion | Question / evidence to collect | Decision consequence |
|---|---|---|
| Confirmed business fit | Can BR-01–08 and BR-14 be completed, including unsuccessful work and sandbox outcomes? | Do not trade away MUST outcomes to fit current code. |
| Reuse and migration | Which existing ownership, matching, session and file rules survive the change? | Characterise before refactoring; preserve AUD-019 strengths. |
| Maintainability / student experience | Can the actual leads explain and maintain the proposal and review each other's boundaries? | Lead skills/capacity remain missing inputs under DEC-034/035. |
| Time / integration | How many independently versioned runtimes/contracts/deployments would need coordination? | Prefer an explainable pilot slice; do not invent dates or staffing. |
| Cost / location | Compute, database, storage, egress, messages, restore and monitoring cost under realistic media use? | Founder-approved cap and processing-location review required, DEC-010/011/030. |
| Reliability / correctness | Can agreement, work, financial history and file metadata be reconciled after partial failure? | AUD-003/004/007/010/016 need designed and executed evidence. |
| Security / privacy | Is authority checked per owner/business/case and are evidence lifecycles explicit? | BR-14 independent of BR-09/10 scope decisions. |
| Testability / operations | Can isolated tests, recovery, rollback and physical-device journeys be reproduced? | DEC-025/031–033/040 and actual workstream ownership remain open. |

## 2. Existing implementation and reuse

Static sources: `api/server.mjs`, `api/http.mjs`, `api/routes/`, `api/domains/`, `api/adapters/db.ts`, `api/adapters/storage.ts`, `api/adapters/messaging.ts`, `web/src/`, `db/migrations/`. D-01 remains the authoritative 25-area/nine-directory, 109-method/path, 29-table, 18-test-file/121-static-case assessment. Dispositions KEEP 9 / REFACTOR 25 / REBUILD 2 are preliminary, not authority to rewrite.

The current API is a Node HTTP application with TypeScript domain code and SQLite/file adapters. React/Vite frontend, configured Google authentication and optional Gemini are present. Contact delivery logs codes; acceptance creates a simulated payment flag; settlement calculates projections on read. Hosting declarations are not verified deployments. Job/Academy/campaign code exists without automatic pilot inclusion.

| Preserve as evidence-backed starting point | Refine / supply missing outcome |
|---|---|
| Owner-scoped originals, consented re-encoded public copies and honest fingerprint caveat | Realistic upload limits, cleanup, private delivery recovery and coordinated backup |
| Deterministic public-creator ranking, candidate validation and human AI approval | Approved processing/cost boundaries and fallback acceptance |
| Business memberships, session checks, booking-party actions and review uniqueness | Phone-only onboarding, operational contact transport, recovery and privileged grants |
| Positive requested/accepted/delivered/changes-requested/approved loop | Decline/cancel/expire/no-show/dispute/refund paths, immutable agreement detail and concurrency |
| Clearly simulated projections/CSV | Required sandbox events/hold/release/refund and stable evidence-based financial history |

## 3. Architecture alternatives

| Alternative | Advantages in this context | Costs / failure modes | Provisional disposition |
|---|---|---|---|
| Refine current single API with clearer internal boundaries | Reuses domain tests/routes and one operational application; straightforward code navigation | Existing HTTP/store coupling, sync/file partial outcomes and missing policies still need repair | Candidate A for lead evaluation; not selected |
| Modular monolith with explicit domain/application/adaptor responsibilities | Can preserve one deployment while making owner/transaction/event contracts explicit | Requires disciplined dependencies and meaningful migration/characterisation work; architecture label alone fixes nothing | Candidate B; compare incremental steps from A |
| Independently deployed microservices | Independent ownership/scaling only if actual needs justify it | More network failures, duplicated auth/observability, coordinated release and distributed consistency burden | No demonstrated pilot need; retain alternative, no approved rejection |
| Selective asynchronous jobs within an otherwise simple application | Useful candidate for messages, media derivatives, reconciliation and deadlines | Durable job identity, retries, permissions, poison jobs and operator ownership must exist | Evaluate only per operation; no queue/worker chosen |
| Event-driven or hybrid cross-service model | Useful where consumers genuinely need independent event contracts | Ordering/replay, versioning, duplicated effects and near-zero-budget operations increase burden | Evaluate against demonstrated consumer needs, not fashion |

**System Design recommendation, unapproved:** first assess incremental refinement of the existing deployment with explicit domain boundaries. Compare a modular-monolith structure with the current layout before considering service extraction. Do not make this recommendation a selected architecture in D-11 or ADR-001. Lead constraints and approval authority remain DEC-034/035 dependencies.

Synchronous human commands need an authoritative result or explicit unknown outcome. Notifications must not erase committed work when transport fails. Optional asynchronous handling needs durable operation identity and reconciliation before a retry; financial authority cannot come from a generic background/offline queue.

## 4. Cross-cutting choices and consequences

| Topic | Alternatives / required assessment | Unresolved input |
|---|---|---|
| Frontend | Retain React/Vite and current design tokens; assess routing/accessibility/data use; compare replacement only on demonstrated constraint | Frontend lead input; DEC-038/040; no replacement selected |
| Backend | Retain custom HTTP router versus a maintained framework or incremental shared validation | Integration/Data/QA lead evaluation; ADR-001/002 |
| Runtime | Existing `engines.node=24.x`, npm lockfile and Node TypeScript transformation flags must be reproducible in local/CI/deployment | Exact runtime/package manager policy DEC-043/045; no runtime migration |
| Database | PostgreSQL approved; compare direct SQL/driver/query layer/ORM separately for type, transaction and migration support | ADR-003; version/driver/ORM/pool/provider unapproved |
| Files | Persistent local-volume model versus object-storage interface; original/private/public derivative separation in either | DEC-007/011/020/024/031/050; Cloud/Data input |
| Messages | Pluggable SMS/email transport, verified destination and visible failure; WhatsApp/push optional and distinct | DEC-010/036/042; no provider or spend selected |
| Payments | Required provider-supported sandbox, conditional direct-payment evidence, no live platform processing | DEC-001/002/018/019; ADR-005 |
| Identity | External outcome/reference model versus explicitly approved manual alternative | DEC-003/004/021/024/030; no provider/no-document outcome assumed implemented |
| AI | No-AI/template path and deterministic recommendations; optional advisory provider | DEC-008/029; no price/payout authority |
| Hosting / operations | One-process versus split frontend/API, persistent media and approved PostgreSQL; evaluate cost/location/recovery | Cloud/founder input DEC-011/025/030/032 |
| PWA / offline | Conditional install/app-shell/text drafts; authoritative work/finance online; browser limits explicit | DEC-024/038–042/049; D-32 |
| Engineering | Existing npm/scripts/CI versus additive Makefile/verification/TDD proposals | DEC-043/045–049; D-33/D-34; no tools installed |

## 5. Dependency gates and allowed independent work

The roadmap's explicit entry conditions are assessed against available evidence, not assumed met because this assignment authorises documentation. No new stakeholder/lead confirmation is recorded. Existing Phase 2 and Phase 3 unchecked tasks remain open.

| Deliverable group | Missing prerequisite / exact roadmap basis | Treatment in this continuation | Re-entry evidence |
|---|---|---|---|
| D-11 target architecture / D-12 component design | Phase 4 entry requires elective-lead constraints; target/technology decision evaluation has no lead input or accepted slice recorded | Do not begin these downstream design documents; independent D-10/D-13 and options ADRs prepare the review | Relevant lead constraints and an explicitly agreed provisional slice under DEC-034/035; no need to approve every optional feature |
| D-14–D-17 data design/dictionary/migration/events | Phase 5 entry explicitly requires Data Engineering engaged | Leave files uncreated; PostgreSQL approval alone does not satisfy engagement or data-purpose agreement | Data Engineering participation/input; selected data-purpose slice, review of transaction/privacy assumptions |
| D-18–D-20 detailed booking/payment/refunds | Phase 6 entry requires data/integration leads available and initial design scope known | Leave uncreated; D-03/D-04/D-08 continue to provide labelled conditional inputs | Lead availability and scoped workflow slice; policy parameters remain pending until their owners decide |
| D-21–D-23 / S-13 API and OpenAPI | Phase 7 entry requires agreed Iteration 1 scope and sufficient actor/workflow/data decisions | Leave uncreated, not placeholder contracts | Scope/consumer agreement and enough slice data/permission assumptions for reviewed contracts |
| D-26/D-27 operational deployment/recovery design | Phase 8 entry requires stakeholder privacy/operational contacts; no contacts/operational allocation recorded | Leave uncreated; D-24 controls/D-25 inventory and ADR-009/012 options are independent preparatory inputs | Confirm contact/owner roles, Cloud/Data participation and scoped environment/recovery assumptions |
| D-30 implementation sequence | Phase 9 entry requires reviewed design slices and QA/Cloud constraints | Leave uncreated; early D-28/D-29/D-31 planning may proceed under Phase 9's explicit early-QA/milestone-preparation allowance | Selected reviewed slices, constraints and PM-owned capacity/dependency handoffs |
| S-15/S-16/S-17 presentation/notes/questions | Phase 10 entry requires reviewed milestone-specific artifacts and known audience/approval process | Do not begin presentation deliverables; navigation S-14 is independent | Audience/review process and available reviewed Gate 1 slice; do not wait for all later details |

Independent work does not claim these entry conditions are met. D-24 is a baseline control/alternative assessment, not a selected trust architecture. D-25 is explicitly permitted to proceed independently by Phase 8. D-32–D-36 are conditional option/engineering preparation in their associated phases. Only their complete authoring/planning tasks can be checked; lead-assisted or approval-dependent tasks remain partial.

## 6. Review packet and verification

System Design prepares this assessment; PM coordinates DEC-034/035 and missing engagement. Relevant leads should return constraints, preferred options with trade-offs, existing code to retain, migration/test/operational burdens and unresolved dependencies. Founders approve expenditure; product/privacy authority confirms scope/data policies. No individual grant, review attendance or original PostgreSQL approval rationale is invented.

Architecture acceptance needs an agreed criteria set, lead comparison, a selected provisional slice, draft target/component diagrams, ADR review status and traceability to BR/FR/RULE/AUD. Until then this is a review packet, not an accepted target design. All 14 BR priorities stay in D-03; BR-06 is sandbox MUST, BR-08/14 independent constraints, BR-09/10/13 elevations unconfirmed.

Author verification: source/static and document consistency only; no runtime/build/test/provider/cost/deployment measurement. Validate Markdown and references when the available packet is consolidated. Any future migration/design/implementation needs its own authorised scope and resolved entry gates.
