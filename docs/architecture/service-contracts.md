# CampusPulse service contracts

The three OpenAPI 3.1 files in this directory define the REST interfaces. They use JSON syntax, which is valid YAML 1.2. Paths are relative to the gateway's `/api/v1` prefix. Internal paths are reachable only over the service network and require a service-account token. The gateway must deny external access to them.

## Ownership and access

| Service | Owns | Authorized callers |
|---|---|---|
| Event | Event details, owner, lifecycle, revision and display projection of seat counts | Authenticated users read published events. Organizers manage their own events. Registration Service reads registration context. |
| Registration | Authoritative seat limits, counts, registrations, waitlist order and operation receipts | Students manage their own entries. Organizers read attendance for their events. Event Service initializes, closes and changes seats. Notification Service reads recipient IDs. |
| Notification | Notification history, read state, inbox deduplication and pending notification jobs | Users read and mark their own notifications. The service consumes Kafka and processes RabbitMQ jobs. |

Validate JWT issuer, audience and expiry in each service. Derive user identity from the token subject. Never accept a caller-supplied owner or student ID for user operations. Return 404 for another user's private resource. Service accounts use client credentials with separate audiences and permissions for each internal operation. Registration Service checks organizer ownership with the Event Service registration-context endpoint before returning attendance. Failure to establish ownership fails closed.

## REST conventions

Use the per-service schemas for request and response fields. Page numbers are zero-based, size defaults to 20 and is capped at 100. Sort accepts a field and direction, such as `startsAt,asc`; reject unsupported fields. Use stable ID tie-breakers. All timestamps are UTC ISO 8601 instants. Validate nonblank titles, positive capacity, end after start, and valid lifecycle transitions. Errors use `application/problem+json` with a stable `code` and optional field errors. Return 400 for invalid input, 401 for missing or invalid credentials, 403 for insufficient roles, 404 for unavailable resources, 409 for conflicting state or version, and 503 when a required dependency is unavailable. Avoid exposing internal errors.

## Lifecycle and capacity

Create a draft with its organizer and proposed capacity. Only its owner sees or edits it. Publishing initializes the Registration Service seat record with a stable request ID before exposing the published event. Persist publication intent and retry initialization with the same ID after ambiguous failures. Registration checks the published status and start time through Event Service before allocating. Published events are discoverable and can be joined before their start. Cancelled and completed events are closed. Cancellation closes the seat record and cancels active entries, retaining the affected IDs for notification. Completion closes the record without cancelling attendance. The Event Service persists a transition intent and retries closure before confirming the transition. Completion is an internal lifecycle action after end time, with the same closure protocol.

Serialize seat allocation, cancellation, closure and capacity changes using a database row lock on the event's seat record. Check closure and time under the lock. A unique active entry per event and student prevents duplicate registrations. Store registration request receipts keyed by student and request ID, including the event ID and result, in the allocation transaction. An identical retry returns the saved result and conflicting reuse returns 409. Allocate a confirmed seat when available and otherwise append to the waitlist using a monotonic sequence. Cancelling a confirmed entry promotes the earliest waiting entry in the same transaction when the event remains open. Repeated cancellation returns the cancelled entry without another promotion. Capacity increases promote in sequence until full. Reject a decrease below the confirmed count. Cancelling a waiting entry does not promote anyone.

Capacity changes use a caller-generated request ID. Event Service checks ownership and pre-start state, reads the authoritative seat version through the internal seats endpoint, and persists the request, desired capacity and expected version before calling Registration Service. Concurrent requests using the same ID share the saved intent. Registration Service locks the record and checks a durable receipt keyed by event and request ID before checking the version. An identical retry returns the saved result, while reuse with a different body returns 409. Apply a valid change, increment the capacity version, save the receipt and write outbox events atomically. Event Service returns an applied receipt only after the authoritative operation succeeds. If the result is uncertain, return 503 and retry the same ID; recover pending intents by querying or repeating the identical operation. Never apply a fresh change to resolve an uncertain outcome. A receipt can indicate pending projection while the Kafka update is outstanding. A version conflict with a known unapplied request returns 409 and requires a new request after refreshing state.

