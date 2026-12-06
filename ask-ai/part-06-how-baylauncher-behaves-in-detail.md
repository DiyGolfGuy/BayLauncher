BA BayLauncher manual for AI assistants, part 6 of 11. The whole manual in one file: https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md

# PART 6: How BayLauncher behaves, in detail

Use this part to explain why something happened, or to predict what a setting will do. Numbers are the starting
values; where staff can change them, Part 5 says where.

## When BayLauncher itself starts

1. If `C:\ProgramData\BayLauncher\SAFE.txt` exists, it starts the normal desktop and closes at once, showing nothing
   (also when started with "BA BayLauncher in a window").
2. If BayLauncher already runs in this Windows account, the new start only asks the running one to show the cards
   (after **Desktop**: the cards come back; during a game: the game comes to the front) and closes.
3. It reads its settings (`config.json`). If the file is missing, it writes a new one. If the file is broken, it runs
   with empty settings, keeps a copy of the broken file as `config.unreadable-<date>.json` and shows "config.json has a
   mistake and could not be read. A copy was kept as ... Staff: see the log." (Part 8 says what to do).
4. It shows the cards on the chosen screen and the background on every other screen, and registers the back-to-games
   button.
5. No staff PIN yet: the first-time setup opens.
6. **Resume in game:** if a program from a card's close list is already running with a window (for example after
   BayLauncher was restarted during a game), it takes that card over as the running game and leaves the game in front.

## When a guest taps a card

In order:

1. If another card is starting, running or closing, the tap is ignored.
2. A card with no programs: "<card> is not set up yet."
3. **Already running?** If any program of the card's close list is running with a window, BayLauncher does not start
   anything: it brings that game to the front and counts the card as running (no clicks, no checks, no extras). This
   is why a leftover window from before makes a card "bring back an old window" (Part 8).
4. "Opening <card>" shows.
5. **Leftovers:** programs of the close list that are running without any window are closed first.
6. **Must be closed first** programs are closed and must be gone within 3 seconds, or the card is not started.
7. Extras set to **Before the card's programs** start.
8. BayLauncher notes every program running now; everything that starts from now on is "new".
9. **The programs to open, in order.** Each is started with its start-up options. If it has a **Wait for**, BayLauncher
   checks every half second for a new window whose program name is that name, or whose title contains those words, up
   to the program's wait time. Then the clicks and checks that belong after this program run (below), then the next
   program.
10. Extras set to **After the card opens** start.
11. The card is **running**. The game is in front; the cards and "Opening ..." stay behind it.

**If a program does not start, or its window never shows in time:** BayLauncher closes the card's programs (by name:
the close list and the programs to open; not copies that were already running before the tap) and tries the whole
start once more. If that fails too: "<card> didn't start. Please try again." and the cards come back.

**If a check gives up** and may start the card again: BayLauncher closes the card's programs (by name) and starts again from step 6,
with the strip saying "Starting <card> again". A check's own number (1 to start, up to 3) and an overall limit of 3
restarts per tap apply, so one tap can try at most 5 times (the first try, one retry after a failed program start, and
3 check restarts), and a bay never goes round in circles.

**If a click cannot be made:** the remaining clicks are skipped, the programs stay open, and the card counts as running.
The notice "<card> is open, but BayLauncher could not finish its start-up clicks (<why>). Carry on by hand, or ask
staff." and the strip "BayLauncher could not finish getting <card> ready." show.

## How one start-up click is made

1. The strip shows "click n of N". BayLauncher waits **Wait before this click** (counted from the program's window
   showing, for the first click, or from the click before).
2. From then on **Give up after** counts.
3. About three times a second it looks for the program's window (the one with the recorded title; for a words or
   picture click, any window of that program). It only uses windows of programs started by this card.
4. **A Windows button** recorded by name (such as Play!) is asked from Windows and clicked in its middle.
5. **Words:** it reads the window with the text reader built into Windows. The click is ready when the button's words
   (or one of the **Other words that count as this button**) are there and at least half of the screen's other words
   (rounded up). If the button's words show more than once, it picks the one nearest the recorded spot, or the lowest.
   The click goes where the words are now, so it follows a button that moved.
6. **Skip:** if the window already says all of a click's **Skip this click when the window already says all of
   these** words, that click is skipped. If two reads in a row show the screen of a later click (same program), the
   clicks in between are skipped ("already showed the screen of click 3").
7. **Picture:** for a picture click, the area around the spot (scaled with the window) must look like the recorded
   picture.
