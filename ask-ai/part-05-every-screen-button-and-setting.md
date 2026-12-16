BA BayLauncher manual for AI assistants, part 5 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 5: Every screen, button and setting

This part lists what each window shows and what each control does, with its starting value and its limits. Names in
**bold** are exactly as the program shows them.

## The cards screen (what guests see)

- **Cards:** big pictures with the card's name under each. A card without a picture shows its name on a coloured card.
  The selected card has a border in the highlight colour. With no cards: "No games are set up yet."
- **The hint** at the bottom (if on in Look): "Click the middle card to play" (Carousel) or "Click a game to play" (Row,
  Grid).
- **The lock button:** a faint round padlock, top-right corner. For staff.
- **Behind the cards** (Settings > **Look**): a BA Custom Products background (darkened, with a soft spotlight behind
  the cards, and in the bottom-right corner the BA mark for Classic or a small BA Custom Products panel with
  bacustomproducts.com for the others), the person's own pictures (no BA branding), or plain dark.
- **Mouse and keys:** in **Carousel**, a click on a side card brings it to the middle; a click on the middle card starts
  it. In **Row** and **Grid** one click starts a card. Mouse wheel down / Right arrow = next card, wheel up / Left arrow
  = previous (Carousel wraps around from the last card to the first). Up / Down move a row in Grid. **Enter** or
  **Space** starts the selected card. While an overlay is open (PIN pad, a notice, Opening/Closing) clicks on cards do
  nothing.
- **Other screens** show their own pictures (no BA branding); otherwise the BA background chosen in Look (70%
  brightness); or nothing (when Look uses own pictures or plain dark, or after **Show nothing here**). These pictures are
  always behind any window on that screen.

### Opening and Closing

- When a card starts: a dark layer with a spinning ring, **"Opening <card>"** and "Please wait, this can take a minute.
  No need to click again." It stays on the cards screen, behind the game, until the cards come back. While it is up,
  the lock button and clicks on cards do nothing, and the back-to-games button does nothing until the game counts as
  running.
- When a game ends: **"Closing <card>"**, "Please wait."

### Notices

A dark box in the middle of the cards screen with a message and **OK** (OK, Enter, Esc or Space close it). Most close by
themselves after 10 seconds. "Could not finish closing <card>. Use the back-to-games button to try again, or ask staff
for help." stays until OK. The messages are listed in Part 8.

### The PIN pad and the staff menu

- **Lock button** > the PIN pad: title **Staff PIN**, a dot for each digit (up to 8), keys **1-9**, **⌫**, **0**, **OK**,
  and **Cancel**. The keyboard works too: digits, Backspace, Enter = OK, Esc = Cancel.
- Wrong PIN: "Wrong PIN (4 tries left)". After 5 wrong tries: "Too many wrong tries. Try again in 4:59" (a countdown;
  the keys are greyed). Wrong tries add up until a right PIN (also across restarts, for every account on the PC), but
  tries older than an hour are forgotten. **OK** with nothing typed says "Type the PIN first." and uses no try. Start >
  BA BayLauncher > **Reset the staff PIN** clears a lockout.
- Right PIN: the staff menu **Staff** with **Desktop**, **Settings**, **Cancel** (Esc = Cancel).
- The PIN pad and the menu close by themselves after **Seconds before the PIN pad closes by itself** (30) without input.
- While the first-time setup is open, the lock button only brings the setup forward.

### End this game?

Pressing the back-to-games button while a game from a card runs: a dark layer over the cards screen with **End this
game?**, the card's name, **Yes, end it** (red), **No, keep playing**, and "This closes by itself in 6 s".

- **Yes, end it**, or the button a second time: the game ends.
- **No, keep playing**, **Esc**, or the time running out: the question closes and the game comes back to the front.
- If the game ends some other way meanwhile, the question just closes.

### Back to the games countdown

After **Desktop**, when nobody has used the mouse or keyboard for **After Desktop: minutes without input before going
back to the games** (10), the cards screen shows "Back to the games in 60", "Move the mouse or press any key to stay
on the desktop." and "Nothing you have open will be closed." Any input cancels it; at 0 the cards come back (a running
game is put in front of them).

