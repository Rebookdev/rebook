# Rebook — System Design Documentation Index

## Document Control

| Field | Value |
|---|---|
| Identifier / version | S-14 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 10 independent navigation / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](audits/01-existing-system-audit.md), [D-02](requirements/02-requirements-clarification.md) v0.1, [D-03](requirements/03-software-requirements-specification.md) v0.2, [D-04](requirements/04-business-rules.md) v0.2, [D-05–D-09](analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Navigation/authority consolidation only; presentation and reviewed-design communication remain gated; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Read this package](#1-read-this-package)
- [2. Deliverable inventory](#2-deliverable-inventory)
- [3. Entry gates and work that remains open](#3-entry-gates-and-work-that-remains-open)
- [4. Authority, ownership and handover](#4-authority-ownership-and-handover)
- [5. Validation and maintenance](#5-validation-and-maintenance)

## 1. Read this package

Rebook connects South African creatives with local businesses and potentially individual clients for a one-township Johannesburg pilot. Existing hackathon functionality is reusable but D-01 remains **NOT READY FOR PILOT**. Current SQLite is unchanged; PostgreSQL target engine is approved only. No new provider, architecture style, ORM, deployment, financial policy or engineering tooling is adopted by the independent drafts.

Start with [roadmap](SYSTEM_DESIGN_ROADMAP.md), [audit](audits/01-existing-system-audit.md), [clarification authority](requirements/02-requirements-clarification.md), [SRS](requirements/03-software-requirements-specification.md), [rules](requirements/04-business-rules.md) and [analysis](analysis/05-system-analysis.md). D-06 has 35 cases, D-07 balanced logical DFDs, D-08 exceptions/recovery and D-09 all BR/AUD gaps.

[D-10](architecture/10-architecture-evaluation.md) identifies entry gates and assessed alternatives; [D-13](architecture/13-technology-stack.md) distinguishes current stack from options. ADRs are decision drafts, with only ADR-003's engine boundary already confirmed. Supporting PWA/media/developer/engineering/release documents are conditional options. [D-25](security/25-personal-data-inventory.md) inventories 30 data categories; [D-28](quality-assurance/28-testing-strategy.md) plans verification; [D-29](quality-assurance/29-requirements-traceability-matrix.md) links source criteria; [D-31](planning/31-risk-register.md) preserves 19 risk IDs.

The continuation creates only listed documentation and synchronises the roadmap; it does not satisfy stakeholder review, missing engagement, acceptance parameters or executed verification. Phase 2's 11 and Phase 3's three unchecked tasks remain open.

## 2. Deliverable inventory

There are 60 registered artifacts, not 60 completed designs. Forty-one paths exist after this continuation (D-01–D-09 plus 31 new drafts/navigation and the existing roadmap), and 19 dependency-gated paths remain uncreated. Existing links resolve; inline paths below are deliberately not links to nonexistent files.

| ID / subject | Location | Evidence / approval boundary |
|---|---|---|
| D-01 — Existing System Audit | [audits/01-existing-system-audit.md](audits/01-existing-system-audit.md) | Static authoring complete; draft review/runtime acceptance pending |
| D-02 — Requirements Clarification | [requirements/02-requirements-clarification.md](requirements/02-requirements-clarification.md) | Existing draft and evidence boundary unchanged |
| D-03 — Software Requirements Specification | [requirements/03-software-requirements-specification.md](requirements/03-software-requirements-specification.md) | Existing draft and evidence boundary unchanged |
| D-04 — Business Rules | [requirements/04-business-rules.md](requirements/04-business-rules.md) | Existing draft and evidence boundary unchanged |
| D-05 — System Analysis | [analysis/05-system-analysis.md](analysis/05-system-analysis.md) | Existing draft and evidence boundary unchanged |
| D-06 — Use Case Specification | [analysis/06-use-case-specification.md](analysis/06-use-case-specification.md) | Existing draft and evidence boundary unchanged |
| D-07 — Data Flow Diagrams | [analysis/07-data-flow-diagrams.md](analysis/07-data-flow-diagrams.md) | Existing draft and evidence boundary unchanged |
| D-08 — Business Workflows | [analysis/08-business-workflows.md](analysis/08-business-workflows.md) | Existing draft and evidence boundary unchanged |
| D-09 — Gap Analysis | [analysis/09-gap-analysis.md](analysis/09-gap-analysis.md) | Existing draft and evidence boundary unchanged |
| D-10 — Architecture Evaluation | [architecture/10-architecture-evaluation.md](architecture/10-architecture-evaluation.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-11 — Target System Architecture | `architecture/11-target-system-architecture.md` | BLOCKED / NOT BEGUN: Phase 4: elective-lead constraints and agreed provisional architecture slice not recorded |
| D-12 — Component and Integration Design | `architecture/12-component-and-integration-design.md` | BLOCKED / NOT BEGUN: Phase 4: elective-lead constraints and agreed provisional architecture slice not recorded |
| D-13 — Technology Stack | [architecture/13-technology-stack.md](architecture/13-technology-stack.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-14 — Database Design | `database/14-database-design.md` | BLOCKED / NOT BEGUN: Phase 5: Data Engineering engagement and selected data-purpose slice not recorded |
| D-15 — Data Dictionary | `database/15-data-dictionary.md` | BLOCKED / NOT BEGUN: Phase 5: Data Engineering engagement and selected data-purpose slice not recorded |
| D-16 — Data Migration Strategy | `database/16-data-migration-strategy.md` | BLOCKED / NOT BEGUN: Phase 5: Data Engineering engagement and selected data-purpose slice not recorded |
| D-17 — Analytics and Event Design | `database/17-analytics-and-event-design.md` | BLOCKED / NOT BEGUN: Phase 5: Data Engineering engagement and selected data-purpose slice not recorded |
| D-18 — Booking Lifecycle Design | `workflows/18-booking-lifecycle-design.md` | BLOCKED / NOT BEGUN: Phase 6: Data/Integration lead availability and scoped design input not recorded |
| D-19 — Payment System Design | `workflows/19-payment-system-design.md` | BLOCKED / NOT BEGUN: Phase 6: Data/Integration lead availability and scoped design input not recorded |
| D-20 — Dispute and Refund Design | `workflows/20-dispute-and-refund-design.md` | BLOCKED / NOT BEGUN: Phase 6: Data/Integration lead availability and scoped design input not recorded |
| D-21 — API Specification | `api/21-api-specification.md` | BLOCKED / NOT BEGUN: Phase 7: agreed Iteration 1 scope and sufficient actor/workflow/data slice not recorded |
| D-22 — Integration Specification | `integrations/22-integration-specification.md` | BLOCKED / NOT BEGUN: Phase 7: agreed Iteration 1 scope and sufficient actor/workflow/data slice not recorded |
| D-23 — Error Catalogue | `api/23-error-catalogue.md` | BLOCKED / NOT BEGUN: Phase 7: agreed Iteration 1 scope and sufficient actor/workflow/data slice not recorded |
| D-24 — Security Architecture | [security/24-security-architecture.md](security/24-security-architecture.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-25 — Personal Data Inventory | [security/25-personal-data-inventory.md](security/25-personal-data-inventory.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-26 — Infrastructure and Deployment | `infrastructure/26-infrastructure-and-deployment.md` | BLOCKED / NOT BEGUN: Phase 8: privacy/operational contacts and scoped Cloud/Data ownership not recorded |
| D-27 — Backup and Recovery | `infrastructure/27-backup-and-recovery.md` | BLOCKED / NOT BEGUN: Phase 8: privacy/operational contacts and scoped Cloud/Data ownership not recorded |
| D-28 — Testing Strategy | [quality-assurance/28-testing-strategy.md](quality-assurance/28-testing-strategy.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-29 — Requirements Traceability Matrix | [quality-assurance/29-requirements-traceability-matrix.md](quality-assurance/29-requirements-traceability-matrix.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-30 — Implementation Roadmap | `planning/30-implementation-roadmap.md` | BLOCKED / NOT BEGUN: Phase 9: reviewed design slices and QA/Cloud constraints not recorded |
| D-31 — Risk Register | [planning/31-risk-register.md](planning/31-risk-register.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-32 — PWA and Offline Design | [architecture/32-pwa-and-offline-design.md](architecture/32-pwa-and-offline-design.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-33 — Development Environment | [engineering/33-development-environment.md](engineering/33-development-environment.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-34 — Engineering Standards | [engineering/34-engineering-standards.md](engineering/34-engineering-standards.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-35 — Release and Versioning Strategy | [engineering/35-release-and-versioning-strategy.md](engineering/35-release-and-versioning-strategy.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| D-36 — Media Management Design | [architecture/36-media-management-design.md](architecture/36-media-management-design.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-01 — ADR-001 — Application Architecture | [architecture/adr/ADR-001-application-architecture.md](architecture/adr/ADR-001-application-architecture.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-02 — ADR-002 — Backend Framework | [architecture/adr/ADR-002-backend-framework.md](architecture/adr/ADR-002-backend-framework.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-03 — ADR-003 — Database Engine | [architecture/adr/ADR-003-database-engine.md](architecture/adr/ADR-003-database-engine.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-04 — ADR-004 — File Storage | [architecture/adr/ADR-004-file-storage.md](architecture/adr/ADR-004-file-storage.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-05 — ADR-005 — Payment Integration | [architecture/adr/ADR-005-payment-integration.md](architecture/adr/ADR-005-payment-integration.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-06 — ADR-006 — Identity Verification | [architecture/adr/ADR-006-identity-verification.md](architecture/adr/ADR-006-identity-verification.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-07 — ADR-007 — Notification Delivery | [architecture/adr/ADR-007-notification-delivery.md](architecture/adr/ADR-007-notification-delivery.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-08 — ADR-008 — Background Processing | [architecture/adr/ADR-008-background-processing.md](architecture/adr/ADR-008-background-processing.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-09 — ADR-009 — Hosting and Environments | [architecture/adr/ADR-009-hosting-and-environments.md](architecture/adr/ADR-009-hosting-and-environments.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-10 — ADR-010 — Authentication Strategy | [architecture/adr/ADR-010-authentication-strategy.md](architecture/adr/ADR-010-authentication-strategy.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-11 — ADR-011 — Observability | [architecture/adr/ADR-011-observability.md](architecture/adr/ADR-011-observability.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-12 — ADR-012 — Backup and Recovery | [architecture/adr/ADR-012-backup-and-recovery.md](architecture/adr/ADR-012-backup-and-recovery.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-13 — OpenAPI contract source | `api/openapi.yaml` | BLOCKED / NOT BEGUN: Phase 7: agreed Iteration 1 scope and sufficient actor/workflow/data slice not recorded |
| S-14 — System Design documentation index | [README.md](README.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-15 — System Design presentation | `presentation/Rebook-System-Design-Presentation.pptx` | BLOCKED / NOT BEGUN: Phase 10: reviewed milestone artifacts and confirmed audience/approval process not recorded |
| S-16 — Speaker notes | `presentation/speaker-notes.md` | BLOCKED / NOT BEGUN: Phase 10: reviewed milestone artifacts and confirmed audience/approval process not recorded |
| S-17 — Anticipated questions | `presentation/anticipated-questions.md` | BLOCKED / NOT BEGUN: Phase 10: reviewed milestone artifacts and confirmed audience/approval process not recorded |
| S-18 — System Design Master Roadmap | [SYSTEM_DESIGN_ROADMAP.md](SYSTEM_DESIGN_ROADMAP.md) | Master planning/status authority; current synchronisation is not stakeholder acceptance |
| S-19 — ADR-013 — Progressive Web Application architecture | [architecture/adr/ADR-013-pwa-architecture.md](architecture/adr/ADR-013-pwa-architecture.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-20 — ADR-014 — Offline storage and synchronisation strategy | [architecture/adr/ADR-014-offline-storage-and-synchronisation.md](architecture/adr/ADR-014-offline-storage-and-synchronisation.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-21 — ADR-015 — Development environment and Docker strategy | [architecture/adr/ADR-015-development-environment-and-docker.md](architecture/adr/ADR-015-development-environment-and-docker.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-22 — ADR-016 — Testing methodology and TDD | [architecture/adr/ADR-016-testing-methodology-and-tdd.md](architecture/adr/ADR-016-testing-methodology-and-tdd.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-23 — ADR-017 — Build automation and verification tooling | [architecture/adr/ADR-017-build-automation-and-verification.md](architecture/adr/ADR-017-build-automation-and-verification.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |
| S-24 — ADR-018 — Media processing and delivery strategy | [architecture/adr/ADR-018-media-processing-and-delivery.md](architecture/adr/ADR-018-media-processing-and-delivery.md) | Independent draft/navigation authored; review and applicable selection/adoption remain pending |

## 3. Entry gates and work that remains open

The initial stakeholder shortlist is not every Gate 1 critical dependency. D-02 retains all 51 records: one engine-only approval, 37 pending stakeholder decisions and 13 pending technical evaluations. Additional technical work under DEC-044 is not a second decision. BR-09/10/13 elevations and jobs/Studio/standalone Vault/PWA/offline/direct-payment scope remain unconfirmed; BR-06 sandbox and BR-08/14 are not displaced.

| Gate | Needed evidence / route |
|---|---|
| Architecture target/components | Elective-lead constraints and agreed provisional slice; PM coordinates DEC-034/035. D-10 and ADR options are not selected D-11 architecture. |
| Data | Data Engineering engagement, data-purpose slice and transaction/privacy assumptions before D-14–D-17. |
| Detailed work/finance | Available Data/Integration leads and scoped design input before D-18–D-20; unresolved policies retained. |
| Contracts | Agreed Iteration 1 scope/consumer/actor/data basis before D-21–D-23/S-13; no placeholder OpenAPI created. |
| Operational topology/recovery | Privacy/operational contacts and Cloud/Data responsibility before D-26/D-27; inventory/options alone do not satisfy ownership. |
| Implementation sequencing | Reviewed design slice, QA/Cloud constraints and PM capacity before D-30; no engineering dates invented. |
| Presentation | Reviewed milestone inputs/audience/approval route before S-15–S-17; navigation is not a presentation package. |

Keep SD-03-003 formal UML, SD-03-021 confirmed administration minimum and SD-03-024 relevant-lead walkthrough open. Keep all 11 prior Phase 2 pending tasks open; no stakeholder or technical review is fabricated.

## 4. Authority, ownership and handover

System Design prepares consistency/options. Product/founders decide scope/business policies and founders spend; PM coordinates capacity, engagement, review authority and owners/backups. Data Engineering, Integration, Frontend, QA and Cloud evaluate/implement/verify their separately authorised responsibilities. No individual technical assignment, grant, support schedule or approval signature is invented.

Proposed developer onboarding uses D-33; engineering/command/contribution/Git standards use D-34; release/rollback/versioning uses D-35; media ownership/recovery/cost uses D-36; conditional browser/draft/update boundaries use D-32. Handover needs actual maintenance/review/backup owners and accepted scope. No root README, CONTRIBUTING, CHANGELOG, SECURITY, Makefile, Compose, script, workflow or dependency is created.

Gate 1 remains 24 January 2027, end-of-Iteration-1 financial detail remains a required checkpoint, and Gate 2 remains 21 March 2027. Assessment weeks and iteration/calendar allocations need PM confirmation; document authoring does not establish milestone acceptance or pilot readiness.

## 5. Validation and maintenance

Author validation checks existing paths/anchors, stable identifiers and acceptance/rule associations, source classifications, diagrams' text/labels, table/fence structure, preserved history/checkbox counts and filesystem/index integrity. No actual rendering, human walkthrough, test/build/service/provider/deployment/restore verification or price lookup is asserted.

Keep future gated paths inline until created under resolved entry conditions. Record actual DEC/ADR decisions, reviewer evidence and executed outcomes before updating approval or readiness status. The new drafts use roadmap v0.6 as authoring authority; the roadmap's subsequent revision records only demonstrated preparation progress and remaining gates.
