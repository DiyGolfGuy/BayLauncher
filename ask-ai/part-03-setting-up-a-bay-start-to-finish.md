BA BayLauncher manual for AI assistants, part 3 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 3: Setting up a bay, start to finish

This is the whole setup, in the order to do it. Assistant: take the person through it stage by stage. Each stage
says what to do, what they should see, and a **Checkpoint** to confirm before going on. Skip stages that do not
apply (for example stage 9b, extra apps, is optional). Plan about 30 to 60 minutes for a first bay.

## Stage 0: Before you start

Go through this list with the person. Each point saves trouble later. Skip the points the first questions (Part 1)
already answered.

1. **The PC:** Windows 11, 64-bit (Windows 10 64-bit, version 22H2, may work). Windows Settings > **System** > **About** shows
   "64-bit operating system" (Part 2, "Windows basics": Windows Settings is not BayLauncher's Settings). A screen of at least 1280 x 720.
2. **An administrator account** to install with (the account that installs programs on that PC; Part 2, "Windows
   basics", shows how to check). Day to day nothing runs as administrator.
3. **The games and the launch monitor software are installed and work by hand.** Start the whole thing once by hand
   the way guests will use it, all the way to hitting a shot. BayLauncher can only start what already works. Note
   the order: what do you open first, what do you click, where do you end up.
4. **Updates done:** run any pending updates of the game and the launch monitor software by hand now, so they do not
   pop up during the setup.
5. **Nothing "as administrator":** if a golf program is set to "Run this program as an administrator" (right-click
   its shortcut > **Properties** > **Compatibility**), untick it. BayLauncher cannot start, click or close a program
   that runs as administrator. (If the program then refuses to work, ask that program's maker; do not run BayLauncher
   as administrator instead.)
6. **Programs that start by themselves with Windows:** a golf program that starts with Windows (in its own settings,
   or in Task Manager > **Startup apps** > select it > **Disable**) should be switched off there, so it only opens
   when the card starts it. For ProTee AutoStart: turn off its own "start with Windows" option too, and disable it in
   **Startup apps** if it is listed there.
7. **Which Windows account will the bay use?** On a business bay, often one account used only for the bay. At home,
   the account you use every day works too, but then that account starts into the cards (your own work is one PIN
   away). Some owners make a separate Windows account for the bay; that is done in Windows Settings > Accounts, and
   then the games may need to be signed in to on that account too.
8. **Screens:** know which screen is the projector or main screen.
9. **The button that ends a game:** a keyboard within reach of staff, or a BA control box (or any button box that
   sends a key combination).
10. **A printer** (or a phone photo) for the "Back to the desktop" sheet.
11. **A USB stick** for the backup at the end (optional, recommended).

**Checkpoint:** the game and the launch monitor work when started by hand on this PC.

## Stage 1: Download

1. On the bay PC, open the official download link:
   https://github.com/DiyGolfGuy/BayLauncher/releases/latest/download/BayLauncher-Setup.exe
   (or the download button on https://www.bacustomproducts.com/p/baylauncher). It is always the newest version.
2. The file is `BayLauncher-Setup.exe`, about 110 MB. The Releases page
   (https://github.com/DiyGolfGuy/BayLauncher/releases) lists the same file as `BayLauncher-Setup-<version>.exe`
   with its SHA-256 checksum.
3. If the browser holds the download back (a note such as "isn't commonly downloaded"): open the browser's downloads
   list and choose to keep the file. In Microsoft Edge: the three dots next to the file > **Keep**, then **Show
   more** > **Keep anyway**. The words differ a little between browsers.

Optional, to be sure the file is the one BA Custom Products published (**Check your download**):

1. Right-click the Start button and choose **Terminal** (on some PCs: **Windows PowerShell**).
2. Type `Get-FileHash` and a space, drag the downloaded file onto that window, and press Enter.
3. Compare the long code under **Hash** with the SHA-256 on the Releases page for that version. Capital and small
   letters do not matter. The same: the file is the published one. Different: do not run it; download it again
   from the official link.

**Checkpoint:** `BayLauncher-Setup.exe` is in the Downloads folder.

## Stage 2: Install

1. Double-click `BayLauncher-Setup.exe`.
2. **If Windows warns.** BayLauncher is not digitally signed yet (a signature is a paid certificate that tells
   Windows who made a file), so Windows does not know it and shows the publisher as unknown. That is normal for a
   small maker, and it can come back with each new version.
   - **"Windows protected your PC"** (a blue window): choose **More info**, then **Run anyway**. Only for the file
     from the official link.
   - **A message that names Smart App Control, with no Run anyway:** Smart App Control is a Windows 11 protection,
     on mostly on newer PCs. While it is on, Windows does not run an unsigned program that Microsoft's service does
     not know yet, and it has no way to allow just one program; it can block the setup and BayLauncher itself. On
     such a PC BayLauncher runs only if the owner chooses to turn Smart App Control off: Start, type **Smart App
     Control** and open it (or Windows Settings > Privacy & security > Windows Security > App & browser control > **Smart
     App Control settings**), choose **Off**, confirm, and run the setup again. Know first: off means off for every
     program on the PC; Microsoft Defender and the "Windows protected your PC" check stay on; Microsoft says recent
     Windows 11 updates let you turn it back on in the same place, while on a PC without those updates it stays off
     until Windows is reset. It is the owner's decision. To keep it on, do not install BayLauncher on that PC, or ask
     BA Custom Products first.
   - **Another antivirus program blocks or removes the file:** check the download (stage 1), then tell BA Custom
     Products through bacustomproducts.com which antivirus it was and what it said.
3. **Approve the Windows prompt** ("Do you want to allow this app from an unknown publisher to make changes to your
   device?", with `BayLauncher-Setup.exe` and "Publisher: Unknown"; "unknown publisher" because the setup is not
   signed, see step 2): **Yes**. This needs an administrator account.
4. **Warnings the setup may show first** (each asks "Install anyway?", with **No** as the safe default):
   - 32-bit Windows: it stops; BayLauncher cannot be installed there.
   - An ARM processor ("BA BayLauncher is made and tested for Intel and AMD PCs"), Windows Server, a Windows older than
     Windows 10 version 22H2, a main screen smaller than 1280 x 720, or "This Windows account already starts another
     program instead of the desktop" (another kiosk or launcher program; turning BayLauncher on for that account would
     replace it). Read the message; if unsure, choose **No** and ask.
5. **Welcome to BA BayLauncher:** what it does, and "Installing changes nothing about how this PC starts. BayLauncher only
   takes over a Windows account after you choose Start > BA BayLauncher > Turn on BA BayLauncher for this account". **Next**.
6. **Before you install: how to get back to the desktop:** the four ways back (Part 8). Read them. **Next**.
7. **License agreement:** read it, tick that you accept, **Next**.
8. **Install folder:** keep `C:\Program Files\BA Custom Products\BayLauncher`. **Install**.
9. **Installing** ("Please wait while BA BayLauncher <version> is being installed."): a green bar, and under it a box
   that lists each thing the setup does. **Next** stays grey until it is finished. It takes from a few seconds to a
   minute or two. The big file `BayLauncher.exe` takes longest, and the bar can stand still on a line such as
   "Extract: BayLauncher.exe... 80%" while an antivirus program checks the new file: wait. The last line says
   **Completed** and **Next** can be pressed. **Next**.
   - **Three lines that start with "ERROR" at the top of the box are normal, not a failed install.** Before it copies
     the files, the setup closes BayLauncher in case an older version is running (that is how an update replaces the
     program). It asks Windows to close three program names, and when one is not running Windows answers in its own
     blunt way:
     ```
     ERROR: The process "BayLauncher.Watchdog.exe" not found.
     ERROR: The process "BayLauncher.exe" not found.
     ERROR: The process "BAWebPanel.exe" not found.
     ```
     That only means "there was nothing to close". On a first install, or when BayLauncher was not running, all three
     appear every time. Nothing needs doing: let the setup finish. (`BAWebPanel.exe` is BayLauncher's own optional
     website panel.) When an update finds BayLauncher running, the line says "SUCCESS: The process ... has been
     terminated." or "SUCCESS: Sent termination signal to the process ..." instead. On a Windows in another language
     these lines are in that language.
   - The other lines are the setup's record of its work and are normal too: "Output folder: ...", "Extract: ...",
     "Create folder: ...", "Create shortcut: ...", and two lines about `C:\ProgramData\BayLauncher` ("processed file:
     ..." and "Successfully processed 1 files; Failed processing 0 files": that is the folder permission that lets
     every account save settings; "Failed processing 0 files" means none failed).
   - **A box "Error opening file for writing: ..."** with **Abort**, **Retry** and **Ignore**: a BayLauncher file is
     still in use, or an antivirus program is holding or removing it. Close BayLauncher if it is open anywhere (sign
     out any other Windows account that shows the cards), wait a few seconds, and choose **Retry**. Do not choose
     **Ignore**: that file would be left old or missing. If **Retry** keeps failing, choose **Abort**, restart the PC
     and run the setup again. If an antivirus program removed the file, see "Another antivirus program blocks or
     removes the file" above.
   - **If the setup stopped before Completed** (closed, **Abort**, the PC restarted): run it again. It installs over
     what is there and keeps the cards, pictures and staff PIN.
10. **BA BayLauncher is installed:** the page lists what to do next (start **BA BayLauncher in a window**, which opens the
   first-time setup when there is no staff PIN yet; later turn it on for the bay's account) and the ways back to the
   desktop. Leave **Open the 'Back to the desktop' sheet to print** ticked and choose **Finish**. Print the sheet that
   opens (a PDF) and keep it next to the bay PC. The link **BA BayLauncher owner guide and help** opens the BayLauncher
   page on GitHub.

Installing starts nothing and changes no Windows account. It adds the program, a Start menu folder **BA BayLauncher**
and an entry **BA BayLauncher** in Windows Settings > Apps > Installed apps (publisher BA Custom Products LLC). An update
from a version before 1.1.0 removes the old Start menu folder **BayLauncher**, so there is one folder.

**Checkpoint:** the Start menu has the folder **BA BayLauncher**, with its entries (listed in Part 5, "The Start menu
folder"). To find it: open Start and type `BayLauncher`, or Start > **All** > scroll to B (Part 2, "Windows basics").

## Stage 3: The first-time setup

1. Start > **BA BayLauncher** > **BA BayLauncher in a window (setup and testing)** (open Start and type `BayLauncher`
   to find it). The cards open in a normal window
   ("BA BayLauncher (in a window)"), and because there is no staff PIN yet, the window **BA BayLauncher setup** opens over it.
   (On a PC that already has a PIN, the setup does not open by itself: Settings > **Tools** > **Run the first-time
   setup again**.)
2. The setup has 8 pages ("Step 1 of 8" at the bottom left), with **< Back** and **Next >** (Enter presses Next).
   It cannot be closed before a staff PIN is chosen ("Choose a staff PIN first. Without one, anyone could set it at
   the lock button.").

The pages:

1. **Welcome to BA BayLauncher.** What it does and what the setup covers. **Browse help & ideas (optional)** opens the
   help. **Copy the question for an AI assistant** copies the lines for ChatGPT or Claude (with "Walk me through setting
   up BA BayLauncher from the start."). **Next >**.
2. **How to get back to the desktop.** The four ways back (Part 8). "Print this list and keep it next to the bay PC:
   Start > BA BayLauncher > How to get back to the desktop." **Next >**.
3. **Your staff PIN.** "4 to 8 digits. Not one digit over and over (0000) and not a straight run (1234)." Type the
   PIN on the number pad (or the keyboard), press **OK**; "Type the same PIN again, then OK"; **OK**. It says **PIN
   saved.** Refused PINs say why ("Not the same digit over and over: guests guess those first.", "Not a straight run
   like 1234 or 4321: guests guess those first.", "Use 4 to 8 digits."). Write the PIN down somewhere safe, away from
   guests. **Next >**.
4. **Which screen shows the cards?** One choice per screen ("Screen 2: 1920 x 1080", "(main screen)" for the main one).
   **Show each screen's number** shows a big number on every screen for a few seconds. Choose the projector or the
   main TV. On a PC with one screen there is one choice. **Next >**.
5. **The button that ends a game.** The current combo shows (Ctrl+Alt+Home on a new bay). To change it: **Change...**,
   then press the keys together (or the control box button); it shows what it caught. Keep it if unsure. **Next >**.
6. **Your first game card.** Choose how to make it:
   - **Watch me start my game (easiest: any launch monitor, any game)** (recommended): the card builder opens when
     the setup is finished (Part 3, stage 5).
   - **GSPro with ProTee AutoStart:** fill in **Name on the card** and **Program**. The setup looks for AutoStart's
     program by itself (a file with AutoStart in its name, ending in `.exe`, in a folder with ProTee in its name under
     Program Files, the user's programs folder or C:\) and fills in the box when it finds it. If the box stays empty,
     **Next** says "Choose the program with Browse... (that file was not found)": choose **Browse...** and pick it
     (Part 2, "Windows basics", "Finding a program's file": right-click the AutoStart shortcut used today > **Open file
     location**). Pick AutoStart's program, not GSPro. ProTee AutoStart is free from
     github.com/DiyGolfGuy/Protee-VX-Gspro-Smart-Start-up. The card gets **A program that finishes the start by itself:
     ProTeeAutoStart** (Part 4).
   - **TruGolf Multisport (E6 Product Launcher):** finds the launcher and lists every sport it finds under
     **Programs to close at the end of a game**. It also sets "Seconds a program gets to close" to at least 30 for
     all cards.
   - **Another program:** one program file.
   - **Skip: I will add cards later in Settings.**
   **Help me plan my cards** opens the help. **Next >**.
7. **Start the bay into the cards.** How to make the bay's account start into the cards (stage 12 does this later).
   "Until then, BayLauncher runs in a window and the PC starts normally." **Next >**.
8. **All set.** **Finish**. If **Watch me start my game** was chosen, Settings opens straight into the card builder.

**Checkpoint:** the person has their staff PIN, knows the four ways back, and the cards window is open.

## Stage 4: Finding your way around

- **The cards window.** In "BA BayLauncher in a window" the cards show in a normal window in the middle of the screen
  chosen for the cards (usually the projector), and the setup and the card builder open over it: with two screens,
  look there. A window can be dragged by its title bar to the other screen while setting up. On a bay that is turned
  on, the cards fill the chosen screen. Every other screen shows the background picture.
- **Choosing a card:** click a side card to bring it to the middle; click the middle card to start it. The mouse
  wheel and the Left / Right arrow keys move along the cards; Enter or Space starts the selected one. (In the Row and
  Grid layouts one click starts a card.)
- **The lock button:** the faint round padlock in the top-right corner of the cards (in "BA BayLauncher in a window"
  it is inside the window, just under the title bar; the window's own **X** closes BayLauncher instead: start it
  again from the Start menu. The X cannot be used while the card builder is open, so an unsaved card is not lost that
  way). Press it, type the staff PIN, **OK**. The
  staff menu: **Desktop**, **Settings**, **Cancel**. The PIN pad and the menu close by themselves after 30 seconds
  without input. While a card is still starting or closing ("Opening ..." / "Closing ..."), the lock button waits;
  once the game runs it works again (if the game covers the cards screen, end the game first). Ctrl+Alt+Del always
  works.
- **Settings** (window "BA BayLauncher settings") has six tabs: **Cards**, **Look**, **Screens**, **General**,
  **Tools**, **About**. **? Help** (or F1) opens the guide at that tab's chapter. Every result shows in the line at the
  bottom left. Part 5 describes every button.
- **Help** ("BA BayLauncher help & ideas") works without internet: chapters on the left, a search box at the top
  (**Ctrl+F**), and task buttons (**Add a card**, **Apps with a card**, **Arrange windows**, **Test a card**,
  **Desktop help**).

## Stage 5: Make the golf card, the easy way (Watch me start it)

This is the heart of the setup. One card is one whole game: the launch monitor's software, any connector and the
game all go on this card. Plan 10 minutes.

**Before:** close every golf program that is open (the launch monitor software, connectors, the game). BayLauncher
can only see programs that start while it watches. End any running card first.

1. Open the card builder: from the first-time setup's last pages (if **Watch me start my game** was chosen there,
   it opens by itself), or Settings > **Cards** > **Add card**. The window is called "Add a game card". At the top:
   five steps (Name, Programs, Clicks, Closing, Try and save) and "Step 1 of 5 · nothing is saved until you choose
   Save card".
2. **Page 1, Name and picture.** Type the name guests will see (for example Play Golf). Optional: **Choose a
   picture...** (a PNG or JPG), and pick **Show the whole picture** or **Fill the card (crop the edges)**. Choose
   **Next**.
3. **Page 2, Programs to open.** Two boxes: **Watch me start it** (marked Easiest) and **Pick the programs myself**.
   Choose **Watch me start it...**.
4. A message explains the three steps: "BayLauncher will step aside and show your Windows desktop. 1. First close your
   golf programs if any are open, so BayLauncher can see them start. 2. Start everything this game needs, the way you
   always do, and click through until guests could start playing. 3. Press Ready on the small BayLauncher bar. Only the
   programs that start and your left mouse clicks are noted. Nothing is saved until you choose Save card." Choose
   **OK**. BayLauncher's windows step aside and the Windows desktop shows
   (on a bay that starts into the cards, the desktop and taskbar are started for you). A small dark bar with a red
   border appears at the bottom right: **BA BayLauncher is watching**. It first says "Getting your desktop ready...",
   then "Start your game the way you always do...". The bar can be dragged out of the way.
5. Now do exactly what you do every day, at a normal pace:
   - Start the launch monitor's software (if you start it yourself), then the game, or whatever you start first.
   - Click through the game's screens (Play, Practice, the range, a notice) until a guest could start hitting balls.
   - The bar's lower line shows what it has seen so far ("Seen so far: ... · 3 clicks in them").
6. Press **Ready: guests could play now** on the bar. If a full-screen game hides the bar, press the back-to-games
   button (Ctrl+Alt+Home on a new bay) instead: it means Ready too. "Reading what was seen..." shows for a few seconds (up to about 20).
7. BayLauncher's windows come back on page 2, with a green summary: "BayLauncher saw 2 programs to open, 4 programs
   to close with the card and 3 clicks. Check them here and on the next two pages, then try the card." Read the notes
   under it (Part 8 explains each one).
8. BayLauncher asks: "The programs you started are still open: ... Close them now, so you can try the card by itself
   on the last page?" Choose **Yes** (or close them yourself), otherwise the try later finds them already running.
   **Yes** asks them to close, then forces any that are left after the time in Settings > **General** (**Seconds a
   program gets to close before it is forced**, 8 to start; at least 30 when E6 Product Launcher is one of them, so
   TruGolf's launcher can shut down normally).

**Checkpoint:** page 2 lists the programs you start by hand, numbered in order, each with its file location.

What it notes and what it does not:

- It notes programs that start, and left mouse clicks inside them (a double click is noted as a double click). It
  never reads the keyboard. Clicks on the desktop, on the taskbar, in Windows' own programs and in programs that were
  already open are not kept. At most 40 clicks are kept.
- For each click it keeps a small picture of the spot, where in the window it was, and the words on that screen (read
  with the text reader built into Windows): the button's words (such as PRACTICE RANGE) and up to six other words of
  the screen.
- What a program started by itself (a connector, the game behind a launcher) is not put on the open list; it goes on
  the close list.
- **Cancel** on the bar keeps nothing.

If it went wrong: "BayLauncher did not see a program it can start" means the programs were already open, or they run
as administrator. Close them (or untick "Run this program as an administrator" in their Properties > Compatibility)
and choose **Watch me start it...** again (**Watch me start it again...** when the card already lists programs).

## Stage 5, the other way: pick the programs yourself

Use this when Watch me start it is not possible, or to add one program to a card.

1. Page 2: **Pick a program...** (or **+ Add another program...** when programs are already listed). The window
   "Choose a program" opens with two lists and a search box:
   - **Programs on this PC:** every program with a shortcut on the desktop or in the Start menu, with its icon.
     Desktop shortcuts come first. **Search:** narrows the list as you type.
   - **Open right now:** start the program the normal way first, then pick it here by its window title.
   - **Not in the list?** **Browse for it...**, or paste a path into the box and choose **Use this path** (in File
     Explorer: right-click the program > **Copy as path**), or drag a program or a shortcut onto the window.
2. Select it and choose **Use this program** (or double-click it). A shortcut is read for you: the card gets the real
   program file and the options the shortcut starts it with.
3. Add one program for each thing you start yourself today, in that order. Put them in order with **▲** and **▼**.
   Do not add what a program starts by itself.
4. Each added program waits for its own window, up to 60 seconds, before the next one starts. Change that under
   **More options: file, start-up options and waiting** (stage 5c).

## Stage 5b: Check page 2 (Programs to open)

Page 2 now says "When a guest taps this card, BayLauncher opens:" with one numbered box per program: its icon, its
name, its file location, and the buttons **▲** (open earlier), **▼** (open later) and **Remove**.

Check:

1. **The order** is the order you start things by hand (the launch monitor software before the game, usually).
2. **Nothing twice**, and nothing a program starts by itself. (Remove it: its clicks move to the program before it,
   or for the first program to the next one. Removing the only program left deletes all clicks and checks.)
3. **A program that finishes the start by itself** (a fold-out under the list). Only for a program that starts the
   others and closes by itself when it is done, like **ProTee AutoStart (VX Smart Start-up)**. Choose **Yes:
   ProTeeAutoStart** there for an AutoStart card. Watch me start it and the ready-made setup choose it for you when
   ProTee AutoStart is one of the programs (the summary says so); the fold-out opens by itself then. While that program works (at most 30 minutes), a
   program it closes and opens again does not end the game. Everyone else: leave it at **No**.

### Stage 5c: More options for one program (only when needed)

Each program has a fold-out **More options: file, start-up options and waiting**:

- **Program file** and **Change...**: pick another program for this step (this also resets its options and its wait
  name).
- **Start-up options (optional):** extra instructions for the program, such as `/run` for ProTee AutoStart. Leave it
  empty unless the program needs it. Watch me start it and shortcuts fill it in by themselves.
- **Wait until this program shows a window before going on** (ticked normally), with **Program name, or words in its
  window title** and **Wait at most (seconds)**. The card waits for a new window of that name before it starts the
  next program. Use the program name without `.exe`, or words of its window title. If the program is only a small
  starter for the real game, wait for the real game's window instead (for ProTee AutoStart: `GSPro`). The wait only
  looks for a window: it does not know whether the launch monitor is connected (that is what checks are for, stage 7).
  Watch me start it sets the wait to about three times as long as the window took to show, plus 30 seconds (at least
  60, at most 900 seconds). Untick the wait only when the next program can start at once.
- If the window never shows in time, BayLauncher closes what it started and tries the whole start once more. A wrong
  wait therefore takes about twice the time before showing a problem.

### Stage 5d: Ready-made setups (instead of Watch me start it)

Under the list, the fold-out **Ready-made setups (GSPro with ProTee AutoStart, TruGolf Multisport)** fills in one
known combination. Choose one in the list, then **Use this setup...** and pick that program's file in the window that
opens (it does not search for it):

- **GSPro with ProTee AutoStart:** pick ProTee AutoStart's program (not GSPro). Part 4 has the whole card.
- **TruGolf Multisport / E6 Product Launcher:** pick `E6 Product Launcher.exe`. It finds the sports in the launcher's
  Products folder and TruGolf's separately installed games and ticks them to close with the card. Part 4 has the
  whole card.
- **Other program (one program file):** any single program.

Using a setup replaces the draft's programs, closing choices, game-ending choices, start-up clicks **and checks**.
The name, picture and the other settings stay. It asks first when the draft is not empty.

Choose **Next**.

## Stage 6: The clicks to get in (page 3, Clicks to get in)

If the game opens ready to play, this page says "This card has no start-up clicks. That is right for a game that
opens ready to play." Choose **Next** (or add a launch monitor check first, stage 7).

If you clicked through the game while BayLauncher watched, every click is listed here, in the order it is made:

- A picture of the spot with a red ring where it clicks.
- "Click 1 of 3" (or "Step 2 of 4: click" once the card has a check), the program and window it is made in, and (with two or more programs) "Made after program 2
  (GSPro) has opened."
- **Wait before this click:** seconds. For the first click it counts from the moment its program's window shows;
  for the others from the click before.
- The choice of how it waits for its screen:
  - **Then click as soon as the screen's words show (recommended):** waits until the button's words and at least half
    of the other words of that screen are there. A note under it says which words, for example: It waits for
    "PRACTICE RANGE" on the button, and 2 of: CHALLENGES, TOURNAMENTS, ONLINE.
  - **Then click once the screen looks like this picture:** waits until the spot looks like its picture (used where
    there are no words).
  - **Then click, without checking the screen:** goes by the wait alone.
- **Give up after:** more seconds, if the window or its screen never shows.
- **More about this click's words** (fold-out): **Other words that count as this button**, **If the words show more
  than once** (nearest where I clicked, or the lowest one), **Skip this click when the window already says all of
  these**.
- Buttons: **Teach this click again...**, **Remove this click**, **▲ Earlier**, **▼ Later**.

At the top of the list: **For every click: move the mouse to the spot, let it settle for [1] seconds, then click.**

What to check:

1. Every click you meant is there, in order, and nothing extra (a stray click: **Remove this click**).
2. Each click says **Then click as soon as the screen's words show (recommended)** where it can. A click that could not
   read words says so; it then waits for its picture or for a fixed time.
3. A click on a part of the screen with no words and nothing to recognise (plain colour, moving picture) waits a fixed
   time: make its **Wait before this click** long enough for a slow day.

Usually nothing needs changing. Part 5, "Clicks to get in", explains every box. Fixing one click later: **Teach this
click again...** (stage 6b).

### Stage 6a: Ready-made GSPro clicks (no recording)

For GSPro, the box **Ready-made clicks** further down fills in the clicks without recording:

- **GSPro: to the practice range (from VX Smart Start-up):** Play! (only when GSPro shows its Configuration window),
  then PRACTICE, then the practice range tile. At the end GSPro comes to the front, its middle is clicked, the pointer
  is parked and **A** is pressed (A puts the aim back).
- **GSPro: stop at the main menu (from VX Smart Start-up):** Play! when needed, then a check that the main menu shows.
  At the end GSPro comes to the front and the pointer is parked.

They work with any launch monitor: they click only GSPro's own menu. "(from VX Smart Start-up)" only says where the
rules come from (BA Custom Products' start-up tool for ProTee). For a GSPro card without AutoStart they are the
recommended choice over recorded clicks when every recorded click is in GSPro's own menus: they wait for GSPro's
words, not a picture, and need no teaching. They replace all of the card's clicks, so a recorded click in another
window (such as **Connect** in the launch monitor's connector window) would be lost: keep the recorded clicks then.

What they do, step by step (the numbers are the steps of the list, "click 1 of 3" and so on):

| Step | Window | Waits for | Also counts as the button | Skipped when | Gives up after |
|---|---|---|---|---|---|
| 1. Play! | GSPro's "GSPro Configuration" window (older GSPro) | its Windows button **Play!** (or the word Play, with Quit or Graphics on the screen) | - | the window already says PRACTICE and CHALLENGES (newer GSPro opens straight to its menu) | 180 s |
| 2. PRACTICE | GSPro's main menu | PRACTICE (the lowest one on the menu), with CHALLENGES or MATCH on the screen | - | - | 180 s |
| 3. The range tile | GSPro's practice screen | GSPRO PRACTICE (the lowest), with COURSE on the screen | PRACTICE RANGE | - | 120 s |
| ("stop at the main menu" only) 2. A check | GSPro | reads CHALLENGES (the main menu shows); never counts "Configuration" | - | - | 120 s, then goes on anyway |

A skipped step still has its number, so on newer GSPro "click 2 of 3" is PRACTICE and "click 3 of 3" the range tile.
If GSPro renames a button again, add the new words under the click's **More about this click's words** > **Other words
that count as this button**.

Choose one and **Use these clicks** (if the card already has clicks, confirm that they are replaced). They replace
the card's clicks and keep its checks. They have no picture and wait for GSPro's words, so they need Windows' text
reader (an English Windows has it). Leave their choice on **Then click as soon as the screen's words show**: switched to
**Then click, without checking the screen**, the clicks that need the screen's words stop with "Windows cannot read
text on this PC" instead of clicking. A card that starts ProTee AutoStart does not need them: AutoStart
makes these clicks itself.

### Stage 6b: Teach one click again, or add one

- **Teach this click again...** redoes one click: BayLauncher steps aside; get the game to that click's screen (start
  it by hand if needed), click the spot once, and press **Use this click** on the small bar (it becomes clickable once
  the screen's words are read; click again to change your mind). The click keeps its place in the list, its other
  words, pick and skip choices, and takes the new spot, picture and words. Its **Give up after** keeps the longer of
  the two times, and its **Wait before this click** stays as it was (a click that waited by time and now waits for
  words drops to 1 second at most; a click that still cannot read words keeps the longer of its old wait and the new
  one).
- **Add a click...** (or **Add one click...** on an empty page) does the same for a new click at the end.
- Here, unlike Watch me start it, a click in a program that was already open counts.

## Stage 7: Wait for the launch monitor (a check)

A click that comes before the launch monitor is connected leaves guests on the range with nothing reading their
shots. A **check** waits for it. Strongly recommended for every golf card whose launch monitor software shows a
connected or ready status.

1. On page 3, in the box **Wait for the launch monitor**, open the list **I have...** and choose your launch monitor
   (the list and what each choice reads are in Part 4).
2. Choose **Add this check**. A green message says where it went ("Added as step 1 of 4, before the first click: wait
   until ... says ..."). The check appears in the list
   with a green border: "Step 1 of 4: check. Wait until ProTee United VX (GSPconnect) says "Connected"." It goes before
   the first click (for checks on GSPro's connector: after Play! and before the first click in GSPro's menu).
3. To see what BayLauncher reads in that window on your PC: start the launch monitor software and get it to its
   connected / ready state, then **Change this check...** > **Read this window now**. It lists the words it can read
   there and says whether the check "would go on", "would keep waiting" or "would give up at once". If the words
   differ on your PC, change them in the check (Part 5, "The check editor").
   - The game or the launch monitor window may cover BayLauncher's windows (on one screen, or when both are on the
     projector): Alt+Tab or the taskbar brings them back (Part 2, "Windows basics").
   - **Then close those programs again** (the game, its connector, the launch monitor software) before **Try this
     card...**: a card whose programs are already open takes them over instead of starting them, so the try starts
     nothing, checks nothing and clicks nothing. The **Test card** window says so too ("Close other games first;
     matching programs that are already open may be taken over by this card.").
4. For any other program: **Set up a check...** (Part 5).

What a check does when the card starts: the strip says "Getting Play Golf ready: waiting for ... to connect" (or "... to
be ready" when the ready words are not Connected). It reads
the window about once a second (its own labels first, so it may sit behind the game). When it says the ready word two
reads in a row, the clicks go on. If it does not within 2 minutes of the window showing, BayLauncher closes the card's
programs and starts the card again once; if it still does not, it stops and leaves the programs open (staff can change
both, Part 5). "Not connected", "No LM connected" and "Disconnected" never count as connected.

## Stage 8: Notices, updates and the finish (page 3, further down)

These boxes show once the card has at least one click or check.

1. **Notices to click away:** if a game sometimes shows a notice (a "what's new" box, a sign-in reminder), type the
   words on the button that closes it, one per line (for example `Skip` or `Later`). While the card's clicks and
   checks wait, BayLauncher clicks those words whenever one of the card's programs shows them. Up to 12 lines.
2. **Buttons that start an update (optional, one per line):** for example `Download Update`. Clicked the same way, and
   then the step that was waiting gets more time: **After one, wait up to [12] more minutes for the update** (1 to 60).
   If Windows then asks "Do you want to allow this app to make changes?", someone has to choose Yes on the bay: no
   program can.
3. **When the start-up clicks are done** (the finish, after every step was made):
   - **Bring the game (the program of the last click) to the front**
   - **Click the middle of the game window, so it surely has the keyboard** (only where the middle is safe to click,
     such as GSPro's range)
   - **Park the mouse pointer in the game window's bottom-right corner, out of the way**
   - **Then press a key:** **No key**, or a key such as **A** (in GSPro, A puts the aim back after a click on the
     range). The key is only pressed when the game has the keyboard.

   On a new or recorded card all four start off (**No key**). The ready-made GSPro clicks (stage 6a) set them: to the
   range, all three ticks and **A**; stop at the main menu, front and park. For a recorded GSPro card that ends on the
   range, the same as "to the range" works well.

Notices and update buttons need Windows' text reader. Choose **Next**.

## Stage 9: What closes with the card (page 4, Programs to close)

"When the game ends, BayLauncher closes every ticked program, so the next guest starts fresh. If a guest closes one of
them, the whole card closes and the cards come back."

1. The list shows every program seen, with **Closes with the card** ticks. After Watch me start it, each has a grey
   note: its window title, "has a window", or "no window (works in the background)". Programs that look like helpers,
   updaters, game stores (Steam, Epic) or that Windows started by itself are listed **unticked**.
2. Tick every program that belongs to this game: the launch monitor software, the connector, the game, a launcher.
3. Leave unticked: firmware updaters, configuration and maintenance tools, crash reporters (`UnityCrashHandler64`),
   game stores, anything that runs as administrator, and programs that have nothing to do with the game.
4. Missing one? **Add a program that is not listed**: type its name as Task Manager shows it (without `.exe`) and
   **Add name**, or **Browse...** to its file. **Find programs in a folder...** suggests every program in a folder
   (unticked). The fold-out **Find the programs this game starts by itself** (after Watch me: **Missing a program?
   Find more**) has **Learn by opening this card...**, which opens the card and lists what appeared.
5. The line under the list says the rule: "If a guest closes any ticked program that has a window, the game ends:
   BayLauncher closes the rest and the cards come back."
6. Only for a launcher with several games (TruGolf Multisport): **Advanced: let only one program end the game...**
   shows the column **Ends the game**; tick it for the launcher only (Part 4).

Choose **Next**.

## Stage 9a: Try it and save it (page 5, Review and try it)

1. The page says in plain words what the card does: "When a guest taps this card": 1. Opens ..., waits for ...; the
   checks; "Then makes 3 clicks to get past its screens"; and "When the game ends": "BayLauncher closes: ...".
   Read it once: does it match what you expect?
2. Choose **Try this card...**. A window "Test card: Play Golf" opens ("Test opening and closing together"). Choose
   **Start card test**: BayLauncher starts the real programs, makes the checks and clicks, exactly as a guest's tap
   would. Watch the whole start.
3. Check, yourself: the launch monitor is connected, the game is on the right screen, a shot reads.
4. End the game with the back-to-games button and **Yes, end it** (or **Stop test / retry closing** in the test
   window). Every program of the card should close. Read the result in the test window ("No listed programs were
   found" is good).
5. Press **Start card test** again: it must start again without anything left over from the first time.
6. Also try a normal quit: close the game the way a guest would. The rest should close and the test should end.
   **Close** the test window.
7. If anything was wrong: fix it (Part 8), and try again. Then choose **Save card**.

"Trying it does not save the card. Save card keeps it; Cancel leaves your saved cards as they were." After saving,
Settings says "Play Golf saved. Previous settings were backed up; ...".

**Checkpoint:** the card starts, gets to the playable screen, ends with the back-to-games button, and starts again.

Builder keys: **Enter** in a one-line box goes to the next page (or saves on the last). **Esc**, **Cancel** or the
window's X close the builder; when the card was changed it asks "Close without saving?" first. **Back** goes back a page. **F1** opens **Help with this step**.

## Stage 9b (optional): Extra apps, a video or a website with the card

Keep the plain golf card simple. For a card with extras, make a copy: in Settings > **Cards** select the working card
and choose **Duplicate**. The card builder opens at once on the copy (window "Duplicate card"); it is only kept after
**Save card**.

1. On page 1, rename the copy, for example "Golf + Video". On page 2, open **Also open an app or website (optional)**
   and choose **Add app or website…**.
2. The companion editor opens ("Add a companion app", three steps):
   - **Choose what to open:** under **What should this card open?** choose **App or website in my normal browser**
     (a program such as OBS, or a website in the normal browser) or **Website panel (Preview)** (BayLauncher's own
     small website window, which can float above the game). Type an **App name**, and the **Website address
     (https://…)** or the **Program file or website address** (**Browse…** for a program). **Next**.
   - **Screen, size and position:** **Window layout**: for the website panel **Show website above the game
     (floating)** (set for you), **Normal website window** or **Let the panel choose its window**; for an app **Let the
     app choose**, **Saved app window**, **Floating app window** or **Browser picture-in-picture (manual)** (for a
     video in the normal browser: start it, then use the browser's own picture-in-picture button and move the small
     video window yourself; BayLauncher does not place or close it). Choose
     the **Screen**, then the size and place with the corner buttons (**Top left**, **Top right**, **Bottom left**,
     **Bottom right**), the sliders (**Width**, **Height**, **From left**, **From top**) or by dragging the blue "App
     window" box. **Next**.
   - **Opening and closing:** **Open this app** (**After the card opens** or **Before the card's programs**), **When
     this app exits** (**Leave the other apps running** or **End this card and close its selected group**) and **When
     this card ends** (**Keep this app open** or **Ask this app to close normally**). A sentence at the bottom says
     what you chose, for example "Exiting OBS leaves the other apps running. When this card ends, ask OBS to close
     normally." 
3. Choose **Apply to card draft**, then **Try this card...** on page 5, and **Save card**.

Part 5, "Extra apps and the website panel", explains every choice. Up to 8 extras per card.

## Stage 9c: More cards

Make one card per game: a Multisport card, a second golf game, a "Golf + Video" copy. Each card holds everything its
game needs, even if two cards use the same launch monitor software. Put the cards in order on Settings > **Cards**
with **Move up** and **Move down**.

Every further card is made in Settings > **Cards** > **Add card** (the first-time setup makes only the first card):
**Watch me start it** (stage 5) for any game, or, on page 2, **Ready-made setups** (stage 5d) for GSPro with ProTee
AutoStart or TruGolf Multisport. The builder's ready-made setup asks for the program file itself (it does not search,
unlike the first-time setup): for TruGolf pick `E6 Product Launcher.exe`, normally in `C:\Program Files\E6 Product
Launcher`; for AutoStart pick AutoStart's program (Part 2, "Windows basics", "Finding a program's file"). For a bay
with both, a good order: the first-time setup's **GSPro with ProTee AutoStart** (it finds AutoStart by itself), then
**Add card** > **Ready-made setups** > TruGolf Multisport.

## Stage 10: The look and the screens

**The screen for the cards.** Check it on every bay with more than one screen, even if it was chosen in the
first-time setup: in "BA BayLauncher in a window" a wrong choice does not show, and after turning on the cards would
fill the wrong screen.

1. Settings > **Screens**. The list shows every screen Windows knows: number, device name (such as `\\.\DISPLAY2`),
   size, position, whether it is the main one, and what it shows.
2. **Identify all screens** shows a big number on each screen for 4 seconds (with its size and what it shows).
   **Identify selected** does it for one.
3. Select the projector or main TV and choose **Use for the carousel**. "The carousel now uses screen 2 ..." The
   cards move at once.

Screen numbers come from Windows' device names (DISPLAY1, DISPLAY2...), which can differ from the numbers in Windows'
Display settings: trust **Identify**. If the chosen screen is unplugged, the cards go to the main screen.

**The look:**

1. Settings > **Look**. Try options and watch the preview on the right. Nothing changes on the cards until **Use this
   look**.
2. **Layout:** **Carousel (big middle card)**, **Row (all cards the same size)** or **Grid (rows of cards)**.
3. **Card size:** **Small**, **Medium** or **Large**.
4. **Background behind the cards:** one of the ten BA Custom Products backgrounds, **Classic BA Custom Products** (the
   original artwork with its QR code), **Midnight simulator**, **Golden-hour links**, **Mountain valley**, **Green
   contours**, **Night range**, **Dusk hills**, **Ball close-up**, **Yardage book**, **Fairway stripes**; or **My own
   pictures (no BA branding)**; or **Plain dark (no picture)**. A BA background also shows on the other screens that
   have no pictures of their own. For **My own pictures**, choose the pictures in **Screens** (below), then
   **Your pictures behind the cards**: **Picture, darkened**, **Picture, blurred** or **Picture, dark edges**, and
   **Darken the background**. The note under the list says what the choice does.
5. **PIN pad style:** **Classic (rounded keys)**, **Round (phone style)** or **Minimal (just numbers)**.
6. **Highlight colour:** seven colours (green to start); used for the selected card's border, the PIN pad's OK key,
   the loading spinner and the screen numbers.
7. **Show the "click to play" hint** under the cards (on to start).
8. **Use this look**. **Undo** goes back to the look in use.

**Your own pictures** (behind the cards, or sponsors and logos on the other screens), no BA branding:

1. Settings > **Screens**, select the screen.
2. **Choose pictures...** and pick one or more PNG or JPG pictures. Pictures for the screen with the cards become the
   background behind the cards ("The cards now show on your 1 picture(s) (Look: My own pictures).").
3. **Picture shape**: **Whole picture (black bars)** or **Fill the screen (may cut off)**; **Change picture every
   (seconds, 0 = never)** (more than one picture starts at 15 seconds); **Darken (carousel screen)** for the screen with
   the cards. **Save screen**.
4. **Show the Look background here** takes a screen's own pictures away, so it shows the BA background chosen in Look
   (or nothing while Look uses own pictures or plain dark). **Show nothing here** keeps a screen empty.

Pictures fit best at the screen's own size and shape (for a 1920 x 1080 screen, a 1920 x 1080 picture). They are
copied into BayLauncher's own folder, so the original files can be moved afterwards. Export takes them along.

**Card pictures:** Settings > **Cards**, select a card, **Choose picture...** (PNG or JPG), **Picture shape**
(**Whole picture (black bars if needed)** or **Fill the card (edges may be cut off)**), then **Save card**. A
landscape picture (16:10 or 16:9) fits the card best. A card without a picture shows its name on a coloured card.

## Stage 11: The button that ends a game

1. Settings > **General**. **Back-to-games combo** shows the current keys (Ctrl+Alt+Home to start).
2. **Change...**, then press the new keys together, or press the control box button. "... captured. Press Save to use
   it."
3. **Save**. It works from then on.

Rules: it must be a key with Ctrl, Alt, Shift or the Windows key held, or a lone F13 to F24 key (some RF control boxes
send those). A plain key alone is refused, and so is Shift with a letter, digit or punctuation key (typing a capital
letter sends that). If another program already uses the same combination, Windows does not give it to BayLauncher: the
setup, Settings ("Windows did not give BayLauncher ...: another program probably uses it.") and the cards screen at
start say so; choose another one.

On the same tab: **Seconds before "End this game?" closes by itself** (6), **After Desktop: minutes without input
before going back to the games** (10), **Countdown seconds before going back** (60), **Seconds before the PIN pad
closes by itself** (30), **Seconds a program gets to close before it is forced** (8; for all cards; saving a card where
**E6 Product Launcher** is ticked under **Ends the game** raises it to 30 (after Watch me start it, only once you tick
it there, stage 9); keep it at 30 or more on such a bay). Change
them only if you need to; **Save** keeps them, **Undo** goes back.

**Checkpoint:** start a card, press the button: **End this game?** appears; **Yes, end it** closes the game and the
cards come back.

## Stage 12: Make the bay start into the cards (turn it on)

Only when the cards work in the window and the person knows the ways back.

**Checkpoint first:** in the cards window, press the lock button (the faint padlock inside the window, top right; not
the window's **X**), type the staff PIN, **OK**: the staff menu shows **Desktop**, **Settings**, **Cancel**. Choose
**Cancel**. The PIN works. On a PC with more than one screen, Settings > **Screens** > **Identify all screens** has
confirmed the cards screen is the projector or main TV (stage 10).

1. Sign in to the Windows account the bay will use (the one guests' sessions run in).
2. Start > **BA BayLauncher** > **Turn on BA BayLauncher for this account**. A black window lists what it does: it saves the
   account's previous setting, sets BayLauncher as that account's start program, puts a **Restore Windows Desktop**
   shortcut on that account's desktop, and ends with "Done. Sign out and back in for the BayLauncher shell to take
   effect." Press any key to close it. Whatever it says, restarting does the same; on a PC that signs in by itself,
   restart instead of signing out (step 3). It needs no administrator approval and changes only this account.
3. Restart the PC (Start > power button > **Restart**), or sign out and sign back in. On a bay that signs in by
   itself, restart: after a sign-out Windows asks for the account's own password or PIN (the Windows one, never the
   staff PIN). The cards fill the chosen screen; there is no desktop or taskbar.
4. If the account signs in by itself (Windows automatic sign-in), the bay goes straight to the cards after a restart.
   That is a Windows setting, not part of BayLauncher.

To undo it: get to the desktop, run **Restore Windows Desktop**; the next sign-in is the normal desktop.

While it is on: if BayLauncher closes or crashes, it starts again by itself; after three closes within two minutes,
the normal desktop starts instead, until the next sign-in.

**Checkpoint:** after signing in, the cards fill the screen by themselves.

## Stage 13: The full test, as a guest

On the turned-on bay, do a guest's whole visit for every card:

1. Tap the card. "Opening ..." shows, the programs start, the checks wait, the clicks are made, the game is on the
   right screen. Hit a shot: it reads.
2. Press the back-to-games button > **Yes, end it**. "Closing ..." shows; everything closes; the cards come back.
3. Tap the card again: it starts cleanly a second time.
4. Quit the game the way a guest might (its own exit). The rest closes and the cards come back.
5. Staff: lock button > PIN > **Desktop**: the desktop opens. Wait (or leave it 10 minutes): the countdown and the
   cards come back.
6. Ctrl+Alt+Del > Task Manager > **Run new task** > `explorer.exe` > OK: the full desktop and taskbar appear.
   BayLauncher keeps running. To return to the cards: Start > **BA BayLauncher** > **BA BayLauncher in a window (setup
   and testing)** (on a turned-on bay it brings the full-screen cards back), or restart the PC.

**Checkpoint:** every card passes 1 to 4, and staff can reach the desktop two ways.

## Stage 14: Hand it over to staff

1. Print **How to get back to the desktop** (Start > BA BayLauncher; the same sheet the setup offered at the end) and
   keep it next to the PC.
2. Make sure the staff who need it know the PIN, and that guests do not.
3. Show staff: the lock button (top-right corner), the back-to-games button, and where the logs are (Settings >
   **Tools** > **Open the logs folder**).
4. Optional: the owner guide is at Start > BA BayLauncher > **BA BayLauncher owner guide** (PDF) and in Settings > **? Help**.
5. Close Settings before guests use the bay: it does not close by itself.

## Stage 15: Make a backup

1. Settings > **Tools** > **Export settings and pictures...**.
2. Save the file (named like `BayLauncher-<PC name>-<date>.zip`) to a USB stick or a cloud drive.
3. It holds every card, picture, the look, the screens, the General settings and the staff PIN (as a hash, never the
   digits). **Import settings and pictures...** on any PC puts it all back (Part 7).

The bay is set up.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
