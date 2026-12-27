---
name: debug-task
description: Investigates a defect whose cause is unknown. It records the symptom without assuming a cause, gathers evidence, reproduces the problem in a local or test environment, and identifies the root cause with evidence, or states the remaining hypotheses. It presents fix options when the fix is consequential. Use when something is broken and the cause is unknown; it can stop at a diagnosis. The fix is planned with plan-task and built with implement-task. Changes no application code, except a failing test the user agrees to.
---

# Debug a defect

## When to use

- Something is broken and the cause is unknown.
- When the user asks for a diagnosis only, stop after the diagnosis.
- Not when the cause and fix are already known: plan the fix with `plan-task`.

## Inputs and context

- The report: the symptom, where it was seen, and the steps that trigger it, if known.
- The task file, if the defect belongs to one.
- The relevant code, tests, logs and recent changes. Read recent changes with read-only Git commands (SAF-15).
- Rules: ENG-14 in `.asek/rules/engineering.md`, and SAF-08 and SAF-09 in `.asek/rules/safety.md`. Section 4 of `.asek/templates/task.md`.

## Steps

1. Record the symptom as reported, without assuming a cause (ENG-14).
2. Gather evidence: error messages, logs, failing tests, recent changes.
3. Reproduce the bug in a local or test environment when practical (SAF-09).
   - Prefer a failing test over temporary code changes.
   - Remove any temporary diagnostics before you finish.
4. Identify the root cause with evidence. If the evidence is inconclusive, say so and list the hypotheses.
5. Present fix options with trade-offs when the fix is consequential.
6. Record the results in section 4 of the task file if one exists. Otherwise record them in the reply; `plan-task` adds them to section 4 when it creates the task for the fix.
7. Hand off to `plan-task` for the fix, unless the user asked for a diagnosis only.

## Outputs

A diagnosis: the symptom, reproduction, evidence, root cause or hypotheses, and fix options.

## Approval and stopping conditions

- Stop before any command with side effects outside a local or test environment (SAF-05, SAF-09).
- Change no application code. A failing test is the only exception, and only if the user agrees.
- Stop and report at once if you find a secret or a security issue (SAF-14).

## Completion criteria

- The symptom and reproduction are recorded, or the reason it couldn't be reproduced.
- The root cause is supported by evidence, or the uncertainty and hypotheses are stated.
- No temporary diagnostics remain.
