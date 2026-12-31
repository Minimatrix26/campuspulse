# Project context

This file is the workspace source of truth for project-wide context; task-specific choices belong in the task file. Treat the versions below as fixed assignment requirements unless the user updates them.

## Assignment

- **Project name:** CampusPulse
- **Course / assignment:** Service-Oriented Architecture, Project 1
- **Assignment requirements:** Secured REST API; more than two microservices; Kafka; RabbitMQ; a FaaS component; micro frontends; server-side live notifications; load balancing or scalable WebSockets; containers; UML and C4 documentation. The supplied assignment text is recorded below.
- **Submission / evaluation constraints:** TODO

## Assignment text (provided by user)

1. Build a software system based on different types of services (grade S).
   - Web server exposing secured REST services, and using internally (> 2) microservices
     - expose a secured REST api - 1p
     - scalability
       - use load balancers (e.g. nginx), or use scalable web-sockets (e.g. Redis) - 1p
     - communication
       - use message brokers (e.g. RabbitMQ) - 1p
       - use event streaming (e.g. Kafka) - 1p
       - use a FaaS - 1p
   - Web app consuming the REST services and receiving server side notifications - 1p.
     - use micro frontend architecture - 1p
   - Containers used to deploy the solution (e.g. docker, kubernetes) - 1p
   - Documentation:
     - UML, c4 models describing the system - 1p

## App direction

- **Application concept:** A campus event and activity platform. Students browse and register for events; organizers publish events and track attendance; the system sends live updates when events change or places become available.
- **Target users and core workflow:** Organizers create capacity-limited events. Students sign in, browse, and register. When capacity is reached, later applicants join a waitlist. On cancellation, the next person is promoted and notified. Students see event and seat-availability updates without refreshing.
- **Out of scope:** TODO — keep the local containerized assignment demo focused; confirm exclusions from the brief.

## Technology versions

Record exact versions confirmed for this assignment. Do not silently substitute newer versions.

- **Backend language/runtime:** Java 21
- **Backend framework:** Spring Boot 4.2.1 approved for all three backend microservices.
- **Backend build tool:** Maven 3.9.9 for local and container builds. Local version confirmed by the user.
- **Frontend language/runtime:** Node.js 22.23.4
- **Frontend framework/build tooling:** Angular 22
- **Database / infrastructure:** PostgreSQL 18.7 selected for the container. Docker Compose for local containers. Supporting service versions: TODO.

## Required technology roles (initial direction)

- **Secured REST API:** authenticated endpoints for event discovery, registration, cancellation, and organizer event management.
- **Microservices:** User approved three business services. Event Service creates, edits, publishes and retrieves events. Registration Service handles registrations, cancellations, seat allocation and waitlists. Notification Service handles notifications and sends live updates to connected users.
- **Kafka:** Apache Kafka 4.3.2 approved, using `apache/kafka:4.3.2` in Docker Compose with KRaft and no ZooKeeper. Carries business events including `EventUpdated`, `RegistrationCancelled` and `StudentPromoted`.
- **RabbitMQ:** version 4.4.2 approved using `rabbitmq:4.4.2-management` in Docker Compose. The management dashboard supports inspecting queues. Notification Service consumes relevant Kafka events, queues background notification jobs with retries, processes them and sends live updates via WebSockets.
- **Reliable publishing:** approved the Transactional Outbox pattern. Save business changes and their outgoing event records in the same database transaction. A background publisher retries delivery to Kafka, and consumers must handle duplicate events safely.
- **Contracts:** approved JSON Kafka envelopes with `eventId`, `eventType`, `occurredAt` (UTC), `schemaVersion` and event-specific `payload`. Use REST request and response DTOs documented through OpenAPI. Define individual payload fields during task planning.
- **FaaS:** approved serverless event statistics function. Given registration counts, it calculates confirmed attendance, available seats, waitlist count and capacity utilization percentage. Use a plain Java 21 Lambda handler built with Maven 3.9.9, with automated deployment through Docker Compose and AWS Lambda emulation in LocalStack `2026.12.0` (`localstack/localstack:2026.12.0`). LocalStack requires an account and `LOCALSTACK_AUTH_TOKEN`. Configure the token locally through an ignored environment file or environment variable. Never commit or share the token in chat.
- **Micro frontends:** event discovery, organizer management, and student registrations composed into one web app.
- **Server-side notifications:** use WebSockets for live event and registration updates.
- **Scaling:** use Nginx 1.30.9 (`nginx:1.30.9`) for reverse proxying and load balancing across API/web instances, including WebSocket connections. Redis coordination is not currently required by this decision.
- **Containers:** From the repository root, `docker compose up --build` should build and start the complete app and supporting services. Use containers for deployed backend and frontend applications, databases, Kafka, RabbitMQ, Nginx, and the local FaaS runtime/function. Java, Maven, Node.js and Angular are already available on the user's machine and may be used for local development. The Compose workflow should build applications without requiring those local tools. Record necessary setup steps in repository documentation.
- **UML / C4:** diagrams document users, boundaries, services, interactions, and deployment.

