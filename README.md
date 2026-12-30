# SOA Project Workspace

This workspace keeps project context, agent instructions, and task evidence in one place. Application code and build artifacts belong in their own repository folders if the project later separates them.

## Layout

- `AGENTS.md` — rules and workflow for every agent.
- `context/project-context.md` — assignment summary, app direction, stack versions, repository map, and project conventions.
- `agents/` — planner and implementer role instructions.
- `agents/` — shared planner and implementer role prompts.
- `.codex/agents/` — Codex subagent definitions that point to the shared role prompts.
- `skills/` — repeatable workflows for creating and starting tasks.
- `changes/task-template.md` — source template for every task.
- `changes/todo/` — drafted tasks waiting to start.
- `changes/active/` — the current task file(s).
- `changes/completed/` — finished task evidence.

## Workflow

1. Ask to create a task. The task-creation workflow writes a file in `changes/todo/` from the template.
2. Ask to start a task by ID or filename. The start-working workflow moves it into `changes/active/` and gathers only relevant project context.
3. The planner fills in the plan. Review the plan and acceptance criteria.
4. **Gate 1 — plan approval:** implementation starts only after explicit approval.
5. The implementer makes the approved changes and records commands and outcomes in the task file.
6. Review the changes and request any corrections.
7. **Gate 2 — commit/push approval:** commit or push happens only after explicit approval. If there is no remote or commit/push is outside the task, record that clearly.
8. **Gate 3 — merge approval:** the user performs or explicitly directs the merge; agents do not merge.
9. Move the task to `changes/completed/` when its evidence and checklist are complete.

Approval is specific to a gate. Silence or approval at an earlier gate does not count.

## First use

Fill the remaining `TODO` fields in `context/project-context.md` as the assignment brief, backend framework, repositories, and conventions are confirmed. The CampusPulse direction and Java/Angular/Node versions are already recorded. Create the first task from `changes/task-template.md`.
