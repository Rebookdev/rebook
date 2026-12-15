# Rebook — ADR-017 — Build Automation and Verification Tooling

## Document Control

| Field | Value |
|---|---|
| Identifier / version | S-23 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4; associated later-phase inputs / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../../audits/01-existing-system-audit.md), [D-02](../../requirements/02-requirements-clarification.md) v0.1, [D-03](../../requirements/03-software-requirements-specification.md) v0.2, [D-04](../../requirements/04-business-rules.md) v0.2, [D-05–D-09](../../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Options record prepared; joint evaluation/selection/review not performed; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Context and constraints

npm scripts and main-targeting CI already configure typechecks, tests, build and Chromium E2E. No Makefile, lint/format tool adoption or generic verification scripts are implemented.

Confirmed BR priorities and the full requirements/rules remain in D-03/D-04. BR-06 is sandbox MUST; BR-08/14 survive optional feature/dashboard decisions. BR-09/10/13 elevations, jobs, Studio, standalone Vault, PWA and engineering-tool adoption remain unconfirmed.

## 2. Options and trade-offs

| Option | Consideration |
|---|---|
| Existing npm interface | Preserve current capability and lockfile semantics. |
| Thin Makefile delegating existing commands | Candidate common interface; evaluate WSL/Linux support, prerequisite checks, descriptions, exit codes and quoting. |
| Dedicated verification utilities | Only for repeatable checks with clear boundaries; operations backup/restore is separate from normal source verification. |

## 3. Decision and justification

**Decision status:** PENDING DECISION; options document PENDING REVIEW.

Evaluate additive non-mutating make verify with local/CI parity; no command implementation or toolchain replacement is approved.

## 4. Consequences and migration implications

Keep format separate from format-check and install/setup/seed/migrate/reset outside verify. CI must not silently mutate source, use real participant data or access production. Candidate root engineering files remain proposals; AGENTS.md additions excluded.

No implementation is performed. Any selected option must preserve current useful behaviour and historical records, define compatibility/rollback and later provide isolated verification evidence. D-10 records explicit entry gates for dependent deliverables; preparing this options record does not satisfy lead engagement or reviewed-slice prerequisites.

## 5. Dependencies and review responsibilities

Related decisions: DEC-043, DEC-045, DEC-047, DEC-048. Status and owners remain in [D-02](../../requirements/02-requirements-clarification.md); no response is invented.

AUD-015/020; D-34/D-33; QA/Cloud/Integration/Frontend/Data.

Required review packet: relevant lead constraints/comparison, scope and data/privacy consequences, operating/backup ownership, cost if any, migration/verification burden, proposed decision and explicit authorised outcome. PM coordinates DEC-034/035; founders approve spend, product/privacy authority approves policy. No review attendance, submission or acceptance is asserted.

## 6. Validation and outcome record

| Evidence | Current position |
|---|---|
| Author options/traceability preparation | Draft prepared from repository, D-01–D-09 and [D-10](../10-architecture-evaluation.md) |
| Lead evaluation / stakeholder response | Not recorded; required before selection/finalisation |
| Approved outcome | None recorded |
| Formal ADR acceptance | Pending; no named approver/date/evidence invented |
| Runtime/provider/cost/test/migration evidence | Not executed; future authorised work |

To record a later outcome, append actual context/options/decision/rationale/authority/date/evidence/consequences and update the roadmap only under authority. Preserve this draft's original evidence boundary; a recommendation is not approval.
