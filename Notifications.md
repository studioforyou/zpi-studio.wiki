# Notifications

How the studio sends notifications to the mobile app, and how to add a new kind of notification. 

## 1. What a notification is

A notification is one message for one **account**. It is always stored in the account's **in-app inbox** (`notification` table). It is also sent as a **push** (Firebase Cloud Messaging, [ADR-006](ADR-decisions)) to every device the account is signed in on.

Push is the only channel. E-mail and SMS notifications are not part of the design yet.

| Concept | Where | Meaning |
| --- | --- | --- |
| Type | `notification_type` row + `NotificationType` constant | What the notification is about, e.g. `CLASS_REMINDER`. |
| Settings | Web panel: **Komunikacja → Powiadomienia** | Per type: on/off, push title and text, and reminder times for a timed type. |
| Template | `notification_template` (channel `PUSH`, locale `pl`) | Title and text with `{{placeholders}}`, edited by the administrator. |
| Recipient | `notification.recipient_id`, `recipient_role` | The account that gets it, and the role it concerns. |
| Subject | `notification.subject_customer_id` | The participant it is about when that is not the recipient, e.g. a child. |
| Device | `device_token` | An FCM token of a signed-in app. |
| Delivery | `notification_delivery` | One row per push attempt: `SENT`, `FAILED`, `TOKEN_INVALID` or `NO_DEVICE`. |

## 2. Rules

**Who gets it**
- An adult's notification goes to their own account.
- A child's notification goes to every active guardian.

**How the title shows what it concerns.** The backend adds a prefix in front of the template title:
- A guardian (an account with children) always sees the participant's first name, also for their own classes: `Monika: …`, `Zosia: …`.
- An account with several roles sees the role first: `Klient · Zosia: …`, `Trener: …`.
- An account with one role and no children gets the plain title.

**Inbox per role.** The inbox shows only the active role's notifications. The unread count is per role too.

**Sent once.** Every notification has a `dedup_key`, unique for its source and recipient, e.g. `CLASS_REMINDER:<reservation>:<minutes>:<account>`. A job or event that runs twice never creates or sends a notification twice.

**Turned off means not created.** While the administrator has a type switched off, nothing of that type is created, also not in the inbox. Switching it on again does not send the missed ones later.

**Templates use Polish placeholder names**, e.g. `{{zajęcia}}`, `{{ile przed}}`, because the studio administrator writes them, not a developer. The panel inserts placeholders with buttons, shows a preview with example values, and rejects unknown placeholders. The backend rejects them too.

## 3. Two ways a notification is created

```mermaid
flowchart LR
    subgraph Timed["Timed (e.g. class reminder)"]
        CS["Cloud Scheduler, every 5 min"] -->|"POST /internal/jobs/notifications/run (OIDC)"| J["NotificationJobs"]
        J --> R["ClassReminders: what is due now"]
    end
    subgraph Event["Right after an event (e.g. class cancelled)"]
        M["Business module"] -->|"publishes domain event in its transaction"| L["communication listener (@Async, after commit)"]
    end
    R --> N["Notifications.notifyNow"]
    L --> N
    N -->|"applies settings, template, labels, dedup_key"| DB[("notification")]
    N --> D["NotificationDispatcher"]
    D -->|"PushSender: FCM or LOG"| P["Devices"]
    D --> DL[("notification_delivery")]
```

### 3.1 Timed notifications: the notification job

Use this when a notification depends on **time**, e.g. "2 hours before the class".

Cloud Run scales to zero and has no CPU between requests, so the backend cannot run its own timers in the cloud. Every 5 minutes **Cloud Scheduler** calls `POST /internal/jobs/notifications/run` with a Google-signed OIDC token of the `zpi-scheduler-<env>` service account. `/internal/**` has its own security chain and accepts only that token. One run:

1. creates and sends what is due now (today: class reminders),
2. retries failed pushes (after 2 minutes, at most 3 failed attempts, only within 12 hours),
3. re-delivers domain events whose listener did not finish (older than 2 minutes).

Each part runs independently, so one failing part does not stop the others.

**Lead times.** A timed type has 1 to 5 reminder times (`notification_lead_time`, 5 minutes to 14 days), set by the administrator. Defaults come from the migration. A reminder is sent in a 30-minute window after `start - lead time`, so a missed job run is caught up by the next one. It is sent only if the reservation already existed at that moment: booking 1 hour before a class does not trigger the 24-hour reminder.

**Locally** (Docker Compose) there is no Cloud Scheduler. `JOBS_LOCAL_SCHEDULER_ENABLED=true` runs the same job inside the backend: 1 minute after start, then every 5 minutes.

Why not a timer in the backend on Cloud Run, even with `min_instances = 1`? Without requests the instance gets no CPU, so a timer would fire late or not at all. With CPU always allocated (`cpu_idle = false`) it would work, but the instance is then billed all day. It would also run once per instance and so need a lock. Cloud Scheduler is practically free, always runs the job once, and logs every run.

### 3.2 Notifications right after an event

Use this when something **happened**, e.g. a class was cancelled or a spot became free.

1. The business module publishes a domain event in its own transaction (`ApplicationEventPublisher`).
2. Spring Modulith stores the event in `event_publication` in the same transaction.
3. A listener in `communication` runs in the background after the commit (`@Async @TransactionalEventListener`) and calls `Notifications.notifyNow`.
4. When the listener returns, the publication is completed and removed.

The listener is asynchronous on purpose. The user's request has already succeeded when the change was saved, so an FCM error must not turn it into an error response. If the listener fails or the instance stops, the publication stays incomplete and the job re-delivers it. `dedup_key` stops a re-delivered event from notifying anyone twice.

