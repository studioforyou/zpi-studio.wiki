# Katalog operacji API

Operacje są pogrupowane według obszarów systemu. Przy każdej podano metodę, ścieżkę, opis z kontraktu i `operationId`. Parametry, schematy żądań i odpowiedzi są dostępne w Swagger UI oraz `/v3/api-docs` uruchomionego backendu.

Zasady integracji opisują [konwencje API](API-Convention), [bezpieczeństwo](Security) i [kody błędów](API-Error-codes).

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
<summary>Operacje (4) - rozwiń</summary>

**GET** `/api/v1/me/profiles/{profileId}/documents`<br>
List my documents and consents<br>
Identyfikator: `listOwnDocuments`.

**GET** `/api/v1/me/profiles/{profileId}/documents/{documentId}`<br>
Read one of my documents<br>
Identyfikator: `getOwnDocument`.

**DELETE** `/api/v1/me/profiles/{profileId}/documents/{documentId}/acceptances`<br>
Withdraw a consent<br>
Identyfikator: `revokeOwnDocument`.

**POST** `/api/v1/me/profiles/{profileId}/documents/{documentId}/acceptances`<br>
Accept a document or give a consent<br>
Identyfikator: `acceptOwnDocument`.

</details>

### Grafik

<details>
<summary>Operacje (37) - rozwiń</summary>

**GET** `/api/v1/me/profiles/{profileId}/schedule-changes`<br>
List the changes of my classes<br>
Identyfikator: `listOwnScheduleChanges`.

**POST** `/api/v1/me/profiles/{profileId}/schedule-changes/dismiss-all`<br>
Close all changes of my classes<br>
Identyfikator: `dismissAllOwnScheduleChanges`.

**POST** `/api/v1/me/profiles/{profileId}/schedule-changes/{noticeId}/dismiss`<br>
Close a change of my class<br>
Identyfikator: `dismissOwnScheduleChange`.

**POST** `/api/v1/me/recurrence-series`<br>
Add a recurring group class to my schedule<br>
Identyfikator: `createOwnRecurrenceSeries`.

**POST** `/api/v1/me/recurrence-series/preview`<br>
Check a recurring group class before adding it<br>
Identyfikator: `previewOwnRecurrenceSeries`.

**GET** `/api/v1/me/schedule-changes`<br>
List the changes of my events as a trainer<br>
Identyfikator: `listOwnStaffScheduleChanges`.

**POST** `/api/v1/me/schedule-changes/dismiss-all`<br>
Close all changes of my events as a trainer<br>
Identyfikator: `dismissAllOwnStaffScheduleChanges`.

**POST** `/api/v1/me/schedule-changes/{noticeId}/dismiss`<br>
Close a change of my event as a trainer<br>
Identyfikator: `dismissOwnStaffScheduleChange`.

**GET** `/api/v1/me/schedule-events`<br>
List my events in a time window<br>
Identyfikator: `listOwnScheduleEvents`.

**POST** `/api/v1/me/schedule-events`<br>
Add a group class to my schedule<br>
Identyfikator: `createOwnScheduleEvent`.

**POST** `/api/v1/me/schedule-events/consultations`<br>
Reserve my time and a room for a consultation<br>
Identyfikator: `createOwnConsultation`.

**POST** `/api/v1/me/schedule-events/consultations/preview`<br>
Check a consultation's room and trainer availability without saving<br>
Identyfikator: `previewOwnConsultation`.

**POST** `/api/v1/me/schedule-events/preview`<br>
Check a group class before adding it<br>
Identyfikator: `previewOwnScheduleEvent`.

**GET** `/api/v1/me/schedule-events/{eventId}`<br>
Get one of my events<br>
Identyfikator: `getOwnScheduleEvent`.

**PUT** `/api/v1/me/schedule-events/{eventId}/reschedule`<br>
Move one of my events to another time or room<br>
Identyfikator: `rescheduleOwnScheduleEvent`.

**POST** `/api/v1/me/schedule-events/{eventId}/reschedule-preview`<br>
Check a new time of one of my events before saving it<br>
Identyfikator: `previewOwnScheduleEventReschedule`.

**GET** `/api/v1/me/schedule-events/{eventId}/substitution-request`<br>
Get the substitution state of one of my events<br>
Identyfikator: `getOwnSubstitutionState`.

**POST** `/api/v1/me/schedule-events/{eventId}/substitution-request`<br>
Request a substitute for an event I lead<br>
Identyfikator: `createOwnSubstitutionRequest`.

**GET** `/api/v1/me/substitution-requests`<br>
List my active substitution requests in a schedule window<br>
Identyfikator: `listOwnSubstitutionRequests`.

**POST** `/api/v1/me/substitution-requests/{requestId}/cancel`<br>
Withdraw my open substitution request<br>
Identyfikator: `cancelOwnSubstitutionRequest`.

**POST** `/api/v1/recurrence-series`<br>
Create a recurring event<br>
Identyfikator: `createRecurrenceSeries`.

**POST** `/api/v1/recurrence-series/preview`<br>
Check a recurring event before creating it<br>
Identyfikator: `previewRecurrenceSeries`.

**GET** `/api/v1/recurrence-series/{seriesId}`<br>
Get a recurring series<br>
Identyfikator: `getRecurrenceSeries`.

**GET** `/api/v1/resources`<br>
List rooms<br>
Identyfikator: `listResources`.

**POST** `/api/v1/resources`<br>
Create a room<br>
Identyfikator: `createResource`.

**GET** `/api/v1/resources/{resourceId}`<br>
Get a room<br>
Identyfikator: `getResource`.

**PATCH** `/api/v1/resources/{resourceId}`<br>
Update or deactivate a room<br>
Identyfikator: `updateResource`.

**GET** `/api/v1/resources/{resourceId}/service-types`<br>
List the service types that may use a room<br>
Identyfikator: `listResourceServiceTypes`.

**GET** `/api/v1/schedule-events`<br>
List events in a time window<br>
Identyfikator: `listScheduleEvents`.

