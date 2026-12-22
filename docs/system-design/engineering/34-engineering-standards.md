# Rebook — Engineering and Contribution Standards Proposal

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-34 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 preparation; 8/9/10 handoff / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Proposed engineering conventions and automation plans only; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Authority and existing workflow](#1-authority-and-existing-workflow)
- [2. Engineering conventions](#2-engineering-conventions)
- [3. Candidate command interface](#3-candidate-command-interface)
- [4. Verification structure and CI parity](#4-verification-structure-and-ci-parity)
- [5. Contribution and Git decisions](#5-contribution-and-git-decisions)
- [6. Repository-file candidates and handover](#6-repository-file-candidates-and-handover)

## 1. Authority and existing workflow

DEC-045–048 and ADR-016/017 remain unapproved. Preserve npm/scripts/lockfile and existing GitHub Actions capability until reviewed. Coding conventions below are proposals, not evidence of adoption or permission to edit code/configuration. AGENTS.md is explicitly excluded from planned additions.

Static CI inspection confirms locked `npm ci`, typecheck, unit/API tests, Vite build and Chromium E2E on main push/PR, with read-only contents permission and AI disabled. Branch protection, actual outcomes and applicability to documentation branches are not established. Do not claim a required status check merely because a workflow exists.

## 2. Engineering conventions

| Area | Proposed reviewable convention | Evidence expected before adoption |
|---|---|---|
| TypeScript / errors | Explicit domain input/outcome types; validate untrusted boundaries; distinguish policy refusal, conflict, unknown external result and internal failure | Integration/Frontend/Data review; no unapproved error/HTTP contract |
| Files/directories/components | Follow existing naming until agreed; group domain responsibility and reusable UI without cross-feature hidden authority | Lead directory examples and maintenance ownership |
| Module/shared code | Keep domain rules independent of UI/transport/provider details; shared helpers must not bypass ownership/membership/lifecycle checks | Dependency conventions and meaningful boundary checks |
| Logging | Structured safe operation/correlation outcomes; never identity docs, secrets, code contents, private media or financial credentials | Privacy/operator review and redaction tests |
| Dependencies/env | One reproducible lock strategy, reviewed additions, no real secrets in source/templates; record required optional configuration | Version/manager policy DEC-045 and clean setup evidence |
| API changes | Contract and consumer review before implementation, version/compatibility/failure/migration notes | Integration/Frontend/Data/QA reviewed slice; D-21 remains gated |
| Data migrations | Ordered immutable approved changes, isolated validation and rollback plan; no production startup assumptions | Data Engineering-led migration process |
| Tests | Domain intent/outcome names, isolated deterministic fixtures, no assertions changed merely to hide defects | QA/lead review; no arbitrary coverage threshold |
| Documentation | One authoritative location/ID, relative links, decision provenance, meaningful examples and review/evidence status | Document consistency/link checks and scope review |
| Ownership | PM-confirmed domain reviewer/backup, support and dependency escalation routes | DEC-025/034/035; no invented CODEOWNERS entries |

## 3. Candidate command interface

No Makefile is created. Each future target must state prerequisites, actual command effects, supported OS, clear help, predictable exit status, actionable error, safe rerun behaviour and delegation to agreed tooling. POSIX make/WSL availability must be evaluated, not assumed on every Windows setup.

| Candidate | Purpose | Effect class |
|---|---|---|
| make help | Explain targets, prerequisites and side effects | Inspection |
| make setup | Prepare approved disposable development environment | Mutating |
| make install | Locked dependency installation | Mutating |
| make dev | Start development application workflow | Starts services / may seed; document effects |
| make up | Start approved container services | Starts services |
| make down | Stop services; do not silently remove data | Stops services |
| make logs | View redacted service logs | Inspection; protected content |
| make db-up | Start local database dependency | Starts service |
| make db-down | Stop database without implicit deletion | Stops service |
| make migrate | Apply approved development migrations | Mutating schema/data; isolated only |
| make seed | Apply deterministic fictional fixtures | Mutating data |
| make lint | Check agreed coding rules | Non-mutating source validation |
| make format | Apply formatting | Mutating source |
| make format-check | Verify formatting without writes | Non-mutating source validation |
| make typecheck | Validate TypeScript | Non-mutating source validation |
| make test | Aggregate agreed automated tests | Isolated test effects; never production |
| make test-unit | Pure/domain unit suite | Isolated validation |
| make test-integration | Domain/database/HTTP integration | Disposable fixture effects |
| make test-e2e | End-to-end journeys | Isolated browser/test services |
| make test-pwa | Agreed manifest/worker/offline/device-support checks | Isolated validation; physical tests separate |
| make coverage | Report meaningful approved coverage evidence | Generated reports only; no arbitrary target |
| make build | Build applications | Generated output; source unchanged |
| make verify | Aggregate approved checks with local/CI parity | Must not silently modify source/config/data outside disposable fixtures |

Do not make migrate/seed/reset/install/format implicit parts of verify. Build/test reports may write declared disposable outputs; “non-mutating” means no silent tracked-source/configuration changes or real data effects. Guard destructive development operations with explicit disposable target identification, separate invocation and clear failure if environment is ambiguous.

## 4. Verification structure and CI parity

Proposed future organisation; existing `scripts/dev.mjs`, `e2e-server.mjs` and `grade-photos.mjs` retain their roles unless reviewed. This is a plan, not a created script tree.

```text
scripts/
  verification/
    verify-environment
    verify-api-contracts
    verify-migrations
    verify-pwa
    verify-documentation
    verify-architecture
  development/
    setup
    seed
  operations/
    backup
    restore-check
```

| Check family | Local / CI expected evidence | Gate / boundary |
|---|---|---|
| Environment/dependencies | Agreed runtime/lock/install, names-only env template consistency, clean setup | DEC-043/045; no installing here |
| Source checks | Typecheck, non-mutating format/lint, module-boundary conventions | Tool adoption pending; preserve existing typechecks |
| Data | Migration ordering/schema compatibility/concurrency, isolated target PostgreSQL fixtures | Requires reviewed data slice; no migrations executed |
| Contracts | API schema/source/consumer consistency, invalid and stale requests, provider fakes | D-21–D-23/S-13 gated until scope agreement |
| Browser/build | Production build, current E2E, PWA manifest/worker/cache/fallback/old-client checks if adopted | Physical device and accessibility evidence separately identified |
| Documentation/architecture | Internal links, authoritative IDs, approved versus proposed claims, diagram-source consistency | Regex/lint is not semantic or lead acceptance |
| Aggregation | Same approved checks/options/exit behaviour, versions and fixture seed in local and CI | Record omissions/environment differences, not fictitious parity |
| Operations | Backup/restore/check and deployment evidence | Separate privileged process, owners and authorisation; never ordinary verify |

DG-54 candidate quality-gate flow does not select tools or configure CI:

```mermaid
flowchart LR
    R["Approved requirement / reviewed change"] --> L["Local non-mutating agreed checks"]
    L --> P["PR review and isolated CI"]
    P --> C["Locked install / type / agreed lint and format-check"]
    C --> T["Isolated unit / integration / contract / migration checks"]
    T --> B["Build / browser / adopted PWA / docs and boundary checks"]
    B --> E["Evidence: pass, fail, skip or incomplete"]
    E --> A{"Required reviews and release conditions met?"}
    A -->|"No"| H["Hold; resolve defect, decision or environment issue"]
    A -->|"Yes"| S["Separately authorised staging / smoke verification"]
```

## 5. Contribution and Git decisions

Evaluate feature/fix/docs branch names, Conventional Commits, PR descriptions tied to requirements/evidence, required reviewers, workstream code ownership, branch protections and conflict responsibility. Compare squash, merge-commit and rebase strategies with history/debugging/coordination needs; none is selected. Release branches are optional only if justified by cadence.

**Proposed Definition of Ready:** approved or explicitly conditional requirement slice, acceptance parameters/dependencies, owner/reviewer, isolation/fixture needs and reviewed contract/design appropriate to the change.

**Proposed Definition of Done:** behaviour/permissions/history meet the agreed criteria; relevant tests/reviews and docs complete; pass/fail/skip/incomplete and residual risks reported; compatibility/migration/rollback evidence included when applicable. Stakeholder acceptance and operational release approval remain distinct.

For suitable implementation, propose Red-Green-Refactor: approved requirement → acceptance → failing test with expected failure → minimum behaviour → pass → refactor → regression → engineering checks → review. Characterisation precedes significant changes to under-covered behaviour; exploratory, accessibility, physical-device and policy review remain valid methods.

## 6. Repository-file candidates and handover

| Candidate | Static state | Proposed action / decision |
|---|---|---|
| Root README.md | Existing | Review setup/claims after approved design; do not modify in this task |
| CONTRIBUTING.md / CHANGELOG.md / SECURITY.md | Absent in inspected conventional locations | PROPOSED; contribution/release/disclosure owner needed |
| .env.example / .gitignore / .dockerignore | Existing | EXISTING — REVIEW REQUIRED; protect secrets, local data and declared generated outputs |
| .editorconfig | Absent | PROPOSED editor consistency |
| Makefile | Absent | PROPOSED; interface above, no implementation |
| Dockerfile | Existing | EXISTING — REVIEW REQUIRED; development mix separate |
| Compose / runtime-version file | Absent | PENDING DECISION DEC-043/045 |
| ESLint / Prettier config | Absent in inspected standard inventory | PROPOSED; no dependency/configuration added |
| Git hooks | No configured conventional hook system established | OPTIONAL; must not replace CI |
| GitHub Actions | Existing | EXISTING — EXTENSION REQUIRED only after agreed checks |
| CODEOWNERS / PR template | Absent at inspected conventional locations | PROPOSED; PM/lead ownership first |
| Issue templates | Absent | OPTIONAL, based on useful support/defect context |

D-33 onboarding and D-35 release proposals should be handed over with actual owners and review dates once supplied, not fabricated in this draft. DG-53 TDD workflow is described in D-28; no engineering practice/tool is represented as implemented.
