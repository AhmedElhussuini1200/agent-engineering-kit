<!--
Template: one PRD. Covers one focused business capability or decision: WHAT must happen and WHY, not how it's built.
- Save as docs/prds/P001-short-title.md, using the next free ID (DOC-13). Add a row to docs/prds/README.md in the same change (DOC-14).
- Product-wide context (actors, milestone scope, glossary) lives in project-overview.md. Link to it; don't repeat it here.
- New project: write from stakeholder input. The PRD stays Draft until a human approves it.
- Existing project: record behavior observed in code as a Draft PRD, citing [Observed: path] sources (DOC-07).
- Never invent product policies such as eligibility, limits, fees, permissions or cancellation (ENG-06). Record them as open questions.
- Status values (DOC-04): Draft, Approved, Superseded, Deprecated. Only a human sets Approved.
- Approved PRDs change only with explicit approval (ENG-08, DOC-10). For a substantial change, write a new PRD that supersedes this one (DOC-11).
- IDs inside this PRD (BR-n, AC-n, Q-n) are referenced from elsewhere as P001/AC-2 (DOC-15).
- Delete optional sections that don't apply, and delete these comments.
-->

# P{{001}}: {{Short title}}

- **Status:** {{Draft | Approved | Superseded by Pnnn | Deprecated}}
- **Owner:** {{person or role who approves this PRD}}
- **Approved by / date:** {{name, date, or empty}}
- **Source:** {{stakeholder, document, or [Observed: path]}}
- **Related:** {{other PRDs, e.g. P002}}
- **Supersedes:** {{Pnnn or none}}

## 1. Problem and goal

- **Problem:** {{what's wrong or missing, and for whom}}
- **Goal:** {{observable outcome that means success}}

## 2. Scope

- **In scope:** {{behavior covered by this PRD}}
- **Out of scope:** {{behavior explicitly excluded or deferred}}

## 3. Actors

{{Actors involved, by name from project-overview.md, and what each needs here.}}

## 4. Flows

- **Normal flow:**
  1. {{step}}
- **Exceptional flows:** {{failure or alternative cases and the expected outcome}}

## 5. Business rules

- BR-1: {{rule, limit or condition. If undecided, link the open question instead.}}

**Permissions:** {{who may do what}}
**Validation:** {{input constraints}}
**States:** {{state transitions, if any. Optional.}}

## 6. Acceptance criteria

- AC-1: {{observable, testable outcome}}

## 7. Non-functional requirements

- {{measurable requirement, e.g. performance, security, privacy, availability}}
<!-- Optional. Delete if none apply. -->

## 8. Authoritative data

| Data | Authoritative source | Notes |
|---|---|---|
| {{e.g. balance, price}} | {{system or component that owns it}} | {{consistency notes}} |
<!-- Optional. Use when more than one system holds the same data. -->

## 9. Open questions

| ID | Question | Options | Owner | Answer / date |
|---|---|---|---|---|
| Q-1 | {{unresolved product question}} | {{known options}} | {{who decides}} | {{empty until answered}} |
