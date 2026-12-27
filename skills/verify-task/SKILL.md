---
name: verify-task
description: Verifies, reviews or finalizes a change using real evidence. Verify mode runs the project's checks and real use cases and records commands, exit codes, results and gaps. Review mode checks a diff against scope, architecture, conventions, requirements and decisions. Finalize mode confirms the definition of done, updates affected docs and prepares the pull request summary. Each mode can run alone. Never commits, merges or deploys on its own.
---

# Verify, review or finalize

## Choose the mode

| Mode | Use when | Can run alone |
|---|---|---|
| **verify** | A change needs evidence that it works | Yes |
| **review** | A diff, branch or pull request needs a code review | Yes. It needs no task file. |
| **finalize** | A verified task needs closing | Yes |

A full task normally runs verify, then review, then finalize. When the user asks for one mode, do only that mode (ENG-10).

## Inputs and context

- The task file, if one exists: its acceptance criteria and verification approach. Without one, use the user's stated expectation or the diff they gave.
- The check commands from `AGENTS.md`, then the active profile, then the project's own files (VER-03).
- For review: `architecture.md`, `conventions.md`, the relevant requirements and decisions.
- Rules: `.asek/rules/verification.md`, plus SAF-12 and SAF-13 for security-relevant changes.

## Boundaries

- Review and verification only report (VER-14). They never commit, push, merge, deploy or act outside the approved scope.
- Fixes go through `implement-task` within the approved scope, followed by verification again.
- A standalone review with no task scope reports findings and doesn't fix them, unless the user asks.

## Steps: verify

1. List what must be shown: each acceptance criterion and each planned check.
2. Run the checks after the last change, in a local or test environment. Run tests only after confirming the test environment is isolated (SAF-09); otherwise ask. For each check, record the command, exit code and relevant output (VER-01).
3. Verify each acceptance criterion by its ID, including the PRD criterion it traces to (VER-06, DOC-15).
4. If runtime behavior changed, run the real use cases and fill in the test sheet (VER-07). If the change affects deployment, run the deployment checks (VER-08).
5. Handle failures as VER-11 and VER-12 describe. If a fix is in scope, hand it to `implement-task`, then verify again.
6. List what wasn't verified (VER-13). Set the verification status (VER-15) in section 9 of the task file.

## Steps: review

1. Get the diff: the task's changes, or the branch, pull request or files the user named.
2. Scope review: every changed file must be explained by the plan, or by the stated purpose when there's no plan (VER-09).
3. Standards review: check against the architecture, conventions, the PRDs and accepted TDRs the task references, and secure-coding basics (VER-10, SAF-12).
4. Record each finding with its evidence (`path:line`), what it violates, severity and proposed resolution. Use section 10 of the task file, or the reply when there's no task file.

## Steps: finalize

1. Check the definition of done (VER-16) against the task file. Any criterion that isn't met keeps the task open.
2. Update the docs and index rows affected by the change (DOC-09, DOC-14), or list them as follow-ups if they're out of scope.
3. Prepare the pull request summary with the evidence. Run Git or delivery actions only when the user asks or the task includes them (SAF-05). Wait for the required reviews and CI.
4. Recommend human review where VER-17 applies. Optionally record lessons learned (ENG-22).
5. Set the status in the task file and its row in `tasks/README.md`:
   - `Done` only when VER-16 is met;
   - otherwise `In review` or `Blocked`, with the reason.

## Outputs

Sections 9–11 of the task file, as each mode requires, or a report in the reply. The reply includes the status and anything still open.

## Approval and stopping conditions

- Stop before any command with side effects outside a local or test environment, and before any Git, delivery or production action (SAF-05, SAF-06).
- Stop if verification needs a check that can't run here. Record it as not verified and explain why.
- Never mark a check as passed unless you ran it (VER-02). Never weaken tests (VER-05).

## Completion criteria

- **verify:** every check and acceptance criterion has recorded evidence or is marked not verified, and the status is set.
- **review:** every changed file has been reviewed for scope and standards, and the findings are recorded with evidence.
- **finalize:** VER-16 is met and the status is `Done`, or the remaining blockers are stated.
