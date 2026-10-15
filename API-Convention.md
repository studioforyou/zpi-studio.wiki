# API Conventions and Contract


## 1. Principles

- **One backend, one entry point.** The mobile app and the web panel talk only to the backend API, through a single base URL. They never access the database, Cloud Storage or any other service directly. The backend delegates to the database, Cloud Storage, push notifications and external providers.
- **One API, one specification** for both clients. Differences between users are enforced by the server through roles and permissions.
- **English everywhere** in the API: paths, fields, enum values, error codes, error messages. 
- **Code-first OpenAPI.** The specification is generated from the controllers and DTOs with springdoc-openapi: `/v3/api-docs` and Swagger UI at `/swagger-ui.html`. 
- **The mobile client is hand-written** (Dio, hand-written DTOs). The specification is the contract reference, not a source for code generation.

## 2. Base URL and versioning

All endpoints live under `/api/v1`. Additive changes (new optional field, new endpoint, new enum value) stay in `v1`.

## 3. Naming

| Item | Convention | Example |
|---|---|---|
| Path | lowercase kebab-case, plural nouns, domain terms | `/api/v1/schedule-events` |
| Customer-scoped resources | nested under the customer profile | `/api/v1/customers/{customerId}/reservations` |
| Actions | `POST` on a sub-resource | `.../reservations/{id}/cancel` |
| JSON and query fields | `camelCase` | `startsAt`, `serviceTypeId` |
| Enum values | `UPPER_SNAKE_CASE` strings, same as in the database | `ACTIVE` |
| Identifiers | UUID strings | `"7c1e2a9e-..."` |
| Nullable fields | always present, value `null` | `"makeupCreditId": null` |

HTTP methods: `GET` read; `POST` create or action; `PATCH` partial update; `DELETE` remove.

## 4. Responses

| Case | Status | Body |
|---|---|---|
| Read one | 200 | the object |
| Read a list | 200 | `{ "items": [...] }`  |
| Create | 201 + `Location` header | the created object |
| Action or update | 200 | the updated object |
| Delete | 204 | none |
| Error | 4xx / 5xx | Problem Details (further described in section 6) |

## 5. Authentication

Operations fall into three groups, depending on how the caller proves who they are:

