# Rebook — Testing Strategy and Verification Evidence Plan

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-28 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 9 independent early-QA preparation / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Test design only; no reviewed targets, adoption, application tests or services executed; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Authority, objectives and evidence](#1-authority-objectives-and-evidence)
- [2. Verification layers and isolated data](#2-verification-layers-and-isolated-data)
- [3. Business and integrity scenarios](#3-business-and-integrity-scenarios)
- [4. Mobile, offline, media and accessibility](#4-mobile-offline-media-and-accessibility)
- [5. Non-functional and recovery evidence](#5-non-functional-and-recovery-evidence)
- [6. TDD, characterisation and automation](#6-tdd-characterisation-and-automation)
- [7. Review gates and outcome reporting](#7-review-gates-and-outcome-reporting)

## 1. Authority, objectives and evidence

This is independent early QA/acceptance preparation allowed by Phase 9 dependencies, not implementation or acceptance. D-03 v0.2 has 323 derived requirements and 555 authored acceptance criteria; D-04 has 129 rules and 14 decision tables. D-01's 18 files/121 static cases do not prove execution, coverage or a healthy deployment. No application test/build/setup/service/provider access occurs here.

Preserve all 14 original BR priorities and the one approved PostgreSQL target engine. Conditional policies stay conditional; exact targets/policies remain D-02 owner decisions. QA coordinates evidence; Integration/Frontend/Data/Cloud execute separately authorised checks; PM confirms ownership/capacity and product accepts business outcomes.

## 2. Verification layers and isolated data

| Method | Appropriate scope / example oracle | Isolation and evidence |
|---|---|---|
| Unit | Pure eligibility, amounts, classification and boundary input validation | Deterministic small fixtures; assert meaningful business outcome, not implementation shape |
| Domain/database integration | Current/target adapter behaviour, transaction/history/duplicate/concurrent outcome | Disposable known schema/data; explicit SQLite characterisation versus future PostgreSQL; no cross-engine assumption |
| HTTP integration | Auth/session/owner/business/case boundary, validation and failure semantics | Isolated app/store/provider fake; no real participant or production secrets |
| API contract | Schema/errors/version/money/time/mode and consumer compatibility | Reviewed contract revision needed; D-21/S-13 remain gated, no invented contract asserted |
| End-to-end | Creator and business/individual normal/exception journeys across UI/API/storage | Seeded fictional actors, labelled simulated/sandbox evidence, deterministic reset and clean teardown |
| Acceptance | Confirmed criteria plus explicitly adopted conditional policies and approved targets | Owner-approved slice/parameters; criterion authoring is not a passing result |
| Regression | Preserve AUD-019 ownership, fallback, honest labels and previously accepted behaviour | Characterisation distinguishes intended behaviour from known defects |
| Exploratory/manual | Usability, ambiguous content/operational handoff and unexpected recovery | Charter, actor/device/network and observed issue record; not replaced by coverage number |
| Physical device | Real budget Android/browser/installed mode over mobile data | Independent of USB/developer-machine connection; report OS/browser/memory context |
| Review/analysis | Policy authority, privacy purpose, diagrams and dependency completeness | Actual reviewer/date/feedback needed; static checks alone are insufficient |

Fixtures need different owners, two businesses with non-overlapping memberships, multi-role subject, revoked grants, pending/rejected assurance, public/private/withdrawn media, stale agreement versions, duplicate logical operations and all financial evidence modes. Separate local/test/staging data, upload stores, provider sandboxes and message destinations. Reproducible seeds/reset must target only disposable data. No real SMS, billing, identity upload or live payment is a default test effect.

## 3. Business and integrity scenarios

Proposed end-to-end fixture: creator registers/proves contact, follows the adopted assurance gate, publishes a consented portfolio/service; a manager of the named business discovers the offer and submits agreed work; only the booked creator accepts/delivers; the authorised requester requests a revision or approves; sandbox evidence remains separate from work completion; an eligible review and accurately labelled owned statement follow. Repeat with an adopted individual client if DEC-022 permits. Exercise an unsuccessful branch through explicit cancellation/no-show/dispute/refund outcomes rather than treating the happy journey as sufficient.

| Journey / source | Normal case | Required alternatives / invariants | Future lead evidence |
|---|---|---|---|
| Phone/contact (BR-01; FR-AUTH) | Valid phone-only registration and delivered proof | Invalid/expired/replayed code, duplicate account, wrong-contact proof, send failure and recovery; logged code is not delivery | Integration/Frontend/QA; DEC-010/037 |
| Identity/business (BR-09/14; FR-TRUST) | Adopted assurance and specific business representation | Incomplete/rejected/abandoned evidence, foreign/self reviewer, provider failure, informal route labels, cleanup/copies | Integration/Data/privacy; DEC-003/021/024/030 |
| Originals/publication (BR-02/14) | Owner upload and consented public copy | Foreign access, unconsented derivative, invalid type/quota/transform failure, unpublish and original integrity/export | Frontend/Integration/Cloud/Data/QA |
| Discovery (BR-03/04) | Eligible available public candidates with reasons | No result, stale/hidden creator, unavailable/invented AI candidate, deterministic fallback and human choice | Frontend/Integration/QA; DEC-026/029 |
| Booking (BR-05; FR-BOOK) | Named requester/creator request, preserved terms and eligible acceptance | Wrong business/actor, edited source service, stale version, duplicate request and conflicting acceptance/cancel; one authoritative effect | Integration/Data/Frontend/QA; DEC-014/016/028 |
| Delivery (BR-05) | Private complete version then requester approval | Interrupted/foreign file, revision/redelivery history, limits/inactivity escalation; silence is not approval/payment release | Integration/Frontend/QA; DEC-015/028/050 |
| Unsuccessful work (BR-08) | Reasoned decline/cancel/expire/no-show/dispute resolution | Wrong party/stage, already terminal, concurrent deadline action, started work, disputed evidence and escalation | Product/Integration/Frontend/QA; DEC-013–018/025 |
| Sandbox (BR-06) | Supported non-live initiation/hold/release/refund with event evidence | Decline, timeout/lost acknowledgement, exact replay, conflicting/out-of-order event, partial failure and reconciliation | Integration/Data/QA; provider/model not selected |
| Direct records (conditional) | Adopted payer report and separate recipient response | Forged/foreign acknowledgement, disagreement, repeated report and outside refund; no money movement or independent-provider label | Product/Integration/QA; DEC-001/018/019 |
| Financial arithmetic/history | Agreed integer-cent currency/model; preserved original rule and refund adjustments | Boundary amounts, policy rounding, mutable current tariff, currency mismatch, duplicate refund and over-remaining-balance | Data/Integration/QA; DEC-002/018/028/051 |
| Reviews (BR-07) | One eligible completed-booking requester review | Foreign/duplicate/unfinished review, creator reply and reported/refunded/disputed treatment under adopted policy | Integration/Frontend/QA; DEC-017/018/027 |
| Earnings (BR-11) | Owned qualifying completed/paid history/export | Sandbox exclusion, self-report provenance, refund/net history, empty or incomplete/foreign export; no proof-of-income certification | Data/Frontend/Integration/QA; DEC-019 |
| Administration (BR-08/10/14) | Granted purpose-limited case decision and audit reason | Wrong grant/case, read-only oversight, conflict-of-interest and removal; dashboard scope does not erase BR-08 | Product/Integration/QA; DEC-005/013/025/035/037 |
| Notifications | Correct intended recipient/event and truthful delivery outcome | Unknown/failed/repeated message, retry bound, preference/optional channel and no private content leak | Integration/Cloud/QA; DEC-010/036/042 |
| Analytics (BR-13 conditional) | Defined cohort/window/event and aggregate | Repeated event, undefined denominator/no booking, excluded demonstration data and private audience | Product/Data/QA; DEC-006/023/024 |

No pass result is recorded. Use D-04 decision tables as parameterised oracles only where adopted; pending duration/refund/commission outcomes remain unresolved, not default expected successes.

## 4. Mobile, offline, media and accessibility

| Acceptance area | Planned physical/isolated scenarios | Boundary |
|---|---|---|
| Standard mobile browser | Sign up, search, book, deliver, recover failures at the project's 390px design context | Responsive Chromium simulation complements, never replaces budget Android |
| PWA installation/launch | Install, first launch, repeat/reopen, prior-success offline launch and unsupported-browser fallback | DEC-038/040; first-ever offline access not promised |
| Connectivity | Lose network during editing/submission, reconnect with expired session, unknown prior result, retry/support choices | Never duplicate binding action or claim paid from cache |
| Drafts | Save/reopen, conflicting versions, failed sync, expiry/eviction, account switch/logout and update recovery | Same-owner permitted text only; privacy policy still needed |
| Updates | Available/waiting/active versions, deferred/user-confirmed activation, stale tab/cache/API compatibility, failed update | No silent replay or loss of eligible drafts |
| Media | Representative file formats/size/count/quota, progress, cancellation, interrupted/reopened transfer, integrity, duplicate completion and approved resume/restart | No false delivery; original/private/public consent boundary |
| Slow network / low memory | Agreed profiles/device capacities with realistic media; usable-content/repeat/offline launch, recovery and bytes | Thresholds/device/network/workload and approval owner remain TBC |
| Accessibility | WCAG 2.2 AA objective: keyboard/focus, screen reader, contrast, form errors, reduced motion, touch/readability/loading/offline | Combine review/tools/manual assistive checks; no compliance claim |
| Localisation | ZAR integer cents/rounding, date boundaries, Africa/Johannesburg display, phone normalisation and areas | DEC-051; extra languages not automatically in pilot |

## 5. Non-functional and recovery evidence

| Quality group | Metric / conditions to agree | Acceptance evidence / missing dependency |
|---|---|---|
| Performance/data | Usable-content/page/API time, bundle/image/total transferred bytes, cache hits/reconnect; representative Android/network/workload | Actual measurements versus approved threshold; NFR-PERF targets remain TBC |
| Scale | Initially tens of participants; agreed concurrency/request/media mix and future growth assumptions separate | Repeatable load fixture and resource/error observation; no invented enterprise workload |
| Availability/reliability | Service hours/window, error rates, recovery/unknown result and external failures | DEC-025/031 objectives; test provider degradation without claiming live availability |
| Observability | Safe correlation/logs, health/readiness, failed jobs/messages/storage/payment/sync and alert routing | Redaction, actionable failure evidence and confirmed owner; no monitoring service chosen |
| Recovery/migration | Database plus media consistency, approved restore point/time objectives, keys, damaged/missing file and migration rollback | Cloud/Data/QA roles; selected version/provider/strategy and named operators pending |
| Privacy | Category access/correction/export/deletion, abandoned evidence, processor/cross-border/local/backup lifecycle | D-25 inventory; DEC-024/030 and actual privacy review |
| Cost | Storage/egress/processing/messages/backup/monitoring under approved budget | Workload-based cost inputs and verified prices during authorised evaluation only |

Recovery drill plan: select isolated non-personal fixture with bookings, originals, derivatives and financial provenance; capture approved consistent recovery evidence; restore to a separate authorised environment; validate row/record and file references, integrity/permissions/history and revocation/deletion rules; exercise missing/partial material; record actual elapsed/lost data against agreed objectives and authorise any cutover separately. Migration-verification design must compare an approved synthetic pre/post dataset, migration order and schema/constraint expectations, retained agreement/financial provenance and file references; exercise failure/partial application and demonstrate the separately approved rollback or recovery route on disposable data. Distinguish application rollback compatibility from actual data restoration. No drill or migration is executed here.

## 6. TDD, characterisation and automation

DG-53 is a proposed engineering workflow, not adopted methodology:

```mermaid
flowchart LR
    R["Approved requirement / adopted policy"] --> A["Specific acceptance criterion"]
    A --> F["Write test and confirm expected failure - Red"]
    F --> G["Minimum behaviour and passing test - Green"]
    G --> Q["Refactor preserving behaviour"]
    Q --> T["Relevant regression and engineering verification"]
    T --> V["Submit evidence for review"]
```

Apply appropriate TDD to new features/changes/bugs, pure business rules, transitions, financial calculations, API contracts, database transactions, authorisation, provider adapters and offline logic. Characterise existing intended outcomes before significant refactoring, documenting known defects without treating them as desired behaviour. Do not force user research/manual device/policy review into automated tests or invent coverage percentages.

D-34 proposes make verify/scripts with safe local/CI parity; existing npm checks remain baseline. Verification must not silently mutate source, run production resets or conflate backup operations with source checks. Test/build generated output and disposable fixtures need explicit limits.

## 7. Review gates and outcome reporting

| Gate | Prepared input / required outcome |
|---|---|
| Before implementation | Reviewed requirement/policy/actor/contract slice, criteria/targets and owner; conditional scope activation explicit |
| Gate 1 | Audit/disposition, target architecture/context/container, pilot data/migration, major ADRs, Iteration 1 contracts and personal inventory at agreed review level; drafts alone insufficient |
| End of Iteration 1 | Reviewed detailed booking/payment/provider/refund/dispute/event/idempotency design and test expectations |
| Gate 2 | Executed regular/unsuccessful/financial/privacy/mobile/recovery/deployment/operational evidence under accepted scope; documentation does not establish readiness |

Report requirement/criterion/decision/design revision, environment/build/fixture/device/provider mode, actual observations and pass/fail/skip/incomplete. Separate product defect, outdated expectation, unsupported decision and environment failure; never change assertions merely to obtain green results. Record reviewer, residual risk, owner and recheck trigger only when real evidence exists.

SD-09-010 remains partial until targets/workloads are agreed; SD-09-015/016/020 require actual agreement/coordination/review. Early strategy drafting does not satisfy those checkpoints, formal QA review or the Phase 9 entry gate for the dependent implementation roadmap.