8. **Something in front:** if another program's window covers the spot, BayLauncher asks the game to come to the front
   (at most every 2 seconds) and waits.
9. **The click:** the mouse glides to the spot, rests the settle time (one second), BayLauncher checks again that the
   screen is still right and the mouse was not moved (if someone moved it, it waits and tries again), then clicks,
   holding the button for a moment like a hand (a double click is two quick presses).
10. **Give up:** if the time runs out, it keeps a picture of what it saw (`click-not-made-<date-time>.jpg` in the logs
    folder), writes what it read, and the clicks stop with the programs open.

**Words are compared loosely:** capitals do not matter, punctuation is ignored, and 1, |, ! and l count as i, 0 as o
(so "PLAY!" matches "Play"). Words split or joined differently on one line still match. Recording keeps up to 4 button
words and up to 6 other screen words (words of 4 or more letters, no digits).

**Windows' text reader:** BayLauncher uses the text reader (OCR) built into Windows, in the account's language. An
English Windows has it. Without it, words clicks wait for their picture or their time instead, notices and update
buttons are never clicked, checks read the windows' own labels only, and the ready-made GSPro clicks stop instead of
clicking blind. The log says so once. If the text reader fails three times in a row (a busy moment), it rests a minute and
tries again.

## How a check works

1. The strip shows "waiting for <who> to connect" (when a ready word contains "connected") or "to be ready".
2. It waits its first wait (0 to start), then reads about once a second.
3. It looks at up to three windows of that program whose title contains the title words: also covered or minimised
   ones, and also a copy that was already open before the card started.
4. It reads the window's own labels first (through Windows; works while the window is covered). If they decide
   nothing, it reads the screen where that window itself shows (only parts not covered by another window; at double
   size for small windows). With **Bring its window forward to read it** ticked, a covered window is brought forward
   (at most every 5 seconds); when the check ends, the window that was in front before (the game) comes back.
5. **What counts:** a give-up word wins over everything; then a keep-waiting word; a ready word that is turned around
   (not, no, never, cannot, without... up to two words before it; dis-, un-, non- in front; no, not, false, none right
   after it) counts as keep waiting; then a ready word. Texts over 60 characters (screen lines over 120) never count,
   and texts with a **Never read these** phrase are ignored. With **same row as** words, a screen word counts only on
   their row. On the screen, a long word (7 letters or more) with one letter misread still counts, but connect,
   connecting and disconnected never pass for connected.
6. **Ready** (or a give-up word) must be read the set number of times in a row (2), so a flicker never counts.
7. **Time:** the give-up time (120 seconds) counts from when the window first showed, or from the start of the check if
   it never shows. A notice or update button clicked meanwhile starts the time again (an update gets its minutes on top,
   once, however often its button is clicked).
8. **When it gives up:** a picture is kept (`click-not-made-...jpg`), the log says what the window said, then: start the
   card again (if restarts are left), else what staff chose: stop and leave the programs open, make the next clicks
   anyway, or close everything and show the cards ("<card> was closed because a start-up check gave up (...). Please
   try again, or ask staff.").
9. **Esc** stops a check at any time; nothing is closed.

## Notices and update buttons

While a click or check of the card waits, every 2 seconds BayLauncher looks in the card's programs (the close list, the
programs of the clicks and checks, and the programs waited for) for the listed words. When it sees one, it clicks it
the same careful way. The same words in the same program are not clicked again within 8 seconds, and at most 6 notices
are clicked for each group of steps. After an update button, the step that was waiting gets the update minutes more.
Windows' own "Do you want to allow this app to make changes?" prompts can never be clicked by any program.

## The finish

Only when every click and check was made, and after the card's last program has opened (so a program that opens after
the clicks does not cover the game): the program of the last click is brought to the front (if ticked), its middle
is clicked if that spot is not covered (if ticked), the pointer goes to its bottom-right corner (if ticked), and the
chosen key is pressed if that program has the keyboard. The finish never fails the start.

## While the game runs

About once a second BayLauncher checks the card's programs:

- A program on the close list that started after the tap is noted; once it shows a window, it is **watched**.
- **The game ends** when a watched program closes, or when every program the card started has closed. With **Ends the
  game** programs, only those end it; another program closing is noted and the game goes on.
- **A program that finishes the start by itself:** while that program (started by the card) is still running and less
  than 30 minutes have passed since the card became running, a card program that closes and opens again does not end
  the game; one that closed is held until the helper is done. When the helper itself closes while other card programs
  run, it just "finished starting the card". After that, closing any program ends the game as usual.
