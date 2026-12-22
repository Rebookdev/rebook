# Rebook — Data Flow Diagrams

## Document Control

| Field | Value |
|---|---|
| Project / organisation | Rebook / FORGE |
| Document / version | D-07 / 0.1 |
| Workstream / System Designer | System Design / Tlhompho Ratlhogo |
| Created / last modified (Africa/Johannesburg) | 15 December 2026 |
| Status | Draft — Pending Product and Workstream Review |
| Source baseline | [Roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.5 was the planning baseline when these drafts were authored; v0.6 is the current roadmap, synchronised with their Phase 3 status (IN PROGRESS; stakeholder acceptance and Phase 3 completion remain pending); [D-01 audit](../audits/01-existing-system-audit.md) corrected v0.1; [D-02](../requirements/02-requirements-clarification.md) v0.1; [D-03](../requirements/03-software-requirements-specification.md) v0.2; [D-04](../requirements/04-business-rules.md) v0.2 |
| Repository / branch / referenced HEAD | rebook / docs/system-design / ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Review boundary | Author source/model consistency checks only; stakeholder/lead walkthrough, formal acceptance and runtime evidence pending |
| Database boundary | SQLite remains implemented; DEC-044 approves PostgreSQL target engine only; no migration or access/provider choice |

## Table of Contents

- [1. Purpose, notation and evidence boundary](#1-purpose-notation-and-evidence-boundary)
- [2. AS-IS Level 0 and Level 1](#2-as-is-level-0-and-level-1)
- [3. Requirements-level Level 0 and Level 1](#3-requirements-level-level-0-and-level-1)
- [4. Selected Level 2 decompositions](#4-selected-level-2-decompositions)
- [5. Balancing, assumptions and review](#5-balancing-assumptions-and-review)

## 1. Purpose, notation and evidence boundary

These are logical information-flow models, not a deployment, component, database or service design. A numbered circle is an information-transforming process; a rectangle is an external entity; a cylinder is a logical information store. An arrow names the information exchanged. “Authorised” means permitted by the relationship and policy in D-03/D-04, not a new permission grant.

The AS-IS family describes static source evidence. The requirements family describes required outcomes and explicitly conditional interfaces. Their stores and processes must not be mistaken for implemented tables, chosen services or a final PostgreSQL schema. Processes may be performed within the existing application or through agreed human operations. No renderer or runtime flow was exercised.

Sources: [D-01](../audits/01-existing-system-audit.md), [D-03](../requirements/03-software-requirements-specification.md), [D-04](../requirements/04-business-rules.md), [actor and boundary analysis](05-system-analysis.md#4-actors-and-authority-boundaries), [use cases](06-use-case-specification.md#3-use-case-catalogue). The existing audit remains the authoritative static assessment.

## 2. AS-IS Level 0 and Level 1

### 2.1 Level 0 — existing information boundary

DG-12 AS-IS panel. “Account holder” covers several distinct permitted roles; it does not give every participant access to every request. A reviewer must already hold the relevant grant. Google and Gemini appear because adapters exist; configuration, live operation and delivery are not verified.

```mermaid
flowchart LR
    V["Visitor"]
    Z(("0 Rebook information processing"))
    U["Account holder / booking party"]
    R["Purpose-authorised reviewer"]
    G["Configured Google identity service"]
    A["Optional Gemini advisory service"]
    V -->|"Public discovery query"| Z
    Z -->|"Eligible public catalogue"| V
    U -->|"Account, contact or assurance submission"| Z
    Z -->|"Access and assurance outcome"| U
    R -->|"Identity case query or decision"| Z
    Z -->|"Permitted identity case information"| R
    Z -->|"Google proof validation request"| G
    G -->|"Identity claims or validation failure"| Z
    U -->|"Owned upload, profile or publication request"| Z
    Z -->|"Permitted private content or publication result"| U
    U -->|"Brief, draft or recommendation query"| Z
    Z -->|"Advisory draft or ranked candidates"| U
    Z -->|"Permitted advisory prompt"| A
    A -->|"Draft, candidate advice or error"| Z
    U -->|"Job, booking, delivery or review action"| Z
    Z -->|"Work history and permitted delivery"| U
    U -->|"Simulated earnings query"| Z
    Z -->|"Labelled simulated statement"| U
```

### 2.2 Level 1 — existing logical processing

DG-13 AS-IS panel. The “simulated financial projection” reads booking information; it does **not** represent a persisted payment ledger or sandbox settlement. Contact messages currently reach a logging adapter within process 1, not an external delivery entity.

```mermaid
flowchart LR
    V["Visitor"]
    A3(("3 Discovery and Studio"))
    U["Account holder / booking party"]
    A1(("1 Accounts and assurance"))
    R["Purpose-authorised reviewer"]
    G["Configured Google identity service"]
    A2(("2 Owned media and public offers"))
    A["Optional Gemini advisory service"]
    A4(("4 Work and review"))
    A5(("5 Simulated financial projection"))
    AD1[("D1 Account, grant and trust information")]
    AD2[("D2 Originals and evidence files / metadata")]
    AD3[("D3 Profiles, public derivatives and offers")]
    AD5[("D5 Studio briefs / drafts")]
    AD4[("D4 Jobs, bookings, deliveries and reviews")]
    V -->|"Public discovery query"| A3
    A3 -->|"Eligible public catalogue"| V
    U -->|"Account, contact or assurance submission"| A1
    A1 -->|"Access and assurance outcome"| U
    R -->|"Identity case query or decision"| A1
    A1 -->|"Permitted identity case information"| R
    A1 -->|"Google proof validation request"| G
    G -->|"Identity claims or validation failure"| A1
    U -->|"Owned upload, profile or publication request"| A2
    A2 -->|"Permitted private content or publication result"| U
    U -->|"Brief, draft or recommendation query"| A3
    A3 -->|"Advisory draft or ranked candidates"| U
    A3 -->|"Permitted advisory prompt"| A
    A -->|"Draft, candidate advice or error"| A3
    U -->|"Job, booking, delivery or review action"| A4
    A4 -->|"Work history and permitted delivery"| U
    U -->|"Simulated earnings query"| A5
    A5 -->|"Labelled simulated statement"| U
    A1 -->|"Account, contact, assurance or grant record"| AD1
    AD1 -->|"Account, contact, assurance and grant state"| A1
    A1 -->|"Pending identity evidence"| AD2
    AD2 -->|"Pending evidence files and hashes"| A1
    A2 -->|"Owned original and asset metadata"| AD2
    AD2 -->|"Owned original and metadata"| A2
    A2 -->|"Public offer and consented derivative"| AD3
    AD3 -->|"Current public offer"| A2
    AD1 -->|"Subject and publication eligibility"| A2
    AD3 -->|"Eligible public offer information"| A3
    A3 -->|"Editable brief or advisory draft"| AD5
    AD5 -->|"Saved brief or draft"| A3
    A4 -->|"Work and review record"| AD4
    AD4 -->|"Work, participant and review state"| A4
    AD3 -->|"Current service terms"| A4
    AD2 -->|"Permitted delivered asset reference"| A4
    AD4 -->|"Booking and approval history"| A5
```

### 2.3 Existing-flow evidence and limits

| Area | Static evidence | Qualification |
|---|---|---|
| Accounts, contacts and manual assurance | `api/domains/accounts/accounts.ts`; `api/domains/trust/verification.ts`; `api/adapters/messaging.ts`; `api/routes/auth.mjs` and `trust.mjs` | Email/password and configured Google exist; phone-first registration does not. Code generation and confirmation exist, operational delivery does not. Manual evidence remains pending until the implemented review outcome; abandoned cleanup is not established. |
| Originals and public copies | `api/domains/vault/vault.ts`; `api/domains/creators/hub.ts` | Private originals and generated public copies have different permissions. Public projection does not make originals public. |
| Discovery and drafts | `api/domains/marketplace/matching.ts`; `api/domains/studio/studio.ts` | Deterministic candidate fallback exists; optional provider advice is not a pricing authority. |
| Jobs, work and review | `api/domains/marketplace/jobs.ts`, `booking.ts`, `reviews.ts`, `store.ts` | Several work transitions and requester checks exist. Direct booking omits exact deliverable detail from its snapshot; unsuccessful outcomes remain missing. |
| Financial projection | `api/domains/payments/settlement.mjs`; `api/routes/bookings.mjs` | Acceptance sets a simulated “secured” flag. Read-time projections and labelled CSV are not payment confirmation or stable financial records. |
| Storage | `api/adapters/db.ts`; `db/migrations/`; D-01 Appendix B | Logical stores D1/D3/D4/D5 group current SQLite data; D2 combines file bytes and associated metadata. A physical record can contribute to more than one logical view. |

Creator publication review and reports also exist in limited form (`api/routes/creator-review.mjs`, D-01 AUD-009). They are included in owned-publication processing, not evidence that a complete operations dashboard exists. Campaign/Academy/cashier flows are excluded from this pilot diagram; their existing implementation is not deleted or reclassified.

The Level 0/1 boundary exchanges are identical; the following catalogue locates their Level 1 endpoint:

| Existing exchange | Information |
|---|---|
| Visitor → 3 Discovery and Studio | Public discovery query |
| 3 Discovery and Studio → Visitor | Eligible public catalogue |
| Account holder / booking party → 1 Accounts and assurance | Account, contact or assurance submission |
| 1 Accounts and assurance → Account holder / booking party | Access and assurance outcome |
| Purpose-authorised reviewer → 1 Accounts and assurance | Identity case query or decision |
| 1 Accounts and assurance → Purpose-authorised reviewer | Permitted identity case information |
| 1 Accounts and assurance → Configured Google identity service | Google proof validation request |
| Configured Google identity service → 1 Accounts and assurance | Identity claims or validation failure |
| Account holder / booking party → 2 Owned media and public offers | Owned upload, profile or publication request |
| 2 Owned media and public offers → Account holder / booking party | Permitted private content or publication result |
| Account holder / booking party → 3 Discovery and Studio | Brief, draft or recommendation query |
| 3 Discovery and Studio → Account holder / booking party | Advisory draft or ranked candidates |
| 3 Discovery and Studio → Optional Gemini advisory service | Permitted advisory prompt |
| Optional Gemini advisory service → 3 Discovery and Studio | Draft, candidate advice or error |
| Account holder / booking party → 4 Work and review | Job, booking, delivery or review action |
| 4 Work and review → Account holder / booking party | Work history and permitted delivery |
| Account holder / booking party → 5 Simulated financial projection | Simulated earnings query |
| 5 Simulated financial projection → Account holder / booking party | Labelled simulated statement |

## 3. Requirements-level Level 0 and Level 1

### 3.1 Applicability

BR-01–BR-08 and BR-14 retain their MUST priorities; BR-09–BR-11 remain SHOULD, BR-12–BR-13 remain COULD. The proposed BR-09/10/13 elevations remain unconfirmed. Required sandbox flows are not replaced by conditional direct-payment records. Identity and operational workflows carry independent privacy/exception obligations regardless of optional dashboard scope.

The sandbox and message entities are **unselected integration boundaries**, not selected providers. The identity-provider and AI-provider exchanges are conditional under DEC-003 and DEC-008/029; an approved manual assurance alternative may replace the external assurance exchange. Google is an optional current authentication method, not a mandatory target external interface; it is subsumed by the account-interface options pending DEC-037.

### 3.2 Level 0 — requirements boundary

DG-12 requirements panel. Public participants can submit only public queries; private/financial operations require the individual relationship described in D-06. “Conditional external-payment evidence” records a claim about an outside payment, never an instruction to move live money.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    Z(("0 Rebook information processing"))
    I["Conditional identity-provider interface"]
    AI["Conditional advisory AI interface"]
    S["Unselected sandbox payment interface"]
    H["Purpose-authorised human reviewer"]
    M["Unselected message-delivery interface"]
    C -->|"Account, assurance or privacy request"| Z
    Z -->|"Access, assurance or privacy outcome"| C
    Z -->|"Conditional minimal verification submission"| I
    I -->|"Conditional assurance reference or failure"| Z
    C -->|"Owned media or publication request"| Z
    Z -->|"Permitted media or publication outcome"| C
    C -->|"Discovery query or conditional drafting input"| Z
    Z -->|"Public candidates, reasons or editable draft"| C
    Z -->|"Conditional permitted advisory prompt"| AI
    AI -->|"Advisory answer or unavailable result"| Z
    C -->|"Authorised work or review request"| Z
    Z -->|"Authoritative work outcome and history"| C
    C -->|"Sandbox instruction or conditional external-payment evidence"| Z
    Z -->|"Labelled financial outcome or earnings statement"| C
    Z -->|"Sandbox financial instruction and reference"| S
    S -->|"Sandbox event, status or failure"| Z
    C -->|"Report, dispute evidence or case query"| Z
    Z -->|"Case result or permitted operational message"| C
    H -->|"Purpose-limited case query or authorised decision"| Z
    Z -->|"Assigned case information or escalation"| H
    Z -->|"Permitted contact or work notification"| M
    M -->|"Delivery result or failure"| Z
```

### 3.3 Level 1 — logical pilot responsibilities

DG-13 requirements panel. T1–T6 are information categories; their persistence, retention and access design belong to later phases. PostgreSQL engine approval does not settle those designs. Analytics is permitted only if adopted and minimised; no separate analytics processor is selected.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P1(("1 Account, assurance and privacy"))
    I["Conditional identity-provider interface"]
    P2(("2 Owned media and publication"))
    P3(("3 Discovery and preparation"))
    AI["Conditional advisory AI interface"]
    P4(("4 Agreement and work"))
    P5(("5 Financial evidence and earnings"))
    S["Unselected sandbox payment interface"]
    P6(("6 Cases and operational communications"))
    H["Purpose-authorised human reviewer"]
    M["Unselected message-delivery interface"]
    T1[("D1 Subject, permission and assurance information")]
    T2[("D2 Owned media and purpose-limited evidence")]
    T3[("D3 Consented public offers")]
    T4[("D4 Agreement, work and review history")]
    T5[("D5 Financial event and provenance history")]
    T6[("D6 Case, audit and communication information")]
    C -->|"Account, assurance or privacy request"| P1
    P1 -->|"Access, assurance or privacy outcome"| C
    P1 -->|"Conditional minimal verification submission"| I
    I -->|"Conditional assurance reference or failure"| P1
    C -->|"Owned media or publication request"| P2
    P2 -->|"Permitted media or publication outcome"| C
    C -->|"Discovery query or conditional drafting input"| P3
    P3 -->|"Public candidates, reasons or editable draft"| C
    P3 -->|"Conditional permitted advisory prompt"| AI
    AI -->|"Advisory answer or unavailable result"| P3
    C -->|"Authorised work or review request"| P4
    P4 -->|"Authoritative work outcome and history"| C
    C -->|"Sandbox instruction or conditional external-payment evidence"| P5
    P5 -->|"Labelled financial outcome or earnings statement"| C
    P5 -->|"Sandbox financial instruction and reference"| S
    S -->|"Sandbox event, status or failure"| P5
    C -->|"Report, dispute evidence or case query"| P6
    P6 -->|"Case result or permitted operational message"| C
    H -->|"Purpose-limited case query or authorised decision"| P6
    P6 -->|"Assigned case information or escalation"| H
    P6 -->|"Permitted contact or work notification"| M
    M -->|"Delivery result or failure"| P6
    P1 -->|"Subject, assurance and privacy record"| T1
    T1 -->|"Subject, permission and lifecycle state"| P1
    P1 -->|"Conditional purpose-limited identity evidence"| T2
    T2 -->|"Permitted pending evidence"| P1
    P1 -->|"Contact delivery request or identity case referral"| P6
    P6 -->|"Delivery outcome or authorised identity decision"| P1
    P2 -->|"Owned file and media integrity information"| T2
    T2 -->|"Permitted original or delivery media"| P2
    P2 -->|"Consented public representation"| T3
    T3 -->|"Publication and consent context"| P2
    T1 -->|"Media actor authority"| P2
    T3 -->|"Eligible public information"| P3
    P4 -->|"Agreement, work, delivery or review history"| T4
    T4 -->|"Current version and participant history"| P4
    T3 -->|"Current offer terms"| P4
    P2 -->|"Permitted completed delivery reference"| P4
    P4 -->|"Work outcome and agreed financial context"| P5
    P5 -->|"Reconciled financial context"| P4
    P4 -->|"Work notification or exception referral"| P6
    P6 -->|"Authorised work-case disposition"| P4
    P5 -->|"Financial event and provenance record"| T5
    T5 -->|"Prior event, reconciliation and earnings context"| P5
    P5 -->|"Financial exception or delivery request"| P6
    P6 -->|"Authorised refund decision or case restriction"| P5
    P6 -->|"Case, communication and audit history"| T6
    T6 -->|"Assigned case and prior delivery history"| P6
    P1 -->|"Purpose-limited media lifecycle instruction"| P2
    P1 -->|"Purpose-limited work-data lifecycle instruction"| P4
    P1 -->|"Purpose-limited financial-data lifecycle instruction"| P5
    P1 -->|"Purpose-limited case-data lifecycle instruction"| P6
```

### 3.4 External-flow balance

Each Level 0 external flow appears once at Level 1 with the same entity, direction and information label. Internal exchanges and store flows appear only at Level 1. The two AS-IS and requirements families are balanced independently; they deliberately have different boundaries.

| Requirements exchange | Information |
|---|---|
| Visitor or eligible participant → 1 Account, assurance and privacy | Account, assurance or privacy request |
| 1 Account, assurance and privacy → Visitor or eligible participant | Access, assurance or privacy outcome |
| 1 Account, assurance and privacy → Conditional identity-provider interface | Conditional minimal verification submission |
| Conditional identity-provider interface → 1 Account, assurance and privacy | Conditional assurance reference or failure |
| Visitor or eligible participant → 2 Owned media and publication | Owned media or publication request |
| 2 Owned media and publication → Visitor or eligible participant | Permitted media or publication outcome |
| Visitor or eligible participant → 3 Discovery and preparation | Discovery query or conditional drafting input |
| 3 Discovery and preparation → Visitor or eligible participant | Public candidates, reasons or editable draft |
| 3 Discovery and preparation → Conditional advisory AI interface | Conditional permitted advisory prompt |
| Conditional advisory AI interface → 3 Discovery and preparation | Advisory answer or unavailable result |
| Visitor or eligible participant → 4 Agreement and work | Authorised work or review request |
| 4 Agreement and work → Visitor or eligible participant | Authoritative work outcome and history |
| Visitor or eligible participant → 5 Financial evidence and earnings | Sandbox instruction or conditional external-payment evidence |
| 5 Financial evidence and earnings → Visitor or eligible participant | Labelled financial outcome or earnings statement |
| 5 Financial evidence and earnings → Unselected sandbox payment interface | Sandbox financial instruction and reference |
| Unselected sandbox payment interface → 5 Financial evidence and earnings | Sandbox event, status or failure |
| Visitor or eligible participant → 6 Cases and operational communications | Report, dispute evidence or case query |
| 6 Cases and operational communications → Visitor or eligible participant | Case result or permitted operational message |
| Purpose-authorised human reviewer → 6 Cases and operational communications | Purpose-limited case query or authorised decision |
| 6 Cases and operational communications → Purpose-authorised human reviewer | Assigned case information or escalation |
| 6 Cases and operational communications → Unselected message-delivery interface | Permitted contact or work notification |
| Unselected message-delivery interface → 6 Cases and operational communications | Delivery result or failure |

## 4. Selected Level 2 decompositions

Detail is selected where trust, private files, agreement preservation or financial ambiguity makes the parent process insufficient. Parent process numbers remain stable. Local subprocess names describe analysis responsibilities, not modules to implement. The edge catalogue for each decomposition is generated from its Level 1 boundary: labels, directions and external/store neighbours remain unchanged. Undecomposed neighbouring processes are boundary references; their other inputs and outputs remain visible in Level 1 rather than being repeated in each child diagram.

### 4.1 Account, assurance and privacy — DG-14

Contact proof and identity assurance are different outcomes. A failed delivery is not a verified contact. Manual and provider assurance routes remain alternatives under DEC-003; incomplete/abandoned evidence needs an explicit retention outcome, not indefinite collection. A privacy request assesses category-level retention, export and correction under DEC-024/030 rather than automatically erasing booking or financial history.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P13(("1.3 Assess lifecycle request"))
    P12(("1.2 Evaluate assurance evidence"))
    I["Conditional identity-provider interface"]
    T1[("D1 Subject, permission and assurance information")]
    T2[("D2 Owned media and purpose-limited evidence")]
    P6(("6 Cases and operational communications"))
    P2(("2 Owned media and publication"))
    P4(("4 Agreement and work"))
    P5(("5 Financial evidence and earnings"))
    P11(("1.1 Establish contact and access"))
    C -->|"Account, assurance or privacy request"| P13
    P13 -->|"Access, assurance or privacy outcome"| C
    P12 -->|"Conditional minimal verification submission"| I
    I -->|"Conditional assurance reference or failure"| P12
    P13 -->|"Subject, assurance and privacy record"| T1
    T1 -->|"Subject, permission and lifecycle state"| P13
    P12 -->|"Conditional purpose-limited identity evidence"| T2
    T2 -->|"Permitted pending evidence"| P12
    P12 -->|"Contact delivery request or identity case referral"| P6
    P6 -->|"Delivery outcome or authorised identity decision"| P12
    P13 -->|"Purpose-limited media lifecycle instruction"| P2
    P13 -->|"Purpose-limited work-data lifecycle instruction"| P4
    P13 -->|"Purpose-limited financial-data lifecycle instruction"| P5
    P13 -->|"Purpose-limited case-data lifecycle instruction"| P6
    P11 -->|"Verified contact and purpose context"| P12
    P12 -->|"Assurance outcome and evidence category"| P13
    P13 -->|"Permitted account restriction or correction"| P11
```

| Parent port | Subprocess endpoint | Information |
|---|---|---|
| C → P1 | P13 | Account, assurance or privacy request |
| P1 → C | P13 | Access, assurance or privacy outcome |
| P1 → I | P12 | Conditional minimal verification submission |
| I → P1 | P12 | Conditional assurance reference or failure |
| P1 → T1 | P13 | Subject, assurance and privacy record |
| T1 → P1 | P13 | Subject, permission and lifecycle state |
| P1 → T2 | P12 | Conditional purpose-limited identity evidence |
| T2 → P1 | P12 | Permitted pending evidence |
| P1 → P6 | P12 | Contact delivery request or identity case referral |
| P6 → P1 | P12 | Delivery outcome or authorised identity decision |
| P1 → P2 | P13 | Purpose-limited media lifecycle instruction |
| P1 → P4 | P13 | Purpose-limited work-data lifecycle instruction |
| P1 → P5 | P13 | Purpose-limited financial-data lifecycle instruction |
| P1 → P6 | P13 | Purpose-limited case-data lifecycle instruction |

Traceability: BR-01, BR-09, BR-14; UC-001–UC-006; [FR-AUTH-001](../requirements/03-software-requirements-specification.md#fr-auth-001--phone-registration), [FR-TRUST-001](../requirements/03-software-requirements-specification.md#fr-trust-001--verification-initiation), [FR-DATA-001](../requirements/03-software-requirements-specification.md#fr-data-001--personal-data-access-request), [FR-DATA-003](../requirements/03-software-requirements-specification.md#fr-data-003--personal-data-export), [RULE-TRUST-003](../requirements/04-business-rules.md#rule-trust-003--no-document-storage-objective), [RULE-PRIV-003](../requirements/04-business-rules.md#rule-priv-003--retention-policy), [DEC-003](../requirements/02-requirements-clarification.md#dec-003--identity-verification-model), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-030](../requirements/02-requirements-clarification.md#dec-030--privacy-and-operational-responsibility), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

### 4.2 Media and delivery access

Incomplete bytes do not become a delivered work item or a public preview. Delivery access is restricted to the authorised recipient and does not convey original ownership to a visitor. Withdrawal removes eligible public representations under the approved policy while protected historical/private records follow retention decisions. Exact formats, resumability, quotas and derivative rules remain DEC-020/050; media-processing technology is not selected.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P21(("2.1 Check ownership and upload completeness"))
    P22(("2.2 Resolve private access or delivery reference"))
    T2[("D2 Owned media and purpose-limited evidence")]
    P23(("2.3 Apply consent and public representation"))
    T3[("D3 Consented public offers")]
    T1[("D1 Subject, permission and assurance information")]
    P4(("4 Agreement and work"))
    P1(("1 Account, assurance and privacy"))
    C -->|"Owned media or publication request"| P21
    P22 -->|"Permitted media or publication outcome"| C
    P21 -->|"Owned file and media integrity information"| T2
    T2 -->|"Permitted original or delivery media"| P21
    P23 -->|"Consented public representation"| T3
    T3 -->|"Publication and consent context"| P23
    T1 -->|"Media actor authority"| P21
    P22 -->|"Permitted completed delivery reference"| P4
    P1 -->|"Purpose-limited media lifecycle instruction"| P21
    P21 -->|"Complete owned asset and integrity result"| P22
    P22 -->|"Owner-authorised publication selection"| P23
    P23 -->|"Withdrawal and derivative-cleanup information"| P21
```

| Parent port | Subprocess endpoint | Information |
|---|---|---|
| C → P2 | P21 | Owned media or publication request |
| P2 → C | P22 | Permitted media or publication outcome |
| P2 → T2 | P21 | Owned file and media integrity information |
| T2 → P2 | P21 | Permitted original or delivery media |
| P2 → T3 | P23 | Consented public representation |
| T3 → P2 | P23 | Publication and consent context |
| T1 → P2 | P21 | Media actor authority |
| P2 → P4 | P22 | Permitted completed delivery reference |
| P1 → P2 | P21 | Purpose-limited media lifecycle instruction |

Traceability: BR-02, BR-05, BR-14; UC-007–UC-009, UC-019, UC-034; [FR-VAULT-001](../requirements/03-software-requirements-specification.md#fr-vault-001--private-upload), [FR-HUB-004](../requirements/03-software-requirements-specification.md#fr-hub-004--publication-permission), [FR-DELIVERY-002](../requirements/03-software-requirements-specification.md#fr-delivery-002--delivery-visibility), [FR-MEDIA-006](../requirements/03-software-requirements-specification.md#fr-media-006--interrupted-upload-recovery), [RULE-VAULT-002](../requirements/04-business-rules.md#rule-vault-002--original-integrity), [RULE-MEDIA-003](../requirements/04-business-rules.md#rule-media-003--upload-recovery), [DEC-007](../requirements/02-requirements-clarification.md#dec-007--vault-inclusion), [DEC-020](../requirements/02-requirements-clarification.md#dec-020--media-formats-and-storage-limits), [DEC-024](../requirements/02-requirements-clarification.md#dec-024--personal-data-lifecycle), [DEC-027](../requirements/02-requirements-clarification.md#dec-027--publishing-review), [DEC-050](../requirements/02-requirements-clarification.md#dec-050--media-upload-recovery).

### 4.3 Booking and work — DG-15 work panel

The request names its creator and requester/business relationship; a membership in a different business does not qualify. Agreement terms must survive later service edits. Conflicting actions need one authoritative outcome; a lost acknowledgement needs reconciliation, not blind recreation. Unsuccessful work and disputes cannot be omitted because an administration dashboard remains SHOULD. Work approval does not confirm payment.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P42(("4.2 Assess work or exception request"))
    P43(("4.3 Evaluate delivery and review eligibility"))
    T4[("D4 Agreement, work and review history")]
    T3[("D3 Consented public offers")]
    P41(("4.1 Check participant and preserve agreement"))
    P2(("2 Owned media and publication"))
    P5(("5 Financial evidence and earnings"))
    P6(("6 Cases and operational communications"))
    P1(("1 Account, assurance and privacy"))
    C -->|"Authorised work or review request"| P42
    P42 -->|"Authoritative work outcome and history"| C
    P43 -->|"Agreement, work, delivery or review history"| T4
    T4 -->|"Current version and participant history"| P42
    T3 -->|"Current offer terms"| P41
    P2 -->|"Permitted completed delivery reference"| P43
    P42 -->|"Work outcome and agreed financial context"| P5
    P5 -->|"Reconciled financial context"| P42
    P42 -->|"Work notification or exception referral"| P6
    P6 -->|"Authorised work-case disposition"| P42
    P1 -->|"Purpose-limited work-data lifecycle instruction"| P42
    P41 -->|"Accepted agreement version and participant context"| P42
    P42 -->|"Authoritative work outcome and permitted delivery"| P43
    P43 -->|"Approval, revision or exception result"| P42
```

| Parent port | Subprocess endpoint | Information |
|---|---|---|
| C → P4 | P42 | Authorised work or review request |
| P4 → C | P42 | Authoritative work outcome and history |
| P4 → T4 | P43 | Agreement, work, delivery or review history |
| T4 → P4 | P42 | Current version and participant history |
| T3 → P4 | P41 | Current offer terms |
| P2 → P4 | P43 | Permitted completed delivery reference |
| P4 → P5 | P42 | Work outcome and agreed financial context |
| P5 → P4 | P42 | Reconciled financial context |
| P4 → P6 | P42 | Work notification or exception referral |
| P6 → P4 | P42 | Authorised work-case disposition |
| P1 → P4 | P42 | Purpose-limited work-data lifecycle instruction |

Traceability: BR-05, BR-07, BR-08, BR-14; UC-013–UC-020, UC-028; [FR-BOOK-001](../requirements/03-software-requirements-specification.md#fr-book-001--direct-service-request), [FR-BOOK-007](../requirements/03-software-requirements-specification.md#fr-book-007--agreement-snapshot), [FR-BOOK-015](../requirements/03-software-requirements-specification.md#fr-book-015--concurrent-transitions), [FR-DELIVERY-004](../requirements/03-software-requirements-specification.md#fr-delivery-004--client-approval), [FR-REVIEW-001](../requirements/03-software-requirements-specification.md#fr-review-001--completed-booking-eligibility), [RULE-BOOK-003](../requirements/04-business-rules.md#rule-book-003--historical-agreement-preservation), [RULE-BOOK-006](../requirements/04-business-rules.md#rule-book-006--duplicate-and-concurrent-actions), [DEC-014](../requirements/02-requirements-clarification.md#dec-014--booking-acceptance-time-limits), [DEC-015](../requirements/02-requirements-clarification.md#dec-015--delivery-approval-and-revision-limits), [DEC-016](../requirements/02-requirements-clarification.md#dec-016--cancellation-expiration-and-no-shows), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-028](../requirements/02-requirements-clarification.md#dec-028--booking-agreement-preservation), [DEC-041](../requirements/02-requirements-clarification.md#dec-041--offline-synchronisation-and-conflicts).

### 4.4 Financial evidence — DG-15 finance panel

The mandatory sandbox lifecycle requires confirmed provider-supported evidence, not the prototype's simulated booking flag. Repeated logical events have at most one effect; conflicting events enter reconciliation. Refund approval is separate from refund success. Conditional direct-payment receipt and outside-refund acknowledgement remain non-provider evidence; records do not move money. Genuine statements exclude sandbox projections. Amounts, commissions and release rules await DEC-001/002/018/019.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P51(("5.1 Qualify instruction or external report"))
    P53(("5.3 Assess statement eligibility and provenance"))
    P52(("5.2 Reconcile event and financial consequence"))
    S["Unselected sandbox payment interface"]
    P4(("4 Agreement and work"))
    T5[("D5 Financial event and provenance history")]
    P6(("6 Cases and operational communications"))
    P1(("1 Account, assurance and privacy"))
    C -->|"Sandbox instruction or conditional external-payment evidence"| P51
    P53 -->|"Labelled financial outcome or earnings statement"| C
    P52 -->|"Sandbox financial instruction and reference"| S
    S -->|"Sandbox event, status or failure"| P52
    P4 -->|"Work outcome and agreed financial context"| P51
    P51 -->|"Reconciled financial context"| P4
    P52 -->|"Financial event and provenance record"| T5
    T5 -->|"Prior event, reconciliation and earnings context"| P52
    P52 -->|"Financial exception or delivery request"| P6
    P6 -->|"Authorised refund decision or case restriction"| P52
    P1 -->|"Purpose-limited financial-data lifecycle instruction"| P51
    P51 -->|"Permitted sandbox instruction or conditional external claim"| P52
    P52 -->|"Reconciled financial evidence and mode"| P53
    P53 -->|"Unresolved statement discrepancy"| P52
```

| Parent port | Subprocess endpoint | Information |
|---|---|---|
| C → P5 | P51 | Sandbox instruction or conditional external-payment evidence |
| P5 → C | P53 | Labelled financial outcome or earnings statement |
| P5 → S | P52 | Sandbox financial instruction and reference |
| S → P5 | P52 | Sandbox event, status or failure |
| P4 → P5 | P51 | Work outcome and agreed financial context |
| P5 → P4 | P51 | Reconciled financial context |
| P5 → T5 | P52 | Financial event and provenance record |
| T5 → P5 | P52 | Prior event, reconciliation and earnings context |
| P5 → P6 | P52 | Financial exception or delivery request |
| P6 → P5 | P52 | Authorised refund decision or case restriction |
| P1 → P5 | P51 | Purpose-limited financial-data lifecycle instruction |

Traceability: BR-06, BR-08, BR-11, BR-14; UC-021–UC-026, UC-029; [FR-PAY-001](../requirements/03-software-requirements-specification.md#fr-pay-001--sandbox-initiation), [FR-PAY-007](../requirements/03-software-requirements-specification.md#fr-pay-007--duplicate-payment-events), [FR-PAY-010](../requirements/03-software-requirements-specification.md#fr-pay-010--direct-payment-report), [FR-PAY-011](../requirements/03-software-requirements-specification.md#fr-pay-011--creator-receipt-acknowledgement), [FR-REFUND-007](../requirements/03-software-requirements-specification.md#fr-refund-007--external-refund-report), [FR-EARN-002](../requirements/03-software-requirements-specification.md#fr-earn-002--simulated-separation), [RULE-PAY-004](../requirements/04-business-rules.md#rule-pay-004--idempotent-financial-events), [RULE-EARN-002](../requirements/04-business-rules.md#rule-earn-002--simulated-separation), [DEC-001](../requirements/02-requirements-clarification.md#dec-001--payment-model), [DEC-002](../requirements/02-requirements-clarification.md#dec-002--commission-structure), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-019](../requirements/02-requirements-clarification.md#dec-019--earnings-eligibility), [DEC-033](../requirements/02-requirements-clarification.md#dec-033--isolated-testing-environment).

### 4.5 Disputes and operational communications

A case assigns purpose-limited evidence to an authorised reviewer; a report itself grants no staff privilege. Decisions include reasons and permitted downstream effects. Refund instructions carry an approved scope but never claim completed movement. Delivery failures remain visible to the responsible operator. Review authority, conflict-of-interest handling, appeals, support ownership and the minimum interface remain pending; the diagram does not approve them.

```mermaid
flowchart LR
    C["Visitor or eligible participant"]
    P61(("6.1 Classify case and evidence purpose"))
    H["Purpose-authorised human reviewer"]
    P62(("6.2 Obtain authorised review and disposition"))
    P63(("6.3 Communicate outcome and track delivery"))
    M["Unselected message-delivery interface"]
    P1(("1 Account, assurance and privacy"))
    P4(("4 Agreement and work"))
    P5(("5 Financial evidence and earnings"))
    T6[("D6 Case, audit and communication information")]
    C -->|"Report, dispute evidence or case query"| P61
    P61 -->|"Case result or permitted operational message"| C
    H -->|"Purpose-limited case query or authorised decision"| P62
    P62 -->|"Assigned case information or escalation"| H
    P63 -->|"Permitted contact or work notification"| M
    M -->|"Delivery result or failure"| P63
    P1 -->|"Contact delivery request or identity case referral"| P63
    P63 -->|"Delivery outcome or authorised identity decision"| P1
    P4 -->|"Work notification or exception referral"| P62
    P62 -->|"Authorised work-case disposition"| P4
    P5 -->|"Financial exception or delivery request"| P63
    P62 -->|"Authorised refund decision or case restriction"| P5
    P61 -->|"Case, communication and audit history"| T6
    T6 -->|"Assigned case and prior delivery history"| P61
    P1 -->|"Purpose-limited case-data lifecycle instruction"| P61
    P61 -->|"Assigned case and permitted evidence"| P62
    P62 -->|"Reasoned disposition and intended recipients"| P63
    P63 -->|"Delivery failure or escalation record"| P61
```

| Parent port | Subprocess endpoint | Information |
|---|---|---|
| C → P6 | P61 | Report, dispute evidence or case query |
| P6 → C | P61 | Case result or permitted operational message |
| H → P6 | P62 | Purpose-limited case query or authorised decision |
| P6 → H | P62 | Assigned case information or escalation |
| P6 → M | P63 | Permitted contact or work notification |
| M → P6 | P63 | Delivery result or failure |
| P1 → P6 | P63 | Contact delivery request or identity case referral |
| P6 → P1 | P63 | Delivery outcome or authorised identity decision |
| P4 → P6 | P62 | Work notification or exception referral |
| P6 → P4 | P62 | Authorised work-case disposition |
| P5 → P6 | P63 | Financial exception or delivery request |
| P6 → P5 | P62 | Authorised refund decision or case restriction |
| P6 → T6 | P61 | Case, communication and audit history |
| T6 → P6 | P61 | Assigned case and prior delivery history |
| P1 → P6 | P61 | Purpose-limited case-data lifecycle instruction |

Traceability: BR-05, BR-08, BR-10, BR-14; UC-024, UC-027, UC-030–UC-031; [FR-DISPUTE-001](../requirements/03-software-requirements-specification.md#fr-dispute-001--dispute-submission), [FR-DISPUTE-003](../requirements/03-software-requirements-specification.md#fr-dispute-003--evidence-access-control), [FR-DISPUTE-005](../requirements/03-software-requirements-specification.md#fr-dispute-005--dispute-resolution), [FR-ADMIN-002](../requirements/03-software-requirements-specification.md#fr-admin-002--booking-oversight), [FR-NOTIFY-003](../requirements/03-software-requirements-specification.md#fr-notify-003--delivery-status), [RULE-DISPUTE-003](../requirements/04-business-rules.md#rule-dispute-003--impartial-review), [RULE-ADMIN-001](../requirements/04-business-rules.md#rule-admin-001--administrative-least-privilege), [DEC-005](../requirements/02-requirements-clarification.md#dec-005--administration-dashboard-priority), [DEC-013](../requirements/02-requirements-clarification.md#dec-013--minimum-administration-capabilities), [DEC-017](../requirements/02-requirements-clarification.md#dec-017--dispute-management), [DEC-018](../requirements/02-requirements-clarification.md#dec-018--refund-policy), [DEC-025](../requirements/02-requirements-clarification.md#dec-025--operational-ownership), [DEC-035](../requirements/02-requirements-clarification.md#dec-035--architectural-decision-authority), [DEC-036](../requirements/02-requirements-clarification.md#dec-036--notification-events-and-channels), [DEC-037](../requirements/02-requirements-clarification.md#dec-037--account-recovery-and-privileged-access).

## 5. Balancing, assumptions and review

| Check | Author assessment | Outstanding review |
|---|---|---|
| Context boundaries | AS-IS and requirements external edge sets are preserved independently at Level 1, including provider failures. | Product/Integration leads confirm whether each conditional interface is in scope. |
| Selected Level 2 balance | Collapse each child number to its parent: every incoming/outgoing parent edge, label and neighbour is retained exactly; no new boundary information is invented. Internal child exchanges add only internal detail. | Relevant leads walk through semantics and missing information, not merely edge counts. |
| DFD notation | No external-entity-to-store, store-to-store or external-entity-to-entity flow. Every Level 1 process and expanded Level 2 child receives input and produces output; adjacent undecomposed processes are boundary references. Stores are information categories. | Mermaid uses generic shapes; these are explicitly defined DFD semantics rather than a claimed formal tool certification. |
| Privacy boundaries | Public data, private originals, pending identity evidence and purpose-specific cases are separate information views. | DEC-024/030 retention, privacy responsibility and access outcomes require confirmation. |
| Financial boundary | Work history, financial history and operational case outcomes are distinct. Unknown/repeated provider outcomes require reconciliation; no live transfer is authorised. | Sandbox capability and release/refund policy must be validated during Phase 6/7 and future execution. |
| Operational boundary | Delivery result is not user receipt; a case disposition is not a money transfer. | DEC-010/013/025/036/037 responsibilities, channels and powers remain open. |

Assumptions: service eligibility and work authority are checked at the time an authoritative request is considered; no offline local draft bypasses that boundary. Reconnection and interrupted transfers are elaborated in [D-08](08-business-workflows.md). Field lists, data model relationships, endpoint contracts, locking mechanisms, queues and deployment are intentionally left to their authorised phases.

No diagram rendering, live provider validation, runtime tests, external system access, stakeholder walkthrough or lead approval is represented by these authoring checks. DFD diagrams are prepared evidence for SD-03-005–SD-03-007; SD-03-024 remains outstanding until the required relevant-lead review occurs.
