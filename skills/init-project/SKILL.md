---
name: init-project
description: Starts a new project from business understanding to reviewed specifications. It discovers the problem, users, flows and rules; drafts focused PRDs and proposed TDRs for human approval; then produces architecture, conventions, entry points, indexes and an ordered first task list. Use when a project has little or no application code yet. Writes no application code.
---

# Initialize a new project

## When to use

- A new product or project with little or no application code.
- Not for a repository that already has meaningful code: use `audit-project` instead.

## Inputs and context

- The user's description of the product: problem, users, goals. Ask for it if it's missing.
- Any existing material, such as briefs, notes or designs.
- The docs paths. Defaults: `docs/prds/`, `docs/tdrs/`, `docs/engineering/` (DOC-01).
- Rules: `.asek/rules/engineering.md` and `.asek/rules/documentation.md`, especially DOC-02 and DOC-13 to DOC-15.

## Steps

The order matters. Each document is built on the one approved before it.

1. **Check the starting point.** Confirm the repository has no meaningful application code. If any files already exist (`AGENTS.md`, `CLAUDE.md`, docs), keep them and propose additions only (DOC-05).
2. **Understand the business** (ENG-05).
   - Identify the problem, users and goals.
   - Then the core use cases, business flows, entities, business rules and boundaries.
   - Then the external systems.
   - Don't discuss technology yet. Ask questions in groups (ENG-20).
3. **Record the product context.** Create `project-overview.md` from `.asek/templates/project-overview.md` with the purpose, actors, current milestone scope, non-goals and glossary. Leave the stack and setup sections for later.
4. **Draft the PRDs.**
   - Split the milestone into focused business capabilities or decisions. Create one PRD per capability from `.asek/templates/prd.md`: `docs/prds/P001-short-title.md`, `P002-…`.
   - Number them as DOC-13 describes, and create `docs/prds/README.md` with one row per PRD (DOC-14).
   - Every PRD is `Draft`. Record unresolved product policies as open questions; never invent them (ENG-06).
   - **Gate:** stop until the user has approved the PRDs for the milestone (DOC-04).
5. **Propose the TDRs.**
   - For each material choice (for example stack, architecture style, data storage), create a `Proposed` TDR from `.asek/templates/tdr.md`: `docs/tdrs/TDR-001-short-title.md`, with options, trade-offs and a recommendation. Link each one to the PRDs it serves.
   - Create `docs/tdrs/README.md`.
   - Base the options on the approved PRDs, not on habit or on examples from other projects (ENG-17).
   - Defer detailed choices to the tasks that need them.
   - **Gate:** stop until the user accepts or rejects each TDR.
6. **Draft the architecture.**
   - Create `architecture.md` from the approved PRDs and accepted TDRs: context, components, key flows (linked to PRD IDs), interfaces, data model and relevant failure modes.
   - Keep it proportional to the milestone. Mark unresolved items as `[Proposed]` or as open questions.
7. **Propose conventions.** Create `conventions.md` with project-specific conventions marked `[Proposed]`. Don't repeat the technology profile.
8. **Create the entry points.**
   - Complete the stack section of `project-overview.md` from the accepted TDRs.
   - Create `AGENTS.md` and `CLAUDE.md` from `.asek/templates/entrypoints/`, with the docs paths and the active profile.
   - Leave the check commands as placeholders until the project skeleton exists.
9. **Review gate.** Present the complete set of documents for human review. Apply the requested changes.
10. **Plan the work.**
    - Break the milestone into focused tasks, ordered by real dependencies.
    - The first task is normally a minimal runnable foundation: project skeleton, run instructions and initial checks that run locally. CI/CD, deployment and hosting are set up by the developer (SAF-19).
    - Create each task with `plan-task` as `docs/engineering/tasks/T001/task.md` and onwards, with an optional `plan.md` when they're planned in advance. Add each task to `docs/engineering/tasks/README.md`, along with the PRDs and TDRs it implements and the tasks it depends on.

## Outputs

```text
AGENTS.md, CLAUDE.md
docs/prds/README.md, P001-….md …
docs/tdrs/README.md, TDR-001-….md …
docs/engineering/project-overview.md, architecture.md, conventions.md
docs/engineering/tasks/README.md, T001/task.md …
```

## Approval and stopping conditions

- Stop at the gates in steps 4, 5 and 9.
- Stop when a blocking product question is unanswered. Record it and ask.
- Never set `Approved` or `Accepted` yourself (DOC-04).
- Write no application code. The skeleton is built through the first task, using `implement-task`.

## Completion criteria

- The milestone PRDs are `Approved`, and their remaining open questions are listed.
- Every material technical choice has an `Accepted` or `Rejected` TDR, or is explicitly deferred to a task.
- Overview, architecture, conventions and entry points exist, and the user has reviewed them.
- Every PRD, TDR and task appears in its index with the correct status. IDs follow DOC-13.
- An ordered task list exists, starting with the foundation task, and every task references the PRDs and TDRs it implements.
