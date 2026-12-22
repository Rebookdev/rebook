# Rebook — Existing System Audit

## Document Control

| Field | Value |
|---|---|
| Project | Rebook, FORGE |
| Document title | Existing System Audit — Phase 1 |
| Document version | 0.1 |
| Audit date | 15 December 2026 (Africa/Johannesburg) |
| Repository | `rebook` |
| Branch | `docs/system-design` |
| Audited commit | `ec8e696a9e67a5add500f6d59df27248e3cad8f2` |
| Commit date | 1 December 2026, 09:57:12 +02:00 (Git committer date) |
| Workstream | System Design |
| Document status | Draft — Pending System Design Team Review |
| Audit method | Local, read-only static source/configuration/test/document inspection; only this document written |
| Review status | Not yet reviewed by the System Design team; dispositions are preliminary |

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Audit Objectives and Scope](#2-audit-objectives-and-scope)
3. [Audit Methodology and Limitations](#3-audit-methodology-and-limitations)
4. [Project and Pilot Context](#4-project-and-pilot-context)
5. [Repository Structure](#5-repository-structure)
6. [Existing Documentation Assessment](#6-existing-documentation-assessment)
7. [Technology Stack Inventory](#7-technology-stack-inventory)
8. [Existing System Architecture](#8-existing-system-architecture)
9. [Frontend Assessment](#9-frontend-assessment)
10. [Backend Assessment](#10-backend-assessment)
11. [Business Domain Assessment](#11-business-domain-assessment)
12. [Database and Persistence Assessment](#12-database-and-persistence-assessment)
13. [API and Integration Assessment](#13-api-and-integration-assessment)
14. [Authentication and Authorisation](#14-authentication-and-authorisation)
15. [Booking Lifecycle Assessment](#15-booking-lifecycle-assessment)
16. [Payments and Financial Logic](#16-payments-and-financial-logic)
17. [AI Functionality](#17-ai-functionality)
18. [File Storage and Digital Assets](#18-file-storage-and-digital-assets)
19. [Security Controls Assessment](#19-security-controls-assessment)
20. [POPIA Technical Readiness](#20-popia-technical-readiness)
21. [Testing and Quality Assurance](#21-testing-and-quality-assurance)
22. [Infrastructure and Deployment](#22-infrastructure-and-deployment)
23. [Non-Functional Requirements Assessment](#23-non-functional-requirements-assessment)
24. [Business Requirements Traceability Matrix](#24-business-requirements-traceability-matrix)
25. [Simulated and Incomplete Functionality](#25-simulated-and-incomplete-functionality)
26. [Additional Undocumented Functionality](#26-additional-undocumented-functionality)
27. [Technical Debt and Maintainability](#27-technical-debt-and-maintainability)
28. [Preliminary Keep, Refactor or Rebuild Assessment](#28-preliminary-keep-refactor-or-rebuild-assessment)
29. [Findings and Risk Register](#29-findings-and-risk-register)
30. [Pilot Readiness Assessment](#30-pilot-readiness-assessment)
31. [Workstream Dependencies and Responsibilities](#31-workstream-dependencies-and-responsibilities)
32. [Outstanding Product and Technical Questions](#32-outstanding-product-and-technical-questions)
33. [Recommended Inputs for Phase 2](#33-recommended-inputs-for-phase-2)
34. [Conclusion](#34-conclusion)

- [Appendix A — Complete API Endpoint Inventory](#appendix-a--complete-api-endpoint-inventory)
- [Appendix B — Database Entity Inventory](#appendix-b--database-entity-inventory)
- [Appendix C — Role and Permission Matrix](#appendix-c--role-and-permission-matrix)
- [Appendix D — Test Inventory](#appendix-d--test-inventory)
- [Appendix E — Existing Architecture Diagrams](#appendix-e--existing-architecture-diagrams)
- [Appendix F — Evidence Index](#appendix-f--evidence-index)

## 1. Executive Summary

**Assessment: NOT READY FOR PILOT against the supplied requirements.** This is an implemented, persistent hackathon prototype with substantial reusable functionality. Its positive booking journey is connected across the React frontend, HTTP API, domain functions, SQLite and private file storage. This conclusion does not justify a wholesale rewrite. The main obstacles are missing required behaviour and operational controls, rather than the choice of React, a custom HTTP router or SQLite.

The audit identifies **25 functional areas**, implemented across **nine physical backend domain directories**, **109 registered API method/path combinations**, **28 application tables plus `schema_migrations` (29 total)**, and **18 test files containing 121 statically enumerated cases**. Counts describe source declarations, not a running installation. All tests remain **NOT EXECUTED** during this audit. Detailed inventories and counting boundaries appear in Appendices A–D.

Reusable strengths include pure booking transition functions, trusted server-side pricing, explicit ownership and membership checks, hashed sessions, salted password hashing, schema migrations, consented portfolio publication using separate metadata-stripped image copies, portable Vault exports, verified-booking review eligibility, structured AI validation, deterministic fallbacks and layered test sources. Evidence: `api/domains/marketplace/booking.ts:124-158`, `api/routes/bookings.mjs:113-139`, `api/domains/accounts/accounts.ts:54-76`, `api/domains/creators/hub.ts:157-169`, `api/domains/vault/vault.ts:165-179`, `api/domains/marketplace/reviews.ts:49-62`.

Confirmed core blockers are phone registration absence; logging-only contact delivery that blocks ordinary non-demo onboarding; no decline/cancel/expire/no-show/dispute/refund booking paths; no sandbox payment initiation/failure/refund machinery; and incomplete privacy lifecycle and recovery controls. Missing external identity integration, temporary document retention and missing administrative booking/dispute/refund oversight are confirmed implementation gaps. BR-09 and BR-10 retain SHOULD priority: their proposed MUST elevations, adoption of external identity verification versus an acceptable manual approach under approved privacy/retention arrangements, and minimum pilot administration remain unconfirmed product-owner decisions. Any blocker specific to the selected identity model or administrative dashboard minimum is conditional; mandatory BR-14 privacy controls and BR-08 unsuccessful-booking/dispute resolution remain independent obligations. These findings are detailed as AUD-001–AUD-006 and AUD-009 in Section 29.

The reported commission discrepancy is confirmed: an R1,000 fee produces a simulated R1,100 requester charge, R900 creator payout and R200 platform amount. Settlements are recalculated rather than persisted as financial events. CSV exports do label values `simulated`; they are not genuine proof of income. Campaign bonus data disappears on restart. Evidence: `api/domains/payments/settlement.mjs:1-31,103-114`, `api/server.mjs:89-90`.

The technology claims broadly match the checkout. The HEAD date matches the brief's 1 December snapshot date, but date equality does not prove the supplied brief used this exact commit. Jobs, invitations, matching, reviews, Academy, moderation and creator publishing review exceed the older seven-domain architecture description. `docs/rebook/system-design.md` exists. Documentation contradicts itself about jobs, Academy and ID verification, and Render configuration selects a paid plan despite the near-zero budget context.

Overall BR classifications: **IMPLEMENTED 3; PARTIALLY IMPLEMENTED 6; SIMULATED 1; INTERFACE ONLY 0; DOCUMENTED ONLY 1; NOT IMPLEMENTED 3; NOT VERIFIED 0**. BR-12 WhatsApp notifications and operational notification delivery are NOT IMPLEMENTED; the SMS/email abstraction remains INTERFACE ONLY, with logging-based development behaviour. Implemented here means connected behaviour evidenced statically, not operational acceptance. Section 24 decomposes each requirement and preserves the distinction between confirmed and proposed priorities.

## 2. Audit Objectives and Scope

Establish the current system baseline for Gate 1, identify missing evidence and pilot risks, and provide preliminary component dispositions for team review. Scope covers all repository application domains, frontend screens, routes, persistence declarations, adapters, scripts, tests, documentation, CI and deployment configuration. Academy, campaigns and mentorship are inspected despite being outside the requested pilot scope. Product decisions on Vault, Studio and job posting remain open.

No source, test, configuration, dependency or existing documentation change is authorised. Only `docs/system-design/audits/01-existing-system-audit.md` and its parent directories may be created. No implementation, remediation, target architecture, migration, provider selection or final commission decision is part of this report.

## 3. Audit Methodology and Limitations

### 3.1 Baseline and execution controls

Read-only `pwd`, `git rev-parse --show-toplevel`, `git branch --show-current`, `git status --short` and `git log -1` established the Document Control baseline. Initial status was empty: **no tracked modifications or non-ignored untracked files**. This does not certify the absence of ignored local files. The authorised target did not exist. The branch requirement was satisfied without switching. No on-disk `AGENTS.md` was found inside this repository or at the checked ancestor paths through `/`; the conversation-supplied Global Codex Development Instructions apply.

Inspection used file enumeration, numbered reads, targeted text searches and read-only Python parsing. Application modules were not imported: importing the server/configuration/database can load environment settings, create storage directories, apply migrations or seed data (`api/config.mjs:7`, `api/adapters/db.ts:11-16`, `api/server.mjs:176-185`). No server, container, provider or cloud dashboard was contacted. No dependency installation, build, seed, reset, test run, generated screenshot or runtime database inspection occurred.

### 3.2 Evidence terminology

| Basis | Meaning |
|---|---|
| VERIFIED IN CODE | Behaviour or restriction directly present in inspected source; not a claim that it ran successfully |
| VERIFIED IN CONFIGURATION | Declarative configuration exists; deployment and provider support are not implied |
| VERIFIED IN TEST SOURCE | Assertions exist; pass/fail remains unknown |
| DOCUMENTATION CLAIM | Repository documentation or supplied brief states it; implementation may disagree |
| INFERRED | Consequence reasoned from implementation, requiring confirmation where material |
| NOT VERIFIED | Runtime, environment, policy or external-service fact not established |
| PRODUCT DECISION REQUIRED | Stakeholder approval is needed to settle scope or business behaviour |

Unless otherwise marked, positive implementation descriptions below are VERIFIED IN CODE, deployment descriptions VERIFIED IN CONFIGURATION, and test descriptions VERIFIED IN TEST SOURCE. Negative findings mean no implementation located in the enumerated source/routes/schema/configuration, not proof about external operations.

### 3.3 Verification limitations

- **Tests:** 0 executed, 0 observed passed, 0 observed failed, 0 runner-reported skipped; all 121 source cases unexecuted. No current or historical CI run was queried. No coverage percentage exists in this report.
- **Browser/mobile/accessibility:** no browser run; screen inventory is static. No performance, contrast, WCAG conformance, low-end-device or network-throttling measurements.
- **Data:** tables are schema declarations, not observed contents. Filesystem/database durability, concurrency behaviour and restore success are NOT VERIFIED.
- **External systems:** Google identity, Gemini model availability, deployment health, TLS termination, provider quotas, hosting pricing and account settings are NOT VERIFIED. No legal research or legal certification was performed.
- **Security:** defensive control inventory only; no active probing, credential testing, exploit work or penetration testing.
- **Repository history:** current checkout only; no fetch/pull, remote branch comparison or claim about changes after this HEAD.
- **Inventory bounds:** generated/binary images were inventoried by path and documented origin; their visual authenticity, licensing and embedded metadata were not forensically examined. Lockfile versions were parsed, not installed or security-scanned. No exhaustive runtime branch coverage or formal circular-dependency proof is claimed.

## 4. Project and Pilot Context

The supplied background describes a creative-services marketplace for township businesses and creatives, initially tens of users in one Johannesburg township. The top-12 NEMISA result, 11-person part-time team, nine workstreams and near-zero budget are **brief-provided context**, not repository-verified operational facts. Iteration 0 begins 11 January 2027; Gate 1 is 24 January; Gate 2 is 21 March. This report assesses proportional pilot needs, not enterprise scale.

The five principles map to actual strengths and gaps: simulated money is labelled but marketing sometimes overstates held payments; Vault portability exists but account-wide export/deletion does not; completed bookings drive reviews; mobile layouts and route splitting exist but low-data performance is unmeasured; Studio drafts need human approval and AI does not mutate money, while matching reasons display immediately as suggestions.

Live payments, multi-township expansion, native apps and Academy are outside pilot scope. Campaign redemption, cashiers and mentorship are not required. The repository does not contain a general pilot-mode switch disabling all these modules. Existing `DEMO_MODE`, `AI_DISABLED` and `CREATOR_REVIEW_ENABLED` flags address narrower concerns (Section 28).

## 5. Repository Structure

### 5.1 Repository map

```text
rebook/
  package.json, package-lock.json       one npm package; shared dependency graph
  api/
    server.mjs, http.mjs, config.mjs    process composition, HTTP helpers, settings
    routes/                            nine route registration modules
    domains/                           accounts, trust, vault, creators, studio,
                                       marketplace, payments, campaigns, academy
    adapters/                          SQLite, disk/memory blobs, log messenger, Gemini
    workers/README.md                  placeholder directory; no worker implementation
  web/
    index.html, vite.config.ts
    src/App.tsx, main.tsx               route tree and bootstrap
    src/features/                      domain screens plus landing and legal content
    src/components/, lib/, styles/     UI, API/auth hooks, types, tokens and CSS
    public/                            static demo images and favicon
  db/
    migrations/001...009*.sql           ordered application schema
    seeds/seed.mjs                      fictional data and demo refresh/reset
    rebook-demo-assets/                 processed images and source images
  tests/unit/, integration/, e2e/      Node checks, HTTP journeys, Playwright
  scripts/                             dev process, E2E launcher, image grading
  docs/rebook/                         older design/analysis, guidelines, terms, pilot draft
  .github/workflows/ci.yml             typecheck, tests, build, browser checks
  Dockerfile, render.yaml, vercel.json deployment declarations
  PRODUCT.md, DESIGN.md, .impeccable/  product/design guidance and tool metadata
```

This is a **single npm project with two application boundaries**, not a package-workspace monorepo. Frontend and API have separate TypeScript configurations but share the root dependency installation and release. `package.json:1-44`, `tsconfig.json:1-13`, `web/tsconfig.json:1-16`.

### 5.2 Engineering organisation

ES modules, factory functions and explicit adapter injection dominate. Domains expose error codes; routes translate to HTTP. TypeScript domains coexist with untyped `.mjs` orchestration and settlement; root `tsconfig.json` does not enable JavaScript checking. Domain files combine SQL and business rules, so separation is logical rather than strict repository/service layering. React features use local state, shared primitives and hooks. Category/province constants are duplicated in API and web; a test checks equality (`tests/unit/marketplace/catalog-sync.check.mjs:1-9`).

There is no located `CODEOWNERS`, contributor guide, ADR directory, PR template or per-workstream ownership file in the enumerated checkout. D1–D9/P1–P6 references indicate hackathon task organisation, not current named ownership. README stubs in several directories provide little handoff guidance. The current application has reusable seams without requiring a framework migration.

Configuration is environment-driven (`api/config.mjs:15-47`), with `.env.example`; `.env`, `data/`, build outputs and test reports are ignored (`.gitignore:1-7`). npm lockfile and Node `24.x` engine provide reproducibility intent. `dev` seeds and starts two processes; `start` may migrate/seed; `build` writes `web/dist`; `photos:grade` overwrites processed demo images. None were run. Generated images remain tracked source assets; `node_modules`, build products and reports are excluded from the source inventory.

## 6. Existing Documentation Assessment

`docs/rebook/system-design.md` is **present** and was inspected. Documentation conventions are GitHub Markdown, relative links, compact domain READMEs, tables and fenced examples. No OpenAPI specification, independent database dictionary, ADR series or complete operational runbook was located.

| Document | Purpose and accuracy against code | Missing/outdated/contradictory information | Pilot relevance |
|---|---|---|---|
| `README.md:1-78` | Best current overview; explicitly calls money fictional; includes jobs, Academy and publishing review | Deployment language describes resources as if operational; existence/configuration only was verified; no incident/restore runbook | High; entry point for developers |
| `PRODUCT.md:18-56` | Principles and Vault/Hub/Studio positive journey mostly match | Lines 43–52 exclude jobs and Academy although code implements them; photos called placeholders despite generated assets; claims production demo mode always off as policy, not enforced invariant | High; scope needs reconciliation |
| `docs/rebook/system-design.md:3-51` | Correct core stack, sessions, booking states, simulated two-sided fees and campaign volatility | “About 15 screens” undercounts current route tree; domain list omits trust/jobs/reviews/Academy/matching; ID verification listed as future despite manual flow; single-container description omits configured split hosting | High baseline, incomplete |
| `docs/rebook/system-analysis.md:3-28` | Early actor/journey sketch with correct campaign rules | One-lesson/one-creator demo description obsolete; instructor labelled pilot while implemented; not full requirements or failure lifecycle | Historical context |
| `docs/rebook/pilot-proposal.md:3-83` | Explicit skeleton, honest TBDs and partner confirmation rule | Cohort, location, staffing, budgets, escalation and metrics unresolved; Academy/youth framing differs from supplied pilot | Product/PM decisions |
| `docs/rebook/demo-script.md:3-40` | Positive demo journey aligns with connected screens and fallback | Not a test result; staging depends on demo mode; does not exercise failure outcomes or regular production onboarding | Rehearsal only |
| `docs/rebook/terms-and-conditions.md:3-55` | Demo terms accurately disclaim money, describe rights and optional Gemini video sharing | Operator/support details and production privacy notice pending; references booking messages although no messaging workflow exists | Cannot substitute for pilot policies |
| `docs/rebook/design-guidelines.md:6-154` | Mobile, simulation labels, reusable money block and accessibility intent | Includes campaign/cashier screens not implemented; specifies Plus Jakarta Sans/Inter and green primaries, while current code imports Montserrat/Instrument Serif/Space Mono and newer tokens; its contrast-check claim is not current accessibility evidence | Frontend review input |
| `DESIGN.md:190-209` | Brand design rules, including money labelling | Design guidance, not behavioural verification; overlaps tool design documents | Visual consistency |
| `.impeccable/design-full.md:106-204`, `.impeccable/surfaces/web-src-features-landing-landing-tsx.md:8-20`, `.impeccable/design.json`, `.impeccable/config.json` | Tool-owned design context and landing contract | Repeated guidance and placeholder-era statements; not architecture/operations evidence | Supporting guidance only |
| `api/domains/accounts/README.md:1-10` | Sessions, membership and demo gates | Omits terms and learner onboarding updates | Useful small handoff |
| `api/domains/creators/README.md:1-20` | Private originals, public copies, consent | Does not fully cover moderation blocks, Academy coupling or publishing review | Reusable asset rules |
| `api/domains/marketplace/README.md:5-42` | Pure booking commands and mentorship rules | Requires approved brief in prose though optional/client bookings work; test path `booking.test.ts` is wrong (`booking.check.ts` exists); no jobs/matching/reviews contracts | Needs refresh |
| `api/domains/studio/README.md:3-16` | Accurate draft approval/fallback and endpoint summary | No data-processing/retention or cost governance detail | Useful adapter contract |
| `api/domains/payments/README.md:3-24` | Correct two-sided charges and campaign bonus simulation | Opening mentions refunds/reconciliation, but no implementation located; no persisted ledger | Critical truth boundary |
| `api/domains/campaigns/README.md:5-32` | Correct expiry, idempotent confirmation, bonus cap and volatility | Says route integration depends on scaffold although routes now exist; example direct Node command omits runtime transform flags used by package scripts | Defer safely |
| `api/domains/academy/README.md:1-3` | Brief domain description | Mentions course versions, but no separate course-version entity/workflow was located; no detailed teacher eligibility, submission lifecycle or contracts | Weak handoff for substantial module |
| `api/adapters/README.md:1-3`, `api/routes/README.md:1-3`, `api/workers/README.md:1-3` | Directory purpose | Adapters mention payments interface without actual provider adapter; workers are a stub; no route inventory | Do not infer operational workers |
| `db/migrations/README.md:1-3`, `db/seeds/README.md:1-3` | Migration/fictional-data intent | No ERD, recovery process, schema integrity conventions or migration rollback policy | Appendix B fills baseline only |
| `tests/unit/README.md:1-3`, `tests/integration/README.md:1-3`, `tests/e2e/README.md:1-3` | Commands/test-layer descriptions match scripts | No coverage baseline, acceptance mapping or evidence of past successful runs | QA starting point |
| `web/public/photos/README.md:3-32` | Explicit AI-generated photo origin and replacement guidance | Contradicts PRODUCT placeholder statement; licences/consents for real replacements not established | Honesty/asset provenance |

The README summarises many new features, so “undocumented” below means absent from the supplied brief or insufficiently documented at contract/architecture level, not universally absent from every document. No implementation located for documented refunds, reconciliation, business payment export, automated government/identity checks, cashier UI, complete mentorship journey, operational workers or pilot analytics. Search boundaries: all `api/`, `web/src/`, migrations, scripts and configuration; see Sections 25–26.

## 7. Technology Stack Inventory

| Layer | Current checkout evidence | Comparison with brief / limitation |
|---|---|---|
| Frontend | React/React DOM **19.3.1**, TypeScript **5.9.3**, Vite **8.4.0** in lockfile; `package.json:25-44` | React 19/TS/Vite confirmed in declarations; installed/runtime versions not checked |
| Routing | `react-router` **8.5.3**; `web/src/App.tsx:2,62-101` | React Router confirmed; browser SPA routes |
| Backend | Node `24.x`; `package.json:41-44`, Docker base Node 24 | Node 24 requirement confirmed, no running application verified |
| HTTP | `node:http`, custom method/path router; `api/server.mjs:1,93-104`, `api/http.mjs:91-120` | Matches |
| Database | `DatabaseSync` from `node:sqlite`; `api/adapters/db.ts:1-35` | Matches; synchronous I/O and Node runtime flags matter |
| Storage | `BlobStore`, disk/memory implementations; `api/adapters/storage.ts:4-52` | Local filesystem matches; no remote storage provider |
| AI | `@google/genai` **3.6.1**, configured Gemini model chain; `api/config.mjs:38-44` | Matches provider intent; named models not externally verified |
| Google identity | `google-auth-library` **10.9.1**; `api/routes/auth.mjs:28,46-68` | Additional concrete dependency |
| Images | `sharp` **0.35.5**; `api/domains/creators/hub.ts:158-169` | Matches |
| Authentication | Server-side sessions in SQLite; cookie and optional bearer transport | Matches; not phone-based login |
| Testing | Node test runner, Playwright **1.65.1** | Matches source/configuration; not executed |
| CI | `.github/workflows/ci.yml:1-52` | GitHub Actions configured; no explicit deployment job |
| Hosting | `vercel.json:4-9`, `render.yaml:3-14` | Frontend/backend split configured; actual resources NOT VERIFIED |
| Containers | `Dockerfile:4-21` | Docker image recipe exists; no Compose configuration found |
| Motion/fonts | `motion` **14.14.0**, fontsource packages; `web/src/main.tsx:3-10` | Additional browser dependencies, self-hosted font assets |

Exact dependency versions above are lockfile metadata, not registry availability claims. No network verification was appropriate for this repository-only audit. The audited commit has the same date as the brief's snapshot; later local repository evolution cannot be inferred from that alone.

## 8. Existing System Architecture

### 8.1 Actual style and boundaries

A modular monolith backend composes domain factories around one synchronous SQLite connection, one blob store and optional adapters. A React SPA consumes same-origin `/api` URLs. Vite proxies during development; the Node process can serve the built SPA; configured hosted operation places Vercel in front of Render. All domains share one database, process and failure boundary (`api/server.mjs:74-104`). There are no implemented background workers, scheduler, durable event bus, message queue or external webhook receiver in the inspected source. `api/workers/README.md` is only a directory description.

Factories accept adapters, enabling isolated tests. Booking transitions are pure. Other domains directly query SQL; creator publishing review embeds substantial business rules and SQL in routes. Hub creates its own reviews service and queries Academy tables, so domain boundaries are useful but permeable (`api/domains/creators/hub.ts:184,446-468`). HTTP handlers orchestrate booking, Vault and payments. No independently deployable domain services exist.

### 8.2 Typical request

For a booking request, `BookService.submit` calls the shared fetch client with an HttpOnly session cookie and custom mutation header (`web/src/features/marketplace/BookService.tsx:33-45`, `web/src/lib/api.ts:17-40`). The server parses the URL, checks the header, matches a route, resolves actor/memberships and checks current terms (`api/server.mjs:106-148`). The route validates contact verification and JSON fields, obtains the published service's price and rights server-side, optionally loads a brief, invokes `requestBooking`, persists JSON plus lookup columns, then returns a role-specific description (`api/routes/bookings.mjs:114-139`). The frontend updates/navigates; no email/SMS event is queued.

SQLite and disk access run synchronously. Network AI calls, HTTP body reads and image transformations are asynchronous. Deliveries load a booking before awaiting upload bytes, then persist a new document; no revision comparison protects that snapshot. This creates a concurrency concern requiring focused verification, not a demonstrated runtime loss in this audit (`api/routes/bookings.mjs:174-187`; AUD-010).

### 8.3 Journey trace

| Journey segment | Frontend → API → business logic → persistence | Actual status / connection |
|---|---|---|
| Vault | `web/src/features/vault/VaultPage.tsx:30-46,108-137` → `api/routes/vault.mjs:5-29` → `vault.save/exportForOwner` → `vault_assets` + `asset-*` blobs | Implemented private archive and export; creator/learner capability, 5 MiB files |
| Vault → Creator Hub | `web/src/features/creator-hub/HubEditor.tsx:242-307` → `/api/hub/items` → owner check, permission, image re-encoding (`api/domains/creators/hub.ts:325-347`) → `portfolio_items`, `published-*` blobs | Connected, explicit human permission; images only |
| Hub → Studio | Workspace links / `web/src/features/studio-ai/StudioPage.tsx:15-38` → drafts API → `createStudio` → `studio_drafts` | Tools coexist; no profile-to-plan or Vault-to-plan data pipeline |
| Studio → Marketplace | Approved brief selector in `web/src/features/marketplace/BookService.tsx:79-85` / `web/src/features/jobs/NewJobPage.tsx:37-45` → brief reference and booking/job | Optional business bridge; creator plan has no booking FK/attachment; manual execution and caption publication |
| Marketplace → delivery | Directory/service or job/application → booking → accept/deliver/changes/approve → booking JSON + creator Vault | Positive workflow connected; alternative outcomes absent |
| Approval → Earnings | `/api/earnings`, CSV and `/api/payments` → `simulatedSettlement` → approved booking JSON | Calculated simulation; no provider payment or persisted release event |

The named journey is a usable demo narrative, not an enforced sequential workflow. Users can browse/book without Vault or Studio participation; job hiring creates the same booking model. Identity and business reviews require manual administrators. Gemini is optional. Mentorship commands are backend-only; campaigns have API-only integration; notifications have only a logging adapter. Existing-state context, container and component Mermaid diagrams are in Appendix E. No target architecture is proposed.

## 9. Frontend Assessment

### 9.1 Screen inventory (static inspection)

All concrete routes below are declared in `web/src/App.tsx:63-101`; `/` and `/app` are index routes. There are **34 concrete leaf route patterns**, plus one wildcard redirect. The `/app` parent layout is not an extra screen. Some entries share a page component. Status describes source integration only.

| Screen | Route | Intended user | Functionality | API dependency | Status | Evidence |
|---|---|---|---|---|---|---|
| Landing | `/` | Public | Audience toggle, example product stories, CTAs | Shared auth/config bootstrap only | Static examples, real navigation | `web/src/features/landing/Landing.tsx:17-35`, `web/src/features/landing/faux.tsx:10-77` under `web/src/` |
| Sign in | `/signin` | Public | Password, optional Google, demo picker | `/auth/signin`, `/auth/google`, demo routes | Connected; no phone/recovery | `web/src/features/auth/SignIn.tsx:31-65` |
| Sign up | `/signup` | Public | Creator/learner/business/client | `/auth/signup`, `/auth/google` | Email/Google only | `web/src/features/auth/SignUp.tsx:9-48` |
| Terms | `/terms` | Public | Render repository demo terms | None | Implemented content | `web/src/features/legal/TermsPage.tsx:6-27` |
| Accept terms | `/terms/accept` | Authenticated | Agree or sign out | `/auth/terms`, `/auth/signout` | Connected | Same file `:30-74` |
| Creator directory | `/creators` | Public | Search, category/province/price/trust/badge filters, sorting | `/public/creators` | Connected | `web/src/features/creator-hub/Directory.tsx:14-84` |
| Public Hub | `/c/:handle` | Public | Portfolio, services, badges/reviews, sharing, report controls | Public creator/media, `/reports` | Connected | `web/src/features/creator-hub/PublicHubPage.tsx:11-52,82-109` |
| Book service | `/c/:handle/book/:serviceId` | Manager/client | Requirements, deadline, optional approved brief, charge preview | Public Hub, trust, drafts, `/bookings` | Connected simulated money | `web/src/features/marketplace/BookService.tsx:15-98` |
| Workspace home | `/app` | Role-dependent | Checklists, bookings, review queue counts; cashier explanation | Hub/bookings/trust/admin queues | Connected; cashier placeholder | `web/src/features/home/Home.tsx:53-78,135-210` |
| Vault | `/app/vault` | Creator/learner | Upload/download/export, browser fingerprint check | `/vault/*` | Connected; no original delete | `web/src/features/vault/VaultPage.tsx:30-46,206-229` |
| Creator application | `/app/creator-review` | Creator | Q&A, private sample, consent, resubmission | `/creator-review`, `/vault/assets` | Connected, flag-gated API | `web/src/features/creator-hub/CreatorReview.tsx:22-87` |
| Publishing review queue | `/app/review-queue` | Configured reviewer | Download sample, optional video analysis, decision | `/creator-review/queue/*` | Connected; no nav entry | Same file `:90-180`; `web/src/components/layout.tsx:60-98` |
| Hub editor | `/app/hub` | Creator/learner | Profile, portfolio, services, preview/publication | `/hub/*`, Vault, trust | Connected; item edit/service delete API lack controls | `web/src/features/creator-hub/HubEditor.tsx:27-76,179-239,351-402` |
| Studio | `/app/studio` | Creator/manager | Production-plan or brief forms and lists | `/studio/drafts` | Connected AI/template | `web/src/features/studio-ai/StudioPage.tsx:15-60` |
| Draft editor | `/app/studio/:id` | Owner/business manager | Edit/save/approve, caption copy, local text pack | Draft detail/update/approve/delete | Connected; manual publishing | `web/src/features/studio-ai/DraftPage.tsx:29-94,134-141` |
| Matching | `/app/match` | Signed in (buyer navigation) | Need, reasons, optional draft job handoff | `/match` | Connected ranked/AI | `web/src/features/matching/MatchPage.tsx:24-48,79-98` |
| Jobs | `/app/jobs` | Creator/manager | Own jobs or open jobs/applications/invitations | `/jobs`, `/applications/mine`, `/invitations` | Connected | `web/src/features/jobs/JobsPage.tsx:31-65` |
| New job | `/app/jobs/new` | Manager | Brief or match draft, budget, location, rights | Trust, drafts, `POST /jobs` | Connected, business-verified | `web/src/features/jobs/NewJobPage.tsx:20-71` |
| Job detail | `/app/jobs/:id` | Creator/own business | Apply/withdraw, shortlist/hire/close, suggest/invite | Jobs/applications/matching | Connected | `web/src/features/jobs/JobDetail.tsx:15-53,111-147,204-220` |
| Bookings | `/app/bookings` | Parties | Active/completed lists | `/bookings` | Connected | `web/src/features/marketplace/BookingsPage.tsx:10-32` |
| Booking detail | `/app/bookings/:id` | Parties | Lifecycle, files, history, reviews | Booking/action/file/review routes | Partial lifecycle; money simulated | `web/src/features/marketplace/BookingDetail.tsx:15-83,103-149` |
| Earnings | `/app/earnings` | Creator | Approved/held views, calculated monthly bars, CSV | `/earnings`, `/bookings`, `/earnings.csv` | Simulated, export labelled | `web/src/features/earnings/EarningsPage.tsx:47-138` |
| Payments | `/app/payments` | Requester | Approved charges and totals | `/payments` | Simulated; no export control | `web/src/features/earnings/PaymentsPage.tsx:12-50` |
| Verification | `/app/verify` | Signed in | Contact codes, ID and business evidence | `/trust/*` | Manual review; sends log only | `web/src/features/trust/VerifyPage.tsx:13-56,84-105,150-156,263-307` |
| Identity queue | `/app/admin/verifications` | Admin | Approve/reject, private documents | `/admin/verifications/*` | Connected manual review | `web/src/features/admin/AdminPages.tsx:20-127` |
| Reports queue | `/app/admin/reports` | Admin | Dismiss/hide item/profile | `/admin/reports/*` | Connected moderation; no disputes/refunds | Same file `:132-196` |
| Academy catalogue | `/academy` | Public | Free courses/category filter | `/academy/courses` | Connected | `web/src/features/academy/CatalogPage.tsx:14-33` |
| Course outline | `/academy/:id` | Public | Outline/enrol navigation | Course view/enrol | Connected | Same file `:67-104` |
| Learning dashboard | `/app/academy` | Signed in | Progress, badges, teaching eligibility | `/academy/me` | Connected | `web/src/features/academy/LearnPage.tsx:14-60` |
| Course learning | `/app/academy/:id` | Enrolled learner | Lessons, completion, practical submission | Course/lesson/submission APIs | Connected | Same file `:79-125,195-242` |
| Teaching list/editor | `/app/teach`, `/app/teach/new`, `/app/teach/:id` | Eligible instructor | Authoring, rights, review, learner feedback | `/teach/*` | Connected, three route entries | `web/src/features/academy/TeachPage.tsx:18-60,66-129,246-294` |
| Course review | `/app/admin/courses` | Admin | Read/approve/reject; instructor grants | `/admin/courses/*`, `/admin/instructors` | Connected | `web/src/features/academy/CourseReviewPage.tsx:17-53,108-133` |

Inventory rows group three teaching routes; the 32 table rows therefore cover **34 concrete leaf route patterns**, including the two index routes. Page components, layout routes and URL patterns are different counting units.

### 9.2 State, forms and error handling

`main.tsx` mounts StrictMode and imports self-hosted fonts/CSS. `AuthProvider` holds actor/config, fetches `/auth/me` and `/config`, listens for 401 events, and clears local state on signout. Other state is per-screen; no global query cache/store. `useApi` retains old data while reloading and uses a request counter to ignore earlier responses; it does not cancel fetches or clear data when path becomes null (`web/src/lib/useApi.ts:4-32`). Auth configuration failures are silently tolerated, and signout clears the UI even if the request fails (`web/src/lib/auth.tsx:21-39`), so displayed state alone does not prove server logout.

Forms combine browser attributes, client money parsing, server validation and notices. Several use `noValidate`; server error messages are therefore essential (`web/src/features/auth/SignUp.tsx:59`, `web/src/features/creator-hub/HubEditor.tsx:119,451`). Error/loading/empty primitives and retry controls are reused. Home cards and some secondary requests ignore errors; `DraftPage` suppresses deletion failure and navigates away (`:89-92`). No root React error boundary was located in `App.tsx`/bootstrap.

### 9.3 Mobile, accessibility and data use

Responsive grids, a desktop sidebar and mobile tabs, safe-area padding, 52px input heights, visible focus, native dialogs, named navigation, live toasts and descriptive labels are constructive controls (`web/src/styles/app.css:16,108-129,188-217`; `web/src/components/ui.tsx:23-42,111-150`). WCAG 2.2 AA remains an objective, not a demonstrated result. Tabs and star radios use roles but do not implement the full arrow-key interaction pattern in shared/source controls (`web/src/components/ui.tsx:225-235`; `web/src/features/creator-hub/HubEditor.tsx:61-66`). No skip link was located in layout.

**Mobile discoverability concern:** only `tab` navigation entries appear on mobile while the sidebar is hidden. Vault, Studio, verification and teaching are non-tab entries; home provides some links but not all domains consistently. Publishing review queue has no navigation entry. This is static evidence requiring browser/task verification, not a measured usability failure (`web/src/components/layout.tsx:60-98,112-139`; AUD-012).

Pages are lazy-loaded with Suspense; landing-only Motion is split away from workspace pages. Images use lazy loading in many lists. Public copies are capped at 1600px but have no responsive size variants; private thumbnails return original bytes. Eight font CSS imports cover several weights/families. Background photos and full archive JSON exports can be expensive on mobile; no bundle/network measurement was made. No service worker, offline mutation queue, resumable upload or offline persistence was located. API network failures get a connection message (`web/src/lib/api.ts:30-36`).

### 9.4 Placeholders and contract boundaries

Landing `faux.tsx`, matching animation, Academy invitation animation and fixed earnings tile are illustrative, with several sample labels; they do not invoke matching/booking APIs. Cashier home explicitly says redemption UI is absent. Preview booking controls are intentionally disabled spans, not broken operational buttons (`web/src/features/creator-hub/HubView.tsx:116-134`). The business landing tile promises payment export but neither its screen nor backend supplies it (`web/src/features/landing/sections/AddOns.tsx:15`; AUD-011). No unmatched operational frontend API path was located during call-site/route cross-reference; dynamic paths were inspected manually, not runtime-traced.

## 10. Backend Assessment

| Module/group | Responsibility and dependencies | Assessment / evidence |
|---|---|---|
| `api/server.mjs` | Composition, static serving, actor/terms context, CSRF/header checks, response/error handling | Compact central process; shared DB/process; startup migrations and optional seeding; `:74-104,106-188` |
| `api/http.mjs` | Router, JSON/raw-body reader, downloads/images, error map, fixed-window limiter | Reusable helpers; no framework needed solely for pilot scale; buffers bodies, drains excess before rejection; `:15-47,64-79,91-120` |
| `api/config.mjs` | Environment parsing and paths/model/rate flags | Optional `.env` loaded at module import; numeric settings not range-validated; `:7,16-47` |
| `api/routes/auth.mjs` | Cookie transport, Google verification, login limits, actor description/terms endpoints | Provider work stays in adapter-facing route; `:5-94` |
| `api/routes/vault.mjs`, `hub.mjs` | Binary upload/download and Hub/public facade | Mostly thin; access delegated to domains; `api/routes/vault.mjs:5-48`, `api/routes/hub.mjs:5-42` |
| `api/routes/creator-review.mjs` | Q&A rules, reviewer grant, SQL persistence, AI media handling and decision | Route contains an entire workflow, unlike factory-backed domains; `:21-144` |
| `api/routes/studio.mjs`, `jobs.mjs` | Draft/match limits, applicant enrichment, brief adapters | Jobs route couples Hub, trust, bookings, reviews, matching and Studio; `api/routes/jobs.mjs:5-28,60-97` |
| `api/routes/bookings.mjs` | Booking view, creation/actions, file orchestration, earnings, campaigns | Broadest route responsibility; mixes several business domains; `:10-81,114-298` |
| `api/routes/trust.mjs`, `academy.mjs` | Verification/moderation and learning/instructor/admin HTTP facades | Delegated permissions; raw uploads and bounded JSON; `api/routes/trust.mjs:5-52`, `api/routes/academy.mjs:5-54` |
| Accounts/terms | Identity, roles, business membership, scrypt/session persistence and current consent | `api/domains/accounts/accounts.ts:121-257`, `api/domains/accounts/terms.mjs:1-17` |
| Vault/Hub | Asset ownership, quotas, fingerprints, profile/services/public copies/discovery | Depend on DB/blob store and each other/trust/reviews; `api/domains/vault/vault.ts:94-198`, `api/domains/creators/hub.ts:180-560` |
| Trust/checks | Contact code lifecycle, format/age checks, manual reviews, reports | DB/store/messenger, membership/admin gates; `api/domains/trust/verification.ts:65-378`, `api/domains/trust/checks.ts:29-64` |
| Marketplace | Pure booking rules plus SQL store/jobs/reviews, catalog and matching | Good pure seam; SQL workflows need atomicity review; `api/domains/marketplace/booking.ts:124-449`, `api/domains/marketplace/jobs.ts:239-273` |
| Studio | Validation/templates/prompts, owner/business access, persisted drafts | DB + optional AI; human approval; `api/domains/studio/studio.ts:297-400` |
| Settlement/campaigns | Pure simulated financial projection; in-memory token state | No payment provider or durable ledger; `api/domains/payments/settlement.mjs:1-114`, `api/domains/campaigns/redemption.ts:60-172` |
| Academy | Courses, teaching grants, enrolment, task review and badges | DB + Vault/trust; targeted transactions; `api/domains/academy/academy.ts:102-433` |
| Adapters | SQLite migrations/transactions; sync disk/memory blobs; log messaging; async Gemini | Clear injection seams, but storage+DB operations are not jointly atomic; `api/adapters/db.ts:10-49`, `api/adapters/storage.ts:18-52`, `api/adapters/ai/gemini.ts:38-88` |

Resource management is small-process oriented: synchronous SQLite/disk operations and scrypt can block the event loop; lists load full result sets or fixed caps, not paged streams; export builds all base64 content in memory. No graceful shutdown sequence, database close on server shutdown, worker pool for hashing, general request tracing or durable job retries was located in server/runtime scripts. These are constraints to verify proportionally for tens of users, not proof of unacceptable performance.

Known domain errors map to consistent `{code,message}` JSON and 4xx responses; unknown errors get generic 500 and server logging (`api/server.mjs:163-171`). `HttpError.status` is not the final mapper: the global `errorStatus` code map decides. Not-found/method responses omit a message. Backend `.ts` executes with Node experimental transformation flags; there is no API transpilation build step. CI typechecks, but untyped `.mjs` business/orchestration paths are outside strict TS checking.

## 11. Business Domain Assessment

The following **25 functional areas** are the counting unit for this report. They are capabilities, not independently deployed services. Accounts/authentication, trust/identity/business verification, and marketplace subdomains are separated to expose distinct pilot obligations. Administration and notifications span several modules. Analytics was searched but has no dedicated implementation and is assessed separately under BR-13. Endpoint details, tables and test counts are centralised in Appendices A, B and D. Dispositions and effort use Section 28's scale; they are recommendations for review.

### D01 — Accounts and business membership

- **Purpose/responsibility:** create personal accounts and business membership. `api/domains/accounts/accounts.ts:148-179` validates email/name/password/account type; business signup inserts a business and manager membership transactionally. Learners receive learner+creator roles; public signup cannot request admin/cashier.
- **Layers/persistence:** `/api/auth/signup` and Google onboarding → `web/src/features/auth/SignUp.tsx:42-49`; `users`, `businesses`, `memberships`, optional `google_identities`. Dependencies: SQLite, crypto, authentication; no phone registration or profile/account-wide correction/deletion API.
- **Evidence/tests/limits:** `tests/unit/accounts/accounts.check.mjs:21-46`; registration requires email. Multi-role representation exists, but no general role-switching/invite-membership management UI. Pilot essential. **REFACTOR / ACTIVE / M**, high confidence; retain account/membership foundation while closing BR-01 and lifecycle gaps.

### D02 — Authentication, sessions and terms

- **Purpose/rules:** email/password or verified Google token yields seven-day session; hashed token stored; logout deletes it; regular users must accept `hackathon-demo-v1`. Demo identities bypass terms. `api/domains/accounts/accounts.ts:139-145,189-239`; `api/domains/accounts/terms.mjs:1-17`.
- **Layers/persistence/dependencies:** auth routes `:26-94`, Google library and cookie helper; `sessions`, `google_identities`, `terms_acceptances`; `web/src/features/auth/SignIn.tsx:35-65`, `web/src/features/legal/TermsPage.tsx:30-69`, auth context. External Google only when configured.
- **Tests/limits:** unit accounts and integration `:401-408,706-723`; no successful live Google verification, password reset, session-management screen or MFA verified. Pilot essential. **REFACTOR / ACTIVE / M**; keep session primitives and resolve recovery/admin provisioning requirements.

### D03 — Contact trust

- **Purpose/rules:** confirm both email and South African mobile number; hashed six-digit code, ten-minute expiry, five attempts, send rate limit. `api/domains/trust/verification.ts:71-74,162-203`; `api/domains/trust/checks.ts:60-64`.
- **Layers/persistence:** trust contact send/confirm routes → `web/src/features/trust/VerifyPage.tsx:84-135`; `users` verification timestamps/phone and `contact_codes`. Depends on accounts, DB, messenger; required for direct booking and ID onboarding.
- **Tests/limits:** `tests/unit/trust/trust.check.mjs:63-87`, integration helper `:65-72`. Code generation/confirmation is real, delivery only logs; `demoCode` only in demo mode. No operational SMS/email. **REFACTOR / ACTIVE / M**, high confidence; usable contact delivery is a pilot gate (AUD-002).

### D04 — Personal identity verification

- **Purpose/rules:** contact-verified adult submits legal name, SA ID with checksum/date validation, document+selfie and consent; admin approves/rejects and cannot self-review. `api/domains/trust/verification.ts:206-220,235-298`.
- **Layers/persistence:** trust person/document/submit and admin decision routes → verification/admin screens; `verifications`, `verification_documents`, private `kyc-*` blobs. Legal name, DOB, masked number/hash and document hashes remain after deletion of evidence. No identity provider dependency exists.
- **Tests/limits:** `tests/unit/trust/trust.check.mjs:89-146`, integration `:362-399`. Checks establish format/manual decisions, not authenticity. Collecting/pending evidence has no expiry cleanup; no user withdrawal. External integration and the desired no-document-retention approach are absent. BR-09 remains SHOULD; its proposed MUST elevation and external-service versus approved manual-review approach are unconfirmed. **REFACTOR / PRODUCT DECISION REQUIRED / UNKNOWN**; mandatory BR-14 privacy/retention controls apply regardless of that decision, without selecting a provider here.

### D05 — Business verification

- **Purpose/rules:** first managed business, manager ID approved, consent, registered name/CIPC format and proof; manual admin review. `api/domains/trust/verification.ts:223-257`, `api/domains/trust/checks.ts:50-57`.
- **Layers/persistence:** `/trust/business`, shared documents and admin routes → `web/src/features/trust/VerifyPage.tsx:207-248`; shared verification tables/blobs, business FK. Depends on accounts/identity/admin; a verified business is required to post jobs, not to book a published service.
- **Tests/limits:** `tests/unit/trust/trust.check.mjs:148-163`. No CIPC registry lookup/provider; informal-business eligibility unanswered; no multiple-business selector in UI. **REFACTOR / ACTIVE / M**, medium confidence; keep review evidence only subject to product policy and privacy decision.

### D06 — Vault

- **Purpose/rules:** private creator originals, server fingerprint, 5 MiB/file, 100 files/50 MiB quota, labels/link, owner download and base64 JSON export. `api/domains/vault/vault.ts:6-16,108-198`.
- **Layers/persistence:** six Vault endpoints → `VaultPage`; `vault_assets` and disk `asset-*`; dependencies accounts, DB/store. Deliveries and Academy also use Vault, creating coupling even if standalone Vault is deferred.
- **Tests/limits:** `tests/unit/vault/vault.check.mjs:20-92`, integration `:101-108,224-258`. Browser hash comparison is local, not authenticity proof. No original deletion/correction or streaming export; missing blobs silently excluded from export (`:168-169`). **REFACTOR / PRODUCT DECISION REQUIRED / M**; ownership/export useful, retention/recovery needed.

### D07 — Creator Hub and services

- **Purpose/rules:** editable public profile/handle, image portfolio, priced services with rights and turnaround; explicit permission generates public JPEG copy; ID required for service publication, optional creator-review gate. `api/domains/creators/hub.ts:180-241,283-428`.
- **Layers/persistence:** own/public Hub routes and `HubEditor`/`HubView`; `creator_profiles`, `portfolio_items`, `services`, published blobs. Dependencies: Vault, trust, reviews, catalog, Academy SQL and demo-avatar map.
- **Tests/limits:** `tests/unit/creators/hub.check.mjs:15-139`; public portfolio images only, category/province/free-text location not structured service areas. Profile/portfolio may publish without ID when review gate is off; services still require ID. **REFACTOR / ACTIVE / M**, high confidence; BR-02 foundation sound, areas and mobile limits need review.

### D08 — Creator publishing review

- **Purpose/rules:** optional Q&A/sample approval before public publishing, resubmission after rejected/changes requested; pending unique per creator; configured non-demo reviewer IDs and no self-decision. `api/routes/creator-review.mjs:21-95,133-144`.
- **Layers/persistence:** six routes → `CreatorReview`/`ReviewQueue`; `creator_reviews.answers/analysis`, references Vault sample via JSON. AI transcription/translation/flags requires creator opt-in and reviewer action (`:106-129`). Dependencies config/accounts/Vault/Gemini/Hub gate.
- **Tests/limits:** integration `:410-452` uses fake AI; reviewer status absent from `/auth/me`, queue link not in navigation; analysis cap and in-flight set process-local; historical sample/answers have no retention schedule. **REFACTOR / PRODUCT DECISION REQUIRED / M**, medium confidence; distinguish publishing quality/moderation review from legal identity.

### D09 — Studio AI

- **Purpose/rules:** creator production plans/captions and manager briefs; structured validation, labelled template fallback, edit until approved, approval locks content. `api/domains/studio/studio.ts:93-149,297-399`.
- **Layers/persistence:** six draft routes → Studio/editor; `studio_drafts` persists input, output, source/notice and timestamps; optional brief references in jobs/bookings. Dependencies accounts/DB/Gemini, no payment mutation.
- **Tests/limits:** Studio/Gemini unit sources and integration `:140-157`; creator plan not attached to booking; text pack generated locally and captions manually copied; provider delivery not tested. **REFACTOR / PRODUCT DECISION REQUIRED / S**, medium confidence; keep fallback and human approval, confirm inclusion and sharing/cost policy.

### D10 — Discovery and service catalog

- **Purpose/rules:** public directory filters category/province/trust/Academy/price and sorts rating/jobs/price/newest; categories and nine provinces are static lists. `api/domains/creators/hub.ts:489-544`, `api/domains/marketplace/catalog.ts:1-23`.
- **Layers/persistence:** `/api/catalog`, `/api/public/creators`, public profile/media → Directory. Aggregates derived from profile/services/bookings/reviews/submissions; no discovery entity. Dependencies Hub/trust/Academy/reviews.
- **Tests/limits:** `tests/unit/marketplace/jobs-reviews.check.mjs:127-158`, catalog sync check. Directory reads up to 500 before filtering then returns 100, without pagination; no distance or township/service-area model. **REFACTOR / ACTIVE / S**, medium confidence; proportional local discovery needs confirmation.

### D11 — Creative matching

- **Purpose/rules:** verified/public creators, optional category prefilter; deterministic score for fit/province/ratings/jobs/budget/badges, Gemini reranking with bounded known handles and template reasons. `api/domains/marketplace/matching.ts:98-145,207-259`.
- **Layers/persistence:** `/match` and job suggestions → MatchPage/Suggestions; results not stored. Dependencies Hub/public data, catalog, Gemini, per-user limiter; sends public profile facts and job need externally when enabled.
- **Tests/limits:** `tests/unit/marketplace/matching.check.mjs:38-113`, integration `:564-618`; free-text matching without category relies on AI to interpret semantics—fallback score does not examine text. Province is a ranking bonus, not hard geography filter. Reasons validated for shape/handle, not truth. **REFACTOR / ACTIVE / S**, medium confidence; explanations useful; local relevance requires pilot validation.

### D12 — Jobs

- **Purpose/rules:** verified business posts brief/budget/deadline/location/deliverables/rights; job `open → hired/closed`. `api/domains/marketplace/jobs.ts:124-155,266-273`.
- **Layers/persistence:** jobs list/post/detail/close routes → Jobs/NewJob/JobDetail; `jobs` stores lifecycle and optional brief/booking IDs. Depends on membership, trust, catalog, Studio and bookings.
- **Tests/limits:** `tests/unit/marketplace/jobs-reviews.check.mjs:29-43,87-97`, integration `:454-523`, E2E `:169-235`. No job edit/delete/automatic expiry; closure is not booking cancellation. **REFACTOR / PRODUCT DECISION REQUIRED / M**, medium confidence; existing valuable workflow, no deletion justified by pilot exclusion.

### D13 — Applications

- **Purpose/rules:** verified creator submits quote/note/up to six owned published portfolio IDs; unique per job/creator; withdraw/resubmit, shortlist, hire one and decline others. `api/domains/marketplace/jobs.ts:188-263`.
- **Layers/persistence:** application routes → JobDetail/Jobs; `job_applications`, hiring writes booking and job. Dependencies Jobs/Hub/trust/bookings. No external service.
- **Tests/limits:** `tests/unit/marketplace/jobs-reviews.check.mjs:45-97`, HTTP/E2E jobs journeys. Multi-statement hiring not wrapped in transaction, no durable notification on decline; snapshot portfolio IDs may later become unavailable. **REFACTOR / PRODUCT DECISION REQUIRED / M**, high confidence; preserve quote/hire rules, require coherent state writes.

### D14 — Invitations

- **Purpose/rules:** owning business invites published ID-verified creator on open job; duplicate insert ignored; outstanding invitations exclude applications. `api/domains/marketplace/jobs.ts:280-298`.
- **Layers/persistence:** `/jobs/:id/invites`, `/invitations` → Suggestions/Jobs; `job_invites` composite key, issuer/time; depends on Jobs/Hub/trust. No SMS/email delivery.
- **Tests/limits:** matching unit `:97-113`, integration `:564-598`; invitation visible only on subsequent page fetch, no accept/decline invitation state. **KEEP / PRODUCT DECISION REQUIRED / XS**, high confidence for current narrow behaviour; relevant if jobs included.

### D15 — Bookings

- **Purpose/rules:** fee/scope/rights/deadline agreement, requester or creator access; positive lifecycle and changes loop, terms lock on acceptance. `api/domains/marketplace/booking.ts:124-158,231-307,360-448`.
- **Layers/persistence:** booking routes and pages, `bookings.status` plus JSON terms/history/hold/delivery references; pure logic + SQL store. Dependencies accounts/Hub/Studio/trust/Vault and simulated settlements.
- **Tests/limits:** 24 booking unit cases, five client cases, HTTP/E2E. `updateTerms` domain command has no route/UI. No decline/cancel/expiry/dispute/no-show; no external notifications. **REFACTOR / ACTIVE / L**, high confidence; retain pure transition foundation, complete approved pilot outcomes (Section 15).

### D16 — Deliverables and change requests

- **Purpose/rules:** booked creator uploads, Vault owns original; only parties download; requester can request changes with note and creator redelivers append-only. `api/routes/bookings.mjs:173-209`, `api/domains/marketplace/booking.ts:360-418`.
- **Layers/persistence:** upload/preview/download routes → BookingDetail; references/history in booking JSON, originals in Vault. Dependencies booking authorization/blob store/Vault; no external storage or notification.
- **Tests/limits:** booking unit rules and HTTP `:173-192`; one file per delivery, 5 MiB; file and booking writes not one transaction, stale booking across upload await. **REFACTOR / ACTIVE / M**, high confidence; useful immutable-file semantics, needs failure/concurrency and realistic video-size decisions.

### D17 — Work reviews

- **Purpose/rules:** requester only, approved booking only, 1–5 integer rating, one review per booking; creator one reply. `api/domains/marketplace/reviews.ts:49-83`.
- **Layers/persistence:** booking review/reply → BookingDetail; public summaries in Hub/discovery/matching; `reviews` booking PK/FK enforces uniqueness. Depends on approved booking, accounts and DB.
- **Tests/limits:** `tests/unit/marketplace/jobs-reviews.check.mjs:99-125`, integration `:497-510`; no purchased/payment-provider proof, moderation/edit/delete path or review-notification workflow; seeded reviews fictional. **KEEP / ACTIVE / S**, high confidence; suitable BR-07 core under current approved-work definition.

### D18 — Payments and settlements

- **Purpose/rules:** simulate secured hold on acceptance and derive post-approval charge/payout with hardcoded 10% per side and optional mentor/bonus. `api/domains/marketplace/booking.ts:300-307`, `api/domains/payments/settlement.mjs:1-31`.
- **Layers/persistence:** hold embedded in `bookings.doc`; `/payments` and booking description calculate read views. No transaction, payment-event, provider, webhook, refund or reconciliation table/adapter.
- **Tests/limits:** two settlement unit cases and core/campaign integration assert arithmetic, not sandbox transactions. **REBUILD / ACTIVE / L**, high confidence, narrowly for the payment execution/held-funds capability: a display calculation cannot fulfil BR-06 failure/refund/traceability. Keep the pure calculation and honest demo as references; this is not a whole-application rebuild decision.

### D19 — Earnings and portability

- **Purpose/rules:** creator's approved jobs only, totals per currency, CSV with simulated status and formula-cell mitigation. `api/domains/payments/settlement.mjs:37-114`.
- **Layers/persistence:** earnings JSON/CSV → EarningsPage; SQL bookings persisted, totals/month bars calculated, campaign bonus map volatile. Depends on bookings/settlements/campaigns; no actual paid-work record or public earnings link.
- **Tests/limits:** `tests/unit/payments/settlement.check.mjs:30-44`, HTTP `:193-204`. CSV can be shared but truthfully says simulated; “Paid”/income statement UI vocabulary can mislead despite overall label. **REFACTOR / ACTIVE / M**, medium confidence; need confirmed genuine/direct-payment record policy before claiming BR-11 fully met.

### D20 — Campaigns, tokens and cashier capability

- **Purpose/rules:** approved business booking activates one-hour campaign; five-minute one-use tokens, own-business cashier confirms, retry returns same redemption, gross bonus cap; production lane zero bonus. `api/routes/bookings.mjs:225-298`, `api/domains/campaigns/redemption.ts:60-170`.
- **Layers/persistence:** five campaign routes; no cashier/customer screen; `web/src/features/home/Home.tsx:67-68` explains absence. Maps store campaigns/tokens/spend/purchases; no tables. Depends on booking, membership and settlement; no real sales/payment integration.
- **Tests/limits:** five unit cases and integration `:268-311`; all state lost on restart and changes derived earnings. “Production” is a campaign lane, not production money. **REFACTOR / DEFER / M**, high confidence; no deletion recommendation; no existing general disable flag.

### D21 — Academy, teaching and badges

- **Purpose/rules:** free courses, instructor eligibility (creator+ID+approved booking or admin grant), admin publication review, enrolment/progress, Vault task, instructor pass/needs-work and badge. `api/domains/academy/academy.ts:154-158,245-287,314-431`.
- **Layers/persistence:** 19 routes and six screen families; seven Academy tables; depends on accounts/trust/bookings/Vault/catalog, Hub/matching read badges. Badges calculated from passed submission plus currently published course.
- **Tests/limits:** five unit cases, two HTTP cases, one browser case; no payment, formal qualification or separate course-version entity; withdrawing course hides its badge and enrolment dashboard entry (`:205-210,291-298`). **REFACTOR / DEFER / M**, medium confidence; explicitly outside pilot, currently always registered/navigation-visible.

### D22 — Administration

- **Purpose/rules:** global admin handles verification/reports/courses/grants; creator reviewers separately configured. `api/domains/trust/verification.ts:262-298,340-375`, `api/domains/academy/academy.ts:405-431`, `api/routes/creator-review.mjs:39-45`.
- **Layers/persistence:** admin Home and three queues; decisions store admin/time/reason on domain records, not a unified audit log. Dependencies trust, Academy, accounts, config.
- **Tests/limits:** HTTP admin-only checks `:362-399,525-562,674-704`; no cross-platform booking monitor, disputes/refunds or real-admin provisioning UI. Demo admin seeded but disabled in normal mode. **REFACTOR / ACTIVE / L**, high confidence; BR-10 remains SHOULD, with proposed basic MUST elevation and minimum dashboard scope unconfirmed. The confirmed absence of dispute/refund oversight still affects mandatory BR-08 exception resolution independently of that dashboard decision.

### D23 — Reports and moderation

- **Purpose/rules:** signed-in profile reports, copied-work report with HTTPS original/evidence, deduplicate open item reports, admin dismiss/hide; exact file fingerprint publication block. `api/domains/trust/verification.ts:303-375`, `api/domains/creators/hub.ts:212-217`.
- **Layers/persistence:** reports API/PublicHub controls/admin queue; `reports`, `portfolio_publication_blocks`, profile/item publication flags. Depends on Hub/Vault/accounts; no external provider. Historical report captures title/hash even if portfolio changes.
- **Tests/limits:** trust unit `:181-195`, HTTP `:525-562`; hiding an item prevents public access but does not delete blob; profile hide has no independent persistent suspension state; no report appeal workflow or booking dispute relation. **REFACTOR / ACTIVE / S**, medium confidence; useful basic moderation, distinguish from dispute resolution.

### D24 — Notifications and contact messaging

- **Purpose/current behaviour:** `Messenger.send(email|phone,target,message)` interface plus logging implementation only. Contact verification is its sole wired caller (`api/adapters/messaging.ts:1-25`, `api/domains/trust/verification.ts:180`, `api/server.mjs:81`).
- **Layers/persistence:** no notification API, inbox, delivery/event/retry table, provider credentials, email/SMS/WhatsApp adapter or booking subscription. Job invitations are durable rows, not outbound notifications; frontends learn status on fetch.
- **Tests/limits:** trust tests inject messenger fake and verify code flow; no delivery outcome tests. Logs mask recipient but include plaintext code. **REBUILD / ACTIVE / M**, high confidence, scoped to operational delivery/notification adapter; retain interface. BR-12 WhatsApp optional, BR-05 essential notification delivery unresolved.

### D25 — Mentorship

- **Purpose/rules:** optional assigned different mentor approves shoot plan and exact work reference before delivery; revision resets work approval; mentor share 20% of post-fee base pool. `api/domains/marketplace/booking.ts:255-257,309-351,373-385,415-418`, `api/domains/payments/settlement.mjs:4-6`.
- **Layers/persistence:** optional mentorship fields in booking JSON; no mentor global role, assignment API, mentor route or frontend review controls. `isParty` excludes mentor. Standard creation routes do not assign one; booked UI suppresses delivery for mentored bookings (`api/routes/bookings.mjs:75`).
- **Tests/limits:** three domain unit cases `tests/unit/marketplace/mentored-booking.check.mjs:26-56`; no complete HTTP/E2E journey or mentor earnings account. **KEEP / DEFER / XS**, high confidence for isolated rules; activation would need additional integration (UNKNOWN total effort), not required for pilot.

## 12. Database and Persistence Assessment

### 12.1 Engine, migrations and integrity

`openDb` creates a `DatabaseSync`, enables foreign keys, uses WAL plus 5s busy timeout for file databases, and applies lexically ordered pending `.sql` files with `BEGIN IMMEDIATE` and migration tracking (`api/adapters/db.ts:11-49`). There are nine forward migration files `001`–`009`. No down migrations, checksum verification, migration backup guard or restore script was located. No database was opened or migrated during the audit.

Appendix B inventories **28 application tables + one migration metadata table**. UUID/text IDs are common; membership/contact/progress/invitation/grant/acceptance tables use meaningful composite or user keys. Foreign-key cascades are explicit on many dependent records; booking principals use default deletion restriction. Several cross-domain links are only text/JSON: service/brief references on bookings, job brief/booking IDs, Vault booking IDs, submission/review answers' nested file references, application portfolio arrays and moderation block report IDs. No DB CHECK enforces exactly one booking requester, booking lifecycle, or JSON shape (`db/migrations/001_init.sql:105-115`). Status columns and JSON `doc` duplicate state; `createBookingStore.save` updates both together but callers/SQL could diverge (`api/domains/marketplace/store.ts:10-16`).

Constraints include email/handle uniqueness (case-insensitive), positive service/budget/quote cents, bounded review rating, unique review booking, one application per job/creator, one pending creator publishing review, and one open copied-item report per reporter/item. Migrations add 24 explicit secondary indexes (verified by counting `CREATE INDEX` and `CREATE UNIQUE INDEX` declarations); autoindexes from PK/UNIQUE are separate and were not runtime-enumerated. No `STRICT` table declaration or monetary history ledger was located.

### 12.2 Transactions and write coordination

Explicit transactions protect migrations, initial account+membership creation, moderation resolution and course/lesson edits (`api/adapters/db.ts:28-33`; `api/domains/accounts/accounts.ts:165-178`; `api/domains/trust/verification.ts:363-375`; `api/domains/academy/academy.ts:321-343`). Job hiring and closing span multiple independent statements without a surrounding transaction (`api/domains/marketplace/jobs.ts:257-272`). File writes/deletion and SQL do not share an atomic boundary: Vault compensates an insert failure by deleting the new blob, but booking delivery writes Vault then booking; identity decision deletes documents before updating decision. Partial failure can leave incomplete state; behaviour is **INFERRED, not executed** (AUD-010).

WAL/busy timeout support one-host concurrent access, not a multi-instance shared-file deployment. Within one process synchronous operations serialize short SQL sections; `await` around upload/AI/image work can interleave read-modify-write sequences. No booking version column, compare-and-swap condition or general idempotency key table was found. No load/concurrent-write test result is asserted.

### 12.3 Stored versus derived versus volatile

| Kind | Information | Evidence / consequence |
|---|---|---|
| Stored | Users, memberships, token hashes/expiry, codes, contact flags, terms acceptance, profiles/services, asset hashes, drafts, jobs/applications/invitations, booking JSON/history/hold, reviews, manual decisions, learning progress | Migrations `001`–`009`; DB survives restart only if underlying storage persists |
| Derived | Completed-job counts, rating means, profile checklist, directory order, match scores/reasons, trust levels, Academy badges, earnings/charges/totals and monthly bars | `api/domains/creators/hub.ts:274-279,446-468,489-544`; `api/domains/marketplace/matching.ts:98-134`; `api/domains/payments/settlement.mjs:37-94`; `api/domains/academy/academy.ts:205-213` |
| Volatile | Campaign registration, token hashes, shown/confirmed state, awarded bonuses, purchases, fixed-window limiter counters, in-flight review-analysis set, AI client promise | `api/server.mjs:89-90`, `api/domains/campaigns/redemption.ts:60-63`, `api/http.mjs:68-78`, `api/routes/creator-review.mjs:22-23`; restart loses campaign attribution/bonus and limits |
| Browser only | Forms, unsaved edits, match results, navigation state draft job, landing audience choice in localStorage | `web/src/features/matching/MatchPage.tsx:17-18,41-48`, `web/src/features/landing/useAudience.ts:6-39`; reload can lose unfinished work |

Amounts are integer cents, predominantly ZAR; timestamps are ISO strings except explicitly epoch-ms values and job/booking date-only deadlines. Local browser display and UTC validation differ around date boundaries (`web/src/lib/format.ts:16-36`; `api/domains/marketplace/booking.ts:179-184`). No formal timezone policy or retention TTL service exists. Owner exports exist for Vault and simulated earnings, not a whole-account data bundle. No database/file backup or verified restore mechanism was located. Existing-state ERDs in Appendix E distinguish declared FKs from inferred references.

## 13. API and Integration Assessment

### 13.1 API contract

Appendix A enumerates **109 unique HTTP method/path patterns**: 45 GET, 56 POST, 4 PUT, 1 PATCH, 3 DELETE. Count every `router.get/post/put/patch/delete` registration in `api/server.mjs` and all nine `api/routes/*.mjs`, expand the bookings `transitions` loop into accept/approve/request-changes, count parameter patterns once (not every ID/channel/kind/query), and exclude SPA paths, framework-free commands and implicit OPTIONS/HEAD. All nine route factories are called unconditionally (`api/server.mjs:94-104`); some handlers subsequently reject based on feature configuration.

JSON bodies must be object-shaped and `application/json`; default 64 KiB, route-specific 1–128 KiB caps. Raw uploads require exact `application/octet-stream`, metadata in query parameters; no multipart parser or streaming upload pipeline. Domain validation handles roles, ownership, cents, enums, text lengths and date checks. Request schemas are hand-written, not machine-readable contracts. `readBody` stops retaining bytes over limit but continues reading to end before rejecting (`api/http.mjs:21-47`). No active probing was done.

Responses are arrays, objects, null, binary attachments, or 204; errors normally `{code,message}` with 401/403/404/409/410/413/422/429/507. Unknown errors 500; unmatched path/method only code. No API version prefix, contract generation, ETag, general pagination/cursor protocol or consistent envelope. Fixed-size lists include directory 100 after a 500-row pool, jobs/courses 100, admin trust queues 200; other personal lists are unbounded. Filtering and sorting vary by route (Appendix A).

Idempotency is specific: terms/enrolment/lesson progress/invites use conflict-ignore; repeated Studio approval no-ops; campaign confirmation deduplicates in memory. Booking create POST has no idempotency key; booking actions reject invalid repeat transitions; no payment-provider event deduplication exists. Job hiring catches malformed/absent JSON and substitutes `{}` (`api/routes/jobs.mjs:93-97`), unlike normal strict-body errors.

### 13.2 Integration inventory

| Integration | Purpose | Adapter / actual provider | Configuration names | Fallback | Status | Evidence |
|---|---|---|---|---|---|---|
| Google sign-in | Identity token verification | Browser GIS + `OAuth2Client`; Google | `GOOGLE_CLIENT_ID` | Email/password; no silent identity acceptance | Real integration code; live NOT VERIFIED | `api/routes/auth.mjs:28,46-68`; `web/src/features/auth/GoogleButton.tsx:23-41` |
| Gemini | Drafts, reranking/reasons, optional video analysis | `AiClient` / Google GenAI SDK | `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_FALLBACK_MODELS`, `AI_TIMEOUT_MS`, `AI_DISABLED` | Templates/ranking/manual video review | Real adapter; availability/quotas NOT VERIFIED | `api/adapters/ai/gemini.ts:38-88` |
| Contact email/SMS | Verification codes | `Messenger` / local logger | No provider keys; `DEMO_MODE` controls returned code | Log with masked target and plaintext code | LOGGING ONLY; interface exists | `api/adapters/messaging.ts:6-24`, `api/domains/trust/verification.ts:162-185` |
| WhatsApp | Desired notifications / manual sharing | No provider adapter | None located | User can copy/share Hub URL with own apps | NOT IMPLEMENTED service | `web/src/features/creator-hub/HubEditor.tsx:541-542`; searched adapter/routes |
| Payments | Simulated charge/hold/payout views | Pure settlement function; no provider | Hardcoded rates, no provider variables | Always simulated | SIMULATED, no sandbox gateway | `api/domains/payments/settlement.mjs:1-31`, `api/domains/marketplace/booking.ts:300-307` |
| Identity/CIPC | Review evidence | Local manual review, format/checksum validators | No provider variables | Admin review | No external verification integration | `api/domains/trust/checks.ts:29-64`, `api/domains/trust/verification.ts:206-298` |
| File storage | Private/public blob bytes | `BlobStore` / local disk, memory fake | `DATA_DIR` | No durability fallback | Real local persistence code | `api/adapters/storage.ts:18-52` |
| SQLite | Metadata/domain persistence | `DatabaseSync` / embedded database | `DATA_DIR` | Memory DB only for tests/scripts | Real embedded persistence | `api/adapters/db.ts:11-35` |
| Hosting/proxy | Static frontend/API routing | Vercel/Render declarations | `NODE_ENV`, `HOST`, `PORT`, `DATA_DIR`, `TRUST_PROXY`, `SEED_ON_START`, `DEMO_MODE` | Node can serve built SPA locally | CONFIGURATION ONLY | `vercel.json:4-18`, `render.yaml:3-31` |
| Course external media | Optional instructor HTTPS media link | Browser opens link; no server provider adapter | User course URL | Text-first lesson | Link-out feature, provider unspecified | `api/domains/academy/academy.ts:47-56`; `web/src/features/academy/LearnPage.tsx:156-160` |
| Analytics/monitoring | Pilot metrics/alerts | No analytics SDK, exporter or monitoring adapter located | None located | Manual inspection of raw domain records only | NOT IMPLEMENTED service | `api/server.mjs:94-104,163-171`; schema inventory |

Configuration values/credentials are deliberately omitted. Public OAuth client identifiers in configuration are not proof of valid origin settings. No provider interfaces for real payments or KYC were located. Messaging is the only interface-only operational communications seam; configured logger does not transmit anything externally.

### 13.3 Frontend/backend gaps

Backend-only functionality includes campaign/token/cashier APIs, `updateTerms` and mentor review commands (latter two have no API), Hub item PATCH/service DELETE without editor controls, and server bearer authentication without frontend use. Creator queue is reachable by direct route but lacks navigation. Frontend-only examples include landing cards/animations, mock invitation popups and sample figures. Business payment export is a copy claim without matching API/UI. No operational frontend request with a missing backend pattern was found; runtime contract correctness is NOT VERIFIED.

## 14. Authentication and Authorisation

### 14.1 Registration and login workflows

Email signup validates an email, 8–200 character password and name, plus business name for a business account. It transactionally creates the account/membership, then starts a session. There is **no phone-only signup or login path** in signup input, routes, forms or schema uniqueness rules. Phone is a later contact field; it is not a unique login identifier (`api/domains/accounts/accounts.ts:107-113,148-186`; migration `db/migrations/004_trust.sql:5-7`). No forgot-password, reset-token, email correction or account closure route was found in the complete endpoint inventory.

Google frontend loads GIS dynamically; backend verifies ID token audience and verified email before using the subject. A new subject needs account-type onboarding; an existing email is not automatically linked to Google (`api/routes/auth.mjs:46-68`; `api/domains/accounts/accounts.ts:189-196`). No successful live Google login is claimed. Email/password users must complete email and phone codes to pass direct-booking contact gates; Google bypasses only the email-code step.

Password hashes use salted scrypt (`N=16384,r=8,p=1`), NFKC normalization and timing-safe comparison; unknown users still trigger comparable hashing work. Session tokens contain 32 random bytes, persist only SHA-256 digest, expire after seven days, and are checked against fresh user/membership data. The cookie is HttpOnly, SameSite=Lax, root path, Secure only in production; optional bearer transport is accepted. Session renewal, device listing, revoke-all and MFA are not implemented (`api/domains/accounts/accounts.ts:31,54-76,139-145,225-239`; `api/routes/auth.mjs:5-10`; `api/server.mjs:126-138`).

Terms are accepted after authentication, before normal protected routes. Declining signs out rather than deleting the newly created account. Current terms are demo terms, exempting `is_demo` users; `terms_acceptances` is versioned. This is evidence of consent mechanics, not a production privacy notice or universal purpose-specific consent (`api/domains/accounts/terms.mjs:1-17`; `web/src/features/legal/TermsPage.tsx:43-69`).

### 14.2 Permissions and administrative access

Appendix C separates global roles (`learner`, `creator`, `client`, `manager`, `cashier`, `admin`) from business-scoped memberships, configured creator-reviewer IDs, instructor grants and booking-specific mentor assignment. A “business” account is a manager role plus membership, not a separate role enum. Instructor and mentor are **capabilities**, not global roles. A creator can also be learner; the model allows multiple roles/memberships even though self-service role changes are absent.

Backend permissions are authoritative. `requireBusinessRole` checks a specific business membership; a global manager/cashier string is insufficient. Bookings are visible to their creator or business manager/client requester, not all admins or assigned mentors (`api/domains/accounts/accounts.ts:33-50`; `api/domains/marketplace/booking.ts:140-158,437-448`). UI role navigation chooses admin first, then creator, then buyer; it does not expose a multi-role workspace switch (`web/src/components/layout.tsx:60-98`).

No ordinary administrator creation/grant workflow is located. Seeds create a fictional admin; creator publishing reviewers instead use environment IDs and must be non-demo accounts (`db/seeds/seed.mjs:128-143`; `api/routes/creator-review.mjs:39-45`). Turning demo mode off is necessary but does not establish operational admin provisioning, MFA or least-privilege procedures. Existing tests cover many role/ownership denials, but privileged deployment/access recovery is NOT VERIFIED.

## 15. Booking Lifecycle Assessment

### 15.1 Creation, agreement and persistence

Direct booking requires contact-verified requester, published service/profile, trusted server price and role permission. A manager can use an optional approved business brief; a client needs no business or brief. Fee/currency/scope/rights/date are copied into booking terms, not dynamically read from the service thereafter (`api/routes/bookings.mjs:114-139`; `api/domains/marketplace/booking.ts:231-281`). Direct service scope is the service **title**, not its full description/deliverables; the latter are displayed before booking but are not copied into `BookingTerms` (`api/routes/bookings.mjs:129-132`; `web/src/features/marketplace/BookService.tsx:69-70`). That leaves historical deliverable detail incomplete (AUD-016).

Job hiring uses the creator quote, job title+deliverables, job description, rights and deadline to create a `requested` booking; it does **not** accept it on the creator's behalf. Job status becomes hired before creator acceptance, with other applications declined. No rollback/reopen path after an unsuccessful booking exists (`api/domains/marketplace/jobs.ts:239-263`). The job's attached `brief_id` is not automatically passed by the current hire UI, which sends `{}`; a brief can be supplied via API, while copied job text remains (`web/src/features/jobs/JobDetail.tsx:132-135`; `api/routes/jobs.mjs:93-96`).

### 15.2 Actual transition table

All five booking states are persisted as a status column and in JSON; history embeds actor/time/from/to. `locked` and UI action flags are calculated. “Confirmed”, “completed”, “paid”, “held” and “expired” are not additional booking statuses.

| Current state | Action | Initiating actor | Preconditions | Next state | Side effects | Evidence |
|---|---|---|---|---|---|---|
| None | Request service booking | Own business manager or individual client | Contact verified at route; published offer; positive fee/date/scope/rights; no self-booking; approved brief if attached | `requested` | Snapshot terms, requirements, history; SQL save | `api/routes/bookings.mjs:114-139`; `api/domains/marketplace/booking.ts:231-281` |
| None | Hire application | Job business manager | Open job, submitted/shortlisted application; quote and future booking date validation | `requested` | Save booking, hired application/job, decline alternatives | `api/domains/marketplace/jobs.ts:239-263` |
| `requested` | `updateTerms` (domain only) | Either booking party | Validate patched terms | `requested` | Replace terms; no transition history entry; no exposed HTTP/UI | `api/domains/marketplace/booking.ts:284-298` |
| `requested` | Accept | Booked creator | Permitted transition | `accepted` | Terms logically locked; simulated secured hold/time; history | `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:144-156` |
| `accepted` | Approve shoot plan (domain only) | Assigned mentor | Mentorship assigned, correct actor | `accepted` | Plan approval metadata, repeat no-op | `api/domains/marketplace/booking.ts:309-330` |
| `accepted` or `changes_requested` | Approve exact work (domain only) | Assigned mentor | Plan approved, nonempty file reference | Same state | Work approval actor/time/fileRef | `api/domains/marketplace/booking.ts:333-351` |
| `accepted` | Deliver | Booked creator | Nonempty file; exact reviewed ref if mentored; upload/quota validation | `delivered` | Append delivery/history; store original in Vault; save document | `api/domains/marketplace/booking.ts:360-391`; `api/routes/bookings.mjs:174-188` |
| `delivered` | Request changes | Requesting manager/client | Nonblank note | `changes_requested` | History note; clear mentor work approval, preserve plan | `api/domains/marketplace/booking.ts:402-418` |
| `changes_requested` | Redeliver | Booked creator | Same delivery checks; fresh mentor work approval if applicable | `delivered` | Append new original/delivery; prior deliveries retained | `api/domains/marketplace/booking.ts:360-391` |
| `delivered` | Approve work | Requesting manager/client | Permitted transition | `approved` | History; settlement/review eligibility derived; no actual release event | `api/domains/marketplace/booking.ts:394-400`; `api/domains/payments/settlement.mjs:1-31` |
| `approved` | Leave review / creator reply | Requester / creator respectively | One review, rating 1–5; one reply | `approved` | Separate review row/reply | `api/domains/marketplace/reviews.ts:49-72` |
| Any state | Decline, cancel, expire, record no-show, open/resolve dispute, refund | No implemented actor/action | No transition/route/table found | Not available | No implemented handling | `api/domains/marketplace/booking.ts:14-19,124-131`; complete route/schema inventory |

```mermaid
stateDiagram-v2
    [*] --> requested: request service or hire applicant
    requested --> requested: updateTerms (domain only)
    requested --> accepted: creator accepts / simulated secured flag
    accepted --> accepted: mentor approvals (domain only)
    accepted --> delivered: creator uploads
    delivered --> changes_requested: requester asks for changes
    changes_requested --> delivered: creator redelivers
    delivered --> approved: requester approves
    approved --> [*]
```

“Final” means the current transition table has no next state; no archive/deletion is implied. Booking deadlines validate initial date but do not schedule expiry/no-show detection. `acceptBooking` does not recheck a past deadline. A requester can request changes indefinitely; no bounded revision count, non-approval escalation or response SLA exists. Booking decline differs from declining other job applications, which is implemented. There are no essential outbound lifecycle notifications. BR-05 is partial; BR-08 is not implemented. No replacement lifecycle is prescribed here.

## 16. Payments and Financial Logic

### 16.1 Classification and exact calculations

**No real money moves; no sandbox provider transactions exist.** Payment acceptance is a persisted `{status:"secured",simulated:true,at}` flag. Approval does not change that flag to released; it enables a settlement projection from approved booking terms. There is no payment intent, attempt, authorization, failure, refund, webhook, bank/card detail, payout or reconciliation implementation (`api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31`; schemas in Appendix B).

Services validate safe integer cents in R0.01–R100,000, fixed ZAR for creation; jobs and quotes use the same cap. Booking validation requires positive integer cents but not the stronger safe-integer cap itself, relying on route offer/quote sources (`api/domains/creators/hub.ts:244-261,400-403`; `api/domains/marketplace/jobs.ts:33-48`; `api/domains/marketplace/booking.ts:166-169`). AI content has no monetary authority. Commission is hardcoded in settlement and separately previewed in `web/src/features/marketplace/BookService.tsx:48,89-95`; no agreed commission-version field exists.

For an approved hypothetical **R1,000 (100,000 cents)** service with no campaign:

| Calculation | Unmentored | Mentored |
|---|---:|---:|
| Agreed service fee | R1,000 | R1,000 |
| Fee per side: `Math.round(feeCents/10)` | R100 | R100 |
| Business/client charge: fee + payer fee | **R1,100** | **R1,100** |
| Creator pool after creator-side fee | R900 | R900 |
| Mentor allocation: round(pool/5) | R0 | **R180** |
| Creator net | **R900** | **R720** |
| Platform: two fee amounts | **R200** | **R200** |
| Reconciliation (creator + mentor + platform) | R1,100 | R1,100 |

Basis: `simulatedSettlement`, `api/domains/payments/settlement.mjs:1-30`. The platform receives 20% of the service base in the calculation (R200), not a single total 10% commission. R200 is approximately 18.18% of the R1,100 payer charge, a different denominator. The supplied hackathon-proposal “10% total” statement is a **brief claim**; no separate original proposal proving that exact promise was located in this checkout. Current system-design/payment README explicitly say 10% per side. Final rates remain PRODUCT DECISION REQUIRED.

Campaign influencer lane adds R20 gross per eligible redemption up to R200 gross; each R20 attracts R2 payer fee, R2 creator deduction: payer R22, creator R18, platform R4. Mentor allocation remains on base creator pool, not bonus. Production lane has zero bonus (`api/routes/bookings.mjs:247-252`; `api/domains/campaigns/redemption.ts:133-148`). Token retry is idempotent only within the process; results are not persistent transactions.

### 16.2 Historical stability, exports and honesty

| Financial information | Storage / computation | Stability and interpretation |
|---|---|---|
| Service price | Persisted `services.price_cents` | Editable future offer price; old booking fee snapshot survives edits |
| Booking agreed fee/scope/rights | Persisted JSON terms | Stable unless booking document changes; no immutable DB ledger |
| Secured “hold” | Persisted booking JSON flag | Simulation only; never stores provider hold/release/refund reference |
| Commission, creator/mentor net, payer charge | Computed whenever read | Changing code rules changes historical projections; no policy snapshot/version |
| Campaign bonuses/sales attribution | Process maps, then summed | Lost at restart; previously exported totals can disagree after restart |
| Earnings JSON/CSV | Derived from approved bookings | Rows/totals say `simulated`; filename and payout column say simulated; no actual payment confirmation |
| Monthly earnings bars / held display | Browser aggregation/filter | Visualisation of simulated records, not analytics or reconciliation |

Evidence: `api/domains/marketplace/store.ts:10-16`; `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx:25-35,59-60,103-138`. CSV neutralises formula-like textual prefixes and quotes cells; tests assert a formula-like project is escaped. There is **no public earnings sharing route**; users can share the downloaded CSV, which correctly retains simulation markers. UI labels “Paid”, “paid out” and “Export income statement” coexist with the simulation badge, so the operational meaning needs clearer product language before real-user use (AUD-011). A genuine shareable completed-and-paid work record under BR-11 is only partial.

No refund arithmetic, reconciliation reports, payment failure handling or durable idempotency mechanism was found. Tests reconcile **simulated** amounts, not transactions (`tests/unit/payments/settlement.check.mjs:13-44`). Financial correctness for the required sandbox lifecycle is not established.

## 17. AI Functionality

| AI use | Data/prompt/output | Human control / unavailable behaviour | Evidence |
|---|---|---|---|
| Production planning | Project, goal, free-text budget/equipment/audience/platforms → outline/checklist/schedule/clips/captions | Saved draft, validated fields, explicit approval; deterministic template | `api/domains/studio/studio.ts:93-137,164-198,256-266,326-383` |
| Business brief | Business name, product/goal/audience/deliverables/timeline/location → brief | Manager edits/approves; attached booking rejects draft brief; template fallback | `api/domains/studio/studio.ts:106-149,201-220,269-274,336-344`; `api/domains/marketplace/booking.ts:245-246` |
| Creative matching | Need/budget plus up to ten public profile summaries, services/price, portfolio text and review quotes → known handles/reasons, optional job draft | User chooses whom to view/invite/hire; no stored approval step for displayed reasons; ranked fallback | `api/domains/marketplace/matching.ts:171-194,224-259` |
| Creator video review | Uploaded private MP4/WebM bytes as base64, explicit AI opt-in → timestamp/original/English/uncertainty/flag segments | Configured reviewer initiates; human decides, no auto-publication; unavailable means manual review | `api/routes/creator-review.mjs:106-144,156-180` |

The Gemini adapter uses a configured main/fallback chain, schema-guided JSON, JSON parsing, per-attempt abort and overall deadline logic; retryable model/quota/unavailable errors try another configured model (`api/adapters/ai/gemini.ts:27-88`). Default total budget is 20 seconds; model names/availability and whether SDK cancellation actually aborts provider work are NOT VERIFIED. Callers validate again and either return template/ranked output or manual-review error.

Studio and matching per-user/hour limits plus reviewer analysis limits reduce repeated calls; they are in-memory, do not cap total organisation spend or concurrent AI use, and reset at restart (`api/routes/studio.mjs:4-13`, `api/routes/jobs.mjs:6-9,65,86`, `api/routes/creator-review.mjs:22-23,112-125`). No provider budget alert, data-redaction adapter, prompt version audit or measured model quality exists. Sensitive instructions may be entered into free text; prompts advise against invented contacts/prices, but this is not data minimisation enforcement. Matching prompt explicitly treats need/profile content as data, and video prompt treats speech/text as untrusted. No provider invocation was performed.

Human approval is explicit for Studio publishing packs/attached briefs and review decisions. Matching reasons appear immediately; they are advisory recommendations, with manual invitation/hiring. If the principle requires prior approval of **every displayed generated sentence**, this is not met and needs product interpretation. Structured validation does not verify factual truth of a free-text reason. AI never determines service/quote amounts, commission, settlement or payout: those come from user-entered services/quotes and deterministic calculations. The main marketplace can operate without AI, but normal contact onboarding still needs a real messaging provider regardless of AI availability.

## 18. File Storage and Digital Assets

### 18.1 Current lifecycle

Raw bytes → authenticated creator upload → validate filename/size/quota → fingerprint original → synchronous disk blob → metadata insert (compensating blob delete on SQL failure). Original content types are unrestricted; byte sniffing limits **inline previews**, and Hub only accepts supported image signatures. Text/ZIP/audio/video can remain private or delivered; “supported” for storage is not “supported” for public portfolio. The code recognises GIF too, although some upload guidance lists only PNG/JPEG/WebP (`api/domains/vault/vault.ts:84-90,108-148`; `api/domains/creators/hub.ts:237-241`).

Hub item selection requires owner access. Public publication additionally requires explicit permission, review gate if enabled, and no moderation fingerprint block. `sharp` rotates and resizes to at most 1600×1600, limits input pixels to 40 million, flattens and re-encodes JPEG quality 82; no metadata preservation call, so EXIF/GPS is omitted from the public copy. Original stays intact and private. Public media requires both profile and item published; owner media preview returns original (`api/domains/creators/hub.ts:157-169,237-242,358-391,475-481`).

Unpublishing an item removes the public copy; deleting a portfolio item removes its DB row/copy but **not** the Vault original. Hiding a profile/item via moderation flips flags; it does not remove stored originals/public blob bytes. There is no exposed original-asset delete or account purge route. KYC documents are separate `kyc-*` blobs with admin access and post-decision deletion; collecting/pending cases persist indefinitely without automated cleanup. Academy task resubmission creates another Vault original and updates submission reference; old originals stay (`api/domains/academy/academy.ts:278-286`).

Export constructs an owner-only JSON archive with every available original as base64, metadata and integrity notice. Missing blobs are silently filtered, so successful export does not prove completeness or provide backup health evidence (`api/domains/vault/vault.ts:165-179`). At 50 MiB quota, base64 alone adds roughly one third before JSON/object copies; peak memory was not measured. Downloads also buffer complete files. No resumable upload, malware scanning adapter, video transformation, object-store lifecycle, encrypted blob configuration, storage reconciliation or backup/restore task was located. Existing `BlobStore` is a useful replaceable seam, not proof of durable operations. Sequence diagram: Appendix E.

### 18.2 Access, consent and capacity

Private Vault endpoints require creator role and owner match; booking files require party relationship; Academy task files require learner/instructor identity; ID evidence requires admin; creator review sample requires configured reviewer and pending non-self review. Public originals are never the intended route response. Consent timestamps exist for publication and identity; copied-work moderation stores fingerprints. Checks are demonstrated in test source, not execution. Cross-resource durability/deletion is not transactional with SQLite (AUD-010).

5 MiB upload limit applies to booking deliveries, review videos, evidence and Academy files. It is data-light but potentially unsuitable for the stated videography/podcasting deliverables; no realistic media acceptance evidence exists (AUD-017). Storage quota is enforced per creator Vault, not against verification documents or total disk usage. The Render declaration has a 1GB disk, so aggregate pilot capacity is NOT VERIFIED; no claim about actual provider quota or price is made.

## 19. Security Controls Assessment

This is a static defensive control review, not an exploitation assessment. “Absent” below means not located in the repository areas named; live edge/provider controls may exist but were not inspected.

| Control | Existing support / test evidence | Gap or verification limit |
|---|---|---|
| Password storage | Salted scrypt, timing-safe comparison, generic login failure; `api/domains/accounts/accounts.ts:54-76,199-205`; accounts unit `:12-19` | Recovery/MFA/privileged password policy absent; actual credentials not inspected |
| Sessions | 256-bit random token, digest storage, expiry/logout; `api/domains/accounts/accounts.ts:139-145,225-239`; unit `:48-61` | No revoke-all/device view; secure cookie depends on production env; transport NOT VERIFIED |
| Access control | Server owner/party/membership/admin gates and sample ownership; Appendix C; HTTP privacy/admin tests | No independent pilot admin provisioning/control-plane runbook; different reviewer/admin grants |
| CSRF | Required custom header for unsafe API methods, no granted cross-origin preflight; `api/server.mjs:118-121`; integration `:251-254` | Edge/origin arrangement and browser behaviour NOT VERIFIED; not a general Origin policy |
| Security headers/CSP | Built-web CSP, nosniff, referrer policy, COOP; Vercel equivalents; sandbox image responses | Policy permits inline styles for UI/GIS; headers are path/response-dependent, not identical for errors/dev notice; `api/server.mjs:43-49,153-170`, `vercel.json:11-20` |
| Input validation | Bounded JSON/binary input, field validation, SQL parameters, safe blob keys; `api/http.mjs:21-47`, `api/adapters/storage.ts:11-15` | Hand-written consistency varies; no generated schemas/formal contract verification |
| Rate limiting | Login/signup, contact send, Studio/matching, review analysis; code attempts/expiry | In-memory per-process; no general upload/report limiter or organisation cost cap located; `api/http.mjs:64-79` |
| Secrets | Server environment, `.env` ignore and Docker ignore; `.env.example` | No secret scanning CI/configured rotation policy located; secret values not read/reproduced |
| Administrative audit | Reviewer/admin/time/reason on verification, reports, courses, creator review; booking history | No unified append-only audit log, access log or privileged action alerts |
| Encryption in transit | HTTPS upstream rewrite, Google/Gemini clients | TLS termination/provider settings NOT VERIFIED; Node serves HTTP; no repository TLS certificate configuration |
| Encryption at rest | No DB/blob encryption implementation/configuration located | Host/disk encryption and key management NOT VERIFIED; file permissions are process/host defaults |
| File protection | Private routes, safe keys, size/pixel limits, separate public copies/EXIF removal; Hub/privacy tests | No malware scan, aggregate evidence quota or complete deletion/reconciliation workflow |
| Data retention/deletion | Sessions cleaned when starting/authenticating; successful codes deleted; KYC docs removed after decision | No TTL for pending/abandoned KYC or historical personal records; no account deletion/export-all |
| Backup protection | No backup task/runbook found | Off-site copy, encryption/access, restore and deletion from backups NOT VERIFIED |
| CI safeguards | Read-only GitHub permissions, no persisted checkout credentials, tests/build declared | Branch protection, review rules, dependency audit and deployed status NOT VERIFIED |

No evidence supports formal security certification. The scope of findings is pilot controls and missing operational outcomes, with particular attention to personal data and financial honesty. Further tests must be planned separately, without inferring that defensive test source already passed.

## 20. POPIA Technical Readiness

### 20.1 Preliminary personal data inventory

| Data category | Purpose | Storage location | Access | Retention | Deletion | Evidence |
|---|---|---|---|---|---|---|
| Names and email | Account/session/display | `users`, copied profile name | Account service; profile display public if published | No general TTL | No account API; FK behaviour only | `db/migrations/001_init.sql:4-11,48-58`; `api/domains/accounts/accounts.ts:166-171` |
| Phone/contact codes | Confirm contact | `users.phone`, `contact_codes.target/hash` | Owner trust view; server messenger | Code expiry 10m, rows not periodically purged | Success deletes code; expiry rejects | `api/domains/trust/verification.ts:135-143,162-203` |
| Password/session/Google subject | Authentication | `users.password_hash`, `sessions`, `google_identities` | Server only via intended APIs | Session 7d; Google/hash no TTL | Session logout/cleanup, no account-wide self-service | `api/domains/accounts/accounts.ts:139-145,225-239`; `db/migrations/002_google_identity.sql:1-4` |
| Identity details | Manual identity review/dedup | `verifications.details` legal name, DOB, masked ID and hash | Owner summary/admin | Indefinite record; no policy TTL | No review-data purge API | `api/domains/trust/verification.ts:206-220` |
| ID photos and selfies | Manual admin evidence | `verification_documents`, `kyc-*` disk blobs | Upload owner; document reads admin | Until decision; collecting/pending unbounded | Deletes blobs/rows on decision, no timed cleanup | `api/domains/trust/verification.ts:235-298` |
| Business registration | Business verification | Business name; registered name/CIPC in verification JSON, proof blob | Business owner/admin; public business labels | Details indefinite, proof until decision | Decision removes proof; no broader purge | `api/domains/trust/verification.ts:223-246,284-298` |
| Location/profile links | Discovery/service context | Profiles/jobs/Studio input JSON | Public profile; authenticated job readers; owner/business draft | No TTL | Profile correction/unpublish, no full account erasure | `api/domains/creators/hub.ts:283-321`; `api/domains/marketplace/jobs.ts:139-145`; `api/domains/studio/studio.ts:350-353` |
| Creative assets and metadata | Ownership/portfolio/delivery/learning | `vault_assets`, `asset-*`, `published-*` | Owner, booking parties, learner/instructor, configured sample reviewer; consented copy public | No original TTL | Portfolio copy removal only; original delete absent | `api/domains/vault/vault.ts:108-198`; `api/domains/creators/hub.ts:373-391`; `api/routes/bookings.mjs:191-208` |
| Booking/application/invitation data | Work agreement and selection | `bookings.doc`, jobs/applications/invites | Parties/own business; own application; other open-job facts | No TTL | No booking/account purge workflow | `api/domains/marketplace/jobs.ts:167-185,188-210`; `api/domains/marketplace/store.ts:29-40` |
| Earnings and reviews | Work credibility/export | Derived earnings; persisted booking fee/history/reviews | Earnings owner/requester; reviews public | No TTL | No earnings history or review self-delete API | `api/domains/payments/settlement.mjs:37-114`; `api/domains/marketplace/reviews.ts:49-83` |
| Consent/moderation | Permission and operational decisions | Terms, verifications, portfolio permission, creator-review answers/analysis, reports/blocks | Owner where exposed, admins/configured reviewers | No scheduled expiry | Domain actions remove some media, no comprehensive erasure | `db/migrations/009_terms_acceptances.sql:1-6`; `api/routes/creator-review.mjs:69-79`; `api/domains/trust/verification.ts:303-375` |
| Learning records | Course access/progress/credential display | Enrolments/progress/submissions; task Vault originals | Learner/instructor; selected badges public | No TTL | Course status can hide badge; not equivalent to deletion | `db/migrations/008_academy.sql:44-74`; `api/domains/academy/academy.ts:205-213` |
| Runtime logs | Diagnostics/code delivery simulation | Console → hosting log system (location NOT VERIFIED) | Server operators/provider (NOT VERIFIED) | Provider/org policy unknown | No app log purge | `api/adapters/messaging.ts:10-24`; `api/server.mjs:163-171` |
| Provider-shared content | Sign-in, drafting, matching, video analysis | Google/Gemini request data; provider storage unknown | Provider plus app | Provider policies NOT VERIFIED | No provider deletion/retention contract evidence | `api/routes/auth.mjs:55-64`; `api/domains/marketplace/matching.ts:171-194`; `api/routes/creator-review.mjs:119-120` |

Code hashes are not anonymisation guarantees; masked ID, DOB, legal name and linked document hashes remain personal-data considerations. Originals can contain embedded metadata and images of other people even where public copies strip EXIF. No actual personal records were inspected and no secret/credential values are reproduced.

### 20.2 Technical support versus organisational decisions

Data minimisation has real support: masked identity number/hash rather than raw number in the verification record, deletion after manual decision, private originals/separate public images, bounded prompts and explicit video-analysis opt-in. Purpose/consent mechanics exist for terms, identity review, publication and course rights. General free-text fields and stored originals can still contain more personal data; no automatic redaction exists.

User access/export covers Vault and simulated CSV. Correction covers creator profile/services and draft content; it does not cover email/legal identity or all account records. Deletion/retention support is incomplete, particularly abandoned sensitive evidence and whole-account closure. The UI consent says only outcome/fingerprint are kept, while legal name/DOB/masked ID/hash also remain; landing copy says “only the outcome” (`api/domains/trust/verification.ts:42-44,218-220`; `web/src/features/landing/content.ts:71`). That discrepancy needs resolution (AUD-005). BR-14 is a mandatory personal-information protection constraint regardless of BR-09's final priority or the choice between external verification and an approved manual process.

Organisational confirmation is required for responsible operator/contact, lawful purposes, notices, access requests, retention periods, incident response, controller/operator agreements, external transfers, permissions to process third-party assets and backups. `render.yaml:8` declares Frankfurt, making overseas hosting a design consideration; actual data location, Gemini processing location, Google contracts and provider retention are NOT VERIFIED. No legal compliance certification is offered. Existing demo terms explicitly require a production privacy notice (`docs/rebook/terms-and-conditions.md:47-55`).

## 21. Testing and Quality Assurance

### 21.1 Inventory and execution distinction

There are **15 unit files, one HTTP integration file and two E2E files = 18 test files** (helpers/configuration/fixtures excluded). Static test-call counting yields **118 `test(`/`it(` declaration sites**: 95 unit, 18 integration and five E2E. The Studio fallback declaration occurs inside a four-entry loop, so source-enumerated registrations are **98 unit + 18 integration + 5 E2E = 121 cases**. Seven `describe` suites in booking tests are excluded from case counts. No other registration loop or skip/todo modifier was located. Counts were calculated by source parsing and manual loop inspection, without importing tests. Appendix D gives file-level totals and evidence.

**During this audit:** 0 tests executed; passed 0 observed; failed 0 observed; skipped 0 runner-reported; all 121 unexecuted. Builds/typechecks are also NOT EXECUTED. No test report/coverage artifact or historical pass log was present in the enumerated tracked checkout; CI status was not queried. Thus “covered” below means assertions exist, not successful validation. Product gaps are not classified as failing tests; no test expectations were changed.

### 21.2 Coverage matrix

| Domain | Unit | Integration | E2E | Negative paths | Evidence | Gaps |
|---|---|---|---|---|---|---|
| Accounts/auth/terms | Hashes, signup, role, sessions, demo and Google subject linking | Signup/signout, code/header gates, required terms, bad Google input | New creator/learner signup and terms | Duplicate/input/unauthenticated/forbidden/expiry | Accounts unit; HTTP `:88-120,224-266,401-408,706-723`; E2E core `:13-167,237-285` | Real OAuth success, phone signup, recovery/admin provisioning absent |
| Contact/identity/business | Format/age, codes, consent, evidence deletion/gates | Admin-only evidence/decisions | Creator contact/identity path with demo admin | Wrong/expired code, missing consent/docs/role | Trust unit `:37-195`; HTTP `:362-399`; E2E core | Provider delivery/KYC integration, abandoned-record cleanup not exercised |
| Vault/assets | Ownership, metadata validation, export, persistence over same adapters | Private access, upload size/type, export byte hashes | Upload/hash/export | Wrong role/owner, oversized/empty input | Vault unit; HTTP `:101-108,224-258`; E2E core | Actual disk restart/corruption/restore and deletion, export missing-blob path |
| Hub/discovery/moderation | Consent/public copy/EXIF/handles/pricing/sample filtering; catalog sync | Public visibility, report/hide/republication block | Publish public portfolio; jobs use profiles | Missing permission/ownership/blocked copied item | Hub unit; jobs-reviews unit `:127-169`; HTTP `:525-562` | Video portfolio, mobile navigation and areas served |
| Studio/Gemini | Valid/invalid AI, templates, approval lock, ownership; retry classification/chain | Fallback, rate limit, fake video analysis | Template plan edit/approval | Invalid shape/access/locked state | Studio/Gemini unit; HTTP `:140-157,339-351,410-452` | Live SDK timeout/cancellation/model behaviour, generated factual accuracy |
| Matching/invites | Score/filter, fake AI ordering, unknown/duplicate handles, fallback, invite visibility | Fake AI and ranked endpoints, applicant exclusions | Match and job suggestion journey | Signed-out, invalid need, wrong manager | Matching unit; HTTP `:564-618`; E2E core `:218-234` | Text-only fallback relevance, data-light performance, actual AI quality |
| Jobs/applications | Verified gates, quote/hire/close/withdraw | End-to-end HTTP hiring and review | Business post → creator apply → hire | Unverified/apply duplicate/wrong actor | Jobs-reviews unit; HTTP `:454-523`; E2E core `:169-235` | Multi-statement fault injection, concurrent hires, unsuccessful booking recovery |
| Bookings/delivery/mentorship | Positive transitions, rights lock, invalid transitions, client and mentor rules | Positive loop, permissions, file delivery | Request → accept → deliver → approve | Wrong actor/state, early approval, missing file/note | Booking/client/mentor files; HTTP `:158-192,206-222`; E2E core | Missing BR-08 outcomes; upload interleaving; mentor HTTP/UI absent |
| Payments/earnings | Arithmetic, mentor split, currency totals, simulated CSV/formula cells | Calculated charge/CSV/bonus cap/replay | Simulated approval/CSV | Ineligible earnings/role and duplicate campaign amount | Settlement unit; HTTP `:193-204,268-311` | No sandbox payment attempts/failure/refund/reconciliation or durable historical amount tests |
| Campaigns | Own-business cashier, expiry/caps/retries/shown counts | Token confirmation/results/bonuses | None | Wrong actor/business/campaign/amount/expired token | Redemption unit; HTTP `:268-311` | Restart persistence and real sale verification absent |
| Academy | Teacher eligibility, rights/admin, progress, submissions/badges | Enrol/task/review/admin/grants | Learner course/task/instructor approval | Wrong owner/role, lessons incomplete, review status | Academy unit; HTTP `:620-704`; E2E core `:237-285` | Versioning, withdrawn-course effects, pilot exclusion mechanism |
| Landing/accessibility | No standalone UI unit suite located | Not applicable | Audience persistence, links, screenshots, reduced-motion scenarios | Limited browser assertions | `tests/e2e/landing.spec.ts:25-78` | No axe/WCAG audit, full keyboard matrix, budget Android or throttled network tests |
| Operations/privacy/analytics | No dedicated suites located | Some domain control assertions only | None dedicated | Not established | Config and existing domain tests | Restore drills, deletion-all, retention, metrics correctness, alerts, deployed headers |

### 21.3 Isolation and CI

Unit tests often use real in-memory SQLite and memory blob adapters, so the “unit” directory also exercises domain+SQL integration. Shared fixtures construct fictional actors; fake AI and injected messenger avoid provider use (`tests/helpers/fixtures.mjs:12-32`; `tests/unit/studio/studio.check.mjs:20-46`). HTTP tests seed an in-memory DB/store and start a local listener with fake/disabled AI; E2E starts a separate temporary-directory disk server and writes screenshots/trace artifacts (`tests/integration/api-journey.check.mjs:17-64`; `scripts/e2e-server.mjs:8-17`; Playwright config `:9-27`). These were not run under the audit restrictions.

CI declares Node 24, locked installation, typecheck, unit/API tests, web build, Chromium install and E2E on PR/push to `main`; AI disabled. No coverage command/threshold, deployment job, concurrency/fault-injection test or accessibility scanner was located. E2E screenshots are evidence-producing source calls, not existing measurements or reviewed visual baselines. Unit fixture databases are not consistently explicitly closed in the inspected tests; actual resource impact not verified.

## 22. Infrastructure and Deployment

| Component | Repository configuration | Operational facts / gaps |
|---|---|---|
| Development | `scripts/dev.mjs:6-24` probes port, runs seed and starts watched API + Vite | Automatically writes data; not used for audit |
| Single-process hosting option | `api/server.mjs:56-70,176-188` serves `web/dist` and API | Requires persistent DB/files, startup migration and optional seed; no run verified |
| Docker | Multi-stage Node 24 slim, npm ci/build/prune, copies runtime API/DB/web; root runtime user | No image built; no pinned image digest or dedicated non-root runtime; `Dockerfile:4-21` |
| Render | Docker web service, `main`, `starter`, Frankfurt, `/data` 1GB disk, `/api/health` | **Configuration declares a paid instance for persistence**; actual pricing/service/payment approval NOT VERIFIED; `render.yaml:3-31` |
| Vercel | npm build, `web/dist`, fixed HTTPS API rewrite and SPA fallback, CSP/headers | `.vercelignore` excludes API to avoid serverless route shadowing; deployment not verified; `vercel.json:4-20`, `.vercelignore:1-11` |
| Database/uploads | `DATA_DIR/rebook.sqlite`, `uploads`; WAL/busy timeout | Co-located single-host failure boundary; no remote DB or object storage declaration |
| Configuration/secrets | Optional env file, server key, demo/review/AI/proxy flags | No dedicated staging/production env templates or automated drift check; no provider keys copied into report |
| Health | GET `/api/health` returns `{ok:true}` | Liveness only: does not test DB, blob integrity, disk headroom or dependencies (`api/server.mjs:94`) |
| Logging/monitoring | Console startup/errors and AI fallback notices | No request correlation, metrics dashboard, alert config, log retention or incident procedure located |
| Recovery/rollback | Forward migrations; Git-hosted source/image recipe | No backup/restore/DR or rollout rollback plan; file+SQLite consistency and tested restoration NOT VERIFIED |
| CI/release | Checks on main changes | Deployment/branch protection/staging/canary/review enforcement not verified; no release pipeline job in YAML |

Render's comment about geographical closeness is a documentation claim, not validated provider-region analysis. Frankfurt configuration and Google/Gemini sharing require privacy/hosting decisions. Vercel and Render TLS, persistent storage, free-tier limitations and provider costs must be verified later by Cloud; no current price is assumed. The near-zero budget is incompatible with assuming this exact declared paid disk service is automatically approved (AUD-013).

No Compose file, cron, scheduled backup, external worker service, separate notification server or native mobile build was found. Existing deployment Mermaid diagram in Appendix E shows declared resources, labelled unverified, and optional single-container serving without suggesting a new architecture.

## 23. Non-Functional Requirements Assessment

| Requirement | Existing support / evidence | Missing controls | Verification limitations | Pilot impact |
|---|---|---|---|---|
| Scalability: tens of users | One Node process, indexed SQLite, WAL/5s timeout (`api/adapters/db.ts:11-16`; migrations) | Some unbounded lists, sync CPU/I/O, 500→100 directory filtering | No load test or capacity measurement | Plausible baseline; validate media/peak concurrency, no scale-driven rewrite established |
| Performance/data-light | Lazy routes, local fonts, public JPEG resizing, text lessons (`web/src/App.tsx:9-46`; `api/domains/creators/hub.ts:158-165`) | Original previews, multiple font weights, no responsive variants/resume/offline; all-in-memory exports | No bundle size/device/network benchmark | Slow/expensive media journeys possible; targeted measurement needed |
| Availability | Liveness endpoint and persistent disk declaration | Single backend/disk; no alerts/operating-hour incident process | No deployment/uptime evidence | Cannot yet assure working-hours service |
| Financial correctness | Integer cents, server price snapshot, tested-source arithmetic; simulation labels | No durable payment events/idempotency/refunds, historical rules recomputed | No sandbox transaction/fault verification | BR-06 blocked; no genuine earnings assertion supported |
| Security | Ownership/role gates, salted hashes, session digests, CSRF/CSP/rate limits | Privileged provisioning/MFA/central audit controls undefined | Static review only, deployed controls unknown | Security foundation useful; operational controls need decisions/validation |
| Privacy | Consent, private files, masked ID/hash, post-decision document removal | Pending evidence expiry, account deletion/full export/retention, notices/provider agreements | No legal/org/provider inspection | Personal data pilot must wait for resolved handling/operations |
| Recoverability | Local DB/files accessible as backup candidates | No coordinated backups/tested restore or recovery runbook | No restore drill or RTO/RPO measurements | Confirmed readiness gap; current disk is not a backup |
| Honesty | Simulated CSV/status/badges, template and sample notices | “Held/paid” copy and business export promise; fictional trust/landing examples | No user comprehension test | Users may overestimate operational protections |
| Accessibility: WCAG 2.2 AA objective | Semantic labels, focus, native dialog, live errors/toasts, reduced-motion config | Keyboard widget patterns/skip link and screen coverage incomplete | No automated/manual conformance audit | Cannot claim AA; QA/Frontend work required |
| Cost | Embedded DB/files, optional AI fallback, no framework service sprawl | Render paid plan, optional SMS/email/Gemini spend and limits | No current pricing/provider budget verification | Founder/Cloud decisions needed before provisioning |
| Maintainability | Single package, factories, pure booking functions, reused UI, tests | Route-domain mixing, Hub/Academy coupling, stale docs, hardcoded rules | Team experience/review capacity not measured | Focused refactoring more defensible than wholesale replacement |
| Delivery quality | npm lockfile, typecheck/test/build/browser CI (`.github/workflows/ci.yml:24-52`) | No verified CI pass, branch protection, staging/release rollback process | No checks executed or dashboard access | Configuration is a foundation, not deployable-change certification |

## 24. Business Requirements Traceability Matrix

### 24.1 Behaviour-level assessment

| ID | Individually assessed behaviours and overall rationale |
|---|---|
| BR-01 | Phone-number registration **NOT IMPLEMENTED**; later phone verification **SIMULATED delivery / implemented code rules**; budget-device/slow-network suitability **NOT VERIFIED**. Overall NOT IMPLEMENTED because the required registration path is absent. |
| BR-02 | Public profile, image samples, service/price maintenance **IMPLEMENTED**; geographic province/location fields **IMPLEMENTED**, explicit multiple areas served **PARTIALLY IMPLEMENTED**. Video/audio public samples unsupported. Overall partial. |
| BR-03 | Describe need in matching/job form, browse/filter creatives by service category and province/free-text location **IMPLEMENTED**. Township/radius relevance **NOT VERIFIED**, but described basic discovery exists. Overall implemented at source level. |
| BR-04 | Ranked/optional AI suggestions and explanation **IMPLEMENTED**; fallback present. Provider factual quality/location accuracy **NOT VERIFIED**. No automatic hire/price mutation. |
| BR-05 | Request and acceptance **IMPLEMENTED**, confirmation represented by accepted state; decline **NOT IMPLEMENTED**; relevant outbound notifications **NOT IMPLEMENTED**. Overall partial. |
| BR-06 | Hold on acceptance, approval-derived “release”/settlement **SIMULATED**; payment initiation, explicit release events, refund and failure path **NOT IMPLEMENTED**. No sandbox provider. Overall simulated rather than a working sandbox. |
| BR-07 | Eligible approved-booking requester only, one review, creator reply **IMPLEMENTED** with SQL uniqueness. Genuine payment not checked because payments simulated; review eligibility reflects completed approved work, not independently paid work. |
| BR-08 | No-show, non-approval escalation, cancellation, expiry, booking dispute/refund **NOT IMPLEMENTED**. Change-request loop exists but does not close unsuccessful bookings. |
| BR-09 | Local manual identity submission/review **IMPLEMENTED** with temporary document retention; established service **NOT IMPLEMENTED**; desired no-document-retention approach unmet. Overall partial. BR-09 remains SHOULD; proposed MUST elevation, external-service adoption and whether manual review remains acceptable under approved privacy/retention arrangements are unconfirmed. BR-14 remains mandatory independently. |
| BR-10 | Creator/person and business verification review, reports **IMPLEMENTED**; platform-wide booking monitor, disputes, refund oversight **NOT IMPLEMENTED**. Creator publishing reviewers use a different grant from admin. Overall partial. BR-10 remains SHOULD; proposed basic MUST elevation and minimum pilot dashboard scope are unconfirmed. Mandatory BR-08 dispute/unsuccessful-booking resolution remains relevant independently. |
| BR-11 | Approved job history and export CSV **IMPLEMENTED**, money **SIMULATED** and marked; genuine completed-and-paid proof/shareable record **NOT IMPLEMENTED**; no public earnings URL. Overall partial, with truthful export markers an existing strength. |
| BR-12 | WhatsApp notifications **NOT IMPLEMENTED**. SMS/email messaging abstraction **INTERFACE ONLY**; logging-based messaging is existing development behaviour. Operational notification delivery **NOT IMPLEMENTED**. Overall **NOT IMPLEMENTED**; priority remains COULD. |
| BR-13 | Pilot volume/completion/conversion/repeat/time-to-first/dispute definitions and measurement **DOCUMENTED ONLY** in supplied requirement; repository pilot metrics remain TBD. Some domain counts/timestamps could be queried, but no implemented pilot analytics pipeline/dashboard/event definitions. |
| BR-14 | Access checks/consents/minimisation/export fragments **IMPLEMENTED**; complete retention/correction/deletion/notice/provider controls missing or **NOT VERIFIED**. Overall partial technical readiness, no legal conclusion. |

### 24.2 Consolidated matrix

Paths below omit `api/domains/` or `web/src/features/` only where the full path is already named in the same row; Appendix F resolves grouped references. Test evidence denotes source only.

| ID | Requirement | Priority | Implementation status | Frontend evidence | Backend evidence | Database evidence | Test evidence | Remaining gap | Pilot impact |
|---|---|---|---|---|---|---|---|---|---|
| BR-01 | Phone registration | MUST | NOT IMPLEMENTED | `web/src/features/auth/SignUp.tsx:25,42-48,88-97` | `api/domains/accounts/accounts.ts:107-113,148-163` email required | `db/migrations/004_trust.sql:5-17` phone later, not login identity | Accounts unit `:21-46`, no phone signup case | Phone-first signup + actual delivery; device verification | Blocks required entry workflow |
| BR-02 | Profile/portfolio/services/prices/areas | MUST | PARTIALLY IMPLEMENTED | `web/src/features/creator-hub/HubEditor.tsx:83-166,351-478` | `api/domains/creators/hub.ts:283-428` | `db/migrations/001_init.sql:48-87`, `db/migrations/005_marketplace.sql:4-6` | Hub unit; HTTP public flow | Explicit areas served, relevant public media scope | Core asset mostly reusable |
| BR-03 | Describe/discover by service/area | MUST | IMPLEMENTED | Directory `:14-84`; `web/src/features/matching/MatchPage.tsx:24-79` | Hub `:489-544`, `api/domains/marketplace/matching.ts:76-86` | Profile/service category/location/province, job descriptions | Jobs-reviews unit `:127-158`; matching HTTP | Township relevance and real-user/mobile verification | Supports pilot discovery with coarse geography |
| BR-04 | Recommendations/reasons | MUST | IMPLEMENTED | `web/src/features/matching/Suggestions.tsx:61-89` | Matching `:98-145,224-259` | Computed from profile/work records; no match table | Matching unit, fake AI HTTP `:600-618` | Factual evaluation and geography/fallback limits | Useful optional-AI functionality |
| BR-05 | Booking lifecycle/notifications | MUST | PARTIALLY IMPLEMENTED | `web/src/features/marketplace/BookingDetail.tsx:103-149` | `api/domains/marketplace/booking.ts:124-131` | `db/migrations/001_init.sql:105-118`, JSON history | Booking unit, HTTP/E2E positive journey | Decline/outbound confirmation notifications | Core incomplete |
| BR-06 | Sandbox held payments | MUST | SIMULATED | `web/src/features/marketplace/BookService.tsx:89-95`, BookingDetail `:304-329` in marketplace | `api/domains/payments/settlement.mjs:1-31` | Booking simulated secured flag only | Settlement/campaign arithmetic assertions | Initiation/failure/release/refund/event trace | Required demonstration unavailable |
| BR-07 | Eligible completed-booking reviews | MUST | IMPLEMENTED | BookingDetail `:152-209` | `api/domains/marketplace/reviews.ts:49-72` | `db/migrations/005_marketplace.sql:44-54`, booking PK uniqueness | Jobs-reviews `:99-125`, HTTP `:497-510` | Runtime verification; future paid-vs-approved semantics | Core credibility foundation |
| BR-08 | Unsuccessful outcomes | MUST | NOT IMPLEMENTED | Only positive actions, `web/src/features/marketplace/BookingDetail.tsx:103-149` | Booking state union/table `:14-19,124-131` | No dispute/refund/unsuccessful-state entities | Invalid-transition tests do not implement missing behaviour | All required unsuccessful outcomes | Pilot blocker |
| BR-09 | Identity verification | SHOULD; proposed MUST unconfirmed | PARTIALLY IMPLEMENTED | `web/src/features/trust/VerifyPage.tsx:150-193,263-307` | `api/domains/trust/verification.ts:206-298` | `db/migrations/004_trust.sql:20-45` details and private evidence | Trust unit/HTTP manual-review checks | External integration absent; temporary document retention; external versus approved manual approach and retention decision pending | Conditional blocker for selected BR-09 approach; mandatory BR-14 privacy gaps independent |
| BR-10 | Basic administration | SHOULD; proposed basic MUST unconfirmed | PARTIALLY IMPLEMENTED | `web/src/features/admin/AdminPages.tsx:20-196` | Trust admin functions, no global booking/dispute/refund facade | Verification/report decisions; no dispute/refund tables | HTTP admin permissions `:362-399,525-562` | Monitoring, dispute/refund tools and real admin access | Conditional blocker for unconfirmed BR-10 minimum; mandatory BR-08 exception resolution independent |
| BR-11 | Shareable/exportable paid-work record | SHOULD | PARTIALLY IMPLEMENTED | `web/src/features/earnings/EarningsPage.tsx:47-138` | Settlement/CSV `:37-114` | Approved booking snapshots, no paid-event record | Settlement unit `:30-44`, HTTP `:193-204` | Genuine/direct-paid policy, immutable historical amounts/share semantics | Cannot provide verified income evidence |
| BR-12 | WhatsApp notifications | COULD | NOT IMPLEMENTED | `web/src/features/trust/VerifyPage.tsx:84-135` SMS/email code UI; copy/share Hub is not WhatsApp notifications | `api/adapters/messaging.ts:6-24` SMS/email abstraction INTERFACE ONLY; logger is development behaviour | Contact codes only; no message/outbox | Injected messenger in trust source | WhatsApp notifications and operational notification delivery NOT IMPLEMENTED; existing SMS/email abstraction preserved | WhatsApp optional; contact/booking notifications still dependencies |
| BR-13 | Pilot analytics | COULD; proposed SHOULD unconfirmed | DOCUMENTED ONLY | Home/earnings counts only; no pilot metrics screen | No metrics API in Appendix A | Raw timestamps/countable rows, no conversion/dispute tracking | No dedicated metrics tests | Metric definitions and collection/reporting | Pilot learning evidence unavailable |
| BR-14 | Personal-data protection | MUST / CONSTRAINT | PARTIALLY IMPLEMENTED | Consent/publication/terms/verify screens | Trust deletion, owner gates, exports; Sections 19–20 | Protected domain records; retention/closure absent | Privacy, EXIF and evidence deletion assertions | Policies, pending-doc cleanup, account lifecycle, backups/contracts | Personal-data pilot gate, no legal certification |

Schema evidence paths in the matrix are under `db/migrations/`; test filenames/line ranges resolve through Appendix D. **Classification totals (14 requirements):** IMPLEMENTED **3** (03,04,07); PARTIALLY IMPLEMENTED **6** (02,05,09,10,11,14); SIMULATED **1** (06); INTERFACE ONLY **0**; DOCUMENTED ONLY **1** (13); NOT IMPLEMENTED **3** (01,08,12); NOT VERIFIED **0 overall**. Individual unverified sub-behaviours remain visible above. No proposed priority elevation is treated as confirmed.

## 25. Simulated and Incomplete Functionality

| Feature | User-facing behaviour | Actual implementation | Classification | Pilot impact | Evidence |
|---|---|---|---|---|---|
| Held payments | “Secured” on accept, “released” on approval | JSON flag and post-approval projection; no provider/event | SIMULATED | Not BR-06 sandbox | `api/domains/marketplace/booking.ts:300-307`; `api/domains/payments/settlement.mjs:1-31` |
| Earnings/paid charges | Paid rows, total payout, income CSV | Derived simulated cents with explicit labels/status/filename | SIMULATED | Cannot be genuine income proof | `web/src/features/earnings/EarningsPage.tsx:67-75,118-138`; `api/domains/payments/settlement.mjs:103-114` |
| Phone/email delivery | UI says code sent | Logger includes code; demo mode returns it | LOGGING ONLY / demo simulation | Ordinary non-demo users cannot receive required codes | `api/domains/trust/verification.ts:174-185`; `api/adapters/messaging.ts:10-14` |
| Identity verification | ID-verified badge after decision | Human checks, checksum/age; seeded identities preapproved without actual documents | Manual real workflow; seeded verification DEMO ONLY | No established service or no-retention approach; adoption/manual acceptability pending; BR-14 mandatory | `api/domains/trust/verification.ts:206-298`; `db/seeds/seed.mjs:128-155` |
| Business verification | Business verified badge | CIPC pattern/manual proof; seeded fictional business approved | Manual real workflow; seeded verification DEMO ONLY | Not a CIPC registry lookup | `api/domains/trust/checks.ts:50-57`; seed `:128-155` |
| Demo account picker/admin | One-click fictional personas | Passwordless seeded IDs only behind demo gate | DEMO ONLY | Must remain unavailable for real pilot access | `api/domains/accounts/accounts.ts:208-222`; `web/src/features/auth/SignIn.tsx:90-109` |
| Fictional track record | Positive ratings/completed jobs | Seed inserts completed bookings/reviews using domain functions | DEMO DATA | Must not count as real pilot work | `db/seeds/seed.mjs:191-218`; Hub public sample label `:451-452` |
| Fictional photos/business galleries | Portfolio/avatars and gallery photos | Tracked AI-generated demo images | DEMO ASSETS | Provenance/content must stay clear | `web/public/photos/README.md:15-32`; `web/src/features/home/Home.tsx:10-49` |
| Landing cards/controls | People, prices, badges, held money, invitation | `faux.tsx` spans and static facts, no operational calls | ILLUSTRATIVE PLACEHOLDER | Real controls are elsewhere; examples should not imply deployment success | `web/src/features/landing/faux.tsx:10-77`; `web/src/features/landing/sections/Hero.tsx:64-92` |
| Landing matching | Animated query and recommendations | Hardcoded need/reasons and timer | MOCK EXAMPLE | Not evidence of live AI | `web/src/features/landing/sections/Matching.tsx:10-24,40-50,82` |
| Academy landing invitation | Badge then job invitation | Decorative sequence; real invitations require manager action | MOCK EXAMPLE | Does not automatically generate opportunities | `web/src/features/landing/sections/Academy.tsx:17-54` |
| Fixed earnings tile | R3,860 career example | Literal sample figure | DISPLAY ONLY | Not aggregate platform income | `web/src/features/landing/sections/AddOns.tsx:23` |
| AI templates/ranked fallback | Editable plan/brief/reasons | Deterministic functions; correctly source-labelled | TEMPLATE / real fallback, not provider AI | Useful without paid provider; text-only matching semantic limits | `api/domains/studio/studio.ts:153-220`; `api/domains/marketplace/matching.ts:120-145,226-230` |
| Fake AI/memory blobs | Valid-looking results in tests | Injected local stand-ins; not default production adapters | TEST DOUBLE | Test pass would not establish external integration | `api/adapters/ai/gemini.ts:91-108`; `api/adapters/storage.ts:38-52` |
| Campaign “sales”/bonuses | Token-confirmed sale and capped earnings | Cashier-entered amount, process maps, no POS/provider | DEMO SIMULATION / API ONLY | Lost on restart, can alter displayed earnings | `api/domains/campaigns/redemption.ts:107-152`; `api/server.mjs:89-90` |
| Cashier screen | Explains own-business redemption | Explanatory page only | PLACEHOLDER SCREEN | Not required pilot; backend exists without UI | `web/src/features/home/Home.tsx:67-68` |
| Mentored bookings | Mentor/share fields may be displayed | Pure domain commands only; no assignment/review route | BACKEND DOMAIN ONLY | Do not activate as usable journey | `api/domains/marketplace/booking.ts:309-351`; `api/routes/bookings.mjs:75` |
| Business payment export | Landing promises export for books | Payments screen/route lacks export | CLAIM ONLY | Misleading capability | `web/src/features/landing/sections/AddOns.tsx:15`; `web/src/features/earnings/PaymentsPage.tsx:12-50` |
| Refunds/reconciliation | Domain README opening suggests capability | No functions/routes/entities | DOCUMENTED ONLY | Core sandbox and unsuccessful-outcome gaps | `api/domains/payments/README.md:3`; Appendices A–B |
| Workers | Directory suggests background work | README only | DOCUMENTATION STUB | No scheduled retry/cleanup/backup | `api/workers/README.md:1-3` |
| Analytics | Pilot requirement metrics | Counts/charts are domain projections, not pilot analytics | DOCUMENTED ONLY overall | Conversion/repeat/disputes not measured | Pilot proposal `:52-64`; Section 24 |

Identity review itself is not a fake provider: it is a real manual file/decision workflow with simulated seeded approvals. Similarly, fallback templates are functioning software, correctly distinguished from actual AI generation. No real or sandbox payment-provider transaction was discovered.

## 26. Additional Undocumented Functionality

These features are missing from the supplied brief's main journey or underdescribed by old architecture documentation; some are explicitly named in the prompt's audit areas and current README. They are not new recommendations.

| Feature | Purpose/status/files | Integration | Pilot relevance / product clarification |
|---|---|---|---|
| Learner account with creator capabilities | Signup creates dual roles; `api/domains/accounts/accounts.ts:160-163` | Academy uploads go to same Vault/Hub | Academy out of scope; keep access semantics in scope decisions |
| Academy authoring/instructor grants | Free courses, rights declarations, admin review, progress/task feedback; `api/domains/academy/academy.ts:314-431` | Completed jobs/trust qualify teachers; badges affect Hub/discovery/matching | DEFER; confirm how visible features are treated during pilot |
| Configured creator publishing review | Work-sample Q&A, private media, appeals via resubmission, independent reviewer grant; `api/routes/creator-review.mjs:21-144` | Optional publication gate in Hub | Clarify necessity and staffing; differs from identity verification |
| AI video transcription/translation/flags | Optional uploaded sample to Gemini with consent; same route `:106-129,156-180` | Human publishing review only | Consent/processing decision if enabled |
| Copied-work moderation blocks | Report original link, capture title/fingerprint, prevent same creator republishing exact bytes; `api/domains/trust/verification.ts:312-375` | Hub publication and public media | Useful trust feature; confirm moderation/appeal policy |
| Job application resubmission/shortlist/quote | Withdraw/reapply, choose portfolio and quoted fee; `api/domains/marketplace/jobs.ts:188-263` | Hire creates booking | Job posting remains PRODUCT DECISION REQUIRED |
| Job invitation feed | Persistent, duplicate-safe invitation; `api/domains/marketplace/jobs.ts:280-298` | Suggestions → invitation → application | Useful if jobs included; no actual notification channel |
| Review replies/public rating aggregation | One creator reply plus recent reviews/means; `api/domains/marketplace/reviews.ts:65-83` | Hub/search/matching | Useful credibility detail beyond basic review requirement |
| Production versus influencer campaigns | Zero-bonus attribution or capped simulated bonuses; `api/domains/campaigns/redemption.ts:66-80,133-148` | Earnings/results projections | DEFER; no campaign UI or persistence |
| Individual clients | Book without a business; `api/domains/marketplace/booking.ts:238-244,274` | Same delivery/review/payment view | Confirm clients permitted in first township cohort |
| Portable Studio publishing pack | Download approved captions/ideas as text; `web/src/features/studio-ai/DraftPage.tsx:134-141` | Manual publication, not social provider integration | Studio inclusion decision |
| Local file fingerprint comparison | Browser SHA-256, nothing uploaded; `web/src/features/vault/VaultPage.tsx:206-229` | Compares Vault metadata | Vault inclusion decision; integrity only |
| Versioned demo terms gate | Regular account must agree before workspace; `api/domains/accounts/terms.mjs:1-17` | Actor middleware, public raw-doc rendering | Existing mechanism reusable, production notice/content unresolved |
| Dual-audience landing/persistence | URL/localStorage audience and illustrative stories; `web/src/features/landing/useAudience.ts:18-42` | Public marketing/navigation | Pilot copy and honesty review needed |

No native app, external calendar/chat, premium course charging, government lookup, live payment, formal learner placement or operational analytics service was located. Public profile social links and course media are user-authored links, not additional integrated providers.

## 27. Technical Debt and Maintainability

The strongest reusable decisions are explicit service composition, a pure booking domain, ownership-aware adapters, small error/HTTP helpers, SQL migrations, safe binary download helpers, public-image separation, and tests spanning domains and full journeys. These reduce the burden for a part-time team. SQLite and `node:http` are proportionate choices unless later verification establishes a specific incompatibility.

| Concern | Implementation evidence | Consequence / preliminary outcome |
|---|---|---|
| Broad route responsibilities | `api/routes/bookings.mjs:10-298` mixes views, lifecycle, delivery, earnings, campaigns; creator-review embeds SQL and prompts | Harder ownership/review; clarify responsibilities incrementally |
| Cross-domain SQL | Hub queries reviews/Academy/booking data (`api/domains/creators/hub.ts:446-468,489-502`); Academy checks bookings (`api/domains/academy/academy.ts:154-158`) | Deferring Academy cannot mean deleting tables/modules blindly |
| Document JSON integrity | `bookings.doc` plus duplicated lookup/status columns; nested references lack FKs | Business rules/test rigor needed; no DB lifecycle guarantees |
| Uncoordinated writes | Hiring/closing, delivery and identity evidence deletion span resources (`api/domains/marketplace/jobs.ts:257-272`, `api/routes/bookings.mjs:174-187`, `api/domains/trust/verification.ts:292-297`) | Recovery/concurrency outcome gaps; tests lack fault/restart evidence |
| Duplicate business/catalog rules | Two copies of catalog lists, multiple fee displays/calculation locations | Sync test helps constants; commission may drift without agreed contract |
| Historical projections | `api/domains/payments/settlement.mjs:1-31` recomputes hardcoded policy; campaign maps volatile | Historical earnings not stable operational records |
| Runtime/tooling | Experimental TS transform flags, untyped `.mjs`, frontend sourcemaps (`package.json:5-17`, `web/vite.config.ts:10-14`) | Verify Node/library compatibility and source-map exposure policy; choice alone is not debt |
| UI async conventions | Some secondary errors suppressed, local state/retained hook data (`web/src/lib/auth.tsx:21-39`; `web/src/features/studio-ai/DraftPage.tsx:89-92`; `web/src/lib/useApi.ts:4-32`) | Stale display and interrupted forms need realistic journey tests |
| Hardcoded/demo coupling | Demo avatar maps, static landing personas, seed upgrade logic and faux reviews (`web/src/features/home/Home.tsx:10-49`; `db/seeds/seed.mjs:191-218`) | Must distinguish sample data from pilot data and metrics |
| Documentation/ownership | Stale PRODUCT exclusions, sparse domain READMEs; no located code-owner map | Student workstream handoffs harder; audit baseline is input, not owner assignment |
| Unused/disconnected paths | No HTTP callers of mentor approvals/updateTerms; item PATCH/service DELETE not exposed in editor | Preserve/defer explicitly; not evidence that all such code should be removed |
| Background/operations abstractions | Workers README only, messenger logger, disk store without backups | Operational work still required even if demo succeeds |

No material TODO/FIXME implementation markers were located by search; most explicit TBDs are in the pilot proposal. Absence of TODOs does not mean completeness. Frontend components reuse primitives well, though `HubEditor.tsx` is 557 lines and `BookingDetail.tsx` 332; size alone is not a defect. No circular dependency failure was demonstrated; the audit did not prove the import graph acyclic. The listed coupling is directly evidenced, not a claim of a discovered circular runtime fault.

## 28. Preliminary Keep, Refactor or Rebuild Assessment

### 28.1 Scale and interpretation

**XS:** local, narrowly bounded adjustment/review. **S:** focused component work and checks. **M:** multi-file/domain changes with integration and tests. **L:** cross-domain lifecycle/operational work. **XL:** broad multi-workstream programme. **UNKNOWN:** depends on unresolved scope/provider/policy. These are relative sizes, not days, staffing promises or summed delivery estimates. A row's effort describes likely remediation of that component, not a final plan. Rebuild is narrowly scoped to unsuitable execution capabilities; all dispositions are preliminary.

### 28.2 Component matrix

| Component | Current condition | Disposition | Pilot treatment | Reason | Evidence | Rough effort | Confidence |
|---|---|---|---|---|---|---|---|
| Accounts/memberships | Useful email/role foundation | REFACTOR | ACTIVE | Phone entry and account lifecycle missing | `api/domains/accounts/accounts.ts:148-186` | M | High |
| Authentication/sessions | Sound primitives, no recovery/admin setup | REFACTOR | ACTIVE | Complete operational identity/access paths | `api/domains/accounts/accounts.ts:139-145,225-239` | M | High |
| Terms/consent gate | Demo version only | REFACTOR | ACTIVE | Production content/notice and consent meanings need approval | `api/domains/accounts/terms.mjs:1-17` | S | High |
| Contact verification | Good code rules, no delivery | REFACTOR | ACTIVE | Required gate must be reachable normally | `api/domains/trust/verification.ts:162-203` | M | High |
| Identity review | Manual and retains evidence | REFACTOR | PRODUCT DECISION REQUIRED | External-service versus approved manual approach/retention and priority unresolved; BR-14 mandatory | `api/domains/trust/verification.ts:206-298` | UNKNOWN | High |
| Business verification | Format/manual proof review | REFACTOR | ACTIVE | Eligibility/provider/privacy and admin procedures | `api/domains/trust/verification.ts:223-257` | M | Medium |
| Vault | Owner archive/export useful | REFACTOR | PRODUCT DECISION REQUIRED | Recovery/deletion/media size; delivery dependency persists | `api/domains/vault/vault.ts:108-198` | M | High |
| Creator Hub/services | Connected publication/storefront | REFACTOR | ACTIVE | Areas/media/UI/state boundaries | `api/domains/creators/hub.ts:283-428` | M | High |
| Publishing review | Flag-gated real workflow in routes | REFACTOR | PRODUCT DECISION REQUIRED | Reviewer access/navigation/retention and scope | `api/routes/creator-review.mjs:21-144` | M | Medium |
| Discovery/catalog | Filters/aggregates useful | REFACTOR | ACTIVE | Township relevance, fixed pool/caps | `api/domains/creators/hub.ts:489-544` | S | Medium |
| Matching | Explainable fallback and bounded AI | REFACTOR | ACTIVE | Validate text/local relevance/reasons | `api/domains/marketplace/matching.ts:207-259` | S | Medium |
| Studio | Draft/approval/fallback connected | REFACTOR | PRODUCT DECISION REQUIRED | Optional scope/provider data/cost decisions | `api/domains/studio/studio.ts:297-399` | S | Medium |
| Jobs | Working post/browse/close | REFACTOR | PRODUCT DECISION REQUIRED | Workflow and scope agreement, expiry/edit decisions | `api/domains/marketplace/jobs.ts:124-155,266-273` | M | High |
| Applications/hiring | Working quote/selection flow | REFACTOR | PRODUCT DECISION REQUIRED | Coherent atomic hiring/recovery | `api/domains/marketplace/jobs.ts:188-263` | M | High |
| Invitations | Durable duplicate-safe narrow feed | KEEP | PRODUCT DECISION REQUIRED | Good current behaviour if jobs included | `api/domains/marketplace/jobs.ts:280-298` | XS | High |
| Booking lifecycle | Good pure positive state machine | REFACTOR | ACTIVE | Required alternative outcomes absent | `api/domains/marketplace/booking.ts:124-131` | L | High |
| Deliverables | Owner originals/party access | REFACTOR | ACTIVE | Upload coordination, limits, terms detail | `api/routes/bookings.mjs:174-208` | M | High |
| Work reviews | Eligibility/uniqueness/reply rules | KEEP | ACTIVE | Work-based credibility foundation | `api/domains/marketplace/reviews.ts:49-83` | S | High |
| Payment execution/held-funds simulator | Flag/projection only | REBUILD | ACTIVE | Fundamentally lacks sandbox transaction lifecycle; preserve arithmetic reference | `api/domains/marketplace/booking.ts:300-307`; `api/domains/payments/settlement.mjs:1-31` | L | High |
| Earnings/CSV | Honest simulation export | REFACTOR | ACTIVE | Genuine/stable paid-work record model pending | `api/domains/payments/settlement.mjs:37-114` | M | Medium |
| Campaign/redemptions | In-memory tested-source demo | REFACTOR | DEFER | Volatile attribution; no required pilot journey | `api/domains/campaigns/redemption.ts:60-63` | M | High |
| Academy | Substantial integrated workflow | REFACTOR | DEFER | Scope excluded; hiding/decoupling and lifecycle considerations | `api/domains/academy/academy.ts:102-433` | M | Medium |
| Administration | Trust/course/report queues only | REFACTOR | ACTIVE | Booking/dispute/refund operations absent; BR-10 minimum/elevation unconfirmed, BR-08 mandatory | `web/src/features/admin/AdminPages.tsx:20-196` | L | High |
| Reporting/moderation | Useful evidence/block mechanism | REFACTOR | ACTIVE | Persistent profile enforcement, appeals/policy | `api/domains/trust/verification.ts:303-375` | S | Medium |
| Operational messaging adapter | Logger cannot deliver | REBUILD | ACTIVE | Replace operational stand-in; retain Messenger interface | `api/adapters/messaging.ts:6-24` | M | High |
| Mentorship rules | Pure, isolated, no usable journey | KEEP | DEFER | Not needed; preserve tested rules without activating | `api/domains/marketplace/booking.ts:309-351` | XS | High |
| SQLite/migrations adapter | Indexed, FK/WAL/transaction support | KEEP | ACTIVE | No pilot evidence requiring engine replacement | `api/adapters/db.ts:11-49` | S | High |
| Blob storage adapter | Clear seam, synchronous local disk | REFACTOR | ACTIVE | Recovery/deletion/reconciliation required | `api/adapters/storage.ts:18-35` | M | High |
| Gemini adapter | Optional, deadline/fallback chain | KEEP | PRODUCT DECISION REQUIRED | Useful seam; provider/config verification remains | `api/adapters/ai/gemini.ts:38-88` | S | Medium |
| Google identity adapter | Verified-token flow in code | KEEP | ACTIVE | No replacement justified; live configuration unverified | `api/routes/auth.mjs:46-68` | S | Medium |
| React shell/UI/API hooks | Shared components/lazy pages | REFACTOR | ACTIVE | Mobile paths, errors/accessibility/performance verification | `web/src/App.tsx:9-46`; `web/src/components/layout.tsx:60-152` | M | Medium |
| HTTP router/helpers | Small reusable transport | KEEP | ACTIVE | Adequate basis; no framework move justified | `api/http.mjs:21-120` | S | High |
| CI/test scaffolding | Checks configured, not run | KEEP | ACTIVE | Good starting gates; execute/extend as behaviour changes | `.github/workflows/ci.yml:24-52` | S | Medium |
| Docker runtime | Build recipe, root process | REFACTOR | ACTIVE | Runtime/storage/privilege and recovery decisions | `Dockerfile:4-21` | S | Medium |
| Vercel configuration | Static build/proxy/security headers | KEEP | PRODUCT DECISION REQUIRED | Fits current SPA, actual hosting/budget unverified | `vercel.json:4-20` | S | Medium |
| Render configuration | Paid single disk/backend declaration | REFACTOR | PRODUCT DECISION REQUIRED | Budget, region, storage and recovery confirmation | `render.yaml:3-31` | M | High |

**36 component recommendations: KEEP 9; REFACTOR 25; REBUILD 2.** These count matrix rows, not the 25 functional domains. No XL work is asserted without sufficient evidence. New missing capability is not silently represented as an implemented component.

### 28.3 Existing isolation/disable mechanisms

`DEMO_MODE=0` disables picker and hides fictional profiles/jobs/courses through domain filters, but does not disable Academy or campaigns. `AI_DISABLED=1` disables Gemini calls while keeping Studio templates and deterministic matching; it does not remove Studio screens. `CREATOR_REVIEW_ENABLED=0` makes publishing-review handlers return unavailable and removes one Hub link; route declarations remain. Standard booking creation does not assign mentors, so mentorship is effectively dormant. No feature flags were located for Jobs, Academy, campaigns, Vault or Studio as whole product areas (`api/server.mjs:82-104`; `api/config.mjs:21-44`; `web/src/components/layout.tsx:60-98`). Existing boundaries help isolate them, but disabling routes/navigation and separating shared data would require future authorised work. Nothing has been disabled in Phase 1.

## 29. Findings and Risk Register

Severity follows the supplied pilot definitions. “Blocker” is against the specified pilot, not an instruction to implement now. For the BR-09/BR-10 entries, confirmed gaps under mandatory constraints are distinguished from conditional blockers dependent on an unconfirmed identity approach or administrative minimum; further-verification gates identify missing evidence. BR-09 and BR-10 remain SHOULD with proposed MUST elevations unconfirmed; BR-14 privacy and BR-08 unsuccessful-booking/dispute resolution remain mandatory independently. Recommendations state required outcomes; they do not approve a target architecture, legal policy or scope change. Unless marked INFERRED, implementation gaps below are VERIFIED IN CODE through the cited positive boundary and complete inventories.

### AUD-001 — Phone-first registration is absent

- **Category / severity / affected:** Requirements; **HIGH**; accounts/signup; BR-01. Signup requires email, and phone is only a later verification field (`api/domains/accounts/accounts.ts:107-113,148-163`; `web/src/features/auth/SignUp.tsx:88-97`; `db/migrations/004_trust.sql:5-17`). No phone auth route located.
- **Impact:** Intended phone-first users cannot register as required; phone identity/verification semantics must be established. **Direction:** deliver an approved, accessible phone-registration outcome and clarify account recovery without altering existing tests to conceal the gap.
- **Workstream:** System Design, Frontend, Systems Integration, QA. **Confidence:** High. **Further verification:** product flow and provider/budget decisions required; absence in source confirmed.

### AUD-002 — Ordinary onboarding depends on undelivered contact codes

- **Category / severity / affected:** Core workflow/integration; **CRITICAL**; trust/messenger/booking gates; BR-01/05/12. Only default messenger logs codes; `demoCode` is returned only in demo mode, while direct booking and personal identity require contact verification (`api/server.mjs:81`; `api/adapters/messaging.ts:10-14`; `api/domains/trust/verification.ts:71-74,180-185,206-208`; `api/routes/bookings.mjs:116-118`).
- **Impact:** New non-demo users have no operational delivery channel for mandatory gates; staff would need manual log intervention. Plaintext codes also enter operator logs. **Direction:** establish reliable approved contact delivery, honest delivery status and failure handling; essential booking notifications need their own completion.
- **Workstream:** Systems Integration, System Design, Cloud, Frontend, QA. **Confidence:** High. **Further verification:** actual provider and delivery checks needed later; no provider accessed.

### AUD-003 — Unsuccessful bookings have no supported resolution path

- **Category / severity / affected:** Lifecycle; **CRITICAL**; booking/job operations; BR-05/08. Only requested/accepted/delivered/changes_requested/approved exist (`api/domains/marketplace/booking.ts:14-19,124-131`); endpoints contain no decline/cancel/expire/no-show/dispute/refund actions (Appendix A).
- **Impact:** Required outcomes cannot be represented or administered; participants can be left indefinitely pending or awaiting changes. A hired job has no supported reopen/recovery path. **Direction:** agree and support required unsuccessful outcomes with actor permissions, history and operational resolution; preserve positive lifecycle rules.
- **Workstream:** System Design, Data Engineering, Systems Integration, Frontend, QA. **Confidence:** High. **Further verification:** stakeholder outcome policies required; no runtime test can supply missing states.

### AUD-004 — Payment simulation is not the required sandbox lifecycle

- **Category / severity / affected:** Financial requirements; **HIGH**; payment execution; BR-06. Acceptance writes a secured simulation flag and approval enables arithmetic; no initiation/attempt/failure/refund/release event/provider (`api/domains/marketplace/booking.ts:300-307`; `api/domains/payments/settlement.mjs:1-31`; Appendices A–B).
- **Impact:** Pilot demonstration cannot cover all required sandbox scenarios; no financial transaction trace exists. No actual loss of money is alleged because money is not processed. **Direction:** agree sandbox/direct-payment scope, then demonstrate all required payment outcomes with traceable non-live records and explicit simulation boundaries.
- **Workstream:** System Design, Systems Integration, Data Engineering, QA. **Confidence:** High. **Further verification:** product-owner interpretation and sandbox acceptance tests later.

### AUD-005 — Sensitive evidence retention and consent claims are incomplete

- **Category / severity / affected:** Privacy/identity; **CRITICAL**; verification and personal-data lifecycle; BR-09/14. ID+selfie files persist until a manual decision, with no expiry/withdrawal cleanup; retained legal name/DOB/masked number/hash exceed wording that says only outcome/fingerprints remain (`api/domains/trust/verification.ts:42-44,218-220,235-298`; `web/src/features/landing/content.ts:71`; no cleanup worker).
- **Impact:** Real applicants could leave sensitive evidence indefinitely; the desired no-document-retention model is unmet, and consent text misstates remaining information. These privacy concerns remain material under mandatory BR-14 regardless of BR-09's priority. **Direction:** confirm external verification versus an acceptable manual process under approved privacy/retention arrangements, resolve retention/access/deletion controls, align notices with actual processing, and prove removal for abandoned/closed cases before collecting real pilot evidence. External-service adoption and BR-09's proposed MUST elevation remain unconfirmed; their model-specific blocker is conditional.
- **Workstream:** System Design, Data Engineering, Systems Integration, Cloud; product/privacy owner. **Confidence:** High. **Further verification:** organisational policies and actual host protection unknown; no legal certification implied.

### AUD-006 — No demonstrated database-and-file recovery process

- **Category / severity / affected:** Recoverability; **HIGH**; SQLite/blob storage/deployment; BR-14 and ownership/availability principles. Disk and DB share `DATA_DIR`; repository has no backup job, restore drill or runbook (`api/config.mjs:18-28`; `api/adapters/storage.ts:18-35`; `render.yaml:11-14`; scripts/workers inventory).
- **Impact:** One storage loss could remove portfolios, original work and booking evidence; persistent disk alone does not provide recovery. **Direction:** establish protected consistent backups, restore procedure and evidence of successful restoration appropriate to pilot size.
- **Workstream:** Cloud, Data Engineering, QA. **Confidence:** High for repository gap. **Further verification:** external backup controls and recovery objectives NOT VERIFIED.

### AUD-007 — Historical financial projections are not stable financial records

- **Category / severity / affected:** Financial integrity; **HIGH**; settlements/earnings; BR-06/11. Fees snapshot, but hardcoded commissions and mentor net recompute on reads; no financial-event/policy version (`api/domains/payments/settlement.mjs:1-31,37-94`; `api/domains/marketplace/store.ts:10-16`).
- **Impact:** Rule changes could alter older income/charge exports; no reconciliation basis for genuine work/payment records. **Direction:** establish agreed historical record meaning and stable traceability before sharing amounts as genuine earnings; confirm commission rather than choose it here.
- **Workstream:** System Design, Data Engineering, Systems Integration, QA. **Confidence:** High; future rule-change consequence INFERRED. **Further verification:** historical stability/fault tests after requirements agreement.

### AUD-008 — Campaign restart loses attribution and bonus totals

- **Category / severity / affected:** Persistence; **MEDIUM**; campaigns/earnings; BR-11 and deferred scope. Maps hold all campaigns/tokens/redemptions/purchases (`api/server.mjs:89-90`; `api/domains/campaigns/redemption.ts:60-63`); earnings sum current map (`api/domains/payments/settlement.mjs:42`).
- **Impact:** Restart removes simulated bonuses and results; exports can disagree. **Direction:** keep deferred/demo-only semantics clear; durable attribution required only if later activated as operational feature.
- **Workstream:** System Design, Data Engineering, QA. **Confidence:** High. **Further verification:** runtime restart not performed; code volatility explicit.

### AUD-009 — Administration cannot operate core exception workflows

- **Category / severity / affected:** Operations/access; **HIGH**; admin/reviewer surfaces; BR-10/08. Admin has trust/report/course queues; no global booking/dispute/refund operations or ordinary admin provisioning; reviewer IDs use a separate mechanism (`web/src/components/layout.tsx:61-67`; `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `db/seeds/seed.mjs:128-143`).
- **Impact:** Staff cannot oversee/resolve required pilot exceptions through supported tools; demo admin is not production administration. Mandatory BR-08 dispute/unsuccessful-booking resolution remains relevant regardless of BR-10's final priority. **Direction:** define minimal pilot operator powers, provisioning, protection and audit trail, including monitoring and resolutions. BR-10 remains SHOULD; its proposed basic MUST elevation and minimum administrative dashboard scope require product-owner confirmation. Missing functions are confirmed gaps; blockers specific to that unconfirmed dashboard minimum are conditional.
- **Workstream:** System Design, Frontend, Systems Integration, Cloud, QA. **Confidence:** High. **Further verification:** proposed priority elevation and staffing/access policy require confirmation.

### AUD-010 — Related writes and uploads lack complete coordination

- **Category / severity / affected:** Data consistency; **HIGH**; jobs, delivery, evidence; BR-05/06/14. Hiring performs independent statements (`api/domains/marketplace/jobs.ts:257-262`); delivery reads before awaited upload then saves (`api/routes/bookings.mjs:174-187`); evidence deletion precedes decision update (`api/domains/trust/verification.ts:292-297`). Store has unconditional upsert, no revision predicate (`api/domains/marketplace/store.ts:10-16`).
- **Impact:** **INFERRED:** failure/interleaving can leave mismatched job/booking/file/decision state or overwrite later booking changes. No destructive/fault testing was performed. **Direction:** establish atomic/coordinated outcome and retry/recovery semantics and verify representative failure/concurrent cases.
- **Workstream:** Data Engineering, Systems Integration, System Design, QA. **Confidence:** High for code structure, medium for untested failure manifestations. **Further verification:** required, with authorised isolated fixtures later.

### AUD-011 — Some product copy exceeds implementation

- **Category / severity / affected:** Honesty/contracts; **MEDIUM**; landing/earnings/job copy; BR-06/11/14. Business export claim lacks screen/API (`web/src/features/landing/sections/AddOns.tsx:15`; `web/src/features/earnings/PaymentsPage.tsx:12-50`); “Paid”/income statement alongside simulation (`web/src/features/earnings/EarningsPage.tsx:72,118,138`); job hire copy says terms lock at hire, but booking remains requested (`web/src/features/landing/sections/HowItWorks.tsx:80-85`; `api/domains/marketplace/jobs.ts:247-262`).
- **Impact:** Users may overestimate money protection, historical evidence and operational communications. **Direction:** align claims and labels to actual events/capabilities and approved pilot model; retain existing explicit CSV simulation markers.
- **Workstream:** Frontend, System Design, product owner, QA. **Confidence:** High. **Further verification:** comprehension/browser review and copy approval later.

### AUD-012 — Mobile navigation and accessibility need task verification

- **Category / severity / affected:** Mobile usability/accessibility; **MEDIUM**; app shell/widgets; BR-01/02/14 indirectly. Sidebar hidden below 1024px, only tab-marked entries visible; several core tools are not tabs and reviewer queue has no nav; full keyboard tab/radio interactions absent (`web/src/styles/app.css:112-129`; `web/src/components/layout.tsx:60-98,136-139`; `web/src/components/ui.tsx:225-235`).
- **Impact:** Budget-phone users may struggle to reach/operate all tools; WCAG objectives not demonstrated. **Direction:** validate complete 390px tasks and keyboard/screen-reader access, then address evidenced obstacles.
- **Workstream:** Frontend, QA. **Confidence:** Medium (static concern). **Further verification:** browser/assistive technology/device required; no measured failure claimed.

### AUD-013 — Declared hosting requires budget and location decisions

- **Category / severity / affected:** Cost/deployment/privacy; **MEDIUM**; Render/Vercel; pilot cost constraint, BR-14. Render declares paid starter/disk and Frankfurt (`render.yaml:7-14`); Vercel forwards to a fixed backend hostname (`vercel.json:8`).
- **Impact:** Near-zero budget and processing location cannot be assumed approved; missing disk/cost decision risks availability/durability. **Direction:** verify actual hosting, permitted expenditure, location and storage operations before committing pilot infrastructure.
- **Workstream:** Cloud, founders, System Design. **Confidence:** High for configuration only. **Further verification:** actual provider resources/prices/approval required, no quoted current costs.

### AUD-014 — Product and architecture documentation conflict

- **Category / severity / affected:** Documentation; **LOW**; handoff docs; all workstreams. PRODUCT excludes jobs/Academy while README/code implement them; system design omits expanded domains/manual ID; old test path wrong (`PRODUCT.md:43-52`; `README.md:13-21`; `docs/rebook/system-design.md:30-51`; marketplace README `:27`).
- **Impact:** Parallel student work may begin from wrong assumptions. **Direction:** team reconciles approved scope and implementation baseline in later authorised documentation work; this audit preserves existing documents.
- **Workstream:** System Design, PM, technical leads. **Confidence:** High. **Further verification:** document ownership/scope approval needed.

### AUD-015 — Acceptance evidence is incomplete despite useful test sources

- **Category / severity / affected:** Verification; **MEDIUM**; QA/CI; all BRs. 121 statically enumerated cases; CI exists, but no executed results in this audit or located tracked reports. No dedicated restoration, retention, sandbox failure/refund, full accessibility or pilot metrics suite found (Section 21; `.github/workflows/ci.yml:39-52`).
- **Impact:** Working-source claims cannot establish pilot acceptance or current pass status. **Direction:** produce focused current validation evidence in an authorised environment; distinguish missing product behaviour from environment failures/tests.
- **Workstream:** QA, all technical leads. **Confidence:** High for evidence boundary. **Further verification:** required; not evidence that existing tests fail.

### AUD-016 — Direct-booking deliverable detail is not snapshotted

- **Category / severity / affected:** Agreement integrity; **HIGH**; direct service booking; BR-05/11. Offer scope is `service.title`; booking terms omit service deliverables/description while prebooking screen shows them (`api/routes/bookings.mjs:129-132`; `api/domains/marketplace/booking.ts:47-54`; `web/src/features/marketplace/BookService.tsx:69-70`). Jobs explicitly include deliverables (`api/domains/marketplace/jobs.ts:250-251`).
- **Impact:** Later disputes/work records lack exact promised deliverable text after service edits/deletion. **Direction:** confirm minimum agreement content and retain the agreed version consistently across direct/job bookings.
- **Workstream:** System Design, Data Engineering, Frontend, Systems Integration, QA. **Confidence:** High. **Further verification:** required acceptance criteria/product agreement.

### AUD-017 — Media limits and export cost are unvalidated for target services

- **Category / severity / affected:** Performance/product fit; **MEDIUM**; Vault/delivery/portfolio; BR-01/02. All originals/deliveries capped 5 MiB, public portfolio images only, private previews original and export base64-buffered (`api/domains/vault/vault.ts:6-9,165-179`; `api/routes/bookings.mjs:184`; `api/domains/creators/hub.ts:237-241,387-391`).
- **Impact:** Typical video/audio deliverables may exceed cap; slow data/device memory may impede export. **Direction:** validate representative pilot assets/devices and establish appropriate data-light asset outcomes; no benchmark invented.
- **Workstream:** Frontend, Cloud, Systems Integration, QA, product owner. **Confidence:** Medium for fit impact; high for limits. **Further verification:** realistic samples/device/network measurement needed.

### AUD-018 — Pilot learning metrics are not implemented

- **Category / severity / affected:** Analytics; **MEDIUM**; reporting; BR-13. Repository pilot metrics are TBD; no analytics routes/entities or conversion/dispute events (`docs/rebook/pilot-proposal.md:52-64`; Appendices A–B). Existing counts do not measure a funnel.
- **Impact:** Team cannot evaluate conversion/repeat usage/time-to-first/disputes consistently. **Direction:** agree definitions and demonstrate collection/reporting while minimising personal data.
- **Workstream:** Data Engineering, System Design, QA, PM/product owner. **Confidence:** High. **Further verification:** proposed elevation and definitions require confirmation.

### AUD-019 — Reusable modular and honesty controls exist

- **Category / severity / affected:** Existing strength; **INFORMATIONAL**; domain/adapters/UI; BR-02/04/07/11/14. Pure booking rules, injected factories, owner checks, public copies/EXIF removal, source-labelled fallbacks and simulated CSV (`api/domains/marketplace/booking.ts:124-158`; `api/server.mjs:74-91`; `api/domains/creators/hub.ts:158-169`; `api/domains/payments/settlement.mjs:103-114`).
- **Impact:** Targeted work can reuse valuable behaviour and tests; technology replacement is not justified by this audit. **Direction:** retain proven seams and protect behaviour during future changes.
- **Workstream:** All technical workstreams. **Confidence:** High. **Further verification:** execution/acceptance still needed.

### AUD-020 — Excluded features lack complete pilot isolation switches

- **Category / severity / affected:** Scope/maintainability; **MEDIUM**; Academy/jobs/campaigns/shared data. All route factories register unconditionally, navigation includes Academy/Teach, Hub/matching query badges; only narrower flags exist (`api/server.mjs:94-104`; `web/src/components/layout.tsx:77-79`; `api/domains/creators/hub.ts:464-468`; `api/domains/marketplace/matching.ts:109-110`).
- **Impact:** Hiding a link alone does not isolate excluded capabilities; deleting tables would break included reads. **Direction:** agree pilot exposure and isolate using explicit reviewed outcomes if required, preserving existing functionality and records.
- **Workstream:** System Design, Frontend, Data Engineering, QA. **Confidence:** High. **Further verification:** product inclusion decisions required.

### AUD-021 — AI/data/cost and advisory approval semantics remain open

- **Category / severity / affected:** AI governance; **MEDIUM**; Studio/matching/review; BR-04/14, human-approval principle. Prompts send free text/public profiles/reviews; opted-in private video can be sent; limits reset in memory; matching reasons are displayed without stored approval (`api/domains/marketplace/matching.ts:171-194,240-255`; `api/routes/creator-review.mjs:106-120`; `api/http.mjs:68-78`).
- **Impact:** Provider sharing/cost assumptions and interpretation of human approval are unsettled; factual text not guaranteed by schema validation. **Direction:** confirm allowed data/notice/budget and advisory-versus-published approval meaning, then validate permitted use without making AI a financial authority.
- **Workstream:** System Design, Systems Integration, Cloud, product/privacy owner, QA. **Confidence:** High for behaviour, medium for policy implications. **Further verification:** provider contracts/availability and product decisions required.

### Consolidated risk register

| ID | Finding | Severity | Requirement | Pilot blocker | Workstream | Confidence |
|---|---|---|---|---|---|---|
| AUD-001 | Phone registration absent | HIGH | 01 | Yes | System Design / Integration / Frontend | High |
| AUD-002 | Contact delivery blocks ordinary onboarding | CRITICAL | 01/05/12 | Yes | Integration / Cloud / Frontend | High |
| AUD-003 | No unsuccessful booking resolution | CRITICAL | 05/08 | Yes | System Design / Data / Integration / Frontend | High |
| AUD-004 | No complete sandbox payment lifecycle | HIGH | 06 | Yes | Integration / Data / QA | High |
| AUD-005 | Sensitive evidence lifecycle/claims incomplete | CRITICAL | 09/14 | Confirmed BR-14 privacy gate for real personal-data collection; selected BR-09 model conditional | System Design / Data / Cloud / product | High |
| AUD-006 | Recovery not demonstrated | HIGH | 14/NFR | Yes | Cloud / Data / QA | High for gap |
| AUD-007 | Unstable historical financial projections | HIGH | 06/11 | Yes for genuine records | Data / Integration / System Design | High / impact inferred |
| AUD-008 | Campaign state volatile | MEDIUM | 11/deferred | No if deferred | Data / System Design | High |
| AUD-009 | Admin operations/access incomplete | HIGH | 10/08 | Confirmed BR-08 resolution gap; BR-10 dashboard minimum conditional/product decision required | System Design / Frontend / Cloud | High |
| AUD-010 | Related writes not fully coordinated | HIGH | 05/06/14 | Resolve/verify before pilot | Data / Integration / QA | High structure, medium outcome |
| AUD-011 | Claims exceed actual services | MEDIUM | 06/11/14 | Copy correction before exposure | Frontend / product | High |
| AUD-012 | Mobile/accessibility task gaps unverified | MEDIUM | 01/02/NFR | Acceptance evidence required | Frontend / QA | Medium |
| AUD-013 | Hosting cost/location unapproved | MEDIUM | 14/cost | Decision gate | Cloud / founders | High config |
| AUD-014 | Stale/conflicting documentation | LOW | All | No alone | System Design / PM | High |
| AUD-015 | Acceptance evidence incomplete | MEDIUM | All | Verification gate | QA / technical leads | High |
| AUD-016 | Direct booking scope snapshot incomplete | HIGH | 05/11 | Agreement gate | System Design / Data / Integration | High |
| AUD-017 | Media/data-light fit unvalidated | MEDIUM | 01/02 | Sample/device gate | Frontend / Cloud / QA | Medium |
| AUD-018 | Pilot analytics absent | MEDIUM | 13 | Depends on priority confirmation | Data / PM | High |
| AUD-019 | Reusable foundations | INFORMATIONAL | Multiple | No | All | High |
| AUD-020 | Excluded features not fully isolatable by flags | MEDIUM | Scope | Exposure decision | System Design / Frontend / Data | High |
| AUD-021 | AI sharing/cost/approval semantics | MEDIUM | 04/14 | If AI enabled | Integration / Cloud / product | High behaviour |

## 30. Pilot Readiness Assessment

**NOT READY FOR PILOT** under the supplied BRs. Static evidence is sufficient to confirm missing core behaviours; lack of runtime checks does not reduce those confirmed gaps to merely unknown. The application remains useful as a clearly labelled fictional demo. No readiness percentage is assigned.

1. **Existing strengths:** connected positive journey, real SQLite/file persistence code, explicit private/public assets, service/quote price authority, verified-booking review rules, optional AI with fallbacks, meaningful test sources and CI scaffold.
2. **Confirmed blockers:** phone registration; non-demo contact delivery; unsuccessful booking lifecycle; sandbox initiation/failure/refund/traceability; privacy/evidence retention and notice mismatch under mandatory BR-14; no demonstrated recovery; mandatory BR-08 exception-resolution gaps and incomplete booking agreement snapshot. These do not depend on enterprise-scale assumptions.
3. **Required engineering outcomes:** coherent lifecycle/persistence/retry semantics, essential notifications, stable record meanings, controlled personal-data lifecycle, usable privileged operations, mobile/accessibility acceptance and realistic media handling. Exact designs belong to later authorised phases.
4. **Product decisions / conditional blockers:** direct payment versus sandbox, final commission, external identity verification versus acceptable manual verification under approved privacy/retention arrangements, and minimum pilot administrative functionality. BR-09 and BR-10 remain SHOULD; both proposed MUST elevations are unconfirmed. Unmet conditions of the selected identity approach or confirmed dashboard minimum would be conditional blockers; BR-14 privacy controls and BR-08 dispute/unsuccessful-booking resolution are mandatory independently. Vault/Studio/jobs inclusion, public earnings meaning, media scope, informal businesses and individual clients also remain product decisions.
5. **Infrastructure decisions:** approved budget/hosting/location, persistent storage/capacity, backup protection/restore objectives, provider delivery/AI quotas and privileged access management.
6. **Further verification:** focused existing checks and missing acceptance scenarios, browser/device/network/accessibility, provider integration, migration/backup/restore, concurrency/fault behaviour, actual deployed environment and operational policies. None completed in this phase.
7. **Deferrable:** Academy/teaching, campaigns/cashier/redemption and mentorship; optional AI drafting according to scope decision. Core asset/booking dependencies must be preserved when deferring standalone Vault/Academy exposure. No deletion recommendation follows simply from exclusion.

## 31. Workstream Dependencies and Responsibilities

These are proposed coordination responsibilities, not assignments to named people or an implementation schedule. The supplied team has nine workstreams but names only six technical ones; unnamed workstream responsibilities remain PM-confirmed.

| Workstream / stakeholder | Evidence-based input needed | Depends on / supplies |
|---|---|---|
| Founders/product owner | Scope, commission, payment meaning, identity/no-docs policy, media/cohort, spending approval | Supplies decisions to all leads; cannot be inferred from old PRODUCT.md |
| Project manager | Priorities (including proposed elevations), Gate 1/2 acceptance owners, part-time capacity and decision log | Coordinates cross-workstream dependencies and review of this draft |
| System Design | Reviewed current baseline, agreement/lifecycle/role boundaries, explicit decisions and acceptance language | Needs product decisions; provides contracts for Data/Integration/Frontend/QA/Cloud |
| Data Engineering | Schema constraints/references, atomicity/history, retention/deletion/export, pilot metric definitions | Needs approved lifecycle/financial/privacy semantics; works with Cloud on backups |
| Systems Integration | Phone/contact delivery, notifications, sandbox/identity contracts, AI controls | Needs provider/scope/budget choices and agreed data contracts |
| Frontend | Complete mobile tasks, honest payment/verification copy, role/reviewer navigation, error/accessibility flows | Needs stable contracts and allowed pilot exposure |
| Quality Assurance | Current test execution evidence, BR acceptance coverage, lifecycle/fault/privacy/device/provider scenarios | Needs authorised isolated environment and agreed requirements; reports gaps without rewriting expectations |
| Cloud | Actual deployment/runtime/storage, approved cost/region, secrets/logs/alerts, recovery and release procedure | Needs data volumes/retention and budgets; supplies deployed evidence |
| Privacy/operator owner (role to confirm) | Operator details, notices, retention/access/deletion/third-party procedures | Necessary for BR-14 and identity decisions; technical workstreams cannot self-certify legality |

## 32. Outstanding Product and Technical Questions

No stakeholder decision below is answered by this report. Each question identifies the future design outcome it blocks.

| Owner to clarify | Question | Dependent decision |
|---|---|---|
| Founders/product owner | Is the pilot sandbox held-payments only, direct-payment recording, or both? What constitutes “paid” without live processing? | Financial record, release/refund demonstration and BR-11 meanings |
| Founders/product owner | Is commission one total 10%, current 10% each side, or another agreed structure? Are mentor/bonus rates relevant? | Transparent charges and stable historical calculations |
| Product owner/System Design/Integration | Will external identity verification be adopted, or is manual verification acceptable under approved privacy/retention arrangements? Does the desired no-document-retention approach also exclude temporary receipt/proxying? Is the proposed BR-09 elevation from SHOULD to MUST approved? All remain unconfirmed. | Identity workflow, provider/data-retention contracts and admin powers; mandatory BR-14 controls apply regardless |
| Product owner | Is standalone Vault included? What records/files must creators always retain/export if it is hidden? | Workspace scope and shared delivery/Academy storage dependency |
| Product owner | Is Studio AI included, and which data may be sent to Gemini? Does approval principle include displayed recommendation reasons? | AI availability/cost/privacy and approval boundaries |
| Product owner | Are job posts/applications/invitations included? What happens to hired jobs after creator decline/cancellation? | Discovery-to-booking contract and exception handling |
| Founders/Integration/Cloud | What phone-registration/SMS/email budget is approved, who pays and which essential messages must be delivered? | BR-01 onboarding, BR-05 notifications and channel fallback |
| Founders/PM | Should this repository be public or private, and what process permits changing visibility? | Repository governance and allowed publication of internal operational docs; visibility not checked remotely |
| Founders/Cloud | What hosting budget is approved? Is declared paid Render disk/Frankfurt deployment acceptable? | Actual pilot hosting, region, recovery and expenditure |
| PM/product owner | Is BR-10's proposed elevation from SHOULD to basic MUST approved, and what minimum administrative functionality is required for the pilot? Both remain unconfirmed. Is BR-13 analytics SHOULD confirmed, and what evidence is required at each gate? | Scope/acceptance ordering for the part-time team; mandatory BR-08 dispute/unsuccessful-booking resolution remains independent of BR-10 priority |
| Product owner/System Design | What are policies for decline, cancel, expiry, no-show, non-approval, dispute/refund and review eligibility after exceptions? | Required lifecycle/permissions and notification contracts |
| Product owner | Which township/service area, informal-business eligibility and individual-client cohort are supported? Does CIPC proof exclude intended businesses? | Geography/discovery and verification gates |
| System Design leads | What minimum agreement content must be retained (deliverables, rights, revisions, dates), and what can be revised before acceptance? | Direct/job booking snapshots and terms API exposure |
| System Design/product owner | Is publishing review mandatory or optional? Who can review, how are appeals handled, and how does it differ from identity verification? | Separate admin/reviewer grants and mobile queue access |
| Data Engineering lead | What retention/deletion/anonymisation rules apply to raw originals, pending evidence, hashes, DOB, reviews, bookings and consent records? | Data lifecycle/FK changes/export/deletion outcomes, including backups |
| Data Engineering/product owner | Define volume/completion/conversion/repeat/time-to-first/disputes, exclude seeds and specify reporting audience/cadence. | Pilot analytics contracts, minimisation and test assertions |
| Systems Integration lead | Which adapters can use approved sandbox providers, with what retries, callbacks and failure evidence? | Integration acceptance and durable event semantics |
| Frontend lead | Can each core creator/business/admin/reviewer task be completed at 390px? What keyboard/screen-reader/device matrix applies? | Navigation/accessibility/performance acceptance |
| QA lead | Which authorised environment can execute tests and generate artifacts? What baseline CI results and missing-negative-path checks will be reviewed? | Evidence-backed readiness rather than source-presence claims |
| Cloud/Data leads | What recovery objectives, backup interval/protection, restore drills, disk quotas/log retention and operating-hours support are required? | Recoverability/availability acceptance and capacity |
| Cloud lead | What is actually deployed, which env flags/origins are set, and how are admins/secrets provisioned/revoked? | Real deployment, OAuth, privileged access and rollout validation |
| Product owner | What realistic photo/audio/video sizes and portfolio formats must the pilot support, and what should happen at quota? | File limits/data-light delivery contract |
| PM/technical leads | Who owns modules, contract review and coordinated migrations/releases across roughly 11 part-time developers? | Gate 1 handoffs and sustainable parallel delivery |
| Privacy/operator owner/founders | Who is the operator/contact, and what notices, provider agreements, external-transfer and incident procedures are approved? | Personal-data collection gate; no legal assumptions |

## 33. Recommended Inputs for Phase 2

Use the audited commit, endpoint/table/role/test inventories, current diagrams, BR behaviour gaps and findings as a reviewed baseline. Obtain decisions from Section 32 before treating optional/excluded modules as required or selecting a provider/commission/hosting model. The next phase should begin with agreed scope, outcome semantics, data ownership/retention and acceptance evidence, with each cross-workstream contract traceable to an owner.

Preliminary dispositions are review inputs, not approved architectural decisions. Existing good interfaces and pure rules deserve explicit preservation criteria. Runtime validation should be planned in an authorised disposable environment, preserving existing test expectations unless a requirements change is approved. This report does not start that work or design a target architecture.

## 34. Conclusion

Rebook has a coherent, reusable positive prototype journey and broader implemented functionality than its older documentation suggests. Required pilot exception handling, operational contact delivery, sandbox financial lifecycle, privacy/recovery controls and acceptance evidence remain incomplete. The evidence supports targeted preparation and carefully scoped replacement of operational stand-ins; it does not establish a need to rewrite the application or change database/framework technology. Phase 1 ends with this draft for System Design team review.


## Appendix A — Complete API Endpoint Inventory

**109 method/path patterns**, counted as in Section 13. `S` means authenticated actor **and current terms accepted** (demo identities exempt); `Session` means authentication without the normal terms gate. Public unsafe routes still require the custom `x-requested-with` header. Path variables/query values do not create extra endpoints. Status is static code status, not deployment verification. Every row links its exact registration site; shared domain guards are described in Sections 11 and 14.

### server registrations (2)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/health` | Liveness | Public | Any | `api/server.mjs:94` | Implemented; not dependency health |
| GET | `/api/config` | Public runtime flags/client ID | Public | Any | `api/server.mjs:95` | Implemented |

### academy registrations (19)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/academy/courses` | Published course catalogue | Public | Any | `api/routes/academy.mjs:7` | Category filter; cap 100 |
| GET | `/api/academy/courses/:id` | Course outline/full view | Optional actor | Public; enrolled/owner/admin sees text | `api/routes/academy.mjs:8` | Published/visibility rules |
| GET | `/api/academy/me` | Learning dashboard | S | Any signed in | `api/routes/academy.mjs:11` | Implemented |
| POST | `/api/academy/courses/:id/enrol` | Enrol | S | Any except course owner | `api/routes/academy.mjs:12` | Published course; idempotent |
| POST | `/api/academy/courses/:id/lessons/:lessonId/complete` | Complete lesson | S | Enrolled learner | `api/routes/academy.mjs:13` | Course lesson; idempotent |
| POST | `/api/academy/courses/:id/submission` | Submit practical file | S | Enrolled creator-capable learner | `api/routes/academy.mjs:15` | Lessons complete; 5 MiB |
| GET | `/api/teach/courses` | Teaching dashboard | S | Any signed in; own list | `api/routes/academy.mjs:27` | Eligibility returned |
| POST | `/api/teach/courses` | Create course | S | Eligible instructor/grantee | `api/routes/academy.mjs:28` | Implemented |
| GET | `/api/teach/courses/:id` | Own teaching detail/submissions | S | Course owner | `api/routes/academy.mjs:29` | Implemented |
| PUT | `/api/teach/courses/:id` | Update course | S | Course owner | `api/routes/academy.mjs:30` | Draft/rejected only |
| POST | `/api/teach/courses/:id/submit` | Submit for publication review | S | Eligible course owner | `api/routes/academy.mjs:32` | Rights/task/lesson checks |
| POST | `/api/teach/courses/:id/withdraw` | Withdraw course | S | Course owner | `api/routes/academy.mjs:34` | Review/published to draft |
| POST | `/api/teach/submissions/:id/review` | Review learner task | S | Course owner/instructor | `api/routes/academy.mjs:35` | Passed/needs_work |
| GET | `/api/academy/submissions/:id/file` | Task original download | S | Task learner/instructor | `api/routes/academy.mjs:37` | Private; admin not automatically included |
| GET | `/api/academy/submissions/:id/preview` | Task image preview | S | Task learner/instructor | `api/routes/academy.mjs:41` | Sniffed image only |
| GET | `/api/admin/courses` | Course review queue | S | Admin | `api/routes/academy.mjs:49` | Status filter |
| GET | `/api/admin/courses/:id` | Admin course detail | S | Visible via academy.view | `api/routes/academy.mjs:50` | No explicit admin role check in this handler; see note |
| POST | `/api/admin/courses/:id/decision` | Approve/reject course | S | Admin | `api/routes/academy.mjs:51` | In-review course |
| POST | `/api/admin/instructors` | Grant teaching rights | S | Admin | `api/routes/academy.mjs:53` | Creator handle; idempotent |

### auth registrations (8)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| POST | `/api/auth/signup` | Register and set session | Public | Creator/learner/business/client choices | `api/routes/auth.mjs:33` | Email signup; no phone |
| POST | `/api/auth/signin` | Password login | Public | Existing account | `api/routes/auth.mjs:39` | Implemented |
| POST | `/api/auth/google` | Verify Google token/onboard | Public | Verified Google identity | `api/routes/auth.mjs:46` | Configured only; live not verified |
| GET | `/api/auth/demo-profiles` | List fictional accounts | Public | Any | `api/routes/auth.mjs:71` | DEMO_MODE only |
| POST | `/api/auth/demo` | Select fictional account | Public | Seeded demo IDs | `api/routes/auth.mjs:73` | DEMO_MODE only |
| POST | `/api/auth/signout` | Revoke current session | Token optional | Any current session | `api/routes/auth.mjs:78` | Implemented |
| GET | `/api/auth/me` | Describe current actor/terms | Session | Any signed in | `api/routes/auth.mjs:83` | Terms bypass for this check |
| POST | `/api/auth/terms` | Accept current terms | Session | Any regular account | `api/routes/auth.mjs:85` | Version/agreed validation |

### bookings registrations (19)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/bookings` | Party booking list | S | Creator identity or requesting client/business member | `api/routes/bookings.mjs:103` | Combined own list |
| POST | `/api/bookings` | Request published service | S | Contact-verified manager/client | `api/routes/bookings.mjs:114` | Server price; requested |
| GET | `/api/bookings/:id` | Party booking detail | S | Booked creator/requester | `api/routes/bookings.mjs:142` | Owner/party gate |
| POST | `/api/bookings/:id/accept` | Accept booking | S | Booked creator | `api/routes/bookings.mjs:150` | Simulated secured flag |
| POST | `/api/bookings/:id/approve` | Approve delivered work | S | Requester | `api/routes/bookings.mjs:150` | Enables simulated settlement |
| POST | `/api/bookings/:id/request-changes` | Request changes | S | Requester | `api/routes/bookings.mjs:150` | Delivered; note required |
| POST | `/api/bookings/:id/review` | Leave work review | S | Requester | `api/routes/bookings.mjs:159` | Approved; once |
| POST | `/api/bookings/:id/review/reply` | Reply to review | S | Booked creator | `api/routes/bookings.mjs:165` | Once after review |
| POST | `/api/bookings/:id/deliver` | Upload delivery | S | Booked creator | `api/routes/bookings.mjs:174` | Allowed state; 5 MiB; Vault write |
| GET | `/api/bookings/:id/deliverables/:deliverableId` | Download delivery | S | Booking parties | `api/routes/bookings.mjs:200` | Private original |
| GET | `/api/bookings/:id/deliverables/:deliverableId/preview` | Preview delivery | S | Booking parties | `api/routes/bookings.mjs:204` | Image only |
| GET | `/api/earnings` | Creator earnings projection | S | Creator | `api/routes/bookings.mjs:212` | SIMULATED |
| GET | `/api/earnings.csv` | Creator earnings CSV | S | Creator | `api/routes/bookings.mjs:217` | SIMULATED-labelled attachment |
| GET | `/api/payments` | Requester charges | S | Own client/business manager | `api/routes/bookings.mjs:223` | SIMULATED |
| POST | `/api/bookings/:id/campaign` | Activate campaign | S | Booking business manager | `api/routes/bookings.mjs:226` | Approved business booking; in memory |
| POST | `/api/campaigns/:id/tokens` | Issue token | Public | Any caller | `api/routes/bookings.mjs:264` | Active in-memory campaign; custom header |
| POST | `/api/campaigns/:id/shown` | Mark token presented | Public | Token holder | `api/routes/bookings.mjs:265` | In-memory; custom header |
| POST | `/api/campaigns/:id/confirm` | Confirm cashier sale | S | Own-business cashier membership | `api/routes/bookings.mjs:270` | Entered amount; simulated bonus/replay |
| GET | `/api/campaigns/:id/results` | Campaign results | S | Campaign business manager | `api/routes/bookings.mjs:278` | In-memory results/simulated settlement |

### creator-review registrations (6)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/creator-review` | Latest publishing application | S | Creator | `api/routes/creator-review.mjs:48` | Review flag required |
| POST | `/api/creator-review` | Submit publishing application | S | Creator | `api/routes/creator-review.mjs:49` | Sample/rules; no active approved/pending |
| GET | `/api/creator-review/queue` | Pending publishing queue | S | Configured non-demo reviewer | `api/routes/creator-review.mjs:83` | Review flag required |
| GET | `/api/creator-review/queue/:id/sample` | Download private pending sample | S | Configured non-demo reviewer, not self | `api/routes/creator-review.mjs:98` | Review flag; pending only |
| POST | `/api/creator-review/queue/:id/analyze` | Analyze opted-in video | S | Configured non-demo reviewer, not self | `api/routes/creator-review.mjs:106` | AI optional; human decision remains |
| POST | `/api/creator-review/queue/:id/decision` | Decide publishing application | S | Configured non-demo reviewer, not self | `api/routes/creator-review.mjs:133` | Pending status conditional update |

### hub registrations (16)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/hub` | Own editable Hub | S | Creator | `api/routes/hub.mjs:5` | Implemented |
| PUT | `/api/hub/profile` | Save profile | S | Creator | `api/routes/hub.mjs:6` | Validated handle/location/category |
| POST | `/api/hub/publish` | Set profile publication | S | Creator | `api/routes/hub.mjs:7` | Optional publishing review gate |
| POST | `/api/hub/items` | Add Vault portfolio image | S | Creator asset owner | `api/routes/hub.mjs:10` | Permission needed if published |
| PATCH | `/api/hub/items/:id` | Edit item title/caption | S | Item owner | `api/routes/hub.mjs:11` | No editor control located |
| POST | `/api/hub/items/:id/publish` | Publish permitted item | S | Item owner | `api/routes/hub.mjs:13` | Review/block checks; JPEG copy |
| POST | `/api/hub/items/:id/unpublish` | Unpublish item | S | Item owner | `api/routes/hub.mjs:15` | Deletes public copy |
| DELETE | `/api/hub/items/:id` | Delete portfolio item | S | Item owner | `api/routes/hub.mjs:16` | Original retained |
| GET | `/api/hub/items/:id/media` | Own item media | S | Item owner | `api/routes/hub.mjs:20` | Original preview |
| POST | `/api/hub/services` | Create service | S | Creator | `api/routes/hub.mjs:26` | ID/review gates if public |
| PUT | `/api/hub/services/:id` | Update service | S | Service owner | `api/routes/hub.mjs:27` | Existing booking terms not updated |
| POST | `/api/hub/services/:id/publish` | Set service publication | S | Service owner | `api/routes/hub.mjs:29` | ID/review gates if public |
| DELETE | `/api/hub/services/:id` | Delete service | S | Service owner | `api/routes/hub.mjs:31` | No editor control located |
| GET | `/api/public/creators` | Public directory | Public | Any | `api/routes/hub.mjs:37` | q/category/province/verified/price/academy/sort |
| GET | `/api/public/creators/:handle` | Public creator storefront | Public | Any | `api/routes/hub.mjs:38` | Published, non-sample outside demo |
| GET | `/api/public/media/:id` | Public portfolio image | Public | Any | `api/routes/hub.mjs:39` | Published item/profile only; JPEG copy |

### jobs registrations (14)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/catalog` | Static categories/provinces | Public | Any | `api/routes/jobs.mjs:31` | Implemented; frontend constants duplicated |
| GET | `/api/jobs` | Open/own jobs | S | Any signed in; own managed business for mine | `api/routes/jobs.mjs:33` | mine/category/province filters |
| POST | `/api/jobs` | Post job | S | Verified business manager | `api/routes/jobs.mjs:42` | Optional approved brief |
| GET | `/api/jobs/:id` | Job/application detail | S | Own manager or allowed job viewer | `api/routes/jobs.mjs:48` | Others do not receive all applicants |
| POST | `/api/jobs/:id/close` | Close job | S | Own job manager | `api/routes/jobs.mjs:53` | Open only; declines applications |
| POST | `/api/jobs/:id/applications` | Apply with quote | S | ID-verified creator | `api/routes/jobs.mjs:55` | Open; unique creator/job |
| POST | `/api/jobs/:id/suggestions` | Suggested creators | S | Own job manager | `api/routes/jobs.mjs:61` | Ranked/AI; skips applicants |
| POST | `/api/jobs/:id/invites` | Invite creator | S | Own job manager | `api/routes/jobs.mjs:76` | Published ID-verified creator; idempotent |
| GET | `/api/invitations` | Outstanding invitations | S | Invited actor | `api/routes/jobs.mjs:80` | Open jobs; no application |
| POST | `/api/match` | Describe need/get matches/job draft | S | Any signed in | `api/routes/jobs.mjs:83` | Ranked/AI; limit |
| GET | `/api/applications/mine` | Own applications | S | Application creator identity | `api/routes/jobs.mjs:90` | Implemented |
| POST | `/api/applications/:id/withdraw` | Withdraw application | S | Application owner | `api/routes/jobs.mjs:91` | Submitted/shortlisted only |
| POST | `/api/applications/:id/shortlist` | Shortlist application | S | Job business manager | `api/routes/jobs.mjs:92` | Open/submitted |
| POST | `/api/applications/:id/hire` | Hire applicant | S | Job business manager | `api/routes/jobs.mjs:93` | Open/eligible; creates requested booking |

### studio registrations (6)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/studio/drafts` | Visible drafts | S | Owner or same-business manager | `api/routes/studio.mjs:8` | Implemented |
| POST | `/api/studio/drafts` | Generate draft | S | Creator plan / business manager brief | `api/routes/studio.mjs:9` | AI/template; rate limited |
| GET | `/api/studio/drafts/:id` | Draft detail | S | Owner or same-business manager | `api/routes/studio.mjs:15` | Implemented |
| PUT | `/api/studio/drafts/:id` | Edit draft | S | Owner or same-business manager | `api/routes/studio.mjs:16` | Draft only |
| POST | `/api/studio/drafts/:id/approve` | Approve draft | S | Owner or same-business manager | `api/routes/studio.mjs:18` | Explicit human action; locks edits |
| DELETE | `/api/studio/drafts/:id` | Delete draft | S | Owner or same-business manager | `api/routes/studio.mjs:19` | No backend draft-status restriction |

### trust registrations (13)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| GET | `/api/trust/me` | Own verification status | S | Any signed in | `api/routes/trust.mjs:9` | Own details/first managed business |
| POST | `/api/trust/contact/:channel/send` | Generate/send contact code | S | Account owner | `api/routes/trust.mjs:11` | Logging-only delivery; email/phone parameter |
| POST | `/api/trust/contact/:channel/confirm` | Confirm contact code | S | Account owner | `api/routes/trust.mjs:17` | Hash/TTL/attempt checks |
| POST | `/api/trust/person` | Start personal verification | S | Contact-verified adult account | `api/routes/trust.mjs:20` | Manual; consent and ID checks |
| POST | `/api/trust/business` | Start business verification | S | ID-verified manager | `api/routes/trust.mjs:21` | First managed business; CIPC format |
| POST | `/api/trust/verifications/:id/documents/:kind` | Upload identity/business evidence | S | Verification submitting user | `api/routes/trust.mjs:23` | Collecting; allowed kind; 5 MiB |
| POST | `/api/trust/verifications/:id/submit` | Submit verification | S | Verification submitting user | `api/routes/trust.mjs:31` | All required documents |
| POST | `/api/reports` | Report profile/copied item | S | Any signed in; no own-item report | `api/routes/trust.mjs:33` | Evidence/reason validation |
| GET | `/api/admin/verifications` | Verification queue | S | Admin | `api/routes/trust.mjs:36` | status filter; cap 200 |
| GET | `/api/admin/verifications/:id/documents/:kind` | Private verification document | S | Admin | `api/routes/trust.mjs:37` | Download PDF or image |
| POST | `/api/admin/verifications/:id/decision` | Decide verification | S | Admin, not self | `api/routes/trust.mjs:43` | Pending; deletes documents |
| GET | `/api/admin/reports` | Reports queue | S | Admin | `api/routes/trust.mjs:47` | open/resolved; cap 200 |
| POST | `/api/admin/reports/:id/resolve` | Resolve report | S | Admin | `api/routes/trust.mjs:48` | Dismiss/hide; item reason required |

### vault registrations (6)

| Method | Endpoint | Purpose | Authentication | Authorised roles/capability | Implementation file | Status |
|---|---|---|---|---|---|---|
| POST | `/api/vault/assets` | Upload original | S | Creator | `api/routes/vault.mjs:5` | 5 MiB; filename/details in query |
| GET | `/api/vault/assets` | List own assets/usage | S | Creator | `api/routes/vault.mjs:20` | Owner only |
| GET | `/api/vault/export` | Export all available originals | S | Creator | `api/routes/vault.mjs:25` | Base64 JSON attachment |
| GET | `/api/vault/assets/:id` | Own asset metadata | S | Creator owner | `api/routes/vault.mjs:37` | Private |
| GET | `/api/vault/assets/:id/download` | Own original download | S | Creator owner | `api/routes/vault.mjs:38` | Attachment |
| GET | `/api/vault/assets/:id/preview` | Own image preview | S | Creator owner | `api/routes/vault.mjs:43` | Sniffed image only |

The `GET /api/admin/courses/:id` handler delegates to `academy.view` without an explicit admin-only guard (`api/routes/academy.mjs:50`); domain visibility still limits unpublished content to owner/admin and controls full lesson text (`api/domains/academy/academy.ts:128-136,229-239`). The path name alone is not an authorisation guarantee. No active access test was performed. This is recorded as an authorisation-consistency observation, not a claim of arbitrary private-data exposure.

## Appendix B — Database Entity Inventory

**29 declared tables: 28 application tables in nine migration files, plus migration tracking created by the adapter.** Count `CREATE TABLE` statements in migration source, then add `schema_migrations` from `api/adapters/db.ts:22-23`; `ALTER TABLE` does not add a table. No live SQLite catalog or contents were accessed. All references below are declared database FKs unless explicitly marked **logical**. Optional FKs permit null; FK presence does not enforce domain role/ownership equality across related records.

| Entity/Table | Purpose / important stored state | Primary key | Main relationships / constraints | Domain | Evidence |
|---|---|---|---|---|---|
| `users` | Name/email/password hash/JSON roles/demo flag; phone and verification times added later | `id` | Case-insensitive UNIQUE email; phone not unique; JSON roles not DB enum | Accounts | `db/migrations/001_init.sql:4-12`; `db/migrations/004_trust.sql:5-7` |
| `businesses` | Business name/creation time | `id` | Referenced by memberships/jobs/bookings/verifications/drafts | Accounts/business | `db/migrations/001_init.sql:14-18` |
| `memberships` | Scoped manager/cashier permission | `(user_id,business_id,role)` | Both FKs CASCADE; role CHECK manager/cashier; many-to-many | Accounts | `db/migrations/001_init.sql:20-25` |
| `sessions` | Token digest, expiry | `token_hash` | User FK CASCADE; user index | Authentication | `db/migrations/001_init.sql:27-32` |
| `vault_assets` | Filename/size/hash/upload time/project/version/link/delivery tag | `id` | Owner FK CASCADE; owner index; `booking_id` **logical** only | Vault/delivery | `db/migrations/001_init.sql:34-46` |
| `creator_profiles` | Handle/name/discipline/location/bio/JSON links/publication/category/province | `user_id` | User FK CASCADE, one profile/user; unique case-insensitive handle | Hub/discovery | `db/migrations/001_init.sql:48-58`; `db/migrations/005_marketplace.sql:4-5` |
| `portfolio_items` | Image title/caption/type/publication/consent/time/position | `id` | Creator FK CASCADE; Vault asset FK default restrict; ownership match is application rule | Hub | `db/migrations/001_init.sql:60-72` |
| `services` | Title/description/cents/ZAR/deliverables/rights/turnaround/publication/category | `id` | Creator FK CASCADE; positive price CHECK; creator index | Hub/pricing | `db/migrations/001_init.sql:74-87`; `db/migrations/005_marketplace.sql:6` |
| `studio_drafts` | Kind/status/source/input+content JSON/notices/timestamps | `id` | Owner FK CASCADE; optional business FK; CHECK kind/status/source | Studio | `db/migrations/001_init.sql:89-103` |
| `bookings` | Principals/status/doc JSON/history/terms/hold/deliverables; timestamps | `id` | Creator, optional business/client FKs; service/brief/mentor/JSON asset refs **logical**; no status CHECK/requester XOR | Bookings | `db/migrations/001_init.sql:105-118`; `api/domains/marketplace/booking.ts:91-106` |
| `google_identities` | Verified provider subject mapping | `subject` | User FK CASCADE and UNIQUE: at most one Google subject per user | Authentication | `db/migrations/002_google_identity.sql:1-4` |
| `creator_reviews` | Q&A JSON/status/decision/AI analysis/time | `id` | Creator FK CASCADE, reviewer FK; status CHECK, partial unique pending creator | Publishing review | `db/migrations/003_creator_reviews.sql:1-13` |
| `contact_codes` | Channel/target/code hash/expiry/attempts | `(user_id,channel)` | User FK CASCADE; email/phone CHECK; one active code per channel | Trust/contact | `db/migrations/004_trust.sql:10-18` |
| `verifications` | Person/business status/details JSON/consent/hash/decision | `id` | User/business FKs CASCADE, deciding user FK; kind/status CHECK; user/status indexes | Identity/business | `db/migrations/004_trust.sql:20-36` |
| `verification_documents` | Private evidence blob key/hash/MIME | `(verification_id,kind)` | Verification FK CASCADE; allowed evidence kind CHECK | Identity/business | `db/migrations/004_trust.sql:39-46` |
| `reports` | Reporter/handle/reason/details/state/outcome; copied-work evidence and decision | `id` | Reporter FK CASCADE; resolver FK; reported creator FK SET NULL; item/handle/hash snapshot **logical**; unique open reporter/item partial index | Moderation | `db/migrations/004_trust.sql:48-60`; `db/migrations/006_portfolio_reports.sql:1-9` |
| `jobs` | Business/author/title/category/description/budget/date/location/deliverables/rights/status/refs | `id` | Business FK CASCADE; author FK; positive budget/status CHECK; brief/booking IDs **logical** | Jobs | `db/migrations/005_marketplace.sql:8-28` |
| `job_applications` | Creator note/quote/JSON portfolio/status/timestamps | `id` | Job/creator FKs CASCADE, UNIQUE job+creator; positive quote/status CHECK; portfolio IDs **logical** | Applications | `db/migrations/005_marketplace.sql:30-42` |
| `reviews` | Rating/comment/reply/timestamps | `booking_id` | Booking FK CASCADE, creator FK CASCADE, reviewer FK; rating CHECK 1–5; one/booking | Work reviews | `db/migrations/005_marketplace.sql:44-54` |
| `portfolio_publication_blocks` | Exact creator/hash blocked after report | `(creator_id,sha256)` | Creator FK CASCADE; report ID **logical**, hash joins by application | Moderation | `db/migrations/006_portfolio_reports.sql:11-16` |
| `job_invites` | Creator/job/issuer/time | `(job_id,creator_id)` | Job/creator FKs CASCADE; issuer FK; creator index | Invitations | `db/migrations/007_job_invites.sql:2-9` |
| `courses` | Instructor/content/task/rubric/state/rights/review/sample/timestamps | `id` | Instructor FK CASCADE, admin reviewer FK; level/status CHECK | Academy | `db/migrations/008_academy.sql:4-25` |
| `lessons` | Ordered text/media URL | `id` | Course FK CASCADE; course+position index (not unique) | Academy | `db/migrations/008_academy.sql:27-35` |
| `instructor_grants` | Admin-granted teaching capability | `user_id` | User FK CASCADE; granting user FK | Academy | `db/migrations/008_academy.sql:38-42` |
| `enrolments` | Course access/creation time | `(course_id,learner_id)` | Course/user FKs CASCADE | Academy | `db/migrations/008_academy.sql:44-50` |
| `lesson_progress` | Completion time | `(lesson_id,learner_id)` | Lesson/user FKs CASCADE; no FK to enrolment pair | Academy | `db/migrations/008_academy.sql:52-57` |
| `submissions` | Task asset/note/state/feedback/timestamps | `id` | Course/user FKs CASCADE; Vault asset FK; UNIQUE course+learner; status CHECK | Academy | `db/migrations/008_academy.sql:61-74` |
| `terms_acceptances` | Terms version/time | `(user_id,version)` | User FK CASCADE; idempotent version acceptance | Consent/auth | `db/migrations/009_terms_acceptances.sql:1-6` |
| `schema_migrations` | Applied filename/time | `name` | No domain FK; pending filenames tracked | Persistence metadata | `api/adapters/db.ts:21-34` |

SQL references abbreviated in this table resolve under `db/migrations/`. The nine migration sources declare **24 explicit secondary indexes**, including two partial unique indexes (pending creator reviews; open portfolio reports); PK/UNIQUE autoindexes are not included. No live index count is claimed. FK default NO ACTION can prevent account deletion where a retained booking, review/admin reference or asset is still referenced; a future deletion workflow must account for that rather than assuming cascades erase everything. Database cascades do not delete filesystem blobs.

## Appendix C — Role and Permission Matrix

`A` means an authenticated actor with current terms accepted unless exempt demo; publication/trust gates apply in addition to roles. Backend checks determine permission; navigation visibility is not authorization. A role array alone does not provide business membership or assigned ownership.

| Action/capability | Public | Creator/learner | Client | Business manager membership | Cashier membership | Global admin | Separate grant/relationship | Evidence |
|---|---|---|---|---|---|---|---|---|
| View published creators/images/directory | Yes | Yes | Yes | Yes | Yes | Yes | Publication/sample filters | `api/domains/creators/hub.ts:434-481,489-544` |
| Register | Yes | Public choice creator or learner+creator | Public choice client | Business choice creates manager role+membership | No self-service cashier signup | No self-service admin signup | Email or verified Google | `api/domains/accounts/accounts.ts:148-176` |
| Own Vault/Hub | No | A + creator role; learner includes it | No | Only if also creator | Only if also creator | Only if also creator | Ownership required | `api/domains/vault/vault.ts:108-110,182-185`; `api/domains/creators/hub.ts:205-230` |
| Publish profile/portfolio | No | A; optional review gate; portfolio permission | No | Only if also creator | Only if also creator | No override | Exact-byte moderation block | `api/domains/creators/hub.ts:312-340,358-369` |
| Publish service | No | A + ID verified + optional review | No | Only if also creator | No | No automatic override | Draft service allowed before verification | `api/domains/creators/hub.ts:193-199,394-421` |
| Create Studio plan/brief | No | Plan as creator | No brief/plan by client alone | Brief for managed business | No | No automatic permission | Same-business managers can read/edit drafts | `api/domains/studio/studio.ts:298-306,326-344` |
| Match need | No | A permitted even if navigation buyer-only | A | A | A | A | Handler only requires actor | `api/routes/jobs.mjs:83-87` |
| Book published service | No | Not by creator role alone | A + contact verified | A + contact verified + matching membership | No | No automatic permission | No own-offer booking | `api/routes/bookings.mjs:114-137`; `api/domains/marketplace/booking.ts:238-253` |
| View booking/files | No | Exact booked creator | Exact client requester | Member of booked business as manager | No | No global override | Mentor not `isParty` | `api/domains/marketplace/booking.ts:140-158`; `api/routes/bookings.mjs:191-198` |
| Accept/deliver | No | Exact booked creator | No | No | No | No override | Mentor exact-file approval if assigned | `api/domains/marketplace/booking.ts:301-306,367-375` |
| Approve/request changes/review | No | No unless independently requester | Exact requester | Booked-business manager | No | No override | Delivered/approved rules | `api/domains/marketplace/booking.ts:394-418`; `api/domains/marketplace/reviews.ts:49-62` |
| Reply to review | No | Exact booked creator | No | No | No | No override | Once | `api/domains/marketplace/reviews.ts:65-72` |
| Read/export earnings | No | Own creator account | No | Only if also creator | No | No override | SIMULATED only | `api/routes/bookings.mjs:212-221` |
| Read requester payments | No | Own requester records if any | Own | Own managed businesses | No matching records normally | No global override | Store scopes by client/member | `api/routes/bookings.mjs:223`; `api/domains/marketplace/store.ts:35-40` |
| Post/close job, shortlist/hire/invite | No | No creator-only right | No | Own business; verification needed to post | No | No override | Application belongs to job | `api/domains/marketplace/jobs.ts:124-129,224-290` |
| Apply/withdraw | No | ID-verified creator applies; owner withdraws | No | Not own job; additional creator capability needed | No role-only right | No override | Published owned portfolio IDs | `api/domains/marketplace/jobs.ts:188-220` |
| Generate/confirm contact and submit own evidence | No | A | A | A (person); business after own ID | A (person) | A (person) | Verification upload owner, not all business members | `api/domains/trust/verification.ts:162-257` |
| Read/decide identity evidence | No | No | No | No | No | Yes; no self-decision | Admin-only evidence; pending decisions | `api/domains/trust/verification.ts:262-298` |
| Report profile/item | Sign-in required | A; not own item | A | A | A | A | Admin resolves; fingerprint block | `api/domains/trust/verification.ts:303-375` |
| Publishing-review queue/analyse/decide | No | Only if configured non-demo reviewer | Same | Same | Same | Admin role alone insufficient | `CREATOR_REVIEWER_IDS`, flag; no self sample/decision | `api/routes/creator-review.mjs:28-45,89-144` |
| Public course outline | Yes, published | Yes | Yes | Yes | Yes | Admin can see drafts | Domain visibility rules | `api/domains/academy/academy.ts:128-136,229-239` |
| Enrol/complete learning | No | A | A | A | A | A | Enrolment for lesson completion; not own course | `api/domains/academy/academy.ts:245-259` |
| Submit practical task | No | A + creator capability/enrolled/all lessons | No client-only capability | No manager-only capability | No cashier-only capability | No admin-only capability | Learner/instructor can read file, admin not automatically | `api/domains/academy/academy.ts:266-287,392-400` |
| Teach/author/review tasks | No | Creator+ID+approved booking, or grant | Grant can enable course creation | Grant can enable | Grant can enable | Admin role alone not automatic instructor | Course owner reviews learner task | `api/domains/academy/academy.ts:154-158,314-389` |
| Review courses/grant instructors | No | No | No | No | No | Yes | `/admin/courses/:id` read delegates visibility, unlike queue/decision | `api/domains/academy/academy.ts:405-431`; `api/routes/academy.mjs:50` |
| Campaign issue/show token | Yes (custom header for POST) | Yes | Yes | Yes | Yes | Yes | Active campaign/token needed | `api/routes/bookings.mjs:264-268` |
| Campaign activation/results | No | No | No | Approved booking's business manager | No | No automatic override | In-memory campaign | `api/routes/bookings.mjs:226-256,278-297` |
| Confirm sale token | No | No | No manager-only right | No manager-only right | Own-business cashier | No automatic override | Token/amount rules | `api/domains/campaigns/redemption.ts:107-148` |
| Mentor plan/work approval | No | No role-only right | No role-only right | No role-only right | No role-only right | No role-only right | Assigned different mentor; pure domain functions only | `api/domains/marketplace/booking.ts:309-351` |

Global admin provisioning and reviewer configuration remain operational decisions; no multi-role management UI was located. Demo seed includes eight fictional personas after upgrades, including an admin and learner; passwordless demo login requires `is_demo` and `DEMO_MODE`. No real user identities or credentials are reproduced.


## Appendix D — Test Inventory

All rows are **VERIFIED IN TEST SOURCE / NOT EXECUTED**. Declaration sites count direct `test(`/`it(` registrations, not assertions or suites; case count expands the known four-entry Studio loop. Fixtures, images and Playwright configuration are excluded. Seven `describe` suites are not cases.

| Test file | Layer | Declaration sites | Source-enumerated cases | Assertions/themes | Evidence |
|---|---|---:|---:|---|---|
| `tests/e2e/core-journey.spec.ts` | E2E | 3 | 3 | New creator to simulated CSV; business job/apply/hire and matching; learner to instructor-approved badge | `tests/e2e/core-journey.spec.ts:13-285` |
| `tests/e2e/landing.spec.ts` | E2E | 2 | 2 | Audience URL/localStorage/links; wide/reduced-motion illustrative sequences and screenshots | `tests/e2e/landing.spec.ts:25-78` |
| `tests/integration/api-journey.check.mjs` | HTTP integration | 18 | 18 | Core/client journey; privacy; demo/portraits; campaign; limits/proxy; trust/admin; Google invalid credential; review/video fake; jobs/reviews; moderation; matching; Academy; terms | `tests/integration/api-journey.check.mjs:88-723` |
| `tests/unit/academy/academy.check.mjs` | Unit/domain+SQL | 5 | 5 | Teacher gates; admin/rights publication; lesson/progress edits; task feedback/badges; sample hiding | `tests/unit/academy/academy.check.mjs:38-157` |
| `tests/unit/accounts/accounts.check.mjs` | Unit/domain+SQL | 7 | 7 | Salted scrypt; input/duplicate signup; membership; sessions/expiry/logout; demo gates; Google subject mapping | `tests/unit/accounts/accounts.check.mjs:12-96` |
| `tests/unit/campaigns/redemption.check.mjs` | Unit/domain+SQL | 5 | 5 | Replay/amount conflict; own-business cashier; expiry; bonus cap; production/shown counts | `tests/unit/campaigns/redemption.check.mjs:21-94` |
| `tests/unit/creators/hub.check.mjs` | Unit/domain+SQL | 9 | 9 | Explicit permission/copy isolation; public privacy; unpublish; owner/image rules; handles; service price; EXIF removal; samples | `tests/unit/creators/hub.check.mjs:15-139` |
| `tests/unit/marketplace/booking.check.ts` | Unit/domain+SQL | 24 | 24 | Terms snapshot/lock; actor permissions; positive/change loop; invalid transitions; nonmutation | `tests/unit/marketplace/booking.check.ts:65-241` |
| `tests/unit/marketplace/catalog-sync.check.mjs` | Unit/domain+SQL | 1 | 1 | Duplicated frontend/backend category/province lists equal | `tests/unit/marketplace/catalog-sync.check.mjs:6-9` |
| `tests/unit/marketplace/client-booking.check.mjs` | Unit/domain+SQL | 5 | 5 | Client/business without brief; unauthorized requester; simulated secured hold; correct approver | `tests/unit/marketplace/client-booking.check.mjs:16-55` |
| `tests/unit/marketplace/jobs-reviews.check.mjs` | Unit/domain+SQL | 7 | 7 | Verified post/apply; uniqueness; hire/decline/withdraw; completed-review/reply; directory; sample jobs | `tests/unit/marketplace/jobs-reviews.check.mjs:29-169` |
| `tests/unit/marketplace/matching.check.mjs` | Unit/domain+SQL | 5 | 5 | Need validation; verified scoring; fake AI known handles/order; fallback; invitations | `tests/unit/marketplace/matching.check.mjs:38-113` |
| `tests/unit/marketplace/mentored-booking.check.mjs` | Unit/domain+SQL | 3 | 3 | Assigned mentor/exact reviewed file; revision reapproval; ordinary flow unchanged | `tests/unit/marketplace/mentored-booking.check.mjs:26-56` |
| `tests/unit/payments/settlement.check.mjs` | Unit/domain+SQL | 2 | 2 | Reconciled base/mentor arithmetic; per-currency approved earnings; simulated/formula-safe CSV | `tests/unit/payments/settlement.check.mjs:13-44` |
| `tests/unit/studio/gemini.check.mjs` | Unit/domain+SQL | 3 | 3 | Retry classification; deduplicated model chain; disabled adapter never calls provider | `tests/unit/studio/gemini.check.mjs:5-27` |
| `tests/unit/studio/studio.check.mjs` | Unit/domain+SQL | 5 | 8 | Output whitelist; four fallback variants; edit/approve lock; business ownership; input validation | `tests/unit/studio/studio.check.mjs:20-80` |
| `tests/unit/trust/trust.check.mjs` | Unit/domain+SQL | 8 | 8 | SA ID/CIPC/phone format; codes/expiry/attempts; consent/adult/docs/admin; rejection/reuse; business proof; service gate; reports | `tests/unit/trust/trust.check.mjs:37-195` |
| `tests/unit/vault/vault.check.mjs` | Unit/domain+SQL | 6 | 6 | Optional details; invalid links/length; owner export bytes; returned-copy isolation; integrity notice; same-adapter persistence | `tests/unit/vault/vault.check.mjs:20-92` |

**Totals:** 18 test files; 118 declaration sites; 121 statically enumerated cases (98 unit/domain, 18 HTTP, five E2E). Runtime pass/fail/skipped counts are unknown because no runner was started. The Studio loop has four datasets at `tests/unit/studio/studio.check.mjs:30-46`; one declaration site therefore registers four cases. Existing coverage configuration/report percentages were not located.

Supporting files: `tests/helpers/fixtures.mjs:12-49` (in-memory DB/store, fictional actors and ID helper), `tests/e2e/playwright.config.ts:5-27` (390×844 Pixel 7 profile, trace/screenshots, server launch), `tests/e2e/fixtures/` (two image fixtures), `scripts/e2e-server.mjs:8-17` (temporary disk DB/seed/server), `.github/workflows/ci.yml:39-52` (configured execution). No historical CI success is claimed.

## Appendix E — Existing Architecture Diagrams

All diagrams describe this checkout. An external-service edge means integration code/configuration exists, not that deployed credentials or resources were verified. No proposed component is drawn. The booking state diagram is in Section 15.

### E.1 System context

```mermaid
flowchart LR
    C[Creator or learner] --> R[Rebook web and API]
    B[Business manager or individual client] --> R
    A[Admin or configured publishing reviewer] --> R
    P[Public visitor] --> R
    K[Cashier via API only] --> R
    R --> G[Google identity verification when configured]
    R --> AI[Gemini optional drafting matching video analysis]
    R --> X[User downloads original archive or simulated CSV]
    R --> L[Local console messaging stand-in]
```

Evidence: `api/server.mjs:74-104`; `api/routes/auth.mjs:46-68`; `api/routes/bookings.mjs:264-297`; frontend role routes in `web/src/App.tsx:63-99`. No payment/SMS/KYC provider is drawn because none is integrated.

### E.2 Logical containers/runtime processes

```mermaid
flowchart TB
    U[Browser] --> SPA[React SPA static bundle]
    SPA -->|same origin API calls and session cookie| HTTP[Node 24 HTTP process]
    V[Vite development process] -. dev proxy .-> HTTP
    HTTP --> DB[(SQLite file with WAL)]
    HTTP --> FS[(Local uploads filesystem)]
    HTTP --> MEM[Process memory campaign maps and rate counters]
    HTTP --> GO[Google token verification optional]
    HTTP --> GE[Gemini SDK optional]
    HTTP --> LOG[Console errors and messaging codes]
    HTTP -. optional built SPA serving .-> SPA
```

SQLite and files are embedded/local to the API deployment, not separate network servers. Evidence: `api/server.mjs:56-104,176-188`; `api/adapters/db.ts:11-16`; `api/adapters/storage.ts:18-35`; `web/vite.config.ts:15-23`.

### E.3 Internal components

```mermaid
flowchart TB
    UI[React features and shared API client] --> CTX[Server router request actor and terms context]
    CTX --> AUTH[Auth routes and accounts terms]
    CTX --> VR[Vault routes]
    CTX --> HR[Hub routes]
    CTX --> SR[Studio routes]
    CTX --> JR[Jobs and matching routes]
    CTX --> BR[Booking delivery earnings campaign routes]
    CTX --> TR[Trust and reports routes]
    CTX --> AR[Academy routes]
    CTX --> CR[Publishing review routes with SQL and AI logic]
    VR --> VAULT[Vault domain]
    HR --> HUB[Creator Hub and discovery]
    SR --> STUDIO[Studio domain]
    JR --> JOBS[Jobs applications invitations]
    JR --> MATCH[Matching domain]
    BR --> BOOK[Pure booking commands and booking store]
    BR --> PAY[Simulated settlement calculations]
    BR --> CAM[In-memory redemptions]
    BR --> VAULT
    TR --> TRUST[Trust checks verification moderation]
    AR --> ACA[Academy domain]
    ACA --> VAULT
    ACA --> TRUST
    HUB --> VAULT
    HUB --> TRUST
    HUB --> REV[Reviews domain]
    JOBS --> BOOK
    JOBS --> TRUST
    MATCH --> HUB
    BR --> REV
    HUB -. direct SQL badge reads .-> ACA
    ACA -. direct SQL approved-booking reads .-> BOOK
    STUDIO --> AI[AI adapter]
    MATCH --> AI
    CR --> AI
    CR --> VAULT
    TRUST --> MSG[Log messenger]
    AUTH --> DB[(Shared SQLite)]
    VAULT --> DB
    HUB --> DB
    STUDIO --> DB
    JOBS --> DB
    BOOK --> DB
    TRUST --> DB
    REV --> DB
    ACA --> DB
    CR --> DB
    VAULT --> FS[(BlobStore disk)]
    HUB --> FS
    TRUST --> FS
```

Dotted Academy/booking edges mean cross-domain SQL data dependency, not a factory call or event. `api/domains/creators/hub.ts:446-468`, `api/domains/academy/academy.ts:154-158`; composition and routes show other dependencies. A single shared DB/process remains the operational boundary.

### E.4 Existing deployment declarations

```mermaid
flowchart LR
    DEV[Developer checkout] --> CI[GitHub Actions checks on main PR or push]
    REPO[Repository main branch] -. hosting configuration source .-> VF[Vercel static frontend]
    REPO -. Render Blueprint branch .-> RC[Render Docker web service]
    USER[Browser] -->|frontend HTTPS origin| VF
    VF -->|API HTTPS rewrite| RC
    RC --> DATA[Persistent disk declared at data mount]
    DATA --> SQL[(SQLite plus WAL)]
    DATA --> FILES[(Uploads original public and KYC blobs)]
    RC --> GOOGLE[Optional Google and Gemini]
    RC --> CONSOLE[Console logs]
    RC -. liveness .-> HEALTH[API health endpoint]
```

**Configured, not deployment-verified.** CI has no deploy step; dashed repository/hosting edges do not assert automatic deployment is active. Render declares paid starter, Frankfurt, 1GB disk. Node container also includes `web/dist` and can serve frontend directly, an existing alternative to the split configured frontend. Evidence: `.github/workflows/ci.yml:3-52`; `Dockerfile:4-21`; `render.yaml:3-31`; `vercel.json:4-18`.

### E.5 Enforced ERD — accounts, trust, content and consent

Solid edges below represent **declared foreign keys**, with nullable references labelled. Attributes are selected keys, not a complete column dictionary. Composite keys are explained in Appendix B; multiple user references have separate edges. SQLite does not enforce the role represented by a column name.

```mermaid
erDiagram
    users {
        TEXT id PK
        TEXT email UK
        TEXT roles
    }
    businesses {
        TEXT id PK
    }
    memberships {
        TEXT user_id PK,FK
        TEXT business_id PK,FK
        TEXT role PK
    }
    sessions {
        TEXT token_hash PK
        TEXT user_id FK
    }
    google_identities {
        TEXT subject PK
        TEXT user_id FK,UK
    }
    terms_acceptances {
        TEXT user_id PK,FK
        TEXT version PK
    }
    contact_codes {
        TEXT user_id PK,FK
        TEXT channel PK
    }
    verifications {
        TEXT id PK
        TEXT user_id FK
        TEXT business_id FK
        TEXT decided_by FK
    }
    verification_documents {
        TEXT verification_id PK,FK
        TEXT kind PK
    }
    vault_assets {
        TEXT id PK
        TEXT owner_id FK
        TEXT booking_id
    }
    creator_profiles {
        TEXT user_id PK,FK
        TEXT handle UK
    }
    portfolio_items {
        TEXT id PK
        TEXT creator_id FK
        TEXT vault_asset_id FK
    }
    services {
        TEXT id PK
        TEXT creator_id FK
    }
    studio_drafts {
        TEXT id PK
        TEXT owner_id FK
        TEXT business_id FK
    }
    creator_reviews {
        TEXT id PK
        TEXT creator_id FK
        TEXT reviewer_id FK
    }
    reports {
        TEXT id PK
        TEXT reporter_id FK
        TEXT resolved_by FK
        TEXT reported_creator_id FK
        TEXT portfolio_item_id
    }
    portfolio_publication_blocks {
        TEXT creator_id PK,FK
        TEXT sha256 PK
        TEXT report_id
    }
    schema_migrations {
        TEXT name PK
        TEXT applied_at
    }
    users ||--o{ memberships : user_id
    businesses ||--o{ memberships : business_id
    users ||--o{ sessions : user_id
    users ||--o| google_identities : user_id
    users ||--o{ terms_acceptances : user_id
    users ||--o{ contact_codes : user_id
    users ||--o{ verifications : submitting_user
    businesses o|--o{ verifications : business_id_nullable
    users o|--o{ verifications : decided_by_nullable
    verifications ||--o{ verification_documents : verification_id
    users ||--o{ vault_assets : owner_id
    users ||--o| creator_profiles : user_id
    users ||--o{ portfolio_items : creator_id
    vault_assets ||--o{ portfolio_items : vault_asset_id
    users ||--o{ services : creator_id
    users ||--o{ studio_drafts : owner_id
    businesses o|--o{ studio_drafts : business_id_nullable
    users ||--o{ creator_reviews : creator_id
    users o|--o{ creator_reviews : reviewer_id_nullable
    users ||--o{ reports : reporter_id
    users o|--o{ reports : resolver_nullable
    users o|--o{ reports : reported_creator_nullable
    users ||--o{ portfolio_publication_blocks : creator_id
```

Sources: migrations `001`–`004`, `006`, `009`; `api/adapters/db.ts:22-23`. `schema_migrations` is independent. No report-to-item/hash-block-report FK is drawn because those identifiers are logical snapshots.

### E.6 Enforced ERD — marketplace

```mermaid
erDiagram
    users ||--o{ bookings : creator_id
    users o|--o{ bookings : client_id_nullable
    businesses o|--o{ bookings : business_id_nullable
    businesses ||--o{ jobs : business_id
    users ||--o{ jobs : created_by
    jobs ||--o{ job_applications : job_id
    users ||--o{ job_applications : creator_id
    jobs ||--o{ job_invites : job_id
    users ||--o{ job_invites : creator_id
    users ||--o{ job_invites : invited_by
    bookings ||--o| reviews : booking_id
    users ||--o{ reviews : creator_id
    users ||--o{ reviews : reviewer_id
    bookings {
        TEXT id PK
        TEXT creator_id FK
        TEXT business_id FK
        TEXT client_id FK
        TEXT service_id
        TEXT status
        TEXT doc
    }
    jobs {
        TEXT id PK
        TEXT business_id FK
        TEXT created_by FK
        TEXT brief_id
        TEXT booking_id
    }
    job_applications {
        TEXT id PK
        TEXT job_id FK
        TEXT creator_id FK
        INTEGER quote_cents
        TEXT portfolio
    }
    job_invites {
        TEXT job_id PK,FK
        TEXT creator_id PK,FK
        TEXT invited_by FK
    }
    reviews {
        TEXT booking_id PK,FK
        TEXT creator_id FK
        TEXT reviewer_id FK
    }
```

Sources: `db/migrations/001_init.sql:105-118`, `db/migrations/005_marketplace.sql:8-54`, `db/migrations/007_job_invites.sql:2-9`. Job→booking, booking→service/brief, and JSON delivery/mentor references are **not enforced FKs** and appear separately below. A review's referenced creator consistency with its booking is an application rule.

### E.7 Enforced ERD — Academy

```mermaid
erDiagram
    users ||--o{ courses : instructor_id
    users o|--o{ courses : reviewed_by_nullable
    courses ||--o{ lessons : course_id
    users ||--o| instructor_grants : user_id
    users ||--o{ instructor_grants : granted_by
    courses ||--o{ enrolments : course_id
    users ||--o{ enrolments : learner_id
    lessons ||--o{ lesson_progress : lesson_id
    users ||--o{ lesson_progress : learner_id
    courses ||--o{ submissions : course_id
    users ||--o{ submissions : learner_id
    vault_assets ||--o{ submissions : vault_asset_id
    courses {
        TEXT id PK
        TEXT instructor_id FK
        TEXT reviewed_by FK
        TEXT status
    }
    lessons {
        TEXT id PK
        TEXT course_id FK
        INTEGER position
    }
    instructor_grants {
        TEXT user_id PK,FK
        TEXT granted_by FK
    }
    enrolments {
        TEXT course_id PK,FK
        TEXT learner_id PK,FK
    }
    lesson_progress {
        TEXT lesson_id PK,FK
        TEXT learner_id PK,FK
    }
    submissions {
        TEXT id PK
        TEXT course_id FK
        TEXT learner_id FK
        TEXT vault_asset_id FK
        TEXT status
    }
```

Source: `db/migrations/008_academy.sql:4-74`. Badges and eligibility are computed queries, not additional tables. A learner's enrolment/progress relationship and submitted-asset ownership are validated by application functions, not composite FKs.

### E.8 Logical references not enforced by database FKs

```mermaid
flowchart LR
    JOB[jobs.brief_id] -. logical text ID .-> DRAFT[studio_drafts.id]
    JB[jobs.booking_id] -. logical text ID .-> BOOK[bookings.id]
    SERV[bookings.service_id or doc.offerId] -. logical ID .-> SERVICE[services.id or synthetic job offer]
    BRIEF[bookings.doc.briefId] -. JSON ID .-> DRAFT
    ASSET[vault_assets.booking_id] -. logical text ID .-> BOOK
    DELIVERY[bookings.doc.deliverables.fileRef] -. JSON ID .-> VAULT[vault_assets.id]
    MENTOR[bookings.doc.mentorship.mentorId] -. JSON ID .-> USER[users.id]
    SAMPLE[creator_reviews.answers.assetId] -. JSON ID .-> VAULT
    PORT[job_applications.portfolio] -. JSON array .-> ITEM[portfolio_items.id]
    REPORT[reports.portfolio_item_id and handle] -. captured reference .-> ITEM
    BLOCK[portfolio_publication_blocks.report_id] -. logical text ID .-> RP[reports.id]
    CAM[Campaign maps] -. in-memory booking reference .-> BOOK
```

This diagram supplements, not weakens, declared FKs in E.5–E.7. Cascading deletion of SQL rows cannot maintain these logical links or remove filesystem blobs automatically.

### E.9 Asset lifecycle sequence

```mermaid
sequenceDiagram
    actor Creator
    participant Web as React UI
    participant API as HTTP routes
    participant Vault as Vault domain
    participant Hub as Creator Hub
    participant Sharp as sharp
    participant DB as SQLite
    participant Disk as BlobStore disk
    actor Visitor
    Creator->>Web: Choose original and labels
    Web->>API: POST raw bytes with session and header
    API->>Vault: save(actor, bytes, details)
    Vault->>DB: Check owner quota
    Vault->>Vault: SHA-256 original bytes
    Vault->>Disk: Put private asset blob
    Vault->>DB: Insert metadata
    Note over Vault,Disk: On insert failure, attempt compensating blob deletion
    Vault-->>Web: Asset metadata and fingerprint
    Creator->>Web: Choose owned image and confirm publication permission
    Web->>API: POST Hub item or publish action
    API->>Hub: Publication request
    Hub->>Vault: Load owned original
    Hub->>DB: Review and fingerprint-block checks
    Hub->>Sharp: Rotate, resize, JPEG re-encode without EXIF
    Sharp-->>Hub: Public copy bytes
    Hub->>Disk: Put published copy
    Hub->>DB: Save publication and consent
    Visitor->>API: GET public media
    API->>Hub: Check profile and item published
    Hub->>Disk: Read copy
    API-->>Visitor: JPEG copy only
    Creator->>API: GET Vault export
    API->>Vault: Load available owner originals
    Vault->>DB: Owner asset IDs/metadata
    Vault->>Disk: Read original bytes
    API-->>Creator: Base64 JSON archive
    Creator->>API: Unpublish portfolio item
    API->>Hub: Unpublish owner item
    Hub->>DB: Mark hidden
    Hub->>Disk: Delete public copy
    Note over Creator,Disk: Vault original retained; no original-delete endpoint
```

Evidence: `api/routes/vault.mjs:5-29`; `api/domains/vault/vault.ts:108-179`; `api/domains/creators/hub.ts:237-242,325-378,475-481`. Profile publication is a separate prerequisite for public access. KYC and booking/Academy attachment access are distinct workflows described in Sections 18–20, not public publication steps.

## Appendix F — Evidence Index

### F.1 Repository sources and reference conventions

References use the audited commit's line numbers; ranges identify inspected definitions, not runtime execution. Abbreviated source filenames in Sections 11–29 and diagrams resolve as follows. Schema filenames without prefix always mean `db/migrations/`. Frontend screen basenames resolve under the feature path shown below. No reference depends on a remote dashboard or live URL.

| Evidence group | Repository paths / primary anchors | Supports |
|---|---|---|
| Bootstrap/composition | `api/server.mjs:74-104,106-188`; `api/http.mjs:15-47,64-120`; `api/config.mjs:15-47` | Architecture, route registration, errors/CSRF/config/startup |
| Accounts/terms | `api/domains/accounts/accounts.ts:4-50,54-103,121-257`; `api/domains/accounts/terms.mjs:1-17`; `api/routes/auth.mjs:5-94` | Roles, password/session/Google/terms, phone gap |
| Trust | `api/domains/trust/checks.ts:29-71`; `api/domains/trust/verification.ts:65-378`; `api/routes/trust.mjs:5-52` | Contact/manual KYC/business/moderation, privacy lifecycle |
| Vault/Hub | `api/domains/vault/vault.ts:6-16,84-198`; `api/domains/creators/hub.ts:157-560`; `api/routes/vault.mjs:5-48`; `api/routes/hub.mjs:5-42` | Ownership/quotas/assets/consent/EXIF/discovery/storefront |
| Publishing review | `api/routes/creator-review.mjs:21-144,156-180` | Separate reviewers, private sample, opted-in video AI, decision |
| Marketplace | `api/domains/marketplace/booking.ts:14-19,124-448`; `api/domains/marketplace/store.ts:5-40`; `api/domains/marketplace/jobs.ts:124-306`; `api/domains/marketplace/reviews.ts:49-83`; `api/domains/marketplace/catalog.ts:1-23` | Lifecycle, persistence, applications/invites/reviews, catalog |
| Matching | `api/domains/marketplace/matching.ts:76-259`; `api/routes/jobs.mjs:31-97` | Ranked/AI matches, validation/fallback, job endpoints |
| Financial/campaigns | `api/domains/payments/settlement.mjs:1-114`; `api/domains/campaigns/redemption.ts:60-172`; `api/routes/bookings.mjs:114-298` | Simulation/two-sided fees/export/volatility |
| Studio/AI | `api/domains/studio/studio.ts:93-149,153-274,297-399`; `api/adapters/ai/gemini.ts:27-108`; `api/routes/studio.mjs:4-21` | Prompts, schema/approval/fallbacks, provider limits |
| Academy | `api/domains/academy/academy.ts:102-433`; `api/routes/academy.mjs:5-54` | Learning/teaching/grants, shared Vault/badges |
| Persistence adapters | `api/adapters/db.ts:11-49`; `api/adapters/storage.ts:4-52`; `api/adapters/messaging.ts:6-24` | SQLite/FK/WAL, disk seam, log-only delivery |
| Schema | `db/migrations/001_init.sql:4-118`; `db/migrations/002_google_identity.sql:1-4`; `db/migrations/003_creator_reviews.sql:1-13`; `db/migrations/004_trust.sql:5-60`; `db/migrations/005_marketplace.sql:4-54`; `db/migrations/006_portfolio_reports.sql:1-16`; `db/migrations/007_job_invites.sql:2-9`; `db/migrations/008_academy.sql:4-74`; `db/migrations/009_terms_acceptances.sql:1-6` | Complete table/relationship/constraint inventory |
| Seed/demo | `db/seeds/seed.mjs:59-78,128-218,283-328,394-406`; `api/domains/accounts/demo-avatars.ts:1-14` | Fictional personas/trust/jobs/reviews/courses and reset side effects |
| Frontend infrastructure | `web/src/main.tsx:1-19`; `web/src/App.tsx:9-101`; `web/src/lib/api.ts:17-64`; `web/src/lib/auth.tsx:16-60`; `web/src/lib/useApi.ts:4-32`; `web/src/lib/format.ts:1-51` | Route/UI state, API calls, session state, formatting and browser hash |
| Layout/UI/styles | `web/src/components/layout.tsx:12-166`; `web/src/components/ui.tsx:12-246`; `web/src/components/brand.tsx:36-62`; `web/src/styles/app.css:16-32,108-129,180-217`; `web/src/styles/tokens.css:1-99`; `web/src/styles/landing.css:1-142` | Navigation, semantic helpers, design/mobile/accessibility evidence |
| Auth/legal screens | `web/src/features/auth/SignUp.tsx:9-109`; `web/src/features/auth/SignIn.tsx:15-114`; `web/src/features/auth/GoogleButton.tsx:23-104`; `web/src/features/legal/TermsPage.tsx:6-74` | Signup/login/terms/Google client |
| Creator screens | `web/src/features/creator-hub/HubEditor.tsx:27-555`; `web/src/features/creator-hub/HubView.tsx:15-135`; `web/src/features/creator-hub/PublicHubPage.tsx:11-109`; `web/src/features/creator-hub/Directory.tsx:14-118`; `web/src/features/creator-hub/CreatorReview.tsx:22-180`; `web/src/features/vault/VaultPage.tsx:30-229` | Connected Hub/Vault/public review surfaces |
| Booking/financial screens | `web/src/features/marketplace/BookService.tsx:11-103`; `web/src/features/marketplace/BookingDetail.tsx:15-329`; `web/src/features/marketplace/BookingsPage.tsx:10-55`; `web/src/features/earnings/EarningsPage.tsx:25-138`; `web/src/features/earnings/PaymentsPage.tsx:12-50` | Booking/terms/delivery/simulation/exports |
| Other business screens | `web/src/features/jobs/JobsPage.tsx:31-148`; `web/src/features/jobs/NewJobPage.tsx:20-117`; `web/src/features/jobs/JobDetail.tsx:15-261`; `web/src/features/matching/MatchPage.tsx:13-98`; `web/src/features/matching/Suggestions.tsx:11-89`; `web/src/features/trust/VerifyPage.tsx:13-307`; `web/src/features/admin/AdminPages.tsx:20-196`; `web/src/features/home/Home.tsx:53-210` | Jobs/matching/trust/admin/home |
| Studio/learning screens | `web/src/features/studio-ai/StudioPage.tsx:15-159`; `web/src/features/studio-ai/DraftPage.tsx:29-256`; `web/src/features/academy/CatalogPage.tsx:14-132`; `web/src/features/academy/LearnPage.tsx:14-246`; `web/src/features/academy/TeachPage.tsx:18-294`; `web/src/features/academy/CourseReviewPage.tsx:17-135` | Optional tools/learning and their backend integrations |
| Landing illustrations | `web/src/features/landing/content.ts:8-91`; `web/src/features/landing/faux.tsx:10-77`; `web/src/features/landing/sections/Hero.tsx:64-92`; `web/src/features/landing/sections/HowItWorks.tsx:10-101`; `web/src/features/landing/sections/Matching.tsx:10-82`; `web/src/features/landing/sections/Academy.tsx:17-75`; `web/src/features/landing/sections/AddOns.tsx:10-24`; `web/src/features/landing/useAudience.ts:18-42` (all under same landing directory) | Hardcoded/sample/claim register |
| Tests | Complete per-file Appendix D; `tests/helpers/fixtures.mjs:12-49` | VERIFIED IN TEST SOURCE only |
| Deployment | `Dockerfile:4-21`; `render.yaml:3-31`; `vercel.json:4-20`; `.vercelignore:1-11`; `.dockerignore:1-8`; `.gitignore:1-7`; `.github/workflows/ci.yml:3-52`; `web/vite.config.ts:5-23` | Declared build/proxy/persistence/security/release controls |
| Scripts/configuration | `package.json:1-44`; `package-lock.json`; `scripts/dev.mjs:6-32`; `scripts/e2e-server.mjs:8-18`; `scripts/grade-photos.mjs:1-65`; `.env.example:1-34`; both `tsconfig.json` files | Runtime/dependency declarations, effects not executed |
| Documentation | Section 6 inventory; `web/public/photos/README.md:15-32` | Claims/contradictions/principles; not operational proof |

### F.2 Negative-search and verification boundaries

| Searched concern | Inspected repository boundary | Conclusion / limitation |
|---|---|---|
| Phone auth/recovery/closure | All account/auth source, frontend auth/legal, full endpoint and migration inventory | No phone signup/reset/account purge route located |
| Booking alternatives/refunds | Booking/jobs/payments/campaign modules, UI actions, all routes/schema | No BR-08 paths or sandbox provider/refund implementation |
| External integrations | All adapters/imports, configuration names, package manifests, routes and provider call sites | Google/Gemini real code; logger only messaging; no payment/KYC/WhatsApp/analytics provider found |
| Background tasks/backups/metrics | `api/workers`, server/runtime scripts, `.github`, deployment files, schema and routes | No operational worker/scheduler/backup/restore/pilot-metric implementation located |
| Documentation/guidelines | Tracked Markdown/tool design context, repository/ancestor AGENTS search, root inventory | No additional ADR/OpenAPI/ownership/contributor/runbook documents located; conversation instructions apply |
| Frontend missing APIs | Shared API client call sites and route patterns, including dynamic booking action loop | No unmatched operational path located; static matching is not a passing browser journey |
| Deployed/privacy/legal facts | No external access permitted | NOT VERIFIED; questions remain in Section 32 |

### F.3 Audit integrity and final validation record

Only this authorised document was created. No application code or existing documentation was modified; no dependencies or database contents changed; no server/provider/test runner was started. No files were staged, no commit created and nothing pushed. Parent directories were created only as needed for this document.

Final read-only verification inspected the document directly because ordinary `git diff` omits this untracked file. It confirmed the required heading set, BR/domain IDs, inventories, dispositions, reference ranges, table shapes, internal anchors and balanced diagram fences. Mermaid source was reviewed for consistency with implementation; diagram rendering is **NOT VERIFIED** because no renderer/dependency installation was used. No pre-existing non-ignored user changes existed at the baseline.

| Final verification item | Observed result |
|---|---|
| Required document sections | All 34 numbered sections, Document Control/contents and Appendices A–F present |
| Requirements / domains | BR-01–BR-14 individually assessed; D01–D25 accounted for |
| Requirement classifications | IMPLEMENTED 3; PARTIALLY IMPLEMENTED 6; SIMULATED 1; INTERFACE ONLY 0; DOCUMENTED ONLY 1; NOT IMPLEMENTED 3; NOT VERIFIED 0; total 14; BR-12 NOT IMPLEMENTED |
| API inventory | 109 rows: 45 GET, 56 POST, four PUT, one PATCH, three DELETE; transition loop expanded |
| Database inventory | 29 table rows (28 application + migration tracking); nine migrations; 24 explicit secondary indexes |
| Screens | 32 inventory rows covering 34 concrete leaf routes; grouped teaching routes counted separately |
| Tests | 18 files, 118 declaration sites, 121 source-enumerated cases; no execution |
| Dispositions | 36 rows: KEEP 9, REFACTOR 25, REBUILD 2 |
| Findings | 21 unique findings: CRITICAL 3, HIGH 7, MEDIUM 9, LOW 1, INFORMATIONAL 1 |
| Diagrams | Ten Mermaid diagrams plus one text repository map; existing-state only; render unverified |
| Source references | All 873 numbered inline source references resolved to existing files and within actual line bounds at validation; evidence meaning remains subject to team review |
| Markdown | Table column counts consistent, internal anchors resolve, fences balanced; direct source inspection completed |
| Sensitive content | No credential/key/token values or real personal records intentionally included; targeted secret-pattern scan found no key/token/private-key markers; no general secret-detection certification |
| Inspection host runtime | `node --version` reported `v24.22.1`; this verifies the available inspection runtime only, not deployed runtime or successful application execution |
| Final branch | `docs/system-design` unchanged |
| Final HEAD | `ec8e696a9e67a5add500f6d59df27248e3cad8f2` unchanged |
| Tracked changes / staged files | Both empty; `git diff --check` reported no tracked whitespace errors; document checked separately |
| Final untracked status | Only `?? docs/system-design/audits/01-existing-system-audit.md` |

The only created file is this audit document; only its required parent directories were added. The audit does not certify legal compliance, security, deployed availability, provider pricing or pilot acceptance. Phase 1 is complete as a static repository audit; review and runtime verification remain outstanding.
