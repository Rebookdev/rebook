# Rebook — Media Management and Delivery Options

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-36 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 preparation; later data/integration/operations conditional / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Media workload, ownership, recovery and cost options; no selected storage architecture; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Scope and AS-IS evidence

Photography, videography and digital-content work need realistic originals, previews and private delivery. Existing `api/domains/vault/vault.ts` declares 5 MiB per asset, 50 MiB and 100 assets per creator. PRODUCT uses rounded MB wording; exact code constants are AS-IS limits, not approved pilot quotas. `api/domains/creators/hub.ts` re-encodes public images with sharp, handling orientation/metadata; `api/routes/bookings.mjs` gates private delivery.

Standalone Vault DEC-007, formats/quotas DEC-020, storage/bandwidth DEC-011, retention DEC-024 and recovery/resumability DEC-050 remain open. Video/audio hosting is neither approved nor presumed affordable. Shared ownership/private-original/public-consent requirements survive standalone UI scope decisions.

## 2. Workload evaluation packet

| Representative workload to obtain | Required observations | Design consequence to assess |
|---|---|---|
| Phone/DSLR photograph original and public preview | Actual bytes, dimensions/orientation/metadata, quality after transformation, upload/download data | Separate original preservation from data-light responsive copies |
| Multi-image menu/product shoot | Number of originals, batch usability, export bytes/time and intermittent connection | Validate count/quota/partial batch recovery against actual services |
| Short video source and delivery | Size/duration/codec/browser support, privacy, transfer and processing costs | Conditional hosting, external-delivery alternative or no platform video; product must decide |
| Audio/podcast source and preview | Size/format/ownership and listening/download behaviour | Optional support/cost; do not assume image pipeline applies |
| Mixed private booking delivery | Intended audience, revisions, integrity and retained agreement usage rights | Versioned private access and historical association, not public portfolio publication |
| Shared-device / low-memory mobile | Storage quota/eviction, cancellation/reopening and mobile-data consumption | Explicit local-preparation limits and foreground fallback |

Use fictional/consented representative fixtures, not actual personal identity evidence or unapproved participant data. No workload was measured here.

## 3. Candidate information and processing boundaries

DG-51 is a conditional responsibility view; it selects no storage provider, schema, queue or processing service.

```mermaid
flowchart LR
    Owner["Original owner"] --> Upload["Authorised upload / completeness and integrity check"]
    Upload --> Original["Private preserved original"]
    Original --> Export["Owned download / portable export"]
    Original --> Consent{"Explicit publication permission and current gates?"}
    Consent -->|"Yes"| Derivative["Public preview / thumbnail / responsive representation"]
    Derivative --> Public["Eligible public viewer"]
    Original --> Delivery["Separate authorised booking delivery/version"]
    Delivery --> Recipient["Permitted requester"]
    Owner --> Withdraw["Withdrawal / deletion request"]
    Withdraw --> Policy["Category lifecycle, historical references and backup policy"]
    Policy --> Derivative
    Policy --> Original
```

Candidate derivative design: handle orientation correctly, minimise unnecessary metadata, evaluate thumbnail/responsive widths/quality/format against visual usefulness and transfer bytes, and preserve original byte integrity. Metadata stripping must not erase required private provenance or imply ownership verification. Only generated approved public copies become discoverable; a public preview URL never grants original access.

Compare local persistent volumes, an object-storage adapter and product-approved external delivery for large media. Include storage/egress/request/processing/backup/export costs and owner responsibilities; no price/provider/current plan capability is asserted.

## 4. Upload, recovery and integrity

D-08 DG-50 supplies the existing Phase 3 sequence. Required design questions: eligible type/size and account quota before and during upload; meaningful progress; explicit cancel; partial state; safe interruption; unknown completed result; same-account reauthentication; approved resume or restart; duplicate completed-asset prevention; integrity validation; incomplete-material expiry.

Do not publish/deliver on a progress indicator alone. A completed upload and a committed delivery/publication are distinct outcomes. A lost acknowledgement needs a prior-outcome check before retry; equal fingerprints do not prove ownership or permission to share another user's file. A partial remnant consumes storage but is not a complete asset; cleanup must not delete an unrelated completed original.

Resumability may reduce data loss but needs session authority, content/offset/integrity agreement, storage accounting, expiry, denial-of-service protection, version compatibility and tests. A simpler restart with visible failure is an option if approved support/cost constraints make resumption unsuitable. Do not define final upload/API contracts before Phase 7 entry conditions are met.

## 5. Lifecycle, privacy and backup

| Information class | Proposed safeguard | Pending policy |
|---|---|---|
| Original | Owner/private access, integrity and portable export; clear ownership versus publication licence | DEC-007/020/024 |
| Public derivative | Explicit consent/current eligibility, appropriate metadata minimisation and withdraw/delete propagation | DEC-024/027; cached copies may remain stale within agreed limits |
| Booking delivery/version | Named recipient, agreement rights, private access and retained version history | DEC-015/024/028 |
| Partial upload/local preparation | Quota and owner isolation; cancellable/expiring remnant; no sensitive general cache default | DEC-024/039/050 |
| Backup/reference | Coordinated database/file restoration, integrity manifest and deletion/retention implications | DEC-024/025/031; no restore proof yet |

Original deletion, account closure, consent withdrawal and expiry are separate requests. Resolve retained agreement/dispute/financial evidence and backup copies under approved category rules; no legal retention period is invented. Private media must not be placed into logs or public derivative caches.

## 6. Workstream handoff and acceptance

Frontend reviews low-data previews/progress/cancellation/accessibility and real-device recovery; Integration evaluates authorised complete/retry/access operations; Data Engineering reviews metadata/integrity/reference/lifecycle needs after engagement; Cloud evaluates durability/limits/cost/recovery; QA later verifies representative format/size/quota/network/failure/privacy cases. Product approves formats/use cases and founders any expenditure.

Traceability: D-03 FR-VAULT/HUB/DELIVERY/MEDIA, NFR-PERF/PRIV/RECOVERY/COST; D-04 RULE-VAULT/MEDIA; AUD-005/006/010/017; ADR-004/018. D-25 inventory and D-28 testing strategy provide independent preparation. No source defect, storage limit or operational capability is changed by this draft.
