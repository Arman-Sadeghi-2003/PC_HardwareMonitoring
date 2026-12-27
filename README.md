# 🔧 PC Hardware Monitor

A Windows PC hardware monitoring application built using **C#**, **Avalonia UI**, and **MVVM** pattern. This tool helps visualize real-time system metrics such as CPU, GPU, RAM, and Motherboard details — with live charts and in-app notifications.

---

## 📸 Icon

<img src="https://github.com/user-attachments/assets/7d5ec7b2-3d16-49c4-bd24-5ef4503f6ba9" alt="HW_monitoring" width="300" height="300"/>

## 📸 Preview

<pre>CPU tab view</pre>
<img src="https://github.com/user-attachments/assets/a732c00e-f00a-43cd-a544-71ae7ec87cad" alt="CPU tab view" width="996" height="510"/>
<br/>
<pre>Settings view</pre>
<img src="https://github.com/user-attachments/assets/1a762815-f9e4-4eb8-a566-8649530f2477" alt="Settings view" width="875.7" height="500.5"/>


## 🧠 Features

| Tab          | Key Features                                                                 |
|--------------|-------------------------------------------------------------------------------|
| **Home**     | - CPU & GPU temperature history<br/>- Live charts         |
| **CPU**      | - Core Usage<br/>- Clock Speeds<br/>- Power & Temp Monitoring                |
| **GPU**      | - Temperature<br/>- Memory Usage<br/>- Load & Fan Speeds                     |
| **RAM**      | - Installed memory module details<br/>- RAM type and speed     |
| **Motherboard** | - Board Temps<br/>- Fan Speeds<br/>- BIOS & Vendor Info                   |
| **Settings** | - Refresh interval<br/>- Temperature threshold and notifications<br/>- Language<br/>- Startup preference (registration not implemented)|

---

## 🛠 Tech Stack

- **UI Framework**: [Avalonia UI](https://avaloniaui.net/)
- **Language**: C#
- **Patterns**: MVVM, Singleton
- **Charts**: [LiveCharts2](https://github.com/beto-rodriguez/LiveCharts2) (Avalonia-compatible)
- **Notifications**: `Avalonia.Labs.Notifications`
- **Hardware Access**: [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)

---

## 🔌 Architecture

- `Tools/HW/Monitor.cs` → Hardware queries and sensor readings
- `ViewModels/` → MVVM-compliant ViewModels for UI logic
- `Views/` → Avalonia Views with DataContext binding
- `Models/` → Hardware data and chart models
- `Tools/` → Monitoring and localization helpers


## Documentation

- [Project overview](docs/project-overview.md)
- [Changelog](docs/CHANGELOG.md)
- [Issues and features](docs/issues-bugs-features.md)
