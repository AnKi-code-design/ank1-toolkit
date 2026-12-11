# Changelog

## 5.14.0
- Five new **Performance** tweaks (210 in total), in a new *Responsiveness* group:
  - **Deal with frozen apps faster**: 'Not responding' after 2 s instead of 5 s; apps get 2 s instead of 20 s to close at sign-out.
  - **Faster shutdown**: services get 2 s instead of 5 s to stop.
  - **Instant hover**: tooltips and taskbar previews after 10 ms instead of 400 ms.
  - **Faster folder opening**: Explorer no longer scans folder contents to guess a view.
  - **More memory for the file system cache** (fsutil memoryusage 2).

## 5.13.0
- Five new **Gaming** tweaks (205 in total):
  - **Keep the DirectX shader cache**: automatic disk cleanup no longer deletes compiled game shaders, so games don't stutter rebuilding them.
  - **Unpark all CPU cores** on the active power plan.
  - **System-wide timer resolution** (Windows 11, restart needed; community-documented).
  - **Turn off memory compression** (for 16 GB of RAM or more; restart needed).
  - **Dynamic Lighting off**, so G HUB, iCUE or Armoury Crate control your RGB without Windows fighting them.

## 5.12.0
- **Automatic restore point before every Apply**, even for one tweak. Each one is named *Toolkit Tweaks #N*, where N counts the restore points the toolkit has made on this PC (the count is kept in %ProgramData%\Ank1Toolkit, so it keeps going after Windows deletes old points). The sidebar *Create restore point* button uses the same name.
- If Windows can't make the point, the log says why and the tweaks are still applied.

## 5.11.0
- New README pictures of every page, taken from the real app (`scripts/shots.py`, which hides the user name and device serial numbers).
- Two new tweaks in Interface Tweaks: **Never combine taskbar buttons** and **Full-quality wallpaper** (no 85% JPEG recompression). 200 tweaks.
- Commands: 300 in total (was 144). The new ones come from Microsoft's ms-settings reference and Win+R lists tested on Windows 11 24H2, for example SSD wear and temperature, RAM speed (XMP/EXPO check), blue screen history, Defender exclusions, Secure Boot status, listening ports, Wi-Fi report, packet loss per hop, sticky keys, update cache cleanup and hibernation off.
- Commands that aren't on a PC (a removed app, a browser that isn't installed) now say "Not on this PC" instead of a generic error.

## 5.10.0
- **Commands** on every category page: 144 useful Windows commands, each placed in the category it belongs to. Win+R shortcuts (ncpa.cpl, msconfig, shell:startup ...), Command Prompt (ipconfig, sfc /scannow, powercfg reports ...), PowerShell (drive health, top processes, recent errors ...) and Registry keys (Registry Editor opens right at the key).
- Each command shows what it does, has **Copy** and **Run / Open** buttons, and is marked when it needs admin. Commands that delete, reset or restart ask first. Command Prompt and PowerShell open in their own window that stays open so you can read the result.
- Search finds commands too.

## 5.9.2
- Fixed black flashes when moving the mouse over a maximized window. The frosted-glass blur behind panels is gone: hovering made the browser engine redraw every blurred layer, and some graphics drivers flash black while doing that. The panels sit on a smooth gradient, so they look the same.

## 5.9.1
- Fixed the screen flickering black when the window is maximized. The maximized window now stops at the taskbar instead of covering it, so Windows no longer treats the toolkit as a fullscreen app.

## 5.9.0
- New **Bootable USB** tool page with three tabs:
  - **Get an ISO**: Windows 11/10 through the official Media Creation Tool or download page; Ubuntu LTS, Linux Mint, Fedora, Debian, Kali, Arch and Hiren's BootCD PE downloaded from official mirrors (latest version found automatically) with the SHA-256 checksum verified.
  - **Make a bootable USB**: Windows ISOs go to a GPT/FAT32 stick (install.wim over 4 GB is split); Linux and other hybrid ISOs are written raw and read back to verify. Only USB drives are offered, the system disk never; erasing needs a confirmation naming the drive. Ventoy and Rufus one-click installs for other images.
  - **Make an ISO**: build an ISO from a folder, bootable on BIOS and UEFI when it holds Windows boot files.
- New Troubleshooting fix **Fix opening ISO files**: re-enables the Microsoft Virtual Drive Enumerator when it was disabled (error 0xC03A0014 on mount). 198 tweaks.
- Note: writing to a USB drive was not tested on real hardware for this release.

## 5.8.0
- Six new categories: **Windows Update**, **File Explorer**, **Notifications**, **Boot & Sign-in**, **Gaming** and **Storage** (21 in total). Related tweaks moved there out of General Configuration and Interface Tweaks.
- 26 new tweaks, among them: no preview updates, delay feature updates by a year, no automatic Store updates, compact Explorer view, full path in the title bar, no recent files in Home, no lock-screen notifications, no "finish setting up" nag, don't reopen apps after sign-in, optimizations for windowed games, VRR for older games, TRIM check, keep the thumbnail cache. 197 tweaks.

## 5.7.0
- New **Browsers** category for Chrome, Edge and Brave: use the graphics card (hardware acceleration policy), keep tabs loaded (Memory Saver / sleeping tabs off) and keep the cache when closing (reversible profile edit, skipped while the browser is open). 171 tweaks.

