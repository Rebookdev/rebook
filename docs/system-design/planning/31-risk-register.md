# Rebook — Risk Register and Dependency Monitoring

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-31 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 9 independent planning preparation / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Risk treatment proposals; no risk acceptance, remediation or verified readiness; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## 1. Authority and risk method

This register develops the roadmap's existing RSK-01–RSK-19 identifiers; it creates no new AUD findings, severity labels or stakeholder decisions. D-01's 21 findings and NOT READY FOR PILOT conclusion remain authoritative. Risk status here is PENDING REVIEW/treatment evidence missing, not an approved deferral or accepted residual risk.

Track trigger, exposure, proposed treatment, accountable role, dependencies, expected evidence and actual response. No probability/impact scores, acceptance threshold, spending approval, named incident owner or mitigation completion is invented. PM coordinates actual ownership; founders/product/privacy/technical leads retain their respective authority.

## 2. Monitoring register

| Risk | Exposure | Review / escalation trigger | Responsible coordination role |
|---|---|---|---|
| RSK-01 — Outstanding policy/budget/lead choices delay Gate 1 slices | Unreviewable data/API/architecture assumptions | Before Gate 1 scope/architecture/data/API finalisation | PM / product owner / System Design |
| RSK-02 — Part-time capacity and assessment weeks unconfirmed | Logical phase plan mistaken for committed dates | Before assigning iteration work or dates | PM / technical leads |
| RSK-03 — Core onboarding and exception/financial gaps AUD-001–004 | Design or demo omits mandatory journeys | Before onboarding or demonstrating mandatory work as complete | Integration / Frontend / Data / QA |
| RSK-04 — Sensitive evidence/consent/lifecycle gaps AUD-005 | Personal data collected before controls/authority settled | Before collecting real identity/private data | Privacy/operator owner / Data / Cloud |
| RSK-05 — Unstable financial history/coordination AUD-007/010/016 | Inconsistent agreement/earnings and duplicate processing | Before data/model/financial implementation | Data / Integration / QA |
| RSK-06 — Recovery/cost/environment evidence AUD-006/013 absent | Pilot cannot recover or sustain hosting | Before declaring operational readiness or funding hosting | Cloud / Data / founders |
| RSK-07 — Required operations confused with pending dashboard priority AUD-009 | BR-08 duties deferred without support | Before closing BR-08 exception design | Product / operations / System Design |
| RSK-08 — Demo claims/test presence mistaken for operation AUD-011/015 | False readiness or genuine-income claims | Before stakeholder claims or earnings exports | QA / Frontend / System Design |
| RSK-09 — Media/mobile/accessibility assumptions AUD-012/017 | Target users cannot complete pilot tasks | Before pilot acceptance on mobile devices | Frontend / QA / Integration |
| RSK-10 — Stale docs/optional-feature coupling AUD-008/014/020 | Scope drift, broken shared dependencies, duplicate documentation | Before disabling retained functionality or consolidating docs | System Design / PM / Data |
| RSK-11 — AI data/cost/human-approval ambiguity AUD-021 | Unapproved processing/spend or overstated AI output | Before enabling optional provider processing | Product/privacy / Integration / Cloud |
| RSK-12 — Analytics/decision definitions AUD-018 unresolved | Pilot evidence cannot answer intended questions | Before reporting genuine pilot learning | Product / PM / Data |
| RSK-13 — Refinement-origin: shared-device/offline sensitive data persists beyond logout/retention | Privacy exposure even if BR-09 is not elevated | Before persisting sensitive or owner-scoped browser information | Privacy owner / Frontend / Data / QA |
| RSK-14 — Refinement-origin: reconnect/retry/stale clients duplicate or misconfirm transactions | Inconsistent bookings/financial history and unsafe user claims | Before enabling retry/sync or mixed-client release | Integration / Data / Frontend / QA |
| RSK-15 — Refinement-origin: PWA/sync/push/storage support and physical device access unverified | Unusable installed/offline path or overstated availability/durability | Before promising installation/background/push/durability | Frontend / QA / product / Cloud |
| RSK-16 — Refinement-origin: PostgreSQL implementation, Docker and tooling expansion consume student capacity or cost | Onboarding/migration delays and unnecessary Gate 1 dependencies | Before mandating toolchain/migration/developer setup | PM / Data / Integration / Cloud |
| RSK-17 — Refinement-origin: source-mutating verification or mixed-version release failure | Unexpected changes, inconsistent local/CI evidence or broken cached clients | Before adopting verify or deployment rollback | QA / Cloud / Integration / Frontend |
| RSK-18 — Refinement-origin: realistic media exceeds current image/quota/bandwidth assumptions | Upload failure, storage loss/cost or unaffordable video/audio commitments | Before raising limits or approving video/audio | Product / Frontend / Cloud / Integration / Data |
| RSK-19 — Refinement-origin: supporting scope mistaken for mandatory gate approval | Gate 1 delayed or BR priorities silently expanded | Before treating supporting proposal as mandatory gate or accepted design | PM / product / System Design |

