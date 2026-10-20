# Module workflows

**Current module map:** use [Backend modules](Backend-modules) for working boundaries, table owners, and expected collaboration. These workflows remain supporting proposals; refine their detailed behavior and contracts with the corresponding use cases.

**Status: initial workflow proposal for [#3](https://github.com/studioforyou/zpi-studio/issues/3), awaiting team approval in [#31](https://github.com/studioforyou/zpi-studio/issues/31).** These flows specify intended responsibilities and guarantees, not completed functionality.

Read first: [Domain model and modules](Domain-model-and-modules) and [Module contracts](Module-contracts).

## 1. Communication overview

The diagram shows the core public-call dependencies. An arrow means the source module calls the target's public API. Technical support dependencies and later-feature modules are omitted for readability; the complete permitted list is in [Module contracts](Module-contracts).

```mermaid
flowchart TD
    B["Booking: participation and settlement workflows"] --> T["Trainings: group and personal rules"]
    B --> S["Scheduling: occurrences and resources"]
    B --> M["Membership: passes and credits"]
    B --> C["Customer: participants and access"]
    B --> D["Documents: required acceptances"]
    B --> F["Configuration: studio and booking policies"]
    T --> S
    T --> C
    T --> D
    T --> ST["Staff: qualifications and availability"]
    T --> O["Offering: services and products"]
    S --> ST
    S --> O
    S --> F
    M --> C
    M --> O
```

Communication receives completed-change events and uses public queries to prepare notifications. Reporting and integrations also obtain data through owner contracts. They do not get direct access to the producers' repositories. A diagram arrow is not a database foreign key.

## 2. Create group or personal training

**Coordinator:** trainings for planning the training; scheduling for storing and protecting the dated occurrence.

1. The authorized trainer/admin chooses a service, training kind, time, trainer and room/resources. A fixed group can be supplied for a group occurrence.
2. Trainings validates its group/personal rules and obtains the required offering, customer or staff information through public contracts.
3. Trainings calls scheduling. Scheduling validates the interval, staff suitability/availability and resource capacity, then stores the occurrence with its staff/resource assignments in one transaction.
4. The result is one occurrence ID. Both group and personal sessions use `schedule_event`; the type does not introduce a second time model.
5. After commit, an occurrence-created event can trigger notification preparation or automatic group reservations. A group membership does not itself guarantee that a dated place has already been reserved.

For a recurring series, scheduling owns the local-time recurrence rule and stable occurrence identity. It must handle retries without generating the same occurrence twice. Studio time zone is configuration; stored occurrence timestamps are UTC-aware. An individual moved occurrence keeps its original series-occurrence identity.

Room overlap, staff clashes, an inactive group/service or an invalid capacity reject planning. Competing assignments must use appropriate resource/staff locking, not only a prior availability query. In V2, `event_resource.units_used = NULL` means the whole resource is occupied.

If creating personal training promises an immediate participant reservation, booking is the outer coordinator: it calls `trainings.planTraining`, then its booking workflow, in one transaction. Failure to obtain an entitlement/place also rolls back creation of that personal occurrence.

Moving or reducing the capacity of an already-booked occurrence needs a booking-coordinated workflow. Booking checks its own reservations and participant entitlements, while scheduling changes the event through its public API in the same transaction. A capacity reduction must not leave more active reservations than available places. The team must agree how a new date affects pass eligibility and cancellation terms before implementing that edit.

## 3. Book a participant onto an occurrence

**Coordinator:** booking. The account making the request may act for itself or an authorized participant such as a child.

```mermaid
sequenceDiagram
    participant U as Mobile or web client
    participant B as Booking
    participant C as Customer and Documents
    participant S as Scheduling
    participant T as Trainings and Configuration
    participant M as Membership
    participant N as Communication
    U->>B: Book participant with request key
    Note over B,M: One database transaction
    B->>C: Check authority, status and required acceptances
    C-->>B: Allowed or rejection
    B->>S: Lock and read bookable occurrence
    S-->>B: Time, kind, capacity, service and group IDs
    B->>T: Check training rules and effective policy
    T-->>B: Eligibility and cancellation terms
    Note over B: Count own active reservations under occurrence lock
    Note over B: Insert and flush reservation in uncommitted transaction
    B->>M: Allocate selected entitlement for reservation ID
    M-->>B: Entry or credit allocation result
    Note over B,M: Fill funding references and commit all changes together
    B-->>U: Confirm reservation
    B--)N: ReservationCreated after commit
    N->>N: Prepare and deliver notification with retries
```

Booking owns the place count and reservation rows. Scheduling provides the locking/time/capacity contract without reading those rows. Membership owns the pass/credit eligibility check and accounting writes. The reservation records its applicable policy and free-cancellation deadline.

The transaction rolls back if any required step fails. The reservation must be inserted before ledger/credit records reference it because V2 uses immediate foreign keys; inserting it inside the transaction does not expose a partly completed booking to other requests. Two clients competing for the final place must not both succeed. A concurrent event cancellation, pass allocation or duplicate request must not leave a confirmed reservation without its required entitlement. Pass ledger/balance and make-up use are updated through membership's API in the same transaction.

An attendance state such as absent is separate from cancelling the reservation. Marking absence does not silently mean the participant withdrew before the deadline.

## 4. Cancel a participant's reservation

**Coordinator:** booking. Related story: [#95](https://github.com/studioforyou/zpi-studio/issues/95).

1. The client requests a cancellation preview. Booking checks access and combines the stored reservation deadline with the relevant membership consequences, returning a preview token that identifies the proposed outcome.
2. The user sees whether an entry returns, is forfeited, or a make-up credit is granted, as defined by the agreed policy, and confirms that outcome.
3. The confirmation carries that preview token. Booking starts the command transaction, uses the same occurrence-first locking order as booking, checks the reservation version and compares the recomputed time-sensitive result with the approved preview.
4. Booking cancels its reservation and calls membership to apply the agreed consequence. Both commit together. A stale preview that changes the user's consequence requires a new preview/confirmation.
5. After commit, communication receives the cancellation fact. A recoverable booking-owned job can offer the place to the next eligible waitlisted participant, using the same booking and funding checks as a normal booking.

Waitlist promotion is not an unguarded insert. Queue order follows creation time and ID. Repeated processing must not create multiple active reservations or spend more than one entitlement. If a queued person is no longer eligible, their outcome and the next candidate handling need an explicit rule.

For studio cancellation, use `booking.cancelOccurrence`: lock the occurrence, call scheduling to cancel it, cancel affected reservations, and apply membership consequences in one transaction. Scheduling continues to own the event status; booking owns the participation workflow. Notifications follow successful commit. The chosen initial guarantee is atomic cancellation and settlement, rather than settlement deferred to an unspecified event handler.

## 5. Use a make-up credit

**Coordinator:** booking; **owner of the credit:** membership. Related stories: [#72](https://github.com/studioforyou/zpi-studio/issues/72), [#84](https://github.com/studioforyou/zpi-studio/issues/84), [#96](https://github.com/studioforyou/zpi-studio/issues/96).

1. Booking obtains the current occurrence and supplies its service/time, participant and selected credit to membership.
2. Membership checks ownership, available status, service eligibility and expiry against the agreed basis: booking date or event date.
3. The credit use and target reservation are stored in the same transaction. A retry or competing request cannot spend an already-used credit again.
4. If that reservation is later cancelled, membership applies the explicitly agreed return/forfeit rule. A second cancellation must not create an endless chain of new credits by accident.

Granting a make-up credit and returning a normal pass entry are distinct outcomes. The team must specify the appropriate one, including studio cancellations. V2 provides unique source/use reservation references; implementation still has to guard the full state transition.

## 6. Confirm and settle a personal session

**Coordinator:** booking for the participant's confirmation/dispute; **training context:** trainings; **time and assigned trainer:** scheduling.

1. The assigned trainer records the session's occurrence/attendance through booking's public operation. Access is checked against the current event assignment and participant relationship where required.
2. Booking records trainer/client confirmations and the configured dispute deadline. The schema provides a configurable window in studio settings, with a current default of 24 hours.
3. During the permitted window, the participant or authorized guardian can raise a dispute. Booking owns `training_dispute` and the reservation's settlement state.
4. On the agreed finalization condition, booking applies membership settlement and records its final state in the same transaction. A retry cannot charge the session again.
5. An admin resolves a dispute through booking, with an explicit outcome/reason and any corresponding membership correction. Communication informs the affected people after commit.

The team must agree when the window starts, whether early client confirmation ends it, and the accounting consequence of each resolution. Those choices are not implied by a Java inheritance decision. Personal coaching notes and health information remain in trainings; they are not copied into settlement events or notifications.

## 7. Notify, audit and report

**Communication** owns message/inbox/delivery records, templates, recipient preferences and FCM tokens. It receives successful business facts, obtains necessary recipient/context summaries through public APIs, and stores a notification with a stable deduplication key. Actual sends and retries happen after the business transaction. Restart recovery and duplicate processing must be implemented before relying on deferred delivery. A push provider failure does not cancel an already-confirmed booking.

**Audit** receives a small permitted change record through its append API when a critical operation needs one. The operation and required audit record can share a transaction. Logs contain actor, action, record ID and permitted changes, not credentials or raw health content.

**Reporting** queries summaries from customer, scheduling, booking, membership and other relevant owners. It does not join their tables directly. Future performance needs can justify owned projections with a documented refresh/consistency policy.

**Integrations** obtains timetable and participant-reservation data through the public contracts and owns the calendar feed token. V2's calendar model is a private one-way feed; a full two-way calendar integration requires a separate decision.

## 8. Checks when turning this design into code

For each implemented workflow, test its business invariants, authorization and transaction/failure behaviour. In particular, cover competing final-place bookings, repeated commands, ledger/credit double use, event cancellation versus booking, stale cancellation previews, and repeat personal settlement where the feature exists.

Retain the architecture check from #26 and extend it with the approved module dependencies. Add only the relevant contracts and packages for the feature being delivered. [Module contracts](Module-contracts) specifies direction; [Domain model and modules](Domain-model-and-modules) records ownership and open decisions.
