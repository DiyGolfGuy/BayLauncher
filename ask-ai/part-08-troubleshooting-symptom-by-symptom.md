BA BayLauncher manual for AI assistants, part 8 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 8: Troubleshooting, symptom by symptom

Assistant: first ask what the screen shows (exact words, or a photo) and what happened just before. Many answers are
in the log: Settings > **Tools** > **Open the logs folder**, the newest `launcher-<date>.log`. Ask the person to open it
in Notepad, search (Ctrl+F) for the card's name or a word from below, and read you the lines around it. The log never
holds the PIN.

## Stuck, locked out or a black screen

Give these first, in this order. Any one gets back to the normal Windows desktop:

1. **Staff PIN:** the lock button (top-right corner of the cards) > PIN > **Desktop**. (While a card is still starting
   or closing ("Opening ..." / "Closing ..."), the lock button waits: wait until the game is up, or use 2. During a
   game the lock button works if the cards screen can be seen; otherwise end the game with the back-to-games button
   first, or use 2.)
2. **Ctrl+Alt+Del:** press the three keys together, choose **Task Manager** > **Run new task**, type `explorer.exe`,
   press **OK**. The full desktop and taskbar appear. A running game and BayLauncher keep running. (If Task Manager
   opens small, choose **More details** first; **Run new task** is at the top or under **File**.)
3. **Restore Windows Desktop:** after 1 or 2, use the shortcut on the desktop (or Start > BA BayLauncher > Restore Windows
   Desktop). From the next sign-in this account starts to the normal desktop.
4. **SAFE.txt:** make an empty file called `SAFE.txt` in `C:\ProgramData\BayLauncher` (from another account, or after
   2): open File Explorer, type `C:\ProgramData\BayLauncher` in its address bar and press Enter (the folder is hidden
   otherwise), right-click > New > Text Document, and name it `SAFE` (Windows adds .txt; if the name already shows .txt,
   name it `SAFE.txt`; the file must not end up as `SAFE.txt.txt`). Then sign out and back in. Delete it, then sign out and back in, to go back to the cards.

A black screen at sign-in: use 2. If the desktop comes up after **Run new task** > `explorer.exe`, sign out and in
once to see whether the cards come back.
If the screen is black every time, run 3, sign in to the normal desktop, and start "BA BayLauncher in a window" to look at
the log. If even Ctrl+Alt+Del shows nothing: wait a minute and try again; if it still does nothing, restart the PC (hold
the power button) and try 2 at the next sign-in, or sign in to another administrator account and use 4. Then contact BA
Custom Products with the log.

## Forgot the staff PIN, or the PIN pad is locked

