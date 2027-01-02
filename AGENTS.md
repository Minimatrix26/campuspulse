# Workspace instructions

These rules apply to every agent working in this workspace. The user owns project decisions and must be able to explain the delivered work.

## Workflow routing

- For a request to create or define a task, read `skills/task-creation/SKILL.md` first.
- For a request to start, resume, or continue a named task, read `skills/start-working/SKILL.md` first.
- For other work, read `context/project-context.md` and the relevant task before editing project files.

## Source of truth and scope

- Use `context/project-context.md` for confirmed assignment requirements, app direction, versions, repository locations, and conventions. Do not invent missing values; retain `TODO` markers or ask when the value blocks the work.
- Each task is one Markdown file based on `changes/task-template.md`. Keep its headings and record decisions, approvals, corrections, and evidence there.
- Use only the active task, relevant project context, relevant code, and completed task records. Do not scan unrelated task folders.
- Implement only approved acceptance criteria. If a necessary change falls outside them, pause and ask.
- Never discard, overwrite, or stash existing user changes without explicit approval.

## Approval gates

1. **Gate 1 — plan:** The planner proposes scope, steps, and verification. Wait for explicit user approval before implementation.
2. **Gate 2 — commit/push:** After implementation review, wait for explicit approval before committing or pushing. If Git is not part of the task, document this gate as not applicable.
3. **Gate 3 — merge:** Only the user merges. Agents do not merge.

Do not pass a gate based on silence, inferred intent, or approval of a different gate.

## Roles

- `planner` (`agents/planner.md`) prepares a plan and acceptance criteria; it does not implement.
- `implementer` (`agents/implementer.md`) implements only after Gate 1 and follows the approved plan.
- Planner and implementer role prompts live in `agents/`, with Codex subagent definitions in `.codex/agents/`. Use the matching subagent for delegated planning or implementation when available. Do not claim a role was delegated if it was not.

## Change and verification evidence

- Keep task status current: `todo`, `active`, or `completed`.
- Record commands actually run and their outcomes. Never claim a check passed if it was not run.
- Follow the verification requested by the user and task. Do not add or run tests unless requested.
- Record human corrections only when the user points out a problem or requests a change; preserve their meaning.
- Independently verify the implementer's work after implementation and before declaring a task complete. Review the approved scope and acceptance criteria, exercise actual behavior including invalid and boundary cases, and inspect relevant database or messaging effects where applicable.
- Record actual commands, observations and evidence in the task's verification log. Mark checks passed only when supported by evidence. Mark failed or blocked checks honestly, report reproduction steps for defects and reverify corrections within the approved scope.
- If acceptance criteria or verification records are incomplete, reconstruct the checklist from the approved plan and scope, verify it directly where possible, and leave unsupported items unverified. Ask for clarification if the approved scope is unclear. Never infer approval gates or claim unrun checks passed.
- Do not commit secrets, credentials, or local environment files.

## Git and completion

- Check the relevant repository status before branch or commit operations. Stop and report unexpected changes or unpushed work; do not clean it up yourself.
- Before creating a task branch, check that the working tree is clean, fetch `origin`, and compare local `main` with `origin/main`.
- If `main` is only behind, switch to `main` safely and update it with `git pull --ff-only origin main`. If local `main` is ahead or has diverged, stop and report the situation.
- After Gate 1 approval, create the task branch from the synchronized local `main`.
- Keep workspace documentation separate from application repositories unless the task explicitly asks to change both.
- A task is complete only after its checklist and evidence are current and all applicable gates are resolved. Move the file to `changes/completed/` only on user request or as explicitly authorized in the task workflow.