**POST** `/api/v1/schedule-events`<br>
Create a one-off event<br>
Identyfikator: `createScheduleEvent`.

**POST** `/api/v1/schedule-events/preview`<br>
Check a one-off event before creating it<br>
Identyfikator: `previewScheduleEvent`.

**GET** `/api/v1/schedule-events/{eventId}`<br>
Get an event<br>
Identyfikator: `getScheduleEvent`.

**PUT** `/api/v1/schedule-events/{eventId}`<br>
Change one event<br>
Identyfikator: `changeScheduleEvent`.

**PUT** `/api/v1/schedule-events/{eventId}/assignments`<br>
Replace the staff and rooms of an event<br>
Identyfikator: `changeScheduleEventAssignments`.

**POST** `/api/v1/schedule-events/{eventId}/change-preview`<br>
Check a change of one event before saving it<br>
Identyfikator: `previewScheduleEventChange`.

**GET** `/api/v1/schedule-events/{eventId}/history`<br>
Read the history of one calendar occurrence<br>
Identyfikator: `getScheduleEventHistory`.

**POST** `/api/v1/schedule-events/{eventId}/restore-series`<br>
Bring a changed occurrence back to its series<br>
Identyfikator: `restoreScheduleEventSeries`.

</details>

### Kadra

<details>
<summary>Operacje (28) - rozwiń</summary>

**GET** `/api/v1/me/availability`<br>
List my availability<br>
Identyfikator: `listMyAvailability`.

**POST** `/api/v1/me/availability`<br>
Add my availability<br>
Identyfikator: `addMyAvailability`.

**DELETE** `/api/v1/me/availability/{slotId}`<br>
Remove my availability<br>
Identyfikator: `deleteMyAvailability`.

**PATCH** `/api/v1/me/availability/{slotId}`<br>
Change my availability<br>
Identyfikator: `updateMyAvailability`.

**GET** `/api/v1/me/staff-profile`<br>
Get the signed-in trainer's profile<br>
Identyfikator: `getMyStaffProfile`.

**PATCH** `/api/v1/me/staff-profile`<br>
Edit the signed-in trainer's profile<br>
Identyfikator: `updateMyStaffProfile`.

**GET** `/api/v1/me/time-off`<br>
List my time off<br>
Identyfikator: `listOwnTimeOff`.

**POST** `/api/v1/me/time-off`<br>
Request time off<br>
Identyfikator: `requestOwnTimeOff`.

**GET** `/api/v1/me/time-off/substitution-options`<br>
Preview my sessions needing cover during time off<br>
Identyfikator: `previewOwnTimeOffSubstitutions`.

**PATCH** `/api/v1/me/time-off/{timeOffId}`<br>
Change my time-off request<br>
Identyfikator: `updateOwnTimeOff`.

**POST** `/api/v1/me/time-off/{timeOffId}/cancel`<br>
Cancel my time off<br>
Identyfikator: `cancelOwnTimeOff`.

**GET** `/api/v1/me/time-off/{timeOffId}/substitutions`<br>
Read cover selected for my time off<br>
Identyfikator: `getOwnTimeOffSubstitutions`.

**GET** `/api/v1/staff`<br>
List staff members<br>
Identyfikator: `listStaff`.

**GET** `/api/v1/staff/time-off`<br>
List staff time off<br>
Identyfikator: `listStaffTimeOff`.

**POST** `/api/v1/staff/time-off`<br>
Record time off for a staff member<br>
Identyfikator: `recordStaffTimeOff`.

**GET** `/api/v1/staff/time-off/substitution-options`<br>
Preview sessions covered by a time-off period<br>
Identyfikator: `previewStaffTimeOffSubstitutions`.

**POST** `/api/v1/staff/time-off/{timeOffId}/approve`<br>
Approve a time-off request<br>
Identyfikator: `approveStaffTimeOff`.

**POST** `/api/v1/staff/time-off/{timeOffId}/cancel`<br>
Cancel time off<br>
Identyfikator: `cancelStaffTimeOff`.

**POST** `/api/v1/staff/time-off/{timeOffId}/reject`<br>
Reject a time-off request<br>
Identyfikator: `rejectStaffTimeOff`.

**GET** `/api/v1/staff/time-off/{timeOffId}/substitutions`<br>
Read the cover plan of a time-off entry<br>
Identyfikator: `getStaffTimeOffSubstitutions`.

**POST** `/api/v1/staff/time-off/{timeOffId}/substitutions`<br>
Choose sessions and open their substitution offers together<br>
Identyfikator: `selectTimeOffSubstitutions`.

**POST** `/api/v1/staff/time-off/{timeOffId}/substitutions/approve`<br>
Approve selected substitution claims atomically<br>
Identyfikator: `approveTimeOffSubstitutions`.

**POST** `/api/v1/staff/time-off/{timeOffId}/substitutions/assign`<br>
Assign one checked trainer to selected sessions atomically<br>
Identyfikator: `assignTimeOffSubstitutions`.

**POST** `/api/v1/staff/time-off/{timeOffId}/substitutions/candidates`<br>
Check a trainer against every selected session<br>
Identyfikator: `listTimeOffSubstitutionCandidates`.

**GET** `/api/v1/staff/{staffId}/availability`<br>
List a staff member's availability<br>
Identyfikator: `listStaffAvailability`.

**POST** `/api/v1/staff/{staffId}/availability`<br>
Add a staff member's availability<br>
Identyfikator: `addStaffAvailability`.

**DELETE** `/api/v1/staff/{staffId}/availability/{slotId}`<br>
Remove a staff member's availability<br>
Identyfikator: `deleteStaffAvailability`.

**PATCH** `/api/v1/staff/{staffId}/availability/{slotId}`<br>
Change a staff member's availability<br>
Identyfikator: `updateStaffAvailability`.

</details>

### Karnety i odróbki

<details>
<summary>Operacje (21) - rozwiń</summary>

**GET** `/api/v1/customer-passes`<br>
Search participants' passes<br>
Identyfikator: `searchCustomerPasses`.

