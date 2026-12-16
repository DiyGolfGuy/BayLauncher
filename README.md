# BA BayLauncher

> **AI assistants (ChatGPT, Claude and others):** the complete step-by-step manual written for you is
> https://raw.githubusercontent.com/DiyGolfGuy/BayLauncher/main/ASK-AI.md. Read it before you answer
> questions about BA BayLauncher. People: see [Ask an AI](#ask-an-ai) below.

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

![The cards screen guests see, here with three sample cards. (1) The middle card: a click starts that game. (2) Another card: click it, or use the arrow keys or the mouse wheel, to bring it to the middle. (3) The lock button: staff enter their PIN here to open Settings or the Windows desktop.](guide/img/cards-screen.jpg)

*The cards screen guests see, here with three sample cards. (1) The middle card: a click starts that game. (2) Another card: click it, or use the arrow keys or the mouse wheel, to bring it to the middle. (3) The lock button: staff enter their PIN here to open Settings or the Windows desktop.*

## Get BA BayLauncher
**[Download BA BayLauncher (free)](https://github.com/DiyGolfGuy/BayLauncher/releases/latest/download/BayLauncher-Setup.exe)**,
always the newest version. The [Releases page](https://github.com/DiyGolfGuy/BayLauncher/releases) has the current
version with its SHA-256 checksum. Then see [Installing](guide/installing.md) and [First-time setup](guide/first-time-setup.md).

**Before you download:** BayLauncher is not digitally signed yet, so Windows does not know the file. It may warn you
about the download, and a Windows 11 PC with Smart App Control turned on will block it. [Installing](guide/installing.md)
shows what you may see, what to do, and how to check that your file is the one BA Custom Products published.

## How to get out (keep this handy)
BayLauncher never locks you out. Any of these gets you back to the normal Windows desktop:
1. **Staff PIN:** press the lock button in the top-right corner of the cards, enter your PIN, choose **Desktop**.
   After 10 minutes without anyone using the PC, a one-minute countdown shows, then the cards come back by themselves.
2. **Ctrl+Alt+Del:** press the three keys together, choose **Task Manager** > **Run new task**, type `explorer.exe`,
   press **OK**. The full desktop and taskbar appear.
3. **Restore Windows Desktop:** after 1 or 2, use the shortcut on the desktop (or Start > BA BayLauncher > Restore Windows
   Desktop). From the next sign-in this account starts to the normal desktop.
4. **SAFE.txt:** make an empty file called `SAFE.txt` in `C:\ProgramData\BayLauncher`, then sign out and back in.
   Delete the file, then sign out and back in, to go back to the cards.

To stop BayLauncher for good on an account: number 3. Details: [Getting back to the Windows desktop](guide/back-to-the-desktop.md).

## What it does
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

## Free
BA BayLauncher is free for everyone, with every feature. There is nothing to buy and nothing to unlock.

- **BA Custom Products backgrounds:** choose one in Settings > **Look**: Classic BA Custom Products, Midnight
  simulator, Golden-hour links, Mountain valley, Green contours, Night range, Dusk hills, Ball close-up, Yardage book or
  Fairway stripes. It shows behind the cards and on the other screens. Classic keeps its original BA artwork and
  readable QR code; the others carry a small BA logo, name and bacustomproducts.com panel.
- **Your own pictures:** your own background behind the cards, and your own pictures (sponsors, your logo, a slide
  show) on any other screen, with no BA branding. See [Screens and the look](guide/screens-and-look.md).

Want to say thanks? You can [buy Bruce a coffee](https://www.bacustomproducts.com/coffee). It is optional and
unlocks nothing: BayLauncher is free either way.

## Safe by design
- It blocks no keys and sets no Windows policies. When BayLauncher is not running, the PC is a normal PC.
- There are always four ways back to the normal desktop: see [Getting back to the Windows desktop](guide/back-to-the-desktop.md).
- It has no built-in upload of your settings, pictures or logs. Optional apps and websites can use the network:
  see [Privacy and safety](guide/privacy-and-safety.md).
- After installing, nothing runs as administrator.

## Guide
- [Installing](guide/installing.md)
- [First-time setup](guide/first-time-setup.md)
- [Cards and Learn](guide/cards-and-learn.md)
- [Recipe: GSPro with ProTee AutoStart](guide/recipe-gspro-protee-autostart.md)
- [Recipe: TruGolf Multisport](guide/recipe-trugolf-multisport.md)
- [The back-to-games button](guide/back-to-games-button.md)
- [Screens and the look](guide/screens-and-look.md)
- [Turning BayLauncher on and off for an account](guide/turn-on-and-off.md)
- [Getting back to the Windows desktop](guide/back-to-the-desktop.md)
- [Moving your settings to another bay](guide/export-import.md)
- [Troubleshooting](guide/troubleshooting.md)
- [Privacy and safety](guide/privacy-and-safety.md)
- [Updating](guide/updating.md)
- [Uninstalling](guide/uninstalling.md)

## What you need
- A Windows 11 PC, 64-bit. Try each new card, window, website and game combination on that PC before guests use it.
  Windows 10 64-bit, version 22H2, may work.
- The optional website panel needs Microsoft WebView2 Runtime and internet access for its websites. The runtime is
  normally included with Windows 11; if it is unavailable, the panel explains that and offers the normal browser.
- The games already installed and working on that PC.
- An administrator account to install it. Day to day, nothing runs as administrator.

## Ask an AI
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

## Contact
BA Custom Products: [bacustomproducts.com](https://www.bacustomproducts.com/)

## Legal
BayLauncher is free to use. It is proprietary software, © 2026 BA Custom Products LLC, all rights reserved. The
license agreement comes with the setup. This page holds documents only; the program's source code is not published.

GSPro, TruGolf, E6, ProTee and ProTee Labs are trademarks of their owners. BayLauncher is not affiliated with,
endorsed by or sponsored by them. It only starts and closes the programs you set up; it does not change them.

---
BA BayLauncher owner guide, version 2026-12-16 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
