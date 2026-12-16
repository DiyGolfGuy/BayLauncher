BA BayLauncher manual for AI assistants, part 2 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 2: BayLauncher in plain words

## What it is, in one minute

A golf-simulator PC usually starts to the normal Windows desktop. Someone then has to open the launch monitor's
software, maybe a connector, then the golf game, click through the game's menus, and at the end close everything
again so the next guest starts fresh. Guests click the wrong things, close half of it, or end up on the desktop.

BayLauncher replaces that with big picture cards on the screen. A guest taps the card **Play Golf** and BayLauncher
opens every program that game needs, in order, waits for each one, can wait until the launch monitor's software says
it is connected, can click through the game's menus to the range, and puts the game in front. When the game is over,
one button (a key combination on the keyboard, or a button on a BA control box) asks **End this game?**, closes every
program of that game, and brings the cards back. Staff get to the normal Windows desktop and to Settings with a PIN.

It is a normal Windows program. It installs into Program Files, keeps its settings in `C:\ProgramData\BayLauncher`,
and changes nothing about how Windows or any account starts until staff choose **Turn on BA BayLauncher for this
account**. It blocks no keys, sets
no Windows policies and never runs as administrator after installing. When it is not running, the PC is a normal PC.

## The two ways BayLauncher can run

1. **In a window (for setting up and trying things).** Start > BA BayLauncher > **BA BayLauncher in a window (setup and
   testing)**. The cards appear in a normal window you can move and close. Windows starts as usual. Use this while
   building cards, or on a PC where you do not want the cards to take over. (On an account where BayLauncher already
   runs full screen, this shortcut brings the full-screen cards back instead of opening a window.)
2. **As the bay's screen ("turned on" for an account).** After **Turn on BA BayLauncher for this account**, that one
   Windows account starts straight into the cards when it signs in: no desktop, no taskbar. If BayLauncher is closed
   or crashes, it starts again by itself. Staff reach the desktop with the PIN. **Restore Windows Desktop** turns
   this off again from the next sign-in.

Most bays: install, build and try the cards in a window, then turn it on for the bay's account.

## The words used in this manual

- **Card:** one big picture on the cards screen, for one whole game. A card holds the programs to open, the clicks
  and checks to make while it starts, and the programs to close when the game ends.
- **The cards screen:** what guests see: the cards, the background, and the lock button in the top-right corner.
- **Lock button:** the small button in the top-right corner of the cards screen. Staff press it and type the PIN to
  get the staff menu (**Settings** or **Desktop**).
- **Staff PIN:** 4 to 8 digits, chosen in the first-time setup.
- **Programs to open (open steps):** the programs a card starts, in order, for example the launch monitor's software,
  then the game.
- **Wait for:** a program name or words of a window title the card waits for before it goes on to the next program.
- **Programs to close (the close list, or closing group):** the programs closed when the game ends.
- **Ends the game (ender):** a program on the close list whose closing ends the game. Normally any ticked program
  with a window ends the game when it closes. For a launcher with several games (TruGolf Multisport), only the
  launcher is the ender, so leaving one sport goes back to the launcher's menu.
- **Start-up clicks:** clicks a card makes by itself while it starts, to get through a game's menus to the right
  screen.
