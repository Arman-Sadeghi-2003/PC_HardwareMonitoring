# Agent Instructions

## Scope and context efficiency

- Match investigation, planning and validation to task complexity and risk.
- Inspect only relevant files; prefer targeted searches and bounded reads.
- Avoid repeated reads, unrelated refactoring and unnecessary subagents.
- Exclude binary assets, images, icons, generated files, build outputs and dependency directories from routine exploration unless directly relevant.
- Limit command output to relevant diagnostics.
- Stop when the requested work and appropriate validation are complete.

## Code quality and validation

- Preserve existing architecture and MVVM patterns; write maintainable code without duplicated logic.
- Update relevant tests when application behavior changes; run targeted checks when the environment permits.
- Expand validation for high-risk changes or unexpected failures.
- Report checks not run and distinguish source review from Windows hardware verification.

## Documentation

- Update only affected documentation when the project changes.
- Record every change in `docs/CHANGELOG.md` under Unreleased.
- Distinguish implemented behavior from proposed features and preserve issue IDs and history.
- Read-only questions do not require documentation edits, changelog entries or builds.
