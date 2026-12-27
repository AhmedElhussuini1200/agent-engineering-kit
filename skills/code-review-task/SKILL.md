---
name: code-review-task
description: Reviews a code change, whether an agent or a developer wrote it. It checks every changed file against the stated purpose, the project's architecture and conventions, the referenced PRDs and accepted TDRs, test coverage and secure-coding basics, and records each finding with evidence, severity and a proposed resolution. Use for a task's diff, or on its own for any diff, branch, pull request or files the user names; no task file is needed. Reports findings and changes no code unless asked. Only inspects Git; never approves or comments on pull requests.
---

# Review a code change

## When to use

- Within a task, after `verify-task` and before `finalize-task`.
- On its own, for any change the user names. The author may be an agent or a developer; the same standards apply to both.

## Inputs and context

- The change: the task's diff, or the diff, branch, pull request or files the user named. Read it with read-only Git commands (SAF-15). Switching branches to read it needs approval (SAF-16).
- The purpose: the task file's plan and acceptance criteria, or the author's stated purpose. If there is none, ask. If you go ahead without it, say that scope wasn't reviewed.
- `architecture.md`, `conventions.md`, and the PRDs and accepted TDRs the change touches.
- Rules: VER-04, VER-05, VER-09 and VER-10 in `.asek/rules/verification.md`, and SAF-11 to SAF-13 in `.asek/rules/safety.md`.

## Boundaries

- Review only reports (VER-14). Never approve, comment on or merge pull requests on the Git provider (SAF-17). Findings go in the task file or the reply.
- Don't edit the code under review. Within a task, in-scope fixes go to `implement-task`, then `verify-task` again. A standalone review reports and doesn't fix, unless the user asks.
- Never revert a developer's changes. Report unexpected changes instead. VER-09's "revert" applies only to the agent's own changes within its task.

## Steps

1. **Get the change and its purpose.**
2. **Scope.** Every changed file must be explained by the plan or the stated purpose. List unexpected changes (VER-09).
3. **Standards.** Check against the architecture, conventions, PRDs and accepted TDRs, and secure-coding basics (VER-10, SAF-12). Flag security-relevant changes (SAF-13).
4. **Tests.** Changed behavior has tests (VER-04), and no test was weakened (VER-05).
5. **Author-specific checks.**
   - Agent-written code: look for changes beyond the request (ENG-15), invented requirements or business rules (ENG-06), functions, APIs or packages that don't exist in the project or its dependencies (SAF-11), claims without evidence (VER-02), and leftover debug code.
   - Developer-written code: start from the author's stated intent. Where the intent is unclear, ask instead of assuming a defect. Don't ask for style changes the project's conventions don't require.
6. **Record each finding** with its evidence (`path:line`), what it violates, severity (blocking or not) and proposed resolution. Use section 10 of the task file, or the reply when there's no task file.

## Outputs

The findings, and a summary: whether there are blocking findings, and what wasn't reviewed.

## Approval and stopping conditions

- Stop and ask if the purpose of the change is unclear and it matters to the review.
- Stop and report at once if you find a secret or a security issue (SAF-14).

## Completion criteria

- Every changed file has been reviewed for scope and standards, or listed as not reviewed.
- Every finding is recorded with evidence, severity and a proposed resolution.
