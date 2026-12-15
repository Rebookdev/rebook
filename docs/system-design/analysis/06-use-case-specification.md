# Rebook — Use Case Specification

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document / version | D-06 / 0.1 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Created / last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Product and Workstream Review |
| Source baseline | [Roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.5 was the planning baseline when these drafts were authored; v0.6 is the current roadmap, synchronised with their Phase 3 status (IN PROGRESS; stakeholder acceptance and Phase 3 completion remain pending); [D-01 audit](../audits/01-existing-system-audit.md) corrected v0.1; [D-02](../requirements/02-requirements-clarification.md) v0.1; [D-03](../requirements/03-software-requirements-specification.md) v0.2; [D-04](../requirements/04-business-rules.md) v0.2 |
| Repository / branch / referenced HEAD | rebook / docs/system-design / ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Review boundary | Author source/model consistency checks only; stakeholder/lead walkthrough, formal acceptance and runtime evidence pending |
| Database boundary | SQLite remains implemented; DEC-044 approves PostgreSQL target engine only; no migration or access/provider choice |

## Table of Contents

1. [Interpretation and scope](#1-interpretation-and-scope)
2. [Actor-to-use-case table](#2-actor-to-use-case-table)
3. [Use case catalogue](#3-use-case-catalogue)
4. [Cross-cutting exceptions and verification](#4-cross-cutting-exceptions-and-verification)
5. [Review status and handoffs](#5-review-status-and-handoffs)

## 1. Interpretation and scope

Use cases describe actor goals and observable work, not services, UI screen designs or a final state machine. Each conditional/proposed success flow is applicable only if its cited scope/policy is adopted. A confirmed capability does not approve its pending amounts, timeouts, grants or retention rules. No AS-IS simulation is promoted to a real/sandbox integration.

Primary actors initiate the specified action. Where a case spans a request and a decision, distinct actors are named; affected parties/providers gain no authority from participation. D-03 Section 12.1 and D-04 rules remain authoritative for permissions and requirements/criteria. “Current implementation” is static evidence, not an execution result.

A concise actor table is used because Mermaid does not provide a native UML use-case notation that clearly conveys all these scoped roles. No flowchart is labelled a UML use-case diagram. DG-11 / SD-03-003 remain an explicitly outstanding literal UML view, subject to review of whether it is still required; this permitted table covers the current analysis deliverable.

## 2. Actor-to-use-case table

| Actor / context | Initiating cases | Affected/secondary boundary |
|---|---|---|
| Guest/public visitor | UC-008/010 permitted public browsing | No private originals or binding actions |
| Account applicant/holder | UC-001–004 | Proof/ownership required; contact is not identity |
| Creator | UC-005, UC-007–009, UC-011/012 own application, UC-014/015/018–020, UC-023 receipt response, UC-027–029, UC-033–035 | Cannot approve work as requester or decide own identity; role-specific actions listed in each case |
| Business-specific manager | UC-006, UC-010–013, UC-016/018/020/021, UC-023/024/026–028 as eligible party | Other business membership is insufficient |
| Individual client | Own eligible requester cases UC-010/013/016/018/020/021/023/024/026–028 | Pilot participation DEC-022 pending |
| Identity/business reviewer | UC-005/006 decision portion; scoped UC-030 | Not publication/financial authority |
| Publication reviewer/moderator | Scoped UC-008/009/028/030 | No identity or financial access from this grant |
| Refund/dispute reviewer | UC-024/027 decision portion; scoped UC-030 | Approval is not refund execution or implicit access to every case |
| Operational support/analyst | Adopted UC-030/032 | Minimum/ownership and analytics scope pending |
| Authorised system process | UC-017, UC-021/022/025/031 and record/recovery portions | Executes adopted rules only; does not supply human consent |
| External providers | Evidence/delivery portions UC-002/003/005/010/011/021/022/025/031 | Interfaces do not establish current availability or provider selection |
| Cashier/learner/instructor/mentor | Existing contexts listed in D-05 Section 4 | No normal required pilot use case; Academy excluded, campaigns/mentored work not currently required |

## 3. Use case catalogue

| Case | Goal | Scope summary |
|---|---|---|
| [UC-001](#uc-001--register-a-phone-based-account) | Create an attributable pilot account without requiring an email address. | CONFIRMED BR-01 MUST; cohort/contact/authentication details pending. |
| [UC-002](#uc-002--verify-a-contact-and-recover-delivery-failure) | Establish proof of the intended contact without confusing delivery with verification. | CONFIRMED contact-integrity requirement; actual channel/provider and limits pending. |
| [UC-003](#uc-003--access-sign-out-or-recover-an-account) | Use permitted account access and recover it without cross-account authority. | Existing email/Google methods are optional retention choices; proposed/conditional recovery and session policies remain DEC-037. |
| [UC-004](#uc-004--exercise-personal-information-rights) | Obtain access, correction/export or a closure/deletion outcome without erasing necessary historical meaning by assumption. | CONFIRMED BR-14 constraint; response periods, retained obligations and copy policy conditional. |
| [UC-005](#uc-005--obtain-creatorperson-identity-assurance) | Obtain a necessary attributable identity outcome distinct from contact proof or creative quality. | BR-09 SHOULD; proposed MUST/no-document route unconfirmed. BR-14 protection remains mandatory. |
| [UC-006](#uc-006--verify-business-representation-and-trading-status) | Record the assurance actually established for the business and its representative. | CONDITIONAL business/manager/informal-route policies; BR-09 SHOULD unchanged. |
| [UC-007](#uc-007--manage-owned-private-originals-and-portable-records) | Retain controlled access to owned originals and export them independently of standalone Vault scope. | Shared ownership/privacy requirements CONFIRMED; standalone UI DEC-007, fingerprint exposure PROPOSED/COULD, limits/lifecycle conditional. |
| [UC-008](#uc-008--maintain-a-creator-profile-and-consented-portfolio) | Publish professional information and permitted copies while keeping originals private. | BR-02 MUST; moderation/review gates pending DEC-027; not identity-as-quality certification. |
| [UC-009](#uc-009--offer-and-maintain-a-priced-service) | Make an eligible human-priced offer discoverable without rewriting accepted work. | BR-02 MUST for services/prices/areas; availability/expanded rights detail proposed and gates conditional. |
| [UC-010](#uc-010--discover-creatives-and-understand-recommendations) | Find relevant available creatives by service/area and understand why they are suggested. | BR-03/04 MUST; geographic parameters pending, Studio inclusion independent. |
| [UC-011](#uc-011--prepare-and-approve-a-studio-draft) | Prepare editable content with explicit human approval before approved use. | CONDITIONAL Studio inclusion DEC-008; human approval/no financial AI authority CONFIRMED whenever used. |
| [UC-012](#uc-012--post-a-job-select-an-applicant-and-recover-a-failed-hire) | If jobs are included, select work through attributable job/application decisions. | CONDITIONAL DEC-009; existing code is not scope approval. PRODUCT excludes jobs while README/code include them. |
| [UC-013](#uc-013--request-a-direct-booking-and-establish-its-agreement) | Record one request with clear human-agreed terms and preserved acceptance evidence. | BR-05 MUST; individual inclusion DEC-022 and expanded snapshot content DEC-028 remain conditional parameters. |
| [UC-014](#uc-014--accept-and-confirm-a-booking) | Accept the identified current agreement and expose one authoritative work outcome. | CONFIRMED BR-05 MUST; acceptance windows/confirmation details pending. |
| [UC-015](#uc-015--decline-an-eligible-request) | Record an attributable unsuccessful outcome without pretending work completed. | CONFIRMED BR-05/08 MUST; eligible stages/reasons and any refund consequence pending. |
| [UC-016](#uc-016--request-cancellation-at-an-eligible-stage) | Resolve a cancellation with reasons, stage-specific authority and preserved evidence. | CONFIRMED BR-08 capability; exact eligibility/started-work/financial policy conditional. |
| [UC-017](#uc-017--expire-a-request-and-identify-recovery) | Handle stale unanswered requests under the approved response policy. | CONFIRMED BR-08 expiry; deadline/cutoff/reissue mechanism conditional DEC-014/016. |
| [UC-018](#uc-018--report-and-review-a-no-show) | Present an allegation/evidence for a reasoned approved outcome. | CONFIRMED BR-08 handling; reporting windows/evidence/fault/consequences conditional. |
| [UC-019](#uc-019--submit-private-work-and-retain-delivery-versions) | Provide identifiable completed files for private review without exposing originals publicly. | CONFIRMED delivery/privacy requirements; media types/limits/recovery detail conditional. |
| [UC-020](#uc-020--review-delivery-request-revision-and-approve-work) | Record explicit version-specific review and distinguish work completion from paid earnings. | CONFIRMED review/non-approval handling; revision limits/windows/escalation remain conditional. |
| [UC-021](#uc-021--demonstrate-sandbox-initiation-hold-and-failure) | Demonstrate BR-06 with attributable non-live outcomes instead of the prototype's local secured flag. | CONFIRMED BR-06 MUST; provider/fee/event contracts pending, live platform processing excluded. |
| [UC-022](#uc-022--demonstrate-an-eligible-sandbox-release) | Release only after current approved work/hold/authority conditions, with actual non-live evidence. | CONFIRMED BR-06 MUST; exact policy/provider conditions pending. |
| [UC-023](#uc-023--report-a-direct-payment-and-acknowledge-receipt) | If adopted, retain accurately labelled party evidence of real work paid outside Rebook. | CONDITIONAL DEC-001/019, proposed SHOULD; does not replace mandatory BR-06 or implement live platform payments. |
| [UC-024](#uc-024--request-and-decide-refund-eligibility) | Resolve a request under approved stage/evidence/amount policy without confusing approval with returned money. | Mandatory refund/unsuccessful capability BR-06/08; exact full/partial/started-work policy conditional. |
| [UC-025](#uc-025--executereconcile-a-sandbox-refund) | Demonstrate a known full refund or adopted partial refund without repeated financial effect. | BR-06 full sandbox refund/failure required; partial behaviour conditional DEC-018. |
| [UC-026](#uc-026--record-a-refund-made-outside-rebook) | If adopted, retain honest evidence of an outside refund without pretending Rebook reversed it. | CONDITIONAL DEC-001/018, proposed SHOULD; BR-06 mandates sandbox refunds, not external-refund recording. |
| [UC-027](#uc-027--submit-review-and-resolve-a-dispute) | Resolve an unsuccessful work/payment concern through accountable permitted review. | BR-08 resolution MUST; actor/window/evidence/allocation/appeal policy conditional. Dashboard priority does not remove the duty. |
| [UC-028](#uc-028--review-eligible-completed-work) | Establish genuine work-based credibility without unrelated/duplicate ratings. | BR-07 MUST; exact representation, reply/moderation and post-dispute/refund policy conditional. |
| [UC-029](#uc-029--inspect-export-or-share-eligible-earnings) | Retain a portable accurate completed-paid-work history, distinguishing simulation and evidence provenance. | BR-11 SHOULD; truth/ownership/privacy safeguards mandatory within records; sharing/eligibility policy pending. |
| [UC-030](#uc-030--perform-purpose-scoped-administration-and-escalation) | See the permitted case/work state and record accountable intervention without blanket staff access. | BR-10 SHOULD; basic MUST elevation/minimum dashboard unconfirmed DEC-005/013. Mandatory BR-08/14 duties independent. |
| [UC-031](#uc-031--communicate-essential-events-and-delivery-failures) | Deliver the permitted message or expose a truthful actionable failure. | Essential BR-01/05 communication required; channel budget/provider/limits pending. WhatsApp BR-12 COULD; browser push separately conditional. |
| [UC-032](#uc-032--measure-the-adopted-pilot-outcomes) | Learn from real pilot work without invented metrics or unnecessary personal data. | BR-13 COULD, proposed SHOULD unconfirmed; metric definitions/cadence conditional. |
| [UC-033](#uc-033--preserve-and-reconnect-an-offline-draft) | Recover permitted text preparation without creating offline business authority. | CONDITIONAL PWA/offline inclusion; account isolation and sensitive-cache protection mandatory whenever local storage is used. |
| [UC-034](#uc-034--recover-an-interrupted-media-transfer) | Know whether a transfer completed and recover without corrupted/duplicate delivered assets. | Recovery/progress proposals and resumption/video/audio conditional; original integrity/privacy remain mandatory. |
| [UC-035](#uc-035--install-or-update-the-proposed-web-application) | If included, obtain supported installed/update behaviour without losing unsent work or breaking normal-browser access. | PROPOSED PWA under DEC-038; no native app scope. Worker/cache implementation remains later design. |

### UC-001 — Register a phone-based account

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible account applicant |
| Affected / secondary participants | Account/contact process; messaging service only for challenge delivery |
| Goal | Create an attributable pilot account without requiring an email address. |
| Scope / approval | CONFIRMED BR-01 MUST; cohort/contact/authentication details pending. |
| Preconditions | Applicant meets the cohort rules once agreed; accepted phone syntax and proof policy available. |
| Trigger | Applicant submits registration details using a phone number. |
| Current implementation | NOT IMPLEMENTED for phone-only signup. Existing email/password and configured Google paths are separate. |
| AS-IS evidence | `api/domains/accounts/accounts.ts:5-19,33-50,107-113,139-196,225-239`; `api/routes/auth.mjs:32-83` |

**Main success flow**

1. Validate the supplied phone and required non-email details against the adopted policy.
2. Identify an existing-account conflict without exposing another person's private record.
3. Record an account or pending-registration reference and show the next verification step.
4. Keep contact/identity/business assurance states distinct; no verification is inferred from submitting the form.

**Alternatives and failures**

- A1 — Invalid required information: identify the field; create no unintended account.
- A2 — Conflicting identity: use the approved recovery/linking route; never merge based solely on unproved contact.
- A3 — No messaging budget/provider: account proof remains pending; email-only registration cannot substitute for BR-01.

**Postconditions:** A unique attributable registration/pending result exists, or the refusal/incomplete result leaves account identity unchanged.

**Traceability:** BR-01, BR-14; [FR-AUTH-001](../requirements/03-software-requirements-specification.md#fr-auth-001--phone-registration), [FR-AUTH-002](../requirements/03-software-requirements-specification.md#fr-auth-002--contact-challenge-issue), [FR-AUTH-009](../requirements/03-software-requirements-specification.md#fr-auth-009--duplicate-account-conflicts), [FR-AUTH-012](../requirements/03-software-requirements-specification.md#fr-auth-012--registration-restrictions).  
**Rules:** [RULE-AUTH-001](../requirements/04-business-rules.md#rule-auth-001--registration-eligibility), [RULE-AUTH-005](../requirements/04-business-rules.md#rule-auth-005--duplicate-registration), [RULE-PRIV-001](../requirements/04-business-rules.md#rule-priv-001--purpose-and-minimisation).  
**Decisions:** [DEC-010](../requirements/02-requirements-clarification.md#dec-010--messaging-budget), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-002 — Verify a contact and recover delivery failure

| Field | Specification |
|---|---|
| Primary / initiating actor | Applicant or account holder proving their own contact |
| Affected / secondary participants | Message delivery process/provider; authorised support for its agreed purpose |
| Goal | Establish proof of the intended contact without confusing delivery with verification. |
| Scope / approval | CONFIRMED contact-integrity requirement; actual channel/provider and limits pending. |
| Preconditions | Account or attributable pending subject and requested contact are identified; code policy is adopted. |
| Trigger | Subject requests or submits a verification challenge. |
| Current implementation | PARTIALLY IMPLEMENTED: hash/expiry/attempt checks exist; delivery is a logging implementation and demo-mode screen code. |
| AS-IS evidence | `api/adapters/messaging.ts:6-24`; `api/domains/trust/verification.ts:165-204`; `api/routes/trust.mjs:9-18` |

**Main success flow**

1. Associate the challenge with the intended subject/contact and communicate its attempt status.
2. Subject retrieves the delivered challenge through the enabled approved channel.
3. Validate subject, matching code, unused/expiry/attempt conditions.
4. Record only the corresponding contact as verified and expose the result to the subject.

**Alternatives and failures**

- A1 — Undelivered/unknown message: show pending/failure and permitted retry/support; logging is not delivery.
- A2 — Wrong, expired or reused code: retain unverified state and identify permitted recovery.
- A3 — New contact: do not verify it using a challenge associated with the old contact.

**Postconditions:** Contact proof is attributable, or the contact remains unverified; identity and business decisions are unchanged.

**Traceability:** BR-01, BR-05, BR-14; [FR-AUTH-002](../requirements/03-software-requirements-specification.md#fr-auth-002--contact-challenge-issue), [FR-AUTH-003](../requirements/03-software-requirements-specification.md#fr-auth-003--contact-verification), [FR-AUTH-013](../requirements/03-software-requirements-specification.md#fr-auth-013--verification-delivery-failure), [FR-NOTIFY-002](../requirements/03-software-requirements-specification.md#fr-notify-002--contact-verification-notification).  
**Rules:** [RULE-AUTH-002](../requirements/04-business-rules.md#rule-auth-002--verification-challenge-validity), [RULE-NOTIFY-003](../requirements/04-business-rules.md#rule-notify-003--delivery-truth).  
**Decisions:** [DEC-010](../requirements/02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-003 — Access, sign out or recover an account

| Field | Specification |
|---|---|
| Primary / initiating actor | Account holder or claimant proving the intended account |
| Affected / secondary participants | Enabled authentication service; specifically authorised recovery operator |
| Goal | Use permitted account access and recover it without cross-account authority. |
| Scope / approval | Existing email/Google methods are optional retention choices; proposed/conditional recovery and session policies remain DEC-037. |
| Preconditions | An enabled method and current account restrictions apply; recovery proof and operator scope must be approved before use. |
| Trigger | Holder signs in/out, opens own account details, changes contact, or submits a recovery request. |
| Current implementation | PARTIALLY IMPLEMENTED: session/email/Google access and logout exist; recovery/contact-change target workflow is not established. |
| AS-IS evidence | `api/domains/accounts/accounts.ts:5-19,33-50,107-113,139-196,225-239`; `api/routes/auth.mjs:32-83` |

**Main success flow**

1. Validate the selected enabled authentication proof before establishing protected access.
2. Apply current role, membership and session conditions to subsequent actions.
3. On sign-out/revocation, invalidate the affected session scope.
4. If recovery/contact replacement is adopted, require its proof and record the attributable outcome before restoring/changing access.

5. On an authorised own-account inquiry, display contact/verification/access state without authentication secrets.

**Alternatives and failures**

- A1 — Invalid/expired proof or restricted account: return the permitted failure/recovery guidance with no protected action.
- A2 — Claimed matching email/phone alone: do not merge identities.
- A3 — Recovery delivery unavailable: preserve existing credentials/contact and keep recovery incomplete.

**Postconditions:** Only the proved account/session changes; unrelated grants, memberships and other accounts remain unchanged.

**Traceability:** BR-01, BR-14; [FR-AUTH-004](../requirements/03-software-requirements-specification.md#fr-auth-004--email-registration-option), [FR-AUTH-005](../requirements/03-software-requirements-specification.md#fr-auth-005--google-authentication-option), [FR-AUTH-006](../requirements/03-software-requirements-specification.md#fr-auth-006--login), [FR-AUTH-007](../requirements/03-software-requirements-specification.md#fr-auth-007--logout), [FR-AUTH-008](../requirements/03-software-requirements-specification.md#fr-auth-008--session-expiry), [FR-AUTH-010](../requirements/03-software-requirements-specification.md#fr-auth-010--recovery-request), [FR-AUTH-011](../requirements/03-software-requirements-specification.md#fr-auth-011--recovery-completion), [FR-ACCOUNT-001](../requirements/03-software-requirements-specification.md#fr-account-001--account-details), [FR-ACCOUNT-002](../requirements/03-software-requirements-specification.md#fr-account-002--contact-replacement), [FR-ACCOUNT-003](../requirements/03-software-requirements-specification.md#fr-account-003--session-revocation), [FR-ACCOUNT-004](../requirements/03-software-requirements-specification.md#fr-account-004--access-restriction-notice).  
**Rules:** [RULE-AUTH-003](../requirements/04-business-rules.md#rule-auth-003--session-validity), [RULE-AUTH-004](../requirements/04-business-rules.md#rule-auth-004--recovery-assurance), [RULE-ROLE-001](../requirements/04-business-rules.md#rule-role-001--resource-ownership), [RULE-ROLE-004](../requirements/04-business-rules.md#rule-role-004--multiple-roles-preserve-scope).  
**Decisions:** [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-004 — Exercise personal-information rights

| Field | Specification |
|---|---|
| Primary / initiating actor | Data subject or proved authorised representative |
| Affected / secondary participants | Purpose-authorised privacy operator; responsible record/copy stewards |
| Goal | Obtain access, correction/export or a closure/deletion outcome without erasing necessary historical meaning by assumption. |
| Scope / approval | CONFIRMED BR-14 constraint; response periods, retained obligations and copy policy conditional. |
| Preconditions | Subject/representation and requested information category are established; permitted disclosure and lifecycle policy are agreed for final execution. |
| Trigger | Subject requests access, correction, export or account closure/deletion. |
| Current implementation | PARTIALLY IMPLEMENTED: domain exports exist; complete subject-access/correction/closure/retention process is not demonstrated. |
| AS-IS evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-51`; `db/migrations/004_trust.sql:20-46` |

**Main success flow**

1. Record the subject, request type and attributable review reference.
2. Establish the permitted data scope and identify any other subject's private information to exclude.
3. Provide the authorised disclosure/export or record the accepted/refused correction/closure outcome.
4. Distinguish completed deletion, justified retained records and unfinished copy cleanup; preserve agreed work/financial history where required.

**Alternatives and failures**

- A1 — Unproved representative: disclose no subject data.
- A2 — Unapproved retention/exception rule: expose the pending policy rather than inventing a legal period.
- A3 — Cleanup/export failure: show partial/incomplete outcome and responsible review route, not complete erasure.

**Postconditions:** Subject can distinguish the actual request outcome; sign-out alone is not account deletion.

**Traceability:** BR-14; [FR-DATA-001](../requirements/03-software-requirements-specification.md#fr-data-001--personal-data-access-request), [FR-DATA-002](../requirements/03-software-requirements-specification.md#fr-data-002--personal-data-correction-request), [FR-DATA-003](../requirements/03-software-requirements-specification.md#fr-data-003--personal-data-export), [FR-DATA-004](../requirements/03-software-requirements-specification.md#fr-data-004--account-closure-request), [FR-DATA-005](../requirements/03-software-requirements-specification.md#fr-data-005--retention-execution), [NFR-PRIV-003](../requirements/03-software-requirements-specification.md#nfr-priv-003--retentiondeletion).  
**Rules:** [RULE-PRIV-002](../requirements/04-business-rules.md#rule-priv-002--user-accesscorrectionexport), [RULE-PRIV-003](../requirements/04-business-rules.md#rule-priv-003--retention-policy), [RULE-PRIV-007](../requirements/04-business-rules.md#rule-priv-007--account-closure).  
**Decisions:** [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](../requirements/02-requirements-clarification.md#dec-031--backup-and-recovery-objectives), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-005 — Obtain creator/person identity assurance

| Field | Specification |
|---|---|
| Primary / initiating actor | Identity applicant |
| Affected / secondary participants | Correctly granted identity reviewer or adopted external verification process; privacy steward |
| Goal | Obtain a necessary attributable identity outcome distinct from contact proof or creative quality. |
| Scope / approval | BR-09 SHOULD; proposed MUST/no-document route unconfirmed. BR-14 protection remains mandatory. |
| Preconditions | Adopted eligibility/assurance route and any required contact proof; privacy arrangements for any received evidence. |
| Trigger | Applicant starts/submits identity verification. |
| Current implementation | PARTIALLY IMPLEMENTED: manual SA-ID/selfie review, retained details/fingerprints and decision-time document deletion exist; external/outcome-only and abandoned-case lifecycle do not. |
| AS-IS evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-51`; `db/migrations/004_trust.sql:20-46` |

**Main success flow**

1. Explain the selected evidence/outcome-only route and required purpose/consent information.
2. Record a case and accept only the data permitted for that route.
3. Authorised reviewer/provider process supplies an attributable approval/rejection/pending outcome.
4. Show the subject the status and permitted resubmission action.
5. Apply the approved pending/withdrawn/decided evidence lifecycle, retaining only permitted outcome/reference information.

**Alternatives and failures**

- A1 — Incomplete proof: remain incomplete/unverified, identify missing requirements.
- A2 — Rejected proof: retain attributable reason and approved resubmission conditions.
- A3 — Abandoned/withdrawn case: apply agreed cleanup; absent policy is an unresolved privacy gate, not indefinite approval.
- A4 — External outage or manual alternative not approved: keep outcome pending; do not invent a provider result.

**Postconditions:** Identity outcome reflects actual assurance; it confers no quality badge or unrelated publication/reviewer grant.

**Traceability:** BR-09, BR-14; [FR-TRUST-001](../requirements/03-software-requirements-specification.md#fr-trust-001--verification-initiation), [FR-TRUST-004](../requirements/03-software-requirements-specification.md#fr-trust-004--verification-submission), [FR-TRUST-005](../requirements/03-software-requirements-specification.md#fr-trust-005--verification-status), [FR-TRUST-006](../requirements/03-software-requirements-specification.md#fr-trust-006--verification-approval), [FR-TRUST-007](../requirements/03-software-requirements-specification.md#fr-trust-007--verification-rejection), [FR-TRUST-008](../requirements/03-software-requirements-specification.md#fr-trust-008--resubmission), [FR-TRUST-009](../requirements/03-software-requirements-specification.md#fr-trust-009--pending-evidence-handling), [FR-TRUST-010](../requirements/03-software-requirements-specification.md#fr-trust-010--outcome-only-identity-option).  
**Rules:** [RULE-TRUST-001](../requirements/04-business-rules.md#rule-trust-001--verification-capability), [RULE-TRUST-002](../requirements/04-business-rules.md#rule-trust-002--identity-is-not-quality), [RULE-TRUST-003](../requirements/04-business-rules.md#rule-trust-003--no-document-storage-objective), [RULE-TRUST-004](../requirements/04-business-rules.md#rule-trust-004--pending-evidence-lifecycle), [RULE-TRUST-006](../requirements/04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).  
**Decisions:** [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](../requirements/02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-006 — Verify business representation and trading status

| Field | Specification |
|---|---|
| Primary / initiating actor | Manager representing the particular business |
| Affected / secondary participants | Business-verification reviewer; identity-assurance process; business members |
| Goal | Record the assurance actually established for the business and its representative. |
| Scope / approval | CONDITIONAL business/manager/informal-route policies; BR-09 SHOULD unchanged. |
| Preconditions | Specific management membership and any adopted manager assurance gate; permitted evidence and route agreed. |
| Trigger | Manager submits a business-assurance case. |
| Current implementation | PARTIALLY IMPLEMENTED: first managed-business membership/CIPC route and prior manager ID gate exist; informal alternative not implemented. |
| AS-IS evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-51`; `db/migrations/004_trust.sql:20-46` |

**Main success flow**

1. Check the applicant's relationship to the identified business.
2. Use the approved registration or alternative trading-activity route.
3. Granted business reviewer records the attributable case outcome.
4. Show status/rejection/resubmission action and apply the approved evidence lifecycle.

**Alternatives and failures**

- A1 — Global manager label without the target membership: refuse.
- A2 — No CIPC record: use an informal route only if DEC-021 approves it; never label trading evidence as company registration.
- A3 — Manager assurance incomplete: identify that gate rather than silently validating the business.

**Postconditions:** Recorded business assurance and representation remain distinct from person verification, service quality and client eligibility.

**Traceability:** BR-09, BR-14; [FR-TRUST-002](../requirements/03-software-requirements-specification.md#fr-trust-002--business-manager-assurance), [FR-TRUST-003](../requirements/03-software-requirements-specification.md#fr-trust-003--business-verification), [FR-TRUST-011](../requirements/03-software-requirements-specification.md#fr-trust-011--informal-business-route).  
**Rules:** [RULE-ROLE-002](../requirements/04-business-rules.md#rule-role-002--business-membership), [RULE-TRUST-005](../requirements/04-business-rules.md#rule-trust-005--informal-business-evidence), [RULE-TRUST-006](../requirements/04-business-rules.md#rule-trust-006--verification-decisions-and-resubmission).  
**Decisions:** [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-007 — Manage owned private originals and portable records

| Field | Specification |
|---|---|
| Primary / initiating actor | Original owner/creator |
| Affected / secondary participants | Storage/export process; explicitly permitted delivery recipient on its separate route |
| Goal | Retain controlled access to owned originals and export them independently of standalone Vault scope. |
| Scope / approval | Shared ownership/privacy requirements CONFIRMED; standalone UI DEC-007, fingerprint exposure PROPOSED/COULD, limits/lifecycle conditional. |
| Preconditions | Authenticated owner, permitted content and current approved limits/retention conditions. |
| Trigger | Owner uploads, retrieves, exports, compares or requests deletion of an asset. |
| Current implementation | PARTIALLY IMPLEMENTED target lifecycle: upload/private retrieval/fingerprint/export exist; complete deletion/recovery and realistic media policy are not demonstrated. |
| AS-IS evidence | `api/domains/vault/vault.ts:6-9,94-179`; `api/domains/creators/hub.ts:158-194,356-391`; `api/routes/bookings.mjs:174-210` |

**Main success flow**

1. Record an accepted upload as an owned private original with necessary metadata.
2. Return original bytes only to the owner or separately permitted recipient.
3. Produce the adopted portable owned export and identify missing/incomplete content.
4. If fingerprint checking is included, compare available bytes and label match/mismatch without an authorship claim.
5. For deletion, apply the approved retained-reference/public-copy policy and show any incomplete cleanup.

**Alternatives and failures**

- A1 — Foreign reference/unpermitted access: refuse without private bytes.
- A2 — Interrupted upload or missing source: do not claim complete storage/export.
- A3 — Quota/format limit exceeded: explain the applicable approved limit; current 5 MiB/50 MiB/100-file values are AS-IS, not pilot policy.

**Postconditions:** Original ownership/integrity remains intact; a public copy or matching hash transfers no ownership.

**Traceability:** BR-02, BR-11, BR-14; [FR-VAULT-001](../requirements/03-software-requirements-specification.md#fr-vault-001--private-upload), [FR-VAULT-002](../requirements/03-software-requirements-specification.md#fr-vault-002--original-preservation), [FR-VAULT-003](../requirements/03-software-requirements-specification.md#fr-vault-003--owned-download), [FR-VAULT-004](../requirements/03-software-requirements-specification.md#fr-vault-004--asset-export), [FR-VAULT-005](../requirements/03-software-requirements-specification.md#fr-vault-005--fingerprint-check), [FR-VAULT-006](../requirements/03-software-requirements-specification.md#fr-vault-006--asset-deletion), [FR-VAULT-007](../requirements/03-software-requirements-specification.md#fr-vault-007--quota-feedback).  
**Rules:** [RULE-VAULT-001](../requirements/04-business-rules.md#rule-vault-001--original-ownership), [RULE-VAULT-002](../requirements/04-business-rules.md#rule-vault-002--original-integrity), [RULE-VAULT-003](../requirements/04-business-rules.md#rule-vault-003--portable-owned-records), [RULE-VAULT-004](../requirements/04-business-rules.md#rule-vault-004--deletion-and-retained-records), [RULE-VAULT-005](../requirements/04-business-rules.md#rule-vault-005--fingerprint-meaning).  
**Decisions:** [DEC-007](../requirements/02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle).

### UC-008 — Maintain a creator profile and consented portfolio

| Field | Specification |
|---|---|
| Primary / initiating actor | Creator owning the profile/sample |
| Affected / secondary participants | Public visitor; publication reviewer/moderator only if granted; derivative processor |
| Goal | Publish professional information and permitted copies while keeping originals private. |
| Scope / approval | BR-02 MUST; moderation/review gates pending DEC-027; not identity-as-quality certification. |
| Preconditions | Owned profile/sample, explicit publication permission and whichever gates are actually adopted. |
| Trigger | Creator edits/publishes/unpublishes profile or portfolio content. |
| Current implementation | PARTIALLY IMPLEMENTED overall BR-02: profile/portfolio/permission/re-encoded copy/unpublish exist; target area/moderation/mobile details remain open. |
| AS-IS evidence | `api/domains/creators/hub.ts:158-194,283-391,398-480,489-555`; `api/routes/creator-review.mjs:39-45,83-145` |

**Main success flow**

1. Save owned profile/sample descriptions and validate the permitted public subset.
2. Before public sample use, record explicit permission for the identified item/purpose.
3. Create/expose only the permitted public representation, preserving original bytes and private metadata boundaries.
4. On withdrawal, remove public eligibility/copy under policy; preserve the private original unless separately eligible for deletion.

**Alternatives and failures**

- A1 — Unowned/unconsented source: no public copy.
- A2 — Transformation fails: show failure, retain private original.
- A3 — Moderation report: route to a granted reviewer; a report or identity approval alone does not decide quality/publication.

**Postconditions:** Public viewers receive only currently permitted content; consent withdrawal is not an automatic original deletion.

**Traceability:** BR-02, BR-07, BR-14; [FR-HUB-001](../requirements/03-software-requirements-specification.md#fr-hub-001--profile-creation), [FR-HUB-002](../requirements/03-software-requirements-specification.md#fr-hub-002--profile-editing), [FR-HUB-003](../requirements/03-software-requirements-specification.md#fr-hub-003--portfolio-management), [FR-HUB-004](../requirements/03-software-requirements-specification.md#fr-hub-004--publication-permission), [FR-HUB-005](../requirements/03-software-requirements-specification.md#fr-hub-005--public-derivative), [FR-HUB-006](../requirements/03-software-requirements-specification.md#fr-hub-006--unpublishing), [FR-HUB-007](../requirements/03-software-requirements-specification.md#fr-hub-007--public-profile-view), [FR-HUB-008](../requirements/03-software-requirements-specification.md#fr-hub-008--reputation-display), [FR-HUB-009](../requirements/03-software-requirements-specification.md#fr-hub-009--visibility-control).  
**Rules:** [RULE-HUB-001](../requirements/04-business-rules.md#rule-hub-001--publication-consent), [RULE-HUB-002](../requirements/04-business-rules.md#rule-hub-002--public-copy-boundary), [RULE-HUB-003](../requirements/04-business-rules.md#rule-hub-003--visibility-and-moderation), [RULE-VAULT-002](../requirements/04-business-rules.md#rule-vault-002--original-integrity).  
**Decisions:** [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](../requirements/02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review).

### UC-009 — Offer and maintain a priced service

| Field | Specification |
|---|---|
| Primary / initiating actor | Creator owning the service |
| Affected / secondary participants | Browsing requester; trust/publication process |
| Goal | Make an eligible human-priced offer discoverable without rewriting accepted work. |
| Scope / approval | BR-02 MUST for services/prices/areas; availability/expanded rights detail proposed and gates conditional. |
| Preconditions | Creator owns service; current required descriptive/price/area data and adopted publication gates. |
| Trigger | Creator saves, edits, publishes or changes availability of an offer. |
| Current implementation | PARTIALLY IMPLEMENTED: priced services/publication gates exist; pilot area semantics and expanded preserved agreement content remain gaps. |
| AS-IS evidence | `api/domains/creators/hub.ts:158-194,283-391,398-480,489-555`; `api/routes/creator-review.mjs:39-45,83-145` |

**Main success flow**

1. Save the authorised human-set description, category, price/currency and areas served.
2. Show the offered rights and required work information under the adopted terms.
3. Check current publication/verification/review gates before making the service bookable.
4. Treat subsequent edits as current-offer changes while accepted historical agreements remain unchanged.

**Alternatives and failures**

- A1 — Another creator changes the offer: refuse.
- A2 — Invalid price or unsupported area/category: require correction.
- A3 — Unavailable/hidden/unverified according to adopted gate: no new booking eligibility; no AI price-setting.

**Postconditions:** Current offer is accurate and its prior accepted agreements remain identifiable.

**Traceability:** BR-02, BR-03, BR-05, BR-14; [FR-SERVICE-001](../requirements/03-software-requirements-specification.md#fr-service-001--service-creation), [FR-SERVICE-002](../requirements/03-software-requirements-specification.md#fr-service-002--service-editing), [FR-SERVICE-003](../requirements/03-software-requirements-specification.md#fr-service-003--service-publication), [FR-SERVICE-004](../requirements/03-software-requirements-specification.md#fr-service-004--service-availability), [FR-SERVICE-005](../requirements/03-software-requirements-specification.md#fr-service-005--human-set-price), [FR-SERVICE-006](../requirements/03-software-requirements-specification.md#fr-service-006--service-category), [FR-SERVICE-007](../requirements/03-software-requirements-specification.md#fr-service-007--service-areas), [FR-SERVICE-008](../requirements/03-software-requirements-specification.md#fr-service-008--usage-rights).  
**Rules:** [RULE-SERVICE-001](../requirements/04-business-rules.md#rule-service-001--human-price-authority), [RULE-SERVICE-002](../requirements/04-business-rules.md#rule-service-002--service-edits-do-not-rewrite-agreements), [RULE-SERVICE-003](../requirements/04-business-rules.md#rule-service-003--service-publication-eligibility), [RULE-SERVICE-004](../requirements/04-business-rules.md#rule-service-004--geographical-eligibility).  
**Decisions:** [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](../requirements/02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-051](../requirements/02-requirements-clarification.md#dec-051--localisation).

### UC-010 — Discover creatives and understand recommendations

| Field | Specification |
|---|---|
| Primary / initiating actor | Prospective requester; visitor for permitted public browsing |
| Affected / secondary participants | Eligible public creators; optional advisory AI process |
| Goal | Find relevant available creatives by service/area and understand why they are suggested. |
| Scope / approval | BR-03/04 MUST; geographic parameters pending, Studio inclusion independent. |
| Preconditions | Permitted public candidate set; current service/visibility data; requester authentication where the actual route requires it. |
| Trigger | Visitor searches or eligible requester describes a need. |
| Current implementation | IMPLEMENTED core search/ranking/explanations with optional Gemini enhancement; target pilot-area and runtime quality not verified. |
| AS-IS evidence | `api/domains/marketplace/matching.ts:207-260`; `api/domains/studio/studio.ts`; `api/routes/studio.mjs:10-23` |

**Main success flow**

1. Accept need/category/area information using the adopted semantics.
2. Filter to eligible public creators/services and calculate supported suggestions.
3. Present understandable reasons traceable to service/area/work evidence.
4. If optional AI is disabled/fails, use the adopted labelled non-AI path or explicit degradation.
5. Requester chooses whom to inspect/book; recheck current eligibility before commitment.

**Alternatives and failures**

- A1 — No eligible matches: show an honest empty state, no fictional replacement.
- A2 — Stale/private/unavailable candidate: no new-booking success.
- A3 — AI invents unknown candidate/evidence: exclude unsupported output; suggestions set no price or payout.

**Postconditions:** Requester has supported suggestions/empty result, not an automatically accepted booking or approved AI content.

**Traceability:** BR-03, BR-04, BR-14; [FR-MATCH-001](../requirements/03-software-requirements-specification.md#fr-match-001--creator-search), [FR-MATCH-002](../requirements/03-software-requirements-specification.md#fr-match-002--category-discovery), [FR-MATCH-003](../requirements/03-software-requirements-specification.md#fr-match-003--geographic-discovery), [FR-MATCH-004](../requirements/03-software-requirements-specification.md#fr-match-004--business-need-description), [FR-MATCH-005](../requirements/03-software-requirements-specification.md#fr-match-005--relevant-recommendations), [FR-MATCH-006](../requirements/03-software-requirements-specification.md#fr-match-006--recommendation-explanations), [FR-MATCH-007](../requirements/03-software-requirements-specification.md#fr-match-007--no-ai-ranking), [FR-MATCH-008](../requirements/03-software-requirements-specification.md#fr-match-008--unavailable-candidate-handling), [FR-MATCH-009](../requirements/03-software-requirements-specification.md#fr-match-009--no-results-guidance).  
**Rules:** [RULE-MATCH-001](../requirements/04-business-rules.md#rule-match-001--eligible-public-discovery), [RULE-MATCH-002](../requirements/04-business-rules.md#rule-match-002--explain-relevant-suggestions), [RULE-MATCH-003](../requirements/04-business-rules.md#rule-match-003--no-ai-discovery-fallback), [RULE-AI-003](../requirements/04-business-rules.md#rule-ai-003--no-ai-financial-authority).  
**Decisions:** [DEC-008](../requirements/02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](../requirements/02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-051](../requirements/02-requirements-clarification.md#dec-051--localisation).

### UC-011 — Prepare and approve a Studio draft

| Field | Specification |
|---|---|
| Primary / initiating actor | Creator or authorised business/individual author |
| Affected / secondary participants | Enabled AI service or template process; approved-content consumer |
| Goal | Prepare editable content with explicit human approval before approved use. |
| Scope / approval | CONDITIONAL Studio inclusion DEC-008; human approval/no financial AI authority CONFIRMED whenever used. |
| Preconditions | Adopted Studio scope/provider data limits; own draft or business representation. |
| Trigger | Author requests a brief/plan/caption or edits/approves a draft. |
| Current implementation | IMPLEMENTED draft/edit/approve/template mechanisms; pilot inclusion, processing arrangements and operational usage not approved/verified. |
| AS-IS evidence | `api/domains/marketplace/matching.ts:207-260`; `api/domains/studio/studio.ts`; `api/routes/studio.mjs:10-23` |

**Main success flow**

1. Use only the permitted input/purpose and return a labelled generated or template draft.
2. Author edits or discards unapproved content.
3. Record explicit approval of the identified version before permitted approved-content use.
4. Preserve the distinction between advisory matching reasons and approved drafted content.

**Alternatives and failures**

- A1 — Unavailable/invalid/over-limit AI: labelled editable fallback or recoverable failure, not invented AI success.
- A2 — Foreign draft/business: refuse.
- A3 — Generated financial suggestion: apply no price/commission/release/refund change.

**Postconditions:** Only the human-approved version is approved content; creation does not publish or accept work.

**Traceability:** BR-04, BR-14; [FR-STUDIO-001](../requirements/03-software-requirements-specification.md#fr-studio-001--business-brief-draft), [FR-STUDIO-002](../requirements/03-software-requirements-specification.md#fr-studio-002--creative-planning), [FR-STUDIO-003](../requirements/03-software-requirements-specification.md#fr-studio-003--content-drafting), [FR-STUDIO-004](../requirements/03-software-requirements-specification.md#fr-studio-004--draft-editing-and-rejection), [FR-STUDIO-005](../requirements/03-software-requirements-specification.md#fr-studio-005--human-approval), [FR-STUDIO-006](../requirements/03-software-requirements-specification.md#fr-studio-006--ai-fallback), [FR-STUDIO-007](../requirements/03-software-requirements-specification.md#fr-studio-007--provider-usage-boundary).  
**Rules:** [RULE-AI-001](../requirements/04-business-rules.md#rule-ai-001--human-content-approval), [RULE-AI-002](../requirements/04-business-rules.md#rule-ai-002--editable-draft-lifecycle), [RULE-AI-003](../requirements/04-business-rules.md#rule-ai-003--no-ai-financial-authority), [RULE-AI-004](../requirements/04-business-rules.md#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](../requirements/04-business-rules.md#rule-ai-005--unavailable-ai).  
**Decisions:** [DEC-008](../requirements/02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-029](../requirements/02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility).

### UC-012 — Post a job, select an applicant and recover a failed hire

| Field | Specification |
|---|---|
| Primary / initiating actor | Manager of the job's business; creator for their application |
| Affected / secondary participants | Applicants/invitees; linked booking process |
| Goal | If jobs are included, select work through attributable job/application decisions. |
| Scope / approval | CONDITIONAL DEC-009; existing code is not scope approval. PRODUCT excludes jobs while README/code include them. |
| Preconditions | Adopted job scope; owning-business manager or eligible creator/application relationship. |
| Trigger | Manager creates/publishes/invites/hires/closes, or creator applies/withdraws. |
| Current implementation | PARTIALLY IMPLEMENTED against target recovery: jobs/applications/invitations/hire exist; unsuccessful-hire recovery missing. |
| AS-IS evidence | `api/domains/marketplace/jobs.ts:126-300`; `db/migrations/005_marketplace.sql:8-42`; `db/migrations/007_job_invites.sql:2-9` |

**Main success flow**

1. Owning manager publishes an eligible job and permitted invitation.
2. Creator submits their own proposal/human quote; owning manager may shortlist/decline.
3. Permitted hire links one consistent requested booking to the selected application.
4. Adopted closure/withdrawal/reopen rules update the related records while preserving earlier work history.

**Alternatives and failures**

- A1 — Another business's manager or foreign applicant action: refuse.
- A2 — Closed/stale/withdrawn application: no new hire.
- A3 — Repeated hire: no competing duplicate booking.
- A4 — Failed hired booking: use approved recovery; no silent reactivation of the old accepted agreement.

**Postconditions:** Job/application and requested booking agree, or refusal leaves prior authoritative records unchanged.

**Traceability:** BR-03, BR-05, BR-08, BR-14; [FR-JOB-001](../requirements/03-software-requirements-specification.md#fr-job-001--job-creation), [FR-JOB-002](../requirements/03-software-requirements-specification.md#fr-job-002--job-publication), [FR-JOB-003](../requirements/03-software-requirements-specification.md#fr-job-003--application-submission), [FR-JOB-004](../requirements/03-software-requirements-specification.md#fr-job-004--application-withdrawal), [FR-JOB-005](../requirements/03-software-requirements-specification.md#fr-job-005--shortlisting), [FR-JOB-006](../requirements/03-software-requirements-specification.md#fr-job-006--invitations), [FR-JOB-007](../requirements/03-software-requirements-specification.md#fr-job-007--hiring), [FR-JOB-008](../requirements/03-software-requirements-specification.md#fr-job-008--application-declining), [FR-JOB-009](../requirements/03-software-requirements-specification.md#fr-job-009--job-closure), [FR-JOB-010](../requirements/03-software-requirements-specification.md#fr-job-010--unsuccessful-hire-recovery), [FR-BOOK-002](../requirements/03-software-requirements-specification.md#fr-book-002--conditional-job-request).  
**Rules:** [RULE-JOB-001](../requirements/04-business-rules.md#rule-job-001--job-scope-guard), [RULE-JOB-002](../requirements/04-business-rules.md#rule-job-002--application-authority), [RULE-JOB-003](../requirements/04-business-rules.md#rule-job-003--hiring-authority), [RULE-JOB-004](../requirements/04-business-rules.md#rule-job-004--job-recovery), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).  
**Decisions:** [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation).

### UC-013 — Request a direct booking and establish its agreement

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible individual requester or manager of the booking business |
| Affected / secondary participants | Selected creator; agreement/booking process |
| Goal | Record one request with clear human-agreed terms and preserved acceptance evidence. |
| Scope / approval | BR-05 MUST; individual inclusion DEC-022 and expanded snapshot content DEC-028 remain conditional parameters. |
| Preconditions | Current requester relationship/contact gates, eligible published service, valid work/deadline information. |
| Trigger | Requester submits the selected service and required work details. |
| Current implementation | PARTIALLY IMPLEMENTED: positive requested flow and stored terms/history exist; direct service route omits exact deliverables snapshot (AUD-016), duplicate/concurrent guarantees not established. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Revalidate service visibility, ownership, requester business/personal context and current terms.
2. Present human price/currency, scope, rights and deadline; identify required exact deliverables under DEC-028.
3. Record one requested booking with parties/terms and an attributable reference.
4. Make the request and accepted-version evidence available to authorised parties; later service edits do not replace agreed history.

**Alternatives and failures**

- A1 — Invalid/foreign business, stale/unavailable offer or unapproved context: refuse without booking.
- A2 — Repeated logical request: recover the first outcome rather than create another.
- A3 — Conflicting changed terms: require review; expanded field content remains pending rather than silently filled from a newer service.

**Postconditions:** One attributable requested booking exists, or prior state remains; no funds are proven held by request creation.

**Traceability:** BR-02, BR-05, BR-08, BR-14; [FR-BOOK-001](../requirements/03-software-requirements-specification.md#fr-book-001--direct-service-request), [FR-BOOK-007](../requirements/03-software-requirements-specification.md#fr-book-007--agreement-snapshot), [FR-BOOK-008](../requirements/03-software-requirements-specification.md#fr-book-008--agreement-content), [FR-BOOK-009](../requirements/03-software-requirements-specification.md#fr-book-009--agreement-amendment), [FR-BOOK-010](../requirements/03-software-requirements-specification.md#fr-book-010--price-consistency), [FR-BOOK-011](../requirements/03-software-requirements-specification.md#fr-book-011--booking-history), [FR-BOOK-015](../requirements/03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-BOOK-016](../requirements/03-software-requirements-specification.md#fr-book-016--duplicate-requests), [FR-BOOK-017](../requirements/03-software-requirements-specification.md#fr-book-017--invalid-transitions), [FR-BOOK-018](../requirements/03-software-requirements-specification.md#fr-book-018--action-permissions).  
**Rules:** [RULE-BOOK-001](../requirements/04-business-rules.md#rule-book-001--booking-eligibility), [RULE-BOOK-003](../requirements/04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](../requirements/04-business-rules.md#rule-book-004--agreement-content), [RULE-BOOK-005](../requirements/04-business-rules.md#rule-book-005--amendment-consent), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).  
**Decisions:** [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-014 — Accept and confirm a booking

| Field | Specification |
|---|---|
| Primary / initiating actor | Booked creator |
| Affected / secondary participants | Requester; authoritative booking process; separate financial process |
| Goal | Accept the identified current agreement and expose one authoritative work outcome. |
| Scope / approval | CONFIRMED BR-05 MUST; acceptance windows/confirmation details pending. |
| Preconditions | Assigned creator, eligible requested booking, current agreement and any adopted deadline conditions. |
| Trigger | Booked creator chooses acceptance. |
| Current implementation | PARTIALLY IMPLEMENTED: accept sets accepted plus locally simulated secured flag; full expiry/conflict/provider confirmation absent. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Verify current actor, booking stage and agreement version.
2. Record the permitted acceptance of those terms.
3. Expose the same authoritative agreement/work outcome to both parties.
4. Initiate only the separate financial eligibility path required by the adopted model; acceptance itself is not payment evidence.

**Alternatives and failures**

- A1 — Another creator/requester tries acceptance: refuse.
- A2 — Superseded agreement or expired request: return stale/ineligible outcome.
- A3 — Concurrent eligible cancellation wins: report conflict; no second authoritative transition/history/financial effect.
- A4 — Lost acknowledgement: recover state before retrying as a new action.

**Postconditions:** Both parties can retrieve one consistent work decision; no inferred real payment.

**Traceability:** BR-05, BR-06, BR-08, BR-14; [FR-BOOK-003](../requirements/03-software-requirements-specification.md#fr-book-003--creator-acceptance), [FR-BOOK-005](../requirements/03-software-requirements-specification.md#fr-book-005--booking-confirmation), [FR-BOOK-006](../requirements/03-software-requirements-specification.md#fr-book-006--acceptance-deadline), [FR-BOOK-015](../requirements/03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-BOOK-017](../requirements/03-software-requirements-specification.md#fr-book-017--invalid-transitions).  
**Rules:** [RULE-BOOK-002](../requirements/04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions), [RULE-BOOK-008](../requirements/04-business-rules.md#rule-book-008--acceptance-window), [RULE-PAY-002](../requirements/04-business-rules.md#rule-pay-002--payment-evidence-independence).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-015 — Decline an eligible request

| Field | Specification |
|---|---|
| Primary / initiating actor | Booked creator |
| Affected / secondary participants | Requester; notification process; financial reviewer only if a permitted consequence exists |
| Goal | Record an attributable unsuccessful outcome without pretending work completed. |
| Scope / approval | CONFIRMED BR-05/08 MUST; eligible stages/reasons and any refund consequence pending. |
| Preconditions | Assigned creator and request stage where adopted policy permits decline. |
| Trigger | Creator declines. |
| Current implementation | NOT IMPLEMENTED: no decline route/state in audited lifecycle. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Check current actor/state and adopted decline conditions.
2. Record the attributable decline outcome and required reason.
3. Expose outcome/recovery guidance to requester and trigger the adopted notification.
4. Evaluate any financial consequence separately under the agreed refund policy.

**Alternatives and failures**

- A1 — Unauthorised actor or invalid stage: leave work/payment unchanged.
- A2 — Repeated logical decline: reveal original result without another effect.
- A3 — Job-derived request: reopen/reissue only through the DEC-009/016 recovery policy.

**Postconditions:** Decline is distinguishable from pending acceptance, completion and refund execution.

**Traceability:** BR-05, BR-08; [FR-BOOK-004](../requirements/03-software-requirements-specification.md#fr-book-004--creator-decline), [FR-NOTIFY-001](../requirements/03-software-requirements-specification.md#fr-notify-001--essential-event-notification), [FR-REFUND-001](../requirements/03-software-requirements-specification.md#fr-refund-001--refund-request).  
**Rules:** [RULE-BOOK-002](../requirements/04-business-rules.md#rule-book-002--authorised-lifecycle-actions), [RULE-REFUND-001](../requirements/04-business-rules.md#rule-refund-001--refund-eligibility).  
**Decisions:** [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels).

### UC-016 — Request cancellation at an eligible stage

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible booking party under the agreed policy |
| Affected / secondary participants | Other party; authorised reviewer if required; separate refund process |
| Goal | Resolve a cancellation with reasons, stage-specific authority and preserved evidence. |
| Scope / approval | CONFIRMED BR-08 capability; exact eligibility/started-work/financial policy conditional. |
| Preconditions | Participation and adopted before/after-acceptance/work-start conditions. |
| Trigger | Party requests cancellation. |
| Current implementation | NOT IMPLEMENTED cancellation/resolution flow. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Identify current stage, requesting party and relevant work/payment evidence.
2. Apply the approved permission/decision route and retain the reason.
3. Expose the accepted/pending/refused cancellation outcome and preserved agreement/history.
4. Send only a separately authorised financial consequence into refund handling.

**Alternatives and failures**

- A1 — Ineligible cancellation: refuse or offer the permitted dispute/amendment route.
- A2 — Concurrent acceptance/completion: one current outcome wins, loser receives conflict.
- A3 — Partial work/mutual cancellation: no assumed automatic full refund or deletion of work evidence.

**Postconditions:** Cancellation outcome and financial status remain separate; prior accepted terms remain identifiable.

**Traceability:** BR-05, BR-08, BR-14; [FR-BOOK-012](../requirements/03-software-requirements-specification.md#fr-book-012--cancellation), [FR-BOOK-015](../requirements/03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-REFUND-001](../requirements/03-software-requirements-specification.md#fr-refund-001--refund-request).  
**Rules:** [RULE-BOOK-009](../requirements/04-business-rules.md#rule-book-009--stage-dependent-cancellation), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions), [RULE-REFUND-001](../requirements/04-business-rules.md#rule-refund-001--refund-eligibility).  
**Decisions:** [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels).

### UC-017 — Expire a request and identify recovery

| Field | Specification |
|---|---|
| Primary / initiating actor | Authorised system process |
| Affected / secondary participants | Requester; booked creator; notification process |
| Goal | Handle stale unanswered requests under the approved response policy. |
| Scope / approval | CONFIRMED BR-08 expiry; deadline/cutoff/reissue mechanism conditional DEC-014/016. |
| Preconditions | Approved deadline and eligible current pending request; no final 24-hour policy assumed. |
| Trigger | Adopted deadline condition is reached. |
| Current implementation | NOT IMPLEMENTED: requested bookings can remain pending. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Evaluate deadline and current request/agreement state.
2. Record the permitted attributable expiration outcome once.
3. Expose reason and approved reissue/recovery options to both parties.
4. Apply adopted reminder/expiration notifications.

**Alternatives and failures**

- A1 — Old timer meets accepted/completed work: do not expire it.
- A2 — Concurrent response: preserve one authoritative outcome.
- A3 — No approved deadline/owner: retain the explicit design dependency; invent no silent default.

**Postconditions:** Unsuccessful expiration does not mean completion or payment; reissued work is distinguishable.

**Traceability:** BR-05, BR-08; [FR-BOOK-006](../requirements/03-software-requirements-specification.md#fr-book-006--acceptance-deadline), [FR-BOOK-013](../requirements/03-software-requirements-specification.md#fr-book-013--expiration), [FR-NOTIFY-001](../requirements/03-software-requirements-specification.md#fr-notify-001--essential-event-notification).  
**Rules:** [RULE-BOOK-008](../requirements/04-business-rules.md#rule-book-008--acceptance-window), [RULE-BOOK-010](../requirements/04-business-rules.md#rule-book-010--expiration-outcome), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions).  
**Decisions:** [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-018 — Report and review a no-show

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible booking participant |
| Affected / secondary participants | Other party; purpose-authorised reviewer |
| Goal | Present an allegation/evidence for a reasoned approved outcome. |
| Scope / approval | CONFIRMED BR-08 handling; reporting windows/evidence/fault/consequences conditional. |
| Preconditions | Booking participation and relevant scheduled work context. |
| Trigger | Participant reports non-attendance. |
| Current implementation | NOT IMPLEMENTED no-show/case workflow. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Identify booking, reporting party and stated concern.
2. Record permitted evidence/reason and route it to authorised review.
3. Give the other party its approved response route.
4. Record only the permitted reasoned resolution; handle any refund/payment consequence separately.

**Alternatives and failures**

- A1 — Unrelated reporter: no private booking access.
- A2 — Unsupported allegation alone: no automatic guilt, release, refund or review penalty.
- A3 — Reviewer conflicted/unavailable: apply the adopted allocation/escalation route, keeping the case unresolved.

**Postconditions:** Allegation and decided outcome remain distinguishable and attributable.

**Traceability:** BR-08, BR-14; [FR-BOOK-014](../requirements/03-software-requirements-specification.md#fr-book-014--no-show-reporting), [FR-DISPUTE-001](../requirements/03-software-requirements-specification.md#fr-dispute-001--dispute-submission), [FR-DISPUTE-005](../requirements/03-software-requirements-specification.md#fr-dispute-005--dispute-resolution).  
**Rules:** [RULE-BOOK-011](../requirements/04-business-rules.md#rule-book-011--no-show-outcome), [RULE-DISPUTE-001](../requirements/04-business-rules.md#rule-dispute-001--dispute-eligibility), [RULE-DISPUTE-004](../requirements/04-business-rules.md#rule-dispute-004--resolution-authority).  
**Decisions:** [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership).

### UC-019 — Submit private work and retain delivery versions

| Field | Specification |
|---|---|
| Primary / initiating actor | Booked creator |
| Affected / secondary participants | Authorised requester; private asset/delivery process |
| Goal | Provide identifiable completed files for private review without exposing originals publicly. |
| Scope / approval | CONFIRMED delivery/privacy requirements; media types/limits/recovery detail conditional. |
| Preconditions | Assigned creator, eligible accepted/revision stage and permitted complete assets. |
| Trigger | Creator submits initial or revised delivery. |
| Current implementation | PARTIALLY IMPLEMENTED target: creator-owned Vault-backed delivery/party access exists; interruption/resume/version guarantees need engineering evidence. |
| AS-IS evidence | `api/domains/vault/vault.ts:6-9,94-179`; `api/domains/creators/hub.ts:158-194,356-391`; `api/routes/bookings.mjs:174-210` |

**Main success flow**

1. Validate booking relationship, current stage and allowed owned content.
2. Complete the intended private asset transfer before reporting successful delivery.
3. Associate submitted files/version/note with the booking and expose only the approved recipient access.
4. Retain earlier justified delivery evidence and send the adopted delivery notification.

**Alternatives and failures**

- A1 — Interrupted/invalid upload: show incomplete; no false delivered work.
- A2 — Foreign asset or unpermitted recipient: refuse without bytes.
- A3 — Retry after unknown completion: recover the logical result before creating a duplicate asset/delivery.

**Postconditions:** Recorded delivery identifies its creator/version and audience; it is not work approval or payment proof.

**Traceability:** BR-02, BR-05, BR-14; [FR-DELIVERY-001](../requirements/03-software-requirements-specification.md#fr-delivery-001--deliverable-submission), [FR-DELIVERY-002](../requirements/03-software-requirements-specification.md#fr-delivery-002--delivery-visibility), [FR-DELIVERY-003](../requirements/03-software-requirements-specification.md#fr-delivery-003--private-deliverable-access), [FR-DELIVERY-006](../requirements/03-software-requirements-specification.md#fr-delivery-006--revised-delivery), [FR-MEDIA-006](../requirements/03-software-requirements-specification.md#fr-media-006--interrupted-upload-recovery).  
**Rules:** [RULE-DELIVERY-001](../requirements/04-business-rules.md#rule-delivery-001--private-delivery-access), [RULE-DELIVERY-002](../requirements/04-business-rules.md#rule-delivery-002--delivery-eligibility), [RULE-VAULT-002](../requirements/04-business-rules.md#rule-vault-002--original-integrity), [RULE-MEDIA-003](../requirements/04-business-rules.md#rule-media-003--upload-recovery).  
**Decisions:** [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

### UC-020 — Review delivery, request revision and approve work

| Field | Specification |
|---|---|
| Primary / initiating actor | Authorised requester for the booking |
| Affected / secondary participants | Booked creator; approved escalation operator; separate financial/review eligibility processes |
| Goal | Record explicit version-specific review and distinguish work completion from paid earnings. |
| Scope / approval | CONFIRMED review/non-approval handling; revision limits/windows/escalation remain conditional. |
| Preconditions | Current delivered version and requester ownership or specific business management membership. |
| Trigger | Requester approves or requests changes; adopted response deadline may trigger escalation. |
| Current implementation | PARTIALLY IMPLEMENTED: delivered/changes_requested/approved loop exists; deadline/escalation/refund/dispute outcomes missing. |
| AS-IS evidence | `api/domains/marketplace/booking.ts:14-19,124-158,231-307,353-448`; `api/domains/marketplace/store.ts:5-43`; `api/routes/bookings.mjs:114-158` |

**Main success flow**

1. Requester inspects the permitted submitted version.
2. Record explicit approval or attributable change feedback under the agreed scope/allowance.
3. On eligible changes, creator submits the next version and requester reviews again.
4. After work completion conditions succeed, expose that outcome and independently evaluate review/payment/earnings eligibility.

**Alternatives and failures**

- A1 — Unauthorised or stale-version review: no state change.
- A2 — Excess scope/revisions: approved amendment/dispute route, not silent price change.
- A3 — Non-responsive client/creator: adopted reminders/escalation; proposed 72-hour/24-hour windows remain unapproved and no automatic approval/release follows.
- A4 — Repeated delivery/approval: preserve earlier evidence and avoid duplicate effects.

**Postconditions:** Identified work version is approved or remains subject to revision/dispute; payment confirmation still requires its own evidence.

**Traceability:** BR-05, BR-06, BR-07, BR-08, BR-11, BR-14; [FR-DELIVERY-004](../requirements/03-software-requirements-specification.md#fr-delivery-004--client-approval), [FR-DELIVERY-005](../requirements/03-software-requirements-specification.md#fr-delivery-005--change-request), [FR-DELIVERY-006](../requirements/03-software-requirements-specification.md#fr-delivery-006--revised-delivery), [FR-DELIVERY-007](../requirements/03-software-requirements-specification.md#fr-delivery-007--revision-allowance), [FR-DELIVERY-008](../requirements/03-software-requirements-specification.md#fr-delivery-008--non-response-escalation), [FR-DELIVERY-009](../requirements/03-software-requirements-specification.md#fr-delivery-009--disputed-delivery), [FR-DELIVERY-010](../requirements/03-software-requirements-specification.md#fr-delivery-010--completion-outcome).  
**Rules:** [RULE-DELIVERY-003](../requirements/04-business-rules.md#rule-delivery-003--approval-authority), [RULE-DELIVERY-004](../requirements/04-business-rules.md#rule-delivery-004--revision-allowance), [RULE-DELIVERY-005](../requirements/04-business-rules.md#rule-delivery-005--silence-is-not-financial-approval), [RULE-PAY-002](../requirements/04-business-rules.md#rule-pay-002--payment-evidence-independence).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels).

### UC-021 — Demonstrate sandbox initiation, hold and failure

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible payer initiating an attempt |
| Affected / secondary participants | Authorised payment process; unselected sandbox service; creator; scoped financial reviewer |
| Goal | Demonstrate BR-06 with attributable non-live outcomes instead of the prototype's local secured flag. |
| Scope / approval | CONFIRMED BR-06 MUST; provider/fee/event contracts pending, live platform processing excluded. |
| Preconditions | Eligible booking/agreed amount/currency, authorised payer, configured non-live demonstration scope. |
| Trigger | Payer initiates sandbox payment or an attributable attempt result arrives. |
| Current implementation | SIMULATED only: acceptance flag and on-read arithmetic, no provider attempt/hold/failure/event lifecycle. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Validate booking/amount/currency and identify the logical attempt. If the DEC-002 commission model is adopted, calculate and disclose only its agreed amounts/rounding while retaining the transaction's rule context.
2. Submit only the approved sandbox initiation/authorisation equivalent.
3. Classify the attributable held/failed/unknown outcome and show its actual assurance.
4. Retain source references/history for duplicate handling and later reconciliation.

**Alternatives and failures**

- A1 — Unavailable/declined sandbox: retain failure, no held/paid claim.
- A2 — Lost/conflicting response: mark unknown/conflict; recover/reconcile before a new financial effect.
- A3 — Repeated logical event: one effect only.
- A4 — Current commission model: illustrative until DEC-002; sandbox configuration does not approve real tariffs.

**Postconditions:** Known sandbox outcome or explicit uncertainty is recorded; no real transfer or genuine earnings inferred.

**Traceability:** BR-06, BR-11, BR-14; [FR-PAY-001](../requirements/03-software-requirements-specification.md#fr-pay-001--sandbox-initiation), [FR-PAY-002](../requirements/03-software-requirements-specification.md#fr-pay-002--sandbox-authorisation), [FR-PAY-003](../requirements/03-software-requirements-specification.md#fr-pay-003--sandbox-held-status), [FR-PAY-004](../requirements/03-software-requirements-specification.md#fr-pay-004--payment-confirmation), [FR-PAY-005](../requirements/03-software-requirements-specification.md#fr-pay-005--payment-failure), [FR-PAY-007](../requirements/03-software-requirements-specification.md#fr-pay-007--duplicate-payment-events), [FR-PAY-008](../requirements/03-software-requirements-specification.md#fr-pay-008--financial-event-history), [FR-PAY-009](../requirements/03-software-requirements-specification.md#fr-pay-009--reconciliation), [FR-PAY-012](../requirements/03-software-requirements-specification.md#fr-pay-012--commission-calculation), [FR-PAY-013](../requirements/03-software-requirements-specification.md#fr-pay-013--live-processing-exclusion), [FR-PAY-014](../requirements/03-software-requirements-specification.md#fr-pay-014--sandbox-commission-configuration).  
**Rules:** [RULE-PAY-001](../requirements/04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-PAY-002](../requirements/04-business-rules.md#rule-pay-002--payment-evidence-independence), [RULE-PAY-004](../requirements/04-business-rules.md#rule-pay-004--idempotent-financial-events), [RULE-PAY-005](../requirements/04-business-rules.md#rule-pay-005--reconciliation-evidence), [RULE-PAY-008](../requirements/04-business-rules.md#rule-pay-008--no-live-platform-payments), [RULE-COM-001](../requirements/04-business-rules.md#rule-com-001--historical-commission-version), [RULE-COM-002](../requirements/04-business-rules.md#rule-com-002--sandbox-configuration), [RULE-COM-003](../requirements/04-business-rules.md#rule-com-003--rounding-and-collection), [RULE-COM-006](../requirements/04-business-rules.md#rule-com-006--fee-disclosure).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-033](../requirements/02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-022 — Demonstrate an eligible sandbox release

| Field | Specification |
|---|---|
| Primary / initiating actor | Authorised payment-processing component |
| Affected / secondary participants | Sandbox service; requester/creator; dispute reviewer only under adopted authority |
| Goal | Release only after current approved work/hold/authority conditions, with actual non-live evidence. |
| Scope / approval | CONFIRMED BR-06 MUST; exact policy/provider conditions pending. |
| Preconditions | Attributable sandbox hold and explicit required work/release approvals; adopted dispute restriction satisfied. |
| Trigger | Release becomes eligible and the authorised process requests it. |
| Current implementation | NOT IMPLEMENTED as provider sandbox release; current approval enables simulated settlement calculation. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Recheck current hold, accepted agreement and approved release conditions.
2. Attempt one logical sandbox release under the adopted authority.
3. Record known success/failure or unknown outcome independently of work status.
4. Expose actual result to authorised parties and reconcile repeated/conflicting delivery.

**Alternatives and failures**

- A1 — Client silence or creator acceptance alone: no release authority.
- A2 — Unresolved dispute blocks release only according to approved policy; do not invent a financial judgment.
- A3 — Unauthorised/duplicate/conflicting event: no new effect; preserve source evidence for recovery.

**Postconditions:** One attributable sandbox outcome or unresolved attempt exists; real income is not certified.

**Traceability:** BR-06, BR-08, BR-11; [FR-PAY-006](../requirements/03-software-requirements-specification.md#fr-pay-006--approval-linked-release), [FR-PAY-007](../requirements/03-software-requirements-specification.md#fr-pay-007--duplicate-payment-events), [FR-PAY-009](../requirements/03-software-requirements-specification.md#fr-pay-009--reconciliation).  
**Rules:** [RULE-PAY-003](../requirements/04-business-rules.md#rule-pay-003--approval-linked-sandbox-release), [RULE-PAY-004](../requirements/04-business-rules.md#rule-pay-004--idempotent-financial-events), [RULE-DELIVERY-005](../requirements/04-business-rules.md#rule-delivery-005--silence-is-not-financial-approval).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-023 — Report a direct payment and acknowledge receipt

| Field | Specification |
|---|---|
| Primary / initiating actor | Payer reporting an outside payment; intended creator separately responds |
| Affected / secondary participants | Evidence-recording process; permitted financial reviewer |
| Goal | If adopted, retain accurately labelled party evidence of real work paid outside Rebook. |
| Scope / approval | CONDITIONAL DEC-001/019, proposed SHOULD; does not replace mandatory BR-06 or implement live platform payments. |
| Preconditions | Adopted reporting/confirmation method, own booking/payer/creator relationships and permitted evidence fields. |
| Trigger | Payer submits a report, or intended creator acknowledges/disputes receipt. |
| Current implementation | NOT IMPLEMENTED; the existing simulated financial view is not direct-payment evidence. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Attribute the payer's report to its booking, amount/currency and allowed evidence.
2. Label it reported, not independently provider-confirmed.
3. If the adopted model allows, record only the intended creator's response with separate attribution.
4. Apply the agreed earnings eligibility decision without upgrading the provenance.

**Alternatives and failures**

- A1 — Another actor replies for creator: refuse.
- A2 — Receipt disputed/unknown: retain both positions and route to the approved review, not automatic settlement.
- A3 — Repeated report: preserve logical identity; recording moves no money.

**Postconditions:** Party-reported/acknowledged/disputed evidence exists only within adopted scope; no transfer/provider verification is implied.

**Traceability:** BR-06, BR-11, BR-14; [FR-PAY-010](../requirements/03-software-requirements-specification.md#fr-pay-010--direct-payment-report), [FR-PAY-011](../requirements/03-software-requirements-specification.md#fr-pay-011--creator-receipt-acknowledgement), [FR-EARN-003](../requirements/03-software-requirements-specification.md#fr-earn-003--direct-payment-labels).  
**Rules:** [RULE-PAY-006](../requirements/04-business-rules.md#rule-pay-006--direct-payment-recording), [RULE-PAY-007](../requirements/04-business-rules.md#rule-pay-007--receipt-confirmation), [RULE-EARN-003](../requirements/04-business-rules.md#rule-earn-003--evidence-labels).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle).

### UC-024 — Request and decide refund eligibility

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible party requests; authorised refund reviewer decides |
| Affected / secondary participants | Other party; separately authorised execution/evidence process |
| Goal | Resolve a request under approved stage/evidence/amount policy without confusing approval with returned money. |
| Scope / approval | Mandatory refund/unsuccessful capability BR-06/08; exact full/partial/started-work policy conditional. |
| Preconditions | Relevant booking/payment evidence, requester participation and adopted reviewer authority. |
| Trigger | Eligible cancellation/no-show/non-delivery/dispute or other approved reason leads to a refund request. |
| Current implementation | NOT IMPLEMENTED request/decision/refund oversight lifecycle. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Attribute the request, reason and requested amount to the original work/payment.
2. Reviewer considers stage, work already performed and permitted evidence.
3. Record the attributable approval/refusal, authorised amount and reason.
4. Make that decision available to the distinct permitted sandbox execution or adopted external-recording flow.

**Alternatives and failures**

- A1 — Ineligible/foreign case or ungranted reviewer: refuse without financial effect.
- A2 — Unconfirmed partial amount/deadline/fee rule: keep dependency DEC-002/018 visible.
- A3 — Conflict of interest or unresolved evidence: approved allocation/escalation; no invented refund percentage.

**Postconditions:** Decision is known or pending; money is not labelled refunded merely because approval exists.

**Traceability:** BR-06, BR-08, BR-14; [FR-REFUND-001](../requirements/03-software-requirements-specification.md#fr-refund-001--refund-request), [FR-REFUND-002](../requirements/03-software-requirements-specification.md#fr-refund-002--refund-decision), [FR-REFUND-008](../requirements/03-software-requirements-specification.md#fr-refund-008--refund-history-access).  
**Rules:** [RULE-REFUND-001](../requirements/04-business-rules.md#rule-refund-001--refund-eligibility), [RULE-REFUND-002](../requirements/04-business-rules.md#rule-refund-002--full-or-partial-amounts), [RULE-REFUND-004](../requirements/04-business-rules.md#rule-refund-004--refund-authority).  
**Decisions:** [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-025 — Execute/reconcile a sandbox refund

| Field | Specification |
|---|---|
| Primary / initiating actor | Authorised refund-processing component |
| Affected / secondary participants | Sandbox service; payer/creator; approving reviewer |
| Goal | Demonstrate a known full refund or adopted partial refund without repeated financial effect. |
| Scope / approval | BR-06 full sandbox refund/failure required; partial behaviour conditional DEC-018. |
| Preconditions | Approved eligible amount within remaining refundable balance and correct sandbox attempt/authority. |
| Trigger | Authorised sandbox refund is requested or its result delivered. |
| Current implementation | NOT IMPLEMENTED; no sandbox refund events or net-refund history. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Relate decision and permissible amount to the original sandbox payment.
2. Attempt the permitted refund once logically.
3. Record the known sandbox execution result separately from approval.
4. Apply any eligible net adjustment under the retained commission/refund rules; preserve original evidence.

**Alternatives and failures**

- A1 — Failed/unknown result: retain failure/uncertainty and approved recovery route, no successful net adjustment.
- A2 — Repeated/already-refunded event: return original/conflict outcome without second return/deduction.
- A3 — Amount above remaining balance: refuse; no policy invented for partial percentages.

**Postconditions:** Refund execution evidence is distinct from the decision and any direct report.

**Traceability:** BR-06, BR-08, BR-11; [FR-REFUND-003](../requirements/03-software-requirements-specification.md#fr-refund-003--full-sandbox-refund), [FR-REFUND-004](../requirements/03-software-requirements-specification.md#fr-refund-004--partial-sandbox-refund), [FR-REFUND-005](../requirements/03-software-requirements-specification.md#fr-refund-005--failed-refund-handling), [FR-REFUND-006](../requirements/03-software-requirements-specification.md#fr-refund-006--refund-event-uniqueness), [FR-EARN-005](../requirements/03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net).  
**Rules:** [RULE-REFUND-003](../requirements/04-business-rules.md#rule-refund-003--no-duplicate-refund-effect), [RULE-REFUND-005](../requirements/04-business-rules.md#rule-refund-005--failed-refund-truth), [RULE-COM-005](../requirements/04-business-rules.md#rule-com-005--refund-adjustments).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### UC-026 — Record a refund made outside Rebook

| Field | Specification |
|---|---|
| Primary / initiating actor | Permitted party reporting an external return; recipient separately responds if adopted |
| Affected / secondary participants | Evidence process; permitted reviewer |
| Goal | If adopted, retain honest evidence of an outside refund without pretending Rebook reversed it. |
| Scope / approval | CONDITIONAL DEC-001/018, proposed SHOULD; BR-06 mandates sandbox refunds, not external-refund recording. |
| Preconditions | Adopted direct-recording/refund method and eligible related payment/party proof. |
| Trigger | Party reports the outside return or recipient records the permitted response. |
| Current implementation | NOT IMPLEMENTED. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Identify related booking/payment, amount/currency and reporter.
2. Record allowed evidence with reported/acknowledged status under the adopted method.
3. Keep approval/report and confirmed return evidence separate.
4. Apply only the earnings adjustment supported by approved eligibility/evidence policy.

**Alternatives and failures**

- A1 — Unrelated reporter or response: refuse.
- A2 — Unconfirmed receipt: do not describe a completed independently verified return.
- A3 — Request to reverse an outside transfer through this record: no money movement is initiated.

**Postconditions:** Accurately labelled evidence only; original payment/decision history remains.

**Traceability:** BR-08, BR-11, BR-14; [FR-REFUND-007](../requirements/03-software-requirements-specification.md#fr-refund-007--external-refund-report), [FR-EARN-005](../requirements/03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net).  
**Rules:** [RULE-REFUND-006](../requirements/04-business-rules.md#rule-refund-006--external-refund-record), [RULE-EARN-003](../requirements/04-business-rules.md#rule-earn-003--evidence-labels), [RULE-EARN-005](../requirements/04-business-rules.md#rule-earn-005--net-refund-effect).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle).

### UC-027 — Submit, review and resolve a dispute

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible booking party initiates; separately authorised case reviewer resolves |
| Affected / secondary participants | Other party; evidence owner; escalation/appeal authority only if approved |
| Goal | Resolve an unsuccessful work/payment concern through accountable permitted review. |
| Scope / approval | BR-08 resolution MUST; actor/window/evidence/allocation/appeal policy conditional. Dashboard priority does not remove the duty. |
| Preconditions | Eligible booking concern and participation; approved reviewer/process needed for final decision. |
| Trigger | Party submits a dispute with permitted concern/evidence. |
| Current implementation | NOT IMPLEMENTED for booking disputes; existing profile reports are different. |
| AS-IS evidence | `api/routes/trust.mjs:33-51`; `api/routes/creator-review.mjs:83-145`; D-01 Appendix A and AUD-009 |

**Main success flow**

1. Attribute case to booking, submitting party and permitted private evidence.
2. Route to the approved non-conflicted reviewer where that assignment policy is adopted.
3. Provide the other party its agreed response/access route.
4. Record reasoned resolution and only the permitted work/financial consequences.
5. Close with retained history; use approved escalation/appeal where applicable.

**Alternatives and failures**

- A1 — Unrelated evidence request: no content.
- A2 — Reviewer not authorised/conflicted or case unresolved: retain pending status and approved escalation responsibility.
- A3 — Appeal not adopted: do not invent a right/window or erase the original decision.
- A4 — Refund consequence: separate decision from execution; no automatic external-money reversal.

**Postconditions:** Attributable resolution/pending/escalation outcome; private evidence and earlier financial history preserved under policy.

**Traceability:** BR-08, BR-10, BR-14; [FR-DISPUTE-001](../requirements/03-software-requirements-specification.md#fr-dispute-001--dispute-submission), [FR-DISPUTE-002](../requirements/03-software-requirements-specification.md#fr-dispute-002--dispute-evidence), [FR-DISPUTE-003](../requirements/03-software-requirements-specification.md#fr-dispute-003--evidence-access-control), [FR-DISPUTE-004](../requirements/03-software-requirements-specification.md#fr-dispute-004--review-assignment), [FR-DISPUTE-005](../requirements/03-software-requirements-specification.md#fr-dispute-005--dispute-resolution), [FR-DISPUTE-006](../requirements/03-software-requirements-specification.md#fr-dispute-006--escalation), [FR-DISPUTE-007](../requirements/03-software-requirements-specification.md#fr-dispute-007--appeal), [FR-DISPUTE-008](../requirements/03-software-requirements-specification.md#fr-dispute-008--dispute-closure-history).  
**Rules:** [RULE-DISPUTE-001](../requirements/04-business-rules.md#rule-dispute-001--dispute-eligibility), [RULE-DISPUTE-002](../requirements/04-business-rules.md#rule-dispute-002--evidence-ownership-and-access), [RULE-DISPUTE-003](../requirements/04-business-rules.md#rule-dispute-003--impartial-review), [RULE-DISPUTE-004](../requirements/04-business-rules.md#rule-dispute-004--resolution-authority), [RULE-DISPUTE-005](../requirements/04-business-rules.md#rule-dispute-005--resolution-history), [RULE-DISPUTE-006](../requirements/04-business-rules.md#rule-dispute-006--appeals).  
**Decisions:** [DEC-013](../requirements/02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-035](../requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-028 — Review eligible completed work

| Field | Specification |
|---|---|
| Primary / initiating actor | Eligible requester/approved business representative |
| Affected / secondary participants | Booked creator for proposed response; permitted public viewer; moderator for reported reviews |
| Goal | Establish genuine work-based credibility without unrelated/duplicate ratings. |
| Scope / approval | BR-07 MUST; exact representation, reply/moderation and post-dispute/refund policy conditional. |
| Preconditions | Eligible completed booking, permitted author, current review uniqueness/visibility rules. |
| Trigger | Eligible reviewer submits feedback; creator responds or report is raised where adopted. |
| Current implementation | IMPLEMENTED core requester-only approved-booking rating/one reply; target exception/moderation policies incomplete. |
| AS-IS evidence | `api/domains/marketplace/reviews.ts:43-88`; `api/routes/bookings.mjs:155-170` |

**Main success flow**

1. Check booking completion and author relationship independently of a global role.
2. Record one eligible attributable review and reflect it in permitted work credibility.
3. If adopted, attach the booked creator's distinct response.
4. Route a report to approved moderation; apply dispute/refund eligibility consequences only after policy/decision.

**Alternatives and failures**

- A1 — Uncompleted/unrelated work or other-business manager: refuse.
- A2 — Duplicate logical review: no second count/rating contribution.
- A3 — Reported review alone: no automatic removal or refund; post-dispute/refund effects remain DEC-017/018.

**Postconditions:** Review provenance remains tied to eligible work; no follower-based or identity-as-quality shortcut.

**Traceability:** BR-07, BR-08, BR-14; [FR-REVIEW-001](../requirements/03-software-requirements-specification.md#fr-review-001--completed-booking-eligibility), [FR-REVIEW-002](../requirements/03-software-requirements-specification.md#fr-review-002--reviewer-identity), [FR-REVIEW-003](../requirements/03-software-requirements-specification.md#fr-review-003--review-submission), [FR-REVIEW-004](../requirements/03-software-requirements-specification.md#fr-review-004--duplicate-prevention), [FR-REVIEW-005](../requirements/03-software-requirements-specification.md#fr-review-005--creator-response), [FR-REVIEW-006](../requirements/03-software-requirements-specification.md#fr-review-006--reported-review-handling), [FR-REVIEW-007](../requirements/03-software-requirements-specification.md#fr-review-007--dispute-and-refund-effects).  
**Rules:** [RULE-REVIEW-001](../requirements/04-business-rules.md#rule-review-001--completed-work-eligibility), [RULE-REVIEW-002](../requirements/04-business-rules.md#rule-review-002--reviewer-policy), [RULE-REVIEW-003](../requirements/04-business-rules.md#rule-review-003--uniqueness), [RULE-REVIEW-004](../requirements/04-business-rules.md#rule-review-004--creator-reply), [RULE-REVIEW-005](../requirements/04-business-rules.md#rule-review-005--disputed-or-refunded-work).  
**Decisions:** [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-029 — Inspect, export or share eligible earnings

| Field | Specification |
|---|---|
| Primary / initiating actor | Creator owning the record |
| Affected / secondary participants | Permitted chosen recipient; financial/export process |
| Goal | Retain a portable accurate completed-paid-work history, distinguishing simulation and evidence provenance. |
| Scope / approval | BR-11 SHOULD; truth/ownership/privacy safeguards mandatory within records; sharing/eligibility policy pending. |
| Preconditions | Own permitted records; adopted completed-work/payment/refund eligibility and audience. |
| Trigger | Creator opens earnings or requests export/adopted sharing. |
| Current implementation | SIMULATED views/CSV exist; genuine paid-work/provenance/refund history is not implemented. This does not amend BR-11's PARTIALLY IMPLEMENTED audit classification. |
| AS-IS evidence | `api/domains/payments/settlement.mjs:1-114`; `api/domains/marketplace/booking.ts:300-307`; `api/routes/bookings.mjs:212-226` |

**Main success flow**

1. Select eligible completed work with the required payment evidence.
2. Exclude all simulated/sandbox amounts from genuine figures; label evidence classes.
3. Show retained gross/fee/refund/net and historical rule provenance under the adopted model.
4. Export permitted owned records or share only with the approved chosen audience.
5. Show an honest empty record if no qualifying genuine work exists.

**Alternatives and failures**

- A1 — Booking approved but payment unconfirmed: no genuine paid-work claim.
- A2 — Party acknowledgement: not provider verification/certified proof of income.
- A3 — Failed/unconfirmed refund or changed current tariff: do not silently rewrite net/history.
- A4 — Incomplete/foreign export: no complete/authorised statement claim.

**Postconditions:** Statement accurately communicates qualification/provenance and preserves historical meaning.

**Traceability:** BR-11, BR-14; [FR-EARN-001](../requirements/03-software-requirements-specification.md#fr-earn-001--completed-paid-work-record), [FR-EARN-002](../requirements/03-software-requirements-specification.md#fr-earn-002--simulated-separation), [FR-EARN-003](../requirements/03-software-requirements-specification.md#fr-earn-003--direct-payment-labels), [FR-EARN-004](../requirements/03-software-requirements-specification.md#fr-earn-004--gross-and-fee-breakdown), [FR-EARN-005](../requirements/03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net), [FR-EARN-006](../requirements/03-software-requirements-specification.md#fr-earn-006--earnings-export), [FR-EARN-007](../requirements/03-software-requirements-specification.md#fr-earn-007--shareable-record), [FR-EARN-008](../requirements/03-software-requirements-specification.md#fr-earn-008--historical-integrity), [FR-EARN-009](../requirements/03-software-requirements-specification.md#fr-earn-009--no-eligible-earnings).  
**Rules:** [RULE-EARN-001](../requirements/04-business-rules.md#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-002](../requirements/04-business-rules.md#rule-earn-002--simulated-separation), [RULE-EARN-003](../requirements/04-business-rules.md#rule-earn-003--evidence-labels), [RULE-EARN-004](../requirements/04-business-rules.md#rule-earn-004--historical-preservation), [RULE-EARN-005](../requirements/04-business-rules.md#rule-earn-005--net-refund-effect), [RULE-EARN-006](../requirements/04-business-rules.md#rule-earn-006--owner-export-and-sharing).  
**Decisions:** [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation).

### UC-030 — Perform purpose-scoped administration and escalation

| Field | Specification |
|---|---|
| Primary / initiating actor | Explicitly granted verification/moderation/operational reviewer for the selected function |
| Affected / secondary participants | Applicants, booking parties, reporters and separately authorised financial process |
| Goal | See the permitted case/work state and record accountable intervention without blanket staff access. |
| Scope / approval | BR-10 SHOULD; basic MUST elevation/minimum dashboard unconfirmed DEC-005/013. Mandatory BR-08/14 duties independent. |
| Preconditions | Correct function/resource grant, adopted case/incident responsibility and no implied impersonation. |
| Trigger | Assigned queue/case/booking/report/refund issue requires review. |
| Current implementation | PARTIALLY IMPLEMENTED: trust/report queues, hide/resolve and configured publication review exist; booking/dispute/refund oversight and target staff operations incomplete. |
| AS-IS evidence | `api/routes/trust.mjs:33-51`; `api/routes/creator-review.mjs:83-145`; D-01 Appendix A and AUD-009 |

**Main success flow**

1. Show only the function-scoped queue/oversight information.
2. Identify the required next reviewer/party/system action and current evidence.
3. Record the authorised decision or referral with necessary safe attribution.
4. Separate read-only oversight, case decision, financial execution and staff-grant changes.
5. Escalate unresolved/conflicted/unowned work through the agreed owner/backup process.

**Alternatives and failures**

- A1 — Wrong-case/global/demo role only: no private access or decision.
- A2 — No agreed operational minimum/owner: mark responsibility pending, not resolved.
- A3 — Read-only oversight: no acceptance/release/refund privilege.
- A4 — No agreed incident/review authority: no fabricated SLA or approval.

**Postconditions:** Case/action remains attributable and purpose-limited; exact minimum and lead walkthrough remain pending.

**Traceability:** BR-08, BR-10, BR-14; [FR-ADMIN-001](../requirements/03-software-requirements-specification.md#fr-admin-001--verification-queue), [FR-ADMIN-002](../requirements/03-software-requirements-specification.md#fr-admin-002--booking-oversight), [FR-ADMIN-003](../requirements/03-software-requirements-specification.md#fr-admin-003--refund-oversight), [FR-ADMIN-004](../requirements/03-software-requirements-specification.md#fr-admin-004--report-oversight), [FR-ADMIN-005](../requirements/03-software-requirements-specification.md#fr-admin-005--administrative-audit-records), [FR-ADMIN-006](../requirements/03-software-requirements-specification.md#fr-admin-006--reviewer-assignment), [FR-ADMIN-007](../requirements/03-software-requirements-specification.md#fr-admin-007--operational-escalation), [FR-ADMIN-008](../requirements/03-software-requirements-specification.md#fr-admin-008--privilege-removal), [FR-REPORT-001](../requirements/03-software-requirements-specification.md#fr-report-001--profile-and-media-report), [FR-REPORT-002](../requirements/03-software-requirements-specification.md#fr-report-002--report-evidence-access), [FR-REPORT-003](../requirements/03-software-requirements-specification.md#fr-report-003--visibility-intervention), [FR-REPORT-004](../requirements/03-software-requirements-specification.md#fr-report-004--appeal-or-correction-route), [FR-REPORT-005](../requirements/03-software-requirements-specification.md#fr-report-005--reported-review-routing).  
**Rules:** [RULE-ADMIN-001](../requirements/04-business-rules.md#rule-admin-001--administrative-least-privilege), [RULE-ADMIN-002](../requirements/04-business-rules.md#rule-admin-002--administrative-audit-evidence), [RULE-ADMIN-003](../requirements/04-business-rules.md#rule-admin-003--provisioning-and-removal), [RULE-ROLE-003](../requirements/04-business-rules.md#rule-role-003--privileged-capability-grants), [RULE-PRIV-004](../requirements/04-business-rules.md#rule-priv-004--private-evidence-control).  
**Decisions:** [DEC-005](../requirements/02-requirements-clarification.md#dec-005--administration-dashboard-priority), [DEC-013](../requirements/02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review), [DEC-035](../requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### UC-031 — Communicate essential events and delivery failures

| Field | Specification |
|---|---|
| Primary / initiating actor | System processing an eligible event; account holder for adopted preferences/push consent |
| Affected / secondary participants | Intended recipient; delivery provider; granted support operator |
| Goal | Deliver the permitted message or expose a truthful actionable failure. |
| Scope / approval | Essential BR-01/05 communication required; channel budget/provider/limits pending. WhatsApp BR-12 COULD; browser push separately conditional. |
| Preconditions | Approved purpose/recipient/event map and enabled channel; current consent/proof requirements. |
| Trigger | Verification or booking/delivery/exception/financial event occurs. |
| Current implementation | NOT IMPLEMENTED operational delivery/WhatsApp; SMS/email interface and development logging exist. |
| AS-IS evidence | `api/adapters/messaging.ts:6-24`; `api/domains/trust/verification.ts:165-204`; `api/routes/trust.mjs:9-18` |

**Main success flow**

1. Select minimum permitted content and the intended verified/verification contact for the purpose.
2. Record/communicate actual attempt outcome under adopted status/retry policy.
3. Retry/escalate only within the approved bound while retaining logical identity.
4. Offer optional preferences/WhatsApp/push only where adopted and supported.

**Alternatives and failures**

- A1 — Logger or queue acceptance only: no delivered/received claim.
- A2 — Invalid recipient/other-business information: suppress prohibited disclosure.
- A3 — Unavailable/unknown provider: show pending/failure, no duplicate business transition.
- A4 — Unsupported push or absent WhatsApp: truthful unavailability and approved alternative.

**Postconditions:** Underlying committed booking/work action is not erased by failed notification; receipt remains evidence-specific.

**Traceability:** BR-01, BR-05, BR-12, BR-14; [FR-NOTIFY-001](../requirements/03-software-requirements-specification.md#fr-notify-001--essential-event-notification), [FR-NOTIFY-002](../requirements/03-software-requirements-specification.md#fr-notify-002--contact-verification-notification), [FR-NOTIFY-003](../requirements/03-software-requirements-specification.md#fr-notify-003--delivery-status), [FR-NOTIFY-004](../requirements/03-software-requirements-specification.md#fr-notify-004--retry-and-escalation), [FR-NOTIFY-005](../requirements/03-software-requirements-specification.md#fr-notify-005--duplicate-notification-control), [FR-NOTIFY-006](../requirements/03-software-requirements-specification.md#fr-notify-006--preferences), [FR-NOTIFY-007](../requirements/03-software-requirements-specification.md#fr-notify-007--whatsapp-option), [FR-NOTIFY-008](../requirements/03-software-requirements-specification.md#fr-notify-008--browser-push-option).  
**Rules:** [RULE-NOTIFY-001](../requirements/04-business-rules.md#rule-notify-001--eventrecipient-policy), [RULE-NOTIFY-002](../requirements/04-business-rules.md#rule-notify-002--recipient-minimisation), [RULE-NOTIFY-003](../requirements/04-business-rules.md#rule-notify-003--delivery-truth), [RULE-NOTIFY-004](../requirements/04-business-rules.md#rule-notify-004--retries-and-duplicates), [RULE-NOTIFY-005](../requirements/04-business-rules.md#rule-notify-005--optional-channels).  
**Decisions:** [DEC-010](../requirements/02-requirements-clarification.md#dec-010--messaging-budget), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-042](../requirements/02-requirements-clarification.md#dec-042--browser-push-notifications).

### UC-032 — Measure the adopted pilot outcomes

| Field | Specification |
|---|---|
| Primary / initiating actor | Authorised pilot analyst/operator |
| Affected / secondary participants | Permitted aggregate audience; event/report process |
| Goal | Learn from real pilot work without invented metrics or unnecessary personal data. |
| Scope / approval | BR-13 COULD, proposed SHOULD unconfirmed; metric definitions/cadence conditional. |
| Preconditions | Adopted analytics scope, cohort/period/event definitions and minimum-purpose audience. |
| Trigger | Authorised report/cadence is requested. |
| Current implementation | DOCUMENTED ONLY overall pilot metrics; no dedicated implemented report/event journey established in D-01. |
| AS-IS evidence | D-01 BR-13 assessment and AUD-018; PRODUCT.md pilot measurement context |

**Main success flow**

1. Select eligible real activity under the agreed metric definitions.
2. Calculate requests/completions/conversion/repeat/time-to-first/disputes with their cohort/window context.
3. Exclude marked fictional/test activity under the adopted rule and keep demo reports labelled.
4. Expose only permitted aggregate/minimised results.

**Alternatives and failures**

- A1 — Undefined denominator or no first booking: show undefined/not-yet-booked, not fabricated zero/conversion.
- A2 — Replayed event: no duplicate pilot count.
- A3 — Unpermitted audience: no identifying bookings/earnings/evidence.

**Postconditions:** Report has attributable definition/period and honest limits; no real pilot measurement is asserted here.

**Traceability:** BR-13, BR-14; [FR-ANALYTICS-001](../requirements/03-software-requirements-specification.md#fr-analytics-001--booking-measures), [FR-ANALYTICS-002](../requirements/03-software-requirements-specification.md#fr-analytics-002--conversion), [FR-ANALYTICS-003](../requirements/03-software-requirements-specification.md#fr-analytics-003--repeat-usage), [FR-ANALYTICS-004](../requirements/03-software-requirements-specification.md#fr-analytics-004--time-to-first-booking), [FR-ANALYTICS-005](../requirements/03-software-requirements-specification.md#fr-analytics-005--dispute-frequency), [FR-ANALYTICS-006](../requirements/03-software-requirements-specification.md#fr-analytics-006--aggregated-reporting), [FR-ANALYTICS-007](../requirements/03-software-requirements-specification.md#fr-analytics-007--demo-exclusion).  
**Rules:** [RULE-ANALYTICS-001](../requirements/04-business-rules.md#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-002](../requirements/04-business-rules.md#rule-analytics-002--demo-exclusion), [RULE-ANALYTICS-003](../requirements/04-business-rules.md#rule-analytics-003--aggregate-privacy), [RULE-ANALYTICS-004](../requirements/04-business-rules.md#rule-analytics-004--reporting-periods).  
**Decisions:** [DEC-006](../requirements/02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](../requirements/02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-051](../requirements/02-requirements-clarification.md#dec-051--localisation).

### UC-033 — Preserve and reconnect an offline draft

| Field | Specification |
|---|---|
| Primary / initiating actor | Same-account draft author |
| Affected / secondary participants | Browser/local-storage process; authoritative work/profile process after explicit submission |
| Goal | Recover permitted text preparation without creating offline business authority. |
| Scope / approval | CONDITIONAL PWA/offline inclusion; account isolation and sensitive-cache protection mandatory whenever local storage is used. |
| Preconditions | Approved offline feature matrix/storage policy and previously available eligible local content; no guaranteed browser durability. |
| Trigger | Connectivity is lost, draft is saved/reopened, or the owner reconnects. |
| Current implementation | NOT IMPLEMENTED draft/offline/reconnection lifecycle; responsive browser layout alone is not PWA evidence. |
| AS-IS evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; D-01 Sections 9/23/25 and AUD-012/015/017/020 |

**Main success flow**

1. Mark local/stale/offline state and preserve only eligible owner-scoped text.
2. Recover the eligible version after reopening within agreed retention/eviction limits.
3. On reconnection, reauthenticate/revalidate current terms/state before user-confirmed submission.
4. If versions conflict, preserve alternatives for the adopted explicit resolution.
5. Recover the authoritative outcome before replaying unknown-result requests.

**Alternatives and failures**

- A1 — Logout/account switch: apply approved cleanup; do not disclose another user's draft.
- A2 — Quota/eviction/expired draft: identify actual missing/incomplete recovery.
- A3 — Binding acceptance/payment/refund/verification/admin action: online required.
- A4 — Background sync unsupported: foreground/manual recovery; no automatic money processing.

**Postconditions:** Draft remains local/non-binding until a permitted authoritative result; conflicts and losses are visible.

**Traceability:** BR-01, BR-05, BR-06, BR-14; [FR-OFFLINE-001](../requirements/03-software-requirements-specification.md#fr-offline-001--owned-text-drafts), [FR-OFFLINE-002](../requirements/03-software-requirements-specification.md#fr-offline-002--draft-recovery), [FR-OFFLINE-003](../requirements/03-software-requirements-specification.md#fr-offline-003--reconnection-review), [FR-OFFLINE-004](../requirements/03-software-requirements-specification.md#fr-offline-004--conflict-handling), [FR-OFFLINE-005](../requirements/03-software-requirements-specification.md#fr-offline-005--explicit-authoritative-actions), [FR-OFFLINE-006](../requirements/03-software-requirements-specification.md#fr-offline-006--stale-public-content), [FR-OFFLINE-007](../requirements/03-software-requirements-specification.md#fr-offline-007--retry-state), [FR-OFFLINE-008](../requirements/03-software-requirements-specification.md#fr-offline-008--sensitive-storage-restriction), [FR-OFFLINE-009](../requirements/03-software-requirements-specification.md#fr-offline-009--background-support-fallback), [FR-PWA-006](../requirements/03-software-requirements-specification.md#fr-pwa-006--offline-fallback), [FR-PWA-007](../requirements/03-software-requirements-specification.md#fr-pwa-007--connectivity-indication), [FR-PWA-010](../requirements/03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup).  
**Rules:** [RULE-OFFLINE-001](../requirements/04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-002](../requirements/04-business-rules.md#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-003](../requirements/04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-004](../requirements/04-business-rules.md#rule-offline-004--conflict-preservation), [RULE-OFFLINE-005](../requirements/04-business-rules.md#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](../requirements/04-business-rules.md#rule-offline-006--sensitive-cache-exclusions).  
**Decisions:** [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](../requirements/02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](../requirements/02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](../requirements/02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

### UC-034 — Recover an interrupted media transfer

| Field | Specification |
|---|---|
| Primary / initiating actor | Owner uploading permitted media |
| Affected / secondary participants | Private storage/delivery process; intended recipient only after committed delivery |
| Goal | Know whether a transfer completed and recover without corrupted/duplicate delivered assets. |
| Scope / approval | Recovery/progress proposals and resumption/video/audio conditional; original integrity/privacy remain mandatory. |
| Preconditions | Owned permitted media and agreed type/size/quota/access/recovery conditions. |
| Trigger | Upload progresses, is cancelled/interrupted, or reopened for recovery. |
| Current implementation | PARTIALLY IMPLEMENTED originals/ordinary uploads; progress/resume/reopen/duplicate/complete cleanup target not established. |
| AS-IS evidence | `api/domains/vault/vault.ts:6-9,94-179`; `api/domains/creators/hub.ts:158-194,356-391`; `api/routes/bookings.mjs:174-210` |

**Main success flow**

1. Distinguish preparation/transferring/incomplete/completed status.
2. On interruption, retain only the partial material permitted by policy and show incomplete outcome.
3. If retry/resume is adopted, verify the intended operation/account/content and recover one completed original.
4. Publish/deliver only after the permitted complete result, retaining original integrity.

**Alternatives and failures**

- A1 — Unknown acknowledgement: recover status before creating another completed asset.
- A2 — Expired/foreign resume session: refuse and offer approved restart.
- A3 — Cancelled/abandoned upload: approved expiration/cleanup, no deletion of a distinct complete original.
- A4 — Unapproved video/audio/limit or insufficient storage: reject with applicable guidance.

**Postconditions:** Owner and permitted recipient see complete versus incomplete truthfully; no false delivery or ownership claim from matching bytes.

**Traceability:** BR-02, BR-05, BR-14; [FR-MEDIA-001](../requirements/03-software-requirements-specification.md#fr-media-001--format-and-limit-validation), [FR-MEDIA-002](../requirements/03-software-requirements-specification.md#fr-media-002--original-integrity), [FR-MEDIA-003](../requirements/03-software-requirements-specification.md#fr-media-003--data-light-previews), [FR-MEDIA-004](../requirements/03-software-requirements-specification.md#fr-media-004--upload-progress), [FR-MEDIA-005](../requirements/03-software-requirements-specification.md#fr-media-005--upload-cancellation), [FR-MEDIA-006](../requirements/03-software-requirements-specification.md#fr-media-006--interrupted-upload-recovery), [FR-MEDIA-007](../requirements/03-software-requirements-specification.md#fr-media-007--resumable-transfer), [FR-MEDIA-008](../requirements/03-software-requirements-specification.md#fr-media-008--duplicate-media-operation), [FR-MEDIA-009](../requirements/03-software-requirements-specification.md#fr-media-009--deletion-propagation), [FR-MEDIA-010](../requirements/03-software-requirements-specification.md#fr-media-010--videoaudio-eligibility).  
**Rules:** [RULE-MEDIA-001](../requirements/04-business-rules.md#rule-media-001--formats-and-quotas), [RULE-MEDIA-002](../requirements/04-business-rules.md#rule-media-002--ownerpublic-permissions), [RULE-MEDIA-003](../requirements/04-business-rules.md#rule-media-003--upload-recovery), [RULE-MEDIA-004](../requirements/04-business-rules.md#rule-media-004--incomplete-upload-lifecycle), [RULE-MEDIA-005](../requirements/04-business-rules.md#rule-media-005--derivative-deletion-propagation), [RULE-MEDIA-006](../requirements/04-business-rules.md#rule-media-006--videoaudio-scope).  
**Decisions:** [DEC-007](../requirements/02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-011](../requirements/02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

### UC-035 — Install or update the proposed web application

| Field | Specification |
|---|---|
| Primary / initiating actor | User choosing installation/update activation |
| Affected / secondary participants | Supported browser/OS and app-update process; draft owner |
| Goal | If included, obtain supported installed/update behaviour without losing unsent work or breaking normal-browser access. |
| Scope / approval | PROPOSED PWA under DEC-038; no native app scope. Worker/cache implementation remains later design. |
| Preconditions | Adopted scope/device matrix/update policy; supported installation/worker capability and approved eligible storage. |
| Trigger | User installs/launches, an update is detected, or user activates it. |
| Current implementation | NOT IMPLEMENTED installed/service-worker/update lifecycle; no universal browser support or real-device result verified. |
| AS-IS evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; D-01 Sections 9/23/25 and AUD-012/015/017/020 |

**Main success flow**

1. Expose supported app identity/installation and retain standard browser access.
2. Identify available update and active/waiting version context without silently forcing a user transaction.
3. Check permitted draft/pending-operation recovery and compatibility before chosen activation.
4. After activation, show actual version/outcome and recover eligible owner work under policy.
5. Use agreed expiry/invalidation guidance for stale public content and tabs.

**Alternatives and failures**

- A1 — Unsupported install/background/push: accurate degradation.
- A2 — Failed update/offline first-ever launch: fallback, no success claim.
- A3 — Incompatible/stale version or conflicting draft: explicit recovery/review, no silent replay/overwrite.
- A4 — Storage evicted or another account signs in: respect actual loss/cleanup and privacy.

**Postconditions:** Installed/update state is honest and owner work is protected within agreed limits; no architecture/tooling selected.

**Traceability:** BR-01, BR-14; [FR-PWA-001](../requirements/03-software-requirements-specification.md#fr-pwa-001--installability), [FR-PWA-002](../requirements/03-software-requirements-specification.md#fr-pwa-002--install-metadata-and-icons), [FR-PWA-003](../requirements/03-software-requirements-specification.md#fr-pwa-003--standalone-launch), [FR-PWA-004](../requirements/03-software-requirements-specification.md#fr-pwa-004--application-update-detection), [FR-PWA-005](../requirements/03-software-requirements-specification.md#fr-pwa-005--user-controlled-activation), [FR-PWA-006](../requirements/03-software-requirements-specification.md#fr-pwa-006--offline-fallback), [FR-PWA-008](../requirements/03-software-requirements-specification.md#fr-pwa-008--cache-lifecycle), [FR-PWA-009](../requirements/03-software-requirements-specification.md#fr-pwa-009--compatibility-and-degradation), [FR-PWA-010](../requirements/03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup), [NFR-COMPAT-001](../requirements/03-software-requirements-specification.md#nfr-compat-001--supported-client-capability-matrix).  
**Rules:** [RULE-OFFLINE-001](../requirements/04-business-rules.md#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-003](../requirements/04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-005](../requirements/04-business-rules.md#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](../requirements/04-business-rules.md#rule-offline-006--sensitive-cache-exclusions).  
**Decisions:** [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](../requirements/02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](../requirements/02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](../requirements/02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-049](../requirements/02-requirements-clarification.md#dec-049--release-and-versioning-strategy).

## 4. Cross-cutting exceptions and verification

| Concern | Required analytical treatment / cases |
|---|---|
| Ownership and membership | UC-003–009/012–020/024/027–030 deny unrelated actor/resource/business/case actions; global/multiple roles do not union unrelated privileges |
| Concurrency and lost acknowledgements | UC-012–017/021/022/025/033/034 preserve one authoritative logical effect and recover unknown outcomes before resubmission |
| Immutable meaning | UC-009/013/014/019/020/029 preserve accepted agreement and delivery/financial provenance; exact content DEC-028 pending |
| No silent money claims | UC-014/020–026/029 distinguish work, sandbox, party report, approval, execution, failure and genuine eligibility |
| Unsuccessful work | UC-015–018/020/024–027 cover required BR-08 outcomes independently of dashboard minimum |
| Information lifecycle | UC-004–008/027/029/033–035 distinguish private/public, retained/deleted/pending copies and shared-device limits |
| Measurement and physical acceptance | D-03 ACs/NFRs supply future verification methods; device/workload/threshold approval and execution evidence remain outstanding |

Future QA derives cases from each main step/alternative and the linked D-03 acceptance IDs, recording decision parameters and test context. A use-case specification is not a passing test or final endpoint contract.

## 5. Review status and handoffs

Thirty-five goal-level cases cover the material confirmed/proposed/conditional areas without creating new FR/RULE/DEC identifiers. Specific authorisation, window, refund, commission, media/offline and recipient definitions remain D-02 dependencies; the cases do not answer them. The optional job/Studio/direct-record/PWA scope is explicit, BR-06 sandbox remains mandatory, BR-09/10/13 elevations remain unconfirmed, and BR-14 privacy/BR-08 resolution survive scope decisions.

Relevant product, Integration, Frontend, Data, QA and Cloud leads must walk through selected cases and record actual review outcomes. No stakeholder walkthrough, diagram rendering, runtime or provider verification was performed. Formal UML DG-11 and policy-confirmed administrative minimum remain open; Phase 4 is not begun.
