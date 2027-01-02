# Task T09: Cancellation and waitlist promotion

## Metadata

- **Status:** todo
- **Type:** workflow
- **Owner:** TODO
- **Related requirement(s):** [Project context](../../context/project-context.md) and [assignment brief](../../context/assignment-brief.md)
- **Related use case / workflow:** Cancellation and waitlist promotion
- **Repository / area:** Registration Service
- **Branch:** `task/T09-cancellation-and-waitlist-promotion` (planned, create after Gate 1)
- **Related issue / document:** TODO (or N/A)

## Request and context

Release seats and promote the earliest waiting student on cancellation.

**Dependencies:** T08. Complete prerequisites before implementation.

## Scope

### In scope

- Allow students to cancel their own active registrations or waitlist entries.
- Promote the earliest eligible waitlisted student atomically when a seat becomes free.
- Handle repeated cancellation safely and expose resulting status.

### Out of scope

- Capabilities assigned to other tasks, except integration needed for this outcome.

## Acceptance criteria

- [ ] Allow students to cancel their own active registrations or waitlist entries.
- [ ] Promote the earliest eligible waitlisted student atomically when a seat becomes free.
- [ ] Handle repeated cancellation safely and expose resulting status.
- [ ] Verify the outcome. Exercise FIFO promotion, no-waitlist cancellation, repeated requests and ownership checks.
- [ ] After implementation, manually verify the task-specific scenarios above and record observations as passed, failed or blocked.
- [ ] Run the automated and affected regression checks specified in the approved plan, where applicable. Record actual commands and results. Report defects with reproduction steps and reverify corrections within scope.

## Plan

<!-- Planner fills this section. Do not implement before explicit Gate 1 approval. -->

1. TODO

### Open questions / assumptions

- At Gate 1, specify verification commands, required environment and manual scenarios. Automated tests are run only when requested in the approved task plan.

### Risks and alternatives

- Review risks and alternatives during Gate 1 planning.

## Gate 1 — plan approval

- **Decision:** pending
- **Approval evidence / date:** TODO

## Implementation notes

<!-- Implementer records relevant files and concise design decisions here. -->

## Verification log

| Command / check | Expected result | Actual result | Evidence / notes |
|---|---|---|---|
| Pending task verification | Acceptance criteria satisfied | Not run | Record commands, manual observations and results after implementation |

## Human corrections

<!-- Record only corrections the user actually gives, in their terms. Use “None” if there were none. -->

## Gate 2 — commit / push approval

- **Decision:** pending (or N/A)
- **Approval evidence / date:** TODO
- **Commit / push details:** TODO

## Gate 3 — merge

- **Decision:** pending (or N/A)
- **PR / merge details:** TODO

## Design decisions, alternatives, and limitations

- **Decision:** TODO
- **Alternatives considered:** TODO
- **Limitations:** TODO

## Completion checklist

- [ ] Acceptance criteria reviewed
- [ ] Requested verification evidence recorded
- [ ] Human corrections reviewed (or none)
- [ ] Applicable approval gates resolved
- [ ] Design decisions and limitations documented
- [ ] Task moved to `changes/completed/` when authorized
