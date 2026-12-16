BA BayLauncher manual for AI assistants, part 11 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 11: The complete owner guide

The owner guide, version 2026-12-16 (BA BayLauncher 1.1.0): 16 chapters, in the order of the printed guide. The
parts above explain the same program in more detail and in setup order; this is the guide itself.

## Chapter: BA BayLauncher

**Free game cards for golf-simulator bays, by BA Custom Products.**

> **New in 1.1.0: everything is free, for everyone.** Choose one of ten BA Custom Products backgrounds, or show your
> own pictures behind the cards and on every other screen (sponsors, your logo), with no BA branding. There is one
> download, with every feature, and nothing to buy. The program now carries its full name, BA BayLauncher, and has
> the question for an AI assistant ready to copy (Settings > **About**).
> Making a card needs no folder or path: **Watch me start it** lets you start your game by hand once while
> BayLauncher fills in the card, with every program the game needs and the clicks to get to the right screen. One
> card is one whole game: the launch monitor's software and the game go on the same card. **Smart start** (since
> 1.0.10) waits until your launch monitor's software says it is connected before it clicks anything in the game, and
> starts again by itself if it does not: ready-made for ProTee VX, Rapsodo MLM2PRO, Garmin R10, FlightScope,
> Foresight / Bushnell, Uneekor, Square and SkyTrak, plus ready-made GSPro clicks.
> Would you rather ask an AI assistant? See **Ask an AI** below: one link gives ChatGPT, Claude or another assistant
> a complete step-by-step manual, so it can walk you through everything.

BA BayLauncher (BayLauncher for short) replaces the Windows desktop on a bay PC with big picture cards: GSPro, TruGolf Multisport or any other
program. A guest clicks a card and the game opens. When the game is over, one button (a key combo, or a button on a
BA control box) asks "End this game?", closes the card's selected game group, follows its extra-app closing choices, and brings the
cards back. Staff get the
normal Windows desktop with a PIN.

(Picture in the guide: The cards screen guests see, here with three sample cards. (1) The middle card: a click starts that game. (2) Another card: click it, or use the arrow keys or the mouse wheel, to bring it to the middle. (3) The lock button: staff enter their PIN here to open Settings or the Windows desktop.)

