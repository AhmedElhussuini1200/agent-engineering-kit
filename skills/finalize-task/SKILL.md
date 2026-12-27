---
name: finalize-task
description: Finalizes a task and prepares it for human review. It confirms the verification evidence is recorded and still current, checks the review findings and the definition of done, updates the affected docs and index rows, sets the task status, and presents the handoff with the changed files, evidence, open items and the Git steps left to the developer. Use when a task's implementation, verification and review are complete, or on its own to close out a task. Never stages, commits, pushes, opens pull requests, merges or deploys.
---

# Finalize a task

## When to use

- After `verify-task` and `code-review-task`, to close a task.
- On its own, to close out a task whose work is already done.

## Inputs and context

- The task file, especially sections 8–11, and its row in `tasks/README.md`.
- The change, read with read-only Git commands (SAF-15).
- The docs the change affects.
- Rules: VER-01 and VER-15 to VER-17 in `.asek/rules/verification.md`, DOC-09 and DOC-14 in `.asek/rules/documentation.md`, and SAF-17 to SAF-19 in `.asek/rules/safety.md`.

## Steps

1. **Bring the evidence up to date.** Section 9 must hold evidence from after the last change (VER-01), and its status must match the results (VER-15). If evidence is missing, or the code changed since, run `verify-task` first.
2. **Check the review.** Section 10 must have no open blocking finding. If no review was done, run `code-review-task`, or record that the change wasn't reviewed.
3. **Check the definition of done** (VER-16). Any criterion that isn't met keeps the task open.
4. **Update the docs** and index rows affected by the change (DOC-09, DOC-14), or list them as follow-ups if they're out of scope.
5. **Fill in section 11.** Recommend human review where VER-17 applies. Optionally record lessons learned (ENG-22).
6. **Set the status** in the task file and its row in `tasks/README.md`:
   - `Done` only when VER-16 is met;
   - otherwise `In review` or `Blocked`, with the reason.
7. **Present the handoff** (SAF-18): the changed files, the evidence, open items, delivery notes, and the Git steps left to the developer. Optionally suggest a commit message or pull request description, as text. Then stop.

## Outputs

Section 11 of the task file, the updated docs and index rows, and the handoff in the reply.

## Approval and stopping conditions

- Never stage, commit, push, open pull requests, merge, release or deploy (SAF-17, SAF-19). List them as developer steps.
- Stop if evidence is missing or stale and can't be refreshed here. Keep the task open and say why.
- Never set `Done` when VER-16 isn't met.

## Completion criteria

- The evidence is current and the status in the task file and index matches it.
- Affected docs and index rows are updated, or listed as follow-ups.
- The handoff has been presented, and nothing was staged, committed or pushed.
