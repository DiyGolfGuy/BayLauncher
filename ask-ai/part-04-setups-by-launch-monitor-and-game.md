BA BayLauncher manual for AI assistants, part 4 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 4: Setups by launch monitor and game

## The pattern that works for every setup

Whatever the launch monitor and the game, a working golf card is built the same way:

1. **Programs to open:** what you start by hand today, in order. Usually the launch monitor's own PC software (if it
   has one and you start it yourself), then the game. **Watch me start it** finds them.
2. **Clicks to get in:** the clicks from the game's first screen to the range or the menu guests should start on.
   **Watch me start it** records them; for GSPro there are **Ready-made clicks**.
3. **A check** (Wait for the launch monitor): wait until the launch monitor's window says it is connected, before the
   first click in the game. Pick yours under **I have...**, or **Set up a check...** for any program.
4. **Programs to close:** the launch monitor software, any connector, the game, any launcher. Not firmware updaters,
   configuration tools, crash reporters or game stores.
5. **Try this card**, then **Save card**.

What BayLauncher cannot do for any launch monitor: switch it on, pair it, calibrate it, sign in to its account, or fix
its connection. Those are done the maker's way, once, before building the card. The check only waits for the words
the software shows.

## The ready-made launch monitor checks

These are the choices in the **I have...** list (the box **Wait for the launch monitor** on the clicks page, and in the
check editor). Every one starts with: give up after 120 seconds once its window shows, 2 reads in a row must agree,
start the card again 1 time, then stop and leave the programs open. All of these can be changed (Part 5, "The check
editor"). "GSPconnect" is the program name of GSPro's own connector program, which GSPro starts by itself; it shows a
different window for each launch monitor.

| Choice in the list | Window it reads | Goes on when it says | Keeps waiting while it says |
|---|---|---|---|
| ProTee VX (GSPro's ProTee United VX connector) | GSPconnect, title "ProTee United VX" | Connected | Waiting for LM to connect, Connecting, Disconnected |
| Rapsodo MLM2PRO (GSPro Connect) | GSPconnect, title with "Rapsodo" | Device ready for shot, Ready | Initializing, Not Ready |
| Garmin Approach R10 (GSPro Connect) | GSPconnect, title with "Garmin" | Ready | Not Ready |
| FlightScope Mevo+ / Mevo Gen2 / X3 (GSPro Connect) | GSPconnect, title with "Flightscope" | Ready | Not Ready |
| Foresight GCQuad / GC3 / GCHawk / QuadMAX / Falcon, Bushnell Launch Pro (GSPro Connect) | GSPconnect, title with "Foresight" | Ready | Not Ready |
| ProTee VX (ProTee Labs says Ready for shot) | ProTee Labs, any window | READY FOR SHOT, FINDING BALL | Processing |
| Uneekor EYE XO / QED / EYE MINI (GSPro's Uneekor Connect) | GSPconnect, title with "Uneekor Connect" | Connected | Waiting for, Connecting, Disconnected |
| Square Golf / Omni (GSPro Connect) | GSPconnect, title with "Square" | Device ready for shot, Ready | Initializing, Not Ready |
| SkyTrak / other launch monitor through GSPro's Open API (APIv1 Connect) | GSPconnect, title with "APIv1 Connect" | Connected | Waiting for LM to connect, Connecting, Disconnected |

More about each:

- **Words that never count** (**Never read these**): Rapsodo "Before connecting"; Garmin "Ready for Shot"; Foresight
  "Connected Devices"; Square "placement to be ready". These are texts always on that window that would fool the check.
- **Give up at once** words: only the ProTee Labs check has them: "Connection Troubleshooting", "VX CONNECTION FAILED",
  "Connection Failed to GSPro".
- **Same row as** (on the screen): for the ProTee United VX, Uneekor Connect and APIv1 Connect windows, a word read off
  the screen counts only on the row with "Clear Settings" and "Launch Advanced", the way VX Smart Start-up reads it.
- **Bring forward:** only the ProTee Labs check brings its window forward to read it (ProTee Labs draws its own text);
  when the check ends, the window that was in front before (the game) is put back in front.
- **Where it goes:** a check on GSPro's connector goes before the first click in GSPro's main window, that is after
  Play! on GSPro's Configuration window (older GSPro opens the connector only after Play!). Any other check goes
  before the first click. **▲ Earlier** and **▼ Later** move it.
- The editor shows where each choice's words come from: the ProTee VX words from VX Smart Start-up 2.3.0 (BA Custom
  Products); most of the GSPro Connect ones from the pictures in GSPro's own setup guides; the ProTee Labs failure words also
  from ProTee's help pages.

**Always check the words on your own PC:** start the launch monitor software, get it connected, then in the check:
**Read this window now**. It lists the words BayLauncher can read in that window and says whether the check would go
on. If your window shows other words, type yours.

## ProTee VX with GSPro and ProTee AutoStart (VX Smart Start-up)

ProTee AutoStart (also called VX Smart Start-up) is a free BA Custom Products tool that opens ProTee Labs, which opens
GSPro, and clicks through to the range by itself:
https://github.com/DiyGolfGuy/Protee-VX-Gspro-Smart-Start-up.

Before you start:

- GSPro opens normally from ProTee Labs on this PC, and the VX connects.
- ProTee AutoStart is installed. Turn off its own "start with Windows" option, and in Task Manager > **Startup apps**
  disable it, so it only runs when the card starts it.
- Neither ProTee Labs nor GSPro is set to "Run this program as an administrator" (right-click the program >
  Properties > Compatibility).

The card (the quickest way, the ready-made setup):

1. Settings > **Cards** > **Add card**. Name (for example GSPro) and picture, **Next**.
2. On **Programs to open**, open **Ready-made setups**, choose **GSPro with ProTee AutoStart**, **Use this setup...**,
   and pick **ProTee AutoStart's program** (not GSPro itself; the window says "Choose ProTee AutoStart (not GSPro
   itself)").
3. The setup fills in: one program, ProTee AutoStart, with start-up options `/run` (skips AutoStart's 5-second
   countdown), waiting for `GSPro`, up to 660 seconds (AutoStart gives up after 600 seconds; this allows a minute
   more); **A program that finishes the start by itself: Yes: ProTeeAutoStart**; close list `GSPro`, `GSPconnect`,
   `ProTee Labs` and AutoStart. Do not add ProTee Labs or GSPro as programs to open: AutoStart opens them.
4. **Clicks to get in:** none needed; AutoStart clicks through GSPro. A check is not needed either with AutoStart
   2.3.0 or later: it waits for the ProTee United VX window to say Connected itself. The page says so too: "This card
   starts GSPro with ProTee: choose ProTee VX above to wait for Connected, the way VX Smart Start-up does. This card's
   ProTeeAutoStart already does that wait itself, so a check here is only needed without it."
5. **Programs to close:** leave GSPro, GSPconnect, ProTee Labs and AutoStart ticked. **Learn by opening this card...**
   shows anything else this bay starts. No single program is marked to end the game, so closing GSPro, ProTee Labs or
   the connector ends it.
6. **Try this card...**: "Opening GSPro", then GSPro on the range. Check the VX is connected and a shot reads. End
   with the back-to-games button; check that GSPro, the connector, ProTee Labs and AutoStart all close. Start it again.
7. **Save card**.

A working close list looks like: `GSPro, GSPconnect, ProTee Labs, ProTeeAutoStart`. If AutoStart runs as an
AutoHotkey script rather than a program file, it shows as AutoHotkey (for example `AutoHotkey64`) instead; the
ready-made setup takes only a program file, so build that card with **Watch me start it**.

**Why "A program that finishes the start by itself" matters here.** From version 2.3.0, AutoStart waits for the ProTee
United VX window to say Connected; if it does not within two minutes it closes GSPro, the connector and ProTee Labs and
starts ProTee Labs again. Normally a card program closing ends the card. With **Yes: ProTeeAutoStart** chosen, while
AutoStart is still working (at most 30 minutes) a program it closes and opens again does not end the game; once
AutoStart has finished, closing GSPro ends the game as usual. The ready-made setup, the first-time setup and **Watch me
start it** choose it for you. A card made with an older BayLauncher may not have it: open the card (**Edit with
guide...**), page 2, and check it. (On BayLauncher older than 1.0.10, untick AutoStart's own "Wait for Connected"
instead.)

`GSPconnect` has the window title "ProTee United VX". If it stays open after GSPro, ProTee Labs can think GSPro is still
running on the next start: keep it on the close list.

## ProTee VX with GSPro, without AutoStart

1. Close GSPro, the connector and ProTee Labs. **Add card** > name > **Watch me start it...**.
2. Start ProTee Labs the way you do, let it open GSPro, click through GSPro (Play! if the Configuration window shows,
   PRACTICE, the range) and press **Ready: guests could play now**.
3. Page 2 should list ProTee Labs (it starts GSPro). Leave **A program that finishes the start by itself** at **No**.
4. Page 3: either keep your recorded clicks, or replace them with **Ready-made clicks** > **GSPro: to the practice
   range (from VX Smart Start-up)**. Then under **Wait for the launch monitor** choose **ProTee VX (GSPro's ProTee
   United VX connector)** > **Add this check**: it goes after Play! and before the first click in GSPro's menu.
   Optionally also **ProTee VX (ProTee Labs says Ready for shot)**.
5. Optional: under **Notices to click away**, add `TRY CONNECTION` if you want that ProTee button pressed when it shows.
6. Page 4: ProTee Labs, GSPro and GSPconnect ticked. **Try this card...**, **Save card**.

## GSPro with Garmin R10, Rapsodo MLM2PRO, FlightScope, Foresight / Bushnell, Uneekor, Square or SkyTrak

GSPro starts its own connector program (GSPconnect) with a window for your launch monitor. The card:

1. Do the launch monitor's own setup first, the maker's and GSPro's way, until a shot reads in GSPro when started by
   hand. Notes from the ready-made checks:
   - **Rapsodo MLM2PRO:** authenticate GSPro in the Rapsodo phone app first (Play > 3rd Party Apps): no program on the
     PC can do that.
   - **Garmin:** for an R50, GSPro's guide picture shows "Sent handshake" and a grey "Place Ball" box instead: read
     the window now (**Read this window now**) and add the word yours shows when it is linked.
   - **FlightScope:** GSPro's guide says to press Connect in that window each time unless **Auto connect on start** is
     ticked in its Settings: tick it, or add a click on Connect before the check.
   - **Foresight / Bushnell:** in that window's Connection Manager, tick **Auto Connect On Startup**, or nobody
     presses Connect on an unattended bay. If yours stays Not Ready until a ball is down: in **Change this check...**
     put `Connected` (the Connection Manager's status) under **Go on when it says** instead of `Ready`, and delete `Not
     Ready` from **Keep waiting while it says** (keep-waiting words win over ready words); then **Read this window now**.
   - **Uneekor:** start Uneekor Launcher first with Third-party Connector ticked (Uneekor's help). Put Uneekor's
     launcher on the card before GSPro if you start it by hand today.
   - **SkyTrak and other Open API monitors:** the red Not Ready box in the APIv1 Connect window stays red until a ball
     is down, so it is not a keep-waiting word there. Other launch monitors use the same kind of window under their own
     title (for example Nova By Open Launch, VTrack): change the title words in the check to yours.
2. Close everything. **Add card** > name > **Watch me start it...**. Start the launch monitor's PC software if you start
   it yourself, then GSPro; click through to the range; **Ready: guests could play now**.
3. Page 2: the programs in order (the launch monitor's software, if any, then GSPro).
4. Page 3: when every recorded click is in GSPro's own menus (Play!, PRACTICE, the range), use **Ready-made clicks** >
   **GSPro: to the practice range** (recommended; it works with any launch monitor). **But if a click is made in the
   launch monitor's connector window** (for example **Connect** for FlightScope or Foresight, when its auto-connect is
   not ticked), keep your recorded clicks: the ready-made clicks replace every click, so that one would be lost and the
   check would wait for a launch monitor nobody connected. Better still, tick the connector's auto-connect (step 1) so
   no click on Connect is needed. Under **Wait for the launch monitor**, choose yours and **Add this check**.
   Then **Change this check...** > **Read this window now** with the launch monitor connected, to see the words on
   your PC (start GSPro by hand for that; it opens GSPconnect). Then close GSPro and GSPconnect again before trying
   the card (Part 3, stage 7, step 3).
5. Page 4: GSPro, GSPconnect and the launch monitor's own software ticked.
6. **Try this card...**, check a shot reads, end it, start it again, **Save card**.

## TruGolf Multisport (E6 Product Launcher)

For TruGolf's E6 Product Launcher, where each sport is its own program. Leaving a sport (Exit Game) should go back to
the launcher's menu; only closing the launcher should bring the cards back.

The easiest way is the first-time setup's **TruGolf Multisport** choice: it finds the launcher and every sport in the
launcher's Products folder and TruGolf's separately installed E6 games, and makes the card. To make the card in the
builder:

1. Settings > **Cards** > **Add card**. Name (for example SPORTS), picture, **Next**.
2. **Ready-made setups** > **TruGolf Multisport / E6 Product Launcher** > **Use this setup...** > pick `E6 Product
   Launcher.exe` (normally in `C:\Program Files\E6 Product Launcher`). The card opens the launcher and waits for its
   window up to 120 seconds. Start only the launcher; guests choose a sport from its menu.
3. Page 3: no clicks are needed for the launcher menu.
4. Page 4: the launcher is ticked under **Closes with the card** and **Ends the game**, and the setup has already ticked
   every sport it found in `C:\Program Files\E6 Product Launcher\Products` and in TruGolf's separately installed games
   under `C:\Program Files\TruGolf` (for example the shooting games); its message says how many: "Setup added to the
   draft. 9 sport program(s) found in the launcher's Products folder and TruGolf's games close with the card; only the
   launcher ends the game. Check them on the Closing page." (the number is this PC's). Untick any you do not
   offer. A sport that is missing: **Find programs in a folder...** on its folder (suggestions come in unticked). Leave
   **Ends the game** ticked for **E6 Product Launcher only**.
5. Saving the card makes **Seconds a program gets to close before it is forced** (Settings > **General**) at least
   30 for all cards. The sport closes first and the launcher last, so the launcher has time to finish its normal
   shutdown. TruGolf keeps its licence on this PC; avoid forcing the launcher closed early.
6. **Try this card...**: start a sport and use its **Exit Game**: the launcher's menu should stay. Close the launcher:
   the test ends. Start again, start a sport, press the back-to-games button: the sport closes, then the launcher.
   Start once more to check TruGolf's activation is still fine. **Save card**.

Finding a sport's program name by hand: open File Explorer at `C:\Program Files\E6 Product Launcher\Products`. Each
sport has its own folder; the sport's program is the file of type "Application" (skip `UnityCrashHandler64` and any
set-up or configuration tool). Its name without ".exe" goes on the close list.

Never add: `CefSharp.BrowserSubprocess` (the launcher's built-in browser, which keeps you signed in; it closes with the
launcher), `UnityCrashHandler64`, `FirmwareUpdater` (closing it during an update can harm the device), set-up or
configuration tools, or anything from TruFlight utilities.

An example close list from a working bay: `E6 Product Launcher, E6MultiSport, MultiSport, Quarterbacks, Cornhole,
Field Goal Frenzy, Hoops, Inside Heat, WildWest, Wilderness Hunter`.

A sport going straight back to the cards usually means the sport was marked **Ends the game**, or the launcher was
not. If TruGolf's licence needs recovery, follow TruGolf's own unbind and activation steps (the licence is a token on
the PC).

## TruGolf E6 Connect, Awesome Golf and other golf games

There are no ready-made setups for these. Every one works the same way:

1. Make sure the game and the launch monitor work when started by hand on this PC.
2. **Add card** > name > **Watch me start it...**. Start what you start today, in order; click through to the screen
   guests should start on; **Ready: guests could play now**.
3. Page 2: check the order and the wait of each program.
4. Page 3: check the clicks. If the launch monitor's software shows a connected or ready word, add a check with **Set
   up a check...**: pick that program's window (**Pick an open window...**), press **Read this window now** while it is
   connected, and type the word that means ready under **Go on when it says**. If a ready-made check fits (the GSPro
   Connect ones only fit GSPro), use it.
5. Page 4: tick the game, its launcher and the launch monitor software; leave helpers unticked.
6. **Try this card...** twice, **Save card**.

A launcher with several games works like Multisport: only the launcher **Ends the game** (**Advanced: let only one
program end the game...** on page 4).

## A game on Steam or another game store

Start it the way you do today (often a desktop shortcut). **Watch me start it** sees the store hand the start to the
game. Game stores (Steam, Epic) are listed unticked on the closing page and are normally left open. Try the card twice:
the store may show its own window or update first.

## Non-golf cards

Anything you can start by hand can be a card: a sports game, a movie app, another program. Each card is built the
same way. For a web page, use the card's **Website panel (Preview)** extra (Part 3, stage 9b), not a browser as the
card's own program: a browser on a card closes every window of that browser when the game ends, and is not started at
all while that browser is already open (it is taken over instead). Microsoft Edge is never closed by BayLauncher.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
