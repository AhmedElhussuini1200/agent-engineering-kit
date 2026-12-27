# Maintaining the ASEK kit

These instructions are for agents changing **this kit repository**. They don't apply to projects that use the kit; those projects get their own `AGENTS.md` from `templates/entrypoints/`.

## Structure

- `rules/`: universal rules with stable IDs (ENG, SAF, VER, DOC).
- `skills/<name>/SKILL.md`: procedures in Agent Skills format.
- `templates/`: project documents and entry points.
- `profiles/<technology>/PROFILE.md`: technology knowledge.
- `CHANGELOG.md`: the version and every change.

## Rules for changing the kit

- **Keep the universal parts stack-free.** `rules/`, `skills/` and `templates/` never name a language, framework, Git provider or agent-specific syntax. Technology knowledge goes in a profile.
- **One place per instruction.** Rules hold rules, skills hold procedure, templates hold structure, and profiles hold knowledge. Refer by rule ID or section instead of copying text.
- **Stable IDs.** Never renumber or reuse a rule ID. Append new rules with the next free number.
- **Skills** follow the Agent Skills format. The `name` matches the folder, and the `description` says what the skill does and when to use it, in under 1024 characters. Keep each skill short.
- **Profiles** never impose an architecture, package or pattern. They detect and follow what the project already does, and they mark kit guidance that isn't in the official docs as "kit practice" or "kit recommendation".
- **Paths used inside projects** are written as `.asek/...` (kit files) and as the docs paths from DOC-01.
- **Check before finishing.** Every referenced rule ID and `.asek/` path must exist.
- **Record each change** in `CHANGELOG.md`.
- **Git is human-controlled here too.** Follow SAF-15 to SAF-18 in `rules/safety.md`: inspect only, ask before creating or switching a branch, and leave staging, commits, pushes and pull requests to the owner. Keep the kit's scope to development work; CI/CD, deployment, releases and infrastructure stay out of it (SAF-19).
- **Keep it lightweight.** Don't add a CLI, server, database, automation or new components without the owner's approval.
