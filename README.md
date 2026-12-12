# PC Mate

**A safety-first Windows PC assistant for gamers.** Clean up junk, find files you no longer use, free memory, manage your game library, check your hardware and keep your software up to date. Everything is in one app, and nothing is deleted without a way back.

> Version **1.9.8** · Windows 10 / 11 (x64) · Traditional Chinese / Simplified Chinese / English

---

## ✨ Features

| Module | What it does |
|---|---|
| 🧹 **Junk Cleanup** | Scans temp files, caches, crash dumps, thumbnails, the Recycle Bin and more. Items are graded 🟢 Safe / 🟡 Caution / 🔴 Not recommended, and only 🟢 items are checked by default. Game saves are protected by a whitelist. |
| 📦 **Idle Files** | Finds installers, archives and programs (`.exe .msi .zip .7z .rar .iso .img`) that you haven't opened in 7–360 days. Executables inside system folders are locked. |
| 🧠 **Memory** | Shows what is using RAM, grouped by apps, background, drivers, anti-cheat and system. You pick what to trim or close. System, driver and anti-cheat processes are locked. |
| 🚀 **Startup Apps** | Turns startup programs on or off. Security and driver software is locked. Nothing is deleted. |
| 🤖 **AI Coach** | Helps you review a gameplay clip with your own AI (Gemini, ChatGPT, Claude). It writes the prompt, reads the reply back in and keeps a history with scores and video jumps. |
| 🩺 **Health check** | One click checks disks, memory, junk, startup apps and updates, and tells you in plain words what to look at. It changes nothing. |
| 🎮 **Game Library** | Detects Steam, Epic, Xbox / Microsoft Store, GOG, EA app, Ubisoft Connect and Battle.net games, plus Where Winds Meet from its official launcher. Shows **cover art** (grid or list view), size, last played and save locations, with one-click save backup and uninstall through the platform's own uninstaller. |
| 🖥️ **Hardware** | CPU, GPU, RAM, motherboard, storage, monitor, keyboard, mouse and cooler. Includes a live CPU/memory benchmark, game requirements check, a performance ladder and an upgrade simulator. Every performance number shows its public source. |
| 💡 **Lighting** | 23 lighting effects for all your RGB devices through OpenRGB. Off by default, so PC Mate never touches your RGB settings unless you turn it on. |
| 🔄 **Update Center** | One-click app updates through `winget`, with **app icons** and a confirm step. Official links are provided for GPU and chipset drivers, BIOS and SSD firmware (these are never auto-installed). |
| 🗃️ **Restore files** | Cleaned files go to the Windows Recycle Bin. Restore them with one click until you empty it. A file the bin cannot hold is left alone, never deleted. |
| 📜 **Activity Log** | Records every cleanup, update, ended process and restore. It can be exported to CSV. |

### New in 1.9.8
- **Donate**: a small PayPal button if you would like to support PC Mate. Every feature stays free.
- PC Mate now lives at **danono-studio/PCMate**. If v1.9.7 or older says the update failed, download this version by hand once.

### New in 1.9.7
- **Christmas look**: festive colors, gentle snow and a quiet music box. On until December 31, and you can turn it off in Settings.
- **Video thumbnails** on the Game recordings page, made by Windows on your PC.

### New in 1.9.6
- **Update from the web**: if the download is slow, stop it and open the release page instead.
- **Release notes** appear in your language while PC Mate updates.

### New in 1.9.5
- **Game recordings**: find the videos that take up the most space and move the ones you pick to the Recycle Bin. Nothing is ticked for you.
- **Language**: PC Mate now starts in your Windows language (Traditional Chinese, Simplified Chinese, or English for everything else).
- **Clearer text** over dark wallpapers.
- **What's new** window after an update.
- Fixed: cards looked the same as the list on the Home and Update pages.

### New in 1.9.4
- **What fills my drive**: a map of the folders and games that take up the most space. Click a block to look inside. It only reads sizes and deletes nothing.
- **Get ready to play**: pick background apps to close before a game, and reopen them with one click afterwards. Apps marked "Check first" are never forced to close.
- **Drive health warnings**: the health check now looks at your drives, and the Home page tells you to back up when one is failing.
- **Glass clarity** slider in the theme panel (Windows 11 22H2 or later).
- Fixed: crowded text in "Can it run?", and Where Winds Meet names shown in the wrong script in Simplified Chinese.

### New in 1.9.3
- Fixed: the theme panel was cut off at the left edge, and panels, messages and search results were too transparent to read.
- Sidebar text is darker and easier to read.

