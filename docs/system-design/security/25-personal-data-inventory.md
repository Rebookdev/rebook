# Rebook — Personal Data Inventory

## Document Control

| Field | Value |
|---|---|
| Identifier / version | D-25 / 0.1 |
| Project / organisation | Rebook / FORGE |
| Workstream / custodian | System Design / Tlhompho Ratlhogo |
| Created / modified (Africa/Johannesburg) | 15 December 2026 |
| Phase / status | 8 independent Gate 1 input / Draft — Pending Relevant Lead and Stakeholder Review |
| Planning authority | [Master roadmap](../SYSTEM_DESIGN_ROADMAP.md) v0.6 authoring baseline; subsequent roadmap synchronisation records actual authoring only |
| Evidence | [D-01](../audits/01-existing-system-audit.md), [D-02](../requirements/02-requirements-clarification.md) v0.1, [D-03](../requirements/03-software-requirements-specification.md) v0.2, [D-04](../requirements/04-business-rules.md) v0.2, [D-05–D-09](../analysis/05-system-analysis.md) v0.1 analysis |
| Repository | docs/system-design; HEAD ec8e696a9e67a5add500f6d59df27248e3cad8f2 |
| Approval boundary | PostgreSQL target engine only approved (DEC-044); SQLite remains implemented. No other technology/provider/policy approval or implementation inferred |
| Authoring scope | Static observed/proposed inventory; no legal assessment, policy acceptance or runtime data inspection; no lead meeting, stakeholder response, test execution, deployment or formal acceptance claimed |

## Navigation