**GET** `/api/v1/customers/{customerId}/passes`<br>
List a participant's passes<br>
Identyfikator: `listCustomerPasses`.

**POST** `/api/v1/customers/{customerId}/passes`<br>
Assign a pass to a participant<br>
Identyfikator: `assignCustomerPass`.

**GET** `/api/v1/customers/{customerId}/passes/{passId}`<br>
Get a participant's pass<br>
Identyfikator: `getCustomerPass`.

**POST** `/api/v1/customers/{customerId}/passes/{passId}/correct-entries`<br>
Correct a participant's remaining pass entries<br>
Identyfikator: `correctCustomerPassEntries`.

**POST** `/api/v1/customers/{customerId}/passes/{passId}/extend`<br>
Extend a participant's pass<br>
Identyfikator: `extendCustomerPass`.

**GET** `/api/v1/customers/{customerId}/passes/{passId}/history`<br>
Read a participant's pass history<br>
Identyfikator: `getCustomerPassHistory`.

**POST** `/api/v1/customers/{customerId}/passes/{passId}/suspend`<br>
Suspend a participant's pass<br>
Identyfikator: `suspendCustomerPass`.

**POST** `/api/v1/customers/{customerId}/passes/{passId}/suspensions/{suspensionId}/cancel`<br>
Cancel a pass suspension<br>
Identyfikator: `cancelCustomerPassSuspension`.

**GET** `/api/v1/makeup-policies`<br>
List make-up policies<br>
Identyfikator: `listMakeupPolicies`.

**POST** `/api/v1/makeup-policies`<br>
Create a make-up policy<br>
Identyfikator: `createMakeupPolicy`.

**GET** `/api/v1/makeup-policies/{policyId}`<br>
Get a make-up policy<br>
Identyfikator: `getMakeupPolicy`.

**PUT** `/api/v1/makeup-policies/{policyId}`<br>
Replace the terms of a make-up policy<br>
Identyfikator: `updateMakeupPolicy`.

**POST** `/api/v1/makeup-policies/{policyId}/activate`<br>
Activate a make-up policy again<br>
Identyfikator: `activateMakeupPolicy`.

**POST** `/api/v1/makeup-policies/{policyId}/deactivate`<br>
Deactivate a make-up policy<br>
Identyfikator: `deactivateMakeupPolicy`.

**GET** `/api/v1/me/pass-entry-history`<br>
Read entry history of my account<br>
Identyfikator: `listAccountPassEntryHistory`.

**GET** `/api/v1/me/profiles/{profileId}/makeup-credits`<br>
List my available make-up credits<br>
Identyfikator: `listOwnMakeupCredits`.

**GET** `/api/v1/me/profiles/{profileId}/passes`<br>
List my passes<br>
Identyfikator: `listOwnPasses`.

**GET** `/api/v1/me/profiles/{profileId}/passes/{passId}/entry-history`<br>
Read my pass entry history<br>
Identyfikator: `listOwnPassEntryHistory`.

**DELETE** `/api/v1/me/profiles/{profileId}/passes/{passId}/renewal-decline`<br>
Undo declining the renewal of my pass<br>
Identyfikator: `undoOwnPassRenewalDecline`.

**PUT** `/api/v1/me/profiles/{profileId}/passes/{passId}/renewal-decline`<br>
Decline renewing my pass<br>
Identyfikator: `declineOwnPassRenewal`.

</details>

### Klienci

<details>
<summary>Operacje (18) - rozwiń</summary>

**GET** `/api/v1/customers`<br>
Search active participants<br>
Identyfikator: `searchCustomers`.

**GET** `/api/v1/customers/assignable-trainers`<br>
List trainers that can be assigned to participants<br>
Identyfikator: `listAssignableTrainers`.

**GET** `/api/v1/customers/{customerId}/trainers`<br>
List a participant's trainers<br>
Identyfikator: `listCustomerTrainers`.

**POST** `/api/v1/customers/{customerId}/trainers`<br>
Assign a trainer to a participant<br>
Identyfikator: `assignCustomerTrainer`.

**DELETE** `/api/v1/customers/{customerId}/trainers/{staffId}`<br>
Unassign a trainer from a participant<br>
Identyfikator: `unassignCustomerTrainer`.

**GET** `/api/v1/customers/{customerId}/trainers/{staffId}`<br>
Get a participant's trainer<br>
Identyfikator: `getCustomerTrainer`.

**GET** `/api/v1/me/customer-profiles/{profileId}`<br>
Get a profile the client acts for<br>
Identyfikator: `getCustomerProfile`.

**PATCH** `/api/v1/me/customer-profiles/{profileId}`<br>
Edit a profile the client acts for<br>
Identyfikator: `updateCustomerProfile`.

**GET** `/api/v1/me/customer-profiles/{profileId}/interests`<br>
List the service types a profile wants to hear about<br>
Identyfikator: `getCustomerInterests`.

**DELETE** `/api/v1/me/customer-profiles/{profileId}/interests/{serviceTypeId}`<br>
Unmark a service type for a profile<br>
Identyfikator: `removeCustomerInterest`.

**PUT** `/api/v1/me/customer-profiles/{profileId}/interests/{serviceTypeId}`<br>
Mark a service type for a profile<br>
Identyfikator: `addCustomerInterest`.

**GET** `/api/v1/me/trainees`<br>
List my trainees<br>
Identyfikator: `listOwnTrainees`.

**POST** `/api/v1/me/trainees`<br>
Start working with a participant<br>
Identyfikator: `assignOwnTrainee`.

**POST** `/api/v1/me/trainees/invitations`<br>
Create a client account for a new trainee<br>
Identyfikator: `inviteOwnTrainee`.

**DELETE** `/api/v1/me/trainees/{customerId}`<br>
Stop working with a participant<br>
Identyfikator: `unassignOwnTrainee`.

**GET** `/api/v1/me/trainees/{customerId}`<br>
Get my trainee<br>
Identyfikator: `getOwnTrainee`.

**GET** `/api/v1/me/trainees/{customerId}/profile`<br>
Get my trainee's profile<br>
Identyfikator: `getOwnTraineeProfile`.

