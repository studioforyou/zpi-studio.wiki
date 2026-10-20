# Backend modules

This page describes the backend modules, their responsibilities, owned database tables, and collaboration across the application's full functional scope.

## 1. Main assumptions

- One Spring Boot application using Spring Modulith, deployed as one backend, with one PostgreSQL database. Mobile and web clients use its REST API.
- Each table has one module owner. Only that owner's persistence code reads or writes the table. Other modules use the owner's public operations or published events, including for reporting.
- Foreign keys between owners can remain in PostgreSQL. They preserve database consistency; they do not permit cross-module repository access, entity sharing, or joins over another owner's tables.
- Module contracts exchange IDs and explicit data values. Persistence entities and repositories remain internal to their owner.
- Group and personal training share one `trainings` module.
- Dependencies must remain free of cycles. Spring Modulith architecture checks and persistence review protect these boundaries.
- Authentication and authorization belong to the backend; Firebase is used for FCM push only, as recorded in ADR-006.

Technology choices and database changes follow [Architecture decisions](ADR-Decisions) and [Database instructions](Database-instructions).

## 2. Module catalogue and table ownership

The map assigns all **67 tables** from the [V2 database schema](https://github.com/studioforyou/zpi-studio/blob/dc02250d1866a39a97826952498edce2eff1d653/backend/src/main/resources/db/migration/V2__domain_model.sql) to exactly one owner across **18 modules/technical areas**. Fifteen owners have tables; `reporting`, `shared`, and `system` have no dedicated business tables in V2.

| Module | Responsibility | Owned tables |
| --- | --- | --- |
| `identity` | Accounts, invitations, authentication, account status, roles, and permissions. Login identity is separate from a participant or staff profile. | `account`, `identity_link`, `local_credential`, `account_invitation`, `role`, `permission`, `role_permission`, `account_role`, `account_permission_override`, `account_status_change` |
| `customer` | Participant profiles, children and guardians, customer-staff relationships, and interests. A participant can exist without a login account. | `customer_profile`, `guardianship`, `staff_assignment`, `customer_interest` |
| `staff` | Staff profiles, qualifications, working availability, time off, substitution requests, and staff-rate information. | `staff_profile`, `staff_qualification`, `trainer_availability`, `staff_time_off`, `substitution_request`, `staff_rate` |
| `offering` | Service catalogue and pass products: variants, prices, entry counts, validity options, and eligible services. | `service_type`, `pass_product`, `pass_product_variant`, `pass_product_service` |
| `trainings` | Shared group/personal training rules, fixed groups and membership, trainee cards, and restricted coaching/health notes. | `training_group`, `group_membership`, `trainee_card`, `health_note`, `trainer_note` |
| `scheduling` | Concrete dated sessions, recurrence, rooms and other resources, assigned staff, capacity, and time/resource conflicts. | `resource`, `service_type_resource`, `recurrence_series`, `schedule_event`, `event_staff`, `event_resource` |
| `booking` | Participant reservations, waitlists, cancellation, attendance, personal-session confirmation and disputes. Coordinates workflows with participation consequences. | `reservation`, `waitlist_entry`, `training_dispute` |
| `membership` | Passes assigned to participants, validity, balances, entry accounting, suspensions, make-up policies, and make-up credits. | `makeup_policy`, `customer_pass`, `pass_suspension`, `makeup_credit`, `pass_ledger` |
| `documents` | Documents and their versions, service-specific requirements, participant acceptances, and consents. | `document`, `document_version`, `document_service_requirement`, `document_acceptance` |
| `communication` | Conversations, messages, attachments, announcements, notification preferences/templates, device tokens, and notification delivery. | `conversation`, `conversation_participant`, `message`, `message_attachment`, `announcement`, `notification_type`, `notification_template`, `notification_preference`, `notification`, `notification_delivery`, `device_token` |
| `payments` | Orders, payment records, payment attempts, and payment-provider callbacks. | `customer_order`, `order_item`, `payment`, `payment_webhook_event` |
| `reporting` | Read-only business reports assembled through source owners' public read operations. Stored reporting summaries have an explicit owner and refresh policy. | None in V2. |
| `integrations` | Private one-way calendar feeds and adapters connecting the backend with external systems. | `calendar_feed` |
| `configuration` | Studio settings and scoped booking/cancellation policies. Business modules apply these settings and policies. | `studio`, `booking_policy` |
| `files` | Stored-file metadata and access to contents in Cloud Storage. The business owner authorizes access to its attachment. | `stored_file` |
| `audit` | Append-only history of permitted changes: actor, action, time, record, and reason. No credentials or raw health-note content. | `audit_log` |
| `shared` | Narrowly reusable technical types, such as existing common API error types. No shared business data model or repositories. | None. |
| `system` | Technical endpoints and application-level operational checks, such as the existing ping endpoint. | None. |

The `group_training` and `personal_training` owner labels in V2 both correspond to the `trainings` module.

## 3. Boundaries that matter most

### Training, dates, participants, and entitlements

| Question | Owner |
| --- | --- |
| What are the group/personal training rules, fixed groups, and coaching information? | `trainings`, using service definitions from `offering`. |
| When and where does this session happen, and who leads it? | `scheduling`. |
| Who attends, cancels, confirms, or disputes participation? | `booking`. |
| Which pass entry or make-up credit covers participation, and how is it accounted for? | `membership`. |

Both group and personal sessions use `schedule_event` for their dated representation and `reservation` for participant involvement. Fixed-group membership is not a reservation for a particular date. Personal coaching notes belong to `trainings`, while personal confirmation/dispute belongs to `booking`.

Planning uses `trainings` and `scheduling`. Changes affecting already-booked participants, including studio cancellation, moving a booked session, and reducing capacity, are coordinated by `booking`; each owner still updates its own data.

### Other important distinctions

- `identity` owns login/access; `customer` owns participant data; `staff` owns staff data. A parent can act for a child subject to authorization.
- `offering` owns what can be bought; `membership` owns a participant's actual pass and remaining entitlement; `payments` owns the order/payment process.
- `staff` owns substitution requests and availability; `scheduling` owns assignment of staff to concrete sessions.
- `configuration` stores scoped policies using IDs/context. It does not call business modules back to interpret those IDs.
- `communication`, `reporting`, and `integrations` obtain information through owner contracts. They do not gain access to owners' tables. Business modules can publish facts without depending on these consumers.

## 4. Module collaboration

In the table, **A lists B when A uses B's public operation or consumes an event type published by B**. Event notifications travel from publisher to consumer, but the code dependency points from the consumer to the publisher's public type. These relationships do not mean database access or HTTP between modules.

Where needed, modules also use public technical contracts from `shared`, account/access contracts from `identity`, and append/history contracts from `audit`. These common dependencies must not introduce calls back into business modules. `shared` has no application-module dependency; `audit` can use `shared`; `identity` can use `shared` and `audit`.

| Module | Additional collaborators | Purpose |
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

For example, `booking` can react to a group change published by `trainings`. Notifications similarly consume completed business facts. The modules publishing those facts remain independent of the notification, reporting, and calendar consumers.

## 5. How to use and maintain this map

Use the following steps when adding or changing a backend use case:

1. **Find the owners.** Read the module and table lists above. Identify which module owns each part of the behavior and data involved.
2. **Update the map when the structure changes.** If a module gains or loses a responsibility or table, update its row in section 2. If it starts or stops using another module, update its collaborators and the purpose in section 4. Keep one owner per table; update the counts and schema reference when necessary.
3. **Describe contract details separately.** Document the public operations, input/output data, events, and business rules needed by the use case on a dedicated module or use-case page in the Wiki. Link that page from the relevant module entry here. Keep this page focused on the overall structure.
4. **Keep the implementation consistent.** Update the affected code and architecture checks, check for dependency cycles, and test the changed workflow. Database structure changes follow [Database instructions](Database-instructions) and use new migrations; do not rewrite already-applied migrations.
5. **Include documentation in the review.** Update the affected Wiki pages as part of the same work. In the pull request, briefly explain what changed in the module structure or contracts and link the relevant Wiki pages or revisions. If the map and contracts are unchanged, no documentation change is needed.

For example, moving a table between modules means moving its name between the ownership rows. Adding communication between modules means adding the collaborator and its purpose to the calling or consuming module's row. The detailed operation or event belongs on the linked contract page.
