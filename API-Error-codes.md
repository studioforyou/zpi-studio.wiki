# API Error Codes

## Rules

- Codes are `UPPER_SNAKE_CASE` English and are never renamed or reused for another meaning.
- A new code is added to this file in the same pull request as the endpoint that returns it. Domain codes below are planned, derived from the database schema, and become final when their endpoint is implemented.
- Clients choose behavior and Polish text by `code`. An unknown code falls back to a generic message for the HTTP status.
- In the backend each code is a constant of the `ErrorCode` enum with the same name.

## Generic codes

| Code | HTTP | Meaning |
|---|---|---|
| `MALFORMED_REQUEST` | 400 | Unparseable body, wrong parameter type, missing required parameter |
| `VALIDATION_FAILED` | 400 | Field validation failed; `errors[]` lists the fields |
| `UNAUTHENTICATED` | 401 | Missing, expired or invalid access token |
| `ACCESS_DENIED` | 403 | Role or permission missing, or caller is not the owner or active guardian of the customer profile |
| `NOT_FOUND` | 404 | Resource does not exist or is not visible to the caller |
| `METHOD_NOT_ALLOWED` | 405 | HTTP method not supported for the path |
| `VERSION_CONFLICT` | 409 | `version` in the request is stale (optimistic locking) |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Content type not supported |
| `INTERNAL_ERROR` | 500 | Unexpected server error; no details are exposed |

## Field error codes (`errors[].code`)

`REQUIRED`, `INVALID_FORMAT`, `INVALID_VALUE`, `TOO_SHORT`, `TOO_LONG`, `OUT_OF_RANGE`

## Domain codes (planned)

### identity

| Code | HTTP | When |
|---|---|---|
| `INVALID_CREDENTIALS` | 401 | Wrong e-mail or password (same response for an unknown e-mail) |
| `REFRESH_TOKEN_INVALID` | 401 | Refresh token unknown, expired or revoked |
| `ACCOUNT_NOT_ACTIVATED` | 403 | Account was invited and has not been activated yet |
| `ACCOUNT_PENDING_APPROVAL` | 403 | Self-registration awaits approval |
| `ACCOUNT_SUSPENDED` | 403 | Account is suspended |
| `EMAIL_ALREADY_REGISTERED` | 409 | E-mail is already used (case-insensitive) |
| `INVITATION_INVALID` | 422 | Invitation token unknown, expired, used or revoked |

### booking

| Code | HTTP | When |
|---|---|---|
| `RESERVATION_ALREADY_ACTIVE` | 409 | Customer already has an active reservation for the event |
| `RESERVATION_NOT_ACTIVE` | 409 | Action on a reservation that is no longer active |
| `WAITLIST_ALREADY_JOINED` | 409 | Customer is already on the waiting list for the event |
| `DISPUTE_ALREADY_OPEN` | 409 | An open dispute already exists for the reservation |
| `EVENT_FULL` | 422 | No free spots |
| `EVENT_NOT_BOOKABLE` | 422 | Event is cancelled, blocked, hidden or already over |
| `BOOKING_NOT_OPEN_YET` | 422 | Booking window has not opened |
| `BOOKING_CLOSED` | 422 | Booking window has closed |
| `WAITLIST_DISABLED` | 422 | Waiting list is not enabled for this event |
| `NO_ELIGIBLE_PASS` | 422 | No pass or makeup credit can pay for this event |
| `AGE_NOT_ALLOWED` | 422 | Customer's age is outside the service type's range |
| `DOCUMENT_ACCEPTANCE_REQUIRED` | 422 | A required document that blocks booking is not accepted |
| `DISPUTE_WINDOW_CLOSED` | 422 | Time to dispute a personal training has passed |

### membership

| Code | HTTP | When |
|---|---|---|
| `PASS_NOT_ACTIVE` | 422 | Pass is not active (pending payment, expired, suspended) |
| `PASS_NO_ENTRIES_LEFT` | 422 | No entries remaining |
| `PASS_SUSPENSION_NOT_ALLOWED` | 422 | The pass product does not allow suspension, or the limit is exceeded |
| `MAKEUP_CREDIT_UNAVAILABLE` | 422 | Makeup credit expired or already used |

### scheduling and staff

| Code | HTTP | When |
|---|---|---|
| `RESOURCE_CAPACITY_EXCEEDED` | 409 | Overlapping events would exceed the room or resource capacity |
| `SUBSTITUTION_ALREADY_OPEN` | 409 | An open substitution request already exists for the event |

### documents and files

| Code | HTTP | When |
|---|---|---|
| `DOCUMENT_ALREADY_ACCEPTED` | 409 | Active acceptance of this document version already exists |
| `FILE_TOO_LARGE` | 413 | Uploaded file exceeds the size limit |
| `FILE_TYPE_NOT_ALLOWED` | 415 | File type is not allowed for the given purpose |