### RSK-01 — Outstanding policy/budget/lead choices delay Gate 1 slices

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-002–009/024; DEC-001–013/034/035; explicit gate disposition.

**Proposed treatment:** Prepare D-02 P0 questions and lead constraints; hold dependent files until entry evidence; PM records actual decision/escalation route.

**Closure or accepted-residual evidence required:** Reviewed scope/authority/budget choices and explicit remaining assumptions, not authored options alone. Actual owner/date/outcome remains pending; PM / product owner / System Design is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-02 — Part-time capacity and assessment weeks unconfirmed

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-006; SD-09-016/017; DEC-034.

**Proposed treatment:** PM confirms assessments, capacity, owners/backups and reviewed slices; sequence dependencies without fabricated workstream deadlines.

**Closure or accepted-residual evidence required:** Actual calendar/capacity and handover confirmation. Actual owner/date/outcome remains pending; PM / technical leads is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-03 — Core onboarding and exception/financial gaps AUD-001–004

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-03-008/017–019; SD-06-002–022; SD-09-101–104.

**Proposed treatment:** Prioritise phone/real transport, unsuccessful outcomes and sandbox capability; D-28 includes normal/failure/replay cases.

**Closure or accepted-residual evidence required:** Working authorised journeys and truthful labels with executed evidence. Actual owner/date/outcome remains pending; Integration / Frontend / Data / QA is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-04 — Sensitive evidence/consent/lifecycle gaps AUD-005

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-08-009–014; SD-09-105; DEC-003/024/030.

**Proposed treatment:** D-25 inventories category purpose/access/retention/processor; D-24 controls; privacy contact and minimal evidence route required.

**Closure or accepted-residual evidence required:** Actual privacy/operational approval plus lifecycle/cleanup evidence. Actual owner/date/outcome remains pending; Privacy/operator owner / Data / Cloud is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-05 — Unstable financial history/coordination AUD-007/010/016

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-05-008–010; SD-06-017–020; SD-09-007.

**Proposed treatment:** Preserve accepted terms and financial events/mode/version; later design must address partial writes, duplicate effects and refunds.

**Closure or accepted-residual evidence required:** Reviewed data/work/contracts and concurrent/history regression evidence. Actual owner/date/outcome remains pending; Data / Integration / QA is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-06 — Recovery/cost/environment evidence AUD-006/013 absent

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-08-016/020–023; SD-09-108; DEC-011/025/031/032.

**Proposed treatment:** Agree recovery objectives, owners, cost/location options and coordinated record/file restore; no current price/provider assumption.

**Closure or accepted-residual evidence required:** Witnessed authorised restore, cost/processing approval and named operations. Actual owner/date/outcome remains pending; Cloud / Data / founders is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-07 — Required operations confused with pending dashboard priority AUD-009

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-03-021; SD-06-009; DEC-005/013/017.