**GET** `/api/v1/trainers`<br>
List the studio's trainers<br>
Identyfikator: `listTrainers`.

</details>

### Komunikacja

<details>
<summary>Operacje (40) - rozwiń</summary>

**GET** `/api/v1/announcement-templates`<br>
List announcement templates<br>
Identyfikator: `listAnnouncementTemplates`.

**POST** `/api/v1/announcement-templates`<br>
Create an announcement template<br>
Identyfikator: `createAnnouncementTemplate`.

**DELETE** `/api/v1/announcement-templates/{id}`<br>
Delete an announcement template<br>
Identyfikator: `deleteAnnouncementTemplate`.

**GET** `/api/v1/announcement-templates/{id}`<br>
Get an announcement template<br>
Identyfikator: `getAnnouncementTemplate`.

**PATCH** `/api/v1/announcement-templates/{id}`<br>
Change an announcement template<br>
Identyfikator: `updateAnnouncementTemplate`.

**GET** `/api/v1/announcements`<br>
List sent announcements<br>
Identyfikator: `listAnnouncements`.

**POST** `/api/v1/announcements`<br>
Send an announcement<br>
Identyfikator: `sendAnnouncement`.

**POST** `/api/v1/announcements/preview`<br>
Count who an announcement would reach<br>
Identyfikator: `previewAnnouncement`.

**GET** `/api/v1/announcements/{id}`<br>
Get a sent announcement with its recipients<br>
Identyfikator: `getAnnouncement`.

**GET** `/api/v1/me/conversations`<br>
List my conversations<br>
Identyfikator: `listOwnConversations`.

**GET** `/api/v1/me/conversations/clients`<br>
List clients I can write to<br>
Identyfikator: `listMessageableClients`.

**GET** `/api/v1/me/conversations/group-chat-targets`<br>
List groups and classes I can create a chat for<br>
Identyfikator: `listGroupChatTargets`.

**POST** `/api/v1/me/conversations/group-chats`<br>
Create a group or class chat<br>
Identyfikator: `createGroupChat`.

**POST** `/api/v1/me/conversations/trainee`<br>
Write to my client<br>
Identyfikator: `startTraineeConversation`.

**POST** `/api/v1/me/conversations/trainer`<br>
Write to a trainer<br>
Identyfikator: `startTrainerConversation`.

**GET** `/api/v1/me/conversations/trainers`<br>
List trainers I can write to<br>
Identyfikator: `listMessageableTrainers`.

**GET** `/api/v1/me/conversations/unread-count`<br>
Count my unread messages<br>
Identyfikator: `countOwnUnreadMessages`.

**DELETE** `/api/v1/me/conversations/{conversationId}`<br>
Remove a chat from my list<br>
Identyfikator: `hideOwnConversation`.

**GET** `/api/v1/me/conversations/{conversationId}`<br>
Get my conversation<br>
Identyfikator: `getOwnConversation`.

**PATCH** `/api/v1/me/conversations/{conversationId}`<br>
Change a group or class chat<br>
Identyfikator: `updateOwnConversation`.

**GET** `/api/v1/me/conversations/{conversationId}/attachments`<br>
List the photos or files of my conversation<br>
Identyfikator: `listOwnConversationAttachments`.

**GET** `/api/v1/me/conversations/{conversationId}/messages`<br>
List messages<br>
Identyfikator: `listOwnConversationMessages`.

**POST** `/api/v1/me/conversations/{conversationId}/messages`<br>
Send a message<br>
Identyfikator: `sendOwnConversationMessage`.

**DELETE** `/api/v1/me/conversations/{conversationId}/messages/{messageId}`<br>
Delete a message<br>
Identyfikator: `deleteOwnConversationMessage`.

**GET** `/api/v1/me/conversations/{conversationId}/messages/{messageId}/attachments/{attachmentId}`<br>
Download an attachment<br>
Identyfikator: `getOwnConversationMessageAttachment`.

**GET** `/api/v1/me/conversations/{conversationId}/messages/{messageId}/attachments/{attachmentId}/thumbnail`<br>
Download the thumbnail of a photo<br>
Identyfikator: `getOwnConversationMessageAttachmentThumbnail`.

**POST** `/api/v1/me/conversations/{conversationId}/read`<br>
Mark my conversation as read<br>
Identyfikator: `markOwnConversationRead`.

**POST** `/api/v1/me/devices`<br>
Register my device for push notifications<br>
Identyfikator: `registerOwnDevice`.

**DELETE** `/api/v1/me/devices/{token}`<br>
Unregister my device<br>
Identyfikator: `unregisterOwnDevice`.

**GET** `/api/v1/me/notification-preferences`<br>
List my notification preferences<br>
Identyfikator: `listOwnNotificationPreferences`.

**PUT** `/api/v1/me/notification-preferences`<br>
Change my notification preferences<br>
Identyfikator: `updateOwnNotificationPreferences`.

**GET** `/api/v1/me/notifications`<br>
List my notifications<br>
Identyfikator: `listOwnNotifications`.

**POST** `/api/v1/me/notifications/read-all`<br>
Mark all my notifications read<br>
Identyfikator: `markAllOwnNotificationsRead`.

**GET** `/api/v1/me/notifications/unread-count`<br>
Count my unread notifications<br>
Identyfikator: `countOwnUnreadNotifications`.

**POST** `/api/v1/me/notifications/{notificationId}/read`<br>
Mark my notification read<br>
Identyfikator: `markOwnNotificationRead`.

**GET** `/api/v1/notification-history`<br>
List sent notifications<br>
Identyfikator: `listNotificationHistory`.

**GET** `/api/v1/notification-history/{id}`<br>
Get a sent notification with its delivery attempts<br>
Identyfikator: `getNotificationHistory`.

**GET** `/api/v1/notification-types`<br>
List notification types and their settings<br>
Identyfikator: `listNotificationTypes`.

**GET** `/api/v1/notification-types/{code}`<br>
Get a notification type's settings<br>
Identyfikator: `getNotificationType`.

