BA BayLauncher manual for AI assistants, part 7 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 7: Everyday use and looking after a bay

## Opening the bay

1. Switch the PC on. A bay that is turned on for its account signs in and shows the cards by itself (if Windows asks
   for a password at sign-in, that is a Windows setting, not BayLauncher).
2. Make sure the launch monitor itself is on and charged or powered, as the maker says. BayLauncher cannot switch a
   launch monitor on.
3. Tap a card once to check the day's first start, or let the first guest do it.

## While guests play

- A guest taps a card. "Opening ..." shows while the programs start. Do not tap again while it shows.
- If the card has start-up clicks, a strip asks guests to leave the mouse alone. Moving the mouse does not break
  anything: BayLauncher waits and tries again. **Esc** stops the clicks; the programs stay open and can be used with
  the mouse.
- The cards stay behind the game. If the game window goes away (minimised, or closed), see Part 8.

## Ending a game

- Press the back-to-games button (the key combination, or the control box button). **End this game?** appears.
  **Yes, end it** (or the button a second time) closes every program on the card and the cards come back. **No, keep
  playing** (or waiting a few seconds) keeps the game.
- A guest who closes the game, or any other program of the card that has a window, also ends the game: BayLauncher
  closes the rest and shows the cards. On a card where only one program ends the game (TruGolf Multisport), only
  closing that program does.
- "Closing ..." shows while the programs close. Programs get time to close by themselves (8 seconds unless changed in
  Settings > **General**; keep it at 30 or more on a bay with TruGolf), then they are closed by force.

## Staff on the desktop

- Lock button (top-right corner of the cards) > staff PIN > **Desktop**. The normal desktop and taskbar open.
- After 10 minutes without anyone using the mouse or keyboard, a one-minute countdown shows; then the cards come
  back by themselves. Move the mouse to stay on the desktop. Nothing you opened is closed: your windows are still
  there the next time you go to the desktop.
- To get back to the cards straight away: Start > BA BayLauncher > **BA BayLauncher in a window (setup and testing)** brings
  them back at once (BayLauncher is still running), or sign out and back in.
- The lock button works while the cards show. During a game from a card, end the game first (back-to-games button), or
  use Ctrl+Alt+Del.

## After a game or launch monitor update

Updates are the most common reason a card that worked stops working. After updating a game or the launch monitor's
software:

1. Run the update by hand from the desktop first (start the program normally, let it update, close it).
2. Then tap the card and watch the whole start.
3. If a click stops: the log names a picture of what BayLauncher saw (`click-not-made-...jpg` in the logs folder).
   Open the card with Settings > **Cards** > **Edit with guide...** > **Clicks to get in**, and use **Teach this
   click again...** on that click. If a new notice came up, type its button words under **Notices to click away**.
4. If a check never goes on (it waits for the launch monitor and gives up): open the check, get the launch monitor's
   window to its ready state, and press **Read this window now** to see what BayLauncher reads there now. Change the
   words to match.
5. If the program moved to a new folder (rare): open the card, **Programs to open**, the program's **More options:
   file, start-up options and waiting** > **Change...**, and choose the program at its new place. **Change...** also
   sets **Program name, or words in its window title** to the new program's name: put the old wait back if it was
   different (on an AutoStart card, `GSPro`). Use **Watch me start it again...** only as a last resort: it replaces the
   programs, the close list and the clicks and clears **Ends the game** (only the checks stay).
6. Try the card, then save it.

## Changing a card safely

1. Do it when no guest is playing, and end the running game first.
2. Settings > **Tools** > **Export settings and pictures...** makes a copy of everything. Keep it on a USB stick.
3. Settings > **Cards**, select the card, **Edit with guide...**. Change what you need.
4. On the last page, **Try this card...**. Check the whole start, a normal quit, the back-to-games button and a second
   start.
5. **Save card**. **Cancel** leaves the saved card as it was. **Undo last save** (while Settings stays open) puts the
   previous version of that card back.

To try a big change without risking the working card, **Duplicate** it first, change the copy, try the copy, then
delete whichever one you do not want.

## Adding a new game

Make a new card for it: Part 3 stages 5 to 9. If the new game uses the same launch monitor software, put that
software on the new card too (each card is a whole game). Put the cards in order with **Move up** / **Move down**.

