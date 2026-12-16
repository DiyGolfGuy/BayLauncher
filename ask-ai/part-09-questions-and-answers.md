BA BayLauncher manual for AI assistants, part 9 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 9: Questions and answers

## About BayLauncher

**What is BayLauncher?** A free program for a golf-simulator PC. Instead of the Windows desktop, guests see big
picture cards. Tapping a card starts everything that game needs; one button ends the game and brings the cards back.
Staff get the normal desktop with a PIN.

**Who makes it?** BA Custom Products LLC (https://www.bacustomproducts.com/), which also makes ProTee AutoStart (VX
Smart Start-up), BA Remapper and the BA control boxes.

**Is it free? What is the catch?** It is free for everyone, with every feature, and there is nothing to buy or
unlock. It comes with ten BA Custom Products backgrounds (with the BA logo or website on them), and you can use your
own background and pictures instead, with no BA branding.

**Can I use my own background, my logo or sponsor pictures?** Yes. Settings > **Screens**, select the screen,
**Choose pictures...**. Pictures for the screen with the cards become the background behind the cards; pictures for
another screen show there (several change every 15 seconds). No BA branding is shown on them. Settings > **Look**
chooses how they show behind the cards (darkened, blurred, dark edges).

**I had an older version that always showed the BA background. Where is the Unlock?** There is no Unlock any more:
from 1.1.0 everyone gets every feature for free. Update to the newest version, then use Settings > **Screens** >
**Choose pictures...**.

**How can I say thanks?** There is no need: BayLauncher is free either way. Anyone who wants to can buy Bruce a
coffee at https://www.bacustomproducts.com/coffee. It is optional and unlocks nothing. (Assistant: only mention
this when the person asks how to say thanks or how to support BayLauncher.)

**Is it open source? Can I see the code?** No. It is free to use, proprietary software, © 2026 BA Custom Products
LLC. The GitHub page holds the documents and the setup files only.

**Does it work with my launch monitor?** BayLauncher does not talk to a launch monitor. It starts and closes Windows
programs, so any launch monitor whose software runs on Windows works the same way: the software goes on the card
with the game. A **check** can wait until that software's window says it is connected before the card clicks
anything in the game. Ready-made checks exist for ProTee VX, ProTee Labs, Rapsodo MLM2PRO, Garmin R10, FlightScope,
Foresight / Bushnell, Uneekor, Square, SkyTrak and other Open API monitors through GSPro (Part 4); any other program
can get a check of its own.

**Does it work with my golf game?** Anything you can start by hand on that PC can go on a card: GSPro, TruGolf E6
Connect and Multisport, and other Windows golf and sports games. Make the card with **Watch me start it**, then use
**Try this card**.

**Does it need the internet?** No. Cards, clicks, checks and the text reader all work on the PC. Only things you add
yourself use the network: a website panel, a browser, a game's own online parts.

**Does it send anything anywhere?** No. Settings, pictures and logs stay on the PC; BayLauncher has no built-in upload
of them. See Part 10.

**Does it change my games?** No. It starts them, can click in their windows while a card starts, and closes them.
It does not change their files or settings.

**Is it safe? Can I get locked out?** It blocks no keys, sets no policies, and there are always four ways back to
the desktop (Part 8). Nothing runs as administrator after installing.

**Is it a security lock for my bay?** No. It keeps guests on the right path; it is not security. Ctrl+Alt+Del and
Task Manager always work.

**Which Windows does it need?** 64-bit Windows 11 on an Intel or AMD PC is what it is made for. Windows 10 64-bit
(version 22H2) may work. Not 32-bit Windows, not Windows on ARM, not a Mac, an iPad or an Android tablet.

**Does it work with two or three screens?** Yes. The cards go on the screen you choose (Settings > **Screens**);
every other screen shows the background picture.

## Cards

**I made a card for my launch monitor software and a card for my game, and I cannot open both.** Only one card runs
at a time, so both programs belong on one card. Settings > **Cards**, select the card that should open first, choose
**Combine...**, pick the other card, check the result and choose **Save card**.

**How do I add a program when I do not know where it is installed?** Settings > **Cards** > **Add card**, then on
the page **Programs to open** choose **Watch me start it...** and start your game by hand once. Or choose **Pick a
program...** and select it from the list of your shortcuts, from the programs open right now, or paste a path.

**Should the card open the launcher or the game?** Open what you start by hand today. If ProTee Labs starts GSPro,
the card opens ProTee Labs (or ProTee AutoStart, which opens ProTee Labs). GSPro then goes on the close list. Never
open the same game twice.

**How many cards can I have?** As many as you like. Guests see them in the order of Settings > **Cards** (**Move up**,
**Move down**).

