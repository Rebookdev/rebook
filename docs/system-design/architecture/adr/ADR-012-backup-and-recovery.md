# Rebook — ADR-012 — Backup and Recovery

## Document Control

| Field | Value |
|---|---|
| Identifier / version | S-12 / 0.1 |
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

No demonstrated coordinated database-and-file restore exists. PostgreSQL is approved target; current SQLite remains a migration/rollback source.

Confirmed BR priorities and the full requirements/rules remain in D-03/D-04. BR-06 is sandbox MUST; BR-08/14 survive optional feature/dashboard decisions. BR-09/10/13 elevations, jobs, Studio, standalone Vault, PWA and engineering-tool adoption remain unconfirmed.

## 2. Options and trade-offs

| Option | Consideration |
|---|---|
| Coordinated database and media recovery points | Evaluate common references/manifests, integrity, copy protection and lost-object reconciliation. |
| Database native backup / export options | Evaluate selected version/provider capabilities, consistency, key handling and recovery drill evidence; no command/tool selected. |
| Independent uncoordinated copies | Cannot be presumed sufficient if records/files diverge; document residual risks and reconciliation requirements. |

## 3. Decision and justification

**Decision status:** PENDING DECISION; options document PENDING REVIEW.

Agree acceptable data loss and recovery duration before choosing frequency/tooling; require a witnessed restore of records plus associated files before pilot readiness.

## 4. Consequences and migration implications

Record owner/backup owner, access/encryption/retention, incident cutover, validation/reconciliation and rollback compatibility. No RPO/RTO value, interval or restore success is approved here; D-27 remains gated.

No implementation is performed. Any selected option must preserve current useful behaviour and historical records, define compatibility/rollback and later provide isolated verification evidence. D-10 records explicit entry gates for dependent deliverables; preparing this options record does not satisfy lead engagement or reviewed-slice prerequisites.

## 5. Dependencies and review responsibilities

Related decisions: DEC-024, DEC-025, DEC-030, DEC-031, DEC-032, DEC-044. Status and owners remain in [D-02](../../requirements/02-requirements-clarification.md); no response is invented.

AUD-006/007/010/013/015; D-25 lifecycle and D-28 recovery scenarios; Cloud/Data/QA/privacy/operator.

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
