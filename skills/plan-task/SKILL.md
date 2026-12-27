---
name: plan-task
description: Plans a task, grooms an existing plan, or investigates a bug. Plan mode turns a request into a focused task file with scope, acceptance criteria, dependencies and verification approach. Groom mode re-checks an existing plan against current code, requirements and decisions. Debug mode finds a root cause from evidence. Missing requirements and consequential decisions become open questions or proposals, never silent assumptions. Use before implementing any non-trivial change. Changes no application code.
---

# Plan, groom or debug a task

## Choose the mode

| Mode | Use when | Can run alone |
|---|---|---|
| **plan** | A new request needs a plan | Yes |
| **groom** | A task file exists and may be out of date, or is about to start | Yes |
| **debug** | Something is broken and the cause is unknown | Yes. It can stop at a diagnosis. |

Default to **plan**. Use **groom** when the request names an existing task. Use **debug** when the request describes a defect.

## Inputs and context

- The request (plan or debug), or the task file (groom).
- `AGENTS.md`, then only the project docs relevant to the task (DOC-02). Start from the PRD, TDR and task indexes, then open the PRDs, TDRs, architecture and conventions the task needs.
- The relevant code and tests (ENG-11).
- Rules: `.asek/rules/engineering.md` and `.asek/rules/documentation.md` (DOC-13 to DOC-15). For security-relevant tasks, also `.asek/rules/safety.md`.
- Templates: `.asek/templates/task.md`, and `.asek/templates/tdr.md` when you propose a TDR.

## Steps: plan

1. **Size the task.**
   - A trivial change (ENG-10) gets a short plan in the reply. Stop there.
   - A large request is split into focused tasks, ordered by real dependencies.
2. **Read the context.**
   - Find the PRDs and TDRs that cover the request.
   - Search for an existing implementation.
3. **Check for conflicts** with approved PRDs, accepted TDRs and the safety rules. If there is one, stop and apply ENG-07.
4. **Find the gaps.** Where a requirement or consequential decision is missing:
   - a blocking gap becomes an open question, a `Draft` PRD, or a `Proposed` TDR with options (ENG-06);
   - a non-blocking gap becomes a labeled `[Assumption]` in the plan.

   Each item in the plan traces to a PRD ID (for example `P001/AC-2`), the user's request, or a labeled assumption.
5. **Create the task.**
   - Take the next free ID (DOC-13) and create `docs/engineering/tasks/Tnnn/task.md`.
   - Add the task's row to `tasks/README.md` in the same change (DOC-14).
   - Fill in sections 1–3 and 5 of the template, and section 6 if there are conflicts.
   - Record the PRDs and TDRs it implements and the tasks it depends on, by ID (DOC-15).
   - Acceptance criteria must be observable and trace to PRD criteria where they exist.
   - When several tasks are planned in advance, each task's plan may go in its own `Tnnn/plan.md`, with `task.md` linking to it.
6. **Check the approval triggers** (ENG-13). If one applies, list it in section 7 and ask for approval.
7. **Set the status** in the task file and the index:
   - `Ready` when ENG-12 is met;
   - otherwise `Draft`, or `Blocked` with the reason.

## Steps: groom

1. Read the task's `task.md`, its `plan.md` if there is one, and everything they reference.
2. Re-check the plan against the current code, the referenced PRDs and TDRs (including any that were superseded), and the status of the tasks it depends on in the index (ENG-12).
3. Update the out-of-date parts of the plan where it lives, and add a row to the grooming log.
4. If the plan changed in an area covered by ENG-13, its earlier approval no longer applies. Ask again.
5. Complete the readiness checklist, then set `Ready`, `Draft` or `Blocked` in the task file and the index.

## Steps: debug

1. Record the symptom as reported, without assuming a cause (ENG-14).
2. Gather evidence: error messages, logs, failing tests, recent changes.
3. Reproduce the bug in a local or test environment when practical (SAF-09).
   - Prefer a failing test over temporary code changes.
   - Remove any temporary diagnostics before you finish.
4. Identify the root cause with evidence. If the evidence is inconclusive, say so and list the hypotheses.
5. Present fix options with trade-offs when the fix is consequential.
6. Record the results in section 4 of the task file, or in the reply for a small bug. Then continue in plan mode for the fix, unless the user asked for a diagnosis only.

## Outputs

A task file with status `Ready`, `Draft` or `Blocked`, or a short plan in the reply. In debug mode, the output is a diagnosis. The list of open questions and requested approvals goes in the reply.

## Approval and stopping conditions

- Stop on a conflict (ENG-07), on a blocking open question, or when an ENG-13 trigger needs approval.
- Never fill a requirement or consequential decision yourself (ENG-06). Never set a decision to `Accepted` (DOC-04).
- Change no application code. A failing test written during debugging is the only exception, and only if the user agrees.

## Completion criteria

- Every acceptance criterion is observable, and every planned item traces to a source or a labeled assumption.
- Scope, affected areas, dependencies, risks and the verification approach are filled in.
- The status is set, and every blocker is stated.
- Debug only: the root cause is supported by evidence, or the uncertainty is stated.
