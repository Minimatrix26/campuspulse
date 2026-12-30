---
name: task-creation
description: Create a traceable task file from the workspace template when the user asks to define or add a task.
---

# Task creation

1. Read `AGENTS.md`, `context/project-context.md`, and `changes/task-template.md`.
2. Determine the task ID and short title from the user's request or existing task IDs. Do not invent an ID if the workspace's numbering is unknown; ask or use a descriptive filename only when the user has authorized that convention.
3. Copy the template into `changes/todo/<id>-<short-description>.md`.
4. Fill only information supported by the request or project context. Leave unresolved fields as `TODO` and list blocking questions in the task.
5. Write concrete scope and acceptance criteria based on stated requirements. Do not add implementation decisions as if approved.
6. Do not start implementation or move the task to active as part of task creation.
7. Report the created path and any unresolved details.
