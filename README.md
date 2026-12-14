# Network OPS

**Windows network management for Cisco, MikroTik and Windows servers** · 4.1.51 · [فارسی](README.fa.md)

Run commands on multiple devices over SSH, open several WinBox sessions, and switch between remote desktops, CMD and PowerShell in one Windows application. Network OPS combines a **parallel SSH command runner**, a **multi-session RDP manager** and a searchable device inventory.

A single building can have dozens of switches, routers and servers. Select the switches on one floor, compare their interface status side by side, then open a server desktop to check the affected service. The same workflow works across a campus, a data center or a network of remote sites.

[Quick start](#get-started) · [Guides in English and Persian](#guides) · [Report an issue](https://github.com/Ali-Raziei/Network-OPS/issues)

## Choose a workflow

| I want to… | Open | How it works |
| --- | --- | --- |
| Run the same commands on multiple devices | **Command Runner** | Submit a batch over SSH with bounded concurrency. Review output by device and command, then retry failed jobs. |
| Compare multiple SSH sessions live | **Devices → Cisco** | Tile interactive terminals, resize panes and compare independent output. Share keyboard input across included panes or focus on one switch. |
| Manage several MikroTik routers | **Devices → MikroTik** | Select routers from inventory or enter an IP manually. Keep WinBox sessions open inside OPS or launch WinBox 3 or 4 externally. |
| Manage multiple Remote Desktop connections | **RDP Management** | Search by name, IP or hostname, open multiple RDP sessions in tabs and expand one desktop to full screen without reconnecting. |
| Work in multiple local shells | **Local Terminal** | Run CMD and PowerShell side by side with separate sessions, reusable command templates, working directories and per-session elevation through Windows UAC. |
| Find a device without remembering its address | **Devices** | Load Excel or SQLite inventory, search and combine filters, then open the selected device directly. Cisco users can also launch PuTTY. |

## Batch SSH or interactive terminals?

**For a repeatable check**, use Command Runner. For example, compare software versions across a group of switches and review the results per device. A batch can finish while individual devices still need attention.

**For live troubleshooting**, use the tiled Cisco SSH workspace. With several devices selected, shared typing starts enabled. Check which panes are included before pasting, and turn shared input off for device-specific commands or passwords. Each terminal keeps its own output.

## Backups, maintenance and diagnostics

- **BackUp** schedules configuration backups and records results per device. Keep the application running for scheduled jobs.
- **OS** organizes MikroTik and Cisco maintenance tasks. Review the target devices and update status during the maintenance window.
- **Network Test** compares service reachability from the Windows workstation and a MikroTik router. Results identify the source, category and destination.
- **Network Discovery** presents topology, ARP records and switch-port information for managed networks. A MAC learned on an uplink can represent a device farther downstream.

Earlier guides use **SSH** for Command Runner and **Store Test** for Network Test.

## Get started

On Windows, install Python 3.12 with Tcl/Tk. From the repository directory, run these commands in PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe NetworkOPS-4.1.51.py
```

For a standalone executable, activate the environment and run `build_windows.cmd` from Command Prompt. PyInstaller writes `dist\NetworkOPS.exe`. The current entry point is **NetworkOPS-4.1.51.py**. 

## Your first session

1. Open **Devices**. Use **Manual IP** for a single managed device, or load an Excel workbook or SQLite inventory for a group.
2. For Excel, select the worksheet and IP column. The built-in sample workbook includes **Example**, **Blank** and **Instructions** sheets. Store credentials in a profile outside the workbook.
3. Choose the device vendor and connection method. Try one device first, then select additional devices for the same task.
4. Open **Local Terminal** for workstation checks or **RDP Management** for a Windows server. Keep the device sessions available while you compare results.

## Guides

| Format | English | فارسی |
| --- | --- | --- |
| Comprehensive · 32 pages | [Training manual](docs/NetworkOPS-Comprehensive-Guide-English.pdf) | [راهنمای جامع](docs/NetworkOPS-Comprehensive-Guide-Persian.pdf) |
| Illustrated · 25 pages | [Visual walkthrough](docs/NetworkOPS-Illustrated-Guide-English.pdf) | [راهنمای تصویری](docs/NetworkOPS-Illustrated-Guide-Persian.pdf) |

The visual walkthrough shows the 4.1.42 interface with training data. The local terminal and some controls differ in 4.1.51.

## What changed

- Local Terminal supports separate CMD and PowerShell templates, multiple sessions, custom working directories and per-session elevation through Windows UAC.
- Connectivity logs identify the router, category and destination for each check.
- The source in this repository closes RDP inventory database connections after each transaction to avoid file locks on Windows.

## Development

Run `python -B -m unittest test_features test_local_shell` in the environment above. The offline suite covers inventory, filtering, terminal preferences and other workflows. Live device behavior and Windows elevation require separate verification.

For a reproducible issue, include the app version, Windows version, workspace, steps, expected behavior and observed result. Use synthetic data for examples. Contributions through pull requests are welcome.
