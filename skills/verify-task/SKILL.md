---
name: verify-task
description: Verifies a change with real evidence. It runs the project's checks after the last change, verifies each acceptance criterion by its ID, exercises real behavior when runtime behavior changed, and records commands, exit codes, results, gaps and a verification status. Use after implement-task, or on its own whenever a change needs evidence that it works. Fixes go to implement-task. Only inspects Git; never stages, commits, pushes or deploys.
---

# Verify a change

## When to use

- After `implement-task`, before `code-review-task` and `finalize-task`.
- On its own, whenever a change needs evidence that it works. Without a task file, use the user's stated expectation or the diff they gave.

## Inputs and context

- The task file, if one exists: its acceptance criteria and verification approach.
- The check commands from `AGENTS.md`, then the active profile, then the project's own files (VER-03).
- Rules: `.asek/rules/verification.md`, plus SAF-12 and SAF-13 for security-relevant changes.

## Boundaries

- Verification only reports (VER-14). Git use is read-only inspection (SAF-15). Never stage, commit, push, merge, open or approve pull requests, or deploy (SAF-17).
- Run checks locally or in a test environment. Running the project's check commands isn't running a pipeline (SAF-19).
- Fixes go through `implement-task` within the approved scope, followed by verification again.

## Steps

1. List what must be shown: each acceptance criterion and each planned check.
2. Run the checks after the last change, in a local or test environment. Run tests only after confirming the test environment is isolated (SAF-09); otherwise ask. For each check, record the command, exit code and relevant output (VER-01).
3. Verify each acceptance criterion by its ID, including the PRD criterion it traces to (VER-06, DOC-15).
4. If runtime behavior changed, run the real use cases and fill in the test sheet (VER-07). If configuration or the data schema changed, run the VER-08 checks.
5. Handle failures as VER-11 and VER-12 describe. If a fix is in scope, hand it to `implement-task`, then verify again.
6. List what wasn't verified (VER-13). Set the verification status (VER-15) in section 9 of the task file.

## Outputs

Section 9 of the task file, or a report in the reply when there's no task file. The reply includes the verification status and anything not verified.

## Approval and stopping conditions

- Stop before any command with side effects outside a local or test environment, and before any production action (SAF-05, SAF-06). Ask before creating or switching a branch (SAF-16).
- Stop if verification needs a check that can't run here. Record it as not verified and explain why.
- Never mark a check as passed unless you ran it (VER-02). Never weaken tests (VER-05).

## Completion criteria

- Every check and acceptance criterion has recorded evidence or is marked not verified.
- The verification status is set.
