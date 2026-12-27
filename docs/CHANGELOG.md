# Changelog

## Unreleased

- Renamed agent guidance to `AGENTS.md` and bounded routine exploration and validation.
- Renamed the changelog to `docs/CHANGELOG.md`, corrected README feature claims and synchronized CPU warning documentation with the implementation.
- Clarified issue verification wording without changing issue IDs or statuses.

## 1.0.0.0

- Set the application, assembly, and file versions to `1.0.0.0`.
- Added PawnIO installation detection to the CPU temperature error so BUG-008 gives an actionable hardware access hint when sensors exist but all values are null.
- Corrected BUG-008 diagnostics to distinguish missing CPU temperature sensors from sensors that exist but return null readings; reopened the bug after the 0.9.6 update failed on the affected machine.
- Updated `LibreHardwareMonitorLib` from `0.9.5-pre412` to stable `0.9.6` to test newer CPU sensor support; verification on the affected machine is pending.
- Loaded `Theme.axaml` from `App.axaml` so its shared colors and control styles apply throughout the application.
- Removed an invalid, unused `Grid.ColumnDefinitions` style setter from `Theme.axaml` that prevented AXAML compilation.
- Improved BUG-008 CPU temperature detection across CPU subhardware and sensor names, added a chart fallback, and exposed hardware access failures in the CPU tab. Device verification is pending.
- Added BUG-008 to track the reported missing CPU temperature readings; root cause remains unconfirmed.
- Kept chart canvases left to right under the Persian right to left application layout so axes and labels remain readable.
- Fixed BUG-003: invalid saved refresh intervals are clamped to the available options before Settings reads them.
- Fixed BUG-004: missing chart readings are now represented as gaps instead of zero values.
- Serialized LibreHardwareMonitor open/read/close operations across polling calls and close successfully opened instances even when a read fails, to address the reported Ring0.Open failure during CPU usage sampling.
- Fixed ISS-000: only the selected tab polls sensors; hardware queries run off the UI thread, with notifications dispatched back to it.
- Fixed BUG-002: CPU temperature and usage alerts rearm after their readings recover below the threshold by more than 5 units.
- Fixed BUG-000: CPU warnings now respect the notification toggle, and temperature warnings use the selected threshold.
- Fixed BUG-001: CPU usage now has its own warning message and alert state, so it cannot suppress a temperature warning.
- Added `agent.md` with documentation, change tracking, code quality, and unit test guidance.
- Reorganized source review findings into bug, issue, and feature tables with IDs and statuses.
