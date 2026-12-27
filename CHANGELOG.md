# Changelog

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