## Updating BayLauncher

1. Download the newest setup from the official link
   (https://github.com/DiyGolfGuy/BayLauncher/releases/latest/download/BayLauncher-Setup.exe).
2. If any other Windows account on the PC uses the cards, sign it out first (the setup closes BayLauncher in every
   signed-in account).
3. Run the setup on the bay PC and approve the Windows prompt. Windows may warn again (each new version starts
   Windows' trust count from zero): see Part 3, stage 2. While it installs, its first lines say "SUCCESS: ... has been
   terminated" for each BayLauncher program that was running, and "ERROR: The process "..." not found." for each that
   was not: both are normal (Part 3, stage 2, step 9). Wait for **Completed**.
4. It replaces the program and keeps every card, picture, look, screen setting and the staff PIN (they live in
   `C:\ProgramData\BayLauncher`).
5. Sign out and back in (or restart) to get the new version on the cards screen. Settings > **About** shows the
   version.
6. Tap each card once to check it.

The release notes on https://github.com/DiyGolfGuy/BayLauncher/releases say what is new in the current version.

## Backups

- Settings > **Tools** > **Export settings and pictures...** saves one file with the cards, the look, the screens,
  the staff PIN and the pictures. Make one after setting up, and again after big changes. Keep it off the PC (USB
  stick, cloud drive).
- BayLauncher also keeps the last 20 settings files by itself in `C:\ProgramData\BayLauncher\backups` (settings
  only, not pictures) each time a card is saved, deleted or moved. Ask BA Custom Products before using one of those
  by hand on a working bay.

## Setting up a second bay the same way

Choose the new bay's PIN first (step 1): Settings, and so Import, open only with a PIN, and the import then asks
whether to keep it.

1. Install BayLauncher on the new PC (Part 3, stages 1 to 2), then Start > BA BayLauncher > **BA BayLauncher in a window
   (setup and testing)**: the first-time setup opens. Choose a staff PIN and **Skip** the first card (the import brings
   the cards).
2. On the first bay: Settings > **Tools** > **Export settings and pictures...**, save the file to a USB stick.
3. On the new bay: Settings > **Tools** > **Import settings and pictures...** and choose that file. The cards, look,
   screens, General settings and pictures come over. It asks "Keep this PC's staff PIN?": **Yes** keeps the PIN you
   chose on this bay, **No** uses the first bay's PIN.
4. Check every card: a program installed in a different folder on the new PC must be chosen again (open the card,
   **Programs to open**, the program's **More options** > **Change...**, as in "After a game or launch monitor
   update" above). Check Settings > **Screens**: the
   screens are matched by Windows' screen names.
5. Try every card on the new bay, then turn it on for that bay's account (Part 3, stage 12).

## Moving to a new PC

The same as a second bay: export on the old PC, install and import on the new one, check the program locations and
screens, try every card, then turn it on.

## Stopping BayLauncher for a while

- For one session: lock button > PIN > **Desktop**. The cards come back after 10 idle minutes, or at the next sign-in.
- Until you decide otherwise, keeping everything installed: make an empty file `SAFE.txt` in
  `C:\ProgramData\BayLauncher`, then sign out and back in: the account gets the normal desktop. Delete `SAFE.txt` and
  sign in again to go back to the cards.
- For good on that account: **Restore Windows Desktop** (desktop shortcut, or Start > BA BayLauncher). From the next
  sign-in the account starts to the normal desktop. **Turn on BA BayLauncher for this account** turns it on again.

## Removing BayLauncher

1. On each account that starts into the cards, get to the desktop and run **Restore Windows Desktop** first.
2. Windows Settings > Apps > Installed apps > BA BayLauncher > **Uninstall** (or Start > BA BayLauncher > **Uninstall
   BA BayLauncher**). Approve the Windows prompt.
3. BayLauncher closes in every signed-in account, and the program and its Start menu folder are removed. The account
   you uninstall from starts to the normal desktop again.
4. The uninstaller asks whether to delete your settings, card pictures and logs. **No** keeps them for a later
   reinstall; **Yes** removes `C:\ProgramData\BayLauncher`.

The games, the launch monitor software and their settings are not touched by installing or removing BayLauncher.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