### The strip while a card clicks or checks

A dark bar near the bottom of the screen the next click is on (the cards screen while a check waits; it moves to the
top if a click would land under it). Clicks pass through it and it is left out of screenshots.

- Clicking: "Getting <card> ready: click 2 of 4" / "Please leave the mouse alone for a moment.   Esc stops the clicks."
- Checking: "Getting <card> ready: waiting for ProTee United VX to connect" (or "... to be ready") / "This can take a
  minute.   Esc stops it."
- Starting again after a check gave up: "Starting <card> again" / "It did not get ready in time, so BayLauncher is
  opening it once more. Please wait."
- After a problem (10 seconds): "BayLauncher could not finish getting <card> ready." / "You can carry on with the
  mouse, or ask staff for help." When a check gave up and staff chose **Close everything and show the cards**:
  "BayLauncher could not get <card> ready." / "It closes the game and shows the cards again. Please try again, or ask
  staff for help."
- **Esc** while the strip shows stops the clicks and checks; nothing is closed.

## The recorder bar (Watch me start it and Teach this click again)

A small dark bar with a red border, bottom right, always on top, draggable, never in screenshots.

- First: "Getting your desktop ready..." / "One moment." (on a turned-on bay it starts the Windows desktop and taskbar;
  they stay until the next sign-out).
- Watching: "●  BA BayLauncher is watching" / "Start your game the way you always do: every program it needs, in your
  usual order, and every click, until guests could start playing. Then press Ready." and a live line ("Nothing seen
  yet." / "Seen so far: GSPro, ProTee Labs · 3 clicks in them").
- Teaching one click: "●  Show BayLauncher click 2" / "Get the game to the screen where this click belongs (use the
  taskbar to bring it forward), then click the spot once ... Click again to change it." and "Caught a click in GSPro on
  "PRACTICE"...".
- Buttons: **Ready: guests could play now** (teaching: **Use this click**, which can be pressed once the click's
  words are read) and **Cancel** (keeps nothing).
- "If you cannot see it, your back-to-games button (Ctrl+Alt+Home) also means Ready."

## Settings

Window **BA BayLauncher settings**, tabs **Cards**, **Look**, **Screens**, **General**, **Tools**, **About**. At the bottom:
the result line (left), **? Help** (F1: the guide chapter for this tab) and **Close**. Settings does not close by
itself: close it before leaving the bay to guests.

Most buttons that change cards refuse while a game or a card test runs: "A game or card test is active. End it before
changing or testing cards."

### Cards tab

Left: "Cards, in carousel order" and the list. Under it:

| Button | What it does |
|---|---|
| **Add card** | Opens the card builder ("Add a game card") for a new card. |
| **Duplicate** | Opens the builder on a copy named "<name> copy" (window "Duplicate card"). Nothing changes until **Save card**. |
| **Combine...** | Puts two cards into one (see "Combine cards" below). |
| **Delete** | "Delete the card <name>?" Yes/No. Removes the card, not the game. |
| **Move up** / **Move down** | Changes the order guests see. "Card order saved. Previous settings were backed up." |

Right, for the selected card:

- **Edit with guide...** opens the card in the builder. **Test card...** tests the saved card (see "Test card").
- A summary: "Opens in order: ProTee Labs → GSPro", "Waits for windows: ...", "Closes together: ...", "Ends: when any
  listed program with a window closes." (or "Ends: when any of these close: ...").
- **Name on the card**; **Picture** with **Choose picture...** (PNG or JPG; copied into BayLauncher's own folder at
  once) and **No picture**; **Picture shape**: **Whole picture (black bars if needed)** or **Fill the card (edges may be
  cut off)**; a **Preview**.
- **Advanced launch and close settings** (folded; see below).
- **Save card**: "<name> saved. Previous settings were backed up; Tools > Open data folder shows the backup files." On
  a problem: "Card not saved. <reason> Your edits are still here."
