# Project overview

PC Hardware Monitoring is a Windows desktop application for viewing PC hardware details and live sensor readings. It uses Avalonia for the interface, Windows Management Instrumentation (WMI) for component information, and LibreHardwareMonitor for sensor data. The application targets .NET 9.

## What the application shows

The main window has a Home view and a Settings view. Home contains five tabs:

| Tab | Current behavior |
| --- | --- |
| Home | Plots CPU and GPU temperature histories. |
| CPU | Shows WMI processor details, temperature and usage readings, and charts. |
| GPU | Shows WMI graphics adapter details, a temperature chart, and available load, memory, and fan readings. |
| RAM | Shows installed physical memory module details from WMI. |
| Motherboard | Shows motherboard details and available temperature and fan sensors. |

The charts use LiveChartsCore and keep a rolling history of 30 samples. Only the selected tab polls sensors with an Avalonia `DispatcherTimer`; polling stops in Settings. Sensor queries run on background tasks and chart updates return to the UI thread. The selected refresh interval is 1–5 seconds, and running timers read the current setting on each tick. Sensor availability and names depend on the machine and LibreHardwareMonitor. Some displays use name matching to choose a reading, and missing GPU values appear as `N/A`.

## Code organization and data flow

- `PC_HardwareMonitoring/` contains the Avalonia app, AXAML views, CommunityToolkit.Mvvm view models, hardware and settings models, and monitoring helpers.
- `PC_HardwareMonitoring.Infrastructure/` contains paths, notification helpers, and shared enums.
- `Program.Main` creates the local application data directory and starts the desktop lifetime. `App.Initialize` loads the selected language and queries CPU information; `App.OnFrameworkInitializationCompleted` creates the main window.
- `Tools/HW/Monitor.cs` is the central hardware access class. It queries WMI for CPU, GPU, RAM, and motherboard details and uses LibreHardwareMonitor hardware and sensors for live readings. Tab view models call it and expose values to the views.
- `Tools/Localization/LocalizationManager.cs` swaps Avalonia resource dictionaries for English (`en-US`) and Persian (`fa-IR`).

## Settings and notifications

`SettingsModel` holds language, refresh interval, startup, notification, and warning temperature selections. `FileSerializer` persists it as XML at `%LOCALAPPDATA%/PC_HW_Monitoring (AILC)/Setting.hwmAILC`; a missing or unreadable file falls back to default settings. Changes in the Settings view are saved immediately.

The window displays a greeting notification when loaded. The monitor can also issue a CPU temperature warning when a `Core Max` sensor reaches its hard-coded threshold of 55 °C; the same notification path is used by a CPU usage check. The warning temperature selection and notification toggle are saved, but the monitor does not currently consult them. The startup toggle is also saved, but this repository contains no startup registration behavior.

## Build and run

The solution is `PC_HardwareMonitoring.sln`, with the Avalonia executable in `PC_HardwareMonitoring/PC_HardwareMonitoring.csproj`. With the .NET 9 SDK installed, run:

```powershell
dotnet run --project PC_HardwareMonitoring/PC_HardwareMonitoring.csproj
```

Although Avalonia can target multiple platforms, the current hardware queries use `System.Management`/WMI and the project is configured as a Windows executable, so the implemented monitoring path is Windows specific.
