## Features

### Download Management

**Dynamic Display**
- View downloads by status: active, queued, errored, or stopped
- Sort downloads by various criteria
- Filter and search using regular expressions

**Adding Downloads**
- Add downloads via URLs (supports batch input)
- Add magnet links and torrent files using unified "Add Download Tasks" interface
- Use aria2tui as default magnet link opener with `--add_download` flag
- Form-based interface for adding downloads with options
- Configure download options per item
- Full support for all [aria2c input file options](https://aria2.github.io/manual/en/html/aria2c.html#input-file)
- File picker for selecting torrent files

**Download Operations**
- Pause/unpause individual downloads
- Remove downloads from queue
- Reorder downloads in queue (change position)
- Retry failed downloads (preserves all aria2c options)
- Rename downloads
- Change filenames of individual files
- Change output directory
- Change download options via form interface
- Open downloaded files or their containing folder (`o` key from main menu, `O` key for hovered download)
- View detailed download information using structured data viewer
- Context-aware operation menus (auto-filter based on download type)

### Torrent Management

- Select/skip specific files in torrents
- Rename torrent files via form interface or text editor
- View file status indicators: `[*]` for downloading, `[ ]` for skipped
- Size calculations reflect only selected files (excluding skipped)

### Aria2 Daemon Control

- Edit aria2 configuration
- Change global options for current session
- Pause all active downloads
- Restart aria2 daemon
- View global statistics and information using structured data viewer

### Visualization

**Transfer Speed Graphs**
- Per-download speed graphs (right pane or operations menu)
- Global speed graph (accessible from main menu)

<div align="center">
  <img src="https://raw.githubusercontent.com/grimandgreedy/aria2tui/refs/heads/master/assets/transfer_speed_graph.png" alt="Transfer Speed Graph" width="70%">
</div>

**Progress Graphs**
- Visual progress tracking (right pane, view 3)
- Improved progress bar display
- Piece-level download progress display for torrents

### Customization

**Configuration**
- Edit aria2tui config through form interface
- Startup wizard for first-time users (generates default config)
- Multiple instance support with config switching and hot-reloading
- Configurable refresh rate
- Set default pane view

**Themes**
- Multiple built-in themes
- Access via `~` key to open settings

<div align="center">
  <img src="https://github.com/grimandgreedy/aria2tui/blob/master/assets/themes.png?raw=true" alt="Theme Options" width="70%">
</div>

**Interface Options**
- Show/hide columns: `Shift + Column_number` or via settings (`~`)
- Quick-toggle footer: `_` key
- Configurable column visibility
- Additional columns: download type, URI
- Left-right scrolling with `h`/`l` keys
- Jump to home/end with `H`/`L` keys
- Page up/down support in form views

### Advanced Features

**Shell Integration**
- Pipe selected cell values to custom shell commands
- Multi-cell editing in Neovim (press `E` in editable columns)
- Proper terminal reset after external editor use

**File Management**
- Cross-platform file opening support (Linux, macOS, Android/Termux)
- Automatic system-appropriate opener detection
- Grouped file opening in single application instance
- Configurable file managers (terminal and GUI)
- Custom launch commands

**Performance**
- Asynchronous data refresh using threading
- Batch request handling (2000 downloads per chunk)
- Automatic connection timeout handling
