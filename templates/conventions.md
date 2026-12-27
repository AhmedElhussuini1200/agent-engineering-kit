<!--
Template: project conventions. Covers project-specific rules for writing and reviewing code.
- Record only what is specific to THIS project. General conventions for the stack live in the technology profile; don't repeat them.
- Existing project: record conventions the code actually follows, as [Observed: path] with an example. Note where the code is inconsistent; don't pick a winner yourself.
- New project: conventions start as [Proposed] until the team accepts them.
- Labels:
  - [Observed: path] for a convention the code follows;
  - [Accepted: TDR-nnn or team agreement] for an agreed convention;
  - [Proposed] for a suggestion not yet agreed;
  - [Assumption] for anything unconfirmed.
- Delete optional sections that don't apply, and delete these comments.
-->

# Conventions: {{Project name}}

Last checked against code: {{date or commit}}
This file overrides the active technology profile listed in `AGENTS.md` where they differ.

## 1. Naming

| Item | Convention | Example | Label |
|---|---|---|---|
| {{e.g. classes, files, database tables, routes, events}} | {{rule}} | `{{path or example}}` | {{label}} |

## 2. Code organization

| Concern | Where it lives | Example | Label |
|---|---|---|---|
| {{e.g. business logic, validation, data access}} | `{{path pattern}}` | `{{example path}}` | {{label}} |

## 3. Patterns in use

| Pattern | Used for | Example | Label |
|---|---|---|---|
| {{pattern name}} | {{purpose}} | `{{path}}` | {{label}} |

## 4. Error handling and logging

- {{how errors are raised, mapped and reported; what must never be logged}}

## 5. Interface conventions

- {{e.g. request/response format, error format, versioning, pagination, naming of events}}
<!-- Optional. Delete if the project exposes no interfaces. -->

## 6. Testing conventions

- {{test locations, naming, test data and fixtures, what each kind of test covers}}

## 7. Git workflow

<!-- The developer does every Git and delivery step. Agents only inspect, and ask before creating or switching a branch (SAF-15–17). This section describes the team's workflow, so agents can suggest matching branch names and messages. -->

- **Branches:** {{naming and base branch}}
- **Commits:** {{message format}}
- **Pull requests:** {{required reviewers and checks}}
- **Merge policy:** {{who merges, and whether auto-merge is allowed. Never an agent (SAF-17).}}

## 8. UI and design system

- {{tokens, components, layout, localization, accessibility}}
<!-- Optional. Only for projects with a user interface. -->

## 9. Known inconsistencies

| Area | Variants found | Example paths | Status |
|---|---|---|---|
| {{area}} | {{variant A vs variant B}} | `{{paths}}` | {{Open question / resolved by TDR-nnn}} |
<!-- Optional. Mainly for existing projects. -->
