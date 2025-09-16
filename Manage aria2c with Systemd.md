## Creating a service file

Create a service file `aria2d.service` and place it in `~/.config/systemd/user/`:

```
[Unit]
Description=Aria2c Daemon Service File
After=network.target

[Service]
ExecStart=/usr/bin/aria2c --conf-file=/home/user/.config/aria2/aria2.conf

[Install]
WantedBy=default.target
```

If you have multiple daemons I recommend creating service files for each.

## Use the service files in your aria2tui config.toml

```
startup_commands = ["systemctl --user start aria2d.service"]
restart_commands = ["systemctl --user restart aria2d.service", "notify-send 'Aria2c has been restarted.'"]
```


## Start, stop, restart 

```
systemctl --user start aria2d
systemctl --user stop aria2d
systemctl --restart aria2d
```


## Enable 

To have aria2c start when your system starts

```
systemctl --user enable aria2d
```
