# Project context

This file is the workspace source of truth for project-wide context; task-specific choices belong in the task file. Treat the versions below as fixed assignment requirements unless the user updates them.

## Assignment

- **Project name:** CampusPulse
- **Course / assignment:** Service-Oriented Architecture, Project 1
- **Assignment requirements:** Secured REST API; more than two microservices; Kafka; RabbitMQ; a FaaS component; micro frontends; server-side live notifications; load balancing or scalable WebSockets; containers; UML and C4 documentation. Confirm details against the official assignment brief before implementation.
- **Submission / evaluation constraints:** TODO

## App direction

- **Application concept:** A campus event and activity platform. Students browse and register for events; organizers publish events and track attendance; the system sends live updates when events change or places become available.
- **Target users and core workflow:** Organizers create capacity-limited events. Students sign in, browse, and register. When capacity is reached, later applicants join a waitlist. On cancellation, the next person is promoted and notified. Students see event and seat-availability updates without refreshing.
- **Out of scope:** TODO — keep the local containerized assignment demo focused; confirm exclusions from the brief.

## Technology versions

Record exact versions confirmed for this assignment. Do not silently substitute newer versions.

- **Backend language/runtime:** Java 21
- **Backend framework:** Spring Boot (version to be selected)
- **Backend build tool:** Maven (version to be selected)
- **Frontend language/runtime:** Node.js 22.23.4
- **Frontend framework/build tooling:** Angular 22
- **Database / infrastructure:** Docker Compose for local containers. Database and supporting service versions: TODO.

## Required technology roles (initial direction)

- **Secured REST API:** authenticated endpoints for event discovery, registration, cancellation, and organizer event management.
- **Microservices:** Event Service manages event details and capacity; Registration Service handles signups and waitlists; Notification Service delivers updates. Identity Service is optional if authentication/roles need a separate service.
- **Kafka:** carries event and registration activity for interested services (for example event changes and cancellations).
- **RabbitMQ:** queues background notification jobs with retry behavior.
- **FaaS:** one focused function, such as generating an event summary or processing an uploaded event image; choose the specific function/provider before implementation.
- **Micro frontends:** event discovery, organizer management, and student registrations composed into one web app.
- **Server-side notifications:** live event and registration updates, for example through WebSockets.
- **Scaling:** Nginx can route requests across API/web instances. Redis can coordinate WebSocket updates across instances if that approach is selected.
- **Containers:** Docker Compose runs the application and supporting services locally.
- **UML / C4:** diagrams document users, boundaries, services, interactions, and deployment.

## Repositories and layout

- **Workspace root:** `.`
- **Repository layout:** Confirmed monorepo with Git at the workspace root.
- **Backend directory:** `backend/`
- **Frontend directory:** `frontend/`
- **Default branch:** `main`
- **GitHub remote (`origin`):** `https://github.com/Minimatrix26/campuspulse.git`

## Conventions and commands

- **Architecture / service boundaries:** Start from the service roles above; confirm boundaries, synchronous APIs, and event contracts against the approved design before implementation.
- **Naming and API conventions:** TODO
- **Backend install, run, and verification commands:** TODO — fill after Spring Boot and Maven scaffolding.
- **Frontend install, run, and verification commands:** TODO — Angular 22 / Node.js 22.23.4 based; fill after repository setup.
- **Formatting / lint commands:** TODO

## Open decisions

- Exact Spring Boot and Maven versions.
- Service deployment topology, database(s), and exact Kafka/RabbitMQ/Redis/Nginx versions.
- FaaS runtime/provider and the chosen focused function.
- Micro-frontend composition approach and WebSocket scaling approach.
- Official assignment brief location.