- [1. Inventory method and limits](#1-inventory-method-and-limits)
- [2. Category, purpose and storage register](#2-category-purpose-and-storage-register)
- [3. Steward, access and sensitivity register](#3-steward-access-and-sensitivity-register)
- [4. Lifecycle and rights dependencies](#4-lifecycle-and-rights-dependencies)
- [5. External recipients and processing questions](#5-external-recipients-and-processing-questions)
- [6. Data lifecycle and review packet](#6-data-lifecycle-and-review-packet)

## 1. Inventory method and limits

D-01 Sections 12/18/20 and Appendix B, all nine current migration files, account/trust/media/work/settlement code and D-03 DR/NFR-PRIV records support this static inventory. It does not inspect a deployed database, participant records, actual logs, provider consoles or credentials. No actual person/document/secret value is reproduced. Inventory of a field is not an approved need to retain it.

“Owner/steward” identifies the subject or operational role needing confirmation, not a legal determination or named assignment. All periods, legal processing grounds, deletion exceptions, cross-border arrangements and responsible privacy contact remain DEC-024/030. Current SQLite remains implemented; PostgreSQL is target engine only.

The current schema has 28 application tables plus migration metadata. The category inventory below deliberately groups fields/files/derived/browser information differently; **30 categories are not 30 tables**. Excluded/conditional domains remain visible so their real information is not forgotten or accidentally included in pilot processing.

## 2. Category, purpose and storage register

| ID / category | Observed or proposed information | Purpose requiring review | Current source / status |
|---|---|---|---|
| PI-01 — Account identity/contact | Name, email, phone, account/demo marker and creation/contact status | Access/account attribution | users; accounts.ts; 001/004 migrations |
| PI-02 — Authentication material | Password hash, session token hash/expiry, enabled external subject linkage | Authentication/session integrity; exclude from ordinary export | users, sessions, google_identities; 001/002 |
| PI-03 — Contact challenges | Destination, channel, hashed code, expiry/attempts; actual logger can expose code during development | Proof of contact; logging is not transport | contact_codes; messaging.ts; 004 |
| PI-04 — Business membership | User-business relationship and manager/cashier membership | Authority for specific business | businesses, memberships; 001 |
| PI-05 — Person assurance details | Legal name, DOB, masked/hashed SA-ID information, consent, decision/reason/reviewer | Current manual person verification; minimum target data undecided | verifications details; verification.ts; 004 |
| PI-06 — Pending identity documents | ID image, selfie, content metadata, file reference and fingerprints | Current pending manual evidence; target receipt conditional | verification_documents and private blobs; 004 |
| PI-07 — Business assurance/evidence | CIPC/trading representation, proof, manager reference, consent/outcome | Current registered business review; informal route unapproved | verifications, verification_documents, businesses; 004 |
| PI-08 — Creator profile | Handle, display name, bio, category, location/province, links and visibility | Owned professional identity / permitted public discovery | creator_profiles; 001/005; hub.ts |
| PI-09 — Service offer | Description, price/currency, deliverables/rights, publication and creator | Human-priced offer / discovery / booking input | services; 001/005 |
| PI-10 — Original assets | Original bytes, filename, size/hash, time, owner, project/version and booking/publication references | Private ownership, delivery/export and integrity | vault_assets and blob store; vault.ts; 001 |
| PI-11 — Public portfolio copies | Transformed image, title/caption, order, publication permission/time and source reference | Permissioned public sample distinct from original | portfolio_items and public copies; hub.ts; 001 |
| PI-12 — Creative publication reviews | Answers/private samples, optional AI analysis, reviewer/note/status and decision time | Current separate publication assessment; not identity quality certification | creator_reviews; 003; creator-review.mjs |
| PI-13 — Studio briefs/drafts | User input, optional business, AI/template content/source, approval/version/timestamps | Conditional editable content preparation | studio_drafts; 001; studio.ts |
| PI-14 — Search/recommendation input | Need/category/area, public candidate facts and reasons; results may be browser/derived | Relevant public discovery and explanations | matching.ts; browser results; optional AI adapter |
| PI-15 — Jobs/applications/invitations | Business poster, description/budget/rights/area, applicant note/quote/portfolio references and inviter | Existing conditional job/hiring flow | jobs, job_applications, job_invites; 005/007 |
| PI-16 — Booking agreement/history | Parties, mutable-source references, stored terms/status/doc, history and dates | Attributable work agreement; exact deliverable snapshot gap AUD-016 | bookings JSON and status; booking.ts/store.ts; 001 |
| PI-17 — Delivery and revisions | Private asset references, delivery versions, requested changes and approval history | Private work review and completion | bookings doc + vault_assets/files |
| PI-18 — Simulated financial projections | Simulated secured flag, fee/commission/payout calculations, CSV and derived totals | Labelled demonstration only; not genuine payment proof | booking doc + settlement.mjs derived reads |
| PI-19 — Target financial evidence | Sandbox attempt/event/reference/history; conditional external report/acknowledgement/refund | Proposed target records, not currently implemented ledger | NOT IMPLEMENTED as durable target financial lifecycle |
| PI-20 — Reviews and responses | Booking/reviewer/creator, rating/comment/reply and dates | Completed-work reputation | reviews; 005; reviews.ts |
| PI-21 — Profile/portfolio reports | Reporter/reported creator, reason/details, item/hash/evidence URL and resolution | Private moderation/copy reports | reports, portfolio_publication_blocks; 004/006 |
| PI-22 — Target disputes/refunds | Case/party/evidence/reviewer/reasons/appeal and refund decision/outcome | Required exception information; target process not implemented | NOT IMPLEMENTED booking-case lifecycle |
| PI-23 — Consent and terms | Terms version/time, publication permission, verification consent and withdrawal context | Evidence of scoped user agreement; no legal sufficiency claim | terms_acceptances; 009; portfolio/verifications fields |
| PI-24 — Roles/reviewer grants | Global roles, business memberships, configured reviewer IDs and domain-specific grants | Existing permission context; target allocation pending | users/memberships; config; instructor_grants |
| PI-25 — Operational logs/telemetry | Request/error/timing/possible identifiers; development code logging; target audit/monitoring | Operations/debugging; exact deployed collection unverified | http/config/messaging code; deployment logs NOT VERIFIED |
| PI-26 — Browser-local information | Landing audience preference, form/transient edits/results; proposed owner drafts/cache | Existing preference/transient state; offline durability not implemented | useAudience.ts and browser state; target local store unselected |
| PI-27 — Optional analytics | Eligible event/cohort/period and aggregates excluding demonstration data | Proposed pilot learning; definitions not implemented | DOCUMENTED ONLY target metrics |
| PI-28 — Backups/exports/copies | Database/file copies, exports and associated manifests/keys | Recovery and creator portability; full backup evidence absent | Vault JSON/simulated CSV exist; coordinated backup NOT VERIFIED |
| PI-29 — Excluded Academy records | Instructor/learner, course/content, enrolment/progress, submissions/grants/feedback | Existing learning context; Academy outside pilot | courses, lessons, instructor_grants, enrolments, lesson_progress, submissions; 008 |
| PI-30 — Campaign/cashier/mentor context | Existing in-memory attribution/redemption/bonus and assigned mentorship references | Not normal pilot scope; restart loss AUD-008 | campaigns/redemption.ts; booking/settlement hooks |

## 3. Steward, access and sensitivity register

Technical sensitivity labels aid review; they do not claim a statutory classification. No public-by-permission field authorises disclosure of private source evidence or another person's information.

| Inventory ID | Subject / accountable steward role to confirm | Permitted audience / access boundary | Review sensitivity | Decision dependencies |
|---|---|---|---|---|
| PI-01 | Subject / account steward to confirm | Owner and authorised account support only | Personal/contact | DEC-024/037 |
| PI-02 | Account/security steward to confirm | Authentication boundary; no public or generic support disclosure | Security-sensitive | DEC-024/037 |
| PI-03 | Subject / authentication steward | Proof process; no reusable secret in exports/logs | Security-sensitive/contact | DEC-010/024/037 |
| PI-04 | Business/subject; grant steward | Named business / approved grant administration | Personal/organisational | DEC-021/022/024/037 |
| PI-05 | Subject / privacy/assurance steward | Subject and case-authorised reviewer/service | Highly sensitive identity | DEC-003/004/024/030 |
| PI-06 | Subject / assurance steward | Strict case-purpose reviewer only | Highly sensitive identity/media | DEC-003/024/030 |
| PI-07 | Business/manager / assurance steward | Specific business reviewer; restricted evidence | Confidential business/personal | DEC-003/021/024/030 |
| PI-08 | Creator / profile steward | Owner edit; eligible public subset | Public-by-permission/personal | DEC-024/026/027 |
| PI-09 | Creator / service steward | Owner edit; eligible public offer | Commercial/public-by-permission | DEC-024/026/028/051 |
| PI-10 | Creator/rights subjects / storage steward | Owner and separately authorised recipient only | Private creative media; may contain personal data | DEC-007/020/024/031 |
| PI-11 | Creator/rights subjects / publication steward | Owner and eligible public viewer; moderation scoped | Public-by-permission/media | DEC-007/020/024/027 |
| PI-12 | Creator/reviewer / publication steward | Configured case reviewer and creator; samples private | Private media/review/personal | DEC-024/027/029/037 |
| PI-13 | Author/business / Studio steward | Owner or permitted business; provider only authorised minimum | Private business/creative text | DEC-008/024/029 |
| PI-14 | Requester/creators / discovery steward | Permitted requester/public results; limited provider input if enabled | Potential personal/business text | DEC-024/026/029 |
| PI-15 | Business/applicants / job steward | Named business/applicant/public subset per scope | Business/private application/personal | DEC-009/024/026 |
| PI-16 | Booking parties / work steward | Participating creator/requester-business; authorised case review | Confidential commercial/personal | DEC-014/016/024/028 |
| PI-17 | Parties / delivery steward | Booked creator and authorised requester; case purpose only | Private creative/commercial | DEC-015/020/024/028/050 |
| PI-18 | Parties / financial steward | Own permitted simulated view/export | Financial-like/personal; simulated | DEC-001/002/019/024 |
| PI-19 | Parties / financial steward to confirm | Purpose-limited parties/processing/reviewer | Sensitive financial evidence | DEC-001/002/018/019/024 |
| PI-20 | Reviewing party/creator / moderation steward | Eligible public output; owner/scoped moderator actions | Public-by-policy/reputation/personal | DEC-017/018/024/027 |
| PI-21 | Reporter/subject / moderation steward | Purpose-scoped reviewer; response audience to confirm | Private allegations/evidence/personal | DEC-024/027/037 |
| PI-22 | Parties / case/financial steward | Granted case purpose; no broad private access | Sensitive case/financial/personal | DEC-013/017/018/024/025 |
| PI-23 | Subject / privacy steward | Subject and approved purpose; no public secrets | Personal/provenance | DEC-024/027/030 |
| PI-24 | Subject/operator / grant steward | Approved grant administrator; subject relevant scope | Security-sensitive/personal | DEC-013/027/034/037 |
| PI-25 | Operator / privacy contact to confirm | Restricted approved support; redact sensitive content | Potential personal/security-sensitive | DEC-024/025/030/032 |
| PI-26 | User/device / Frontend/privacy steward | Same-owner eligible data only; shared-device cleanup | Potential personal/private draft | DEC-024/038/039/041 |
| PI-27 | Participants / analyst/privacy steward | Authorised aggregate audience; minimal identifiers | Potential personal/aggregate | DEC-006/023/024 |
| PI-28 | Subject/creator / recovery steward | Restricted owner or approved recovery operator | Same classification as source; potentially highly sensitive | DEC-024/025/030/031 |
| PI-29 | Learner/instructor / learning steward | Existing scoped learning roles; isolate from pilot | Personal/learning/private media | DEC-024/034/037 |
| PI-30 | Participants/business / domain steward | Existing scoped roles; no normal pilot fee authority | Personal/commercial/financial-like | DEC-002/024/034 |

## 4. Lifecycle and rights dependencies

| Category group | Collection/minimisation and integrity | Retention/deletion question | Access/correction/export/history question |
|---|---|---|---|
| PI-01–PI-04 accounts/proof/membership | Minimum account contact and attributable current authority; no raw secrets in public records | Challenge expiry, session revocation, closure and membership removal under DEC-024/037 | Subject scope; exclude password/session/code secrets; preserve justified change provenance |
| PI-05–PI-07 identity/business | External minimal outcome versus approved manual evidence; clarify retained DOB/masked/hash/detail necessity | Pending/abandoned/rejected/withdrawn/decided evidence and backups need specific triggers; no period invented | Restrict reviewer purpose; correct assurance outcome; retain only justified reference/provenance |
| PI-08–PI-12 profile/offer/media/review | Separate public subset and private original/sample; explicit consent and truthful identity/quality labels | Unpublish versus original deletion; derivative/CDN/cache and prior agreement references | Owner export, rights subjects and withdrawal; fingerprints prove byte match only |
| PI-13–PI-15 content/discovery/jobs | Optional scope and minimum AI-sharing; applicant/private draft access | Draft/input/provider retention and optional-job isolation | Human approval/version, permitted business scope and provenance |
| PI-16–PI-19 agreement/delivery/financial | Accepted terms and attributable event history; simulated/genuine/report distinction | Work/case/financial retention and closed accounts require approved policy, not mutable current offer data | Party access/export; corrections/amendments retain prior meaning; no secret/provider credentials |
| PI-20–PI-24 reviews/cases/consent/grants | Purpose-scoped reputation/evidence and granted authority | Withdrawn/report/dispute/grant revocation and retained reasons need policy | Response/appeal permissions and public visibility remain decisions; do not expose private evidence |
| PI-25 logs | Minimum redacted operational context; code logging is an identified risk, not recommended practice | Restrict retention/access and investigate actually deployed log collection | Separate support evidence from authoritative financial records; no private payload export by default |
| PI-26 local data | No general sensitive cache; approved owner drafts only | Logout/switch/expiry/eviction/update cleanup versus recoverability under DEC-024/039/041 | Same-owner recovery; disclose actual loss; never grant offline business authority |
| PI-27 analytics | Definitions/population/period, minimised identifiers and no fictional counts | Event/aggregate purpose and retention to confirm | Approved aggregate audience, correction of metric definitions; no real results asserted |
| PI-28 backups/exports | Protect equivalent sensitivity, keys and recovery manifest | Backup expiry and later deletion/revocation propagation | Subject export distinct from full backup; verify consistent restore before release |
| PI-29–PI-30 excluded contexts | Inventory existing information without approving pilot use | Isolation/retained legacy information and shared identity/media dependencies | Do not silently delete or include learning/campaign amounts in normal pilot credibility/earnings |

No approved period exists in this document. Existing source TTLs/deletion-on-decision behaviour are implementation evidence, not approved legal retention rules. Metadata, hashes and backups can still expose/reidentify people and require the same purpose review.

## 5. External recipients and processing questions

| Recipient/interface | AS-IS versus candidate | Information/purpose to verify | Required confirmation |
|---|---|---|---|
| Google auth | Configured identity-token validation exists | Minimum claims, subject linking and access proof; no contact/identity-quality equivalence | Processor/notice/region/account-linking policy DEC-024/030/037 |
| Gemini | Optional advisory drafting/matching/review-analysis adapters | User input/permitted samples/context, provider processing/retention and cost | DEC-008/024/029/030; approval does not permit arbitrary personal data sharing |
| Hosting/logs/storage | Vercel/Render/Docker declarations and local storage code; live environment unverified | Stored/transferred data, location, copies, administrators and logs | DEC-011/025/030/032; no hosting approval or deployed location inferred |
| SMS/email/WhatsApp/push | SMS/email logging only; operational provider unselected; optional channels conditional | Destination and minimum purpose content, delivery status, retries and consent | DEC-010/024/036/042; no delivery or universal support claim |
| Identity / payment sandbox | Target interfaces unselected | Minimal assurance/reference or non-live financial evidence; permitted error/reconciliation data | DEC-001/003/018/019/024/030; no live payment processing |

For every adopted recipient obtain actual processing purposes, fields, locations/subprocessors, access/security, retention/deletion/export/incident terms, cost approval and accountable contact. No agreement, legal basis or cross-border conclusion is fabricated.

## 6. Data lifecycle and review packet

DG-42 is a proposed category-lifecycle view, not an implemented TTL service or approved retention schedule.

```mermaid
flowchart LR
    C["Purpose-limited collection"] --> V["Validate subject / consent or approved authority"]
    V --> U["Scoped use and permitted recipient"]
    U --> R["Category review: retention / correction / export"]
    R --> K["Justified retained history or restricted archive"]
    R --> D["Approved deletion / anonymisation / withdrawal"]
    D --> P["Propagate to files, derivatives, local copies and processors"]
    P --> B["Backup expiry / restore restrictions reconciled"]
    B --> E["Record actual outcome or unresolved cleanup"]
    K --> R
```

Privacy/product/operator contacts must confirm purpose/minimum fields, periods/triggers/exceptions, subject/processor access and actual responsibility before real participant onboarding. Data Engineering reviews category/relationship consistency after engagement; Cloud evaluates backups/locations; Integration/Frontend/QA review actor, display/export and local-state outcomes.

This draft supports SD-08-009 inventory authoring and SD-08-010/011/013 requirements preparation. It does not complete SD-08-012 approved privacy-review responsibility or SD-08-014 joint lifecycle review. No POPIA certification, whole-account export capability, deletion success, processor approval or legal retention period is claimed.
