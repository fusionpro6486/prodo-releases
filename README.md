<p align="center"><img src="images/prodo-icon.png" width="128" alt="Prodo's mascot Reel"></p>

<h1 align="center">Prodo</h1>

<p align="center"><b>A focus app that keeps you making things.</b><br>
Focus timer, Duolingo-style streaks, a schedule, and strict blocking of the apps and websites that pull you away.</p>

<p align="center">
<a href="https://github.com/fusionpro6486/prodo-releases/releases/latest/download/Prodo-Setup-Windows.exe"><b>Download for Windows</b></a> ·
<a href="https://github.com/fusionpro6486/prodo-releases/releases/latest/download/prodo-ubuntu.deb"><b>Download for Ubuntu</b></a> ·
<a href="https://github.com/fusionpro6486/prodo-releases/releases/latest/download/prodo-arch.pkg.tar.zst"><b>Download for Arch Linux</b></a>
</p>

<p align="center"><a href="https://github.com/fusionpro6486/prodo-releases/releases">All versions and what's new</a></p>

---

## What it does

- **Focus timer** (plain or Pomodoro) that only counts while your work apps are open, and pauses when you walk away.
- **Streaks.** Hit your daily focus goal to keep your flame going. Streak freezes save a missed day.
- **Schedule.** Plan tasks on a calendar, then "clock in" and Prodo walks you through them.
- **Blocking.** Pick apps (games, Discord...) and websites (YouTube, Reddit...) to block. Time on them is *earned*: by default 2 hours of focus earns 1 hour of free time. Sites you need for work can be "short visits only".
- **Friends.** Make a free Prodo account (it also keeps one streak across all your computers), swap friend codes and see each other's streaks and who's working right now.
- **Updates.** Prodo tells you when a new version is out here.

## ⚠️ Before you install: Prodo is strict on purpose

Once something is blocked, removing it from the block list, loosening a setting or uninstalling Prodo takes a **24 hour wait**. That's what stops you from giving in. Making things stricter is always instant. To uninstall, open Prodo > Settings > *Ask to uninstall* and wait 24 hours.

## Install on Windows 10 or 11

1. [Download **Prodo-Setup-Windows.exe**](https://github.com/fusionpro6486/prodo-releases/releases/latest/download/Prodo-Setup-Windows.exe) and double-click it.
2. Windows may show a blue box, *"Windows protected your PC"*. Prodo isn't signed with a paid certificate, so press **More info**, then **Run anyway**.
3. Press **Yes** when Windows asks if the app may make changes (Prodo needs that to block apps and websites).
4. Press **Next**, then **Finish**. Prodo opens and a short setup walks you through it.

Prodo starts quietly whenever you sign in; its little camera icon sits by the clock. Close and reopen your web browser once after installing.

## Install on Ubuntu (and Ubuntu-based: Mint, Pop!_OS, Zorin...)

1. [Download **prodo-ubuntu.deb**](https://github.com/fusionpro6486/prodo-releases/releases/latest/download/prodo-ubuntu.deb).
2. Open the **Terminal** (press `Ctrl` + `Alt` + `T`), paste this line and press Enter. It asks for your password (typing is invisible, that's normal):

   ```
   sudo apt install ~/Downloads/prodo-ubuntu.deb
   ```

3. Open **Prodo** from your app menu.

## Install on Arch Linux (and Manjaro, EndeavourOS...)

1. [Download **prodo-arch.pkg.tar.zst**](https://github.com/fusionpro6486/prodo-releases/releases/latest/download/prodo-arch.pkg.tar.zst).
2. In a terminal:

   ```
   sudo pacman -U ~/Downloads/prodo-arch.pkg.tar.zst
   ```

3. Open **Prodo** from your app menu. Prodo's blocking guard runs as a systemd service and starts with the computer.

## Updating

When a new version is out, Prodo shows a banner and a notification. Press **Download**, then install the new file exactly like the first time, over the old one. Your streak, schedule and settings stay.

## Works best with

- **Browsers:** Chrome, Chromium, Brave, Edge and Vivaldi get Prodo's helper, which moves a tab to Prodo's page the moment a short visit ends. Firefox works too, without the helper.
- **Linux desktops:** made and tested on GNOME (Ubuntu's default).
