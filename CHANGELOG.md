# Changelog

## 0.3.0 (2026-12-27)

Focused skills, and a development-only scope.

- **Skills:** each responsibility is now its own skill, usable on its own:
  - `groom-task` and `debug-task` are extracted from `plan-task`, which now only plans;
  - `code-review-task` and `finalize-task` are extracted from `verify-task`, which now only verifies;
  - `code-review-task` reviews changes written by agents and by developers, and never reverts a developer's changes;
  - `finalize-task` refreshes the evidence, updates the docs and task status, and presents the handoff for human review.
- **Scope:** new rule SAF-19. CI/CD, deployment workflows, release management, package publishing and infrastructure are out of scope. Agents never create, configure, run or modify them; audits document existing automation as an observed fact.
- **Changed rules:** VER-08 now covers configuration and schema changes checked locally, with delivery notes for the developer. SAF-05, the intro to section 1 of `safety.md` and ENG-01 point to SAF-19. The Git policy (SAF-15 to SAF-18) is unchanged.
- **Templates:** the `AGENTS.md` entry point lists the nine skills and SAF-19. In `task.md`, "Deployment checks" is now "Configuration and schema checks", and Finalization has delivery notes. In `architecture.md`, deployment is documentation only.
- **Other files:** `init-project` and `audit-project`, the `laravel` profile and the README follow the new scope.
- **Existing projects:** replace `.asek/`, then update the "Rules" and "Workflow and skills" parts of the kit block in the project's `AGENTS.md` by hand from `templates/entrypoints/AGENTS.md`. Task files that already have a "Deployment checks" section can keep it.

## 0.2.0 (2026-12-27)

Strict, human-controlled Git and delivery policy.

- **Rules:** new section 7 in `safety.md`:
  - SAF-15: read-only Git inspection is allowed;
  - SAF-16: creating or switching a branch needs approval;
  - SAF-17: staging, commits, pushes, merges, rebases, pull requests, releases and deployments are forbidden for agents, and no approval can allow them;
  - SAF-18: the agent hands off the changes and evidence for human review.
- **Changed rules:** SAF-05, SAF-06, VER-08, VER-14, VER-16, ENG-01 and ENG-10 now point to the new rules and no longer let agents run Git or delivery actions.
- **Skills:** `implement-task`, `verify-task` and `audit-project` follow the policy. `verify-task` finalize mode now ends with a handoff instead of a pull request.
- **Templates:** the `AGENTS.md` entry point, `conventions.md` (Git workflow) and `task.md` (Finalization) follow the policy.
- **Existing projects:** replace `.asek/`, then update the "Rules" and "Workflow and skills" parts of the kit block in the project's `AGENTS.md` by hand from `templates/entrypoints/AGENTS.md`. The safety rules apply as soon as `.asek/` is replaced.

## 0.1.0 (2026-12-27, not yet tested on a real project)

First version.

- **Rules:** `engineering.md` (ENG-01–22), `safety.md` (SAF-01–14), `verification.md` (VER-01–17), `documentation.md` (DOC-01–15).
- **Skills:** `init-project`, `audit-project`, `plan-task` (plan / groom / debug), `implement-task`, `verify-task` (verify / review / finalize).
- **Templates:** project `AGENTS.md` and `CLAUDE.md`, `project-overview.md`, `prd.md`, `tdr.md`, `architecture.md`, `conventions.md`, `task.md`.
- **Profiles:** `laravel`, checked against the Laravel 13.x documentation.
- **Project documentation structure:**
  - `docs/prds/P001-*.md`;
  - `docs/tdrs/TDR-001-*.md`;
  - `docs/engineering/tasks/T001/task.md`, with an optional `plan.md`;
  - a `README.md` index in each of those folders;
  - stable IDs that are never reused, and references by ID.
