# Rebook — Business Workflows

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document / version | D-08 / 0.1 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Created / last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Product and Workstream Review |
| Source baseline | [Roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.5 was the planning baseline when these drafts were authored; v0.6 is the current roadmap, synchronised with their Phase 3 status (IN PROGRESS; stakeholder acceptance and Phase 3 completion remain pending); [D-01 audit](../audits/01-existing-system-audit.md) corrected v0.1; [D-02](../requirements/02-requirements-clarification.md) v0.1; [D-03](../requirements/03-software-requirements-specification.md) v0.2; [D-04](../requirements/04-business-rules.md) v0.2 |
| Repository / branch / referenced HEAD | rebook / docs/system-design / ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Review boundary | Author source/model consistency checks only; stakeholder/lead walkthrough, formal acceptance and runtime evidence pending |
| Database boundary | SQLite remains implemented; DEC-044 approves PostgreSQL target engine only; no migration or access/provider choice |

## Table of Contents

- [1. Purpose and reading conventions](#1-purpose-and-reading-conventions)
- [2. AS-IS journey and requirements boundaries](#2-as-is-journey-and-requirements-boundaries)
- [3. Registration and contact verification](#3-registration-and-contact-verification)
- [4. Identity and business assurance](#4-identity-and-business-assurance)
- [5. Publication, discovery and content preparation](#5-publication-discovery-and-content-preparation)
- [6. Direct booking and conditional job booking](#6-direct-booking-and-conditional-job-booking)
- [7. Cancellation, expiration and no-shows](#7-cancellation-expiration-and-no-shows)
- [8. Delivery, revision and approval](#8-delivery-revision-and-approval)
- [9. Sandbox and conditional external-payment records](#9-sandbox-and-conditional-external-payment-records)
- [10. Refunds, disputes and administrative intervention](#10-refunds-disputes-and-administrative-intervention)
- [11. Reviews, earnings and pilot measurement](#11-reviews-earnings-and-pilot-measurement)
- [12. Connectivity, drafts and failed-request recovery](#12-connectivity-drafts-and-failed-request-recovery)
- [13. Interrupted media transfers](#13-interrupted-media-transfers)
- [14. Application updates and stale clients](#14-application-updates-and-stale-clients)
- [15. Workflow comparison and review limits](#15-workflow-comparison-and-review-limits)

## 1. Purpose and reading conventions

This document analyses who acts, what information becomes authoritative and how exceptions affect the business journey. It does not define final booking/payment state machines, service boundaries, contracts, storage mechanisms, provider choices or deployment.

A **requirements flow** is a capability or constraint specified in D-03/D-04. **Conditional** means the associated DEC outcome is not approved. A branch labelled “policy permits” is not a default permission or an invented policy. Mandatory BR-08 unsuccessful-outcome handling and BR-14 privacy constraints apply even where dashboard, identity or offline scope remains undecided.

Actor actions are separated from “Rebook” information processing and “System process” automation. Reviewer authority requires an approved purpose-specific grant. “Requester” means the booking's individual client or a permitted manager for its named business; membership in another business does not qualify.

The diagrams below are behavioural analysis views. Their order expresses logical dependencies, not transaction boundaries or a selected orchestration design. All are unrendered author drafts; no depicted scenario was executed.

## 2. AS-IS journey and requirements boundaries

| Journey | AS-IS static evidence | Required/conditional change |
|---|---|---|
| Account → contact proof | Email registration/Google and code checks exist; delivery adapter logs codes. | BR-01 phone-first access and operational verification delivery; DEC-010/037 recovery and budget. |
| Assurance → publication | Manual person/business evidence and separate creator review exist; public copies derive from originals. | Independent privacy obligations; external/manual assurance, informal eligibility and publication review remain DEC-003/021/024/027. |
| Discovery → work | Public discovery and fallback advice; direct and job-based booking; five implemented work states. | Confirmed direct-booking/exception outcomes; job pilot scope DEC-009 and agreement detail DEC-028. |
| Work → payment/earnings | Acceptance sets a simulated secured flag; read-time settlement and labelled simulated CSV. | Required sandbox held-payment lifecycle; direct records and genuine eligibility remain DEC-001/019. |
| Delivery → feedback | Private file delivery, change requests, requester approval and eligible reviews. | Complete unsuccessful outcomes, permissions, historical terms and review exceptions; DEC-015–018/028. |
| Operations → readiness | Limited verification/publication administration, deployment declarations and test sources. | Core exception operations, recovery evidence, device acceptance and owned support; DEC-013/025/031–033/040. |
| Offline/update → recovery | No production PWA/offline/sync capability established by audit/source inspection. | Proposed local drafts, explicit online revalidation and update/retry behaviour; DEC-038–042/049/050. |

Source anchors: [D-01 sections and findings](../audits/01-existing-system-audit.md), [D-05 boundaries](05-system-analysis.md), and [D-06](06-use-case-specification.md). Current code includes `api/domains/trust/verification.ts`, `api/domains/creators/hub.ts`, `api/domains/marketplace/booking.ts` and `api/domains/payments/settlement.mjs`. A described target outcome does not resolve an audit finding.

## 3. Registration and contact verification

**Scope:** BR-01 MUST. Phone access is a confirmed target gap; the existing email method is not silently substituted. Account eligibility, alternative authentication and recovery details remain pending. The applicant initiates registration; the delivery interface conveys a code; Rebook evaluates proof, not the provider alone.

### DG-16 — Registration and contact proof

```mermaid
flowchart TD
    A["Applicant: enter contact and permitted account details"] --> B["Rebook: check input and duplicate account"]
    B --> C{"Input eligible?"}
    C -->|"No"| D["Applicant: correct input or use approved recovery"]
    C -->|"Yes"| E["Rebook: establish pending contact proof"]
    E --> F["Delivery interface: attempt verification message"]
    F --> G{"Delivery outcome"}
    G -->|"Failure / unknown"| H["Rebook: show unverified status and recovery choices"]
    H --> I["Applicant: retry within approved limits or seek support"]
    I --> E
    G -->|"Sent"| J["Applicant: submit received code"]
    J --> K{"Proof valid and current?"}
    K -->|"No"| L["Rebook: refuse proof; preserve unverified status"]
    L --> I
    K -->|"Yes"| M["Rebook: record verified contact"]
    M --> N["Applicant: continue eligible onboarding"]
```


An expired, incorrect or exhausted code does not activate the contact. Delivery success does not itself verify ownership. Retry frequency, contact correction, account enumeration protection and support verification must be resolved under DEC-010/037; no retry count or age/registration rule is newly approved here. Existing eligibility checks are AS-IS evidence, not automatic target policy.

Logout invalidates permitted access and applies the adopted local cleanup policy; account recovery must establish identity without granting staff unrestricted access. An interrupted registration must not create a second authoritative account on retry.

Related use cases: [UC-001](06-use-case-specification.md#uc-001--register-a-phone-based-account), [UC-002](06-use-case-specification.md#uc-002--verify-a-contact-and-recover-delivery-failure), [UC-003](06-use-case-specification.md#uc-003--access-sign-out-or-recover-an-account). Requirements/rules: [FR-AUTH-001](../requirements/03-software-requirements-specification.md#fr-auth-001--phone-registration), [FR-AUTH-003](../requirements/03-software-requirements-specification.md#fr-auth-003--contact-verification), [FR-AUTH-010](../requirements/03-software-requirements-specification.md#fr-auth-010--recovery-request), [RULE-AUTH-002](../requirements/04-business-rules.md#rule-auth-002--verification-challenge-validity), [RULE-AUTH-005](../requirements/04-business-rules.md#rule-auth-005--duplicate-registration). Pending decisions: [DEC-010](../requirements/02-requirements-clarification.md#dec-010--messaging-budget), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

## 4. Identity and business assurance

**Scope:** BR-09 remains SHOULD, proposed MUST unconfirmed; BR-14 is mandatory independently. Current manual review checks person evidence and business representation. Identity assurance is not creative quality approval.

### DG-17 — Applicant, assurance and evidence lifecycle

```mermaid
sequenceDiagram
    actor Applicant
    participant Rebook
    participant Assurance as Conditional external assurance interface
    actor Reviewer as Authorised identity or business reviewer
    Applicant->>Rebook: Purpose-specific assurance application
    Rebook->>Rebook: Check contact, ownership and representation prerequisites
    alt External model approved under DEC-003
        Rebook->>Assurance: Minimum permitted verification information
        Assurance-->>Rebook: Outcome/reference or unresolved failure
    else Approved manual alternative
        Rebook-->>Reviewer: Assigned case and permitted evidence
        Reviewer->>Rebook: Reasoned approval or rejection
    end
    alt Sufficient approved assurance
        Rebook-->>Applicant: Outcome and eligible next actions
    else Incomplete or rejected
        Rebook-->>Applicant: Missing information or permitted rejection reason
        Applicant->>Rebook: Permitted correction or resubmission
    else Abandoned or provider result unknown
        Rebook->>Rebook: Preserve unresolved status; apply approved evidence policy
        Rebook-->>Applicant: Recovery route and pending status
    end
```


The reviewer role is purpose-specific; a publication reviewer is not automatically an identity reviewer. Business assurance separately checks the applicant's authority for the named business. CIPC registration and evidence of legitimate informal trading are not equivalent; DEC-021 determines an acceptable alternative. Individual clients remain subject to DEC-022 eligibility.

Pending evidence needs an agreed expiry/disposal responsibility, including files, derived information and backups; there is no approved retention period. A provider outage must not become approval. Rebook should retain only information justified by the selected process; no provider or no-document-storage implementation is assumed. Closure, export/correction and deletion requests use a category-level privacy assessment under DEC-024/030, preserving legitimately required history rather than silently deleting it.

Related use cases: [UC-004](06-use-case-specification.md#uc-004--exercise-personal-information-rights), [UC-005](06-use-case-specification.md#uc-005--obtain-creatorperson-identity-assurance), [UC-006](06-use-case-specification.md#uc-006--verify-business-representation-and-trading-status). Requirements/rules: [FR-TRUST-004](../requirements/03-software-requirements-specification.md#fr-trust-004--verification-submission), [FR-TRUST-008](../requirements/03-software-requirements-specification.md#fr-trust-008--resubmission), [FR-TRUST-010](../requirements/03-software-requirements-specification.md#fr-trust-010--outcome-only-identity-option), [FR-DATA-003](../requirements/03-software-requirements-specification.md#fr-data-003--personal-data-export), [RULE-TRUST-003](../requirements/04-business-rules.md#rule-trust-003--no-document-storage-objective), [RULE-TRUST-005](../requirements/04-business-rules.md#rule-trust-005--informal-business-evidence), [RULE-PRIV-003](../requirements/04-business-rules.md#rule-priv-003--retention-policy). Pending decisions: [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](../requirements/02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

## 5. Publication, discovery and content preparation

### DG-19 — Owner-controlled publication and withdrawal

```mermaid
sequenceDiagram
    actor Creator
    participant Rebook
    actor Reviewer as Publication reviewer if policy requires
    actor Viewer as Public viewer
    Creator->>Rebook: Owned original, profile/service terms and publication selection
    Rebook->>Rebook: Check ownership, assurance, completeness and permitted consent
    alt Separate review required by approved DEC-027 outcome
        Rebook-->>Reviewer: Purpose-limited publication case
        Reviewer->>Rebook: Reasoned publication outcome
    end
    alt All applicable gates satisfied
        Rebook->>Rebook: Preserve original; prepare consented public representation
        Rebook-->>Viewer: Eligible public profile, offer and preview
    else Gate missing or consent withheld
        Rebook-->>Creator: Private/incomplete outcome and correction route
    end
    Creator->>Rebook: Withdraw eligible public representation
    Rebook->>Rebook: Apply publication withdrawal and retention policy
    Rebook-->>Viewer: Representation no longer eligible for discovery
```


Profile edits and price changes affect new offers, not accepted agreement history. A public viewer receives only the approved representation; original files and private deliveries remain access-controlled. Original export/protection may support portfolio/delivery even if the standalone Vault interface is omitted under DEC-007. Fingerprint checks, if in scope, compare bytes and do not prove authorship.

### DG-18 — Discovery, explanations and human choice

```mermaid
sequenceDiagram
    actor Requester
    participant Rebook
    participant Advice as Optional advisory interface
    Requester->>Rebook: Need, category and permitted service area
    Rebook->>Rebook: Select eligible public profiles and available offers
    opt Permitted advisory usage available
        Rebook->>Advice: Minimum approved discovery context
        Advice-->>Rebook: Candidate advice or unavailable response
    end
    Rebook->>Rebook: Validate candidates; use fallback ranking when needed
    Rebook-->>Requester: Candidates with reasons, or clear no-result outcome
    Requester->>Rebook: Choose a current service for a booking draft
    Rebook->>Rebook: Recheck current offer and eligibility before request
```


BR-04 explanations and recommendations remain required independently of optional Studio AI. A stale result is not proof that the service is still available. Hidden/suspended or ineligible profiles must not reappear through an advisory response.

**Conditional Studio subflow (DEC-008/029):** user enters permitted brief information → editable template/advisory draft → human edits/rejects/approves → only the approved content is used for the chosen purpose. Provider failure retains a useful template fallback where adopted. Neither a provider response nor human content approval grants financial authority; AI does not determine price, commission or payout.

Related use cases: [UC-007](06-use-case-specification.md#uc-007--manage-owned-private-originals-and-portable-records), [UC-008](06-use-case-specification.md#uc-008--maintain-a-creator-profile-and-consented-portfolio), [UC-009](06-use-case-specification.md#uc-009--offer-and-maintain-a-priced-service), [UC-010](06-use-case-specification.md#uc-010--discover-creatives-and-understand-recommendations), [UC-011](06-use-case-specification.md#uc-011--prepare-and-approve-a-studio-draft). Requirements/rules: [FR-HUB-004](../requirements/03-software-requirements-specification.md#fr-hub-004--publication-permission), [FR-HUB-009](../requirements/03-software-requirements-specification.md#fr-hub-009--visibility-control), [FR-SERVICE-008](../requirements/03-software-requirements-specification.md#fr-service-008--usage-rights), [FR-MATCH-005](../requirements/03-software-requirements-specification.md#fr-match-005--relevant-recommendations), [FR-MATCH-006](../requirements/03-software-requirements-specification.md#fr-match-006--recommendation-explanations), [FR-STUDIO-004](../requirements/03-software-requirements-specification.md#fr-studio-004--draft-editing-and-rejection), [RULE-HUB-002](../requirements/04-business-rules.md#rule-hub-002--public-copy-boundary), [RULE-MATCH-003](../requirements/04-business-rules.md#rule-match-003--no-ai-discovery-fallback), [RULE-AI-005](../requirements/04-business-rules.md#rule-ai-005--unavailable-ai). Pending decisions: [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-004](../requirements/02-requirements-clarification.md#dec-004--identity-verification-priority), [DEC-007](../requirements/02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-008](../requirements/02-requirements-clarification.md#dec-008--studio-ai-inclusion), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-029](../requirements/02-requirements-clarification.md#dec-029--ai-permissions-and-usage), [DEC-051](../requirements/02-requirements-clarification.md#dec-051--localisation).

## 6. Direct booking and conditional job booking

The **requester** initiates a direct request; only the **booked creator** accepts or declines. A manager must represent the booking's business, not merely hold a global manager role. Individual client eligibility and service-area policy remain DEC-022/026. Accepted terms preserve the agreement version; the exact required terms await DEC-028.

### 6.1 Booking agreement and conflicting actions

```mermaid
sequenceDiagram
    actor Requester
    participant Rebook
    actor Creator as Booked creator
    Requester->>Rebook: Current service selection and proposed agreement
    Rebook->>Rebook: Check participant authority, current offer and duplicate context
    Rebook-->>Creator: Recorded booking request and preserved proposed terms
    par Competing actions where each is eligible
        Creator->>Rebook: Accept request against observed version
    and
        Requester->>Rebook: Cancel request under approved policy
    end
    Rebook->>Rebook: Establish at most one conflicting authoritative outcome
    Rebook-->>Creator: Authoritative result or clear conflict
    Rebook-->>Requester: Same authoritative result or clear conflict
    Rebook->>Rebook: Preserve history; avoid duplicate financial effects
```

This is an interaction analysis, not the final Phase 6 booking state machine (DG-33). A server outcome must be reconciled after a lost acknowledgement. Acceptance is neither genuine payment confirmation nor permission to edit historical terms. Subsequent amendments require explicit agreement and retained history if approved under DEC-028.

### 6.2 Conditional job route

If DEC-009 includes jobs: authorised poster drafts/publishes → eligible creator applies or receives invitation → poster shortlists/selects → selected applicant is hired into a booking → both parties follow the same agreement, delivery and exception constraints. Withdrawn/declined/closed applications must show their actual outcome. A failed hired booking requires an explicitly authorised reopening/new-selection path; existing hired status must not be silently reset. Existing job functions do not decide pilot inclusion.

### 6.3 Decline and confirmation

An eligible creator decline records the work outcome and notifies the requester; any refund decision is assessed separately using the actual financial mode and evidence. A decline cannot claim that a refund happened. Confirmation must satisfy the approved agreement/eligibility policy without inventing a paid flag. Urgent requests and the proposed 24-hour response window remain DEC-014 questions, not fixed rules.

Related use cases: [UC-012](06-use-case-specification.md#uc-012--post-a-job-select-an-applicant-and-recover-a-failed-hire), [UC-013](06-use-case-specification.md#uc-013--request-a-direct-booking-and-establish-its-agreement), [UC-014](06-use-case-specification.md#uc-014--accept-and-confirm-a-booking), [UC-015](06-use-case-specification.md#uc-015--decline-an-eligible-request). Requirements/rules: [FR-BOOK-001](../requirements/03-software-requirements-specification.md#fr-book-001--direct-service-request), [FR-BOOK-003](../requirements/03-software-requirements-specification.md#fr-book-003--creator-acceptance), [FR-BOOK-004](../requirements/03-software-requirements-specification.md#fr-book-004--creator-decline), [FR-BOOK-007](../requirements/03-software-requirements-specification.md#fr-book-007--agreement-snapshot), [FR-BOOK-015](../requirements/03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-JOB-010](../requirements/03-software-requirements-specification.md#fr-job-010--unsuccessful-hire-recovery), [RULE-BOOK-003](../requirements/04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions). Pending decisions: [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-021](../requirements/02-requirements-clarification.md#dec-021--informal-business-eligibility), [DEC-022](../requirements/02-requirements-clarification.md#dec-022--individual-client-eligibility), [DEC-026](../requirements/02-requirements-clarification.md#dec-026--pilot-geographical-boundaries), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

## 7. Cancellation, expiration and no-shows

### DG-23 — Unsuccessful-work assessment

```mermaid
flowchart TD
    A["Eligible booking party: request cancellation / report no-show"] --> C["Rebook: check participation, current work and agreement"]
    B["System process: observe potential acceptance deadline"] --> C
    C --> D{"Which outcome is being assessed?"}
    D -->|"Cancellation"| E["Assess stage, actor, completed work and agreed policy"]
    D -->|"Expiration"| F["Recheck current version and approved deadline"]
    D -->|"No-show report"| G["Preserve allegation and permitted evidence for review"]
    E --> H{"Outcome authorised?"}
    F --> H
    G --> I["Authorised reviewer: evaluate disputed facts"]
    I --> H
    H -->|"No / unknown policy"| J["Retain current authority; explain refusal or escalation"]
    H -->|"Yes"| K["Record permitted work outcome and reason"]
    K --> L["Notify parties; assess separate refund / dispute consequences"]
    L --> M["Offer approved retry, new request or conditional job recovery"]
```


No-show reporting does not itself prove fault or determine a fee. Acceptance/expiration racing requires one authoritative result. Expiration acts on an approved deadline, not an assumed 24-hour rule; urgent booking behaviour remains open. Cancellation after work begins needs a policy outcome and financial assessment, not automatic full refund. The responsible system process and its fallback operator require ownership under DEC-025; the diagram does not select background-processing tooling.

Related use cases: [UC-016](06-use-case-specification.md#uc-016--request-cancellation-at-an-eligible-stage), [UC-017](06-use-case-specification.md#uc-017--expire-a-request-and-identify-recovery), [UC-018](06-use-case-specification.md#uc-018--report-and-review-a-no-show). Requirements/rules: [FR-BOOK-012](../requirements/03-software-requirements-specification.md#fr-book-012--cancellation), [FR-BOOK-013](../requirements/03-software-requirements-specification.md#fr-book-013--expiration), [FR-BOOK-014](../requirements/03-software-requirements-specification.md#fr-book-014--no-show-reporting), [FR-REFUND-001](../requirements/03-software-requirements-specification.md#fr-refund-001--refund-request), [RULE-BOOK-009](../requirements/04-business-rules.md#rule-book-009--stage-dependent-cancellation), [RULE-BOOK-010](../requirements/04-business-rules.md#rule-book-010--expiration-outcome), [RULE-BOOK-011](../requirements/04-business-rules.md#rule-book-011--no-show-outcome). Pending decisions: [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels).

## 8. Delivery, revision and approval

### DG-20 — Private delivery with incomplete-upload handling

```mermaid
sequenceDiagram
    actor Creator as Booked creator
    participant Rebook
    actor Requester as Authorised requester
    Creator->>Rebook: Delivery description and eligible owned files
    Rebook->>Rebook: Check booking authority, file ownership and completion
    alt Transfer incomplete, invalid or cancelled
        Rebook-->>Creator: Incomplete outcome; permitted recovery choices
        Note over Rebook,Requester: No completed delivery is announced
    else Complete and authorised
        Rebook->>Rebook: Preserve delivery version and recipient access
        Rebook-->>Creator: Recorded delivery reference
        Rebook-->>Requester: Delivery notification and permitted private access
    end
```

### DG-22 — Revision and repeated delivery

```mermaid
sequenceDiagram
    actor Requester as Authorised requester
    participant Rebook
    actor Creator as Booked creator
    Requester->>Rebook: Change request referring to delivery and agreement
    Rebook->>Rebook: Check eligible stage and approved revision allowance
    alt Permitted revision
        Rebook-->>Creator: Recorded requested changes
        Creator->>Rebook: Acknowledgement and revised delivery
        Rebook->>Rebook: Preserve prior and new delivery history
        Rebook-->>Requester: Revised work available for review
    else Allowance disputed or response overdue
        Rebook-->>Requester: Pending issue and escalation route
        Rebook-->>Creator: Pending issue; no fabricated approval
    end
```

### DG-21 — Approval, completion and separate financial eligibility

```mermaid
sequenceDiagram
    actor Requester as Authorised requester
    participant Rebook
    actor Creator
    actor Reviewer as Authorised escalation reviewer
    alt Requester explicitly approves eligible delivery
        Requester->>Rebook: Approval referring to current delivery
        Rebook->>Rebook: Validate authority and preserve work completion history
        Rebook-->>Creator: Recorded completion outcome
        Rebook->>Rebook: Assess review eligibility separately from financial evidence
    else No response by a policy-defined review point
        Rebook-->>Requester: Permitted reminder
        Rebook-->>Reviewer: Unresolved review case if policy permits
        Note over Rebook,Creator: No automatic approval or release inferred
    else Delivery disputed
        Requester->>Rebook: Dispute with permitted evidence
        Rebook-->>Reviewer: Purpose-limited dispute referral
    end
```


The proposed 72-hour delivery review and 24-hour revision acknowledgement remain unconfirmed DEC-015. Reviewers do not automatically receive authority to approve work or release funds. Repeated submissions preserve version provenance and agreed revision terms. A client must not access another booking's private files. Completion may permit a review under BR-07; genuine earnings additionally require eligible payment evidence under DEC-019.

Related use cases: [UC-019](06-use-case-specification.md#uc-019--submit-private-work-and-retain-delivery-versions), [UC-020](06-use-case-specification.md#uc-020--review-delivery-request-revision-and-approve-work), [UC-028](06-use-case-specification.md#uc-028--review-eligible-completed-work). Requirements/rules: [FR-DELIVERY-001](../requirements/03-software-requirements-specification.md#fr-delivery-001--deliverable-submission), [FR-DELIVERY-004](../requirements/03-software-requirements-specification.md#fr-delivery-004--client-approval), [FR-DELIVERY-006](../requirements/03-software-requirements-specification.md#fr-delivery-006--revised-delivery), [FR-DELIVERY-010](../requirements/03-software-requirements-specification.md#fr-delivery-010--completion-outcome), [RULE-DELIVERY-002](../requirements/04-business-rules.md#rule-delivery-002--delivery-eligibility), [RULE-DELIVERY-004](../requirements/04-business-rules.md#rule-delivery-004--revision-allowance), [RULE-DELIVERY-005](../requirements/04-business-rules.md#rule-delivery-005--silence-is-not-financial-approval). Pending decisions: [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

## 9. Sandbox and conditional external-payment records

BR-06 sandbox held payments remain MUST. A current simulated “secured” booking flag is insufficient. The following is a business evidence sequence, not a provider contract, final payment state machine (DG-34), or completed payment integration.

### 9.1 Required sandbox evidence sequence

```mermaid
sequenceDiagram
    actor Payer
    participant Rebook
    participant Sandbox as Unselected sandbox interface
    actor Reviewer as Authorised reconciliation reviewer
    Payer->>Rebook: Eligible sandbox payment instruction
    Rebook->>Rebook: Validate agreed amount, currency, mode and permission
    Rebook->>Sandbox: Sandbox instruction with identifiable logical operation
    Sandbox-->>Rebook: Event or status, or failure / unknown outcome
    Rebook->>Rebook: Reconcile authoritative sandbox evidence
    alt New valid event
        Rebook->>Rebook: Preserve one financial effect and event history
    else Exact repeated logical event
        Rebook->>Rebook: Retain existing effect without duplication
    else Conflicting event or unknown outcome
        Rebook-->>Reviewer: Reconciliation case and permitted evidence
    end
    Rebook-->>Payer: Accurate confirmed, failed or unresolved sandbox outcome
    Note over Payer,Sandbox: No live platform transfer is authorised
```

Release is a separate eligible instruction after the approved work/dispute/financial conditions are satisfied; provider confirmation must substantiate the result. Non-response by a client is not release authority. Failed or unknown release/refund outcomes retain their unresolved status until reconciled. Commission, rounding, release conditions and provider sandbox capabilities remain DEC-001/002/015/017/018/019; Phase 6 will finalise the lifecycle and provider ADR.

### 9.2 Conditional direct-payment record

If DEC-001 adopts recording: payer reports an outside payment → Rebook labels it as a report → creator acknowledges or disputes receipt under the selected confirmation policy → Rebook preserves provenance and unresolved disagreements → eligible completed work may appear in a correctly labelled earnings record under DEC-019. The acknowledgement method is unapproved. No report initiates, verifies through a provider, reverses or transfers real money.

Illustrative commissions remain proposals: current simulation charges 10% each side; no pilot commission model is approved. The [D-04 illustrative calculation table](../requirements/04-business-rules.md) remains the financial-policy reference.

Related use cases: [UC-021](06-use-case-specification.md#uc-021--demonstrate-sandbox-initiation-hold-and-failure), [UC-022](06-use-case-specification.md#uc-022--demonstrate-an-eligible-sandbox-release), [UC-023](06-use-case-specification.md#uc-023--report-a-direct-payment-and-acknowledge-receipt). Requirements/rules: [FR-PAY-001](../requirements/03-software-requirements-specification.md#fr-pay-001--sandbox-initiation), [FR-PAY-006](../requirements/03-software-requirements-specification.md#fr-pay-006--approval-linked-release), [FR-PAY-007](../requirements/03-software-requirements-specification.md#fr-pay-007--duplicate-payment-events), [FR-PAY-009](../requirements/03-software-requirements-specification.md#fr-pay-009--reconciliation), [FR-PAY-010](../requirements/03-software-requirements-specification.md#fr-pay-010--direct-payment-report), [FR-PAY-011](../requirements/03-software-requirements-specification.md#fr-pay-011--creator-receipt-acknowledgement), [RULE-PAY-001](../requirements/04-business-rules.md#rule-pay-001--sandbox-obligation), [RULE-PAY-004](../requirements/04-business-rules.md#rule-pay-004--idempotent-financial-events), [RULE-PAY-006](../requirements/04-business-rules.md#rule-pay-006--direct-payment-recording), [RULE-PAY-008](../requirements/04-business-rules.md#rule-pay-008--no-live-platform-payments). Pending decisions: [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-033](../requirements/02-requirements-clarification.md#dec-033--isolated-testing-environment), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

## 10. Refunds, disputes and administrative intervention

### 10.1 Refund assessment and evidence

```mermaid
sequenceDiagram
    actor Party as Eligible booking party
    participant Rebook
    actor Reviewer as Authorised refund decision-maker
    participant Sandbox as Unselected sandbox interface
    Party->>Rebook: Refund request with reason and work/payment reference
    Rebook-->>Reviewer: Work stage, agreement, financial history and evidence
    Reviewer->>Rebook: Permitted decision and rationale under approved policy
    alt Approved sandbox refund
        Rebook->>Sandbox: Eligible sandbox refund instruction
        Sandbox-->>Rebook: Confirmed result, failure or unknown outcome
        Rebook->>Rebook: Reconcile once; preserve prior financial history
    else Conditional external refund recording adopted
        Party->>Rebook: Evidence of refund made outside Rebook
        Rebook->>Rebook: Apply approved acknowledgement/provenance rules
        Note over Party,Rebook: Recording does not reverse or transfer money
    else Rejected, incomplete or undecided
        Rebook-->>Party: Actual decision or missing information; no invented refund
    end
    Rebook-->>Party: Accurate refund and case outcome
```

DEC-018 must decide eligibility for decline, client/creator cancellation, no-show, non-delivery, work begun, partial/full refund and failure. An approved refund amount is not a completed refund; a previously completed refund cannot be applied again. Refund adjustments, commission consequences and net earnings must reconcile to actual evidence without rewriting the original history.

### 10.2 Dispute evidence and reasoned resolution

```mermaid
sequenceDiagram
    actor Claimant as Eligible booking party
    participant Rebook
    actor Respondent as Other booking party
    actor Reviewer as Authorised independent reviewer
    Claimant->>Rebook: Dispute, affected agreement/delivery and permitted evidence
    Rebook->>Rebook: Check eligibility, evidence access and assignment
    Rebook-->>Respondent: Permitted dispute information and response route
    Respondent->>Rebook: Response and permitted evidence
    Rebook-->>Reviewer: Assigned purpose-limited case
    Reviewer->>Rebook: Reasoned resolution or escalation
    alt Approved appeal or conflict-of-interest route
        Rebook->>Rebook: Reassign/escalate under agreed authority
    end
    Rebook->>Rebook: Preserve resolution and separately eligible work/financial consequences
    Rebook-->>Claimant: Permitted resolution history
    Rebook-->>Respondent: Permitted resolution history
```

Appeal rights, evidence visibility, independent authority and exact financial consequences are DEC-017 questions. The reviewer is not automatically an administrator with unrestricted original/identity access. The process must not disclose another party's unnecessary personal information.

### DG-44 — Purpose-scoped operations and escalation

```mermaid
flowchart TD
    A["Rebook / participant: create operational case"] --> B["Rebook: identify case purpose and eligible reviewers"]
    B --> C{"Authorised reviewer and policy available?"}
    C -->|"No"| D["Assigned support owner: escalate; preserve unresolved status"]
    C -->|"Yes"| E["Reviewer: inspect only permitted case information"]
    E --> F{"Within assigned authority and no conflict?"}
    F -->|"No"| D
    F -->|"Yes"| G["Reviewer: record reasoned decision and permitted consequence"]
    G --> H["Rebook: validate consequence, preserve audit and notify parties"]
    H --> I["Responsible operator: reconcile failed delivery or implementation"]
    D --> J["PM / designated authority: resolve assignment or scope"]
```


This diagram prepares operational analysis but does **not** establish the “confirmed minimum” dashboard/function set. DEC-005/013/025/035/037 remain open, so SD-03-021 is only partially satisfied. BR-08 exception handling remains required; a final dashboard priority cannot remove it. Support hours, backup owners, provisioning/removal, sensitive logging and incident responsibilities need named assignment by the appropriate roles.

Related use cases: [UC-024](06-use-case-specification.md#uc-024--request-and-decide-refund-eligibility), [UC-025](06-use-case-specification.md#uc-025--executereconcile-a-sandbox-refund), [UC-026](06-use-case-specification.md#uc-026--record-a-refund-made-outside-rebook), [UC-027](06-use-case-specification.md#uc-027--submit-review-and-resolve-a-dispute), [UC-030](06-use-case-specification.md#uc-030--perform-purpose-scoped-administration-and-escalation), [UC-031](06-use-case-specification.md#uc-031--communicate-essential-events-and-delivery-failures). Requirements/rules: [FR-REFUND-001](../requirements/03-software-requirements-specification.md#fr-refund-001--refund-request), [FR-REFUND-005](../requirements/03-software-requirements-specification.md#fr-refund-005--failed-refund-handling), [FR-REFUND-007](../requirements/03-software-requirements-specification.md#fr-refund-007--external-refund-report), [FR-DISPUTE-003](../requirements/03-software-requirements-specification.md#fr-dispute-003--evidence-access-control), [FR-DISPUTE-005](../requirements/03-software-requirements-specification.md#fr-dispute-005--dispute-resolution), [FR-ADMIN-002](../requirements/03-software-requirements-specification.md#fr-admin-002--booking-oversight), [RULE-REFUND-003](../requirements/04-business-rules.md#rule-refund-003--no-duplicate-refund-effect), [RULE-DISPUTE-003](../requirements/04-business-rules.md#rule-dispute-003--impartial-review), [RULE-ADMIN-001](../requirements/04-business-rules.md#rule-admin-001--administrative-least-privilege). Pending decisions: [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-005](../requirements/02-requirements-clarification.md#dec-005--administration-dashboard-priority), [DEC-013](../requirements/02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-035](../requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

## 11. Reviews, earnings and pilot measurement

**Review flow:** an authenticated eligible requester selects their completed booking → Rebook checks participation, completion and review uniqueness → requester submits rating/comment → permitted review becomes visible → creator may make the allowed response → an eligible report enters purpose-scoped moderation. Unsuccessful bookings do not automatically qualify. Refunded/disputed cases require DEC-017/018 policy; a hidden or reported review is not silently deleted without authority.

### DG-24 — Eligible earnings and honest exports

```mermaid
sequenceDiagram
    actor Creator
    participant Rebook
    Creator->>Rebook: Earnings or shareable-statement request
    Rebook->>Rebook: Check creator ownership and reporting period
    Rebook->>Rebook: Separate simulation, genuine evidence and unresolved reports
    Rebook->>Rebook: Qualify completed work and confirmed payment under DEC-019
    Rebook->>Rebook: Calculate permitted gross, commission, confirmed refund and net
    alt Statement is a genuine earnings view
        Rebook-->>Creator: Eligible amounts with accurate evidence provenance; no sandbox amounts
    else Simulated demonstration view
        Rebook-->>Creator: Explicitly simulated records and amounts
    else Eligibility or reconciliation unresolved
        Rebook-->>Creator: Pending/excluded records and reason, not certified income
    end
```


Preserve historical agreement/commission/event context and refund adjustments. An acknowledgement-based direct-payment record, if adopted, is not independent verification or proof-of-income certification.

**Conditional pilot measurement:** adopted definitions distinguish request, completion, conversion, repeat participant, time-to-first-booking and dispute; exclude demonstration/sandbox populations where they would misstate genuine use; minimise/aggregate personal data and label the reporting interval. DEC-006/023/024 determine scope, definitions and privacy. Proposed weekly reporting is not an approved deadline.

Related use cases: [UC-028](06-use-case-specification.md#uc-028--review-eligible-completed-work), [UC-029](06-use-case-specification.md#uc-029--inspect-export-or-share-eligible-earnings), [UC-032](06-use-case-specification.md#uc-032--measure-the-adopted-pilot-outcomes). Requirements/rules: [FR-REVIEW-001](../requirements/03-software-requirements-specification.md#fr-review-001--completed-booking-eligibility), [FR-REVIEW-003](../requirements/03-software-requirements-specification.md#fr-review-003--review-submission), [FR-EARN-002](../requirements/03-software-requirements-specification.md#fr-earn-002--simulated-separation), [FR-EARN-003](../requirements/03-software-requirements-specification.md#fr-earn-003--direct-payment-labels), [FR-EARN-005](../requirements/03-software-requirements-specification.md#fr-earn-005--refund-adjusted-net), [FR-ANALYTICS-007](../requirements/03-software-requirements-specification.md#fr-analytics-007--demo-exclusion), [RULE-REVIEW-001](../requirements/04-business-rules.md#rule-review-001--completed-work-eligibility), [RULE-EARN-002](../requirements/04-business-rules.md#rule-earn-002--simulated-separation), [RULE-ANALYTICS-003](../requirements/04-business-rules.md#rule-analytics-003--aggregate-privacy). Pending decisions: [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-006](../requirements/02-requirements-clarification.md#dec-006--pilot-analytics-priority), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-023](../requirements/02-requirements-clarification.md#dec-023--analytics-definitions), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-051](../requirements/02-requirements-clarification.md#dec-051--localisation).

## 12. Connectivity, drafts and failed-request recovery

All offline/PWA behaviour is conditional under DEC-038/039; normal browser access remains required. No local draft is a server-side booking, identity result, refund or administrative decision. Background synchronisation and browser push are not universally supported; a foreground user-controlled recovery route is needed if the capability is adopted.

### DG-47 — Connectivity and confidence in displayed information

```mermaid
stateDiagram-v2
    [*] --> Online
    Online --> Degraded: Slow / incomplete response
    Online --> Offline: Connection lost
    Degraded --> Offline: Connection unavailable
    Degraded --> Online: Successful reconciled response
    Offline --> Reconnecting: Connection appears available
    Reconnecting --> Online: Auth and authoritative state revalidated
    Reconnecting --> Offline: Recheck failed
    Reconnecting --> Degraded: Outcome still unknown
    note right of Offline
        Approved cached content only
        Mark stale / unavailable information
        Local drafts do not commit transactions
    end note
    note right of Reconnecting
        Connectivity is not proof of request success
        Reconcile before retrying authority-changing work
    end note
```


These are user-visible connectivity states only, not final work/payment states or a network-detection implementation. Browser signals alone may be misleading; a cached profile must display its limited freshness. Budget Android, storage eviction and unsupported features require physical-device checks under DEC-040.

### DG-48 — Draft ownership, conflict and authoritative conversion

```mermaid
sequenceDiagram
    actor User
    participant Client as Conditional local draft capability
    participant Rebook
    User->>Client: Create/edit eligible text draft
    Client->>Client: Preserve draft, owner context and version under approved policy
    User->>Client: Reopen while offline
    Client-->>User: Recoverable draft or honest expired/evicted outcome
    opt Logout or account switch
        Client->>Client: Apply owner isolation and agreed cleanup/disposal
        Client-->>User: No previous account's private draft exposed
    end
    User->>Client: Reconnect and request submission
    Client->>Rebook: Re-authenticated eligibility and current-version inquiry
    Rebook-->>Client: Current authority, terms and any conflict
    alt Draft conflicts with current terms or another version
        Client-->>User: Both permitted versions and explicit review choices
        User->>Client: Select/merge or abandon without silent overwrite
    end
    User->>Client: Explicitly confirm valid online submission
    Client->>Rebook: Authorised request with duplicate-prevention context
    Rebook-->>Client: Authoritative result or unresolved outcome
    Client-->>User: Recorded result or pending-recovery choice
```


Draft lifecycle planning includes creation, edits, recovery, pending/failed synchronisation, conflict review, policy expiration, voluntary disposal and conversion into an authenticated request. A failed sync retains an eligible recoverable draft without inventing a server result. Storage eviction may prevent recovery and must be communicated; unlimited persistence is not promised. Logout cleanup and voluntary preservation must be reconciled with DEC-024/039/041 before implementation, especially on shared devices.

### DG-49 — Lost acknowledgement and safe user-controlled recovery

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Rebook
    User->>Client: Submit eligible authoritative request while online
    Client->>Rebook: Authorised request and logical-operation context
    Rebook->>Rebook: Operation may commit before response is lost
    Note over Client,Rebook: Connection interrupted; result unknown
    Client-->>User: Unconfirmed result; no false success or blind duplicate
    User->>Client: Reconnect / reopen and review recovery
    Client->>Rebook: Check session and reconcile operation/current state
    alt Session expired
        Rebook-->>Client: Authentication required without private result disclosure
        User->>Client: Complete approved re-authentication
        Client->>Rebook: Repeat permitted reconciliation
    end
    Rebook-->>Client: Recorded outcome, confirmed absence, conflict or still unknown
    Client-->>User: Existing result or explicit permitted retry / wait / support choices
    opt Retry remains eligible after reconciliation
        User->>Client: Confirm retry
        Client->>Rebook: Revalidated request preserving logical-operation identity
        Rebook-->>Client: At most one authoritative effect
    end
```


Status reconciliation must use the user's actual ownership/membership. Unknown is not “not processed”; users must not be asked to pay again merely because a response was lost. Retry limits, conflict policy, expiry and version compatibility are pending DEC-041 and later API/financial design; no idempotency mechanism is selected.

Related use cases: [UC-003](06-use-case-specification.md#uc-003--access-sign-out-or-recover-an-account), [UC-013](06-use-case-specification.md#uc-013--request-a-direct-booking-and-establish-its-agreement), [UC-021](06-use-case-specification.md#uc-021--demonstrate-sandbox-initiation-hold-and-failure), [UC-033](06-use-case-specification.md#uc-033--preserve-and-reconnect-an-offline-draft), [UC-035](06-use-case-specification.md#uc-035--install-or-update-the-proposed-web-application). Requirements/rules: [FR-OFFLINE-002](../requirements/03-software-requirements-specification.md#fr-offline-002--draft-recovery), [FR-OFFLINE-003](../requirements/03-software-requirements-specification.md#fr-offline-003--reconnection-review), [FR-OFFLINE-005](../requirements/03-software-requirements-specification.md#fr-offline-005--explicit-authoritative-actions), [FR-OFFLINE-006](../requirements/03-software-requirements-specification.md#fr-offline-006--stale-public-content), [FR-OFFLINE-007](../requirements/03-software-requirements-specification.md#fr-offline-007--retry-state), [FR-OFFLINE-008](../requirements/03-software-requirements-specification.md#fr-offline-008--sensitive-storage-restriction), [FR-OFFLINE-009](../requirements/03-software-requirements-specification.md#fr-offline-009--background-support-fallback), [RULE-OFFLINE-002](../requirements/04-business-rules.md#rule-offline-002--drafts-are-not-transactions), [RULE-OFFLINE-004](../requirements/04-business-rules.md#rule-offline-004--conflict-preservation), [RULE-OFFLINE-005](../requirements/04-business-rules.md#rule-offline-005--local-cleanup-and-eviction). Pending decisions: [DEC-009](../requirements/02-requirements-clarification.md#dec-009--job-posting-inclusion), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access), [DEC-038](../requirements/02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](../requirements/02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](../requirements/02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-042](../requirements/02-requirements-clarification.md#dec-042--browser-push-notifications), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

## 13. Interrupted media transfers

### DG-50 — Upload preparation, interruption and recovery after reopening

```mermaid
sequenceDiagram
    actor Owner
    participant Client
    participant Rebook
    Owner->>Client: Select eligible owned file for an authorised purpose
    Client->>Client: Check proposed format, quota and local preparation eligibility
    Owner->>Client: Confirm transfer
    Client->>Rebook: Upload information and bytes
    Rebook-->>Client: Actual progress / incomplete outcome
    alt Owner cancels or connection fails
        Client-->>Owner: Incomplete transfer; no delivery/publication success
        Rebook->>Rebook: Preserve or expire partial material under approved policy
        Owner->>Client: Reopen and select recovery
        Client->>Rebook: Recheck identity, permission, quota and prior upload outcome
        alt Resumability approved and supported
            Client->>Rebook: Resume eligible missing content
        else Restart permitted
            Client->>Rebook: Restart without duplicating a completed asset
        end
    end
    Rebook->>Rebook: Check completion, integrity, ownership and duplicate context
    Rebook-->>Owner: Complete asset reference or explicit failed/incomplete result
    Owner->>Rebook: Separate permitted delivery/publication selection
```


Upload completion, delivery submission and public consent are different operations. Progress does not prove file integrity. A cancelled/failed transfer must not appear as successfully delivered. Incomplete material and local preparation consume storage; DEC-020/024/050 determine expiry, quotas, formats, original preservation and resume feasibility. Reopening after logout requires fresh authority; it must not expose the previous user's private material.

No video/audio hosting, local-storage technology, chunking protocol, processing pipeline or provider is selected. Validate representative creative workloads and actual mobile data use before choosing limits.

Related use cases: [UC-007](06-use-case-specification.md#uc-007--manage-owned-private-originals-and-portable-records), [UC-019](06-use-case-specification.md#uc-019--submit-private-work-and-retain-delivery-versions), [UC-034](06-use-case-specification.md#uc-034--recover-an-interrupted-media-transfer). Requirements/rules: [FR-MEDIA-002](../requirements/03-software-requirements-specification.md#fr-media-002--original-integrity), [FR-MEDIA-003](../requirements/03-software-requirements-specification.md#fr-media-003--data-light-previews), [FR-MEDIA-006](../requirements/03-software-requirements-specification.md#fr-media-006--interrupted-upload-recovery), [FR-MEDIA-007](../requirements/03-software-requirements-specification.md#fr-media-007--resumable-transfer), [FR-MEDIA-008](../requirements/03-software-requirements-specification.md#fr-media-008--duplicate-media-operation), [FR-MEDIA-009](../requirements/03-software-requirements-specification.md#fr-media-009--deletion-propagation), [RULE-MEDIA-003](../requirements/04-business-rules.md#rule-media-003--upload-recovery), [RULE-MEDIA-004](../requirements/04-business-rules.md#rule-media-004--incomplete-upload-lifecycle), [RULE-MEDIA-005](../requirements/04-business-rules.md#rule-media-005--derivative-deletion-propagation). Pending decisions: [DEC-007](../requirements/02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-011](../requirements/02-requirements-clarification.md#dec-011--hosting-and-infrastructure-costs), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-040](../requirements/02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

## 14. Application updates and stale clients

### DG-56 — Proposed user-controlled update and compatibility review

```mermaid
sequenceDiagram
    actor User
    participant Client as Current client / active worker if adopted
    participant Update as Waiting update if supported
    participant Rebook
    Update-->>Client: New application version available
    Client-->>User: Update choice and effect on current activity
    User->>Client: Save eligible draft or defer update
    Client->>Client: Preserve permitted draft/version context; do not cache secrets
    User->>Client: Confirm safe activation when ready
    Client->>Update: Request activation under approved lifecycle
    Update-->>Client: New active version or failed activation
    Client->>Rebook: Check session, current authority and compatibility
    alt Recoverable draft and compatible current behaviour
        Client-->>User: Recover draft; revalidate before authoritative submission
    else Stale tab, incompatible draft or unavailable update
        Client-->>User: Explicit recovery / reload / supported fallback choice
    end
```


**DG-46 preparation only:** the future service-worker architecture must resolve registration eligibility, install/activation/waiting states, active-version replacement, retirement, cache invalidation, multi-tab coordination and update failure. This analysis plans user-visible lifecycle requirements; it does not produce that technical architecture or mark DG-46 complete.

A stale tab must not silently submit against obsolete agreements or API assumptions. Cache invalidation must distinguish public application assets from sensitive/user-owned information. Preserve eligible drafts before an update, but apply approved account-switch/logout cleanup and version migration/disposal rules. User-controlled activation cannot promise indefinite server support for obsolete clients; the compatibility policy remains DEC-041/049. Unsupported install/background/update features retain ordinary browser access and visible limitations.

Related use cases: [UC-033](06-use-case-specification.md#uc-033--preserve-and-reconnect-an-offline-draft), [UC-035](06-use-case-specification.md#uc-035--install-or-update-the-proposed-web-application). Requirements/rules: [FR-PWA-004](../requirements/03-software-requirements-specification.md#fr-pwa-004--application-update-detection), [FR-PWA-005](../requirements/03-software-requirements-specification.md#fr-pwa-005--user-controlled-activation), [FR-PWA-008](../requirements/03-software-requirements-specification.md#fr-pwa-008--cache-lifecycle), [FR-PWA-009](../requirements/03-software-requirements-specification.md#fr-pwa-009--compatibility-and-degradation), [FR-PWA-010](../requirements/03-software-requirements-specification.md#fr-pwa-010--storage-and-account-cleanup), [FR-OFFLINE-009](../requirements/03-software-requirements-specification.md#fr-offline-009--background-support-fallback), [RULE-OFFLINE-003](../requirements/04-business-rules.md#rule-offline-003--account-isolation), [RULE-OFFLINE-006](../requirements/04-business-rules.md#rule-offline-006--sensitive-cache-exclusions). Pending decisions: [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-038](../requirements/02-requirements-clarification.md#dec-038--pwa-inclusion), [DEC-039](../requirements/02-requirements-clarification.md#dec-039--minimum-offline-functionality), [DEC-040](../requirements/02-requirements-clarification.md#dec-040--browser-and-device-support), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts), [DEC-049](../requirements/02-requirements-clarification.md#dec-049--release-and-versioning-strategy).

## 15. Workflow comparison and review limits

| Analysis area | Prepared evidence | Outstanding condition |
|---|---|---|
| Named actors and permissions | Applicant/requester/creator/reviewer/system actions distinguished across all workflows; D-06 defines operation-level participants. | Product and relevant leads confirm pending eligibility and review grants. |
| AS-IS versus requirements | Section 2 and each workflow's scope note preserve source differences; [D-09](09-gap-analysis.md) maps all BR/AUD gaps. | Runtime, integration and deployment verification remain future work. |
| Work and financial exceptions | Concurrency, stale terms, no-show, inactivity, unknown payment/refund outcomes and disputed receipt are explicit. | DEC-001/002/014–019/028 and later Phase 6 contracts/state design. |
| Offline and update planning | Local drafts, owner isolation, failed sync, lost acknowledgements, upload retry and waiting/active client implications are explicit. | DEC-024/038–041/049/050; device/browser and sensitive storage review. |
| Operations | Conditional DG-44 provides an analysis path without granting powers or confirming a minimum interface. | DEC-005/013/025/035/037; SD-03-021 remains incomplete. |
| Review | Author cross-document and diagram-source checks are recorded in the roadmap. | No relevant-lead/product walkthrough, independent acceptance or rendering/runtime evidence; SD-03-024 remains pending. |

These workflows support requirements discussion and later architectural work. Gate 1 remains 24 January 2027 and Gate 2 remains 21 March 2027; the PM must confirm iteration/assessment-week scheduling. The analysis introduces no new implementation deadlines.
