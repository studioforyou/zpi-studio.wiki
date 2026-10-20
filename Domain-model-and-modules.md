# Domain model and modules

**Current module map:** start with [Backend modules](Backend-modules) for the working responsibilities, table owners, and expected collaboration. This page remains supporting design exploration; its detailed proposals do not define approved implementation contracts.

**Status: initial design proposal for [#3](https://github.com/studioforyou/zpi-studio/issues/3), awaiting team approval in [#31](https://github.com/studioforyou/zpi-studio/issues/31).** Publishing this page makes the proposal available for review; it does not record team approval or completed backend implementation.

Read next: [Module contracts](Module-contracts) and [Module workflows](Module-workflows).

## 1. Starting point

The application has one deployable Spring Boot backend using Spring Modulith and one PostgreSQL database. Flutter and React use its REST API. These technology choices are recorded in [Architecture decisions](ADR-Decisions).

This proposal uses the [V2 database model at the source baseline](https://github.com/studioforyou/zpi-studio/blob/dc02250d1866a39a97826952498edce2eff1d653/backend/src/main/resources/db/migration/V2__domain_model.sql), the database diagram discussed by the team, and the feature backlog. The baseline contains 67 tables. Existing owner labels are a starting point for review.

The agreed direction from the module discussion is:

- Each module accesses its own tables through its own persistence code.
- Modules cooperate through public operations and explicit events.
- Group and personal training belong to one training module, with common concepts and rules specific to each kind.

The exact boundaries, contracts and dependency lists below are proposed for team approval. Logical area names are not a requirement to create every Java package immediately. Backend boundaries may differ from mobile and web feature folders.

The scope of [#26](https://github.com/studioforyou/zpi-studio/issues/26) is the technical Spring Modulith foundation and architecture verification. That skeleton uses the technical areas `configuration`, `shared` and `system`; this page describes the business design to build on that foundation.

## 2. Shared vocabulary

| Term | Meaning in this project |
| --- | --- |
| Account | A login identity, credentials, status, roles and permissions. |
| Participant / customer profile | The person receiving a service. A child can be a participant without having a login account. |
| Staff profile | A trainer, instructor, receptionist or administrator's business profile, separate from the account. |
| Service type | An offered kind of service, such as beginner group classes or personal training. It has no specific calendar time. |
| Training group | A continuing group and its membership, potentially attending many occurrences. |
| Training occurrence / unit | One concrete group or personal session. Its common time and resource representation is `schedule_event`. |
| Recurrence series | The rule generating dated occurrences, using studio-local time. An occurrence can be changed individually. |
| Reservation | A participant's place in one occurrence. Cancellation, attendance and personal-session confirmation are distinct facts. |
| Pass product / variant | An offer and its price, entry count and validity options. |
| Customer pass | Entitlement assigned to a specific participant, with its own validity and balance. |
| Make-up credit | A separately tracked right to make up a class, with its source, expiry and use. |
| Command | A request to change something, such as `bookPlace`. It can succeed or be rejected. |
| Query | A request for information, such as `getPassBalance`. It does not change business state. |
| Event | A fact that has already happened, such as `ReservationCreated`. |
| Aggregate | Objects and rules an owner keeps consistent together, such as a pass balance and its ledger changes. It need not be one table or one Java class. |

## 3. Proposed module catalogue

The first columns name responsibility boundaries. The last column identifies the main objects whose rules belong together. It is an initial aggregate design, not a final JPA class model.

| Module | Responsibility | Main objects and rules kept together |
| --- | --- | --- |
| `identity` | Login, invitations, account state, roles and permissions. | Account access and credentials; roles and permission assignments. |
| `customer` | Participants, children and guardians, trainer relationships and interests. | Participant profile; guardianship; active customer-staff relationship and its history. |
| `staff` | Staff profiles, qualifications, working availability, leave and substitution requests. | Staff profile; availability and leave; substitution request lifecycle. |
| `offering` | Service catalogue, pass products, price variants and service eligibility definitions. | Service type; product and its variants and eligible services. |
| `trainings` | Shared training rules, fixed groups and membership, personal coaching records. | Training group and members; trainee card; restricted health and trainer notes. |
| `scheduling` | Dated events, recurrence, rooms, staff assignments and time/resource conflicts. | Occurrence with assigned staff/resources; series; resource capacity. |
| `booking` | Participation, waitlists, cancellation, attendance, personal confirmation and disputes. Coordinates booking-related workflows. | Reservation; waitlist position/promotion; training dispute. |
| `membership` | Customer passes, entry accounting, suspensions, make-up rules and credits. | Pass balance with ledger; make-up credit and its lifecycle. |
| `documents` | Versioned documents, required acceptances and consents. | Document and published versions; participant acceptance/revocation. |
| `communication` | Conversations, announcements, notification preferences and delivery. | Conversation and membership; message; notification and delivery attempts. |
| `payments` | Orders, payment attempts and payment confirmation. Payment-provider integration is a later feature decision. | Order and its lines; payment attempt; deduplicated provider callback. |
| `reporting` | Read-only business summaries assembled through owner contracts. | Report query/result; no dedicated table in V2. |
| `integrations` | External calendar subscriptions and future external adapters. | Private calendar feed and its access token. |
| `configuration` | Studio settings and scoped booking/cancellation policy definitions. | Studio configuration; versioned booking policy. Domain modules apply these policies. |
| `files` | File metadata and access to stored contents in Cloud Storage. | Stored file metadata; the requesting business module controls who may access its attachment. |
| `audit` | A common append-only record of who changed what, when and why. | Audit entry; no raw health notes in its contents. |

`shared` contains narrowly reusable technical contracts, such as common API error types. `system` contains technical operations such as the existing ping endpoint. Neither is an owner of the business tables below.

### Training, scheduling, booking and passes

One `trainings` module covers group and personal training. The common training concept includes the service, participants' requirements and group/personal rules. This does **not** settle Java inheritance, database inheritance, or the final class hierarchy. The team can choose a shared object with special details or another simple representation during implementation.

The boundaries are:

- `trainings`: what training means, fixed groups and personal coaching information.
- `scheduling`: when and where a unit happens and who runs it.
- `booking`: who attends that unit, their participation state and confirmation/dispute.
- `membership`: which entitlement pays for it and how entries/credits change.

Both training kinds already share `schedule_event` and `reservation` in V2. A unified module does not require another duplicate session table. A fixed-group membership is not a reservation; `booking` coordinates creating future reservations for eligible group members.

## 4. Complete proposed ownership map

Each table appears exactly once. Names in the first column are the proposed logical owners. Counts include tables representing future features, not a promise to implement all of them in the current sprint.

| Owner | Count | Tables |
| --- | ---: | --- |
| `configuration` | 2 | `studio`, `booking_policy` |
| `files` | 1 | `stored_file` |
| `identity` | 10 | `account`, `identity_link`, `local_credential`, `account_invitation`, `role`, `permission`, `role_permission`, `account_role`, `account_permission_override`, `account_status_change` |
| `audit` | 1 | `audit_log` |
| `customer` | 4 | `customer_profile`, `guardianship`, `staff_assignment`, `customer_interest` |
| `staff` | 6 | `staff_profile`, `staff_qualification`, `trainer_availability`, `staff_time_off`, `substitution_request`, `staff_rate` |
| `offering` | 4 | `service_type`, `pass_product`, `pass_product_variant`, `pass_product_service` |
| `trainings` | 5 | `training_group`, `group_membership`, `trainee_card`, `health_note`, `trainer_note` |
| `scheduling` | 6 | `resource`, `service_type_resource`, `recurrence_series`, `schedule_event`, `event_staff`, `event_resource` |
| `payments` | 4 | `customer_order`, `order_item`, `payment`, `payment_webhook_event` |
| `membership` | 5 | `makeup_policy`, `customer_pass`, `pass_suspension`, `makeup_credit`, `pass_ledger` |
| `booking` | 3 | `reservation`, `waitlist_entry`, `training_dispute` |
| `documents` | 4 | `document`, `document_version`, `document_service_requirement`, `document_acceptance` |
| `communication` | 11 | `conversation`, `conversation_participant`, `message`, `message_attachment`, `announcement`, `notification_type`, `notification_template`, `notification_preference`, `notification`, `notification_delivery`, `device_token` |
| `integrations` | 1 | `calendar_feed` |
| **Total** | **67** | `reporting`, `shared` and `system` have no dedicated business tables in V2. |

The only owner-label consolidation relative to V2 is `group_training` + `personal_training` into `trainings`. It is a proposal at the application boundary level; it does not edit the applied migration. All future database changes follow [Database instructions](Database-instructions).

An existing foreign key remains a database consistency check. It does not grant another module permission to import the owner's entity, access its repository or join its tables. Reporting also uses public read contracts; a future reporting projection would need its own explicit ownership.

## 5. Internal shape and Spring Modulith

A module exposes a small set of commands, queries, value/result types and events. Inside it are application services coordinating work, business objects/rules, and persistence or external-service adapters. These are components within the module, not separate deployable services.

Public module contracts are Java calls inside the backend. REST endpoints are the contract with Flutter and React; they are described by the existing [API conventions](API-Convention). Database entities are not either public contract.

When translating approved boundaries into code:

1. Add the packages needed by the next feature under the application base package.
2. Expose only the intended API, using the module base package or named interfaces; keep persistence and implementation internal.
3. Declare allowed dependencies and extend the architecture test from #26.
4. Test owner rules and the cross-module workflows being implemented.

The Modulith dependency test checks Java boundaries and cycles. Persistence ownership also needs repository/query review and appropriate integration tests. One shared database does not enforce those application rules automatically.

## 6. Decisions still required

| Topic | Review position |
| --- | --- |
| Module granularity | Approve the catalogue and ownership map, including whether some small areas should share a module. |
| Training representation | Approve one training boundary for both kinds; leave inheritance/class mapping to implementation. |
| Booking policies | Keep storage in `configuration` for this proposal. It takes IDs/context and must not call back into training or scheduling. Revisit ownership only explicitly. |
| Pass accounting | Define when an entry is held, consumed, returned, forfeited or exchanged for a make-up credit; define pass selection and activation. |
| Policy snapshots | V2 stores the reservation cancellation deadline and some purchased-pass values. Full historical service/make-up rules are not completely snapshotted; decide the required persistence before relying on it. |
| Personal confirmation | Agree the dispute-window start, effect of client confirmation, final settlement and admin resolution. `studio.pt_dispute_window_hours` is configurable. |
| Changes to booked occurrences | Agree how moving a session affects existing entitlements and cancellation deadlines, and how capacity changes account for existing reservations. |
| Automatic rules | Agree cancellation and make-up consequences, auto-booking horizon and minimum-participant behaviour before their features. |
| Later features | Confirm scope of online payments, calendar integration and staff rates. `staff_rate` is explicitly a draft in V2. |
| Event reliability | Choose recoverable publication/retry handling before introducing deferred work that must survive restart. #26 does not configure this. |

ADR-006 already chooses backend authentication and authorization, with Firebase used only for FCM. The conditional Firebase-auth comments and `identity_link` table in V2 are legacy schema options, not a reopened authentication decision. Any cleanup requires a later migration.

## 7. Review and delivery

Use [#3](https://github.com/studioforyou/zpi-studio/issues/3) for this documented design and [#31](https://github.com/studioforyou/zpi-studio/issues/31) for team approval. A document publication alone does not close either issue.

Approval review should confirm responsibilities, the complete ownership map, public operations/events, workflow consistency and the dependency direction. Implementation details can remain open; unresolved decisions that change boundaries or the meaning of an imminent operation must be resolved first.

Start with contracts needed for accounts, the pass catalogue, group occurrences, booking and the timetable in the current feature work. Add personal-specific workflows, make-up rules and other extensions with their features. Sprint dates and assignments stay on [ZPI Backlog](https://github.com/orgs/studioforyou/projects/3), avoiding a second schedule in the Wiki.
