# Rebook — Business Rules Specification

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Identifier / version | D-04 / 0.2 |
| System Designer / workstream | Tlhompho Ratlhogo / System Design |
| Created (Africa/Johannesburg) | 15 December 2026 |
| Last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Business Rule Confirmation |
| Sources | [D-03 SRS](03-software-requirements-specification.md) v0.2; [D-02](02-requirements-clarification.md) v0.1; [D-01](../audits/01-existing-system-audit.md) corrected v0.1; [roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.4 baseline, synchronised to v0.5 after refinement |
| Repository / branch / commit | `rebook` / `docs/system-design` / `ec8e696a9e67a5add500f6d59df27248e3cad8f2` |
| Review status | v0.2 follows the initial independent document-quality review; this refinement self-checked, with formal business/privacy/technical acceptance pending |
| Approved technology boundary | PostgreSQL target engine only, confirmation 15 December 2026 through System Designer; current SQLite unchanged |

## Table of Contents

1. [Introduction](#1-introduction)
2. [Purpose and Scope](#2-purpose-and-scope)
3. [Business Rule Authority and Classification](#3-business-rule-authority-and-classification)
4. [Definitions and Terminology](#4-definitions-and-terminology)
5. [Actors, Roles and Permissions](#5-actors-roles-and-permissions)
6. [Account and Authentication Rules](#6-account-and-authentication-rules)
7. [Identity and Business Verification Rules](#7-identity-and-business-verification-rules)
8. [Vault and Asset Ownership Rules](#8-vault-and-asset-ownership-rules)
9. [Creator Profile and Service Rules](#9-creator-profile-and-service-rules)
10. [Discovery and Matching Rules](#10-discovery-and-matching-rules)
11. [Studio AI Rules](#11-studio-ai-rules)
12. [Job Posting and Application Rules](#12-job-posting-and-application-rules)
13. [Booking and Agreement Rules](#13-booking-and-agreement-rules)
14. [Delivery, Approval and Revision Rules](#14-delivery-approval-and-revision-rules)
15. [Payment and Financial Recording Rules](#15-payment-and-financial-recording-rules)
16. [Commission and Monetary Calculation Rules](#16-commission-and-monetary-calculation-rules)
17. [Cancellation, Expiration and No-show Rules](#17-cancellation-expiration-and-no-show-rules)
18. [Refund Rules](#18-refund-rules)
19. [Dispute Resolution Rules](#19-dispute-resolution-rules)
20. [Reviews and Reputation Rules](#20-reviews-and-reputation-rules)
21. [Earnings and Export Rules](#21-earnings-and-export-rules)
22. [Notification Rules](#22-notification-rules)
23. [Administration and Moderation Rules](#23-administration-and-moderation-rules)
24. [Privacy and Personal Information Rules](#24-privacy-and-personal-information-rules)
25. [PWA and Offline Rules](#25-pwa-and-offline-rules)
26. [Media Management Rules](#26-media-management-rules)
27. [Localisation Rules](#27-localisation-rules)
28. [Pilot Analytics Rules](#28-pilot-analytics-rules)
29. [Business Decision Tables](#29-business-decision-tables)
30. [Rule Exceptions and Escalation](#30-rule-exceptions-and-escalation)
31. [Outstanding Policy Decisions](#31-outstanding-policy-decisions)
32. [Business Rule Traceability Matrix](#32-business-rule-traceability-matrix)
33. [Review and Change Control](#33-review-and-change-control)

- [Appendix A — Business Rule Index](#appendix-a--business-rule-index)
- [Appendix B — Decision Dependency Index](#appendix-b--decision-dependency-index)
- [Appendix C — Financial Calculation Examples](#appendix-c--financial-calculation-examples)
- [Appendix D — Source References and Validation Summary](#appendix-d--source-references-and-validation-summary)

## 1. Introduction

D-04 states business conditions, permissions, calculations and policy constraints governing the capabilities in D-03. It is authored after the first SRS draft using preplanned stable rule IDs. A capability is not duplicated here as another full requirement.

Every rule is classified independently of current code and priority. Conditional/proposed content remains non-binding until approved. This draft does not establish final policies, implementation or pilot readiness.

## 2. Purpose and Scope

The pilot remains one Johannesburg township, initially tens of creatives/businesses, with approximately 11 part-time students/nine workstreams and near-zero budget. Original BR-01–BR-14 and milestones remain unchanged: Iteration 0 11 January 2027, Gate 1 24 January 2027, Gate 2 21 March 2027; PM confirms iteration/assessment weeks.

Rules include actual prototype context, confirmed constraints and pending alternatives. Public jobs/Studio/standalone Vault/PWA/offline/direct records/media support retain scope decisions. Academy/native/multiple-township/live platform payments are excluded; campaign/cashier and mentorship are not currently required. No existing functionality is deleted or newly activated.

## 3. Business Rule Authority and Classification

| Dimension | Meaning |
|---|---|
| CONFIRMED | Existing BR, explicit confirmation or supplied project constraint/principle; never confirmed merely because coded |
| PROPOSED | System Designer recommendation; does not become binding from inclusion here |
| CONDITIONAL | Applies only after cited scope/eligibility/policy decision |
| DEFERRED / SUPERSEDED | Reserved for explicit exclusion or confirmed replacement, not an invented response |
| Current implementation | Static IMPLEMENTED/PARTIALLY IMPLEMENTED/SIMULATED/INTERFACE ONLY/DOCUMENTED ONLY/NOT IMPLEMENTED/NOT VERIFIED; no executed pass |
| Priority | Original BR MoSCoW priorities are in D-03; BR-09/10/13 elevations unconfirmed. Rule approval and business priority are separate |
| Decision authority | D-02 roles/process; only DEC-044 engine selection approved. No named original approver/meeting mechanism invented |
| “Shall” / obligations | Confirmed constraints apply at stated scope; proposed/conditional obligations apply only if adopted. Linking a policy to a confirmed capability does not approve its parameters |

Source hierarchy: confirmed BR/project decisions, D-02, roadmap identifiers, D-01/current code for AS-IS, [PRODUCT](../../../PRODUCT.md)/[README](../../../README.md) for product context and [DESIGN](../../../DESIGN.md) for presentation. Existing code does not settle target policy. D-03 Section 24 reconciles known conflicts and preserves unresolved authority.


### 3.1 Shared applicability, exceptions and verification conventions

| Approval | Applicability | Meaning |
|---|---|---|
| CONFIRMED | Original BR / agreed project constraint | Retain its original priority and scope; no new provider or business policy is approved |
| CONFIRMED | Within an enabled capability | Truth, ownership, privacy and effect-integrity rules cannot be bypassed when the capability operates; fingerprint meaning/direct-payment labels do not approve exposing those features |
| CONDITIONAL | Pending policy/scope | Only the behaviour approved through the cited DEC applies; unknown eligibility/amount/window parameters remain unresolved |
| PROPOSED | Recommendation | Required outcome describes the result if adopted; it is not evidence of agreement or implementation |
| DEFERRED | Explicit exclusion | Existing code may remain; no deletion or new approval is implied |

**Exceptions:** only an explicit authorised outcome under the rule's Related decisions may create an exception; none is inferred from a public identifier, global role, demo account or review note. D-03's priority/provenance ledger controls derived requirement priority, separately from rule approval. BR-08/14 remain mandatory irrespective of BR-09/10 priority decisions.

**Verification:** each rule is evaluated against its specific trigger, responsible actor, Required outcome and Violation handling using the linked D-03 criteria. Account/role/trust rules use proof and permission fixtures; asset/media rules compare bytes, audience and lifecycle results; booking/delivery/job rules compare participant/version/state/history outcomes; financial/refund/earnings rules use arithmetic, replay and evidence reconciliation; privacy/offline rules use subject/account/copy/conflict fixtures; notification/admin/analytics rules inspect purpose-bound event, audit and aggregate outputs. Inspection or manual demonstration is used where automation is unsuitable. Methods are prospective; no test result is implied.

“Current implementation” is a static AS-IS classification supported by the listed evidence. A rule can be CONFIRMED within an optional capability while that feature's inclusion remains pending. Exact target settings and independent review are not inferred from existing code.

## 4. Definitions and Terminology

| Term | Business meaning |
|---|---|
| Original BR / RULE | BR-01–BR-14 business requirement / distinct RULE-domain-sequence condition; no new original BR is introduced |
| Accepted agreement | Identified accepted version of work/price/rights, not a pointer that silently follows current service edits |
| Completed / paid | Work outcome / independently attributable payment evidence under approved model; neither implies the other |
| Sandbox / simulation / direct record | Required non-live provider-like demonstration / existing local arithmetic/flag / conditional report of outside money |
| Approval / timeout | Explicit authorised work/payment decision / deadline event; silence does not auto-approve release in this draft |
| Identity / quality | Identity/trading assurance / creative quality; not interchangeable |
| Private original / derivative | Creator-owned source / separately permitted public copy |
| Local draft | Non-binding preparation; not booking acceptance, payment, identity or administrative confirmation |
| TBC | Unknown approved parameter; reference DEC rather than invent a default |
| Decision table | Illustration of combinations of rule conditions, not a new DEC outcome or final state machine |

## 5. Actors, Roles and Permissions

[D-03 Section 7](03-software-requirements-specification.md#7-stakeholders-and-user-classes) and [Section 12](03-software-requirements-specification.md#12-actor-and-permission-requirements) contain the actor inventory and operation-specific responsibility matrix. Each rule states its own applicable actors: an affected party/provider has no decision power merely by appearing in the workflow. Current context distinguishes global creator/client/manager/cashier/learner/admin roles; business-specific memberships; configured creator-publication reviewers; instructor grants and booking-assigned mentors. A business account is not a separate universal role; instructor/mentor are capabilities, not global roles.

| Boundary | Rule interpretation |
|---|---|
| Owner and participant | Private access requires ownership or explicit approved purpose; a public ID is insufficient |
| Business membership | Manager/cashier labels never grant another business's resources |
| Admin/reviewer/support | Explicit grants/provisioning and review authority pending DEC-013/027/037; no blanket private access |
| Multiple roles | Each resource/membership/lifecycle condition survives role combinations |
| Cashier/mentor | Existing conditional context, not normal required pilot flow |
| Learner/instructor | Academy explicitly excluded; no new pilot functionality inferred |
| Provider/process | Scoped technical actor, not human consent or financial decision authority |

## 6. Account and Authentication Rules

Registration/contact/recovery and target grant details remain DEC-010/021/022/026/037. Current email/Google/session code is evidence, not approval of method/age/expiry defaults.

### RULE-AUTH-001 — Registration eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Registration eligibility parameters are conditional on approved cohort and contact policies; current SA-adult/manual checks do not by themselves approve pilot age or document policy. |
| Category / approval | AUTH / CONDITIONAL |
| Applicable actors | Applicant initiates; eligibility/authentication process evaluates; authorised support handles only its granted exceptions. |
| Trigger / preconditions | Registration or eligibility-restricted access is requested; cohort/contact rules must have an approved value. |
| Required outcome | Only applicants meeting the approved cohort/contact eligibility may obtain the corresponding account capability; pending proof remains distinguishable from approval. |
| Violation handling | Refuse the ineligible capability and identify the pending condition without granting a different account's identity. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-AUTH-001](03-software-requirements-specification.md#fr-auth-001--phone-registration), [FR-AUTH-004](03-software-requirements-specification.md#fr-auth-004--email-registration-option)–[FR-AUTH-005](03-software-requirements-specification.md#fr-auth-005--google-authentication-option), [FR-AUTH-012](03-software-requirements-specification.md#fr-auth-012--registration-restrictions) |
| Related decisions | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-01; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002 |

### RULE-AUTH-002 — Verification challenge validity

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A contact may be marked verified only after a matching, unused, unexpired challenge is accepted within its permitted attempts; challenge lifetime/attempt limits require approved settings. |
| Category / approval | AUTH / CONFIRMED |
| Applicable actors | Subject submits proof; authentication process validates; messaging provider delivers but does not verify identity. |
| Trigger / preconditions | A subject submits a contact code; matching subject/contact, expiry, consumption and attempt policy are evaluated. |
| Required outcome | Only the intended contact becomes verified after valid subject-bound proof; invalid, expired or reused challenges leave it unverified. |
| Violation handling | Reject the failing proof and retain the contact's unverified state; fresh proof follows the approved issuance policy. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-CONTACT-001](03-software-requirements-specification.md#dr-contact-001--contact-verification-information); [FR-AUTH-002](03-software-requirements-specification.md#fr-auth-002--contact-challenge-issue)–[FR-AUTH-003](03-software-requirements-specification.md#fr-auth-003--contact-verification), [FR-AUTH-013](03-software-requirements-specification.md#fr-auth-013--verification-delivery-failure); [FR-NOTIFY-002](03-software-requirements-specification.md#fr-notify-002--contact-verification-notification) |
| Related decisions | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-01; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

### RULE-AUTH-003 — Session validity

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Access using a missing, expired or revoked session is rejected; duration/renewal/revoke-all policy remains to be confirmed and the current seven-day duration is AS-IS only. |
| Category / approval | AUTH / PROPOSED |
| Applicable actors | Holder signs in/out; system enforces validity; separately granted operator may revoke within scope. |
| Trigger / preconditions | Sign-in, protected access, logout, expiry or authorised revocation; the applicable session policy is evaluated. |
| Required outcome | A missing, expired or revoked session cannot retrieve protected data or perform a protected action; revocation does not remove unrelated permissions from another account. |
| Violation handling | Require valid authentication and leave the denied protected operation uncommitted. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-ACCOUNT-003](03-software-requirements-specification.md#fr-account-003--session-revocation); [FR-AUTH-006](03-software-requirements-specification.md#fr-auth-006--login), [FR-AUTH-008](03-software-requirements-specification.md#fr-auth-008--session-expiry); [NFR-SEC-003](03-software-requirements-specification.md#nfr-sec-003--credentialsession-protection) |
| Related decisions | [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; `api/routes/auth.mjs:76-93`; `api/domains/accounts/accounts.ts:225-239`; audit Section 14 |

### RULE-AUTH-004 — Recovery assurance

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Recovery and contact replacement require the approved assurance procedure and do not silently merge unrelated identities. |
| Category / approval | AUTH / CONDITIONAL |
| Applicable actors | Claimant/owner initiates; approved proof processor or granted recovery operator evaluates. |
| Trigger / preconditions | A claimant starts/completes recovery or replaces contact; approved proof and representation policy DEC-037 applies. |
| Required outcome | Recovery/contact replacement affects only the proved intended account and contact; it creates no unproved account merge. |
| Violation handling | Retain existing access/contact state on insufficient proof; expose the approved retry/support route. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-ACCOUNT-002](03-software-requirements-specification.md#fr-account-002--contact-replacement)–[FR-ACCOUNT-003](03-software-requirements-specification.md#fr-account-003--session-revocation); [FR-AUTH-010](03-software-requirements-specification.md#fr-auth-010--recovery-request)–[FR-AUTH-011](03-software-requirements-specification.md#fr-auth-011--recovery-completion) |
| Related decisions | [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-01, BR-14; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; `api/routes/auth.mjs:76-93`; `api/domains/accounts/accounts.ts:225-239`; audit Section 14 |

### RULE-AUTH-005 — Duplicate registration

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Registration uses a documented identity-uniqueness policy and reports conflicts without revealing unrelated private account data; phone uniqueness/linked-method rules remain pending. |
| Category / approval | AUTH / CONDITIONAL |
| Applicable actors | Applicant requests registration/linking; identity process evaluates; existing holder is affected. |
| Trigger / preconditions | Registration or optional identity-method linking encounters a matching existing identity; uniqueness policy remains DEC-037. |
| Required outcome | A repeated/conflicting identity produces the approved conflict/linking outcome without a second unintended account or private disclosure. |
| Violation handling | Do not merge or reveal private account information based solely on an unverified matching field. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-ACCOUNT-001](03-software-requirements-specification.md#dr-account-001--account-information); [FR-AUTH-009](03-software-requirements-specification.md#fr-auth-009--duplicate-account-conflicts) |
| Related decisions | [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-01, BR-14; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002 |

### RULE-ROLE-001 — Resource ownership

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Private records and assets are accessible only to the owner or an explicitly authorised purpose-bound participant; possessing a public identifier is insufficient. |
| Category / approval | ROLE / CONFIRMED |
| Applicable actors | Requesting owner/participant initiates; system checks the specific resource; unrelated users are denied. |
| Trigger / preconditions | Private account, asset, booking, export or evidence access is requested; current ownership/participant/grant is checked. |
| Required outcome | Only an owner or explicitly purpose-authorised participant receives the permitted private content/action; public references confer no private authority. |
| Violation handling | Refuse content/action outside the relationship and retain the authorised record unchanged. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-ACCOUNT-001](03-software-requirements-specification.md#fr-account-001--account-details), [FR-ACCOUNT-004](03-software-requirements-specification.md#fr-account-004--access-restriction-notice); [FR-AUTH-006](03-software-requirements-specification.md#fr-auth-006--login)–[FR-AUTH-007](03-software-requirements-specification.md#fr-auth-007--logout), [FR-AUTH-009](03-software-requirements-specification.md#fr-auth-009--duplicate-account-conflicts); [FR-BOOK-018](03-software-requirements-specification.md#fr-book-018--action-permissions); [FR-HUB-001](03-software-requirements-specification.md#fr-hub-001--profile-creation)–[FR-HUB-002](03-software-requirements-specification.md#fr-hub-002--profile-editing); [FR-SERVICE-001](03-software-requirements-specification.md#fr-service-001--service-creation); [FR-VAULT-001](03-software-requirements-specification.md#fr-vault-001--private-upload); [NFR-SEC-001](03-software-requirements-specification.md#nfr-sec-001--private-authentication-boundary)–[NFR-SEC-002](03-software-requirements-specification.md#nfr-sec-002--business-and-grant-least-privilege) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; `api/routes/auth.mjs:76-93`; `api/domains/accounts/accounts.ts:225-239`; audit Section 14 |

### RULE-ROLE-002 — Business membership

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A business action requires the appropriate membership in that specific business; exact target grant/provisioning policy remains conditional. |
| Category / approval | ROLE / CONDITIONAL |
| Applicable actors | Business manager initiates; membership process evaluates; business participants are affected. |
| Trigger / preconditions | Business brief/job/booking/review action is requested or membership is revoked; target business is identified. |
| Required outcome | A manager can act for the specific business represented by their current membership, and not for another business with the same global role. |
| Violation handling | Refuse a cross-business action without changing either business's private records. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-MEMBER-001](03-software-requirements-specification.md#dr-member-001--business-memberships); [FR-BOOK-018](03-software-requirements-specification.md#fr-book-018--action-permissions); [FR-TRUST-002](03-software-requirements-specification.md#fr-trust-002--business-manager-assurance) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-05, BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-ROLE-003 — Privileged capability grants

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Administrative, identity-review and publication-review capabilities require explicit approved grants; they are not implied by creator, manager or a demo account. |
| Category / approval | ROLE / CONDITIONAL |
| Applicable actors | Granted operator/reviewer initiates; authorisation process evaluates; case subjects are affected. |
| Trigger / preconditions | A privileged read, allocation or decision is requested; its grant type/resource scope must match. |
| Required outcome | Each identity, publication, administrative or dispute-review action uses its distinct current case/function grant; no cross-purpose authority is inferred. |
| Violation handling | Refuse an ungranted action; do not disclose case evidence or create a staff grant from the request. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-ROLE-001](03-software-requirements-specification.md#dr-role-001--roles-and-grants); [FR-ADMIN-001](03-software-requirements-specification.md#fr-admin-001--verification-queue), [FR-ADMIN-006](03-software-requirements-specification.md#fr-admin-006--reviewer-assignment); [FR-DISPUTE-004](03-software-requirements-specification.md#fr-dispute-004--review-assignment); [NFR-SEC-004](03-software-requirements-specification.md#nfr-sec-004--administrative-mfa) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-10, BR-14; D-02 cited records |
| Current source evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain; `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009 |

### RULE-ROLE-004 — Multiple roles preserve scope

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Combining roles or memberships must not bypass resource ownership, another business's boundaries or lifecycle preconditions. |
| Category / approval | ROLE / CONFIRMED |
| Applicable actors | Multi-role account initiates; system evaluates the particular operation rather than unioning unrelated privileges. |
| Trigger / preconditions | An account with multiple roles/memberships requests a protected action; all operation-specific relationships remain required. |
| Required outcome | Holding several roles does not expand an operation beyond its resource, business, participant and lifecycle conditions. |
| Violation handling | Deny the unmet condition even where another role would permit a different operation. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [NFR-SEC-001](03-software-requirements-specification.md#nfr-sec-001--private-authentication-boundary)–[NFR-SEC-002](03-software-requirements-specification.md#nfr-sec-002--business-and-grant-least-privilege) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

## 7. Identity and Business Verification Rules

Manual ID/selfie/CIPC review is AS-IS. Desired outcome-only no-document handling and BR-09 elevation remain unconfirmed. BR-14 minimisation/access/lifecycle remains mandatory independently.

### RULE-TRUST-001 — Verification capability

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Identity verification shall produce an attributable outcome for the eligible subject; the assurance model/provider and evidence fields remain decision-dependent. |
| Category / approval | TRUST / CONFIRMED |
| Applicable actors | Applicant initiates; selected identity/business review process records outcome; subject reads its permitted status. |
| Trigger / preconditions | Identity or business-assurance initiation/status is requested under the selected model; exact route remains DEC-003/021. |
| Required outcome | The eligible subject receives an attributable verification case/outcome with its assurance type; contact verification alone cannot set identity approval. |
| Violation handling | Keep incomplete/unknown assurance unverified and show the required next step rather than an invented approval. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-TRUST-001](03-software-requirements-specification.md#dr-trust-001--verification-outcomes); [FR-TRUST-001](03-software-requirements-specification.md#fr-trust-001--verification-initiation)–[FR-TRUST-002](03-software-requirements-specification.md#fr-trust-002--business-manager-assurance), [FR-TRUST-005](03-software-requirements-specification.md#fr-trust-005--verification-status) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority) |
| Source authority | BR-09; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-002 — Identity is not quality

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | An identity or trading-activity outcome must not be presented as verification of creative quality, authorship or a money-back guarantee. |
| Category / approval | TRUST / CONFIRMED |
| Applicable actors | System presents evidence; applicant/creator and viewer are affected; reviewer assesses only the granted assurance purpose. |
| Trigger / preconditions | An assurance status, badge, recommendation or statement is displayed/exported. |
| Required outcome | Displayed identity/trading assurance states what was checked and does not certify talent, authorship or refunds. |
| Violation handling | Remove/correct an unsupported assurance claim while retaining the actual recorded verification outcome. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-TRUST-001](03-software-requirements-specification.md#dr-trust-001--verification-outcomes); [FR-TRUST-005](03-software-requirements-specification.md#fr-trust-005--verification-status) |
| Related decisions | [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-09, BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-003 — No document storage objective

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The proposed identity approach retains only necessary outcome/reference data rather than identity documents; temporary transit, provider copies and exceptions need confirmation. |
| Category / approval | TRUST / PROPOSED |
| Applicable actors | Applicant/provider exchange proof; granted assurance/privacy process controls the result. |
| Trigger / preconditions | Verification inputs/results are received under DEC-003/004 and an approved minimisation/retention arrangement. |
| Required outcome | If the no-document route is selected, Rebook's normal retained record contains only approved outcome/reference data; any transit/exception requires separate review. |
| Violation handling | Do not silently retain unsolicited identity images; follow the approved rejection/minimisation exception route. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-TRUST-002](03-software-requirements-specification.md#dr-trust-002--conditional-verification-evidence); [FR-TRUST-010](03-software-requirements-specification.md#fr-trust-010--outcome-only-identity-option) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-09, BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-004 — Pending evidence lifecycle

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Any collected verification evidence must have controlled access and a defined pending/withdrawn/reviewed lifecycle; no perpetual pending retention is approved by this draft. |
| Category / approval | TRUST / CONFIRMED |
| Applicable actors | Applicant supplies evidence; purpose-granted reviewer reads; privacy/retention process controls copies. |
| Trigger / preconditions | Evidence arrives or its case is withdrawn/decided/expires; approved per-category lifecycle applies. |
| Required outcome | Collected evidence remains case-private and follows the approved pending, withdrawal, decision and cleanup lifecycle; failure is visible to its steward. |
| Violation handling | Refuse unrelated access and report incomplete cleanup instead of indefinite unaccounted pending retention. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-TRUST-002](03-software-requirements-specification.md#dr-trust-002--conditional-verification-evidence); [FR-TRUST-009](03-software-requirements-specification.md#fr-trust-009--pending-evidence-handling) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-005 — Informal business evidence

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A trading-activity/management-authority verification route for informal businesses applies only if approved; it must not be labelled CIPC registration. |
| Category / approval | TRUST / CONDITIONAL |
| Applicable actors | Business representative initiates; business reviewer evaluates; business members are affected. |
| Trigger / preconditions | An informal representative submits evidence; DEC-021 eligibility/evidence criteria must be approved. |
| Required outcome | An adopted informal-business route may confirm trading/representation without labelling the business CIPC-registered. |
| Violation handling | Keep insufficient evidence incomplete/rejected and do not fabricate formal-registration status. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-BUSINESS-001](03-software-requirements-specification.md#dr-business-001--business-representation); [FR-TRUST-011](03-software-requirements-specification.md#fr-trust-011--informal-business-route) |
| Related decisions | [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-09, BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-006 — Verification decisions and resubmission

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Approval, rejection reasons, incomplete submissions, resubmission and any expiry are governed by the approved verification policy and authorised non-conflicted reviewer. |
| Category / approval | TRUST / CONDITIONAL |
| Applicable actors | Applicant submits/resubmits; identity reviewer decides identity cases, business reviewer business cases, or adopted provider process supplies outcome. |
| Trigger / preconditions | Identity/business application submission, review, rejection, resubmission or approved expiry; case type and current review authority are checked. |
| Required outcome | Only the authorised case process records approval/rejection; incomplete/resubmitted cases retain the correct pending state and attempt history. |
| Violation handling | Refuse a wrong-case reviewer; identify missing evidence and retain prior decisions when a new attempt is allowed. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-ADMIN-001](03-software-requirements-specification.md#fr-admin-001--verification-queue); [FR-TRUST-003](03-software-requirements-specification.md#fr-trust-003--business-verification)–[FR-TRUST-004](03-software-requirements-specification.md#fr-trust-004--verification-submission), [FR-TRUST-006](03-software-requirements-specification.md#fr-trust-006--verification-approval)–[FR-TRUST-008](03-software-requirements-specification.md#fr-trust-008--resubmission) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-09, BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/routes/auth.mjs:76-93`; `api/domains/accounts/accounts.ts:225-239`; audit Section 14; `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005 |

### RULE-TRUST-007 — Publication trust gate

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The identity/contact/publication review gates applying to a creator or service are those explicitly approved for the pilot, not automatically every prototype gate. |
| Category / approval | TRUST / CONDITIONAL |
| Applicable actors | Creator requests publication; trust/publication process checks gates; a publication reviewer acts only if separately granted. |
| Trigger / preconditions | Creator/service publication or eligibility recheck occurs; DEC-003/004/027 gates remain pending parameters. |
| Required outcome | Only creators/services satisfying the gates actually approved for the pilot become publicly bookable; identity status is not publication consent. |
| Violation handling | Leave publication unavailable when a required gate is unmet; state that gate without implying a quality verdict. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-SERVICE-003](03-software-requirements-specification.md#fr-service-003--service-publication) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-09; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016 |

## 8. Vault and Asset Ownership Rules

Standalone Vault scope is separate from required shared originals/consent/delivery/export dependencies. A fingerprint proves bytes, not authorship.

### RULE-VAULT-001 — Original ownership

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Asset ownership remains attached to its creator/authorised uploader; publishing or delivering a copy does not transfer ownership of a private original by default. |
| Category / approval | VAULT / CONFIRMED |
| Applicable actors | Creator/original owner supplies or permits use; system records ownership; recipients do not gain owner controls. |
| Trigger / preconditions | Original upload, portfolio association, publication or delivery is processed; ownership and purpose are identified. |
| Required outcome | The owned original remains associated with its authorised uploader; portfolio/delivery recipients gain only the permitted use/access to the copy. |
| Violation handling | Refuse an unowned/private source and do not reassign ownership from a copied link or matching bytes. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-MEDIA-001](03-software-requirements-specification.md#dr-media-001--private-originals); [FR-HUB-003](03-software-requirements-specification.md#fr-hub-003--portfolio-management); [FR-VAULT-001](03-software-requirements-specification.md#fr-vault-001--private-upload) |
| Related decisions | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion) |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020; `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9 |

### RULE-VAULT-002 — Original integrity

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Original bytes are preserved separately from public transformations, with integrity evidence that can be checked when downloaded/exported. |
| Category / approval | VAULT / CONFIRMED |
| Applicable actors | Owner supplies/retrieves original; media processor transforms only the permitted derivative. |
| Trigger / preconditions | An original is saved, transformed into a derivative, downloaded or exported. |
| Required outcome | An owner's retrieved original remains byte-identical after public-preview processing; transformation failure cannot overwrite it. |
| Violation handling | Retain the original on transformation failure and identify any failed derivative instead of replacing source bytes. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-MEDIA-001](03-software-requirements-specification.md#dr-media-001--private-originals); [FR-HUB-005](03-software-requirements-specification.md#fr-hub-005--public-derivative); [FR-MEDIA-002](03-software-requirements-specification.md#fr-media-002--original-integrity); [FR-VAULT-002](03-software-requirements-specification.md#fr-vault-002--original-preservation) |
| Related decisions | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits) |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020; `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9 |

### RULE-VAULT-003 — Portable owned records

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Creators retain an authorised means to access/download/export their owned originals and records even when standalone Vault UI is excluded; export limits/formats remain subject to review. |
| Category / approval | VAULT / CONFIRMED |
| Applicable actors | Asset owner initiates; export/storage process returns owned records only. |
| Trigger / preconditions | Owner requests download/export; source records/files and approved export scope are evaluated. |
| Required outcome | The creator can retrieve/export their permitted originals and metadata through an authorised portable route even if the standalone Vault UI is excluded. |
| Violation handling | Deny unrelated access and disclose missing/incomplete export contents rather than claiming a complete archive. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-VAULT-003](03-software-requirements-specification.md#fr-vault-003--owned-download)–[FR-VAULT-004](03-software-requirements-specification.md#fr-vault-004--asset-export) |
| Related decisions | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-11, BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020 |

### RULE-VAULT-004 — Deletion and retained records

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Deleting assets, withdrawals and retained agreement/evidence references follow the approved lifecycle; neither silent orphaning nor indefinite retention is an approved default. |
| Category / approval | VAULT / CONDITIONAL |
| Applicable actors | Owner/privacy operator initiates within authority; storage/record stewards execute authorised cleanup. |
| Trigger / preconditions | Owner requests deletion or a retention trigger fires; DEC-024 reference/copy exceptions apply. |
| Required outcome | Eligible deletion is applied under the approved lifecycle; retained references/copies have a stated reason and incomplete cleanup remains visible. |
| Violation handling | Do not silently orphan agreement evidence or claim total erasure where an eligible copy could not be removed. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-VAULT-006](03-software-requirements-specification.md#fr-vault-006--asset-deletion) |
| Related decisions | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020 |

### RULE-VAULT-005 — Fingerprint meaning

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A fingerprint indicates whether available file bytes match the recorded value; it does not prove authorship or legal ownership. This meaning is binding whenever shown; pilot exposure remains the proposed FR-VAULT-005 capability under DEC-007. |
| Category / approval | VAULT / CONFIRMED |
| Applicable actors | Owner requests comparison; integrity component compares bytes; permitted viewer receives only the scoped result. |
| Trigger / preconditions | An owner performs an integrity comparison or views/exports its result; pilot availability remains proposed DEC-007. |
| Required outcome | A comparison of available original bytes with the recorded fingerprint reports match or mismatch; neither result proves authorship or legal ownership. |
| Violation handling | Return no unsupported proof claim; missing source bytes yield unavailable/incomplete comparison rather than a false match. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-MEDIA-008](03-software-requirements-specification.md#fr-media-008--duplicate-media-operation); [FR-VAULT-005](03-software-requirements-specification.md#fr-vault-005--fingerprint-check) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020; `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9 |

## 9. Creator Profile and Service Rules

Public samples and human-priced services require the applicable permission/eligibility conditions. No service edit silently changes accepted work.

### RULE-HUB-001 — Publication consent

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Public use of a portfolio asset requires explicit permission appropriate to the work and depicted people; consent evidence is retained under the approved lifecycle. |
| Category / approval | HUB / CONFIRMED |
| Applicable actors | Creator/permission holder acts; publication process enforces; public viewers are affected. |
| Trigger / preconditions | Creator requests publication or withdraws an item's permission; asset and purpose are identified. |
| Required outcome | A public item has explicit attributable publication permission; withdrawal stops eligible public use under the approved copy lifecycle. |
| Violation handling | Keep an unconsented item private and do not treat identity approval as publication permission. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-PORTFOLIO-001](03-software-requirements-specification.md#dr-portfolio-001--portfolio-samples); [FR-HUB-004](03-software-requirements-specification.md#fr-hub-004--publication-permission), [FR-HUB-006](03-software-requirements-specification.md#fr-hub-006--unpublishing) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9 |

### RULE-HUB-002 — Public copy boundary

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Public profile/media responses must not disclose private originals, unpublished assets, identity documents or private internal asset metadata. |
| Category / approval | HUB / CONFIRMED |
| Applicable actors | Public visitor requests permitted content; system selects public fields/derivatives; owner is affected. |
| Trigger / preconditions | Public profile/sample or preview content is requested, generated or refreshed. |
| Required outcome | Public responses contain only permitted derivative/profile fields and none of the private originals, unpublished work or identity evidence. |
| Violation handling | Refuse private content and do not substitute an original when a public copy is missing. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-PORTFOLIO-001](03-software-requirements-specification.md#dr-portfolio-001--portfolio-samples); [DR-PROFILE-001](03-software-requirements-specification.md#dr-profile-001--creator-profile); [FR-HUB-005](03-software-requirements-specification.md#fr-hub-005--public-derivative), [FR-HUB-007](03-software-requirements-specification.md#fr-hub-007--public-profile-view); [FR-MEDIA-003](03-software-requirements-specification.md#fr-media-003--data-light-previews) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-HUB-003 — Visibility and moderation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Publication, hiding, reporting, reinstatement and appeal powers follow the approved moderation policy; a hidden item/profile is not a current discovery candidate. |
| Category / approval | HUB / CONDITIONAL |
| Applicable actors | Creator controls allowed own visibility; moderator decides granted cases; reporter/appealing creator requests review only. |
| Trigger / preconditions | Publication, hide/restore, report or appeal is submitted; DEC-027 role/stage policy applies. |
| Required outcome | Only an authorised visibility/moderation decision changes public eligibility; a report or appeal alone changes no final visibility decision. |
| Violation handling | Refuse an ungranted decision and retain existing visibility pending the approved review/appeal outcome. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-HUB-009](03-software-requirements-specification.md#fr-hub-009--visibility-control); [FR-REPORT-001](03-software-requirements-specification.md#fr-report-001--profile-and-media-report), [FR-REPORT-003](03-software-requirements-specification.md#fr-report-003--visibility-intervention)–[FR-REPORT-005](03-software-requirements-specification.md#fr-report-005--reported-review-routing); [FR-REVIEW-006](03-software-requirements-specification.md#fr-review-006--reported-review-handling) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07 |

### RULE-SERVICE-001 — Human price authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The service owner or explicitly agreed human quotation determines price; AI never determines prices, fees, commissions, settlement or payout amounts. |
| Category / approval | SERVICE / CONFIRMED |
| Applicable actors | Creator/authorised human quotation owner sets terms; system validates/displays; payer/creator are affected. |
| Trigger / preconditions | Service price/quote is created or changed, agreement is presented, or financial calculation is requested. |
| Required outcome | A service or quote uses its authorised human price; AI output cannot set a price, commission or payout. |
| Violation handling | Reject an unauthorised/AI-set monetary change and preserve the agreed human value. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-SERVICE-001](03-software-requirements-specification.md#dr-service-001--services-and-prices); [FR-BOOK-010](03-software-requirements-specification.md#fr-book-010--price-consistency); [FR-SERVICE-001](03-software-requirements-specification.md#fr-service-001--service-creation), [FR-SERVICE-005](03-software-requirements-specification.md#fr-service-005--human-set-price) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-02, BR-06; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-SERVICE-002 — Service edits do not rewrite agreements

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Changing or deleting a service must not silently rewrite a previously accepted booking's agreed price or scope. |
| Category / approval | SERVICE / CONFIRMED |
| Applicable actors | Creator edits the current offer; system preserves accepted evidence for both booking parties. |
| Trigger / preconditions | Published service edit/removal or later booking/statement retrieval; an accepted agreement exists. |
| Required outcome | An accepted booking retains its historical scope/price/rights when the current service changes or is removed. |
| Violation handling | Do not replace retained agreement values with new service values; expose any missing historical evidence for correction/review. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-SERVICE-001](03-software-requirements-specification.md#dr-service-001--services-and-prices); [FR-BOOK-007](03-software-requirements-specification.md#fr-book-007--agreement-snapshot), [FR-BOOK-010](03-software-requirements-specification.md#fr-book-010--price-consistency); [FR-SERVICE-002](03-software-requirements-specification.md#fr-service-002--service-editing) |
| Related decisions | [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-11; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-SERVICE-003 — Service publication eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A service is publicly bookable only when its owner, publication permissions and approved verification/availability gates permit it. |
| Category / approval | SERVICE / CONDITIONAL |
| Applicable actors | Creator publishes/changes availability; system revalidates for requester; reviewer only if granted. |
| Trigger / preconditions | Service publication/availability changes or a requester selects a service; current state is rechecked. |
| Required outcome | Only an owned service satisfying adopted publication/verification/availability gates is selectable for a new booking. |
| Violation handling | Keep ineligible services unbookable; an older cached result cannot bypass the current gate. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-SERVICE-003](03-software-requirements-specification.md#fr-service-003--service-publication)–[FR-SERVICE-004](03-software-requirements-specification.md#fr-service-004--service-availability) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-05, BR-09; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016 |

### RULE-SERVICE-004 — Geographical eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Township/service-area eligibility uses the approved pilot boundary and exception policy; an existing province label is not proof of eligibility. |
| Category / approval | SERVICE / CONDITIONAL |
| Applicable actors | Creator declares coverage; visitor selects area; system evaluates the adopted DEC-026/051 rule. |
| Trigger / preconditions | Creator supplies coverage, visitor filters by area, or booking revalidates geographic eligibility. |
| Required outcome | Area discovery and service coverage use the approved pilot area rule; a province label alone cannot establish in-area eligibility. |
| Violation handling | Require correction or exclude an out-of-rule match; do not invent a geographic exception. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-MATCH-003](03-software-requirements-specification.md#fr-match-003--geographic-discovery); [FR-SERVICE-007](03-software-requirements-specification.md#fr-service-007--service-areas) |
| Related decisions | [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | BR-02, BR-03; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/creators/hub.ts:489-555`; `api/domains/marketplace/matching.ts:76-145,171-194,224-259` |

## 10. Discovery and Matching Rules

Mandatory BR-04 matching/reasons remain independent of optional Studio AI; hidden/private/unavailable work must not become a discovery candidate.

### RULE-MATCH-001 — Eligible public discovery

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Search/recommendations use only profiles/services eligible for public discovery; hidden/private material is excluded. |
| Category / approval | MATCH / CONFIRMED |
| Applicable actors | Visitor/requester searches; discovery process applies public/category/availability eligibility; creators are affected. |
| Trigger / preconditions | Search, category filter, profile view or recommendation candidate selection runs. |
| Required outcome | Public search/results contain only currently eligible public creators/services with their allowed discovery attributes. |
| Violation handling | Exclude hidden/private/ineligible candidates and reveal no private asset or assurance fields. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-HUB-007](03-software-requirements-specification.md#fr-hub-007--public-profile-view); [FR-MATCH-001](03-software-requirements-specification.md#fr-match-001--creator-search)–[FR-MATCH-003](03-software-requirements-specification.md#fr-match-003--geographic-discovery), [FR-MATCH-005](03-software-requirements-specification.md#fr-match-005--relevant-recommendations), [FR-MATCH-008](03-software-requirements-specification.md#fr-match-008--unavailable-candidate-handling); [FR-SERVICE-006](03-software-requirements-specification.md#fr-service-006--service-category) |
| Related decisions | [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-03, BR-14; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016 |

### RULE-MATCH-002 — Explain relevant suggestions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Creator suggestions identify service/area/job relevance in understandable reasons and leave selection to the user. |
| Category / approval | MATCH / CONFIRMED |
| Applicable actors | Requester describes/selects; matching process explains; suggested creators do not acquire booking authority. |
| Trigger / preconditions | Requester supplies a need or opens suggestions/empty results; relevant public evidence is available. |
| Required outcome | Each creator suggestion has evidence-supported service/area/need reasons; an empty set is identified honestly and selection remains with the requester. |
| Violation handling | Do not invent qualifications or work; show no-matches/degraded outcome when no supportable suggestion exists. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-MATCH-004](03-software-requirements-specification.md#fr-match-004--business-need-description)–[FR-MATCH-006](03-software-requirements-specification.md#fr-match-006--recommendation-explanations), [FR-MATCH-009](03-software-requirements-specification.md#fr-match-009--no-results-guidance) |
| Related decisions | [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Source authority | BR-04 relevant recommendations and explanations; BR-03 public discovery context; D-02 DEC-029 advisory boundaries |
| Current source evidence | `api/domains/creators/hub.ts:489-555`; `api/domains/marketplace/matching.ts:76-145,171-194,224-259` |

### RULE-MATCH-003 — No-AI discovery fallback

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A proposed deterministic/template fallback preserves a usable discovery path when an optional AI provider is unavailable; the accepted failure/support behaviour needs review. |
| Category / approval | MATCH / PROPOSED |
| Applicable actors | Discovery process chooses fallback; requester reviews suggestions; Studio authoring is independent. |
| Trigger / preconditions | AI is disabled/unavailable/invalid while discovery is requested; fallback policy DEC-029 is approved. |
| Required outcome | If the fallback is adopted, optional AI failure still yields the permitted non-AI search/ranking path or an explicit recoverable limitation. |
| Violation handling | Label the fallback/failure accurately and do not fabricate an AI-success response. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-MATCH-007](03-software-requirements-specification.md#fr-match-007--no-ai-ranking) |
| Related decisions | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Source authority | BR-04; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:489-555`; `api/domains/marketplace/matching.ts:76-145,171-194,224-259` |

## 11. Studio AI Rules

Studio inclusion/provider sharing is conditional; human approval and no AI financial authority remain project guardrails whenever AI is used.

### RULE-AI-001 — Human content approval

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | AI-generated content requires human approval before it is treated as approved content; advisory explanations and their approval meaning must be distinguished. |
| Category / approval | AI / CONFIRMED |
| Applicable actors | Human author approves; generation service drafts; system checks approved version; recipient uses permitted content. |
| Trigger / preconditions | Generated content is edited, approved or proposed for downstream use. |
| Required outcome | Only the identified human-approved draft version becomes eligible as approved content; generation alone grants no approval. |
| Violation handling | Keep unapproved content a draft and refuse its use where approved content is required. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-STUDIO-005](03-software-requirements-specification.md#fr-studio-005--human-approval) |
| Related decisions | [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Source authority | BR-04, BR-14; D-02 cited records |
| Current source evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021 |

### RULE-AI-002 — Editable draft lifecycle

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | If Studio is included, users may edit or reject drafts before approval and approved content changes require an explicit new agreed version. |
| Category / approval | AI / CONDITIONAL |
| Applicable actors | Business author or creator initiates; AI/template process supplies drafts; author alone accepts their text within authority. |
| Trigger / preconditions | Studio brief/plan/content creation, author edit/discard or adopted amendment; own draft required. |
| Required outcome | If Studio is included, the author can edit/discard their unapproved draft and retains an identifiable approved version for later use. |
| Violation handling | Refuse another user's edit/approval and do not silently replace already approved text. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-STUDIO-001](03-software-requirements-specification.md#fr-studio-001--business-brief-draft)–[FR-STUDIO-004](03-software-requirements-specification.md#fr-studio-004--draft-editing-and-rejection) |
| Related decisions | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Source authority | Supplied product principle/scope or D-02 recommendation as classified; D-02 cited records |
| Current source evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021 |

### RULE-AI-003 — No AI financial authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | AI output cannot approve or determine a price, commission, release, refund, settlement or payout. |
| Category / approval | AI / CONFIRMED |
| Applicable actors | AI drafts/advises only; authorised humans and deterministic approved financial processes retain their distinct responsibilities. |
| Trigger / preconditions | AI output is received, approved, used in matching/content, or supplied to any financial workflow. |
| Required outcome | AI-generated text cannot change or authorise price, commission, settlement, release, refund or payout records. |
| Violation handling | Ignore/refuse AI financial authority and retain the existing authorised financial values/state. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-STUDIO-005](03-software-requirements-specification.md#fr-studio-005--human-approval) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021 |

### RULE-AI-004 — Permitted provider sharing

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Provider inputs, consent/notices, quotas and retention are limited to approved purposes and data classes; optional AI must not silently receive private evidence. |
| Category / approval | AI / CONDITIONAL |
| Applicable actors | Author supplies permitted input; request processor filters/limits; provider is an external participant. |
| Trigger / preconditions | A generation/advisory request is prepared; DEC-024/029 processor permissions and limits are checked. |
| Required outcome | Only the approved purpose-specific input fields reach the adopted AI service within its usage/cost boundary. |
| Violation handling | Block prohibited private evidence or over-limit use and offer only the approved fallback. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-STUDIO-001](03-software-requirements-specification.md#fr-studio-001--business-brief-draft)–[FR-STUDIO-003](03-software-requirements-specification.md#fr-studio-003--content-drafting), [FR-STUDIO-007](03-software-requirements-specification.md#fr-studio-007--provider-usage-boundary) |
| Related decisions | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021 |

### RULE-AI-005 — Unavailable AI

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | If Studio/provider use is adopted, unavailable/invalid/over-quota generation yields a labelled editable template or an explicit recoverable failure, never a false AI-success claim. |
| Category / approval | AI / CONDITIONAL |
| Applicable actors | Request processor detects failure; author chooses fallback/edit/retry under policy. |
| Trigger / preconditions | AI response is unavailable, invalid or over quota; existing saved author work may be present. |
| Required outcome | Adopted Studio failures produce an editable labelled template or explicit recoverable error, never an invented AI result. |
| Violation handling | Preserve saved work and distinguish template/no-result from generated approved content. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-STUDIO-001](03-software-requirements-specification.md#fr-studio-001--business-brief-draft)–[FR-STUDIO-003](03-software-requirements-specification.md#fr-studio-003--content-drafting), [FR-STUDIO-006](03-software-requirements-specification.md#fr-studio-006--ai-fallback) |
| Related decisions | [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) |
| Source authority | Supplied product principle/scope or D-02 recommendation as classified; D-02 cited records |
| Current source evidence | `api/domains/studio/studio.ts`; `api/adapters/ai/gemini.ts`; `web/src/features/studio-ai/DraftPage.tsx:29-50,67-77`; AUD-021 |

## 12. Job Posting and Application Rules

All public-job/application scope is conditional DEC-009. Existing withdrawal/shortlisting/invites/hiring/closing do not approve pilot inclusion or job reopening policy.

### RULE-JOB-001 — Job scope guard

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Public jobs/applications/invitations are pilot capabilities only if DEC-009 approves them; their existing implementation is not scope approval. |
| Category / approval | JOB / CONDITIONAL |
| Applicable actors | Product owner decides inclusion; eligible job actors act only within the selected scope. |
| Trigger / preconditions | A pilot job capability is presented or requested; scope decision is checked. |
| Required outcome | Jobs/applications/invitations are treated as pilot capabilities only if DEC-009 includes them; existing code is not inclusion evidence. |
| Violation handling | Do not enable or advertise the capability as approved pilot scope while its decision remains pending. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-JOB-001](03-software-requirements-specification.md#fr-job-001--job-creation)–[FR-JOB-002](03-software-requirements-specification.md#fr-job-002--job-publication) |
| Related decisions | [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion) |
| Source authority | BR-03, BR-05; D-02 cited records |
| Current source evidence | `api/domains/marketplace/jobs.ts:126-300`; `api/routes/jobs.mjs:33-93`; AUD-014/020 |

### RULE-JOB-002 — Application authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Only an eligible creator may apply/withdraw its own application; visibility, shortlisting and invitation rights follow the approved job policy. |
| Category / approval | JOB / CONDITIONAL |
| Applicable actors | Creator applies/withdraws; owning-business manager shortlists/invites; invited creator receives their invitation. |
| Trigger / preconditions | Application submission/withdrawal, shortlist or invitation occurs for an adopted eligible job. |
| Required outcome | Creators act only on their own eligible applications; only the job's authorised business representative shortlists/invites for that job. |
| Violation handling | Refuse another applicant's withdrawal or another business's selection/invitation and retain candidate records unchanged. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-JOB-003](03-software-requirements-specification.md#fr-job-003--application-submission)–[FR-JOB-006](03-software-requirements-specification.md#fr-job-006--invitations) |
| Related decisions | [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-03, BR-05; D-02 cited records |
| Current source evidence | `api/domains/marketplace/jobs.ts:126-300`; `api/routes/jobs.mjs:33-93`; AUD-014/020 |

### RULE-JOB-003 — Hiring authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Only the authorised job-business representative may hire; duplicate hiring must not create inconsistent bookings or competing accepted applications. |
| Category / approval | JOB / CONDITIONAL |
| Applicable actors | Authorised manager initiates; booking process commits outcome; selected creator is affected. |
| Trigger / preconditions | Owning-business manager hires an eligible selected application or repeats that logical hire. |
| Required outcome | One permitted hire yields a consistent linked booking/application outcome; replay does not create a competing booking. |
| Violation handling | Refuse stale/ineligible/unauthorised hiring and expose conflicting outcomes for recovery without a second booking. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-BOOK-002](03-software-requirements-specification.md#fr-book-002--conditional-job-request); [FR-JOB-007](03-software-requirements-specification.md#fr-job-007--hiring) |
| Related decisions | [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05; D-02 cited records |
| Current source evidence | `api/domains/marketplace/jobs.ts:126-300`; `api/routes/jobs.mjs:33-93`; AUD-014/020; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-JOB-004 — Job recovery

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Declining, withdrawal, closing or an unsuccessful hired booking affects applications/reopening only according to an approved recorded policy. |
| Category / approval | JOB / CONDITIONAL |
| Applicable actors | Applicant withdraws own application; owning manager closes/declines/reopens only as authorised; system coordinates records. |
| Trigger / preconditions | Application decline, job closure, withdrawal or unsuccessful linked booking triggers DEC-009/016 recovery rules. |
| Required outcome | Decline/close/withdrawal or failed-hire recovery changes only the records allowed by the adopted policy and preserves earlier booking history. |
| Violation handling | Do not silently reopen an accepted agreement or erase the unsuccessful hire; unknown recovery conditions remain pending. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-JOB-008](03-software-requirements-specification.md#fr-job-008--application-declining)–[FR-JOB-010](03-software-requirements-specification.md#fr-job-010--unsuccessful-hire-recovery) |
| Related decisions | [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/jobs.ts:126-300`; `api/routes/jobs.mjs:33-93`; AUD-014/020 |

## 13. Booking and Agreement Rules

AUD-016 concerns direct-booking scope omitting exact deliverables. Basic accepted-history preservation is required; proposed full content includes parties/title/description/exact deliverables/quantity/fee/commission/currency/due date/rights/revisions/cancellation/acceptance timestamp/version. Amendments require approved explicit-agreement/history rules; no physical snapshot schema is designed.

### RULE-BOOK-001 — Booking eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Booking actor/contact/business/client/verification gates follow approved eligibility policy; no new role or automatic grant is created by this draft. |
| Category / approval | BOOK / CONDITIONAL |
| Applicable actors | Client requests own work; manager represents a specific business; creator receives request; system evaluates eligibility. |
| Trigger / preconditions | Direct request or approved job-based request submitted; actor, business membership, current service and adopted contact/cohort gates checked. |
| Required outcome | Only an eligible requester can create the relevant booking; an ineligible actor/contact/business/service combination creates no authoritative request. |
| Violation handling | Refuse the unmet gate without creating a booking or implying payment; route allowable corrections under the approved policy. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-BOOK-001](03-software-requirements-specification.md#fr-book-001--direct-service-request) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-05, BR-09; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-002 — Authorised lifecycle actions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Request, acceptance, decline, confirmation and unsuccessful outcomes require an authorised actor and valid lifecycle preconditions. |
| Category / approval | BOOK / CONFIRMED |
| Applicable actors | Requester creates; booked creator accepts/declines; requester reviews; system confirms/expires under policy; cancellation/no-show/reviewer powers follow DEC-016/017. |
| Trigger / preconditions | Any booking lifecycle action or system deadline outcome is attempted; current state, participation and agreement version are checked. |
| Required outcome | Each request, acceptance, decline, confirmation, cancellation, expiry, no-show or completion has the authorised actor/process and eligible current state; unrelated parties cannot perform it. |
| Violation handling | Refuse invalid authority/state and retain the prior authoritative booking, agreement and payment evidence. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-BOOK-001](03-software-requirements-specification.md#dr-book-001--booking-record); [FR-BOOK-001](03-software-requirements-specification.md#fr-book-001--direct-service-request), [FR-BOOK-003](03-software-requirements-specification.md#fr-book-003--creator-acceptance)–[FR-BOOK-005](03-software-requirements-specification.md#fr-book-005--booking-confirmation), [FR-BOOK-012](03-software-requirements-specification.md#fr-book-012--cancellation)–[FR-BOOK-014](03-software-requirements-specification.md#fr-book-014--no-show-reporting), [FR-BOOK-017](03-software-requirements-specification.md#fr-book-017--invalid-transitions); [FR-DELIVERY-010](03-software-requirements-specification.md#fr-delivery-010--completion-outcome) |
| Related decisions | [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016; `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

### RULE-BOOK-003 — Historical agreement preservation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The accepted booking agreement remains identifiable and preserved despite later edits to a service or profile. |
| Category / approval | BOOK / CONFIRMED |
| Applicable actors | Both parties agree terms; system preserves the accepted version; creator may later edit only the current offer. |
| Trigger / preconditions | Agreement is accepted, service changes/removes, or accepted booking history is read. |
| Required outcome | The accepted booking keeps its identifiable agreed version and historical terms when the associated service is edited or removed. |
| Violation handling | Prevent a silent history rewrite; missing accepted content is an explicit evidence gap, not filled from a newer offer. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-BOOK-002](03-software-requirements-specification.md#dr-book-002--agreement-versions); [FR-BOOK-007](03-software-requirements-specification.md#fr-book-007--agreement-snapshot); [FR-SERVICE-008](03-software-requirements-specification.md#fr-service-008--usage-rights); [NFR-INTEGRITY-002](03-software-requirements-specification.md#nfr-integrity-002--agreement-and-financial-history) |
| Related decisions | [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-11; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-004 — Agreement content

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed accepted content comprises parties, title/description, exact deliverables/quantity, price/commission/currency, dates/rights/revisions/cancellation terms and acceptance/version evidence. |
| Category / approval | BOOK / PROPOSED |
| Applicable actors | Requester and creator review; creator accepts under booking policy; system retains the agreed evidence. |
| Trigger / preconditions | Parties review/accept an agreement version; DEC-028 defines the exact retained content. |
| Required outcome | If the expanded agreement proposal is adopted, both parties see and retain the same approved set of parties/deliverables/quantity/amount/rights/deadline/revision/cancellation/version fields. |
| Violation handling | Identify missing required fields before acceptance; do not invent deliverables, commission or cancellation terms. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-BOOK-002](03-software-requirements-specification.md#dr-book-002--agreement-versions); [FR-BOOK-008](03-software-requirements-specification.md#fr-book-008--agreement-content); [FR-SERVICE-008](03-software-requirements-specification.md#fr-service-008--usage-rights) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-11; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-005 — Amendment consent

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Subsequent agreement amendments require recorded explicit agreement and retained previous terms rather than a silent replacement. |
| Category / approval | BOOK / PROPOSED |
| Applicable actors | Requester/creator propose and agree; system records the attributable version; no unilateral staff substitution. |
| Trigger / preconditions | Either party proposes an amendment or both approve it under DEC-028. |
| Required outcome | If amendments are adopted, a change takes effect only through the parties' explicit agreement and retains the earlier version. |
| Violation handling | Leave unilateral/unaccepted changes pending and keep the existing accepted version governing the work. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-BOOK-009](03-software-requirements-specification.md#fr-book-009--agreement-amendment) |
| Related decisions | [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-006 — Duplicate and concurrent actions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The same logical request or conflicting concurrent booking actions must not produce duplicate/conflicting authoritative outcomes. |
| Category / approval | BOOK / CONFIRMED |
| Applicable actors | Requesting/acting parties initiate independently; authoritative booking process determines one consistent outcome. |
| Trigger / preconditions | Duplicate submission or concurrent acceptance/cancellation/hire/other conflicting action; each actor is otherwise eligible. |
| Required outcome | At most one conflicting transition becomes authoritative, and one logical request cannot produce duplicate booking/history/financial effects. |
| Violation handling | Return the prior/conflict outcome, preserve the winning state and do not repeat its downstream effect. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-BOOK-001](03-software-requirements-specification.md#dr-book-001--booking-record); [FR-BOOK-002](03-software-requirements-specification.md#fr-book-002--conditional-job-request), [FR-BOOK-015](03-software-requirements-specification.md#fr-book-015--concurrent-transitions)–[FR-BOOK-016](03-software-requirements-specification.md#fr-book-016--duplicate-requests); [NFR-INTEGRITY-003](03-software-requirements-specification.md#nfr-integrity-003--duplicateconcurrent-transaction-safety) |
| Related decisions | [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-007 — Booking history

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Authoritative booking changes retain attributable action/time/outcome history available to appropriately authorised participants/operators. |
| Category / approval | BOOK / CONFIRMED |
| Applicable actors | Acting party/system supplies attribution; permitted party or granted operator reads. |
| Trigger / preconditions | An authoritative booking action is recorded or its history is requested. |
| Required outcome | Authorised participants/operators can reconstruct recorded booking actions from attributable actor/process, time and outcome information. |
| Violation handling | Refuse unrelated history access and do not replace an earlier authoritative outcome with an unrecorded summary. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-BOOK-003](03-software-requirements-specification.md#dr-book-003--booking-history); [FR-BOOK-011](03-software-requirements-specification.md#fr-book-011--booking-history) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-008 — Acceptance window

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The acceptance deadline/reminders and urgent-booking cutoff are pending DEC-014; the proposed 24-hour window ending before service start is not approved. |
| Category / approval | BOOK / CONDITIONAL |
| Applicable actors | System evaluates deadline; creator responds; requester and notification service are affected. |
| Trigger / preconditions | Request is created, deadline assessed or creator responds near expiry/service start; DEC-014 parameters required. |
| Required outcome | With an approved response policy, the request has the applicable deadline and late-response handling; the proposed 24-hour duration is not an adopted default. |
| Violation handling | Do not accept an expired request or apply an invented duration; expose the permitted recovery route. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-BOOK-006](03-software-requirements-specification.md#fr-book-006--acceptance-deadline) |
| Related decisions | [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

## 14. Delivery, Approval and Revision Rules

Delivery/approval/revision are distinct from payment evidence. Proposed 72-hour review and 24-hour creator acknowledgement are unconfirmed DEC-015 recommendations, not automatic release rules.

### RULE-DELIVERY-001 — Private delivery access

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Only authorised booking participants and explicitly authorised reviewers may access private deliverables/evidence. |
| Category / approval | DELIVERY / CONFIRMED |
| Applicable actors | Booked creator submits; authorised requester reads; reviewer reads only a separately granted purpose. |
| Trigger / preconditions | Delivery is committed, listed or fetched for review; current booking/case audience checked. |
| Required outcome | Only the permitted booking recipient/creator or purpose-granted reviewer can retrieve the private delivery/evidence; public links give no original access. |
| Violation handling | Refuse unrelated access without returning private bytes or private evidence metadata. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-DELIVERY-001](03-software-requirements-specification.md#dr-delivery-001--delivery-versions); [FR-DELIVERY-002](03-software-requirements-specification.md#fr-delivery-002--delivery-visibility)–[FR-DELIVERY-003](03-software-requirements-specification.md#fr-delivery-003--private-deliverable-access) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) |
| Source authority | BR-05, BR-14; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

### RULE-DELIVERY-002 — Delivery eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Submission/redelivery requires the agreed authorised creator and an eligible booking; intended recipients and submitted versions remain attributable. |
| Category / approval | DELIVERY / CONDITIONAL |
| Applicable actors | Booked creator submits; storage/delivery process records; requester receives review eligibility. |
| Trigger / preconditions | Initial or revised delivery is submitted; assigned creator, eligible booking and completed permitted assets required. |
| Required outcome | A complete submission/redelivery is attributed to the booked creator and identified version; an incomplete upload creates no false delivered state. |
| Violation handling | Refuse invalid state/ownership or keep interrupted delivery incomplete without replacing prior evidence. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-DELIVERY-001](03-software-requirements-specification.md#dr-delivery-001--delivery-versions); [FR-DELIVERY-001](03-software-requirements-specification.md#fr-delivery-001--deliverable-submission) |
| Related decisions | [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

### RULE-DELIVERY-003 — Approval authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Client review, approval or rejection requires the approved requester/representative and applicable agreement/version policy. |
| Category / approval | DELIVERY / CONDITIONAL |
| Applicable actors | Individual requester or manager of the booking's business reviews; creator receives outcome; system records. |
| Trigger / preconditions | Requester reviews/approves/rejects delivered work; current membership, delivery version and policy checked. |
| Required outcome | Only the authorised requester/representative can approve or request the permitted review outcome for the current submitted version. |
| Violation handling | Refuse another business's approval or a stale version; retain existing work/payment state. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-DELIVERY-004](03-software-requirements-specification.md#fr-delivery-004--client-approval), [FR-DELIVERY-010](03-software-requirements-specification.md#fr-delivery-010--completion-outcome) |
| Related decisions | [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

### RULE-DELIVERY-004 — Revision allowance

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Change requests and redelivery limits/deadlines must follow the accepted allowance; 72-hour review and 24-hour acknowledgement are unconfirmed proposals. |
| Category / approval | DELIVERY / CONDITIONAL |
| Applicable actors | Requester supplies feedback; booked creator responds; authorised operator escalates only if policy grants. |
| Trigger / preconditions | Requester requests changes, creator acknowledges/redelivers, or a review/response deadline passes. |
| Required outcome | Adopted revision counts/deadlines govern eligible change requests/redelivery and excess-request handling; no 72-hour/24-hour rule is approved here. |
| Violation handling | Refuse or route out-of-allowance changes under DEC-015/028; no automatic price change or financial release. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-DELIVERY-005](03-software-requirements-specification.md#fr-delivery-005--change-request)–[FR-DELIVERY-008](03-software-requirements-specification.md#fr-delivery-008--non-response-escalation) |
| Related decisions | [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

### RULE-DELIVERY-005 — Silence is not financial approval

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Absent an expressly approved policy, elapsed client-response time alone is not approval, completion or authority to release funds. |
| Category / approval | DELIVERY / CONFIRMED |
| Applicable actors | System detects overdue response; participants are notified; authorised operator acts only under agreed escalation authority. |
| Trigger / preconditions | Client/creator response deadline passes without an explicit required decision. |
| Required outcome | Elapsed response time alone produces no work approval, completion or financial release; the adopted reminder/escalation status remains distinguishable. |
| Violation handling | Keep the authoritative approval/release conditions unmet and expose the approved unresolved/escalation path. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-DELIVERY-008](03-software-requirements-specification.md#fr-delivery-008--non-response-escalation) |
| Related decisions | [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits) |
| Source authority | BR-06, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010 |

## 15. Payment and Financial Recording Rules

Required sandbox processing, conditional outside-payment recording and excluded live platform processing are separate. Booking approval is never independent proof of payment.

### RULE-PAY-001 — Sandbox obligation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | BR-06 sandbox initiation, held funds, approval-linked release, failure and refund demonstrations remain required; direct recording cannot silently replace them. |
| Category / approval | PAY / CONFIRMED |
| Applicable actors | Payer initiates; sandbox provider supplies evidence; authorised payment/refund processes record results; creator is affected. |
| Trigger / preconditions | Eligible payer initiates or sandbox returns an event for a configured non-live attempt. |
| Required outcome | The sandbox can demonstrate initiation, supported authorisation/holding, approved release, failure and refund outcomes without live platform transfer; direct records cannot replace this BR-06 outcome. |
| Violation handling | Do not claim held/released/refunded money from a local flag or unconfirmed provider response. |
| Current implementation | SIMULATED |
| Related requirements | [FR-PAY-001](03-software-requirements-specification.md#fr-pay-001--sandbox-initiation)–[FR-PAY-003](03-software-requirements-specification.md#fr-pay-003--sandbox-held-status), [FR-PAY-005](03-software-requirements-specification.md#fr-pay-005--payment-failure); [FR-REFUND-003](03-software-requirements-specification.md#fr-refund-003--full-sandbox-refund) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007; Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-PAY-002 — Payment evidence independence

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A booking state or simulated secured flag is not independent evidence of real payment; financial statuses and provenance must remain distinguishable. |
| Category / approval | PAY / CONFIRMED |
| Applicable actors | Payment process classifies evidence; payer/creator report only within adopted direct workflow; viewer receives accurate labels. |
| Trigger / preconditions | Payment confirmation/failure, direct report if adopted, booking approval or earnings view is processed. |
| Required outcome | Financial views retain their evidence type and known outcome separately from work status; neither a completed booking nor a simulated secured flag is real payment proof. |
| Violation handling | Retain unknown/reported/simulated provenance and prevent an unsupported provider-confirmed or genuine-income claim. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-PAY-001](03-software-requirements-specification.md#dr-pay-001--payment-event-information); [FR-PAY-004](03-software-requirements-specification.md#fr-pay-004--payment-confirmation)–[FR-PAY-005](03-software-requirements-specification.md#fr-pay-005--payment-failure); [NFR-RELIABILITY-001](03-software-requirements-specification.md#nfr-reliability-001--recoverable-failures) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-PAY-003 — Approval-linked sandbox release

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Sandbox release requires the approved approval/release preconditions and attributable outcome, not merely a client timeout. |
| Category / approval | PAY / CONFIRMED |
| Applicable actors | Authorised payment process executes; sandbox provider returns evidence; requester approves work; reviewer resolves only if granted. |
| Trigger / preconditions | Release is requested after work review or dispute resolution; DEC-001/015/017 conditions and authority checked. |
| Required outcome | Only the approved current work/hold/release conditions permit a sandbox release attempt; the known result is recorded independently of client silence. |
| Violation handling | Block premature/unauthorised release and any case blocked by adopted dispute policy; unknown execution remains unknown. |
| Current implementation | SIMULATED |
| Related requirements | [FR-PAY-006](03-software-requirements-specification.md#fr-pay-006--approval-linked-release) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits) , [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-PAY-004 — Idempotent financial events

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Duplicate payment/refund events must not apply the same financial effect twice; conflicting/unknown events remain visible for authorised resolution. |
| Category / approval | PAY / CONFIRMED |
| Applicable actors | Authorised event processor handles sandbox/provider delivery; scoped financial reviewer reconciles conflicts. |
| Trigger / preconditions | Payment/refund event delivered again or replay conflicts with previously recorded amount/status. |
| Required outcome | Each logical financial event has at most one authoritative charge/refund/earnings effect; conflicting redelivery is visible without replacing the original. |
| Violation handling | Return/reveal the existing outcome or require reconciliation; apply no second effect. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-PAY-001](03-software-requirements-specification.md#dr-pay-001--payment-event-information); [FR-PAY-007](03-software-requirements-specification.md#fr-pay-007--duplicate-payment-events); [NFR-INTEGRITY-002](03-software-requirements-specification.md#nfr-integrity-002--agreement-and-financial-history)–[NFR-INTEGRITY-003](03-software-requirements-specification.md#nfr-integrity-003--duplicateconcurrent-transaction-safety) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-PAY-005 — Reconciliation evidence

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed reconciliation retains provider/sandbox/direct references and identifies unmatched/unknown outcomes without inventing successful money movement. |
| Category / approval | PAY / PROPOSED |
| Applicable actors | Payment process records evidence; granted financial reviewer investigates; parties see permitted outcomes. |
| Trigger / preconditions | Financial evidence is recorded, an unknown result recovered or reconciliation reviewed. |
| Required outcome | If reconciliation/history is adopted, permitted reviewers can relate attempts and competing outcomes to their sources and see unresolved mismatches. |
| Violation handling | Do not create settlement by review note or overwrite prior evidence to make an unmatched record appear successful. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-PAY-008](03-software-requirements-specification.md#fr-pay-008--financial-event-history)–[FR-PAY-009](03-software-requirements-specification.md#fr-pay-009--reconciliation); [FR-REFUND-008](03-software-requirements-specification.md#fr-refund-008--refund-history-access) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007; Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-PAY-006 — Direct-payment recording

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Outside-platform payment recording is conditional on DEC-001 and never itself moves or reverses money. |
| Category / approval | PAY / CONDITIONAL |
| Applicable actors | Payer reports; record processor attributes; creator receives the report, not automatic receipt confirmation. |
| Trigger / preconditions | Payer reports an external payment for their eligible booking; DEC-001 route approved. |
| Required outcome | If direct recording is adopted, a payer report is recorded as outside-platform evidence and moves/reverses no money. |
| Violation handling | Reject unowned/unapproved reporting and do not turn the report into provider verification or a platform transfer. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-PAY-010](03-software-requirements-specification.md#fr-pay-010--direct-payment-report) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-PAY-007 — Receipt confirmation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Payer reports and creator acknowledgements have distinct attributable evidence; self/party reports are not labelled provider-confirmed. |
| Category / approval | PAY / CONDITIONAL |
| Applicable actors | Reporting payer supplies claim; booked creator responds; system retains both identities/evidence levels. |
| Trigger / preconditions | Creator responds to a direct-payment report under DEC-001/019. |
| Required outcome | If adopted, only the intended creator can acknowledge/dispute receipt; payer report, creator response and provider proof remain distinguishable. |
| Violation handling | Refuse a payer/other creator answering for the recipient; no independently verified-income label follows party acknowledgement. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-PAY-011](03-software-requirements-specification.md#fr-pay-011--creator-receipt-acknowledgement) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-PAY-008 — No live platform payments

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Live platform payment processing is excluded from this pilot; requirements/demo copy must not imply it exists. |
| Category / approval | PAY / CONFIRMED |
| Applicable actors | System enforces non-live boundary; payer/operator cannot bypass it by a UI flag; provider environment remains subject to review. |
| Trigger / preconditions | A payment action/configuration or payment-related claim is presented/requested. |
| Required outcome | Pilot platform payment paths initiate no live transfers; sandbox results and any adopted direct-payment reports remain separate record types. |
| Violation handling | Refuse live platform initiation and correct misleading real-money claims; no unapproved provider commitment. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-PAY-013](03-software-requirements-specification.md#fr-pay-013--live-processing-exclusion) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

## 16. Commission and Monetary Calculation Rules

DEC-002 remains pending. Current two-sided fee arithmetic and five illustrative alternatives follow the rule definitions; none is an approved real tariff.

### RULE-COM-001 — Historical commission version

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A proposed transaction preserves the fee rule/rate/base and calculation version applicable at agreement/payment time. |
| Category / approval | COM / PROPOSED |
| Applicable actors | Human policy owner agrees rates; calculation/record process retains them; payer/creator inspect. |
| Trigger / preconditions | Agreement/financial amount is accepted or a historical statement is regenerated; DEC-002/028 retained-rule fields apply. |
| Required outcome | If adopted, a transaction/statement retains its own agreed base, fee rule/rate and calculation version despite later configuration changes. |
| Violation handling | Do not recalculate the past from the current tariff; expose missing rule provenance rather than invent it. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-FINANCE-001](03-software-requirements-specification.md#dr-finance-001--financial-amounts-and-policy-evidence); [FR-EARN-004](03-software-requirements-specification.md#fr-earn-004--gross-and-fee-breakdown), [FR-EARN-008](03-software-requirements-specification.md#fr-earn-008--historical-integrity); [FR-PAY-008](03-software-requirements-specification.md#fr-pay-008--financial-event-history), [FR-PAY-012](03-software-requirements-specification.md#fr-pay-012--commission-calculation), [FR-PAY-014](03-software-requirements-specification.md#fr-pay-014--sandbox-commission-configuration) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007; `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-COM-002 — Sandbox configuration

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Configurable sandbox fee demonstrations are proposed; actual pilot commission-free work and 5% per-party/10%-total are recommendations, not approved tariffs. |
| Category / approval | COM / PROPOSED |
| Applicable actors | Granted sandbox operator chooses permitted demonstration configuration; system labels and retains its use. |
| Trigger / preconditions | Authorised sandbox demonstration configuration changes under DEC-002. |
| Required outcome | If sandbox configuration is adopted, changed demonstration fees affect new labelled sandbox attempts only and do not approve real tariffs. |
| Violation handling | Do not apply the configuration to historical records or treat commission-free/5%-per-party recommendations as approved real policy. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-PAY-014](03-software-requirements-specification.md#fr-pay-014--sandbox-commission-configuration) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-COM-003 — Rounding and collection

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Rounding, disclosure, who pays, collection method and refund treatment require DEC-002 confirmation; current Math.round arithmetic is AS-IS only. |
| Category / approval | COM / CONDITIONAL |
| Applicable actors | Human financial-policy authority defines the rule; calculator applies; payer/creator see it. |
| Trigger / preconditions | Price/fee/refund is calculated or presented before commitment; DEC-002/018 defines rounding and collection. |
| Required outcome | Once policy is approved, every charge/deduction/refund uses its agreed base, payer, collection and rounding rule; the displayed total reconciles. |
| Violation handling | Refuse an unapproved rate/base/rounding change and identify unresolved collection/refund treatment. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-PAY-012](03-software-requirements-specification.md#fr-pay-012--commission-calculation); [FR-SERVICE-005](03-software-requirements-specification.md#fr-service-005--human-set-price) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:398-428,548-555`; `api/domains/marketplace/catalog.ts:1-23`; AUD-016; `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-COM-004 — Currency precision

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | ZAR integer-cent representation and currency-consistent arithmetic are proposed regional requirements; no float rounding or currency conversion policy is approved by implication. |
| Category / approval | COM / PROPOSED |
| Applicable actors | Calculation/formatting process applies the adopted rule; human policy owner approves rounding; financial viewers are affected. |
| Trigger / preconditions | A service/payment/refund/earnings amount is calculated, persisted or formatted. |
| Required outcome | The adopted monetary convention preserves integer-cent amounts and currency consistency; a conversion is never inferred from display formatting. |
| Violation handling | Reject ambiguous currency/precision and do not conceal a rounding difference by silently changing the recorded amount. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-PAY-012](03-software-requirements-specification.md#fr-pay-012--commission-calculation); [NFR-LOC-001](03-software-requirements-specification.md#nfr-loc-001--money-representation) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007 |

### RULE-COM-005 — Refund adjustments

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Refund adjustments and net commission reversals follow the approved transaction/refund policy and preserved history. |
| Category / approval | COM / CONDITIONAL |
| Applicable actors | Authorised financial process applies approved adjustment; payer/creator and reviewer inspect. |
| Trigger / preconditions | Refund completion/confirmed external adjustment is applied to fees/net earnings under DEC-002/018/019. |
| Required outcome | A qualifying confirmed refund produces the adjustment allowed by its retained transaction/commission policy and leaves original evidence identifiable. |
| Violation handling | Do not reverse fees or reduce settled earnings for an unconfirmed report/failed refund or beyond the permitted refundable amount. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-EARN-005](03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-COM-006 — Fee disclosure

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed requester/creator views show the applicable agreed base/fees/net separately and label simulations before commitment. |
| Category / approval | COM / PROPOSED |
| Applicable actors | Calculation/display process presents; payer/creator review; human policy owner determines the applicable tariff. |
| Trigger / preconditions | A proposed booking/payment/earnings breakdown is presented. |
| Required outcome | If the disclosure proposal is adopted, requester charge, creator fee/net and simulation status are separately understandable before commitment. |
| Violation handling | Do not hide a charge, combine simulation with genuine amounts or represent a proposed tariff as agreed. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-EARN-004](03-software-requirements-specification.md#fr-earn-004--gross-and-fee-breakdown); [FR-PAY-012](03-software-requirements-specification.md#fr-pay-012--commission-calculation) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-02, BR-06, BR-11; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:84-89,300-307`; `api/domains/payments/settlement.mjs:1-31,37-114`; AUD-004/007; `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### Current simulation and illustrative fee alternatives

VERIFIED IN CODE: `api/domains/payments/settlement.mjs:1-31` sets `creatorFeeCents = Math.round(feeCents / 10)`, subtracts it from the creator pool, adds it to business charge and reports twice it as platform amount, before optional mentor/bonus branches. Amounts are calculated on reads, not persisted provider transactions (AUD-007).

For a hypothetical **R1,000 service fee**, with no mentor/campaign effects, all values below are **illustrative/simulated**, not actual transactions or approved fee policy.

| Model | Client pays | Creator receives | Platform amount |
|---|---:|---:|---:|
| Existing 10% per party | R1,100 | R900 | R200 |
| Creator-only 10% | R1,000 | R900 | R100 |
| Client-only 10% | R1,100 | R1,000 | R100 |
| Equal split of 10% total | R1,050 | R950 | R100 |
| Commission-free | R1,000 | R1,000 | R0 |

The supplied original proposal describes 10% total; current arithmetic totals 20% of base fee. D-02 recommends commission-free actual pilot work, configurable sandbox fees and evaluation of 10% total split equally; these remain recommendations. Collection/base/rounding/disclosure/refund/history policy remains DEC-002/018/019/028. Existing mentor/campaign branches remain outside normal pilot assumptions unless separately approved.

## 17. Cancellation, Expiration and No-show Rules

The current booking state set lacks decline/cancel/expire/no-show/dispute/refund outcomes. Proposed 24-hour response/urgent cutoff, stage cancellation, evidence and hired-job recovery remain conditional.

### RULE-BOOK-009 — Stage-dependent cancellation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Cancellation eligibility/reasons/financial effects depend on the agreed stage policy, including started work and mutual cancellation. |
| Category / approval | BOOK / CONDITIONAL |
| Applicable actors | Eligible party requests; authorised cancellation reviewer/process decides where required; other party is affected. |
| Trigger / preconditions | Party requests cancellation before/after acceptance or during work, including mutual cancellation; DEC-016/018 policy required. |
| Required outcome | An eligible cancellation has a recorded requesting actor, stage, reason and permitted outcome; any refund remains a separate evidenced process. |
| Violation handling | Refuse ineligible cancellation or route its dispute; do not invent a full/partial refund or erase completed work. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-BOOK-012](03-software-requirements-specification.md#fr-book-012--cancellation) |
| Related decisions | [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-010 — Expiration outcome

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Expiration and request recovery follow the approved deadline policy and must not silently count as completion/payment. |
| Category / approval | BOOK / CONDITIONAL |
| Applicable actors | System expires only eligible requests; creator/requester receive recovery information. |
| Trigger / preconditions | Approved request deadline/staleness condition reached; current work state rechecked. |
| Required outcome | Approved expiration makes the request an attributable unsuccessful outcome with permitted recovery, never successful completion or payment. |
| Violation handling | Leave accepted/completed work unchanged when an old request timer fires; reissue/reopen only under policy. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-BOOK-013](03-software-requirements-specification.md#fr-book-013--expiration) |
| Related decisions | [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows) |
| Source authority | BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

### RULE-BOOK-011 — No-show outcome

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A no-show report is an allegation requiring the approved evidence/review policy, not automatic guilt or payment/refund authority. |
| Category / approval | BOOK / CONDITIONAL |
| Applicable actors | Participant reports; authorised reviewer evaluates; other party can use the approved response route. |
| Trigger / preconditions | Permitted booking participant reports non-attendance; DEC-016/017 reporting and review conditions apply. |
| Required outcome | A no-show allegation is recorded for review with its source/evidence; fault and money consequences require the authorised policy outcome. |
| Violation handling | Do not treat the report alone as established guilt, approval, release or refund authority. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-BOOK-014](03-software-requirements-specification.md#fr-book-014--no-show-reporting) |
| Related decisions | [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,231-307`; `api/routes/bookings.mjs:116-132,174-187`; AUD-003/010/016 |

## 18. Refund Rules

Eligibility is different from performing a financial operation. No refund percentages/deadlines are approved. Outside-payment records cannot reverse outside transfers.

### RULE-REFUND-001 — Refund eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Creator/client cancellation, decline, no-show, non-delivery, rejected/started work, mutual cancellation and dispute outcomes require the approved eligibility policy. |
| Category / approval | REFUND / CONDITIONAL |
| Applicable actors | Party requests; granted reviewer evaluates case/evidence; financial processor executes only a separately authorised outcome. |
| Trigger / preconditions | An eligible party requests a refund following a relevant booking outcome; DEC-016/017/018 policy must be stated. |
| Required outcome | The approved case-specific policy determines whether decline/cancellation/no-show/non-delivery/started/rejected work or dispute permits refund review; a request alone moves no money. |
| Violation handling | Refuse/hold the unsupported eligibility claim; show the policy dependency instead of inventing a percentage. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-REFUND-001](03-software-requirements-specification.md#dr-refund-001--refund-requestdecisionoutcome); [FR-REFUND-001](03-software-requirements-specification.md#fr-refund-001--refund-request) |
| Related decisions | [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-06, BR-08; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-REFUND-002 — Full or partial amounts

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Full/partial refund amounts and deadlines are not fixed by this draft; approved policy and evidence determine them. |
| Category / approval | REFUND / CONDITIONAL |
| Applicable actors | Granted reviewer approves amount; financial process validates/executes permitted sandbox refund; parties are affected. |
| Trigger / preconditions | Reviewer chooses an amount or financial processor checks cumulative refundable value under DEC-018/002. |
| Required outcome | An adopted full/partial refund decision specifies an amount within the remaining permissible balance and its fee consequences; unknown deadlines remain pending. |
| Violation handling | Refuse over-balance/already-refunded amounts and do not apply an invented partial-refund fraction. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-REFUND-004](03-software-requirements-specification.md#fr-refund-004--partial-sandbox-refund) |
| Related decisions | [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-06, BR-08; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-REFUND-003 — No duplicate refund effect

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | An already refunded logical amount/event must not be processed again as a new financial effect. |
| Category / approval | REFUND / CONFIRMED |
| Applicable actors | Refund processor checks logical identity and recorded balance; scoped reviewer investigates conflicts. |
| Trigger / preconditions | Refund event/request completion is replayed or an already refunded amount is presented again. |
| Required outcome | A repeated logical refund leaves cumulative refunds and earnings deductions unchanged after the first authoritative effect. |
| Violation handling | Return the original result or conflict; do not make a second refund/deduction. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-REFUND-001](03-software-requirements-specification.md#dr-refund-001--refund-requestdecisionoutcome); [FR-REFUND-004](03-software-requirements-specification.md#fr-refund-004--partial-sandbox-refund), [FR-REFUND-006](03-software-requirements-specification.md#fr-refund-006--refund-event-uniqueness) |
| Related decisions | [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-REFUND-004 — Refund authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Request, approval and execution/recording roles must follow the agreed policy and cannot be granted implicitly by frontend visibility. |
| Category / approval | REFUND / CONDITIONAL |
| Applicable actors | Eligible party requests; granted reviewer decides; authorised sandbox processor executes; direct parties report/acknowledge only if adopted. |
| Trigger / preconditions | Refund is requested, decided, initiated or its outcome recorded. |
| Required outcome | A request, approval and execution/confirmation each has the distinct authorised actor/process required by policy. |
| Violation handling | Refuse an actor crossing these roles; frontend visibility or a report cannot grant approval/execution power. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-ADMIN-003](03-software-requirements-specification.md#fr-admin-003--refund-oversight); [FR-REFUND-002](03-software-requirements-specification.md#fr-refund-002--refund-decision) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-06, BR-08, BR-10; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found; `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009 |

### RULE-REFUND-005 — Failed refund truth

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A failed or unknown sandbox refund is reported as such, not as a successful reversal. |
| Category / approval | REFUND / CONFIRMED |
| Applicable actors | Refund process records; permitted financial operator recovers; parties see honest status. |
| Trigger / preconditions | Sandbox refund returns failure, times out or yields an unrecognised result. |
| Required outcome | Failed/unknown refund execution stays failed/unknown with its permitted recovery route, independently of an approved decision. |
| Violation handling | Do not label refund completed or apply a confirmed-return net adjustment without the required evidence. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-REFUND-003](03-software-requirements-specification.md#fr-refund-003--full-sandbox-refund), [FR-REFUND-005](03-software-requirements-specification.md#fr-refund-005--failed-refund-handling) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-06; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

### RULE-REFUND-006 — External refund record

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A direct-payment refund record describes money reportedly returned outside Rebook; the platform cannot reverse that transfer itself. |
| Category / approval | REFUND / CONDITIONAL |
| Applicable actors | Permitted refunding party reports; recipient responds if adopted; system attributes evidence only. |
| Trigger / preconditions | Party records or responds to an outside-platform refund under DEC-001/018. |
| Required outcome | If external-refund recording is adopted, the record states who reported/acknowledged the outside return and does not claim Rebook reversed the transfer. |
| Violation handling | Refuse a misleading platform-reversal/provider-confirmation label; retain unknown receipt as unresolved. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-REFUND-007](03-software-requirements-specification.md#fr-refund-007--external-refund-report) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-08, BR-11; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found |

## 19. Dispute Resolution Rules

BR-08 dispute handling remains mandatory even if dashboard priority/scope is unsettled. Reviewer powers/appeals/evidence and refunds require approved authority.

### RULE-DISPUTE-001 — Dispute eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Eligible parties, windows and submission stages follow DEC-017; the capability to handle disputes under BR-08 is mandatory. |
| Category / approval | DISPUTE / CONDITIONAL |
| Applicable actors | Eligible party initiates; other party is affected; authorised review process receives. |
| Trigger / preconditions | A party opens a booking/delivery dispute; DEC-017 eligibility parameters apply. |
| Required outcome | Eligible parties can lodge a dispute at the approved stages/windows; the required BR-08 resolution capability is not removed by dashboard priority. |
| Violation handling | Refuse unrelated/ineligible submission without granting evidence access or silently suppressing mandatory unsuccessful-outcome handling. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DELIVERY-009](03-software-requirements-specification.md#fr-delivery-009--disputed-delivery); [FR-DISPUTE-001](03-software-requirements-specification.md#fr-dispute-001--dispute-submission) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) |
| Source authority | BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/booking.ts:353-448`; `api/routes/bookings.mjs:174-187`; AUD-003/010; Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

### RULE-DISPUTE-002 — Evidence ownership and access

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Dispute evidence retains ownership/provenance and purpose-limited access, with no public disclosure by default. |
| Category / approval | DISPUTE / CONFIRMED |
| Applicable actors | Case party submits permitted evidence; assigned reviewer and other specifically permitted participants read. |
| Trigger / preconditions | Evidence is submitted, viewed, exported or retained/deleted for a case. |
| Required outcome | Evidence remains attributed to its submitter/source and available only to the permitted case audience. |
| Violation handling | Deny unrelated/public access and retain source/ownership evidence rather than copying private documents into logs. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-EVIDENCE-001](03-software-requirements-specification.md#dr-evidence-001--disputereport-evidence); [FR-DISPUTE-002](03-software-requirements-specification.md#fr-dispute-002--dispute-evidence)–[FR-DISPUTE-003](03-software-requirements-specification.md#fr-dispute-003--evidence-access-control) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-08, BR-14; D-02 cited records |
| Current source evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

### RULE-DISPUTE-003 — Impartial review

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | The proposed reviewer does not decide a matter involving its own interests; independent appeal/escalation arrangements need confirmation. |
| Category / approval | DISPUTE / PROPOSED |
| Applicable actors | Review allocator assigns; conflicted reviewer discloses; independent authority is confirmed by policy. |
| Trigger / preconditions | Reviewer is allocated or declares/discovers a conflict of interest; DEC-017 process adopted. |
| Required outcome | If impartial allocation is adopted, a reviewer with the identified conflict does not decide the case; the agreed reassignment/escalation route is recorded. |
| Violation handling | Do not silently self-assign resolution power; leave the case awaiting the permitted alternative reviewer. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DISPUTE-004](03-software-requirements-specification.md#fr-dispute-004--review-assignment) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership) |
| Source authority | BR-08, BR-10; D-02 cited records |
| Current source evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

### RULE-DISPUTE-004 — Resolution authority

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Only an approved authorised reviewer resolves/escalates a dispute; recorded reasons and permitted financial consequences follow policy. |
| Category / approval | DISPUTE / CONDITIONAL |
| Applicable actors | Granted case reviewer decides; parties receive permitted outcome; separate refund/payment processor acts if authorised. |
| Trigger / preconditions | Case review, resolution or escalation decision occurs under DEC-017/018. |
| Required outcome | Only the assigned/granted authority records a reasoned resolution/escalation; financial consequences require their separate approved prerequisites. |
| Violation handling | Reject an ungranted decision and do not treat a resolution note as executed refund or released funds. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DISPUTE-005](03-software-requirements-specification.md#fr-dispute-005--dispute-resolution)–[FR-DISPUTE-006](03-software-requirements-specification.md#fr-dispute-006--escalation) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-08, BR-10; D-02 cited records |
| Current source evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

### RULE-DISPUTE-005 — Resolution history

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A closed dispute retains attributable reasons/outcome and does not erase prior booking/payment evidence. |
| Category / approval | DISPUTE / CONFIRMED |
| Applicable actors | Granted reviewer/process records; permitted parties/operator read retained history. |
| Trigger / preconditions | A case is resolved, closed, corrected or its history retrieved. |
| Required outcome | Closure/history retains the original evidence references and attributable resolutions; later review can distinguish corrections from prior decisions. |
| Violation handling | Refuse silent erasure/replacement and retain earlier booking/payment outcomes within approved lifecycle. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-DISPUTE-001](03-software-requirements-specification.md#dr-dispute-001--dispute-cases); [FR-DISPUTE-005](03-software-requirements-specification.md#fr-dispute-005--dispute-resolution), [FR-DISPUTE-008](03-software-requirements-specification.md#fr-dispute-008--dispute-closure-history) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-08, BR-14; D-02 cited records |
| Current source evidence | Audit AUD-003/004/009; complete API/schema inventories in audit Appendices A/B; no refund implementation found; Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

### RULE-DISPUTE-006 — Appeals

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Appeal eligibility, independence and permitted outcomes apply only when approved and must not silently overwrite previous decisions. |
| Category / approval | DISPUTE / CONDITIONAL |
| Applicable actors | Eligible party appeals; independently authorised reviewer decides; original reviewer is an affected participant only. |
| Trigger / preconditions | A permitted party appeals under approved window/independence rules DEC-017. |
| Required outcome | If appeals are adopted, an eligible appeal has its own linked review/outcome and leaves the original resolution identifiable. |
| Violation handling | Refuse an ineligible appeal or retain pending review; never automatically erase the original decision or transfer money. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DISPUTE-007](03-software-requirements-specification.md#fr-dispute-007--appeal) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) |
| Source authority | BR-08; D-02 cited records |
| Current source evidence | Audit AUD-003/009; `api/domains/marketplace/booking.ts:124-131` contains no dispute states; profile reports are a different domain |

## 20. Reviews and Reputation Rules

Credibility follows eligible completed work, not followers. Requester-only/current one-review/one-reply behaviour is AS-IS; actor/visibility/refund effects need policy confirmation.

### RULE-REVIEW-001 — Completed-work eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Reviews are accepted only for eligible completed bookings; uncompleted or unrelated work cannot generate genuine booking credibility. |
| Category / approval | REVIEW / CONFIRMED |
| Applicable actors | Approved reviewer requests; system checks booking completion/eligibility; creator/viewer receives permitted evidence. |
| Trigger / preconditions | Review eligibility/submission or reputation display is evaluated. |
| Required outcome | Only an eligible completed booking can produce a genuine booking review; unrelated or unfinished work contributes no completed-work credibility. |
| Violation handling | Refuse an ineligible review and leave the creator's eligible review count/rating unchanged. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-REVIEW-001](03-software-requirements-specification.md#dr-review-001--reviews-and-creator-responses); [FR-HUB-008](03-software-requirements-specification.md#fr-hub-008--reputation-display); [FR-REVIEW-001](03-software-requirements-specification.md#fr-review-001--completed-booking-eligibility), [FR-REVIEW-003](03-software-requirements-specification.md#fr-review-003--review-submission) |
| Related decisions | [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-07; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07 |

### RULE-REVIEW-002 — Reviewer policy

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Exact eligible author/representation and visibility rules, including after dispute/refund, remain conditional; the prototype requester-only rule is AS-IS evidence. |
| Category / approval | REVIEW / CONDITIONAL |
| Applicable actors | Requester/approved business representative reviews; system checks that booking's authority; creator is affected. |
| Trigger / preconditions | Review is offered/submitted or author provenance displayed; DEC-037/017/018 applies. |
| Required outcome | The review identifies an authorised author/representation under the approved policy, not merely anyone holding a client/manager role. |
| Violation handling | Refuse another business's representative or unrelated author and disclose no private booking evidence. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-REVIEW-002](03-software-requirements-specification.md#fr-review-002--reviewer-identity) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-07; D-02 cited records |
| Current source evidence | `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07 |

### RULE-REVIEW-003 — Uniqueness

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Duplicate submission by the same eligible author for the same booking does not create duplicate reviews. |
| Category / approval | REVIEW / CONFIRMED |
| Applicable actors | Eligible reviewer submits; review process checks uniqueness/approved edit policy. |
| Trigger / preconditions | A review submission is repeated or conflicts with a previously recorded review. |
| Required outcome | One logical eligible-author/booking review contributes at most once to its count/rating. |
| Violation handling | Return existing/conflict/edit outcome under policy and add no duplicate rating contribution. |
| Current implementation | IMPLEMENTED |
| Related requirements | [DR-REVIEW-001](03-software-requirements-specification.md#dr-review-001--reviews-and-creator-responses); [FR-REVIEW-004](03-software-requirements-specification.md#fr-review-004--duplicate-prevention) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-07; D-02 cited records |
| Current source evidence | `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07 |

### RULE-REVIEW-004 — Creator reply

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Creator responses and their editing/count limits are proposed reputation capabilities; current one-reply behaviour is not automatically approved policy. |
| Category / approval | REVIEW / PROPOSED |
| Applicable actors | Booked creator replies; review author/public audience read the permitted response. |
| Trigger / preconditions | Creator submits/edits a response under the adopted count/edit policy. |
| Required outcome | If creator replies are adopted, the reply is attributed to the booked creator and remains distinct from the reviewer's original text/rating. |
| Violation handling | Refuse another creator's reply or an unapproved edit and preserve the original review. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-REVIEW-005](03-software-requirements-specification.md#fr-review-005--creator-response) |
| Related decisions | [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-07; D-02 cited records |
| Current source evidence | `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07 |

### RULE-REVIEW-005 — Disputed or refunded work

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Dispute/refund effects on eligibility/visibility follow an explicit approved rule, not automatic deletion or automatic continued eligibility. |
| Category / approval | REVIEW / CONDITIONAL |
| Applicable actors | System applies the adopted outcome rule; granted moderator acts within policy; reviewer/creator are affected. |
| Trigger / preconditions | Dispute/refund outcome changes review eligibility or review visibility is re-evaluated. |
| Required outcome | An approved dispute/refund policy explicitly determines any changed review eligibility/visibility; report submission alone makes no such determination. |
| Violation handling | Do not assume automatic deletion or automatic continued eligibility; show the unresolved policy where acceptance is blocked. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-REVIEW-007](03-software-requirements-specification.md#fr-review-007--dispute-and-refund-effects) |
| Related decisions | [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) |
| Source authority | BR-07, BR-08; D-02 cited records |
| Current source evidence | `api/domains/marketplace/reviews.ts:43-88`; `db/migrations/005_marketplace.sql:44-54`; audit BR-07; `api/domains/trust/verification.ts:301-380`; `api/routes/trust.mjs:33-51`; audit portfolio-report domain |

## 21. Earnings and Export Rules

Genuine earnings must distinguish completion/payment evidence, gross/fees/refunds/net and provenance. Simulations never become genuine earnings; self/party reports are not independently certified income.

### RULE-EARN-001 — Genuine paid-work eligibility

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A genuine earnings record relates to completed work with payment evidence meeting the approved eligibility definition; booking approval alone is insufficient. |
| Category / approval | EARN / CONFIRMED |
| Applicable actors | Creator requests record; earnings process classifies; payer/provider supplies only its actual evidence level. |
| Trigger / preconditions | Earnings history/statement is generated or a payment/refund qualification changes. |
| Required outcome | A genuine earnings entry identifies completed work and payment evidence meeting the adopted eligibility definition; work approval alone is insufficient. |
| Violation handling | Exclude ineligible/unconfirmed work from genuine totals and show pending/provenance without a verified-income claim. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-EARN-001](03-software-requirements-specification.md#fr-earn-001--completed-paid-work-record), [FR-EARN-009](03-software-requirements-specification.md#fr-earn-009--no-eligible-earnings) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-EARN-002 — Simulated separation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Simulated/sandbox amounts must not appear as genuine earnings in shareable/exported records. |
| Category / approval | EARN / CONFIRMED |
| Applicable actors | Creator requests; earnings/export process separates evidence classes; permitted recipient reads. |
| Trigger / preconditions | Earnings view/export/share or empty-total calculation runs. |
| Required outcome | Genuine shareable/exported earnings figures contain no sandbox or simulated amount; a separate demo statement is explicitly labelled. |
| Violation handling | Block/correct a mixed genuine total and do not substitute sample work for an empty genuine record. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-EARN-002](03-software-requirements-specification.md#fr-earn-002--simulated-separation), [FR-EARN-009](03-software-requirements-specification.md#fr-earn-009--no-eligible-earnings) |
| Related decisions | No pending policy choice changes this confirmed invariant |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-EARN-003 — Evidence labels

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Self-reported or party-confirmed direct amounts are distinguishable from independently provider-confirmed amounts and are not certified proof of income. |
| Category / approval | EARN / CONFIRMED |
| Applicable actors | System labels evidence; payer reports; intended creator responds only if adopted; recipient interprets the labelled record. |
| Trigger / preconditions | An adopted direct-payment record is displayed or exported in earnings. |
| Required outcome | Whenever direct records are shown, payer report, creator acknowledgement and independent provider confirmation remain distinguishable; none is falsely certified income. |
| Violation handling | Refuse unsupported provider-verified/certified-income labels; direct-recording inclusion remains DEC-001/019. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-EARN-003](03-software-requirements-specification.md#fr-earn-003--direct-payment-labels) |
| Related decisions | [DEC-001](02-requirements-clarification.md#dec-001--payment-model), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-EARN-004 — Historical preservation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed earnings history retains agreed gross/fees/refunds/net and rule provenance rather than recalculating past claims from current configuration. |
| Category / approval | EARN / PROPOSED |
| Applicable actors | Record/calculation process preserves history; creator and permitted reviewer inspect. |
| Trigger / preconditions | Historical earnings are regenerated after fee/service changes or an authorised correction. |
| Required outcome | If historical representation is adopted, regenerated statements retain their transaction-time gross/fees/refunds/net/rule provenance despite current changes. |
| Violation handling | Keep original evidence and attributable corrections rather than silently recomputing past earnings from current rates. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-FINANCE-001](03-software-requirements-specification.md#dr-finance-001--financial-amounts-and-policy-evidence); [FR-EARN-008](03-software-requirements-specification.md#fr-earn-008--historical-integrity) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-EARN-005 — Net refund effect

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Confirmed refunds affect net earnings under the approved record/correction policy while preserving original events. |
| Category / approval | EARN / CONDITIONAL |
| Applicable actors | Financial/earnings process applies policy; creator and authorised reviewer inspect. |
| Trigger / preconditions | Refund completion or adopted external-return evidence qualifies under DEC-018/019. |
| Required outcome | A confirmed eligible refund changes net earnings through the approved linked adjustment and does not erase original gross/payment evidence. |
| Violation handling | Do not apply an unconfirmed or repeated refund as another settled net deduction. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-EARN-005](03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net) |
| Related decisions | [DEC-018](02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) |
| Source authority | BR-11; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-EARN-006 — Owner export and sharing

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Creator records remain accessible/exportable to their owner with authorised sharing and privacy-safe fields; exact public-sharing model remains pending. |
| Category / approval | EARN / CONFIRMED |
| Applicable actors | Creator initiates; export/sharing process limits output; chosen permitted recipient reads. |
| Trigger / preconditions | Creator requests export or adopted sharing; current ownership/audience and eligibility apply. |
| Required outcome | The creator can export their permitted financial records with accurate labels; any sharing follows the approved owner-controlled audience. |
| Violation handling | Deny unrelated access and identify incomplete export or withdrawn share without claiming a complete verified-income record. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-EARN-006](03-software-requirements-specification.md#fr-earn-006--earnings-export)–[FR-EARN-007](03-software-requirements-specification.md#fr-earn-007--shareable-record) |
| Related decisions | [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-11, BR-14; D-02 cited records |
| Current source evidence | `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

## 22. Notification Rules

Essential event set to confirm: contact verification, request, accept/decline, expire/cancel, delivery, revision, approval, dispute and refund updates. SMS/email providers proposed; logging is development only. WhatsApp COULD, push separate.

### RULE-NOTIFY-001 — Event/recipient policy

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Essential verification/booking/expiry/cancellation/delivery/revision/approval/dispute/refund events and intended recipients use the approved event/channel policy. |
| Category / approval | NOTIFY / CONDITIONAL |
| Applicable actors | System selects recipient/channel; parties receive only their permitted message; provider supplies delivery evidence. |
| Trigger / preconditions | Contact proof, booking request/accept/decline/expiry/cancel/delivery/revision/approval/dispute/refund event occurs; DEC-036 mapping approved. |
| Required outcome | Each adopted event produces the permitted recipient/channel outcome for its purpose, distinct from proof of receipt or completion of the business action. |
| Violation handling | Do not route to an unrelated business/user or infer delivery from event creation; preserve the underlying committed action. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-NOTIFY-001](03-software-requirements-specification.md#fr-notify-001--essential-event-notification)–[FR-NOTIFY-002](03-software-requirements-specification.md#fr-notify-002--contact-verification-notification), [FR-NOTIFY-006](03-software-requirements-specification.md#fr-notify-006--preferences) |
| Related decisions | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) |
| Source authority | BR-01, BR-05, BR-08; D-02 cited records |
| Current source evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

### RULE-NOTIFY-002 — Recipient minimisation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Notification content/recipient selection must not reveal another person's private documents, credentials or unrelated business data. |
| Category / approval | NOTIFY / CONFIRMED |
| Applicable actors | System selects/redacts message; intended recipient/provider receives permitted information; subject is protected. |
| Trigger / preconditions | Notification content/address is prepared for an enabled channel. |
| Required outcome | Only the minimum permitted event/contact information reaches the intended authorised recipient/provider. |
| Violation handling | Suppress prohibited private documents/secrets/unrelated records rather than sending them as notification context. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-NOTIFY-001](03-software-requirements-specification.md#dr-notify-001--notificationattempt-information); [FR-NOTIFY-002](03-software-requirements-specification.md#fr-notify-002--contact-verification-notification) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

### RULE-NOTIFY-003 — Delivery truth

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed pending/sent/failed/unknown statuses reflect actual delivery evidence rather than a log entry being treated as receipt. |
| Category / approval | NOTIFY / PROPOSED |
| Applicable actors | Delivery process records; operator/recipient reads permitted status; provider is evidence source. |
| Trigger / preconditions | Provider attempt/result or timeout is received and notification status displayed. |
| Required outcome | If status tracking is adopted, a message's recorded state matches its actual provider evidence; logged/queued is not recipient-delivered. |
| Violation handling | Retain failed/unknown/accepted assurance level and do not fabricate a delivered outcome. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-NOTIFY-001](03-software-requirements-specification.md#dr-notify-001--notificationattempt-information); [FR-AUTH-013](03-software-requirements-specification.md#fr-auth-013--verification-delivery-failure); [FR-NOTIFY-003](03-software-requirements-specification.md#fr-notify-003--delivery-status) |
| Related decisions | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) |
| Source authority | BR-05; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

### RULE-NOTIFY-004 — Retries and duplicates

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed bounded retries preserve logical message identity and visible failure/escalation; duplicate attempts do not silently duplicate business effects. |
| Category / approval | NOTIFY / PROPOSED |
| Applicable actors | Delivery process retries; recipient is affected; granted operator handles exhausted failures. |
| Trigger / preconditions | Message fails, is replayed/retried, or exhausts its approved retry allowance. |
| Required outcome | If retries are adopted, attempts remain linked to one logical message and stop/escalate at approved bounds without repeating business effects. |
| Violation handling | Stop further automatic attempts at the approved bound; report unresolved failure rather than endless retry or a second business transition. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-NOTIFY-004](03-software-requirements-specification.md#fr-notify-004--retry-and-escalation)–[FR-NOTIFY-005](03-software-requirements-specification.md#fr-notify-005--duplicate-notification-control); [NFR-RELIABILITY-002](03-software-requirements-specification.md#nfr-reliability-002--bounded-retry) |
| Related decisions | [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) |
| Source authority | BR-05; D-02 cited records |
| Current source evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

### RULE-NOTIFY-005 — Optional channels

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | WhatsApp remains COULD and unimplemented; optional browser push is separately scoped/permissioned and not a guaranteed universal fallback. |
| Category / approval | NOTIFY / CONDITIONAL |
| Applicable actors | User grants push permission where adopted; system uses configured channel; provider/browser returns evidence. |
| Trigger / preconditions | An optional WhatsApp or browser-push delivery/subscription is requested. |
| Required outcome | WhatsApp/push operate only within their separately approved scope and supported permissions; an absent channel remains visibly unavailable. |
| Violation handling | Do not treat SMS/email interfaces as WhatsApp support or promise push/background delivery on unsupported clients. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-NOTIFY-007](03-software-requirements-specification.md#fr-notify-007--whatsapp-option)–[FR-NOTIFY-008](03-software-requirements-specification.md#fr-notify-008--browser-push-option) |
| Related decisions | [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget), [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications) |
| Source authority | BR-12; D-02 cited records |
| Current source evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent |

## 23. Administration and Moderation Rules

Basic dashboard elevation is unconfirmed. Minimum exception-resolution operations and private access controls still need scoped authority; demo admins are not real provisioning.

### RULE-ADMIN-001 — Administrative least privilege

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Any enabled administrative function requires explicit authorised capability and resource scope; no demo/global role implicitly authorises all private access. |
| Category / approval | ADMIN / CONFIRMED |
| Applicable actors | Granted operator initiates; system checks the particular capability; affected subjects/parties retain privacy. |
| Trigger / preconditions | Administrative queue/read/moderation/booking/refund/escalation action attempted. |
| Required outcome | An enabled staff function admits only its expressly granted purpose/resource operation, without implicit private/financial powers. |
| Violation handling | Refuse the ungranted action; an oversight view does not permit approval, refund execution or unrestricted evidence access. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-ADMIN-002](03-software-requirements-specification.md#fr-admin-002--booking-oversight)–[FR-ADMIN-004](03-software-requirements-specification.md#fr-admin-004--report-oversight), [FR-ADMIN-007](03-software-requirements-specification.md#fr-admin-007--operational-escalation) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009 |

### RULE-ADMIN-002 — Administrative audit evidence

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed administrative actions retain actor/purpose/time/outcome and the decision being authorised without sensitive document copies in logs. |
| Category / approval | ADMIN / PROPOSED |
| Applicable actors | System records permitted audit fields; granted audit reviewer reads; subject is affected. |
| Trigger / preconditions | A granted staff/reviewer action completes/fails and audit evidence is reviewed. |
| Required outcome | If audit records are adopted, a privileged decision is traceable to actor/purpose/target/time/outcome without private document or credential copies. |
| Violation handling | Report missing attribution as incomplete evidence and exclude sensitive payloads from the audit trail. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-ADMIN-001](03-software-requirements-specification.md#dr-admin-001--administrative-activity-evidence); [FR-ADMIN-005](03-software-requirements-specification.md#fr-admin-005--administrative-audit-records); [NFR-SEC-007](03-software-requirements-specification.md#nfr-sec-007--administrative-auditability) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009 |

### RULE-ADMIN-003 — Provisioning and removal

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Staff/reviewer grants, reassignment and removal require the approved provisioning/revocation process and prompt loss of associated permissions. |
| Category / approval | ADMIN / CONDITIONAL |
| Applicable actors | Explicit staff-access/assignment administrator acts; system enforces; affected reviewer loses/gains only the authorised scope. |
| Trigger / preconditions | Provisioning, case reassignment or revocation under DEC-037 is requested. |
| Required outcome | Approved staff/reviewer assignment/removal changes only its scoped capability and revoked authority cannot be used on later actions. |
| Violation handling | Reject self-grant/ungranted provisioning and deny use of a removed capability. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-ADMIN-008](03-software-requirements-specification.md#fr-admin-008--privilege-removal) |
| Related decisions | [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-10, BR-14; D-02 cited records |
| Current source evidence | `api/routes/trust.mjs:35-51`; `api/routes/creator-review.mjs:39-45`; `web/src/features/admin/AdminPages.tsx`; AUD-009 |

## 24. Privacy and Personal Information Rules

This is technical/business-policy support for BR-14, not legal certification. No retention period, processor agreement or responsible named operator is invented. Closure is not sign-out.

### RULE-PRIV-001 — Purpose and minimisation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Personal data collection/use is limited to documented necessary purposes and approved access, without declaring legal compliance. |
| Category / approval | PRIV / CONFIRMED |
| Applicable actors | Data subject supplies information; purpose-authorised process/operator uses minimum data; privacy owner reviews. |
| Trigger / preconditions | Information is requested, recorded, used or added to an interface/export. |
| Required outcome | Every collected field has an approved necessary purpose and permitted audience; unapproved fields are not collected as routine pilot data. |
| Violation handling | Exclude or hold unnecessary/unapproved collection and retain a clear purpose-review dependency without a compliance claim. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-ACCOUNT-001](03-software-requirements-specification.md#dr-account-001--account-information); [FR-AUTH-001](03-software-requirements-specification.md#fr-auth-001--phone-registration); [FR-DATA-001](03-software-requirements-specification.md#fr-data-001--personal-data-access-request); [FR-MATCH-004](03-software-requirements-specification.md#fr-match-004--business-need-description); [NFR-PRIV-001](03-software-requirements-specification.md#nfr-priv-001--purposeminimisation) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/accounts/accounts.ts:107-113,139-196,225-239`; `api/routes/auth.mjs:32-83`; `api/domains/trust/verification.ts:165-204`; AUD-001/002; Audit Sections 19–20; `api/domains/vault/vault.ts:165-179`; `api/domains/accounts/terms.mjs:1-17` |

### RULE-PRIV-002 — User access/correction/export

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Users can request access/correction/export of their information through an authorised process; exact fields/exceptions and response periods require policy confirmation. |
| Category / approval | PRIV / CONFIRMED |
| Applicable actors | Subject initiates; authorised privacy operator verifies scope and responds; record stewards apply accepted corrections. |
| Trigger / preconditions | Subject or representative submits an information-rights request. |
| Required outcome | A proved subject can obtain the permitted access/correction/export outcome while other subjects' information and protected secrets remain excluded. |
| Violation handling | Refuse unproved third-party disclosure and record any approved retained-history/exclusion reason. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-DATA-001](03-software-requirements-specification.md#fr-data-001--personal-data-access-request)–[FR-DATA-003](03-software-requirements-specification.md#fr-data-003--personal-data-export); [NFR-PRIV-002](03-software-requirements-specification.md#nfr-priv-002--user-information-rights) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | Audit Sections 19–20; `api/domains/vault/vault.ts:165-179`; `api/domains/accounts/terms.mjs:1-17` |

### RULE-PRIV-003 — Retention policy

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Retention/deletion triggers and periods require approved per-category policy, including evidence, originals, reviews, history, offline copies and backups; no statutory period is invented. |
| Category / approval | PRIV / CONDITIONAL |
| Applicable actors | Privacy owner approves policy; authorised Data/Cloud/Frontend/Integration stewards execute applicable copies. |
| Trigger / preconditions | Retention review, subject deletion/closure, withdrawal or backup/cache cleanup trigger occurs. |
| Required outcome | Each category's retained/deleted copies follow an approved trigger/period/exception record; failed cleanup is visible and no legal duration is invented. |
| Violation handling | Do not claim full erasure on incomplete cleanup or treat an unset retention period as indefinite approval. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DATA-005](03-software-requirements-specification.md#fr-data-005--retention-execution); [FR-EARN-007](03-software-requirements-specification.md#fr-earn-007--shareable-record); [NFR-PRIV-003](03-software-requirements-specification.md#nfr-priv-003--retentiondeletion); [NFR-RECOVERY-002](03-software-requirements-specification.md#nfr-recovery-002--protected-coordinated-backups) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | Audit Sections 19–20; `api/domains/vault/vault.ts:165-179`; `api/domains/accounts/terms.mjs:1-17`; `api/domains/payments/settlement.mjs:37-114`; `web/src/features/earnings/EarningsPage.tsx`; AUD-007/011 |

### RULE-PRIV-004 — Private evidence control

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Identity, delivery and dispute evidence remains private and accessible only for an approved purpose/capability. |
| Category / approval | PRIV / CONFIRMED |
| Applicable actors | Permitted submitter/participant/reviewer acts within case; system checks audience. |
| Trigger / preconditions | Private evidence is uploaded, retrieved, exported or reviewed. |
| Required outcome | Identity, delivery, report and dispute evidence is visible only to the permitted subject/participant/case-purpose audience. |
| Violation handling | Refuse unrelated retrieval and reveal no private bytes, including through public-profile or diagnostic paths. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-REPORT-002](03-software-requirements-specification.md#fr-report-002--report-evidence-access); [FR-TRUST-009](03-software-requirements-specification.md#fr-trust-009--pending-evidence-handling) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-017](02-requirements-clarification.md#dec-017--dispute-management), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/trust/verification.ts:206-298`; `api/routes/trust.mjs:20-43`; AUD-005; `api/domains/trust/verification.ts:301-380`; `api/routes/trust.mjs:33-51`; audit portfolio-report domain |

### RULE-PRIV-005 — Permission and consent evidence

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Where consent or publication permission is used, its version/purpose/withdrawal handling must be recorded accurately; the draft does not assert consent is the only possible processing basis. |
| Category / approval | PRIV / CONFIRMED |
| Applicable actors | Subject/permission holder decides; system records; approved processor honours scope. |
| Trigger / preconditions | Publication/other permission is sought, recorded, withdrawn or relied on. |
| Required outcome | Permission records identify the subject, item/use/purpose/version and withdrawal treatment; one permission cannot silently authorise another purpose. |
| Violation handling | Keep unpermitted use blocked and do not infer consent from identity approval or unrelated terms acceptance. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [DR-CONSENT-001](03-software-requirements-specification.md#dr-consent-001--permissionsnotices-records); [NFR-PRIV-004](03-software-requirements-specification.md#nfr-priv-004--noticespermission-evidence) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

### RULE-PRIV-006 — Processors and location

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Third-party/cross-border/hosting arrangements require approved purpose/data/location review before sending real personal information. |
| Category / approval | PRIV / CONDITIONAL |
| Applicable actors | Privacy-responsible authority reviews; Integration/Cloud configure only authorised arrangements; subject is affected. |
| Trigger / preconditions | New/changed external sharing, hosting location or cross-border processing is proposed/executed. |
| Required outcome | An adopted processor receives only approved purpose/data fields in the reviewed location arrangement; unresolved third-party use remains gated. |
| Violation handling | Do not send real personal evidence under an unreviewed arrangement or invent an approved jurisdiction/provider. |
| Current implementation | NOT VERIFIED |
| Related requirements | [NFR-PRIV-005](03-software-requirements-specification.md#nfr-priv-005--processors-and-hosting-locations) |
| Related decisions | [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-032](02-requirements-clarification.md#dec-032--deployment-and-environment-verification) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

### RULE-PRIV-007 — Account closure

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Closure, retained obligations, corrections and deletion propagation follow approved policy; sign-out alone is not account deletion. |
| Category / approval | PRIV / CONDITIONAL |
| Applicable actors | Subject initiates; privacy/operator and record stewards execute the approved policy. |
| Trigger / preconditions | Subject requests closure or approved retention/deletion steps complete/fail. |
| Required outcome | Closure is recorded separately from sign-out; deleted, retained and pending-copy outcomes remain distinguishable to the authorised subject/operator. |
| Violation handling | Retain approved obligations with reason, expose incomplete deletion and do not label logout as account erasure. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-DATA-004](03-software-requirements-specification.md#fr-data-004--account-closure-request) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | Audit Sections 19–20; `api/domains/vault/vault.ts:165-179`; `api/domains/accounts/terms.mjs:1-17` |

### RULE-PRIV-008 — Safe logging

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Logs/monitoring/analytics exclude private documents, authentication secrets and financial credentials and minimise personal data. |
| Category / approval | PRIV / CONFIRMED |
| Applicable actors | System redacts; authorised operator reads minimum diagnostic context; subject is protected. |
| Trigger / preconditions | Normal/error/audit/monitoring event is emitted or its output retrieved. |
| Required outcome | Diagnostic/monitoring/analytics outputs contain no private document, authentication secret or financial credential and minimise other personal data. |
| Violation handling | Suppress/redact prohibited payloads and do not copy raw evidence into an error to aid debugging. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [NFR-OBS-001](03-software-requirements-specification.md#nfr-obs-001--structured-correlation); [NFR-SEC-005](03-software-requirements-specification.md#nfr-sec-005--secrets-and-sensitive-logging) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

## 25. PWA and Offline Rules

PWA/offline is proposed; no generic transaction queue creates acceptance/payment/identity/admin authority. Sensitive default cache exclusions apply wherever caching exists; browser eviction/support limitations remain explicit.

### RULE-OFFLINE-001 — Eligibility matrix

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Offline capabilities apply only if PWA/offline scope is approved; binding booking/payment/identity/admin actions require online authority under the proposed matrix. |
| Category / approval | OFFLINE / CONDITIONAL |
| Applicable actors | User launches/chooses; browser/system reports supported capabilities and online-only boundaries. |
| Trigger / preconditions | App installs/launches, connectivity changes or an offline operation is selected; DEC-038/039/040 eligibility matrix applies. |
| Required outcome | If PWA/offline scope is adopted, only approved shell/static/public-content/draft operations are available offline; normal-browser use remains supported. |
| Violation handling | Show fallback/online-required state for unsupported or authoritative operations; never infer universal sync/push support. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-OFFLINE-001](03-software-requirements-specification.md#fr-offline-001--owned-text-drafts), [FR-OFFLINE-005](03-software-requirements-specification.md#fr-offline-005--explicit-authoritative-actions)–[FR-OFFLINE-006](03-software-requirements-specification.md#fr-offline-006--stale-public-content), [FR-OFFLINE-009](03-software-requirements-specification.md#fr-offline-009--background-support-fallback); [FR-PWA-001](03-software-requirements-specification.md#fr-pwa-001--installability)–[FR-PWA-003](03-software-requirements-specification.md#fr-pwa-003--standalone-launch), [FR-PWA-006](03-software-requirements-specification.md#fr-pwa-006--offline-fallback)–[FR-PWA-007](03-software-requirements-specification.md#fr-pwa-007--connectivity-indication), [FR-PWA-009](03-software-requirements-specification.md#fr-pwa-009--compatibility-and-degradation) |
| Related decisions | [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality) |
| Source authority | BR-01, BR-05, BR-06, BR-14; D-02 cited records |
| Current source evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; roadmap PWA architecture tasks remain NOT STARTED; Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented |

### RULE-OFFLINE-002 — Drafts are not transactions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | A local draft or queued retry is not an accepted booking, verified identity or confirmed payment; reconnect must obtain authoritative outcomes. |
| Category / approval | OFFLINE / CONDITIONAL |
| Applicable actors | Author saves/reviews/submits; system rechecks server permission/state; counterparty receives only committed outcome. |
| Trigger / preconditions | Draft save/retry/reconnect/submission occurs for an adopted operation. |
| Required outcome | A saved local draft or pending retry remains non-binding; reconnection revalidates and obtains the explicit authoritative result. |
| Violation handling | Preserve permitted draft/pending status and do not display accepted/paid/verified success without online authority. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-OFFLINE-001](03-software-requirements-specification.md#dr-offline-001--owned-draftspending-local-information); [FR-OFFLINE-001](03-software-requirements-specification.md#fr-offline-001--owned-text-drafts), [FR-OFFLINE-003](03-software-requirements-specification.md#fr-offline-003--reconnection-review), [FR-OFFLINE-005](03-software-requirements-specification.md#fr-offline-005--explicit-authoritative-actions), [FR-OFFLINE-007](03-software-requirements-specification.md#fr-offline-007--retry-state) |
| Related decisions | [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Source authority | BR-05, BR-06; D-02 cited records |
| Current source evidence | Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented |

### RULE-OFFLINE-003 — Account isolation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Where local user data exists it must remain separated by account, including shared-device and account-switch use. |
| Category / approval | OFFLINE / CONFIRMED |
| Applicable actors | Current account owner acts; local-access/cleanup process enforces; next shared-device user is affected. |
| Trigger / preconditions | User saves local data, signs out or switches accounts, then another account opens/retrieves it. |
| Required outcome | Account B cannot read account A's private local drafts/cache/subscriptions after switch/logout; scope does not come from device ownership. |
| Violation handling | Deny cross-account recovery and remove/isolate prior-user data according to the approved cleanup policy. |
| Current implementation | NOT VERIFIED |
| Related requirements | [DR-OFFLINE-001](03-software-requirements-specification.md#dr-offline-001--owned-draftspending-local-information); [FR-NOTIFY-008](03-software-requirements-specification.md#fr-notify-008--browser-push-option); [FR-OFFLINE-002](03-software-requirements-specification.md#fr-offline-002--draft-recovery); [FR-PWA-010](03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup); [NFR-PRIV-006](03-software-requirements-specification.md#nfr-priv-006--offlineshared-device-privacy) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/adapters/messaging.ts:6-24`; audit BR-05/12 and AUD-002; operational booking/WhatsApp delivery absent; `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; roadmap PWA architecture tasks remain NOT STARTED |

### RULE-OFFLINE-004 — Conflict preservation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed conflict handling retains divergent drafts until explicit user resolution rather than silent overwrite or duplicate submission. |
| Category / approval | OFFLINE / PROPOSED |
| Applicable actors | Draft owner selects resolution; synchronisation process presents/preserves versions. |
| Trigger / preconditions | A reconnected/updated local draft conflicts with another stored version under DEC-041. |
| Required outcome | If conflict preservation is adopted, divergent drafts stay recoverable until the owner makes the permitted explicit resolution. |
| Violation handling | Do not silently overwrite either version or create duplicate authoritative work to avoid the conflict. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-OFFLINE-003](03-software-requirements-specification.md#fr-offline-003--reconnection-review)–[FR-OFFLINE-004](03-software-requirements-specification.md#fr-offline-004--conflict-handling) |
| Related decisions | [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Source authority | BR-05, BR-14; D-02 cited records |
| Current source evidence | Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented |

### RULE-OFFLINE-005 — Local cleanup and eviction

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Draft/cache expiration, logout cleanup, browser eviction and recovery limits follow approved policy and must not promise unsupported durability. |
| Category / approval | OFFLINE / CONDITIONAL |
| Applicable actors | User chooses permitted update/recovery; browser may evict; system applies version/account/policy rules. |
| Trigger / preconditions | App update/activation, expiry, logout, storage quota/eviction or draft recovery is handled. |
| Required outcome | Approved cache/draft expiry, update and eviction handling reports what is available/lost; update/logout cannot promise unsupported local durability. |
| Violation handling | Show missing/incomplete recovery and preserve eligible pending work where policy allows; do not recover another account's private draft. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-OFFLINE-002](03-software-requirements-specification.md#fr-offline-002--draft-recovery), [FR-OFFLINE-006](03-software-requirements-specification.md#fr-offline-006--stale-public-content), [FR-OFFLINE-009](03-software-requirements-specification.md#fr-offline-009--background-support-fallback); [FR-PWA-004](03-software-requirements-specification.md#fr-pwa-004--application-update-detection)–[FR-PWA-005](03-software-requirements-specification.md#fr-pwa-005--user-controlled-activation), [FR-PWA-008](03-software-requirements-specification.md#fr-pwa-008--cache-lifecycle), [FR-PWA-010](03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; roadmap PWA architecture tasks remain NOT STARTED; Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented |

### RULE-OFFLINE-006 — Sensitive cache exclusions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | General offline caches must not include identity documents, authentication secrets, private media or sensitive financial records by default; exceptions require explicit justification/privacy review. |
| Category / approval | OFFLINE / CONFIRMED |
| Applicable actors | System excludes prohibited defaults; privacy owner reviews explicit purpose/access/retention exception; user is affected. |
| Trigger / preconditions | Content is considered for local/offline persistence or a sensitive-cache exception is proposed. |
| Required outcome | General caches contain no identity documents, authentication secrets, private media or sensitive financial records by default; any exception has approved justification. |
| Violation handling | Block the unapproved sensitive write and keep it out of general offline storage. |
| Current implementation | NOT VERIFIED |
| Related requirements | [DR-OFFLINE-001](03-software-requirements-specification.md#dr-offline-001--owned-draftspending-local-information); [FR-OFFLINE-008](03-software-requirements-specification.md#fr-offline-008--sensitive-storage-restriction); [FR-PWA-008](03-software-requirements-specification.md#fr-pwa-008--cache-lifecycle), [FR-PWA-010](03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup); [NFR-PRIV-006](03-software-requirements-specification.md#nfr-priv-006--offlineshared-device-privacy) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `web/vite.config.ts:5-23`; `tests/e2e/playwright.config.ts:5-28`; roadmap PWA architecture tasks remain NOT STARTED; Audit frontend/offline assessment; roadmap Section 2.2 proposed matrix; no worker/synchronisation protocol implemented |

## 26. Media Management Rules

Current 5 MiB/50 MiB/100-asset/raster limits are AS-IS, not target quota approval. Public previews and private originals differ; video/audio hosting and resumability require feasibility/cost review.

### RULE-MEDIA-001 — Formats and quotas

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Target allowed formats/file/account sizes and quotas require DEC-020 confirmation; existing 5 MiB/50 MiB/100-file settings are not approved target limits. |
| Category / approval | MEDIA / CONDITIONAL |
| Applicable actors | Owner uploads; validation/storage process checks; product/Cloud/technical leads confirm realistic limits. |
| Trigger / preconditions | Upload selection/validation or usage display runs after DEC-020 limits are approved. |
| Required outcome | Only approved format/file/account limits are applied as target policy; rejection states the applicable type/size/quota condition. |
| Violation handling | Refuse unsupported/oversize/quota-exceeding content without a complete asset or invented higher entitlement. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-MEDIA-001](03-software-requirements-specification.md#fr-media-001--format-and-limit-validation); [FR-VAULT-007](03-software-requirements-specification.md#fr-vault-007--quota-feedback) |
| Related decisions | [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits) |
| Source authority | BR-02; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:94-179`; `api/adapters/storage.ts:18-35`; AUD-017/020; `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-MEDIA-002 — Owner/public permissions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Media download/publication/delivery follows ownership, audience and explicit permission rather than a guessed filename or public URL. |
| Category / approval | MEDIA / CONFIRMED |
| Applicable actors | Owner grants permitted use; public viewer reads permitted copy; requester reads only authorised delivery; system enforces. |
| Trigger / preconditions | Media is uploaded, downloaded, previewed, published or delivered. |
| Required outcome | Original, public-preview and delivery audiences remain distinct; copying or publishing does not grant unrestricted original access. |
| Violation handling | Refuse private-original retrieval by an ungranted viewer and leave ownership/permission unchanged. |
| Current implementation | IMPLEMENTED |
| Related requirements | [FR-MEDIA-003](03-software-requirements-specification.md#fr-media-003--data-light-previews); [NFR-SEC-006](03-software-requirements-specification.md#nfr-sec-006--input-and-file-validation) |
| Related decisions | [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) |
| Source authority | BR-02, BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-MEDIA-003 — Upload recovery

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed progress/cancel/retry/resume/duplicate/integrity behaviour must suit approved media size/data/privacy limits; resumability is conditional on evaluation. |
| Category / approval | MEDIA / PROPOSED |
| Applicable actors | Owner initiates/cancels/retries; storage/processing component records integrity/completion; recipient sees committed delivery only. |
| Trigger / preconditions | Upload starts/progresses/is cancelled/interrupted/retried or adopted resume is requested. |
| Required outcome | If recovery controls are adopted, the owner can distinguish progress, interruption, cancellation and committed completion; a logical retry yields no duplicate completed asset. |
| Violation handling | Keep incomplete transfers incomplete and refuse corrupted/conflicting retry rather than false delivery or original replacement. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-MEDIA-004](03-software-requirements-specification.md#fr-media-004--upload-progress)–[FR-MEDIA-008](03-software-requirements-specification.md#fr-media-008--duplicate-media-operation) |
| Related decisions | [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) |
| Source authority | BR-02; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-MEDIA-004 — Incomplete upload lifecycle

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Expiry/cleanup of abandoned or cancelled uploads follows approved retention/recovery policy without deleting successful originals. |
| Category / approval | MEDIA / CONDITIONAL |
| Applicable actors | Upload/retention process applies policy; owner may recover within approved window. |
| Trigger / preconditions | A transfer is abandoned, cancelled, resumed after expiry or selected for partial cleanup. |
| Required outcome | Abandoned/cancelled partial transfers follow the approved recovery/expiry policy and do not delete a distinct successful original. |
| Violation handling | Reject an expired/foreign resume; report cleanup failure and preserve independently completed content. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-MEDIA-007](03-software-requirements-specification.md#fr-media-007--resumable-transfer), [FR-MEDIA-009](03-software-requirements-specification.md#fr-media-009--deletion-propagation) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-MEDIA-005 — Derivative deletion propagation

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Withdrawal/deletion propagates to eligible public derivatives and caches under the approved policy while preserving justified historical evidence. |
| Category / approval | MEDIA / CONDITIONAL |
| Applicable actors | Owner initiates; storage/cache/record stewards propagate approved removal; viewers/recipients are affected. |
| Trigger / preconditions | Owner withdraws publication, eligible asset deletion completes, or public cache invalidation is due. |
| Required outcome | Eligible withdrawal/deletion removes the corresponding public derivatives/caches under policy and identifies any justified retained evidence. |
| Violation handling | Keep propagation marked incomplete if removal fails; do not erase justified historical evidence without authority. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [FR-HUB-006](03-software-requirements-specification.md#fr-hub-006--unpublishing); [FR-MEDIA-009](03-software-requirements-specification.md#fr-media-009--deletion-propagation) |
| Related decisions | [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `api/domains/creators/hub.ts:158-194,283-391,431-480`; `web/src/features/creator-hub/HubEditor.tsx`; audit Section 9; `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

### RULE-MEDIA-006 — Video/audio scope

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | No video/audio hosting entitlement is inferred from the creative-service categories; approved formats/delivery/cost scope is required. |
| Category / approval | MEDIA / CONDITIONAL |
| Applicable actors | Product confirms use; Cloud/Integration/Frontend/Data/QA evaluate; owner uploads only after adoption. |
| Trigger / preconditions | Owner selects a video/audio asset or product proposes hosting support under DEC-020/011. |
| Required outcome | Video/audio is accepted only for the particular approved private/public use, format, size and affordable delivery scope. |
| Violation handling | Reject unsupported content with guidance; a photography/podcast service category alone grants no storage/streaming entitlement. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-MEDIA-010](03-software-requirements-specification.md#fr-media-010--videoaudio-eligibility) |
| Related decisions | [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits) |
| Source authority | BR-02; D-02 cited records |
| Current source evidence | `api/domains/vault/vault.ts:6-9,85-90,118-179`; `api/domains/creators/hub.ts:158-169,237-241`; AUD-017 |

## 27. Localisation Rules

ZAR/integer cents, Africa/Johannesburg user-facing time and regional phone/area/date/plain-language conventions are proposed/conditional where DEC-051/026 remain pending; additional languages unapproved.

### RULE-LOC-001 — Currency and precision

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed ZAR integer-cent display/calculation conventions retain consistent currency and approved rounding rather than inferred conversions. |
| Category / approval | LOC / PROPOSED |
| Applicable actors | Human financial-policy owner confirms rule; calculation/format process applies; payer/creator reads. |
| Trigger / preconditions | Monetary input/calculation/display/export occurs under DEC-002/051. |
| Required outcome | The adopted regional convention displays ZAR consistently with recorded integer-cent amounts and the separately agreed rounding rule. |
| Violation handling | Refuse ambiguous currency/precision and do not infer an unapproved exchange or rounding conversion. |
| Current implementation | IMPLEMENTED |
| Related requirements | [NFR-LOC-001](03-software-requirements-specification.md#nfr-loc-001--money-representation) |
| Related decisions | [DEC-002](02-requirements-clarification.md#dec-002--commission-structure), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | BR-06, BR-11; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

### RULE-LOC-002 — Regional time

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed user-facing time uses Africa/Johannesburg with consistent timestamp meaning; storage precision/representation remains later design work. |
| Category / approval | LOC / PROPOSED |
| Applicable actors | User supplies local intent; date/time process interprets under approved policy; reader receives context. |
| Trigger / preconditions | An event date/time is entered, stored, displayed or exported under DEC-051. |
| Required outcome | The same event is presented consistently in the adopted Africa/Johannesburg user-facing time without changing its recorded instant. |
| Violation handling | Require correction of ambiguous input and do not silently reinterpret an old event using another client's timezone. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [NFR-LOC-002](03-software-requirements-specification.md#nfr-loc-002--timestamp-meaning) |
| Related decisions | [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | Supplied product principle/scope or D-02 recommendation as classified; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

### RULE-LOC-003 — Phone and service areas

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Phone normalisation and township/service-area eligibility use reviewed regional rules and exceptions; province presence is not pilot-area proof. |
| Category / approval | LOC / CONDITIONAL |
| Applicable actors | User supplies input; validation/discovery process applies DEC-026/051. |
| Trigger / preconditions | Contact/area/date data is normalised or geographic eligibility evaluated. |
| Required outcome | Equivalent permitted phone/area inputs resolve under approved regional rules, and out-of-area exceptions require explicit authority. |
| Violation handling | Reject/clarify ambiguous values rather than guessing an approved phone, township or service-area exception. |
| Current implementation | PARTIALLY IMPLEMENTED |
| Related requirements | [NFR-LOC-003](03-software-requirements-specification.md#nfr-loc-003--regional-phonearealanguage) |
| Related decisions | [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | BR-01, BR-02, BR-03; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

### RULE-LOC-004 — Language scope

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Accessible plain-language presentation is retained; multilingual pilot support is not approved and requires explicit scope confirmation. |
| Category / approval | LOC / CONDITIONAL |
| Applicable actors | Product confirms language scope; Frontend/content reviewers prepare accessible text; users read. |
| Trigger / preconditions | User-facing text/localisation is proposed or a language option is presented. |
| Required outcome | Plain-language accessible content remains the baseline; extra pilot languages require explicit inclusion and reviewed content. |
| Violation handling | Do not advertise an unapproved language or substitute unreadable/unsupported text for required task guidance. |
| Current implementation | NOT VERIFIED |
| Related requirements | [NFR-LOC-003](03-software-requirements-specification.md#nfr-loc-003--regional-phonearealanguage) |
| Related decisions | [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-051](02-requirements-clarification.md#dec-051--localisation) |
| Source authority | Supplied product principle/scope or D-02 recommendation as classified; D-02 cited records |
| Current source evidence | D-01 static inventory/control assessment; D-03 linked data/quality evidence |

## 28. Pilot Analytics Rules

BR-13 remains COULD with proposed SHOULD unconfirmed. Metric numerator/denominator/cohort/time windows and weekly reporting remain DEC-023 decisions; no real pilot counts are fabricated.

### RULE-ANALYTICS-001 — Metric definitions

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Booking/conversion/repeat/time-to-first/dispute metrics use agreed event/denominator/cohort/time-window definitions. |
| Category / approval | ANALYTICS / CONDITIONAL |
| Applicable actors | Authorised analyst requests; reporting process calculates defined aggregates. |
| Trigger / preconditions | Pilot booking/conversion/repeat/time-to-first/dispute metric is requested under DEC-006/023. |
| Required outcome | An adopted report identifies its approved event/cohort/denominator/window definition so its count/rate can be reconciled to eligible records. |
| Violation handling | Mark undefined inputs/denominators as unavailable and do not fabricate conversion/adoption values. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-ANALYTICS-001](03-software-requirements-specification.md#dr-analytics-001--pilot-measurement-information); [FR-ANALYTICS-001](03-software-requirements-specification.md#fr-analytics-001--booking-measures)–[FR-ANALYTICS-005](03-software-requirements-specification.md#fr-analytics-005--dispute-frequency) |
| Related decisions | [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions) |
| Source authority | BR-13; D-02 cited records |
| Current source evidence | `docs/rebook/pilot-proposal.md:52-64`; audit AUD-018; no dedicated analytics route/entity/test found |

### RULE-ANALYTICS-002 — Demo exclusion

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Proposed pilot reports exclude fictional/demo/test activity so reported usage cannot be mistaken for real participation. |
| Category / approval | ANALYTICS / PROPOSED |
| Applicable actors | Reporting process distinguishes cohort/source labels; analyst and audience receive accurate scope. |
| Trigger / preconditions | Analytics ingests events or produces a genuine-versus-demo report. |
| Required outcome | If the exclusion proposal is adopted, adding marked fictional/demo/test events leaves genuine pilot totals unchanged; demonstration reports remain labelled. |
| Violation handling | Do not present mixed/demo activity as real adoption; correct the report or explicitly label its demonstration scope. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-ANALYTICS-007](03-software-requirements-specification.md#fr-analytics-007--demo-exclusion) |
| Related decisions | [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions) |
| Source authority | BR-13; D-02 cited records |
| Current source evidence | `docs/rebook/pilot-proposal.md:52-64`; audit AUD-018; no dedicated analytics route/entity/test found |

### RULE-ANALYTICS-003 — Aggregate privacy

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Where analytics is enabled, reporting minimises personal data and uses authorised anonymous/appropriately aggregated outputs. |
| Category / approval | ANALYTICS / CONFIRMED |
| Applicable actors | Granted analyst/requested audience reads; reporting process limits detail; subjects are protected. |
| Trigger / preconditions | Metric report is produced/shared/exported or its underlying data requested. |
| Required outcome | An enabled report exposes only audience-permitted aggregate/minimised data; detailed subject records remain protected. |
| Violation handling | Deny ungranted identifiable source access and remove unnecessary private fields from the report. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [DR-ANALYTICS-001](03-software-requirements-specification.md#dr-analytics-001--pilot-measurement-information); [FR-ANALYTICS-006](03-software-requirements-specification.md#fr-analytics-006--aggregated-reporting) |
| Related decisions | [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) |
| Source authority | BR-14; D-02 cited records |
| Current source evidence | `docs/rebook/pilot-proposal.md:52-64`; audit AUD-018; no dedicated analytics route/entity/test found |

### RULE-ANALYTICS-004 — Reporting periods

| Rule field | Definition / authority boundary |
|---|---|
| Rule statement | Report cadence/periods and audiences require DEC-023 confirmation; weekly reporting is a recommendation, not an approved obligation. |
| Category / approval | ANALYTICS / CONDITIONAL |
| Applicable actors | Product/operational owner confirms cadence; authorised reporting process and analyst prepare it. |
| Trigger / preconditions | Report is scheduled/requested/shared under the chosen measurement policy. |
| Required outcome | An adopted report states the period/cadence and audience approved under DEC-023; a weekly cadence remains a recommendation. |
| Violation handling | Do not invent a reporting deadline or reuse one period's result as though it described another. |
| Current implementation | NOT IMPLEMENTED |
| Related requirements | [FR-ANALYTICS-001](03-software-requirements-specification.md#fr-analytics-001--booking-measures) |
| Related decisions | [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions) |
| Source authority | BR-13; D-02 cited records |
| Current source evidence | `docs/rebook/pilot-proposal.md:52-64`; audit AUD-018; no dedicated analytics route/entity/test found |

## 29. Business Decision Tables

The following 14 tables project 78 condition rows for review; they are **not new DEC records, approved policies, state-machine designs or duplicate rule definitions**. Prototype evidence, confirmed capability and proposed/conditional outcomes remain separate. TBC exceptions reference the existing decision; no artificial certainty or automatic financial effect is introduced.

### DT-01 — Account and verification eligibility

Rule dependencies: [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Valid phone registration; cohort rules agreed | No phone-only signup path | CONFIRMED phone registration capability; actor/age/contact parameters follow approved policy | BR-01; DEC-010/021/022/026/037 |
| Valid/unused/unexpired challenge | Code validation exists, real delivery logger only | CONFIRMED validity gate; operational delivery still missing | DEC-010/037; no target TTL/attempt number chosen |
| Invalid/expired/reused proof | Prototype rejects under its current settings | Reject proof with no false verification; exact settings pending | RULE-AUTH-002 |
| Incomplete identity case or informal business without approved alternative | Prototype manual ID/selfie and CIPC-oriented gate | CONDITIONAL incomplete/reject/resubmit/trading route; no automatic age/registration exception approved | DEC-003/021/024 |
| Verification outcome obtained | Manual review AS-IS | Do not label identity/trading assurance as creative quality or independent authorship | RULE-TRUST-002 |

### DT-02 — Service publication eligibility

Rule dependencies: [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility), [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-HUB-001](#rule-hub-001--publication-consent).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Owned valid service; required current prototype verification/review gate satisfied | Identity gate and optional creator-review checks exist | CONFIRMED publication capability; exact target gates CONDITIONAL | DEC-003/004/027 |
| Unowned service or missing required permission | Owner/consent checks exist | Deny unauthorised publication; approved target grant policy still needed | BR-14; RULE-ROLE-001 |
| Owner verified but quality not assessed | Identity badge may exist | No claim that identity proves talent; extra publication review not automatically mandatory | DEC-027 |
| Profile/item hidden or consent withdrawn | Public-copy/visibility mechanisms exist | Remove from eligible public discovery under approved cache/moderation lifecycle | DEC-024/027 |

### DT-03 — Booking eligibility

Rule dependencies: [RULE-BOOK-001](#rule-book-001--booking-eligibility), [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-ROLE-002](#rule-role-002--business-membership).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Specific business membership, current contact gates and public service valid | Manager membership and email+phone contact gates AS-IS | CONFIRMED booking capability; exact target contact/business eligibility CONDITIONAL | DEC-003/021/037 |
| Individual client owns request | Client role path exists | Pilot inclusion/contact/area policy CONDITIONAL, not approved solely by code | DEC-022/026 |
| Different business/unowned target or invalid session | Current scope denials exist | Deny unauthorised action; no implicit cross-business/admin power | BR-14 |
| Unavailable/private/stale service or agreement changed | Some current checks exist | Revalidate online; reject/review stale selection rather than commit guessed terms | DEC-028/041 |
| Conditional hired job | Existing hire creates requested booking | Only if DEC-009 included; preserve coherent job/application/booking result | DEC-009/028 |

### DT-04 — Booking cancellation eligibility

Rule dependencies: [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation), [RULE-REFUND-001](#rule-refund-001--refund-eligibility).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Before acceptance; requester asks cancellation | No cancellation action in audited booking lifecycle | MUST support unsuccessful outcomes; exact right/result CONDITIONAL | DEC-016/018 |
| After acceptance; no work started | No cancellation workflow | Eligibility/reasons/notifications/refund result TBC, not automatic full refund | DEC-016/018/036 |
| Work started/partial delivery | Positive delivery/revision only | Work valuation and full/partial/no-refund consequence TBC | DEC-016/017/018 |
| Creator cancellation or mutual cancellation | No implemented route | Record authorised reason/outcome under agreed policy; preserve history | DEC-016/018/028 |
| Completed/already cancelled/disputed case | No general cancellation state policy | Reject or route approved exception; never silently rewrite completed evidence | DEC-016/017/018 |

### DT-05 — Booking expiration outcomes

Rule dependencies: [RULE-BOOK-008](#rule-book-008--acceptance-window), [RULE-BOOK-010](#rule-book-010--expiration-outcome).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Request awaits response before agreed deadline | Requested persists indefinitely | Pending request; no invented auto-expiry cutoff | DEC-014 |
| Response window elapsed or service start makes request stale | No booking expiration path | CONDITIONAL expiration/reminder/reissue policy; proposed 24h ending earlier before start remains unapproved | DEC-014/016/036 |
| Expired request reissued or job reopened | No complete recovery after unsuccessful booking | Recheck availability/agreement/actor; recovery TBC | DEC-009/014/016/028 |
| Deadline signal duplicated or response concurrent | No complete version/expiry policy | One authoritative outcome, explicit conflict/reconciliation, no false payment/completion | RULE-BOOK-006; DEC-041 |

### DT-06 — Delivery and revision outcomes

Rule dependencies: [RULE-DELIVERY-002](#rule-delivery-002--delivery-eligibility), [RULE-DELIVERY-003](#rule-delivery-003--approval-authority), [RULE-DELIVERY-004](#rule-delivery-004--revision-allowance), [RULE-DELIVERY-005](#rule-delivery-005--silence-is-not-financial-approval).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Eligible creator submits/re-submits; file succeeds | Delivered/changes_requested loop exists | Record private delivery/version, retain prior justified evidence | DEC-015/028 |
| Eligible requester explicitly approves delivered version | Current approve action exists | Work approval recorded; sandbox release has separate approved prerequisites; real payment not inferred | DEC-001/015 |
| Requester asks changes within adopted allowance | Changes_requested exists, no final target count/deadline | Apply agreed allowance/feedback; proposed scope changes require agreement | DEC-015/028 |
| Client silent for proposed 72h or creator fails proposed 24h acknowledgement | No timeout/escalation workflow | Durations unconfirmed; reminders/escalation TBC; no silent approval/release | DEC-015/025/036 |
| Delivery rejected/disputed/invalid access | No complete dispute/refund path | Approved dispute/escalation and private evidence handling; no financial consequence invented | DEC-017/018/024 |

### DT-07 — Payment and booking status relationships

Rule dependencies: [RULE-PAY-001](#rule-pay-001--sandbox-obligation), [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Booking requested | No actual payment initiation | No payment proof implied; sandbox attempt is distinct | BR-06; DEC-001 |
| Booking accepted with prototype secured flag | Simulated secured flag assigned locally | SIMULATED only; target held status requires adopted sandbox evidence | BR-06 |
| Booking approved | Current settlement calculated on read | Work approval alone is not genuine/provider payment or a financial event ledger | DEC-001/019 |
| Sandbox funds held, explicit work approval and every current release prerequisite satisfied | Only local simulation today | Authorised process demonstrates sandbox release/result; creator acceptance alone is insufficient; any adopted dispute restriction must be satisfied | BR-06; DEC-001/015/017 |
| Payment unknown/failed or conflicting concurrent result | No complete target event/reconciliation path | Do not invent paid/released status; retain/reconcile explicit outcome | DEC-001/041 |

### DT-08 — Sandbox versus direct-payment behaviour

Rule dependencies: [RULE-PAY-001](#rule-pay-001--sandbox-obligation), [RULE-PAY-006](#rule-pay-006--direct-payment-recording), [RULE-PAY-007](#rule-pay-007--receipt-confirmation), [RULE-PAY-008](#rule-pay-008--no-live-platform-payments).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Sandbox financial demonstration | Local simulation is not a complete sandbox | CONFIRMED BR-06 MUST initiation/hold/release/failure/refund; provider/model pending | DEC-001; ADR-005 |
| Payer reports actual outside payment | Not implemented | CONDITIONAL report only; no platform money movement | DEC-001/019 |
| Creator acknowledges outside receipt | Not implemented | CONDITIONAL acknowledgement; label party evidence, not independent provider verification | DEC-001/019 |
| Outside refund reported | Not implemented | Record only if adopted; cannot reverse transfer directly | DEC-001/018 |
| Live platform payment requested | No live processing | WONT FOR THIS PILOT; decline live path without treating direct recording as processing | Explicit pilot exclusion |

### DT-09 — Refund eligibility and outcomes

Rule dependencies: [RULE-REFUND-001](#rule-refund-001--refund-eligibility), [RULE-REFUND-002](#rule-refund-002--full-or-partial-amounts), [RULE-REFUND-003](#rule-refund-003--no-duplicate-refund-effect), [RULE-REFUND-004](#rule-refund-004--refund-authority), [RULE-REFUND-005](#rule-refund-005--failed-refund-truth), [RULE-REFUND-006](#rule-refund-006--external-refund-record).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Creator decline or creator cancellation | No refunds implemented | Eligibility/full/partial/no-refund amount TBC; no automatic percentage | DEC-016/018 |
| Client cancellation before/after acceptance | No refund workflow | Stage-dependent eligibility/refund authority TBC | DEC-016/018 |
| Work started, partial work or rejected delivery | No refund workflow | Evidence/valuation and partial/full/refused outcome TBC | DEC-017/018 |
| Non-delivery or reported no-show | No resolution/refund workflow | Allegation/review then approved financial outcome; no automatic guilt/refund | DEC-016/017/018 |
| Mutual cancellation or dispute resolution | No implemented financial result | Approved reasoned refund decision determines any outcome; percentages/deadlines TBC | DEC-017/018 |
| Authorised full sandbox refund | Not implemented | CONFIRMED refund demonstration with attributable success/failure; eligibility parameters pending | BR-06; DEC-018 |
| Partial sandbox refund | Not implemented | CONDITIONAL approved partial amount and remaining eligible balance; never above approved refundable base | DEC-018 |
| Duplicate event/already-refunded logical amount | Not implemented | No repeated effect; show existing/conflict result, preserve prior outcome | RULE-REFUND-003 |
| Failed/unknown sandbox refund | Not implemented | Truthful failure/unknown plus approved retry/escalation; no successful net adjustment inferred | DEC-018 |
| Direct outside refund report/acknowledgement | Not implemented | CONDITIONAL evidence record only; no platform reversal or independent verification claim | DEC-001/018/019 |

### DT-10 — Dispute resolution outcomes

Rule dependencies: [RULE-DISPUTE-001](#rule-dispute-001--dispute-eligibility), [RULE-DISPUTE-002](#rule-dispute-002--evidence-ownership-and-access), [RULE-DISPUTE-003](#rule-dispute-003--impartial-review), [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority), [RULE-DISPUTE-005](#rule-dispute-005--resolution-history), [RULE-DISPUTE-006](#rule-dispute-006--appeals).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Eligible party submits permitted concern/evidence | Booking disputes absent; profile reports differ | Mandatory capability; eligibility/window/evidence rules TBC | DEC-017/024 |
| Unauthorised evidence request, or a separately identified reviewer conflict | No booking-dispute role system | Refuse ungranted disclosure; if the proposed impartial-review policy is adopted, refer the conflicted case to its approved allocator/escalation route | BR-14; DEC-013/017/025/037 |
| Authorised reviewer finds resolution | No booking-dispute resolution | Record approved reasons/outcome; financial consequence separately authorised | DEC-017/018 |
| Unresolved case or appeal requested | No implemented path | Escalation/appeal rights/independence/windows TBC; preserve original decision | DEC-017/025 |
| Case closed | No implemented booking-dispute history | Retain permitted reason/history and approved evidence lifecycle; closure does not erase transactions | DEC-017/024 |

### DT-11 — Earnings eligibility

Rule dependencies: [RULE-EARN-001](#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-002](#rule-earn-002--simulated-separation), [RULE-EARN-003](#rule-earn-003--evidence-labels), [RULE-EARN-004](#rule-earn-004--historical-preservation), [RULE-EARN-005](#rule-earn-005--net-refund-effect).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Work not completed | Current export requires approved booking | Exclude from genuine completed-paid statement | BR-11; DEC-019 |
| Completed booking with simulated/sandbox amount | Current simulated CSV/history exists | Separate labelled demonstration only; exclude genuine earnings totals | BR-11 |
| Completed work with payer report only | Not implemented | Label self-reported; eligibility for any genuine/shareable statement TBC, no certified-income claim | DEC-001/019 |
| Completed work with creator receipt acknowledgement | Not implemented | Label party-confirmed; not provider-verified; exact eligibility/share audience pending | DEC-001/019/024 |
| Independent payment evidence if later permitted | No provider-confirmed real flow | Evidence class distinct; does not authorise live platform processing/provider selection | DEC-001/019 |
| Confirmed eligible refund or correction | No durable net/refund history | Apply approved net adjustment, preserve original events and rule provenance | DEC-002/018/019/028 |

### DT-12 — Review eligibility

Rule dependencies: [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility), [RULE-REVIEW-002](#rule-review-002--reviewer-policy), [RULE-REVIEW-003](#rule-review-003--uniqueness), [RULE-REVIEW-004](#rule-review-004--creator-reply), [RULE-REVIEW-005](#rule-review-005--disputed-or-refunded-work).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Eligible completed booking, eligible author | Prototype requester-only approved-work review | CONFIRMED completed-work restriction; exact target author/representation policy pending | BR-07; DEC-017/019 |
| Uncompleted/unrelated booking or unauthorised author | Current denial exists | Reject ineligible review; no work credibility fabricated | BR-07 |
| Repeated same eligible author/booking submission | Current one-review booking key | No duplicate logical review; exact target cardinality/author set not inferred solely from code | RULE-REVIEW-003 |
| Creator response | Current one reply | PROPOSED capability; editing/count policy pending, no automatic adoption of one-reply limit | DEC-027 |
| Disputed/refunded booking with a review | No complete booking exception/review policy | Apply only the approved eligibility/visibility consequence; no automatic deletion or assumed continued eligibility | DEC-017/018 |
| Reported review without an authorised moderation decision | Profile/review moderation is separate from booking dispute outcome | Report enters the approved moderation route; the report alone removes no review and changes no rating or refund | DEC-013/027 |

### DT-13 — Offline operation eligibility

Rule dependencies: [RULE-OFFLINE-001](#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-002](#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-003](#rule-offline-003--account-isolation), [RULE-OFFLINE-004](#rule-offline-004--conflict-preservation), [RULE-OFFLINE-005](#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](#rule-offline-006--sensitive-cache-exclusions).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Shell/static assets previously loaded | No implemented PWA offline path | PROPOSED cached shell/static fallback, bounded/versioned | DEC-038/039/040 |
| Previously cached public profiles | No implemented offline cache | Limited stale-marked approved content only | DEC-024/039 |
| Job/portfolio/booking text draft | No implemented recovery/sync | Permitted local preparation if scope adopted, not publication/booking authority | DEC-009/038/039 |
| Pending media preparation | No adopted quota/private storage policy | CONDITIONAL under approved privacy/quota/eviction/recovery policy | DEC-020/024/039/050 |
| Booking acceptance/confirmation, payment/refund, identity or admin action | Current routes online | Proposed matrix keeps authoritative action online; no success inferred from cached/local state | DEC-039/041 |
| Reconnection with stale/conflicting draft | No sync protocol | Proposed preserve alternatives/user resolution, idempotent explicit authoritative confirmation | DEC-041 |
| Logout/account switch/storage eviction | No complete offline lifecycle | Account isolation, approved cleanup and honest recovery limits; no prohibited sensitive default cache | DEC-024/039/041 |

### DT-14 — Media publication and access eligibility

Rule dependencies: [RULE-VAULT-001](#rule-vault-001--original-ownership), [RULE-VAULT-002](#rule-vault-002--original-integrity), [RULE-HUB-001](#rule-hub-001--publication-consent), [RULE-HUB-002](#rule-hub-002--public-copy-boundary), [RULE-MEDIA-001](#rule-media-001--formats-and-quotas), [RULE-MEDIA-005](#rule-media-005--derivative-deletion-propagation), [RULE-MEDIA-006](#rule-media-006--videoaudio-scope).

| Conditions | Existing prototype evidence | Confirmed / proposed / conditional outcome | Authority / unresolved exceptions |
|---|---|---|---|
| Owner requests private original/download/export | Owner-only Vault code exists | Permitted owned access; no default public exposure | BR-14; DEC-007/024 |
| Owned sample with explicit publication permission and eligible profile | Public re-encoded copies exist | Public derivative only, preserve original/integrity and permitted metadata boundary | BR-02/14; DEC-027 |
| Unowned/unconsented/private/hidden sample | Current owner/public eligibility gates | Deny inappropriate publication/public access | RULE-HUB-001/002 |
| Unpublished/deleted sample or revoked permission | Public-copy deletion exists; full cache/backup lifecycle incomplete | Apply approved derivative/cache/retention propagation; original separate | DEC-024/028 |
| Oversize/unsupported media | Current 5 MiB/50 MiB/100/raster settings | Reject under approved target limits once set; AS-IS caps do not approve target/video/audio scope | DEC-020/050 |
| Video/audio upload/delivery | Limited sample-review video path differs from ordinary public portfolios | No ordinary hosting entitlement; approved type/audience/cost/privacy required | DEC-011/020/024 |

## 30. Rule Exceptions and Escalation

Unresolved conditions are explicit DEC dependencies, not permission to invent a default. The confirmed minimum constraints (privacy, genuine versus simulated truth, no AI financial authority, no duplicate financial effect, mandatory BR-08 outcomes and sandbox BR-06) remain applicable independently of optional dashboard/identity/PWA scope.

| Unresolved exception | Required treatment / pending authority |
|---|---|
| Eligibility/actor/grant not agreed | Record policy dependency, deny unauthorised access and obtain DEC-013/021/022/025/037 response; no implied new role |
| Timeout/non-response/urgent work | Preserve known state/evidence; use only approved reminder/expiry/escalation; proposed durations not adopted |
| Partial work/no-show/refund disagreement | Separate allegations, reviewer findings and financial authority under DEC-016/017/018 |
| Stale/duplicate/concurrent request | Reconcile authoritative state/logical identity; do not silently create another booking/payment/refund |
| Provider unavailable/unknown money result | Report actual failure/unknown, preserve reference and use approved retry/escalation; never infer success |
| Sensitive evidence/retention conflict | Obtain privacy/operator review DEC-024/030; no guessed legal duration, public exposure or automatic evidence destruction |
| Media/offline quota, eviction or version conflict | Preserve permitted work where possible, explain loss/unsupported limits and require approved recovery; no durability guarantee |
| Operational ownership unresolved | Route through PM/approved authority DEC-025/035; do not invent staffed hours, named approver or automated financial adjudication |

Future exception records need the case/actor/evidence, applicable rule/version, authorised reason/outcome, privacy controls and downstream work/payment/notification effects. No actual case or stakeholder response is created here.

## 31. Outstanding Policy Decisions

D-02 remains the sole full register. One PostgreSQL engine outcome is approved, while 37 stakeholder decisions and 13 technical evaluations remain open. Remaining version/access/hosting/Docker/migration/CI/recovery choices stay within DEC-044; the approval is not a business-rule or provider decision.

Critical policy dependencies include payment model/commission, identity assurance/no-document handling, BR-09/10/13 priorities, cohort/area/individual/informal eligibility, publication rules, booking response/review/revision/cancellation/no-show, agreement content/amendments, refund/dispute authority/appeals, genuine earnings eligibility, privacy lifecycle/processor responsibility, notification events/channels, media limits/recovery, offline scope/conflicts and analytics definitions. Appendix B maps existing IDs without duplicating questions.

Recommendations remain recommendations: commission-free actual pilot work, configurable sandbox fees, 10% total/equal split evaluation; 24-hour response, 72-hour review and 24-hour acknowledgement; external outcome-only verification; minimum administration; direct-first booking; PWA/drafts; weekly aggregates; TDD/Make/Docker/engineering conventions. No named stakeholder responses, policy approval, provider capabilities or pricing are invented.

## 32. Business Rule Traceability Matrix

The authoritative reverse requirement links are in each rule definition. D-03 supplies the forward links, named ACs and future methods. Contiguous linked requirement ranges denote exactly the actual consecutive IDs in that namespace; disjoint IDs/runs are separate. A confirmed capability does not promote a proposed/conditional rule into approved policy.

### 32.1 Original BR to rule coverage

| BR | Relevant rules (scope/class preserved) | Requirement/verification route |
|---|---|---|
| BR-01 | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity), [RULE-AUTH-004](#rule-auth-004--recovery-assurance), [RULE-AUTH-005](#rule-auth-005--duplicate-registration), [RULE-NOTIFY-001](#rule-notify-001--eventrecipient-policy), [RULE-OFFLINE-001](#rule-offline-001--eligibility-matrix), [RULE-LOC-003](#rule-loc-003--phone-and-service-areas) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-02 | [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-VAULT-001](#rule-vault-001--original-ownership), [RULE-VAULT-002](#rule-vault-002--original-integrity), [RULE-VAULT-005](#rule-vault-005--fingerprint-meaning), [RULE-HUB-001](#rule-hub-001--publication-consent), [RULE-HUB-002](#rule-hub-002--public-copy-boundary), [RULE-HUB-003](#rule-hub-003--visibility-and-moderation), [RULE-SERVICE-001](#rule-service-001--human-price-authority); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-03 | [RULE-SERVICE-004](#rule-service-004--geographical-eligibility), [RULE-MATCH-001](#rule-match-001--eligible-public-discovery), [RULE-JOB-001](#rule-job-001--job-scope-guard), [RULE-JOB-002](#rule-job-002--application-authority), [RULE-LOC-003](#rule-loc-003--phone-and-service-areas) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-04 | [RULE-MATCH-002](#rule-match-002--explain-relevant-suggestions), [RULE-MATCH-003](#rule-match-003--no-ai-discovery-fallback), [RULE-AI-001](#rule-ai-001--human-content-approval) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-05 | [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-SERVICE-002](#rule-service-002--service-edits-do-not-rewrite-agreements), [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility), [RULE-JOB-001](#rule-job-001--job-scope-guard), [RULE-JOB-002](#rule-job-002--application-authority), [RULE-JOB-003](#rule-job-003--hiring-authority), [RULE-JOB-004](#rule-job-004--job-recovery), [RULE-BOOK-001](#rule-book-001--booking-eligibility); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-06 | [RULE-SERVICE-001](#rule-service-001--human-price-authority), [RULE-AI-003](#rule-ai-003--no-ai-financial-authority), [RULE-DELIVERY-003](#rule-delivery-003--approval-authority), [RULE-DELIVERY-005](#rule-delivery-005--silence-is-not-financial-approval), [RULE-PAY-001](#rule-pay-001--sandbox-obligation), [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release), [RULE-PAY-004](#rule-pay-004--idempotent-financial-events); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-07 | [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility), [RULE-REVIEW-002](#rule-review-002--reviewer-policy), [RULE-REVIEW-003](#rule-review-003--uniqueness), [RULE-REVIEW-004](#rule-review-004--creator-reply), [RULE-REVIEW-005](#rule-review-005--disputed-or-refunded-work) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-08 | [RULE-JOB-004](#rule-job-004--job-recovery), [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-006](#rule-book-006--duplicate-and-concurrent-actions), [RULE-BOOK-007](#rule-book-007--booking-history), [RULE-BOOK-008](#rule-book-008--acceptance-window), [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation), [RULE-BOOK-010](#rule-book-010--expiration-outcome), [RULE-BOOK-011](#rule-book-011--no-show-outcome); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-09 | [RULE-TRUST-001](#rule-trust-001--verification-capability), [RULE-TRUST-002](#rule-trust-002--identity-is-not-quality), [RULE-TRUST-003](#rule-trust-003--no-document-storage-objective), [RULE-TRUST-005](#rule-trust-005--informal-business-evidence), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility), [RULE-BOOK-001](#rule-book-001--booking-eligibility) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-10 | [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-ROLE-003](#rule-role-003--privileged-capability-grants), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-HUB-003](#rule-hub-003--visibility-and-moderation), [RULE-REFUND-004](#rule-refund-004--refund-authority), [RULE-DISPUTE-003](#rule-dispute-003--impartial-review), [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority), [RULE-ADMIN-001](#rule-admin-001--administrative-least-privilege); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-11 | [RULE-VAULT-003](#rule-vault-003--portable-owned-records), [RULE-SERVICE-002](#rule-service-002--service-edits-do-not-rewrite-agreements), [RULE-BOOK-003](#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](#rule-book-004--agreement-content), [RULE-BOOK-005](#rule-book-005--amendment-consent), [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-PAY-005](#rule-pay-005--reconciliation-evidence), [RULE-PAY-006](#rule-pay-006--direct-payment-recording); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-12 | [RULE-NOTIFY-005](#rule-notify-005--optional-channels) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-13 | [RULE-ANALYTICS-001](#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-002](#rule-analytics-002--demo-exclusion), [RULE-ANALYTICS-004](#rule-analytics-004--reporting-periods) | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |
| BR-14 | [RULE-AUTH-003](#rule-auth-003--session-validity), [RULE-AUTH-004](#rule-auth-004--recovery-assurance), [RULE-AUTH-005](#rule-auth-005--duplicate-registration), [RULE-ROLE-001](#rule-role-001--resource-ownership), [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-ROLE-003](#rule-role-003--privileged-capability-grants), [RULE-ROLE-004](#rule-role-004--multiple-roles-preserve-scope), [RULE-TRUST-002](#rule-trust-002--identity-is-not-quality); additional rules carry this BR in their source fields | D-03 original BR table/Section 23.1 and linked requirement ACs; no implementation/approval implied |

### 32.2 Original audit findings and justified non-applicability

| Finding / severity | Business-rule contribution | Requirement / later-work route |
|---|---|---|
| AUD-001 — Phone-first registration is absent; HIGH | [RULE-AUTH-001](#rule-auth-001--registration-eligibility) | [FR-AUTH-001](03-software-requirements-specification.md#fr-auth-001--phone-registration). Addressed by phone-registration requirement; implementation/real delivery still missing. |
| AUD-002 — Ordinary onboarding depends on undelivered contact codes; CRITICAL | [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity), [RULE-NOTIFY-003](#rule-notify-003--delivery-truth) | [FR-AUTH-013](03-software-requirements-specification.md#fr-auth-013--verification-delivery-failure), [FR-NOTIFY-002](03-software-requirements-specification.md#fr-notify-002--contact-verification-notification). Delivery/interface truth and failures specified; provider/budget and engineering verification pending. |
| AUD-003 — Unsuccessful bookings have no supported resolution path; CRITICAL | [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation), [RULE-DISPUTE-001](#rule-dispute-001--dispute-eligibility) | [FR-BOOK-004](03-software-requirements-specification.md#fr-book-004--creator-decline), [FR-BOOK-012](03-software-requirements-specification.md#fr-book-012--cancellation), [FR-BOOK-013](03-software-requirements-specification.md#fr-book-013--expiration), [FR-BOOK-014](03-software-requirements-specification.md#fr-book-014--no-show-reporting), [FR-DISPUTE-001](03-software-requirements-specification.md#fr-dispute-001--dispute-submission). Mandatory exception capabilities specified; policy parameters open; later workflow/state design and execution required. |
| AUD-004 — Payment simulation is not the required sandbox lifecycle; HIGH | [RULE-PAY-001](#rule-pay-001--sandbox-obligation), [RULE-REFUND-005](#rule-refund-005--failed-refund-truth) | [FR-PAY-001](03-software-requirements-specification.md#fr-pay-001--sandbox-initiation), [FR-PAY-003](03-software-requirements-specification.md#fr-pay-003--sandbox-held-status), [FR-PAY-005](03-software-requirements-specification.md#fr-pay-005--payment-failure), [FR-PAY-006](03-software-requirements-specification.md#fr-pay-006--approval-linked-release), [FR-REFUND-003](03-software-requirements-specification.md#fr-refund-003--full-sandbox-refund). Sandbox lifecycle specified independently of direct recording; no provider selected or implementation fixed. |
| AUD-005 — Sensitive evidence retention and consent claims are incomplete; CRITICAL | [RULE-TRUST-004](#rule-trust-004--pending-evidence-lifecycle), [RULE-PRIV-003](#rule-priv-003--retention-policy) | [FR-TRUST-009](03-software-requirements-specification.md#fr-trust-009--pending-evidence-handling), [FR-DATA-005](03-software-requirements-specification.md#fr-data-005--retention-execution), [NFR-PRIV-003](03-software-requirements-specification.md#nfr-priv-003--retentiondeletion). Privacy/evidence/lifecycle requirements; approved per-category policy and privacy review still pending. |
| AUD-006 — No demonstrated database-and-file recovery process; HIGH | [RULE-PRIV-003](#rule-priv-003--retention-policy) | [NFR-RECOVERY-002](03-software-requirements-specification.md#nfr-recovery-002--protected-coordinated-backups), [NFR-RECOVERY-003](03-software-requirements-specification.md#nfr-recovery-003--tested-restoration). Recovery requirement; deferred operational design/drill evidence, PostgreSQL/media scope not implemented. |
| AUD-007 — Historical financial projections are not stable financial records; HIGH | [RULE-COM-001](#rule-com-001--historical-commission-version), [RULE-EARN-004](#rule-earn-004--historical-preservation) | [FR-EARN-008](03-software-requirements-specification.md#fr-earn-008--historical-integrity), [NFR-INTEGRITY-002](03-software-requirements-specification.md#nfr-integrity-002--agreement-and-financial-history). History requirements/rules; actual rate/evidence/correction policy and implementation remain open. |
| AUD-008 — Campaign restart loses attribution and bonus totals; MEDIUM | [RULE-COM-002](#rule-com-002--sandbox-configuration) | [FR-EARN-002](03-software-requirements-specification.md#fr-earn-002--simulated-separation). Campaign persistence is deferred to later architecture/engineering if activated; no campaign feature requirement manufactured. Normal pilot excludes unapproved bonus/mentor assumptions. |
| AUD-009 — Administration cannot operate core exception workflows; HIGH | [RULE-ADMIN-001](#rule-admin-001--administrative-least-privilege), [RULE-ROLE-003](#rule-role-003--privileged-capability-grants) | [FR-ADMIN-002](03-software-requirements-specification.md#fr-admin-002--booking-oversight), [FR-ADMIN-003](03-software-requirements-specification.md#fr-admin-003--refund-oversight), [FR-DISPUTE-004](03-software-requirements-specification.md#fr-dispute-004--review-assignment). Oversight and scoped intervention specified; BR-08 independent of BR-10 minimum/priority and later staff provisioning. |
| AUD-010 — Related writes and uploads lack complete coordination; HIGH | [RULE-BOOK-006](#rule-book-006--duplicate-and-concurrent-actions), [RULE-PAY-004](#rule-pay-004--idempotent-financial-events) | [FR-BOOK-015](03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-MEDIA-006](03-software-requirements-specification.md#fr-media-006--interrupted-upload-recovery), [NFR-INTEGRITY-003](03-software-requirements-specification.md#nfr-integrity-003--duplicateconcurrent-transaction-safety). Consistency outcomes specified; transaction/coordination architecture and fault/concurrency verification deferred to authorised phases. |
| AUD-011 — Some product copy exceeds implementation; MEDIUM | [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-EARN-003](#rule-earn-003--evidence-labels), [RULE-TRUST-002](#rule-trust-002--identity-is-not-quality) | [FR-EARN-002](03-software-requirements-specification.md#fr-earn-002--simulated-separation), [FR-EARN-003](03-software-requirements-specification.md#fr-earn-003--direct-payment-labels), [FR-TRUST-005](03-software-requirements-specification.md#fr-trust-005--verification-status). Honest labels/assurance boundaries specified; old copy remains unchanged and later content verification needed. |
| AUD-012 — Mobile navigation and accessibility need task verification; MEDIUM | No separate business policy fabricated; quality/verification review or existing-strength preservation applies | [NFR-ACCESS-001](03-software-requirements-specification.md#nfr-access-001--wcag-objective), [NFR-COMPAT-001](03-software-requirements-specification.md#nfr-compat-001--supported-client-capability-matrix). Accessibility/mobile task requirements and methods; actual physical/browser/manual verification deferred, no claim of WCAG pass. |
| AUD-013 — Declared hosting requires budget and location decisions; MEDIUM | [RULE-PRIV-006](#rule-priv-006--processors-and-location) | [NFR-COST-001](03-software-requirements-specification.md#nfr-cost-001--budget-controlled-operations), [NFR-PRIV-005](03-software-requirements-specification.md#nfr-priv-005--processors-and-hosting-locations). Budget/location constraints and review; actual prices/resources/hosting decisions remain unverified. |
| AUD-014 — Product and architecture documentation conflict; LOW | No separate business policy fabricated; quality/verification review or existing-strength preservation applies | [ER-DOC-001](03-software-requirements-specification.md#er-doc-001--contribution-and-readme-guidance), [ER-DOC-002](03-software-requirements-specification.md#er-doc-002--consistent-navigation-and-history). Documentation consistency/change control and preserved conflicts; no old documentation rewritten; policy responses still required. |
| AUD-015 — Acceptance evidence is incomplete despite useful test sources; MEDIUM | No separate business policy fabricated; quality/verification review or existing-strength preservation applies | [ER-TEST-003](03-software-requirements-specification.md#er-test-003--layered-isolated-tests), [ER-TEST-005](03-software-requirements-specification.md#er-test-005--pwa-and-physical-device-acceptance), [ER-TEST-007](03-software-requirements-specification.md#er-test-007--recovery-and-deployment-checks). Deferred to engineering verification; criteria/plans do not supply pass results. No business vote needed to fabricate acceptance. |
| AUD-016 — Direct-booking deliverable detail is not snapshotted; HIGH | [RULE-BOOK-003](#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](#rule-book-004--agreement-content) | [FR-BOOK-007](03-software-requirements-specification.md#fr-book-007--agreement-snapshot), [FR-BOOK-008](03-software-requirements-specification.md#fr-book-008--agreement-content). Exact deliverable/agreement preservation requirement; accepted content/version details DEC-028 pending; no snapshot/schema implemented. |
| AUD-017 — Media limits and export cost are unvalidated for target services; MEDIUM | [RULE-MEDIA-001](#rule-media-001--formats-and-quotas), [RULE-MEDIA-003](#rule-media-003--upload-recovery) | [FR-MEDIA-001](03-software-requirements-specification.md#fr-media-001--format-and-limit-validation), [FR-MEDIA-003](03-software-requirements-specification.md#fr-media-003--data-light-previews), [NFR-PERF-005](03-software-requirements-specification.md#nfr-perf-005--image-and-bandwidth-delivery). Media/limits/data measurement requirements; representative samples/quotas/cost/physical acceptance still needed. |
| AUD-018 — Pilot learning metrics are not implemented; MEDIUM | [RULE-ANALYTICS-001](#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-002](#rule-analytics-002--demo-exclusion) | [FR-ANALYTICS-001](03-software-requirements-specification.md#fr-analytics-001--booking-measures), [FR-ANALYTICS-006](03-software-requirements-specification.md#fr-analytics-006--aggregated-reporting), [FR-ANALYTICS-007](03-software-requirements-specification.md#fr-analytics-007--demo-exclusion). Conditional analytics with definitions/privacy/demo exclusion; priority elevation and measurement not confirmed. |
| AUD-019 — Reusable modular and honesty controls exist; INFORMATIONAL | [RULE-VAULT-002](#rule-vault-002--original-integrity), [RULE-VAULT-005](#rule-vault-005--fingerprint-meaning) | [FR-VAULT-005](03-software-requirements-specification.md#fr-vault-005--fingerprint-check), [ER-TEST-002](03-software-requirements-specification.md#er-test-002--characterisation). Existing strength to preserve through reuse/characterisation; no replacement requirement fabricated. |
| AUD-020 — Excluded features lack complete pilot isolation switches; MEDIUM | [RULE-JOB-001](#rule-job-001--job-scope-guard) | [FR-VAULT-001](03-software-requirements-specification.md#fr-vault-001--private-upload), [FR-JOB-001](03-software-requirements-specification.md#fr-job-001--job-creation). Scope guards/shared dependency preservation; detailed isolation mechanisms belong to later architecture, no deletion recommendation. |
| AUD-021 — AI/data/cost and advisory approval semantics remain open; MEDIUM | [RULE-AI-001](#rule-ai-001--human-content-approval), [RULE-AI-003](#rule-ai-003--no-ai-financial-authority), [RULE-AI-004](#rule-ai-004--permitted-provider-sharing) | [FR-STUDIO-007](03-software-requirements-specification.md#fr-studio-007--provider-usage-boundary), [NFR-PRIV-005](03-software-requirements-specification.md#nfr-priv-005--processors-and-hosting-locations). Sharing/approval/cost/fallback guardrails; privacy/provider review and advisory-versus-approved interpretation pending. |

### 32.3 Architecture and workstream handoff

Rules inform later ADR-003 data/migration consequences, ADR-004/018 media, ADR-005 payment, ADR-006 identity, ADR-007/008 notifications/retries, ADR-010 permissions, ADR-011/012 operational privacy/recovery and ADR-013/014 PWA/offline. Engineering methodology/tooling ADR-015/016/017 and general architecture ADR-001/002 are covered by D-03's requirement/ADR dependency matrix; no artificial business policy is created for a framework/merge/tool choice.

System Design coordinates rule/requirement consistency; product/founders/PM approve policy/scope/spend/authority as appropriate; Data Engineering owns data/history inputs, Integration contracts/provider outcomes, Frontend honest states/permission flows, QA methods/criteria and Cloud operational feasibility. Named review/backup owners and formal acceptance remain pending. No ADR/diagram/contract/schema is produced here.

## 33. Review and Change Control

This draft awaits business, privacy and technical confirmation. This revision's cross-document/arithmetic checks do not constitute independent human review or stakeholder acceptance. Use DEC-035 authority and D-02 response evidence before recording an approval, conditional exception, deferral or replacement.

Retain stable RULE IDs, prior approved meanings and linked requirements/ACs when an authorised change occurs. Record authority/date/evidence/rationale, scope/priority effects and implementation/verification implications. Do not change D-01/D-02 or unapproved code/test expectations to resolve a policy conflict. Unknown outcomes remain linked DEC questions.

Draft authoring and cross-reference validation can be complete while rule review, numerical targets, stakeholder policies and formal Phase 2 completion remain pending. The current pilot readiness conclusion stays NOT READY FOR PILOT. Phase 3 and all later design/implementation remain NOT STARTED.

## Appendix A — Business Rule Index

Each link points to its sole authoritative definition; current static evidence and target approval are independent.

| Rule | Domain/title | Approval | Static implementation |
|---|---|---|---|
| [RULE-AUTH-001](#rule-auth-001--registration-eligibility) | AUTH — Registration eligibility | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity) | AUTH — Verification challenge validity | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-AUTH-003](#rule-auth-003--session-validity) | AUTH — Session validity | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-AUTH-004](#rule-auth-004--recovery-assurance) | AUTH — Recovery assurance | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-AUTH-005](#rule-auth-005--duplicate-registration) | AUTH — Duplicate registration | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-ROLE-001](#rule-role-001--resource-ownership) | ROLE — Resource ownership | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-ROLE-002](#rule-role-002--business-membership) | ROLE — Business membership | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-ROLE-003](#rule-role-003--privileged-capability-grants) | ROLE — Privileged capability grants | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-ROLE-004](#rule-role-004--multiple-roles-preserve-scope) | ROLE — Multiple roles preserve scope | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-TRUST-001](#rule-trust-001--verification-capability) | TRUST — Verification capability | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-TRUST-002](#rule-trust-002--identity-is-not-quality) | TRUST — Identity is not quality | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-TRUST-003](#rule-trust-003--no-document-storage-objective) | TRUST — No document storage objective | PROPOSED | NOT IMPLEMENTED |
| [RULE-TRUST-004](#rule-trust-004--pending-evidence-lifecycle) | TRUST — Pending evidence lifecycle | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-TRUST-005](#rule-trust-005--informal-business-evidence) | TRUST — Informal business evidence | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission) | TRUST — Verification decisions and resubmission | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-TRUST-007](#rule-trust-007--publication-trust-gate) | TRUST — Publication trust gate | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-VAULT-001](#rule-vault-001--original-ownership) | VAULT — Original ownership | CONFIRMED | IMPLEMENTED |
| [RULE-VAULT-002](#rule-vault-002--original-integrity) | VAULT — Original integrity | CONFIRMED | IMPLEMENTED |
| [RULE-VAULT-003](#rule-vault-003--portable-owned-records) | VAULT — Portable owned records | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-VAULT-004](#rule-vault-004--deletion-and-retained-records) | VAULT — Deletion and retained records | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-VAULT-005](#rule-vault-005--fingerprint-meaning) | VAULT — Fingerprint meaning | CONFIRMED | IMPLEMENTED |
| [RULE-HUB-001](#rule-hub-001--publication-consent) | HUB — Publication consent | CONFIRMED | IMPLEMENTED |
| [RULE-HUB-002](#rule-hub-002--public-copy-boundary) | HUB — Public copy boundary | CONFIRMED | IMPLEMENTED |
| [RULE-HUB-003](#rule-hub-003--visibility-and-moderation) | HUB — Visibility and moderation | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-SERVICE-001](#rule-service-001--human-price-authority) | SERVICE — Human price authority | CONFIRMED | IMPLEMENTED |
| [RULE-SERVICE-002](#rule-service-002--service-edits-do-not-rewrite-agreements) | SERVICE — Service edits do not rewrite agreements | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility) | SERVICE — Service publication eligibility | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-SERVICE-004](#rule-service-004--geographical-eligibility) | SERVICE — Geographical eligibility | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-MATCH-001](#rule-match-001--eligible-public-discovery) | MATCH — Eligible public discovery | CONFIRMED | IMPLEMENTED |
| [RULE-MATCH-002](#rule-match-002--explain-relevant-suggestions) | MATCH — Explain relevant suggestions | CONFIRMED | IMPLEMENTED |
| [RULE-MATCH-003](#rule-match-003--no-ai-discovery-fallback) | MATCH — No-AI discovery fallback | PROPOSED | IMPLEMENTED |
| [RULE-AI-001](#rule-ai-001--human-content-approval) | AI — Human content approval | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-AI-002](#rule-ai-002--editable-draft-lifecycle) | AI — Editable draft lifecycle | CONDITIONAL | IMPLEMENTED |
| [RULE-AI-003](#rule-ai-003--no-ai-financial-authority) | AI — No AI financial authority | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-AI-004](#rule-ai-004--permitted-provider-sharing) | AI — Permitted provider sharing | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-AI-005](#rule-ai-005--unavailable-ai) | AI — Unavailable AI | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-JOB-001](#rule-job-001--job-scope-guard) | JOB — Job scope guard | CONDITIONAL | IMPLEMENTED |
| [RULE-JOB-002](#rule-job-002--application-authority) | JOB — Application authority | CONDITIONAL | IMPLEMENTED |
| [RULE-JOB-003](#rule-job-003--hiring-authority) | JOB — Hiring authority | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-JOB-004](#rule-job-004--job-recovery) | JOB — Job recovery | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-001](#rule-book-001--booking-eligibility) | BOOK — Booking eligibility | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions) | BOOK — Authorised lifecycle actions | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-003](#rule-book-003--historical-agreement-preservation) | BOOK — Historical agreement preservation | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-004](#rule-book-004--agreement-content) | BOOK — Agreement content | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-005](#rule-book-005--amendment-consent) | BOOK — Amendment consent | PROPOSED | NOT IMPLEMENTED |
| [RULE-BOOK-006](#rule-book-006--duplicate-and-concurrent-actions) | BOOK — Duplicate and concurrent actions | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-007](#rule-book-007--booking-history) | BOOK — Booking history | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-BOOK-008](#rule-book-008--acceptance-window) | BOOK — Acceptance window | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation) | BOOK — Stage-dependent cancellation | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-BOOK-010](#rule-book-010--expiration-outcome) | BOOK — Expiration outcome | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-BOOK-011](#rule-book-011--no-show-outcome) | BOOK — No-show outcome | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-DELIVERY-001](#rule-delivery-001--private-delivery-access) | DELIVERY — Private delivery access | CONFIRMED | IMPLEMENTED |
| [RULE-DELIVERY-002](#rule-delivery-002--delivery-eligibility) | DELIVERY — Delivery eligibility | CONDITIONAL | IMPLEMENTED |
| [RULE-DELIVERY-003](#rule-delivery-003--approval-authority) | DELIVERY — Approval authority | CONDITIONAL | IMPLEMENTED |
| [RULE-DELIVERY-004](#rule-delivery-004--revision-allowance) | DELIVERY — Revision allowance | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-DELIVERY-005](#rule-delivery-005--silence-is-not-financial-approval) | DELIVERY — Silence is not financial approval | CONFIRMED | IMPLEMENTED |
| [RULE-PAY-001](#rule-pay-001--sandbox-obligation) | PAY — Sandbox obligation | CONFIRMED | SIMULATED |
| [RULE-PAY-002](#rule-pay-002--payment-evidence-independence) | PAY — Payment evidence independence | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release) | PAY — Approval-linked sandbox release | CONFIRMED | SIMULATED |
| [RULE-PAY-004](#rule-pay-004--idempotent-financial-events) | PAY — Idempotent financial events | CONFIRMED | NOT IMPLEMENTED |
| [RULE-PAY-005](#rule-pay-005--reconciliation-evidence) | PAY — Reconciliation evidence | PROPOSED | NOT IMPLEMENTED |
| [RULE-PAY-006](#rule-pay-006--direct-payment-recording) | PAY — Direct-payment recording | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-PAY-007](#rule-pay-007--receipt-confirmation) | PAY — Receipt confirmation | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-PAY-008](#rule-pay-008--no-live-platform-payments) | PAY — No live platform payments | CONFIRMED | IMPLEMENTED |
| [RULE-COM-001](#rule-com-001--historical-commission-version) | COM — Historical commission version | PROPOSED | NOT IMPLEMENTED |
| [RULE-COM-002](#rule-com-002--sandbox-configuration) | COM — Sandbox configuration | PROPOSED | NOT IMPLEMENTED |
| [RULE-COM-003](#rule-com-003--rounding-and-collection) | COM — Rounding and collection | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-COM-004](#rule-com-004--currency-precision) | COM — Currency precision | PROPOSED | IMPLEMENTED |
| [RULE-COM-005](#rule-com-005--refund-adjustments) | COM — Refund adjustments | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-COM-006](#rule-com-006--fee-disclosure) | COM — Fee disclosure | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-REFUND-001](#rule-refund-001--refund-eligibility) | REFUND — Refund eligibility | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-REFUND-002](#rule-refund-002--full-or-partial-amounts) | REFUND — Full or partial amounts | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-REFUND-003](#rule-refund-003--no-duplicate-refund-effect) | REFUND — No duplicate refund effect | CONFIRMED | NOT IMPLEMENTED |
| [RULE-REFUND-004](#rule-refund-004--refund-authority) | REFUND — Refund authority | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-REFUND-005](#rule-refund-005--failed-refund-truth) | REFUND — Failed refund truth | CONFIRMED | NOT IMPLEMENTED |
| [RULE-REFUND-006](#rule-refund-006--external-refund-record) | REFUND — External refund record | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-DISPUTE-001](#rule-dispute-001--dispute-eligibility) | DISPUTE — Dispute eligibility | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-DISPUTE-002](#rule-dispute-002--evidence-ownership-and-access) | DISPUTE — Evidence ownership and access | CONFIRMED | NOT IMPLEMENTED |
| [RULE-DISPUTE-003](#rule-dispute-003--impartial-review) | DISPUTE — Impartial review | PROPOSED | NOT IMPLEMENTED |
| [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority) | DISPUTE — Resolution authority | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-DISPUTE-005](#rule-dispute-005--resolution-history) | DISPUTE — Resolution history | CONFIRMED | NOT IMPLEMENTED |
| [RULE-DISPUTE-006](#rule-dispute-006--appeals) | DISPUTE — Appeals | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility) | REVIEW — Completed-work eligibility | CONFIRMED | IMPLEMENTED |
| [RULE-REVIEW-002](#rule-review-002--reviewer-policy) | REVIEW — Reviewer policy | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-REVIEW-003](#rule-review-003--uniqueness) | REVIEW — Uniqueness | CONFIRMED | IMPLEMENTED |
| [RULE-REVIEW-004](#rule-review-004--creator-reply) | REVIEW — Creator reply | PROPOSED | IMPLEMENTED |
| [RULE-REVIEW-005](#rule-review-005--disputed-or-refunded-work) | REVIEW — Disputed or refunded work | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-EARN-001](#rule-earn-001--genuine-paid-work-eligibility) | EARN — Genuine paid-work eligibility | CONFIRMED | NOT IMPLEMENTED |
| [RULE-EARN-002](#rule-earn-002--simulated-separation) | EARN — Simulated separation | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-EARN-003](#rule-earn-003--evidence-labels) | EARN — Evidence labels | CONFIRMED | NOT IMPLEMENTED |
| [RULE-EARN-004](#rule-earn-004--historical-preservation) | EARN — Historical preservation | PROPOSED | NOT IMPLEMENTED |
| [RULE-EARN-005](#rule-earn-005--net-refund-effect) | EARN — Net refund effect | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-EARN-006](#rule-earn-006--owner-export-and-sharing) | EARN — Owner export and sharing | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-NOTIFY-001](#rule-notify-001--eventrecipient-policy) | NOTIFY — Event/recipient policy | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-NOTIFY-002](#rule-notify-002--recipient-minimisation) | NOTIFY — Recipient minimisation | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-NOTIFY-003](#rule-notify-003--delivery-truth) | NOTIFY — Delivery truth | PROPOSED | NOT IMPLEMENTED |
| [RULE-NOTIFY-004](#rule-notify-004--retries-and-duplicates) | NOTIFY — Retries and duplicates | PROPOSED | NOT IMPLEMENTED |
| [RULE-NOTIFY-005](#rule-notify-005--optional-channels) | NOTIFY — Optional channels | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-ADMIN-001](#rule-admin-001--administrative-least-privilege) | ADMIN — Administrative least privilege | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-ADMIN-002](#rule-admin-002--administrative-audit-evidence) | ADMIN — Administrative audit evidence | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-ADMIN-003](#rule-admin-003--provisioning-and-removal) | ADMIN — Provisioning and removal | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-PRIV-001](#rule-priv-001--purpose-and-minimisation) | PRIV — Purpose and minimisation | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-PRIV-002](#rule-priv-002--user-accesscorrectionexport) | PRIV — User access/correction/export | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-PRIV-003](#rule-priv-003--retention-policy) | PRIV — Retention policy | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-PRIV-004](#rule-priv-004--private-evidence-control) | PRIV — Private evidence control | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-PRIV-005](#rule-priv-005--permission-and-consent-evidence) | PRIV — Permission and consent evidence | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-PRIV-006](#rule-priv-006--processors-and-location) | PRIV — Processors and location | CONDITIONAL | NOT VERIFIED |
| [RULE-PRIV-007](#rule-priv-007--account-closure) | PRIV — Account closure | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-PRIV-008](#rule-priv-008--safe-logging) | PRIV — Safe logging | CONFIRMED | PARTIALLY IMPLEMENTED |
| [RULE-OFFLINE-001](#rule-offline-001--eligibility-matrix) | OFFLINE — Eligibility matrix | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-OFFLINE-002](#rule-offline-002--drafts-are-not-transactions) | OFFLINE — Drafts are not transactions | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-OFFLINE-003](#rule-offline-003--account-isolation) | OFFLINE — Account isolation | CONFIRMED | NOT VERIFIED |
| [RULE-OFFLINE-004](#rule-offline-004--conflict-preservation) | OFFLINE — Conflict preservation | PROPOSED | NOT IMPLEMENTED |
| [RULE-OFFLINE-005](#rule-offline-005--local-cleanup-and-eviction) | OFFLINE — Local cleanup and eviction | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-OFFLINE-006](#rule-offline-006--sensitive-cache-exclusions) | OFFLINE — Sensitive cache exclusions | CONFIRMED | NOT VERIFIED |
| [RULE-MEDIA-001](#rule-media-001--formats-and-quotas) | MEDIA — Formats and quotas | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-MEDIA-002](#rule-media-002--ownerpublic-permissions) | MEDIA — Owner/public permissions | CONFIRMED | IMPLEMENTED |
| [RULE-MEDIA-003](#rule-media-003--upload-recovery) | MEDIA — Upload recovery | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-MEDIA-004](#rule-media-004--incomplete-upload-lifecycle) | MEDIA — Incomplete upload lifecycle | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-MEDIA-005](#rule-media-005--derivative-deletion-propagation) | MEDIA — Derivative deletion propagation | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-MEDIA-006](#rule-media-006--videoaudio-scope) | MEDIA — Video/audio scope | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-LOC-001](#rule-loc-001--currency-and-precision) | LOC — Currency and precision | PROPOSED | IMPLEMENTED |
| [RULE-LOC-002](#rule-loc-002--regional-time) | LOC — Regional time | PROPOSED | PARTIALLY IMPLEMENTED |
| [RULE-LOC-003](#rule-loc-003--phone-and-service-areas) | LOC — Phone and service areas | CONDITIONAL | PARTIALLY IMPLEMENTED |
| [RULE-LOC-004](#rule-loc-004--language-scope) | LOC — Language scope | CONDITIONAL | NOT VERIFIED |
| [RULE-ANALYTICS-001](#rule-analytics-001--metric-definitions) | ANALYTICS — Metric definitions | CONDITIONAL | NOT IMPLEMENTED |
| [RULE-ANALYTICS-002](#rule-analytics-002--demo-exclusion) | ANALYTICS — Demo exclusion | PROPOSED | NOT IMPLEMENTED |
| [RULE-ANALYTICS-003](#rule-analytics-003--aggregate-privacy) | ANALYTICS — Aggregate privacy | CONFIRMED | NOT IMPLEMENTED |
| [RULE-ANALYTICS-004](#rule-analytics-004--reporting-periods) | ANALYTICS — Reporting periods | CONDITIONAL | NOT IMPLEMENTED |

## Appendix B — Decision Dependency Index

All 51 records are referenced. Where no business rule is required (for example engine selection or engineering workflow governance), this is explicitly non-applicable to business policy and routed to D-03 rather than inventing a rule.

| Existing decision / status | Rule or documented non-applicability |
|---|---|
| [DEC-001](02-requirements-clarification.md#dec-001--payment-model) — Payment model; PENDING DECISION | [RULE-PAY-001](#rule-pay-001--sandbox-obligation), [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release), [RULE-PAY-004](#rule-pay-004--idempotent-financial-events), [RULE-PAY-005](#rule-pay-005--reconciliation-evidence), [RULE-PAY-006](#rule-pay-006--direct-payment-recording), [RULE-PAY-007](#rule-pay-007--receipt-confirmation), [RULE-REFUND-005](#rule-refund-005--failed-refund-truth), [RULE-REFUND-006](#rule-refund-006--external-refund-record), [RULE-EARN-001](#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-003](#rule-earn-003--evidence-labels) |
| [DEC-002](02-requirements-clarification.md#dec-002--commission-structure) — Commission structure; PENDING DECISION | [RULE-BOOK-004](#rule-book-004--agreement-content), [RULE-COM-001](#rule-com-001--historical-commission-version), [RULE-COM-002](#rule-com-002--sandbox-configuration), [RULE-COM-003](#rule-com-003--rounding-and-collection), [RULE-COM-004](#rule-com-004--currency-precision), [RULE-COM-005](#rule-com-005--refund-adjustments), [RULE-COM-006](#rule-com-006--fee-disclosure), [RULE-EARN-004](#rule-earn-004--historical-preservation), [RULE-LOC-001](#rule-loc-001--currency-and-precision) |
| [DEC-003](02-requirements-clarification.md#dec-003--identity-verification-model) — Identity verification model; PENDING DECISION | [RULE-TRUST-001](#rule-trust-001--verification-capability), [RULE-TRUST-003](#rule-trust-003--no-document-storage-objective), [RULE-TRUST-004](#rule-trust-004--pending-evidence-lifecycle), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility), [RULE-BOOK-001](#rule-book-001--booking-eligibility), [RULE-PRIV-004](#rule-priv-004--private-evidence-control), [RULE-PRIV-006](#rule-priv-006--processors-and-location) |
| [DEC-004](02-requirements-clarification.md#dec-004--identity-verification-priority) — Identity verification priority; PENDING DECISION | [RULE-TRUST-001](#rule-trust-001--verification-capability), [RULE-TRUST-003](#rule-trust-003--no-document-storage-objective), [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility) |
| [DEC-005](02-requirements-clarification.md#dec-005--administration-dashboard-priority) — Administration dashboard priority; PENDING DECISION | BR-10 priority elevation, not an invented new business rule; original SHOULD retained. |
| [DEC-006](02-requirements-clarification.md#dec-006--pilot-analytics-priority) — Pilot analytics priority; PENDING DECISION | [RULE-ANALYTICS-001](#rule-analytics-001--metric-definitions) |
| [DEC-007](02-requirements-clarification.md#dec-007--vault-inclusion) — Vault inclusion; PENDING DECISION | [RULE-VAULT-001](#rule-vault-001--original-ownership), [RULE-VAULT-002](#rule-vault-002--original-integrity), [RULE-VAULT-003](#rule-vault-003--portable-owned-records), [RULE-VAULT-004](#rule-vault-004--deletion-and-retained-records), [RULE-MEDIA-002](#rule-media-002--ownerpublic-permissions) |
| [DEC-008](02-requirements-clarification.md#dec-008--studio-ai-inclusion) — Studio AI inclusion; PENDING DECISION | [RULE-MATCH-003](#rule-match-003--no-ai-discovery-fallback), [RULE-AI-002](#rule-ai-002--editable-draft-lifecycle), [RULE-AI-004](#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](#rule-ai-005--unavailable-ai) |
| [DEC-009](02-requirements-clarification.md#dec-009--job-posting-inclusion) — Job posting inclusion; PENDING DECISION | [RULE-JOB-001](#rule-job-001--job-scope-guard), [RULE-JOB-002](#rule-job-002--application-authority), [RULE-JOB-003](#rule-job-003--hiring-authority), [RULE-JOB-004](#rule-job-004--job-recovery) |
| [DEC-010](02-requirements-clarification.md#dec-010--messaging-budget) — Messaging budget; PENDING DECISION | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity), [RULE-NOTIFY-001](#rule-notify-001--eventrecipient-policy), [RULE-NOTIFY-003](#rule-notify-003--delivery-truth), [RULE-NOTIFY-005](#rule-notify-005--optional-channels) |
| [DEC-011](02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs) — Hosting and infrastructure costs; PENDING DECISION | [RULE-PRIV-006](#rule-priv-006--processors-and-location), [RULE-MEDIA-006](#rule-media-006--videoaudio-scope) |
| [DEC-012](02-requirements-clarification.md#dec-012--repository-visibility) — Repository visibility; PENDING DECISION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-013](02-requirements-clarification.md#dec-013--minimum-administration-capabilities) — Minimum administration capabilities; PENDING DECISION | [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-ROLE-003](#rule-role-003--privileged-capability-grants), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-HUB-003](#rule-hub-003--visibility-and-moderation), [RULE-BOOK-007](#rule-book-007--booking-history), [RULE-DELIVERY-001](#rule-delivery-001--private-delivery-access), [RULE-REFUND-004](#rule-refund-004--refund-authority), [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority), [RULE-ADMIN-001](#rule-admin-001--administrative-least-privilege), [RULE-ADMIN-002](#rule-admin-002--administrative-audit-evidence), [RULE-ADMIN-003](#rule-admin-003--provisioning-and-removal) |
| [DEC-014](02-requirements-clarification.md#dec-014--booking-acceptance-time-limits) — Booking acceptance time limits; PENDING DECISION | [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-008](#rule-book-008--acceptance-window), [RULE-BOOK-010](#rule-book-010--expiration-outcome) |
| [DEC-015](02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits) — Delivery approval and revision limits; PENDING DECISION | [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-DELIVERY-002](#rule-delivery-002--delivery-eligibility), [RULE-DELIVERY-003](#rule-delivery-003--approval-authority), [RULE-DELIVERY-004](#rule-delivery-004--revision-allowance), [RULE-DELIVERY-005](#rule-delivery-005--silence-is-not-financial-approval), [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release) |
| [DEC-016](02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows) — Cancellation, expiration and no-shows; PENDING DECISION | [RULE-JOB-004](#rule-job-004--job-recovery), [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation), [RULE-BOOK-010](#rule-book-010--expiration-outcome), [RULE-BOOK-011](#rule-book-011--no-show-outcome), [RULE-REFUND-001](#rule-refund-001--refund-eligibility), [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility) |
| [DEC-017](02-requirements-clarification.md#dec-017--dispute-management) — Dispute management; PENDING DECISION | [RULE-BOOK-002](#rule-book-002--authorised-lifecycle-actions), [RULE-DELIVERY-001](#rule-delivery-001--private-delivery-access), [RULE-PAY-003](#rule-pay-003--approval-linked-sandbox-release), [RULE-BOOK-011](#rule-book-011--no-show-outcome), [RULE-REFUND-001](#rule-refund-001--refund-eligibility), [RULE-DISPUTE-001](#rule-dispute-001--dispute-eligibility), [RULE-DISPUTE-002](#rule-dispute-002--evidence-ownership-and-access), [RULE-DISPUTE-003](#rule-dispute-003--impartial-review), [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority), [RULE-DISPUTE-005](#rule-dispute-005--resolution-history), [RULE-DISPUTE-006](#rule-dispute-006--appeals), [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility); further rule-specific Related decisions fields identify the remaining dependencies. |
| [DEC-018](02-requirements-clarification.md#dec-018--refund-policy) — Refund policy; PENDING DECISION | [RULE-COM-003](#rule-com-003--rounding-and-collection), [RULE-COM-005](#rule-com-005--refund-adjustments), [RULE-BOOK-009](#rule-book-009--stage-dependent-cancellation), [RULE-BOOK-011](#rule-book-011--no-show-outcome), [RULE-REFUND-001](#rule-refund-001--refund-eligibility), [RULE-REFUND-002](#rule-refund-002--full-or-partial-amounts), [RULE-REFUND-003](#rule-refund-003--no-duplicate-refund-effect), [RULE-REFUND-004](#rule-refund-004--refund-authority), [RULE-REFUND-005](#rule-refund-005--failed-refund-truth), [RULE-REFUND-006](#rule-refund-006--external-refund-record), [RULE-DISPUTE-004](#rule-dispute-004--resolution-authority), [RULE-REVIEW-001](#rule-review-001--completed-work-eligibility); further rule-specific Related decisions fields identify the remaining dependencies. |
| [DEC-019](02-requirements-clarification.md#dec-019--earnings-eligibility) — Earnings eligibility; PENDING DECISION | [RULE-PAY-002](#rule-pay-002--payment-evidence-independence), [RULE-PAY-005](#rule-pay-005--reconciliation-evidence), [RULE-PAY-006](#rule-pay-006--direct-payment-recording), [RULE-PAY-007](#rule-pay-007--receipt-confirmation), [RULE-COM-005](#rule-com-005--refund-adjustments), [RULE-REFUND-006](#rule-refund-006--external-refund-record), [RULE-REVIEW-002](#rule-review-002--reviewer-policy), [RULE-EARN-001](#rule-earn-001--genuine-paid-work-eligibility), [RULE-EARN-003](#rule-earn-003--evidence-labels), [RULE-EARN-004](#rule-earn-004--historical-preservation), [RULE-EARN-005](#rule-earn-005--net-refund-effect), [RULE-EARN-006](#rule-earn-006--owner-export-and-sharing) |
| [DEC-020](02-requirements-clarification.md#dec-020--media-formats-and-storage-limits) — Media formats and storage limits; PENDING DECISION | [RULE-VAULT-002](#rule-vault-002--original-integrity), [RULE-VAULT-003](#rule-vault-003--portable-owned-records), [RULE-MEDIA-001](#rule-media-001--formats-and-quotas), [RULE-MEDIA-003](#rule-media-003--upload-recovery), [RULE-MEDIA-006](#rule-media-006--videoaudio-scope) |
| [DEC-021](02-requirements-clarification.md#dec-021--informal-business-eligibility) — Informal business eligibility; PENDING DECISION | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-TRUST-005](#rule-trust-005--informal-business-evidence), [RULE-JOB-002](#rule-job-002--application-authority), [RULE-BOOK-001](#rule-book-001--booking-eligibility) |
| [DEC-022](02-requirements-clarification.md#dec-022--individual-client-eligibility) — Individual client eligibility; PENDING DECISION | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-BOOK-001](#rule-book-001--booking-eligibility) |
| [DEC-023](02-requirements-clarification.md#dec-023--analytics-definitions) — Analytics definitions; PENDING DECISION | [RULE-ANALYTICS-001](#rule-analytics-001--metric-definitions), [RULE-ANALYTICS-002](#rule-analytics-002--demo-exclusion), [RULE-ANALYTICS-003](#rule-analytics-003--aggregate-privacy), [RULE-ANALYTICS-004](#rule-analytics-004--reporting-periods) |
| [DEC-024](02-requirements-clarification.md#dec-024--personal-data-lifecycle) — Personal data lifecycle; PENDING DECISION | [RULE-TRUST-003](#rule-trust-003--no-document-storage-objective), [RULE-TRUST-004](#rule-trust-004--pending-evidence-lifecycle), [RULE-TRUST-005](#rule-trust-005--informal-business-evidence), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-VAULT-003](#rule-vault-003--portable-owned-records), [RULE-VAULT-004](#rule-vault-004--deletion-and-retained-records), [RULE-HUB-001](#rule-hub-001--publication-consent), [RULE-AI-004](#rule-ai-004--permitted-provider-sharing), [RULE-BOOK-007](#rule-book-007--booking-history), [RULE-DISPUTE-002](#rule-dispute-002--evidence-ownership-and-access), [RULE-DISPUTE-005](#rule-dispute-005--resolution-history), [RULE-EARN-006](#rule-earn-006--owner-export-and-sharing); further rule-specific Related decisions fields identify the remaining dependencies. |
| [DEC-025](02-requirements-clarification.md#dec-025--operational-ownership) — Operational ownership; PENDING DECISION | [RULE-DISPUTE-003](#rule-dispute-003--impartial-review) |
| [DEC-026](02-requirements-clarification.md#dec-026--pilot-geographical-boundaries) — Pilot geographical boundaries; PENDING DECISION | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-SERVICE-004](#rule-service-004--geographical-eligibility), [RULE-MATCH-002](#rule-match-002--explain-relevant-suggestions), [RULE-LOC-003](#rule-loc-003--phone-and-service-areas) |
| [DEC-027](02-requirements-clarification.md#dec-027--publishing-review) — Publishing review; PENDING DECISION | [RULE-ROLE-003](#rule-role-003--privileged-capability-grants), [RULE-TRUST-002](#rule-trust-002--identity-is-not-quality), [RULE-TRUST-006](#rule-trust-006--verification-decisions-and-resubmission), [RULE-TRUST-007](#rule-trust-007--publication-trust-gate), [RULE-HUB-001](#rule-hub-001--publication-consent), [RULE-HUB-003](#rule-hub-003--visibility-and-moderation), [RULE-SERVICE-003](#rule-service-003--service-publication-eligibility), [RULE-MATCH-001](#rule-match-001--eligible-public-discovery), [RULE-JOB-002](#rule-job-002--application-authority), [RULE-REVIEW-004](#rule-review-004--creator-reply), [RULE-ADMIN-003](#rule-admin-003--provisioning-and-removal), [RULE-MEDIA-002](#rule-media-002--ownerpublic-permissions) |
| [DEC-028](02-requirements-clarification.md#dec-028--booking-agreement-preservation) — Booking agreement preservation; PENDING DECISION | [RULE-VAULT-004](#rule-vault-004--deletion-and-retained-records), [RULE-SERVICE-002](#rule-service-002--service-edits-do-not-rewrite-agreements), [RULE-JOB-003](#rule-job-003--hiring-authority), [RULE-BOOK-003](#rule-book-003--historical-agreement-preservation), [RULE-BOOK-004](#rule-book-004--agreement-content), [RULE-BOOK-005](#rule-book-005--amendment-consent), [RULE-DELIVERY-002](#rule-delivery-002--delivery-eligibility), [RULE-DELIVERY-003](#rule-delivery-003--approval-authority), [RULE-DELIVERY-004](#rule-delivery-004--revision-allowance), [RULE-COM-001](#rule-com-001--historical-commission-version), [RULE-COM-006](#rule-com-006--fee-disclosure), [RULE-EARN-004](#rule-earn-004--historical-preservation); further rule-specific Related decisions fields identify the remaining dependencies. |
| [DEC-029](02-requirements-clarification.md#dec-029--ai-permissions-and-usage) — AI permissions and usage; PENDING DECISION | [RULE-MATCH-002](#rule-match-002--explain-relevant-suggestions), [RULE-MATCH-003](#rule-match-003--no-ai-discovery-fallback), [RULE-AI-001](#rule-ai-001--human-content-approval), [RULE-AI-002](#rule-ai-002--editable-draft-lifecycle), [RULE-AI-004](#rule-ai-004--permitted-provider-sharing), [RULE-AI-005](#rule-ai-005--unavailable-ai), [RULE-PRIV-006](#rule-priv-006--processors-and-location) |
| [DEC-030](02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility) — Privacy and operational responsibility; PENDING DECISION | [RULE-TRUST-004](#rule-trust-004--pending-evidence-lifecycle), [RULE-AI-004](#rule-ai-004--permitted-provider-sharing), [RULE-PRIV-001](#rule-priv-001--purpose-and-minimisation), [RULE-PRIV-003](#rule-priv-003--retention-policy), [RULE-PRIV-005](#rule-priv-005--permission-and-consent-evidence), [RULE-PRIV-006](#rule-priv-006--processors-and-location), [RULE-PRIV-008](#rule-priv-008--safe-logging) |
| [DEC-031](02-requirements-clarification.md#dec-031--backup-and-recovery-objectives) — Backup and recovery objectives; PENDING TECHNICAL EVALUATION | [RULE-PRIV-003](#rule-priv-003--retention-policy) |
| [DEC-032](02-requirements-clarification.md#dec-032--deployment-and-environment-verification) — Deployment and environment verification; PENDING TECHNICAL EVALUATION | [RULE-PRIV-006](#rule-priv-006--processors-and-location) |
| [DEC-033](02-requirements-clarification.md#dec-033--isolated-testing-environment) — Isolated testing environment; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-034](02-requirements-clarification.md#dec-034--iteration-calendar-and-workstream-ownership) — Iteration calendar and workstream ownership; PENDING DECISION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-035](02-requirements-clarification.md#dec-035--architectural-decision-authority) — Architectural decision authority; PENDING DECISION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-036](02-requirements-clarification.md#dec-036--notification-events-and-channels) — Notification events and channels; PENDING DECISION | [RULE-BOOK-008](#rule-book-008--acceptance-window), [RULE-NOTIFY-001](#rule-notify-001--eventrecipient-policy), [RULE-NOTIFY-002](#rule-notify-002--recipient-minimisation), [RULE-NOTIFY-003](#rule-notify-003--delivery-truth), [RULE-NOTIFY-004](#rule-notify-004--retries-and-duplicates), [RULE-NOTIFY-005](#rule-notify-005--optional-channels) |
| [DEC-037](02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access) — Account recovery and privileged access; PENDING DECISION | [RULE-AUTH-001](#rule-auth-001--registration-eligibility), [RULE-AUTH-002](#rule-auth-002--verification-challenge-validity), [RULE-AUTH-003](#rule-auth-003--session-validity), [RULE-AUTH-004](#rule-auth-004--recovery-assurance), [RULE-AUTH-005](#rule-auth-005--duplicate-registration), [RULE-ROLE-002](#rule-role-002--business-membership), [RULE-ROLE-003](#rule-role-003--privileged-capability-grants), [RULE-BOOK-001](#rule-book-001--booking-eligibility), [RULE-REFUND-004](#rule-refund-004--refund-authority), [RULE-ADMIN-001](#rule-admin-001--administrative-least-privilege), [RULE-ADMIN-002](#rule-admin-002--administrative-audit-evidence), [RULE-ADMIN-003](#rule-admin-003--provisioning-and-removal); further rule-specific Related decisions fields identify the remaining dependencies. |
| [DEC-038](02-requirements-clarification.md#dec-038--pwa-inclusion) — PWA inclusion; PENDING DECISION | [RULE-OFFLINE-001](#rule-offline-001--eligibility-matrix) |
| [DEC-039](02-requirements-clarification.md#dec-039--minimum-offline-functionality) — Minimum offline functionality; PENDING DECISION | [RULE-OFFLINE-001](#rule-offline-001--eligibility-matrix), [RULE-OFFLINE-002](#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-003](#rule-offline-003--account-isolation), [RULE-OFFLINE-005](#rule-offline-005--local-cleanup-and-eviction), [RULE-OFFLINE-006](#rule-offline-006--sensitive-cache-exclusions) |
| [DEC-040](02-requirements-clarification.md#dec-040--browser-and-device-support) — Browser and device support; PENDING TECHNICAL EVALUATION | [RULE-LOC-004](#rule-loc-004--language-scope) |
| [DEC-041](02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts) — Offline synchronisation and conflicts; PENDING TECHNICAL EVALUATION | [RULE-BOOK-006](#rule-book-006--duplicate-and-concurrent-actions), [RULE-PAY-004](#rule-pay-004--idempotent-financial-events), [RULE-OFFLINE-002](#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-004](#rule-offline-004--conflict-preservation), [RULE-OFFLINE-005](#rule-offline-005--local-cleanup-and-eviction) |
| [DEC-042](02-requirements-clarification.md#dec-042--browser-push-notifications) — Browser push notifications; PENDING TECHNICAL EVALUATION | [RULE-NOTIFY-005](#rule-notify-005--optional-channels) |
| [DEC-043](02-requirements-clarification.md#dec-043--local-development-environment) — Local development environment; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-044](02-requirements-clarification.md#dec-044--postgresql-database-engine) — PostgreSQL Database Engine; APPROVED — DATABASE ENGINE ONLY | Approved target-engine constraint, not a business policy: [NFR-INTEGRITY-001](03-software-requirements-specification.md#nfr-integrity-001--approved-relational-engine); access/migration/hosting/recovery pending. |
| [DEC-045](02-requirements-clarification.md#dec-045--package-manager-and-runtime-standardisation) — Package manager and runtime standardisation; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-046](02-requirements-clarification.md#dec-046--test-driven-development) — Test-driven development; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-047](02-requirements-clarification.md#dec-047--engineering-automation-and-quality-standards) — Engineering automation and quality standards; PENDING TECHNICAL EVALUATION | [RULE-NOTIFY-004](#rule-notify-004--retries-and-duplicates) |
| [DEC-048](02-requirements-clarification.md#dec-048--git-workflow-and-contribution-standards) — Git workflow and contribution standards; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-049](02-requirements-clarification.md#dec-049--release-and-versioning-strategy) — Release and versioning strategy; PENDING TECHNICAL EVALUATION | Governance/engineering/supporting evaluation dependency; D-03 Appendix D/ER/EI requirements cover it, no separate business rule manufactured. |
| [DEC-050](02-requirements-clarification.md#dec-050--media-upload-recovery) — Media upload recovery; PENDING TECHNICAL EVALUATION | [RULE-MEDIA-003](#rule-media-003--upload-recovery), [RULE-MEDIA-004](#rule-media-004--incomplete-upload-lifecycle) |
| [DEC-051](02-requirements-clarification.md#dec-051--localisation) — Localisation; PENDING DECISION | [RULE-SERVICE-004](#rule-service-004--geographical-eligibility), [RULE-COM-004](#rule-com-004--currency-precision), [RULE-LOC-001](#rule-loc-001--currency-and-precision), [RULE-LOC-002](#rule-loc-002--regional-time), [RULE-LOC-003](#rule-loc-003--phone-and-service-areas), [RULE-LOC-004](#rule-loc-004--language-scope) |

## Appendix C — Financial Calculation Examples

### C.1 Existing simulated two-sided fees

For **F = 100,000 cents (R1,000)**, the current code calculates creator fee **10,000 cents**, creator amount **90,000**, requester charge **110,000** and platform amount **20,000**, before deferred mentor/campaign effects. This is the existing **simulated** example, not a 10%-total tariff or real transfer. The five alternative models are tabulated once in Section 16, not redefined here.

### C.2 Rounding boundary — existing behaviour only

A synthetic **F = 5 cents** yields `Math.round(5 / 10) = 1` cent under the existing positive-number calculation: requester **6**, creator **4**, platform **2** cents. This demonstrates why rounding/base/collection/refund policy needs DEC-002 confirmation. It is **not** an approved minimum fee, rate change, target precision policy or actual transaction.

### C.3 Refund and net-record parameters

Refund eligibility, partial amounts, collection/reversal/commission allocation and confirmed net adjustments remain DEC-018/019/002. No percentage or refund deadline is supplied. An outside refund report/acknowledgement is evidence to classify, not an operation reversing external money. Historical corrections retain original transaction and policy provenance under the adopted rule.

## Appendix D — Source References and Validation Summary

### D.1 Source evidence

Required source documents were read in full: [roadmap v0.4 refinement baseline](../SYSTEM_DESIGN_ROADMAP.md), [D-01](../audits/01-existing-system-audit.md), [D-02](02-requirements-clarification.md), [PRODUCT](../../../PRODUCT.md), [DESIGN](../../../DESIGN.md), [README](../../../README.md) and [historic design](../../rebook/system-design.md), with [system analysis](../../rebook/system-analysis.md). D-03 Appendix E/family evidence indexes contain the relevant code/migration/test/configuration references. No current API/file/database counts are regenerated as runtime results.

| Rule concern | Current evidence |
|---|---|
| Role/session/identity | D-01 Section 14/Appendix C; `api/domains/accounts/accounts.ts:33-50,139-196,225-239`; `api/domains/trust/verification.ts:206-298` |
| Originals/public consent | `api/domains/vault/vault.ts:94-179`; `api/domains/creators/hub.ts:158-194,356-391` |
| Booking/agreement/alternatives | `api/domains/marketplace/booking.ts:14-19,47-54,124-158,284-307`; `api/routes/bookings.mjs:129-132`; AUD-003/016 |
| Jobs/reviews | `api/domains/marketplace/jobs.ts:126-300`; `api/domains/marketplace/reviews.ts:43-88` |
| Financial arithmetic/history | `api/domains/payments/settlement.mjs:1-114`; AUD-004/007/008/011 |
| Operational gaps / proof limits | D-01 Sections 19–24 and Appendix F.2 search boundaries; no live provider, production dataset, restoration/device/performance test reviewed |
| Engine confirmation | D-02 DEC-044: System Designer confirmation 15 December 2026, target PostgreSQL only; SQLite remains implemented, other choices pending |

### D.2 Cross-document validation and limits

Counts use unique RULE headings and DT headings, not repeated indexes/matrices. Every rule links to D-03 requirements or an explicit policy source; all functional requirements link back to relevant rules. Criteria remain in D-03, avoiding duplicate test definitions. All BR/DEC/AUD/ADR/SD/requirement/RULE/AC references, anchors/files/line bounds, table columns/headings/fences and illustrative financial arithmetic are checked before roadmap maintenance.

Current v0.2 inventory: **129 unique rules / 24 domains**; approval totals remain **50 CONFIRMED, 21 PROPOSED and 58 CONDITIONAL**. All 129 Required outcome, trigger, actor and violation fields were refined individually. **14 decision tables now contain 78 condition rows**; DT-12 separates reported-review moderation from dispute/refund eligibility. **285 FR/rule edges** match reverse references after the semantic association corrections documented in D-03 Appendix E. No structural count establishes policy approval or passing tests.

Only the authorised D-03/D-04 files are created and roadmap updated. D-01/D-02/root documents, unrelated uncommitted files, branch/HEAD and Git index are preserved. No code/configuration/dependency/database or provider changes, tests/builds/services/containers, Git writes or Phase 3 activity occur. No secret values, personal machine paths or real personal records are included. Static source/consistency checks do not establish legal compliance, stakeholder acceptance, verified income or pilot readiness.

### D.3 Change history and semantic quality review

| Version | Date (Africa/Johannesburg) | Change / remaining review |
|---|---|---|
| 0.1 | 15 December 2026 | Initial 129-rule catalogue and 14 decision tables; business confirmation pending |
| 0.2 | 15 December 2026 | Targeted refinement after the initial independent quality review: rule-specific outcomes, operation-complete triggers, precise actors/violations, shared conventions, five irrelevant mapping removals/one rule substitution, BR-04 provenance repair, DT-12 moderation separation and D-03 v0.2 alignment; formal business/privacy/technical acceptance pending |

All original rule/decision-table IDs remain. No rule approval classification changes: a fingerprint's truthful meaning is CONFIRMED **within the enabled feature**, whereas exposing fingerprint checking is a PROPOSED/COULD requirement; direct-payment evidence labels are mandatory **if** that workflow is adopted. Rules do not inherit every linked requirement's MoSCoW value. D-03 Appendix E lists all three requirement approval corrections and the complete priority-provenance ledger.

Outcome review covers every domain and all booking/financial/access/privacy/offline rules. Each rule now identifies what becomes true or remains unchanged, which role/process acts and what refusal/recovery consequence follows. Related-requirement ranges are expanded during bidirectional validation, not merely compared as endpoint strings. DT-01–DT-14 were checked against their rule conditions; the separate report/dispute cases and release/dispute boundary retain pending DEC-017/018/027 authority. Exact rights/windows/amounts/retention/provider decisions remain open.

Arithmetic review retains all five R1,000 illustrative models in Section 16 and the existing rounding boundary in Appendix C: amounts are integer cents, client minus creator equals platform in each model, and no tariff/rounding/refund percentage is adopted. Confirmed refund execution remains distinct from approval and direct reports cannot reverse external transfers.

The 30 semantic relationships reviewed are recorded in [D-03 Appendix E.4](03-software-requirements-specification.md#e4-semantic-consistency-review). These checks complement, rather than derive from, identifier/link/table validation. The initial independent review is supplied project evidence; this revision's author checks are not a new independent approval. Stakeholder responses, technical/privacy review, final numerical targets and runtime/device/restore evidence remain pending. No application test, provider operation, migration or Phase 3 model is performed.
