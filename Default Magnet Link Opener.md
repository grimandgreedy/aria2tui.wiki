## Set Aria2TUI as the default magnet link opener

Create `aria2tui_link_handler.desktop` and place it in `/usr/share/applications`: `sudo nvim /usr/share/applications/aria2tui_link_handler.desktop`.

```
[Desktop Entry]
Name=Aria2TUI Link Handler
Comment=TUI client for Aria2c download manager.
Terminal=false
# Exec=/home/user/venv/bin/python -m aria2tui --add_download_bg %u
Exec=aria2tui --add_download_bg %u
Type=Application
MimeType=x-scheme-handler/magnet;
Keywords=Network;Download;aria2c;torrent;magnet
Categories=Utility;Core;System;FileTools;FileManager;ConsoleOnly;Network;
```

Run the following command to set the aria2tui as the default handler for magnet links:

```bash
xdg-mime default aria2tui_link_handler.desktop x-scheme-handler/magnet
```
