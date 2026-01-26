## Managing Multiple Aria2c Daemons

aria2tui supports managing multiple aria2c daemon instances simultaneously, allowing you to connect to different servers or manage separate download configurations. There are two main approaches:

### Method 1: Multiple Instances in Single Config (Recommended)

The recommended way to manage multiple aria2c connections is using the `[[instances]]` array in your config file. This allows you to switch between different daemon connections at runtime without restarting aria2tui.

#### Configuration Example

Add multiple `[[instances]]` blocks to your `~/.config/aria2tui/config.toml`:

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

# Shared settings for all instances
[general]
terminal_file_manager = "yazi"
gui_file_manager = "kitty yazi"
global_stats_timer = 1
refresh_timer = 2

[appearance]
theme = 3
show_right_pane_default = false
right_pane_default_index = 0
```

#### Features (New in v0.1.13.0)

The ConfigManager and PickerStates system provides:

- **Runtime switching**: Switch between instances without restarting
- **Hot-reloading**: Configuration changes take effect immediately
- **Session persistence**: Each instance maintains its own state
- **Unified interface**: Manage all connections from a single aria2tui session

#### Per-Instance Settings

Each `[[instances]]` block can have its own:

- **Connection details**: `url`, `port`, `token`
- **Display name**: `name` (shown in instance picker)
- **Control commands**: `startup_commands`, `restart_commands`
- **Config path**: `aria2_config_path` (for editing aria2c config)

#### Use Cases

- **Local + Remote**: Manage local downloads and remote server simultaneously
- **Different networks**: Home server, work server, VPS
- **Specialized daemons**: Separate instances for torrents vs direct downloads
- **Development**: Production and testing aria2c instances

### Method 2: Separate Config Files (Alternative)

You can also manage multiple connections using separate config files with the `ARIA2TUI_CONFIG_PATH` environment variable. This approach is useful if you want completely isolated configurations with different settings.

**Note**: Using `[[instances]]` in a single config file (Method 1) is recommended over this approach.

#### Setup

Create separate config files:
```bash
~/.config/aria2tui/config.toml      # Default
~/.config/aria2tui/torrents.toml    # Torrents server
~/.config/aria2tui/homeserver.toml  # Home server
```

Launch with specific config:
```bash
ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/torrents.toml aria2tui
ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/homeserver.toml aria2tui
```

#### Setting Up Aliases

For convenient access, add aliases to your `~/.bashrc` or `~/.zshrc`:

```bash
# Default configuration
alias a2="aria2tui"

# Torrents daemon
alias a2t="ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/torrents.toml aria2tui"

# Home server daemon
alias a2h="ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/homeserver.toml aria2tui"

# Work server daemon
alias a2w="ARIA2TUI_CONFIG_PATH=~/.config/aria2tui/work.toml aria2tui"
```

After adding aliases, reload your shell:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

Now launch different configs easily:
```bash
a2t   # Launch with torrents config
a2h   # Launch with home server config
a2w   # Launch with work config
```

---

## Configuration Best Practices

### Connection Settings

Ensure each daemon has:
- **Unique port numbers**: Avoid conflicts between local daemons
- **Secure tokens**: Use different RPC secrets for each instance
- **Appropriate URLs**: `localhost` for local, IP/domain for remote

### Organization Tips

1. **Name instances clearly**: Use descriptive names that indicate purpose
2. **Document remote servers**: Add comments with server details
3. **Empty commands for remote**: Leave `startup_commands` empty for remote servers
4. **Use systemd services**: Recommended for managing multiple local daemons ([see guide](https://github.com/grimandgreedy/aria2tui/wiki/Manage-aria2c-with-Systemd))

### Visual Identification

When using separate config files, you can set different themes to quickly identify which instance you're using:

```toml
[appearance]
theme = 3  # Use different theme number for each config
```

---

## Switching Between Instances

With Method 1 (`[[instances]]` array), you can switch between connections at runtime using the instance picker interface. This provides a seamless experience for managing multiple daemons without restarting aria2tui or using different terminal windows.