### New in 1.9.2
- **New look**: frosted glass in white (the default) or dark, in place of all earlier themes and the custom accent color. On Windows 11 22H2 or later you see a blurred view of what is behind the window.
- **Tidier layout**: version, author and update check are at the bottom left. The button that folds the sidebar is at the top left.
- **Security**: the interface now loads straight from the app instead of from files on disk, web content is restricted to PC Mate's own code, and Windows tools are always started from the Windows folder.
- **Safer closing of programs**: PC Mate checks that a process is still the one you saw before ending it. Windows, driver and anti-cheat processes cannot be ended.
- **Reliability**: settings and the activity log survive a crash or power cut.
- Fixed: a blank window when PC Mate was reopened right after closing or updating, a crash when a second copy was started while one ran as administrator, items with read-only files that could not be removed from the Recycle Bin, and empty save backups.

### New in 1.9.1
- **List or cards**: every page with a list has a switch in the top right corner. Each page remembers your choice.
- **Select all** button in the Recycle Bin. The box at the top now ticks itself, and the list no longer jumps back up after each tick.
- **My hardware** pages are big buttons again instead of a drop-down.
- **English wording** rewritten with standard Windows, hardware and game terms. “Graduation rate” is now **Gear rating**.

### New in 1.9.0
- **New default look**: Sky Blue, a clean white and blue theme in place of White Gold.
- **Recycle Bin instead of quarantine**: cleaned files go to the Windows Recycle Bin. Files cleaned by older versions can still be restored.
- **Where Winds Meet from the official launcher** is now found by the game scan.
- **WWM Coach**: Gear Rate and Gameplay Review have their own place in the sidebar, with an example screenshot to follow.
- **Feedback** button: fill in a short form or post on GitHub. Nothing is sent until you submit it.
- **My hardware** pages are in a drop-down, and the model library is a list you can sort.
- Fixed: labels covering the speed test gauge, and long names being cut off.

### New in 1.8.0
- **Built-in updates**: PC Mate tells you when a new version is out and can replace itself after you agree. The download is checked with SHA-256, and no installer is needed.
- **Character totals** (Where Winds Meet): reads the attribute page, checks your three rates against your Path, and shows which item each number comes from.
- **My gear** opens in place, with pictures cut from your own screenshots.
- **Startup apps**: tick what should open with Windows, then apply everything at once.
- **Laptops in the performance ladder**: 40 laptop GPUs and 64 laptop CPUs with public 3DMark scores.
- **AI Coach** page redesigned.
- **New look**: a light White Gold theme by default and a new Black Gold theme, with restrained metal edges in place of the busy brushed finish. The sidebar can fold down to icons, and a custom colour now tints the whole window.
- **Market prices** for your parts in Taiwan, Australia, the US and China, shown in TWD, AUD, USD, RMB, JPY or HKD. US prices are converted from the Taiwan price, with a link to the store search.
- **Internet speed test**: download, upload, latency and jitter (servers by Cloudflare), with a history.
- **Full specifications**: click any processor or graphics card in the performance ladder or the model library. Model names are no longer cut off.
- **Can it run?** now gives a verdict on your whole PC, and shows how far each part is above the recommendation.
- **Memory**: select whole groups, drag over rows, or Shift-click a range.
- **Benchmark**: pressing Start again now starts the run after one confirmation.
- **Mouse side buttons** (and Alt + arrow keys) go back and forward, and a help button lists everything PC Mate can do.

### New in 1.7.0
- **Metal finish**: every theme now has brushed panels, bevelled edges and a highlight that follows the pointer.

### New in 1.6.3
- **Redesigned gear page** (Where Winds Meet): a card for every item, colour-coded affixes and a review of where your set stands and what to improve.
- **Swap advice**: see which affix on which item to replace, and with what, by comparing your 40 affixes with a published target build for your Path. Damage is not simulated.

### New in 1.6.2
- **Gear screenshots are read properly** (Where Winds Meet): fixed Level 100 being read as 700, items landing in the wrong slot, set bonuses counted as affixes, and short affixes such as Power, Momentum and Critical Rate being missed.
- Sending a screenshot again replaces that item instead of adding another one. Numbers that look wrong are left blank for you to fill in.
- Your Path is picked for you when the gear shows it.

### New in 1.6.1
- **Level 100 gear** (Where Winds Meet): the gear rate now knows the highest rolls of Tier 100 affixes, including All Mystic Skill DMG Boost. Maximums for HP, Physical Defense and Boost Vs. Player Units are not confirmed yet, so they are left out.
- **New Path moves**: the AI Coach now knows the six officially announced moves of Bellstrike - Bolt, and outdated English move names are corrected from the official notices.
- **Newer CPUs**: official memory speeds for Ryzen 7 9850X3D, Ryzen 9 9950X3D2 and Core Ultra 200S Plus, among others.

