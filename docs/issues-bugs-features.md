# Issues, bugs, and features

This register includes source-review findings and reported runtime failures. Fixed entries describe source changes; device-specific runtime verification may still be pending. `Open` means no fix is present in the reviewed source; `Proposed` means functionality is requested by the current UI but not implemented. Priorities reflect likely user impact. Paths are relative to the repository root.

## Bugs

| ID | Bug | Priority | Status | Evidence and impact | Suggested fix |
| --- | --- | --- | --- | --- | --- |
| BUG-000 | Notification settings are ignored | High | Fixed | `Monitor` now gates CPU warnings on `ShowNotification` and uses `SelectedWarningTemperature` for the CPU temperature threshold. | No further fix needed for this behavior. |
| BUG-001 | CPU usage triggers a temperature warning | High | Fixed | `Monitor.CheckUsageThreshold` now calls a CPU usage warning and uses `cpuUsageSent`, separate from temperature alert state. | No further fix needed for this behavior. |
| BUG-002 | Warning state never resets | High | Fixed | Temperature and usage alert states now reset independently when their `Core Max` reading falls more than 5 units below the applicable threshold. | No further fix needed for this behavior. |
| BUG-003 | Invalid saved interval can crash Settings | Medium | Fixed | `SettingsModel.SelectedRefreshInterval` now clamps deserialized and assigned values to the available 1–5 second range before Settings indexes the interval list. | No further fix needed for this behavior. |
| BUG-004 | Missing readings plot as zero | Medium | Fixed | Home, CPU, and GPU charts now store nullable samples and append `null` when a sensor has no reading, producing a gap instead of a false zero. | No further fix needed for this behavior. |
| BUG-005 | CPU chart labels lag a sample | Medium | Open | `CPUTabViewModel.Timer_Tick` updates charts before shifting `chartLabels`. | Shift labels before updating charts. |
| BUG-006 | GPU memory units are guessed | Medium | Open | `GPUTabViewModel` treats values up to 100 as percentages and larger values as MB. | Use sensor metadata for units. |
| BUG-007 | Settings writes can silently fail | Medium | Open | `XmlSerialization.WriteToXmlFile` discards every exception. | Surface or log write failures. |
| BUG-008 | CPU temperature is not monitored on the reported machine | High | Open | The i5-13600K reports usage and 31 temperature sensors, but every temperature value is null on LibreHardwareMonitorLib 0.9.6. LibreHardwareMonitor states that missing PawnIO can leave low-level sensors unreadable. The app now checks PawnIO installation and reports a specific hint. | Check the new PawnIO status in the CPU tab. If absent, install PawnIO through LibreHardwareMonitor and restart; if present, investigate driver access and the LibreHardwareMonitor hardware report. Verify temperature readings on the affected machine. |

## Issues

LibreHardwareMonitor access is now serialized after a reported `Ring0.Open()` null reference during CPU usage polling. The device-specific failure still needs a Windows runtime check to confirm it is resolved.

| ID | Issue | Priority | Status | Evidence and impact | Suggested fix |
| --- | --- | --- | --- | --- | --- |
| ISS-000 | All tabs poll hardware, including hidden tabs | High | Fixed | Polling starts only for the selected tab, stops when navigating to another tab or Settings, and sensor queries run off the UI thread. | No further fix needed for this behavior. |
| ISS-001 | Opening Settings writes intermediate states | Medium | Open | `InitializeProperties` raises property changes; `OnPropertyChanged` saves after each one. | Suppress saving during initialization. |
| ISS-002 | Sensor selection relies on names | Medium | Open | Motherboard, CPU, and GPU view models match text in sensor names, which varies by device. | Preserve sensor type and hardware identity as metadata. |
| ISS-003 | Localization update is not awaited | Low | Open | `LocalizationManager.ChangeLanguage` calls asynchronous `UpdateResourcesForCulture` without awaiting it. | Await the update or make it synchronous. |
| ISS-004 | Sensor errors are hard to see | Low | Open | Several `Monitor` methods write exceptions to `Console` and return empty readings in a `WinExe` app. | Show an unavailable state and retain diagnostics. |
| ISS-005 | Repeated CPU discovery duplicates entries | Low | Open | `Monitor.GetCPUInfos` appends to `Data.Instance.CPUs` without clearing it. | Replace or clear the collection on refresh. |

## Features

| ID | Feature | Priority | Status | Evidence and scope |
| --- | --- | --- | --- | --- |
| FR-000 | Run at Windows startup | Medium | Proposed | The `RunAsStartup` toggle is persisted, but no code registers or removes a startup entry. Implement registration and reconcile the control with OS state. |

## Verification

`dotnet build PC_HardwareMonitoring.sln --no-restore` could not validate the solution because `project.assets.json` is absent for both projects (`NETSDK1004`). A package restore and Windows runtime check are needed to confirm build and device-specific behavior.
