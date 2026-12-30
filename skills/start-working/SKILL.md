---
name: start-working
description: Activate and plan a named task while respecting the workspace approval gates.
---

# Start working on a task

1. Read `AGENTS.md`, `context/project-context.md`, and the named task file.
2. Find the task in `changes/todo/` or `changes/active/`. If it is missing or ambiguous, ask which task the user means.
3. Check that the task type is eligible for agent work and that required assignment details are available. Pause and ask about blocking unknowns; do not guess.
4. If the task is in `todo/`, move it to `changes/active/` without changing its ID or short title. Do not overwrite an existing active file.
5. Inspect only relevant code and completed task evidence. Check repository status before planning if the task touches a code repository; do not alter user changes.
6. Ask the planner role to fill the Plan, acceptance criteria, open questions, risks, and verification proposal in the task file.
7. Present the plan and wait at **Gate 1**. Implementation requires explicit approval in the current conversation.
8. After Gate 1 approval, implementation may proceed under `agents/implementer.md`; stop for Gate 2 before commit or push. Never merge at Gate 3.