- **Keep the game in front:** if the cards ever come in front of the game, they are moved behind it, except while
  staff use the PIN pad, the staff menu or Settings.
- **Must be closed first** programs that start during the game are closed again (not a name that is also one of the
  card's own programs: that is closed only before the start).
- 15 seconds after the card is running, if none of the close list is running, the log warns "check the card's close
  list" (a sign the close list has the wrong names).

## When the game ends

1. "End this game?" closes if open; "Closing <card>" shows; the strip hides.
2. With **also close any other program that opened during the game** on: every new program with a window that is not on
   the close list is added (never for a game that was taken over, and never a program staff opened from the staff
   Desktop during the game).
3. The programs that do not end the game are closed first; the game-ending programs (such as the TruGolf launcher)
   last.
4. Extras follow their own closing choice.
5. The cards come back (not while staff are on the desktop).

**How a program is closed:** BayLauncher asks each window to close (like clicking its X). It waits up to **Seconds a
program gets to close before it is forced** (8), checking four times a second. A program still running then is closed
by force, together with the programs it started (protected ones excepted). If closing fails: "Could not finish closing
<card>. Use the back-to-games button to try again, or ask staff for help." (stays until OK).

**Programs never closed**, whatever a card says: Windows' own programs (Explorer, Task Manager, everything in the
Windows folder and Windows' background programs), command, PowerShell and Terminal windows, WSL, Python programs,
Microsoft Edge and WebView2, Microsoft Defender, BayLauncher itself, the website panel's helper, and programs that run
as administrator or cannot be inspected. Other browsers (Chrome, Firefox, ...) are not protected: a browser on a close
list closes every window of that browser.

## The back-to-games button

A Windows hotkey (not a keyboard hook): it works from any program, and only BayLauncher's own combination is taken.

- While **Watch me start it** records: it means Ready.
- While **End this game?** shows: it means Yes.
- While no game from a card is running (or it is still starting or closing): nothing happens.
- If Windows refuses the combination (another program holds it), BayLauncher says so on the cards screen at start, in
  Settings > **General** after **Save** ("Saved, except the combo. ... The combo stays ..."), and in the first-time
  setup. A new combination is tried before it is saved, so a refused one never replaces the working one.
- Otherwise: **End this game?**. It also works while staff are on the desktop (the game ends; the cards stay hidden
  until the re-lock).

## Staff Desktop and the re-lock

**Desktop** hides the cards and backgrounds, stops start-up clicks that are still being made, stops extras floating,
starts the Windows desktop if it is not there, and closes nothing: a running game keeps running. On a turned-on bay
the watchdog does not restart BayLauncher while staff are on the desktop; once the cards are back, it does again. After **After Desktop: minutes without input**
(10) without mouse or keyboard input, the countdown (60 seconds) shows on the cards screen; any input cancels it; at 0
the cards come back (over whatever is open, nothing closed; a running game goes in front of them). The re-lock never
happens while Watch me start it records.

## The watchdog on a turned-on account

At sign-in Windows starts BayLauncher's watchdog instead of the desktop. It starts BayLauncher. When BayLauncher closes
(for any reason), it starts it again after a second. Three closes within two minutes: it gives up, starts the normal
desktop and stays off until the next sign-in. It also starts the normal desktop and stops when `SAFE.txt` is present,
when staff chose **Desktop** in this sign-in, or when BayLauncher's program is missing. When Windows signs out, it does
not restart anything.

## Settings changes from outside

BayLauncher watches its settings file. A change from Notepad, **Reset the staff PIN** or an import is picked up within
about a second; during a game or card test it waits until the game ends. A broken file is not used (the previous
settings stay; the log says why).

## Backgrounds: what each screen shows

- **Behind the cards:** the choice in Look: a BA background (with its BA logo or panel), own pictures (no branding;
  with no pictures chosen yet, plain dark) or plain dark. A PC set up before this version keeps its look: own pictures
  on the cards screen stay own pictures, a plain-dark setting stays plain dark, and everything else shows the chosen BA
  background (Classic to start).
- **Every other screen:** its own pictures if it has any; nothing after **Show nothing here**; otherwise the BA
  background while one is behind the cards, and nothing while the cards use own pictures or plain dark.
- Several pictures on one screen change every few seconds (the screen's **Change picture every**), with a short fade.

---
BA BayLauncher manual for AI assistants, made from the owner guide version 2026-12-06 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
