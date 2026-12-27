---
name: plan-task
description: Plans a new task. It turns a request into a focused task file with scope, acceptance criteria, dependencies, risks and a verification approach, each traced to a PRD, the request or a labeled assumption. Missing requirements and consequential decisions become open questions or proposals, never silent assumptions. Use before implementing any non-trivial change. For an existing task file use groom-task; for a defect whose cause is unknown, use debug-task first. Changes no application code.
---

# Plan a task

## When to use

- A new request needs a plan, including the fix for a bug that `debug-task` has diagnosed.
- Not for an existing task file: use `groom-task`.
- Not for a defect whose cause is unknown: use `debug-task` first.

## Inputs and context

- The request, and the diagnosis from `debug-task` if there is one.
- `AGENTS.md`, then only the project docs relevant to the task (DOC-02). Start from the PRD, TDR and task indexes, then open the PRDs, TDRs, architecture and conventions the task needs.
- The relevant code and tests (ENG-11).
- Rules: `.asek/rules/engineering.md` and `.asek/rules/documentation.md` (DOC-13 to DOC-15). For security-relevant tasks, also `.asek/rules/safety.md`.
- Templates: `.asek/templates/task.md`, and `.asek/templates/tdr.md` when you propose a TDR.

## Steps

1. **Size the task.**
   - A trivial change (ENG-10) gets a short plan in the reply. Stop there.
   - A large request is split into focused tasks, ordered by real dependencies.
2. **Read the context.**
   - Find the PRDs and TDRs that cover the request.
   - Search for an existing implementation.
3. **Check for conflicts** with approved PRDs, accepted TDRs and the safety rules. If there is one, stop and apply ENG-07. Work outside the kit's scope (SAF-19) is reported, not planned.
4. **Find the gaps.** Where a requirement or consequential decision is missing:
   - a blocking gap becomes an open question, a `Draft` PRD, or a `Proposed` TDR with options (ENG-06);
   - a non-blocking gap becomes a labeled `[Assumption]` in the plan.

   Each item in the plan traces to a PRD ID (for example `P001/AC-2`), the user's request, or a labeled assumption.
5. **Create the task.**
   - Take the next free ID (DOC-13) and create `docs/engineering/tasks/Tnnn/task.md`.
   - Add the task's row to `tasks/README.md` in the same change (DOC-14).
   - Fill in sections 1–3 and 5 of the template, and section 6 if there are conflicts. For a diagnosed bug, also fill in section 4 from the diagnosis.
   - Record the PRDs and TDRs it implements and the tasks it depends on, by ID (DOC-15).
   - Acceptance criteria must be observable and trace to PRD criteria where they exist.
   - When several tasks are planned in advance, each task's plan may go in its own `Tnnn/plan.md`, with `task.md` linking to it.
6. **Check the approval triggers** (ENG-13). If one applies, list it in section 7 and ask for approval.
7. **Set the status** in the task file and the index:
   - `Ready` when ENG-12 is met;
   - otherwise `Draft`, or `Blocked` with the reason.

## Outputs

A task file with status `Ready`, `Draft` or `Blocked`, or a short plan in the reply. The list of open questions and requested approvals goes in the reply.

## Approval and stopping conditions

- Stop on a conflict (ENG-07), on a blocking open question, or when an ENG-13 trigger needs approval.
- Never fill a requirement or consequential decision yourself (ENG-06). Never set a decision to `Accepted` (DOC-04).
- Change no application code.

## Completion criteria

- Every acceptance criterion is observable, and every planned item traces to a source or a labeled assumption.
- Scope, affected areas, dependencies, risks and the verification approach are filled in.
- The status is set, and every blocker is stated.