- **Forgot it:** get to the desktop with Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`, then Start >
  BA BayLauncher > **Reset the staff PIN**, type a new PIN twice, **Save**. "The new staff PIN is saved." The cards use it
  within seconds.
- **"Too many wrong tries. Try again in 4:59":** 5 wrong PINs lock the pad for 5 minutes. Wait, or use Reset the staff
  PIN (it clears the lockout). Wrong tries add up until the right PIN is entered (also across restarts); tries older
  than an hour are forgotten.
- **"Use 4 to 8 digits." / "Not the same digit over and over" / "Not a straight run like 1234 or 4321"**: choose another
  PIN.
- After an import where staff chose **No** to "Keep this PC's staff PIN?", the PIN is the one from the PC that made
  the export.

## Windows will not install it, or warns

See Part 3, stage 2: "Windows protected your PC" (**More info** > **Run anyway**), Smart App Control (no Run anyway; the
owner's choice to turn it off), the browser holding the download back, another antivirus. Check the download with
`Get-FileHash` (Part 3, stage 1). The setup's own warnings (ARM, Windows Server, old Windows, small screen, another
kiosk program) are explained in Part 3, stage 2.

## The setup shows ERROR lines, stops or stands still

- **"ERROR: The process "BayLauncher.Watchdog.exe" not found."**, the same for `BayLauncher.exe` and `BAWebPanel.exe`,
  at the top of the Installing page: normal. Before copying, the setup closes any running BayLauncher, and "not
  found" is Windows' way of saying nothing was running. It is not a failed install. Wait for the last line,
  **Completed**, then **Next** and **Finish**. Every first install shows these three lines.
- **The bar stands still** (often on "Extract: BayLauncher.exe... nn%", the biggest file): usually an antivirus
  program checking the new file. Wait a few minutes. If nothing moves after about five minutes, restart the PC and run
  the setup again.
- **"Error opening file for writing: ..."** with **Abort**, **Retry**, **Ignore**: a BayLauncher file is in use or held
  by an antivirus program. Close BayLauncher everywhere (sign out other accounts that show the cards), then **Retry**.
  Never **Ignore**. Still failing: **Abort**, restart the PC, run the setup again.
- **The setup was closed or stopped part way:** run it again; it installs over what is there and keeps the cards,
  pictures and staff PIN.
- **The setup does not open at all, or Windows blocks it:** the section above.
- **After Finish, nothing happens:** that is right: installing starts nothing. Next: Start > BA BayLauncher >
  **BA BayLauncher in a window (setup and testing)** (the next section).

## Installed, but no cards appear

- Installing starts nothing. Start > BA BayLauncher > **BA BayLauncher in a window (setup and testing)**.
- That shortcut does nothing: `SAFE.txt` is in `C:\ProgramData\BayLauncher` (delete it), or BayLauncher already runs in
  this account (then the shortcut brings its cards back; look on the screen chosen for the cards).
- The bay should start into the cards but shows the desktop: was **Turn on BA BayLauncher for this account** run in this
  same account, and was it signed out and back in afterwards? Other reasons: `SAFE.txt` is present; staff chose
  **Desktop** (the cards come back after 10 idle minutes or at the next sign-in); BayLauncher closed three times within
  two minutes and the watchdog gave up until the next sign-in (the watchdog log says "3 exits within 2 min: giving up,
  starting explorer"); after an update, sign out and back in once.

## The first-time setup opens again, or "config.json has a mistake"

- The setup opens whenever there is no staff PIN. After a reinstall with **Yes** to deleting the settings, that is
  normal.
- **"config.json has a mistake and could not be read. A copy was kept as config.unreadable-<date>.json."**
  BayLauncher could not read its settings file. It keeps a copy of it (in `C:\ProgramData\BayLauncher`), runs with
  empty settings, and the first-time setup opens. **If you have an export** (a `BayLauncher-<PC>-<date>.zip`): choose a
  PIN in the setup, **Skip** the first card, **Finish**, then lock button > PIN > **Settings** > **Tools** > **Import
  settings and pictures...**. **If you have no export:** choose a PIN and finish the setup (the copy stays safe), and ask
  BA Custom Products to help bring back the cards from the copy or from `C:\ProgramData\BayLauncher\backups`. If the
  file was edited by hand in Notepad, the copy holds that edit: fix it there with BA Custom Products' help.

## The cards are on the wrong screen

Settings > **Screens** > **Identify all screens**, select the right one, **Use for the carousel**. The numbers come
from Windows' device names and can differ from Windows' Display settings. If the chosen screen is off or unplugged when
BayLauncher starts, the cards go to the main screen. After plugging screens differently, check this again.

## A card does not open

| What shows | What it means | What to do |
|---|---|---|
| "<card> is not set up yet." | The card has no programs. | Edit the card, add its programs. |
| "Opening <card>" for a long time, then "<card> didn't start. Please try again." | A program did not start, or the window it waits for never showed. BayLauncher tried twice. | Log: "step 1: 'GSPro' not seen within 60 s" means the **Wait for** name is wrong or the wait too short. Start the game by hand to check it works. Fix the program's **Wait for** (the real game's program name or window words) or **Wait at most (seconds)**. "could not start" means the program file is missing or moved: **Change...** or **Watch me start it again**. |
| "Could not close <names> first, so <card> was not started." | A **Must be closed first** program would not close. | Close it by hand, or take it off that list (advanced settings). A program that runs as administrator cannot be closed. |
| Nothing at all | Another card is starting, running or closing; or a click landed while an overlay was open. | Wait; end the running game first. |
| The card brings back an old window | A program of its close list was already open with a window, so the card took it over as the running game. | Close that program (or its leftover window), and take helpers that stay open (utilities, connectors not needed) off the close list. |
| An error listing extra-app problems | An extra breaks a rule; the whole card does not start. | Edit the card's extra (Part 5, "Extra apps"). |

While "Opening ..." shows (the card is still starting), the lock button and the back-to-games button wait (a press is
not kept for later); Ctrl+Alt+Del > Task Manager always works.

## A second card will not open

Only one card runs at a time. End the running game first. If the person wants two programs (the launch monitor's and
the game) together, they belong on one card: **Combine...** (Part 3, stage 9c).

## What "Watch me start it" said

| Note after recording | What to do |
|---|---|
| "BayLauncher did not see a program it can start." | The programs were already open, or run as administrator. Close them all, watch again. |
| "<program> runs as administrator, so BayLauncher cannot start, click or close it." | Untick "Run this program as an administrator" in its shortcut's Properties > Compatibility (and on the program file), then watch again. |
| "<program> closed before BayLauncher could read where it is installed. Add it by hand with Browse." | Use **+ Add another program...**. |
| "<program> started <other> and closed too fast to read. The card starts <other> itself" | Try the card to check that starting the other one directly works; if not, add the first program by hand. |
| "<program> was started by <parent>, not from the desktop." | Try the card to check it. |
| "Clicks in <program> were not kept, because that program was already open" | Close it, watch again. |
| "n clicks were on a plain or moving part of the screen with no words to read, so they wait a fixed time" | Try the card; make **Wait before this click** longer if one comes too early. |
| "Only the first 40 clicks were kept." | A card has at most 40 steps. |
| "No new program was seen starting." | Close the programs first, watch again. |
| "GSPro's launch monitor connector (GSPconnect) started too." | Add a check (Part 3, stage 7). |

If the bar could not be seen (a full-screen game), the back-to-games button means Ready.

## The start-up clicks stop or miss

Settings > **Cards** > **Edit with guide...** > **Clicks to get in** shows every click with its picture. **Test card...**
says which click stopped and why; the log has the same line, "Start-up click 2/4 not made: <why>", and names the
picture of what BayLauncher saw (`click-not-made-<date-time>.jpg` in the logs folder; the newest ten are kept).

| The reason | What it means | What to do |
|---|---|---|
| "the screen never showed the words this click waits for (1 of 3 found)" or "the screen never showed "PRACTICE"" | The game's screen changed (often after an update) or a notice covered it. The first kind means the button's words were there but too few of the screen's other words ("1 of 3 found": it read 1 of the 3 other screen words it needs, which is half of the recorded ones, rounded up); the second means the button's own words never showed. The log lists the words it did read. | Look at the picture. **Teach this click again...** on that click. A notice: its button words under **Notices to click away**. A button whose words changed: **Other words that count as this button**. |
| "the screen never looked the way it did when the click was recorded" | A picture click: the spot looks different. | **Teach this click again...**; if it has words now, it becomes a words click. |
| "<program> did not show its window" | The game never opened, or its window title changed. | Check the game starts by hand; teach the click again. |
| "another window was in front of <program>" | Something covered the game (a notice, another program). | Find what covers it (the picture shows it); add a notice word, or close that program. |
| "Windows did not accept the click (<program> may run as administrator)" | The game runs as administrator. | Untick "Run this program as an administrator" in its Properties > Compatibility. |
| "it needs the words on its screen, and Windows cannot read text on this PC" | A ready-made GSPro click on a PC without Windows' text reader, or a ready-made click switched to **Then click, without checking the screen**. | Switch it back to **Then click as soon as the screen's words show**; or record the clicks with **Watch me start it** instead. Windows' text reader comes with a Windows display language (an English Windows has it). |
| "someone was moving the mouse" | Someone moved the mouse during the click; BayLauncher waited and tried again. | Nothing; ask guests to leave the mouse alone while the strip shows. |
| A click "skipped: <program> already says ..." / "already showed the screen of click 3" | Not a problem: the game was already past that screen. | Nothing. |

**A click comes too early:** make **Wait before this click** longer for that click, or the settle time at the top of the
page. A words click already waits for its screen; check that it really is set to words.

**A click lands in the wrong place:** **Teach this click again...** and click exactly where it should go. If the words
show more than once on that screen, set **If the words show more than once** to **the lowest one** or teach it again
nearer the right one.

**Which click is "click 2 of 3"?** The steps are numbered in the order of the list on **Clicks to get in** (checks
count too), and a skipped step keeps its number. The log line names the program and the words it waited for. For the
ready-made GSPro clicks, see the table in Part 3, stage 6a. "the screen never showed "GSPRO PRACTICE"" on GSPro: the range
tile has had other words in other GSPro versions (PRACTICE RANGE); add the words the screen shows now under **Other words
that count as this button**, or **Teach this click again...**.

**The clicks work on one day and not another:** a notice that comes now and then: add its button words under
**Notices to click away**. A game update that takes a while: its button under **Buttons that start an update**.

**Esc** stops the clicks; the programs stay open. The strip stops after "Desktop" too.

## The check never goes on, gives up, or the card keeps starting again

- Open the check (**Change this check...**), start the launch monitor software, get it connected, and press **Read this
  window now**. It shows what BayLauncher reads there and what the check would do.
- "<program> has no open window": the program name or the title words are wrong (a connector's title often carries a
  version, such as "GSPro x Garmin R10 v1.4"; keep only the words without the version in **Only the window whose title
  contains**; **Pick an open window...** leaves version numbers out by itself), or
  the window is not open yet at that point (move the check later with **▼ Later**).
- "None of the check's words are there now": type the word your window shows when it is ready.
- The connector window shows a **Connect** button that nobody pressed (FlightScope, Foresight / Bushnell): its
  auto-connect option is off, and the card has no click on Connect (often after **Ready-made clicks** replaced the
  recorded ones). Tick the connector's auto-connect option (Part 4), or make the card again with **Watch me start
  it** and press Connect while it watches; keep those recorded clicks.
- "BayLauncher could not read any words in that window": the status is only a coloured light or a picture (a check
  cannot read it), or the program draws its own text behind another window: tick **Bring its window forward to read
  it**.
- The log line "Start-up check 1/4 gave up: <who> did not say "Connected" within 120 s (it said "Waiting for LM to
  connect")" says what the window said. Check the launch monitor itself (on, charged, paired, in range, the maker's
  app), then try again. Give it more time with **Give up after**.
- **The card starts again by itself:** a check gave up and **Close the card's programs and start the card again** is
  above 0 (1 to start). It never restarts more than 3 times per tap. To stop that, set it to 0.
- A check placed before the program it reads has opened: **▲ Earlier** / **▼ Later**. A check on GSPro's connector
  belongs after Play! (BayLauncher places it there).

## ProTee AutoStart: the card ends when AutoStart restarts GSPro

AutoStart 2.3.0 and later closes GSPro, the connector and ProTee Labs when the VX does not connect within two minutes,
and starts ProTee Labs again. Without **A program that finishes the start by itself: Yes: ProTeeAutoStart**, BayLauncher
takes that as the game ending and shows the cards. Open the card (**Edit with guide...**, page 2) and choose it. The
first-time setup's GSPro choice, the ready-made setup and **Watch me start it** (when it saw AutoStart start the
others) set it; cards made before BayLauncher 1.0.10, or with **Pick the programs myself**, may not have it.
On BayLauncher older than 1.0.10: untick AutoStart's own "Wait for Connected".

## The game ends by itself, or the cards come back during play

- A program of the card closed (a guest closed the launch monitor software, a connector crashed, a launcher closed after
  starting the game). Log: "'<card>': GSPconnect(1234) exited, ending the game". If a program is supposed to close by
  itself after starting the game (a small starter), untick it under **Closes with the card**, or wait for the real game
  instead.
- For a launcher with several games: only the launcher should end the game (**Ends the game** column).
- The launch monitor software restarted itself: see the AutoStart answer above.

## The game does not close at the end, or leftovers stay

- A program is missing from **Closes with the card**: add it (**Learn by opening this card...** finds it), or type its
  name as Task Manager shows it.
- It runs as administrator: BayLauncher cannot close it. Turn that off in its Properties > Compatibility.
- It is protected (Part 6, "Programs never closed").
- The test window's result lists "listed programs are still running": wait a little; increase **Seconds a program gets
  to close before it is forced** for a program that needs time to save.
- "Could not finish closing <card>. Use the back-to-games button to try again, or ask staff for help.": press the button
  again; if it repeats, end the programs from Task Manager and look at the log.

## TruGolf Multisport

- **Exit Game in a sport goes back to the cards:** the sport is marked **Ends the game**, or the launcher is not. Only
  `E6 Product Launcher` should be.
- **A sport stays open after the game:** add it under **Closes with the card**.
- **"The license is not active" after a game:** this can happen when the launcher is closed before it has finished
  closing by itself. **Seconds a program gets to close before it is forced** at least 30. Recover the licence with TruGolf's own unbind and activation steps.

## The back-to-games button does nothing

- It only works while a game from a card is running (not while it is still starting or closing, and not for a program
  started by hand).
- Settings > **General**: **Change...**, press the button, **Save**. If Windows refuses it, the result line says
  "Windows did not give BayLauncher ...: another program probably uses it." (the log: "Could not register back-to-games
  hotkey"): choose another combination.
- A control box: in Settings > **General**, **Change...** and press the box's button. If nothing is captured, the box
  does not send a key combination BayLauncher can use: see the box's own instructions for what it sends.

## The lock button does nothing

It waits while a card is starting or closing ("Opening ..." / "Closing ..."). During a game it works when the cards
screen can be seen (a game on another screen, or minimised); when the game covers it, end the game with the
back-to-games button first, or use Ctrl+Alt+Del. While the first-time setup is open, it only brings the setup forward.
(BayLauncher older than 1.1.0 ignored it for the whole game.)

## The cards come back while staff use the desktop

After **Desktop**, 10 minutes without input bring the countdown and then the cards (nothing is closed). Move the mouse to
stay. Change the minutes in Settings > **General** (up to 240). For a longer break, see Part 7, "Stopping BayLauncher
for a while".

## "Opening ..." shows on the cards screen during the game

The loading screen stays behind the game until the cards come back. If it can be seen, the game is not covering the cards
screen (another screen, or a window that is not full screen). Put the game on the cards screen, or make it full screen
or borderless.

## The cards show over the game, or the game is not in front

First check that the game's own program is ticked under **Closes with the card** (page 4): BayLauncher only keeps the
card's watched programs in front. It moves the cards behind a running game about once a second. If the game opened
under the cards at the start,
use the finish's **Bring the game (the program of the last click) to the front**, or a click inside the game. A game on
a different screen than the cards is not affected by them.

## Settings changes do not show

- Look: **Use this look**. Screens: **Use for the carousel**. General: **Save**. A card: **Save card**.
- Cards cannot be changed while a game or card test runs. Look, Screens and General changes apply at once. A change
  made to the settings file from outside (Notepad, **Reset the staff PIN**, an import) is used once the game has
  ended.

## Extras and the website panel

- "<name>: saved screen unavailable or ambiguous; this optional app was skipped.": the screen it was saved on is not
  there. Edit the extra and choose a screen.
- "<name>: already open or ownership uncertain; its current window was left alone.": the app was already open before
  the card started; close it before tapping the card.
- "...no unique owned window was observed before the timeout": the app opened more than one window, or slowly; raise
  **Maximum time to observe an app window**. Placement and "End this card" need exactly one window.
- The website panel says the WebView2 Runtime is missing: install it from Microsoft's page (the panel's button opens
  it), or use **Open in browser**.
- A site will not sign in or play in the panel: use **Open in browser**. Google sign-in is not supported in the panel.
- A floating panel disappears behind a full-screen game: use the game's windowed or borderless mode. That is a
  setting in the game itself, usually in its display or graphics settings ("Display mode", "Window mode": Fullscreen,
  Borderless or Windowed); BayLauncher does not change it.
- After **Desktop**, floating extras no longer float.

## The PC was updated, or a screen was changed

Check Settings > **Screens** and try every card. After a Windows display language change, check that the clicks still
read words (the log says once if Windows cannot read text).

## BayLauncher closed or restarted by itself

On a turned-on bay the watchdog starts it again. If a game was running, BayLauncher takes it over again ("Resuming in
game"). Three closes within two minutes: the normal desktop starts until the next sign-in. If BayLauncher cannot start
at all, it closes so the watchdog can try again (in a window it says "BA BayLauncher could not start: ..."). After a one-off
error in a button it shows "Something went wrong: ... BayLauncher keeps running." Send the logs to BA Custom Products if
it happens again.

## Reading the log

- Folder: `C:\ProgramData\BayLauncher\logs` (Settings > **Tools** > **Open the logs folder**). One file per day for
  BayLauncher (`launcher-<yyyy-MM-dd>.log`) and one for the watchdog (`watchdog-<yyyy-MM-dd>.log`), kept 30 days.
- Each line: date and time, the account, then INFO, WARN or ERROR and what happened.
- Useful lines: "Launch '<card>'", "'<card>' step 1/2: started ...", "'<card>' step 1: 'GSPro' seen", "Start-up click
  1/3: click in GSPro ...", "Start-up check 1/4: ... going on", "'<card>' is running", "'<card>': ... exited, ending the
  game", "Ending '<card>' (...)", "Killed <program> after the grace period", "Back to the cards",
  "Hotkey Ctrl+Alt+Home pressed", "End-game prompt: end the game (Yes)", "PIN attempt: wrong (2/5)".
- Warnings worth reading: "'<card>' is running but none of its close list (...) is: check the card's close list", "Not
  closing <program>: ..." (a protected program on a list), "Could not register back-to-games hotkey".

## When to contact BA Custom Products

Through https://www.bacustomproducts.com/, with: the BayLauncher version (Settings > **About**), what you did, what the
screen showed (a photo), and if you are happy to share it, that day's log file (it lists program names and window
titles from the PC, never the PIN) and any `click-not-made-...jpg` picture. For a safety concern (something that could
harm a PC or lock someone out), contact BA Custom Products before posting details publicly.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
