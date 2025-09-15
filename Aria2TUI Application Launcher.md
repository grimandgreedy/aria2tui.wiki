If you want to be able to open aria2tui from your applications menu you can copy this and place this in `/usr/share/applications/` and save it as `aria2tui.desktop`

```
[Desktop Entry]
Name=Aria2TUI
Comment=TUI client for Aria2c download manager.
Terminal=true
# Exec=/home/user/venv/bin/python -m aria2tui
Exec=aria2tui
Type=Application
Categories=Utility;Core;System;FileTools;FileManager;ConsoleOnly;Network;
Keywords=Network;Download;aria2c
```
