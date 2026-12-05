<div align="center">

# NightFarmHub

**A repack of [Roblox MultiHub](https://github.com/Roblox-MultiHub/Roblox-MultiHub), tuned for long unattended farming sessions with many accounts.**

[![Download](https://img.shields.io/badge/Download-latest-6E40C9?style=for-the-badge)](https://github.com/NightFarmHub/NightFarmHub/releases/latest/download/NightFarmHub.zip)
[![Original project](https://img.shields.io/badge/Based%20on-Roblox%20MultiHub-5865F2?style=for-the-badge)](https://github.com/Roblox-MultiHub/Roblox-MultiHub)
[![Discord](https://img.shields.io/badge/Discord-Join%20%26%20get%20help-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/5HDgSJz6YY)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)](LICENSE)

</div>

---

## About this repack

NightFarmHub is a **modified version of [Roblox MultiHub](https://github.com/Roblox-MultiHub/Roblox-MultiHub)** by the Roblox MultiHub team, a free and open-source Roblox account manager and multi-instance launcher for Windows. All the core of the app — accounts, multi-instance, launching, window layouts, performance tools, presets, anti-AFK, macro recorder — is their work. Full credit to them: if you want the original app, get it from **[their repository](https://github.com/Roblox-MultiHub/Roblox-MultiHub)**.

This repack starts from Roblox MultiHub **1.4.6** and adds features for running many accounts for hours (or overnight) without watching the screen: Discord remote control, automatic reconnect, captcha alerts, a live dashboard and its own auto-updater. It is **not** an official release and is not supported by the Roblox MultiHub team — please don't send them bug reports about NightFarmHub (use the [NightFarmHub Discord](https://discord.gg/5HDgSJz6YY) instead).

Like the original, NightFarmHub is released under the **GNU GPL-3.0**. The full source code is included in every download.

## ✨ What it does

### Everything from Roblox MultiHub 1.4.6
- **Accounts** — browser login, `username:password`, cookie import; groups, aliases, notes, avatars, live status, list and card views, startup login check
- **Launching** — join a game, a server (Job ID), a private server or follow a player; server browser; delay between accounts; launch all / stop all; auto-relaunch watcher
- **Multi-instance & layout** — many Roblox windows at once, automatic grids, borderless, always-on-top, multi-monitor, pinned windows, hotkeys
- **Performance** — FPS cap, graphics presets, CPU priority, "Max alts", RAM cleaner
- **Presets, anti-AFK, macro recorder**, encrypted accounts stored only on your PC, automatic backups

### Added in NightFarmHub

**🤖 Discord remote control** (your own free bot, only your user ID can use it)
- `/screen` — one image with every Roblox window, its name and real status
- `/list` — real status of every account (in game / out of game / starting / closed / cookie expired)
- `/open`, `/close`, `/reopen` — by account name, by group, or all; windows open minimized
- `/hub open|close|status` — start or close NightFarmHub itself (a tiny background agent keeps the bot online)
- `/clearchat` — cleans the bot and webhook messages from a channel
- `/deletegroup`

**🔔 Discord alerts (webhook)**
- Screenshots of every window every X minutes, or on demand
- Account out of game, frozen window, **captcha / "confirm you're human"** detected — each with a picture of the window
- Live status message

**🔁 Stays in game by itself**
- Detects Roblox's *Disconnected* message (e.g. 256/277), closes the window and relaunches the account straight into its game
- Waits longer (45 s → 90 s → 3 min) when an account keeps getting kicked right after a relaunch, and closes Roblox cleanly before relaunching
- Relaunched windows go straight to the taskbar

**📊 Dashboard & look**
- Home page dashboard: accounts in game, out of game, relaunches, disconnects, CPU/RAM charts, one card per account, recent activity
- Pop-up notifications inside the window
- Monitor page with live previews, sorted like your account list
- 10 themes + custom colours, background picture behind the whole window, Windows 11 icons and corners
- Privacy mode (hides account names), full-screen button, resizable window

**⚡ Lighter on long sessions**
- Smart RAM trim after a server change (never during the first 5 minutes of loading)
- RAM cleaner with a single admin "Yes" (Windows scheduled task)
- Roblox version picker, faster page switching

**⬆️ Automatic updates**
- NightFarmHub checks this repository at startup and every 3 hours. When a new version is out, a notification appears: **Settings → Updates → Update now** downloads it, verifies its SHA-256, replaces the program files and reopens the app. The Roblox windows keep playing, your accounts and settings are never touched.

**Removed from the original:** donation links, the project's Discord buttons and the update check towards the original repository (replaced by NightFarmHub's own updater).

The complete, detailed list of changes is in [`CUSTOM_CHANGES.txt`](CUSTOM_CHANGES.txt), inside the download.

## ⬇️ Download & install

1. **[Download NightFarmHub.zip](https://github.com/NightFarmHub/NightFarmHub/releases/latest/download/NightFarmHub.zip)** (latest version).
2. Extract the whole folder somewhere, for example your Desktop.
   *If Windows shows "Windows protected your PC": right-click the ZIP → Properties → tick **Unblock** → OK, then extract again.*
3. Run **`NightFarmHub.exe`**.

Already using Roblox MultiHub? Your accounts and settings are copied over automatically on the first start (from `%APPDATA%\RobloxMultiHub` to `%APPDATA%\NightFarmHub`); the old folder is kept as a backup.

After the first install you never need to download it again: updates arrive from inside the app.

## 💬 Help & community

Problems, questions or ideas? Join the **[NightFarmHub Discord](https://discord.gg/5HDgSJz6YY)**: open a ticket in **📩 tickets** for private help, post ideas in **💫 suggestions**, and check **📝 changelog** for news.

## ⚠️ Use at your own risk

Running multiple Roblox clients and automating input (multi-instance, anti-AFK, macros, auto-relaunch) is against Roblox's rules and **can get accounts moderated**. Roblox can change the client at any time and break this.

- Use **your own accounts** and accept the risk.
- A cookie is a login — never share your cookies or your `accounts.dat` file.
- Add a **verified email + 2-step verification** to every account.
- NightFarmHub does **not** solve captchas: it only tells you when one appears.

Some antivirus programs flag tools that control windows, read the screen and update themselves. The full source is included so you can check exactly what it does.

Not affiliated with Roblox Corporation, with the Roblox MultiHub team, Roblox Account Manager or OpenMultiBoxing.

## 📄 License & credits

- Original project: **[Roblox MultiHub](https://github.com/Roblox-MultiHub/Roblox-MultiHub)** by the Roblox MultiHub team — GPL-3.0.
- NightFarmHub is a modified version of Roblox MultiHub 1.4.6, changed from November 2026 onwards. Every change is listed in [`CUSTOM_CHANGES.txt`](CUSTOM_CHANGES.txt).
- Released under the **GNU GPL-3.0** license, like the original. See [LICENSE](LICENSE). The complete source code is in every release zip.
