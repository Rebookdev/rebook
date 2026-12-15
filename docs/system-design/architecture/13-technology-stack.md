# Rebook — Technology Stack Assessment

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-13 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Evidence inventory and unselected technology alternatives only; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Position and sources

The existing stack is evidence, not an approved target selection. `package.json`, `package-lock.json`, `Dockerfile`, `.github/workflows/ci.yml`, `web/vite.config.ts`, `api/adapters/` and D-01 are static sources; none was executed. There is one root package manifest, not a separate `web/package.json`. [D-10](10-architecture-evaluation.md) records the dependency gates preventing D-11/D-12.

## 2. Technology position register

| Layer | AS-IS | Candidate target / evaluation | Position / dependency |
|---|---|---|---|
| Browser UI | React, TypeScript, React Router, Vite, motion and Rebook font/token conventions | Retain first; quantify accessibility, navigation, bundle/data cost and team familiarity before any replacement | Unselected; Frontend lead / ADR-001; DEC-040 |
| Design system | Montserrat, Instrument Serif, Space Mono; paper/ink/wine/sky palette; existing CSS tokens | Preserve DESIGN.md and accessible states; no unrelated visual system | Existing product/design authority, not permission to change CSS |
| Runtime | Node 24.x engine; scripts use experimental TypeScript transform flags | Agree exact supported patch/version policy and source/build compatibility | DEC-045; no new runtime chosen |
| Backend | Custom Node HTTP routing with domain TypeScript and adapters | Retain, incrementally centralise common validation/authorisation, or compare a framework | ADR-002; lead joint evaluation pending |
| Relational storage | SQLite through `node:sqlite`; startup migration mechanism | PostgreSQL target engine APPROVED; evaluate asynchronous access, SQL/type conversion and pooled connections | DEC-044; ORM/driver/version/provider remain unapproved |
| Media | File/metadata adapters; sharp-derived public images; private originals | Local durable volume or storage-provider adapter, never public originals by default | ADR-004/018; video/audio and cost pending |
| Authentication | Password/email sessions, configured Google; phone contact proof separate | Phone registration required; retention of optional methods and recovery/session design evaluated | ADR-010; DEC-010/037; no provider replacement |
| Advisory AI | Optional Gemini with editable template/deterministic discovery fallback | Provider-agnostic advisory boundary and permitted-data enforcement | DEC-008/029; content approval distinct from matching reasons |
| Messages | SMS/email interface with logging implementation | Operational delivery with budgets/status/retry; WhatsApp/push independent optional scopes | ADR-007; DEC-010/036/042 |
| Payments | Local simulated secured flag and on-read arithmetic/CSV | Mandatory provider-supported sandbox; conditional direct-report model; no live transfer | ADR-005; DEC-001/002/018/019 |
| Offline/install | No audited production PWA lifecycle | Evaluate app shell, text drafts, secure cache limits and browser degradation | ADR-013/014; DEC-038–041 |
| Jobs / event work | Synchronous application work, worker scaffolding | Durable in-process dispatch, scheduled polling or independent worker only if justified | ADR-008; no broker selected |
| CI / automation | npm locked install, typecheck, tests, Vite build and Chromium E2E configured on main push/PR | Preserve existing capability; additive verification and adoption proposals | DEC-047; configured does not mean passed or enforced on all branches |
| Deployment | Dockerfile; Vercel/Render declarations, paid disk/region assumptions | Reassess costs, processing locations and PostgreSQL/media recovery together | ADR-009; no hosting selection or deployment proof |
| Observability/recovery | Limited health/configuration and no demonstrated coordinated restore | Budgeted logs/health/alerts and verified record-plus-file restoration | ADR-011/012; DEC-025/031/032 |

## 3. PostgreSQL consequences requiring review

The current synchronous `node:sqlite` call pattern is not assumed compatible with the eventual PostgreSQL driver. Inventory prepared SQL, placeholders, SQLite pragmas/functions/types/defaults, JSON payload handling, generated identifiers, transaction boundaries and migration ordering. Compare direct SQL and optional query/ORM tooling on transparent migrations, type safety, transaction control, testing, team learning and rollback; no ORM is prescribed.

Design connection ownership, pool sizing against actual hosting limits, timeout/cancellation behaviour, schema/data validation, representative concurrent writes and isolated CI fixtures. No target numerical pool size, PostgreSQL version, source conversion, schema or migration file is produced. DEC-044 does not approve Docker/Compose, region or paid managed storage. [ADR-003](adr/ADR-003-database-engine.md) records the approved boundary and missing original rationale.

## 4. Decision and verification handoff

Before selection, each lead should provide compatibility evidence and operational burden for its layer; QA should assess characterisation/regression strategy. Preserve AUD-019 controls and all simulated/genuine labels. Record architectural choice separately from a successful installation, test or migration.

SD-04-007 runtime compatibility assessment and SD-04-004 trade-off evidence can use this document. Tasks requiring evaluation “with” named workstreams or independently reviewed technology choices remain open. No new technology adoption, package modification or service access occurs.