- **Check (wait for the launch monitor):** a step among the clicks that clicks nothing: it reads one window (for
  example the launch monitor's software) and waits until it says a word such as Connected.
- **Notices to click away:** button words (such as Skip or Download Update) the card clicks whenever a notice that
  only comes now and then shows up while it starts.
- **Watch me start it:** the way to make a card by showing it: you start your game by hand once, and BayLauncher
  writes down the programs and your clicks.
- **Recipe / ready-made setup:** a filled-in card for a known combination (GSPro with ProTee AutoStart, TruGolf
  Multisport).
- **Back-to-games button (the combo):** the key combination, or control-box button, that ends a game. New bays use
  Ctrl+Alt+Home.
- **Try this card / Test card:** starts the card for real, as a guest's tap would, so you can check it before guests
  use it.
- **Learn:** opens a card and lists the programs that appeared, so you can add them to the close list.
- **Extra app (companion):** an optional extra program or website that opens with a card, such as a video, OBS or a
  chat window, kept separate from the game's own programs.
- **Website panel (Preview):** BayLauncher's own small window for showing a website next to or above the game.
- **Turn on / Restore Windows Desktop:** make an account start into the cards / make it start to the desktop again.
- **Watchdog:** a small helper that runs in place of the desktop on a turned-on account and starts BayLauncher
  again if it closes. After three closes within two minutes it gives up and starts the normal desktop.
- **SAFE.txt:** an empty file in `C:\ProgramData\BayLauncher`; while it is there, the next sign-in gets the normal
  desktop.
- **Export / Import:** one file with all cards, look, screens, PIN and pictures, for a backup or the next bay.
- **BA background:** one of the ten BA Custom Products backgrounds (with the BA logo / website), chosen in Settings >
  **Look**.
- **Own pictures:** pictures the person chooses for a screen in Settings > **Screens** (a background behind the cards,
  sponsors or a logo on other screens). They show with no BA branding.

## The ideas people most often get wrong

**One card is one whole game.** A card holds every program the game needs: the launch monitor's software, any
connector, and the game. Only one card runs at a time. A card for the launch monitor and another card for the game
will never both run: put both programs on one card (Settings > **Cards** > **Combine...** joins two cards).

**When one program of a card closes, the whole card closes.** If a guest closes the launch monitor's software or
the connector, the game ends and the cards come back. That is on purpose: nobody plays half a game. For a launcher
with several games, make only the launcher end the game (Part 4, TruGolf Multisport). For ProTee AutoStart, which
closes and opens GSPro by itself when the launch monitor does not connect, choose it under **A program that
finishes the start by itself** (Part 4).

**Do not add what a program starts by itself.** If ProTee Labs starts GSPro, the card opens ProTee Labs (or
AutoStart), not GSPro too. The programs started by others go on the close list, not on the open list. **Watch me
start it** sorts this out for you.

**Clicks are shown once, not placed by hand.** Start-up clicks come from **Watch me start it** (or the ready-made
GSPro clicks). Each click waits until its screen's words show, so a slow day is simply waited for.

**If a click cannot be made, the programs stay open.** The card does not close the game because a click missed:
staff or guests carry on with the mouse, and the log says why.

**Seeing a window is not the same as ready to play.** A card waits for windows, and a check can wait for a word such
as Connected, but only a person can see that the ball is read and the game plays. Try every card on the bay.

**The cards are not a lock.** BayLauncher is guidance: Ctrl+Alt+Del and Task Manager always work, and nothing is
blocked. It keeps guests on the right path; it is not security.

**Turning it on is per Windows account.** It takes over only the account that chose **Turn on BA BayLauncher for this
account**. Other accounts on the PC stay normal.

## A day on a bay with BayLauncher

1. The PC is switched on and signs in to the bay's account. The cards appear (on the screen chosen in Settings >
   **Screens**), with the background on the other screens.
2. A guest taps **Play Golf**. "Opening Play Golf" shows. The launch monitor's software opens, then the game. The
   card waits until the launch monitor's window says it is connected (if a check is set), then clicks through to the
   range. A strip asks guests to leave the mouse alone while it clicks; **Esc** stops the clicks.
3. The guest plays. The cards stay behind the game.
4. Time is up: staff or the guest press the back-to-games button. **End this game?** appears with **Yes, end it** and
   **No, keep playing**. Yes (or pressing the button again) closes everything on the card ("Closing Play Golf") and
   the cards come back. No answer within a few seconds keeps the game running.