Edge case: if Cloud Run freezes the instance in the middle of a push, the same push can reach the phone twice. The inbox still has one notification.

The pattern is in `NotificationEventsConfiguration` (backend) and the backend README. No event-driven type is implemented yet. 

## 4. Mobile app

- **Device registration.** After sign-in the app asks for permission and registers its FCM token (`POST /api/v1/me/devices`). It registers again when the token changes. Before sign-out it removes the token (`DELETE /api/v1/me/devices/{token}`). A token belongs to the account that registered it last. Tokens FCM reports as invalid are revoked.
- **Tapping a push** opens the screen for its type, based on the push `data` (`type`, `notificationId` and type-specific ids). A class reminder opens **Mój grafik** of the participant and switches to the child's profile if needed. Other types open the notifications screen. The notification is marked read.
- **App in the foreground.** Android shows no system notification while the app is open. The app shows a snack bar with **Pokaż** instead and refreshes the inbox.
- **Inbox.** The bell in the top right corner of the **Wiadomości** tab opens the **Powiadomienia** screen. It shows the active role's notifications, with **Oznacz wszystkie jako przeczytane** in the top right corner. The unread count is on the bell and on the tab.
- **iOS.** The Dart code is ready, but iOS push needs a paid Apple Developer account, which the MVP does not have. Without the native setup the app silently skips registration on iOS. `mobile/README.md` lists the three steps to do after buying the account.

## 5. How to add a new notification type

Example: `CLASS_CANCELLED`, "your class was cancelled". Do the steps in this order.

### Backend
1. **Migration** (next free `V<n>__...sql`). Insert:
   - the `notification_type` row (id, code, description, `is_enabled`, `default_channels = 'PUSH'`),
   - the default `notification_template` (channel `PUSH`, locale `pl`, title and text with Polish placeholders),
   - for a timed type, the default `notification_lead_time` rows.
2. **`NotificationType`**: add the constant with its id, `timed` flag and placeholders. Each placeholder has a Polish name and an English description of what the backend puts there. The admin API (`GET`/`PATCH /api/v1/notification-types`) and validation pick it up automatically.
3. **The source:**
   - *Event type:* the business module publishes an event (a record in its public API, e.g. `scheduling.ClassCancelled`). In `communication` add a listener as in `NotificationEventsConfiguration`. It finds the recipients and calls `notifications.notifyNow(...)`.
   - *Timed type:* add a class like `ClassReminders` that finds what is due at `now`, and call it from `NotificationJobs.run()` as its own `safely(...)` part.
4. **Recipients:** use `CustomerProfiles.notificationRecipients(...)` for participants. It returns the adult's own account or the children's guardians, with `forChild`, `firstName` and `guardian`. Pass `subjectCustomerId` only for a child, and `subjectName` when `guardian` is true, so the title rules in section 2 apply.
5. **`NotificationRequest`:**
   - a `dedupKey` that starts with the type and is unique per source and recipient, e.g. `CLASS_CANCELLED:<occurrence>:<account>`,
   - `values` for every placeholder,
   - `data` with what the app needs to open the right screen (ids as strings),
   - `scheduledFor` (`now` for an event).
6. **Tests:** check the recipients and titles, that nothing is created while the type is off, and that a repeated job or event creates nothing new. See `NotificationTests` and `NotificationEventTests`.

### Web panel
7. In `web/src/shared/i18n/pl.ts`, under `communication.notifications`:
   - `types.<CODE>`: Polish name and description,
   - `placeholders.<CODE>.<name>`: `label` (the button), `description` (the tooltip) and `example` (the preview value).

   Without them the panel still works but shows the code and the backend's English descriptions.

### Mobile app
8. In `mobile/lib/app/push/push_notifications.dart` (`open`), route the new `type` to its screen using `data`. Without it the tap opens the notifications screen. Optionally give it an icon in the inbox tile (`notifications_screen.dart`).

### Docs
9. Add the type to the table below.

## 6. Notification types

| Code | Kind | Recipients | Default content | Default timing | Tap opens |
| --- | --- | --- | --- | --- | --- |
| `CLASS_REMINDER` | Timed | Participants with an active reservation (a child's goes to the guardians) | `Przypomnienie o zajęciach` / `{{zajęcia}}: {{dzień}}, godz. {{godzina}}. Sala: {{sala}}.` | 24 h and 2 h before the start | **Mój grafik** of the participant |

Placeholders of `CLASS_REMINDER`: `{{zajęcia}}` (class name), `{{dzień}}` (`dziś`, `jutro` or weekday and date), `{{godzina}}` (start time), `{{sala}}` (rooms or `studio`), `{{ile przed}}` (e.g. `2 godz.`).

## 7. Environments and troubleshooting

| | Local (Docker Compose) | Stage (GCP) |
| --- | --- | --- |
| Job trigger | `LocalNotificationScheduler` in the backend | Cloud Scheduler `zpi-notifications-stage` |
| Push | `PUSH_PROVIDER=LOG` by default: logged only. `FCM` with the key in `./secrets/firebase-admin.json` | `PUSH_PROVIDER=FCM` with the backend's service account |

- **Testing a real push locally:** set `PUSH_PROVIDER=FCM` in the root `.env`, recreate the backend container, and use an emulator image with Google Play. Sign in again so the device registers. Then put the app in the background.
- **The notification is in the inbox but no push arrived:** look at its `notification_delivery` rows. `NO_DEVICE` means no registered token, so sign in again. `FAILED` and `TOKEN_INVALID` come with the FCM error. Locally, check that the backend is not in `LOG` mode: `docker compose logs backend | grep -i push`.
