<p align="center"><img src="assets/icon.png" width="84" alt="Ank1 Toolkit logo"></p>

# Ank1 Toolkit

A Windows 10/11 tuning toolkit with a real undo: 210 tweaks in twenty-one Atlas-style categories (including Windows Update, File Explorer, Notifications, Boot & Sign-in, Gaming, Storage, Browsers, Privacy, Power, Input & Audio, the Chris Titus WinUtil set, Debloat, NVIDIA and AMD), GPU overclocking, CPU tuning, custom resolutions, an app installer and built-in utilities: startup manager, uninstaller, file search, device cleanup, driver store cleanup, DNS benchmark, network test and a bootable USB maker. Every category also lists the related Windows commands (Win+R, CMD, PowerShell and Registry keys, 300 in all) with Copy and Run buttons.

![Overview](docs/screenshot.png)

## What makes it different

- **It checks its own work.** After applying a tweak the app re-reads the setting. If Windows reverted or
  blocked it (group policy, Tamper Protection), the log says so instead of pretending.
- **Real undo.** The previous value of every registry key, service and boot setting is saved to
  `%ProgramData%\Ank1Toolkit\backup.json` first. Undo restores exactly that.
- **Applies live where Windows allows it.** Mouse and keyboard settings apply instantly, interface tweaks
  refresh the shell, and the classic context menu restarts Explorer for you. Tweaks that need a reboot or
  sign-out are tagged.
- **GPU aware.** NVIDIA and AMD tweaks are written to the driver key of the card that is actually installed,
  and are skipped with a clear message when no such driver is present.
- Live status for every tweak, search (`Ctrl K`), filters, restore-point button and an activity log.

## System page

CPU, memory modules, graphics with real VRAM and driver, motherboard and BIOS, drives with free space, displays with
refresh rate, network adapters, Windows version and uptime, plus every connected device (input, audio, displays,
cameras, storage, network, Bluetooth, printers). *Copy specs* puts a plain-text summary on the clipboard.

![System page](docs/screenshot-system.png)

## Game Optimizations

![Game Optimizations](docs/tool-games.png)