**PATCH** `/api/v1/notification-types/{code}`<br>
Change a notification type's settings<br>
Identyfikator: `updateNotificationType`.

</details>

### Konfiguracja studia

<details>
<summary>Operacje (1) - rozwiń</summary>

**GET** `/api/v1/studio`<br>
Get studio settings<br>
Identyfikator: `getStudio`.

</details>

### Konta i uprawnienia

<details>
<summary>Operacje (21) - rozwiń</summary>

**GET** `/api/v1/account-history`<br>
Search the history of account statuses, roles and permissions<br>
Identyfikator: `searchAccountHistory`.

**GET** `/api/v1/account-history/actors`<br>
List the people who changed accounts<br>
Identyfikator: `listAccountHistoryActors`.

**GET** `/api/v1/accounts`<br>
Search people with accounts<br>
Identyfikator: `searchAccounts`.

**DELETE** `/api/v1/accounts/{accountId}`<br>
Close (delete) an account<br>
Identyfikator: `closeAccount`.

**GET** `/api/v1/accounts/{accountId}`<br>
Get an account<br>
Identyfikator: `getAccount`.

**PUT** `/api/v1/accounts/{accountId}`<br>
Update an account's personal and contact details<br>
Identyfikator: `updateAccount`.

**PUT** `/api/v1/accounts/{accountId}/children/{childProfileId}`<br>
Update a child of an account<br>
Identyfikator: `updateAccountChild`.

**GET** `/api/v1/accounts/{accountId}/permission-overrides`<br>
List the account's permission overrides<br>
Identyfikator: `listAccountPermissionOverrides`.

**POST** `/api/v1/accounts/{accountId}/permission-overrides`<br>
Give a permission to the account or take it away<br>
Identyfikator: `addAccountPermissionOverride`.

**DELETE** `/api/v1/accounts/{accountId}/permission-overrides/{permissionCode}`<br>
Remove a permission override from the account<br>
Identyfikator: `removeAccountPermissionOverride`.

**GET** `/api/v1/accounts/{accountId}/permissions`<br>
List the account's effective permissions<br>
Identyfikator: `listAccountPermissions`.

**POST** `/api/v1/accounts/{accountId}/reactivate`<br>
Reactivate a suspended account<br>
Identyfikator: `reactivateAccount`.

**GET** `/api/v1/accounts/{accountId}/roles`<br>
List the account's roles<br>
Identyfikator: `listAccountRoles`.

**POST** `/api/v1/accounts/{accountId}/roles`<br>
Grant a role to the account<br>
Identyfikator: `grantAccountRole`.

**DELETE** `/api/v1/accounts/{accountId}/roles/{roleCode}`<br>
Revoke a role from the account<br>
Identyfikator: `revokeAccountRole`.

**PUT** `/api/v1/accounts/{accountId}/staff-profile`<br>
Update an account's staff profile<br>
Identyfikator: `updateAccountStaffProfile`.

**POST** `/api/v1/accounts/{accountId}/suspend`<br>
Suspend an active account<br>
Identyfikator: `suspendAccount`.

**POST** `/api/v1/admin-accounts`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `create`.

**GET** `/api/v1/me`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `me`.

**GET** `/api/v1/permissions`<br>
List permissions<br>
Identyfikator: `listPermissions`.

**GET** `/api/v1/roles`<br>
List roles with their default permissions<br>
Identyfikator: `listRoles`.

</details>

### Oferta

<details>
<summary>Operacje (15) - rozwiń</summary>

**GET** `/api/v1/pass-products`<br>
List pass products<br>
Identyfikator: `listPassProducts`.

**POST** `/api/v1/pass-products`<br>
Create a pass product with its variants<br>
Identyfikator: `createPassProduct`.

**GET** `/api/v1/pass-products/{productId}`<br>
Get a pass product<br>
Identyfikator: `getPassProduct`.

**PATCH** `/api/v1/pass-products/{productId}`<br>
Update a pass product<br>
Identyfikator: `updatePassProduct`.

**POST** `/api/v1/pass-products/{productId}/archive`<br>
Archive a pass product<br>
Identyfikator: `archivePassProduct`.

**POST** `/api/v1/pass-products/{productId}/restore`<br>
Put an archived pass product back on sale<br>
Identyfikator: `restorePassProduct`.

**POST** `/api/v1/pass-products/{productId}/variants`<br>
Add a variant to a pass product<br>
Identyfikator: `addPassProductVariant`.

**GET** `/api/v1/pass-products/{productId}/variants/{variantId}`<br>
Get a pass product variant<br>
Identyfikator: `getPassProductVariant`.

**POST** `/api/v1/pass-products/{productId}/variants/{variantId}/change-price`<br>
Change the price of a variant<br>
Identyfikator: `changePassProductVariantPrice`.

**POST** `/api/v1/pass-products/{productId}/variants/{variantId}/deactivate`<br>
Take a variant off sale<br>
Identyfikator: `deactivatePassProductVariant`.

**GET** `/api/v1/service-types`<br>
List service types<br>
Identyfikator: `listServiceTypes`.

**POST** `/api/v1/service-types`<br>
Create a service type<br>
Identyfikator: `createServiceType`.

**GET** `/api/v1/service-types/booking-defaults`<br>
Read studio defaults for service booking rules<br>
Identyfikator: `getServiceBookingDefaults`.

**GET** `/api/v1/service-types/{serviceTypeId}`<br>
Get a service type<br>
Identyfikator: `getServiceType`.

**PATCH** `/api/v1/service-types/{serviceTypeId}`<br>
Update a service type<br>
Identyfikator: `updateServiceType`.

</details>

### Raporty i rozliczenia

<details>
<summary>Operacje (15) - rozwiń</summary>

**GET** `/api/v1/reports/booking-outcomes`<br>
Report no-shows and cancellations<br>
Identyfikator: `getBookingOutcomes`.

**GET** `/api/v1/reports/class-attendance`<br>
Report attendance and occupancy of group classes<br>
Identyfikator: `getClassAttendance`.

