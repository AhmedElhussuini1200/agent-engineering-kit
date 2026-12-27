---
name: implement-task
description: Implements a task that is ready, staying within its approved scope. It follows project conventions, adds or updates tests for changed behavior, records implementation notes and deviations, and stops on conflicts or scope growth instead of choosing a new direction. Use after plan-task has produced a Ready task or an approved short plan. Hands off to verify-task. Only inspects Git; never stages, commits, pushes or deploys, and asks before creating or switching a branch.
---

# Implement a task

## When to use

- A task file has status `Ready`, or a trivial change has a short plan in the reply.
- If the task isn't ready, or its plan may be out of date, run `groom-task` first.

## Inputs and context

- The task file, and everything it links to.
- `conventions.md`, the active technology profile, and the relevant code and tests.
- Rules: `.asek/rules/engineering.md` (ENG-11, ENG-15 to ENG-18) and `.asek/rules/safety.md`.

## Steps

1. **Confirm readiness** (ENG-12).
   - Check that the blocking questions are answered, the approvals are present and the dependencies are complete.
   - If the code has changed since the plan was written, run `groom-task` first.
2. **Set the status** to `In progress` in the task file and its row in `tasks/README.md` (DOC-14). Update an issue tracker only if the user asks.
3. **Work on the current branch.** If the task needs a new branch or a different one, ask first (SAF-16). The developer stages and commits the work (SAF-17).
4. **Read before you edit.** Read the code you'll change and its callers, the relevant tests and the conventions.
5. **Implement the plan in order.**
   - Follow the plan's steps and the real dependencies, building lower-level parts before the code that uses them where that applies.
   - Follow project conventions and accepted decisions (ENG-18).
   - Make the smallest change that fits (ENG-17).
6. **Test while you build.** Add or update tests for changed behavior (VER-04). Run fast checks as you go for feedback, running tests only as SAF-09 allows. Formal verification belongs to `verify-task`.
7. **Stay in scope.**
   - Something outside the plan becomes a follow-up, not a change (ENG-15).
   - If the plan has to change, stop and re-plan (ENG-16).
   - If a conflict appears, stop and apply ENG-07.
8. **Record implementation notes** in section 8 of the task file: changes made, deviations with their approval, and follow-ups.
9. **Self-check the diff** with read-only Git commands (SAF-15). Every changed file must be explained by the plan. Remove debug code and temporary files.
10. **Hand off** to `verify-task`, which is followed by `code-review-task` and `finalize-task`. Leave the status `In progress` until verification records its result.

## Outputs

- Code and test changes within the approved scope.
- Section 8 of the task file, completed.
- A short reply covering what changed, any deviations, follow-ups, and that verification comes next.

## Approval and stopping conditions

- Stop if the task isn't ready, or if a conflict, a scope change or a new ENG-13 trigger appears.
- Get approval for each action before any action listed in SAF-05 or SAF-06 that the plan didn't already approve. Examples: adding a dependency, running a migration on a shared environment, creating or switching a branch (SAF-16).
- Stop if the approved approach turns out not to work. Report the evidence and options; don't switch designs silently.
- Never stage, commit, push or deploy, even if the plan lists it (SAF-17). Never create or change CI/CD, deployment or infrastructure configuration (SAF-19). Leave these as steps for the developer.
- Stop and report at once on any safety issue (SAF-14).

## Completion criteria

- Every planned step is implemented, or its deviation is recorded and approved.
- Tests for the changed behavior are written or updated.
- Every changed file is explained by the plan, and no debug code or secrets remain.
- Implementation notes are recorded, and the task is handed to `verify-task`.
