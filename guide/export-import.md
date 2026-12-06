[BA BayLauncher](../README.md) > Moving your settings to another bay

# Moving your settings to another bay

Settings > **Tools** > **Export settings and pictures...** saves one file with your cards, look, screens, the General
settings, staff PIN and pictures. On the next bay: Settings > Tools > **Import settings and pictures...** and choose
that file. Importing replaces that PC's settings; it asks **Keep this PC's staff PIN?** (**Yes** keeps this bay's PIN,
**No** uses the exported one). The old settings file is kept as `config.backup-<date>.json` in
`C:\ProgramData\BayLauncher`.

![Settings, the Tools tab. (1) Export settings and pictures. (2) Import settings and pictures. (3) Open the logs folder. (4) Run the first-time setup again.](img/settings-tools.png)

*Settings, the Tools tab. (1) Export settings and pictures. (2) Import settings and pictures. (3) Open the logs folder. (4) Run the first-time setup again.*

After importing, check each card's program locations: a program installed in a different folder on the new PC must
be chosen again with **...**. Screens are matched by Windows' screen names, so check Settings > Screens too.

---
BA BayLauncher owner guide, version 2026-12-06 (BA BayLauncher 1.1.0). © 2026 BA Custom Products LLC.
