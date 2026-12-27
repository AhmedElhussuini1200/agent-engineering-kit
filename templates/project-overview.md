<!--
Template: project overview. Covers what the product is, who it serves, the current scope, shared terms, and how to set it up and run it.
- Detailed requirements belong in PRDs (docs/prds/), structure in architecture.md, and check commands in AGENTS.md. Link to them; don't repeat them.
- Labels (DOC-06):
  - [Observed: path] for a fact taken from code or config;
  - [Assumption] for anything unconfirmed;
  - [Q-n] for an open question listed below.
- Never write secrets or real environment values (DOC-08).
- Fill in what you know, mark the rest as open questions, and delete these comments.
-->

# Project Overview: {{Project name}}

Last checked against code: {{date or commit}}

## Purpose

{{One or two short paragraphs: the problem this product solves and for whom. Detailed requirements: see the PRD index.}}

## Actors

| Actor | Description | Main objectives |
|---|---|---|
| {{e.g. customer, admin, external system}} | {{who or what it is}} | {{what they need to achieve}} |

## Current scope

Milestone: {{name or version}}

- **In scope:** {{capabilities, with PRD IDs once they exist}}
- **Out of scope:** {{capabilities explicitly excluded or deferred}}
- **Non-goals:** {{what the product deliberately won't do}}

## Glossary

| Term | Meaning | Not to be confused with |
|---|---|---|
| {{domain term}} | {{definition used everywhere in the project}} | {{similar term, if any}} |

## Stack

| Item | Value | Source |
|---|---|---|
| Language / runtime | {{name and version}} | {{[Observed: path] or [Assumption]}} |
| Framework | {{name and version}} | {{source}} |
| Data stores | {{name and version}} | {{source}} |
| Other key dependencies | {{name}} | {{source}} |
<!-- New project: fill in after the stack TDRs are accepted. -->

## Repository map

| Path | Contents |
|---|---|
| `{{path}}` | {{what lives here}} |
<!-- List only top-level or key directories. Architecture details belong in architecture.md. -->

## Setup

1. {{Prerequisites, e.g. tools and versions}}
2. {{Install steps}}
3. {{Configuration: which file to create and which variables it needs. Names only, no values.}}

## Run

| Purpose | Command | Notes |
|---|---|---|
| {{Start application}} | `{{command}}` | {{e.g. port, required services}} |
| {{Background workers, if any}} | `{{command}}` | |

Check commands (tests, lint, static analysis, build) are listed in `AGENTS.md`.

## Environments

| Environment | Purpose | How to access |
|---|---|---|
| {{local}} | {{development}} | {{instructions or link; never credentials}} |
<!-- Optional. Delete if the project has only a local environment. -->

## Related documentation

- {{Links to existing project docs, READMEs, external specs}}

## Open questions

| ID | Question | Owner | Answer |
|---|---|---|---|
| Q-1 | {{question}} | {{who can answer}} | {{empty until answered}} |