- **Discard edits**: back to the saved card.
- **Undo last save**: undoes the last card save or addition made while this Settings window is open (an added card is
  removed). Not for a delete, a move, a combine, an import or after closing Settings.
- Leaving a card with unsaved edits asks **Unsaved card edits**: "Save your changes to <name> before continuing?"
  **Save**, **Discard** (keeps the saved card), **Cancel** (keeps your edits open).

Every card save, delete, move and combine first copies the settings to
`C:\ProgramData\BayLauncher\backups\config-before-card-<date-time>-<id>.json`; the newest 20 are kept.

#### Advanced launch and close settings

The original editor, for staff who want every detail. The guided builder is easier.

- **Open steps (run in order)**: a table with **Program** (path), **...** (browse; programs, .bat, .cmd or .lnk),
  **Arguments**, **Wait for** ("a program name (no .exe) or words in its window title. The next step starts when it
  appears. Leave it empty to not wait."), **Timeout (s)** (whole seconds; a new row starts at 60). Buttons **Add step**,
  **Remove step**, **Step up**, **Step down** (start-up clicks keep following their own program through these; a
  removed program's clicks follow the program before it).
- **Close list**: program names separated by commas. "When one of them (with a window) closes (or one named below), or
  the combo is used, all of them are closed and the cards come back." **Add from a folder...** adds every program in a
  folder and three levels below it (crash reporters, updaters and setup programs left out). **Learn...** (see "Learn").
- **Game ends when these close**: "Leave empty and any program on the close list ends the game when it closes. For a
  launcher that opens separate games (Multisport), put just the launcher here ... Names must also be on the close list."
- **When the game ends, also close any other program that opened during the game** (off): "For launchers whose games
  have many different program names." Never closes Windows' own programs, Explorer, Task Manager, or anything open
  before the card was clicked. Leave it off unless needed; it must be off for a website panel or a browser extra.
- **Must be closed first**: program names closed (and confirmed gone within 3 seconds) before this card starts, and
  closed again if they start during the game. If they will not close: "Could not close <names> first, so <card> was not
  started."

Names: `.exe` is removed and repeats are dropped. Saving here does not check that program files exist; the guided
builder does.

### The card builder

Window "Add a game card" / "Edit game card: <name>" / "Duplicate card" / "Combine cards: <name>". Five steps (Name,
Programs, Clicks, Closing, Try and save); "Step 2 of 5 · nothing is saved until you choose Save card". **Cancel**
(left; asks "Close without saving?" when the card was changed), **Back**, **Next** (on the last page **Save card**). **Help with
this step (F1)** folds out the guide's text for that page; **Open the full card help** opens the help window. Problems
show in a coloured note above the buttons (red !, blue i, green ✓). **Enter** in a one-line box = Next; **Esc** = Cancel.

#### Page 1: Name and picture

**Name on the card** (required; "Enter a name guests will recognize."; two cards cannot have the same name), **Choose a
picture...** (PNG or JPG; "That picture could not be opened. Choose a PNG or JPG file."), **Remove the picture**, and
**Show the whole picture** / **Fill the card (crop the edges)**.

#### Page 2: Programs to open

- Empty card: **Watch me start it...** (Easiest) and **Pick a program...**.
- With programs: "When a guest taps this card, BayLauncher opens:" one box per program with **▲**, **▼**, **Remove**
  and **More options: file, start-up options and waiting**: **Program file** + **Change...**, **Start-up options
  (optional)**, **Wait until this program shows a window before going on**, **Program name, or words in its window
  title**, **Wait at most (seconds)** (more than 0; no upper limit). "The wait only looks for a window. It does not check
  that the launch monitor is connected."
- **+ Add another program...**, **Watch me start it again...** (replaces the programs, close list and clicks; checks
  stay).
- **A program that finishes the start by itself**: **No** or **Yes: <program>**.
- **Ready-made setups (GSPro with ProTee AutoStart, TruGolf Multisport)**: **Choose a setup**, **GSPro with ProTee
  AutoStart**, **TruGolf Multisport / E6 Product Launcher**, **Other program (one program file)**; **Use this setup...**.
- **Also open an app or website (optional)**: the extras (see "Extra apps").
- Errors on Next: "Program 1: Enter a longest wait greater than 0 seconds.", "A program on a card must be an .exe
  program file. Use Change... to pick it from a list; shortcuts are read for you there.", "That program file is not on
  this PC. Use Change... to pick it again.", "Enter the program name or window-title words to wait for, or untick the
  wait box.", "Add at least one program: choose Watch me start it, or Pick a program."

A program added by hand waits for its own name, up to 60 seconds. Removing a program moves its clicks to the program
before it; removing the last program removes every click and check.

#### Page 3: Clicks to get in

Top: **For every click: move the mouse to the spot, let it settle for [1] seconds, then click.** (0 to 10 seconds).

Each click (in the order they are made): its picture with a red ring, "Click 2 of 4" (or "Step 2 of 5: click" when the
card has checks; "(double click)" for a double click), "In GSPro, window "GSPro"", "Made after program 2 (GSPro) has
opened." and:

| Control | Start value | Limits | What it does |
|---|---|---|---|
| **Wait before this click:** | the time you took, at most 1 s, for a words click; the time you took for a picture click; 1.5 times it (at least 0.5 s) for a click by time; 3 s for a new click with neither | 0 to 600 s | A minimum wait, from the program's window showing (first click) or the click before. |
| The when choice | words if any were read | - | **Then click as soon as the screen's words show (recommended)** / **Then click once the screen looks like this picture** / **Then click, without checking the screen** |
| **Give up after:** | 90 s or more for a words click (from the recording) | 1 to 600 s | "more seconds, if the window or its screen never shows". |
| In the fold-out **More about this click's words** ("(set)" when used): **Other words that count as this button (optional, one per line)** | empty | 8 lines, 60 characters | For a button whose words differ between versions. |
| (fold-out) **If the words show more than once: click the one nearest where I clicked** / **...: click the lowest one** | nearest | - | Which of several matches to click. |
| (fold-out) **Skip this click when the window already says all of these (optional, one per line)** | empty | 8 lines, 60 characters | Skips a click whose screen is already past. |

The note under the choice says what it waits for: "BayLauncher read this screen when you clicked. It waits for
"PRACTICE RANGE" on the button, and 2 of: CHALLENGES, TOURNAMENTS, ONLINE." For a Windows button: "This is the Windows
button "Play!": BayLauncher asks Windows where it is and clicks its middle, whatever the screen's scaling."

Buttons per click: **Teach this click again...**, **Remove this click**, **▲ Earlier**, **▼ Later** (a click cannot be
moved before the program it clicks in has opened: the builder says so; checks can go anywhere). Under the list:
**Add a click...**, **Remove all clicks** (removes every click and check; asks first; the programs stay). An empty page has **Watch me start it...** and **Add one
click...**.

Below: **Wait for the launch monitor** (**I have...** list, **Add this check**, **Set up a check...**), **Ready-made
clicks** (**Choose...**, **Use these clicks**), and, once the card has a click or check, **Notices to click away**
(up to 12 lines), **Buttons that start an update (optional, one per line)** (up to 12) with **After one, wait up to [12]
more minutes for the update** (1 to 60), and **When the start-up clicks are done**: **Bring the game (the program of the
last click) to the front**, **Click the middle of the game window, so it surely has the keyboard ...**, **Park the mouse
pointer in the game window's bottom-right corner, out of the way**, **Then press a key:** (**No key**, A to Z, 0 to 9,
F1 to F12, Space, Enter, Tab, the arrows, Home, End, PageUp, PageDown).

A card has at most 40 steps (clicks and checks together).

Each check in the list (green border): "Step 1 of 4: check", "Wait until ProTee United VX (GSPconnect) says
"Connected".", its other words, "Gives up after 120 s once its window shows (2 reads in a row must agree). Then starts
the card again (up to 1 time), and if it still does not, stops, and leaves the programs open.", and **Change this
check...**, **Remove this check**, **▲ Earlier**, **▼ Later**.

#### The check editor

Window "Add a check" / "Change this check". Nothing is saved until the card is saved.

| Field | Start value | Limits |
|---|---|---|
| **I have** | Choose your launch monitor or program... | the ready-made checks (Part 4), or **Something else: I will type the words**. Choosing one fills in the program and all the words. |
| **Program whose window is read (its name, without .exe)** + **Pick an open window...** | empty | required. The picker lists open windows as "title   (program)". |
| **Only the window whose title contains (optional)** | empty | |
| **Go on when it says (one per line; any one of them is enough)** | | at least 1, up to 8 lines, 60 characters each |
| **Keep waiting while it says (optional, one per line)** | | up to 8 |
| **Give up at once if it says (optional, one per line)** | | up to 8 |
| **Never read these (optional, one per line)** | | up to 8 |
| **When read off the screen, count it only on the same row as (optional, one per line)** | | up to 8 |
| **Bring its window forward to read it, when another window covers it and Windows reports none of its words** | off | |
| **Wait [0] seconds before the first read.** | 0 | 0 to 600 |
| **Give up after [120] seconds, counted from when its window shows.** | 120 | 1 to 600 |
| **It must say so in [2] reads in a row (about one a second)** | 2 | 1 to 5 |
| **Close the card's programs and start the card again [1] time(s) (0 to 3).** | 1 | 0 to 3 (and at most 3 for one card start, all checks together) |
| **And if it still does not:** | **Stop, and leave the programs open for guests (recommended)** | or **Make the next clicks anyway**, **Close everything and show the cards** |

**Read this window now** reads once and says "It says "Connected" (read from its label): the check would go on." (or
"would keep waiting", "would give up at once", "None of the check's words are there now"), then "Words BayLauncher can
read there now: a | b | c" or "BayLauncher could not read any words in that window. If the program shows its status
only as a colour or a picture, a check cannot read it." With no window: "<program> has no open window. Open it and try
again."

**Cancel** (Esc), **Add this check** / **Use these settings**.

#### Page 4: Programs to close

Columns **Program**, **Closes with the card**, and (after **Advanced: let only one program end the game...**, or when
the card already has one) **Ends the game**; **Remove** per row. **Add a program that is not listed**: a name box,
**Browse...**, **Add name** (one name, no commas or folders). **Find programs in a folder...** (suggestions come in
unticked). **Find the programs this game starts by itself** / **Missing a program? Find more**: **Learn by opening
this card...**. The rule line under the list says how the game ends. Helpers and updaters get a tooltip (on the name) "This looks like a
helper or updater. Include it only if it belongs to this card."

Never ticked by themselves: UnityCrashHandler64 / 32, 3DConfigTool, TruFlight2SportsConfig, FirmwareUpdater,
CefSharp.BrowserSubprocess, crashpad_handler, Visual C++ / .NET / DirectX installers, and names starting with Setup,
unins or Uninstall or containing Updater.

#### Page 5: Review and try it

"When a guest taps this card" (what opens, waits, checks, clicks, extras, the finish), "When the game ends"
("BayLauncher closes: ...", how the game ends), **Try this card...** ("Trying it does not save the card."), **Save
card**. Problems that stop a save show in red (for example "There is already a card called Play Golf. Choose another
name.", "The program for step 1 was not found: <path>").

### Combine cards

Settings > **Cards**, select the card that should open first, **Combine...**. Window "Combine cards": "Put two cards
together", a list of the other cards ("Opens: A, then B"), **Combine these two...**. The builder opens with the first
card's programs, then the second's (a program both start is started once), both close lists, each card's clicks with
its own programs, the longer settle time, both cards' notices. **Save card** keeps the first card's name and picture and
removes the second card: "<name> now opens both. The card <second> was removed; the settings from before are in the
backups folder." **Cancel** changes nothing.

### The program picker

Window "Choose a program": **Programs on this PC** (shortcuts on the desktop and in the Start menu; desktop ones first)
and **Open right now** (programs with a window open now), **Search:**, then **Not in the list?**: **Browse for it...**,
a paste box with **Use this path**, or drag a program or shortcut onto the window. **Use this program** (Enter, or
double-click), **Cancel**. Windows' own programs, uninstallers, helpers and updaters are left out.

### Learn

From the advanced editor (**Learn...**) or the builder (**Learn by opening this card...**). Window "Learn programs:
<card>":

1. **1. Start card**: notes what is running, then starts the card normally.
2. Finish the game's prompts. **2. Find new programs**: lists every new program as a tick box ("GSPconnect   (1
   process)"; helpers get " — helper/updater: usually leave out"). New ones start unticked; names already on the
   lists start ticked.
3. **3. Apply selection and stop test**: adds the ticked names to the draft and closes the card normally. **Save card**
   afterwards keeps them.

**Stop test / retry closing**, **Help**, **Close**. "No new unprotected programs were found." means the programs were
already open before Learn started, or the list is complete.

### Test card

Settings > **Cards** > **Test card...** (the saved card) or the builder's **Try this card...** (the draft). Window "Test
card: <card>": **Start card test**, **Stop test / retry closing**, **Retry companion cleanup** (cards with extras),
**Help / desktop recovery**, **Close**. The test uses the real start and close; the back-to-games button works; guests'
clicks on the cards are ignored meanwhile. The result: "The engine returned to cards. No listed programs were found in
the latest check." or "... but these listed programs are still running: <names>." Closing the window while the card
runs asks **Close card test?**: **Yes** (stop it normally, then close), **No** (leave the game running, close only
this window), **Cancel**. A TruGolf card gets at least 30 seconds to close in a test.

### Extra apps (companions) and the website panel

On the builder's page 2: **Also open an app or website (optional) · 1 added**, with **Add app or website…** (up to 8),
and per extra **Edit app and layout…** and **Remove**. The companion editor ("Add a companion app" / "Edit companion:
<name>", "Step 1 of 3 · changes apply to this card's draft only"):

1. **Choose what to open:** **What should this card open?** **App or website in my normal browser** or **Website panel
   (Preview)**; **App name** (up to 100 characters); **Website address (https://…)** or **Program file or website
   address** + **Browse…**. **More options**: **Arguments (program files only)**, **Maximum time to observe an app
   window, in seconds** (15; 1 to 120). One website panel per card.
2. **Screen, size and position:** **Window layout** (website panel: **Let the panel choose its window**, **Normal
   website window**, **Show website above the game (floating)**; app: **Let the app choose**, **Saved app window**,
   **Floating app window**, **Browser picture-in-picture (manual)**), **Screen**, a drawing of the screen with a
   draggable "App window" box, **Width**, **Height**, **From left**, **From top** (percent of the screen), **Top left**,
   **Top right**, **Bottom left**, **Bottom right**. A new layout starts at 30% wide and high, top right; the website
   panel at least 35% wide and 40% high (its smallest size is 480 x 320).
3. **Opening and closing:** **Open this app**: **After the card opens** (after every program, click and check) or
   **Before the card's programs**. **When this app exits**: **Leave the other apps running** or **End this card and
   close its selected group**. **When this card ends**: **Keep this app open** or **Ask this app to close normally**
   (never forced; it waits the close seconds from General). For a browser, a website in the browser or browser
   picture-in-picture, both closing choices are fixed to the first ("It stays open.").

**Apply to card draft** returns to the builder. Rules checked when the card is saved: at most 8 extras, one website
panel; a website panel needs an `https://` address without a user name or password; the card's **also close any other
program** setting must be off for a website panel or a browser extra; a browser cannot also be on the card's game
lists. An extra that breaks a rule stops the whole card from starting until it is fixed.

What happens: extras start once per card start ("After the card opens" = when the game is ready). An app that is
already open is left alone. Messages (for example "OBS: owned window observed; the app chose its placement.") show as
notices on the cards screen and in the log ("Companion: ..."). A website in the normal browser opens only when Windows'
default browser is Edge, Chrome, Firefox, Brave, Opera, Vivaldi, Yandex or Internet Explorer. When staff choose
**Desktop**, floating extras stop floating.

**The website panel window** ("BA BayLauncher — Website panel (Preview)"): **Close**, **Back**, **Reload**, **Copy
link**, **Open in browser**; an address box with **Go** (Ctrl+L selects it); a status line; a permission bar when a
site asks ("... requests ... Allow only if you want this permission." **Allow this time** / **Do not allow**). It opens
only https sites, no popups, downloads, other apps or website dialogs, and Google sign-in is not supported in it (use
**Open in browser**). Each start uses a new private browsing folder. It needs Microsoft WebView2 Runtime (part of
Windows 11); without it the panel says so and offers Microsoft's download page. It closes itself when BayLauncher
closes.

### Look tab

**Layout**, **Card size**, **Background behind the cards** (the ten BA backgrounds, **My own pictures (no BA
branding)**, **Plain dark (no picture)**, with a note saying what the choice does), **Your pictures behind the cards**
(**Picture, darkened** / **Picture, blurred** / **Picture, dark edges**, only for own pictures), **Darken the
background**, **PIN pad style**, **Highlight colour** (Green, Blue, Orange, Red, Gold, Purple, White), **Show the
"click to play" hint**, the preview and a **PIN pad** preview. **Use this look** ("This look is now in use."), **Undo**
("Back to the look in use."). Unsaved choices are dropped when Settings closes.

### Screens tab

The list (**#**, **Device**, **Size**, **Position**, **Primary**, **Shows**: "Carousel over the BA background ...",
"Carousel over your 2 pictures, fill", "Carousel, plain dark", "BA Custom Products background", "Your 3 pictures, whole
picture" or "Nothing"), **Identify all screens**, **Identify selected**, **Use for the carousel** ("Select a screen
first." without a selection), a note ("A screen with its own pictures shows them, with no BA branding. On the other
screens: the BA background chosen in Look, or nothing when Look uses your own pictures or plain dark."), **Choose
pictures...**, **Show the Look background here**, **Show nothing here**, **Picture shape** (**Whole picture (black
bars)** / **Fill the screen (may cut off)**), **Change picture every (seconds, 0 = never)** ("Seconds must be a whole
number (0 or more)."), **Darken (carousel screen)**, **Save screen** ("Screen 2 saved.").

### General tab

| Setting | Start value | Allowed |
|---|---|---|
| **Back-to-games combo** + **Change...** | Ctrl+Alt+Home | a key with Ctrl, Alt, Shift or Win, or a lone F13 to F24 |
| **Seconds before "End this game?" closes by itself** | 6 | 2 to 60 |
| **After Desktop: minutes without input before going back to the games** | 10 | 0.5 to 240 (use a dot for decimals) |
| **Countdown seconds before going back** | 60 | 5 to 600 |
| **Seconds before the PIN pad closes by itself** | 30 | 5 to 600 |
| **Seconds a program gets to close before it is forced** | 8 | 1 to 120, for all cards (saving a card where **E6 Product Launcher** is ticked under **Ends the game** raises it to 30; keep it at 30 or more on such a bay) |

**Save** ("Saved."), **Undo** ("Back to the saved values."). **Staff PIN**: **Change the staff PIN...** (window "Change
the staff PIN": **New PIN (4 to 8 digits)**, **New PIN again**, **Save** / **Cancel**; the old PIN is not asked for).
Out-of-range values say so, for example "Close seconds: use 1 to 120."

### Tools tab

| Button | What it does |
|---|---|
| **Export settings and pictures...** | Saves a zip (`BayLauncher-<PC>-<date>.zip`) with all settings (cards, look, screens, General, the PIN as a hash) and every picture. Not the logs. "Exported to <path>". |
| **Import settings and pictures...** | "Replace this PC's BayLauncher settings with the ones in the zip? The current config.json is backed up first." Yes: when this PC has a PIN it asks "Keep this PC's staff PIN?" (**Yes** keeps it, **No** uses the imported one, **Cancel** stops); then the zip's settings and pictures replace this PC's; the old settings are kept as `config.backup-<date>.json`. "Imported <path>." Not while a game runs. |
| **Open config.json in Notepad** | Opens the settings file. Saved changes are picked up by themselves. Only for staff who know what they change (Part 10). |
| **Reload config.json now** | Reads the settings file again. "Saved settings reloaded." A broken file: "config.json could not be read (...). Still using the previous settings." |
| **Open the BayLauncher data folder** | `C:\ProgramData\BayLauncher` (backups, pictures, logs). |
| **Open the logs folder** | `C:\ProgramData\BayLauncher\logs`. |
| **Run the first-time setup again** | Not while a game or test runs. The PIN page can keep the PIN ("A PIN is already set. Press Next to keep it, or type a new one."). |

### About tab

"BA BayLauncher", "Version 1.1.0", **Free, with everything** ("BA BayLauncher is free for everyone, with every feature:
the BA Custom Products backgrounds, or your own background and screen pictures with no BA branding."), the help address
github.com/DiyGolfGuy/BayLauncher, **Ask an AI** (the lines to paste into ChatGPT, Claude or another assistant, with
this version, and **Copy**: "Copied. Paste it into ChatGPT, ..."), and the copyright and trademark line.

## Help

Window "BA BayLauncher help & ideas": the owner guide built into the program (with its pictures), working offline.
"Find a task or browse the guide", a search box with **Clear** (every word you type must be in the same section;
**Ctrl+F** selects it, **Esc** clears it), task buttons **Add a card**, **Apps with a card**, **Arrange windows**,
**Test a card**, **Desktop help**, **Ask an AI (copy the question)** (copies the lines for an AI assistant and shows
the guide's "Ask an AI" section), the chapter list (the first is "Start here"). Links to websites open the normal
browser.

## The Start menu folder "BA BayLauncher"

| Entry | What it does |
|---|---|
| **Turn on BA BayLauncher for this account** | Makes the signed-in account start into the cards from the next sign-in (Part 3, stage 12). |
| **Restore Windows Desktop** | Makes the signed-in account start to the normal desktop from the next sign-in, and starts the desktop now. Safe to run twice. |
| **BA BayLauncher in a window (setup and testing)** | Starts BayLauncher in a normal window. If BayLauncher already runs in this account (a turned-on bay), it brings the full-screen cards back instead. With `SAFE.txt` present it does not open BayLauncher: it starts the normal desktop if needed and says "BA BayLauncher does not start while SAFE.txt is in ..." (delete SAFE.txt to use BayLauncher again). |
| **How to get back to the desktop** | The one-page sheet to print (PDF). |
| **BA BayLauncher owner guide** | The owner guide (PDF). |
| **Reset the staff PIN** | Asks for a new PIN twice and saves it; clears a PIN lockout. No old PIN or administrator needed. "The new staff PIN is saved." The cards use it within about a second (after the game, if one runs). |
| **Uninstall BA BayLauncher** | Removes BayLauncher (Part 7). |

## The setup and the uninstaller

The setup's pages are in Part 3, stage 2. The uninstaller: "This removes BA BayLauncher from this PC. Any Windows account
that started into the BA BayLauncher cards gets the normal desktop at its next sign-in. You will be asked whether to keep
your settings, card pictures and logs." It closes BayLauncher in every signed-in account, makes the account it runs in
start to the normal desktop again (and removes its **Restore Windows Desktop** shortcut), removes the program, the Start
menu folder and the Installed apps entry, and asks "Also delete BA BayLauncher's settings, card pictures and logs?
(C:\ProgramData\BayLauncher) Choose No to keep them for a later reinstall." (**No** is the default.)

Updating (running a newer setup) closes BayLauncher in every signed-in account and does not start it again: sign out
and back in afterwards.

Both the setup and the uninstaller start by closing BayLauncher, and their list of details shows what Windows answered
for each of the three programs (`BayLauncher.Watchdog.exe`, `BayLauncher.exe`, `BAWebPanel.exe`): "SUCCESS: ... has
been terminated" (or "Sent termination signal") when it was running, and "ERROR: The process "..." not found." when it
was not. Both are normal (Part 3, stage 2, step 9). The uninstaller's details also say "This account starts to the
normal Windows desktop again." when it removed this account's turn-on setting.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
