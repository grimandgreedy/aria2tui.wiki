## Quick Start

### Prerequisites

Make sure that you have [set up aria2c](https://github.com/grimandgreedy/aria2tui/wiki/aria2c-setup) with RPC enabled before starting the Aria2TUI setup.

### Installation

Install aria2tui using pip:

```bash
python -m pip install aria2tui
```

### First Run

When you run `aria2tui` for the first time, a startup wizard will guide you through the initial setup:

```bash
aria2tui
```

The wizard will ask for:
- **URL**: The address where aria2c is running (e.g., `http://localhost`)
- **Port**: The RPC port (default: `6800`)
- **Token**: Your RPC secret token (e.g., `1234`)

When you click save it will automatically generate a config file at `~/.config/aria2tui/config.toml` and start the app loop.

---

## Configuration

Your config file is located at `~/.config/aria2tui/config.toml`.

### Single Instance Configuration

For a single aria2c connection, your config will look like this:

```toml
####################################################
##        Aria2TUI Configuration File
####################################################

# Define aria2 instances
# Each instance connects to a different aria2c daemon
# You can add more instances by copying the [[instances]] block

[[instances]]
name = "Default"
url = "http://localhost"
port = "6800"
token = "1234"
# Used for starting and restarting aria2c from within aria2tui
startup_commands = ["aria2c"]
restart_commands = ["pkill aria2c", "sleep 1", "aria2c"]
# Used when "Edit Config" option is chosen in the main menu
aria2_config_path = "~/.config/aria2/aria2.conf"

[general]
# Shared settings (apply to all instances)
# File managers
## terminal_file_manager will open in the same terminal as Aria2TUI in a blocking fashion;
## gui_file_manager will fork a new process and open a new application.
terminal_file_manager = "yazi"
gui_file_manager = "kitty yazi"

# Data refresh time (in seconds) for the global stats and for the download data.
global_stats_timer = 1
refresh_timer = 2

[appearance]
# Can change in app from the settings (~) or by pressing `th<Return>
theme = 3

# Whether the right pane (DL Info, DL graphs) should be displayed by default when opening aria2tui
show_right_pane_default = false

# Which pane should be displayed first when the sidebar is opened.
# [0=DL Files (info), 1=speed graph, 2=progress graph, 3=download pieces]
right_pane_default_index = 0
```

### Multiple Instance Configuration

Connect to multiple aria2c daemons simultaneously using the `[[instances]]` array:

```toml
[[instances]]
name = "Local"
url = "http://localhost"
port = 6800
token = "1234"

# Commands for this instance
startup_commands = ["systemctl --user start aria2d.service"]
restart_commands = ["systemctl --user restart aria2d.service"]
aria2_config_path = "~/.config/aria2/aria2.conf"

[[instances]]
name = "Home Server"
url = "http://192.168.0.107"
port = 6800
token = "4321"

# Remote server - no local commands
startup_commands = [""]
restart_commands = [""]
aria2_config_path = ""

[[instances]]
name = "VPS Torrents"
url = "http://vps.example.com"
port = 6801
token = "secret123"

startup_commands = [""]
restart_commands = [""]
aria2_config_path = ""

[general]
# File managers (shared across all instances)
terminal_file_manager = "yazi"
gui_file_manager = "kitty yazi"

# Refresh intervals
global_stats_timer = 1
refresh_timer = 2

[appearance]
theme = 3
show_right_pane_default = false
right_pane_default_index = 0
```

---

## Configuration Sections

### `[general]` or `[[instances]]`

#### Connection Settings
- **`url`**: Base URL of the aria2c RPC server
- **`port`**: RPC port number (must match aria2c's `rpc-listen-port`)
- **`token`**: RPC secret token (must match aria2c's `rpc-secret`)
- **`name`**: (instances only) Display name for this connection

#### Control Commands
**I recommend using services to manage multiple instances of aria2c**: (see here)[./Manage aria2c with Systemd.md]

- **`startup_commands`**: Commands to start aria2c (executed when you choose "Start" in menu)
- **`restart_commands`**: Commands to restart aria2c (executed when you choose "Restart" in menu)
- **`aria2_config_path`**: Path to aria2.conf (opened when you choose "Edit Config" in menu)

#### File Management
- **`terminal_file_manager`**: Terminal-based file manager (runs in same window, blocks aria2tui)
- **`gui_file_manager`**: GUI file manager (runs in separate process)
- **`launch_command`**: Command used to open downloaded files

**Note**: The "Open file(s) (grouped)" option requires `gio` and `xdg-mime` regardless of launch_command setting.

#### Timers
- **`global_stats_timer`**: How often to refresh global statistics (seconds)
- **`refresh_timer`**: How often to refresh download data (seconds)

#### Navigation
- **`paginate`**:
  - `false`: Scroll through downloads smoothly
  - `true`: Navigate page-by-page

### `[appearance]`

- **`theme`**: Color scheme. Go through the themes in the app (`th<Ret>) and select the one you prefer.
- **`show_right_pane_default`**: Whether to show the info pane on startup
- **`right_pane_default_index`**: Which info tab to show first
  - `0`: Download Files (info)
  - `1`: Speed Graph
  - `2`: Progress Graph
  - `3`: Download Pieces

---

## Dependencies

Aria2TUI uses these external tools:
- **`nvim`**: For editing download options and adding URIs/torrents
- **`xdg-open`** and **`gio`**: For opening files with default applications

---

## More options

### Multiple Config Files (Alternative Method)

You can also manage multiple aria2c connections using separate config files with the `ARIA2TUI_CONFIG_PATH` environment variable:

```bash
ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/torrents.toml aria2tui
ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/server.toml aria2tui
```

Add aliases to your `~/.bashrc` for convenience:

```bash
alias a2="aria2tui"
alias a2t="ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/torrents.toml aria2tui"
alias a2s="ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/server.toml aria2tui"
```

**Note**: Using `[[instances]]` in a single config file is recommended over multiple config files.

---

## Installation from Source

### Clone and install in editable mode

Clone the repository:
```bash
git clone https://github.com/grimandgreedy/Aria2TUI
```

Install in editable mode:
```bash
python -m pip install -e ./Aria2TUI
```

The startup wizard will run on first launch and create your config file automatically.