**Proposed treatment:** Product confirms minimum/grants/independent duties; authorised case review and escalation remain separate from UI priority.

**Closure or accepted-residual evidence required:** Actual authorised workflow/permissions and reviewed unsuccessful outcomes. Actual owner/date/outcome remains pending; Product / operations / System Design is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-08 — Demo claims/test presence mistaken for operation AUD-011/015

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-06-020; SD-09-014/019; SD-10-003/009.

**Proposed treatment:** Preserve simulation/provenance/verification limits; QA distinguishes static sources from executed evidence.

**Closure or accepted-residual evidence required:** Content/record inspection and actual test/operational evidence. Actual owner/date/outcome remains pending; QA / Frontend / System Design is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-09 — Media/mobile/accessibility assumptions AUD-012/017

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-09-010–012; DEC-020/033.

**Proposed treatment:** Representative file/network/low-memory and accessibility scenarios; physical budget Android independent of USB.

**Closure or accepted-residual evidence required:** Device/network/assistive evidence against agreed acceptance conditions. Actual owner/date/outcome remains pending; Frontend / QA / Integration is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-10 — Stale docs/optional-feature coupling AUD-008/014/020

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-023; SD-04-016; SD-05-001; SD-10-001/003.

**Proposed treatment:** Keep scope/authority conflicts visible; isolate excluded Academy/campaign/native/multitownship/live-money and unconfirmed features without breaking shared ownership.

**Closure or accepted-residual evidence required:** Reviewed feature exposure and regression/consistency evidence. Actual owner/date/outcome remains pending; System Design / PM / Data is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-11 — AI data/cost/human-approval ambiguity AUD-021

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-04-012; SD-07-015; SD-08-013; DEC-008/029/030.

**Proposed treatment:** Minimum permitted input, human content approval and no price/payout authority; cost/usage/privacy owners.

**Closure or accepted-residual evidence required:** Actual processor/data/cost agreement and fallback/error evidence. Actual owner/date/outcome remains pending; Product/privacy / Integration / Cloud is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-12 — Analytics/decision definitions AUD-018 unresolved

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-05-014; SD-09-014/109; DEC-006/023.

**Proposed treatment:** Agree event/cohort/period/denominator; exclude demonstration data and minimise identifiers.

**Closure or accepted-residual evidence required:** Metric definition acceptance and reproducible authorised report evidence. Actual owner/date/outcome remains pending; Product / PM / Data is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-13 — Refinement-origin: shared-device/offline sensitive data persists beyond logout/retention

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-027; SD-05-027; SD-08-028; DEC-024.

**Proposed treatment:** No general sensitive cache; agree owner isolation, cleanup/expiry/eviction and draft recovery trade-offs.

**Closure or accepted-residual evidence required:** Privacy review and actual account-switch/storage-loss tests. Actual owner/date/outcome remains pending; Privacy owner / Frontend / Data / QA is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-14 — Refinement-origin: reconnect/retry/stale clients duplicate or misconfirm transactions

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-05-024/025; SD-06-108–110; SD-07-020/021; SD-09-120.

**Proposed treatment:** Online revalidation, operation identity and unknown-outcome reconciliation; preserve conflicting versions.

**Closure or accepted-residual evidence required:** Reviewed contract/financial/data semantics and replay/concurrency/reconnect tests. Actual owner/date/outcome remains pending; Integration / Data / Frontend / QA is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-15 — Refinement-origin: PWA/sync/push/storage support and physical device access unverified

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-04-039–046; SD-09-119; DEC-038–042.

**Proposed treatment:** Document supported matrix and foreground fallback; installation/offline scope remains proposed.

**Closure or accepted-residual evidence required:** Real-device/OS/browser evidence and explicit unsupported limitations. Actual owner/date/outcome remains pending; Frontend / QA / product / Cloud is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-16 — Refinement-origin: PostgreSQL implementation, Docker and tooling expansion consume student capacity or cost

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-04-048/049; SD-05-023; DEC-043–045; document approved engine rationale, migration impact and code reuse.