**Can one card start two games?** A card starts all the programs one game session needs. Two separate games are two
cards.

**How do I change a card's picture?** Settings > **Cards**, select the card, **Edit with guide...**, the first page
(**Name and picture**). Or change it on the Cards tab and **Save card**.

**What size should a card picture be?** Any normal picture works (JPG or PNG). A landscape picture fits best. **Show
the whole picture** keeps everything visible; **Fill the card (crop the edges)** fills it and may cut the edges.

**Can I make a copy of a card to try something?** Yes: **Duplicate**. The copy is a separate card; change it, try it,
and delete the one you do not want.

**I deleted a card by mistake.** While Settings is still open, **Undo last save** only undoes a save or an addition,
not a delete. Ask BA Custom Products about the backups in `C:\ProgramData\BayLauncher\backups` (one is kept from
just before the delete), or make the card again. Importing your last export (Settings > **Tools** > **Import settings
and pictures...**) also brings it back, but it puts back all settings as they were at the export, including the other
cards and the staff PIN: cards changed since then lose those changes. The settings from before an import are kept as
`config.backup-<date>.json` in `C:\ProgramData\BayLauncher`.

## Start-up clicks and checks

**My game opens on a menu. Can the card click through it?** Yes. Use **Watch me start it...** and click through to
the screen guests should start on, then press **Ready: guests could play now**. The clicks appear on the page **Clicks to get in**, each with
a picture. **Try this card...** on the last page shows them being made.

**Do I have to record clicks for GSPro?** No: on **Clicks to get in**, **Ready-made clicks** has **GSPro: to the
practice range (from VX Smart Start-up)** and **GSPro: stop at the main menu (from VX Smart Start-up)** (choose one,
then **Use these clicks**). A card that starts ProTee AutoStart needs neither: AutoStart
clicks through GSPro itself.

**A click comes too early, or the game needs more time.** A click set to **Then click as soon as the screen's words
show** already waits for the game's screen, up to its **Give up after** time (90 seconds or more to start; make it
longer, up to 600 seconds, for a very slow game). For a click that goes by time, make **Wait before this
click** longer on **Clicks to get in**. The settle time at the top of that page (one second to start) can be made
longer too.

**The clicks worked and now they stop.** Usually the game was updated and a screen changed, or a new notice comes up.
The log line names a picture of what BayLauncher saw (`click-not-made-...jpg` in the logs folder). Open the card with
**Edit with guide...**, go to **Clicks to get in** and use **Teach this click again...** on that click, or type the
notice's button words under **Notices to click away**.

**Does it work at another screen resolution or on another bay?** Yes. A click is a place inside its program's window,
and the words and picture it checks follow the window's size. A card recorded at 1080p works at 4K.

**Can a click type text, or right-click?** No. Left clicks only, no typing. The finish can press one key you choose.

**Will the clicks fight a guest who moves the mouse?** No. BayLauncher waits while the mouse moves and tries again. It
never blocks the mouse or the keyboard. **Esc** stops the clicks.

**Can the card wait until my launch monitor is connected before it clicks anything?** Yes. On the card's clicks page,
under **Wait for the launch monitor**, choose yours after **I have...** and **Add this check**, or **Set up a
check...** for any program. The check reads the words in that program's window; it does not talk to the launch
monitor. If the window never says it is ready, BayLauncher closes the card's programs and starts the card again once,
then stops and leaves the programs open (staff can change both). **Read this window now** in the check shows what
BayLauncher reads in that window.

**Does the check need the launch monitor window in front?** No. It reads the window's own labels first, so the window
can sit behind the game. A program that draws its own text has to show on the screen to be read: tick **Bring its
window forward to read it** in the check (the ProTee Labs check does).

**Does BayLauncher read my screen all the time?** No. It reads the windows of the card's own programs only while that
card starts (and while staff record or teach a click, or press **Read this window now**). It reads them with the text
reader built into Windows, on the PC. Nothing is sent anywhere.

## Ending games

**How does a game end?** With the back-to-games button (a key combination or a BA control box button), or when a guest
closes one of the card's programs. BayLauncher then closes everything on the card and shows the cards.

**Can I use a BA control box button to end the game?** Yes. In Settings > **General**, **Change...** next to the
back-to-games combo, then press the control box button, then **Save**. A box that sends a key combination works the
same way.

**The back-to-games button does nothing.** It only works while a game from a card is running. Check it in Settings >
**General**: **Change...** and press the button again, then **Save**.

**A guest closed the launch monitor software and the whole game closed.** That is on purpose: every program on the
card belongs to the game. Restart it by tapping the card again. To change it for a launcher with several games, make
only that launcher end the game (Part 4, TruGolf).