### New in 1.6.0
- **Gear rate from screenshots** (Where Winds Meet): add a screenshot of each item and PC Mate reads the affixes with the text recognition built into Windows, then estimates your graduation rate and shows which item to replace first. Pictures never leave your PC. It is an estimate based on roll quality (item levels 51 to 96), not an official number.
- **Real move names in the AI Coach** (Where Winds Meet): the prompt lists the official martial arts and moves, and names the AI is not sure about are marked.
- **No surprise restarts**: if an installer tries to restart Windows during updates, PC Mate holds it back and asks you. A restart you approve has a countdown you can cancel. A forced restart cannot be blocked.
- **Export report**: save your device list, benchmark and performance ranking as a PDF or web page, or copy it as text.
- **Brand logos** on the device banners.
- **Update check for PC Mate works out of the box.**

### New in 1.5.0
- **New home page**: opens with "What would you like to do?" and lists every feature with a plain description. The menu is grouped the same way, with clearer names.
- **AI Coach**: pick a gameplay clip and an AI you already use. PC Mate copies a prompt made for the game type, opens the AI's site, and turns the reply into a report with mistakes you can jump to in the video, scores and a comparison with your last run. PC Mate uploads nothing itself; you choose what to give the AI.
- For AIs that cannot watch video, it makes time-stamped picture sheets from the clip.
- **My Gear**: keep your gear sets with the graduation rate from a player-made calculator, read affixes from screenshots with your own AI, and compare sets. The coach then shows gear and skill side by side. PC Mate does not work out the rate itself.
- **Easier to use**: a search box on the Home page (Ctrl + K), Undo right after a cleanup, three text sizes, a short first-run guide, and a notification when a long scan finishes.
- **Safer quarantine**: files that could not be restored or deleted stay in the list, and an interrupted cleanup is recovered on the next start.

### New in 1.4.0
- **Battery health** on laptops: how much capacity is left compared with new, charge cycles, and plain advice (from the Windows battery report).
- **Startup apps**: turn off programs that start with Windows, one by one or all suggested ones. It can be undone at any time, and security and driver software is locked.
- **Better game fit on laptops**: laptop graphics chips are compared with laptop data only. If there is none, the result is "cannot tell", with a checkbox to estimate from the desktop part instead.

### New in 1.3.0
- **Scans keep running** when you open another page, and the results are still there when you come back.
- **Find and sort for me** in Idle Files: it finds your download and installer folders, scans them and sorts the files by risk. Only 🟢 items are ticked, and nothing moves until you confirm.
- **Game pages**: click a game to see its description, release date, developer, screenshots and whether your PC can run it (data from the Steam store).
- **Game fit badges**: every row shows how your PC does, with a 🏆 when everything beats the recommended specs.
- **Brand logos** on the left of each row in the model library.
- **Update all** in the Update Center, with one confirmation and a live status for each app.
- **Delete all permanently** in Quarantine, with a confirmation.

### New in 1.2.0
- **Lighting page**: control RAM, GPU, motherboard, keyboard and mouse RGB in one place, with 23 effects (rainbow wave, breathing, comet, fire, aurora, police, heartbeat and more), live previews, speed, brightness and two colours. Devices are scanned automatically, and a Scan button rescans them. PC Mate can start an installed OpenRGB in the background. PC Mate talks to OpenRGB's SDK server (127.0.0.1:6742) with its own client. The whole feature is **off by default**. Animated effects keep playing from the system tray when you close the window, and an optional sign-in setting re-applies your last lighting.
- **Performance ladder**: GPUs and CPUs ranked by gaming (1080p / 1440p / 4K, ray tracing), single- and multi-threaded apps, and Blender rendering. Your parts are highlighted.
- **Upgrade simulator**: pick a new GPU, CPU or memory kit and see the change, plus checks for socket, memory type, slots, channels, the CPU's official memory speed (from AMD / Intel spec pages), BIOS, power supply, cooler and case.
- **Game requirements check**: compares a Steam game's minimum and recommended specs with your PC.
- **Live benchmark**: progress, current and average speed, a running log, the code being run, and a result analysis. It can close the background apps you choose and reopen them afterwards. The power plan is never changed.
- **Safer idle-file cleanup**: every item has a risk level, "select all" picks only 🟢 items, installed apps and game folders are locked, and 🟡 items need an extra confirmation. Documents is now scanned by default.
- **Better peripheral detection**: wireless mice through a dock or receiver, and AIO coolers. Undetected parts can be typed in with suggestions.
- **Brand banners** in the device list, detected from model names and part numbers.
- **Model library**: search 4,121 CPUs, motherboards, graphics cards, memory, SSDs, power supplies, coolers, cases, monitors, keyboards and mice from 23 brands, each with a link to its official page. Names come from the brands' public sitemaps (read only where robots.txt allows), and they also fill the suggestions for parts you type in.
- **New icon**: a grey cat peeking out of a PC case, with a simple paw-and-gear version for the taskbar and tray.
- **Light theme by default**. The four dark themes are one click away.
- **New click sounds**: brighter, 40% louder, and different for navigation, tabs, toggles, main actions, warnings, success and errors.
- **Data sources**: Tom's Hardware GPU and CPU Benchmarks Hierarchy (gaming and apps) and Blender Open Data (CC0, rendering). The date of each source is shown in the app.
- **Game requirements**: parts are compared using gaming tests where they exist; Blender scores are only a fallback, and unclear cases show "cannot tell".
- Brand and model names belong to their owners and are used only to identify products. PC Mate is not affiliated with or endorsed by any of them.

