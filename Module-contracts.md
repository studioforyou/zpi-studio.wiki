# Module contracts

**Current module map:** use [Backend modules](Backend-modules) for working boundaries, table owners, and expected collaboration. The operations, events, and dependency allowlists on this page remain exploratory examples; define concrete contracts with each use case.

**Status: initial contract proposal for [#3](https://github.com/studioforyou/zpi-studio/issues/3), awaiting team approval in [#31](https://github.com/studioforyou/zpi-studio/issues/31).** Operation and event names below are examples for design review, not implemented Java signatures or agreed REST routes.

Read first: [Domain model and modules](Domain-model-and-modules). Examples: [Module workflows](Module-workflows).

## 1. How modules cooperate

A public module operation is a Java call within the same backend. A command changes state; a query returns a small result owned by the called module. A domain event describes a completed change. REST endpoints and their errors follow [API conventions](API-Convention) and the existing [API error catalogue](API-Error-codes).

Every command carries the authenticated actor context; the backend derives it from the session/token rather than trusting a caller-supplied account ID. The owning module checks access to the requested participant, staff member or record. Queries also check the caller's access. Cross-module internal calls preserve this context or use an explicitly authorized system-job context.

Contracts exchange IDs, values and immutable results. They do not expose persistence entities, repositories or lazy relationships. Cross-owner foreign keys can remain in PostgreSQL; Java references use IDs instead of another module's entity.

Required checks and updates use public operations in the same transaction. Notifications and other deferred effects happen after successful commit. An event is not a substitute for a required eligibility check or balance update.

## 2. Public operation catalogue

This is the initial list of public capabilities. Detailed fields and error names are agreed when the corresponding feature is implemented. Operations marked by their subject as later functionality are not required by the bootstrap issue.

| Owner | Commands | Queries |
| --- | --- | --- |
| `identity` | Invite/activate an account; authenticate/refresh/revoke a session; reset credentials; grant/revoke a role or override; change account status. | Current account access and permissions; account status. |
| `customer` | Create/update a participant; establish/end guardianship or a customer-staff assignment; change interests. | Participant summary; actor authority over participant; active relationship and permitted access scope. |
| `staff` | Update staff details/qualifications; set availability; request/decide leave or substitution. | Staff summary; qualification and working availability; substitution request state. |
| `offering` | Define/update/archive a service or product; publish a new price variant. | Service requirements; available products/variants; a product/variant snapshot and eligible service IDs. |
| `trainings` | Create/update a group and its membership; plan group/personal training through scheduling; update trainee card or permitted notes. | Group/member summary; training eligibility/rules; permitted trainee information. |
| `scheduling` | Create/move/cancel an occurrence; create a series/generate occurrences; manage rooms and assignment; apply a substitution. | Timetable; occurrence snapshot; bookable occurrence locked for a transaction; resource availability. |
| `booking` | Book/cancel a place; join/leave/promote a waitlist; mark/correct attendance; confirm/dispute/resolve/finalize a personal session; coordinate cancellation or participant-affecting edits of an occurrence; create automatic group reservations. | Participant reservations; available-place counts; event participants; cancellation preview and participation/settlement state. |
| `membership` | Assign/activate/extend/suspend a pass; allocate/consume/release an entry; adjust a balance with a reason; define/grant/use/release/expire make-up credits. | Participant entitlements/balance/history; eligibility and settlement/make-up consequences for a supplied context. |
| `documents` | Publish a document version; accept/revoke an acceptance or consent. | Required missing acceptances; allowed consented uses; published document versions. |
| `communication` | Send a message/announcement; register/revoke a device token; set preferences; schedule/create/deliver/retry a notification; mark a message/notification read. | Authorized conversations/messages; notification inbox, preferences and delivery history. |
| `payments` | Create an order; register manual payment; initiate/confirm a provider payment and deduplicate its callback. | Order/payment status; payment summaries for authorized reporting. |
| `reporting` | None required for report queries. | Counts, attendance, revenue and resource/staff utilization, through source-module read contracts. |
| `integrations` | Issue/revoke a private calendar feed token. | Authorized calendar feed assembled from scheduling and participation contracts. |
| `configuration` | Update studio settings; define/version a scoped booking policy. | Studio settings; applicable policy for supplied service/group/occurrence IDs and time. |
| `files` | Register/upload/finalize/archive a stored file through the storage adapter. | File metadata; authorized access handle after the owning business module authorizes its use. |
| `audit` | Append a permitted change record. | Authorized audit history. |
| `system` / `shared` | Technical operations / common technical contracts only. | Existing health/ping and API conventions as appropriate. |

## 3. Initial contracts for the first workflows

### Plan a training occurrence

`trainings.planTraining(kind, serviceTypeId, groupId?, participantId?, time, staffIds, resourceRequests, actor)` validates the relevant group/personal rules and calls `scheduling.createOccurrence`. Scheduling owns the dated occurrence, assigned staff and resources. The result contains the occurrence ID and its time/version, not a scheduling entity.

Scheduling rejects invalid times, unavailable/unsuitable staff, resource conflicts and invalid capacities. Staff and resource checks must remain safe under competing edits. Creating a personal occurrence does not silently create a participant reservation: if the use case promises both, `booking` coordinates planning and booking in one transaction.

### Book a place

`booking.bookPlace(participantId, occurrenceId, fundingChoice, requestKey, actor)` returns a reservation ID, state and funding summary, or a business rejection.

It uses:

- `customer` for participant access and status, and `documents` for required acceptances.
- `scheduling.lockBookableOccurrence(occurrenceId)` for the current time, kind, service/group IDs, capacity and version while holding the occurrence lock until the outer transaction ends.
- `trainings` for applicable group/personal participation rules.
- `configuration` for the effective policy and its reference/deadline.
- `membership.allocateEntitlement(participantId, reservationId, serviceId, occurrenceTime, fundingChoice, requestKey)` for an entry or make-up credit.

Booking counts its own active reservations while holding the scheduling lock, then inserts/flushes the reservation inside the uncommitted transaction before membership writes ledger or credit references to its ID. It fills the funding references from the allocation result before commit. V2 foreign keys require the reservation row to exist even within a shared transaction. Scheduling never queries `reservation` to compute capacity. Competing bookings and occurrence edits must use compatible locks; a check followed by an unguarded insert is insufficient.

Reservation, entitlement change and ledger/credit record commit or roll back together. The request key and owner-side checks make a retry return the original result or reject a duplicate without spending again. Expected rejection categories include forbidden access, inactive participant, missing acceptance, cancelled/full occurrence, duplicate booking and unsuitable/expired/exhausted entitlement. These are review categories, not new published API error codes.

### Preview and confirm cancellation

`booking.previewCancellation(reservationId, actor)` returns the cancellation deadline, current reservation version, the exact proposed consequences for entries/credits, and a preview token identifying that proposed outcome for this actor/reservation. This supports [#95](https://github.com/studioforyou/zpi-studio/issues/95), which requires the user to see consequences before confirmation. Token storage/encoding is an implementation detail.

`booking.cancelReservation(reservationId, expectedVersion, previewToken, requestKey, actor)` rechecks the current state, time and rules, compares the recomputed consequences with the approved preview, then calls the appropriate membership settlement operation and commits both changes together. If consequences changed after the preview, require a fresh preview/confirmation rather than applying a newly punitive result silently. Reservation version alone is insufficient: crossing the cancellation deadline need not change that version.

Membership receives reservation IDs and explicit settlement context through membership-owned contract types. It does not import booking entities or events. Whether a timely/late cancellation returns an entry, grants a credit or forfeits an entry is a team policy decision; the contract must not grant both a return and a make-up credit by assumption.

### Cancel an occurrence as the studio

`booking.cancelOccurrence(occurrenceId, reason, requestKey, actor)` is the proposed coordinator for cancellation with participation consequences. It calls scheduling's cancellation operation, cancels affected booking-owned reservations and applies membership consequences in one transaction. A failure rolls back the whole operation.

Scheduling still owns the event status. Its internal/public state-changing operation is used through the coordinator for an occurrence with participants. Automatic minimum-participant cancellation is also coordinated in booking because booking owns participation counts. Scheduling does not call back into booking.

This is the proposed atomic behaviour for the initial design. If batch size later requires deferred settlement, the team must explicitly redesign the pending state, recovery and user-visible guarantees before implementation.

The same dependency direction applies to moving an occurrence or reducing capacity when reservations exist: booking coordinates its participant/entitlement checks and scheduling's state change. Scheduling cannot read booking counts. A reduction below the active reservation count must be rejected or handled by an explicit agreed process. Effects of a new date on entitlement validity and stored cancellation terms must be designed before enabling the edit; direct scheduling edits must not bypass these checks.

Cross-module commands use a consistent locking order: occurrence, affected reservations, then entitlement records, with stable ordering within a batch. Owners must not introduce a reverse lock order through a callback.

### Confirm or dispute a personal session

`booking.confirmPersonalSession`, `raiseTrainingDispute`, `resolveTrainingDispute` and `finalizePersonalSettlement` change booking-owned confirmation, dispute and settlement records. They use scheduling/training context and actor authority, then call membership for any final accounting change in the same transaction.

Results report the confirmation/settlement state and applicable dispute deadline. Rejections include an unrelated trainer/participant, wrong training kind, invalid transition, expired dispute window and duplicate/open dispute. The window is read from configuration; the precise start and effect of early client confirmation require team agreement.

## 4. Proposed dependency direction

An arrow `A -> B` means **A imports/calls B's public contract, or consumes B's published event type**. It does not mean a REST request or a database foreign key. Implement only the edges a feature actually needs, using named interfaces where useful.

Common technical dependencies are permitted on public `shared`, `identity` and `audit` contracts where needed. `identity` and `audit` are low-level: identity may use shared/audit, audit may use shared, and shared depends on no application module. They do not read business modules.

| Module | Additional permitted dependencies |
| --- | --- |
| `configuration`, `files`, `offering`, `system` | None. |
| `staff` | `offering`, `files` |
| `customer` | `staff`, `offering` |
| `documents` | `customer`, `offering`, `files` |
| `scheduling` | `staff`, `offering`, `configuration` |
| `trainings` | `customer`, `staff`, `offering`, `documents`, `scheduling` |
| `membership` | `customer`, `offering` |
| `booking` | `customer`, `trainings`, `scheduling`, `membership`, `documents`, `configuration` |
| `payments` | `customer`, `offering`, `membership` |
| `communication` | `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `documents`, `payments`, `files`, `configuration` |
| `reporting` | `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `payments` |
| `integrations` | `customer`, `staff`, `scheduling`, `booking` |

All other module dependencies are forbidden in this proposal. In particular:

- `membership` does not depend on booking, even though its ledger contains a reservation ID.
- `offering` stores a make-up policy ID without calling membership; membership can read the offer and resolve its own policy. A foreign key can reject an invalid ID.
- `configuration` stores scoped IDs without importing/calling the corresponding domain modules.
- `staff` owns substitution requests; scheduling coordinates changes to event assignments through staff's public operations.
- `trainings` does not call booking for group auto-enrolment; booking reacts to training changes and requests eligible members.
- Business producers do not call communication/reporting/integrations. Those consumers depend on the producers' public events/read APIs.
- `shared` contains no business repository, service locator or universal domain model.

## 5. Published and consumed events

The following is a proposed public event catalogue. A module with no required downstream consumer does not need an event merely for symmetry. Audit is recorded through its public append operation when the business transaction needs an audit record.

| Publisher | Candidate events | Consumers and purpose |
| --- | --- | --- |
| `identity` | `AccountActivated`, `AccountStatusChanged`, `PermissionsChanged` | `customer`/`staff` for any necessary profile-access reaction; `communication` for account messages; `reporting` for account metrics. |
| `customer` | `ParticipantCreated`, `ParticipantProfileChanged`, `CustomerStaffAssignmentChanged` | `trainings` for relationship-sensitive views/rules; `communication` for permitted recipient context; `reporting` for customer metrics. |
| `staff` | `StaffAvailabilityChanged`, `StaffTimeOffChanged`, `SubstitutionRequestChanged` | `scheduling` for review/reconciliation of affected assignments; `communication` for decision messages; `reporting` for staff context. |
| `offering` | `ServiceChanged`, `PassProductChanged` | `communication`/`reporting` may use updated public context where needed; no existing purchased terms are silently overwritten. |
| `trainings` | `TrainingGroupChanged`, `GroupMembershipChanged` | `booking` for recoverable automatic group reservations; `communication` for group recipients; `reporting` for group context. |
| `scheduling` | `OccurrenceCreated`, `OccurrenceRescheduled`, `OccurrenceCancelled` | `booking` for planned auto-booking or reconciliation; `communication` for reminders/changes; `reporting`/`integrations` for views. Required cancellation settlement already runs in the coordinator, not in a deferred listener. |
| `booking` | `ReservationCreated`, `ReservationCancelled`, `WaitlistPlaceGranted`, `AttendanceChanged`, `PersonalSessionConfirmed`, `TrainingDisputeResolved` | `communication` for user messages; `reporting` for participation metrics; `integrations` for personal calendar changes. Required pass accounting already completes in the originating transaction. |
| `membership` | `PassAssigned`, `PassActivated`, `PassBalanceChanged`, `MakeupCreditChanged` | `communication` for pass messages; `reporting` for entitlement summaries; `booking` only for later explicitly designed entitlement-change reactions. |
| `documents` | `DocumentVersionPublished`, `AcceptanceChanged` | `communication` for required reacceptance; `trainings`/`booking` for later eligibility rechecks if required. |
| `payments` | `OrderPaid`, `PaymentFailed` | `communication` for payment status; `reporting` for revenue. Pass activation uses membership's public command in the payment-confirmation transaction. |
| `configuration` | `StudioSettingsChanged`, `BookingPolicyChanged` | `scheduling`/`booking` for future rule evaluation and cache invalidation; `communication` where studio context changes. |
| `files`, `audit`, `reporting`, `integrations`, `communication` | No public business event required by these first workflows. | Add a specific event only when a feature needs an identified consumer. |

Events carry the fact ID, occurrence time, relevant business IDs, correlation/request ID and any required source version. Event payloads contain the minimum necessary context; they do not include credentials or health-note content. Consumers query an authorized public projection if they need more information.

Deferred handlers must tolerate duplicate delivery, avoid applying older state over newer changes, and be recoverable after restart. A notification uses a stable deduplication key. External delivery happens after commit, so a push failure does not undo a reservation. Persistent publication, retry jobs and failure monitoring are implementation work, not capabilities already provided by #26. No external message broker is required by this proposal.

## 6. Contract review checklist

For each implemented operation, agree the owner, caller, actor authority, input/result, expected rejection, state transitions, transaction boundary and retry behaviour. For each event, agree its publisher, consumer, timing and recovery behaviour.

Check the allowed-dependency graph against Spring Modulith, review that persistence touches only owned tables, and cover the feature's concurrency/failure cases with integration tests. The catalogue is refined with features while keeping approved boundaries and existing public behaviour explicit.