**GET** `/api/v1/reports/customer-activity`<br>
Count active and new customers<br>
Identyfikator: `getCustomerActivity`.

**GET** `/api/v1/reports/lapsed-customers`<br>
List customers who stopped coming<br>
Identyfikator: `getLapsedCustomers`.

**GET** `/api/v1/reports/pass-sales`<br>
Report passes sold by kind, product and price variant<br>
Identyfikator: `getPassSales`.

**GET** `/api/v1/reports/trainer-hours`<br>
Report instructors' worked hours<br>
Identyfikator: `getTrainerHours`.

**GET** `/api/v1/trainer-settlements`<br>
List saved monthly trainer settlements<br>
Identyfikator: `listTrainerSettlements`.

**POST** `/api/v1/trainer-settlements`<br>
Approve a monthly settlement from reviewed hours<br>
Identyfikator: `approveTrainerSettlement`.

**GET** `/api/v1/trainer-settlements/export`<br>
Export saved settlements from one consistent database snapshot<br>
Identyfikator: `exportTrainerSettlements`.

**GET** `/api/v1/trainer-settlements/preview`<br>
Review current hours before approving a settlement<br>
Identyfikator: `previewTrainerSettlement`.

**GET** `/api/v1/trainer-settlements/{id}`<br>
Read saved hours, revisions and payout ledger<br>
Identyfikator: `getTrainerSettlement`.

**POST** `/api/v1/trainer-settlements/{id}/payouts`<br>
Record a manual payout without sending money<br>
Identyfikator: `recordTrainerPayout`.

**POST** `/api/v1/trainer-settlements/{id}/payouts/{payoutId}/reversal`<br>
Withdraw an incorrect ledger entry, preserving its history<br>
Identyfikator: `reverseTrainerPayout`.

**GET** `/api/v1/trainer-settlements/{id}/preview`<br>
Review refreshed hours in the settlement's fixed currency<br>
Identyfikator: `previewTrainerSettlementRevision`.

**POST** `/api/v1/trainer-settlements/{id}/revisions`<br>
Append an explained settlement correction<br>
Identyfikator: `reviseTrainerSettlement`.

</details>

### Rezerwacje i obecność

<details>
<summary>Operacje (45) - rozwiń</summary>

**POST** `/api/v1/me/personal-trainings`<br>
Plan my private personal session and book its participant<br>
Identyfikator: `createOwnPersonalTraining`.

**POST** `/api/v1/me/personal-trainings/preview`<br>
Check a personal session, participant requirements and eligible passes without saving<br>
Identyfikator: `previewOwnPersonalTrainingPlan`.

**GET** `/api/v1/me/profiles/{profileId}/group-classes`<br>
Browse group classes<br>
Identyfikator: `listOwnGroupClassOffer`.

**GET** `/api/v1/me/profiles/{profileId}/group-classes/{eventId}`<br>
Get a group class<br>
Identyfikator: `getOwnGroupClassOffer`.

**GET** `/api/v1/me/profiles/{profileId}/group-classes/{eventId}/participants`<br>
List co-participants in my booked group class<br>
Identyfikator: `listOwnGroupClassParticipants`.

**POST** `/api/v1/me/profiles/{profileId}/group-classes/{eventId}/reservations`<br>
Book a group class<br>
Identyfikator: `bookOwnGroupClass`.

**POST** `/api/v1/me/profiles/{profileId}/group-classes/{eventId}/waitlist-entries`<br>
Join the waiting list of a full group class<br>
Identyfikator: `joinOwnGroupClassWaitlist`.

**GET** `/api/v1/me/profiles/{profileId}/makeup-credits/{creditId}/group-classes`<br>
Find group classes for my make-up credit<br>
Identyfikator: `listOwnMakeupClasses`.

**POST** `/api/v1/me/profiles/{profileId}/makeup-credits/{creditId}/group-classes/{eventId}/reservations`<br>
Book a group class with my make-up credit<br>
Identyfikator: `bookOwnMakeupClass`.

**GET** `/api/v1/me/profiles/{profileId}/personal-trainings`<br>
List my reserved personal training sessions<br>
Identyfikator: `listOwnPersonalTrainings`.

**GET** `/api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}`<br>
Get my personal session and available actions<br>
Identyfikator: `getOwnPersonalTraining`.

**POST** `/api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}/cancel`<br>
Cancel my personal session after confirming its accounting consequence<br>
Identyfikator: `cancelOwnPersonalTraining`.

**POST** `/api/v1/me/profiles/{profileId}/personal-trainings/{reservationId}/disputes`<br>
Report a discrepancy within the studio's personal-session dispute window<br>
Identyfikator: `raiseOwnPersonalTrainingDispute`.

**GET** `/api/v1/me/profiles/{profileId}/reservations`<br>
List my upcoming group class reservations<br>
Identyfikator: `listOwnGroupClassReservations`.

**GET** `/api/v1/me/profiles/{profileId}/reservations/{reservationId}`<br>
Get my group class reservation<br>
Identyfikator: `getOwnGroupClassReservation`.

**POST** `/api/v1/me/profiles/{profileId}/reservations/{reservationId}/cancel`<br>
Cancel my group class reservation<br>
Identyfikator: `cancelOwnGroupClassReservation`.

**GET** `/api/v1/me/profiles/{profileId}/training-history`<br>
List my training history<br>
Identyfikator: `listOwnTrainingHistory`.

**GET** `/api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}`<br>
Get my waiting list entry<br>
Identyfikator: `getOwnWaitlistEntry`.

**POST** `/api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}/cancel`<br>
Leave the waiting list<br>
Identyfikator: `leaveOwnGroupClassWaitlist`.

**POST** `/api/v1/me/profiles/{profileId}/waitlist-entries/{entryId}/confirm`<br>
Confirm a place offered from the waiting list<br>
Identyfikator: `confirmOwnGroupClassWaitlistOffer`.

**GET** `/api/v1/me/schedule-events/{eventId}/attendance`<br>
Get the attendance sheet of my event<br>
Identyfikator: `getOwnEventAttendance`.

