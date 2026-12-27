# ASEK: AI Software Engineering Kit

A lightweight, reusable set of **rules, skills, templates and technology profiles** for AI-assisted software development. It works for new projects and for existing ones, with any coding agent that reads `AGENTS.md`.

The kit is plain Markdown. It guides agents; it doesn't enforce anything. Use your Git provider's protections (required reviews, required CI checks, protected branches) for enforcement.

Git stays under human control. Agents may only inspect it (status, diff, log), and they ask before creating or switching a branch. The developer does all staging, commits, pushes, merges, rebases, pull requests, releases and deployments by hand. The agent's work ends when it presents the changes and the verification evidence for review (SAF-15 to SAF-18).

The kit covers software development only: project documentation, requirements, technical decisions, task planning, implementation, debugging, local testing, verification, code review and finalization. CI/CD, deployment, release management, package publishing and infrastructure stay with the developer. Agents document existing automation during an audit, but never create, change or run it (SAF-19).

## Contents

```text
rules/        Universal engineering, safety, verification and documentation rules (IDs: ENG, SAF, VER, DOC)
skills/       init-project, audit-project, plan-task, groom-task, implement-task, debug-task,
              verify-task, code-review-task, finalize-task (Agent Skills format)
templates/    Project document templates and the project's AGENTS.md / CLAUDE.md entry points
profiles/     Technology profiles. First profile: laravel
CHANGELOG.md  Kit version and changes
```

The kit's own `README.md`, `AGENTS.md` and `CLAUDE.md` describe and maintain the kit. They are **not** copied into projects.

## Agent support

| Agent | How it finds the kit | Status |
|---|---|---|
| Claude Code | Reads `CLAUDE.md`, which imports `@AGENTS.md` | Checked against vendor docs; to be confirmed in real-project testing |
| Codex | Reads `AGENTS.md` | Checked against vendor docs (lower confidence); to be confirmed |
| GitHub Copilot | Reads `AGENTS.md` (varies by surface) | Checked against vendor docs; to be confirmed |
| Cursor | Not yet checked | Unverified |

Agents open skills by the paths listed in the project's `AGENTS.md`, so no agent-specific setup is required.

## Install: manual copy

From the root of the target project:

```bash
mkdir -p .asek
cp -R /path/to/asek/rules /path/to/asek/skills /path/to/asek/templates /path/to/asek/profiles /path/to/asek/CHANGELOG.md .asek/
```

Copy only these items. In particular, don't copy the kit's root `AGENTS.md` or `CLAUDE.md` into `.asek/`. Some agents load instruction files from any folder they read, and the kit's maintenance instructions would then mix with project work. Commit `.asek/` so the whole team uses the same kit version.

### New project

1. Copy the kit as shown above.
2. Copy `.asek/templates/entrypoints/AGENTS.md` and `CLAUDE.md` to the project root. Keep any that already exist, and add the kit block to them instead.
3. Ask your agent: *"Initialize this project using `.asek/skills/init-project/SKILL.md`."*
4. Review and approve the PRDs, TDRs and other documents when the agent stops at each approval point.

### Existing project

1. Copy the kit as shown above. Don't touch any existing files.
2. Ask your agent: *"Audit this project using `.asek/skills/audit-project/SKILL.md`."*
3. The agent documents the project without changing code, configuration or existing docs. It proposes changes to `AGENTS.md` and `CLAUDE.md` for you to review.
4. Apply the proposals you approve.

## Generated project documentation

Default paths (DOC-01). A project can set other paths in its `AGENTS.md`, and existing projects keep their own schemes (DOC-05).

```text
AGENTS.md                         entry point for every agent
CLAUDE.md                         @AGENTS.md
.asek/                            this kit (never edited inside the project)
docs/
├── prds/
│   ├── README.md                 index: ID | Title | Status
│   ├── P001-short-title.md       one focused business capability or decision
│   └── P002-short-title.md
├── tdrs/
│   ├── README.md                 index: ID | Title | Status
│   └── TDR-001-short-title.md    one technical decision
└── engineering/
    ├── project-overview.md       purpose, actors, scope, glossary, setup and run
    ├── architecture.md           structure, flows, interfaces, data model
    ├── database.md               optional, when the data model outgrows architecture.md
    ├── conventions.md            project-specific conventions
    └── tasks/
        ├── README.md             index: ID | Title | Status | Implements | Depends on
        ├── T001/
        │   ├── task.md           plan, readiness, implementation notes, evidence, outcome
        │   └── plan.md           optional, when tasks are planned in advance
        └── T002/
            └── task.md
```

- IDs are sequential and never reused (DOC-13).
- References use IDs: `P001`, `P001/AC-2`, `TDR-001`, `T001` (DOC-15).

## Daily use

| Ask your agent to | Skill |
|---|---|
| Plan a new task | `plan-task` |
| Re-check an existing task before or during work | `groom-task` |
| Implement a ready task | `implement-task` |
| Investigate a defect whose cause is unknown | `debug-task` |
| Verify a change with evidence | `verify-task` |
| Review a change, written by an agent or a developer | `code-review-task` |
| Close a task and hand it off for human review | `finalize-task` |

Each skill can be used on its own, for example "review this diff" (ENG-10). A full task runs plan → groom (when needed) → implement → verify → code review → finalize, then the developer reviews and delivers it.

## Optional: native skill discovery

Some agents can also discover skills from their own folders. For example, Claude Code uses `.claude/skills/` and Codex uses `.agents/skills/`. To use that, copy the folders from `.asek/skills/`. `.asek/skills/` stays the source; copy again after each kit update.

## Update

1. Read `CHANGELOG.md` for the new version.
2. Replace the project's `.asek/` folder entirely with the new copy.
3. Nothing outside `.asek/` is touched. If the entry-point templates changed, compare them with the project's `AGENTS.md` and apply the changes by hand.

## Extend

- **Technology profile:** add `profiles/<technology>/PROFILE.md` with knowledge only (version detection, commands, conventions, pitfalls). Workflow stays in the skills.
- **Skill:** add `skills/<name>/SKILL.md` in the Agent Skills format, and list it in the entry-point template.
- **Rule:** append a new ID. Existing IDs never change.

See `AGENTS.md` for the maintenance rules.