The Event Service projection consumes versioned seat updates and applies only newer capacity versions. Replayed or out-of-order records cannot roll it back. A scheduled reconciliation compares authoritative state for pending intents and repairs stale projections. The displayed count can lag. Registration decisions always use the authoritative record. Ordinary event edits exclude capacity and use the capacity endpoint for changes.

## Kafka contracts

Use one JSON envelope per record with required `eventId` (UUID), `eventType` (string), `occurredAt` (UTC instant), `schemaVersion` (integer, initially 1), and `payload` (object). Use the envelope eventId for deduplication and payload.eventId for the Kafka partition key. Preserve the envelope ID on retries. Payload fields below are required unless noted. IDs are UUIDs except user IDs, which are Keycloak subject strings.

| Type | Producer | Consumer and payload |
|---|---|---|
| EventUpdated | Event | Notification. `eventId, revision, status, title` for published changes. Include cancellation status to notify affected students. |
| RegistrationCreated | Registration | Notification. `eventId, registrationId, studentId, status` where status is CONFIRMED or WAITLISTED. |
| RegistrationCancelled | Registration | Notification. `eventId, registrationId, studentId` for cancelled entries. |
| StudentPromoted | Registration | Notification. `eventId, registrationId, studentId` for promoted entries. |
| CapacityChanged | Registration | Event and Notification. `eventId, capacity, confirmedCount, waitlistCount, capacityVersion, requestId`. |
| SeatAvailabilityChanged | Registration | Event and Notification. `eventId, capacity, confirmedCount, waitlistCount, capacityVersion`. Emit after changes to counts. |

Capacity version increases on every seat or waitlist count change, including closure. Each registration transaction writes its outgoing records to its own outbox. Event Service does the same for event changes. A background publisher sends pending rows to Kafka and marks them sent only after broker acknowledgement. Retry with backoff and retain failures for investigation. A crash after acknowledgement can duplicate delivery. Consumers persist processed envelope IDs in the same transaction as their state changes, acknowledge after commit, and reject unsupported versions to a dead-letter destination for investigation. A failed consumer retries without advancing past the failed record until it is durably handled.

Notification Service resolves affected recipients for event and capacity changes using the paginated internal recipients endpoint. Snapshot recipient IDs in durable notification work before acknowledging the Kafka record. For cancellation, the Registration Service retains cancelled entries and includes their student IDs in cancellation events, so the current-recipient query need not find cancelled entries. For individual registration events, the payload identifies the recipient directly. Page through recipients with stable ordering and deduplicate by envelope ID and recipient ID.

## Notification jobs and live delivery

Persist an inbox record and pending job with a unique envelope/recipient key before acknowledging Kafka. Publish jobs to RabbitMQ with publisher confirms. Retry unconfirmed publication from the durable job record. Workers persist notification records idempotently and acknowledge RabbitMQ after commit. Retry transient errors with bounded backoff, then route exhausted jobs to a dead-letter queue for inspection and replay. Replay retains the same key. Send live updates after persistence. A disconnected client retrieves history after reconnecting.

Connect to `/ws/notifications` through the gateway after authentication. Supply the JWT in a WebSocket subprotocol value alongside the application protocol `campuspulse.v1`. Validate the JWT before accepting the connection and select only the application protocol in the handshake response. Never place access tokens in query strings or logs. Bind connections to the validated subject. Deliver JSON with `notificationId, kind, resourceId, createdAt`; clients refresh relevant views and notification history. Disconnect on logout or token expiry and reconnect with fresh credentials. One Notification Service instance owns connections in the approved topology.

## Integration walkthrough

1. An organizer creates and publishes a draft. Initialization succeeds before publication; only published events appear in discovery.
2. Concurrent student requests serialize on the seat row. One takes the last seat and the next joins the waitlist.
3. Cancellation frees a seat and promotes the earliest waiter in one transaction. Outbox events notify both affected students.
4. An increase promotes waiters in order. A decrease below confirmed attendance fails without changing state.
5. A repeated capacity request returns its receipt. A delayed or duplicate Kafka message cannot regress the projection.
6. A failed notification job retries and ultimately reaches the dead-letter queue if it cannot be processed. History remains available after reconnect.
