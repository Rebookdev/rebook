# Rebook — Release and Versioning Strategy Options

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-35 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 9 independent engineering preparation; later deployment conditional / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Release governance/compatibility proposal, no release or selected deployment; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Authority and decision scope

DEC-049 release responsibilities/versioning and DEC-048 collaboration remain open. Hosting, schema, API and PWA details are not selected; this is a release-control proposal, not a deployment runbook or approved release schedule. No tag, release, changelog, workflow, config or application file is created.

## 2. Version and release-record alternatives

Evaluate Semantic Versioning for public/consumer-visible contracts and application versions against the team's actual cadence; do not claim it is adopted. Keep a Changelog is a candidate human-readable convention. Proposed sections: Unreleased, Added, Changed, Deprecated, Removed, Fixed and Security; record actual release version/date and link approved evidence when it exists.

Distinguish product/application version, contract version, database migration revision, worker/cache generation and document revision. They need compatible mapping, not assumed identical numbers. Breaking changes require explicit consumer/migration communication and rollback limits.

## 3. Proposed release controls

| Stage | Required input / action | Hold condition |
|---|---|---|
| Prepare | Approved slice/change notes, owners/reviewers, feature exposure, API/schema/client compatibility and risks | Unanswered activation/policy decision or missing reviewer |
| Verify | Agreed local/isolated CI results, exact build/dependency/config/migration revisions and defects | Failed/incomplete required checks or unapproved exceptions |
| Staging | Isolated data/providers, migration/media/recovery rehearsal and smoke evidence | Unknown data effects, failed restore or no rollback route |
| Approve | Named authorised release owner, product/operations approval and spend if required | DEC-025/034/035/049 responsibilities absent |
| Deploy | Separately authorised controlled rollout with secrets/health/readiness and observability | This document provides no deployment authority |
| Post-deploy | Authorised smoke, financial/messaging/error/storage checks and actual outcome | Failed/unknown result triggers approved incident/escalation |
| Close | Actual release notes/tag/changelog, outcome, accepted residual risk and handover | Never label an unexecuted checklist passed |

## 4. Compatibility, flags and rollback

Proposed flags isolate unconfirmed jobs/Studio/Vault/PWA/video/audio/campaign/Academy exposure while preserving shared ownership, matching, BR-08 and BR-14. Flag values/persistence/authority must be designed and reviewed later; existing demo mode is not a general pilot feature-control policy.

Database/API changes must support the agreed old/new application window or an explicitly approved maintenance/migration boundary. Avoid destructive change before backup/restore and rollback evidence. Application rollback may be unsafe after incompatible schema/data changes; identify recovery versus compensating forward change and who approves each. No SQL or migration plan is invented while D-14–D-17 remain gated.

For adopted PWA, coordinate active/waiting workers, static cache generations, old tabs, owner drafts and API compatibility. User update choice and stale-client error/recovery must not silently replay obsolete agreements or money actions. Cache rollback is separate from data restoration. D-32 provides option inputs; no browser mechanism is universal or already implemented.

DG-55 is a proposed control flow, not an executed release:

```mermaid
flowchart TD
    P["Reviewed change and compatibility evidence"] --> S["Isolated staging / restore / smoke evidence"]
    S --> A{"Authorised release approval and operator available?"}
    A -->|"No"| H["Hold"]
    A -->|"Yes"| D["Separately authorised deployment"]
    D --> C{"Actual health and business smoke outcome"}
    C -->|"Known acceptable"| R["Record release and operational handover"]
    C -->|"Failed / unknown"| I["Incident owner evaluates safe recovery"]
    I --> B{"Rollback compatible with schema, files and clients?"}
    B -->|"Yes"| W["Authorised rollback and revalidation"]
    B -->|"No"| F["Approved recovery / forward correction; no blind rollback"]
```

## 5. Emergency procedure and production checklist

Emergency handling still needs incident ownership, minimally sufficient verification, approval and participant communications. Do not bypass financial/privacy authority or fabricate evidence under urgency.

Before any production/pilot release confirm actual scope/owners, target environment/region/budget, secrets, backup/media consistency, approved data lifecycle, migration compatibility/rollback, agreed checks/staging acceptance, health/readiness/monitoring, supported device/client behaviour, no fictional data exposed as genuine, support/escalation coverage and post-deploy evidence location.

These are conditions to agree, not a completed checklist or new deadlines. SD-09-117 release planning can be evidenced; deployment/review/approval/migration tasks remain open. Relevant Cloud/Integration/Frontend/Data/QA leads and PM must evaluate the proposal and confirm maintenance/backup ownership before handover.
