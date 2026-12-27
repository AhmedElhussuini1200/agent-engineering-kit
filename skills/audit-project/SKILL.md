---
name: audit-project
description: Understands and documents an existing project without changing it. It reads existing docs and code, discovers the stack, structure, run and test commands, flows, data model and conventions, compares docs with code, and writes evidence-based docs for human review. Existing instruction files and docs are kept, and changes to them are proposed. Use when adopting an existing repository. Never modifies application code.
---

# Audit an existing project

## When to use

- When adopting an existing repository, or when refreshing the docs of an area that has drifted from the code.
- Not for building features or fixing bugs. Once the audit is complete, use `plan-task`, or `debug-task` for a defect.

## Inputs and context

- The repository, and the scope of the audit: the whole project or named areas.
- The docs paths. Defaults: `docs/prds/`, `docs/tdrs/`, `docs/engineering/` (DOC-01).
- Rules: `.asek/rules/engineering.md` (ENG-04, ENG-19), `.asek/rules/documentation.md` (DOC-05 to DOC-07, DOC-13 to DOC-15) and `.asek/rules/safety.md`.

## Boundaries

These apply for the whole audit:

- **Read-only on the project.** Don't modify, reformat, move or delete application code, configuration or existing docs (ENG-19, DOC-05).
- **New files only in the docs paths.** Any change elsewhere, including a new root `AGENTS.md` or `CLAUDE.md`, is a proposal.
- **Commands:**
  - Use read-only commands for investigation (SAF-08).
  - Run tests only under SAF-09, after confirming the test environment is isolated; otherwise ask first. The technology profile says how to check this.
  - Running the application, or any other command with side effects, needs approval.
- **Automation:** CI/CD, deployment and infrastructure files are read and recorded as observed facts (DOC-06). Never change, run or propose changes to them (SAF-19).
- **Secrets:** if you find secrets, don't copy them. Report where they are (SAF-01, SAF-14).

## Steps

1. **Agree the scope.** For a large repository, agree the areas and their depth before you start.
2. **Read what exists.** Read the README, existing docs, `AGENTS.md`, `CLAUDE.md`, and CI and deployment files.
3. **Discover the stack and structure.**
   - Languages, dependency manifests and versions.
   - Entry points, modules and the directory layout.
   - How the project runs: configuration variable names, containers, background workers.
4. **Discover how to run and check it.** Find the setup, run, test, lint, static-analysis and build commands in the manifests, scripts and CI.
   - Label each one as `[Observed: path]`.
   - Run a check only as the Boundaries above allow. Record the result as evidence; don't fix failures.
5. **Trace representative flows.** Pick two to five main or high-risk flows: request, event or job → components → data → result.
6. **Discover the rest:**
   - behavior and business rules visible in code;
   - the data model and its constraints;
   - interfaces;
   - conventions and inconsistencies;
   - test coverage and test layout.
7. **Compare docs with code.** List statements in the docs that conflict with the code, are missing, or can't be confirmed.
8. **Write the docs.** Create docs from `.asek/templates/` only for topics not already covered, and link to existing docs:
   - `project-overview.md`, `architecture.md` and `conventions.md`, describing the current state;
   - PRDs `docs/prds/P001-short-title.md` and onwards, one per business capability observed in code, each `Draft` (DOC-07);
   - TDRs `docs/tdrs/TDR-001-short-title.md` and onwards, only for clear, material choices seen in code, each `Proposed`;
   - a `README.md` index in each folder you create (DOC-14).

   Label every statement (DOC-06). If the project already keeps requirements, decisions or tasks with its own numbering, don't duplicate them in the kit's folders. Link to them, and propose any mapping (DOC-05). Create no tasks during an audit.
9. **Propose the instruction files.**
   - If `AGENTS.md` or `CLAUDE.md` exist, propose the kit block from `.asek/templates/entrypoints/` as an addition.
   - If they don't exist, propose the full files.
   - If existing instruction files or docs let agents stage, commit, push, merge, open pull requests, release or deploy, report this as a conflict with SAF-17 and SAF-19, and propose a change that removes it. If automation does, report it as a finding for the developer.
   - Create or change them only after approval.
10. **Check your footprint.** Confirm that only new files in the docs paths were created, for example with `git status` (SAF-15), and report the result. Leave staging and committing to the developer (SAF-17).

## Outputs

- New docs and indexes in the docs paths.
- A report in your reply containing:
  - a summary of the project;
  - findings, with the conflicts between docs and code;
  - open questions for the owners;
  - proposed changes to existing files;
  - risks noticed, such as missing tests or exposed secrets. Report these; don't fix them.

## Approval and stopping conditions

- Stop and ask before running the application or any command with side effects. Also stop and ask before running tests whose isolation you couldn't confirm (SAF-09).
- Stop if documenting would require changing code or configuration, and report the reason.
- Stop and report at once if you find a secret or a security issue (SAF-14).
- Never set PRDs to `Approved` or TDRs to `Accepted` (DOC-04).

## Completion criteria

- The docs cover the agreed scope, and every statement is labeled.
- Every PRD and TDR created is listed in its index, with IDs that follow DOC-13.
- Run and check commands are documented, with each marked as observed or verified.
- Conflicts between docs and code, and the open questions, are listed.
- Changes to existing files are presented as proposals only.
- The footprint check confirms no application code, configuration or existing docs were changed.