## Approved authentication design

- Run Keycloak 26.8.4 (`quay.io/keycloak/keycloak:26.8.4`) in Docker Compose for login, passwords and user identities.
- Users receive JWT access tokens after signing in. Spring Security validates tokens in each backend service.
- Application roles are `STUDENT` and `ORGANIZER`. Students browse and register for events. Organizers manage their own events and view attendance.
- Both roles can browse published events and view their own notifications. Students can register or cancel their own registrations. Organizers can create events, edit their own events and view attendance for their own events.
- Service-to-service REST calls use Keycloak service accounts with OAuth 2.0 Client Credentials. Grant each service only the permissions it needs.

## Approved database design

- PostgreSQL 18.7 runs in one container with three separate databases, one per microservice. Each service accesses its own database.
- Event Service owns event details and a display projection of capacity. Registration Service owns authoritative seat limits, confirmed seat counts, registrations and waitlists. Notification Service owns notification records.
- A named Docker volume persists PostgreSQL data across container removal and `docker compose down`. `docker compose down -v` removes the volume and its data.
- Services use Spring Data JPA for data access and Flyway for service-specific schema migrations. Hibernate uses `ddl-auto=validate`.

## Approved event lifecycle

- `DRAFT` is visible and editable only to its organizer.
- `PUBLISHED` events can be discovered and joined by students.
- `CANCELLED` events close registrations and notify registered students.
- `COMPLETED` events have ended and registrations are closed.

## Approved registration rules

- Organizers set a maximum capacity for each event.
- Registration Service allocates seats and prevents overbooking under simultaneous requests.
- A student may have only one active registration or waitlist entry per event.
- Full events automatically place new applicants on the waitlist.
- A cancellation automatically promotes the earliest waitlisted student, who receives a live notification.
- Organizers can increase capacity before the event starts. Increases promote waitlisted students in order.
- Organizers can decrease capacity only when the new capacity is at least the number of confirmed registrations.
- Registration Service maintains the authoritative seat limit and confirmed count. Event Service forwards organizer capacity changes for validation and application before confirming success. Kafka communicates successful changes to update Event Service's display projection. Failed or repeated requests must not apply changes twice. Detailed contracts remain to be designed.

## Approved deployment topology

- Docker Compose runs two Event Service instances and one instance each of Registration Service, Notification Service, PostgreSQL, Kafka, RabbitMQ, Keycloak, LocalStack, Nginx and the web app.
- Nginx balances requests across Event Service instances, which share the Event Service database. Notification Service remains a single instance for WebSocket connections.
- Start the complete system with `docker compose up --build`.

## Repositories and layout

- **Workspace root:** `.`
- **Repository layout:** Confirmed monorepo with Git at the workspace root.
- **Backend directory:** `backend/`
- **Frontend directory:** `frontend/`
- **Default branch:** `main`
- **GitHub remote (`origin`):** `https://github.com/Minimatrix26/campuspulse.git`

## Conventions and commands

- **Planning handoff:** Backend architecture decisions are approved. Detailed API schemas, database migrations and service communication contracts will be specified in future implementation task plans. Task files and implementation are deferred. Discuss frontend architecture in a separate chat using the approved backend design as the baseline.
- **Architecture / service boundaries:** Start from the service roles above; confirm boundaries, synchronous APIs, and event contracts against the approved design before implementation.
- **REST conventions:** Approved `/api/v1` base path, JSON, resource paths for events, registrations and notifications, standard HTTP method semantics, bearer JWT authentication, Spring `ProblemDetail` errors, `page`/`size`/`sort` pagination and OpenAPI documentation per service. Event registration routes may be nested under `/events/{id}/registrations`.
- **Backend install, run, and verification commands:** TODO — fill after Spring Boot and Maven scaffolding.
- **Frontend install, run, and verification commands:** TODO — Angular 22 / Node.js 22.23.4 based; fill after repository setup.
- **Formatting / lint commands:** TODO

## Open decisions

- Micro-frontend composition approach.
- Official assignment brief location.