| Group | Caller identified by | Examples |
|---|---|---|
| **Session operations** (almost all endpoints) | `Authorization: Bearer <accessToken>` received at login | `GET /customers/{customerId}/reservations`, `POST /customers/{customerId}/reservations` |
| **Public operations** | nothing; the caller has no session yet | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/register`, `POST /auth/password-reset/request`, `GET /actuator/health` |
| **Token operations** (public, secret in the request) | a single-use token from an e-mail link, sent in the request body (in the URL for the calendar feed) | `POST /auth/invitations/accept`, `POST /auth/password-reset/confirm`, `GET /calendar-feeds/{token}/events.ics` |

Registration and invitation activation happen before the person has an access token, so they are public or token operations: they are never sent with `Authorization`, and they never return `401` for a missing bearer token. 

For session operations, a `401` means the access token is missing or expired: the client refreshes once, then logs out. A `403` means the caller is authenticated but not permitted. Self-registration returns no tokens: the account is `PENDING_APPROVAL`, and login answers `403 ACCOUNT_PENDING_APPROVAL` until it is approved.

Login returns what the app needs to build its session. Token format and lifetimes are not part of this contract.

```http
POST /api/v1/auth/login
{ "email": "anna@example.com", "password": "..." }
```

```json
200 OK
{
  "accessToken": "...",
  "refreshToken": "...",
  "account": {
    "accountId": "uuid",
    "email": "anna@example.com",
    "displayName": "Anna Kowalska",
    "roles": ["CLIENT", "TRAINER"],
    "staffProfileId": "uuid",
    "profiles": [
      { "id": "uuid", "displayName": "Anna Kowalska", "isChild": false },
      { "id": "uuid", "displayName": "Jan Kowalski", "isChild": true }
    ],
    "activeProfileId": "uuid"
  }
}
```

`profiles` are the customer profiles the account may act for: its own and its children's. It is empty for an account without a customer profile (e.g. a trainer-only account), and `staffProfileId` is `null` for accounts without a staff profile. `POST /api/v1/auth/refresh` and `POST /api/v1/auth/logout` complete the set.

Example of a session operation (the header is required):

```http
GET /api/v1/customers/{customerId}/reservations
Authorization: Bearer <accessToken>
```

Example of a token operation (no `Authorization` header; the invitation token from the e-mail link proves the right to activate the account):

```http
POST /api/v1/auth/invitations/accept
{ "token": "<token from the e-mail link>", "password": "..." }
```

```json
200 OK
{ "accessToken": "...", "refreshToken": "...", "account": { } }
```

The response has the same shape as login: the person is signed in right after activation. An unknown, expired, used or revoked token returns `422` with `"code": "INVITATION_INVALID"`.

## 6. Errors

Errors use RFC 9457 Problem Details (`application/problem+json`) with an added stable `code`. Codes are listed in [ERROR_CODES.md](ERROR_CODES.md).

```json
409 Conflict
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "The customer already has an active reservation for this event.",
  "instance": "/api/v1/customers/7c1e.../reservations",
  "code": "RESERVATION_ALREADY_ACTIVE"
}
```

Validation failures (`400`, `VALIDATION_FAILED`) add `errors`:

```json
"errors": [ { "field": "eventId", "code": "REQUIRED", "message": "must not be null" } ]
```

| Status | Meaning |
|---|---|
| 400 | Malformed request or validation failure |
| 401 | Missing, expired or invalid token |
| 403 | Not permitted |
| 404 | Not found, or not visible to the caller |
| 409 | State conflict: stale `version`, duplicate active record |
| 422 | Well-formed request that violates a business rule |
| 500 | Unexpected server error |

## 7. Data formats

- **Instants:** ISO-8601 in UTC with `Z`: `"2026-10-20T16:00:00Z"`. Clients convert to local time for display.
- **Dates:** `yyyy-MM-dd`. **Local studio times** (recurring rules, trainer availability): `"HH:mm"` with an ISO weekday number (1 = Monday). The studio time zone is returned by `GET /api/v1/studio`.
- **Money:** integer minor units plus currency: `{ "amountMinor": 12000, "currency": "PLN" }` is 120.00 PLN. Never a floating-point number.
- **Optimistic locking:** `schedule_event`, `reservation` and `customer_pass` responses include an integer `version`. Updates send it back; a stale value returns `409 VERSION_CONFLICT`.

## 8. Pagination and filtering

Growing lists use `page` (0-based, default 0), `size` (default 20, max 100) and `sort=field,asc|desc`:

```json
{ "items": [ ], "page": 0, "size": 20, "totalItems": 134, "totalPages": 7 }
```

Calendar queries use a time window instead of pages: `from` and `to` (instants, half-open `[from, to)`). Filters are query parameters named after the field; several values repeat the parameter (`status=ACTIVE&status=WAITING`).

## 9. Access to customer data

Every request about a customer profile names that profile in the path (`/customers/{customerId}/...`), never in a hidden header. The server allows it only if the caller is the profile's own account, an active guardian of the profile (a parent acting for a child), a trainer with an active assignment to that customer, or an administrator; otherwise `403 ACCESS_DENIED`. A trainer's access is limited to what the permissions allow. The account that performs the action is always taken from the token.

## 10. Files

Clients never talk to Cloud Storage. Files go through the API:

```http
POST /api/v1/files            (multipart/form-data: file, purpose)
GET  /api/v1/files/{fileId}/content
```

Upload returns `201` with `{ "id", "originalName", "mimeType", "sizeBytes" }`. Download is streamed by the backend after an authorization check, so sensitive files stay protected. Other objects reference files by `fileId`.

## 11. Example calls

List events in a time window:

```http
GET /api/v1/schedule-events?from=2026-10-19T00:00:00Z&to=2026-10-26T00:00:00Z&serviceTypeId=3f2a...
```

```json
200 OK
{
  "items": [
    {
      "id": "uuid",
      "kind": "GROUP_CLASS",
      "serviceTypeId": "uuid",
      "title": "Pole dance, beginners",
      "startsAt": "2026-10-20T16:00:00Z",
      "endsAt": "2026-10-20T17:00:00Z",
      "capacity": 12,
      "status": "SCHEDULED",
      "version": 3
    }
  ]
}
```

Book an event for a child:

```http
POST /api/v1/customers/{customerId}/reservations
{ "eventId": "uuid", "customerPassId": null }
```

```json
201 Created
Location: /api/v1/customers/{customerId}/reservations/{reservationId}
{
  "id": "uuid",
  "eventId": "uuid",
  "customerId": "uuid",
  "status": "ACTIVE",
  "attendance": "UNMARKED",
  "customerPassId": "uuid",
  "freeCancelUntil": "2026-10-19T16:00:00Z",
  "version": 0
}
```


Cancel it (an action on the reservation):

```http
POST /api/v1/customers/{customerId}/reservations/{reservationId}/cancel
{ "version": 0 }
```

Update an event with optimistic locking:

```http
PATCH /api/v1/schedule-events/{eventId}
{ "title": "Pole dance, beginners (new room)", "version": 3 }
```

`200` returns the event with `version: 4`. If another edit happened first, the response is `409` with `"code": "VERSION_CONFLICT"`.

