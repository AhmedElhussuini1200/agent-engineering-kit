<!--
Template: architecture. Covers HOW the system is built.
- Requirements belong in PRDs (docs/prds/), technical decisions in TDRs (docs/tdrs/), and coding conventions in conventions.md. Link to them; don't repeat them.
- Label each structural statement:
  - [Observed: path] for what the code shows;
  - [Accepted: TDR-nnn] for what an accepted decision requires;
  - [Proposed] for a recommendation not yet decided;
  - [Assumption] for anything unconfirmed.
- Existing project: describe the current state as observed. Don't redesign it here.
- Diagrams are optional. Mermaid or C4 are fine if they help.
- Delete optional sections that don't apply, and delete these comments.
-->

# Architecture: {{Project name}}

Last checked against code: {{date or commit}}

## 1. System context

- **System boundary:** {{what is inside this system}}
- **Actors:** see `project-overview.md`.
- **External systems:**

| System | Purpose | Direction | Label |
|---|---|---|---|
| {{name}} | {{why we depend on it}} | {{inbound / outbound / both}} | {{label}} |

## 2. Components

| Component | Responsibility | Location | Depends on | Label |
|---|---|---|---|---|
| {{module or service}} | {{single responsibility}} | `{{path}}` | {{components}} | {{label}} |

**Dependency rules:** {{allowed dependency direction between components, if one exists, with its label}}

## 3. Key flows

<!-- Trace only representative flows: the main business flows and the riskiest ones. -->

### Flow: {{name}} (P{{nnn}})

1. {{entry point, e.g. request, event, scheduled job}} → `{{path}}`
2. {{next step and component}}
3. {{result or response}}

## 4. Interfaces

| Interface | Type | Spec or location | Label |
|---|---|---|---|
| {{e.g. public API, events, queues, webhooks}} | {{type}} | {{link to a spec file or `path`; don't copy the spec}} | {{label}} |

## 5. Data model

<!-- Move this section to database.md when it outgrows this document (DOC-02), and leave a link here. -->

| Entity | Purpose | Key relations | Constraints / invariants | Owner component | Label |
|---|---|---|---|---|---|
| {{entity}} | {{what it represents}} | {{relations}} | {{uniqueness, integrity rules}} | {{component}} | {{label}} |

**Concurrency and consistency concerns:** {{e.g. concurrent updates, transactions, idempotency. Optional.}}

## 6. Failure modes

| Failure | Impact | Current handling | Label |
|---|---|---|---|
| {{e.g. external system timeout}} | {{effect on users or data}} | {{retry, fallback, alert, or "none"}} | {{label}} |
<!-- Optional. Focus on failures that affect data integrity or core flows. -->

## 7. Runtime and deployment

- **Runtime topology:** {{processes, workers, scheduled jobs, how they run}}
- **Configuration:** {{where config comes from. Variable names only.}}
- **Deployment:** {{how releases reach environments, including migrations, as observed or as the team describes it}}
<!-- Optional. Document only what exists (DOC-06). Agents never create or change CI/CD, deployment or infrastructure (SAF-19). -->

## 8. Open questions

| ID | Question | Owner | Answer |
|---|---|---|---|
| Q-1 | {{question}} | {{owner}} | {{empty until answered}} |