**PATCH** `/api/v1/me/schedule-events/{eventId}/attendance`<br>
Record attendance at my event<br>
Identyfikator: `markOwnEventAttendance`.

**GET** `/api/v1/me/schedule-events/{eventId}/booking-options`<br>
Check booking a participant on my group class<br>
Identyfikator: `getOwnEventBookingOptions`.

**POST** `/api/v1/me/schedule-events/{eventId}/complete`<br>
Mark my event as held<br>
Identyfikator: `completeOwnEvent`.

**GET** `/api/v1/me/schedule-events/{eventId}/participants`<br>
List participants of my event<br>
Identyfikator: `listOwnEventParticipants`.

**POST** `/api/v1/me/schedule-events/{eventId}/reservations`<br>
Book a participant on my group class<br>
Identyfikator: `bookOwnEventReservation`.

**GET** `/api/v1/me/trainees/overview`<br>
Read my trainees' package and session summaries<br>
Identyfikator: `listOwnTraineeOverviews`.

**GET** `/api/v1/me/trainees/personal-trainings`<br>
Read my trainees' personal sessions in a shared calendar<br>
Identyfikator: `listOwnTraineesPersonalTrainings`.

**GET** `/api/v1/me/trainees/{customerId}/makeup-credits`<br>
Read my trainee's make-up credits<br>
Identyfikator: `listOwnTraineeMakeupCredits`.

**GET** `/api/v1/me/trainees/{customerId}/overview`<br>
Read my trainee's packages and session summary<br>
Identyfikator: `getOwnTraineeOverview`.

**GET** `/api/v1/me/trainees/{customerId}/personal-trainings`<br>
Read my trainee's personal sessions in a calendar window<br>
Identyfikator: `listOwnTraineePersonalTrainings`.

**GET** `/api/v1/personal-training-disputes`<br>
List personal-training disputes<br>
Identyfikator: `listPersonalTrainingDisputes`.

**GET** `/api/v1/personal-training-disputes/{disputeId}`<br>
Get a personal-training dispute<br>
Identyfikator: `getPersonalTrainingDispute`.

**POST** `/api/v1/personal-training-disputes/{disputeId}/resolve`<br>
Decide on a personal-training dispute<br>
Identyfikator: `resolvePersonalTrainingDispute`.

**GET** `/api/v1/schedule-events/{eventId}/attendance`<br>
Get the attendance of an event<br>
Identyfikator: `getEventAttendance`.

**GET** `/api/v1/schedule-events/{eventId}/auto-cancellation`<br>
Get the automatic cancellation of a group class<br>
Identyfikator: `getEventAutoCancellation`.

**PUT** `/api/v1/schedule-events/{eventId}/auto-cancellation`<br>
Force a group class to run<br>
Identyfikator: `changeEventAutoCancellation`.

**GET** `/api/v1/schedule-events/{eventId}/booking-options`<br>
Check booking a participant on a group class<br>
Identyfikator: `getStaffBookingOptions`.

**GET** `/api/v1/schedule-events/{eventId}/reservations`<br>
List the places booked in a group class<br>
Identyfikator: `listEventReservations`.

**POST** `/api/v1/schedule-events/{eventId}/reservations`<br>
Book a participant on a group class<br>
Identyfikator: `bookEventReservation`.

**GET** `/api/v1/schedule-events/{eventId}/reservations/{reservationId}`<br>
Get a place booked in a group class<br>
Identyfikator: `getEventReservation`.

**POST** `/api/v1/schedule-events/{eventId}/reservations/{reservationId}/cancel`<br>
Cancel a participant's place in a group class<br>
Identyfikator: `cancelEventReservation`.

**POST** `/api/v1/schedule-events/{eventId}/reservations/{reservationId}/correct-attendance`<br>
Correct a participant's attendance<br>
Identyfikator: `correctEventAttendance`.

**GET** `/api/v1/training-groups/auto-booking`<br>
Summarize the automatic booking of active training groups<br>
Identyfikator: `listTrainingGroupAutoBookingSummaries`.

**GET** `/api/v1/training-groups/{groupId}/auto-booking`<br>
Get the automatic booking of a training group<br>
Identyfikator: `getTrainingGroupAutoBooking`.

</details>

### Techniczne API

<details>
<summary>Operacje (1) - rozwiń</summary>

**GET** `/api/ping`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `ping`.

</details>

### Treningi i grupy

<details>
<summary>Operacje (23) - rozwiń</summary>

**GET** `/api/v1/me/trainees/{customerId}/card`<br>
Get my trainee's card<br>
Identyfikator: `getOwnTraineeCard`.

**PATCH** `/api/v1/me/trainees/{customerId}/card`<br>
Edit my trainee's goals and sport experience<br>
Identyfikator: `updateOwnTraineeCard`.

**POST** `/api/v1/me/trainees/{customerId}/health-notes`<br>
Add a health note to my trainee's card<br>
Identyfikator: `addOwnTraineeHealthNote`.

**GET** `/api/v1/me/trainees/{customerId}/health-notes/{noteId}`<br>
Get a health note of my trainee<br>
Identyfikator: `getOwnTraineeHealthNote`.

**POST** `/api/v1/me/trainees/{customerId}/health-notes/{noteId}/archive`<br>
Archive a health note that no longer applies<br>
Identyfikator: `archiveOwnTraineeHealthNote`.

**GET** `/api/v1/me/trainees/{customerId}/profile-history`<br>
Get the change history of my trainee's profile<br>
Identyfikator: `getOwnTraineeProfileHistory`.

**GET** `/api/v1/training-groups`<br>
List training groups<br>
Identyfikator: `listTrainingGroups`.

**POST** `/api/v1/training-groups`<br>
Create a training group<br>
Identyfikator: `createTrainingGroup`.

**GET** `/api/v1/training-groups/settings`<br>
Get the studio-wide settings of training groups<br>
Identyfikator: `getTrainingGroupSettings`.

