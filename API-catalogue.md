# Katalog operacji API

> Katalog wygenerowany z uruchomionego backendu commita [22b98bc](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. OpenAPI 3.1.0: **232 ścieżki, 286 operacji i 347 schematów**.

To indeks do kontraktu, nie drugi ręcznie utrzymywany zestaw DTO. Nazwy operacji i opisy w tabelach zachowują angielskie brzmienie adnotacji OpenAPI. Pełne parametry, ciała żądań, odpowiedzi i schematy są w `/v3/api-docs` oraz Swagger UI uruchomionej wersji.

Reguły wspólne: [Konwencje API](API-Convention). Uwierzytelnienie i dostęp do profilu: [Security](Security). Błędy: [API-Error-codes](API-Error-codes). Sam brak opisu 403/409 w adnotacji nie wyłącza kontroli dostępu ani reguł usługi.

## Obszary

| Obszar | Operacje |
| --- | ---: |
| Dokumenty | 4 |
| Grafik | 37 |
| Kadra | 28 |
| Karnety i odróbki | 21 |
| Klienci | 18 |
| Komunikacja | 40 |
| Konfiguracja studia | 1 |
| Konta i uprawnienia | 21 |
| Oferta | 15 |
| Raporty i rozliczenia | 15 |
| Rezerwacje i obecność | 45 |
| Techniczne API | 1 |
| Treningi i grupy | 23 |
| Zamówienia i płatności testowe | 2 |
| Zaproszenia i aktywacja | 3 |
| Zastępstwa | 12 |

## Operacje według obszaru

### Dokumenty

<details>
<summary>Operacje (4) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/me/profiles/{profileId}/documents` | `listOwnDocuments` | List my documents and consents |
| `GET /api/v1/me/profiles/{profileId}/documents/{documentId}` | `getOwnDocument` | Read one of my documents |
| `DELETE /api/v1/me/profiles/{profileId}/documents/{documentId}/acceptances` | `revokeOwnDocument` | Withdraw a consent |
| `POST /api/v1/me/profiles/{profileId}/documents/{documentId}/acceptances` | `acceptOwnDocument` | Accept a document or give a consent |

</details>

### Grafik

<details>
<summary>Operacje (37) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/me/profiles/{profileId}/schedule-changes` | `listOwnScheduleChanges` | List the changes of my classes |
| `POST /api/v1/me/profiles/{profileId}/schedule-changes/dismiss-all` | `dismissAllOwnScheduleChanges` | Close all changes of my classes |
| `POST /api/v1/me/profiles/{profileId}/schedule-changes/{noticeId}/dismiss` | `dismissOwnScheduleChange` | Close a change of my class |
| `POST /api/v1/me/recurrence-series` | `createOwnRecurrenceSeries` | Add a recurring group class to my schedule |
| `POST /api/v1/me/recurrence-series/preview` | `previewOwnRecurrenceSeries` | Check a recurring group class before adding it |
| `GET /api/v1/me/schedule-changes` | `listOwnStaffScheduleChanges` | List the changes of my events as a trainer |
| `POST /api/v1/me/schedule-changes/dismiss-all` | `dismissAllOwnStaffScheduleChanges` | Close all changes of my events as a trainer |
| `POST /api/v1/me/schedule-changes/{noticeId}/dismiss` | `dismissOwnStaffScheduleChange` | Close a change of my event as a trainer |
| `GET /api/v1/me/schedule-events` | `listOwnScheduleEvents` | List my events in a time window |
| `POST /api/v1/me/schedule-events` | `createOwnScheduleEvent` | Add a group class to my schedule |
| `POST /api/v1/me/schedule-events/consultations` | `createOwnConsultation` | Reserve my time and a room for a consultation |
| `POST /api/v1/me/schedule-events/consultations/preview` | `previewOwnConsultation` | Check a consultation's room and trainer availability without saving |
| `POST /api/v1/me/schedule-events/preview` | `previewOwnScheduleEvent` | Check a group class before adding it |
| `GET /api/v1/me/schedule-events/{eventId}` | `getOwnScheduleEvent` | Get one of my events |
| `PUT /api/v1/me/schedule-events/{eventId}/reschedule` | `rescheduleOwnScheduleEvent` | Move one of my events to another time or room |
| `POST /api/v1/me/schedule-events/{eventId}/reschedule-preview` | `previewOwnScheduleEventReschedule` | Check a new time of one of my events before saving it |
| `GET /api/v1/me/schedule-events/{eventId}/substitution-request` | `getOwnSubstitutionState` | Get the substitution state of one of my events |
| `POST /api/v1/me/schedule-events/{eventId}/substitution-request` | `createOwnSubstitutionRequest` | Request a substitute for an event I lead |
| `GET /api/v1/me/substitution-requests` | `listOwnSubstitutionRequests` | List my active substitution requests in a schedule window |
| `POST /api/v1/me/substitution-requests/{requestId}/cancel` | `cancelOwnSubstitutionRequest` | Withdraw my open substitution request |
| `POST /api/v1/recurrence-series` | `createRecurrenceSeries` | Create a recurring event |
| `POST /api/v1/recurrence-series/preview` | `previewRecurrenceSeries` | Check a recurring event before creating it |
| `GET /api/v1/recurrence-series/{seriesId}` | `getRecurrenceSeries` | Get a recurring series |
| `GET /api/v1/resources` | `listResources` | List rooms |
| `POST /api/v1/resources` | `createResource` | Create a room |
| `GET /api/v1/resources/{resourceId}` | `getResource` | Get a room |
| `PATCH /api/v1/resources/{resourceId}` | `updateResource` | Update or deactivate a room |
| `GET /api/v1/resources/{resourceId}/service-types` | `listResourceServiceTypes` | List the service types that may use a room |
| `GET /api/v1/schedule-events` | `listScheduleEvents` | List events in a time window |
| `POST /api/v1/schedule-events` | `createScheduleEvent` | Create a one-off event |
| `POST /api/v1/schedule-events/preview` | `previewScheduleEvent` | Check a one-off event before creating it |
| `GET /api/v1/schedule-events/{eventId}` | `getScheduleEvent` | Get an event |
| `PUT /api/v1/schedule-events/{eventId}` | `changeScheduleEvent` | Change one event |
| `PUT /api/v1/schedule-events/{eventId}/assignments` | `changeScheduleEventAssignments` | Replace the staff and rooms of an event |
| `POST /api/v1/schedule-events/{eventId}/change-preview` | `previewScheduleEventChange` | Check a change of one event before saving it |
| `GET /api/v1/schedule-events/{eventId}/history` | `getScheduleEventHistory` | Read the history of one calendar occurrence |
| `POST /api/v1/schedule-events/{eventId}/restore-series` | `restoreScheduleEventSeries` | Bring a changed occurrence back to its series |

</details>

### Kadra

<details>
<summary>Operacje (28) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/me/availability` | `listMyAvailability` | List my availability |
| `POST /api/v1/me/availability` | `addMyAvailability` | Add my availability |
| `DELETE /api/v1/me/availability/{slotId}` | `deleteMyAvailability` | Remove my availability |
| `PATCH /api/v1/me/availability/{slotId}` | `updateMyAvailability` | Change my availability |
| `GET /api/v1/me/staff-profile` | `getMyStaffProfile` | Get the signed-in trainer's profile |
| `PATCH /api/v1/me/staff-profile` | `updateMyStaffProfile` | Edit the signed-in trainer's profile |
| `GET /api/v1/me/time-off` | `listOwnTimeOff` | List my time off |
| `POST /api/v1/me/time-off` | `requestOwnTimeOff` | Request time off |
| `GET /api/v1/me/time-off/substitution-options` | `previewOwnTimeOffSubstitutions` | Preview my sessions needing cover during time off |
| `PATCH /api/v1/me/time-off/{timeOffId}` | `updateOwnTimeOff` | Change my time-off request |
| `POST /api/v1/me/time-off/{timeOffId}/cancel` | `cancelOwnTimeOff` | Cancel my time off |
| `GET /api/v1/me/time-off/{timeOffId}/substitutions` | `getOwnTimeOffSubstitutions` | Read cover selected for my time off |
| `GET /api/v1/staff` | `listStaff` | List staff members |
| `GET /api/v1/staff/time-off` | `listStaffTimeOff` | List staff time off |
| `POST /api/v1/staff/time-off` | `recordStaffTimeOff` | Record time off for a staff member |
| `GET /api/v1/staff/time-off/substitution-options` | `previewStaffTimeOffSubstitutions` | Preview sessions covered by a time-off period |
| `POST /api/v1/staff/time-off/{timeOffId}/approve` | `approveStaffTimeOff` | Approve a time-off request |
| `POST /api/v1/staff/time-off/{timeOffId}/cancel` | `cancelStaffTimeOff` | Cancel time off |
| `POST /api/v1/staff/time-off/{timeOffId}/reject` | `rejectStaffTimeOff` | Reject a time-off request |
| `GET /api/v1/staff/time-off/{timeOffId}/substitutions` | `getStaffTimeOffSubstitutions` | Read the cover plan of a time-off entry |
| `POST /api/v1/staff/time-off/{timeOffId}/substitutions` | `selectTimeOffSubstitutions` | Choose sessions and open their substitution offers together |
| `POST /api/v1/staff/time-off/{timeOffId}/substitutions/approve` | `approveTimeOffSubstitutions` | Approve selected substitution claims atomically |
| `POST /api/v1/staff/time-off/{timeOffId}/substitutions/assign` | `assignTimeOffSubstitutions` | Assign one checked trainer to selected sessions atomically |
| `POST /api/v1/staff/time-off/{timeOffId}/substitutions/candidates` | `listTimeOffSubstitutionCandidates` | Check a trainer against every selected session |
| `GET /api/v1/staff/{staffId}/availability` | `listStaffAvailability` | List a staff member's availability |
| `POST /api/v1/staff/{staffId}/availability` | `addStaffAvailability` | Add a staff member's availability |
| `DELETE /api/v1/staff/{staffId}/availability/{slotId}` | `deleteStaffAvailability` | Remove a staff member's availability |
| `PATCH /api/v1/staff/{staffId}/availability/{slotId}` | `updateStaffAvailability` | Change a staff member's availability |

</details>

### Karnety i odróbki

<details>
<summary>Operacje (21) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/customer-passes` | `searchCustomerPasses` | Search participants' passes |
| `GET /api/v1/customers/{customerId}/passes` | `listCustomerPasses` | List a participant's passes |
| `POST /api/v1/customers/{customerId}/passes` | `assignCustomerPass` | Assign a pass to a participant |
| `GET /api/v1/customers/{customerId}/passes/{passId}` | `getCustomerPass` | Get a participant's pass |
| `POST /api/v1/customers/{customerId}/passes/{passId}/correct-entries` | `correctCustomerPassEntries` | Correct a participant's remaining pass entries |
| `POST /api/v1/customers/{customerId}/passes/{passId}/extend` | `extendCustomerPass` | Extend a participant's pass |
| `GET /api/v1/customers/{customerId}/passes/{passId}/history` | `getCustomerPassHistory` | Read a participant's pass history |
| `POST /api/v1/customers/{customerId}/passes/{passId}/suspend` | `suspendCustomerPass` | Suspend a participant's pass |
| `POST /api/v1/customers/{customerId}/passes/{passId}/suspensions/{suspensionId}/cancel` | `cancelCustomerPassSuspension` | Cancel a pass suspension |
| `GET /api/v1/makeup-policies` | `listMakeupPolicies` | List make-up policies |
| `POST /api/v1/makeup-policies` | `createMakeupPolicy` | Create a make-up policy |
| `GET /api/v1/makeup-policies/{policyId}` | `getMakeupPolicy` | Get a make-up policy |
| `PUT /api/v1/makeup-policies/{policyId}` | `updateMakeupPolicy` | Replace the terms of a make-up policy |
| `POST /api/v1/makeup-policies/{policyId}/activate` | `activateMakeupPolicy` | Activate a make-up policy again |
| `POST /api/v1/makeup-policies/{policyId}/deactivate` | `deactivateMakeupPolicy` | Deactivate a make-up policy |
| `GET /api/v1/me/pass-entry-history` | `listAccountPassEntryHistory` | Read entry history of my account |
| `GET /api/v1/me/profiles/{profileId}/makeup-credits` | `listOwnMakeupCredits` | List my available make-up credits |
| `GET /api/v1/me/profiles/{profileId}/passes` | `listOwnPasses` | List my passes |
| `GET /api/v1/me/profiles/{profileId}/passes/{passId}/entry-history` | `listOwnPassEntryHistory` | Read my pass entry history |
| `DELETE /api/v1/me/profiles/{profileId}/passes/{passId}/renewal-decline` | `undoOwnPassRenewalDecline` | Undo declining the renewal of my pass |
| `PUT /api/v1/me/profiles/{profileId}/passes/{passId}/renewal-decline` | `declineOwnPassRenewal` | Decline renewing my pass |

</details>

### Klienci

<details>
<summary>Operacje (18) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/customers` | `searchCustomers` | Search active participants |
| `GET /api/v1/customers/assignable-trainers` | `listAssignableTrainers` | List trainers that can be assigned to participants |
| `GET /api/v1/customers/{customerId}/trainers` | `listCustomerTrainers` | List a participant's trainers |
| `POST /api/v1/customers/{customerId}/trainers` | `assignCustomerTrainer` | Assign a trainer to a participant |
| `DELETE /api/v1/customers/{customerId}/trainers/{staffId}` | `unassignCustomerTrainer` | Unassign a trainer from a participant |
| `GET /api/v1/customers/{customerId}/trainers/{staffId}` | `getCustomerTrainer` | Get a participant's trainer |
| `GET /api/v1/me/customer-profiles/{profileId}` | `getCustomerProfile` | Get a profile the client acts for |
| `PATCH /api/v1/me/customer-profiles/{profileId}` | `updateCustomerProfile` | Edit a profile the client acts for |
| `GET /api/v1/me/customer-profiles/{profileId}/interests` | `getCustomerInterests` | List the service types a profile wants to hear about |
| `DELETE /api/v1/me/customer-profiles/{profileId}/interests/{serviceTypeId}` | `removeCustomerInterest` | Unmark a service type for a profile |
| `PUT /api/v1/me/customer-profiles/{profileId}/interests/{serviceTypeId}` | `addCustomerInterest` | Mark a service type for a profile |
| `GET /api/v1/me/trainees` | `listOwnTrainees` | List my trainees |
| `POST /api/v1/me/trainees` | `assignOwnTrainee` | Start working with a participant |
| `POST /api/v1/me/trainees/invitations` | `inviteOwnTrainee` | Create a client account for a new trainee |
| `DELETE /api/v1/me/trainees/{customerId}` | `unassignOwnTrainee` | Stop working with a participant |
| `GET /api/v1/me/trainees/{customerId}` | `getOwnTrainee` | Get my trainee |
| `GET /api/v1/me/trainees/{customerId}/profile` | `getOwnTraineeProfile` | Get my trainee's profile |
| `GET /api/v1/trainers` | `listTrainers` | List the studio's trainers |

</details>

### Komunikacja

<details>
<summary>Operacje (40) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/announcement-templates` | `listAnnouncementTemplates` | List announcement templates |
| `POST /api/v1/announcement-templates` | `createAnnouncementTemplate` | Create an announcement template |
| `DELETE /api/v1/announcement-templates/{id}` | `deleteAnnouncementTemplate` | Delete an announcement template |
| `GET /api/v1/announcement-templates/{id}` | `getAnnouncementTemplate` | Get an announcement template |
| `PATCH /api/v1/announcement-templates/{id}` | `updateAnnouncementTemplate` | Change an announcement template |
| `GET /api/v1/announcements` | `listAnnouncements` | List sent announcements |
| `POST /api/v1/announcements` | `sendAnnouncement` | Send an announcement |
| `POST /api/v1/announcements/preview` | `previewAnnouncement` | Count who an announcement would reach |
| `GET /api/v1/announcements/{id}` | `getAnnouncement` | Get a sent announcement with its recipients |
| `GET /api/v1/me/conversations` | `listOwnConversations` | List my conversations |
| `GET /api/v1/me/conversations/clients` | `listMessageableClients` | List clients I can write to |
| `GET /api/v1/me/conversations/group-chat-targets` | `listGroupChatTargets` | List groups and classes I can create a chat for |
| `POST /api/v1/me/conversations/group-chats` | `createGroupChat` | Create a group or class chat |
| `POST /api/v1/me/conversations/trainee` | `startTraineeConversation` | Write to my client |
| `POST /api/v1/me/conversations/trainer` | `startTrainerConversation` | Write to a trainer |
| `GET /api/v1/me/conversations/trainers` | `listMessageableTrainers` | List trainers I can write to |
| `GET /api/v1/me/conversations/unread-count` | `countOwnUnreadMessages` | Count my unread messages |
| `DELETE /api/v1/me/conversations/{conversationId}` | `hideOwnConversation` | Remove a chat from my list |
| `GET /api/v1/me/conversations/{conversationId}` | `getOwnConversation` | Get my conversation |
| `PATCH /api/v1/me/conversations/{conversationId}` | `updateOwnConversation` | Change a group or class chat |
| `GET /api/v1/me/conversations/{conversationId}/attachments` | `listOwnConversationAttachments` | List the photos or files of my conversation |
| `GET /api/v1/me/conversations/{conversationId}/messages` | `listOwnConversationMessages` | List messages |
| `POST /api/v1/me/conversations/{conversationId}/messages` | `sendOwnConversationMessage` | Send a message |
| `DELETE /api/v1/me/conversations/{conversationId}/messages/{messageId}` | `deleteOwnConversationMessage` | Delete a message |
| `GET /api/v1/me/conversations/{conversationId}/messages/{messageId}/attachments/{attachmentId}` | `getOwnConversationMessageAttachment` | Download an attachment |
| `GET /api/v1/me/conversations/{conversationId}/messages/{messageId}/attachments/{attachmentId}/thumbnail` | `getOwnConversationMessageAttachmentThumbnail` | Download the thumbnail of a photo |
| `POST /api/v1/me/conversations/{conversationId}/read` | `markOwnConversationRead` | Mark my conversation as read |
| `POST /api/v1/me/devices` | `registerOwnDevice` | Register my device for push notifications |
| `DELETE /api/v1/me/devices/{token}` | `unregisterOwnDevice` | Unregister my device |
| `GET /api/v1/me/notification-preferences` | `listOwnNotificationPreferences` | List my notification preferences |
| `PUT /api/v1/me/notification-preferences` | `updateOwnNotificationPreferences` | Change my notification preferences |
| `GET /api/v1/me/notifications` | `listOwnNotifications` | List my notifications |
| `POST /api/v1/me/notifications/read-all` | `markAllOwnNotificationsRead` | Mark all my notifications read |
| `GET /api/v1/me/notifications/unread-count` | `countOwnUnreadNotifications` | Count my unread notifications |
| `POST /api/v1/me/notifications/{notificationId}/read` | `markOwnNotificationRead` | Mark my notification read |
| `GET /api/v1/notification-history` | `listNotificationHistory` | List sent notifications |
| `GET /api/v1/notification-history/{id}` | `getNotificationHistory` | Get a sent notification with its delivery attempts |
| `GET /api/v1/notification-types` | `listNotificationTypes` | List notification types and their settings |
| `GET /api/v1/notification-types/{code}` | `getNotificationType` | Get a notification type's settings |
| `PATCH /api/v1/notification-types/{code}` | `updateNotificationType` | Change a notification type's settings |

</details>

### Konfiguracja studia

<details>
<summary>Operacje (1) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/studio` | `getStudio` | Get studio settings |

</details>

### Konta i uprawnienia

<details>
<summary>Operacje (21) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/account-history` | `searchAccountHistory` | Search the history of account statuses, roles and permissions |
| `GET /api/v1/account-history/actors` | `listAccountHistoryActors` | List the people who changed accounts |
| `GET /api/v1/accounts` | `searchAccounts` | Search people with accounts |
| `DELETE /api/v1/accounts/{accountId}` | `closeAccount` | Close (delete) an account |
| `GET /api/v1/accounts/{accountId}` | `getAccount` | Get an account |
| `PUT /api/v1/accounts/{accountId}` | `updateAccount` | Update an account's personal and contact details |
| `PUT /api/v1/accounts/{accountId}/children/{childProfileId}` | `updateAccountChild` | Update a child of an account |
| `GET /api/v1/accounts/{accountId}/permission-overrides` | `listAccountPermissionOverrides` | List the account's permission overrides |
| `POST /api/v1/accounts/{accountId}/permission-overrides` | `addAccountPermissionOverride` | Give a permission to the account or take it away |
| `DELETE /api/v1/accounts/{accountId}/permission-overrides/{permissionCode}` | `removeAccountPermissionOverride` | Remove a permission override from the account |
| `GET /api/v1/accounts/{accountId}/permissions` | `listAccountPermissions` | List the account's effective permissions |
| `POST /api/v1/accounts/{accountId}/reactivate` | `reactivateAccount` | Reactivate a suspended account |
| `GET /api/v1/accounts/{accountId}/roles` | `listAccountRoles` | List the account's roles |
| `POST /api/v1/accounts/{accountId}/roles` | `grantAccountRole` | Grant a role to the account |
| `DELETE /api/v1/accounts/{accountId}/roles/{roleCode}` | `revokeAccountRole` | Revoke a role from the account |
| `PUT /api/v1/accounts/{accountId}/staff-profile` | `updateAccountStaffProfile` | Update an account's staff profile |
| `POST /api/v1/accounts/{accountId}/suspend` | `suspendAccount` | Suspend an active account |
| `POST /api/v1/admin-accounts` | `create` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |
| `GET /api/v1/me` | `me` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |
| `GET /api/v1/permissions` | `listPermissions` | List permissions |
| `GET /api/v1/roles` | `listRoles` | List roles with their default permissions |

</details>

### Oferta

<details>
<summary>Operacje (15) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/pass-products` | `listPassProducts` | List pass products |
| `POST /api/v1/pass-products` | `createPassProduct` | Create a pass product with its variants |
| `GET /api/v1/pass-products/{productId}` | `getPassProduct` | Get a pass product |
| `PATCH /api/v1/pass-products/{productId}` | `updatePassProduct` | Update a pass product |
| `POST /api/v1/pass-products/{productId}/archive` | `archivePassProduct` | Archive a pass product |
| `POST /api/v1/pass-products/{productId}/restore` | `restorePassProduct` | Put an archived pass product back on sale |
| `POST /api/v1/pass-products/{productId}/variants` | `addPassProductVariant` | Add a variant to a pass product |
| `GET /api/v1/pass-products/{productId}/variants/{variantId}` | `getPassProductVariant` | Get a pass product variant |
| `POST /api/v1/pass-products/{productId}/variants/{variantId}/change-price` | `changePassProductVariantPrice` | Change the price of a variant |
| `POST /api/v1/pass-products/{productId}/variants/{variantId}/deactivate` | `deactivatePassProductVariant` | Take a variant off sale |
| `GET /api/v1/service-types` | `listServiceTypes` | List service types |
| `POST /api/v1/service-types` | `createServiceType` | Create a service type |
| `GET /api/v1/service-types/booking-defaults` | `getServiceBookingDefaults` | Read studio defaults for service booking rules |
| `GET /api/v1/service-types/{serviceTypeId}` | `getServiceType` | Get a service type |
| `PATCH /api/v1/service-types/{serviceTypeId}` | `updateServiceType` | Update a service type |

</details>

### Raporty i rozliczenia

<details>
<summary>Operacje (15) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/reports/booking-outcomes` | `getBookingOutcomes` | Report no-shows and cancellations |
| `GET /api/v1/reports/class-attendance` | `getClassAttendance` | Report attendance and occupancy of group classes |
| `GET /api/v1/reports/customer-activity` | `getCustomerActivity` | Count active and new customers |
| `GET /api/v1/reports/lapsed-customers` | `getLapsedCustomers` | List customers who stopped coming |
| `GET /api/v1/reports/pass-sales` | `getPassSales` | Report passes sold by kind, product and price variant |
| `GET /api/v1/reports/trainer-hours` | `getTrainerHours` | Report instructors' worked hours |
| `GET /api/v1/trainer-settlements` | `listTrainerSettlements` | List saved monthly trainer settlements |
| `POST /api/v1/trainer-settlements` | `approveTrainerSettlement` | Approve a monthly settlement from reviewed hours |
| `GET /api/v1/trainer-settlements/export` | `exportTrainerSettlements` | Export saved settlements from one consistent database snapshot |
| `GET /api/v1/trainer-settlements/preview` | `previewTrainerSettlement` | Review current hours before approving a settlement |
| `GET /api/v1/trainer-settlements/{id}` | `getTrainerSettlement` | Read saved hours, revisions and payout ledger |
| `POST /api/v1/trainer-settlements/{id}/payouts` | `recordTrainerPayout` | Record a manual payout without sending money |
| `POST /api/v1/trainer-settlements/{id}/payouts/{payoutId}/reversal` | `reverseTrainerPayout` | Withdraw an incorrect ledger entry, preserving its history |
| `GET /api/v1/trainer-settlements/{id}/preview` | `previewTrainerSettlementRevision` | Review refreshed hours in the settlement's fixed currency |
| `POST /api/v1/trainer-settlements/{id}/revisions` | `reviseTrainerSettlement` | Append an explained settlement correction |

</details>

### Rezerwacje i obecność

<details>
<summary>Operacje (45) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `POST /api/v1/me/personal-trainings` | `createOwnPersonalTraining` | Plan my private personal session and book its participant |
| `POST /api/v1/me/personal-trainings/preview` | `previewOwnPersonalTrainingPlan` | Check a personal session, participant requirements and eligible passes without saving |
| `GET /api/v1/me/profiles/{profileId}/group-classes` | `listOwnGroupClassOffer` | Browse group classes |
| `GET /api/v1/me/profiles/{profileId}/group-classes/{eventId}` | `getOwnGroupClassOffer` | Get a group class |
| `GET /api/v1/me/profiles/{profileId}/group-classes/{eventId}/participants` | `listOwnGroupClassParticipants` | List co-participants in my booked group class |
| `POST /api/v1/me/profiles/{profileId}/group-classes/{eventId}/reservations` | `bookOwnGroupClass` | Book a group class |
| `POST /api/v1/me/profiles/{profileId}/group-classes/{eventId}/waitlist-entries` | `joinOwnGroupClassWaitlist` | Join the waiting list of a full group class |
| `GET /api/v1/me/profiles/{profileId}/makeup-credits/{creditId}/group-classes` | `listOwnMakeupClasses` | Find group classes for my make-up credit |
| `POST /api/v1/me/profiles/{profileId}/makeup-credits/{creditId}/group-classes/{eventId}/reservations` | `bookOwnMakeupClass` | Book a group class with my make-up credit |
| `GET /api/v1/me/profiles/{profileId}/personal-trainings` | `listOwnPersonalTrainings` | List my reserved personal training sessions |
| `GET /api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}` | `getOwnPersonalTraining` | Get my personal session and available actions |
| `POST /api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}/cancel` | `cancelOwnPersonalTraining` | Cancel my personal session after confirming its accounting consequence |
| `POST /api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}/disputes` | `raiseOwnPersonalTrainingDispute` | Report a discrepancy within the studio's personal-session dispute window |
| `GET /api/v1/me/profiles/{profileId}/reservations` | `listOwnGroupClassReservations` | List my upcoming group class reservations |
| `GET /api/v1/me/profiles/{profileId}/reservations/{reservationId}` | `getOwnGroupClassReservation` | Get my group class reservation |
| `POST /api/v1/me/profiles/{profileId}/reservations/{reservationId}/cancel` | `cancelOwnGroupClassReservation` | Cancel my group class reservation |
| `GET /api/v1/me/profiles/{profileId}/training-history` | `listOwnTrainingHistory` | List my training history |
| `GET /api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}` | `getOwnWaitlistEntry` | Get my waiting list entry |
| `POST /api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}/cancel` | `leaveOwnGroupClassWaitlist` | Leave the waiting list |
| `POST /api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}/confirm` | `confirmOwnGroupClassWaitlistOffer` | Confirm a place offered from the waiting list |
| `GET /api/v1/me/schedule-events/{eventId}/attendance` | `getOwnEventAttendance` | Get the attendance sheet of my event |
| `PATCH /api/v1/me/schedule-events/{eventId}/attendance` | `markOwnEventAttendance` | Record attendance at my event |
| `GET /api/v1/me/schedule-events/{eventId}/booking-options` | `getOwnEventBookingOptions` | Check booking a participant on my group class |
| `POST /api/v1/me/schedule-events/{eventId}/complete` | `completeOwnEvent` | Mark my event as held |
| `GET /api/v1/me/schedule-events/{eventId}/participants` | `listOwnEventParticipants` | List participants of my event |
| `POST /api/v1/me/schedule-events/{eventId}/reservations` | `bookOwnEventReservation` | Book a participant on my group class |
| `GET /api/v1/me/trainees/overview` | `listOwnTraineeOverviews` | Read my trainees' package and session summaries |
| `GET /api/v1/me/trainees/personal-trainings` | `listOwnTraineesPersonalTrainings` | Read my trainees' personal sessions in a shared calendar |
| `GET /api/v1/me/trainees/{customerId}/makeup-credits` | `listOwnTraineeMakeupCredits` | Read my trainee's make-up credits |
| `GET /api/v1/me/trainees/{customerId}/overview` | `getOwnTraineeOverview` | Read my trainee's packages and session summary |
| `GET /api/v1/me/trainees/{customerId}/personal-trainings` | `listOwnTraineePersonalTrainings` | Read my trainee's personal sessions in a calendar window |
| `GET /api/v1/personal-training-disputes` | `listPersonalTrainingDisputes` | List personal-training disputes |
| `GET /api/v1/personal-training-disputes/{disputeId}` | `getPersonalTrainingDispute` | Get a personal-training dispute |
| `POST /api/v1/personal-training-disputes/{disputeId}/resolve` | `resolvePersonalTrainingDispute` | Decide on a personal-training dispute |
| `GET /api/v1/schedule-events/{eventId}/attendance` | `getEventAttendance` | Get the attendance of an event |
| `GET /api/v1/schedule-events/{eventId}/auto-cancellation` | `getEventAutoCancellation` | Get the automatic cancellation of a group class |
| `PUT /api/v1/schedule-events/{eventId}/auto-cancellation` | `changeEventAutoCancellation` | Force a group class to run |
| `GET /api/v1/schedule-events/{eventId}/booking-options` | `getStaffBookingOptions` | Check booking a participant on a group class |
| `GET /api/v1/schedule-events/{eventId}/reservations` | `listEventReservations` | List the places booked in a group class |
| `POST /api/v1/schedule-events/{eventId}/reservations` | `bookEventReservation` | Book a participant on a group class |
| `GET /api/v1/schedule-events/{eventId}/reservations/{reservationId}` | `getEventReservation` | Get a place booked in a group class |
| `POST /api/v1/schedule-events/{eventId}/reservations/{reservationId}/cancel` | `cancelEventReservation` | Cancel a participant's place in a group class |
| `POST /api/v1/schedule-events/{eventId}/reservations/{reservationId}/correct-attendance` | `correctEventAttendance` | Correct a participant's attendance |
| `GET /api/v1/training-groups/auto-booking` | `listTrainingGroupAutoBookingSummaries` | Summarize the automatic booking of active training groups |
| `GET /api/v1/training-groups/{groupId}/auto-booking` | `getTrainingGroupAutoBooking` | Get the automatic booking of a training group |

</details>

### Techniczne API

<details>
<summary>Operacje (1) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/ping` | `ping` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |

</details>

### Treningi i grupy

<details>
<summary>Operacje (23) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/me/trainees/{customerId}/card` | `getOwnTraineeCard` | Get my trainee's card |
| `PATCH /api/v1/me/trainees/{customerId}/card` | `updateOwnTraineeCard` | Edit my trainee's goals and sport experience |
| `POST /api/v1/me/trainees/{customerId}/health-notes` | `addOwnTraineeHealthNote` | Add a health note to my trainee's card |
| `GET /api/v1/me/trainees/{customerId}/health-notes/{noteId}` | `getOwnTraineeHealthNote` | Get a health note of my trainee |
| `POST /api/v1/me/trainees/{customerId}/health-notes/{noteId}/archive` | `archiveOwnTraineeHealthNote` | Archive a health note that no longer applies |
| `GET /api/v1/me/trainees/{customerId}/profile-history` | `getOwnTraineeProfileHistory` | Get the change history of my trainee's profile |
| `GET /api/v1/training-groups` | `listTrainingGroups` | List training groups |
| `POST /api/v1/training-groups` | `createTrainingGroup` | Create a training group |
| `GET /api/v1/training-groups/settings` | `getTrainingGroupSettings` | Get the studio-wide settings of training groups |
| `PUT /api/v1/training-groups/settings` | `changeTrainingGroupSettings` | Change the studio-wide settings of training groups |
| `GET /api/v1/training-groups/{groupId}` | `getTrainingGroup` | Get a training group |
| `PUT /api/v1/training-groups/{groupId}` | `updateTrainingGroup` | Change a training group's name and booking horizon |
| `GET /api/v1/training-groups/{groupId}/auto-cancellation` | `getTrainingGroupAutoCancellation` | Get the automatic cancellation of a group's classes |
| `PUT /api/v1/training-groups/{groupId}/auto-cancellation` | `changeTrainingGroupAutoCancellation` | Switch the automatic cancellation of a group's classes off |
| `GET /api/v1/training-groups/{groupId}/members` | `listTrainingGroupMembers` | List the members of a training group |
| `POST /api/v1/training-groups/{groupId}/members` | `addTrainingGroupMember` | Add a participant to a training group |
| `DELETE /api/v1/training-groups/{groupId}/members/{membershipId}` | `removeTrainingGroupMember` | Remove a member from a training group |
| `PUT /api/v1/training-groups/{groupId}/members/{membershipId}` | `changeTrainingGroupMember` | Switch a member's automatic booking on or off |
| `GET /api/v1/training-groups/{groupId}/series` | `listTrainingGroupSeries` | List the series of a training group |
| `GET /api/v1/training-groups/{groupId}/series/candidates` | `listTrainingGroupSeriesCandidates` | List the series a training group can take |
| `DELETE /api/v1/training-groups/{groupId}/series/{seriesId}` | `unlinkTrainingGroupSeries` | Unlink a series from a training group |
| `PUT /api/v1/training-groups/{groupId}/series/{seriesId}` | `linkTrainingGroupSeries` | Link a series to a training group |
| `PUT /api/v1/training-groups/{groupId}/status` | `changeTrainingGroupStatus` | Deactivate or reactivate a training group |

</details>

### Zamówienia i płatności testowe

<details>
<summary>Operacje (2) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `POST /api/v1/me/pass-orders/{orderId}/mock-payment` | `payOwnPassOrderWithMock` | Pay for a pass order (simulated) |
| `POST /api/v1/me/profiles/{profileId}/pass-orders` | `placeOwnPassOrder` | Order a pass |

</details>

### Zaproszenia i aktywacja

<details>
<summary>Operacje (3) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `POST /api/v1/invitations` | `invite` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |
| `GET /api/v1/invitations/{token}` | `invitation` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |
| `POST /api/v1/invitations/{token}/accept` | `accept` | Brak osobnego summary; szczegóły w DTO i kontrolerze. |

</details>

### Zastępstwa

<details>
<summary>Operacje (12) — rozwiń</summary>

| Metoda i ścieżka | operationId | Opis z kontraktu |
| --- | --- | --- |
| `GET /api/v1/me/substitution-offers` | `listSubstitutionOffers` | List available substitutions or my offers to take them |
| `GET /api/v1/me/substitution-offers/{id}` | `getSubstitutionOffer` | Read a substitution without participant or private reason data |
| `POST /api/v1/me/substitution-offers/{id}/claim` | `claimSubstitution` | Offer to take the substitution |
| `POST /api/v1/me/substitution-offers/{id}/withdraw` | `withdrawSubstitutionClaim` | Withdraw my pending claim and reopen the offer |
| `POST /api/v1/schedule-events/{eventId}/cancel` | `cancelStudioEvent` | Cancel a future studio event and settle its reservations |
| `GET /api/v1/substitution-requests` | `listStudioSubstitutions` | List substitution requests for the studio |
| `GET /api/v1/substitution-requests/{id}` | `getStudioSubstitution` | Read a studio substitution request |
| `POST /api/v1/substitution-requests/{id}/approve` | `approveSubstitution` | Approve the proposed substitute |
| `POST /api/v1/substitution-requests/{id}/assign` | `assignSubstitution` | Assign a checked replacement directly |
| `GET /api/v1/substitution-requests/{id}/candidates` | `listSubstitutionCandidates` | List candidates with current availability |
| `POST /api/v1/substitution-requests/{id}/close` | `closeSubstitution` | Close the request, leaving the event in its schedule |
| `POST /api/v1/substitution-requests/{id}/reject` | `rejectSubstitution` | Reject this claim and reopen the offer |

</details>

## Operacje poza zakresem generatora

| Operacja | Dostęp i znaczenie |
| --- | --- |
| `GET /actuator/health` | Publiczny healthcheck. Odpowiedź nie jest testem całego przepływu biznesowego. |
| `GET /v3/api-docs`, `GET /swagger-ui.html` | Publiczna specyfikacja i jej interfejs. |
| `POST /internal/jobs/notifications/run` | Google OIDC konta Scheduler. Wykonuje także automatyczne odwołania/zapisy — nie uruchamiać jako próbnego pinga. |

## Granica wersji

Katalog nie obejmuje endpointów kalendarzy zewnętrznych z otwartego PR #303 ani własnego logowania `/api/v1/auth/*`. Brak endpointu w katalogu może również wynikać z filtra `/api/**` dla ścieżki technicznej, dlatego powyższa tabela opisuje wyjątki.

Po zmianie kontrolera lub DTO należy wygenerować kontrakt ponownie. Nie edytować katalogu tak, aby deklarował endpoint, którego nie ma w kodzie.

## Źródła

- [Kontrolery i DTO wersji bazowej](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend).
- [Konfiguracja OpenAPI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml).
- [Konfiguracja bezpieczeństwa użytkowników](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java).
- [Osobna konfiguracja /internal](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java).
