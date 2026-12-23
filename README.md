<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="TraceZero logo">
</p>

<h1 align="center">TraceZero Uninstaller</h1>

<p align="center">
  Remove programs. Leave zero traces.<br>
  A free Windows uninstaller and junk cleaner with every pro feature unlocked.
</p>

<p align="center">
  <a href="https://github.com/johnaporo01/TraceZero/releases/latest/download/TraceZero.exe"><img src="https://img.shields.io/badge/Download-TraceZero.exe-7c5cff?style=for-the-badge&logo=windows11&logoColor=white" alt="Download TraceZero.exe"></a>
</p>

<p align="center">
  <a href="https://github.com/johnaporo01/TraceZero/releases/latest"><img src="https://img.shields.io/github/v/release/johnaporo01/TraceZero?label=version&color=00c2ff" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-2b3240" alt="Windows 10 and 11, 64-bit">
  <img src="https://img.shields.io/badge/price-free%20forever-22d3a0" alt="Free forever">
  <a href="https://github.com/johnaporo01/TraceZero/releases"><img src="https://img.shields.io/github/downloads/johnaporo01/TraceZero/total?color=7c5cff&label=downloads" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://tracezero-ten.vercel.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/johnaporo01/TraceZero/releases/latest">Release notes</a>
  &nbsp;·&nbsp;
  Developed by <b>John Paul Aporo</b>
</p>

---

Most uninstallers leave folders, registry keys, services and scheduled tasks behind. TraceZero puts an Uninstall button on every program. Press it, confirm once, and it runs the program's own uninstaller, hunts down every trace that is left and removes it, with a full backup of everything it touches. It also clears the temp files, update leftovers and caches that pile up over time.

## Download

1. Download [TraceZero.exe](https://github.com/johnaporo01/TraceZero/releases/latest/download/TraceZero.exe) from the latest release.
2. Run it. It is a single portable file: no installer, no account, no ads.
3. If Windows shows "Windows protected your PC", click More info, then Run anyway. The notice appears because the app does not have a paid code-signing certificate yet.

Requirements: Windows 10 or 11, 64-bit. The app asks for administrator rights so it can reach every trace.

To check the file, compare its SHA-256 with the value in the release notes:

```powershell
Get-FileHash .\TraceZero.exe -Algorithm SHA256
```

## Features

| Feature | What it does |
|---|---|
| One-press uninstall | An Uninstall button on every program and one question to confirm; no checklists unless you ask for them |
| Screen reader and keyboard | Every control has a spoken name, progress and results are announced, and every page works from the keyboard |
| Deep leftover scan | Folders, files, shortcuts, registry keys and values, services, scheduled tasks, firewall rules, MSI records, App Paths, startup entries, COM classes, file types, context menus and shell caches |
| Forced removal | Wipes broken or stubborn programs, even when their uninstaller is missing |
| Batch and silent uninstall | Queue many programs; silent mode for Windows Installer, Inno Setup, NSIS and vendor quiet commands |
| Junk cleaner | Temp folders, Windows Update and Delivery Optimization caches, crash dumps, error reports, old logs, thumbnail cache, Windows.old and the Recycle Bin |
| Browser and app caches | Chrome, Edge, Brave, Opera, Vivaldi, Firefox, Discord, Teams, Spotify, VS Code, Steam, npm, pip and more; logins and bookmarks stay |
| Privacy cleanup | Browser history, cookies and the Recent files list, opt-in only and always with a warning |
| Install monitor | Records every change an installer makes, for exact removal later |
| Residue cleaner | Broken uninstall entries, dead shortcuts, empty folders and orphaned startup, App Paths, firewall and task records |
| Microsoft Store apps | Removes packages and their data; Windows system apps are protected |
| Startup manager | Turns startup items on or off with the same reversible switch Task Manager uses |
| Backups and undo | Every registry key, value, service and task is exported before removal; files go to the Recycle Bin |
| Restore points | Creates a System Restore point before each uninstall |

## Safety first

Windows folders, system registry roots, critical services and other installed programs' folders are never touched. Removing a game never touches its launcher, and removing a web app never touches the browser. Loose matches are left alone unless you choose them, and every removal is backed up so it can be restored from the Backups page.

## Keyboard shortcuts

| Key | What it does |
|---|---|
| Arrow keys, or type a name | Pick a program |
| Enter or Delete | Uninstall the selected program |
| Ctrl+1 to Ctrl+8 | Open a page |
| Ctrl+F | Search |
| F5 | Refresh the page |
| F1 | Show all shortcuts |

## Tested

Every release is checked by an automated test lab that installs real software, removes it with TraceZero, then searches the whole disk and registry for anything left behind.

| Program | Installer | Traces left |
|---|---|---|
| 7-Zip 24.09 | Windows Installer | 0 |
| NSIS 3.13 | Nullsoft | 0 |
| WinMerge 2.16 | Inno Setup | 0 |
| KeePass 2.62 | Inno Setup, with user settings | 0 |
| 175 automated checks | Safety rails, junk rules, backups, restore, keyboard use | All pass |

Test runs use Wine on Linux to drive the Windows build.

## Developer

TraceZero Uninstaller is designed and developed by John Paul Aporo.

Copyright (c) 2026 John Paul Aporo. Free forever.
