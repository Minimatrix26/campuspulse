# Task T01: Workspace and GitHub setup

## Metadata

- **Status:** completed
- **Type:** workflow
- **Owner:** User and workspace agents
- **Related requirement(s):** CampusPulse monorepo decision in `context/project-context.md`
- **Related use case / workflow:** Initial workspace and repository setup
- **Repository / area:** Workspace root, `backend/`, `frontend/`
- **Branch:** `main`
- **Related issue / document:** N/A

## Request and context

<!-- What outcome is requested, why, and what relevant context applies? -->

Establish the CampusPulse monorepo structure and prepare its first publication. The user will create the GitHub repository manually when instructed. GitHub CLI is not wanted.

## Scope

### In scope

- Create `backend/` and `frontend/` with short README files describing their planned roles and confirmed technologies.
- Add a root `.gitignore` for local secrets, dependencies, and generated outputs.
- Initialize Git at the workspace root on `main` and review the initial files.
- After Gate 2 approval, guide the user through manual GitHub repository creation, then connect and push the initial commit using Git.

### Out of scope

- Spring Boot, Maven, and Angular scaffolding or application code.
- GitHub CLI installation or use.

## Acceptance criteria

- [x] Both application directories contain a README with the confirmed stack and scope.
- [x] Root ignore rules cover generated outputs and local secrets while retaining source and workspace guidance.
- [x] Git is initialized only at the workspace root, with the intended initial branch.
- [x] The user creates the GitHub repository manually; the approved initial commit is pushed to its remote and the URL is recorded.
- [x] No application scaffolding is added.

## Plan

<!-- Planner fills this section. Do not implement before explicit Gate 1 approval. -->

1. Confirm the workspace root is not already a Git repository and that the planned paths do not contain user work. Preserve existing files.
2. Add `backend/README.md` and `frontend/README.md` with the planned roles and confirmed versions. Add `.gitignore` for Maven outputs, Node dependencies, Angular outputs, local environment files and IDE files. Keep workspace guidance and `.codex/agents/` trackable.
3. Initialize Git at the workspace root with `git init -b main`. Update project context with the chosen branch and existing directory paths.
4. Review the intended files and ignore rules using `git status --short --branch` and `git check-ignore -v --no-index` with representative generated and local paths. Inspect the staged diff if files are staged for review. Record actual results in the verification log.
5. Present the local result for Gate 2. After explicit approval, ask the user to create an empty GitHub repository manually, choosing its name and visibility. Do not initialize it with a README, license or `.gitignore`.
6. Once the user supplies the repository URL, add it as `origin`, check the remote, commit the reviewed files and push `main` with upstream tracking. Record the URL and outcome in the task and project context. No merge is expected for the initial push.

### Open questions / assumptions

- Initial branch is `main`. The user supplied `https://github.com/Minimatrix26/campuspulse.git` for `origin`.

### Risks and alternatives

- An initialized remote can create a separate history. Request an empty GitHub repository to keep the initial push straightforward.
- Ignore rules can hide useful files. Review the file list and representative ignore matches before committing. Keep project guidance and any future Maven wrapper files trackable.
- A single root repository keeps both application directories and workspace records together. Application scaffolding remains a separate task.

## Gate 1 — plan approval

- **Decision:** approved
- **Approval evidence / date:** User said “I read the T01 plan, is fine. Let's get to work, please inform me and guide me through the repo creation on github when necessary.”

## Implementation notes

<!-- Implementer records relevant files and concise design decisions here. -->

Created the backend and frontend README files and root `.gitignore`. Initialized the root repository on `main` and updated project context with the paths and branch. The user approved Gate 2 and supplied the GitHub remote URL.

## Verification log

| Command / check | Expected result | Actual result | Evidence / notes |
|---|---|---|---|
| `git init -b main` | Initialize root repository on main | Succeeded | Initialized `F:/Master IS/Sem 3/SOA/P1/.git/` |
| `git status --short --branch --untracked-files=all` | Show main and intended initial files | Succeeded | `No commits yet on main`; all 14 workspace files listed as untracked |
| `git check-ignore -v --no-index backend/target/classes/App.class frontend/node_modules/example/index.js frontend/dist/app.js frontend/.angular/cache/item .env .env.local .idea/workspace.xml` | Match generated and local files | Succeeded | Each path matched its intended `.gitignore` rule |
| `git check-ignore -v --no-index .codex/agents/planner.toml backend/README.md frontend/README.md` | Keep guidance and READMEs trackable | No matches, as expected | Exit code 1 indicates none ignored |
| `git rev-parse --show-toplevel` | Resolve workspace root | Succeeded | `F:/Master IS/Sem 3/SOA/P1` |
| `git ls-remote https://github.com/Minimatrix26/campuspulse.git` | Reach the empty remote | Succeeded | No refs returned |
| `git push --set-upstream origin main` | Publish main and set upstream | Succeeded | GitHub accepted new branch `main`; upstream is `origin/main` |

## Human corrections

<!-- Record only corrections the user actually gives, in their terms. Use “None” if there were none. -->

- The user verified the setup and requested that the `completed` and `todo` folders also appear on GitHub, suggesting `.gitkeep` files.

## Gate 2 — commit / push approval

- **Decision:** approved
- **Approval evidence / date:** User said “Now, I approve the initial commit and push”.
- **Commit / push details:** Commit `8819bdc` (`Initialize CampusPulse workspace`) was pushed to `origin/main`. Upstream tracking was set.

## Gate 3 — merge

- **Decision:** N/A
- **PR / merge details:** Initial publication to `main` requires no merge.

## Design decisions, alternatives, and limitations

- **Decision:** Use one root repository on `main`, with separate backend and frontend directories.
- **Alternatives considered:** Separate repositories would add coordination overhead for this assignment.
- **Limitations:** Application scaffolding and exact Spring Boot and Maven versions remain for a later task.

## Completion checklist

- [x] Acceptance criteria reviewed
- [x] Requested verification evidence recorded
- [x] Human corrections reviewed (or none)
- [x] Applicable approval gates resolved
- [x] Design decisions and limitations documented
- [x] Task moved to `changes/completed/` when authorized