**PUT** `/api/v1/training-groups/settings`<br>
Change the studio-wide settings of training groups<br>
Identyfikator: `changeTrainingGroupSettings`.

**GET** `/api/v1/training-groups/{groupId}`<br>
Get a training group<br>
Identyfikator: `getTrainingGroup`.

**PUT** `/api/v1/training-groups/{groupId}`<br>
Change a training group's name and booking horizon<br>
Identyfikator: `updateTrainingGroup`.

**GET** `/api/v1/training-groups/{groupId}/auto-cancellation`<br>
Get the automatic cancellation of a group's classes<br>
Identyfikator: `getTrainingGroupAutoCancellation`.

**PUT** `/api/v1/training-groups/{groupId}/auto-cancellation`<br>
Switch the automatic cancellation of a group's classes off<br>
Identyfikator: `changeTrainingGroupAutoCancellation`.

**GET** `/api/v1/training-groups/{groupId}/members`<br>
List the members of a training group<br>
Identyfikator: `listTrainingGroupMembers`.

**POST** `/api/v1/training-groups/{groupId}/members`<br>
Add a participant to a training group<br>
Identyfikator: `addTrainingGroupMember`.

**DELETE** `/api/v1/training-groups/{groupId}/members/{membershipId}`<br>
Remove a member from a training group<br>
Identyfikator: `removeTrainingGroupMember`.

**PUT** `/api/v1/training-groups/{groupId}/members/{membershipId}`<br>
Switch a member's automatic booking on or off<br>
Identyfikator: `changeTrainingGroupMember`.

**GET** `/api/v1/training-groups/{groupId}/series`<br>
List the series of a training group<br>
Identyfikator: `listTrainingGroupSeries`.

**GET** `/api/v1/training-groups/{groupId}/series/candidates`<br>
List the series a training group can take<br>
Identyfikator: `listTrainingGroupSeriesCandidates`.

**DELETE** `/api/v1/training-groups/{groupId}/series/{seriesId}`<br>
Unlink a series from a training group<br>
Identyfikator: `unlinkTrainingGroupSeries`.

**PUT** `/api/v1/training-groups/{groupId}/series/{seriesId}`<br>
Link a series to a training group<br>
Identyfikator: `linkTrainingGroupSeries`.

**PUT** `/api/v1/training-groups/{groupId}/status`<br>
Deactivate or reactivate a training group<br>
Identyfikator: `changeTrainingGroupStatus`.

</details>

### Zamówienia i płatności testowe

<details>
<summary>Operacje (2) - rozwiń</summary>

**POST** `/api/v1/me/pass-orders/{orderId}/mock-payment`<br>
Pay for a pass order (simulated)<br>
Identyfikator: `payOwnPassOrderWithMock`.

**POST** `/api/v1/me/profiles/{profileId}/pass-orders`<br>
Order a pass<br>
Identyfikator: `placeOwnPassOrder`.

</details>

### Zaproszenia i aktywacja

<details>
<summary>Operacje (3) - rozwiń</summary>

**POST** `/api/v1/invitations`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `invite`.

**GET** `/api/v1/invitations/{token}`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `invitation`.

**POST** `/api/v1/invitations/{token}/accept`<br>
Brak osobnego summary; szczegóły w DTO i kontrolerze.<br>
Identyfikator: `accept`.

</details>

### Zastępstwa

<details>
<summary>Operacje (12) - rozwiń</summary>

**GET** `/api/v1/me/substitution-offers`<br>
List available substitutions or my offers to take them<br>
Identyfikator: `listSubstitutionOffers`.

**GET** `/api/v1/me/substitution-offers/{id}`<br>
Read a substitution without participant or private reason data<br>
Identyfikator: `getSubstitutionOffer`.

**POST** `/api/v1/me/substitution-offers/{id}/claim`<br>
Offer to take the substitution<br>
Identyfikator: `claimSubstitution`.

**POST** `/api/v1/me/substitution-offers/{id}/withdraw`<br>
Withdraw my pending claim and reopen the offer<br>
Identyfikator: `withdrawSubstitutionClaim`.

**POST** `/api/v1/schedule-events/{eventId}/cancel`<br>
Cancel a future studio event and settle its reservations<br>
Identyfikator: `cancelStudioEvent`.

**GET** `/api/v1/substitution-requests`<br>
List substitution requests for the studio<br>
Identyfikator: `listStudioSubstitutions`.

**GET** `/api/v1/substitution-requests/{id}`<br>
Read a studio substitution request<br>
Identyfikator: `getStudioSubstitution`.

**POST** `/api/v1/substitution-requests/{id}/approve`<br>
Approve the proposed substitute<br>
Identyfikator: `approveSubstitution`.

**POST** `/api/v1/substitution-requests/{id}/assign`<br>
Assign a checked replacement directly<br>
Identyfikator: `assignSubstitution`.

**GET** `/api/v1/substitution-requests/{id}/candidates`<br>
List candidates with current availability<br>
Identyfikator: `listSubstitutionCandidates`.

**POST** `/api/v1/substitution-requests/{id}/close`<br>
Close the request, leaving the event in its schedule<br>
Identyfikator: `closeSubstitution`.

**POST** `/api/v1/substitution-requests/{id}/reject`<br>
Reject this claim and reopen the offer<br>
Identyfikator: `rejectSubstitution`.

</details>

## Operacje techniczne

| Operacja | Dostęp i zastosowanie |
| --- | --- |
| `GET /actuator/health` | Publiczny stan dostępności komponentów aplikacji. |
| `GET /v3/api-docs`, `GET /swagger-ui.html` | Publiczna specyfikacja i jej interfejs. |
| `POST /internal/jobs/notifications/run` | Zadania okresowe wywoływane przez Cloud Scheduler z Google OIDC. Obejmują automatyczne odwołania, zapisy i powiadomienia. |

## Źródła

- [Kontrolery i DTO](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend).
- [Konfiguracja OpenAPI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml).
- [Konfiguracja bezpieczeństwa użytkowników](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java).
- [Osobna konfiguracja /internal](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java).
