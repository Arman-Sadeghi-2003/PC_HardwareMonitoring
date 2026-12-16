# PC Hardware Monitoring

A Windows desktop application for exploring PC hardware information and viewing live hardware sensor readings. Built with **C#**, **.NET 9**, and **Avalonia UI**, it combines component details from Windows Management Instrumentation (WMI) with sensor data provided by LibreHardwareMonitor.

> **Platform:** Windows. Although Avalonia supports multiple platforms, the current implementation uses Windows-specific WMI APIs and targets a Windows executable.

## Features

| Area | Current functionality |
| --- | --- |
| **Home** | Rolling CPU and GPU temperature charts. |
| **CPU** | Processor details, available temperature and usage sensors, and charts. |
| **GPU** | Graphics adapter details, temperature history, and available load, memory, and fan readings. |
| **RAM** | Information about installed physical memory modules. |
| **Motherboard** | Motherboard details and available temperature and fan sensors. |
| **Settings** | English/Persian language selection, refresh interval, and saved preferences for startup, notifications, and temperature warnings. |

### Live monitoring

- Graphs use **LiveCharts2** and retain a rolling history of **30 samples**.
- The active monitoring tab polls sensors at a configurable **1–5 second** interval; polling pauses while Settings is open.
- Sensor queries are performed in background tasks and chart changes are applied on the UI thread.
- Sensor names and availability vary by hardware, drivers, and LibreHardwareMonitor support. Unsupported or unavailable GPU values may appear as `N/A`.

### Localization

The interface includes **English (`en-US`)** and **Persian (`fa-IR`)** resource dictionaries, switched through the application's localization manager.

## Requirements

- **Windows** (the hardware information implementation relies on WMI).
- **.NET 9 SDK** to build and run the project from source.
- Hardware and driver support for the requested sensors. Some low-level temperature readings may require a working **PawnIO** driver, as indicated by the application when CPU temperature sensors cannot be accessed.

## Getting started

Clone the repository:

```powershell
git clone https://github.com/Arman-Sadeghi-2003/PC_HardwareMonitoring.git
cd PC_HardwareMonitoring
```

Run the desktop application:

```powershell
dotnet run --project PC_HardwareMonitoring/PC_HardwareMonitoring.csproj
```

Alternatively, open `PC_HardwareMonitoring.sln` in a compatible version of Visual Studio with the .NET 9 SDK installed.

## Technology stack

| Technology | Purpose |
| --- | --- |
| C# / .NET 9 | Application runtime and language |
| Avalonia UI 11.3 | Desktop user interface |
| CommunityToolkit.Mvvm | MVVM view models and commands |
| Windows Management Instrumentation (WMI) | CPU, GPU, memory, and motherboard information |
| LibreHardwareMonitor | Hardware sensor readings |
| LiveChartsCore / LiveCharts2 | Live charts |
| Avalonia.Labs.Notifications | In-app notifications |

## Project structure

```text
PC_HardwareMonitoring.sln
PC_HardwareMonitoring/
  Assets/           UI resources, styling, and localization
  CustomControls/   Reusable interface controls
  Models/           Hardware and settings models
  Tools/
    HW/             Hardware monitoring and WMI access
    Localization/   Runtime language switching
  ViewModels/       Presentation logic
  Views/            Application screens
  Program.cs        Application entry point
  App.axaml         Application resources and initialization
PC_HardwareMonitoring.Infrastructure/
  ...               Shared infrastructure and helpers
docs/                Project documentation and change records
```

`Tools/HW/Monitor.cs` is the central hardware-access component. It collects WMI component details and LibreHardwareMonitor readings for use by the tab view models.

## Settings and current limitations

Settings are saved locally as XML under:

```text
%LOCALAPPDATA%\PC_HW_Monitoring (AILC)\Setting.hwmAILC
```

The following distinctions are important when evaluating the current implementation:

- **Startup preference:** The setting is stored, but automatic startup registration is not currently implemented in this repository.
- **Notification and warning preferences:** These values are saved, but the live monitoring warning logic does not yet consistently use them. Current CPU warning paths use a hard-coded threshold of **55 °C**, rather than the selected warning temperature.
- **Sensor availability:** Some metrics may be missing depending on sensor support, driver access, or hardware. The monitoring code sometimes identifies readings using sensor names.
- **Operating systems:** The current hardware-query path is **Windows-only**; cross-platform hardware monitoring is not implemented.

These are implementation limitations, not guarantees about future releases.

## Documentation

- [Project overview](docs/project-overview.md)
- [Change log](docs/CHANGESLOG.md)
- [Issues, bugs, and features](docs/issues-bugs-features.md)

## License

See [LICENSE.txt](LICENSE.txt) for the repository's license terms.

## Repository

[PC_HardwareMonitoring on GitHub](https://github.com/Arman-Sadeghi-2003/PC_HardwareMonitoring)