**Proposed treatment:** Compare actual device/runtime/local-data options; preserve npm/current CI; no unneeded ORM/container commitment.

**Closure or accepted-residual evidence required:** Lead/PM feasibility and clean supported-OS/CI setup evidence. Actual owner/date/outcome remains pending; PM / Data / Integration / Cloud is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-17 — Refinement-origin: source-mutating verification or mixed-version release failure

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-09-113/114/117/122; SD-08-029/031; DEC-047–049.

**Proposed treatment:** Separate mutating commands from verify; version compatibility and safe rollback/forward-recovery policy.

**Closure or accepted-residual evidence required:** Source-change checks/local-CI parity and separately authorised staged release/restore evidence. Actual owner/date/outcome remains pending; QA / Cloud / Integration / Frontend is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-18 — Refinement-origin: realistic media exceeds current image/quota/bandwidth assumptions

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-031; SD-04-050; SD-08-030; SD-09-121; DEC-011/020/050.

**Proposed treatment:** Use D-36 representative original/preview/private-transfer workloads, quota/egress/recovery/lifecycle questions.

**Closure or accepted-residual evidence required:** Product/Cloud cost/format scope and actual integrity/mobile-data verification. Actual owner/date/outcome remains pending; Product / Frontend / Cloud / Integration / Data is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

### RSK-19 — Refinement-origin: supporting scope mistaken for mandatory gate approval

**Current position:** PENDING REVIEW; no treatment, acceptance or operational test is recorded by this draft.

**Dependency/evidence references:** SD-02-032; SD-10-008/108; DEC-034/035/038.

**Proposed treatment:** Keep seven Gate 1 mandatory outputs first; pending scope/elevations and missing lead inputs visible.

**Closure or accepted-residual evidence required:** PM/product disposition and reviewed milestone package; no authored-draft acceptance shortcut. Actual owner/date/outcome remains pending; PM / product / System Design is a responsibility route, not a new individual assignment. Record unresolved impact and reconsideration trigger if the authorised owner later accepts residual risk.

## 3. Explicit documentation entry gates

[D-10 Section 5](../architecture/10-architecture-evaluation.md#5-dependency-gates-and-allowed-independent-work) records the exact roadmap gates: D-11/D-12 lead constraints; D-14–D-17 Data Engineering engagement; D-18–D-20 lead availability/scoped work; D-21–D-23/S-13 agreed Iteration 1 contracts; D-26/D-27 privacy/operational contacts; D-30 reviewed slices/QA-Cloud constraints; S-15–S-17 reviewed milestone artifacts/audience/approval process.

Do not generate placeholder downstream designs while these explicit prerequisites lack evidence. Independent inventory/options/early-QA/navigation work may continue, with affected review/selection tasks open. A pending decision that permits alternatives is distinct from a gate explicitly requiring participation or an agreed slice.

## 4. Milestone and escalation expectations

Gate 1 remains 24 January 2027, with seven mandatory deliverable areas; an options packet and inventory alone do not establish readiness. End of Iteration 1 retains detailed booking/payment/refund/dispute/provider/event requirements. Gate 2 remains 21 March 2027 and requires actual engineering/privacy/financial/recovery/device evidence. PM confirms iteration dates/assessment capacity; no extra deadlines are assigned.

Escalate a missing prerequisite to the responsible PM/product/lead route before dependent implementation, recording impact/options and requested decision. Founders address spending/business model, product scope/policy, technical leads feasibility/design, privacy authority data handling and PM capacity/authority. No external messages or meetings were initiated in this task.

## 5. Evidence maintenance and limitations

[D-29](../quality-assurance/29-requirements-traceability-matrix.md) and [D-28](../quality-assurance/28-testing-strategy.md) associate requirements, decisions and future verification. Update this register only with real reviewed evidence and preserve history. Documentation completion does not resolve a product defect or prove pilot readiness. All AUD findings remain unresolved by this authoring task; AUD-019 strengths should be preserved, not treated as a defect.
