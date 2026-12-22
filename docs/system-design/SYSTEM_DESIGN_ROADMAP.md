# Rebook — System Design Master Roadmap

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document purpose | Central System Design planning, coordination and progress tracking |
| Version | 0.7 |
| Created | 15 December 2026 |
| Last modified (Africa/Johannesburg) | 15 December 2026 |
| System Designer / roadmap custodian | Tlhompho Ratlhogo (supplied project role) |
| Repository / branch | `rebook` / `docs/system-design` |
| Repository HEAD at creation | `ec8e696a9e67a5add500f6d59df27248e3cad8f2` |
| Audit baseline | [Phase 1 Existing System Audit](audits/01-existing-system-audit.md), version 0.1, audited 1 December 2026 commit; audit dated 15 December 2026 |
| Roadmap status | PENDING REVIEW |
| Review / approval | Stakeholder review and approval not recorded; audit remains Draft — Pending System Design Team Review |
| Planning authority | SYSTEM_DESIGN_ROADMAP.md v0.6 authoring baseline and the user's continuation authority for remaining registered documentation only; the current continuation is recorded as v0.7; explicit entry gates, decisions and review responsibilities remain binding |
| Schedule authority | PM confirmation required for iteration dates, assessment-week effects and gate arrangements |
| Current boundary | Documentation-only continuation: 31 registered independent drafts/index created; 19 entry-gated deliverables not begun. Only this existing roadmap is modified. Phases 2/3/4/8/9/10 IN PROGRESS; Phases 5/6/7 BLOCKED by explicit entry prerequisites. No implementation, stakeholder acceptance or executed verification |
| Current evidence / next recommended activity | [D-10 dependency gates](architecture/10-architecture-evaluation.md#5-dependency-gates-and-allowed-independent-work), [documentation index](README.md), [D-25 inventory](security/25-personal-data-inventory.md), [D-29 traceability](quality-assurance/29-requirements-traceability-matrix.md) and [D-31 risks](planning/31-risk-register.md). PM/relevant leads must supply missing engagement/scope/contacts/reviewed slices before dependent documents; 11 Phase 2 and 3 Phase 3 unchecked tasks stay open |

## Table of Contents

1. [Project overview and design objectives](#1-project-overview-and-design-objectives)
2. [Scope, constraints and responsibility boundaries](#2-scope-constraints-and-responsibility-boundaries)
3. [Existing audit and documentation baseline](#3-existing-audit-and-documentation-baseline)
4. [Progress dashboard and counting rules](#4-progress-dashboard-and-counting-rules)
5. [Milestones and delivery priorities](#5-milestones-and-delivery-priorities)
6. [Logical phase dependencies](#6-logical-phase-dependencies)
7. [Detailed phase checklists](#7-detailed-phase-checklists)
8. [Architecture decision register](#8-architecture-decision-register)
9. [Outstanding decision register](#9-outstanding-decision-register)
10. [Workstream dependency and review matrix](#10-workstream-dependency-and-review-matrix)
11. [Diagram register](#11-diagram-register)
12. [Documentation deliverables register](#12-documentation-deliverables-register)
13. [Gate readiness checklists](#13-gate-readiness-checklists)
14. [Audit finding to planned-task traceability](#14-audit-finding-to-planned-task-traceability)
15. [Business requirement planning coverage](#15-business-requirement-planning-coverage)
16. [Risks, assumptions and dependency tracking](#16-risks-assumptions-and-dependency-tracking)
17. [Completion criteria and review evidence](#17-completion-criteria-and-review-evidence)
18. [Roadmap maintenance rules](#18-roadmap-maintenance-rules)
19. [Change history and roadmap validation](#19-change-history-and-roadmap-validation)

Refinement navigation: [PWA/offline boundaries](#22-proposed-pwaoffline-planning-boundaries), [automation](#24-candidate-developer-automation-and-verification), [repository candidates](#25-engineering-repository-candidates-and-existing-conventions), [supporting milestone priorities](#51-supporting-refinement-priorities-and-implementation-handoffs), [new decisions](#91-refinement-origin-decisions-for-later-stakeholder-discussion), [new documents](#121-additional-supporting-design-documents), and [requirement namespaces](#151-planned-requirement-namespaces-and-refinement-traceability).

Progress navigation: [continuation task evidence](#continuation-evidence-for-newly-completed-tasks), [continuation gates](#continuation-gates-and-tasks-deliberately-left-open), [Phase 2.1 evidence and next activity](#phase-21-preparation-review-and-next-activity), [all 32 task assessments](#individual-assessment-of-all-32-phase-2-tasks), and [prepared routes/additional critical dependencies](#92-prepared-clarification-routes-and-pending-critical-boundaries).

## 1. Project overview and design objectives

Rebook connects South African small businesses and local creatives for photography, videography, promotional, podcasting and digital-content work. It already has a working hackathon prototype. The pilot context is one Johannesburg township with initially tens of creatives/businesses, approximately 11 part-time student developers across nine workstreams, and near-zero infrastructure budget. These are supplied planning inputs, not a confirmed cohort, staffing allocation or spending approval.

System Design coordinates a shared understanding of requirements, boundaries, data ownership, integration contracts, operational responsibilities and reviewed architectural decisions. Its objectives are to preserve useful implementation, close design uncertainty around mandatory workflows, make cross-workstream dependencies explicit, and produce evidence-backed Gate 1 and Gate 2 presentations. The elective leads contribute technology evaluations and operational constraints. PostgreSQL target-engine selection is the one approved architectural boundary (DEC-044); its rationale, access strategy, migration, deployment and consequences still need lead design/review. No other framework, architecture style, provider or host is selected here.

The planning principles are truth over hype; creator ownership and portability; credibility based on completed work and genuine reviews; mobile-first/data-light use around 390px and budget Android; and human approval of AI-generated content. AI must not set prices, settlements or payouts. Completing a document or drawing a diagram does not establish an operational capability.

## 2. Scope, constraints and responsibility boundaries

Versions 0.4/0.5 authored/refined D-03/D-04; the initial v0.6 work authored D-05–D-09. This authorised **v0.7 documentation continuation** creates only 31 remaining registered independent drafts/index, and updates this roadmap. Existing D-01–D-09, root documents and unrelated uncommitted work are unchanged. Nineteen dependent deliverables remain uncreated because explicit entry evidence is missing; no placeholder target/data/contract/implementation/presentation artifacts bypass those gates. No application/test/dependency/configuration/database or Git write work is authorised.

| Boundary | Planning treatment |
|---|---|
| Mandatory pilot constraints | Preserve supplied MUST requirements, especially BR-08 unsuccessful bookings and BR-14 personal-information protection; no legal compliance certification |
| Pending priorities | BR-09 SHOULD, proposed MUST; BR-10 SHOULD, proposed basic MUST; BR-13 COULD, proposed SHOULD. All elevations remain unconfirmed |
| Identity/admin decisions | Missing external KYC, temporary documents and limited oversight are confirmed gaps; external-service adoption versus an acceptable manual process under approved privacy/retention, and minimum dashboard scope, remain product decisions |
| Independent obligations | Privacy concerns persist irrespective of BR-09 priority; dispute/unsuccessful-booking resolution persists irrespective of BR-10 priority |
| Payments | Live processing outside scope; sandbox held-payments requirement and possible direct-payment recording model need clarification. No payment provider or commission decision here |
| Explicit pilot exclusions | Multiple townships, native mobile apps and Academy; no automatic deletion of existing functionality |
| Not currently required | Campaign redemption/cashier functions and mentored bookings; isolation/defer decisions must preserve shared dependencies |
| Product confirmation | Vault, Studio AI, jobs, identity model, commission, genuine/direct-paid earnings, budgets and cohort/eligibility |
| Cost and team | Prefer free-tier-compatible options for evaluation; expenditure requires founder approval. Avoid unnecessary enterprise complexity and invented capacity estimates |
| Verification | Audit is static. Runtime/provider/deployment/restore/device/accessibility checks require authorised environments and responsible workstreams |
| Authorisation | Each later deliverable or implementation task requires explicit authority. A roadmap checkbox does not authorise code changes, tests, spending, production access or publication |

System Design specifies and reviews architecture/contracts and coordinates consistency. Data Engineering, Systems Integration, Frontend and Cloud perform separately authorised engineering in their areas; QA coordinates test/acceptance evidence with those leads. Product/founders decide business rules and spend; PM confirms milestones/ownership. The other three workstream names and individual technical assignments have not been supplied.


### 2.1 Refinement origin and approval boundaries

Version 0.2 records additional planning requirements supplied through initial clarification discussions. These are **refinement-origin inputs**, not new audit findings, completed investigation, stakeholder answers or approved amendments to BR-01–BR-14. Phase 0/1 completion and the audit's NOT READY FOR PILOT conclusion remain intact. No separate meeting agenda is modified.

PWA support is a **System Design priority and proposed target capability**, pending product-owner confirmation of pilot scope/acceptance criteria (DEC-038). Native mobile applications remain outside scope. Engineering methodology/tooling choices require elective-lead evaluation and PM coordination where they affect capacity; routine technical recommendations do not automatically need founder approval. Founders retain spending and business-policy authority.

Version 0.3 records subsequent developments: all 51 decisions analysed, questions/recommendations/priorities/dependencies and review routes prepared, and [D-02](requirements/02-requirements-clarification.md) v0.1 authored with an initial System Designer consistency review. The review against roadmap/audit/meeting preparation is supplied project evidence, not formal stakeholder acceptance. The interactive HTML meeting companion is external supporting material, outside the repository; it is not located, edited or counted as a deliverable. Only PostgreSQL engine selection is approved (DEC-044); all other outcomes remain pending. Historical v0.1/v0.2 preparation states remain historical.

Version 0.4 records D-03 SRS and D-04 Business Rules first drafts, bidirectional traceability and Codex consistency/arithmetic validation. These checks are not independent human review, policy approval or executed acceptance tests. Existing business priorities, the audit conclusion and all 50 outstanding decision records remain unchanged; PostgreSQL engine selection is still the sole new technology approval.

Version 0.5 records the supplied initial independent document-quality review and the resulting D-03/D-04 v0.2 refinements. All 537 prior criteria and all requirement/rule IDs remain; six FR and twelve EI cases append criteria. Rule outcomes/actors/triggers/violations are specific. Three approval corrections follow existing source authority, not new stakeholder decisions; all changes and mapping corrections are recorded in D-03 Appendix E. This revision still awaits formal stakeholder/technical/privacy acceptance.

Version 0.6 adds five Phase 3 v0.1 analysis drafts: actors/boundaries, 35 use cases, separate AS-IS/requirements DFDs, normal/exception/recovery workflows and 14-BR/21-AUD gap traceability. All 214 existing FRs have use-case links; diagrams describe logical behaviour/information, not a target architecture. Twenty-seven authoring/planning tasks are evidenced; literal UML, confirmed administrative minimum and relevant-lead review remain pending. No Phase 2 task or decision outcome is changed.

The subsequent v0.7 continuation prepares D-10/D-13 options, all 18 ADR drafts, D-32–D-36 conditional engineering/browser/media/release proposals, D-24 baseline controls, D-25 personal-data inventory, D-28 early QA, D-29 traceability, D-31 risk monitoring and S-14 navigation. These 31 artifacts are drafts/preparation only. D-10 Section 5 records missing explicit entry conditions for the other 19 registered paths. All decisions and prior Phase 2/3 task states are preserved; no lead engagement, agreed scope, human review or approval is invented.

### 2.2 Proposed PWA/offline planning boundaries

D-03 Section 14 now drafts the following **proposed offline eligibility matrix**; SD-02-027/028 still need privacy review/target elicitation, and D-32 remains future design. The matrix is neither approved scope, a final design nor implemented capability. Connectivity indicators cannot alone establish that a server transaction succeeded.

| Feature | Proposed offline behaviour | Boundary for later design/acceptance |
|---|---|---|
| Application shell | Available | After successful prior loading/cache preparation; first-ever offline visit limitations need verification |
| Static assets | Cached | Versioned, bounded, eligible resources only |
| Previously cached public profiles | Limited availability | Mark stale/partial data; expiration and public visibility changes require review |
| Job description drafting | Permitted | Local draft only, conditional on job inclusion |
| Portfolio description drafting | Permitted | Owner-scoped recoverable text draft; no offline publication |
| Booking request drafting | Permitted | No confirmation, reservation or server-side transition |
| Pending media upload preparation | Subject to storage policy | Quotas, sensitive-media exclusions, eviction and recovery need review |
| Booking confirmation | Online required | Authoritative authenticated server response |
| Booking acceptance | Online required | Recheck permissions, agreement/version and current state |
| Payment processing | Online required | Never authoritatively queued/confirmed by general offline sync |
| Payment confirmation | Online required | Reconcile unknown outcomes; local cache is not payment proof |
| Refund processing | Online required | Authorised server/provider outcome under approved sandbox/model |
| Identity verification | Online required | No default caching of identity evidence |
| Administrative actions | Online required | Current permissions, auditability and authoritative state |

D-32/ADR-013/ADR-014 will evaluate storage technologies, user-specific separation, stale indicators, failed sync/retry states, duplicate prevention, conflicts, draft recovery, storage quotas/eviction, version compatibility and graceful degradation. Logout and account-switch cleanup must cover caches and pending drafts/operations on shared devices. Expiration, recovery and data-loss prevention must acknowledge that browser storage may be evicted and cannot promise durability without evidence.

Private identity documents, authentication secrets, private media and sensitive financial records must **not enter general-purpose offline caches by default**. Any sensitive offline persistence requires explicit design justification, purpose/retention/access controls and privacy-owner review under mandatory BR-14. Cache eligibility and exceptions remain decisions, not a claim of encrypted/protected browser storage.

Browser/OS support, secure-context/permission requirements, install prompts, standalone mode, background synchronisation and optional push require later verification on the agreed device matrix. Do not assume background sync or push on every device; define foreground/manual recovery and normal-browser fallbacks. No universal compatibility or measured performance is claimed.

### 2.3 Development environment and database approval boundary

The confirmed AS-IS remains Node.js 24, npm with `package-lock.json`, SQLite/`node:sqlite`, current npm scripts and a production Dockerfile. **PostgreSQL is the approved target relational database engine**, confirmed through the System Designer on **15 December 2026** and recorded in [D-02 DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine). This supersedes the engine-proposal position recorded at v0.2. The application still uses SQLite; implementation/migration are NOT STARTED. The original named approver, meeting or approval mechanism is not supplied. Docker-local PostgreSQL, Compose and managed deployment remain technical proposals; no version, driver/ORM/access strategy, provider, region or budget is approved.

D-33/ADR-015 will compare host-based and container-based workflows for approximately 11 developers. Evaluate Windows/WSL/Linux support, runtime version management, package-manager/version/lockfile consistency, local DB/services, Compose startup ordering and health, persistence, ports, environment templates, integration testing, isolated fixtures/seeding, shutdown, troubleshooting and clean setup. Not every service must run in Docker. Existing startup seeds demo data, so setup/reset semantics require explicit documentation.

SD-05-023 documents rationale/context/alternatives for the approved PostgreSQL choice and evaluates existing SQL/schema compatibility, SQLite-specific dependencies, data types, transaction/concurrent-write behaviour, connections/pooling, migration/validation/rollback, backup/restore, costs, CI DB isolation, dev/deployed consistency and team learning. Retain SQLite as AS-IS/migration evidence; engine selection does not complete this evaluation, an ADR, data modelling or migration.

### 2.4 Candidate developer automation and verification

SD-09-113/114 and ADR-017 will evaluate a **Makefile-driven command interface**, delegating to existing npm/scripts where suitable. Targets are candidates, not implemented commands or authorisation to run them.

| Candidate target | Future purpose | Behaviour class to document |
|---|---|---|
| `make help` | Describe available targets/prerequisites | Read-only guidance |
| `make setup` | Initialise development environment | Mutating development setup |
| `make install` | Install locked dependencies | Mutating dependency installation |
| `make dev` | Start development workflow | Runtime/services; may seed data |
| `make up` | Start Docker services | Runtime/services |
| `make down` | Stop Docker services | Runtime/service shutdown; never implicitly delete volumes |
| `make logs` | View service logs | Read-only access; redaction/access rules |
| `make db-up` | Start local database | Runtime/services |
| `make db-down` | Stop local database | Runtime/service shutdown |
| `make migrate` | Apply development migrations | Database mutation; environment guard |
| `make seed` | Populate development fixtures | Database/file mutation; reset must be explicit |
| `make lint` | Check lint rules | Validation; no autofix |
| `make format` | Apply formatting | Source mutation |
| `make format-check` | Check formatting | Validation; no source mutation |
| `make typecheck` | Validate TypeScript | Validation |
| `make test` | Aggregate agreed test suites | Validation with isolated fixtures/artifacts |
| `make test-unit` | Unit/domain checks | Validation; isolation requirements |
| `make test-integration` | Integration checks | Validation; isolated DB/services |
| `make test-e2e` | End-to-end checks | Validation; controlled runtime/artifacts |
| `make test-pwa` | PWA checks | Validation; browser/network/storage fixtures |
| `make coverage` | Generate coverage evidence | Validation artifacts; no arbitrary target approved |
| `make build` | Build applications | Generated artifacts; no source rewriting |
| `make verify` | Aggregate agreed engineering checks | Non-mutating to source; documented isolated test/build artifacts only |

Plan consistent local/CI semantics, clear descriptions, prerequisite checks, portable Windows/WSL/Linux invocation/fallback, predictable exit codes, actionable errors and repeatability. Separate validation from format/setup/migration/seeding and destructive development operations. Any destructive reset/volume removal needs explicit target naming, environment safeguards and authorisation; `make verify` must not silently format/fix source, migrate an operational database or seed shared data. The current refinement executes none of these commands.

The proposed future repository-root script organisation reuses existing conventions where appropriate; it does not replace the current `scripts/*.mjs` by default:

```text
scripts/
├── verification/
│   ├── verify-environment
│   ├── verify-api-contracts
│   ├── verify-migrations
│   ├── verify-pwa
│   ├── verify-documentation
│   └── verify-architecture
├── development/
│   ├── setup
│   └── seed
└── operations/
    ├── backup
    └── restore-check
```

Script language/extensions remain for evaluation. Verification coverage will include runtime prerequisites, dependency/lockfile and environment-template consistency, TypeScript, formatting/linting, migration order/schema consistency, API/frontend-backend contracts, architecture boundaries, documentation consistency/internal links, PWA manifest/worker/fallback behaviour, build outputs, suite aggregation and CI parity. Operational backup/restore must have separate ownership, credentials, environment controls and deliberate execution; ordinary source verification must not trigger them.

### 2.5 Engineering repository candidates and existing conventions

Read-only inspection for this refinement confirms the following paths/statuses. “Absent” means not found at the listed conventional repository locations or in the enumerated source inventory; it is not a runtime claim. All actions below are future evaluation/creation plans under SD-09-115–118, not authority to modify files. AGENTS.md is **explicitly excluded from planned additions**.

| Repository candidate / convention | Observed state / evidence | Planning classification | Future review/output |
|---|---|---|---|
| Root `README.md` | EXISTS; setup/feature/deployment overview | EXISTING — REVIEW REQUIRED | Review onboarding accuracy after approved decisions; distinct from the Phase 10 System Design index S-14 |
| `CONTRIBUTING.md` | Absent | PROPOSED | Contribution/onboarding/PR/test guidance; scope/link source in D-34 |
| `CHANGELOG.md` | Absent | PROPOSED | Release-history conventions evaluated in D-35 |
| `SECURITY.md` | Absent | PROPOSED | Review disclosure/contact/support responsibilities without inventing contact details |
| `.env.example` | EXISTS; names only inspected for planning | EXISTING — REVIEW REQUIRED | Versioned env documentation with no real credentials |
| `.editorconfig` | Absent | PROPOSED | Cross-editor text consistency if agreed |
| `.gitignore` | EXISTS | EXISTING — REVIEW REQUIRED | Protect local env/data/build/test artifacts after tooling changes |
| `.dockerignore` | EXISTS | EXISTING — REVIEW REQUIRED | Context/data/secret exclusions for approved workflows |
| `Makefile` | Absent | PROPOSED | Candidate interface in Section 2.4; portability review |
| `Dockerfile` | EXISTS; Node 24 build/runtime stages | EXISTING — REVIEW REQUIRED | Preserve deploy capability; assess separate development needs |
| Compose configuration | No `compose.yaml/yml` or `docker-compose.yaml/yml` found | PENDING DECISION | DEC-043; optional service mix, not all-container mandate |
| ESLint configuration | No standard config or declared lint dependency/script found | PROPOSED | Evaluate TypeScript rules and non-mutating CI/local lint |
| Prettier configuration | No standard config or declared formatter dependency/script found | PROPOSED | Evaluate conventions/format-check separate from format |
| Git hooks | No `.husky` or configured `core.hooksPath` found | OPTIONAL | Evaluate value/portability; hooks do not replace CI |
| `.github/workflows/ci.yml` | EXISTS: locked npm install, typecheck, unit/API, Vite build, Chromium E2E | EXISTING — EXTENSION REQUIRED | Evaluate agreed additional checks while preserving configured capabilities; execution not verified |
| `CODEOWNERS` | Absent at root/`.github` | PROPOSED | PM/lead-confirmed workstream review ownership |
| PR templates | No conventional template found | PROPOSED | Requirement/evidence/risk/review checklist |
| Issue templates | No `.github/ISSUE_TEMPLATE` found | OPTIONAL | Evaluate useful defect/requirement context with PM |
| Runtime version file | No `.nvmrc`/`.node-version`; `engines.node=24.x` exists | PENDING DECISION | Evaluate cross-OS runtime/version management |
| `package.json` / `package-lock.json` | EXISTS; npm scripts and lock; no package-manager switch authorised | EXISTING — REVIEW REQUIRED | DEC-045 version/lock policy and script delegation |
| `scripts/dev.mjs`, `scripts/e2e-server.mjs`, `scripts/grade-photos.mjs` | EXISTS | EXISTING — REVIEW REQUIRED | Reuse existing responsibilities; distinguish startup/seeding/artifact effects |

D-34 will plan coding/TypeScript/file/directory/component/shared-module conventions, boundaries, error/logging rules, dependency/env management, docs/test naming, migration ordering, API change/backward compatibility and ownership. Git planning covers branch names/features/fixes/docs, Conventional Commits, PRs/reviews/protections, merge strategy options, conflicts, optional release branches and Definitions of Ready/Done. No squash/merge/rebase convention, coverage threshold or new tooling is selected here; existing workflow continues pending DEC-047/048.

### 2.6 Testing, release and operational planning expectations

**Proposed TDD methodology (ADR-016/DEC-046):** approved requirement → acceptance criteria → failing automated test → confirm expected failure → minimum implementation → pass → refactor preserving behaviour → relevant regression → engineering verification → review. DG-53 will model Red-Green-Refactor later. Characterisation tests precede significant refactoring of under-covered existing behaviour. Apply TDD proportionately to changed rules/features/bugs, booking/finance, contracts/transactions, permissions, adapters and offline logic. Separate unit, integration, API contract, E2E, acceptance, regression, exploratory and manual-device methods. Reviews/user research/manual acceptance remain appropriate where automation would add no useful evidence; no arbitrary coverage percentage is approved.

The existing Playwright configuration emulates Pixel 7 at 390×844 in Chromium; this is **responsive browser simulation, not physical Android evidence**. SD-09-119/120 plan physical browser/OS/installed-mode acceptance independently of USB or a developer-machine connection: installation, first/repeat launch, offline launch after prior successful loading, connection loss during use, reopening installed app, failed sync/retry after reconnect, conflicts/draft recovery, failed uploads, available updates, storage cleanup/eviction, logout/account switching and browser limitations. Include low-memory Android, slow/interrupted network, mobile data, accessibility and realistic media. Record devices/OS/browser/app versions and pass/fail/skipped/incomplete outcomes later; none executed now.

D-35 evaluates CHANGELOG structure (`Unreleased`, Added/Changed/Deprecated/Removed/Fixed/Security), Keep a Changelog and Semantic Versioning as **candidates**. Plan numbering, release ownership/approval, tags/notes, breaking-change communication, database compatibility, feature flags, staging acceptance, deployment/post-deploy smoke checks, rollback, emergency releases and production checklist. Include waiting workers, cache invalidation, mixed client/API/schema versions and preserving drafts during updates. No tags/releases/changelog files are created.

CI extension planning preserves the current static workflow: npm ci → typecheck → unit/API tests → frontend build → Chromium E2E, on configured main-branch PR/push events, with AI disabled. Add evaluation of formatting/lint, API contracts, migrations/schema, backend runtime validation, PWA/accessibility/performance budgets, docs/architecture, reproducible developer setup, isolated fixtures, staging smoke, release approval and rollback readiness. Local `make verify` and CI should share agreed non-mutating verification semantics; service/DB/artifact needs must be explicit.

ADR-011/D-26 will expand observability: structured/redacted logs, request correlation, errors, health/readiness, availability/app/database performance, optional workers/failed jobs, notifications, storage utilisation, payment status and PWA sync failures. Plan incident reporting, alerts, escalation, ownership and recovery within budget. Private documents, sensitive personal data, authentication secrets and financial credentials must not enter logs; minimise/redact telemetry/analytics and review access/retention. Candidate tools are not selected and provider costs are not verified.

### 2.7 Regional and media planning expectations

SD-02-030 will evaluate ZAR/integer-cent money and rounding/display, consistent timestamp storage and Africa/Johannesburg presentation, South African/international phone normalisation, local date/time formats, addresses, township/service areas/geographic boundaries, informal businesses and accessible plain-language content. Future multilingual support is conditional; no additional pilot languages or numeric acceptance targets are approved.

D-36/ADR-018 will assess supported formats; protected originals/public portfolio derivatives; compression/responsive images/thumbnails; metadata/orientation; video limits/delivery and possible audio; file/account limits; resumable upload/progress/recovery/duplicates/integrity; ownership/consent/access; bandwidth/data; retention/deletion propagation; coordinated backups/restores and storage costs. Current Vault limits are **5 MiB per asset, 50 MiB/100 assets per account** with raster image handling (`api/domains/vault/vault.ts:6-9,85-90,118-124`); this does not establish affordable video/audio support. Review realistic photography/video/content use cases against those limits and current local-filesystem durability assumptions. Vault inclusion remains pending but shared delivery storage dependencies remain. Frontend, Data Engineering, Integration and Cloud must jointly review Vault/Creator Hub/Marketplace needs; video/audio hosting is not approved or assumed affordable.


## 3. Existing audit and documentation baseline

### 3.1 Authoritative assessment

The [corrected Phase 1 audit](audits/01-existing-system-audit.md) is the repository-assessment baseline. Its Section 24 and final validation record were checked when preparing this roadmap. The initial Git state contained that audit as an existing untracked file; it is preserved unchanged. No on-disk `AGENTS.md` was found in the repository/checked ancestor paths; conversation-supplied instructions apply.

| Baseline measure | Verified audit value / meaning |
|---|---|
| Functional areas / physical backend domain directories | 25 / 9 |
| Registered API method/path patterns | 109; includes three actions expanded from a registration loop |
| Database tables | 29 including `schema_migrations`; 28 application tables |
| Test sources | 18 test files; 121 statically identified cases after known parameterised-loop expansion |
| Findings | 21: CRITICAL 3; HIGH 7; MEDIUM 9; LOW 1; INFORMATIONAL 1 |
| Preliminary component dispositions | 36 rows: KEEP 9; REFACTOR 25; REBUILD 2; review inputs, not approved implementation instructions |
| BR classifications | IMPLEMENTED 3; PARTIALLY IMPLEMENTED 6; SIMULATED 1; INTERFACE ONLY 0; DOCUMENTED ONLY 1; NOT IMPLEMENTED 3; NOT VERIFIED 0 overall; total 14 |
| Pilot readiness | **NOT READY FOR PILOT** |
| Execution evidence | Audit ran no application tests/builds/provider calls, deployment verification or restore drills; test presence is not a pass |
| Review state | Static audit/corrections complete; System Design team acceptance, runtime verification and stakeholder decisions outstanding |

BR-12 WhatsApp notifications are NOT IMPLEMENTED and remain COULD. The SMS/email abstraction exists as INTERFACE ONLY, with logging-based development behaviour; operational delivery is NOT IMPLEMENTED. Do not reuse the earlier overall BR-12 interface classification.

The critical findings are contact delivery blocking ordinary onboarding (AUD-002), missing unsuccessful-booking resolution (AUD-003) and incomplete sensitive-evidence lifecycle/consent claims (AUD-005). High findings concern phone registration, sandbox finance, recovery, historical financial integrity, administration, write coordination and agreement preservation. Section 14 maps every finding to future tasks; it does not close any of them.

### 3.2 Supporting documents and planning inconsistencies

| Existing source | Relevant planning evidence / inconsistency | Roadmap use |
|---|---|---|
| [Repository README](../../README.md) | Current feature overview includes jobs/Academy, declares simulated money, describes Vercel/Render as operational | Use feature context; treat deployment as unverified; coordinate Cloud checks |
| [PRODUCT.md](../../PRODUCT.md) | Creator principles/mobile objective; still excludes jobs/Academy and describes manual ID review | Product scope/policy questions DEC-003/007/008/009/027; do not silently treat old exclusions as approved current requirements |
| [Existing system design](../rebook/system-design.md) | Core stack/seven-domain description and two-sided fees; underdescribes newer domains and lists identity as future | Reuse AS-IS evidence through audit, not as a chosen target; DEC-002 and Phase 4 review |
| [Existing system analysis](../rebook/system-analysis.md) | Earlier Academy/campaign/one-creator demo narrative; not a full pilot failure-flow model | Distinguish historic demo from Phase 3 pilot behaviour |
| [Pilot proposal](../rebook/pilot-proposal.md) | Draft skeleton with unresolved cohort, staffing, budget, metrics and partner details; youth/Academy emphasis differs from supplied pilot scope | PM/product confirmation required; no partner/interview/approval claimed |
| [Demo script](../rebook/demo-script.md) | Positive demo journey and fictional-data precautions, not acceptance evidence | Inform demonstration examples; QA must plan actual regular-user/failure verification separately |
| [Demo terms](../rebook/terms-and-conditions.md) | Production operator/contact/privacy details pending | Input to mandatory privacy decisions, not legal approval |

No additional project roadmap, ADR series or confirmed workstream calendar was located in the inspected documentation structure. The supplied System Design Brief is conversation-provided context. The numbered document scheme below is organisational and may later be consolidated by approval without dropping mandatory coverage.

## 4. Progress dashboard and counting rules

**Historical version 0.1 baseline (preserved, not current):** 11 phases; 263 tasks (36 checked/227 pending); 31 numbered + 18 supporting = 49 artifacts; 12 ADRs; 37 decisions; 45 diagrams; 21 finding and 14 BR mappings.

**Historical version 0.2 baseline (preserved, not current):** 338 tasks (36 checked/302 pending), 36 numbered + 24 supporting = 60 artifacts (two existing/58 future), 18 ADRs, 51 pending decisions and 57 diagrams. Version 0.3 preserved all identifiers/36 historical checks and synchronised Phase 2.1 preparation. Its baseline was 47 checked/291 pending, Phase 2 11/21, three existing/57 future artifacts. Version 0.4 retains all 338 definitions and checks ten additional documented activities; no registered deliverable/decision/diagram identifiers are added. Current figures follow.

### 4.1 Current progress — version 0.7 documentation continuation

| Phase | Status | Checklist tasks | Completed | Pending | Review / evidence boundary |
|---|---|---:|---:|---:|---|
| 0 — Project Discovery | COMPLETED | 9 | 9 | 0 | Supplied discovery context; stakeholder confirmation pending |
| 1 — Existing System Audit | COMPLETED | 27 | 27 | 0 | Static audit complete; stakeholder/runtime acceptance pending |
| 2 — Requirements Engineering | IN PROGRESS | 32 | 21 | 11 | D-02 preparation/internal review and D-03/D-04 draft authoring complete; requirements/privacy/technical review, elicitation and policy acceptance pending |
| 3 — System Analysis and Behavioural Modelling | IN PROGRESS | 30 | 27 | 3 | D-05–D-09 draft authoring complete; literal UML diagram, confirmed admin minimum and relevant-lead review pending |
| 4 — Software Architecture Design | IN PROGRESS | 50 | 32 | 18 | Independent evaluation/18 ADR drafts and conditional supporting proposals; lead input, selected target/components and review/acceptance pending |
| 5 — Database and Data Architecture | BLOCKED | 27 | 0 | 27 | Entry requires Data Engineering engaged; no engagement evidence, so D-14–D-17 not begun |
| 6 — Booking and Financial Architecture | BLOCKED | 35 | 0 | 35 | Entry requires data/integration leads available and scope known; D-18–D-20 not begun; 7 milestone checks remain open |
| 7 — API and Integration Design | BLOCKED | 22 | 0 | 22 | Agreed Iteration 1 contract slice absent; D-21–D-23/S-13 not begun |
| 8 — Security, Privacy and Infrastructure Design | IN PROGRESS | 31 | 20 | 11 | Independent baseline controls/inventory/planning; approved privacy responsibility, operational contacts, selected trust/deployment/recovery and reviews pending |
| 9 — Implementation Planning and Quality Assurance | IN PROGRESS | 43 | 27 | 16 | Early QA/traceability/risk/engineering plans authored; approved targets, agreement/review, implementation sequence and all 10 milestone checks pending |
| 10 — Consolidation and Presentation | IN PROGRESS | 32 | 5 | 27 | Navigation/author consistency/status/assumption checks only; presentation entry gate, audience/review, rehearsal/feedback/handover confirmation and 9 milestone checks pending |
| **Total** | — | **338** | **168** | **170** | **No completion percentage inferred** |

Count one checkbox definition carrying a unique `SD-{PHASE}-{SEQUENCE}` ID as one task. There are 312 phase-body tasks plus 26 gate-check tasks = 338; 9 Phase 0 + 27 Phase 1 + 21 Phase 2 + 27 Phase 3 + 32 Phase 4 + 20 Phase 8 + 27 Phase 9 + 5 Phase 10 tasks = 168 checked, with 170 unchecked. Version 0.4 checked ten further documentation activities after assessing all 32 Phase 2 tasks. Version 0.5 retained 57 checked/281 unchecked tasks. Version 0.6 preserves all 338 definitions and 57 prior checks, adding only 27 evidence-backed Phase 3 authoring/planning checks. SD-03-003/021/024 remain unchecked; authoring does not complete stakeholder/technical/privacy review, target elicitation or implementation. This continuation checks 84 additional fully evidenced preparation/planning/author-validation activities in Phases 4/8/9/10; its per-task evidence table below preserves every definition and all 84 prior checks. No Phase 5/6/7 or milestone task is checked. All 26 milestone checkboxes remain unchecked. Gate check IDs are assigned to Phase 10 (Gate 1), Phase 6 (end of Iteration 1), and Phase 9 (Gate 2), and appear **only once as checkbox definitions** in Section 13. Other ID mentions are cross-references, not extra tasks. A completed authoring/inspection task is not an approved deliverable or closed audit finding.

### 4.2 Register/dashboard state — version 0.7

| Register | Current state |
|---|---|
| Phases | 11 total; 0/1 COMPLETED; 2/3/4/8/9/10 IN PROGRESS; 5/6/7 BLOCKED at explicit entry conditions, with no dependent deliverable begun |
| Documentation | 60 unchanged entries: D-01–D-36 plus S-01–S-24; 41 existing paths, 19 BLOCKED/uncreated paths. Only 31 registered independent artifacts are added |
| Existing/new artifact status | D-01 static authoring/review boundary and D-02–D-09 source states unchanged. New31 independent drafts/index overall PENDING REVIEW; authoring/options do not complete joint evaluation, selected target design, policy acceptance, tested setup or pilot readiness |
| ADRs | All 18 formal options/decision drafts authored and PENDING REVIEW; selection remains pending except ADR-003's approved PostgreSQL engine boundary. No new technology/provider adoption, migration or independently reviewed rationale claimed |
| Decisions | 51 total: one APPROVED — DATABASE ENGINE ONLY (DEC-044); 50 other records outstanding (37 PENDING DECISION / 13 PENDING TECHNICAL EVALUATION). DEC-044 implementation sub-questions remain open without being counted again |
| Diagrams | 57 IDs retained: 11 historical/source COMPLETED, 26 authored analysis/options views PENDING REVIEW, 20 NOT STARTED. Seven new Mermaid panels are DG-42/45/46/51/53/54/55; selected context/container/component/data/deployment/recovery designs remain uncreated |
| Findings mapped | 21/21 mapped to planned design/verification tasks; 0 claimed resolved by roadmap creation |
| Milestones | All 26 milestone checkboxes unchanged/unchecked; available preparation IN PROGRESS, not gate acceptance. Gate 1 target/data/contracts and reviews remain blocked/pending; PM must confirm arrangements, capacity and missing engagement |

### 4.3 Status vocabulary and evidence

| Status | Meaning |
|---|---|
| COMPLETED | Defined activity finished with evidence; acceptance recorded separately |
| IN PROGRESS | Work has actually begun under authorisation |
| NOT STARTED | No activity begun; applies to uncreated downstream artifact tasks. Independent authoring can be IN PROGRESS while joint evaluation, approval, review or verification tasks remain unchecked |
| BLOCKED | An authorised/active task cannot progress due to a named unmet dependency; record task/decision/owner |
| PENDING DECISION | A business/policy/authority choice awaits its authorised decision-maker; 37 decision records |
| PENDING REVIEW | A prepared artifact or evaluation awaits the relevant review/acceptance; completed internal consistency review does not imply stakeholder acceptance |
| DEFERRED | Approved to postpone/exclude with rationale and reconsideration trigger; no new deferral approval claimed here |
| PENDING TECHNICAL EVALUATION | Decision options/feasibility require elective-lead evaluation and affected stakeholder confirmation; 13 decision records, separate from task/phase status |
| APPROVED — DATABASE ENGINE ONLY | Scope-qualified decision outcome used only for DEC-044's PostgreSQL selection; does not mean formal ADR authoring, migration or implementation is COMPLETED |

No task is marked BLOCKED merely because choices are pending: independent preparation can proceed under authority. The Phase 5/6/7 and specific deliverable blocks below are for explicit missing entry evidence (engagement/availability/agreed scope), not a requirement to answer all 50 decisions before any work. The dependency watchlist in Section 16 identifies where baselining/implementation will need a decision, including refinement-origin PWA, engineering and media choices. Optional/out-of-scope items are planning treatments, not fabricated stakeholder-approved DEFERRED records.

## 5. Milestones and delivery priorities

All dates below originate in the supplied brief. Individual elective-lead deadlines and assessment weeks are **not** invented. PM must confirm iteration boundaries, capacity and gate scheduling; end of Iteration 1 has no supplied date.

| Milestone | Target | Mandatory output / entry to review | Current status / dependency |
|---|---|---|---|
| Iteration 0 begins | 11 January 2027 | Confirm planning cadence, stakeholders, capacity/assessment weeks and review/decision mechanism | NOT STARTED; DEC-034/035 |
| Gate 1 — design readiness | 24 January 2027 | Audit + preliminary dispositions; target architecture; context/container diagrams; pilot data model + migration plan; major ADRs; Iteration 1 API contracts; personal-data inventory | NOT STARTED as gate event; preparation IN PROGRESS. D-01 review pending; D-02 clarification and D-03/D-04 draft requirements/rules available, stakeholder/technical/policy acceptance pending; Phases 4/5/7/8 slices and Phase 10 checkpoint still required |
| End of Iteration 1 | Date PM to confirm | Detailed booking and payment lifecycles; payment provider/model ADR; refund/dispute design; payment-event/idempotency requirements | NOT STARTED; Phase 6 leads with Phases 5/7/8; DEC-001/002/014–019/028 |
| Subsequent iterations | Dates/scope PM to confirm | Rolling API contracts and architecture reviews **before dependent implementation**; approved changes reflected in data/security/QA docs | NOT STARTED; per-slice dependency register and owner agreement |
| Gate 2 — pilot readiness | 21 March 2027 | Implemented and executed acceptance evidence; privacy/financial/exception/recovery readiness; operator handoff; authorised readiness decision | NOT STARTED; design completion alone is insufficient; implementation/QA/Cloud evidence required |

**Priority order:** establish the seven mandatory Gate 1 coverage areas first, drawing on the completed audit. In parallel, identify early booking agreement, event/idempotency and privacy constraints needed for the Gate 1 model/contracts. Complete detailed financial/provider/refund/dispute design by end of Iteration 1. Deliver later contracts/reviews before their implementation slices; assemble verified evidence for Gate 2. Full Phase 3, Phase 8 operational detail or Phase 10 final presentation must not delay the Gate 1 package.

If a product/provider/lead choice prevents a mandatory Gate 1 slice from being reviewed, expose the dependency and seek PM/product disposition; do not imply an unapproved assumption satisfies the gate. A provisional boundary can document uncertainty, but acceptance belongs to the authorised reviewers.


### 5.1 Supporting refinement priorities and implementation handoffs

These are **supporting design priorities**, not approved extra mandatory Gate 1 deliverables or changes to BR priorities. PM/product may confirm a smaller slice; full D-32–D-36 authoring and optional features must not become unnecessary prerequisites for the seven mandatory Gate 1 areas.

| Checkpoint | Additional supporting planning coverage | Task / decision / artifact references | Required handoff |
|---|---|---|---|
| Gate 1 — 24 January 2027 target | PWA scope/architecture boundaries; offline feature eligibility; mobile performance objectives; development environment recommendation; approved PostgreSQL rationale/compatibility/migration evaluation; engineering standards proposal; realistic media/storage feasibility | SD-02-025–032; SD-04-025–050; SD-05-023; DEC-038–DEC-051 as relevant; D-32–D-36/ADR-013–ADR-018 supporting slices | Product scope and elective-lead/PM feedback recorded; no requirement to finish optional push, detailed tooling or every new diagram |
| End of Iteration 1 — date unconfirmed | Needed synchronisation/retry detail; online-only financial rules; duplicate/stale booking/payment consistency; detailed automation/testing strategy proportionate to approved implementation schedule | SD-03-025–030; SD-05-024/025; SD-06-108–110; SD-07-020/021; SD-09-111–114/120/122 | Integration/Data/Frontend/QA agree contracts and authority; no offline financial processing assumed |
| Subsequent iterations — PM confirms dates | Rolling offline/cached-client API compatibility, media delivery/recovery, release preparation, physical-device planning and workstream quality reviews | SD-07-020–022; SD-08-027–031; SD-09-115–123; SD-10-110–114 | Contract/design review before affected implementation; separately authorised verification/release work |
| Gate 2 — 21 March 2027 target | Mobile usability, approved PWA installation/fallback/recovery, transaction consistency, device compatibility, CI gates, coordinated restore, deployment/rollback and operational evidence | Existing SD-09-103–110 extended by SD-09-119–123; D-28/29/32–D-36 | Implementation leads supply executed evidence, QA assesses and authorised stakeholders accept scope/risks |


## 6. Logical phase dependencies

DG-00 below is the **design process**, not a proposed application architecture. An arrow means the receiving slice needs the relevant input, not that an entire source phase must finish. Dotted financial/data edges represent deliberate feedback. Phase numbers organise subjects and do not prevent parallel work. Version 0.2 PWA/offline/media/environment/engineering design inputs travel through the same Phases 2–10 and feedback edges; no new phase or sequential gate dependency is added. The process diagram therefore remains unchanged.

```mermaid
flowchart TD
    P0["0 Discovery context — COMPLETED"] --> P1["1 Static audit — COMPLETED"]
    P1 --> P2["2 Requirements — IN PROGRESS"]
    P2 --> P3["3 Analysis and behaviour"]
    P2 --> P4["4 Architecture evaluation and design"]
    P3 -->|relevant boundary and use cases| P4
    P2 --> P5["5 Data architecture"]
    P2 --> P7["7 API and integration contracts"]
    P2 --> P8["8 Security privacy infrastructure"]
    P2 --> P9["9 QA and implementation planning"]
    P4 --> P5
    P4 --> P7
    P4 --> P8
    P3 --> P6["6 Booking and financial design"]
    P5 -. early agreement and event constraints .-> P6
    P6 -. financial data requirements .-> P5
    P6 --> P7
    P8 -->|privacy and operational constraints| P5
    P1 --> G1["Gate 1 required package"]
    P4 -->|target context containers and major ADRs| G1
    P5 -->|pilot model and migration plan| G1
    P7 -->|Iteration 1 contracts| G1
    P8 -->|personal data inventory| G1
    G1 --> P10["10 Consolidation and milestone presentation"]
    P6 --> I1["End of Iteration 1 financial and booking review"]
    P5 --> P9
    P7 --> P9
    P8 --> P9
    P9 -->|plans and evidence requirements only| X["Separately authorised implementation and verification"]
    G1 -->|reviewed slices and separate authority| X
    I1 -->|reviewed financial design before dependent work| X
    X --> G2["Gate 2 evidence-based pilot readiness decision"]
    P10 -->|checkpoint communication and decision record| G2
```

Gate 1 does not depend on the complete detailed Phase 6 package: **early** financial/data/API inputs are needed, while its full review remains end of Iteration 1. The final target provider/model choice cannot be backdated as a Gate 1 approval. Likewise, Gate 1 presentation is a Phase 10 slice, not a wait for all later artifacts. The implementation box creates no authority to perform that work now.

## 7. Detailed phase checklists

IDs are stable and sequential within each phase. Phase 0/1 checks reflect supplied discovery and completed **static** work; later checks credit documented activities only. Review/approval/runtime tasks stay open until actual evidence exists. Current phase statuses and individual evidence tables distinguish authored drafts, partial/joint work and blocked entry gates. Existing file links and the deliverable register distinguish41 available artifacts from19 uncreated gated paths.

### Phase 0 — Project Discovery

**Current status: COMPLETED.**

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Record supplied discovery context without claiming interviews, stakeholder agreement or approval. |
| Entry criteria | Supplied System Design Brief and assignment context available. |
| Dependencies | Supplied context only; no stakeholder interview evidence is asserted. |
| Expected deliverables / paths | Supplied context captured in this roadmap; supporting context remains in the existing audit Sections 2–4. No separate discovery file is proposed. |
| Required diagrams | DG-00 describes process dependencies only; no application architecture was decided in discovery. |
| Relevant business requirements | BR-01–BR-14 as supplied; proposed priority elevations remain unconfirmed. |
| Related audit findings | Context for all AUD-001–AUD-021; discovery itself does not resolve findings. |
| Workstreams involved | System Design; founders/product owner and PM as future confirmation authorities. |
| Outstanding decisions | DEC-004–DEC-009, DEC-012–DEC-013, DEC-034–DEC-035 remain PENDING DECISION. |
| Target milestone | Historical preparation before Iteration 0; not evidence that Iteration 0 or Gate 1 occurred. |
| Definition of Done | Nine supplied-context discovery activities recorded with source/assumption boundaries. No interviews or approvals claimed. |
| Review checkpoint | PENDING REVIEW — PM/product owner to validate context and responsibilities; activity completion is historical context only. |

- [x] SD-00-001 — Review the supplied System Design Brief.
- [x] SD-00-002 — Identify the project background and hackathon-to-pilot objective.
- [x] SD-00-003 — Identify business objectives and the creator-ownership, credibility and honesty principles.
- [x] SD-00-004 — Identify intended users and potential roles, distinguishing these from verified permissions.
- [x] SD-00-005 — Identify the intended one-township pilot scope and optional/excluded capabilities.
- [x] SD-00-006 — Identify budget, part-time team, mobile/data and personal-information constraints.
- [x] SD-00-007 — Identify major workstreams and the System Design coordination boundary.
- [x] SD-00-008 — Identify Iteration 0, Gate 1, end-of-Iteration-1 and Gate 2 expectations.
- [x] SD-00-009 — Establish initial System Design responsibilities from the supplied brief, without claiming stakeholder sign-off.

### Phase 1 — Existing System Audit

**Current status: COMPLETED.**

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Preserve the completed static baseline and corrected classifications; retain separate review and runtime-verification obligations. |
| Entry criteria | Repository access and Phase 1 documentation authorisation were available on the audited branch. |
| Dependencies | Phase 0 context and audited commit; existing audit remains an unchanged input. |
| Expected deliverables / paths | D-01: [Existing System Audit](audits/01-existing-system-audit.md), including preliminary component dispositions, findings, source inventories and existing-state diagrams. File remains draft pending System Design team review. |
| Required diagrams | DG-01–DG-10 already exist in the audit; source-reviewed only, renderer/runtime verification outstanding. |
| Relevant business requirements | BR-01–BR-14 individually assessed; BR-12 NOT IMPLEMENTED, BR-09/BR-10 SHOULD with unconfirmed proposed elevations. |
| Related audit findings | AUD-001–AUD-021 documented; none is closed merely because its audit entry is complete. |
| Workstreams involved | System Design authored static assessment; Data Engineering, Integration, Frontend, QA and Cloud provide future review/verification. |
| Outstanding decisions | All DEC entries remain pending. Runtime tests, deployment/provider checks, recovery drills and stakeholder acceptance are future dependencies. |
| Target milestone | Gate 1 audit/disposition artifact available; Gate 1 review/acceptance NOT established. |
| Definition of Done | Static investigation and authorised corrections complete; inventories reconciled and limitations explicit. No requirement is operationally accepted by source inspection alone. |
| Review checkpoint | PENDING REVIEW — System Design team/elective leads review D-01; QA/Cloud later supply authorised execution evidence. Track review under SD-02-001 and Gate 1 checkpoint SD-10-101. |

- [x] SD-01-001 — Inspect repository structure and engineering organisation using read-only inspection.
- [x] SD-01-002 — Assess existing documentation and record contradictions against implementation.
- [x] SD-01-003 — Inventory declared technologies, runtime and dependency configuration.
- [x] SD-01-004 — Assess existing architecture and record current context, containers and components.
- [x] SD-01-005 — Assess frontend routes, screens, state, mobile considerations and integration.
- [x] SD-01-006 — Assess backend composition, HTTP routing, domain responsibilities and adapters.
- [x] SD-01-007 — Inventory 25 functional areas across nine physical backend domain directories.
- [x] SD-01-008 — Assess schema, migrations, constraints and persistence declarations.
- [x] SD-01-009 — Inventory 109 API method/path combinations, including loop-registered actions.
- [x] SD-01-010 — Assess authentication, sessions, global roles and relationship-based authorisation.
- [x] SD-01-011 — Trace the existing booking states, positive path and missing alternative outcomes.
- [x] SD-01-012 — Assess simulated payments, two-sided commission calculations and earnings projections.
- [x] SD-01-013 — Assess external integration code and distinguish real adapters from stand-ins.
- [x] SD-01-014 — Assess AI prompts, validation, fallbacks, human approval and financial boundaries.
- [x] SD-01-015 — Assess private/public file ownership, publication, export and deletion behaviour.
- [x] SD-01-016 — Inventory defensive security controls through source/configuration review.
- [x] SD-01-017 — Prepare preliminary personal-data inventory and POPIA technical-readiness observations, without legal certification.
- [x] SD-01-018 — Inventory 18 test files and 121 statically identified cases without executing them.
- [x] SD-01-019 — Assess infrastructure, deployment and CI configuration without verifying deployment.
- [x] SD-01-020 — Map BR-01–BR-14 to source evidence and remaining gaps.
- [x] SD-01-021 — Register simulated, incomplete, demo-only and placeholder functionality.
- [x] SD-01-022 — Assess technical debt and reusable engineering strengths.
- [x] SD-01-023 — Record 36 preliminary component dispositions: KEEP 9, REFACTOR 25, REBUILD 2.
- [x] SD-01-024 — Record 21 findings and the consolidated risk register.
- [x] SD-01-025 — Assess current readiness as NOT READY FOR PILOT against the supplied requirements.
- [x] SD-01-026 — Apply the authorised audit corrections: personal-path removal, BR-12 classification and conditional-decision distinctions.
- [x] SD-01-027 — Complete direct document consistency, evidence/count, Markdown and Git-boundary checks for the static audit.

### Phase 2 — Requirements Engineering

**Current status: IN PROGRESS.**

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan a reviewable requirements and business-rule baseline derived from the audit, with unanswered choices visible rather than assumed. |
| Entry criteria | Phase 2.1 preparation evidenced by D-02; Phase 2.2/2.3 draft authoring authorised and completed in v0.4. D-01 remains available for team review; named stakeholders and formal decision/approval process still need agreement. Phase 3 is separately authorised for v0.6 analysis only; this does not approve requirements or authorise Phase 4. |
| Dependencies | Phase 1 evidence and D-02 prepared questions/decision dependencies. PostgreSQL engine known; 50 other records and remaining DEC-044 technical work open. Drafting can use confirmed requirements and explicit pending assumptions, while affected baselines need decisions or authorised scoped assumptions. |
| Expected deliverables / paths | [D-02 clarification](requirements/02-requirements-clarification.md), [D-03 SRS](requirements/03-software-requirements-specification.md) and [D-04 Business Rules](requirements/04-business-rules.md) exist as drafts. D-03/D-04 authoring and Codex cross-validation COMPLETED; overall PENDING REVIEW. D-32–D-36 receive requirements inputs only; future design files remain uncreated. |
| Required diagrams | No mandatory standalone diagram; actor/workflow questions feed DG-11–DG-24 and DG-44 in Phase 3. Eligibility/acceptance questions also feed DG-45–DG-56. |
| Relevant business requirements | All BR-01–BR-14, decomposed individually; no new priority/provider/commission is approved by this task list. |
| Related audit findings | All findings inform elicitation; prioritise AUD-001–AUD-005, AUD-009, AUD-011, AUD-016, AUD-018, AUD-020–AUD-021. |
| Workstreams involved | System Design coordinates; founders/product owner decide product policy; PM confirms priorities/calendar/acceptance; all technical leads contribute. |
| Outstanding decisions | D-02 records 37 PENDING DECISION / 13 PENDING TECHNICAL EVALUATION outcomes; DEC-044 engine selection approved, implementation choices still pending. Resolve each affected slice without inventing other approvals; priorities/namespaces remain subject to clarification. |
| Target milestone | Gate 1: sufficiently agreed scope, pilot rules and Iteration 1 acceptance inputs; refine financial policy by end of Iteration 1; maintain rolling baseline. New scope/eligibility/mobile/environment/standards/media inputs are supporting Gate 1 priorities only. |
| Definition of Done | D-02–D-04 provide traceable actors, rules, alternatives and measurable acceptance methods; unresolved choices and unapproved numeric targets remain labelled. Relevant slice has recorded reviews/approval status. Proposed PWA/offline, engineering/DX, regional and media requirements are clearly distinguished from approved BRs; target values require elicitation/review. |
| Review checkpoint | Product owner/PM plus elective leads review the requirement slice before dependent contracts or implementation; mandatory BR-08/BR-14 obligations remain independent of BR-09/BR-10 choices. |

- [ ] SD-02-001 — Arrange review of the corrected audit baseline and record unresolved objections separately from completed audit work.
- [x] SD-02-002 — Extract unresolved business decisions from the brief/audit and link each affected BR.
- [x] SD-02-003 — Extract unresolved technical and operational decisions, retaining verification limits.
- [x] SD-02-004 — Prepare founder questions on business scope, spending, payment meaning and repository governance.
- [x] SD-02-005 — Prepare product-owner questions on eligibility, lifecycle policies, priorities and optional modules.
- [x] SD-02-006 — Prepare PM questions on milestone acceptance, assessment weeks, iteration dates and decision owners.
- [x] SD-02-007 — Prepare separate questions for Data Engineering, Integration, Frontend, QA and Cloud leads.
- [ ] SD-02-008 — Agree decision tracking, evidence, reviewer/approver roles and escalation process; populate it only with actual responses.
- [x] SD-02-009 — Record assumptions with validation owners, affected requirements and consequences if false.
- [x] SD-02-010 — Decompose each of BR-01–BR-14, preserving confirmed MUST/SHOULD/COULD priorities and unconfirmed elevations.
- [x] SD-02-011 — Define stable FR identifiers and group conventions, including FR-AUTH, FR-TRUST, FR-VAULT, FR-HUB, FR-MATCH, FR-BOOK, FR-PAY, FR-REVIEW, FR-ADMIN, FR-NOTIFY and FR-DATA where applicable.
- [x] SD-02-012 — Define actors, global roles, memberships, grants, ownership and domain-specific capabilities for each requirement.
- [x] SD-02-013 — Specify requirement preconditions and expected system behaviour for selected pilot journeys.
- [x] SD-02-014 — Specify alternative, failure, manual-intervention and exception outcomes, including all BR-08 cases.
- [ ] SD-02-015 — Define testable acceptance criteria for each requirement without changing existing test expectations by assumption.
- [x] SD-02-016 — Map functional requirements to implemented, partial, simulated and missing functionality; identify additional requirements for review.
- [ ] SD-02-017 — Elicit measurable performance, availability, scalability and reliability objectives and their measurement methods.
- [ ] SD-02-018 — Elicit security, privacy, accessibility and maintainability objectives with review responsibilities.
- [ ] SD-02-019 — Elicit recoverability, observability, financial correctness, cost and mobile-data objectives; do not invent approved numeric targets.
- [x] SD-02-020 — Document registration/contact, creator/business verification, publication, booking eligibility and access-permission rules.
- [x] SD-02-021 — Document agreement preservation, user-set pricing, commission, held/release, cancellation, refund, dispute, review and earnings rules as pending where unresolved.
- [x] SD-02-022 — Document human AI approval, third-party sharing, retention, correction, export and deletion rules.
- [ ] SD-02-023 — Reconcile audit findings and older product-document inconsistencies with stakeholder responses; track approved changes rather than silently replacing scope.
- [ ] SD-02-024 — Prepare Gate 1 pilot/Iteration 1 requirement slices and submit them for product-owner, PM and technical-lead review.
- [x] SD-02-025 — Plan proposed PWA requirements and pilot acceptance questions under FR-PWA, linking DEC-038 and BR-01/mobile objectives without amending BR-01–BR-14.
- [x] SD-02-026 — Plan the offline feature eligibility matrix in Section 2.2 under FR-OFFLINE, distinguishing recoverable local drafts from authoritative online business transactions.
- [ ] SD-02-027 — Plan offline privacy, shared-device storage, cleanup, expiration and sensitive-persistence justification requirements with privacy review under NFR-PRIV.
- [ ] SD-02-028 — Plan measurable mobile/PWA performance and accessibility acceptance criteria for initial/repeat/offline startup, bundle size, images, data, low memory, reconnection and updates; elicit targets rather than approve numbers.
- [x] SD-02-029 — Plan engineering/developer-experience requirements and namespaces for reproducible environments, automation, testing, Git, release and documentation standards; retain existing conventions pending review.
- [x] SD-02-030 — Plan South African localisation requirements for ZAR/integer cents/rounding, timestamps and Africa/Johannesburg presentation, phone normalisation, dates, addresses/service areas and plain language; keep additional languages conditional.
- [ ] SD-02-031 — Plan realistic media ownership, formats, size/quota, delivery, recovery, consent, lifecycle and cost requirements with Vault/Hub/Marketplace stakeholders; video/audio remain unapproved.
- [x] SD-02-032 — Extend stakeholder clarification planning to the refinement-origin DEC-038–DEC-051 choices and existing budget/media/retention decisions; identify affected requirements and authority without conducting elicitation here.


#### Phase 2.1 preparation, review and next activity

[D-02](requirements/02-requirements-clarification.md) v0.1 is **Draft — Pending Stakeholder Clarification**. Authoring and the initial System Designer consistency review are **COMPLETED** (the review is reported in this synchronisation assignment). That review confirms 51 detail records, one engine-only outcome, 37 pending decisions, 13 pending technical evaluations, 15 shortlist/13 technical/22 other routes, all 14 BRs/21 AUDs/18 ADRs. The prepared discussion grouping is A 4 / B 9 / C 5 / D 6 / E 7 / F 11 / G 8 plus one approved engine record, total 51 (D-02 Section 7). It establishes document consistency, not a stakeholder meeting, policy approval, agreed review authority or accepted requirements baseline.

| Sub-phase | Status | Evidence / remaining boundary |
|---|---|---|
| 2.1 Clarification question preparation | COMPLETED | D-02 Sections 8–18; all 51 decisions analysed and questions/recommendations prepared |
| 2.1 Decision register preparation | COMPLETED | D-02 individual records, dependency matrices and Appendix A; named approvals still pending except engine confirmation |
| 2.1 Stakeholder confirmation | PENDING DECISION | 37 decision records plus product/privacy input to technical questions; no meeting/response approval inferred |
| 2.1 Technical workstream evaluation | PENDING REVIEW | 13 PENDING TECHNICAL EVALUATION records plus open implementation details under DEC-044; evaluations not completed |
| 2.2 SRS authoring | COMPLETED | [D-03](requirements/03-software-requirements-specification.md) v0.2, Draft — Pending Requirements Review; 323 requirements/555 specific criteria; original IDs preserved, pending targets/policy parameters explicit |
| 2.2 Requirements review | PENDING REVIEW | Product/PM/elective-lead/privacy review, measurable-target elicitation and testability closure remain outstanding; Codex validation is not independent human review |
| 2.3 Business Rules authoring | COMPLETED | [D-04](requirements/04-business-rules.md) v0.2, Draft — Pending Business Rule Confirmation; 129 individually refined rules/14 decision tables with 78 condition rows |
| 2.3 Policy confirmation | PENDING REVIEW | Business/privacy/operational rules and exceptions await authorised confirmation; no response fabricated |

Overall Phase 2.1 is **not formally complete or approved**, and Phase 2 remains **IN PROGRESS**. D-03/D-04 drafting and cross-document checks are complete; requirements validation, policy approval and formal Phase 2 completion are pending. Separately authorised Phase 3 analysis remains IN PROGRESS with conditional models. Later independent documentation is now prepared where permitted; explicit entry-gated work is not begun (see D-10 Section 5).

Continue **Phase 2 requirements/policy review and Phase 3 product/relevant-lead walkthrough**, using D-02 routes, D-03 Sections 24/26/27, D-04 Sections 30–33 and D-05–D-09. Confirmed BRs and PostgreSQL inform analysis; recommendations and conditional parameters stay labelled. No stakeholder discussion or independent human review was performed during authoring. Phase 4 independent options/ADR preparation is now IN PROGRESS; selected target/component work remains gated.

#### Individual assessment of all 32 Phase 2 tasks

Assessment labels describe the full original task, not stakeholder status. “Fully satisfied” is the only basis for a new checked box. Other rows retain unchecked boxes; a documented question, internal review or selected engine cannot satisfy a compound agreement/specification task. Task descriptions above are preserved exactly. Evidence includes unchanged D-02, the supplied initial D-02 review, newly authored D-03/D-04 and their Codex cross-validation. No requirement/task wording is weakened to claim completion; SD-02-015 remains partial after the v0.2 quality refinement: operation-specific criteria and measurement plans are authored, but unresolved numerical/policy parameters still prevent final acceptance verdicts for some requirements.

| Task ID | Assessment | Supporting evidence / progress | Remaining condition or completion boundary |
|---|---|---|---|
| SD-02-001 | Partially satisfied | [D-02 Section 3](requirements/02-requirements-clarification.md#3-source-documents-and-evidence) records audit/code baseline use; the supplied D-02 internal consistency review is complete. | Review of D-02 is not evidence that the corrected audit baseline review was arranged and its unresolved objections recorded; retain the audit review/objection checkpoint. |
| SD-02-002 | Fully satisfied | [D-02 Groups A–G](requirements/02-requirements-clarification.md#9-group-a--business-model-and-financial-rules) and [D-02 Section 19](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix) extract unresolved business choices and map the affected BRs. | Complete extraction only; policy answers remain pending. |
| SD-02-003 | Fully satisfied | [D-02 Section 18](requirements/02-requirements-clarification.md#18-technical-workstream-follow-ups) and [D-02 Section 22](requirements/02-requirements-clarification.md#22-assumptions-constraints-and-outstanding-risks) extract technical/operational questions and verification limits; [DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine) retains open implementation choices. | Complete extraction only; no technical agreement or runtime proof implied. |
| SD-02-004 | Fully satisfied | [DEC-001](requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-010](requirements/02-requirements-clarification.md#dec-010--messaging-budget), [DEC-011](requirements/02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs) and [DEC-012](requirements/02-requirements-clarification.md#dec-012--repository-visibility) contain founder scope, money, budget and repository questions. | Questions prepared; no founder responses received. |
| SD-02-005 | Fully satisfied | [D-02 Group B](requirements/02-requirements-clarification.md#10-group-b--pilot-scope-and-feature-prioritisation), [Group C](requirements/02-requirements-clarification.md#11-group-c--booking-lifecycle-and-dispute-management), [Group D](requirements/02-requirements-clarification.md#12-group-d--identity-privacy-and-user-eligibility) and [Group F](requirements/02-requirements-clarification.md#14-group-f--product-behaviour-and-integrations) contain product eligibility, policy, priority and optional-feature questions. | Questions prepared; pilot scope/rules unapproved. |
| SD-02-006 | Fully satisfied | [DEC-034](requirements/02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership), [DEC-035](requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority) and [D-02 Section 24](requirements/02-requirements-clarification.md#24-gate-and-iteration-dependencies) prepare PM calendar, assessment-week, acceptance/authority and ownership questions. | Questions prepared; no calendar or approval-process agreement implied. |
| SD-02-007 | Fully satisfied | [D-02 Section 16](requirements/02-requirements-clarification.md#16-stakeholder-responsibility-matrix) identifies lead responsibilities and [D-02 Section 18](requirements/02-requirements-clarification.md#18-technical-workstream-follow-ups) routes separate question sets to Data, Integration, Frontend, QA and Cloud. | Workstream question preparation complete; technical evaluations/replies remain pending. |
| SD-02-008 | Awaiting stakeholder decision | [D-02 Section 6](requirements/02-requirements-clarification.md#6-decision-classification-and-approval-rules), [DEC-035](requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority) and [D-02 Section 25](requirements/02-requirements-clarification.md#25-decision-recording-and-change-management) propose tracking/evidence/review/escalation; DEC-044 is the sole supplied outcome. | Agreement on tracking, reviewer/approver authority and escalation is absent; a prepared register cannot satisfy “Agree”. |
| SD-02-009 | Fully satisfied | [D-03 Section 9](requirements/03-software-requirements-specification.md#9-assumptions-constraints-and-dependencies) records eleven explicit assumptions, each with validation-owner role, affected requirements/decisions and consequence if false. | Assumption record authoring complete; owner agreement and validation of assumptions remain open. |
| SD-02-010 | Fully satisfied | [D-03 Sections 11/23](requirements/03-software-requirements-specification.md#11-original-business-requirements) and its Section 23 matrix decompose all fourteen BRs into linked FR/NFR/data/rule/verification coverage. | Original priorities retained; BR-09/10/13 proposed elevations and conditional policy parameters remain unconfirmed. |
| SD-02-011 | Fully satisfied | [D-03 Section 10](requirements/03-software-requirements-specification.md#10-requirement-classification-and-identification) and Appendices A–C define stable FR/NFR/DR/ER/EI IDs and family conventions, including FR-DATA. | Identifier/group definition complete; no implementation or complete requirements approval implied. |
| SD-02-012 | Fully satisfied — completion retained | [D-03 Sections 7/12](requirements/03-software-requirements-specification.md#12-actor-and-permission-requirements), operation matrix 12.1 and every FR distinguish primary initiator, affected/provider/process participants and the required owner/business/case relationship; D-04 actors/triggers distinguish requests, decisions and execution. | Definitions support actor identification without inventing grants. Named operational owners and exact eligibility/reviewer policy remain conditional DEC-003/013/017/021/022/025/027/035/037; these are approval/design dependencies, not hidden completed agreements. |
| SD-02-013 | Fully satisfied | [D-03 Sections 13–18](requirements/03-software-requirements-specification.md#13-functional-requirements) define triggers/preconditions, required outcomes and postconditions for selected pilot journeys; conditional activation guards are explicit. | Requirements draft authoring complete; neither running behaviour nor policy approval is claimed. |
| SD-02-014 | Fully satisfied | [D-03 Sections 13/22](requirements/03-software-requirements-specification.md#13-functional-requirements) specify per-FR negative/alternative outcomes, including permission, transition, concurrency, provider and manual-escalation failures; [D-04 Section 29](requirements/04-business-rules.md#29-business-decision-tables) exposes all BR-08 policy-dependent cases. | Cancellation/expiry/no-show/non-approval/dispute/refund capabilities retained without inventing outcome parameters. |
| SD-02-015 | Partially satisfied — remains unchecked | [D-03 Section 22](requirements/03-software-requirements-specification.md#22-acceptance-criteria-and-verification-strategy) and each requirement contain 555 specific criteria, retaining all 537 original IDs; NFR records identify metric/unit, environment/workload, evidence and threshold owner. Existing application test expectations are unchanged. | Criteria authoring/refinement is complete, but final threshold-dependent or policy-dependent verdicts still require agreed targets, eligibility/windows/amounts/retention and relevant review. No approved thresholds, stakeholder acceptance or executed tests are inferred; full task completion is not claimed. |
| SD-02-016 | Fully satisfied | [D-03 Sections 13–15](requirements/03-software-requirements-specification.md#13-functional-requirements) record a current implementation classification/evidence for each FR; Section 23 maps original BRs and all audit findings, with proposed/conditional additions labelled. | Static mapping only; target requirements do not close implementation gaps, establish provider delivery or change the audit assessment. |
| SD-02-017 | Pending stakeholder decision | [D-03 Section 16](requirements/03-software-requirements-specification.md#16-non-functional-requirements) drafts performance/availability/scale/reliability metrics, conditions, methods and target-status fields. | Actual stakeholder/elective-lead elicitation and target confirmation remain pending; drafting a measurement plan does not satisfy “Elicit”. |
| SD-02-018 | Pending stakeholder decision | [D-03 Sections 16/19](requirements/03-software-requirements-specification.md#19-security-and-privacy-requirements) draft security/privacy/accessibility/maintainability objectives and review roles; existing WCAG objective retained. | Obtain stakeholder/lead/privacy input and agree review responsibilities and unresolved control criteria. No privacy or independent human review performed. |
| SD-02-019 | Pending technical evaluation | [D-03 Section 16](requirements/03-software-requirements-specification.md#16-non-functional-requirements) drafts recovery/observability/integrity/cost/mobile-data methods with TBC RPO/RTO, budget and workload parameters. | Technical feasibility and stakeholder objectives/caps remain open; no invented approved performance, recovery or cost numbers. |
| SD-02-020 | Fully satisfied | [D-04 Sections 5–10/13](requirements/04-business-rules.md#5-actors-roles-and-permissions) define registration/contact, scoped roles/memberships/grants, verification, publication and booking/access conditions. | Rule catalogue authored; exact eligibility/verification/publication policies remain conditional and subject to review. |
| SD-02-021 | Fully satisfied | [D-04 Sections 13–21/29](requirements/04-business-rules.md#13-booking-and-agreement-rules) document agreement, human-set prices, commissions, sandbox hold/release, cancellations, refunds, disputes, reviews and earnings, with unknown policies explicit. | All five fee illustrations remain simulated/illustrative; direct recording conditional, live platform processing excluded. No policy approved by authoring. |
| SD-02-022 | Fully satisfied | [D-04 Sections 11/24](requirements/04-business-rules.md#11-studio-ai-rules) define human AI approval, no financial AI authority, sharing, minimisation, access/correction/export, retention/deletion and consent; D-03 Sections 13/19 link corresponding criteria. | No final retention period/provider consent/legal conclusion adopted; policy and privacy review remain pending. |
| SD-02-023 | Pending stakeholder decision | [D-03 Section 24](requirements/03-software-requirements-specification.md#24-outstanding-decisions-and-conditional-requirements) reconciles draft meanings and retains conflicts/DEC dependencies; D-04 preserves prototype versus proposed rules. | Actual stakeholder responses beyond engine approval are absent; reconcile authorised responses and approved scope changes before completion. |
| SD-02-024 | Pending review | [D-03 Sections 23/26/27](requirements/03-software-requirements-specification.md#26-requirements-review-and-change-control) and [D-04 Section 33](requirements/04-business-rules.md#33-review-and-change-control) prepare traceable review inputs, conditions and handoffs. | Gate 1/Iteration 1 slice selection and actual submission to product owner/PM/technical leads are not evidenced; Codex cross-validation is not submission or independent review. |
| SD-02-025 | Fully satisfied | [DEC-038](requirements/02-requirements-clarification.md#dec-038--pwa-inclusion), [D-02 Section 19.2](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix) and [D-02 Section 24](requirements/02-requirements-clarification.md#24-gate-and-iteration-dependencies) plan PWA scope/acceptance questions under FR-PWA and BR-01 context. | Planning complete only; DEC-038/product acceptance and PWA implementation remain open. |
| SD-02-026 | Fully satisfied | Existing roadmap Section 2.2's proposed matrix is supported by [DEC-039](requirements/02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) and [D-02 Section 19.2](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix). | Eligibility/draft-versus-authority planning complete; no offline scope approval, synchronisation design or implementation implied. |
| SD-02-027 | Pending review | [D-03 Sections 14/19](requirements/03-software-requirements-specification.md#14-progressive-web-application-and-offline-requirements) and NFR-PRIV-006/RULE-OFFLINE-003/006 cover isolation, shared-device cleanup and sensitive-persistence justification. | Required privacy review, exceptions/purpose/retention agreement and reviewer confirmation remain outstanding; planning does not satisfy the compound review requirement. |
| SD-02-028 | Pending stakeholder decision | [D-03 Sections 14/16/22](requirements/03-software-requirements-specification.md#16-non-functional-requirements) draft mobile/PWA load/repeat/offline/reconnection/update, bundle/image/data/low-memory/accessibility measures and methods. | Targets and physical-device/network measurement conditions still need elicitation/lead agreement. No proposed or TBC number is an approved target. |
| SD-02-029 | Fully satisfied | [DEC-043](requirements/02-requirements-clarification.md#dec-043--local-development-environment), [DEC-045](requirements/02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation), [DEC-046](requirements/02-requirements-clarification.md#dec-046--test-driven-development), [DEC-047](requirements/02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards), [DEC-048](requirements/02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards), [DEC-049](requirements/02-requirements-clarification.md#dec-049--release-and-versioning-strategy) and [D-02 Section 19.2](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix) plan engineering/DX requirements/namespaces while retaining current conventions. | Clarification-input planning complete; environment/tooling/method adoption and detailed standards remain pending. |
| SD-02-030 | Fully satisfied | [DEC-051](requirements/02-requirements-clarification.md#dec-051--localisation), [DEC-026](requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries) and [D-02 Section 19.2](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix) plan ZAR/cents/rounding, timestamps/timezone, phone/date/address/area/plain-language inputs and conditional multilingual scope. | Planning complete only; no regional policy or additional pilot language approved. |
| SD-02-031 | Pending technical evaluation | [D-03 Section 15](requirements/03-software-requirements-specification.md#15-media-management-requirements) and [D-04 Section 26](requirements/04-business-rules.md#26-media-management-rules) draft ownership/formats/limits/quota/recovery/consent/lifecycle needs and retain the existing 5 MiB evidence separately. | Representative pilot assets, stakeholder input, bandwidth/storage cost/affordability and approved limits remain outstanding; video/audio and resumption remain conditional. |
| SD-02-032 | Fully satisfied | [D-02 Section 7](requirements/02-requirements-clarification.md#7-decision-register-overview), [D-02 Section 16](requirements/02-requirements-clarification.md#16-stakeholder-responsibility-matrix), [D-02 Section 18](requirements/02-requirements-clarification.md#18-technical-workstream-follow-ups) and [D-02 Section 19](requirements/02-requirements-clarification.md#19-business-requirements-traceability-matrix) extend all 51 decision records with owner/review routes, dependencies and affected requirements; DEC-044 scope is explicit. | Clarification planning complete without claiming meetings/elicitation or broader approvals. |


### Phase 3 — System Analysis and Behavioural Modelling

**Current status: IN PROGRESS.**

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan system boundaries, interactions, use cases, data flows and exception behaviour without producing those designs in this roadmap. |
| Entry criteria | Separate Phase 3 authorisation received; D-01/D-02 and D-03/D-04 v0.2 inspected; unapproved requirement slices and actor/policy assumptions explicitly labelled. |
| Dependencies | Phase 2 remains IN PROGRESS; its draft actors/requirements/rules support conditional analysis, not stakeholder approval. D-05–D-09 now document current/target information, exceptions and gaps. Formal UML view, confirmed administration minimum and relevant-lead walkthrough remain outstanding. Detailed financial/data/architecture work stays in Phases 4–8. |
| Expected deliverables / paths | D-05 [System Analysis](analysis/05-system-analysis.md); D-06 [Use Cases](analysis/06-use-case-specification.md); D-07 [DFDs](analysis/07-data-flow-diagrams.md); D-08 [Workflows](analysis/08-business-workflows.md); D-09 [Gaps](analysis/09-gap-analysis.md), each v0.1/PENDING REVIEW. D-32 and D-36 are shared destinations for offline/update/media detail. |
| Required diagrams | DG-11–DG-24 and DG-44; booking/payment states DG-33–DG-34 maintained in Phase 6 rather than duplicated. Mermaid where semantically adequate; formal UML use cases/DFDs need suitable notation, not mislabeled flowcharts. DG-46–DG-50 and DG-56 add lifecycle/connectivity/draft/recovery models; do not duplicate existing booking states. |
| Relevant business requirements | BR-01–BR-14 where selected workflows apply; model BR-05/06/08/14 exception obligations early. |
| Related audit findings | AUD-001–AUD-005, AUD-009–AUD-012, AUD-016–AUD-018, AUD-020–AUD-021; reuse AUD-019 strengths. |
| Workstreams involved | System Design with Data Engineering, Integration, Frontend, QA and Cloud; product owner validates business behaviour. |
| Outstanding decisions | DEC-001–DEC-009, DEC-013–DEC-024, DEC-026–DEC-030, DEC-036–DEC-037 affect particular models. DEC-038–DEC-041/050; DEC-024 offline/privacy extension. |
| Target milestone | Gate 1 boundary/key-flow slice as architecture/API input; detailed booking/payment exception models by end of Iteration 1; other models before dependent implementation. Connectivity boundaries support Gate 1; needed retry/sync detail by end of Iteration 1, remaining models before affected implementation. |
| Definition of Done | Each selected workflow has a reviewed use case/model, normal and alternative paths, ownership and traceability; AS-IS/TO-BE is explicit, and decision gaps are not hidden. Local draft, authoritative transaction, stale state, unknown outcome and failed synchronisation paths are explicit; sensitive local persistence requires privacy review. |
| Review checkpoint | Author cross-model/identifier/DFD-boundary checks completed; relevant-lead/product walkthrough, policy confirmation and acceptance remain pending before finalisation/implementation. |

- [x] SD-03-001 — Identify actors and stakeholder interactions, distinguishing operational staff, business memberships and configured reviewers.
- [x] SD-03-002 — Define pilot system boundaries, external parties, manual operations and excluded capabilities.
- [ ] SD-03-003 — Create a UML use case diagram using suitable notation/tooling and distinguish pilot from deferred cases.
- [x] SD-03-004 — Write use case specifications with actors, triggers, preconditions, normal/alternative paths and postconditions.
- [x] SD-03-005 — Model DFD Level 0 with named system/external data exchanges.
- [x] SD-03-006 — Model DFD Level 1, balancing flows against Level 0.
- [x] SD-03-007 — Select and justify DFD Level 2 detail for trust/privacy and booking/financial flows; balance against Level 1.
- [x] SD-03-008 — Model registration and contact-verification workflow, including delivery failure and recovery.
- [x] SD-03-009 — Model identity verification workflow, conditional external/manual boundaries and abandoned evidence handling.
- [x] SD-03-010 — Model creative discovery and recommendation workflow, including unavailable AI and human choice.
- [x] SD-03-011 — Model service publication workflow, permission, verification gates and later unpublishing.
- [x] SD-03-012 — Model booking workflow and agreement establishment, aligning later state design with Phase 6.
- [x] SD-03-013 — Model payment workflow alternatives under the selected sandbox/direct-recording scope; preserve undecided choices.
- [x] SD-03-014 — Model delivery workflow and file ownership/access, including upload interruption.
- [x] SD-03-015 — Model approval workflow and its effect on completion/review/financial eligibility.
- [x] SD-03-016 — Model revision workflow, repeated submissions, agreement limits and non-approval escalation.
- [x] SD-03-017 — Model cancellation, expiration and no-show workflows with responsible actors and required exceptions.
- [x] SD-03-018 — Model refund workflow and its operational/financial reconciliation interactions with Phase 6.
- [x] SD-03-019 — Model dispute workflow, evidence, resolution responsibilities and permitted outcomes.
- [x] SD-03-020 — Model earnings-record and export workflow, separating simulated and eligible genuine records.
- [ ] SD-03-021 — Model administration workflow for the confirmed minimum, including independent BR-08 resolution needs.
- [x] SD-03-022 — Compare existing versus proposed workflow coverage without treating proposed behaviour as implemented.
- [x] SD-03-023 — Document functional, technical and operational gap analyses with FR/BR and AUD references.
- [ ] SD-03-024 — Review model consistency, selected activity/sequence/state views and DFD balancing with the relevant leads.
- [x] SD-03-025 — Plan offline/online/degraded connectivity state modelling, user-visible stale-data indicators and online-only eligibility in DG-47, including device/browser limitations.
- [x] SD-03-026 — Plan a local draft lifecycle model covering creation, edits, recovery, account separation, expiration, disposal and conversion into an authenticated server request; no booking confirmation occurs locally.
- [x] SD-03-027 — Plan offline draft synchronisation, pending-operation, version/conflict, duplicate and failed-sync workflows in DG-48; distinguish user review from automatic retry authority.
- [x] SD-03-028 — Plan failed-request recovery workflows in DG-49, including lost acknowledgements, reconnect, authentication expiry, status reconciliation and explicit user choices.
- [x] SD-03-029 — Extend media-interruption analysis into DG-50 covering upload preparation, progress, cancellation, partial state, integrity, retries and recovery after reopening the application.
- [x] SD-03-030 — Plan application-update workflows in DG-46/DG-56 covering waiting/active workers, preserved drafts, stale tabs, version changes and user-controlled activation.

#### Phase 3 authoring evidence and pending review

Five v0.1 analysis drafts are authored and cross-checked, not formally accepted. Checklist completion below concerns the complete **authoring/planning activity** in each unchanged task; policy-dependent outcomes are conditional, not newly approved. Exactly 27 tasks are checked and SD-03-003/021/024 remain unchecked.

| Task | Evidence | Completion boundary |
|---|---|---|
| SD-03-001 | D-05 Section 4; D-06 per-case actor fields | Roles, ownership, named-business membership and distinct reviewer purposes identified. |
| SD-03-002 | D-05 Sections 1/5/6; D-07 contexts | Pilot/manual/external/excluded boundaries distinguished. |
| SD-03-003 | D-06 Section 2; DG-11 | PARTIAL: permitted actor-to-use-case table provided. No literal formal UML diagram produced, so task remains unchecked. |
| SD-03-004 | D-06 Sections 2–4 | 35 cases include triggers, actors, preconditions, success/alternative flows, postconditions, current status and traceability; all 214 existing FRs linked. |
| SD-03-005 | D-07 Sections 2.1/3.2; DG-12 | Separate AS-IS and requirements contexts name external information exchanges. |
| SD-03-006 | D-07 Sections 2.2–2.3/3.3–3.4; DG-13 | Each family's Level 0/1 external exchange set is preserved. |
| SD-03-007 | D-07 Section 4; DG-14/15 | Five selected decompositions justify sensitive/financial/media/case detail and preserve parent ports. |
| SD-03-008 | D-08 Section 3; DG-16; UC-001/002 | Contact input, actual delivery, expired/invalid proof and permitted recovery. |
| SD-03-009 | D-08 Section 4; DG-17; UC-005/006 | Conditional external/manual assurance, business representation and incomplete/abandoned evidence lifecycle. |
| SD-03-010 | D-08 Section 5; DG-18; UC-010/011 | Public candidate filtering, fallback, reasons and human choice independent of optional Studio. |
| SD-03-011 | D-08 Section 5; DG-19; UC-007–009 | Ownership, original/public-copy distinction, gates, consent and withdrawal. |
| SD-03-012 | D-08 Section 6; UC-012–014; D-07 Section 4.3 | Direct and conditional job request, preserved agreement and concurrent actions; no final Phase 6 state design. |
| SD-03-013 | D-08 Section 9; UC-021–023 | Required sandbox scope and conditional direct-record alternatives modelled; no provider/commission selection. |
| SD-03-014 | D-08 Sections 8/13; DG-20/50; UC-019/034 | Private access, owned completed files, interruption and separate delivery commitment. |
| SD-03-015 | D-08 Section 8; DG-21; UC-020 | Explicit approval/work completion, review eligibility and separate payment evidence; no release from silence. |
| SD-03-016 | D-08 Section 8; DG-22; UC-020 | Versioned redelivery, agreed revision limits and non-approval escalation with pending time windows. |
| SD-03-017 | D-08 Section 7; DG-23; UC-015–018 | Stage/actor checks, disputed no-show evidence, expiration and separate refund assessment. |
| SD-03-018 | D-08 Section 10.1; UC-024–026 | Refund request/decision/execution/reconciliation and conditional outside-refund record; no money movement inferred. |
| SD-03-019 | D-08 Section 10.2; UC-027 | Purpose-limited evidence, assignment, reasons, escalation/appeal conditions and separate consequences. |
| SD-03-020 | D-08 Section 11; DG-24; UC-029 | Owned export and completed/paid eligibility, simulated exclusion and accurate provenance. |
| SD-03-021 | D-08 Section 10; DG-44; UC-030 | PARTIAL: conditional operational analysis and independent BR-08 duties prepared; confirmed minimum/grants remain DEC-005/013/025/035/037 dependencies. |
| SD-03-022 | D-08 Sections 2/15; D-09 Sections 2–5 | Existing positive loop and missing/proposed outcomes compared without implementation claims. |
| SD-03-023 | D-09 Sections 3–7 | 14 BR and 21 exact-severity AUD mappings plus functional/data/integration/privacy/operational/verification gaps and workstream routes. |
| SD-03-024 | D-07 Section 5; D-08 Section 15 | PENDING REVIEW: author checks done; no relevant-lead/product walkthrough or independent acceptance performed. |
| SD-03-025 | D-08 Section 12; DG-47; UC-033/035 | Online/degraded/offline/reconnecting, stale/unknown outcomes and browser/foreground limitations. |
| SD-03-026 | D-08 Section 12; DG-48; UC-033 | Create/edit/recover, owner separation, policy expiry/disposal and explicit online revalidation/conversion. |
| SD-03-027 | D-08 Section 12; DG-48; UC-033 | Version conflicts preserve alternatives; failed/pending sync and duplicate reconciliation do not create automatic authority. |
| SD-03-028 | D-08 Section 12; DG-49 | Lost acknowledgements, reopened client, expired authentication, status reconciliation and explicit retry/wait/support. |
| SD-03-029 | D-08 Section 13; DG-50; UC-034 | Preparation/progress/cancel/partial state, integrity, retries and reopened-app recovery; resumption remains conditional. |
| SD-03-030 | D-08 Section 14; DG-56; UC-035 | Waiting/active versions, preserved drafts, stale tabs and user activation planned; DG-46 technical lifecycle remains future design. |

All related IDs resolve to the five linked deliverables above, their local UC IDs and existing requirement/rule/decision sources. Relevant-lead review, literal UML and the confirmed administration minimum prevent overall Phase 3 completion. The later DG-46 conditional lifecycle/options draft is now in D-32, without completing any Phase 3 pending task. Final booking/payment state machines, database/API design and selected target/component architecture remain gated/unstarted. No model asserts execution or closes an audit finding.

## Phase 4 — Software Architecture Design

**Current status: IN PROGRESS.**

**Continuation boundary:** Independent options/ADR/shared-supporting preparation only. Elective-lead constraints, agreed criteria and selected target/component slice remain unavailable; D-11/D-12 not begun.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan proportionate architecture/technology evaluation and reviewed target documentation; do not preselect architecture or replace technologies by preference. |
| Entry criteria | Separate authorisation; requirement/boundary slice and elective-lead constraints available. |
| Dependencies | Phases 2–3 by slice; Phase 1 reuse evidence; parallel input from Phases 5, 6, 7 and 8. Do not wait for all later models before Gate 1 context/container work. |
| Expected deliverables / paths | D-10 [architecture/10-architecture-evaluation.md](architecture/10-architecture-evaluation.md); D-11 `architecture/11-target-system-architecture.md`; D-12 `architecture/12-component-and-integration-design.md`; D-13 [architecture/13-technology-stack.md](architecture/13-technology-stack.md); planned ADR files in `architecture/adr/`. D-32 [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md); D-33 [engineering/33-development-environment.md](engineering/33-development-environment.md); D-34 [engineering/34-engineering-standards.md](engineering/34-engineering-standards.md); D-36 [architecture/36-media-management-design.md](architecture/36-media-management-design.md); ADR-013–ADR-018. |
| Required diagrams | DG-25 C4 context; DG-26 container (Gate 1); DG-27 component; DG-28 selected Level 4/UML class conditional. No target application diagram is created in this roadmap. DG-45/46/51/52/56 supplement existing component views; further diagram creation remains future work. |
| Relevant business requirements | All selected pilot BR-01–BR-14 and NFRs; essential versus optional features remain explicit. |
| Related audit findings | AUD-006–AUD-010, AUD-013–AUD-017, AUD-019–AUD-021; AUD-001–AUD-005/AUD-009 constrain core boundaries. |
| Workstreams involved | System Design coordinates architectural consistency; elective leads own recommendations for their technology/operations; approval authority is DEC-035. |
| Outstanding decisions | DEC-001–DEC-013, DEC-020, DEC-024–DEC-025, DEC-029–DEC-032, DEC-034–DEC-037; ADR-001–ADR-012. DEC-038–DEC-051 by topic; ADR-003 records the approved PostgreSQL engine boundary only; formal ADR rationale/alternatives/trade-offs are now drafted/PENDING REVIEW with approval-evidence limits; joint evaluation and migration/operational design remain pending or entry-gated. |
| Target milestone | Gate 1 target architecture, context/container and major ADRs; detailed payment ADR by end of Iteration 1; component/technology refinements rolling before dependent work. PWA boundaries, environment/database evaluation, engineering proposal and media feasibility are supporting Gate 1 slices; no need to finish every new document before the gate. |
| Definition of Done | Options evaluated against constraints, reuse/migration implications documented, reviewed target slice and major ADRs have recorded status; no unresolved choice presented as final. PWA/service-worker/cache/developer/media options retain browser/budget/privacy and migration constraints; no proposal is treated as selected. |
| Review checkpoint | System Design/elective-lead architecture review with PM/product participation; founder approval required for expenditure. Review before implementation, not only before presentation. |

- [ ] SD-04-001 — Agree evaluation criteria: business fit, code reuse, maintainability, team experience, timeline, cost, deployment, scale, reliability, testing and integration.
- [x] SD-04-002 — Evaluate refinement of the existing implementation and modular-monolith options against those criteria.
- [x] SD-04-003 — Evaluate microservices, selective asynchronous processing, event-driven and justified hybrid options without assuming their adoption.
- [x] SD-04-004 — Record trade-offs, migration/testing burden and evidence gaps; favour proportionality over enterprise complexity.
- [ ] SD-04-005 — Evaluate frontend options with the Frontend lead, including mobile/data/accessibility and existing component reuse.
- [ ] SD-04-006 — Evaluate backend framework options with Integration/elective leads, including retaining the custom HTTP router.
- [x] SD-04-007 — Evaluate runtime requirements and compatibility with current TypeScript execution and team operations.
- [ ] SD-04-008 — Document and evaluate the approved PostgreSQL target-engine choice jointly with Data Engineering, including context/considered alternatives, rationale, SQLite constraints, trade-offs, migration and operational consequences under ADR-003/DEC-044. SQLite remains AS-IS; Docker-local, access strategy and managed deployment remain unapproved.
- [ ] SD-04-009 — Evaluate file-storage options, ownership, durability and export dependencies with Cloud/Data leads.
- [ ] SD-04-010 — Evaluate messaging delivery options, essential notifications and failure/retry responsibility with Integration.
- [x] SD-04-011 — Evaluate payment integration options under the pending model/provider decisions; split Gate 1 boundary assumptions from end-of-Iteration-1 detail.
- [x] SD-04-012 — Evaluate AI options, no-AI operation, human approval, data sharing and cost constraints.
- [x] SD-04-013 — Evaluate background-processing needs and synchronous alternatives; justify any queue/worker/event pattern.
- [ ] SD-04-014 — Evaluate hosting/environment options and permitted cost/region constraints with Cloud. Include local development reproducibility and non-mutating Makefile/script/CI parity as evaluation inputs.
- [ ] SD-04-015 — Evaluate CI/CD and monitoring options with Cloud/QA, including operational ownership.
- [ ] SD-04-016 — Define candidate domain boundaries, module responsibilities and reuse/disposition consequences.
- [ ] SD-04-017 — Define application layers, dependency rules and permitted synchronous communication.
- [ ] SD-04-018 — Define any justified asynchronous/external integration boundaries and their reliability obligations.
- [ ] SD-04-019 — Prepare target system context and container diagrams as Gate 1 deliverables, clearly distinct from AS-IS diagrams.
- [ ] SD-04-020 — Prepare component diagrams and selected C4 Level 4/UML class views only where they improve implementation clarity.
- [ ] SD-04-021 — Prepare the target architecture narrative and staged migration considerations, keeping unapproved alternatives visible.
- [ ] SD-04-022 — Document independently reviewed technology choices and elective-lead rationale without imposing a single lead's preference.
- [x] SD-04-023 — Prepare major ADR drafts with context/options/trade-offs/consequences/migration and explicit approval status.
- [ ] SD-04-024 — Submit the Gate 1 architecture package and later component changes for review before affected implementation.
- [x] SD-04-025 — Plan installability criteria, install entry points and platform-specific installation fallbacks in D-32; installation is a proposed pilot capability, not an existing one.
- [x] SD-04-026 — Plan manifest responsibilities and validation requirements, including identity, scope/start URL, display metadata and compatibility; create no manifest here.
- [x] SD-04-027 — Plan application icon variants, accessibility/branding review and delivery-size constraints; avoid assuming current favicon meets installation requirements.
- [x] SD-04-028 — Evaluate application shortcuts for useful permitted actions and browser support; record omission if they add no pilot value.
- [x] SD-04-029 — Plan standalone display mode, navigation/session continuity and fallback to normal browser use across the supported device matrix.
- [x] SD-04-030 — Evaluate PWA/service worker architecture and fetch boundaries in DG-45 with ADR-013; isolate application shell concerns from authoritative transactions and private data.
- [x] SD-04-031 — Plan service worker registration scope, secure-context prerequisites, failure handling and supported-browser fallback; verify assumptions later.
- [x] SD-04-032 — Plan application shell caching strategy and offline startup prerequisites, including first-visit versus previously loaded behaviour and version compatibility.
- [x] SD-04-033 — Plan static asset caching, cache eligibility and bounded delivery policies, distinguishing immutable public resources from authenticated responses.
- [x] SD-04-034 — Plan an accessible offline fallback screen with recovery actions and honest limits for unavailable/online-required functions.
- [x] SD-04-035 — Plan connectivity indicators using request outcomes as well as browser signals; distinguish apparent connectivity, server availability and stale content.
- [x] SD-04-036 — Plan recoverable job, portfolio and booking drafts, including save-state indication, reopen behaviour and data-loss warnings; drafts do not advance server state.
- [x] SD-04-037 — Evaluate failed-request recovery architecture with bounded retries, user-visible failure and duplicate prevention; coordinate authoritative reconciliation with Phases 5–7.
- [x] SD-04-038 — Evaluate failed-upload recovery architecture, local preparation and resumability against quotas, private media restrictions and server integrity/cost constraints.
- [x] SD-04-039 — Evaluate background synchronisation where supported, permitted operation classes and foreground/manual fallback; do not assume device-wide availability or permission.
- [x] SD-04-040 — Plan application update detection and clear availability/staleness messaging without silently interrupting active work.
- [x] SD-04-041 — Plan service worker lifecycle/version coordination across installation, waiting, activation, multiple tabs and retirement, with failure/compatibility handling.
- [x] SD-04-042 — Plan user-controlled application update activation and draft preservation/recovery, including any reviewed urgent-update exception and accessible guidance.
- [x] SD-04-043 — Plan cache invalidation/versioning and stale asset/API handling, coordinating deployment rollback and mixed-client compatibility.
- [x] SD-04-044 — Plan browser storage quota/eviction handling and bounded cache/draft policies, including user visibility, recovery and data-loss limitations.
- [x] SD-04-045 — Evaluate browser/OS compatibility and graceful degradation for installation, storage, updates and offline use; publish verification questions rather than universal support claims.
- [x] SD-04-046 — Evaluate optional browser/push notifications, permissions, privacy, cost and fallback in ADR-013/ADR-007; keep DEC-042 separate from WhatsApp and essential notification delivery.
- [x] SD-04-047 — Evaluate local storage technologies and account-scoped consistency/protection under ADR-014; sensitive offline persistence needs explicit justification/privacy review and no technology is preselected.
- [ ] SD-04-048 — Evaluate host-based versus Docker/Compose development architecture, Windows/WSL/Linux support and clean setup constraints with Cloud/Integration/Data/QA in ADR-015 and D-33.
- [ ] SD-04-049 — Evaluate development tooling and engineering standards with elective leads, preserving npm/scripts/CI until reviewed; contribute ADR-016/ADR-017 without selecting an ORM or replacement toolchain.
- [x] SD-04-050 — Evaluate media processing/delivery architecture, private originals/public derivatives, image/video/audio feasibility and bandwidth costs in ADR-018/D-36; coordinate ADR-004 and existing domains.

### Phase 5 — Database and Data Architecture

**Current status: BLOCKED.**

**Continuation boundary:** BLOCKED: no Data Engineering engagement recorded. Existing schema was read for independent inventory/QA, not authority to begin D-14–D-17 design.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan evidence-based pilot data design and migration/recovery documentation jointly with Data Engineering; candidate entities are not approved schema. |
| Entry criteria | Separate authorisation; selected requirement/data-processing slice available; Data Engineering engaged. |
| Dependencies | Phases 2–4 by slice; early Phase 6 agreement/payment-event requirements and Phase 8 privacy/lifecycle inputs. Iterate concurrently instead of waiting for final payment/provider selection. |
| Expected deliverables / paths | D-14 `database/14-database-design.md`; D-15 `database/15-data-dictionary.md`; D-16 `database/16-data-migration-strategy.md`; D-17 `database/17-analytics-and-event-design.md`. D-32 offline consistency and D-36 media data inputs coordinate with existing D-14–D-17. |
| Required diagrams | DG-29 conceptual ERD; DG-30 logical ERD; DG-31 physical ERD conditional; DG-32 migration flow. Existing enforced versus logical relationships remain distinguishable. DG-48/50/51 complement ERD/migration views; candidate pending-operation/media entities require evaluation. |
| Relevant business requirements | BR-01–BR-11, BR-13–BR-14; BR-12 delivery data only if approved channel scope requires it. |
| Related audit findings | AUD-003–AUD-010, AUD-015–AUD-018, AUD-020; preserve AUD-019 ownership and reuse strengths. |
| Workstreams involved | Data Engineering leads data proposals; System Design coordinates cross-domain contracts; Integration, QA, Cloud and Frontend contribute. |
| Outstanding decisions | DEC-001–DEC-003, DEC-007–DEC-009, DEC-013–DEC-024, DEC-027–DEC-028, DEC-030–DEC-032; ADR-003/004/005/008/012. DEC-039/041/043–045/050/051; DEC-024 local retention extension; ADR-003/014/015/018. |
| Target milestone | Gate 1 pilot model/data dictionary coverage and migration plan; end-of-Iteration-1 financial refinements; rolling contract/schema agreement before implementation. Evaluate database choice/model implications for Gate 1; coordinate needed synchronisation/financial consistency detail by end of Iteration 1. |
| Definition of Done | Reviewed models/dictionary/migration plan express integrity, concurrency/history/lifecycle and rollback outcomes; proposed entities remain candidates until reviewed. No migrations executed as design work. SQL/migration feasibility for the approved PostgreSQL target, local/server versioning/conflicts/duplicate protection and media/lifecycle needs are reviewed without assuming an ORM, hosting choice or completed migration. |
| Review checkpoint | Data Engineering and System Design review; Integration/QA validate transactional assumptions; Cloud/privacy owner review retention/recovery boundaries. |

- [ ] SD-05-001 — Review the audited schema/FK/logical-reference inventory and identify pilot entities versus deferred dependencies.
- [ ] SD-05-002 — Prepare a conceptual model from agreed domain and personal-data purposes.
- [ ] SD-05-003 — Prepare a logical model with entity relationships, cardinalities and ownership.
- [ ] SD-05-004 — Prepare a physical model only after engine/transaction requirements are reviewed; justify physical diagram detail.
- [ ] SD-05-005 — Specify primary/foreign keys, data types, nullability and uniqueness/check constraints.
- [ ] SD-05-006 — Assess normalisation versus document/JSON use and preserve domain invariants explicitly.
- [ ] SD-05-007 — Define an index/query strategy for representative pilot access patterns and explain measurement needs.
- [ ] SD-05-008 — Define transaction boundaries for booking creation, job hiring, delivery, decisions and related records.
- [ ] SD-05-009 — Define concurrency, duplicate-request and retry requirements with Integration/QA.
- [ ] SD-05-010 — Define immutable agreement snapshots and historical financial-record preservation requirements with Phase 6.
- [ ] SD-05-011 — Evaluate candidate payment transaction, ledger and payment-event entities; document why each is or is not needed.
- [ ] SD-05-012 — Evaluate candidate booking events, refunds, disputes and dispute-evidence entities without assuming tables.
- [ ] SD-05-013 — Evaluate candidate notification outbox/attempt and administrative audit-log entities with delivery/permission requirements.
- [ ] SD-05-014 — Evaluate candidate analytics events and metric derivations, explicitly separating demo data.
- [ ] SD-05-015 — Define data lifecycle, retention, deletion/anonymisation and consent relationships with Phase 8.
- [ ] SD-05-016 — Prepare the data dictionary with meanings, formats, ownership, classification and constraints.
- [ ] SD-05-017 — Identify migration inputs, data quality checks and compatibility needs for existing users/bookings/assets.
- [ ] SD-05-018 — Plan migration ordering and document/file coordination without generating or executing migrations.
- [ ] SD-05-019 — Plan migration validation, rollback/recovery and reconciliation checkpoints with QA/Cloud.
- [ ] SD-05-020 — Document staged migration flow and dependencies on architecture decisions.
- [ ] SD-05-021 — Prepare the Gate 1 pilot data model and migration-plan slice, including provisional financial/privacy assumptions.
- [ ] SD-05-022 — Review later financial/entity refinements by end of Iteration 1 and before dependent schema implementation.
- [ ] SD-05-023 — Assess the rationale and consequences of approved PostgreSQL selection for ADR-003: considered alternatives, SQL/schema/types and SQLite-specific compatibility, transaction/concurrency behaviour, connections/pooling, migration/validation/rollback, backup/restore, costs, CI parity and team learning; document implications without migrating the current SQLite implementation.
- [ ] SD-05-024 — Plan offline/server data consistency, stable synchronisation/operation identifiers and authoritative acknowledgement semantics; evaluate candidate pending-operation data only where justified.
- [ ] SD-05-025 — Plan version/conflict handling, stale updates and duplicate-operation prevention across reconnects, account switches and application-version changes with Phases 6–7.
- [ ] SD-05-026 — Plan media metadata, integrity/fingerprint, ownership, derivative/upload-session and lifecycle relationships as candidate data requirements, without designing tables in this roadmap.
- [ ] SD-05-027 — Extend retention/deletion modelling to local drafts/caches, upload remnants and derivative/backup propagation under privacy-approved policies; do not assume device storage is durable.

### Phase 6 — Booking and Financial Architecture

**Current status: BLOCKED.**

**Continuation boundary:** BLOCKED: data/integration lead availability and scoped detailed design input are not recorded; D-18–D-20 remain uncreated.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan detailed agreement, booking, payment and exception designs, separating sandbox behaviour from any approved direct-payment recording model. |
| Entry criteria | Separate authorisation; booking/product-policy questions logged, initial scope known and data/integration leads available. |
| Dependencies | Phase 2 rules, Phase 3 workflows, Phase 4 boundaries; bidirectional early coordination with Phases 5/7/8. No final provider choice required to identify data/idempotency needs. |
| Expected deliverables / paths | D-18 `workflows/18-booking-lifecycle-design.md`; D-19 `workflows/19-payment-system-design.md`; D-20 `workflows/20-dispute-and-refund-design.md`; ADR-005 and associated data/API requirements. Detailed designs are not produced here. D-32 supplies offline boundary inputs to D-18–D-20, not a separate financial authority. |
| Required diagrams | DG-33 booking states; DG-34 payment states; DG-35 booking/payment interaction; DG-36 payment sequence; DG-37 refund sequence; DG-38 dispute activity. DG-48/49 inform reconnect handling alongside DG-33–DG-38. |
| Relevant business requirements | BR-05/06/07/08/10/11/14; BR-01/09 gates and BR-12 channels affect actor/notification assumptions without approving priority elevations. |
| Related audit findings | AUD-002–AUD-005, AUD-007–AUD-011, AUD-015–AUD-017; AUD-008 campaigns remain deferred unless scope changes. |
| Workstreams involved | System Design, Data Engineering, Integration, Frontend and QA; Cloud for event/recovery operations; product owner/founders approve money/policy, not AI. |
| Outstanding decisions | DEC-001–DEC-002, DEC-013–DEC-019, DEC-024, DEC-028, DEC-031, DEC-036; ADR-005. DEC-038/039/041; ADR-014; DEC-051 representation input. |
| Target milestone | Gate 1 provisional boundaries, agreement/event/idempotency inputs for pilot model and Iteration 1 contracts; detailed package and payment ADR by end of Iteration 1 (date PM to confirm). Online-only finance, duplicate/reconnect and booking/payment confirmation consistency form end-of-Iteration-1 design inputs. |
| Definition of Done | Reviewed lifecycle matrices, monetary examples under approved rules, exceptions, event/idempotency/reconciliation and export requirements align across D-14/D-18–D-23. No simulated output described as genuine payment. Online-only booking/financial actions, offline-draft limits, stale agreements, lost acknowledgements and authoritative reconciliation are explicit. |
| Review checkpoint | Joint product/Data/Integration/QA financial walkthrough; System Design verifies lifecycle/data/API consistency; final approval authority remains DEC-035. |

- [ ] SD-06-001 — Confirm the booking/payment design scope, unsettled policy choices and BR-08/BR-14 obligations with stakeholders.
- [ ] SD-06-002 — Define booking states and terminal/nonterminal meanings as a proposed model for review.
- [ ] SD-06-003 — Define booking transitions, actors, permissions and preconditions, including invalid/duplicate actions.
- [ ] SD-06-004 — Define agreement snapshots, version/acceptance evidence, fee, deliverables, rights, dates and allowed pre-acceptance changes.
- [ ] SD-06-005 — Define deadline, acceptance-window and approval-window requirements without inventing durations.
- [ ] SD-06-006 — Define acceptance, decline, confirmation and essential notification interactions.
- [ ] SD-06-007 — Define delivery, revision and non-approval escalation behaviour, including file/version ownership.
- [ ] SD-06-008 — Define cancellation and expiration outcomes and their effects on any job/application.
- [ ] SD-06-009 — Define no-show recording, dispute initiation, administrative resolution and audit requirements.
- [ ] SD-06-010 — Create/review the booking state machine against normal and alternative use cases.
- [ ] SD-06-011 — Evaluate sandbox payment flow and direct-payment recording as explicit pending alternatives, with product approval required.
- [ ] SD-06-012 — Define payment initiation, attempts, held status and allowed failure outcomes.
- [ ] SD-06-013 — Define approval-linked payment release, timing/preconditions and authorised actors.
- [ ] SD-06-014 — Define proposed commission calculations/rounding from the eventual approved rule; do not treat current two-sided fees as approved. Evaluate ZAR integer-cent representation, display and rounding under DEC-051 with stable historical amounts.
- [ ] SD-06-015 — Define refund initiation, eligibility, approval, partial/full treatment and failures according to approved policy.
- [ ] SD-06-016 — Define payment/reconciliation failure and retry/escalation responsibilities.
- [ ] SD-06-017 — Specify idempotency, duplicate-event processing and ordering requirements jointly with Phases 5 and 7.
- [ ] SD-06-018 — Specify payment-event traceability, provider references and reconciliation evidence requirements without prescribing tables.
- [ ] SD-06-019 — Define historical earnings eligibility and export meanings, including approved direct-payment evidence if included.
- [ ] SD-06-020 — Define separation of simulated, sandbox and eligible genuine records across data, UI and exports.
- [ ] SD-06-021 — Create payment state, booking/payment interaction and payment sequence designs.
- [ ] SD-06-022 — Create refund sequence and dispute activity designs with operational ownership and evidence handling.
- [ ] SD-06-023 — Prepare ADR-005 payment-model/provider options and obtain the required review/approval; select nothing in this roadmap.
- [ ] SD-06-024 — Review agreement/financial data requirements early with Data Engineering and contract/security requirements with Integration/QA.
- [ ] SD-06-025 — Review end-of-Iteration-1 booking/payment/refund/dispute package and explicitly record unresolved blocking choices.
- [ ] SD-06-108 — Plan online-only confirmation, acceptance and financial initiation/confirmation/release/refund boundaries; local booking drafting cannot reserve, accept or confirm a transaction.
- [ ] SD-06-109 — Plan duplicate submission/lost-acknowledgement recovery and reconnect reconciliation with authoritative booking/payment state; never infer financial success from local retry queues.
- [ ] SD-06-110 — Plan stale booking state, agreement/version conflict and financial-confirmation consistency outcomes before allowing refreshed user approval; align Phase 5/7 contracts and QA scenarios.

### Phase 7 — API and Integration Design

**Current status: BLOCKED.**

**Continuation boundary:** BLOCKED: agreed Iteration 1 scope/consumer/actor/data slice is absent; no D-21–D-23 or OpenAPI placeholder is created.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan versioned, reviewable contracts before dependent implementation; begin with the 109-pattern static baseline rather than duplicating it. |
| Entry criteria | Separate authorisation; agreed Iteration 1 scope and enough workflow/actor/data decisions for a contract slice. |
| Dependencies | Phases 2–6 and 8 by endpoint/integration slice. Gate 1 contract work runs in parallel with architecture/data/privacy; unresolved financial details remain provisional and tracked. |
| Expected deliverables / paths | D-21 `api/21-api-specification.md`; D-22 `integrations/22-integration-specification.md`; D-23 `api/23-error-catalogue.md`; S-13 `api/openapi.yaml` planned only. D-32 offline/version and D-36 upload recovery inputs align with D-21–D-23 and S-13. |
| Required diagrams | Reuse reviewed sequence/interaction views DG-17–DG-24, DG-35–DG-37 and component boundaries DG-27; no independent duplicate contract diagrams required. DG-48–DG-50/56 supply recovery/version/partial-upload interactions. |
| Relevant business requirements | All BR-01–BR-14 endpoints/integrations selected for the pilot; BR-12 WhatsApp optional and NOT IMPLEMENTED baseline remains distinct from essential delivery. |
| Related audit findings | AUD-001–AUD-005, AUD-007, AUD-009–AUD-012, AUD-015–AUD-017, AUD-020–AUD-021. |
| Workstreams involved | Integration leads provider/API proposals; System Design coordinates contracts; Frontend/Data/QA/Cloud review consumer, persistence, test and operations constraints. |
| Outstanding decisions | DEC-001–DEC-003, DEC-010, DEC-013–DEC-024, DEC-027–DEC-030, DEC-032–DEC-033, DEC-036–DEC-037; ADR-005/006/007/010. DEC-038–DEC-042/049/050/051; ADR-013/014/018. |
| Target milestone | Iteration 1 contracts required at Gate 1; detailed financial refinements by end of Iteration 1; all later contracts before their dependent feature implementation. Gate 1 mandatory Iteration 1 contracts stay first; roll offline/media/version contracts into their affected iterations. |
| Definition of Done | Selected contracts have schemas/errors/permissions/failures/idempotency plus reviewed consumer/provider responsibilities; unresolved assumptions and effective revisions are visible; OpenAPI and prose agree when produced. Retry/idempotency, connectivity errors, resumable-upload feasibility and mixed cached-client/API compatibility are specified before dependent implementation. |
| Review checkpoint | Frontend/Integration/Data/QA contract review with Cloud for callbacks/limits; architecture review before feature implementation, not after endpoints have shipped. |

- [ ] SD-07-001 — Review the existing API inventory and frontend consumption against the selected pilot journeys.
- [ ] SD-07-002 — Assess retained/modified/deferred endpoints and backward-compatibility implications.
- [ ] SD-07-003 — Agree API naming, transport and versioning conventions and source-of-truth location.
- [ ] SD-07-004 — Define request schemas and field-level validation constraints.
- [ ] SD-07-005 — Define response schemas, identifiers, date/time/money representation and simulation markers.
- [ ] SD-07-006 — Define authentication, session and account-recovery contract requirements.
- [ ] SD-07-007 — Define authorisation by role, ownership, business membership, grants and lifecycle state.
- [ ] SD-07-008 — Define error response conventions, error catalogue and HTTP status mappings.
- [ ] SD-07-009 — Define pagination, filtering and sorting contracts for relevant lists.
- [ ] SD-07-010 — Define create/action idempotency and concurrency/conditional-write requirements. Cover replay after reconnect, operation identity/expiry and stale-client preconditions; never assume every retry is safe.
- [ ] SD-07-011 — Define webhook/event contracts, verification, ordering and duplicate-handling expectations if required by selected integrations.
- [ ] SD-07-012 — Define file-upload/download/publication/export contracts, supported media and interruption/error behaviour.
- [ ] SD-07-013 — Define external identity and contact/notification contracts conditionally on approved model/budget.
- [ ] SD-07-014 — Define payment-provider/sandbox/direct-recording contracts jointly with Phase 6 and ADR-005.
- [ ] SD-07-015 — Define AI request/approval/fallback and permitted-data contracts where Studio/matching are included.
- [ ] SD-07-016 — Define integration failure, timeout, retry, escalation and delivery-status semantics.
- [ ] SD-07-017 — Plan OpenAPI schemas and contract-validation/testing requirements without generating a specification in this assignment.
- [ ] SD-07-018 — Prepare and review Gate 1 Iteration 1 contracts with consumers before their implementation starts.
- [ ] SD-07-019 — Plan rolling remaining contracts by dependent iteration; review financial contract refinements by end of Iteration 1.
- [ ] SD-07-020 — Extend request recovery contracts with retry eligibility/backoff, connectivity/timeouts, expiry, unknown outcomes, status queries and actionable errors; non-idempotent business actions need explicit safe rules.
- [ ] SD-07-021 — Plan API/app/cache version compatibility, offline client upgrade/deprecation and synchronisation conflict responses across mixed releases, without silently replaying stale agreements.
- [ ] SD-07-022 — Evaluate resumable media upload/session contracts, progress/checkpoint/retry/cancellation/integrity and duplicate handling with ADR-018, including a simpler fallback where affordability/support limits apply.

### Phase 8 — Security, Privacy and Infrastructure Design

**Current status: IN PROGRESS.**

**Continuation boundary:** Independent BR-14 control requirements/personal-data inventory and operational planning inputs only. Missing privacy/operational contacts and selected architecture block D-26/D-27 and approved trust/owner review.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan proportionate personal-data/security/operational controls and recoverability; Gate 1 privacy inventory proceeds independently of final provider choices. |
| Entry criteria | Separate authorisation; audit control/data inventories and stakeholder privacy/operational contacts available. |
| Dependencies | Phase 2 constraints plus evolving Phases 4–7 boundaries; Data/Integration/Cloud input concurrently. BR-14 remains mandatory regardless of BR-09 priority. |
| Expected deliverables / paths | D-24 [security/24-security-architecture.md](security/24-security-architecture.md); D-25 [security/25-personal-data-inventory.md](security/25-personal-data-inventory.md); D-26 `infrastructure/26-infrastructure-and-deployment.md`; D-27 `infrastructure/27-backup-and-recovery.md`. D-33 development operations, D-32 storage/worker privacy, D-35 release operations and D-36 media feasibility supplement existing security/infra outputs. |
| Required diagrams | DG-39 deployment; DG-40 infrastructure topology; DG-41 trust boundary; DG-42 data lifecycle; DG-43 backup/recovery flow. DG-45/46/51/52/54–DG-56 complement existing deployment/recovery views. |
| Relevant business requirements | BR-01/05/06/08/09/10/11/12/13/14 and all NFRs; BR-09/10 retain SHOULD and pending elevations; BR-08/14 obligations independent. |
| Related audit findings | AUD-002, AUD-005–AUD-007, AUD-009–AUD-010, AUD-012–AUD-013, AUD-015, AUD-017–AUD-018, AUD-020–AUD-021. |
| Workstreams involved | Cloud owns operational proposals; Data Engineering owns data-handling inputs; Integration/Frontend/QA contribute; System Design coordinates; founders/product/privacy authority approves policies/spend. |
| Outstanding decisions | DEC-003–DEC-005, DEC-010–DEC-013, DEC-020, DEC-024–DEC-025, DEC-027, DEC-029–DEC-033, DEC-035–DEC-037; ADR-004/006/007/009/010/011/012. DEC-038–DEC-045/047/049/050; ADR-013/014/015/017/018. |
| Target milestone | Gate 1 personal-data inventory and material security/hosting/recovery constraints/ADRs; rolling detailed controls before dependent implementation; Gate 2 operational evidence. New environment/worker/media boundaries are supporting Gate 1 priorities; release/operational verification remains Gate 2 evidence. |
| Definition of Done | Reviewed security/privacy/deployment/recovery requirements identify control and data owners, conditional decisions, verification steps and costs. Document completion does not establish compliance or restoration success. Environment reproduction, source-safe CI, privacy-reviewed local storage, media feasibility, redacted observability and cached-client-aware release/rollback ownership are covered. |
| Review checkpoint | Cloud/Data/Integration/QA technical reviews plus operator/privacy/product and founder cost review; unresolved personal-data gates remain visible. |

- [x] SD-08-001 — Define authentication/session/recovery architecture requirements and account/credential lifecycle controls.
- [x] SD-08-002 — Define role-based and relationship-based permissions, business membership rules and the permission matrix.
- [x] SD-08-003 — Define privileged administration and configured reviewer provisioning, revocation and audit/access controls.
- [x] SD-08-004 — Define identity verification trust boundaries and external/manual alternatives under pending product decisions.
- [x] SD-08-005 — Define secret storage, configuration separation, rotation and access responsibility requirements.
- [x] SD-08-006 — Define encryption-in-transit/at-rest and key-responsibility requirements appropriate to approved data handling.
- [x] SD-08-007 — Define security audit logging, personal-data minimisation in logs and access/retention controls.
- [ ] SD-08-008 — Create/review a trust-boundary model for the selected pilot architecture.
- [x] SD-08-009 — Prepare Gate 1 personal-data inventory from the static baseline, with purposes, storage, access, recipients, ownership and verification status.
- [x] SD-08-010 — Define retention/deletion/anonymisation requirements, including abandoned identity evidence and backup copies.
- [x] SD-08-011 — Define consent, correction, user access and portable export requirements aligned with actual record semantics.
- [ ] SD-08-012 — Define identity-document handling and approved privacy-review responsibility; no legal certification or provider assumption.
- [x] SD-08-013 — Document third-party and cross-border processing questions/agreements, including optional AI and hosting.
- [ ] SD-08-014 — Create/review data lifecycle views with Data Engineering and the privacy/operator owner.
- [ ] SD-08-015 — Evaluate development, staging and production separation and operational responsibilities.
- [ ] SD-08-016 — Evaluate hosting/container/persistent-storage topology, budget, geography and capacity with Cloud; choose no provider here.
- [ ] SD-08-017 — Define deployment/configuration/secret boundaries and the required deployment diagram.
- [x] SD-08-018 — Plan CI/CD checks, review gates, release/migration coordination and rollback requirements.
- [x] SD-08-019 — Define monitoring, logging, alerting, support-hours and incident escalation expectations. Include structured/redacted logs and correlation; health/readiness; availability/app/DB/worker/job/notification/storage/payment/sync monitoring; incident ownership/recovery and budget.
- [ ] SD-08-020 — Define backup scope for approved target PostgreSQL and associated metadata/files, including current SQLite migration/rollback data, frequency and consistency requirements using unapproved recovery targets only as questions.
- [ ] SD-08-021 — Define backup access/encryption/retention, ownership and restore responsibilities.
- [ ] SD-08-022 — Plan restore verification, failure scenarios, disaster recovery and recovery objectives for approval.
- [x] SD-08-023 — Prepare infrastructure cost assessment inputs, free-tier constraints and founder spending checkpoints; verify pricing only during an authorised evaluation.
- [ ] SD-08-024 — Create infrastructure topology, backup/recovery flow and operational handoff documentation.
- [ ] SD-08-025 — Review the Gate 1 privacy/security/hosting constraints slice and later operational design before implementation and Gate 2 verification.
- [x] SD-08-026 — Plan reproducible development environment operations in D-33: Node/package versions/lockfile, Windows/WSL/Linux, host/container mix, Compose ordering/health, local DB persistence, ports/env templates, fixtures, shutdown and troubleshooting.
- [x] SD-08-027 — Plan service worker deployment scope, secure delivery, update/cache invalidation and rollback coordination across environments with ADR-013/ADR-014; private API responses are not generic static assets.
- [x] SD-08-028 — Plan offline privacy controls for user-scoped storage, shared devices, logout/account switching, expiration, browser eviction and sensitive-data exclusions; require explicit privacy review for exceptions.
- [x] SD-08-029 — Plan CI/CD extension and quality-gate design preserving the existing GitHub Actions checks; align non-mutating local verification with isolated/reproducible CI and separately controlled staging/deploy smoke evidence.
- [x] SD-08-030 — Plan media infrastructure feasibility for originals/derivatives, image delivery, storage/bandwidth/quotas, upload recovery, retention and coordinated backups; price/video/audio hosting remain unverified and unapproved.
- [x] SD-08-031 — Plan release/rollback operations across database migrations, API versions, PWA workers/caches and old clients, including staging acceptance, health/readiness, post-deploy checks and emergency ownership.

### Phase 9 — Implementation Planning and Quality Assurance

**Current status: IN PROGRESS.**

**Continuation boundary:** Only the explicit early-QA/milestone-preparation allowance is used for D-28/D-29/D-31 and engineering/release proposals. Reviewed slices/QA-Cloud constraints/PM capacity for D-30 remain missing.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan implementation sequencing, ownership and validation evidence only; application changes and test execution belong to separately authorised technical workstreams. |
| Entry criteria | Separate authorisation; reviewed design slices, acceptance requirements and QA/Cloud environment constraints available. |
| Dependencies | Phases 2–8 by slice, with early QA requirements and milestone preparation. Gate 2 depends on actual implementation/verification evidence, not the phase checkbox count. |
| Expected deliverables / paths | D-28 [quality-assurance/28-testing-strategy.md](quality-assurance/28-testing-strategy.md); D-29 [quality-assurance/29-requirements-traceability-matrix.md](quality-assurance/29-requirements-traceability-matrix.md); D-30 `planning/30-implementation-roadmap.md`; D-31 [planning/31-risk-register.md](planning/31-risk-register.md). D-33 onboarding; D-34 engineering/contribution/Makefile/scripts/Git; D-35 release/versioning; ADR-016/017; all candidate repository-file work is future and separately authorised. |
| Required diagrams | Reuse design diagrams as test oracles; no new application architecture diagram required. DG-43 informs recovery verification. DG-53/54/55 support methodology/verification/release; DG-45–DG-52/56 feed device/offline/media test design. |
| Relevant business requirements | All BR-01–BR-14; test genuine versus simulated records, optional channels and unconfirmed priorities explicitly. |
| Related audit findings | All AUD-001–AUD-021 require closure/defer/verification evidence appropriate to scope; AUD-015 is the central evidence gap. |
| Workstreams involved | QA leads strategy/evidence expectations; Integration/Frontend/Data/Cloud own separately authorised engineering/testing in their areas; System Design coordinates traceability, PM resolves ownership. |
| Outstanding decisions | DEC-001–DEC-037 as relevant to acceptance; especially DEC-025, DEC-030–DEC-035. DEC-038–DEC-051; TDD and automation are proposals, not adopted practice. |
| Target milestone | Gate 1 design/contract validation expectations; end-of-Iteration-1 financial test requirements; rolling pre-implementation acceptance reviews; Gate 2 actual evidence. Supporting standards for Gate 1; detailed automation/testing by end of Iteration 1 as needed; physical devices, deployment/recovery and approved PWA evidence by Gate 2. |
| Definition of Done | Reviewed strategy, traceability, implementation plan and risk plan identify owners, dependencies, acceptance thresholds approved by stakeholders and evidence locations; no documentation-only pilot-ready claim. Proposed TDD/characterisation, command safety, local/CI parity, reproducible fixtures, physical PWA/device and media/operations acceptance plans have reviewed owners; no checks implied executed. |
| Review checkpoint | QA/PM and elective-lead review before implementation slices; Gate 2 readiness decision uses independently verified execution evidence. |

- [x] SD-09-001 — Define a testing strategy distinguishing unit, domain/database integration, HTTP and end-to-end expectations. Distinguish API contract, acceptance, regression, exploratory and manual device methods as well as automated layers.
- [x] SD-09-002 — Define unit-test expectations for pure rules and boundary validation without mirroring implementation details.
- [x] SD-09-003 — Define integration-test isolation, fixtures, provider fakes/sandboxes and failure expectations. Require reproducible isolated test data and CI database/environment parity.
- [x] SD-09-004 — Define end-to-end journeys and operational acceptance evidence for both regular creator and business users.
- [x] SD-09-005 — Define API contract and schema compatibility testing expectations.
- [x] SD-09-006 — Define booking/payment state-transition coverage, invalid actions and all mandatory unsuccessful outcomes. Include concurrent booking actions, stale state and duplicate submission outcomes.
- [x] SD-09-007 — Define financial arithmetic, event idempotency, replay/ordering, history and reconciliation tests.
- [x] SD-09-008 — Define role, membership, ownership, reviewer/admin and account-recovery test expectations.
- [x] SD-09-009 — Define privacy/retention/export/deletion verification and third-party-boundary evidence.
- [ ] SD-09-010 — Define representative performance, scalability/reliability and mobile-data tests against approved targets. Include agreed load/performance budgets, low-memory devices, slow network and data-use methods without inventing approved targets.
- [x] SD-09-011 — Define budget Android/390px, interrupted-network and realistic media acceptance scenarios. Separate responsive Chromium simulation from physical Android/browser/installed-mode testing; no USB/dev-machine dependency.
- [x] SD-09-012 — Define keyboard/screen-reader and WCAG 2.2 AA objective verification methods.
- [x] SD-09-013 — Define coordinated backup/restore and migration rollback test evidence with named responsible workstream roles. Include database migration validation and coordinated media integrity/recovery scenarios.
- [x] SD-09-014 — Maintain FR/BR/AUD/ADR/design/test traceability, including scope exclusions and pending choices.
- [ ] SD-09-015 — Agree Definition of Done, test outcomes reporting and defect/environment/outdated-test distinctions.
- [ ] SD-09-016 — Coordinate workstream ownership, backup/incident ownership, review responsibility and engineering dependencies with PM.
- [ ] SD-09-017 — Sequence implementation slices after contracts/design reviews; identify migration/rollback checkpoints and cross-workstream handoffs.
- [x] SD-09-018 — Plan risk monitoring, escalation and mitigation evidence; distinguish design completion from engineering remediation.
- [ ] SD-09-019 — Define pilot acceptance criteria and a verification dossier with responsible implementation workstreams.
- [ ] SD-09-020 — Review readiness evidence needs with QA/Cloud and schedule authorised verification separately; execute no tests in roadmap creation.
- [x] SD-09-111 — Plan formal TDD adoption in ADR-016 using the approved-requirement → acceptance → failing test/expected failure → minimal implementation → pass → refactor → regression → engineering verification → review workflow; no adoption approval is implied.
- [x] SD-09-112 — Plan characterisation tests before significant refactoring of under-covered behaviour; apply proposed TDD to features/changes/bugs, business rules, booking/finance/contracts/transactions/permissions/adapters/offline logic, without arbitrary coverage targets.
- [x] SD-09-113 — Plan the Makefile candidate command interface in Section 2.4/ADR-017, with portability, prerequisites, exit codes, actionable errors, repeatability and explicit separation of mutating/destructive targets from non-mutating make verify.
- [x] SD-09-114 — Plan the candidate scripts structure and verification coverage in Section 2.4, reusing existing scripts where appropriate; keep backup/restore operations separate and create/execute nothing here.
- [x] SD-09-115 — Plan D-34 engineering/contribution standards and candidate repository file evaluations in Section 2.5, including TypeScript/module/API/migration/docs/logging/test conventions and maintainer responsibility; exclude AGENTS.md additions.
- [x] SD-09-116 — Plan Git workflow evaluation: branch naming/types, Conventional Commits, PR/review/protection, merge/rebase/squash options, conflict/ownership, optional release branches and Definitions of Ready/Done; preserve current practice until approved.
- [x] SD-09-117 — Plan D-35 release management evaluation, changelog/versioning candidates, compatibility/flags, approval/tags/notes, staging/rollback/emergency procedures and PWA cached-client updates without making a release.
- [x] SD-09-118 — Plan clean onboarding verification on agreed Windows/WSL/Linux host/container workflows, including runtime/lockfile/env/ports/seed/startup/shutdown troubleshooting and local integration parity; conduct no setup here.
- [x] SD-09-119 — Plan physical mobile/PWA acceptance scenarios in Section 2.6, separately from responsive browser simulation, including standalone installed use without dependence on USB/dev-machine connection and browser-specific limits.
- [x] SD-09-120 — Plan isolated offline failure/reconnect/conflict/draft/account-switch/update/storage fixtures and acceptance expectations; distinguish unit/integration/contract/E2E/regression from exploratory/manual and product acceptance evidence.
- [x] SD-09-121 — Plan media verification for interruption/resume/progress, failed-upload recovery, duplicate prevention/file integrity, private/public consent/access and realistic format/size/quota/data use on devices.
- [x] SD-09-122 — Plan local make verify ↔ CI quality-gate parity, migration/schema/concurrency/contract checks and reproducible test data, preserving current working CI capabilities and approved quality targets.
- [x] SD-09-123 — Plan operational acceptance evidence for logs/correlation/redaction, health/readiness, delivery/worker/storage/payment/sync failures, incidents/alerts/ownership and separately executed backup/restore/deployment smoke checks.

### Phase 10 — Consolidation and Presentation

**Current status: IN PROGRESS.**

**Continuation boundary:** Independent navigation/status/consistency consolidation only. Reviewed milestone-specific artifacts and confirmed audience/approval process remain missing, so S-15–S-17 are not begun.

| Phase control | Plan / evidence boundary |
|---|---|
| Purpose | Plan understandable, consistent design communication and review checkpoints at Gate 1 and later milestones without waiting for every later design artifact. |
| Entry criteria | Separate authorisation; available reviewed milestone-specific design artifacts and audience/approval process known. |
| Dependencies | Gate 1 subset from Phases 1/2/4/5/7/8, not completion of every phase. Later presentation incorporates Phases 3/6/9 and rolling approved changes. |
| Expected deliverables / paths | S-14 [System Design index](README.md) now exists, distinct from the untouched repository README. S-15 `presentation/Rebook-System-Design-Presentation.pptx`, S-16 `presentation/speaker-notes.md` and S-17 `presentation/anticipated-questions.md` remain gated/uncreated. D-32–D-36 supply proposed handover inputs, not a reviewed presentation; no root engineering file or presentation is created. |
| Required diagrams | Use AS-IS DG-01–DG-10 and milestone-available reviewed TO-BE views, especially Gate 1 DG-25/26/29/30/41 as available. Do not present planned diagrams as approved. Present proposed/approved PWA/offline/media/dev/TDD/release views only when actually available and reviewed. |
| Relevant business requirements | BR-01–BR-14 coverage and unresolved priority decisions communicated without implementation claims. |
| Related audit findings | All AUD-001–AUD-021 summarised through traceability; critical/high findings and retained strengths must remain visible. |
| Workstreams involved | System Designer coordinates presentation; product owner/founders/PM and elective leads review their decisions/claims; no individual technical owner is invented. |
| Outstanding decisions | DEC-034–DEC-035 for cadence/review; all unresolved choices disclosed. DEC-038–DEC-051 disclosed where unresolved; handover ownership through DEC-025/034/035/049. |
| Target milestone | Gate 1 presentation checkpoint on 24 January 2027 target; end-of-Iteration-1 update; Gate 2 readiness presentation target 21 March 2027, schedule subject to PM confirmation. Supporting Gate 1 recommendations must not postpone the mandatory presentation; later demonstrations need implementation/verification authority and evidence. |
| Definition of Done | Audience-appropriate package/index/notes/questions are internally consistent, decision statuses explicit, rehearsal/feedback recorded and approved changes traced; milestone acceptance recorded separately. Onboarding/standards/automation/release/media/PWA communications distinguish proposals, approved scope and verified behaviour, and technical owners are confirmed. |
| Review checkpoint | Gate 1 review must proceed with its available mandatory artifacts; later detailed design remains pending. Gate 2 communication must rely on verified engineering evidence, not a complete slide deck. |

- [x] SD-10-001 — Consolidate available System Design documentation and assign an authoritative location for each subject.
- [x] SD-10-002 — Prepare central navigation using existing links and clearly labelled planned artifacts.
- [x] SD-10-003 — Validate cross-document terminology, scope, status, assumptions and technology-choice consistency.
- [ ] SD-10-004 — Validate FR/BR/AUD/ADR/test traceability and accepted/deferred risk records.
- [x] SD-10-005 — Validate architecture decision records, review evidence and approval status without treating drafts as final.
- [ ] SD-10-006 — Validate diagram fidelity, AS-IS/TO-BE labels, notation and consistency with the relevant version.
- [x] SD-10-007 — Review outstanding assumptions/decisions and their milestone consequences before presentation.
- [ ] SD-10-008 — Prepare the Gate 1 presentation from the mandatory available package; label later financial/detail work as pending.
- [ ] SD-10-009 — Prepare a stakeholder-friendly problem, scope and existing-system explanation grounded in the audit.
- [ ] SD-10-010 — Prepare technical target/technology/data/integration explanations only from reviewed design choices.
- [ ] SD-10-011 — Prepare booking/payment/privacy/deployment explanations appropriate to the checkpoint and approval state.
- [ ] SD-10-012 — Prepare workstream responsibilities, implementation sequencing and pilot-readiness evidence explanation.
- [ ] SD-10-013 — Prepare speaker notes with timing emphasis, evidence and clearly stated limitations.
- [ ] SD-10-014 — Prepare anticipated technical questions, decision justifications and unresolved questions.
- [ ] SD-10-015 — Conduct a Gate 1 presentation rehearsal and record issues without inventing attendance or approval.
- [ ] SD-10-016 — Record reviewer/team feedback and distinguish requests from approved design changes.
- [ ] SD-10-017 — Update authorised design documents following approved feedback with traceable revisions.
- [ ] SD-10-018 — Prepare later iteration/Gate 2 presentation updates and final consistency review of actual readiness evidence.
- [ ] SD-10-110 — Plan developer onboarding documentation handover through D-33 and the design index, confirming environment support, prerequisite/setup/troubleshooting and maintenance owners.
- [ ] SD-10-111 — Plan D-34/D-35 engineering/contribution/Git/release handover with elective-lead review and confirmed responsibilities; no repository governance file is authored in this assignment.
- [ ] SD-10-112 — Plan a presentation of proposed/approved PWA boundaries and an offline/reconnect/update demonstration with explicit device/verification limits; generate no PWA implementation or demo here.
- [ ] SD-10-113 — Plan media-management presentation and honest format/storage/cost limitations, distinguishing current image handling from candidate video/audio delivery.
- [ ] SD-10-114 — Plan tooling/automation/operations handover, command safety/CI parity documentation and technical ownership confirmation, incorporating only actually reviewed design/verification evidence.

**Planned presentation coverage (no slides generated):**

1. Project overview.
2. Business problem.
3. Existing system.
4. Audit findings.
5. Requirements.
6. Current architecture.
7. Gap analysis.
8. Target architecture.
9. Technology decisions and approval status.
10. Database design.
11. Booking lifecycle.
12. Payment architecture.
13. Security and privacy.
14. Deployment architecture.
15. Workstream responsibilities.
16. Implementation roadmap.
17. Risks and outstanding decisions.
18. Conclusion.

At Gate 1, cover the available mandatory artifacts and show later booking/payment detail as pending. Do not imply unmade technology/provider decisions or delay this checkpoint until the final deck is complete.


### Continuation evidence for newly completed tasks

All 84 prior completed tasks are preserved. The following 84 checks credit only the complete existing authoring/planning/author-validation wording; no task definition is rewritten. Each source remains an unapproved draft where decisions/review are pending. All 11 Phase 2 and 3 Phase 3 unchecked tasks remain unchanged.

| Task | Evidence | Activity completed / remaining boundary |
|---|---|---|
| SD-04-002 | [D-10](architecture/10-architecture-evaluation.md), Section 3 | Current API refinement and modular-monolith alternatives assessed; neither selected. |
| SD-04-003 | [D-10](architecture/10-architecture-evaluation.md), Section 3 | Microservices, selective async/event-driven/hybrid trade-offs assessed against pilot constraints. |
| SD-04-004 | [D-10](architecture/10-architecture-evaluation.md), Section 2–4 | Reuse, migration/testing/operational burden and missing evidence recorded. |
| SD-04-007 | [D-13](architecture/13-technology-stack.md), Section 2–3 | Node/TypeScript/script/runtime compatibility and reproducibility requirements assessed statically. |
| SD-04-011 | [S-05](architecture/adr/ADR-005-payment-integration.md), Section 1–5 | Required sandbox versus conditional direct-record alternatives and provider evaluation dependencies documented. |
| SD-04-012 | [D-10](architecture/10-architecture-evaluation.md), Section 4 | AI/template/no-AI/fallback, human approval, permitted data and cost constraints assessed; ADR-006/013 support relevant boundaries. |
| SD-04-013 | [S-08](architecture/adr/ADR-008-background-processing.md), Section 2–4 | Synchronous, durable polling/in-app jobs and independent queue/worker alternatives evaluated without selection. |
| SD-04-023 | [S-01](architecture/adr/ADR-001-application-architecture.md), Section 1–6 | All ADR-001–ADR-018 drafts now contain context/options/trade-offs/consequences/migration and actual approval boundary. |
| SD-04-025 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3 | Installability/entry/support fallback planned; capability conditional. |
| SD-04-026 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3 | Manifest identity/scope/start/display/compatibility/validation requirements planned; no manifest. |
| SD-04-027 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3 | Icon variants, branding/accessibility/recognisability and transfer-size review planned. |
| SD-04-028 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3 | Permitted useful shortcuts evaluated with supported/omission alternatives. |
| SD-04-029 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3 | Standalone navigation/session/normal-browser fallback planned. |
| SD-04-030 | [D-32](architecture/32-pwa-and-offline-design.md), Section 2/4 | Candidate DG-45 separates shell/worker/cache/drafts/online authority; ADR-013 remains unapproved. |
| SD-04-031 | [D-32](architecture/32-pwa-and-offline-design.md), Section 6 | Secure-context/origin/application-path registration scope/failure/unsupported fallback planned. |
| SD-04-032 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3/4 | Bounded version-consistent shell and previously-loaded versus first-visit offline startup planned. |
| SD-04-033 | [D-32](architecture/32-pwa-and-offline-design.md), Section 4 | Eligible static/public cache boundaries distinct from sensitive authenticated information. |
| SD-04-034 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3/4 | Accessible fallback, recoverable drafts and truthful online-only/stale/retry states planned. |
| SD-04-035 | [D-32](architecture/32-pwa-and-offline-design.md), Section 4/5 | Request outcomes plus browser hints distinguish stale/offline/unknown authoritative result. |
| SD-04-036 | [D-32](architecture/32-pwa-and-offline-design.md), Section 4/5 | Recoverable job/portfolio/booking text drafts and save/reopen/loss boundaries planned. |
| SD-04-037 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5 | Bounded safe retry policy, logical identity, visible failure and reconciliation before retry evaluated. |
| SD-04-038 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5/7 | Failed-upload/local-preparation/resume options against quotas/privacy/integrity/cost, with D-36. |
| SD-04-039 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5/7 | Support-dependent background draft sync and foreground/manual alternative evaluated. |
| SD-04-040 | [D-32](architecture/32-pwa-and-offline-design.md), Section 6 | Available/stale update messages preserve current work and avoid silent interruption. |
| SD-04-041 | [D-32](architecture/32-pwa-and-offline-design.md), Section 6 | DG-46 candidate register/install/wait/activate/retire/multi-tab/failure/version lifecycle planned. |
| SD-04-042 | [D-32](architecture/32-pwa-and-offline-design.md), Section 6 | User-confirmed activation, eligible draft recovery and reviewed urgent-update exception planned. |
| SD-04-043 | [D-32](architecture/32-pwa-and-offline-design.md), Section 4/6 | Versioned cache/public asset/API/old-tab invalidation and rollback compatibility planned. |
| SD-04-044 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5/7 | Quota/eviction/bounded policy, visible loss/recovery and shared-device limits planned. |
| SD-04-045 | [D-32](architecture/32-pwa-and-offline-design.md), Section 3/7 | Browser/OS matrix and graceful degradation questions planned; no universal support claim. |
| SD-04-046 | [D-32](architecture/32-pwa-and-offline-design.md), Section 7 | Optional push purpose/permission/privacy/cost/fallback compared in ADR-013/007; distinct WhatsApp/essential messages. |
| SD-04-047 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5/7 | Simple key-value/structured draft storage options, owner isolation and sensitive persistence review evaluated; no technology selected. |
| SD-04-050 | [D-36](architecture/36-media-management-design.md), Section 2–6 | Media architecture/workload/access/cost alternatives assessed with ADR-004/018 and existing code boundaries. |
| SD-08-001 | [D-24](security/24-security-architecture.md), Section 2 | Authentication/session/recovery/account lifecycle control requirements specified; policy values remain pending. |
| SD-08-002 | [D-24](security/24-security-architecture.md), Section 3 | Role/owner/business/grant/lifecycle permission matrix defined without new grants. |
| SD-08-003 | [D-24](security/24-security-architecture.md), Section 2–5 | Privileged provisioning/removal, purpose-scoped review and attributable audit controls specified. |
| SD-08-004 | [D-24](security/24-security-architecture.md), Section 4 | External/manual assurance alternatives and separate identity/publication purposes defined. |
| SD-08-005 | [D-24](security/24-security-architecture.md), Section 5 | Secret/configuration isolation, storage alternatives, rotation/revocation and responsibility requirements defined. |
| SD-08-006 | [D-24](security/24-security-architecture.md), Section 4 | Transport/storage/key-access protection requirements specified; actual configuration and acceptance unverified. |
| SD-08-007 | [D-24](security/24-security-architecture.md), Section 5 | Restricted/redacted attributable security logging and safe audit history requirements defined. |
| SD-08-009 | [D-25](security/25-personal-data-inventory.md), Section 2–5 | 30-category static inventory records purpose, current storage, access, recipient/steward questions and sensitivity. |
| SD-08-010 | [D-25](security/25-personal-data-inventory.md), Section 4 | Category retention/deletion/anonymisation/abandoned evidence/backup and local-copy requirements drafted; periods remain open. |
| SD-08-011 | [D-25](security/25-personal-data-inventory.md), Section 4 | Consent, correction/access/export and retained history requirements distinguish actual outcomes. |
| SD-08-013 | [D-25](security/25-personal-data-inventory.md), Section 5 | Processor/purpose/location/third-party/cross-border/AI/hosting agreement questions documented, not answered. |
| SD-08-018 | [D-34](engineering/34-engineering-standards.md), Section 4 | CI/review gates and release/migration/rollback coordination planned with D-35; no CI configured. |
| SD-08-019 | [S-11](architecture/adr/ADR-011-observability.md), Section 2–4 | Logs/correlation/redaction, health/readiness, app/data/worker/failed jobs/messages/storage/payment/sync, incident/alert/owner/budget expectations defined. |
| SD-08-023 | [D-10](architecture/10-architecture-evaluation.md), Section 1/4 | Cost inputs cover compute/PostgreSQL/media/backups/messages/monitoring/transfer/free-tier constraints and founder approval; no prices claimed. |
| SD-08-026 | [D-33](engineering/33-development-environment.md), Section 2–5 | Node/package/OS/host-container/database/env/ports/health/fixtures/shutdown/troubleshooting and clean setup operations planned. |
| SD-08-027 | [D-32](architecture/32-pwa-and-offline-design.md), Section 4–7 | Worker secure scope/update/cache/rollback and mixed-client boundaries planned with D-35; no deployment. |
| SD-08-028 | [D-32](architecture/32-pwa-and-offline-design.md), Section 5/7 | Owner-scoped local storage, logout/switch/expiry/eviction/shared-device/sensitive exclusions and privacy exceptions planned. |
| SD-08-029 | [D-34](engineering/34-engineering-standards.md), Section 4 | Existing main-targeting CI preserved; additive isolated/reproducible local-CI gate parity planned. |
| SD-08-030 | [D-36](architecture/36-media-management-design.md), Section 2–6 | Original/derivative/storage/bandwidth/quota/recovery/lifecycle/backup feasibility planned; video/audio/pricing unapproved. |
| SD-08-031 | [D-35](engineering/35-release-and-versioning-strategy.md), Section 3–5 | Schema/API/worker/cache/old-client release/rollback, staging/smoke/health/incident approval requirements planned. |
| SD-09-001 | [D-28](quality-assurance/28-testing-strategy.md), Section 2 | Unit/domain/DB/HTTP/E2E/contract/acceptance/regression/exploratory/manual methods distinguished. |
| SD-09-002 | [D-28](quality-assurance/28-testing-strategy.md), Section 2/3 | Meaningful pure-rule and boundary unit expectations defined without implementation-mirroring assertions. |
| SD-09-003 | [D-28](quality-assurance/28-testing-strategy.md), Section 2 | Disposable reproducible fixtures, provider fakes/sandbox and source/target database/CI isolation defined. |
| SD-09-004 | [D-28](quality-assurance/28-testing-strategy.md), Section 3 | Creator-business and conditional individual end-to-end normal/exception journey and evidence defined. |
| SD-09-005 | [D-28](quality-assurance/28-testing-strategy.md), Section 2 | Reviewed schema/consumer/version/permission/failure contract testing expectations defined; contracts themselves gated. |
| SD-09-006 | [D-28](quality-assurance/28-testing-strategy.md), Section 3 | Current/target transition, invalid/concurrent/stale/duplicate and mandatory unsuccessful-work test expectations defined. |
| SD-09-007 | [D-28](quality-assurance/28-testing-strategy.md), Section 3 | Financial arithmetic, rounding/currency/history, replay/order/unknown/reconciliation/refund test expectations defined. |
| SD-09-008 | [D-28](quality-assurance/28-testing-strategy.md), Section 2/3 | Owner, named-business, multi-role, reviewer/admin/revocation/recovery fixtures and outcomes defined. |
| SD-09-009 | [D-28](quality-assurance/28-testing-strategy.md), Section 3/5 | Privacy/rights/retention/export/deletion/local/third-party-boundary verification evidence defined. |
| SD-09-011 | [D-28](quality-assurance/28-testing-strategy.md), Section 4 | 390px/budget Android, actual devices independent of USB, low memory/network/media acceptance scenarios defined. |
| SD-09-012 | [D-28](quality-assurance/28-testing-strategy.md), Section 4 | Keyboard/focus/screen-reader/contrast/reduced-motion/touch/error/offline WCAG objective verification planned. |
| SD-09-013 | [D-28](quality-assurance/28-testing-strategy.md), Section 5 | Cloud/Data/QA coordinated record/file restore, migration validation/failure/rollback and evidence plan defined; no execution. |
| SD-09-014 | [D-29](quality-assurance/29-requirements-traceability-matrix.md), Section 2–6 | All 323 requirements/555ACs, 285 bidirectional FR-rule edges, 14BR/51DEC/18ADR/21AUD and actual/gated design/future-test routes maintained. |
| SD-09-018 | [D-31](planning/31-risk-register.md), Section 2–5 | Existing19 risks have monitoring trigger, proposed treatment, responsibility route, escalation and missing closure evidence. |
| SD-09-111 | [S-22](architecture/adr/ADR-016-testing-methodology-and-tdd.md), Section 2–4 | Proposed approved-requirement/AC/Red-Green-Refactor/regression/verify/review adoption workflow planned. |
| SD-09-112 | [D-28](quality-assurance/28-testing-strategy.md), Section 6 | Characterisation and suitable TDD domains planned without arbitrary coverage or replacing manual/device work. |
| SD-09-113 | [D-34](engineering/34-engineering-standards.md), Section 3 | All 23 candidate Makefile targets, portability/prerequisites/repeatability/errors/exit/effect safety planned. |
| SD-09-114 | [D-34](engineering/34-engineering-standards.md), Section 4 | Candidate verification/development/operations script structure and coverage planned; no scripts created. |
| SD-09-115 | [D-34](engineering/34-engineering-standards.md), Section 2/6 | Engineering/contribution/TypeScript/module/API/migration/docs/log/test conventions and existing/proposed repository-file evaluations planned; AGENTS excluded. |
| SD-09-116 | [D-34](engineering/34-engineering-standards.md), Section 5 | Branch/commit/PR/review/protection/ownership/conflict/merge-option/Ready-Done evaluation planned; no strategy adopted. |
| SD-09-117 | [D-35](engineering/35-release-and-versioning-strategy.md), Section 2–5 | Changelog/versioning/release/flags/compatibility/approval/staging/rollback/emergency/cached-client proposal documented. |
| SD-09-118 | [D-33](engineering/33-development-environment.md), Section 3–5 | Clean Windows/WSL/Linux onboarding verification, startup/shutdown/seed/env/ports/troubleshooting and CI parity planned. |
| SD-09-119 | [D-28](quality-assurance/28-testing-strategy.md), Section 4 | Install/launch/offline/reconnect/reopen/update/storage/logout/account-switch/browser-limit physical-device scenarios planned. |
| SD-09-120 | [D-28](quality-assurance/28-testing-strategy.md), Section 2/4 | Isolated failure/conflict/version/draft/switch/eviction/update fixtures and distinct automated/manual/acceptance methods planned. |
| SD-09-121 | [D-28](quality-assurance/28-testing-strategy.md), Section 3/4 | Media progress/cancel/interruption/resume/retry/duplicate/integrity/consent/privacy/realistic workload verification planned. |
| SD-09-122 | [D-34](engineering/34-engineering-standards.md), Section 4 | Local verify-CI parity, existing checks, isolated schema/migration/concurrency/contracts and reproducible data planned. |
| SD-09-123 | [D-28](quality-assurance/28-testing-strategy.md), Section 5/7 | Safe logs/monitoring/health/failure/incident/restore/deploy-smoke evidence and owner questions planned separately from execution. |
| SD-10-001 | [S-14](README.md), Section 1/2 | Available documents consolidated by subject and authority; missing gated artifacts explicit. |
| SD-10-002 | [S-14](README.md), Section 2 | All 60 artifact entries navigate existing files or label uncreated blocked paths inline. |
| SD-10-003 | [D-29](quality-assurance/29-requirements-traceability-matrix.md), Section 1–6 | Author cross-document terminology/status/scope/traceability checks plus direct document validation; not stakeholder acceptance. |
| SD-10-005 | [S-14](README.md), Section 2–5 | All 18 ADR draft/evidence/status boundaries validated against unchanged D-02; one engine approval only. |
| SD-10-007 | [D-10](architecture/10-architecture-evaluation.md), Section 5/6 | All explicit missing entry conditions and milestone/decision/lead routes reviewed alongside D-31. |

### Continuation gates and tasks deliberately left open

| Task group | Why unchecked / re-entry evidence |
|---|---|
| All 11 prior Phase 2 unchecked tasks | Existing actual elicitation, authority, stakeholder/privacy/workstream/target/criteria/representative-workload conditions are unchanged; source authoring does not supply them. |
| SD-03-003/021/024 | Literal UML view, confirmed administrative minimum and relevant-lead walkthrough still absent; none of this continuation is that evidence. |
| SD-04-001/005/006/008/009/010/014/015/048/049 | Agreed criteria or evaluation explicitly with relevant leads; author options are partial, not joint engagement. |
| SD-04-016–022 | Selected candidate domain/layer/external/component/context/container/target architecture and independently reviewed choices await the D-11/D-12 entry slice and lead constraints. |
| SD-04-024 | No Gate 1 architecture submission or review has taken place. |
| All 27 Phase 5 tasks | Data Engineering engagement is an explicit entry prerequisite; D-14–D-17 not begun. |
| All 35 Phase 6 tasks | Data/Integration availability and scoped detailed design inputs missing; includes 7 untouched milestone tasks; D-18–D-20 not begun. |
| All 22 Phase 7 tasks | Agreed Iteration 1 contract scope and sufficient actor/data slice missing; D-21–D-23/S-13 not begun. |
| SD-08-008/012/014/025 | Selected trust model/review, approved privacy responsibility and actual joint/Gate 1 reviews not recorded. |
| SD-08-015/016/017/020/021/022/024 | Operational contacts/Cloud-Data input and scoped deployment/recovery entry criteria absent. ADR options/QA drill proposals do not complete these D-26/D-27 designs or named ownership. |
| SD-09-010/015/016/017/019/020 | Approved targets/workloads, agreed Done/owners, PM coordination, reviewed-slice implementation sequence, final pilot acceptance and QA/Cloud review remain pending. |
| All 26 milestone tasks | No gate/event submission/acceptance or executed pilot verification; 9 Gate 1 +7 end-Iteration 1 +10 Gate 2 unchanged. |
| Remaining Phase 10 tasks | Reviewed presentation inputs/audience/process absent; no slides/notes/questions, review/rehearsal/feedback or confirmed-owner handover; no actual readiness evidence invented. |

The exact blocked artifact list is in [D-10 Section 5](architecture/10-architecture-evaluation.md#5-dependency-gates-and-allowed-independent-work) and [the index](README.md#3-entry-gates-and-work-that-remains-open). Dependencies may be resolved by real PM/lead/stakeholder evidence, not by this roadmap update. Independent early-QA/navigation work does not waive those gates.

## 8. Architecture decision register

All eighteen formal ADR files now exist as **v0.1 options/decision drafts, PENDING REVIEW**. PostgreSQL engine selection remains approved under DEC-044; ADR-003 now records its supplied evidence and the absence of an original named approver/detailed rationale. Other choices remain PENDING DECISION/PENDING TECHNICAL EVALUATION. Authoring is not elective-lead agreement or formal acceptance.

Each ADR draft records context/constraints/options/trade-offs/current position/justification limits/consequences/migration/review and approval status. The actual location is `architecture/adr/`; all 18 are newly authored, with no additional technology selected. Reviewer/date/outcome remain pending unless source evidence explicitly supports an outcome.

| Identifier | Decision topic | Phase | Contributing workstreams | Required milestone | Dependencies | Planned path | Status |
|---|---|---|---|---|---|---|---|
| ADR-001 | Application Architecture | 4 | System Design + all technical leads | Gate 1 | DEC-007–009/034/035; evaluated options | [architecture/adr/ADR-001-application-architecture.md](architecture/adr/ADR-001-application-architecture.md) | PENDING REVIEW |
| ADR-002 | Backend Framework | 4 | System Design / Integration / Data / QA / Cloud | Gate 1 major technology boundary | Lead proposals, reuse/compatibility and ADR-001 | [architecture/adr/ADR-002-backend-framework.md](architecture/adr/ADR-002-backend-framework.md) | PENDING REVIEW |
| ADR-003 | Database Engine — PostgreSQL selection APPROVED; SQLite AS-IS unchanged | 4/5 | Data Engineering / System Design / Integration / Cloud / QA; PM coordination | Gate 1 pilot data/migration model and formal choice rationale | [D-02 DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine); SD-04-008/SD-05-023; context/alternatives/rationale/constraints/trade-offs/consequences and SQL/type/transaction/connection/pooling/migration/rollback/cost/learning/operations evaluation; ADR-001/015; access/hosting choices pending | [architecture/adr/ADR-003-database-engine.md](architecture/adr/ADR-003-database-engine.md) | PENDING REVIEW |
| ADR-004 | File Storage | 4/5/8 | Cloud / Data / Integration / Frontend / System Design | Gate 1 ownership/durability boundary | DEC-007/020/024/031; asset lifecycle | [architecture/adr/ADR-004-file-storage.md](architecture/adr/ADR-004-file-storage.md) | PENDING REVIEW |
| ADR-005 | Payment Integration | 4/6/7 | Integration / Data / System Design / Frontend / QA; product/founders | Gate 1 boundary/model assumptions; end of Iteration 1 detailed provider-and-model ADR | DEC-001/002/018/019; sandbox/direct alternatives; no provider selected | [architecture/adr/ADR-005-payment-integration.md](architecture/adr/ADR-005-payment-integration.md) | PENDING REVIEW |
| ADR-006 | Identity Verification | 4/7/8 | Integration / Data / Cloud / System Design; product/privacy owner | Gate 1 identity/privacy boundary | DEC-003/004/021/024/030; manual acceptability remains pending | [architecture/adr/ADR-006-identity-verification.md](architecture/adr/ADR-006-identity-verification.md) | PENDING REVIEW |
| ADR-007 | Notification Delivery | 4/7/8 | Integration / Cloud / Frontend / QA / System Design | Gate 1 essential-channel contract/feasibility | DEC-010/036; BR-12 COULD distinct from BR-05 delivery | [architecture/adr/ADR-007-notification-delivery.md](architecture/adr/ADR-007-notification-delivery.md) | PENDING REVIEW |
| ADR-008 | Background Processing | 4/5/8 | Integration / Data / Cloud / System Design / QA | Gate 1 justify required/deferred mechanism; details before affected implementation | Reliability/event/idempotency needs; ADR-001/005/007 | [architecture/adr/ADR-008-background-processing.md](architecture/adr/ADR-008-background-processing.md) | PENDING REVIEW |
| ADR-009 | Hosting and Environments | 4/8 | Cloud / System Design / Data / QA; founders | Gate 1 material hosting/cost constraints | DEC-011/025/030/032; no paid service assumed approved | [architecture/adr/ADR-009-hosting-and-environments.md](architecture/adr/ADR-009-hosting-and-environments.md) | PENDING REVIEW |
| ADR-010 | Authentication Strategy | 4/7/8 | Integration / Frontend / Cloud / QA / System Design | Gate 1 Iteration 1 auth/role boundaries | DEC-003/013/027/037; accounts/memberships/grants | [architecture/adr/ADR-010-authentication-strategy.md](architecture/adr/ADR-010-authentication-strategy.md) | PENDING REVIEW |
| ADR-011 | Observability | 4/8/9 | Cloud / QA / Integration / Data / System Design | Gate 1 observability requirements; detailed before affected deployment | Approved NFRs, DEC-023/024/025/031 | [architecture/adr/ADR-011-observability.md](architecture/adr/ADR-011-observability.md) | PENDING REVIEW |
| ADR-012 | Backup and Recovery | 4/5/8/9 | Cloud / Data / QA / System Design | Gate 1 recovery constraints; tested procedure/evidence by Gate 2 | DEC-024/025/031; file/DB consistency and migration rollback | [architecture/adr/ADR-012-backup-and-recovery.md](architecture/adr/ADR-012-backup-and-recovery.md) | PENDING REVIEW |
| ADR-013 | Progressive Web Application architecture | 4/7/8/9 | Frontend / Integration / Cloud / QA / System Design | Gate 1 supporting scope/boundaries; detail before approved PWA implementation | DEC-038/040/042; ADR-001/007/010; mobile objectives | architecture/adr/ADR-013-pwa-architecture.md | PENDING REVIEW |
| ADR-014 | Offline storage and synchronisation strategy | 3/4/5/6/7/8/9 | Frontend / Data / Integration / QA / Cloud / System Design; privacy owner | Gate 1 supporting eligibility/privacy; retry/consistency detail end of Iteration 1 where needed | DEC-024/038/039/041; ADR-013; online-only financial boundaries | architecture/adr/ADR-014-offline-storage-and-synchronisation.md | PENDING REVIEW |
| ADR-015 | Development environment and Docker strategy | 4/5/8/9 | Cloud / Integration / Data / Frontend / QA / System Design; PM coordinates | Gate 1 supporting environment recommendation; detail before dependent onboarding | DEC-043/044/045; current npm/Node/SQLite and Dockerfile | architecture/adr/ADR-015-development-environment-and-docker.md | PENDING REVIEW |
| ADR-016 | Testing methodology and TDD | 4/9 | QA / all implementation leads / System Design; PM coordinates | Gate 1 supporting standards proposal; detail end of Iteration 1 appropriate to implementation schedule | DEC-046/047; agreed requirements, characterisation and isolation | architecture/adr/ADR-016-testing-methodology-and-tdd.md | PENDING REVIEW |
| ADR-017 | Build automation and verification tooling | 4/8/9 | Integration / Frontend / Data / QA / Cloud / System Design | Gate 1 supporting approach; detail end of Iteration 1 before dependent engineering | DEC-043/045/047/048; current npm/scripts/CI; ADR-015/016 | architecture/adr/ADR-017-build-automation-and-verification.md | PENDING REVIEW |
| ADR-018 | Media processing and delivery strategy | 4/5/7/8/9 | Frontend / Data / Integration / Cloud / QA / System Design; product scope | Gate 1 supporting media/storage feasibility; rolling detail before media implementation | DEC-007/011/020/024/050; ADR-004/013/014; format/budget/consent | architecture/adr/ADR-018-media-processing-and-delivery.md | PENDING REVIEW |

**ADR-003 approval boundary** — evidence: [D-02 DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine) and the supplied System Designer confirmation of 15 December 2026. No original named approver or mechanism is invented.

| Position | Status / evidence boundary |
|---|---|
| PostgreSQL engine selection | APPROVED — DATABASE ENGINE ONLY |
| Formal ADR-003 documentation | v0.1 draft AUTHORED / PENDING REVIEW; records actual engine confirmation, retrospective analysis limits, options/constraints/trade-offs/consequences and open migration/operations choices; no original approval rationale or independent review invented |
| Existing SQLite implementation | UNCHANGED |
| Migration design | BLOCKED / NOT BEGUN: Data Engineering engagement and selected data-purpose slice not recorded; independent ADR-003 compatibility questions are not a migration strategy |
| Migration execution / PostgreSQL implementation | NOT STARTED |
| Hosting and deployment evaluation | PENDING TECHNICAL EVALUATION; no provider, region or budget approval |
| Database access / driver / ORM or direct SQL strategy | PENDING TECHNICAL EVALUATION; no ORM prescribed |


“Gate 1” here means major boundary/choice rationale reviewed for that milestone. ADR-005 explicitly splits Gate 1 model/boundary assumptions from the detailed provider-and-payment-model ADR required by end of Iteration 1. If a major decision is still unresolved, record the consequence and gate disposition; a NOT STARTED/PENDING DECISION record is not an approved ADR. Evaluate retention/alternatives for unsettled technologies and document the approved PostgreSQL rationale/consequences; this register selects no additional provider or architecture.

## 9. Outstanding decision register

This register is now synchronised with [D-02](requirements/02-requirements-clarification.md) v0.1, the central clarification register. Preparation of all 51 questions/recommendations/priority/owner/dependency records and the initial internal consistency review is complete; no stakeholder meeting or general policy approval is implied. Current position: **51 records, one APPROVED — DATABASE ENGINE ONLY (DEC-044), and 50 other outstanding records: 37 PENDING DECISION / 13 PENDING TECHNICAL EVALUATION**. DEC-044 retains technical implementation sub-questions without being double-counted. “Required by” expresses existing milestone/dependency constraints, not new elective-lead deadlines. PM confirms timing; later outcomes need attributable authority/date/evidence and affected tasks/ADRs/contracts.

| ID | Decision required | Responsible stakeholder | Affected phase | Dependency | Required by | Status |
|---|---|---|---|---|---|---|
| DEC-001 | Payment model: sandbox held payments, direct-payment recording, or both; define what counts as paid. | Founders / product owner | 2/4/5/6/7 | BR-06/11; financial scope | Gate 1 scope/contracts; final financial model by end of Iteration 1 | PENDING DECISION |
| DEC-002 | Commission structure, rounding and any mentor/bonus relevance; current 10% each side is not approved policy. | Founders / product owner | 2/5/6/7 | DEC-001; agreement/financial records | Gate 1 assumptions; approved rule before detailed financial acceptance | PENDING DECISION |
| DEC-003 | Identity model: external service versus acceptable manual review under approved privacy/retention; meaning of no document retention. | Product owner / privacy owner; Integration contributes | 2/3/4/5/7/8 | BR-09/14; no provider selected | Gate 1 privacy/boundaries; before identity implementation or real evidence collection | PENDING DECISION |
| DEC-004 | Whether BR-09 rises from SHOULD to MUST. | Product owner / PM | 2/3/4/8/9 | Original SHOULD; proposal unconfirmed | Gate 1 scope acceptance | PENDING DECISION |
| DEC-005 | Whether basic BR-10 rises from SHOULD to MUST. | Product owner / PM | 2/3/4/8/9 | Original SHOULD; BR-08 independent | Gate 1 scope acceptance | PENDING DECISION |
| DEC-006 | Whether BR-13 rises from COULD to SHOULD. | Product owner / PM | 2/5/9 | Analytics scope and pilot learning | Gate 1 scope acceptance; before analytics implementation | PENDING DECISION |
| DEC-007 | Standalone Vault inclusion and creator portability if hidden; shared delivery dependency remains. | Product owner | 2/3/4/5/7/8 | BR-02/11/14; existing shared asset model | Gate 1 scope/boundaries | PENDING DECISION |
| DEC-008 | Studio AI inclusion; optional drafting versus required marketplace capability. | Product owner | 2/3/4/7/8 | AI approval/data/cost and no-AI path | Gate 1 scope/boundaries | PENDING DECISION |
| DEC-009 | Job posting/application/invitation inclusion and hired-job recovery after failed booking. | Product owner | 2/3/4/5/6/7 | BR-03/05/08; existing implementation | Gate 1 scope and Iteration 1 contracts | PENDING DECISION |
| DEC-010 | Phone-registration/SMS/email budget and spending authority. | Founders; Integration / Cloud advise | 2/4/7/8/9 | BR-01/05; operational contact delivery | Gate 1 feasibility; before delivery integration commitments | PENDING DECISION |
| DEC-011 | Hosting/storage/monitoring budget and approval process; current paid configuration is not expenditure approval. Includes media storage/bandwidth and low-cost observability feasibility; use this budget decision rather than inventing separate spend approval. | Founders; Cloud advises | 2/4/8/9 | Near-zero budget; persistence/recovery needs | Gate 1 feasibility; before provisioning | PENDING DECISION |
| DEC-012 | Repository visibility and authorised publication/governance process. | Founders / PM | 2/8/10 | Documentation access and confidentiality | Before any visibility/publication change; confirm at Gate 1 | PENDING DECISION |
| DEC-013 | Minimum administrative booking oversight, disputes/refunds and reviewer tools; distinguish from BR-10 elevation. | Product owner / operations owner; PM | 2/3/4/6/7/8/9 | BR-08 resolution mandatory; BR-10 minimum pending | Gate 1 operational scope; before dependent implementation | PENDING DECISION |
| DEC-014 | Booking acceptance time limits and consequences of no response. | Product owner | 2/3/6/7/9 | BR-05/08; no duration assumed | Before lifecycle/contract baseline; detailed end of Iteration 1 | PENDING DECISION |
| DEC-015 | Booking approval/revision-response time limits and non-approval escalation. | Product owner | 2/3/6/7/9 | BR-05/06/08; no duration assumed | Before lifecycle/financial acceptance; end of Iteration 1 | PENDING DECISION |
| DEC-016 | Cancellation/expiration/no-show policy, actor rights and job re-opening implications. | Product owner / operations owner | 2/3/5/6/7/9 | Mandatory BR-08 | Before exception design approval; end of Iteration 1 | PENDING DECISION |
| DEC-017 | Dispute responsibilities, evidence access, resolution authority and escalation. | Product owner / operations owner; PM | 2/3/5/6/7/8/9 | BR-08/14; independent of BR-10 priority | Before dispute design approval; end of Iteration 1 | PENDING DECISION |
| DEC-018 | Refund policy, approval authority, eligible outcomes and failure handling. | Product owner / founders; Integration contributes | 2/3/5/6/7/9 | DEC-001/002/017; no live payments | Before refund design approval; end of Iteration 1 | PENDING DECISION |
| DEC-019 | Earnings eligibility, direct-payment proof, export/sharing meaning and simulation separation. | Product owner / founders | 2/3/5/6/7/9 | BR-11; DEC-001/002 | End of Iteration 1 design; before earnings record implementation | PENDING DECISION |
| DEC-020 | Approved portfolio/delivery media types, realistic size/quota and mobile-data limits. Explicitly evaluate photography/video/audio formats, video/audio hosting approval, responsive images, quotas and realistic data use; no media hosting approval assumed. | Product owner; Frontend / Integration / Cloud advise | 2/3/4/5/7/8/9 | BR-01/02 and data-light NFRs | Gate 1 assumptions; before upload contracts/implementation | PENDING DECISION |
| DEC-021 | Informal-business eligibility and acceptable verification evidence without assumed CIPC requirement. | Product owner / privacy owner | 2/3/5/7/8 | Intended township businesses; BR-09/14 | Gate 1 trust/eligibility scope | PENDING DECISION |
| DEC-022 | Individual-client eligibility for the first pilot cohort. | Product owner | 2/3/4/6/7/9 | Existing client path; one-township scope | Gate 1 actor/scope baseline | PENDING DECISION |
| DEC-023 | Analytics definitions: volume, completion, conversion, repeat usage, time-to-first, disputes; seed exclusion and reporting audience/cadence. | Product owner / PM; Data Engineering proposes | 2/5/9 | DEC-006; BR-13/14 | Gate 1 measurement scope; before event contracts/implementation | PENDING DECISION |
| DEC-024 | Personal-data retention/deletion/correction/export policy for pending evidence, DOB/hashes, originals, bookings, reviews and consent. Includes offline cache/draft eligibility, account separation, logout/account-switch cleanup, shared-device protection, expiration and explicit privacy review for any sensitive local persistence. | Privacy/operator owner / product owner; Data / Cloud advise | 2/3/5/7/8/9 | Mandatory BR-14 irrespective of DEC-003/004 | Gate 1 inventory constraints; before real personal-data collection | PENDING DECISION |
| DEC-025 | Infrastructure, backup, incident and working-hours operational ownership. | PM / Cloud lead / founders | 4/8/9 | Service/restore responsibilities and capacity | Gate 1 responsibility agreement; before provisioning/operational handoff | PENDING DECISION |
| DEC-026 | Pilot township, service-area meaning, cohort and permitted geographic boundaries. | Product owner / PM | 2/3/4/5/7/9 | One township; coarse existing geography | Gate 1 discovery/scope baseline | PENDING DECISION |
| DEC-027 | Publishing review inclusion, reviewer grants, staffing, appeals and distinction from identity review. | Product owner / operations owner | 2/3/4/7/8 | Optional existing gate; no automatic quality guarantee | Gate 1 trust/publication scope | PENDING DECISION |
| DEC-028 | Minimum immutable agreement content, rights/revision limits and permitted pre-acceptance changes. | Product owner; System Design / Data advise | 2/3/5/6/7 | BR-05/08/11; AUD-016 | Gate 1 agreement/data/contract assumptions; detailed end of Iteration 1 | PENDING DECISION |
| DEC-029 | AI sharing permissions, human approval meaning for advisory reasons, cost limits and fallback expectations. | Product owner / privacy owner / founders; Integration advises | 2/3/4/7/8/9 | DEC-008; BR-04/14; AI cannot set money | Gate 1 boundary/cost assumptions; before enabling provider processing | PENDING DECISION |
| DEC-030 | Operator/privacy contact, purpose/notice obligations, third-party agreements and cross-border/incident review responsibility. | Founders / privacy/operator owner | 2/4/5/7/8/9 | Mandatory BR-14; technical review is not legal certification | Gate 1 personal-data inventory review; before collection/provider commitment | PENDING DECISION |
| DEC-031 | Recovery objectives, backup interval/protection/retention and required restore evidence. Includes media/derivative consistency and client-cache/draft durability limits; device storage is not an assured backup. | Cloud / Data / QA leads propose; PM/operator approves | 2/5/8/9 | DEC-011/024/025; no approved RPO/RTO invented | Gate 1 recovery assumptions; before deployment; verify by Gate 2 | PENDING TECHNICAL EVALUATION |
| DEC-032 | Actual deployment/environment/origin settings and allowed operations to verify them. | Cloud lead; Integration for OAuth/provider settings | 4/7/8/9 | Current configuration is not deployment proof | Gate 1 feasibility constraints; before integration/deployment validation | PENDING TECHNICAL EVALUATION |
| DEC-033 | Authorised isolated QA/sandbox environment, test artifacts and verification access. | QA / Cloud leads; PM | 7/8/9 | No application tests authorised in roadmap assignment | Before any runtime verification; evidence required by Gate 2 | PENDING TECHNICAL EVALUATION |
| DEC-034 | Iteration calendar, assessment weeks, capacity, module ownership and cross-workstream handoffs. | PM / technical leads | 2/4/9/10 | Approximately 11 part-time developers/nine streams; dates unconfirmed | Iteration 0 planning and Gate 1; rolling reconfirmation | PENDING DECISION |
| DEC-035 | Architecture/ADR review and approval authority, quorum and scope-change escalation. | PM / System Design leads / founders as applicable | 2/4/9/10 | Elective leads contribute; no presumed stakeholder approval | Before Gate 1 design acceptance | PENDING DECISION |
| DEC-036 | Essential booking/contact notification events and approved initial channels; WhatsApp remains COULD. Browser/push proposal is separately DEC-042; essential delivery and optional WhatsApp retain existing status. | Product owner / operations owner; Integration / Cloud advise | 2/3/4/6/7/8/9 | BR-01/05 operational needs; BR-12 NOT IMPLEMENTED | Gate 1 contracts/feasibility; before notification implementation | PENDING DECISION |
| DEC-037 | Account recovery, contact correction, privileged provisioning and revocation requirements. | Product owner / operations owner; Integration / Cloud / QA advise | 2/3/4/7/8/9 | BR-01/10/14; real admin not demo account | Gate 1 auth/admin scope; before account/privileged implementation | PENDING DECISION |


### 9.1 Refinement-origin decisions for later stakeholder discussion

These refinement-origin questions now have prepared records/recommendations/review routes in D-02; stakeholder discussions/responses and technical evaluations remain outstanding except the scoped engine confirmation. Existing DEC-011/020/024/031/036 are extended above to avoid duplicate budget/media/privacy/notification decisions. Decision authority is separated from technical contribution: founders approve expenditure/business policy; product owner approves user scope/acceptance; PM coordinates capacity/ownership; elective leads evaluate routine engineering choices; System Design prepares options and cross-domain consistency under DEC-035.

| ID | Decision required | Decision owner / authority | Contributing workstreams | Affected phases | Associated requirements | Dependencies | Required by | Status |
|---|---|---|---|---|---|---|---|---|
| DEC-038 | PWA inclusion and minimum pilot acceptance/implementation scope; no BR amendment implied. | Product owner approves scope; PM coordinates capacity | Frontend / QA / Cloud / Integration / System Design | 2/4/7/8/9/10 | BR-01 mobile objective; proposed FR-PWA/NFR-PERF/NFR-ACCESS | Native apps excluded; gate scope and ADR-013 | Gate 1 supporting scope recommendation; approved scope before implementation | PENDING DECISION |
| DEC-039 | Minimum offline eligibility, cached public content and draft versus online-only boundaries. | Product owner approves behaviour; leads evaluate design | Frontend / Integration / Data / QA / System Design | 2/3/4/5/6/7/8/9 | BR-01/05/06/14; proposed FR-OFFLINE | DEC-038/024; ADR-014; Section 2.2 proposed matrix | Gate 1 supporting eligibility; detailed boundaries before dependent implementation | PENDING DECISION |
| DEC-040 | Supported mobile browsers/OS/devices, installed versus browser mode and real-device acceptance access. | Frontend/QA leads recommend; product owner agrees acceptance; PM coordinates devices | Cloud / Integration / System Design | 2/4/8/9 | Proposed FR-PWA/NFR-PERF/NFR-ACCESS; BR-01 | DEC-038/033; browser/OS sync/push/storage verification | Gate 1 objectives/support assumptions; device evidence before Gate 2 | PENDING TECHNICAL EVALUATION |
| DEC-041 | Draft synchronisation, conflict resolution, retry/recovery and user-control expectations. | Product owner agrees user outcomes; Frontend/Data/Integration leads evaluate | QA / Cloud / System Design; privacy owner | 2/3/4/5/6/7/8/9 | Proposed FR-OFFLINE/NFR-RELIABILITY; BR-05/06/14 | DEC-024/039; ADR-014; authoritative state/idempotency | End of Iteration 1 details where needed; before dependent contracts/implementation | PENDING TECHNICAL EVALUATION |
| DEC-042 | Browser/push notification scope and permission/fallback expectations; optional and distinct from WhatsApp. | Product owner approves scope; Integration/Frontend/Cloud evaluate | QA / privacy owner / System Design | 2/4/7/8/9 | Proposed FR-PWA; BR-05/12/14 context, no new BR approval | DEC-036/038/040; ADR-007/013; spend via DEC-010/011 if needed | Before optional push design commitment; must not delay mandatory Gate 1 contracts | PENDING TECHNICAL EVALUATION |
| DEC-043 | Supported developer environments and host/container/Compose mix, including Docker adoption. | Technical leads evaluate/recommend; PM coordinates support/capacity; approval via DEC-035 | Cloud / Data / Integration / Frontend / QA / System Design | 2/4/5/8/9/10 | Proposed ER-DEV/ER-AUTO | Windows/WSL/Linux; current Dockerfile/npm; ADR-015 | Gate 1 supporting recommendation; before dependent onboarding | PENDING TECHNICAL EVALUATION |
| DEC-044 | PostgreSQL approved as the target relational database engine; confirmation 15 December 2026, source D-02 DEC-044. AS-IS SQLite/node:sqlite unchanged; PostgreSQL implementation NOT STARTED. | Data Engineering/Integration/Cloud evaluate remaining choices; PM coordinates; confirmation supplied by System Designer, no original named approver/approval mechanism provided | QA / Frontend / System Design; founders only for expenditure | 2/4/5/8/9 | Existing data integrity/history NFRs; proposed ER-DEV | ADR-003/015; version/driver/ORM or direct SQL/Docker-local/Compose/provider/region/budget/dev-CI parity/schema/SQLite compatibility/transactions/connections/pooling/migration/validation/backup/restore/rollback pending | Gate 1 engine boundary known; formal rationale/migration planning and all technical commitments still require review before dependent work | APPROVED — DATABASE ENGINE ONLY |
| DEC-045 | Package manager/version, runtime management and lockfile consistency across developer/CI environments. | Technical leads evaluate; PM coordinates standardisation | Integration / Frontend / Data / Cloud / QA / System Design | 2/4/8/9 | Proposed ER-DEV/ER-AUTO | Current npm lockfile and Node 24; DEC-043; ADR-015/017 | Before tooling/onboarding changes; Gate 1 supporting recommendation | PENDING TECHNICAL EVALUATION |
| DEC-046 | Formal TDD adoption, proportional scope and characterisation approach for existing behaviour. | QA and implementation leads evaluate; PM coordinates methodology; approval via DEC-035 | System Design / Integration / Frontend / Data / Cloud | 2/4/9 | Proposed ER-TEST; BR-05/06/08/14 validation | ADR-016; approved requirements/isolation; manual/review exceptions; no arbitrary coverage targets | Gate 1 supporting proposal; detailed strategy end of Iteration 1 before dependent implementation | PENDING TECHNICAL EVALUATION |
| DEC-047 | Engineering standards, Makefile/script verification scope, local/CI gates, candidate repo files and maintainers. | Technical leads evaluate/recommend; QA reviews gate evidence; PM coordinates ownership | System Design / Integration / Frontend / Data / Cloud / QA | 2/4/8/9/10 | Proposed ER-AUTO/ER-TEST/ER-DOC/ER-DEV | Sections 2.4/2.5; ADR-017; existing scripts/CI; no AGENTS.md addition | Gate 1 supporting standards; detailed automation end of Iteration 1 appropriate to schedule | PENDING TECHNICAL EVALUATION |
| DEC-048 | Git/PR/review/protection/merge conventions, Conventional Commits and ownership/Ready/Done expectations. | Technical leads/PM agree workflow under repository governance authority | System Design / QA / all implementation leads | 2/9/10 | Proposed ER-GIT/ER-DOC | DEC-012/034/035/047; retain current practice until reviewed | Before workflow changes/dependent engineering; no assumed merge strategy | PENDING TECHNICAL EVALUATION |
| DEC-049 | Release/version/changelog conventions, ownership/approval, emergency path and cached-client rollback compatibility. | Cloud/technical leads recommend procedure; PM confirms ownership; product owner accepts release scope | QA / Data / Integration / Frontend / System Design; founders for business/spend only | 2/7/8/9/10 | Proposed ER-RELEASE; NFR-RELIABILITY | DEC-025/031/035/047/048; candidate SemVer/Keep a Changelog; ADR-013/014 | Before first affected release; rolling preparation, evidence by Gate 2 | PENDING TECHNICAL EVALUATION |
| DEC-050 | Media upload recovery/resumability, draft retention and duplicate/integrity expectations versus affordability. | Product owner agrees recovery outcomes; Frontend/Integration/Data/Cloud evaluate | QA / privacy owner / System Design | 2/3/4/5/7/8/9 | BR-02/14; proposed FR-MEDIA/FR-OFFLINE | DEC-007/011/020/024; ADR-018; quota/eviction/private-media rules | Before upload contracts/implementation; Gate 1 feasibility, rolling details | PENDING TECHNICAL EVALUATION |
| DEC-051 | Pilot localisation baseline and future multilingual scope; money/time/phone/area conventions. | Product owner approves product scope; technical leads recommend representations; PM coordinates | Frontend / Data / Integration / QA / System Design | 2/5/6/7/9/10 | Proposed NFR-LOC; BR-01/02/03/06/11 context | DEC-002/021/026; ZAR/cent rounding, Africa/Johannesburg, phone normalisation; no extra language assumed | Gate 1 supporting scope/representation assumptions; before affected contracts | PENDING DECISION |

**DEC-044 recorded outcome:** PostgreSQL is the approved TO-BE relational database engine. Confirmation date **15 December 2026**, source [System Designer confirmation recorded in D-02 DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine). AS-IS is SQLite through `node:sqlite`; target implementation and migration are NOT STARTED. Engine approval does not approve the PostgreSQL version, database driver, ORM/direct SQL strategy, local Docker/Compose, managed hosting/provider/region/budget, development/CI consistency, schema/SQLite compatibility, transaction handling, connection management/pooling, migration/data validation, backup/restore or rollback. These remain within DEC-044/associated ADRs; no new decision IDs or completed implementation tasks result.


DEC-003/004/005/013 remain separate: choosing identity handling, elevating BR-09, elevating BR-10 and agreeing administrative minimums are different decisions. Neither mandatory BR-14 privacy nor mandatory BR-08 dispute/unsuccessful-booking handling is suspended while these choices are pending. DEC-006 analytics priority is also unconfirmed. SMS/email operational delivery is independent of the optional WhatsApp requirement.


### 9.2 Prepared clarification routes and pending critical boundaries

D-02 is the central register; this roadmap links prepared review routes rather than repeating its 51 detailed questions. The initial System Designer consistency review is completed as supplied, but **no stakeholder meeting, founder response, approved business policy or technical-lead agreement is recorded**. The external HTML meeting companion is supporting material only, outside repository counts; it is not located, created or modified.

| Prepared review route | Existing decision IDs | Evidence / scope |
|---|---|---|
| Initial stakeholder meeting — 15 | DEC-001, DEC-002, DEC-003, DEC-005, DEC-009, DEC-010, DEC-011, DEC-017, DEC-020, DEC-021, DEC-026, DEC-034, DEC-035, DEC-038, DEC-039 | [D-02 Section 17](requirements/02-requirements-clarification.md#17-prioritised-virtual-meeting-agenda); proposed shortlist, not a meeting held |
| Technical follow-ups — 13 | DEC-031, DEC-032, DEC-033, DEC-040, DEC-041, DEC-042, DEC-043, DEC-045, DEC-046, DEC-047, DEC-048, DEC-049, DEC-050 | [D-02 Section 18.1](requirements/02-requirements-clarification.md#18-technical-workstream-follow-ups); evaluation/review still pending |
| Remaining routed decisions — 22 | Refer to D-02 rather than duplicating the register | [D-02 Section 18.2](requirements/02-requirements-clarification.md#182-remaining-22-open-decisions-and-review-routes); product/operations/governance routes identified |
| DEC-044 implementation sub-questions | DEC-044 only, no new record | [DEC-044](requirements/02-requirements-clarification.md#dec-044--postgresql-database-engine); approved engine plus pending technical follow-up, not counted among the other 50 |

The initial shortlist omits these **additional proposed P0 critical clarification dependencies**, verified against D-02's per-record priority fields. They remain pending; the shortlist is not an exhaustive Gate 1 dependency list.

| Pending critical decision | Boundary that needs clarification before affected Gate 1 sign-off |
|---|---|
| [DEC-004](requirements/02-requirements-clarification.md#dec-004--identity-verification-priority) — Identity verification priority | Confirm whether BR-09 rises from SHOULD to MUST; mandatory BR-14 independent |
| [DEC-007](requirements/02-requirements-clarification.md#dec-007--vault-inclusion) — Vault inclusion | Separate standalone UI scope from essential private assets, export and delivery dependencies |
| [DEC-013](requirements/02-requirements-clarification.md#dec-013--minimum-administration-capabilities) — Minimum administration capabilities | Define mandatory operational resolution versus unconfirmed BR-10 dashboard minimum |
| [DEC-022](requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility) — Individual client eligibility | Confirm pilot actors/contact/reporting scope |
| [DEC-024](requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle) — Personal data lifecycle | Purposes, evidence/retention/access/export/deletion/offline controls and review |
| [DEC-025](requirements/02-requirements-clarification.md#dec-025--operational-ownership) — Operational ownership | Confirm support, primary/backup and escalation roles |
| [DEC-028](requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation) — Booking agreement preservation | Confirm immutable accepted deliverable/rights/price/policy/version evidence |
| [DEC-030](requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) — Privacy responsibilities | Confirm operator/contact, provider/incident and privacy review authority |
| [DEC-031](requirements/02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) — Backup and recovery objectives | Agree objectives and coordinated PostgreSQL/media restore ownership/evidence |
| [DEC-032](requirements/02-requirements-clarification.md#dec-032--deployment-and-environment-verification) — Deployment environment verification | Confirm actual environments, authorised access and geography/configuration evidence |
| [DEC-036](requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels) — Notification events and channels | Agree essential contact/booking events, delivery/failure policy and initial channels |
| [DEC-037](requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) — Account recovery and privileged access | Confirm recovery/session revocation and controlled staff provisioning/removal |

These do not introduce Gate 1 deliverables or require every implementation detail before drafting can proceed. [D-02 Section 23](requirements/02-requirements-clarification.md#23-work-that-can-continue-before-stakeholder-confirmation) identifies independent work and conditional assumptions; [D-02 Section 24](requirements/02-requirements-clarification.md#24-gate-and-iteration-dependencies) preserves milestone scope. PostgreSQL engine selection is known, but agreed scope/privacy/financial/operational boundaries and authorised review remain necessary for finalisation.


## 10. Workstream dependency and review matrix

Roles below describe coordination boundaries for confirmation, not unsupported individual assignments. Tlhompho Ratlhogo is the supplied System Designer/custodian; PM/elective leads must confirm implementation ownership and approval authority (DEC-025/034/035). System Design does not override elective leads' technology recommendations or founders' spending authority.

| Workstream / stakeholder | Information required by System Design | Design artifacts they need | Dependencies / decision responsibility | Review responsibility | Timing requirement |
|---|---|---|---|---|---|
| Product owner and founders | Pilot scope, eligibility, money/commission/identity policies, admin minimum, optional modules, privacy operator and budgets Product owner confirms PWA/offline/media/localisation scope (DEC-038/039/050/051); founders approve resulting expenditure only where required. D-32/D-36 supporting scope and privacy exceptions need review. | D-02–D-04, D-11, D-18–D-20, D-25, major ADRs and presentation summaries | Decide business scope/policy; founders approve spend; technical leads provide trade-offs, not substitute business decisions | Validate actors/outcomes/claims; record approval or unresolved issues | Gate 1 scope/boundaries; financial policies by end of Iteration 1; before affected implementation/spend |
| Project management | Iteration calendar, assessment weeks, capacity, gate criteria, ownership/escalation/review authority Coordinate developer environment, methodology, device access and release ownership (DEC-040/043–049); protect mandatory Gate 1 scope from supporting-plan expansion. | This roadmap, D-29–D-31, available milestone package | Confirm dates/workstream ownership and gate dispositions; do not infer partner approvals | Maintain dependency/decision follow-up and acceptance records | Iteration 0 planning; Gate 1; rolling iteration reviews; Gate 2 |
| Data Engineering | Entity/history/concurrency/retention proposals, approved PostgreSQL rationale/compatibility and migration constraints, metric definitions D-32/33/36 and ADR-003/014/015/018 add local/server consistency, operation/version identifiers, media metadata and PostgreSQL implementation feasibility under the approved engine boundary; access strategy/ORM and deployment remain open. | D-03/04/11/12/18–D-25 and API slice | Proposes data/model/migration/access approach for approved PostgreSQL; needs agreement/payment/privacy semantics and Cloud recovery constraints | Review D-14–D-17, financial event/idempotency and data-related ADRs | Pilot model/migration plan at Gate 1; early financial inputs concurrent; refinements end of Iteration 1; before schema implementation |
| Systems Integration | Runtime/framework/provider options, auth/messaging/payment/identity contracts and failure operations Review D-32/34/35/36 for retry/idempotency, stale-client/version/upload contracts, automation parity and release compatibility; retain current API/CI capabilities pending evidence. | D-03/04/11/12/14/18–D-27, ADRs | Proposes API/provider choices; depends on approved models, budget, data and privacy; chooses no provider through this roadmap | Review D-21–D-23, state/event/retry/idempotency and integration ADRs with consumers | Iteration 1 contracts at Gate 1; detailed finance/provider ADR end of Iteration 1; rolling contracts before features |
| Frontend | Mobile journeys, role/reviewer navigation, accessibility/data/media constraints and preferred frontend approach Lead input on PWA/worker/client storage/install/update UI, drafts/privacy, responsive media/localisation and real-device acceptance; needs D-32–D-36 and DEC-038–042/050/051. | D-03/06/08/11–D-15/18–D-25, D-28/29 | Needs agreed behaviours, statuses/errors and honest simulation meaning; contributes UI/technology constraints | Review contracts, user-visible states/permissions, terms/financial copy and mobile acceptance | Gate 1 Iteration 1 contract review; each feature before implementation; device evidence before Gate 2 |
| Quality Assurance | Existing test baseline, isolation/sandbox access, acceptance proposals and evidence gaps D-28/33/34/35 add proposed TDD/characterisation, source-safe local/CI verification, migration/concurrency/media/offline fixtures and physical Android/installed-mode evidence independently of USB/dev-machine connections. | D-03/04/06/09/14/16/18–D-29 and reviewed ADRs | Defines verification evidence with implementers; depends on approved targets and authorised environments; cannot close gaps by changing assertions without approved requirements | Review negative paths, finances, roles, privacy, mobile/accessibility, recovery and traceability | Early Gate 1 testability/contract review; end-of-Iteration-1 financial design; rolling verification; Gate 2 evidence |
| Cloud | Hosting/runtime/storage/cost/region constraints, actual environment facts, secrets/logging/alerting and restore ownership D-32–D-36/ADR-015/017/018 require host/container/Compose feasibility, media cost/durability, worker deployment, redacted observability, release/rollback and operational owners; no new service/provider approved. | D-11–D-17/19/22/24–D-28, ADR-004/008/009/011/012 | Proposes operations/host choices; depends on data lifecycle/volumes, budgets and Integration callback/auth needs | Review deployment/trust/backup design, feasibility, cost/rollback and operational evidence | Gate 1 feasibility/major ADRs; before provisioning/releases; restore/operational verification by Gate 2 |

D-02 Sections 16–18 now provide prepared role-specific questions and review routes; detailed owner/authority agreements remain pending. Technical leads evaluate the consequences of approved PostgreSQL, while all other provider/tooling/operational approvals retain the responsibilities above.

Security/privacy organisational approval requires the responsible operator/privacy role, not a technical workstream self-certification. Unnamed workstreams remain PM-confirmed; no schedule or named developer task is invented.

## 11. Diagram register

The register retains **57 entries**: 11 historical/source views COMPLETED, 26 authored analysis/options entries PENDING REVIEW and 20 NOT STARTED. This continuation adds7 Mermaid candidate/control/workflow panels (DG-42/45/46/51/53/54/55); it creates no selected target context/container/component, data, deployment or recovery diagram. Diagram source/semantic checks do not imply rendering, relevant-lead review or accepted design.

Use Mermaid for maintainable flow/sequence/state/ER views when it accurately conveys the notation. Use suitable UML/DFD tooling where Mermaid cannot faithfully represent use-case, activity, deployment or DFD semantics. A generic flowchart must not be presented as a formal UML/DFD model without the required semantics. Selected Level 2, C4 Level 4/class and physical ER views require justification; scope may later be consolidated with preserved traceability.

| Diagram ID | Diagram name | Type | AS-IS / TO-BE | Purpose | Phase | Related document / location | Status |
|---|---|---|---|---|---|---|---|
| DG-00 | Design-phase dependency roadmap | Mermaid flowchart | TO-BE process only | Logical design dependencies, not proposed application architecture | 0–10 | `SYSTEM_DESIGN_ROADMAP.md, Section 6` | COMPLETED |
| DG-01 | Existing system context | Mermaid flowchart | AS-IS | Actors and implemented external boundaries | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.1 | COMPLETED |
| DG-02 | Existing containers | Mermaid flowchart | AS-IS | Current processes/embedded storage | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.2 | COMPLETED |
| DG-03 | Existing components | Mermaid flowchart | AS-IS | Implemented module dependencies | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.3 | COMPLETED |
| DG-04 | Existing booking lifecycle | Mermaid state diagram | AS-IS | Five current booking states only | 1 | [Existing audit](audits/01-existing-system-audit.md), Section 15 | COMPLETED |
| DG-05 | Existing deployment declarations | Mermaid flowchart | AS-IS | Configured hosting, not deployed proof | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.4 | COMPLETED |
| DG-06 | Existing accounts/trust/content ERD | Mermaid ERD | AS-IS | Declared enforced relationships | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.5 | COMPLETED |
| DG-07 | Existing marketplace ERD | Mermaid ERD | AS-IS | Declared marketplace relationships | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.6 | COMPLETED |
| DG-08 | Existing Academy ERD | Mermaid ERD | AS-IS | Declared learning relationships | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.7 | COMPLETED |
| DG-09 | Existing logical references | Mermaid flowchart | AS-IS | References not enforced as FKs | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.8 | COMPLETED |
| DG-10 | Existing asset lifecycle | Mermaid sequence | AS-IS | Private originals, copies/export/unpublish | 1 | [Existing audit](audits/01-existing-system-audit.md), Appendix E.9 | COMPLETED |
| DG-11 | System use cases | UML use case | TO-BE | Actors/system boundary; suitable UML tooling | 3 | [D-06 actor table](analysis/06-use-case-specification.md#2-actor-to-use-case-table); formal UML diagram outstanding | NOT STARTED |
| DG-12 | DFD Level 0 | DFD | AS-IS + requirements/conditional | External entities and whole-system flows | 3 | [D-07 analysis](analysis/07-data-flow-diagrams.md) | PENDING REVIEW |
| DG-13 | DFD Level 1 | DFD | AS-IS + requirements/conditional | Balanced process/store decomposition | 3 | [D-07 analysis](analysis/07-data-flow-diagrams.md) | PENDING REVIEW |
| DG-14 | Selected trust/privacy DFD Level 2 | DFD | AS-IS + requirements/conditional | Detailed sensitive/contact processing; selection justified | 3 | [D-07 analysis](analysis/07-data-flow-diagrams.md) | PENDING REVIEW |
| DG-15 | Selected booking/finance DFD Level 2 | DFD | AS-IS + requirements/conditional | Agreement/payment/exception data flow | 3 | [D-07 analysis](analysis/07-data-flow-diagrams.md) | PENDING REVIEW |
| DG-16 | Registration/contact activity | UML activity or semantically equivalent Mermaid | TO-BE | Entry, delivery failure and recovery | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-17 | Identity verification sequence | UML/Mermaid sequence | TO-BE | Selected external/manual boundary and evidence lifecycle | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-18 | Creative discovery sequence | UML/Mermaid sequence | TO-BE | Search/recommendation/fallback/user choice | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-19 | Service publication sequence | UML/Mermaid sequence | TO-BE | Verification, consent, owner copy and unpublish | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-20 | Delivery sequence | UML/Mermaid sequence | TO-BE | Upload/ownership/version/failure coordination | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-21 | Approval sequence | UML/Mermaid sequence | TO-BE | Actor approval and completion eligibility | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-22 | Revision sequence | UML/Mermaid sequence | TO-BE | Change request, limits and repeated delivery | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-23 | Cancellation/expiration/no-show activity | UML activity or Mermaid flow | TO-BE | Unsuccessful paths and responsible actors | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-24 | Earnings/export sequence | UML/Mermaid sequence | TO-BE | Eligible historical records and simulated separation | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-25 | Target system context | C4 Level 1 | TO-BE | Gate 1 target scope/external actors | 4 | `architecture/11-target-system-architecture.md` | NOT STARTED |
| DG-26 | Target containers | C4 Level 2 | TO-BE | Gate 1 reviewed runtime/deployment boundaries | 4 | `architecture/11-target-system-architecture.md` | NOT STARTED |
| DG-27 | Target components | C4 Level 3 | TO-BE | Responsibilities and dependency rules | 4 | `architecture/12-component-and-integration-design.md` | NOT STARTED |
| DG-28 | Selected detailed components/classes | C4 Level 4 or UML class; CONDITIONAL | TO-BE | Only where implementation clarity justifies detail | 4 | `architecture/12-component-and-integration-design.md` | NOT STARTED |
| DG-29 | Conceptual ERD | Mermaid or suitable ERD | TO-BE | Pilot domain entities/purposes | 5 | `database/14-database-design.md` | NOT STARTED |
| DG-30 | Logical ERD | Mermaid or suitable ERD | TO-BE | Keys/cardinalities/integrity and history | 5 | `database/14-database-design.md` | NOT STARTED |
| DG-31 | Physical ERD | ERD; CONDITIONAL | TO-BE | Justified engine-specific physical detail | 5 | `database/14-database-design.md` | NOT STARTED |
| DG-32 | Data migration flow | Mermaid flowchart | TO-BE | Staged validation/rollback/file coordination | 5 | `database/16-data-migration-strategy.md` | NOT STARTED |
| DG-33 | Booking lifecycle | Mermaid state diagram | TO-BE | Reviewed states, actors and exception transitions | 6 | `workflows/18-booking-lifecycle-design.md` | NOT STARTED |
| DG-34 | Payment lifecycle | Mermaid state diagram | TO-BE | Selected sandbox/direct semantics and failures | 6 | `workflows/19-payment-system-design.md` | NOT STARTED |
| DG-35 | Booking-payment interaction | Mermaid sequence/interaction | TO-BE | Agreement, approval and monetary-event coordination | 6 | `workflows/19-payment-system-design.md` | NOT STARTED |
| DG-36 | Payment sequence | Mermaid sequence | TO-BE | Initiate/hold/release/failure/idempotency | 6 | `workflows/19-payment-system-design.md` | NOT STARTED |
| DG-37 | Refund sequence | Mermaid sequence | TO-BE | Authorisation, outcomes, retries/reconciliation | 6 | `workflows/20-dispute-and-refund-design.md` | NOT STARTED |
| DG-38 | Dispute activity | UML activity or Mermaid flow | TO-BE | Evidence, actors, decisions and resolution | 6 | `workflows/20-dispute-and-refund-design.md` | NOT STARTED |
| DG-39 | Deployment diagram | UML deployment or appropriate Mermaid | TO-BE | Selected environments and deployment units | 8 | `infrastructure/26-infrastructure-and-deployment.md` | NOT STARTED |
| DG-40 | Infrastructure topology | Mermaid flowchart | TO-BE | Connectivity, persistence and operational ownership | 8 | `infrastructure/26-infrastructure-and-deployment.md` | NOT STARTED |
| DG-41 | Trust boundaries | Mermaid flowchart | TO-BE | Data/identity/privilege and provider boundaries | 8 | [security/24-security-architecture.md](security/24-security-architecture.md) | NOT STARTED |
| DG-42 | Personal-data lifecycle | Mermaid flowchart | TO-BE | Proposed category lifecycle, not an approved retention schedule | 8 | [D-25](security/25-personal-data-inventory.md) | PENDING REVIEW |
| DG-43 | Backup/recovery flow | Mermaid flowchart/sequence | TO-BE | Consistent protected copy and verified restoration | 8 | `infrastructure/27-backup-and-recovery.md` | NOT STARTED |
| DG-44 | Administration activity | UML activity or Mermaid flow | TO-BE | Conditional operational analysis and independent BR-08 duties; confirmed minimum pending | 3 | [D-08 workflows](analysis/08-business-workflows.md) | PENDING REVIEW |
| DG-45 | PWA architecture | C4/component or Mermaid flow | TO-BE | Candidate shell/draft/worker/online authority boundary; no selected application architecture | 4 | [D-32](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |
| DG-46 | Service worker lifecycle | Mermaid state/sequence | TO-BE | Proposed register/install/wait/activate/retire lifecycle; platform behaviour unverified | 3/4 | [D-32](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |
| DG-47 | Offline/online connectivity states | Mermaid state diagram | TO-BE | Offline/degraded/reconnected, stale state and online-only gates | 3 | [D-08 analysis](analysis/08-business-workflows.md); later technical detail in [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |
| DG-48 | Offline draft synchronisation | Mermaid sequence/state | TO-BE | Local draft, pending state, retry/acknowledgement and conflict ownership | 3/4/5/7 | [D-08 analysis](analysis/08-business-workflows.md); later technical detail in [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |
| DG-49 | Failed request recovery | Mermaid sequence | TO-BE | Unknown outcome, authentication/retry/status reconciliation and user action | 3/7 | [D-08 analysis](analysis/08-business-workflows.md); later technical detail in [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |
| DG-50 | Media upload and retry | Mermaid sequence | TO-BE | Resumption/progress/integrity/duplicate recovery detail extending DG-20 | 3/7 | [D-08 analysis](analysis/08-business-workflows.md); later technical detail in [architecture/36-media-management-design.md](architecture/36-media-management-design.md) | PENDING REVIEW |
| DG-51 | Media processing and delivery | Mermaid component/data flow | TO-BE | Candidate originals/derivatives/private-delivery/lifecycle responsibility view | 4/8 | [D-36](architecture/36-media-management-design.md) | PENDING REVIEW |
| DG-52 | Local Docker development environment | Mermaid deployment/topology | TO-BE | Candidate host/container mix, local DB/persistence/health; distinct from deployed DG-39/40 | 4/8 | [engineering/33-development-environment.md](engineering/33-development-environment.md) | NOT STARTED |
| DG-53 | TDD Red-Green-Refactor lifecycle | Mermaid activity/flow | TO-BE | Proposed TDD lifecycle, not adopted methodology | 9 | [D-28](quality-assurance/28-testing-strategy.md) | PENDING REVIEW |
| DG-54 | CI/CD quality gates | Mermaid pipeline/flow | TO-BE | Candidate local/CI quality gates preserving existing checks | 8/9 | [D-34](engineering/34-engineering-standards.md) | PENDING REVIEW |
| DG-55 | Application release and rollback | Mermaid activity/sequence | TO-BE | Proposed release/rollback/incident decisions, no executed release | 8/9 | [D-35](engineering/35-release-and-versioning-strategy.md) | PENDING REVIEW |
| DG-56 | Application update and cache invalidation | Mermaid sequence | TO-BE | Update notification, user activation, draft protection, caches and stale clients | 3/4/8 | [D-08 analysis](analysis/08-business-workflows.md); later technical detail in [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | PENDING REVIEW |

The dependency diagram remains the only diagram drawn in this roadmap. Existing D-07/D-08 contain28 analysis panels; the new documents add7 conditional/control/workflow panels without new DG IDs. Formal UML DG-11, selected target/data/deployment/recovery views and final Phase 6 lifecycle designs remain unproduced. DG-46 is now an unapproved proposal, not an implemented/verified worker or a completed Phase 3 review.

## 12. Documentation deliverables register

There are **36 numbered documents (D-01–D-36)** and **24 supporting entries (S-01–S-24)** = **60 artifacts**. **41 paths exist /19 explicit entry-gated paths remain uncreated**. This continuation creates 31 registered independent drafts/index; no other file type or unregistered deliverable is added. Eighteen ADRs are counted once within supporting entries. The index explains why each blocked path is not a broken link.

MANDATORY marks a brief-required milestone output; SUPPORTING marks a useful proposed document structure; CONDITIONAL content depends on scope/justified detail. These are deliverable categories, not new BR priorities. Major ADR coverage is mandatory; depth/topic applicability remains reviewed. Related numbered files may later be consolidated by approval if required coverage, stable IDs and links remain intact. No future path is created or linked as though it exists.

D-01 static authoring/review and D-02–D-09 existing authoring/statuses are unchanged. All 31 new independent drafts/index are overall PENDING REVIEW; D-24 is a baseline control draft with selected architecture/owner review still gated. The19 dependent documents are BLOCKED / NOT BEGUN and remain uncreated. A prepared ADR or engineering proposal is not an approved selection or implemented tool.

| ID | Document name | Relative path | Purpose | Phase | Priority/category | Required milestone | Status |
|---|---|---|---|---|---|---|---|
| D-01 | Existing System Audit | [audits/01-existing-system-audit.md](audits/01-existing-system-audit.md) | Verified static baseline, preliminary dispositions and limitations | 1 | MANDATORY | Gate 1 | COMPLETED |
| D-02 | Requirements Clarification | [requirements/02-requirements-clarification.md](requirements/02-requirements-clarification.md) | Authoring and initial internal consistency review COMPLETED; stakeholder clarification/technical evaluation/formal acceptance pending; assumptions remain proposed where unconfirmed | 2 | SUPPORTING | Gate 1 scope slice prepared; stakeholder and technical follow-up rolling | PENDING REVIEW |
| D-03 | Software Requirements Specification | [requirements/03-software-requirements-specification.md](requirements/03-software-requirements-specification.md) | v0.2 authoring/refinement complete; 323 requirements, 555 criteria, precise actors and corrected approval/priority provenance; formal review and target confirmation pending | 2 | SUPPORTING | Gate 1 Iteration 1 slice; rolling | PENDING REVIEW |
| D-04 | Business Rules | [requirements/04-business-rules.md](requirements/04-business-rules.md) | v0.2 authoring/refinement complete; 129 rule-specific outcomes/actors/triggers/violations and 14 tables/78 condition rows; formal policy/privacy/technical confirmation pending | 2 | SUPPORTING | Gate 1 relevant rules; financial detail end of Iteration 1 | PENDING REVIEW |
| D-05 | System Analysis | [analysis/05-system-analysis.md](analysis/05-system-analysis.md) |Actors, boundaries and interactions; v0.1 authored, AS-IS/requirements/conditional boundaries explicit; product/lead review pending | 3 | SUPPORTING | Gate 1 boundary input; rolling detail | PENDING REVIEW |
| D-06 | Use Case Specification | [analysis/06-use-case-specification.md](analysis/06-use-case-specification.md) |Workflow-specific normal and exception specifications; v0.1 authored, AS-IS/requirements/conditional boundaries explicit; product/lead review pending | 3 | SUPPORTING | Before dependent implementation; financial detail end of Iteration 1 | PENDING REVIEW |
| D-07 | Data Flow Diagrams | [analysis/07-data-flow-diagrams.md](analysis/07-data-flow-diagrams.md) |Balanced Levels 0/1 and selected Level 2 views; v0.1 authored, AS-IS/requirements/conditional boundaries explicit; product/lead review pending | 3 | SUPPORTING | Gate 1 material flows; rolling | PENDING REVIEW |
| D-08 | Business Workflows | [analysis/08-business-workflows.md](analysis/08-business-workflows.md) |Individual activity/sequence views and manual exceptions; v0.1 authored, AS-IS/requirements/conditional boundaries explicit; product/lead review pending | 3 | SUPPORTING | Before dependent implementation; financial detail end of Iteration 1 | PENDING REVIEW |
| D-09 | Gap Analysis | [analysis/09-gap-analysis.md](analysis/09-gap-analysis.md) |Functional, technical and operational gaps from baseline; v0.1 authored, AS-IS/requirements/conditional boundaries explicit; product/lead review pending | 3 | SUPPORTING | Gate 1 relevant gaps; rolling | PENDING REVIEW |
| D-10 | Architecture Evaluation | [architecture/10-architecture-evaluation.md](architecture/10-architecture-evaluation.md) | Criteria/options/trade-offs and migration/reuse evidence; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4 | SUPPORTING | Gate 1 | PENDING REVIEW |
| D-11 | Target System Architecture | `architecture/11-target-system-architecture.md` | Reviewed target narrative with context/container views | 4 | MANDATORY | Gate 1 | BLOCKED |
| D-12 | Component and Integration Design | `architecture/12-component-and-integration-design.md` | Responsibilities/dependencies/communication boundaries | 4 | SUPPORTING | Gate 1 material boundaries; rolling before implementation | BLOCKED |
| D-13 | Technology Stack | [architecture/13-technology-stack.md](architecture/13-technology-stack.md) | Independent lead evaluations and reviewed decision status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4 | SUPPORTING | Gate 1 major choices; rolling | PENDING REVIEW |
| D-14 | Database Design | `database/14-database-design.md` | Pilot conceptual/logical and justified physical model | 5 | MANDATORY | Gate 1 pilot model; end-of-Iteration-1 refinement | BLOCKED |
| D-15 | Data Dictionary | `database/15-data-dictionary.md` | Entity/field meanings, ownership/types/constraints | 5 | SUPPORTING | Gate 1 pilot model coverage; rolling | BLOCKED |
| D-16 | Data Migration Strategy | `database/16-data-migration-strategy.md` | Compatibility, validation, rollback and coordinated data/file changes | 5 | MANDATORY | Gate 1 plan; rolling before migrations | BLOCKED |
| D-17 | Analytics and Event Design | `database/17-analytics-and-event-design.md` | Candidate operational events and approved metric definitions | 5 | SUPPORTING; analytics scope conditional | Gate 1 event inputs; financial detail end of Iteration 1; analytics before dependent work | BLOCKED |
| D-18 | Booking Lifecycle Design | `workflows/18-booking-lifecycle-design.md` | Agreement/state/permission/timeout/exception design | 6 | MANDATORY | End of Iteration 1; Gate 1 boundary inputs | BLOCKED |
| D-19 | Payment System Design | `workflows/19-payment-system-design.md` | Sandbox/direct alternatives, event/idempotency/history design | 6 | MANDATORY | End of Iteration 1; Gate 1 data/API inputs | BLOCKED |
| D-20 | Dispute and Refund Design | `workflows/20-dispute-and-refund-design.md` | Resolution authority/evidence/refund lifecycle | 6 | MANDATORY | End of Iteration 1 | BLOCKED |
| D-21 | API Specification | `api/21-api-specification.md` | Retained/changed contracts with auth/schemas/validation | 7 | MANDATORY | Gate 1 Iteration 1 contracts; rolling before later implementation | BLOCKED |
| D-22 | Integration Specification | `integrations/22-integration-specification.md` | Provider boundaries/failures/retries and operations | 7 | SUPPORTING | Gate 1 required integrations; financial detail end of Iteration 1 | BLOCKED |
| D-23 | Error Catalogue | `api/23-error-catalogue.md` | Error/status mappings and consumer recovery semantics | 7 | SUPPORTING | Gate 1 Iteration 1 slice; rolling | BLOCKED |
| D-24 | Security Architecture | [security/24-security-architecture.md](security/24-security-architecture.md) | Auth/permissions/trust/secrets/encryption/audit requirements; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 8 | SUPPORTING | Gate 1 material controls; before dependent implementation | PENDING REVIEW |
| D-25 | Personal Data Inventory | [security/25-personal-data-inventory.md](security/25-personal-data-inventory.md) | Purposes/ownership/storage/access/retention/recipients and unknowns; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 8 | MANDATORY | Gate 1 | PENDING REVIEW |
| D-26 | Infrastructure and Deployment | `infrastructure/26-infrastructure-and-deployment.md` | Environments/topology/release/monitoring/cost requirements | 8 | SUPPORTING | Gate 1 feasibility/ADRs; before deployment implementation | BLOCKED |
| D-27 | Backup and Recovery | `infrastructure/27-backup-and-recovery.md` | Coordinated protected backups, ownership and restore evidence plan | 8 | SUPPORTING | Gate 1 recovery constraints; verified engineering evidence by Gate 2 | BLOCKED |
| D-28 | Testing Strategy | [quality-assurance/28-testing-strategy.md](quality-assurance/28-testing-strategy.md) | Layered acceptance/negative/device/privacy/restore expectations; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 9 | SUPPORTING | Gate 1 contract evidence expectations; rolling before implementation | PENDING REVIEW |
| D-29 | Requirements Traceability Matrix | [quality-assurance/29-requirements-traceability-matrix.md](quality-assurance/29-requirements-traceability-matrix.md) | BR/FR/AUD/ADR/design/test/result links; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 9 | SUPPORTING | Gate 1 initial mapping; rolling; Gate 2 evidence | PENDING REVIEW |
| D-30 | Implementation Roadmap | `planning/30-implementation-roadmap.md` | Engineering sequencing/ownership/contracts and migration checkpoints | 9 | SUPPORTING | Gate 1 handoff; rolling; no implementation in design phase | BLOCKED |
| D-31 | Risk Register | [planning/31-risk-register.md](planning/31-risk-register.md) | Owned design/implementation/operational risks with evidence gates; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 9 | SUPPORTING | Gate 1 critical/high risk treatment; rolling | PENDING REVIEW |
| S-01 | ADR-001 — Application Architecture | [architecture/adr/ADR-001-application-architecture.md](architecture/adr/ADR-001-application-architecture.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4 | MANDATORY major decision record; depth by scope | Gate 1 | PENDING REVIEW |
| S-02 | ADR-002 — Backend Framework | [architecture/adr/ADR-002-backend-framework.md](architecture/adr/ADR-002-backend-framework.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4 | MANDATORY major decision record; depth by scope | Gate 1 major technology boundary | PENDING REVIEW |
| S-03 | ADR-003 — Database Engine | [architecture/adr/ADR-003-database-engine.md](architecture/adr/ADR-003-database-engine.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5 | MANDATORY major decision record; depth by scope | Gate 1 pilot data/migration model | PENDING REVIEW |
| S-04 | ADR-004 — File Storage | [architecture/adr/ADR-004-file-storage.md](architecture/adr/ADR-004-file-storage.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/8 | MANDATORY major decision record; depth by scope | Gate 1 ownership/durability boundary | PENDING REVIEW |
| S-05 | ADR-005 — Payment Integration | [architecture/adr/ADR-005-payment-integration.md](architecture/adr/ADR-005-payment-integration.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/6/7 | MANDATORY major decision record; depth by scope | Gate 1 boundary/model assumptions; end of Iteration 1 detailed provider-and-model ADR | PENDING REVIEW |
| S-06 | ADR-006 — Identity Verification | [architecture/adr/ADR-006-identity-verification.md](architecture/adr/ADR-006-identity-verification.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/7/8 | MANDATORY major decision record; depth by scope | Gate 1 identity/privacy boundary | PENDING REVIEW |
| S-07 | ADR-007 — Notification Delivery | [architecture/adr/ADR-007-notification-delivery.md](architecture/adr/ADR-007-notification-delivery.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/7/8 | MANDATORY major decision record; depth by scope | Gate 1 essential-channel contract/feasibility | PENDING REVIEW |
| S-08 | ADR-008 — Background Processing | [architecture/adr/ADR-008-background-processing.md](architecture/adr/ADR-008-background-processing.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/8 | MANDATORY major decision record; depth by scope | Gate 1 justify required/deferred mechanism; details before affected implementation | PENDING REVIEW |
| S-09 | ADR-009 — Hosting and Environments | [architecture/adr/ADR-009-hosting-and-environments.md](architecture/adr/ADR-009-hosting-and-environments.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/8 | MANDATORY major decision record; depth by scope | Gate 1 material hosting/cost constraints | PENDING REVIEW |
| S-10 | ADR-010 — Authentication Strategy | [architecture/adr/ADR-010-authentication-strategy.md](architecture/adr/ADR-010-authentication-strategy.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/7/8 | MANDATORY major decision record; depth by scope | Gate 1 Iteration 1 auth/role boundaries | PENDING REVIEW |
| S-11 | ADR-011 — Observability | [architecture/adr/ADR-011-observability.md](architecture/adr/ADR-011-observability.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/8/9 | MANDATORY major decision record; depth by scope | Gate 1 observability requirements; detailed before affected deployment | PENDING REVIEW |
| S-12 | ADR-012 — Backup and Recovery | [architecture/adr/ADR-012-backup-and-recovery.md](architecture/adr/ADR-012-backup-and-recovery.md) | Context, options, trade-offs, review/approval and migration consequences; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/8/9 | MANDATORY major decision record; depth by scope | Gate 1 recovery constraints; tested procedure/evidence by Gate 2 | PENDING REVIEW |
| S-13 | OpenAPI contract source | `api/openapi.yaml` | Machine-readable contracts aligned with D-21/D-23 | 7 | SUPPORTING | Gate 1 Iteration 1 schema slice if adopted format; rolling contracts still mandatory | BLOCKED |
| S-14 | System Design documentation index | [README.md](README.md) | Navigation of System Design artifacts; not root README; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 10 | SUPPORTING | Gate 1 available-package index; rolling | PENDING REVIEW |
| S-15 | System Design presentation | `presentation/Rebook-System-Design-Presentation.pptx` | Milestone-appropriate technical/stakeholder explanation | 10 | SUPPORTING | Gate 1 checkpoint; later iterations/Gate 2 updates | BLOCKED |
| S-16 | Speaker notes | `presentation/speaker-notes.md` | Narrative/evidence/limitations and rehearsal notes | 10 | SUPPORTING | Gate 1 presentation checkpoint; rolling | BLOCKED |
| S-17 | Anticipated questions | `presentation/anticipated-questions.md` | Decision justifications, open questions and evidence links | 10 | SUPPORTING | Gate 1 presentation checkpoint; rolling | BLOCKED |
| S-18 | System Design Master Roadmap | `SYSTEM_DESIGN_ROADMAP.md` | Planning/coordination/progress tracking only | 0–10 | SUPPORTING | This assignment; maintain through Gate 2 | PENDING REVIEW |
| S-19 | ADR-013 — Progressive Web Application architecture | [architecture/adr/ADR-013-pwa-architecture.md](architecture/adr/ADR-013-pwa-architecture.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/7/8/9 | SUPPORTING; scope/decision pending | Gate 1 supporting scope/boundaries; detail before approved PWA implementation | PENDING REVIEW |
| S-20 | ADR-014 — Offline storage and synchronisation strategy | [architecture/adr/ADR-014-offline-storage-and-synchronisation.md](architecture/adr/ADR-014-offline-storage-and-synchronisation.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 3/4/5/6/7/8/9 | SUPPORTING; scope/decision pending | Gate 1 supporting eligibility/privacy; retry/consistency detail end of Iteration 1 where needed | PENDING REVIEW |
| S-21 | ADR-015 — Development environment and Docker strategy | [architecture/adr/ADR-015-development-environment-and-docker.md](architecture/adr/ADR-015-development-environment-and-docker.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/8/9 | SUPPORTING; scope/decision pending | Gate 1 supporting environment recommendation; detail before dependent onboarding | PENDING REVIEW |
| S-22 | ADR-016 — Testing methodology and TDD | [architecture/adr/ADR-016-testing-methodology-and-tdd.md](architecture/adr/ADR-016-testing-methodology-and-tdd.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/9 | SUPPORTING; scope/decision pending | Gate 1 supporting standards proposal; detail end of Iteration 1 appropriate to implementation schedule | PENDING REVIEW |
| S-23 | ADR-017 — Build automation and verification tooling | [architecture/adr/ADR-017-build-automation-and-verification.md](architecture/adr/ADR-017-build-automation-and-verification.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/8/9 | SUPPORTING; scope/decision pending | Gate 1 supporting approach; detail end of Iteration 1 before dependent engineering | PENDING REVIEW |
| S-24 | ADR-018 — Media processing and delivery strategy | [architecture/adr/ADR-018-media-processing-and-delivery.md](architecture/adr/ADR-018-media-processing-and-delivery.md) | Options/trade-offs, refinement-origin dependencies and recorded approval status; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/7/8/9 | SUPPORTING; scope/decision pending | Gate 1 supporting media/storage feasibility; rolling detail before media implementation | PENDING REVIEW |

### 12.1 Additional supporting design documents

All five numbered additions are supporting design priorities, not newly mandated Gate 1 deliverables. They may be consolidated later with preserved identifiers/coverage and approval. New ADR artifacts S-19–S-24 are counted once above, even though their decisions also appear in Section 8.

| ID | Document name | Relative path | Purpose | Associated phases | Priority/category | Relevant workstreams | Dependencies | Required milestone | Status |
|---|---|---|---|---|---|---|---|---|---|
| D-32 | PWA and Offline Design | [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | Proposed capabilities, eligibility, worker/cache/draft/sync/privacy/update and device limits; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 2/3/4/5/6/7/8/9 | SUPPORTING; pilot inclusion conditional | Frontend / Integration / Data / Cloud / QA / System Design | DEC-024/038–042; ADR-013/014; D-03/24/28 | Gate 1 supporting scope/boundaries; end of Iteration 1 needed retry detail; rolling before approved implementation | PENDING REVIEW |
| D-33 | Development Environment | [engineering/33-development-environment.md](engineering/33-development-environment.md) | Reproducible host/container setup, versions, services, troubleshooting and clean onboarding plan; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/5/8/9/10 | SUPPORTING | Cloud / Integration / Data / Frontend / QA / System Design; PM coordinates | DEC-043–045; ADR-003/015/017; existing npm/scripts/Dockerfile | Gate 1 supporting recommendation; detail before dependent onboarding | PENDING REVIEW |
| D-34 | Engineering Standards | [engineering/34-engineering-standards.md](engineering/34-engineering-standards.md) | Conventions/contribution/Git/TDD/tooling/Makefile/scripts/local-CI gates and maintenance responsibilities; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 4/8/9/10 | SUPPORTING | QA / all implementation leads / System Design; PM coordinates | DEC-046–048; ADR-016/017; Section 2.5 candidate reviews | Gate 1 supporting proposal; detail end of Iteration 1 appropriate to implementation schedule | PENDING REVIEW |
| D-35 | Release and Versioning Strategy | [engineering/35-release-and-versioning-strategy.md](engineering/35-release-and-versioning-strategy.md) | Changelog/version candidates, release approvals/compatibility/rollback/emergency procedures; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 7/8/9/10 | SUPPORTING | Cloud / QA / Integration / Data / Frontend / System Design; PM/product acceptance | DEC-025/031/049; ADR-013/014; D-26/27 | Rolling before first affected release; Gate 2 evidence | PENDING REVIEW |
| D-36 | Media Management Design | [architecture/36-media-management-design.md](architecture/36-media-management-design.md) | Realistic format/size/cost, protected originals/derivatives, uploads/recovery/delivery/lifecycle; v0.1 independent draft/navigation authored; relevant decisions, joint evaluation and acceptance pending | 2/3/4/5/7/8/9/10 | SUPPORTING; video/audio conditional | Frontend / Data / Integration / Cloud / QA / System Design; product scope | DEC-007/011/020/024/050; ADR-004/018; shared Vault/Hub/Marketplace | Gate 1 supporting media/storage feasibility; rolling detail before media implementation | PENDING REVIEW |

`README.md` in this register means the planned **System Design index** at `docs/system-design/README.md`; the repository's existing `README.md` is supporting evidence and is not authorised for editing. The presentation deck and its notes/questions are plans only. Candidate data entities, technology options and provider evaluation rows are not decisions or instructions to implement.

## 13. Gate readiness checklists

These are the **26 additional checkpoint tasks** included in the dashboard. Each has one stable checkbox definition; cross-references elsewhere do not create new tasks. All are NOT STARTED. Artifact readiness and review/approval are checked here separately from Phase 0/1 historical activity completion.

### Gate 1 — Design readiness

**Target:** 24 January 2027 target; PM confirmation required. **Status:** NOT STARTED.

**Responsibilities:** System Design coordinates; product owner/PM and elective leads review; privacy/operator owner reviews personal-data processing.

- [ ] SD-10-101 — Review and accept the existing-system audit plus preliminary component dispositions; authoring completion does not constitute team approval.
- [ ] SD-10-102 — Review the target architecture package against agreed pilot scope, NFRs and reuse/migration constraints.
- [ ] SD-10-103 — Review target C4 system context and container diagrams and distinguish them from the completed AS-IS audit views.
- [ ] SD-10-104 — Review the pilot data model and migration/rollback plan, including early agreement/financial-event and privacy assumptions.
- [ ] SD-10-105 — Review major ADRs with elective-lead contributions, approval status and unapproved technology choices clearly labelled.
- [ ] SD-10-106 — Review Iteration 1 API contracts with producers/consumers and resolve or explicitly scope material dependencies before implementation.
- [ ] SD-10-107 — Review the personal-data inventory, identity boundaries, retention questions and responsible privacy/operator authority.
- [ ] SD-10-108 — Record unresolved decisions, mandatory BR-08/BR-14 gates, conditional scope blockers and the PM's gate disposition; no silent approval.
- [ ] SD-10-109 — Present/rehearse the Gate 1 package and record feedback without waiting for all later detailed design.

Supporting review inputs for SD-10-102/104/105/108: use Section 5.1 PWA/offline/mobile/environment/database/engineering/media recommendations only as available and explicitly scoped. Do not count D-32–D-36 or ADR-013–ADR-018 as newly mandatory Gate 1 artifacts without formal confirmation.

### End of Iteration 1 — Financial and booking design readiness

**Target:** End of Iteration 1; calendar date PM to confirm. **Status:** NOT STARTED.

**Responsibilities:** Product owner/founders decide financial policy; System Design/Data/Integration/Frontend/QA jointly review; PM confirms acceptance.

- [ ] SD-06-101 — Review the detailed booking lifecycle, agreement snapshots, permissions, time windows and unsuccessful outcomes.
- [ ] SD-06-102 — Review the payment lifecycle and sandbox/direct-recording boundaries, failure and release behaviour.
- [ ] SD-06-103 — Review ADR-005 covering payment model and provider evaluation/decision status, with authorised approval recorded.
- [ ] SD-06-104 — Review refund and dispute design, financial consequences, evidence access and operational resolution ownership.
- [ ] SD-06-105 — Review payment-event, ordering, replay, idempotency and reconciliation requirements.
- [ ] SD-06-106 — Confirm agreement/financial data models and API/error contracts align with lifecycle decisions and preserve historical/simulation meaning.
- [ ] SD-06-107 — Record product, Data, Integration, Frontend and QA review outcomes and remaining blockers before dependent financial implementation proceeds.

Supporting end-of-Iteration-1 inputs for SD-06-101/102/105/106: SD-06-108–110 online-only/stale/duplicate rules, needed offline sync/retry contracts and proportionate SD-09-111–114/120/122 automation/test design. Mandatory detailed finance deliverables retain priority.

### Gate 2 — Pilot readiness

**Target:** 21 March 2027 target; PM confirmation required. **Status:** NOT STARTED.

**Responsibilities:** Implementation evidence owned by Integration, Frontend, Data and Cloud; QA assesses; product/PM/founders make pilot acceptance decision. System Design checks consistency and traceability.

- [ ] SD-09-101 — Obtain implementation and executed acceptance evidence for phone registration, contact verification, profiles/discovery and booking journeys (Integration/Frontend/Data; QA verifies).
- [ ] SD-09-102 — Obtain essential notification delivery/failure evidence and clear optional WhatsApp status (Integration/Cloud; QA verifies).
- [ ] SD-09-103 — Obtain sandbox payment initiation/hold/release/failure/refund and event/idempotency/reconciliation evidence under approved scope (Integration/Data; QA verifies).
- [ ] SD-09-104 — Obtain mandatory BR-08 no-show/non-approval/cancellation/expiry/dispute/refund resolution and operator-access evidence, regardless of BR-10 priority (Integration/Frontend/Data/operations; QA verifies).
- [ ] SD-09-105 — Obtain personal-data lifecycle/access/consent/export/deletion and identity-handling evidence under approved policy, independent of BR-09 priority (Data/Integration/Cloud/privacy owner; QA verifies).
- [ ] SD-09-106 — Obtain eligible review and stable earnings/export evidence with simulated versus genuine records separated (Data/Integration/Frontend; QA verifies).
- [ ] SD-09-107 — Obtain approved mobile/data/media, performance and accessibility acceptance evidence (Frontend/Integration/Cloud; QA verifies). Include approved PWA installation, offline fallback/startup, network/draft/upload recovery, update/storage/account cleanup and browser/device compatibility evidence; supporting proposals require approved scope first.
- [ ] SD-09-108 — Obtain actual environment/security/logging/alerting, backup/restore and migration/rollback evidence and support ownership (Cloud/Data/Integration; QA verifies). Include worker/cache/API/schema-compatible release/rollback, deployment smoke and operational readiness evidence.
- [ ] SD-09-109 — Review executed regression/contract/E2E results, unresolved defects/environment failures, traceability, CI/release checks and approved analytics evidence if required (QA with all implementation leads). Include agreed source-safe local/CI gates, reproducible fixtures, TDD/characterisation evidence where adopted and cached-client compatibility.
- [ ] SD-09-110 — Record remaining risks/decisions/deferred features, operator handoff and authorised pilot-readiness decision; documentation completion alone is insufficient (PM/product/founders with technical leads).

The Gate 2 checklist extensions obtain evidence only for approved PWA/media/engineering scope; they do not imply every browser feature or candidate tool is mandatory. Physical Android and installed/offline use require separately recorded evidence rather than responsive emulation alone.

Each checkpoint record must identify the artifact revision, reviewer/decision authority, actual evidence, outstanding conditions and whether acceptance was recorded. For Gate 2, request execution results (passed/failed/skipped/incomplete), actual environments and restore evidence; neither an authored test nor an architecture presentation is operational proof.

## 14. Audit finding to planned-task traceability

All 21 finding IDs and severities are inherited unchanged from the [audit risk register](audits/01-existing-system-audit.md#29-findings-and-risk-register). The rows link findings to **planned design/acceptance work**, not remediation already performed. INFORMATIONAL AUD-019 maps to preservation criteria. Deferred campaign/Academy/mentorship scope is not a deletion instruction or claim of an approved deferral.

| Finding | Baseline finding | Severity | BR / scope | Planned task references | Decision / deliverable dependencies | Review / evidence checkpoint |
|---|---|---|---|---|---|---|
| AUD-001 | Phone registration absent | HIGH | 01 | SD-02-010; SD-03-008; SD-07-006; SD-09-004 | DEC-010/037; D-03/08/21 | Gate 1 auth contracts; Gate 2 regular-user evidence |
| AUD-002 | Contact delivery blocks ordinary onboarding | CRITICAL | 01/05/12 | SD-04-010; SD-07-013; SD-07-016; SD-09-102 | DEC-010/036; ADR-007; D-22 | Gate 1 feasible essential delivery; Gate 2 executed evidence |
| AUD-003 | No unsuccessful booking resolution | CRITICAL | 05/08 | SD-03-017; SD-06-002; SD-06-009; SD-06-022; SD-09-104 | DEC-014–018; D-18/20 | Early Gate 1 scope/data; detailed end of Iteration 1; Gate 2 evidence |
| AUD-004 | No complete sandbox payment lifecycle | HIGH | 06 | SD-06-011; SD-06-012; SD-06-015; SD-07-014; SD-09-103 | DEC-001/018; ADR-005; D-19/21/22 | Gate 1 boundaries; end of Iteration 1 design; Gate 2 evidence |
| AUD-005 | Sensitive evidence lifecycle/claims incomplete | CRITICAL | 09/14 | SD-08-004; SD-08-009; SD-08-010; SD-08-012; SD-09-105 | DEC-003/004/024/030; ADR-006; D-25 | Gate 1 inventory; mandatory privacy gate before real collection |
| AUD-006 | Recovery not demonstrated | HIGH | 14/NFR | SD-08-020; SD-08-021; SD-08-022; SD-09-013; SD-09-108 | DEC-025/031; ADR-012; D-16/27/28 | Gate 1 constraints; verified restoration by Gate 2 |
| AUD-007 | Historical financial projections unstable | HIGH | 06/11 | SD-05-010; SD-06-017; SD-06-019; SD-06-020; SD-09-007 | DEC-001/002/019; D-14/17/19 | End of Iteration 1 financial/data review; Gate 2 evidence |
| AUD-008 | Campaign attribution/bonus state volatile | MEDIUM | 11/deferred | SD-02-023; SD-04-016; SD-05-001; SD-09-018 | DEC-007/009 and approved deferred scope; D-09/12/31 | Gate 1 exposure/dependency decision; later only if scope activates |
| AUD-009 | Admin operations/access incomplete | HIGH | 10/08 | SD-03-021; SD-06-009; SD-08-003; SD-09-104 | DEC-005/013/017/037; D-20/24 | Gate 1 minimum pending; BR-08 resolution independent; detailed end of Iteration 1 |
| AUD-010 | Related writes/uploads not fully coordinated | HIGH | 05/06/14 | SD-05-008; SD-05-009; SD-07-010; SD-09-006; SD-09-007 | ADR-003/005; D-14/16/21/28 | Gate 1 transaction/contract inputs; before dependent implementation/verification |
| AUD-011 | Product claims exceed actual services | MEDIUM | 06/11/14 | SD-02-023; SD-06-020; SD-10-003; SD-10-009 | DEC-001/019/029; D-04/19 and presentations | Every reviewed journey/presentation; evidence before Gate 2 exposure |
| AUD-012 | Mobile navigation/accessibility unverified | MEDIUM | 01/02/NFR | SD-02-018; SD-04-005; SD-09-011; SD-09-012; SD-09-107 | DEC-020/033; D-03/28 | Targets at requirements review; executed evidence before Gate 2 |
| AUD-013 | Hosting cost/location unapproved | MEDIUM | 14/cost | SD-04-014; SD-08-016; SD-08-023; SD-09-108 | DEC-011/025/030/032; ADR-009 | Gate 1 feasibility; before spend/provisioning |
| AUD-014 | Documentation contradictions | LOW | All | SD-02-023; SD-10-001; SD-10-003; SD-10-017 | DEC-007–009/035; D-02/09 and S-14 | Reconcile through approved scope; Gate 1/rolling reviews |
| AUD-015 | Acceptance evidence incomplete | MEDIUM | All | SD-09-001; SD-09-014; SD-09-019; SD-09-109 | DEC-033/035; D-28/29 | Gate 1 testability; Gate 2 execution evidence |
| AUD-016 | Direct-booking agreement snapshot incomplete | HIGH | 05/11 | SD-06-004; SD-05-010; SD-07-004; SD-09-006 | DEC-028; D-14/18/21 | Gate 1 data/API snapshot inputs; end of Iteration 1 detail |
| AUD-017 | Media/data-light fit unvalidated | MEDIUM | 01/02 | SD-02-019; SD-07-012; SD-09-011; SD-09-107 | DEC-020/033; D-03/21/28 | Before upload contract/implementation; Gate 2 device/media evidence |
| AUD-018 | Pilot analytics absent | MEDIUM | 13 | SD-02-019; SD-05-014; SD-09-014; SD-09-109 | DEC-006/023; D-17/29 | Scope/definitions at Gate 1; later evidence if confirmed required |
| AUD-019 | Reusable modular/honesty foundations | INFORMATIONAL | Multiple | SD-04-002; SD-04-016; SD-09-015; SD-10-010 | D-10/12/28; no rewrite assumed | Gate 1 options/reuse; protect behaviour during implementation |
| AUD-020 | Excluded features lack full isolation switches | MEDIUM | Scope | SD-02-005; SD-04-016; SD-05-001; SD-10-003 | DEC-007/008/009; D-04/12/14 | Gate 1 exposure boundaries; preserve shared dependencies |
| AUD-021 | AI sharing/cost/approval semantics open | MEDIUM | 04/14 | SD-04-012; SD-07-015; SD-08-013; SD-09-009 | DEC-008/029/030; D-22/24/25 | Gate 1 optional processing boundaries; before AI/provider enablement |

AUD-005 remains CRITICAL under mandatory BR-14 irrespective of identity priority/provider choice. AUD-009 remains HIGH: confirmed BR-08 operational resolution gaps are independent of pending BR-10 priority/dashboard minimum. Record selected-model-specific blockers as conditional, not as decisions already approved. Mapping a finding is not closure: resolution/defer status requires reviewed design and, where applicable, implementation/runtime evidence.

## 15. Business requirement planning coverage

This is a planning index of the audit baseline, not newly written functional requirements or acceptance criteria. Phase 2 will assign/decompose FR groups and define detailed behaviour after explicit authorisation.

| BR | Requirement / confirmed priority | Corrected audit classification | Planned design/validation tasks | Pending decisions / independent constraints |
|---|---|---|---|---|
| BR-01 | Phone registration — MUST | NOT IMPLEMENTED | SD-02-010; SD-03-008; SD-07-006; SD-09-004/011; SD-09-101 | DEC-010/037; mobile/data acceptance still unverified |
| BR-02 | Profile, portfolio, services, prices, areas — MUST | PARTIALLY IMPLEMENTED | SD-02-013/020; SD-03-011; SD-07-012; SD-09-011 | DEC-007/020/026/027; shared Vault dependencies |
| BR-03 | Describe job/discover by service and area — MUST | IMPLEMENTED | SD-03-010; SD-04-005; SD-07-009; SD-09-004 | DEC-009/022/026; source implementation is not runtime acceptance |
| BR-04 | Explainable creative recommendations — MUST | IMPLEMENTED | SD-03-010; SD-04-012; SD-07-015; SD-09-004 | DEC-008/029; deterministic fallback and human choice |
| BR-05 | Booking requests/accept/decline/confirmation/notifications — MUST | PARTIALLY IMPLEMENTED | SD-06-002/003/006; SD-07-018; SD-09-006; SD-09-104 | DEC-014/015/028/036; essential delivery independent of WhatsApp |
| BR-06 | Sandbox held payment, release/refund/failure — MUST | SIMULATED | SD-05-011; SD-06-011–018; SD-07-014; SD-09-103 | DEC-001/002/018; provider/model ADR end of Iteration 1; live processing excluded |
| BR-07 | Eligible completed-booking reviews — MUST | IMPLEMENTED | SD-02-021; SD-06-003; SD-09-006; SD-09-106 | Review eligibility after exception outcomes requires approved rules; no paid-proof assumed |
| BR-08 | No-show/non-approval/cancellation/expiry/dispute/refund — MUST | NOT IMPLEMENTED | SD-03-017–019; SD-06-007–009/015/022; SD-09-104 | DEC-014–018; **mandatory independently of BR-10 priority** |
| BR-09 | Identity verification — SHOULD; proposed MUST unconfirmed | PARTIALLY IMPLEMENTED | SD-02-020; SD-08-004/009/012; SD-09-105 | DEC-003/004; external versus approved manual handling pending; BR-14 remains mandatory |
| BR-10 | Administration — SHOULD; proposed basic MUST unconfirmed | PARTIALLY IMPLEMENTED | SD-03-021; SD-06-009; SD-08-003; SD-09-104 | DEC-005/013/017/037; chosen dashboard minimum conditional, BR-08 resolution independent |
| BR-11 | Shareable/exportable completed paid work — SHOULD | PARTIALLY IMPLEMENTED | SD-05-010; SD-06-019/020; SD-09-007; SD-09-106 | DEC-001/002/019; simulation must never masquerade as genuine income |
| BR-12 | WhatsApp notifications — COULD | NOT IMPLEMENTED | SD-04-010; SD-07-013/016; SD-09-002; SD-09-102 | DEC-010/036; SMS/email abstraction INTERFACE ONLY, development logging exists, operational delivery NOT IMPLEMENTED |
| BR-13 | Pilot analytics — COULD; proposed SHOULD unconfirmed | DOCUMENTED ONLY | SD-02-019; SD-05-014; SD-09-014/109 | DEC-006/023; define metrics/seed exclusions before asserting measurement |
| BR-14 | Personal-information protection — MUST / CONSTRAINT | PARTIALLY IMPLEMENTED | SD-05-015; SD-08-009–014; SD-09-009/105/108 | DEC-024/030/031; mandatory regardless of BR-09; technical readiness is not legal certification |

The individual audit statuses reconcile to **14**: IMPLEMENTED 3, PARTIALLY IMPLEMENTED 6, SIMULATED 1, INTERFACE ONLY 0, DOCUMENTED ONLY 1, NOT IMPLEMENTED 3, NOT VERIFIED 0 overall. Unverified sub-behaviours are still explicitly tracked; an IMPLEMENTED source classification does not establish pilot acceptance.


### 15.1 Planned requirement namespaces and refinement traceability

These are **namespace/planning mappings only**, not approved requirements or a Phase 2 specification. BR-01–BR-14 and their audit classifications above are unchanged; no additional business requirement identifier is introduced. Origin for every row below is the **version 0.2 clarification/refinement input**. AUD references identify related pre-existing evidence, not newly discovered findings. Existing Section 14 mappings remain preserved.

| Planned namespace | Coverage to refine | Related existing BRs / audit evidence | Planned design tasks | ADR / deliverable links | Future validation task |
|---|---|---|---|---|---|
| FR-PWA | Install, manifest/icons/shortcuts/standalone, worker/lifecycle, update control and optional push | BR-01 mobile objective; AUD-012/015; no approved BR amendment | SD-02-025; SD-04-025–035/039–046 | ADR-013; D-03/32 | SD-09-119; scope via DEC-038/040/042 |
| FR-OFFLINE | Eligibility, draft/retry/sync/recovery and stale-data/online-only boundaries | BR-01/05/06/14; AUD-003/007/010/012/016 | SD-02-026; SD-03-025–030; SD-04-036–044/047; SD-05-024/025; SD-06-108–110; SD-07-020/021 | ADR-014; D-03/18/19/21/32 | SD-09-120; DEC-039/041 |
| FR-MEDIA | Private originals/public derivatives, delivery, upload recovery/integrity/limits and lifecycle | BR-02/05/11/14; AUD-005/006/017/020 | SD-02-031; SD-04-038/050; SD-05-026/027; SD-07-022; SD-08-030 | ADR-004/018; D-03/21/25/36 | SD-09-121/107; DEC-007/020/050 |
| NFR-PERF | Load/revisit/bundle/image/data/offline-start/reconnect/update budgets and low-memory behaviour | BR-01/02; AUD-012/017 | SD-02-028; SD-04-032/033/044/045 | ADR-013/018; D-03/28/32/36 | SD-09-010/119; no numeric target approved |
| NFR-PRIV | Sensitive-cache exclusions, shared devices, account cleanup, retention and log minimisation | Mandatory BR-14; AUD-005/015/021 | SD-02-027; SD-05-027; SD-08-007/028; extended SD-08-019 | ADR-010/011/014; D-24/25/32 | SD-09-009/105/120/123; DEC-024 |
| NFR-ACCESS | Accessible offline/status/update/install guidance and low-cost mobile journeys | BR-01/02; AUD-012 | SD-02-028; SD-04-034/035/042/045 | ADR-013; D-03/28/32 | SD-09-012/119; WCAG objective remains subject to verification |
| NFR-RELIABILITY | Duplicate/conflict handling, durable-authority boundaries, unknown outcomes, recovery/observability | BR-05/06/08/14; AUD-003/006/007/010/016 | SD-05-024/025; SD-06-108–110; SD-07-020/021; SD-08-019/031 | ADR-008/011/012/014; D-19/26/27/32/35 | SD-09-006/007/013/120/123 |
| NFR-LOC | ZAR cents/rounding, local time/phone/date/area and accessible language scope | BR-01/02/03/06/11; AUD-001/007/016/017 context | SD-02-030; SD-06-014; SD-07-005 | ADR-003/005 where representation matters; D-03/04/15/21 | SD-09-002/007/011; DEC-051; multilingual remains conditional |
| ER-DEV | OS/runtime/package/lock/container/database/dev-service/onboarding consistency | AUD-013/015/019; supporting engineering need | SD-02-029; SD-04-048; SD-05-023; SD-08-026; SD-09-118 | ADR-003/015; D-33 | SD-09-118/122; DEC-043–045 |
| ER-AUTO | Makefile/scripts/prerequisites/source-safe local/CI verification | AUD-015/019; new automation need | SD-04-049; SD-08-029; SD-09-113/114/122 | ADR-017; D-33/34 | SD-09-122/109; DEC-047 |
| ER-TEST | TDD/characterisation/layered evidence, isolation/concurrency/mobile/operations | All relevant BRs; AUD-015 plus existing domain risks | SD-09-001–013/111/112/119–123 | ADR-016; D-28/29/34 | SD-09-101–110 when authorised; DEC-046 |
| ER-GIT | Branch/commit/PR/review/protection/merge/ownership conventions | AUD-014/015 context; new engineering need | SD-09-115/116; SD-10-111 | ADR-017 where automation applies; D-34 | SD-09-015/122; DEC-048 |
| ER-RELEASE | Changelog/version/approval/compatibility/flags/rollback/emergency handoff | AUD-006/007/013/015; new cached-client concern | SD-07-021; SD-08-031; SD-09-117; SD-10-111/114 | ADR-009/012/013/014; D-26/27/35 | SD-09-108/109/123; DEC-049 |
| ER-DOC | Contribution/onboarding/security/change/release documentation, conventions and handover | AUD-014/015; new engineering documentation need | SD-09-114/115/118; SD-10-110–114 | D-33–D-36; S-14; ADR-017 | SD-10-003/004/114; DEC-047/048 |

D-03/D-04 now hold the authoritative detailed requirements/criteria/rules, with pending parameters and review unchanged; D-29 links all 323 requirements/555 criteria to available design and future verification. This namespace/planning index approves no new scope. Documentation/research/manual decisions require appropriate review evidence rather than contrived automated tests.


## 16. Risks, assumptions and dependency tracking

### 16.1 Planning risks

These risks consolidate the audit and supplied constraints without changing AUD severities. [D-31](planning/31-risk-register.md) now drafts monitoring triggers, proposed treatment, responsibility routes and required closure evidence. Rows are PENDING REVIEW; no mitigation execution, accepted residual risk or remediation architecture is approved.

| Risk ID | Risk / basis | Consequence | Planned treatment tasks / decision | Coordination owner to confirm | Treatment status |
|---|---|---|---|---|---|
| RSK-01 | Outstanding policy/budget/lead choices delay Gate 1 slices | Unreviewable data/API/architecture assumptions | SD-02-002–009/024; DEC-001–013/034/035; explicit gate disposition | PM / product owner / System Design | PENDING REVIEW |
| RSK-02 | Part-time capacity and assessment weeks unconfirmed | Logical phase plan mistaken for committed dates | SD-02-006; SD-09-016/017; DEC-034 | PM / technical leads | PENDING REVIEW |
| RSK-03 | Core onboarding and exception/financial gaps AUD-001–004 | Design or demo omits mandatory journeys | SD-03-008/017–019; SD-06-002–022; SD-09-101–104 | Integration / Frontend / Data / QA | PENDING REVIEW |
| RSK-04 | Sensitive evidence/consent/lifecycle gaps AUD-005 | Personal data collected before controls/authority settled | SD-08-009–014; SD-09-105; DEC-003/024/030 | Privacy/operator owner / Data / Cloud | PENDING REVIEW |
| RSK-05 | Unstable financial history/coordination AUD-007/010/016 | Inconsistent agreement/earnings and duplicate processing | SD-05-008–010; SD-06-017–020; SD-09-007 | Data / Integration / QA | PENDING REVIEW |
| RSK-06 | Recovery/cost/environment evidence AUD-006/013 absent | Pilot cannot recover or sustain hosting | SD-08-016/020–023; SD-09-108; DEC-011/025/031/032 | Cloud / Data / founders | PENDING REVIEW |
| RSK-07 | Required operations confused with pending dashboard priority AUD-009 | BR-08 duties deferred without support | SD-03-021; SD-06-009; DEC-005/013/017 | Product / operations / System Design | PENDING REVIEW |
| RSK-08 | Demo claims/test presence mistaken for operation AUD-011/015 | False readiness or genuine-income claims | SD-06-020; SD-09-014/019; SD-10-003/009 | QA / Frontend / System Design | PENDING REVIEW |
| RSK-09 | Media/mobile/accessibility assumptions AUD-012/017 | Target users cannot complete pilot tasks | SD-09-010–012; DEC-020/033 | Frontend / QA / Integration | PENDING REVIEW |
| RSK-10 | Stale docs/optional-feature coupling AUD-008/014/020 | Scope drift, broken shared dependencies, duplicate documentation | SD-02-023; SD-04-016; SD-05-001; SD-10-001/003 | System Design / PM / Data | PENDING REVIEW |
| RSK-11 | AI data/cost/human-approval ambiguity AUD-021 | Unapproved processing/spend or overstated AI output | SD-04-012; SD-07-015; SD-08-013; DEC-008/029/030 | Product/privacy / Integration / Cloud | PENDING REVIEW |
| RSK-12 | Analytics/decision definitions AUD-018 unresolved | Pilot evidence cannot answer intended questions | SD-05-014; SD-09-014/109; DEC-006/023 | Product / PM / Data | PENDING REVIEW |
| RSK-13 | Refinement-origin: shared-device/offline sensitive data persists beyond logout/retention | Privacy exposure even if BR-09 is not elevated | SD-02-027; SD-05-027; SD-08-028; DEC-024 | Privacy owner / Frontend / Data / QA | PENDING REVIEW |
| RSK-14 | Refinement-origin: reconnect/retry/stale clients duplicate or misconfirm transactions | Inconsistent bookings/financial history and unsafe user claims | SD-05-024/025; SD-06-108–110; SD-07-020/021; SD-09-120 | Integration / Data / Frontend / QA | PENDING REVIEW |
| RSK-15 | Refinement-origin: PWA/sync/push/storage support and physical device access unverified | Unusable installed/offline path or overstated availability/durability | SD-04-039–046; SD-09-119; DEC-038–042 | Frontend / QA / product / Cloud | PENDING REVIEW |
| RSK-16 | Refinement-origin: PostgreSQL implementation, Docker and tooling expansion consume student capacity or cost | Onboarding/migration delays and unnecessary Gate 1 dependencies | SD-04-048/049; SD-05-023; DEC-043–045; document approved engine rationale, migration impact and code reuse | PM / Data / Integration / Cloud | PENDING REVIEW |
| RSK-17 | Refinement-origin: source-mutating verification or mixed-version release failure | Unexpected changes, inconsistent local/CI evidence or broken cached clients | SD-09-113/114/117/122; SD-08-029/031; DEC-047–049 | QA / Cloud / Integration / Frontend | PENDING REVIEW |
| RSK-18 | Refinement-origin: realistic media exceeds current image/quota/bandwidth assumptions | Upload failure, storage loss/cost or unaffordable video/audio commitments | SD-02-031; SD-04-050; SD-08-030; SD-09-121; DEC-011/020/050 | Product / Frontend / Cloud / Integration / Data | PENDING REVIEW |
| RSK-19 | Refinement-origin: supporting scope mistaken for mandatory gate approval | Gate 1 delayed or BR priorities silently expanded | SD-02-032; SD-10-008/108; DEC-034/035/038 | PM / product / System Design | PENDING REVIEW |

### 16.2 Assumptions requiring validation

| Assumption ID | Supplied assumption / unknown | Validation responsibility | Affected tasks / decision | Status |
|---|---|---|---|---|
| ASM-01 | Approximately 11 part-time developers and nine workstreams; detailed capacity/other streams unspecified | PM / technical leads | SD-02-006/007; DEC-034 | PENDING REVIEW |
| ASM-02 | Pilot is one township, initially tens of users; actual cohort/eligibility/geography not confirmed | Product owner / PM | SD-02-005/010; DEC-021/022/026 | PENDING DECISION |
| ASM-03 | Brief milestone dates remain planning targets; assessment-week/iteration calendar unknown | PM | SD-02-006; DEC-034 | PENDING REVIEW |
| ASM-04 | Near-zero budget/free tiers may support approved operations; pricing/limits not verified | Founders / Cloud | SD-08-016/023; DEC-010/011 | PENDING DECISION |
| ASM-05 | README hosting statements do not prove deployed resources or OAuth/configuration correctness | Cloud / Integration | SD-08-015/016; DEC-032 | PENDING REVIEW |
| ASM-06 | Existing components are reusable candidates; preliminary dispositions are not approved rewrite/refactor orders | Elective leads / System Design | SD-04-002/016; Gate 1 review | PENDING REVIEW |
| ASM-07 | Existing test sources may pass, but no current execution evidence exists in Phase 1 | QA | SD-09-001/020; DEC-033 | PENDING REVIEW |
| ASM-08 | External identity adoption, manual acceptability and BR-09/10/13 elevations remain unanswered | Product / privacy / PM | SD-02-005/010; DEC-003–006/013 | PENDING DECISION |
| ASM-09 | Responsible operator, retention and cross-border/third-party arrangements are not established by demo terms | Founders / privacy/operator owner | SD-08-009–013; DEC-024/030 | PENDING DECISION |
| ASM-10 | Actual retained datasets, file integrity and recovery state are not established by fictional seed source | Data / Cloud / QA | SD-05-017/019; SD-09-013; DEC-031/033 | PENDING REVIEW |
| ASM-11 | PWA is proposed; installation/offline acceptance scope and browser support are not approved | Product owner / Frontend / QA | SD-02-025–028; DEC-038–042 | PENDING DECISION |
| ASM-12 | Physical Android/browser/OS access and standalone testing independent of developer USB/network remain to be arranged | QA / PM / Frontend | SD-09-119; DEC-033/040 | PENDING DECISION |
| ASM-13 | PostgreSQL target engine confirmed in D-02 DEC-044 on 15 December 2026; SQLite remains AS-IS. Docker-local, provider/access/version/migration/CI/recovery assumptions still require evaluation | Data / Integration / Cloud / PM | SD-05-023; ADR-003; DEC-044 | PENDING TECHNICAL EVALUATION |
| ASM-14 | Developer Windows/WSL/Linux constraints and host/container/package-manager support are not confirmed | All technical leads / PM | SD-04-048; SD-09-118; DEC-043/045 | PENDING DECISION |
| ASM-15 | TDD, Makefile, engineering/Git and release conventions have not been formally adopted | QA / technical leads / PM | SD-09-111–118/122; DEC-046–049 | PENDING DECISION |
| ASM-16 | Affordable video/audio hosting, resumable upload support and realistic media quotas remain unverified | Product / Cloud / Frontend / Integration | SD-04-050; SD-08-030; DEC-011/020/050 | PENDING DECISION |
| ASM-17 | Pilot localisation baseline is to be refined; additional languages are not approved | Product / Frontend / Data / QA | SD-02-030; DEC-051 | PENDING DECISION |

No assumption becomes approved through repetition in a diagram or presentation. Record actual evidence/decision and update dependent artifacts when validated.

### 16.3 Dependency watchlist and blocked-task handling

Phase 2.1 preparation is IN PROGRESS/partly completed as assessed above; no task is currently recorded as BLOCKED. D-02 question/register preparation and internal review do not resolve approval or technical dependencies. The rows below identify potential blocking conditions for affected baselines/reviews; separately authorised drafting can progress using explicit assumptions.

| Dependency watch | Tasks whose baseline/review may be blocked | Pending input | Decision/review owner | Required treatment |
|---|---|---|---|---|
| Identity/privacy scope | SD-08-004/012; SD-07-013; Gate 1 inventory review | DEC-003/004/024/030 | Product/privacy, Integration/Data/Cloud | Preserve BR-14 obligations; do not assume provider or indefinite evidence acceptance |
| Financial model/policy | SD-06-011/014/015/019/023; SD-07-014 | DEC-001/002/014–019 | Product/founders with Integration/Data | Early candidate events/interfaces allowed; final amounts/provider/model not approved by assumption |
| Essential contact delivery/budget | SD-04-010; SD-07-013/016 | DEC-010/036 | Founders/product / Integration/Cloud | Keep operational delivery distinct from logging and optional WhatsApp |
| Administration/operations | SD-03-021; SD-08-003; SD-06-009 | DEC-005/013/017/037 | Product/operations / PM | Separate BR-08 resolution duty from dashboard scope decision |
| Data/architecture/host consequences | SD-04-008; SD-05-004/023; SD-08-016/023; major ADR reviews | PostgreSQL engine approved via DEC-044; remaining lead evaluations, DEC-011/025/031/035/044 | Elective leads / founders / PM | Document rationale/compatibility/migration and evaluate access/hosting/operations; no spend/provisioning or completed architecture inferred |
| Runtime acceptance | SD-09-101–110 | Implemented features, authorised environment and actual test/restore/provider evidence | Implementation leads / QA / Cloud / PM | Design documents cannot substitute for execution; report pass/fail/skipped/incomplete honestly |
| PWA/offline scope and privacy | SD-04-025–047; SD-05-024/025; SD-06-108–110 | DEC-024/038–042 | Product/privacy / Frontend / Data / Integration / QA | Agree pilot eligibility and safe recovery; retain mandatory online authority regardless of installation scope |
| Development and database consequences | SD-04-048/049; SD-05-023; SD-08-026; SD-09-118 | DEC-043–045; ADR-003/015; engine selection confirmed | Technical leads / PM; founders only for expenditure | Preserve AS-IS npm/SQLite evidence while planning approved PostgreSQL compatibility/migration and host/container/CI workflow; no container/ORM/migration approval inferred |
| Engineering quality and release | SD-09-111–118/122; SD-08-029/031 | DEC-046–049; ADR-016/017 | QA / implementation leads / Cloud / PM | Source-safe verification, isolated fixtures and reviewed ownership; preserve current CI |
| Media recovery/cost and regional scope | SD-04-050; SD-07-022; SD-08-030; SD-02-030 | DEC-011/020/024/050/051 | Product / Frontend / Data / Integration / Cloud | No affordable video/audio/multilingual commitment without scope/cost review |

D-02 now centralises prepared dependencies and the 15/13/22 review routes (Section 9.2 above). Additional P0 scope/privacy/ops/agreement/notification/recovery decisions outside the initial meeting shortlist remain visible there and in the existing gate structure; no extra gate outputs are introduced. SRS drafting may proceed with confirmed BRs, approved engine and explicitly provisional recommendations/assumptions, but finalisation cannot silently bypass decisions.

When a task actually becomes BLOCKED, annotate its stable ID, unmet input/DEC, responsible owner, impact on milestone and next review point here; leave its checkbox unchecked. Do not invent a fallback product decision to unblock it. PM/product disposition is required if a mandatory milestone cannot be met.

## 17. Completion criteria and review evidence

### 17.1 Design completion versus approval

A task is checked when its defined activity has evidence. An authored draft can therefore be complete while artifact review is PENDING REVIEW; a stakeholder decision is not approved until the authority/evidence is recorded. Maintain activity status, artifact status and approval evidence separately. Phases 0/1 remain completed historical work even while review/verification is outstanding.

| Evidence record | Required content for later maintenance |
|---|---|
| Task | SD ID, current status, owner role confirmed by PM, output/evidence reference, actual completion date if completed |
| Artifact review | D/S ID and revision, reviewer(s), review date, comments/resolution and approval status/evidence |
| Decision | DEC/ADR ID, authorised response, rationale, effective scope, approvals, affected requirements/contracts/tasks |
| Finding/risk | AUD/RSK ID, reviewed treatment or approved deferral, residual impact and verification requirements |
| Verification | Actual build/environment/commit, test or drill, passed/failed/skipped/incomplete outcomes, defects and limits |

### 17.2 Milestone and overall completion

Gate 1 requires the seven mandatory output areas reviewed at the appropriate level, plus explicit disposition of unresolved dependencies; merely creating filenames or copying the audit diagrams is insufficient. D-02 authoring/internal review and D-03/D-04 draft authoring/Codex cross-validation are complete, not stakeholder acceptance or independent human review. D-03/D-04 preserve all fourteen BRs, rules/decisions and pending parameters; their review and final testability remain open. Use D-02's pending P0 boundaries, including the twelve outside the initial shortlist in Section 9.2; PostgreSQL engine is known but ADR/model/migration/hosting work remains pending. End of Iteration 1 requires detailed booking/financial/exception design and payment-model/provider ADR with event/idempotency requirements. Rolling architecture/contract review precedes dependent implementation.

Gate 2 requires actual pilot implementation, operational/privacy/financial/exception and recovery evidence, approved scope/accepted risks and responsible operations ownership. QA reports verification outcomes; product/PM/founders make the authorised readiness decision. System Design checks consistency, documents unresolved conditions and presents the evidence. Completing all design checkboxes does not automatically change the audit's NOT READY FOR PILOT conclusion.

For the refinement, supporting Gate 1 proposals must record scope/decision status, while end-of-Iteration-1 design must preserve authoritative online finance, retry/idempotency and stale-client consistency. Before affected implementation/release, reviewed D-32–D-36/ADR-013–ADR-018 slices and engineering/environment owners must exist as applicable. Gate 2 requires executed mobile/PWA/offline/media/CI/restore/deployment/rollback evidence under approved scope; browser limitations and deferred options must remain explicit.

The earlier Phase 3 authoring evidence remains intact, including its three pending checkpoints. This continuation is complete only after 31 registered independent documents/index are present,19 gated paths remain uncreated, new checks have exact evidence, all 338 definitions/prior checks and D-01–D-09/user changes are preserved, references/counts agree and repository/index verification is complete. It does not finish any phase's acceptance or create target/data/API/implementation/presentation placeholders.

## 18. Roadmap maintenance rules

1. Update task checkboxes only after supporting evidence exists; no generated percentage or assumed acceptance.
2. Preserve stable SD task identifiers. Never reuse deleted/cancelled IDs; retain a historical entry/alias and reason when scope changes.
3. Record approved scope changes with authority, date, rationale and effects on milestones/BR/FR/ADR/contracts; request approval before expansion.
4. Track actually BLOCKED tasks separately with decision/input owner and milestone impact; future pending dependencies alone do not mean work has begun.
5. Record outstanding decisions without inventing answers or treating silence/elapsed time as approval.
6. Keep deliverable status aligned with actual files and review state; use relative links only once artifacts exist.
7. Update DEC and ADR registers when actual decisions are made, preserving context/options/trade-offs and approval evidence.
8. Maintain audit finding → BR/FR → workflow/ADR/design → contract/data → planned validation → execution-result traceability.
9. Keep application implementation/testing/release progress separate from System Design authoring and review progress.
10. Preserve completed historical milestones/activities and their evidence. Reopening a decision or requiring new verification does not erase completed static work.
11. Require explicit authorisation before creating additional deliverables in future tasks; this roadmap authorises neither future files nor code, migrations, tests, spending or production access. AGENTS.md is explicitly excluded from planned engineering additions.
12. Recalculate checkbox/register counts after changes; update milestone slices with PM-confirmed dates/capacity and disclose assessment-week effects.
13. Keep lead technology/operational responsibilities and founder spending approval explicit; no unilateral provider/framework/engine/architecture adoption.
14. Before a presentation, check AS-IS/TO-BE, simulated/genuine, implemented/planned, and completed/approved distinctions across narrative and diagrams.
15. Consolidate documents/views only by approved change that preserves mandatory coverage, stable IDs/aliases and working navigation. Do not generate future directories pre-emptively.
16. Distinguish versioned historical counts from current dashboard totals; append new IDs above the highest existing phase/registry ID, including milestone check IDs.
17. Treat PWA/offline, Docker, TDD/tooling and remaining PostgreSQL technical choices as proposals until scope/authority decisions are recorded. PostgreSQL engine selection alone is confirmed through D-02 DEC-044. Do not amend business requirements or mark engineering practices/migration implemented through roadmap edits.
18. Keep source-mutating commands, database/service setup and operational backup/restore separate from ordinary verification; preserve local/CI parity and explicit command effects.

## 19. Change history and roadmap validation

### 19.1 Change history

| Version | Date | Change | Review / approval |
|---|---|---|---|
| 0.1 | 15 December 2026 | Initial master roadmap based on supplied context and complete corrected Phase 1 audit; planned tasks/registers and milestone dependencies only | PENDING REVIEW; no stakeholder approval recorded |
| 0.2 | 15 December 2026 (Africa/Johannesburg) | Refinement planning for PWA/offline synchronisation, development standardisation, engineering/contribution standards, TDD, build/verification automation, release management, media, localisation, six additional ADRs and operational readiness. Preserved all original IDs, completed history, milestones and review boundaries; 75 unchecked tasks appended | PENDING REVIEW; all new choices unapproved; Phase 2 not started |
| 0.3 | 15 December 2026 (Africa/Johannesburg) | Synchronise completed clarification preparation and D-02 authoring/internal consistency review; Phase 2 IN PROGRESS; record PostgreSQL engine confirmation in DEC-044 and ADR-003 approval boundary; preserve outstanding stakeholder/technical questions; assess all 32 Phase 2 tasks and check 11 fully satisfied preparation tasks; update Gate 1 critical dependencies and existing/future artifact counts without adding tasks | PENDING REVIEW; no formal stakeholder acceptance; 37 pending decisions/13 pending technical evaluations, engine approval only; Phase 2.2 not executed |
| 0.4 | 15 December 2026 (Africa/Johannesburg) | Create D-03 SRS and D-04 Business Rules v0.1 drafts; validate bidirectional requirement/rule/decision/audit/ADR/criteria traceability, links and illustrative arithmetic; check ten further fully satisfied Phase 2 documentation tasks while preserving all 338 definitions/47 prior checks; update five existing/55 future artifact counts and review boundaries | PENDING REVIEW; Codex validation only, no independent human review; stakeholder decisions, final target/criteria elicitation and policy confirmation pending; Phase 2 IN PROGRESS, Phases 3–10 NOT STARTED |
| 0.5 | 15 December 2026 (Africa/Johannesburg) | Targeted refinement after the supplied initial independent Phase 2 document-quality review: D-03/D-04 v0.2, all original criteria reviewed, 18 appended cases, rule-specific consequences/triggers/actors, priority/approval provenance corrections, shared conventions and semantic/bidirectional validation. SD-02-012 completion retained; SD-02-015 still partial; no task/registry IDs added | PENDING REVIEW; self-validation is not independent approval of this revision; 37 pending stakeholder decisions/13 technical evaluations unchanged, PostgreSQL engine only approved; Phase 2 IN PROGRESS and Phases 3–10 NOT STARTED |
| 0.6 | 15 December 2026 (Africa/Johannesburg) | Author D-05–D-09 v0.1: actor/boundary analysis, 35 use cases, balanced AS-IS/requirements DFDs and selected Level 2 views, business/exception/offline/media/update workflows and complete 14-BR/21-AUD gap traceability. Preserve all 338 task definitions/57 prior checks; check 27 Phase 3 authoring/planning activities; ten existing/50 future artifacts | PENDING REVIEW; literal UML/admin minimum/relevant-lead review remain outstanding, Phase 3 IN PROGRESS; Phase 2 and all decision outcomes unchanged; Phases 4–10 NOT STARTED |
| 0.7 | 15 December 2026 (Africa/Johannesburg) | Create 31 registered independent options/ADR/controls/inventory/engineering/QA/traceability/risk/navigation drafts; preserve explicit entry gates and leave19 dependent paths uncreated. Check84 fully evidenced preparation tasks, retaining all 338 definitions/84 prior checks and Phase 2/3 open states; 41 existing/19 blocked artifacts | PENDING REVIEW; no new decisions, joint lead engagement, agreed scope, stakeholder acceptance or executed verification; all 26 milestone tasks remain open |

### 19.2 Version 0.4 validation and limits

**Historical record:** the following subsection records v0.4 as authored, including its v0.1 specification counts and creation scope. Version 0.5 figures and modification-only scope are preserved in Section 19.3; initial v0.6 analysis evidence is in Section19.4; current continuation evidence is in Section19.5.

**Historical v0.3 baseline:** 11 phases; 338 tasks/47 checked/291 pending; Phase 2 11 checked/21 unchecked; 36 numbered + 24 supporting = 60 artifacts, three existing/57 future. Earlier v0.1/v0.2/v0.3 change-history records and all previously completed activities remain intact.

**Current validated inventory:** **338 unique task definitions, 57 checked and 281 unchecked**. Phase 2 now has **21 checked/11 unchecked** across its original 32 tasks. Ten newly checked documentation activities are SD-02-009–014, SD-02-016 and SD-02-020–022, with exact D-03/D-04 evidence in Section 7's individual assessment. SD-02-015 remains partial: 537 criteria are authored, but unconfirmed numerical/policy parameters still require final testability closure. Other unchecked tasks retain actual elicitation, privacy/workstream review, stakeholder responses, representative workload or submission conditions; they are not weakened to increase progress.

The 312 phase-body definitions and 26 untouched milestone checkpoints remain: Gate 1 nine, end of Iteration 1 seven, Gate 2 ten. All 47 prior checks remain; no milestone or later-phase task is newly checked. Phases 0/1 COMPLETED, Phase 2 IN PROGRESS, Phases 3–10 NOT STARTED. D-03/D-04 authoring is COMPLETED; requirements validation/independent review, business-policy confirmation and formal Phase 2 approval remain pending.

**60 deliverable entries** remain: **36 numbered and 24 supporting**, with **five existing files (D-01/D-02/D-03/D-04/S-18) and 55 future files** verified by direct path inspection. D-03 v0.1 is Draft — Pending Requirements Review; D-04 v0.1 is Draft — Pending Business Rule Confirmation. Both have overall PENDING REVIEW artifact status. Their checks were Codex document/reference/arithmetic checks, not independent human review or application test execution.

D-03 contains **323 unique requirements**: 214 FR, 43 NFR, 26 DR, 28 ER, 12 EI; **124 CONFIRMED / 98 PROPOSED / 101 CONDITIONAL**, counted from authoritative definitions independently of current implementation. **537 criteria** = 2 per FR + 1 per NFR/DR/ER/EI. D-04 contains **129 rules across 24 domains** (50 CONFIRMED / 21 PROPOSED / 58 CONDITIONAL) and **14 decision tables**. All 214 FRs link to rules and all rules link back to requirements; fourteen BRs, 51 DEC records, 21 AUD findings and all eighteen ADRs have traceability or explicit later-work/non-applicability treatment. Specification does not resolve an implementation defect or prove a passing test.

All **51 decisions** remain: **one APPROVED — DATABASE ENGINE ONLY**, **37 PENDING DECISION**, **13 PENDING TECHNICAL EVALUATION**, hence 50 other outstanding records. Open implementation questions under DEC-044 are not double-counted. PostgreSQL engine approved through supplied System Designer confirmation on 15 December 2026; SQLite still implemented. Version/driver/ORM/Compose/provider/region/budget/migration/CI/backup/rollback remain pending. All **18 formal ADR documents remain NOT STARTED**, including ADR-003; all **57 diagram register entries**, **21 original finding mappings** and **14 original BR priorities/implementation classifications** remain unchanged.

BR-06 sandbox is MUST; conditional direct records do not replace it. BR-08 unsuccessful outcomes and BR-14 privacy are mandatory independently of dashboard/identity choices. BR-09/10/13 priority elevations, PWA/offline/jobs/standalone Vault/Studio and proposed engineering methods remain unconfirmed. Simulated amounts do not establish genuine earnings, booking approval does not confirm payment, and client silence does not authorise financial release. Audit readiness remains NOT READY FOR PILOT.

Read-only document validation checks authoritative definition uniqueness/sequences, bidirectional references, all DEC/AUD/ADR/SD identifiers, existing file/anchor/source-line references, headings/tables/fences, arithmetic, checklist/count reconciliation and unchanged registry membership. Source bounds and a derived draft decision-index entry were corrected within D-03/D-04 before roadmap maintenance. No broken structural references remain. Parameterised targets, stakeholder policy responses and independent requirements/business/privacy/technical review remain limitations.

Final filesystem checksum comparison covers all captured files, including untracked documentation and unrelated user work: only this roadmap may change and only D-03/D-04 may be added. D-01/D-02 and all other baseline files/directories, branch/HEAD and raw Git index checksum are preserved. Nothing is staged; ordinary Git diff excludes untracked content, so all three authorised files are inspected directly.

Only D-03/D-04 are created and SYSTEM_DESIGN_ROADMAP.md updated. No application/dependency/configuration/database change, application test/build, service/container/provider access, Git write or Phase 3 activity occurs. The external HTML companion is not sought or modified. No claim of legal compliance, measured performance, deployment verification, stakeholder approval or pilot readiness follows from this work.

The next recommended activity is authorised **Phase 2 requirements/policy review and parameter elicitation**, using D-02 routes and D-03/D-04 drafts. Resolve affected Gate 1 critical boundaries and record actual confirmations before baselining; subsequent Phase 3 work requires separate authorisation.

### 19.3 Version 0.5 quality validation and historical limitations

**Historical record:** this subsection preserves v0.5's validation and pre-Phase-3 readiness position; current authoring/progress evidence is in Section 19.4.

The initial independent document-level quality review is supplied project evidence. It identified templated criteria/outcomes, priority provenance, actor precision and readability concerns. D-03 and D-04 are now **v0.2** with those concerns refined; author self-checks do **not** constitute new independent review or stakeholder acceptance.

**Current inventory:** 11 phases; **338 original unique tasks / 57 checked / 281 unchecked**. Phase 2 has **21 checked / 11 unchecked**. All previous task definitions, identifiers and completion evidence remain. SD-02-012 is supported by per-FR initiator/affected/authority fields and the operation matrix; SD-02-015 stays unchecked pending final target/policy testability conditions despite complete criterion authoring. The other ten unchecked tasks still require audit-review arrangements, agreed authority, elicitation, stakeholder responses, formal submission/privacy review or representative media/workload evaluation; this refinement supplies none of those approvals.

All 36 numbered plus 24 supporting artifacts remain, **60 entries / five existing / 55 future**. D-03/D-04 remain PENDING REVIEW with their original draft status texts. No new file, directory, diagram or deliverable is created. All 51 DEC records remain **one approved engine / 37 pending decisions / 13 pending technical evaluations**. All eighteen formal ADRs remain NOT STARTED, all 57 diagram entries and 21 AUD/14 BR mappings are preserved. PostgreSQL target engine remains approved only; SQLite implementation, migration/provider/ORM/Docker/hosting/recovery boundaries are unchanged.

D-03 retains **323 requirement IDs** (214 FR / 43 NFR / 26 DR / 28 ER / 12 EI). Revised approval totals are **125 CONFIRMED / 99 PROPOSED / 99 CONDITIONAL**: FR-VAULT-005 moves CONFIRMED→PROPOSED because BR-02 does not mandate fingerprint exposure; FR-SERVICE-007 and FR-MATCH-003 move CONDITIONAL→CONFIRMED because areas served/geographic discovery are explicit BR-02/03 obligations while policy parameters remain pending. **61 priority values and 102 provenance records** are corrected, documented individually in D-03 Appendix E; no original BR priority is changed or proposed elevation approved. Direct reporting/acknowledgement is not inherited from BR-06; enabled financial/privacy/ownership safeguards remain mandatory.

All **537 original AC IDs** remain and all were reviewed. **555 criteria** append six FR proof/financial cases and twelve external-interface failure cases. The original generic criterion templates are absent. NFR evidence specifies units/workload/environment/threshold owner without invented approved values. **129 rules** retain all IDs and **50 CONFIRMED / 21 PROPOSED / 58 CONDITIONAL** classifications; every required outcome, trigger, actor and violation field is specific. Shared conventions remove repetitive caveats/method rows without removing authority or evidence.

**14 decision tables / 78 condition rows** retain all DT IDs; DT-12 separates a reported-review moderation request from a booking's dispute/refund eligibility outcome. Release conditions include the pending adopted dispute policy, not client silence or creator acceptance. Five irrelevant FR/rule edges are removed and one overly narrow association replaced: six old edges removed/one new edge added, **290 − 6 + 1 = 285 matched forward and reverse FR/rule relationships**, with no unmatched edge. The change ledger identifies each correction. All requirements/rules/AC/DEC/AUD/ADR/SD/file/anchor references, table columns, fences, sequences and prior IDs are checked; arithmetic remains illustrative and no commission model is adopted. Semantic review is recorded separately from structural regex checks in D-03 Appendix E.4 and D-04 Appendix D.3.

Final checksum comparison covers every captured existing file, including unrelated untracked work: only D-03, D-04 and this roadmap may differ; D-01/D-02, root documents, directory inventory, branch/HEAD and raw Git index remain unchanged. During the v0.5 refinement, no application code/configuration/dependency/database change, application test, provider commitment, server/container, migration, Git write or Phase 3 work occurred. The external meeting companion remains untouched.

#### Historical v0.5 Phase 3 entry-readiness assessment

| Planned activity | Readiness | Evidence / conditional dependency |
|---|---|---|
| Actor identification | READY | D-03 individual initiators/participants and Section 12.1; target grants stay conditional DEC-013/027/037 |
| System boundary definition | READY WITH DOCUMENTED ASSUMPTIONS | Fixed pilot constraints; optional Vault/Studio/jobs/PWA/offline scope DEC-007/008/009/038/039 |
| UML use case modelling | READY WITH DOCUMENTED ASSUMPTIONS | Actor actions/relationships defined; eligibility and staff powers DEC-003/013/021/022/027/037 must be labelled |
| Use case specification | READY WITH DOCUMENTED ASSUMPTIONS | Core flows can be drafted; policy-specific alternative cases DEC-001/002/014–019/024/028/041 require explicit assumptions and later confirmation |
| Existing process documentation | READY | D-01 repository/static process evidence; no runtime or stakeholder acceptance implied |
| AS-IS data flow analysis | READY WITH DOCUMENTED ASSUMPTIONS | Repository data/interfaces known; deployed locations/resources NOT VERIFIED under DEC-032 |
| Conditional TO-BE workflow modelling | READY WITH DOCUMENTED ASSUMPTIONS | Draft alternatives only under DEC-001/003/007–009/014–019/024/028/038–041/050; no selected architecture/provider implied |
| Gap analysis | READY | D-01 plus classified v0.2 requirements/rules; distinguish current defects, optional scope and pending policies |

These are readiness assessments for separately authorised work, not permission to start or approval of a target design. Definitive policy-dependent workflow sign-off remains **BLOCKED BY DECISION** where the cited DEC has no outcome; formal acceptance of the refined requirements is **PENDING REVIEW**. Independent AS-IS analysis and explicitly conditional modelling need not wait for every answer, but unresolved conditions must remain visible. The Phase 3 drafts were subsequently prepared under the authorised scope; 27 of 30 Phase 3 tasks are checked, while SD-03-003, SD-03-021 and SD-03-024 remain open. Drafting does not constitute stakeholder acceptance or Phase 3 completion; the phase remains IN PROGRESS as recorded in Section 19.4.

### 19.4 Version 0.6 initial Phase 3 validation and historical limitations

**Historical snapshot:** this subsection records the initial v0.6 Phase3 authoring state; the current v0.7 documentation-continuation inventory and gates are in Section19.5.

**Current inventory:** 11 phases; **338 unchanged task definitions / 84 checked / 254 unchecked**. All 57 prior checks remain. Phase 2 stays **21 checked / 11 unchecked** and IN PROGRESS. Phase 3 is **27 checked / 3 unchecked**, IN PROGRESS: SD-03-003 needs the literal UML use-case view, SD-03-021 still lacks a confirmed administrative minimum/grants, and SD-03-024 requires actual relevant-lead review. The per-task evidence table in Section 7 records every assessment. No milestone checkpoint or Phase 4–10 task is checked; all later phases remain NOT STARTED.

**Documents/models:** D-05–D-09 are v0.1 drafts, authoring complete and overall PENDING REVIEW. There are **60 unchanged artifact entries / ten existing / 50 future**. D-06 defines **35 unique UC IDs** with all 214 existing FRs linked to material use cases. D-07 contains **nine DFD panels** (two Level 0, two Level 1, five selected Level 2); each AS-IS/requirements context is independently balanced and all parent ports are preserved when children collapse. D-08 contains **19 Mermaid behavioural panels**. D-07/D-08 map to 19 prepared DG entries, with 11 historical/source COMPLETED and 27 NOT STARTED, retaining all **57 diagram IDs**. Supplemental panels do not inflate diagram-register counts; DG-46 technical lifecycle and final architecture/database/API/booking/payment designs are not produced.

D-09 maps **all 14 original BRs with original priorities and implementation classifications**, and **all 21 AUD findings with exact original titles/severities**. It separates functional, data, integration, privacy, operational and verification gaps, plus AUD-019 strengths and conditional/deferred exposure. All **51 decisions / 18 ADR IDs** remain; one PostgreSQL target-engine approval, 37 pending stakeholder decisions and 13 technical evaluations are unchanged. SQLite remains current; provider/ORM/version/hosting/migration/recovery implementation choices remain open. D-01 remains **NOT READY FOR PILOT**; no finding is claimed resolved.

Validation directly reads the five untracked documents and checks source citations, unique UC definitions, FR/RULE/DEC/AUD/BR/SD/ADR/DG references, file/heading anchors, Markdown tables/fences and model-source structure. DFD checks compare exact information labels/directions/entities at Level 0/1 and Level 1/2; source semantics and actor/policy distinctions are reviewed separately. These are author checks, not relevant-lead approval, Mermaid rendering, formal UML certification, runtime/provider/device/deployment/restore verification or executed tests.

Preservation checks compare all captured tracked/untracked files and directories: only the five authorised analysis files/directory may be added and only this roadmap may differ. D-01/D-02/D-03/D-04 and every unrelated user change, branch, HEAD and raw Git index remain unchanged. No application/dependency/configuration/database/test/service/provider/Git write operation is part of this assignment.

Next: walk through the prepared analysis with product and relevant leads, resolve the three explicit checkpoints and affected D-02 policy dependencies, and record actual acceptance before claiming full Phase 3 completion. Later architecture work requires separate authorisation; Phase 4 is not begun.

### 19.5 Version 0.7 documentation continuation — current evidence and limits

**Current inventory:** all 338 original unique task definitions retained; **168 checked /170 unchecked**. All 84 prior checks are unchanged, including every Phase 2/3 state. Newly checked 84 preparation/planning/author-validation tasks are individually linked to exact evidence in Section 7. Phase 4 has32 checked/18 open; Phase 8 20/11; Phase 9 27/16; Phase 10 5/27. Phases5/6/7 have no completed tasks because their explicit entry conditions are unsupported. All 26 milestone checks remain open.

**Actual files:**31 new registered documentation artifacts, only this roadmap modified. There are still 60 artifact entries (36 numbered/24 supporting): **41 existing /19 BLOCKED and uncreated**. The new files are D-10/D-13/D-24/D-25/D-28/D-29/D-31/D-32–D-36, all 18 ADR drafts and S-14 index. D-11/D-12/D-14–D-23/D-26/D-27/D-30/S-13/S-15–S-17 remain uncreated; their exact missing engagement/scope/contacts/reviewed-slice/audience gates are recorded in D-10 and the index. Independent preparation is not a waiver of those gates.

All 18 formal ADR drafts are PENDING REVIEW. **Only PostgreSQL target engine remains approved** under the supplied DEC-044 confirmation; SQLite remains current. Formal authoring does not approve an ORM/driver/version/Compose/provider/region/budget/migration/backup or any other architecture choice. D-25 records 30 observed/proposed data categories, not a schema or legal retention assessment. D-29 preserves 323 source requirements/555 criteria,125 CONFIRMED/99 PROPOSED/99 CONDITIONAL and **285 matched forward/reverse FR-rule edges**, plus 14 BR/51 DEC/18 ADR/21 AUD routes. No acceptance criterion is presented as a passing test.

Diagram IDs remain57:11 historical/source COMPLETED,26 authored analysis/options/control views PENDING REVIEW and 20 NOT STARTED. Seven new Mermaid panels are candidate PWA/worker/media, category lifecycle, TDD, quality-gate and release/rollback views. No selected target/context/container/component/data/deployment/recovery or final financial state design is produced. Model text/semantics and identifiers are checked; rendering and relevant-lead acceptance are not performed.

**Authority and conflicts:**50 existing decisions remain outstanding (37 stakeholder/13 technical); no new DEC IDs or responses. Mandatory sandbox BR-06, unsuccessful BR-08 and privacy BR-14 remain intact; BR-09/10/13 elevations, jobs/Studio/standalone Vault/PWA/offline/direct-payment/media/tooling scope remain unconfirmed. Historical PRODUCT/README/code conflicts on jobs, simulation/earnings, identity evidence, current versus target database and paid-hosting assumptions remain explicit. PM/relevant leads must resolve entry evidence and authority, not infer it from authored options.

**Validation:** direct inspection/reference/anchor/identifier/table/fence/count/diagram-source and bidirectional traceability checks distinguish semantic author review from regular-expression checks. Source/criteria/rule/control meaning and proposed/conditional labels are reviewed against D-01–D-09; none is modified. New docs keep roadmap v0.6 as authoring/planning authority; the current continuation is recorded as roadmap v0.7, preserving the v0.6 authoring baseline, existing Phase 3 provenance and history. No formal submission, stakeholder review, independent technical evaluation, test/build/service/provider/production access, price lookup, restore or pilot-readiness evidence is claimed.

Filesystem checks must show only 31 registered additions and this roadmap delta, with all unrelated tracked/untracked bytes, branch, HEAD and raw Git index unchanged. Nothing is staged, committed, pushed or otherwise written to Git history. No application code, dependency/configuration/database/schema/migration or application-test change/execution is part of this work. D-01 remains **NOT READY FOR PILOT**.

Next work is to supply the actual PM/lead/owner/scope/review prerequisites, review the independent drafts and resume gated deliverables in roadmap order. Authoring and navigation alone do not complete Phases2–10 or their acceptance checkpoints.
