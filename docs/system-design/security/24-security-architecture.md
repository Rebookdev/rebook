# Rebook — Security Architecture — Baseline Controls and Alternatives

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-24 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 8 independent BR-14 preparation / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Control specification draft; selected-architecture trust model and approved owner/review remain gated; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Evidence and authority](#1-evidence-and-authority)
- [2. Authentication and account lifecycle](#2-authentication-and-account-lifecycle)
- [3. Relationship and permission controls](#3-relationship-and-permission-controls)
- [4. Information protection and assurance](#4-information-protection-and-assurance)
- [5. Secrets, configuration and auditability](#5-secrets-configuration-and-auditability)
- [6. Privacy and lifecycle controls](#6-privacy-and-lifecycle-controls)
- [7. Threat scenarios and verification](#7-threat-scenarios-and-verification)
- [8. Gated architecture and review](#8-gated-architecture-and-review)

## 1. Evidence and authority

Sources: D-01 Sections 14/19/20, D-03 NFR-SEC/PRIV and FR-AUTH/TRUST/DATA/ADMIN, D-04 RULE-ROLE/PRIV, and D-05–D-08 actors/flows. Existing code controls are not target security acceptance. The purpose is independent defensive/privacy preparation under BR-14 while the D-11 architecture, privacy contacts and operational allocation remain unconfirmed. It is not a final selected trust architecture.

Only PostgreSQL target engine is approved. Existing SQLite, Node sessions, manual identity review and file storage remain AS-IS. DEC-003/013/024/025/027/030/035/037 govern unresolved permissions and responsibilities. BR-08 exception handling and BR-14 protection cannot be postponed because dashboard/verification elevations remain pending.

## 2. Authentication and account lifecycle

| Control area | Proposed target control / inherited constraint | Verification expectation |
|---|---|---|
| Registration | Preserve phone-first BR-01, duplicate-account safety and no email-only substitution | Synthetic phone registration, invalid/duplicate/recovery flows; no real message send here |
| Contact proof | Bind proof to subject/contact/channel and adopted expiry/attempt policy; distinguish sent from verified | Invalid/expired/replayed/changed-contact fixtures do not verify a new contact |
| Login/session | Validate enabled credentials/provider proof before protected access; evaluate secure cookie/token transport, expiry and revocation | Wrong/expired/revoked sessions cannot read or act; exact lifetime/cookie policy pending DEC-037 |
| Recovery/contact change | Approved proof and actor/ownership before replacing access; preserve original state on failed/unknown delivery | Recovery cannot merge accounts based solely on a claimed matching phone/email |
| Password/secret handling | Use reviewed password protection and never expose reusable secrets in exports/logs | Defensive source review and authorised synthetic checks; no active testing here |
| Admin access | Evaluate stronger/two-factor authentication, minimal grants, removal and safe recovery | Unapproved admin/grant models remain proposals, not configured capabilities |
| Account closure | Confirm subject identity; apply data-category lifecycle, session/grant removal and retained-history policy | Closure/logout/deletion are distinct; evidence covers local, server and backup copies |

## 3. Relationship and permission controls

| Capability | Initiator / required relationship | Prohibited inference |
|---|---|---|
| Own account/original/profile | Proved owner of the requested resource | Global creator role does not access another creator's private files |
| Business request or work approval | Current permitted manager of that specific business, or own eligible individual request | Membership in business A grants no access for business B |
| Booking acceptance/decline/delivery | Booked creator, current eligible lifecycle/agreement | Being affected by the booking is not permission to perform every action |
| Delivery approval/revision/review | Authorised requester, current delivery and adopted eligibility | Completion is not confirmed payment; unrelated member cannot approve |
| Identity/business review | Explicit permitted case/purpose reviewer, no self-review where applicable | Identity reviewer does not gain quality, publication or refund powers |
| Publication/report moderation | Configured/adopted purpose grant for relevant content/case | A report does not authorise private original/evidence disclosure |
| Refund/dispute decision | Approved case reviewer, conflict/escalation policy and reason | Decision approval is not execution success or blanket financial privilege |
| Financial event processing | Authorised processing boundary and attributable sandbox evidence | User-entered paid flag, local cache or booking approval is not provider confirmation |
| Public read | Currently eligible public subset | Private original, identity data or suspended content must not leak through projections |

Check authority at the action boundary against current state, not only navigation or cached roles. Multi-role accounts retain distinct ownership/membership/grant relationships. Reviewer provisioning/revocation and administrative audit controls need DEC-013/025/035/037 confirmation; this table creates no grants.

## 4. Information protection and assurance

Separate public derivative, private original, booking delivery, identity evidence, session/contact secrets and operational case information. Proposed protection criteria require authenticated protected exchanges over approved encrypted transport; restricted stored evidence/backups need assessed at-rest protection and key access/recovery controls. Verify that private content cannot be retrieved across owner/case boundaries even when a URL/reference is known. Exact transport configuration, storage protection, key custodian and processor access require review for each selected host/store; no current encryption verification or provider certification is claimed.

Identity alternatives remain external minimal outcome/reference versus explicitly privacy-approved manual receipt. Abandoned/rejected/withdrawn evidence needs agreed disposal and proof. Masked/hash/derived ID details still require privacy review; fingerprinting does not automatically anonymise personal information. Identity verification must not be described as creative-quality vetting.

Uploads need authorised type/size/quota/purpose validation, safe private access and truthful incomplete result. Generated previews must not expose original metadata/content beyond consent. Review redirect/external URL handling, input boundaries and export encoding through defensive source/acceptance checks. No security probing is performed.

## 5. Secrets, configuration and auditability

- Keep actual credentials/provider tokens, session values, contact codes and private keys out of repository documents, browser bundles, generated logs and fixtures.
- Document environment names/purposes without values; separate local/test/staging/production identities and restrict operational access. Evaluate platform-managed environment/secret facilities against a separate secret store for access, rotation, revocation, audit and recovery burden; select neither here. Rotation/revocation owner and parameters remain pending, not implicitly System Design.
- Use structured attributable operation/correlation/outcome/mode/error-category information sufficient for recovery without logging identity documents, private media, financial credentials or excessive personal identifiers.
- Protect audit access/retention and preserve administrative decision reasons under approved policy. Audit logs do not replace authoritative agreement/financial records.
- Monitor failures for contact delivery, authorisation/recovery, private-file cleanup, sandbox reconciliation, jobs and adopted sync paths. Alert destinations/support hours/thresholds require DEC-025/031/032 agreement and budget.

## 6. Privacy and lifecycle controls

[D-25](25-personal-data-inventory.md) identifies observed/proposed categories, purposes, current storage, access and recipient uncertainties. Do not collect actual pilot personal data before appropriate privacy/operational review. No legal basis, statutory retention period or POPIA certification is established here.

Each category needs collection purpose, minimum fields, accountable contact, actor/processor access, public/private audience, correction/export, retention trigger/period, deletion exceptions and backup/cache propagation. Consent withdrawal, account closure, work history and financial evidence require separate outcomes; no blanket erasure policy is invented.

Offline/private data: no general caching of identity documents, authentication secrets, private media or sensitive financial records. Explicitly justified sensitive persistence requires privacy review. Owner isolation, logout/account switching, eviction, expiry and update recovery must agree with DEC-024/039/041/049; offline/local queues never gain binding booking or financial authority.

Third-party review must assess actual information exchange, purpose, processor/subprocessor/location, agreements, deletion/export/incident paths and spending. Configured Google/Gemini/hosting declarations do not prove approved target processors or cross-border arrangements.

## 7. Threat scenarios and verification

| Scenario | Expected defensive outcome | Evidence still needed |
|---|---|---|
| Cross-business/foreign-asset access | Refusal without private fields/bytes; current authorised state unchanged | QA fixtures and Integration/Frontend boundary review |
| Replayed code/session or weak recovery | No takeover/new contact proof; safe recovery route | Approved proof/limits and authorised checks |
| Concurrent/stale agreement action | One permitted result and honest conflict; historical terms unchanged | Phase 5–7 design after gates and concurrency evidence |
| Repeated/conflicting sandbox event | At most one effect; conflict enters reconciliation | Event trust/ordering/idempotency contract and tests |
| Unowned upload/publication | No unauthorised completed asset/public copy; permitted original retained | Media format/access/consent and cleanup tests |
| Abandoned identity case / shared-device draft | Agreed restricted lifecycle, cleanup or explicitly pending policy; no silent indefinite approval | Privacy owner/retention model and execution evidence |
| Secret/private information in logs | Redacted safe record and approved incident response | Logging policy, scan/review and actual monitoring |
| Restore revives withdrawn data/grants | Reapply approved deletion/revocation rules before public access | Coordinated recovery/privacy verification |

## 8. Gated architecture and review

DG-41 selected-architecture trust model and SD-08-008 require a selected slice and review; they remain uncompleted. D-26/D-27 operational topology/recovery documents are not begun while the explicit contacts/operational entry condition is unsupported. ADR-009/011/012 record independent options.

System Design prepares control questions; Integration/Frontend/Data/Cloud/QA must review actual boundaries and evidence, and product/privacy/operator authority must confirm policy/grants. SD-08-012 remains partial because approved privacy-review responsibility is missing. No formal review, runtime acceptance, security certification or existing AUD remediation is claimed.