### New in 1.1.0
- **Renamed** from *PC Steward* to **PC Mate**. Settings, logs and quarantine are migrated automatically.
- **Full UI redesign**: larger type, grouped navigation, page headers and clearer cards.
- **Five complete themes**: Mist Glass · Aurora Light · Crimson Esports · Neon Cyber · Amber Tech, plus an optional custom accent colour.
- **Simple / Advanced modes** now differ visibly on every page. Advanced shows paths, file counts, IDs, system processes and extra tools.
- **Game cover art**: local Steam library cache first, then the Steam CDN, with a fallback to the game's initials. Switch between grid and list view.
- **App icons** in the Update Center, read from each program's own executable.
- **Peripherals** in system info: keyboard, mouse and PSU.
- Fixed: Xbox `Shaders` / `GameSave` folders no longer appear as games, and save detection now searches deeper in *Documents*.

---

## 🛡️ Safety design

- **Recycle Bin, not delete.** Cleaned files go to the Windows Recycle Bin and can be restored. Emptying the bin always asks twice.
- **Whitelist.** Game save folders (Saved Games, Documents\My Games, Steam `userdata`, Rockstar, EA, Ubisoft and more) are locked. Unlocking needs a double confirmation and a 3-second countdown, and the whitelist re-locks itself after the cleanup.
- **Least privilege.** The app runs as a standard user and only asks for administrator rights when a task needs them.
- **No telemetry.** Nothing is uploaded. Network access is limited to Steam (covers, requirements, survey), `winget` and the optional GitHub update check.
- **Self-update is verified.** The SHA-256 is checked, and the update installs only after you confirm.
- **Exported settings** mask your Windows username. Imports show a preview of every change first.

---

## 📥 Install

1. Download `PCMate-v1.9.8-win-x64.zip` from **Releases**.
2. Unzip it and run `PCMate.exe`. It is portable, so no installation is needed.
3. Optional: check the file hash against `SHA256.txt`:
   ```powershell
   Get-FileHash .\PCMate.exe -Algorithm SHA256
   ```

> **Requirements:** Windows 10 (version 2004 or later) or Windows 11, 64-bit, and the Microsoft Edge **WebView2 Runtime**, which is preinstalled on Windows 11 and most Windows 10 PCs.
>
> **SmartScreen:** the build is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**.

---

## 🔧 Build from source

```bash
# .NET 10 SDK required
dotnet publish -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:EnableCompressionInSingleFile=true -p:DebugType=none -o out
```

- **Host:** C# WinForms + WebView2 (`src/`)
- **UI:** HTML / CSS / JavaScript (`wwwroot/`), embedded in the executable
- **Translations:** edit `tools/i18n_src.py`, then run `python tools/gen_i18n.py`
- **UI preview without Windows:** open `wwwroot/index.html` in a browser. It uses `mock.js` sample data.

---

## 📁 Data locations

| What | Where |
|---|---|
| Settings, log, caches | `%LocalAppData%\PCMate\` |
| Files cleaned by version 1.8.0 or earlier | `X:\PCMate.Quarantine\` (same drive, hidden) or `%LocalAppData%\PCMate\quarantine\` |
| Save backups | `Documents\PCMate\SaveBackups\` |

---

## 🗺️ Roadmap

- Per-device colours and effect profiles
- Code signing and an installer build
- Optional subscription features

---

## ⚠️ Disclaimer

PC Mate moves files to the Recycle Bin and uses Windows' own tools for updates and uninstalls, but you are responsible for what you choose to clean. Always keep backups of important data. Drivers and BIOS should be updated from the manufacturer's official site only.

Game names and cover art are the property of their respective owners and are shown for identification only.

© 2026 Danono-Studio. All rights reserved.
