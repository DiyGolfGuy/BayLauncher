[BayLauncher](../README.md) > Installing

# Installing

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
5. On the last page, leave "Open the 'Back to the desktop' sheet to print" ticked, print the sheet, and keep it next
   to the bay PC.

## What installing changes
- The program goes in `C:\Program Files\BA Custom Products\BayLauncher`, with a Start menu folder named BayLauncher
  and an entry in Settings > Apps > Installed apps.
- Nothing starts by itself and no Windows account is changed. The cards only take over an account after you choose
  **Turn on BayLauncher for this account** (see [Turning BayLauncher on and off for an account](turn-on-and-off.md)).

## If Windows warns about the setup or blocks it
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

The Smart App Control part is how Microsoft describes that feature and what customers have told us; the PC
BayLauncher is tested on has Smart App Control off.

## Check your download
Anyone can check that a file is the one BA Custom Products published:
1. Right-click the Start button and choose **Terminal** (on some PCs: **Windows PowerShell**).
2. Type `Get-FileHash` and a space, drag the downloaded file onto that window, and press Enter.
3. Compare the long code under **Hash** with the SHA-256 on the
   [Releases page](https://github.com/DiyGolfGuy/BayLauncher/releases) for that version. Capital and small letters
   do not matter.

If the two are the same, your file is the published one. If they differ, do not run it; download it again from the
official link.

From version 1.0.8 on, each setup has also been scanned with Microsoft Defender with nothing found.

## If the setup warns you
The setup checks the PC first. It stops on 32-bit Windows, and it warns (you can still choose to install) on an ARM
PC, Windows Server, Windows older than Windows 10 version 22H2, a main screen smaller than 1280 x 720, or an account
that already starts another kiosk or launcher program instead of the desktop.

---
BayLauncher owner guide, version 2026-12-02 (BayLauncher 1.0.10). © 2026 BA Custom Products LLC.
