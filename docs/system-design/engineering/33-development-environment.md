# Rebook — Development Environment Options and Onboarding Plan

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-33 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 supporting preparation; 8/9/10 handoff / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Environment options and future reproducibility procedure; no setup executed; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Existing conventions

Static evidence: root `package.json` declares Node 24.x and npm scripts; `package-lock.json` exists. README uses npm. `scripts/dev.mjs` seeds fictional data and starts API/frontend. The Dockerfile is production-oriented, with build/pruned runtime and persistent-data assumptions. No Compose file, runtime-version file or separate web manifest was found at the conventional locations in the inspected inventory.

These are current conventions, not authority for a new package manager, database access layer or developer-container choice. DEC-043/045/047 remain open; PostgreSQL engine approval under DEC-044 does not configure local services.

## 2. Workflow comparison

| Option | Useful property | Constraints to verify with leads |
|---|---|---|
| Host Node app + PostgreSQL in a container | Candidate simpler code/watch workflow and disposable DB service | Docker availability/RAM, host/container networking, actual ports, mounted persistence, credentials and OS support |
| App + DB in Compose | Candidate startup/dependency consistency | Resource budget, file watching, user/file permissions, image rebuild time and Windows path behaviour |
| Host-only app/database | Avoid mandatory container runtime if unsuitable | More local setup/version variance; backup/reset and CI parity need documentation |
| Current SQLite baseline | Reproduces AS-IS for characterisation before approved migration | Must be visibly different from a future PostgreSQL setup; not the approved target engine |

No option is selected. Windows with WSL and Linux are proposed support targets; native Windows behaviour must be evaluated separately rather than assumed equivalent. Verify clean setup on actual student hardware before mandating Docker.

## 3. Reproducibility contract to agree

| Item | Proposed documentation requirement | Current unknown |
|---|---|---|
| Runtime | Record exact supported Node/tool versions and version-management method; preserve TypeScript-transform script compatibility | DEC-045 patch policy/tool |
| Package installation | Keep one reviewed lock strategy and reproducible local/CI installation; npm remains baseline until changed | Package-manager/version agreement |
| Environment | Names-only templates, purpose/required/optional/default, safe local ports and isolated credentials; never copy production secrets | Actual optional providers and feature flags |
| Local PostgreSQL | Health, version, service identity, durable/disposable data modes and connection configuration | Version/driver/ORM/Compose approval |
| Startup | Check prerequisites/ports, start required dependencies, wait for health then application; report actionable failure | Required service mix and health implementation |
| Data | Deterministic fictional fixtures, distinct database/storage locations, repeatable seeding and clean teardown | Seed/schema adaptation and ownership |
| Persistence/reset | Explain volumes/data directories, normal shutdown versus explicit destructive disposable reset | Reset approval/guard design |
| Integrations | Disabled/fake/sandbox mode and clear missing-service fallback; no accidental real SMS/spend | Adopted adapters and sandbox credentials |
| CI parity | Same agreed checks and isolated PostgreSQL/data version; distinguish SQLite characterisation from target tests | Migration/test environment constraints |
| Troubleshooting | Explain port conflict, unhealthy DB, wrong runtime, missing config, permissions, stale fixtures and locked files | OS-specific observations not yet executed |

## 4. Clean onboarding verification plan

1. QA/engineering leads agree supported OS/hardware and a fresh disposable workspace with no real personal data.
2. Inspect the approved README/environment instructions and verify prerequisites; do not assume installed Docker or a chosen ORM.
3. Perform the documented locked installation and record versions, working directory and actual outcome.
4. Start only required local services in approved order; verify health, port routing, persistence and isolated storage.
5. Seed deterministic fictional data, run separately authorised local integration checks and record failures as product/instruction/environment issues.
6. Shut down normally and reopen to demonstrate declared persistence. Test destructive reset only on named disposable data under explicit handling.
7. Repeat on supported Windows/WSL/Linux and CI as agreed; compare outcomes and fix approved documentation/configuration separately.

No onboarding/setup/test step was run in this documentation task.

## 5. Operational safeguards and handover

Candidate `make setup/install/dev/up/down/logs/db-up/db-down/migrate/seed` may delegate approved commands; they are future interfaces, not existing targets. Keep normal verification non-mutating. Current `db:reset` deletes configured data/uploads and must never be included in generic verify or treated as harmless shutdown.

DG-52 local Docker topology is not produced because service mix/lead constraints remain open. ADR-015 compares options. PM coordinates primary/backup maintenance ownership under DEC-034; no individual assignment is invented. D-34 supplies command safety/CI standards, D-28 supplies independent reproduction evidence requirements.