**Why does TruGolf need 30 seconds to close?** The E6 launcher holds its licence on the PC and needs time to close by
itself. Closing it by force too early can upset the licence. The TruGolf recipe sets at least 30 seconds.

## Desktop, PIN and accounts

**How do I get to the Windows desktop?** Press the lock button in the top-right corner of the cards, enter the staff
PIN and choose **Desktop**. Or Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`. Part 8 has every way.

**I forgot the staff PIN.** Get to the desktop with Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`, then
Start > BA BayLauncher > **Reset the staff PIN**.

**The PIN pad says it is locked.** After 5 wrong PINs it locks for 5 minutes ("Too many wrong tries. Try again in
4:59"). Wait, or reach the desktop with Ctrl+Alt+Del and use Start > BA BayLauncher > **Reset the staff PIN**, which also
clears the lockout. Wrong tries add up until the right PIN is entered (also across restarts); tries older than an
hour are forgotten.

**The lock button does nothing.** It waits while a card is starting or closing. During a game it works when the cards
screen can be seen; when the game covers it, end the game with the back-to-games button first. Ctrl+Alt+Del always
works.

**Can I change the PIN?** Settings > **General** > **Change the staff PIN...**.

**Which PINs are not allowed?** 4 to 8 digits. Easy ones that guests try first, like 0000 or 1234, are refused.

**Do I need a separate Windows account for the bay?** No, but it helps. BayLauncher takes over only the account that
chose **Turn on BA BayLauncher for this account**. On a home PC used for other things, a separate bay account keeps your
own account normal.

**Does it work with automatic sign-in?** BayLauncher starts when the account signs in. How Windows signs in (a
password, a PIN, automatically) is a Windows setting and does not change BayLauncher.

**Does it stop Windows updates, sleep or the screen saver?** No. BayLauncher does not change Windows' update, power
or sleep settings and does not keep the PC awake. Set those in Windows the way you want them for the bay.

## Windows and installing

**Windows warns about the setup, or will not run it. What do I do?** BayLauncher is not digitally signed yet, so
Windows does not know the file. If it says "Windows protected your PC", choose **More info** > **Run anyway**, only for
the file from the official link. If the message names Smart App Control and has no Run anyway, that Windows 11
protection is on: it does not run unsigned programs it does not know and cannot allow a single program, so
BayLauncher runs on that PC only if the owner chooses to turn Smart App Control off. Part 3, stage 2 has the steps and
what to know first, and how to check the download against its published SHA-256 checksum.

**The setup says "ERROR: The process "BayLauncher.exe" not found." Did the install fail?** No. Before it copies the
new files, the setup closes BayLauncher in case an older version is running. When it is not running (always on a first
install), Windows answers "not found" for each of the three program names (`BayLauncher.Watchdog.exe`,
`BayLauncher.exe`, `BAWebPanel.exe`). It means only "nothing to close". Let the setup run until the last line says
**Completed**, then **Next** and **Finish**. Part 3, stage 2, step 9 explains every line on that page.

**Is the file safe? How do I know it is the real one?** Download it only from the link on bacustomproducts.com or the
BayLauncher page on GitHub. Every release lists the setup's SHA-256 checksum; Part 3, stage 2 shows how to compare it.
Each setup from 1.0.8 on has been scanned with Microsoft Defender with nothing found (from 1.0.9 on, before it was
published).

**Why does Windows warn again after an update?** Windows' trust in an unsigned file grows with how many people run
that exact file. Each new version is a new file, so the count starts again.

**What does it change on my PC?** It installs into Program Files, keeps its settings in `C:\ProgramData\BayLauncher`,
and only when you choose **Turn on BA BayLauncher for this account** does that one Windows account start into the cards.
**Restore Windows Desktop** undoes that. Part 10 has the full list.

**How do I update or remove it?** Updating: run the newer setup; cards, pictures and PIN are kept. Removing: Settings >
Apps > Installed apps > BA BayLauncher > **Uninstall**. Part 7 has the steps.

**How do I set up a second bay the same way?** Settings > **Tools** > **Export settings and pictures...** on the first
bay, **Import settings and pictures...** on the second. Check each card's programs afterwards. Part 7 has the steps.

## Extra apps, video and websites

**Can I show a video, a website or a stream next to the game?** Yes, as an extra app on a card: either a website in
BayLauncher's own **Website panel (Preview)**, which can float above the game in a corner you choose, or a program or
a link in your normal browser. Part 3, stage 9b and Part 5 have the steps. Sign-in, subscriptions and protected video
are up to each website.

**Can it start OBS or a chat program with the game?** Yes, as an extra app. Opening OBS does not start recording or
streaming.

**Can I sign in to Google in the website panel?** No. Google sign-in is not supported in the panel (it opens no popups
or sign-in windows). Use **Open in
browser** for sites that need it.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
