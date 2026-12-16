BA BayLauncher manual for AI assistants, part 10 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 10: Facts, files and numbers

## Where to get it

- Download (always the newest): https://github.com/DiyGolfGuy/BayLauncher/releases/latest/download/BayLauncher-Setup.exe
- Every version, its release notes and its SHA-256 checksum: https://github.com/DiyGolfGuy/BayLauncher/releases
- The guide on the web: https://github.com/DiyGolfGuy/BayLauncher
- This manual: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md
- BA Custom Products: https://www.bacustomproducts.com/ (the BayLauncher page: https://www.bacustomproducts.com/p/baylauncher)
- ProTee AutoStart (VX Smart Start-up), free: https://github.com/DiyGolfGuy/Protee-VX-Gspro-Smart-Start-up
- Version described here: 1.1.0. Settings > **About** shows the installed version.

## What it needs

- Windows 11, 64-bit (Windows 10 64-bit version 22H2 may work; not 32-bit, not Windows on ARM, not Windows Server).
- A main screen of at least 1280 x 720.
- An administrator account to install; nothing runs as administrator afterwards.
- The games and launch monitor software installed and working.
- For the website panel only: Microsoft WebView2 Runtime (normally included with Windows 11) and internet.
- Windows' text reader (OCR) for start-up clicks that wait for words, for notices and for reading checks off the screen.
  It comes with Windows' display languages; an English Windows has it.

## Files and folders