Finds your games in Steam (every library), Epic, Rockstar, Riot and FiveM. Per game, each switch is reversible:
**High-performance GPU** (Windows graphics preference), **Disable fullscreen optimizations** and **High CPU priority**.
CS2 gets a launch-options editor (Steam's config is backed up first; Steam must be closed), FiveM a cache cleaner.
A *Gaming essentials* panel shows the eleven system tweaks that matter most for games and applies the missing ones.
Nothing modifies game files, so anti-cheat is not involved.

## CPU tuning, displays and app installs

| Page | What it does |
|---|---|
| **CPU Tuning** | Live per-thread load and effective clock for AMD Ryzen and Intel. Boost mode, min/max processor state, core parking, energy-performance preference and idle states of the active power plan, with Performance / Balanced / Quiet presets and *Restore original*. Voltage, PBO, Curve Optimizer and multipliers need a kernel driver, so the page links to AMD Ryzen Master / Intel XTU instead of shipping one. |
| **Display** | Switch resolution and refresh rate with a 15-second keep-or-revert dialog (any GPU). On NVIDIA, create custom and stretched resolutions: the driver calculates CVT reduced-blanking timings, the mode is tried, and only saved if you keep it. |
| **Install Apps** | 239 apps from Chris Titus Tech's WinUtil catalog, installed through winget from their official sources, each with its logo; shows what is already installed and can update everything. |
| **Overclock** | Full control on NVIDIA. AMD Radeon and Intel Arc get live monitoring and a shortcut to their own tuning apps (their tuning SDKs could not be tested here, so the toolkit does not write clocks or voltages to them). |

| | | |
|---|---|---|
| ![CPU Tuning](docs/tool-cpu.png) | ![Display](docs/tool-display.png) | ![Install Apps](docs/tool-install.png) |

## Overclock

![Overclock](docs/tool-overclock.png)

Afterburner-style control for NVIDIA cards, with live graphs for temperature, load, core and memory clocks,
power draw, fan and VRAM.

- **Power limit**, **fan speed** (or auto) and a **max core clock cap** through NVML, NVIDIA's management library.
- **Core and memory clock offsets** through NVAPI's P-state 2.0 interface, the same mechanism MSI Afterburner
  uses. Struct layouts follow NVIDIA's public [nvapi.h](https://github.com/NVIDIA/nvapi), and the app reads the
  P-state table first so a wrong layout is rejected by the driver before anything is written.
- Three profile slots. Nothing is permanent: a reboot or driver reset returns the card to stock.

## Built-in tools

Four desktop utilities rebuilt inside the toolkit, so you don't need to download them separately:

| Tool | Inspired by | What it does |
|---|---|---|
| **Startup** | Sysinternals Autoruns | Lists Run keys, Startup folders, scheduled tasks and third-party services with their publisher; flags entries whose file is missing. Switching an entry off is reversible and uses the same flag as Task Manager. |
| **Uninstaller** | Geek Uninstaller | Desktop and Store apps, sortable by name, size or date. Runs the app's own uninstaller, then scans for leftovers: folders go to the Recycle Bin, registry keys are exported to a `.reg` backup before removal. |
| **File Search** | Everything | Reads each NTFS drive's master file table through the USN journal API (about 770,000 files indexed in 2 s on the test PC), then searches in memory as you type. `*.ext` filters by extension, spaces mean AND. |
| **Device Cleanup** | Device Cleanup Tool | Lists devices Windows remembers but that are not connected (old USB sticks, monitors, audio endpoints) with when they were last seen, and removes the ones you pick with `pnputil`. |
| **DNS Benchmark** | GRC DNS Benchmark / NameBench | Sends real DNS queries (built-in UDP client) to 12 public resolvers and your current servers: cached and uncached response time plus lost queries, ranked. One click switches every connected adapter to the winner; your original servers are saved and restorable. |
| **Drivers** | Snappy Driver Installer / DriverStore Explorer | **Install drivers:** scans Windows Update for driver updates matched to this PC's hardware IDs (every brand: graphics, chipset, Ethernet, Wi-Fi, Bluetooth, audio, peripherals) and installs the ones you pick through the Windows Update Agent API, with live progress. Detects your GPU, CPU, network chip, motherboard and PC maker and offers the vendor's own driver software (NVIDIA App, AMD Adrenalin and chipset drivers, Intel Driver & Support Assistant, Realtek LAN, MSI Center, Dell / HP / Lenovo tools), installing it through winget where available. Flags devices that have no driver. **Installed drivers:** lists third-party driver packages (works without admin) and removes old versions with `pnputil /delete-driver` (no `/force`). |
| **Network Test** | PingPlotter-style check | Pings your router and three internet resolvers in parallel (Windows ICMP API, 30 pings each): average, min/max, jitter, loss and a per-ping graph. Comparing router with internet tells you whether lag comes from your Wi-Fi/LAN or from your ISP. Shows link speed and Wi-Fi signal. |
| **Bootable USB** | Rufus / Media Creation Tool | **Get an ISO:** official download pages and the Media Creation Tool for Windows 11/10; one-click downloads of Ubuntu, Linux Mint, Fedora, Debian, Kali, Arch and Hiren's BootCD PE from their official mirrors, with the SHA-256 checksum verified. **Make a bootable USB:** Windows ISOs are copied to a GPT/FAT32 stick that boots on UEFI (install.wim over 4 GB is split automatically); Linux and other hybrid ISOs are written byte for byte and read back to verify. Only USB drives are listed, never the system disk, and you confirm the drive by name before it is erased. Links to Ventoy / Rufus for anything else. **Make an ISO:** turns a folder into an ISO, bootable (BIOS + UEFI) when it contains Windows boot files. Also repairs Windows when it can no longer open ISO files. |

The tools are independent implementations; they are not affiliated with, and do not contain code from, the programs named above.

| | |
|---|---|
| ![Startup](docs/tool-startup.png) | ![Uninstaller](docs/tool-uninstaller.png) |
| ![File Search](docs/tool-search.png) | ![Device Cleanup](docs/tool-devices.png) |
| ![Drivers](docs/tool-drivers.png) | ![DNS Benchmark](docs/tool-dns.png) |

## Categories

| # | Category | Contents | Tweaks | Commands |
|---|---|---|---|---|
| 01 | General Configuration | AI features, suggestions, widgets and background apps. | 12 | 22 |
| 02 | Windows Update | When and how updates arrive. Security updates keep installing with every one of these. | 8 | 13 |
| 03 | Interface Tweaks | Context menu, taskbar, Start, dark mode and visual effects. | 15 | 14 |
| 04 | File Explorer | How folders look and open: extensions, hidden files, Home, navigation pane. | 14 | 15 |
| 05 | Notifications | Pop-ups, sounds and Windows' own 'finish setting up' nags. | 7 | 6 |
| 06 | Boot & Sign-in | Lock screen, boot messages and what happens when you sign in. | 9 | 14 |
| 07 | Privacy | What Windows and apps collect about you: telemetry, tracking, ad ID, cloud sync and speech. | 15 | 14 |
| 08 | Performance | Scheduler, memory, timer and GPU interrupt tweaks. | 13 | 14 |
| 09 | Gaming | Game Mode, Game Bar, background recording and how Windows presents games. | 13 | 13 |
| 10 | Storage | SSD and file system settings, and Windows' disk-space checks. | 7 | 14 |
| 11 | Power | Power plan and the power-saving features that add latency: throttling, sleep states, USB and PCIe link power. | 9 | 11 |
| 12 | Input & Audio | Mouse, keyboard, controller and sound behaviour. | 5 | 18 |
| 13 | Network | TCP/IP, adapter power saving and DNS. | 7 | 29 |
| 14 | Browsers | Chrome, Edge and Brave: settings that make pages load, scroll and switch slowly. Applies to every one of them that is installed. | 3 | 12 |
| 15 | NVIDIA | Driver-level tweaks for GeForce cards. Applied to the NVIDIA driver key that is detected. | 11 | 8 |
| 16 | AMD | Driver-level tweaks for Radeon cards. Applied to the AMD driver key that is detected. | 9 | 7 |
| 17 | Advanced Configuration | Services and maintenance. Disabled services are saved so Undo restores them. | 13 | 15 |
| 18 | Debloat | Remove preinstalled apps you do not use. Status shows whether each app is still installed; reinstall any of them from the Microsoft Store. | 25 | 11 |
| 19 | Security | These weaken your PC's protection. Each one shows what it exposes. | 4 | 22 |
| 20 | Cleanup | One-time clean-ups. These cannot be undone. | 6 | 11 |
| 21 | Troubleshooting | Repair tools. Run them when something is broken. | 5 | 17 |

Every category page also ends with **Commands**: 300 Windows commands that belong to that category, as Win+R shortcuts, Command Prompt, PowerShell and Registry keys, each with Copy and Run buttons. Commands that delete, reset or restart ask first.

![Commands](docs/screenshot-commands.png)

## Bootable USB

Download official Windows, Linux and rescue ISOs (SHA-256 checked), write them to a USB stick, or turn a folder into a bootable ISO.

![Bootable USB](docs/tool-usb.png)

Every change is listed with its exact registry path and value in [docs/TWEAKS.md](docs/TWEAKS.md).

![Category view](docs/screenshot-category.png)

## Download

Get `Ank1.Toolkit.exe` from the [latest release](../../releases/latest): one portable file, no folder. The first start
unpacks the app once to `%LOCALAPPDATA%\Ank1Toolkit\app`; every later start runs it from there (about 0.8 s).
if you decline, it opens read-only so you can still browse your specs and tweak status.
It needs the Microsoft Edge WebView2 runtime, which ships with Windows 11. The exe is not code-signed, so
SmartScreen or an antivirus may warn. Every release lists the SHA-256 checksum of the exe so you can check your download.




## Safety

Every Apply makes a Windows restore point first, even for a single tweak, named *Toolkit Tweaks #1*, *#2* and so on, so you can always go back with System Restore. *Select recommended* only ever picks **safe** tweaks that are
not yet applied. The Security category lowers protection and asks for confirmation. Cleanup and
Troubleshooting tools are one-time actions without undo. Provided as is, without warranty.

## Credits

Category layout inspired by [Atlas OS](https://atlasos.net). Many tweaks and the app catalog (`apps_catalog.json`) come from Chris Titus Tech's [WinUtil](https://github.com/ChrisTitusTech/winutil) (MIT License). Tweak ideas come from the Windows tuning
community, including [Oneclick](https://github.com/QuakedK/Oneclick) (GPL-3.0), [privacy.sexy](https://privacy.sexy)
and [Win10Debloat](https://github.com/Raphire/Win10Debloat). This repository contains only original code that
applies equivalent values; none of their scripts are copied.

## License

Free to download and use. The source code is kept private; versions released before December 11, 2026 were published under the MIT License.
