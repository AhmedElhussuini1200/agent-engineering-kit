<!--
Template: project AGENTS.md, the always-loaded entry point for every agent.
- New project: copy this file to the project root and fill it in.
- Existing project that already has an AGENTS.md: don't replace it (DOC-05).
  Propose adding only the block between the asek markers, for review.
- Keep the whole file short (aim for under 150 lines). Link to details; don't copy them here.
- Replace each {{placeholder}}. Delete these instruction comments when you're done.
-->

# {{Project name}}

{{One or two sentences: what this project is and who it serves.}}

<!-- asek:start -->
## Engineering kit

This project uses the engineering kit in `.asek/`. Never edit files in `.asek/`; propose kit changes upstream instead.

### Project knowledge

Read only what the task needs. Start from an index, then open the documents it lists.

| Document | Read when |
|---|---|
| `{{docs/engineering}}/project-overview.md` | You start work. It has the purpose, actors, scope, glossary, and setup and run steps. |
| `{{docs/prds}}/README.md` | The task touches product behavior, business rules or scope. It indexes the PRDs (P001, …). |
| `{{docs/tdrs}}/README.md` | The task touches an area a technical decision covers. It indexes the TDRs (TDR-001, …). |
| `{{docs/engineering}}/architecture.md` | The task touches structure, flows, integrations or data |
| `{{docs/engineering}}/conventions.md` | You write or review code |
| `{{docs/engineering}}/tasks/README.md` | You start, continue, groom or verify a task. It indexes tasks (T001, …), each in `tasks/Tnnn/task.md`. |
<!-- Defaults: docs/prds, docs/tdrs, docs/engineering (DOC-01). If the project already keeps requirements, decisions or tasks elsewhere, list those paths instead (DOC-05). Remove rows for documents that don't exist yet. Add a row for database.md if it exists. -->

IDs never change and are never reused. Refer to documents by ID: `P001`, `P001/AC-2`, `TDR-001`, `T001` (DOC-13, DOC-15).

### Rules

Full rules are in `.asek/rules/`: `engineering.md`, `safety.md`, `verification.md` and `documentation.md`. Each file begins with a "Read when" line; open it when that applies to your task. Always apply these:

- Safety rules can't be overridden. Never expose secrets, fake evidence or bypass required checks (SAF-01–04).
- Destructive and production actions need explicit approval for each action (SAF-05, SAF-06).
- Git is read-only for agents: `git status`, `git diff`, `git log` and similar (SAF-15). Creating or switching a branch needs approval (SAF-16). Never stage, commit, push, merge, rebase, open or approve pull requests, publish releases or deploy. The developer does these by hand (SAF-17).
- CI/CD, deployment, releases, package publishing and infrastructure are outside the kit. Never create, change or run them; existing automation is only documented (SAF-19).
- Your work ends by presenting the changes and evidence for human review (SAF-18).
- Approved requirements and accepted decisions change only with explicit approval. Report conflicts before acting (ENG-07, ENG-08).
- Understand before changing. Do only what was asked (ENG-11, ENG-15).
- Label what you write as fact (with its source), assumption or open question. Never invent business rules (ENG-06, DOC-06).
- Done means verified with evidence you actually ran (VER-01, VER-16).
- Keep existing files when adopting a project. Propose changes instead of overwriting (ENG-19, DOC-05).

### Workflow and skills

Request → read context → plan or groom → resolve questions → confirm readiness → implement → verify and review → finalize → hand off for human review (ENG-10, SAF-18). When a task matches a skill, open its `SKILL.md`. Each skill can run on its own.

| Skill | Use when |
|---|---|
| `.asek/skills/init-project/SKILL.md` | Starting a new project |
| `.asek/skills/audit-project/SKILL.md` | Understanding and documenting an existing project |
| `.asek/skills/plan-task/SKILL.md` | Planning a new task |
| `.asek/skills/groom-task/SKILL.md` | Re-checking an existing task before or during work |
| `.asek/skills/implement-task/SKILL.md` | Implementing a ready plan |
| `.asek/skills/debug-task/SKILL.md` | Investigating a defect whose cause is unknown |
| `.asek/skills/verify-task/SKILL.md` | Verifying a change with evidence |
| `.asek/skills/code-review-task/SKILL.md` | Reviewing a change, written by an agent or a developer |
| `.asek/skills/finalize-task/SKILL.md` | Closing a task and handing it off for human review |

### Plan approval triggers

Besides the triggers in ENG-13, get plan approval when a task:
- {{project-specific trigger, e.g. touches billing}}
<!-- Delete this section if the project adds no triggers of its own. -->

### Technology profile

- `.asek/profiles/{{profile}}/PROFILE.md`
<!-- List each active profile. Delete this section if none applies. -->

### Checks

These commands are the project's source of truth for verification (VER-03). They override the profile's defaults.

| Check | Command |
|---|---|
| Tests | `{{command}}` |
| Lint / format | `{{command}}` |
| Static analysis | `{{command}}` |
| Build | `{{command}}` |
<!-- Delete rows that don't apply. Never write a command you haven't confirmed exists in the project. -->

### Boundaries

- Production access: {{forbidden | allowed only with per-action authorization (SAF-06)}}
- Don't change without approval: {{paths or areas, e.g. generated code, vendor directories}}
<!-- asek:end -->

## Project-specific instructions

{{Optional. Team instructions that aren't covered above. Delete if empty.}}
