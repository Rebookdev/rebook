# Rebook — PWA and Offline Design Options

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-32 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 4 supporting preparation; later phases conditional / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Conditional capability/options design, not selected application architecture; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Scope and decision boundaries](#1-scope-and-decision-boundaries)
- [2. Candidate browser boundary](#2-candidate-browser-boundary)
- [3. Installability and presentation](#3-installability-and-presentation)
- [4. Fetch, cache and offline eligibility](#4-fetch-cache-and-offline-eligibility)
- [5. Drafts, unknown outcomes and conflicts](#5-drafts-unknown-outcomes-and-conflicts)
- [6. Worker updates and version compatibility](#6-worker-updates-and-version-compatibility)
- [7. Storage, browser limits and notifications](#7-storage-browser-limits-and-notifications)
- [8. Acceptance and review inputs](#8-acceptance-and-review-inputs)

## 1. Scope and decision boundaries

PWA is proposed under DEC-038; offline scope DEC-039, device matrix DEC-040, conflict policy DEC-041 and push DEC-042 remain open. BR-01 requires mobile/phone access, not automatically PWA installation. Native apps stay outside pilot. Preserve normal browser access and DESIGN.md tokens, accessibility and truthful simulation labels.

[D-08](../analysis/08-business-workflows.md) already defines DG-47–DG-50 and DG-56 behavioural recovery. This document extends architectural **options**, not an accepted D-11/container or selected browser-storage technology. ADR-013/014 remain unapproved; sensitive data policy DEC-024 must govern any persistence.

## 2. Candidate browser boundary

DG-45 candidate only: separate shell delivery, public cached content, owner-scoped text drafts and online authority. These are responsibilities, not newly deployed services or selected libraries.

```mermaid
flowchart LR
    U["User / normal or installed browser"] --> Shell["Application shell / accessible UI"]
    Shell --> Net["Online request boundary"]
    Net --> Server["Authoritative application interface - later contract design"]
    Shell --> Draft["Conditional owner-scoped text draft store"]
    Shell --> Worker["Conditional worker / fetch policy"]
    Worker --> Static["Versioned eligible shell and static resources"]
    Worker --> Public["Limited approved public-content cache"]
    Worker --> Net
    Net --> Result["Known, failed or unknown server outcome"]
    Result --> Shell
```

Compare a normal-browser-only baseline, a minimal installable shell with foreground draft recovery, and expanded background features. The minimal option limits additional cache/privacy/version burden; expanded support needs evidence of demand and device/provider affordability. No choice is approved.

## 3. Installability and presentation

| Concern | Proposed design / acceptance input | Dependency |
|---|---|---|
| Manifest | Review identity/name, start URL, scope, display/orientation, theme/background and version/compatibility semantics; validate with agreed browsers | DEC-038/040; no manifest created |
| Icons | Derive permitted sizes/maskable variants from Rebook branding; check contrast/recognisability, install launcher appearance and transfer cost | Frontend/design review; existing favicon is not assumed sufficient |
| Standalone navigation | Maintain return/back/deep-link/session/accessibility behaviour and visibly unsupported flows | Supported OS/browser list pending |
| Installation entry | Show supported install guidance only when appropriate; retain browser link and explain unsupported modes | No universal install prompt guarantee |
| Shortcuts | Candidate own portfolio/new request/draft entry only if useful, supported and current authentication is rechecked | Omit from initial recommendation if value is not demonstrated; not an approved scope exclusion |
| Launch | Distinguish first-ever offline visit from previously loaded app shell; restored sessions must be revalidated before protected operations | No promise of full offline startup without prior eligible loading |
| Offline fallback | Accessible plain-language screen, connectivity/staleness information, recoverable drafts and explicit retry/back navigation | BR-14 shared-device constraints; no false authoritative success |

## 4. Fetch, cache and offline eligibility

| Resource/action | Candidate policy | Privacy / correctness boundary |
|---|---|---|
| Application shell/static assets | Bounded version-specific storage; evaluate validated update/fallback before retiring active version | Only public non-user resources; old/new asset consistency |
| Public profiles/previews | Optional limited cache with freshness/expiry and visibility revalidation | Public withdrawal can make cached content stale; disclose limits and purge under agreed policy |
| Job/portfolio/booking text drafts | Owner-scoped recoverable local preparation if feature included | No offline publication, request acceptance, reservation or financial confirmation |
| Upload preparation | Only under explicit quota/type/privacy policy | Private originals not a general-purpose cache default |
| Binding booking actions | Online only, current actor/terms/version and result required | Reconcile unknown result before retry |
| Payments/refunds | Online only, authorised sandbox/provider evidence; external reports only if adopted | Never put authoritative money work in generic sync queue |
| Identity/admin/private financial records | No general-purpose offline caching | Any exception needs justified purpose/access/retention/privacy review |

Candidate fetch strategies: prefer version-consistent local shell/static resources after initial preparation; revalidate dynamic public data; use the online boundary for sensitive/current-authority responses. Compare strategy per information class, not a blanket cache-all request handler. No implementation mechanism or library is selected.

## 5. Drafts, unknown outcomes and conflicts

1. Identify the draft owner, domain/purpose, content version and explicit local/incomplete status; collect minimum text only.
2. Preserve eligible edits and indicate saved/unsaved/storage-failed state. Reopening recovers only permitted same-owner content.
3. On reconnection, reauthenticate and retrieve current offer/permission/booking version. Browser connectivity alone proves nothing about a previous request.
4. If draft/server or concurrent draft versions conflict, retain allowed alternatives and ask the owner to choose/edit/abandon under DEC-041; no silent overwrite or terms acceptance.
5. Explicitly confirm a revalidated online submission. Distinguish local draft identity from the logical authoritative operation.
6. When a response is lost, query/reconcile existing outcome before a permitted retry, preserving logical operation identity; never assume “unknown” means “not processed”.
7. Expiration, deletion, account closure, logout and switching accounts follow the approved privacy policy; no other user's draft appears. Storage eviction or incompatible content yields an honest incomplete/lost outcome.

Retry policy must define an agreed attempt/time/backoff budget, stop on revoked authority or invalid/stale terms, and expose exhaustion/unknown outcomes with wait, reconcile or support choices. All numerical retry parameters remain TBC under DEC-041; automatic retry is limited to operations whose safety and identity have been established.

Background sync is optional and only for approved draft classes. Permission/support/OS power limits vary; foreground recovery must remain available. Financial actions, identity decisions, admin operations and binding booking transitions do not gain background authority.

Local storage options must be compared on structured/versioned records, supported APIs, size/eviction, transaction semantics, cleanup, shared-device protection, encryption/key limitations and team complexity. Neither a simple key/value store nor a structured browser database is preselected. Client-side protection does not justify retaining secrets or highly sensitive documents.

## 6. Worker updates and version compatibility

DG-46 is a proposed lifecycle model, not implemented browser behaviour or an approved worker architecture.

```mermaid
stateDiagram-v2
    [*] --> Unsupported
    Unsupported --> Registering: Supported secure context and adopted scope
    Registering --> Installing: Registration permitted
    Registering --> Fallback: Failure / unsupported scope
    Installing --> Waiting: Eligible resources prepared
    Installing --> Fallback: Preparation fails
    Waiting --> Activating: User confirms safe update under policy
    Activating --> Active: Compatible assets and owner recovery established
    Activating --> Fallback: Activation fails
    Active --> Waiting: New candidate version available
    Active --> Retiring: Approved replacement or removal
    Retiring --> [*]: Bounded cleanup complete
    Fallback --> Registering: Explicit eligible retry
```

Proposed registration scope must be limited to the adopted application delivery paths and origin; do not assume a worker can control other origins or that every private API request belongs in its fetch policy. Secure-context eligibility, path scope and registration failure must be checked for the supported browser matrix.

“Waiting” models application coordination intent; actual platform lifecycle and multi-tab control must be verified. Do not force this state view onto unsupported browsers. User-visible update flow DG-56 remains in D-08; worker installation alone must not trigger replay of pending work.

Before activation, identify unsaved eligible drafts and in-flight/unknown operations, preserve permitted versions and inform the user. Default recommendation is defer/confirm at a safe point, with any urgent-security exception requiring agreed release/privacy rules under DEC-049. Coordinate old tabs, incompatible cached assets, expiry and rollback; stale clients must receive clear reauthentication/refresh/conflict guidance rather than submit obsolete agreement terms.

Do not delete recoverable permitted drafts as a side effect of static cache invalidation. Do not retain another account's private data to preserve a stale tab. Separate asset-version cleanup from personal-data lifecycle; exact cache/draft durations remain DEC-024/039/049.

## 7. Storage, browser limits and notifications

| Risk | Planned handling / required evidence |
|---|---|
| Quota exceeded / eviction | Bounded cache/draft inventory, user-visible failure/space guidance and actual recovery state; no durability promise |
| Low-memory Android | Measure launch/render/recovery with realistic content and interruptions; avoid claiming desktop emulation equals hardware acceptance |
| Unsupported install/worker/sync | Normal-browser access and foreground/manual fallback; publish tested matrix with versions, not assumed universal support |
| Shared device | Owner isolation and approved logout/switch cleanup across drafts, caches and pending operations; private evidence/secrets excluded |
| Push denied/unavailable | No broken core journey; optional consent/purpose/token lifecycle and alternate approved channel under DEC-042 |
| Notification privacy/cost | Minimise lock-screen content and processing; distinguish push from SMS/email verification and WhatsApp COULD |
| Slow reconnect/provider outage | Display actual failure/stale/unknown result and bounded safe recovery rather than false online success |

## 8. Acceptance and review inputs

Trace D-03 FR-PWA/FR-OFFLINE/NFR-PERF/PRIV/ACCESS/COMPAT and D-04 RULE-OFFLINE. Related AUD-005/010/012/015/020 are unresolved. D-28 plans isolated first/repeat/offline launch, install, reconnection, conflict, update, quota and account-switch scenarios on real devices independent of USB/developer connectivity.

Measure usable-content time, repeat/offline launch, bundle/image/mobile bytes, low-memory failure and reconnection/update outcomes. Thresholds, representative device/network/workload and support matrix require owners/lead confirmation; no performance result is claimed. Frontend/Integration/QA/Cloud/privacy review remains pending. Technical drafting does not approve PWA, satisfy target elicitation or execute tests.