5. The next guest taps a card. Everything starts fresh.
6. Staff need the desktop: lock button > PIN > **Desktop** (also during a game, if the cards screen can be seen; the
   game keeps running). The normal desktop opens. After 10 minutes without anyone using the PC, a one-minute countdown
   shows and the cards come back by themselves (nothing is closed). While a card is still starting or closing, the
   lock button waits; Ctrl+Alt+Del always works.
7. End of the day: shut the PC down as usual.

## Windows basics

The everyday Windows steps a setup needs, for people who seldom use a PC. (Windows 11; Windows 10 is much the same.)

- **The Start menu:** the Windows logo button on the taskbar at the bottom of the screen, or the Windows key on the
  keyboard. It first shows pinned apps. To find an entry, open Start and type its name: `BayLauncher` finds the ones
  with BayLauncher in their name (such as **BA BayLauncher in a window (setup and testing)** and **Turn on BA
  BayLauncher for this account**); for **Restore Windows Desktop**, **How to get back to the desktop** and **Reset the
  staff PIN** type those words. Or open Start, choose **All** (or **All apps**) and scroll to the folder **BA
  BayLauncher**, which holds them all. "Start > BA BayLauncher > ..." in this manual means that folder.
- **The downloaded setup:** File Explorer (the folder button on the taskbar) > **Downloads**, or Ctrl+J in the browser
  shows the downloads list; double-click `BayLauncher-Setup.exe`.
- **Two different "Settings":** **Windows Settings** (Start > the gear **Settings**, or Windows key + I) is Windows' own,
  for System, Apps, Accounts, Privacy & security. BayLauncher's **Settings** (window "BA BayLauncher settings") opens
  from the lock button with the staff PIN. This manual writes "Windows Settings" for Windows' one; plain "Settings"
  means BayLauncher's.
- **Is this an administrator account?** Windows Settings > **Accounts** > **Your info**: "Administrator" shows under
  the name. Installing needs one; if the account is not an administrator, Windows asks for an administrator's
  password when the setup starts.
- **Task Manager:** Ctrl+Shift+Esc, or Ctrl+Alt+Del and then **Task Manager**. If it opens small, choose **More details**.
  **Run new task** is at the top. **Startup apps** (on the left) lists programs that start with Windows: select one and
  choose **Disable** at the top.
- **The Ctrl+Alt+Del screen** (blue, with **Lock**, **Switch user**, **Sign out**, **Task Manager**): **Cancel** goes back
  if it was pressed by mistake. (The back-to-games button is a different combination: Ctrl+Alt+Home on a new bay.)
- **Switching windows:** when a game fills the only screen and hides BayLauncher's window, hold Alt and tap Tab until
  the BayLauncher window is picked, then let go. Or press the Windows key to show the taskbar and click the BA
  BayLauncher button on it.
- **Sign out or restart:** sign out with Start > the person's name or picture at the bottom left > **Sign out**; restart
  with Start > the power button > **Restart**. On a bay that signs in by itself, **restart** instead of signing out:
  automatic sign-in only happens when the PC starts, so after a sign-out Windows asks for that account's password.
- **Two PINs:** Windows' own sign-in PIN or password (typed at Windows' sign-in screen) is not the staff PIN. The staff
  PIN is only typed at BayLauncher's lock button and in its PIN windows.
- **Printing a PDF** (the "Back to the desktop" sheet): when it is open, press Ctrl+P, choose the printer, **Print**.
- **Finding a program's file** (for a **Browse...** or **Choose...** window): right-click the shortcut used today (on
  the desktop) > **Open file location** shows the file. In the Start menu: right-click the entry > **More** > **Open
  file location** (that shows the shortcut; right-click it again > **Open file location**). Program files end in
  `.exe`; Windows may hide the ending (File Explorer > **View** > **Show** > **File name extensions** shows it). In a
  choose-a-file window, programs are usually under **This PC** > **Local Disk (C:)** > **Program Files**.
- **A USB stick** for the backup: in a save window it shows on the left under **This PC** with its own name.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
