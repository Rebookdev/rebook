# Rebook pilot: product owner decisions

Decisions made by the product owner against the decision register in `docs/system-design/requirements/02-requirements-clarification.md`. Each entry records the outcome and the reason, so the team can build from it.

## Scope

| Decision | Outcome | Notes |
|---|---|---|
| DEC-009 Job posting | **Keep jobs** | Keep job posts, applications and invites as built. No new job features. Fix the exception paths, e.g. a hired creator cancels. |
| DEC-008 Studio AI | **Keep, with templates as fallback** | Per-user daily cap and a monthly spend cap on Gemini. Editable templates when AI is off. |
| DEC-007 Vault | **Keep Vault** | Core to creators owning their work, and deliveries depend on it. The work is backups and storage limits. |
| DEC-038 PWA | **Installable app** | Add to home screen and a cached app shell. Native apps stay out of scope. |
| DEC-039 Offline | **Minimal offline** | An offline screen, and text drafts that survive a refresh. No offline queuing or syncing of actions. Bookings, payments, ID checks and admin need a connection. |
| Academy | **Hidden for the pilot** | Remove from navigation and the landing page, keep the code and data. Revisit after Gate 2. |

## Who the pilot is for

| Decision | Outcome | Notes |
|---|---|---|
| DEC-026 Pilot area | **One township, by where the work happens** | A booking qualifies if the work is delivered in the pilot township. Creators from nearby can join if they serve it. Township to be named. |
| DEC-022 Individual clients | **Yes, a small group** | Phone verification required. Their bookings are reported separately from business bookings. |
| DEC-021 Informal businesses | **Allowed, with proof of trading** | Admin reviews other evidence, such as a photo of the premises with a reference or a trading permit. The badge reads "trading verified", not "registered company". |

## Money

| Decision | Outcome | Notes |
|---|---|---|
| DEC-001 Payment model | **Sandbox demo plus recording real payments** | Build a sandbox flow that demonstrates hold, release, refund and failure (BR-06). For real pilot jobs, people pay each other directly by cash or EFT. The client records the payment and the creator confirms receipt. |
| DEC-002 Commission | **No commission on real pilot jobs. The sandbox shows 5% + 5%** | Sandbox example for R1,000: the client pays R1,050, the creator gets R950 and the platform keeps R100. Store the commission rule used on each transaction. Replaces the current 10% from each side. |
| DEC-018 Refunds | **Admin decides full or partial refunds** | Refunds only come from a dispute or a cancellation, with the reason recorded. For direct payments, Rebook records the refund the creator made; it doesn't move money. |
| DEC-019 Earnings | **Completed work that both parties confirm was paid** | Labelled "self-reported, confirmed by both parties", never as bank-verified. Sandbox amounts are excluded from earnings and exports. |

## Booking rules

| Decision | Outcome | Notes |
|---|---|---|
| DEC-014 Response time | **24 hours** | A request expires after 24 hours, or sooner if the job date is closer. The client is told and can book someone else. |
| DEC-015 Review and revisions | **72 hours to review, 2 rounds of changes** | Reminder at 48 hours. After 72 hours of silence an admin follows up. Silence never approves the work or releases money. Extra rounds need a new agreement. |
| DEC-016 Cancellations and no-shows | **Free before acceptance, reason required after** | After acceptance, cancelling needs a reason. No-shows are reported and reviewed by an admin. A cancelled hired job reopens to the other applicants. |
| DEC-017 Disputes | **Admin decides on the evidence, with one appeal** | Either party opens a dispute and both add evidence. An admin decides (approve, partial refund, redo or cancel) and writes down the reason. One appeal to a second admin or a founder. |

## Trust and privacy

| Decision | Outcome | Notes |
|---|---|---|
| DEC-003 / DEC-004 ID checks | **Manual review, files deleted right after** | An admin reviews the ID and selfie. The files are deleted the moment a decision is made, and automatically after 7 days if nobody reviewed them. Only the outcome is kept. Creators need a verified ID before they can accept bookings. Free. |
| DEC-024 Data retention | **Delete on request, with clear rules** | Users can export and delete their account. Unreviewed ID files are kept for at most 7 days. Bookings and reviews are kept anonymised for records. Everything else is deleted 12 months after the pilot unless the user stays. To be checked against POPIA. |
| DEC-027 Portfolio review | **No review before publishing; report and takedown instead** | Creators publish directly, with consent. Anyone can report copied or inappropriate work and an admin can hide it. The reviewer queue stays off (`CREATOR_REVIEW_ENABLED=0`). |
| DEC-030 Privacy owner | **Product owner (Kananelo)** | Registers as information officer and signs off the privacy notice. |

## Operations

| Decision | Outcome | Notes |
|---|---|---|
| DEC-036 Notifications | **SMS for codes; email and in-app for updates** | SMS is used only for sign-up and sign-in codes, so phone-first sign-up (BR-01) works. Booking updates go by email where an address is given, plus an in-app notifications list. WhatsApp stays optional. |
| DEC-013 / DEC-005 Admin tools | **Core set of operations tools** | An admin can see every booking and its status, resolve disputes and record refunds, review ID and business checks, handle reports and takedowns, and suspend an account. No analytics screens. |
| DEC-037 Account recovery | **Code to phone or email, with an admin as backup** | Reset with a code sent to the verified phone or email. If both are lost, an admin verifies the person manually and updates their number. Only a founder can create admin accounts, and admins sign in with Google. |
| DEC-020 Media limits | **About 25 MB per file; video and audio samples as links** | Deliveries and Vault files up to about 25 MB. Portfolios show images, and video or audio samples are YouTube or SoundCloud links. Larger video deliveries go by a shared link recorded on the booking. |
| DEC-028 Booking agreement | **Save everything agreed when the creator accepts** | Locks the service description, exact deliverables, price, commission rule, currency, delivery date, usage rights, revision and cancellation terms, and the time of acceptance. Changes after acceptance need both parties to agree, and the history is kept. Applies to direct bookings and to jobs. |
| DEC-029 AI data | **Public information and what the user types** | Job descriptions, briefs the user writes, and public profile and portfolio text for matching. Never ID details, private Vault files, contact details or payment data. AI never sets prices or payouts. Users are told in the privacy notice. |
| DEC-006 / DEC-023 Pilot metrics | **Simple weekly numbers** | A weekly admin report of sign-ups, bookings made, completed, cancelled and disputed, repeat clients, and time to first booking. Demo data is excluded and no individual is tracked. |

## Budget (founders)

| Decision | Outcome | Notes |
|---|---|---|
| DEC-010 / DEC-011 Messaging and hosting | **Free tiers where possible, with a small SMS cap** | A monthly cap for SMS codes, about R500 as a starting point. Hosting spend is decided after the Cloud lead costs it out. The current `render.yaml` declares a paid plan and needs reviewing. |

## Handed to others

| Decision | Owner | Note from the product owner |
|---|---|---|
| DEC-025, DEC-034, DEC-035 | PM | Who is on call, the iteration calendar and owners, and who signs off technical decisions. |
| DEC-012 Repository visibility | PM / founders | The repo moved to the Rebookdev organisation and is currently public. |
| DEC-044 PostgreSQL | Technical leads | Revisit. The audit recommends keeping SQLite for a pilot this size, and no approver is recorded for the switch. |
| DEC-031–033, DEC-040–043, DEC-045–051 | Technical leads, Cloud and QA | Engineering choices for backups, environments, devices, offline behaviour, tooling, testing, the Git workflow and releases. Leads recommend and report back. DEC-041 and DEC-042 are mostly settled by the minimal-offline decision. Browser push is out for the pilot. |
