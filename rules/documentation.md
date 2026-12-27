# Documentation Rules

These rules cover how project knowledge is recorded, so that people and agents can rely on it. They apply to new and existing projects.

**Read when:** you create or update project docs, initialize or audit a project, or make a change that affects documented requirements, architecture, decisions, conventions or commands.

## 1. Location and structure

- **DOC-01 Docs paths.** The project's `AGENTS.md` records the actual paths. Always use those. Never edit kit files in `.asek/` inside a project. Defaults:
  - `docs/prds/` for PRDs;
  - `docs/tdrs/` for TDRs;
  - `docs/engineering/` for everything else.
- **DOC-02 One topic, one place.** The project's `AGENTS.md` links to each document and index. Link between documents instead of copying content.

  | Document (default path) | Answers |
  |---|---|
  | `docs/engineering/project-overview.md` | What the product is, its users and actors, current milestone scope, glossary, and how to set it up and run it |
  | `docs/prds/P001-short-title.md` | One focused business capability or decision: what must happen and why, business rules, acceptance criteria |
  | `docs/tdrs/TDR-001-short-title.md` | One technical decision: options, decision, consequences |
  | `docs/engineering/architecture.md` | How it's built: boundaries, components, flows, integrations, failure modes, data model |
  | `docs/engineering/database.md` | Optional. Create it only when the data model is too large for `architecture.md`, then link it from there. |
  | `docs/engineering/conventions.md` | Project-specific naming, structure, patterns, error handling, interfaces |
  | `docs/engineering/tasks/T001/task.md` | One non-trivial task: plan, readiness, implementation notes, verification evidence, outcome |
  | `docs/engineering/tasks/T001/plan.md` | Optional. A plan written ahead of time when several tasks are planned in advance. The task's `task.md` links to it instead of repeating it. |
  | `README.md` in `prds/`, `tdrs/` and `tasks/` | The folder's index (DOC-14) |

  A task folder may also hold evidence files the task refers to, such as logs or exported results.
- **DOC-03 Use the kit templates.** Templates are in `.asek/templates/`. Fill in what you know, and mark unknowns as open questions. Never invent content to fill a section.

## 2. Status and approval

- **DOC-04 Status by document type.**
  - PRDs: `Draft` → `Approved` → `Superseded` / `Deprecated`.
  - TDRs: `Proposed` → `Accepted` / `Rejected` → `Superseded`.
  - Tasks: `Draft` → `Ready` → `In progress` → `In review` → `Done`. A task can also be `Blocked` or `Cancelled`.
  - Agents may create drafts and proposals. Only a human sets `Approved`, `Accepted` or `Rejected`.
  - If the project uses an issue tracker, the tracker's status is authoritative for tasks, and the task file links to the issue.

## 3. Existing projects

- **DOC-05 Keep what exists.** Never overwrite, rename, renumber or restructure existing documentation or instruction files (`AGENTS.md`, `CLAUDE.md`, `README`, existing docs).
  - Create new docs only in the docs paths, and only for topics that aren't already covered. Link to the existing docs.
  - If the project already stores or numbers requirements, decisions or tasks its own way, keep that scheme and record its paths in `AGENTS.md`. Migrating to the kit's scheme is only ever a proposal.
  - Present changes to existing files as proposals in your reply, with the proposed text, its location and the reason. Apply them only after approval.

## 4. Accuracy

- **DOC-06 Facts, assumptions and questions.** A statement taken from code or config cites its source path. Mark anything unconfirmed as `Assumption`, and list unknowns under `Open questions`.
- **DOC-07 Observed behavior is not approval.** Behavior you inferred from code is recorded in a `Draft` PRD. It isn't an approved requirement until a human approves it.
- **DOC-08 No secrets.** Docs never contain secrets or personal data (SAF-01).

## 5. Maintenance

- **DOC-09 Update docs in the same task.** If a change alters documented behavior, architecture, conventions or commands, update the docs and the affected index rows as part of that task. If that's out of scope, list the update as a follow-up.
- **DOC-10 Approved items change only through approval.** A change to an approved PRD or an accepted TDR needs explicit approval (ENG-07, ENG-08). Once approved, update the affected plans, TDRs and acceptance criteria as well.
- **DOC-11 Keep history.** When something is superseded, create a new document and mark the old one `Superseded`, with a link to its replacement. Don't delete old documents.
- **DOC-12 Write for quick reading.** Use short sections, bullets, and exact paths and commands. Don't copy code into docs; link to it. Docs that describe code note when they were last checked against it (date or commit).

## 6. IDs, indexes and references

- **DOC-13 Stable sequential IDs.**
  - Formats: PRDs `P001`, TDRs `TDR-001`, tasks `T001`. The number grows past 999 if needed.
  - The next ID is the highest ID found in the folder or its index, plus one.
  - IDs are never reused. Rejected, superseded, deprecated and cancelled items keep their ID and file.
  - Add the index row in the same change that creates the item.
  - If parallel work created the same ID, renumber the item that hasn't been merged yet, and update its references, before merging.
- **DOC-14 Indexes.** Each of `prds/`, `tdrs/` and `tasks/` has a `README.md` with one row per item:
  - PRDs and TDRs: `ID | Title | Status`.
  - Tasks: `ID | Title | Status | Implements (P/TDR) | Depends on (T)`.
  - If an index and a file disagree, the file is correct; fix the index.
- **DOC-15 Explicit references.**
  - Refer to documents by ID: `P001`, `TDR-001`, `T001`.
  - IDs inside a document (acceptance criteria `AC-n`, business rules `BR-n`, questions `Q-n`) are qualified when referenced from another document: `P001/AC-2`, `P001/BR-1`, `T004/Q-1`.
  - Tasks reference the PRDs and TDRs they implement, the tasks they depend on, and the PRD criteria their own criteria trace to.
  - TDRs reference the PRDs they serve.
  - PRDs don't list tasks; the tasks index shows which tasks implement each PRD.