## 5.6.1
- Much faster refreshes: Install Apps installed check 12 s -> 0.4 s (winget no longer queries the Microsoft Store), Startup 4.8 s -> 0.4 s, Device Cleanup 3.9 s -> 0.07 s, System 5.5 s -> 2.8 s. Same results, read natively or in parallel.

## 5.6.0
- **Drivers > Install drivers**: driver updates from Windows Update for every device in the PC (any brand), installed one
  by one with live progress; official driver software for the detected GPU, chipset, network chip, motherboard and PC
  maker (winget install where the vendor publishes it, otherwise the official download page); devices without a driver are flagged.
- Drivers list works without administrator rights (pnputil), with exact sizes when elevated.
- **Create restore point** works again: it turns the Volume Shadow Copy services back on (Manual, the Windows default)
  when a debloat script disabled them, lifts the 24-hour limit, and checks that a new point really exists.
- **Select recommended** opens a Selected page listing exactly what it picked; **Clear selection** shows how many it
  cleared, and the sidebar shows a selection count.
- Instant start: the last known tweak statuses appear the moment the window opens and are refreshed in the background
  (startup data 0.9 s -> 0.001 s).

## 5.5.0
- New categories: **Privacy** (9 new tweaks plus the privacy ones from General Configuration), **Power** (5 new power-plan
  settings: PCIe and USB 3 link power saving, drive sleep, wake timers, sleep on AC; restored exactly by Undo) and
  **Input & Audio** (audio ducking, Alt+Shift layout switching, Xbox button Game Bar, plus mouse and keyboard). 168 tweaks.
- New tool **Drivers**: driver store cleanup. Lists third-party driver packages, marks old versions and removes the ones you pick.
- New tool **Network Test**: pings router and internet side by side to tell Wi-Fi/LAN problems from ISP problems.
- Sidebar: the navigation scrolls on its own and the restore point / select / clear actions sit in a fixed footer
  (they were squeezed under the list before).

## 5.4.2
- Install Apps shows live progress: current app, phase (downloading, verifying, installing), megabytes downloaded,
  queued / installing / failed tags on each app, and a summary when done. Before, a slow download looked like nothing happened.
- Much faster installs: winget is switched from Delivery Optimization to its WinINet downloader (a 2 MB installer went
  from 73 s to under 1 s on the test PC). Skipped if you already chose a downloader in winget's settings.
- winget output is streamed in real time (it redraws with carriage returns, which line-by-line reading held back).
- OpenCode's winget id changed from `SST.opencode` to `Anomaly.OpenCode`; the catalog is updated (all 239 ids verified).

## 5.4.1
- Tweak switches show the real state: an applied tweak's switch is on and green.
  Clicking it flips it off (amber) to mark it for Undo; a not-applied tweak turns on in the category color for Apply.
- Apply only touches selected tweaks that are not applied yet; Undo only the applied ones.

## 5.4.0
- **DNS Benchmark**: times real lookups (cached, uncached, lost) against 12 public resolvers and the servers you use now,
  ranks them, and switches every connected adapter to the one you pick. Your original servers are saved and can be restored.
- Fix: turning a tweak on squeezed its row to 30 px and clipped the text (a CSS class name clash with the dropdowns).

## 5.3.0
- Instant interface: no transitions or entrance animations on clicks, hovers, toggles or page changes.
- The launcher requests administrator rights itself, so the app starts once, already elevated.
- CPU settings apply in parallel (about 1.3 s down to 0.25 s).

## 5.2.0
- **Game Optimizations**: detects Steam, Epic, Rockstar, Riot and FiveM games; per-game high-performance GPU,
  fullscreen-optimizations off and High CPU priority; CS2 launch-option editor; FiveM cache cleaner; gaming essentials panel.
- Single portable `Ank1.Toolkit.exe`: unpacks once per build to `%LOCALAPPDATA%\Ank1Toolkit\app`, then starts in about 0.8 s.

## 5.1.0
- App logos in Install Apps; real program icons in the Uninstaller.
- Quieter design: no title icon tiles, monochrome sidebar icons, uniform card borders.

## 5.0.0
- **CPU Tuning** (Ryzen and Intel), **Display** (mode switching and NVIDIA custom resolutions), **Install Apps** (239 apps via winget).
- 25 tweaks from Chris Titus WinUtil, Windows Update security-only mode, Edge and Brave debloat, **Debloat** category.
- AMD and Intel GPUs: monitoring and links to their tuning apps.

## 4.1.0
- **Overclock** for NVIDIA: power limit, core/memory offsets, fan, clock cap, live graphs, profiles.
- Tweak status loads in 0.05 s (was 3.8 s); every page preloads and opens in under 20 ms.

## 4.0.0
- Built-in tools: **Startup** manager, **Uninstaller** with leftover scan, **File Search** (NTFS index), **Device Cleanup**.

## 3.2.0
- Instant category switching; per-category colours; translucent panels.

## 3.1.0
- **System** page with specs and connected devices; new slider logo; no UAC shield on the exe.

## 3.0.0
- Atlas OS-style categories, NVIDIA and AMD categories, verified apply, live refresh, new interface. 100 tweaks.

## 2.0.0
- Frameless pywebview interface.

## 1.0.0
- First release: tkinter GUI for the TWEAKS toolkit with real undo.
