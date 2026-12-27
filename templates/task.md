<!--
Template: task file. Holds the plan, its evidence and its outcome. One file per non-trivial task.
- Save as docs/engineering/tasks/T001/task.md, using the next free ID (DOC-13). Add a row to docs/engineering/tasks/README.md in the same change, and keep its status in step with this file (DOC-14).
- Trivial changes may keep a short plan in the reply instead (ENG-10).
- Optional plan.md: when several tasks are planned in advance, sections 1–3 can be written to T001/plan.md. Then replace sections 1–3 here with a link to it; don't copy them.
- Refer to other documents by ID (DOC-15): P001, P001/AC-2, TDR-001, T002.
- Each section is filled by the responsibility shown in brackets. Each one is a skill: plan → plan-task, groom → groom-task, debug → debug-task, implement → implement-task, verify → verify-task, review → code-review-task, finalize → finalize-task. Any skill can run on its own and update only its own sections.
- Sections marked Optional can be deleted when they don't apply.
- Labels: [Observed: path], [Assumption], [Q-n].
- Status values: Draft → Ready → In progress → In review → Done, or Blocked at any point.
  If the project uses an issue tracker, the tracker's status is authoritative (DOC-04).
- Delete these comments when you're done.
-->

# T{{001}}: {{Short title}}

- **Status:** {{Draft | Ready | In progress | In review | Blocked | Done | Cancelled}}
- **Type:** {{feature | bug | change | refactor | docs | chore}}
- **Tracker:** {{issue link or none}}
- **Requested by / date:** {{name, date}}
- **Implements:** {{PRD and TDR IDs, e.g. P001, TDR-002, or "none"}}
- **Depends on:** {{task IDs, e.g. T001, or "none". Details in the Dependencies table.}}
- **Plan:** {{"below" or "plan.md"}}

## 1. Request [plan]

{{The request as stated, or a faithful summary.}}

## 2. Context read [plan, groom]

- **Docs:** {{requirements, decisions, conventions consulted}}
- **Code:** `{{paths examined}}`

## 3. Plan [plan, groom]

- **What:** {{the change, in one or two sentences}}
- **Why:** {{the reason or requirement it serves}}
- **How:**
  1. {{ordered steps, following real dependencies}}
- **In scope:** {{...}}
- **Out of scope:** {{...}}
- **Affected areas:** `{{files, modules, interfaces, data}}`
- **Risks:** {{including security impact (SAF-13)}}

### Acceptance criteria

- [ ] AC-1: {{observable, testable outcome}}. Traces to: {{P001/AC-n, or "none"}}

### Dependencies

| Dependency | Type | Status |
|---|---|---|
| {{task ID (T002), TDR ID, external input or environment}} | {{blocks / informs}} | {{done / pending}} |

### Verification approach

- **Checks:** {{tests, lint, static analysis, build}}
- **Real behavior:** {{use cases to exercise and where (VER-07)}}

## 4. Bug investigation [debug]

<!-- Optional. Bugs only (ENG-14). -->

- **Symptom:** {{what happens, without assuming a cause}}
- **Reproduction:** {{steps, environment, result}}
- **Evidence:** {{errors, logs, failing tests, with sources}}
- **Root cause:** {{cause, with supporting evidence}}
- **Fix options:** {{options and trade-offs when the fix is consequential}}
- **Chosen fix:** {{option and who approved it, if approval was needed}}

## 5. Open questions [all]

| ID | Question | Blocking? | Answer / by / date |
|---|---|---|---|
| Q-1 | {{question}} | {{yes / no}} | {{empty until answered}} |

## 6. Conflicts [all]

<!-- Optional. Fill in when the task conflicts with an approved requirement, an accepted decision or a safety rule (ENG-07). -->

| Conflict | Conflicts with | Impact | Options | Resolution / by / date |
|---|---|---|---|---|
| {{what the task asks}} | {{ID, e.g. P001/BR-2, TDR-003, SAF-05}} | {{impact}} | {{options}} | {{empty until decided}} |

## 7. Readiness and approvals [groom]

- [ ] Blocking questions resolved
- [ ] Dependencies complete
- [ ] Conflicts resolved
- [ ] Plan approved, if an ENG-13 trigger applies. Triggers: {{list, or "none"}}

| Approval | Approved by | Date |
|---|---|---|
| {{e.g. plan, schema change, dependency}} | {{name}} | {{date}} |

### Grooming log

| Date | Checked against | Changes to the plan |
|---|---|---|
| {{date}} | {{code, requirements, decisions}} | {{what changed, or "none"}} |
<!-- Optional. Add a row each time an existing plan is groomed (ENG-12). -->

## 8. Implementation notes [implement]

- **Changes made:** {{summary by file or module}}
- **Deviations from the plan:** {{each one, with its reason and approval if needed (ENG-16)}}
- **Follow-ups found:** {{out-of-scope items, noted but not done (ENG-15)}}

## 9. Verification evidence [verify]

**Verification status:** {{Verified | Partially verified | Failed}}

### Checks run

| Check | Command | Exit code | Result |
|---|---|---|---|
| {{tests}} | `{{command}}` | {{code}} | {{summary of relevant output}} |

### Acceptance criteria

| AC | Traces to | How verified | Result |
|---|---|---|---|
| AC-1 | {{P001/AC-n}} | {{test name, command or test sheet row}} | {{pass / fail / not verified}} |

### Test sheet

<!-- Optional. Use when runtime behavior changes (VER-07). -->

| # | Prerequisites | Steps | Expected | Observed | Result |
|---|---|---|---|---|---|
| 1 | {{state, data, environment}} | {{steps}} | {{expected}} | {{observed}} | {{pass / fail}} |

### Configuration and schema checks

<!-- Optional. Use when configuration or the data schema changed (VER-08). Local or test environment only. -->

- {{configuration, migrations, logs, readiness: what was checked and the result}}

### Not verified, and pre-existing failures

- **Not verified:** {{scenarios or checks, with the reason (VER-13)}}
- **Pre-existing failures:** {{failure and evidence that it happened before this change (VER-12)}}

## 10. Review [review]

- [ ] Every changed file is explained by the plan (VER-09)
- [ ] No debug code, temporary files or secrets

| Finding | Against | Severity | Resolution |
|---|---|---|---|
| {{finding}} | {{architecture, convention, requirement, decision}} | {{high / medium / low}} | {{fixed in scope / reported / follow-up}} |

## 11. Finalization [finalize]

<!-- The agent never stages, commits, pushes, opens pull requests, merges, releases or deploys, and never touches CI/CD or infrastructure (SAF-17, SAF-19). Finalization ends with the handoff for human review (SAF-18). -->

- [ ] Acceptance criteria met, or remaining gaps accepted by: {{name}}
- [ ] Required approvals given
- [ ] Affected docs and index rows updated: {{list, or "none needed"}} (DOC-09, DOC-14)
- [ ] Evidence recorded above
- [ ] Handoff presented: changed files, evidence, open items (SAF-18)
- **Delivery notes for the developer:** {{e.g. new configuration variables, migration order, or "none" (VER-08)}}
- **Git steps for the developer:** {{e.g. suggested branch name, commit message and pull request description, as text only}}
- **Pull request:** {{link once the developer opens it, or "not used"}}
- **Human review recommended:** {{yes, if any ENG-13 trigger applied (VER-17) / no}}

## 12. Lessons learned

<!-- Optional (ENG-22). Note a proposed improvement and whether it belongs in the project docs or the kit. -->

- {{lesson → proposed change → project docs or kit}}
