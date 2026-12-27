# Verification Rules

A task is done when it's verified with evidence, not when the code is written. These rules apply to every change, with checks scaled to the size of the change.

**Read when:** you verify, review or finalize a task, and before you say any task is done.

## 1. Evidence

- **VER-01 Only real runs count.** Evidence is a command you actually ran in this task, after your last change, together with its exit code and the relevant output. Your own statements are not evidence, and neither are earlier runs. A passing check proves only what that check covers.
- **VER-02 Never claim an unrun check.** If you didn't run it, it is "not verified".

## 2. Checks

- **VER-03 Run the relevant project checks.** That means tests, lint or format, static analysis and build. Take the commands from the project's `AGENTS.md`, then from the active profile. If neither has them, find them in the project's files or ask. Don't guess.
- **VER-04 Test changed behavior.** If the project has tests, add or update tests for the behavior you changed. Where feasible, a bug fix includes a test that fails before the fix and passes after it.
- **VER-05 Don't weaken tests.** Skipping, deleting or loosening a test to make it pass needs approval and must be disclosed (SAF-03).
- **VER-06 Check every acceptance criterion.** For each one, record its ID (DOC-15) and how it was verified, or mark it not verified.
- **VER-07 Check real behavior.** Passing builds and tests don't prove the feature works. When runtime behavior changes, exercise the real use cases in a suitable environment, for example actual requests to an API. Record them in a test sheet: prerequisites, steps, expected result, observed result.
- **VER-08 Changes to configuration or the data schema.** Also check, locally or in a test environment:
  - new or changed configuration and environment variables are documented, by name only (SAF-01);
  - migrations run cleanly;
  - build and runtime logs show no new errors;
  - the application is ready to serve, not just running.

  Record what delivery depends on, such as new variables or the order of migrations, as delivery notes in the handoff (SAF-18). Don't plan or perform delivery (SAF-17, SAF-19).

## 3. Review

- **VER-09 Review the full diff.** Every changed file must be explained by the plan. Revert unexpected changes, or report them. Remove debug code, temporary files and commented-out code. Confirm no secrets were added.
- **VER-10 Review against standards.** Check the change against the project's architecture, conventions, requirements and accepted decisions. Significant findings within the approved scope are fixed through implementation, then the affected checks are re-run. Report the others.

## 4. Failures and gaps

- **VER-11 Report failures honestly.** If a check fails, fix it when the fix is in scope. Otherwise report it. If a failure looks non-deterministic, re-run it once and report both results.
- **VER-12 Separate pre-existing failures.** If a failure seems unrelated, show that it already failed without your change, and report it separately.
- **VER-13 Name what you didn't verify.** List untested scenarios, skipped checks with the reason, and environment limits. "Not verified" is acceptable; leaving it out is not.

## 5. Boundaries

- **VER-14 Review and verification only report.** They never stage, commit, push, merge, open pull requests or deploy (SAF-17). Any other action outside the approved task scope needs separate approval (SAF-05, SAF-06).

## 6. Done and finalization

- **VER-15 Record the evidence.** Record the results in the project's task file (DOC-02), which is created from `.asek/templates/task.md`, with a status:
  - `Verified`: all relevant checks passed and every criterion was checked.
  - `Partially verified`: some checks or criteria were not verified, and the evidence lists them.
  - `Failed`: at least one check or criterion failed.
- **VER-16 Definition of done.** A task is done only when:
  - its criteria are met;
  - the required approvals are given;
  - the affected docs are updated (DOC-09);
  - the evidence is recorded.

  Incomplete, blocked or unverified work isn't done. Done ends with the handoff (SAF-18): you present the changes and evidence, and the developer commits, opens pull requests, merges, releases and deploys.
- **VER-17 Agent checks don't replace human review.** Recommend human review for every change that needed approval under ENG-13.
