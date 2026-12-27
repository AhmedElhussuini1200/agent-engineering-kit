---
name: groom-task
description: Grooms an existing task. It re-checks the plan against the current code, the referenced PRDs and TDRs and the status of the tasks it depends on, updates what is out of date, logs the grooming, asks again for approval when the change touches an approval trigger, and sets the readiness status. Use when a task file exists and is about to start or may be out of date. For a new request use plan-task. Changes no application code.
---

# Groom a task

## When to use

- A task file exists and is about to start, or may be out of date (ENG-12).
- `implement-task` found that a task isn't ready, or that its plan may be stale.
- Not for a new request: use `plan-task`.

## Inputs and context

- The task's `task.md`, its `plan.md` if there is one, and everything they reference.
- The current code and tests in the affected areas (ENG-11).
- The PRD, TDR and task indexes (DOC-14).
- Rules: `.asek/rules/engineering.md` (ENG-07, ENG-08, ENG-12, ENG-13) and `.asek/rules/documentation.md` (DOC-10, DOC-14, DOC-15).

## Steps

1. Read the task's `task.md`, its `plan.md` if there is one, and everything they reference.
2. Re-check the plan against the current code, the referenced PRDs and TDRs (including any that were superseded), and the status of the tasks it depends on in the index (ENG-12).
3. If a conflict appears, stop and apply ENG-07.
4. Update the out-of-date parts of the plan where it lives, and add a row to the grooming log in section 7.
5. If the plan changed in an area covered by ENG-13, its earlier approval no longer applies. Ask again.
6. Complete the readiness checklist in section 7, then set `Ready`, `Draft` or `Blocked` in the task file and the index.

## Outputs

The updated task file and index row. The reply states what changed, the status, and the open questions and approvals still needed.

## Approval and stopping conditions

- Stop on a conflict (ENG-07), on a blocking open question, or when an ENG-13 trigger needs approval again.
- Never edit a requirement or decision to fit the plan (ENG-08). Never set `Approved` or `Accepted` (DOC-04).
- Change no application code.

## Completion criteria

- The plan matches the current code, requirements and decisions, or each difference is recorded as a question or conflict.
- The grooming log has a row for this grooming.
- The readiness checklist is complete, the status is set, and every blocker is stated.
