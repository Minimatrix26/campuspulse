# Task T02: Service contracts and architecture

## Metadata

- **Status:** completed
- **Type:** architecture
- **Owner:** User and workspace agents
- **Related requirement(s):** [Project context](../../context/project-context.md) and [assignment brief](../../context/assignment-brief.md)
- **Related use case / workflow:** Service contracts and architecture
- **Repository / area:** All services
- **Branch:** `task/T02-service-contracts-and-architecture`
- **Related issue / document:** [PR #1](https://github.com/Minimatrix26/campuspulse/pull/1)

## Request and context

Define the interfaces and ownership needed to implement the approved workflows.

**Dependencies:** T01. Complete prerequisites before implementation.

## Scope

### In scope

- Document REST routes, DTOs, authorization, errors and OpenAPI contracts for each service.
- Specify Kafka envelopes and payloads, ownership, idempotency, outbox and failure handling, including capacity coordination.
- Review lifecycle, data ownership and service interactions against project context.

### Out of scope

- Capabilities assigned to other tasks, except integration needed for this outcome.

## Acceptance criteria

- [x] Document REST routes, DTOs, authorization, errors and OpenAPI contracts for each service.
- [x] Specify Kafka envelopes and payloads, ownership, idempotency, outbox and failure handling, including capacity coordination.
- [x] Review lifecycle, data ownership and service interactions against project context.
- [x] Verify the outcome. Review contracts for consistency across producers, consumers and REST callers.
- [x] After implementation, manually verify the task-specific scenarios above and record observations as passed, failed or blocked.
- [x] Run the automated and affected regression checks specified in the approved plan, where applicable. Record actual commands and results. Report defects with reproduction steps and reverify corrections within scope.

## Plan

1. Confirm T01 is completed with recorded evidence. Use the approved project context as the baseline. Limit implementation to architecture documentation under `docs/architecture/` and this task record. No service code or runtime configuration changes.
2. Write a service ownership and interaction document covering Event, Registration and Notification Services. Map draft, published, cancelled and completed transitions, authorization and service-account permissions. Define authoritative capacity, display projection and synchronous capacity validation with stable request identifiers and concurrency handling.
3. Define per-service REST contracts in OpenAPI 3.1 YAML files, including routes, request and response DTOs, pagination, bearer security, role and ownership rules, ProblemDetail responses and status codes. Cover event management and discovery, registration and cancellation, waitlist and attendance, notifications and history, and the required service-to-service capacity operation. Specify WebSocket connection authorization and message shapes in the architecture document.
4. Define the Kafka envelope and event-specific payloads for approved workflows, including event updates, registration cancellation, promotion and capacity changes. Map producers to consumers, versioning, outbox publishing and retry behavior, consumer deduplication, RabbitMQ notification jobs, retry and failure handling. Explain how repeated capacity requests and delayed projection updates are reconciled.
5. Review the contracts against the approved lifecycle and ownership rules. Walk through publication, concurrent registration, full-event waitlisting, cancellation and promotion, capacity increase and invalid decrease, duplicate delivery, and notification failure. Record observations and any unresolved limitations.
6. Verify YAML parsing and OpenAPI structure using an available local validator if present. Record the exact commands and results. Manually cross-check route callers, DTOs, event payloads and producer/consumer mappings. No application tests are proposed because this task delivers design documents only. If a validator is unavailable, record that limitation and complete the manual review. After implementation review, request Gate 2 approval before committing or pushing.

### Open questions / assumptions

- T01 is completed with checklist and verification evidence. No other prerequisite is listed.
- Proposed documentation location and OpenAPI 3.1 format are subject to Gate 1 approval. Detailed fields, endpoint names and event schemas are proposed design work for this task.
- Verification requires local YAML/OpenAPI tooling if available; manual scenario review remains required. No runtime services are required.

### Risks and alternatives

- Capacity changes span service boundaries. Document idempotency, concurrency and recovery from a successful authoritative update followed by a failed projection update. A distributed transaction would increase coupling.
- At-least-once delivery can duplicate events. Specify durable deduplication and retry behavior, including failure handling for queued notification jobs.
- Contract drift can break integration. Cross-reference schemas and review each producer against its consumers. Keep contracts separate per service to preserve ownership.

## Gate 1 — plan approval

- **Decision:** approved
- **Approval evidence / date:** User said “I read the plan, seems fine. I approve” (2027-01-02).

## Implementation notes

Created the three service OpenAPI contracts and service-contracts.md under docs/architecture/. The contracts define user and internal routes, ownership, errors and DTOs. The architecture document defines lifecycle, capacity coordination, Kafka contracts, outbox, notification jobs and WebSocket authentication. The task branch was created after synchronizing main.

## Verification log

| Command / check | Expected result | Actual result | Evidence / notes |
|---|---|---|---|
| Python JSON parsing and structural checks of docs/architecture/*.openapi.yaml | Valid syntax, local references, path parameters, unique operation IDs and bearer security | Passed | Parsed all three files. Event 9 operations, Registration 9, Notification 3. JSON syntax is valid YAML 1.2. |
| `python -c "import yaml; print(yaml.__version__)"` | Check YAML parser availability | Unavailable | ModuleNotFoundError. JSON-compatible YAML was parsed with the standard library instead. |
| `python -c "import importlib.util; print(bool(importlib.util.find_spec('openapi_spec_validator')))"` | Check full OpenAPI validator availability | Unavailable | Structural checks passed, full OpenAPI specification validation remains unverified. |
| `git diff --check` | No tracked whitespace errors | Passed | Exit 0. New files are untracked and are not covered by this command. |
| Manual contract walkthrough | Consistent producer, consumer and caller contracts | Passed | Publication initializes seats before publishing. Concurrent allocation locks the seat row, placing excess applicants on the waitlist. Cancellation promotes the earliest waiter and emits individual events. Capacity increase promotes in order and invalid decrease returns 409. Duplicate receipts and versioned projection updates prevent repeated changes. Notification retries and dead-letter handling preserve durable work. These are design reviews, with no running services. |
| Independent structural review | References, path parameters, operation IDs and security consistent | Passed | Python standard-library parsing resolved all local references and checked unique operation IDs, required path parameters, security and responses. Event 9, Registration 9, Notification 3 operations. Independently reviewed routes, capacity request schema and lifecycle walkthrough. |
| `python -c "import json,glob; files=glob.glob('docs/architecture/*.openapi.yaml'); print([(f,json.load(open(f))['openapi'],len(json.load(open(f))['paths'])) for f in files])"` | Read all contracts | Passed | OpenAPI 3.1.0 in all three files. |
| `python -m openapi_spec_validator docs/architecture/event-service.openapi.yaml docs/architecture/registration-service.openapi.yaml docs/architecture/notification-service.openapi.yaml` | Validate OpenAPI specifications | Passed | Ran with openapi-spec-validator 0.9.0 in an isolated temporary virtual environment. All three files returned OK, exit code 0. This supersedes the earlier availability limitation. |

## Human corrections

None.

## Gate 2 — commit / push approval

- **Decision:** approved
- **Approval evidence / date:** User said “Ok, then the work for this task was verified, seems fine. I approve Gate 2” (2027-01-02).
- **Commit / push details:** Commit `3c9c5a6` was pushed to `origin/task/T02-service-contracts-and-architecture`. Local and upstream were synchronized after the push.
- **Completion documentation approval:** User said “I approve commiting and pushing this documentation branch” for `docs/t02-completion` (2027-01-02).

## Gate 3 — merge

- **Decision:** merged by user
- **PR / merge details:** User confirmed merging [PR #1](https://github.com/Minimatrix26/campuspulse/pull/1) into `main`. Local merge commit `f250a16` confirms the merge of the T02 branch.

## Design decisions, alternatives, and limitations

- **Decision:** Separate OpenAPI contracts, transactional outbox, authoritative seat state and versioned projections.
- **Alternatives considered:** Distributed transactions would increase service coupling. At-most-once delivery would risk lost notifications.
- **Limitations:** Contracts are design documents. OpenAPI specification validation passed with openapi-spec-validator 0.9.0. Runtime integration checks remain outside this task.

## Completion checklist

- [x] Acceptance criteria reviewed
- [x] Requested verification evidence recorded
- [x] Human corrections reviewed (or none)
- [x] Applicable approval gates resolved
- [x] Design decisions and limitations documented
- [x] Task moved to `changes/completed/` when authorized
