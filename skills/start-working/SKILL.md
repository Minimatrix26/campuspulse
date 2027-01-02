---
name: start-working
description: Activate and plan a named task while respecting the workspace approval gates.
---

# Start working on a task

1. Read `AGENTS.md`, `context/project-context.md`, and the named task file.
2. Find the task in `changes/todo/` or `changes/active/`. If it is missing or ambiguous, ask which task the user means.
3. Check that the task type is eligible for agent work and that required assignment details are available. Pause and ask about blocking unknowns; do not guess.
4. Before activating or resuming any task, read its Dependencies field. For every listed prerequisite, locate its task record in `changes/completed/` and confirm its status is `completed` and its checklist and evidence show completion. If a prerequisite is missing, incomplete, ambiguous or lacks completion evidence, report the blocker and stop without moving or implementing the task. If the task has no prerequisites, record that fact in the plan. If dependency information is missing or unclear, ask the user before proceeding.
5. If the task is in `todo/`, move it to `changes/active/` without changing its ID or short title. Do not overwrite an existing active file.
6. Inspect only relevant code and completed task evidence. Check repository status before planning if the task touches a code repository; do not alter user changes.
7. Ask the planner role to fill the Plan, acceptance criteria, open questions, risks, and verification proposal in the task file.
8. Present the plan and wait at **Gate 1**. Implementation requires explicit approval in the current conversation.
9. After Gate 1 approval, implementation may proceed under `agents/implementer.md`; stop for Gate 2 before commit or push. Never merge at Gate 3.

10. After implementation, independently verify the work against the approved scope using the evidence procedure in `AGENTS.md`. Record results in the task file and stop short of completion if required checks fail or remain blocked.