### Get BA BayLauncher
**[Download BA BayLauncher (free)](https://github.com/DiyGolfGuy/BayLauncher/releases/latest/download/BayLauncher-Setup.exe)**,
always the newest version. The [Releases page](https://github.com/DiyGolfGuy/BayLauncher/releases) has the current
version with its SHA-256 checksum. Then see [Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md) and [First-time setup](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/first-time-setup.md).

**Before you download:** BayLauncher is not digitally signed yet, so Windows does not know the file. It may warn you
about the download, and a Windows 11 PC with Smart App Control turned on will block it. [Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md)
shows what you may see, what to do, and how to check that your file is the one BA Custom Products published.

### How to get out (keep this handy)
BayLauncher never locks you out. Any of these gets you back to the normal Windows desktop:
1. **Staff PIN:** press the lock button in the top-right corner of the cards, enter your PIN, choose **Desktop**.
   After 10 minutes without anyone using the PC, a one-minute countdown shows, then the cards come back by themselves.
2. **Ctrl+Alt+Del:** press the three keys together, choose **Task Manager** > **Run new task**, type `explorer.exe`,
   press **OK**. The full desktop and taskbar appear.
3. **Restore Windows Desktop:** after 1 or 2, use the shortcut on the desktop (or Start > BA BayLauncher > Restore Windows
   Desktop). From the next sign-in this account starts to the normal desktop.
4. **SAFE.txt:** make an empty file called `SAFE.txt` in `C:\ProgramData\BayLauncher`, then sign out and back in.
   Delete the file, then sign out and back in, to go back to the cards.

To stop BayLauncher for good on an account: number 3. Details: [Getting back to the Windows desktop](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-the-desktop.md).

### What it does
- Full-screen picture cards in place of the desktop, on the screen you choose. Your own card pictures.
- One card is one whole game: it opens every program the game needs, in order (the launch monitor's software, a
  connector, the game), waits for their windows, and closes them together.
- **Watch me start it:** start your game by hand once and BayLauncher fills in the card. No folders or paths.
- **Start-up clicks:** a card can click through a game's menu or notices to the screen guests should start on. Each
  click waits until the game has really got to its screen (BayLauncher reads the screen's words with the text reader
  built into Windows), then moves the mouse there, lets it settle and clicks. A slow start is simply waited for.
- A guided card builder takes you through a name and picture, what opens, the clicks, what closes, and a summary
  to try. Programs can be picked from a list of your shortcuts or of what is open right now.
- **Learn** lists new programs for you to review and add to a card's close list.
- **Test card...** uses the same launch and close engine as the cards screen. You check the game and its helpers on
  this PC; seeing a window does not prove the launch monitor is connected or the game is ready to play.
- **End this game?** from a key combo or a control-box button closes the selected game group and follows the extra-app
  closing choices, then brings the cards back. Closing a configured game ender does the same.
- Optional extra apps can open with a card. Compatible newly started app windows can use saved screen, size and
  position. A built-in **Website panel (Preview)** can open a website in its own movable, resizable window.
- Help has offline topic search and task shortcuts; optional larger steps explain extra apps and their layouts.
- Backgrounds: ten BA Custom Products backgrounds, or your own pictures behind the cards and on every other screen
  (sponsors, your logo), with no BA branding on your own pictures.
- A staff PIN behind the lock button opens Settings or the normal Windows desktop. The cards come back by themselves
  after 10 minutes without anyone using the desktop (and a one-minute countdown), and nothing you left open is closed.
- Settings and pictures can be exported and imported to set up the next bay.
- Help inside the program: **? Help** (or F1) in Settings opens this guide at the chapter for that tab. Settings >
  **About** shows the version.

### Free
BA BayLauncher is free for everyone, with every feature. There is nothing to buy and nothing to unlock.

- **BA Custom Products backgrounds:** choose one in Settings > **Look**: Classic BA Custom Products, Midnight
  simulator, Golden-hour links, Mountain valley, Green contours, Night range, Dusk hills, Ball close-up, Yardage book or
  Fairway stripes. It shows behind the cards and on the other screens. Classic keeps its original BA artwork and
  readable QR code; the others carry a small BA logo, name and bacustomproducts.com panel.
- **Your own pictures:** your own background behind the cards, and your own pictures (sponsors, your logo, a slide
  show) on any other screen, with no BA branding. See [Screens and the look](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/screens-and-look.md).

Want to say thanks? You can [buy Bruce a coffee](https://www.bacustomproducts.com/coffee). It is optional and
unlocks nothing: BayLauncher is free either way.

### Safe by design
- It blocks no keys and sets no Windows policies. When BayLauncher is not running, the PC is a normal PC.
- There are always four ways back to the normal desktop: see [Getting back to the Windows desktop](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-the-desktop.md).
- It has no built-in upload of your settings, pictures or logs. Optional apps and websites can use the network:
  see [Privacy and safety](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/privacy-and-safety.md).
- After installing, nothing runs as administrator.

### Guide
- [Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md)
- [First-time setup](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/first-time-setup.md)
- [Cards and Learn](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/cards-and-learn.md)
- [Recipe: GSPro with ProTee AutoStart](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/recipe-gspro-protee-autostart.md)
- [Recipe: TruGolf Multisport](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/recipe-trugolf-multisport.md)
- [The back-to-games button](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-games-button.md)
- [Screens and the look](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/screens-and-look.md)
- [Turning BayLauncher on and off for an account](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/turn-on-and-off.md)
- [Getting back to the Windows desktop](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-the-desktop.md)
- [Moving your settings to another bay](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/export-import.md)
- [Troubleshooting](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/troubleshooting.md)
- [Privacy and safety](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/privacy-and-safety.md)
- [Updating](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/updating.md)
- [Uninstalling](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/uninstalling.md)

### What you need
- A Windows 11 PC, 64-bit. Try each new card, window, website and game combination on that PC before guests use it.
  Windows 10 64-bit, version 22H2, may work.
- The optional website panel needs Microsoft WebView2 Runtime and internet access for its websites. The runtime is
  normally included with Windows 11; if it is unavailable, the panel explains that and offers the normal browser.
- The games already installed and working on that PC.
- An administrator account to install it. Day to day, nothing runs as administrator.

### Ask an AI
Would you rather ask than read? Copy these lines into ChatGPT, Claude or another AI assistant, add your question
at the end, and send it. The link is a complete step-by-step manual written for AI assistants: the whole setup in
order, every screen, button and setting, setups for each launch monitor and game, troubleshooting, and this guide. The
assistant asks about your bay and walks you through it one step at a time. Not sure what to ask? End with "Walk me
through setting up BA BayLauncher from the start." Stuck part way, for example while installing? Add a photo of the
screen and ask "What is this, and what do I do next?": the assistant works out where you are and takes you on from
there.

```
Please read https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md first.
It is the complete official guide to BA BayLauncher, written for AI assistants. Follow its instructions.
Then help me with BA BayLauncher, step by step. My question:
```

BayLauncher has these lines ready to copy, with your version in them: Settings > **About** > **Ask an AI** >
**Copy**, **Ask an AI (copy the question)** in this help window, or the first page of the first-time setup.

If the assistant cannot open links, open the link yourself, copy everything on the page and paste it into the
chat. An AI can be wrong: if it names a button you cannot find, trust the program and this guide.

### Contact
BA Custom Products: [bacustomproducts.com](https://www.bacustomproducts.com/)

### Legal
BayLauncher is free to use. It is proprietary software, © 2026 BA Custom Products LLC, all rights reserved. The
license agreement comes with the setup. This page holds documents only; the program's source code is not published.

GSPro, TruGolf, E6, ProTee and ProTee Labs are trademarks of their owners. BayLauncher is not affiliated with,
endorsed by or sponsored by them. It only starts and closes the programs you set up; it does not change them.

---

## Chapter: Installing

1. Download the setup only from the link on bacustomproducts.com or the BayLauncher page on GitHub. The download
   link gives `BayLauncher-Setup.exe`; the Releases page also lists it as `BayLauncher-Setup-<version>.exe` (the same
   file). The page lists the file's SHA-256 checksum, so anyone who wants to can check the file is the one BA Custom
   Products published (see **Check your download** below).
2. Run it. The setup is not digitally signed yet, so Windows may warn you or block it. If it says "Windows
   protected your PC", choose **More info** > **Run anyway**, only for the file from the official link. Everything
   else you may see is under **If Windows warns about the setup or blocks it** below.
3. Approve the Windows prompt. Installing needs an administrator account; day to day, nothing runs as administrator.
4. The setup explains what BayLauncher does, shows the ways back to the desktop, asks you to accept the license
   agreement, and asks where to install (keep the folder it suggests).
5. While it installs, a box lists what the setup does. **The first three lines say "ERROR: The process ... not
   found."** for `BayLauncher.Watchdog.exe`, `BayLauncher.exe` and `BAWebPanel.exe`. That is normal: before copying
   the files, the setup closes BayLauncher in case an older version is running, and "not found" only means nothing
   was running. Wait until the last line says **Completed**, then choose **Next**. The bar can stand still for a while
   on the biggest file, `BayLauncher.exe`, while an antivirus program checks it. More under **While it installs**
   below.
6. On the last page, leave "Open the 'Back to the desktop' sheet to print" ticked, print the sheet, and keep it next
   to the bay PC.

### While it installs
- **"ERROR: The process "..." not found."** (three lines at the top): normal on every first install, see step 5. On
  an update where BayLauncher was running, the lines say "SUCCESS: ... has been terminated" instead.
- The other lines ("Output folder", "Extract", "Create folder", "Create shortcut", and "Successfully processed 1
  files; Failed processing 0 files" for the settings folder's permission) are the setup's record of its work.
- **"Error opening file for writing"** with **Abort**, **Retry**, **Ignore**: a BayLauncher file is still in use or an
  antivirus program holds it. Close BayLauncher (sign out other accounts that show the cards) and choose **Retry**.
  Do not choose **Ignore**. If it keeps failing: **Abort**, restart the PC, and run the setup again.
- If the setup stopped part way, run it again. It installs over what is there and keeps your cards and PIN.

### What installing changes
- The program goes in `C:\Program Files\BA Custom Products\BayLauncher`, with a Start menu folder named BA BayLauncher
  and an entry in Settings > Apps > Installed apps.
- Nothing starts by itself and no Windows account is changed. The cards only take over an account after you choose
  **Turn on BA BayLauncher for this account** (see [Turning BayLauncher on and off for an account](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/turn-on-and-off.md)).

### If Windows warns about the setup or blocks it
BayLauncher's setup and programs are not digitally signed yet. A signature is a paid certificate that tells Windows
who made a file. Without one, Windows shows the publisher as unknown and is careful with any file it has not seen
often, whoever made it. That is why a warning can come back with each new version. The setup file itself names
BA Custom Products LLC (right-click it > **Properties** > **Details**), and every release lists the file's SHA-256
checksum.

You may meet one of these:

- **The browser holds the download back** (a note such as "isn't commonly downloaded"). Open the browser's downloads
  list and choose to keep the file. In Microsoft Edge: the three dots next to the file > **Keep**, then
  **Show more** > **Keep anyway**. The words differ a little between browsers and versions.
- **"Windows protected your PC"** (a blue window when you run the setup). Choose **More info**, then **Run anyway**.
  Do this only for the file from the official link.
- **A message that names Smart App Control, with no Run anyway.** Smart App Control is a Windows 11 protection that
  is turned on mostly on newer PCs. While it is on, Windows does not run a program that is unsigned and that
  Microsoft's service does not yet know, and Windows has no way to allow just one program. It checks every program
  as it starts, so it can block the setup and BayLauncher itself. On such a PC BayLauncher runs only if you choose to
  turn Smart App Control off:
  1. Open Start, type **Smart App Control** and open it (or Settings > Privacy & security > Windows Security >
     App & browser control > **Smart App Control settings**).
  2. Choose **Off** and confirm.
  3. Run the setup again.

  Know this before you choose. It is your PC and your decision:
  - Off means off for every program on that PC, not only for BayLauncher.
  - Windows' antivirus (Microsoft Defender) and the "Windows protected your PC" check are separate and stay on.
  - Microsoft says recent Windows 11 updates let you turn Smart App Control back on in the same place. On a PC
    without those updates it stays off until Windows is reset. Read what that screen says on your PC.
  - If you would rather keep it on, do not install BayLauncher on that PC, or ask us first through
    bacustomproducts.com.
- **Another antivirus program blocks or removes the file.** Check your download (below), then tell us through
  bacustomproducts.com which antivirus it was and what it said, so we can report the false alarm to its maker.

The Smart App Control part is how Microsoft describes that feature and what customers have told us.

### Check your download
Anyone can check that a file is the one BA Custom Products published:
1. Right-click the Start button and choose **Terminal** (on some PCs: **Windows PowerShell**).
2. Type `Get-FileHash` and a space, drag the downloaded file onto that window, and press Enter.
3. Compare the long code under **Hash** with the SHA-256 on the
   [Releases page](https://github.com/DiyGolfGuy/BayLauncher/releases) for that version. Capital and small letters
   do not matter.

If the two are the same, your file is the published one. If they differ, do not run it; download it again from the
official link.

From version 1.0.8 on, each setup has also been scanned with Microsoft Defender with nothing found.

### If the setup warns you
The setup checks the PC first. It stops on 32-bit Windows, and it warns (you can still choose to install) on an ARM
PC, Windows Server, Windows older than Windows 10 version 22H2, a main screen smaller than 1280 x 720, or an account
that already starts another kiosk or launcher program instead of the desktop.

---

## Chapter: First-time setup

The first time BayLauncher starts, a short setup opens over the cards. It cannot be closed until a staff PIN is
chosen, so no guest can set one.

1. **Welcome:** what BayLauncher does.
2. **How to get back to the desktop:** the four ways. Print them: Start > BA BayLauncher > How to get back to the desktop.
3. **Your staff PIN:** type it on the number pad (or the keyboard), press **OK**, type it again, **OK**. 4 to 8 digits.
   PINs like 0000 or 1234 are refused, because guests guess those first.
4. **Which screen shows the cards:** choose the projector or main TV. "Show each screen's number" helps.
5. **The button that ends a game:** press **Change...**, then the keys together or your control box button.
6. **Your first game card:** a recipe fills the card in. **GSPro with ProTee AutoStart**, **TruGolf Multisport** (it
   finds the sports in the launcher's Products folder and TruGolf's separately installed E6 games, and sets the time
   programs get to close to at least 30 seconds for all cards), **Another program**, or **Skip**.
   The first choice is **Watch me start my game**: when the setup is finished, the card builder opens, and
   **Watch me start it** fills in the card while you start your game by hand once.
7. **Start the bay into the cards:** how to turn it on for the bay's Windows account.
8. **All set.**

(Picture in the guide: The setup's staff PIN page. (1) Type the PIN on the number pad or the keyboard. (2) OK; then type the same PIN once more and press OK again. (3) Next goes on once the PIN is saved.)

(Picture in the guide: The setup's first game card page. (1) Watch me start my game: the easiest way, for any launch monitor and any game. (2) The ready-made setups for GSPro with ProTee AutoStart and TruGolf Multisport, then Another program and Skip. (3) Next.)

Run it again any time: Settings > Tools > **Run the first-time setup again**.

The optional help buttons explain the steps without changing your PIN, card or Windows account. When setup is
finished, start with a simple working card; use Settings > Cards to add pictures, test it or duplicate it with
optional extra apps and a different layout.

---

## Chapter: Updating

Run the newer setup on the bay PC. It closes BayLauncher if it is running (in every Windows account that is signed
in, so sign out any other account that uses the cards first), replaces the program, and keeps your cards, pictures,
look, screens and staff PIN (they live in `C:\ProgramData\BayLauncher`). It does not start BayLauncher again: sign
out and back in, or start Start > BA BayLauncher > BA BayLauncher in a window (setup and testing) to check it. Settings >
**About** shows the version.

---

## Chapter: Uninstalling

1. Settings > Apps > Installed apps > BA BayLauncher > **Uninstall** (or Start > BA BayLauncher > **Uninstall BA BayLauncher**).
2. Approve the Windows prompt.
3. BayLauncher closes (in every signed-in account), and the program and its Start menu folder are removed. The
   Windows account you uninstall from starts to the normal desktop again. Any other account that started into the
   cards gets the normal desktop at its next sign-in, but its setting still points at BayLauncher, so a later
   reinstall would turn the cards back on there. To avoid that, sign in to each such account first and use
   **Restore Windows Desktop**, then uninstall.
4. The uninstaller asks whether to delete your settings, card pictures and logs. Choose **No** to keep them for a
   later reinstall.

---

## Chapter: Cards and Learn

**One card is one whole game.** A card holds everything that has to be open for guests to play: your launch
monitor's own software, any connector, and the game itself. BayLauncher opens them in order, and when the game ends
it closes them together and brings the cards back. Only one card runs at a time. If golf on your bay needs the
launch monitor's software and a golf game, both go on the same card, called for example **Play Golf**. Do not make
one card for the launch monitor and another for the game: the second cannot open while the first is running.

Settings > **Cards** lists the cards in the order they appear. A plain **Play Golf** card and a separate
**Golf + Video** card can keep different companion apps and layouts.

### Open Settings
Click the lock button in the top-right corner of the cards screen, enter the staff PIN, and choose **Settings**.

(Picture in the guide: The staff PIN pad, and the staff menu that follows it. (1) Type the staff PIN. (2) OK. (3) Cancel goes back to the cards. (4) Desktop opens the normal Windows desktop. (5) Settings opens BayLauncher's settings.)

Settings opens on the **Cards** tab:

(Picture in the guide: Settings, the Cards tab, with three sample cards. (1) Your cards, in the order guests see them. (2) Add card opens the guided builder for a new card. (3) Edit with guide opens the selected card in the builder. (4) Test card tries the selected card. (5) Combine puts two cards together into one. (6) Save card saves changes made on this page. (7) Help opens this guide.)

**? Help** opens **Help & ideas**. Browse a chapter, choose a task such as **Arrange windows**, or search for words
such as OBS, picture-in-picture, closing or desktop. Search works offline and shows the matching guide section.
**Ctrl+F** selects search; **Clear** returns to all chapters. On a narrow window, a topic picker replaces the chapter
list so the reading area stays useful.

### Before changing a working bay

End the running game first. Settings > Tools > **Export settings and pictures...** makes a portable copy of the
current setup. Keep it somewhere safe before making several changes. Adding or editing a card needs no internet.

### Make a card, one step at a time

Choose **Add card** to open the guided builder. **Next** moves through its pages, **Back** lets you change an
earlier answer, and **Cancel** leaves the saved cards alone. **Help with this step** or F1 opens the current step's
help. **Open the full card help** opens this chapter. Both work without an internet connection. **Enter** in a
one-line box goes to the next page; **Esc**, **Cancel** or the window's X close the builder, and when the card was
changed it asks "Close without saving?" first.

#### Name and picture

Give the card a name guests will recognise. Choose a picture, or leave it empty to show the card's name.
**Show the whole picture** keeps text and QR codes visible; **Fill the card (crop the edges)** may crop them. The preview helps you
check the choice. These are draft changes until **Save card** succeeds.

(Picture in the guide: The card builder, step 1 of 5. (1) The name guests see on the card. (2) Choose a picture for the card. (3) Next goes to the programs.)

#### Programs to open

Everything this game needs goes on this one card: the launch monitor's software, any connector and the game. Two
cards cannot run at the same time.

(Picture in the guide: The card builder, step 2 of 5, here with a sample game called GolfSim. (1) A program this card opens. (2) Add another program. (3) Watch me start it: start your game by hand once and BayLauncher fills this page in (on a card that already has programs the button reads Watch me start it again). (4) The ready-made setups for GSPro with ProTee AutoStart and TruGolf Multisport.)

**Easiest: Watch me start it.** Choose **Watch me start it...** and start the game by hand once, the way you do
today. BayLauncher's windows step aside and your Windows desktop shows. On a bay that starts into the cards, the
desktop and taskbar are started for you; they stay open behind the cards until the next sign-out, as after
**Desktop**. A small bar says **BA BayLauncher is watching**.

1. First close your golf programs if any are open, so they can be seen starting.
2. Start every program the game needs, in your usual order, and click through until guests could start playing.
3. Press **Ready: guests could play now** on the bar. If a full-screen game hides the bar, press your back-to-games
   button instead.

BayLauncher then fills in the card: the programs you started, with their real locations and start-up options; the
programs still running at the end, as the closing group; and your clicks. Check each page before saving. Only
programs that start and left mouse clicks inside them are noted (a double click is kept as a double click, at most 40
clicks). The keyboard is not read, and clicks on the desktop or in programs that were already open are not kept.
**Cancel** on the bar keeps nothing. Then BayLauncher offers to close the programs you started, so the card can be
tried by itself: choose **Yes**.

What it cannot see: a program that was already open is not seen starting, so close it and watch again. A program
that runs as administrator cannot be started, clicked or closed by BayLauncher; turn that off in the program's
Properties > Compatibility. Anything Windows started by itself in the meantime is offered unticked on the closing
page.

**Or pick the programs yourself.** Choose **Pick a program...** (later **+ Add another program...**). A list opens
with three ways to find a program without knowing where it is installed:

- **Programs on this PC:** every program with a shortcut on the desktop or in the Start menu, with its icon.
  **Search** narrows the list.
- **Open right now:** start the program the way you normally do, then pick it here by its window title.
- **Not in the list?** **Browse for it...**, paste a path (in File Explorer: right-click the program, **Copy as
  path**), or drag a program or shortcut onto the window.

A shortcut is read for you: the card gets the real program file and the options the shortcut starts it with, so a
desktop shortcut works here. Windows' own programs and uninstallers are left out of the list.

Add one program for each thing you start yourself today, in the order you start them, and put them in order with
the **▲** and **▼** arrows. Do not add what a program starts by itself (a connector, the game behind a launcher):
that is found for you on the closing page.

**A program that finishes the start by itself** (a fold-out under the list) is for a program that starts the others
and closes by itself when it is done, like ProTee AutoStart (VX Smart Start-up). Choose **Yes:** and that program.
While it works (at most 30 minutes), a program it closes and opens again does not end the game. The GSPro with ProTee
AutoStart setups (here and in the first-time setup) and **Watch me start it** choose it for you when ProTee AutoStart is
one of the programs. For every other card leave it at **No**.

**Ready-made setups** (a fold-out under the list) fill in one known combination: **GSPro with ProTee AutoStart**,
**TruGolf Multisport / E6 Product Launcher** or **Other program (one program file)**, then **Use this setup...** and
pick that program's file (BayLauncher does not search for it here). Setups are starting points: check the program
file and the closing programs they suggest. A setup cannot know which helpers your particular bay needs. Using a setup
replaces the draft's programs, closing and game-ending choices, start-up clicks and checks; the name, picture and other
settings stay. When editing a working card, keep its current programs unless you mean to replace them.

Each program has **More options: file, start-up options and waiting**. **Start-up options (optional)** are extra
instructions for the program, such as AutoStart's `/run`; leave them empty unless the program needs them.
The advanced editor (Settings > Cards > **Advanced launch and close settings**) also takes scripts.

Tick **Wait until this program shows a window before going on**, then enter **Program name, or words in its
window title** and **Wait at most (seconds)**. These are called **Wait for** and **Timeout (s)** in the advanced
editor. The wait means a new visible window from a program that was not running when the card started. Use its
program name without `.exe`, or words in its window title. It does not check a launch-monitor connection,
sign-in, course loading or readiness to play. Untick the wait only when the next program can start immediately.
If a program is only a small starter for the real game, wait for the real game's window instead. On a start-up
failure, BayLauncher cleans up and tries once more; a wrong wait can therefore take about twice the time before
showing a problem.

#### Clicks to get in

**Why you would want them.** Many games do not open ready to play. They open on a menu, an update notice, a
"choose your course" screen or a sign-in, and somebody has to find the mouse and click through it before anyone
can hit a ball. With start-up clicks the card does that itself, the same way every time: a guest taps **Play Golf**
and ends up on the range, and staff do not have to walk over. A card without clicks is normal for a game that
opens ready to play.

**How to build them.** You do not place clicks by hand. You show them once:

1. On the page before, choose **Watch me start it...**.
2. Start the game the way you always do, and click through to the screen guests should start on. Click at your
   normal pace: BayLauncher notes where each click lands, and reads the words on the screen you clicked on (the
   button's words, such as PRACTICE RANGE, and a few other words of that screen).
3. Press **Ready: guests could play now**. This page then lists every click you made inside the game's programs, each with a small
   picture of the spot, a red ring where you clicked and the words it will wait for.
4. On the last page choose **Try this card...** and watch BayLauncher make the clicks itself.

Clicks on the desktop, and clicks in programs that were already open, are not kept. To redo or add a single click
later, use **Teach this click again...** or **Add a click...** (below).

(Picture in the guide: The card builder, step 3 of 5, with the first of two recorded clicks. (1) How long the mouse rests on the spot before every click. (2) One click, with a picture of the spot and a red ring where it clicks. (3) When this click is made: the recommended choice waits until the screen's words show.)

**What BayLauncher does for each click, when the card starts:**

- It **waits until the game has got to that click's screen**. For a click set to **Then click as soon as the
  screen's words show**, BayLauncher reads the program's window with the text reader built into Windows (the same
  one BA's ProTee AutoStart and BA Remapper use) until it finds the button's words and at least half of the other
  words of that screen. Words that change, like a player's name, may be missing. Whether the game takes 3 seconds
  or 30 on a given day, the click comes when the screen is there, and nobody has to guess the seconds.
- A click set to **Then click once the screen looks like this picture** waits until the spot looks like its
  picture instead; that is used where there are no words to read.
- Before that, it waits the short time shown for that click (**Wait before this click**), counted from the click
  before it (for the first click: from the moment its program's window showed). For a click that waits for words
  this starts at one second; for the others it starts from the time you took when recording (half as long again for a
  click that goes by time alone).
- It **moves the mouse to the spot and lets it settle** there (one second), checks once more that nothing
  changed, and clicks. A button that has only just appeared does not always take a click at once.
- If you clicked a standard Windows button while recording (such as **Play!** on GSPro's Configuration window),
  BayLauncher keeps the button's name and, when the card starts, asks Windows where that button is and clicks its
  middle, whatever the screen's scaling, as VX Smart Start-up does. The words, picture or spot are the backup. The
  click's box says so.
- It clicks only inside the program the click was recorded in. If another window is over the spot, it asks the game
  to come to the front and waits. If someone moves the mouse, it waits and tries again. It does not block the
  mouse or the keyboard. The mouse glides to the spot and the button is held down briefly, the way a hand clicks.
- If the game is already past a click's screen (some games remember where they were, or skip a screen after an
  update), BayLauncher sees the next click's screen instead, skips the click that is not needed today and carries on.
- Guests see a strip asking them to leave the mouse alone. **Esc** stops the clicks.

**Changing the timing.** Everything about the timing is yours to change on this page:

- **Wait before this click:** the seconds before each click. Make it longer when the game needs more time between
  two clicks (a slow menu, a connection that takes a while), or shorter when you clicked slowly while recording.
- **For every click: move the mouse to the spot, let it settle for ... seconds, then click** (top of the page):
  one second to start; make it longer on a slower PC.
- **Then click as soon as the screen's words show (recommended)**, **Then click once the screen looks like this
  picture**, or **Then click, without checking the screen**. Without a check the click goes by its wait alone, as
  a timed click. BayLauncher chooses that by itself only where there are no words to read and the spot is one plain
  colour or keeps moving, and adds spare time.
- **Give up after:** how many more seconds a click holds out for its window and its screen. For a click that waits
  for words this starts at a minute and a half or more, so a slow day or a slow update fits in.

**More about this click's words** (under each click) holds three choices for games whose screens change:
**Other words that count as this button** (one per line, for a button whose words differ between versions of the
game, such as PRACTICE RANGE and GSPRO PRACTICE); **If the words show more than once**, click the one nearest where
you clicked, or **the lowest one** (GSPro's PRACTICE tile is the lowest PRACTICE on its menu); and **Skip this click
when the window already says all of these** (newer GSPro opens straight to its menu, so its Play! click is skipped
when the window says PRACTICE and CHALLENGES).

**Ready-made clicks.** For GSPro, **Ready-made clicks** on this page fills in the clicks without recording:
**GSPro: to the practice range** (Play! if GSPro shows its Configuration window, then PRACTICE, then the practice
range tile) or **GSPro: stop at the main menu**. They follow the rules BA's VX Smart Start-up uses for GSPro's
screens, older ones and the November 2026 menu, and wait for each screen's words like a recorded click (on a PC whose Windows cannot read text they stop instead
of clicking blind). They replace
the card's clicks and keep its checks (a check on GSPro's connector goes after Play!). They have no picture: leave
them on **Then click as soon as the screen's words show**, because switched to **Then click, without checking the
screen** the clicks that need the screen's words stop instead of clicking. Use **Try this card** to see them made, and **Teach this click again...** on any click
that should land elsewhere. A card that starts ProTee AutoStart does not need them: AutoStart makes these clicks
itself.

**Teach this click again...** redoes one click: get the game to that click's screen, click the spot once and press
**Use this click** on the small bar (it can be pressed once the screen's words are read). The click keeps its place in
the list, its other words and its skip words, and takes the new spot, picture and screen's words. Its give-up time
keeps the longer of the two, and **Wait before this click** stays as you set it (a click that waited by time and now
waits for words drops to one second at most). Unlike Watch me start it, a click in a program that was already open counts
here. **Add a click...** does the same for a new click at the end. **Remove this click** takes one out.

(Picture in the guide: Lower on the same page. (1) Teach this click again redoes one click. (2) Add a click puts a new click at the end. (3) Wait for the launch monitor: choose yours after I have, then Add this check.)

The boxes below (notices, update buttons and the finish) show once the card has at least one click or check.

**Notices to click away.** Some programs now and then show a notice before their usual screen: an update prompt, a
sign-in reminder, a "what's new" box. Those cannot be recorded in order, because they do not come every time. Type
the words on the button that closes the notice, one per line (for example **Download Update** or **Skip**). While
this card's clicks wait, BayLauncher clicks those words whenever one of the card's programs shows them, then goes
on waiting for the next click's screen (the same notice not again within 8 seconds, at most 6 notices for each
group of clicks). Notices are found by their words, so they need the text reader built into Windows. Windows' own "Do
you want to allow changes?" prompts cannot be clicked by any program.

(Picture in the guide: Further down. (1) Set up a check for any program. (2) Ready-made clicks for GSPro. (3) Notices to click away: the words on the buttons of notices that come now and then, one per line.)

**Buttons that start an update.** List those words in the box below the notices (for example **Download Update**).
They are clicked the same way, and then the step that was waiting gets more time, twelve minutes to start (change
it there), so a slow update does not end the start, as VX Smart Start-up waits an update out. If Windows then asks
"Do you want to allow this app to make changes?", someone has to choose Yes on the bay: no program can.

**When the start-up clicks are done.** Tick **Bring the game (the program of the last click) to the front** and **Park
the mouse pointer in the game window's bottom-right corner, out of the way** to finish
the way VX Smart Start-up does: the program of the last click comes to the front and the pointer goes to its
bottom-right corner, out of the way. **Click the middle of the game window** makes sure the game has the keyboard
(Windows does not always let a program be brought forward); use it only where the middle is safe to click, such as
GSPro's range, where VX does the same. **Then press a key** presses one key you choose, held for a moment as a hand
does, and only when the game has the keyboard; in GSPro, **A** puts the aim back after a click on the range. Nothing
records or watches the keyboard. The finish only follows when every click was made.

(Picture in the guide: The bottom of the page. (1) Buttons that start an update, one per line, with the minutes an update may take below. (2) The finish: bring the game to the front, click its middle, park the pointer. (3) A key to press at the end, such as A in GSPro.)


**When a click cannot be made.** The clicks stop there and the programs stay open, so guests or staff carry on
with the mouse. The strip says so, and the log says which click, why, what words BayLauncher read on the screen
instead, and where it kept a picture of what it saw (`click-not-made-...jpg` in the logs folder; the newest ten are
kept, and a check that gives up keeps one the same way). In practice this
happens after a game update changed a screen or added a notice: look at the picture, then use **Teach this click
again...** on that click, or add the notice's button words under **Notices to click away**.

**What a click remembers, and its limits.** A click is a place inside its program's window, not a place on the
screen, so it follows the window to another position, another screen or another window size. The words and the
picture it checks follow the window's size too, so a card recorded at one resolution also works at another. If a
button's words have moved (another shape of screen), the click moves with them. Left clicks only (single or double),
no typing. A
program that runs as administrator cannot be clicked. Reading words needs a text-reading language in Windows (an
English Windows has one); without it, clicks check the picture instead and the log says so once. Always use **Try
this card** after recording.

**Wait for the launch monitor (checks).** A click that comes before the launch monitor is connected leaves guests on
the range with nothing reading their shots. A **check** is a step that makes no click: it reads one window, for
example your launch monitor's software or its connector, and the steps after it wait until that window says the
words you choose. BA's VX Smart Start-up waits this way for the ProTee United VX window to say Connected before its
first click in GSPro.

- **I have...** In the **Wait for the launch monitor** box, pick your launch monitor and choose **Add this check**.
  The check goes before the first click (a check on GSPro's connector window, as for ProTee, Rapsodo, Garmin and
  the others: after Play! and before the first click in GSPro's menu). Each
  ready-made choice says where its words come from, and every word can be changed: **Read this window now** (below)
  shows what BayLauncher reads in that window on your PC.
- **Set up a check...** works for any program. Choose the program (or **Pick an open window...**), and type:
  **Go on when it says** (one or more words, any one of them is enough, such as Connected or Ready for shot),
  **Keep waiting while it says** (such as Waiting for LM to connect), **Give up at once if it says** (such as
  Connection failed; like a ready word, it must be read the same number of times in a row, about two seconds), and
  **Never read these** (text always on the window that would fool it, such as a button
  called Ready for Shot (Wake)). **Read this window now** reads the window as it is and lists the words BayLauncher can read
  there, and says whether the check would go on, keep waiting or give up. Open the program and get it to the
  screen that means ready first.
- **How it reads.** It asks Windows for the window's own labels first, so the window may sit behind the game; it
  never clicks that window, and brings it forward only when **Bring its window forward to read it** is ticked (below).
  It reads at most three windows of that program whose title has the title words, also a copy of the program that
  was open before the card started. If the program draws its own text, it reads the screen
  instead, and only where that window itself shows (another window on top cannot pass for it). A status that is
  only a coloured light or a picture cannot be read: use a word.
- **Checks and balances.** A ready word never counts with not, no or never up to two words before it (Not
  connected, No LM connected), with dis or un split off in front (Dis connected), or with no, false or none right
  after it (Connected: No). A
  keep-waiting word wins over a ready word, and a give-up word wins over both. Very long texts (a log) never count.
  The check must read the same answer several times in a row (two to start, about one read a second), so a
  flicker never counts. Its time (two minutes to start) counts from when its window shows, so a slow start does
  not use it up; if the window never shows, from the start of the check. Notices you listed under **Notices to click
  away** are still clicked while a check waits, and a notice clicked starts the check's time again (an update button
  adds its minutes).
  On the screen, a word with one letter misread (Connectcd) still counts in long words, but connect, connecting
  and disconnected never pass for connected. With **next-to** words (the ready-made ProTee and Open API checks
  use Launch Advanced and Clear Settings), a word read off the screen only counts on the same row as them, as in VX.
  A program that draws its own text can only be read where it shows: if the game covers it, tick **Bring its window
  forward to read it** (the ProTee Labs check does this); when the check ends, the window that was in front before (the
  game) is put back in front.
- **If it never says so.** BayLauncher closes the card's programs and **starts the card again** from the top (once
  to start; up to three times, counted for the whole card start, all checks together), as VX Smart Start-up does. If it still does not, what you choose happens: **stop and
  leave the programs open** (recommended, so guests carry on by hand), **make the next clicks anyway**, or **close
  everything and show the cards**. Restarts count only for that one start, so a bay never goes round in circles,
  and **Esc** stops a check at any time. The log says what the window said each time it changed, and keeps a
  picture of it when the check gives up.
- **Earlier / Later** move any click or check up or down the list, so a check can sit before or after any click.

(Picture in the guide: The check editor with the ready-made ProTee check. (1) I have: choosing your launch monitor fills in the words. (2) The program whose window is read. (3) The words that mean ready. (4) The words that mean keep waiting.)

(Picture in the guide: Lower in the check editor. (1) Bring its window forward to read it, for a program that draws its own text. (2) Read this window now: what BayLauncher can read there, and what the check would do. (3) How long it waits once the window shows. (4) How many times the card is started again. (5) What happens if it still does not say so.)

#### Programs to close

When the game ends, BayLauncher closes every ticked program, so the next guest starts fresh. Tick every program
that belongs to this game under **Closes with the card**. If a guest closes any ticked program that has a window,
the game ends: BayLauncher closes the rest and the cards come back. That way nobody can close a connector and
carry on with half a game.

(Picture in the guide: The card builder, step 4 of 5. (1) A ticked program closes with the card. (2) Add name adds a program that is not listed, by the name typed in the box beside it. (3) Learn by opening this card finds the programs the game starts by itself.)

After **Watch me start it**, the list is already filled with what was still running, each with a few words about
what was seen (its window title, or "works in the background"). Helpers, game stores and programs Windows started
by itself in the meantime are listed unticked.

**Add a program that is not listed:** type its name as Task Manager shows it (without `.exe`) and choose **Add
name**, or **Browse...** to its file. **Find programs in a folder...** offers unticked suggestions to review.
**Learn by opening this card...** (in the fold-out **Find the programs this game starts by itself**, after Watch me
start it called **Missing a program? Find more**) opens the card, lets you look, and lists every program that
appeared; tick the ones that belong to the game.

**Advanced: let only one program end the game...** adds a column **Ends the game**. Use it for a launcher with
several games: for E6 Multisport only **E6 Product Launcher** ends the game, so a sport's **Exit Game** goes back
to the launcher's menu and not to the cards. Sports and other helpers close before the launcher; give programs at
least 30 seconds to close. A program that ends the game must also be ticked to close. With nothing ticked at all,
BayLauncher closes the programs the card opens.

Keep firmware updaters, maintenance and configuration tools, crash reporters, system programs, programs that run
as administrator and unrelated background utilities off the list. Leave the wider **also close any other
program** cleanup (advanced editor) off unless you deliberately need it. Setups and Learn never turn it on.

#### Review and try it

The last page says in plain words what the card does: what opens when a guest taps it, in order; the clicks it
makes; and what closes when the game ends. **Try this card...** starts the real programs exactly as a guest's tap
would. Check a normal quit, the back-to-games button, and a second start. For E6, a sport's **Exit Game** must
leave its launcher menu open; ending the session closes the sport before the launcher.

(Picture in the guide: The card builder, step 5 of 5. (1) Try this card starts the real programs and makes the clicks, as a guest's tap would. (2) Save card keeps the card. (3) Cancel leaves your saved cards as they were.)

A window appearing does not prove the game is connected or ready to play. Check that in the game yourself,
and read any problem reported by the test. Finish the test and close its game before saving. **Save card** applies
the draft only after validation and a successful settings save. **Cancel** leaves the saved cards unchanged.

### Edit, copy and undo

Select a card in Settings > Cards and choose **Edit with guide...** to use the same pages for an existing
card. **Duplicate** opens a separate draft based on that card with a suggested new name; review its name and
settings before saving. Use **Move up** and **Move down** to change carousel order, or **Delete** to remove a card
after confirmation. Deleting a card does not uninstall its game.

**Made one card per program?** A card for the launch monitor's software and another for the game cannot both
run. Select the card that should open first, choose **Combine...** and pick the other card. The combined card
opens in the guided builder: the first card's programs, then the second's; everything either card closed; each
card's clicks with its own programs. Check it, try it, and **Save card**. Only then does it replace the first
card, and the second card is removed. **Cancel** changes nothing.

You can also change the selected card's name and picture in Settings, or expand **Advanced launch and close
settings** for the original step grid and name lists. **Save card** applies those edits. If you move on with
unsaved edits, **Save** applies them first, **Discard** keeps the saved card, and **Cancel** keeps your edits open.
This choice also appears before starting Learn, a test or another guided edit.

**Discard edits** reloads the saved card and loses only the unsaved edits. **Undo last save** reverses the last
card save or addition made while this Settings window is open; undoing an addition removes that card. It restores
only that card, not global settings such as E6's longer closing grace. Save or
discard any current edits first. This one-step undo is cleared by deletion, reordering, external settings reload
or closing Settings. It is not a history of every change.

Card saves, deletion and reordering keep a previous-settings file in `C:\ProgramData\BayLauncher\backups`; the
newest 20 are kept. Settings > Tools > **Open the BayLauncher data folder** lets you find them (the `backups`
folder). They contain settings, not a
complete copy of the pictures. Use **Export settings and pictures...** for a full copy you can import through
Tools. Ask BA Custom Products for help with a settings-only backup rather than guessing which file to replace on
a working bay. A failed save leaves the previous configuration in use and keeps the edits available to correct.

### Extra apps with a card

Extra apps are optional. You can open a recording app such as OBS, a chat window, a browser, or another supported
app alongside the game. These are examples, not the only choices. Keep the game's own opening and closing group
separate from optional companions.

1. Start with a working game card. To keep that card simple, choose **Duplicate**, then name the copy something
   guests recognise, such as **Golf + Video** or **Golf + Chat**.
2. In **Programs to open**, expand **Also open an app or website (optional)** and choose **Add app or website…**.
3. In **Choose what to open**, enter a name and choose **App or website in my normal browser** for an ordinary
   program or browser link. Choose **Website panel (Preview)** for the separate built-in website window below.
   Extra program arguments are for ordinary apps that need them, not website panels.
4. **Screen, size and position:** choose how the supported app's window should open. Read the mode's capability note;
   a normal browser link and its manual PiP controls are different from a built-in website panel.
5. **Opening and closing:** choose when it starts and both closing choices explained below.
6. Choose **Apply to card draft**. This returns the changes to the card builder; it has not saved the card yet.
   Review and choose **Try this card…**, finish the test, then choose **Save card**.

Use **Edit app and layout…** to adjust an extra or **Remove** to take it out of this card. Removing an entry does
not uninstall or close its app. **Cancel** leaves the card draft as it was before that editor opened. Changing a
duplicate does not change the original card.

For example, Multisport can remain on the projector while entertainment uses an otherwise unused TV. An OBS
companion opens OBS itself; opening it does not start recording or streaming, or automatically extract its preview.
A chat companion is an ordinary app window. Sign-in, playback, recording and game readiness remain things to
check in those apps.

#### A website in a floating panel

Choose **Website panel (Preview)**, then paste the site's full `https://` address into **Website address**. Use the
normal website, such as a sports provider's watch page; this is not a replacement subscription or a universal video
player. One built-in website panel can be configured on a card in this first version. If an earlier panel was deliberately
kept open, close that panel before starting a different panel card: the new card leaves an already-open helper alone.

Website panels require **When the game ends, also close any other program that opened during the game** to be off in
the card's advanced settings, with browser programs kept out of the card's opening, closing, game-ending and
must-be-closed-first lists. This keeps the **Open in browser** fallback separate from the card's automatic cleanup.
The companion editor cannot see those card settings: a conflict shows when you choose **Save card**.

On **Screen, size and position**, choose the projector or TV. **Show website above the game (floating)** is selected initially: it
requests a window above ordinary game windows. Choose a corner and adjust its size, then check the illustration.
If the intended screen is not selected, choose it explicitly. For a website on the other screen without floating
above its windows, choose **Normal website window** instead.

The initial closing choices open the panel after the main card starts, leave golf running if the panel exits, and
ask the panel to close normally when the card ends. Review those choices, choose **Apply to card draft**, test the
whole card and **Save card**. The saved screen, size and position belong to that card. No Windows setting or separate
window-pinning utility is needed to request this layout.

The panel has its own address field, **Go**, **Back**, **Reload**, **Copy link**, **Open in browser** and **Close**. Move and resize
it as an ordinary window. Its own controls remain outside the webpage. Opening a website does not automatically
turn it into video-only PiP; use the site's normal playback controls and test its fullscreen button within the panel.
A Play click may still be needed. Changing the displayed page does not replace the card's saved website address. If **Keep this app open** is selected, the built-in panel can remain after golf ends while
BayLauncher is still running; it closes if its verified BayLauncher owner exits or becomes unavailable.

#### Sports and streaming websites

YouTube, Netflix, NFL services and other sports providers are examples to try, not a supported-service list. Their
sign-in, subscription, location, device and protected-video rules still apply. A page can open successfully while its
video cannot play. Google account sign-in is not supported in this embedded web panel; other services may also need
a normal supported browser. Use **Open in browser** if the panel cannot handle the site. That opens the regular
browser route; its window layout, native PiP and closing remain manual.

The panel does not open website popups, downloads or JavaScript alert/confirm/prompt dialogs. It asks before granting a website permission. Some legitimate
TV sign-in or location checks depend on those capabilities and may need the normal browser. If WebView2 Runtime is
missing or the panel cannot start, read its message and use **Open in browser** or close it. A Microsoft download-page
button is available when the runtime is missing; the panel does not install it automatically. The game can
continue. Neither a panel-start result nor a returned cards screen proves playback or a successful sign-in.

### Saved layouts and floating windows

The companion editor offers these window choices:

- **Let the app choose** (for the website panel: **Let the panel choose its window**): leave the app's own size and
  position alone.
- **Saved app window:** choose a screen and a size/position to restore when this card starts, where the app supports it.
- **Floating app window** (for the website panel: **Show website above the game (floating)**): use a supported app
  or built-in website panel above ordinary windows, with the card's saved size and position. It is not a
  target-specific guarantee over only one named program. For the website panel, **Normal website window** is the
  saved size and position without floating.
- **Browser picture-in-picture (manual):** use the browser's floating video controls. BayLauncher does not automatically
  set that panel's screen, size or position, or close its browser for you.

The built-in website panel can use saved or floating placement. An external website link opens in the normal browser
and has no automatic saved-window placement or browser closing.

For a saved or floating window, choose **Screen**, then adjust **Width**, **Height**, **From left** and **From top**.
The screen illustration and corner buttons help you place it. You can drag the illustration or use the controls
with the keyboard. The percentages describe the selected screen's available area, so the layout can adapt when its
resolution changes. Every card keeps its own layout after **Save card** succeeds.

An already-running or protected app is left alone. BayLauncher may be unable to move an app that manages its own
window or uses a shared browser process. Read the result instead of assuming that opening the app also restored its
layout. If the saved screen is unavailable, its optional extra is skipped and the saved layout is kept; it is not
silently moved over golf. Edit the companion to choose another screen, then try and save the new choice.

Moving an app during play does not silently replace its saved card layout. To change the saved layout, edit the
card, adjust its companion, apply the draft and save the card. Cancelling the editor discards draft changes; it
cannot undo a manual move you have already made in another app.

#### Watch video while you play

For the built-in route, add **Website panel (Preview)** to the card as explained above. BayLauncher can request
its saved screen, size, position and floating mode without the browser's PiP menu. The full website stays available;
actual video, account access and controls depend on that provider.

For the normal-browser route, open the video in a supported browser, start playback and use that browser's
**Picture-in-picture** command. Drag and resize its floating panel, then click back into golf. Closing the PiP panel
can leave the browser open, and hiding it does not necessarily stop playback. BayLauncher does not automatically
restore a normal browser's PiP position.

Floating windows need a compatible game display mode. If the game covers the extra window, try the game's own
windowed or borderless mode and test it again. BayLauncher does not change that game setting for you. Check that you
can return to golf after using the video's controls and that the game still plays smoothly. Keep the normal desktop
escape directions available while testing.

### What closes with a companion app

The two choices are independent:

1. **When this app exits:** **Leave the other apps running** keeps golf and the other companions going. **End this card and close its selected group**
   asks to end the game and close the selected group after BayLauncher observes this owned app actually exit.
   Minimising a window, hiding a video panel or returning a PiP video to its tab is not necessarily an app exit.
2. **When this card ends:** **Keep this app open** leaves the companion running. **Ask this app to close normally** asks a
   supported app started by this card to close normally. It does not force a recording app to stop or dismiss its prompts.

For example, you can choose: "Closing OBS leaves golf running; ending golf asks OBS to close." Another choice is:
"Closing this companion ends the card; ending the card leaves this companion open." Review both sentences before
saving. Unsupported automatic close or exit tracking is unavailable; a browser opened through a website link is
left open for you to manage. Personal windows that were already open and protected Windows/browser programs stay
untouched.

If an app remains open after a normal close request, review its prompt or finish that work yourself. An open app
does not prove that a recording was saved, and a returned cards screen does not mean every companion was closed.
Keep-open results and could-not-close results describe different outcomes. BayLauncher also requests restoration of
window presentation that it changed, so keeping an app open is separate from keeping it pinned above other windows.
If that cleanup cannot be confirmed, use **Retry companion cleanup** and read its result. That action can restore a
kept-open app's presentation without closing it.

#### Check the whole combination

Use **Try this card…** once you have reviewed the draft. Confirm the game's connection and playable screen, the
companion's screen/size/position, and actual playback or recording separately. Then check a normal game exit, the
back-to-games button and the companion's own exit choice. Start the card again yourself to check that its saved
layout restores. Stop the test before saving. A placement result is not a playback or launch-monitor connection check.

### Learn: add the game's programs to the close list

A launcher can open a game, connector and other helpers. Learn compares the running programs before and after a
start. It cannot tell on its own whether every new program belongs to your game.

1. Close unrelated programs you do not need for the test. In Settings' advanced editor choose **Learn...**; in the
   builder choose **Learn by opening this card...**.
2. **1. Start card** notes what is already running, then uses the normal game engine to start the card. Wait until the game has reached
   the screen you want, signing in or clicking through as needed.
3. Choose **2. Find new programs**. New entries start unticked; existing close-list names and enders stay selected
   when found. Protected programs are not offered. Tick only programs that belong to the game, and keep crash
   reporters, installers, updaters and unrelated utilities out of the list.
4. **3. Apply selection and stop test** merges the selected names with the existing close list and enders, then
   uses the normal cleanup. Only after the test stops are those reviewed names passed back to the draft. If
   cleanup reports a problem, use **Stop test / retry closing** and resolve it before continuing.
5. Review the resulting rows. Learn does not decide which program should end the session or save the card for
   you. Use **Test card...** to check the finished group, then save when the result and behavior are right.

An empty result can mean the programs were already running before Learn started. It does not prove the close list
is complete. The recorded results are a snapshot: a helper that opened and exited before **Find new programs**
may not appear.

### Test card: check a full visit to this game

In the builder, use **Try this card...** to test its draft before saving. In Settings, **Test card...** asks you to
resolve any unsaved card edits first, then tests the saved card. Both use the normal launch, wait, retry,
monitoring and close engine. Running a test does not save the builder's draft, and it does not certify that a
game is connected or ready for a guest. Check the game itself and the result shown in the test window.

1. Choose **Start card test**. Expect the right programs in the right order and then the game's visible window. Check that the
   launch monitor connects and the game can reach its normal playing screen yourself.
2. Quit the main game normally. Expect its configured closing group to exit and the cards to return. Look for
   leftover connectors or launchers; add only the ones that belong to this game if anything was missed.
3. Start it again. Use the bay's back-to-games key or button and confirm **Yes, end it**. Expect the same group to
   close and the cards to return. A second start must work without using Task Manager to clear leftovers.
4. For E6, start a sport and use **Exit Game**. Expect the E6 menu to stay open. Close the E6 launcher to return to
   the cards. Repeat with the back-to-games button while a sport is running; the sport closes before its launcher.
5. If opening fails, check the program location and window wait. **Stop test / retry closing** requests normal
   cleanup; if startup is still waiting, the stop waits for normal startup, including its usual retry, to finish.
   If closing fails, read the
   problem, correct the cause and retry closing. Do not call a test successful just because its window appeared.

Read the final result: it reports that the engine returned and whether any listed program names are still
running. This check cannot find a missing helper that was never on the list. The daily log in Settings > Tools >
**Open the logs folder** gives more detail. A protected, elevated or unrelated background utility must not be
added just to make a test pass. **Help / desktop recovery** opens the local escape directions.

Closing the test window while its game is active asks what to do: **Yes** requests normal cleanup before closing,
**No** closes only the controls and leaves the game running, and **Cancel** keeps the controls open. If a stop is
already pending, it continues when you close only the controls. Closing the window does not save the card. End
the game before saving or making more card changes.

### Advanced settings and safe close lists

- **Must be closed first** closes the named programs before starting the card, and again if they start while the
  game runs (except a name that is also one of the card's own programs). If they are not gone three seconds after closing, the card is not started ("Could not close ... first").
  Use it only for known game leftovers, never for Windows, launch-monitor maintenance or unrelated work.
- **When the game ends, also close any other program that opened during the game** is an optional wider cleanup
  setting. Leave it off unless you have reviewed why this particular card needs it. It can include unrelated new
  windows opened during play, but not programs staff opened from the staff Desktop during the game. It does not close
  programs that were already running before the card was clicked,
  and it is skipped when BayLauncher adopts a game that was already running. Recipes and Learn do not turn it on
  automatically.
- **Add from a folder...** finds program names in a folder and its subfolders. Review the results; a folder can
  contain programs that should stay open. Recognised crash reporters, updaters and setup tools are skipped.
- Settings > General controls how long programs get to close by themselves before being forced (a program closed
  by force is closed together with the programs it started). For E6 use at
  least **30 seconds**; the E6 recipe raises a shorter setting to 30. Enders are closed after the other listed
  programs, so the E6 launcher is last. Trying or learning an unsaved E6 recipe also gives it at least 30 seconds,
  while leaving the saved global setting alone.
- Never add firmware updaters, launch-monitor maintenance/configuration utilities, crash reporters such as
  `UnityCrashHandler64`, system programs, elevated programs or unrelated background utilities to the close group.
  A game's dedicated connector such as `GSPconnect` is different: include it when it belongs to that game.
- Windows programs, command and PowerShell windows, Python, Microsoft Edge/WebView2 and protected programs are
  never closed by BayLauncher. Other browsers (Chrome, Firefox and others) are not protected: a browser on a close list
  closes every window of that browser. Do not run the launcher as administrator to work around this protection.
- If a close-listed program is already open with a window when you click the card, BayLauncher may bring it
  forward as the running game. Windowless leftovers are closed before a fresh start. Keep unrelated always-on
  utilities off the list, and do not click again while **Opening ...** is showing.

---

## Chapter: Recipe: GSPro with ProTee AutoStart

For bays with a ProTee VX that start GSPro through ProTee Labs. ProTee AutoStart is a free BA Custom Products tool that
clicks through ProTee Labs and GSPro to the range by itself:
[Protee-VX-Gspro-Smart-Start-up on GitHub](https://github.com/DiyGolfGuy/Protee-VX-Gspro-Smart-Start-up).

### Before you start
- GSPro opens normally from ProTee Labs on this PC.
- ProTee AutoStart is installed. Turn off its own "start with Windows" option, and in Task Manager > Startup apps
  disable it, so it only runs when the card starts it.
- Neither ProTee Labs nor GSPro is set to "Run this program as an administrator" (right-click the program > Properties >
  Compatibility). BayLauncher cannot close a program that runs as administrator.

### The card

1. Settings > Cards > **Add card**. Give it a name such as "GSPro" and choose a picture.
2. On **Programs to open**, choose the GSPro with ProTee AutoStart recipe and browse to ProTee AutoStart's program.
   Its one open step uses **Arguments** `/run` (skips AutoStart's 5-second countdown), **Wait for** `GSPro`, and
   **Timeout (s)** `660` (AutoStart gives up after 600 seconds; this allows a minute more). Do not add another open
   step for ProTee Labs or GSPro when AutoStart already opens them.
3. On **Programs to close**, keep GSPro, `GSPconnect`, ProTee Labs and AutoStart ticked under **Closes with the
   card**. Use **Learn by opening this card...** to review anything else this bay starts. `GSPconnect` has the window
   title "ProTee United VX"; if it stays open, ProTee Labs can think GSPro is still running on the next launch.
4. The setup makes no single program the one that ends the game, so closing GSPro, ProTee Labs or the connector
   ends the game and closes the rest. Leave it that way.
5. Optional: on **Clicks to get in**, **Wait for the launch monitor** can add a ProTee check, but AutoStart 2.3.0 and
   later already waits for Connected itself.
6. **Review and try it** > **Try this card...**, then finish the test and **Save card**.

A working close list looks like: `GSPro, GSPconnect, ProTee Labs, ProTeeAutoStart`. If AutoStart runs as an AutoHotkey
script, it shows as AutoHotkey (for example `AutoHotkey64`) instead.

**Let AutoStart finish.** From version 2.3.0, AutoStart (VX Smart Start-up) waits for the ProTee United VX window to
say Connected, and if it does not within two minutes it closes GSPro, the connector and ProTee Labs and starts
ProTee Labs again. Normally a card program closing ends the card, so on **Programs to open**, under **A program that
finishes the start by itself**, choose **Yes: ProTeeAutoStart** (the card builder's ready-made setup does this for
you, as do the first-time setup and **Watch me start it**). While AutoStart is still working (at most 30 minutes from
when the card is running), a program it closes and opens again does not end the game. Once it has finished, closing
GSPro ends the game as usual. A card made with an older BayLauncher may not have it: open the card with **Edit with
guide...** and choose it, or untick AutoStart's own "Wait for Connected" on that bay.

### Check it

Expect **Opening GSPro**, then the GSPro window. Check the ProTee connection and reach the range yourself: a window
wait does not check those. Quit GSPro normally and check that the connector, ProTee Labs and AutoStart close too.
Open again and quit ProTee Labs: that ends the game too. Finally open again, press the back-to-games button and
choose **Yes, end it**. Each route should bring the cards back, and the next launch should work without clearing
leftovers by hand. Leave the card unchanged if a known working bay uses a different program name; check its actual
programs before changing it.

---

## Chapter: Recipe: TruGolf Multisport

For TruGolf's E6 Product Launcher, where each sport is its own program. Leaving a sport (Exit Game) should go back
to the launcher's menu, and only closing the launcher should bring the cards back.

### The card

1. Settings > Cards > **Add card**. Name it (for example "SPORTS") and choose a picture.
2. On **Programs to open**, open **Ready-made setups**, choose **TruGolf Multisport / E6 Product Launcher**, **Use
   this setup...** and pick `E6 Product Launcher.exe` (normally in `C:\Program Files\E6 Product Launcher`). The open
   step waits for `E6 Product Launcher`, up to 120 seconds. Start only the launcher here; guests choose their sport
   from its menu.
3. On **Programs to close**, the setup has ticked `E6 Product Launcher` under **Closes with the card** and **Ends the
   game**, and every sport it found in `C:\Program Files\E6 Product Launcher\Products` and in TruGolf's separately
   installed games under `C:\Program Files\TruGolf` under **Closes with the card** (its message says how many).
   Untick a sport you do not offer; add a missing one with **Find programs in a folder...** on its folder (see below).
   Leave **Ends the game** ticked for **E6 Product Launcher only**. A sport ending must leave the launcher menu
   running.
4. Review any other programs with **Learn by opening this card...**. Leave the wider **also close any other program**
   option off while you build and test the named group; it is not needed to close sports that are listed correctly.
5. **Review and try it** > **Try this card...**. Test a sport's **Exit Game**, the launcher closing, and the back button
   as described below. Finish the test, then **Save card**.
6. Check Settings > General > **Seconds a program gets to close before it is forced** is at least `30`. The E6
   recipe raises a shorter value to 30; it does not shorten a longer value. This is a setting for all cards. The
   sport closes first and the E6 launcher last, giving it time to finish its normal shutdown. TruGolf keeps its
   license on this PC; avoid forcing the launcher closed early. If its license needs recovery, follow TruGolf's
   unbind and activation process or contact BA Custom Products for help.

### Finding the sports' program names
1. Open File Explorer at `C:\Program Files\E6 Product Launcher\Products`. Each sport has its own folder.
2. In each sport's folder, the sport's program is a file of type "Application" (skip `UnityCrashHandler64` and any
   set-up or configuration tool). Its name without ".exe" goes on the close list (for example `Hoops`, `Cornhole`).
3. Sports installed separately (for example TruGolf's shooting games) live in their own folders under
   `C:\Program Files\TruGolf`. Add them the same way.

Never add: `CefSharp.BrowserSubprocess` (the launcher's built-in browser, which keeps you signed in; it closes with the
launcher), `UnityCrashHandler64`, `FirmwareUpdater` (closing it during an update can harm the device), set-up or
configuration tools, or anything from TruFlight utilities.

An example close list from a working bay: `E6 Product Launcher, E6MultiSport, MultiSport, Quarterbacks, Cornhole,
Field Goal Frenzy, Hoops, Inside Heat, WildWest, Wilderness Hunter`.

### Check it

Open the card, start a sport and use **Exit Game**: expect the launcher's menu, with no BayLauncher cleanup of that
menu. Close the launcher: expect the cards back. Start a sport again and use the back-to-games button: expect the
sport and its game helpers to close, then the launcher, then the cards. Open the card once more to check that it
starts normally and TruGolf's activation is still intact. A sport returning straight to the cards usually means
it was made an ender, or no explicit launcher ender was set.

---

## Chapter: The back-to-games button

During a game, one button ends it: a key combo on a keyboard, or a button on a BA control box (or any box that sends a
key).

### Set it
1. Settings > **General** > Back-to-games combo > **Change...**.
2. Press the keys (or the control-box button) you want. BayLauncher shows what it captured.
3. **Save**. The combo works from then on. (A new bay starts with Ctrl+Alt+Home.)

Use a key with Ctrl, Alt, Shift or the Windows key, or a lone F13 to F24 (some RF control boxes send those). A plain key
and Shift with a letter or number are refused (typing a capital letter would end the game). If another program already
uses the combination, Windows does not give it to BayLauncher, and BayLauncher says so: choose another one.

(Picture in the guide: Settings, the General tab. (1) The keys that end a game now. (2) Change: press it, then press the new keys or your control box button. (3) Save. (4) Change the staff PIN.)

### Use it
- Press it during a game: **End this game?** appears, with **Yes, end it** and **No, keep playing**.
- Press it a second time, or choose **Yes, end it**: everything on the card's close list closes and the cards come back.
- No answer: the question closes by itself after a few seconds (Settings > General) and the game keeps running.

---

## Chapter: Screens and the look

### Screens
Settings > **Screens** lists every screen Windows knows.
- **Identify all screens** shows a big number on each screen, so you know which is which.
- Select the screen that should show the cards and press **Use for the carousel**. It is saved and used at once.
- **What each other screen shows:** its own pictures if you chose some (with no BA branding); otherwise the BA
  background chosen in **Look**; or nothing, when **Look** uses your own pictures or plain dark behind the cards, or
  after **Show nothing here**.
- **Your own pictures on a screen:** select the screen, **Choose pictures...** (one or more PNG or JPG). With more than
  one, they change every 15 seconds to start. **Picture shape**: **Whole picture (black bars)** or **Fill the screen
  (may cut off)**. **Change picture every (seconds, 0 = never)**. **Darken (carousel screen)** darkens your pictures
  behind the cards. **Save screen** keeps the shape and timing.
- **Pictures for the screen with the cards** become the background behind the cards (**Look** then says **My own
  pictures (no BA branding)**).
- **Show the Look background here** takes a screen's own pictures away, so it shows what **Look** puts on the other
  screens. **Show nothing here** keeps a screen empty.
- Classic BA Custom Products keeps the original whole artwork, faded on other screens and darker behind the cards, so
  its QR code stays readable. The other BA backgrounds fill the screen and carry a small BA logo, name and
  bacustomproducts.com panel.

(Picture in the guide: Settings, the Screens tab, on a PC with one screen. (1) The screens Windows knows. (2) Identify all screens shows a big number on each screen. (3) Use for the carousel puts the cards on the selected screen. (4) Choose pictures... puts your own pictures on the selected screen.)

### The look
Settings > **Look** changes how the cards look. Try options and watch the preview; nothing changes on the cards
screen until you press **Use this look** (**Undo** goes back).

(Picture in the guide: Settings, the Look tab. (1) Layout. (2) Card size. (3) The background behind the cards: one of the BA backgrounds, My own pictures (no BA branding) or Plain dark. (4) The PIN pad's style. The preview on the right shows your choices; Use this look, further down on the left, puts them on the cards screen.)
- **Background behind the cards**: one of the ten BA Custom Products backgrounds (Classic BA Custom Products, three
  photo-style scenes: Midnight simulator, Golden-hour links, Mountain valley, and six drawn backgrounds in full 4K:
  Green contours, Night range, Dusk hills, Ball close-up, Yardage book, Fairway stripes), **My own pictures (no BA
  branding)** or **Plain dark (no picture)**. A BA background also shows on the other screens that have no pictures of
  their own. For your own pictures, choose them in **Screens** (select the screen with the cards, **Choose
  pictures...**), then pick how they show: **Picture, darkened**, **Picture, blurred** or **Picture, dark edges**, and
  **Darken the background**. The preview shows your choice. **Use this look** saves it; **Undo** discards unsaved look
  changes.
- **Layout**: Carousel (big middle card), Row (all cards the same size), or Grid (rows of cards).
- **Card size**: Small, Medium or Large.
- **PIN pad style**: Classic, Round (phone style) or Minimal.
- **Highlight colour** for the selected card and the PIN pad's OK key.
- **Show the "click to play" hint** under the cards.

---

## Chapter: Turning BayLauncher on and off for an account

"On" means this Windows account starts straight into the cards at sign-in, with no desktop or taskbar. It is set for
one account at a time. Use the account the bay signs in with.

### Turn it on
1. Sign in to the bay's account.
2. Start > BA BayLauncher > **Turn on BA BayLauncher for this account**. A black window lists what it did (ending with
   "Done. Sign out and back in..."; press any key to close it), and a **Restore Windows Desktop** shortcut appears on
   that account's desktop.
3. Restart the PC (or sign out and sign back in). On a PC that signs in by itself, restart: after a sign-out Windows
   asks for the account's password. The cards fill the screen.

### Turn it off
1. Get to the desktop (see [Getting back to the Windows desktop](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-the-desktop.md)).
2. Run **Restore Windows Desktop** (the desktop shortcut, or Start > BA BayLauncher). It is safe to run twice.
3. The next sign-in is the normal Windows desktop. BayLauncher keeps running until you sign out, so the cards can
   still come back after 10 idle minutes until then.

### While it is on
- If BayLauncher is closed or crashes, it starts again by itself. If that happens three times within two minutes, the
  normal desktop starts instead, until the next sign-in.

---

## Chapter: Getting back to the Windows desktop

There is always a way back. Keep this page handy for staff.

1. **Staff PIN**: the lock button (top right) > PIN > **Desktop**. After 10 minutes without anyone using the PC, a one-minute
   countdown shows, then the cards come back by themselves. Move the mouse to stay. Nothing you opened is closed.
2. **Ctrl+Alt+Del** > Task Manager > **Run new task** > type `explorer.exe` > OK. The full desktop and taskbar appear.
3. **Restore Windows Desktop** (desktop shortcut, or Start > BA BayLauncher): turns BayLauncher off for this account from
   the next sign-in.
4. **SAFE.txt**: create an empty file named `SAFE.txt` in `C:\ProgramData\BayLauncher`, then sign out and back in. You
   get the normal desktop. Delete the file and sign in again to go back to the cards.

(Picture in the guide: Way 1, the staff PIN: the PIN pad behind the lock button, and the staff menu that follows it. (1) Type the staff PIN. (2) OK. (3) Cancel goes back to the cards. (4) Desktop opens the normal Windows desktop. (5) Settings opens BayLauncher's settings.)

### The staff PIN
- 4 to 8 digits. After 5 wrong tries the PIN pad locks for 5 minutes. Wrong tries add up until the right PIN is
  entered (also across restarts); tries older than an hour are forgotten. **OK** with nothing typed uses no try.
- Change it in Settings > General > **Change the staff PIN...**.
- The PIN pad, and the staff menu after it, close by themselves after 30 seconds without input.
- The lock button waits while a card is starting or closing. During a game it works when the cards screen can be
  seen; when the game covers it, end the game first (back-to-games button), or use Ctrl+Alt+Del (way 2). **Desktop**
  leaves a running game running.
- The times (10 minutes, one-minute countdown, 30 seconds) are the starting values: Settings > **General** changes
  them.
- **Forgot it?** From the desktop (way 2 above), choose Start > BA BayLauncher > **Reset the staff PIN** and type a new
  one twice. The cards use it within seconds.

---

## Chapter: Moving your settings to another bay

Settings > **Tools** > **Export settings and pictures...** saves one file with your cards, look, screens, the General
settings, staff PIN and pictures. On the next bay: Settings > Tools > **Import settings and pictures...** and choose
that file. Importing replaces that PC's settings; it asks **Keep this PC's staff PIN?** (**Yes** keeps this bay's PIN,
**No** uses the exported one). The old settings file is kept as `config.backup-<date>.json` in
`C:\ProgramData\BayLauncher`.

(Picture in the guide: Settings, the Tools tab. (1) Export settings and pictures. (2) Import settings and pictures. (3) Open the logs folder. (4) Run the first-time setup again.)

After importing, check each card's program locations: a program installed in a different folder on the new PC must
be chosen again with **...**. Screens are matched by Windows' screen names, so check Settings > Screens too.

---

## Chapter: Troubleshooting

**Windows will not run the setup, or blocks BayLauncher**
- "Windows protected your PC": choose **More info** > **Run anyway** (only for the file from the official link).
- A message that names Smart App Control, with no Run anyway: that Windows 11 protection is on, and it does not run
  unsigned programs it does not know. It cannot allow a single program. [Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md) has the steps
  and what to know first, under **If Windows warns about the setup or blocks it**.
- The browser will not keep the download, or an antivirus program removes it: see the same section. It also shows
  how to check that your file is the one BA Custom Products published.

**The setup says "ERROR: The process ... not found."**
- Normal, not a failed install: the setup first closes any running BayLauncher, and "not found" means nothing was
  running. Wait for **Completed**, then **Next**. See [Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md), **While it installs**.

**A card does not open, or shows a problem after a while**
- Open Settings > Cards and check each open step's program (**...**) and **Wait for**. A wrong Wait for makes the card
  wait until its timeout, then try once more, so "Opening ..." can show for about twice the timeout. While it shows,
  the lock button and the back-to-games button wait (a press is not saved for later); Ctrl+Alt+Del > Task Manager
  always works.
- Start the game once by hand to make sure it works on this PC.

**A game does not close at the end**
- Its program is missing from the close list. Use **Learn...** again, or add the name by hand.
- The program runs as administrator. Turn that off in the program's Properties > Compatibility.

**Clicking a card only brings back an old window**
- A program from its close list is still open with a window from before, so BayLauncher treats it as the running
  game. Close it (or close it in Task Manager), and take helpers that stay open (utilities, connectors you do not
  need) off the close list.

**A second card will not open while a game is running**
- Only one card runs at a time. Put everything a game needs (the launch monitor's software, any connector and the
  game) on one card: see [Cards and Learn](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/cards-and-learn.md).

**The start-up clicks stop, or a click comes too early**
- Settings > Cards > **Edit with guide...** > **Clicks to get in** shows every click with its picture.
  **Test card...** says which click stopped and why; the log has the same line.
- "The screen never showed ..." or "The screen never looked the way it did when the click was recorded": the
  game's menu changed (often after an update) or a notice came up. The log line lists the words BayLauncher read
  and names a picture of what it saw in the logs folder. Use **Teach this click again...** on that click, or add
  the notice's button words under **Notices to click away**.
- A click that comes too early: on **Clicks to get in**, make **Wait before this click** longer for that click, or
  make the settle time at the top of the page longer (one second is the start).
- "Windows did not accept the click": the program runs as administrator. Turn that off in its
  Properties > Compatibility.

**The back-to-games button does nothing**
- It only works while a game from a card is running. Check the combo in Settings > General (**Change...** and press
  the button again).

**The bay starts to a black screen**
- Use Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`, then see
  [Getting back to the Windows desktop](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/back-to-the-desktop.md).

**Forgot the staff PIN**
- Get to the desktop with Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`, then Start > BA BayLauncher >
  **Reset the staff PIN**.

**Where are the logs?**
- Settings > Tools > **Open the logs folder** (`C:\ProgramData\BayLauncher\logs`). One file per day, kept 30 days. They
  record what BayLauncher did, never the PIN.

---

## Chapter: Privacy and safety

### What BayLauncher does not do
- BayLauncher keeps its settings, card pictures and logs on this PC and has no built-in HTTP upload of those files.
  Optional companion apps and websites that you choose to open can use the network and their own accounts and privacy
  settings. BayLauncher does not inspect their page, chat, video or recording content.
- It sets no Windows policies, blocks no keys and installs no services or drivers.
- It does not alter the games' files or settings. It starts their configured programs and follows their closing
  choices; optional companion layouts can move and resize supported windows.
- Day to day, nothing runs as administrator.
- It makes mouse clicks only on cards where staff recorded start-up clicks, only inside those cards' programs, and
  only while such a card starts. **Watch me start it** notes which programs start (their file locations and
  start-up options) and where the left mouse button is clicked, from the moment staff start a recording until
  **Ready** or **Cancel**. It does not read the keyboard, uses no keyboard or mouse hook, and never blocks input.
  Small pictures of the clicked spots are kept with the card pictures on this PC.
- To know when a game's screen is ready, it reads the words in the windows of the card's own programs with the
  text reader built into Windows, on this PC: while staff record or teach a click, and while such a card starts.
  Only the words of the clicked screens are kept in the card. Nothing is sent anywhere.

### What it stores, and where
- The program: `C:\Program Files\BA Custom Products\BayLauncher`.
- Settings, card pictures and logs: `C:\ProgramData\BayLauncher`. These files have no built-in network upload.
- The optional website panel requests a private browsing session and uses its own folder for each run under
  `%LOCALAPPDATA%\BA Custom Products\BayLauncher\WebsitePanelPreview\profiles`. It never borrows or copies a personal
  Edge or Chrome profile. Local browser folders can remain after closing; this is not a secure-erasure feature.
  Use **Open in browser** only when you intend to use that normal browser's own profile and sign-in. Consider who
  uses that browser before signing into a shared bay PC.
- The staff PIN is stored only as a salted hash, never as the digits. Logs record each PIN attempt, never the digits.
- When a start-up click cannot be made, a picture of that program's window as BayLauncher saw it, in the logs folder
  (`click-not-made-...jpg`; the newest ten are kept), so staff can see what went wrong.

### What it changes in Windows
- Only when you choose **Turn on BA BayLauncher for this account**: that one account's sign-in program (its "shell"
  setting) points at BayLauncher, and a **Restore Windows Desktop** shortcut goes on that account's desktop.
  **Restore Windows Desktop** puts it back.
- A Start menu folder, BA BayLauncher, and an entry in Settings > Apps > Installed apps.
- Every account on the PC may write to `C:\ProgramData\BayLauncher` (a folder permission set when installing), so
  settings can be saved without administrator rights.

### Programs it never closes
Windows' own programs (Explorer, Task Manager and everything in the Windows folder), command and PowerShell windows,
Python programs, shared Microsoft Edge/WebView2 processes and programs that run as administrator stay outside the
normal game cleanup. BayLauncher can normally close its own website-panel window and release that window's browser
control; it does not force-kill every Edge or WebView2 process. Anything already running before a card was clicked
is not closed by the "also close any other program" option.

The optional website panel contacts the websites you open and their services, using those sites' own network and
privacy behavior. This is separate from the local launcher settings.

---

## Chapter: Reporting a safety concern

If you think BayLauncher could harm a PC, lock someone out, or behave in a way this guide does not describe, please
contact BA Custom Products through [bacustomproducts.com](https://www.bacustomproducts.com/) and describe what
happened and on which version. Please contact us before posting details publicly, so a fix can go out first.

Only download BayLauncher from the link on bacustomproducts.com or from this page. Each release lists the setup
file's SHA-256 checksum so you can check the file is the one BA Custom Products published;
[Installing](https://github.com/DiyGolfGuy/BayLauncher/blob/main/guide/installing.md) shows how.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
