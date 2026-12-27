<!--
Template: one TDR (technical decision record). Covers WHY a material technical choice was made.
- Save as docs/tdrs/TDR-001-short-title.md, using the next free ID (DOC-13). Add a row to docs/tdrs/README.md in the same change (DOC-14).
- Status values (DOC-04): Proposed, Accepted, Rejected, Superseded. Agents create only Proposed TDRs. Only a human sets Accepted or Rejected.
- Existing project: a choice you observe in code but nobody has confirmed is recorded as Proposed, with [Observed: path] in the context.
- Never edit an Accepted TDR to change its decision. Write a new TDR that supersedes it (DOC-11).
- Delete these comments when you're done.
-->

# TDR-{{001}}: {{Short decision title}}

- **Status:** {{Proposed | Accepted | Rejected | Superseded by TDR-nnn}}
- **Date:** {{date}}
- **Proposed by:** {{person or agent}}
- **Decided by / date:** {{human name and date, or empty while Proposed}}
- **Serves:** {{PRD IDs, e.g. P001, or "project-wide"}}
- **Related:** {{other TDRs, task IDs}}
- **Supersedes:** {{TDR-nnn or none}}

## Context

{{The problem, the forces and constraints, and what is true today. Cite sources.}}

## Options

### Option A: {{name}}

- **Pros:** {{...}}
- **Cons:** {{...}}

### Option B: {{name}}

- **Pros:** {{...}}
- **Cons:** {{...}}

<!-- Include "do nothing" or "keep the current approach" when it's a real option. -->

## Decision

{{While Proposed: "Recommended: Option X", with the reasoning.
When Accepted: the chosen option, stated precisely.}}

## Consequences

- **Positive:** {{...}}
- **Negative / trade-offs:** {{...}}
- **Affected areas:** {{components, interfaces, data, teams}}
- **Follow-up tasks:** {{task IDs, e.g. T004, or descriptions}}
