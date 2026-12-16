[BA BayLauncher](../README.md) > Troubleshooting

# Troubleshooting

**Windows will not run the setup, or blocks BayLauncher**
- "Windows protected your PC": choose **More info** > **Run anyway** (only for the file from the official link).
- A message that names Smart App Control, with no Run anyway: that Windows 11 protection is on, and it does not run
  unsigned programs it does not know. It cannot allow a single program. [Installing](installing.md) has the steps
  and what to know first, under **If Windows warns about the setup or blocks it**.
- The browser will not keep the download, or an antivirus program removes it: see the same section. It also shows
  how to check that your file is the one BA Custom Products published.

**The setup says "ERROR: The process ... not found."**
- Normal, not a failed install: the setup first closes any running BayLauncher, and "not found" means nothing was
  running. Wait for **Completed**, then **Next**. See [Installing](installing.md), **While it installs**.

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
  game) on one card: see [Cards and Learn](cards-and-learn.md).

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
  [Getting back to the Windows desktop](back-to-the-desktop.md).

**Forgot the staff PIN**
- Get to the desktop with Ctrl+Alt+Del > Task Manager > Run new task > `explorer.exe`, then Start > BA BayLauncher >
  **Reset the staff PIN**.

**Where are the logs?**
- Settings > Tools > **Open the logs folder** (`C:\ProgramData\BayLauncher\logs`). One file per day, kept 30 days. They
  record what BayLauncher did, never the PIN.

---
BA BayLauncher owner guide, version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
