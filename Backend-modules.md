# Backend modules

**Status: working baseline prepared for review in [#3](https://github.com/studioforyou/zpi-studio/issues/3) and team acceptance in [#31](https://github.com/studioforyou/zpi-studio/issues/31).** This page is the starting point for reviewing the current module map. Team acceptance is still pending; the full application described here is not implemented.

This map covers the **full planned functional scope**, including later features. It fixes the names, responsibility boundaries, and initial data owners to work from once accepted. Expected collaboration remains a starting point to refine with use cases. A module listed here does not have to be created in code before a feature needs it.

[Domain model and modules](Domain-model-and-modules), [Module contracts](Module-contracts), and [Module workflows](Module-workflows) remain supporting design proposals. Their example operations, events, detailed workflows, and dependency allowlists are not approved implementation contracts. Use this page as the main entry point for the module map and update it as the design evolves.

## 1. Main assumptions

- One Spring Boot application using Spring Modulith, deployed as one backend, with one PostgreSQL database. Mobile and web clients use its REST API.
- Each table has one module owner. Only that owner's persistence code reads or writes the table. Other modules use the owner's public operations or published events, including for reporting.
- Foreign keys between owners can remain in PostgreSQL. They preserve database consistency; they do not permit cross-module repository access, entity sharing, or joins over another owner's tables.
- Module contracts exchange IDs and explicit data values. Persistence entities and repositories remain internal to their owner.
- Group and personal training share one `trainings` module. Class inheritance and the final JPA model are left to implementation.
- Concrete public methods, DTOs, events, errors, transaction details, and dependency declarations are designed with the use case that needs them. This page does not define them in advance.
- Dependencies must remain free of cycles. Spring Modulith architecture checks and persistence review protect these boundaries as code is added.
- Authentication and authorization belong to the backend; Firebase is used for FCM push only, as recorded in ADR-006. Legacy optional schema elements do not change that decision.

Technology choices and database changes follow [Architecture decisions](ADR-Decisions) and [Database instructions](Database-instructions).

## 2. Module catalogue and initial table ownership

The map uses the [V2 schema baseline](https://github.com/studioforyou/zpi-studio/blob/dc02250d1866a39a97826952498edce2eff1d653/backend/src/main/resources/db/migration/V2__domain_model.sql): **67 tables, each assigned exactly once, across 18 modules/technical areas**. Fifteen owners have tables; `reporting`, `shared`, and `system` have no dedicated business tables in this baseline.

| Module | Responsibility | Initial owned tables |
| --- | --- | --- |
| `identity` | Accounts, invitations, authentication, account status, roles, and permissions. Login identity is separate from a participant or staff profile. | `account`, `identity_link`, `local_credential`, `account_invitation`, `role`, `permission`, `role_permission`, `account_role`, `account_permission_override`, `account_status_change` |
| `customer` | Participant profiles, children and guardians, customer-staff relationships, and interests. A participant can exist without a login account. | `customer_profile`, `guardianship`, `staff_assignment`, `customer_interest` |
| `staff` | Staff profiles, qualifications, working availability, time off, substitution requests, and future staff-rate information. | `staff_profile`, `staff_qualification`, `trainer_availability`, `staff_time_off`, `substitution_request`, `staff_rate` |
| `offering` | Service catalogue and pass products: variants, prices, entry counts, validity options, and eligible services. | `service_type`, `pass_product`, `pass_product_variant`, `pass_product_service` |
| `trainings` | Shared group/personal training rules, fixed groups and membership, trainee cards, and restricted coaching/health notes. | `training_group`, `group_membership`, `trainee_card`, `health_note`, `trainer_note` |
| `scheduling` | Concrete dated sessions, recurrence, rooms and other resources, assigned staff, capacity, and time/resource conflicts. | `resource`, `service_type_resource`, `recurrence_series`, `schedule_event`, `event_staff`, `event_resource` |
| `booking` | Participant reservations, waitlists, cancellation, attendance, personal-session confirmation and disputes. Coordinates workflows with participation consequences. | `reservation`, `waitlist_entry`, `training_dispute` |
| `membership` | Passes assigned to participants, validity, balances, entry accounting, suspensions, make-up policies, and make-up credits. | `makeup_policy`, `customer_pass`, `pass_suspension`, `makeup_credit`, `pass_ledger` |
| `documents` | Documents and their versions, service-specific requirements, participant acceptances, and consents. | `document`, `document_version`, `document_service_requirement`, `document_acceptance` |
| `communication` | Conversations, messages, attachments, announcements, notification preferences/templates, device tokens, and notification delivery. | `conversation`, `conversation_participant`, `message`, `message_attachment`, `announcement`, `notification_type`, `notification_template`, `notification_preference`, `notification`, `notification_delivery`, `device_token` |
| `payments` | Orders, payment records, payment attempts, and provider callbacks if that integration is implemented. | `customer_order`, `order_item`, `payment`, `payment_webhook_event` |
| `reporting` | Read-only business reports assembled through source owners' public read operations. Any future reporting projection needs explicitly owned storage and a refresh policy. | None in V2. |
| `integrations` | Private calendar feeds and future external adapters. V2 supports a one-way feed; two-way calendar synchronization needs a separate decision. | `calendar_feed` |
| `configuration` | Studio settings and scoped booking/cancellation policies. Business modules apply these settings and policies. | `studio`, `booking_policy` |
| `files` | Stored-file metadata and access to contents in Cloud Storage. The business owner authorizes access to its attachment. | `stored_file` |
| `audit` | Append-only history of permitted changes: actor, action, time, record, and reason. No credentials or raw health-note content. | `audit_log` |
| `shared` | Narrowly reusable technical types, such as existing common API error types. No shared business data model or repositories. | None. |
| `system` | Technical endpoints and application-level operational checks, such as the existing ping endpoint. | None. |

This application-level map combines V2's `group_training` and `personal_training` labels into `trainings`. It does not edit an applied migration or require a new table for training sessions. Future schema changes use new migrations and update this map.

## 3. Boundaries that matter most

### Training, dates, participants, and entitlements

| Question | Owner |
| --- | --- |
| What are the group/personal training rules, fixed groups, and coaching information? | `trainings`, using service definitions from `offering`. |
| When and where does this session happen, and who leads it? | `scheduling`. |
| Who attends, cancels, confirms, or disputes participation? | `booking`. |
| Which pass entry or make-up credit covers participation, and how is it accounted for? | `membership`. |

Both group and personal sessions use `schedule_event` for their dated representation and `reservation` for participant involvement. Fixed-group membership is not a reservation for a particular date. Personal coaching notes belong to `trainings`, while personal confirmation/dispute belongs to `booking`.

Planning uses `trainings` and `scheduling`. Changes affecting already-booked participants, including studio cancellation, moving a booked session, and reducing capacity, are coordinated by `booking`; each owner still updates its own data. Detailed checks and settlement rules are agreed with those use cases.

### Other important distinctions

- `identity` owns login/access; `customer` owns participant data; `staff` owns staff data. A parent can act for a child subject to authorization.
- `offering` owns what can be bought; `membership` owns a participant's actual pass and remaining entitlement; `payments` owns the order/payment process.
- `staff` owns substitution requests and availability; `scheduling` owns assignment of staff to concrete sessions.
- `configuration` stores scoped policies using IDs/context. It does not call business modules back to interpret those IDs.
- `communication`, `reporting`, and `integrations` obtain information through owner contracts. They do not gain access to owners' tables. Business modules can publish facts without depending on these consumers.

## 4. Expected collaboration for the full scope

In the table, **A lists B when A is expected to use B's public operation or consume an event type published by B**. Event notifications travel from publisher to consumer, but the code dependency points from the consumer to the publisher's public type. These relationships do not mean database access or HTTP between modules.

The list is a planning map, not a final `allowedDependencies` declaration or a requirement to implement every relationship now. Choose the concrete operation/event and expose only the required interface with its use case. A new or removed relationship requires updating this page and checking for cycles.

Where needed, modules also use public technical contracts from `shared`, account/access contracts from `identity`, and append/history contracts from `audit`. These common dependencies must not introduce calls back into business modules. `shared` has no application-module dependency; `audit` can use `shared`; `identity` can use `shared` and `audit`.

| Module | Expected additional collaborators | Purpose |
| --- | --- | --- |
| `configuration` | None. | Supplies studio settings and scoped policies to callers. |
| `files` | None. | Supplies storage capabilities after the business owner checks authorization. |
| `offering` | None. | Supplies service/product definitions. A stored make-up-policy ID does not create an `offering` dependency on `membership`. |
| `system` | None. | Technical operations. |
| `staff` | `offering`, `files` | Service qualifications and staff-related stored files. |
| `customer` | `staff`, `offering` | Customer-staff relationships and service interests. |
| `documents` | `customer`, `offering`, `files` | Participant acceptances, service requirements, and document contents. |
| `scheduling` | `staff`, `offering`, `configuration` | Suitable/available staff, service/resource requirements, and studio settings. |
| `trainings` | `customer`, `staff`, `offering`, `documents`, `scheduling` | Participant/group/coaching context, service rules, required acceptances, and session planning. |
| `membership` | `customer`, `offering` | Entitlement owner and relevant product/service terms. Reservation IDs do not create a dependency on `booking`. |
| `booking` | `customer`, `trainings`, `scheduling`, `membership`, `documents`, `configuration` | Authorization, participation rules, available sessions, entry/credit accounting, acceptances, and booking/cancellation policies. |
| `payments` | `customer`, `offering`, `membership` | Ordering context, purchased offer, and assignment/activation of the resulting pass. |
| `communication` | `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `documents`, `payments`, `files`, `configuration` | Permitted recipients/context, business-change notifications, conversations, attachments, and delivery settings. |
| `reporting` | `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `payments` | Public summaries needed for customer, attendance, revenue, staff, and resource reports. |
| `integrations` | `customer`, `staff`, `scheduling`, `booking` | Authorized calendar context and participant/staff sessions. |

For example, `booking` can react to a group change published by `trainings`. This keeps `trainings` from calling `booking` back. Notifications similarly consume completed business facts; producers do not call notification/reporting/calendar modules back. Concrete delivery and recovery mechanisms are chosen when the feature requires them; the #26 skeleton does not already provide durable event delivery.

## 5. How to use and maintain this map

Before a backend use case or persistence change:

1. Read this page and identify the owner of the behavior and every table involved.
2. Design only the public operations/data/events needed for that use case. Keep implementation and persistence internal; do not create placeholder contracts for future work.
3. Verify the real collaboration against this map. If the use case changes responsibilities, table ownership, or relationships, agree the adjustment in the review and update this page as part of the same work.
4. Assign every new table exactly one owner. Follow the migration instructions; never rewrite an already-applied migration to change an ownership label.
5. Adjust the code and architecture checks where applicable, verify that dependencies remain acyclic, and test the relevant business workflow.
6. Link the relevant Wiki revision in the implementation pull request so the code and documentation changes can be reviewed together.

This is a living working baseline. Accepted refinements belong here rather than only in a chat, an old proposal, or a pull-request discussion. The repository and backend READMEs point contributors to this page.

## 6. Decisions deferred to use cases

This document does not decide method signatures, DTO fields, exact event names, full dependency allowlists, JPA inheritance, lock/transaction implementation, or cancellation/make-up/personal-settlement rules. Those details are resolved when needed, including any necessary historical policy snapshots.

Payment-provider scope, two-way calendars, and staff-rate details also remain feature-level decisions. Existing schema placeholders are not a commitment to implement an unspecified integration.

The next code step is a minimal module skeleton based on this map: declare the 18 listed modules/technical areas, retain the existing implementation, and extend architecture verification. Empty module declarations do not require placeholder services, public contracts, persistence entities, or business dependencies. Add those elements only with their use cases. Creating this skeleton does not record team acceptance or complete the feature implementations.