| Where | What |
|---|---|
| `C:\Program Files\BA Custom Products\BayLauncher` | The program: `BayLauncher.exe` (the cards), `BayLauncher.Watchdog.exe` (starts it on a turned-on account), `BAWebPanel.exe` (the website panel), `tools\` (turn on / restore), `docs\` (the printed sheet, the owner guide, the license agreement), `Uninstall.exe`. |
| `C:\ProgramData\BayLauncher\config.json` | All settings: cards, look, screens, General, the PIN (as a hash). |
| `C:\ProgramData\BayLauncher\media\` | Card pictures and the small pictures of recorded clicks. |
| `C:\ProgramData\BayLauncher\logs\` | `launcher-<date>.log`, `watchdog-<date>.log` (30 days), `click-not-made-<date-time>.jpg` (newest 10). |
| `C:\ProgramData\BayLauncher\backups\` | The settings before each card save, delete, move or combine (newest 20). |
| `C:\ProgramData\BayLauncher\config.backup-<date>.json` | The settings before an import. |
| `C:\ProgramData\BayLauncher\run\` | Small flag files for the watchdog and the PIN lockout. Leave them. |
| `C:\ProgramData\BayLauncher\shell-backup.txt` | The account's previous start setting, saved by Turn on. |
| `C:\ProgramData\BayLauncher\SAFE.txt` | Only if staff make it: the next sign-in gets the normal desktop, and BayLauncher does not open at all (in a window it says why) until it is deleted. |
| `%LOCALAPPDATA%\BA Custom Products\BayLauncher\WebsitePanelPreview\profiles` | The website panel's private browsing folders. |
| Start menu > **BA BayLauncher** | The entries in Part 5. |
| The account's desktop | **Restore Windows Desktop** (after Turn on). |

Updating keeps everything in `C:\ProgramData\BayLauncher`. Uninstalling asks whether to delete it.

## Starting values and limits

| Setting | Start | Limits | Where |
|---|---|---|---|
| Back-to-games combo | Ctrl+Alt+Home | a key with Ctrl/Alt/Shift/Win, or F13 to F24 | General |
| "End this game?" closes by itself after | 6 s | 2 to 60 | General |
| Back to the games after Desktop | 10 min | 0.5 to 240 | General |
| Countdown before going back | 60 s | 5 to 600 | General |
| PIN pad (and staff menu) closes after | 30 s | 5 to 600 | General |
| Time a program gets to close before it is forced | 8 s | 1 to 120, for all cards (saving a card where E6 Product Launcher ends the game raises it to 30) | General |
| Staff PIN | none | 4 to 8 digits; no repeats like 0000, no runs like 1234 | setup, General |
| Wrong PINs before a lockout / lockout | 5 / 5 minutes (tries older than an hour are forgotten) | fixed | |
| A program's wait for its window | 60 s (Watch me: 3 x its start time + 30, 60 to 900; AutoStart setup 660; TruGolf setup 120) | more than 0 | builder page 2 |
| Settle time before every click | 1 s | 0 to 10 | builder page 3 |
| Wait before a click | 1 s (words) | 0 to 600 s | builder page 3 |
| Give up after (click) | 90 s or more (words) | 1 to 600 s | builder page 3 |
| Clicks and checks per card | | 40 | |
| Check: wait before the first read | 0 s | 0 to 600 | check editor |
| Check: give up after | 120 s | 1 to 600 | check editor |
| Check: reads in a row | 2 | 1 to 5 | check editor |
| Check: start the card again | 1 | 0 to 3 (3 per tap overall) | check editor |
| Notices / update buttons | | 12 lines each, 60 characters | builder page 3 |
| Extra minutes after an update button | 12 | 1 to 60 | builder page 3 |
| Start helper holds the game | | 30 minutes from when the card is running | builder page 2 |
| Extras per card | | 8, one website panel | builder page 2 |
| Extra: time to see its window | 15 s | 1 to 120 | companion editor |
| Settings backups kept | 20 | | |
| Logs kept | 30 days | | |
| Pictures of missed clicks kept | 10 | | |
| Watchdog gives up after | 3 closes in 2 minutes | | |

## What BayLauncher changes in Windows

- Installing: the program folder, the Start menu folder **BA BayLauncher**, an entry in Installed apps, and
  `C:\ProgramData\BayLauncher` (every account may write there, so settings save without administrator rights).
- Only with **Turn on BA BayLauncher for this account**: that one account's start program (its "shell" setting) points at
  BayLauncher's watchdog, and a **Restore Windows Desktop** shortcut goes on that account's desktop. **Restore Windows
  Desktop** removes the setting again (it does not put back an earlier kiosk program; the earlier value is shown for
  reference).
- Only if a card uses the website panel: its private browsing folders in that account's `%LOCALAPPDATA%\BA Custom
  Products\BayLauncher\WebsitePanelPreview\profiles` (one per opening). Uninstalling does not remove them.
- Nothing else: no Windows policies, no services, no drivers, no keyboard hook, no blocked keys, no changes to games.

## Privacy, in short

- Settings, pictures and logs stay on the PC; BayLauncher has no built-in upload of them and needs no internet.
- The staff PIN is stored only as a salted hash; logs never hold the digits.
- **Watch me start it** notes which programs start and where the left mouse button is clicked, only between starting a
  recording and **Ready: guests could play now** or **Cancel**. The keyboard is never read.
- Words are read from the windows of a card's own programs only, with Windows' text reader on the PC, while that card
  starts (and when staff record, teach a click or press **Read this window now**). Only the words of clicked screens are
  kept in the card.
- Pictures: small pictures of recorded clicks (in `media`), and a picture of a program's window when a click or check
  fails (in `logs`, newest 10).
- The logs name the Windows account and, when BayLauncher checks the cards screen, the titles of the windows on it
  (and the programs on a card). Look through a log before sending it to anyone.
- Extras and the website panel contact the websites and apps you choose, under their own privacy rules.
- The guide chapter "Privacy and safety" (Part 11) has the full text.

## config.json, for staff who edit it

Normally never needed: everything is in Settings. If BA Custom Products asks for it, Settings > **Tools** > **Open
config.json in Notepad**. Rules: keep a copy first (or an export); the names are as written there (for example
`settings.backToGamesHotkey`, `settings.closeGraceSeconds`, `cards[...].close`); BayLauncher picks up a saved change by
itself; a mistake makes the file unreadable and BayLauncher keeps its previous settings (log: "Reload ... failed"). If
BayLauncher starts with a broken file it runs with empty settings (Part 8). Comments in the file are lost the next time
BayLauncher saves it.

## Free, for everyone

BayLauncher is free for everyone, with every feature, in one download. There is no paid version, no Unlock, no
license key and no edition to choose. The BA Custom Products backgrounds carry the BA logo or website; the person's own
pictures carry no BA branding. Anyone who wants to say thanks can buy Bruce a coffee
(https://www.bacustomproducts.com/coffee); it unlocks nothing (assistant: mention it only when asked).

## Trademarks and license

BayLauncher is free to use. It is proprietary software, © 2026 BA Custom Products LLC, all rights reserved. The license
agreement comes with the setup. GSPro, TruGolf, E6, ProTee, ProTee Labs and the launch monitor names in this file are
trademarks of their owners; BayLauncher is not affiliated with, endorsed by or sponsored by them. It only starts, reads
and closes the programs you set up; it does not change them.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
