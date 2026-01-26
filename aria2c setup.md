## aria2c Setup

aria2c is a lightweight multi-protocol & multi-source command-line download utility. Aria2TUI requires aria2c to be running with RPC enabled.

### Installing aria2c

**Linux:**
```bash
# Debian/Ubuntu
sudo apt install aria2

# Fedora
sudo dnf install aria2

# Arch
sudo pacman -S aria2
```

**macOS:**
```bash
brew install aria2
```

**Windows:**
Download from [aria2 releases](https://github.com/aria2/aria2/releases)

### Basic Configuration

Create a configuration file at `~/.config/aria2/aria2.conf`:

```conf
# Enable RPC
enable-rpc=true
rpc-listen-all=false
rpc-listen-port=6800
rpc-secret=1234

# Basic settings
dir=${HOME}/Downloads
max-concurrent-downloads=5
continue=true
max-connection-per-server=5
min-split-size=10M
split=10

# Save session
save-session=${HOME}/.config/aria2/aria2.session
input-file=${HOME}/.config/aria2/aria2.session
save-session-interval=60
```

**Note:** For a complete configuration template, download [this file](https://gist.github.com/qzm/a54559726896d5e6bf21adf2363ad334) and place it in `~/.config/aria2/`.

### Starting aria2c

**Simple start:**
```bash
aria2c --enable-rpc --rpc-listen-port=6800 --rpc-secret=1234
```

**Using config file:**
```bash
aria2c --conf-path=~/.config/aria2/aria2.conf
```

**As a daemon:**
```bash
aria2c --conf-path=~/.config/aria2/aria2.conf -D
```

### Running as a systemd service (Highly recommended if you wish to run multiple daemons)

Create `~/.config/systemd/user/aria2d.service`:

```ini
[Unit]
Description=Aria2c download manager

[Service]
Type=forking
ExecStart=/usr/bin/aria2c --conf-path=%h/.config/aria2/aria2.conf -D

[Install]
WantedBy=default.target
```

Enable and start the service:
```bash
systemctl --user enable aria2d.service
systemctl --user start aria2d.service
```

### Important Notes

- The `rpc-secret` in your aria2.conf must match the `token` in your Aria2TUI config.toml
- The `rpc-listen-port` must match the `port` in your Aria2TUI config.toml
- Make sure `~/.config/aria2/` directory exists before starting aria2c
- Create an empty session file: `touch ~/.config/aria2/aria2.session`
