# Development Guide

## Project Structure

```
claude-pulse/
├── extension/                    # GNOME Shell extension
│   ├── extension.js              # Main extension code (GJS/ESM)
│   ├── metadata.json             # Extension identity
│   └── stylesheet.css            # Custom CSS classes
├── hooks/
│   └── claude-pulse-hook.sh      # Hook script for Claude Code
├── scripts/
│   ├── install.sh                # Install extension + hooks
│   ├── uninstall.sh              # Remove everything
│   └── test.sh                   # Simulate agent events
├── .github/
│   ├── workflows/ci.yml          # CI pipeline
│   └── ISSUE_TEMPLATE/           # Issue templates
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE
```

## Setup for development

### Symlink the extension

Instead of copying, symlink the extension directory for live editing:

```bash
ln -sf "$(pwd)/extension" ~/.local/share/gnome-shell/extensions/claude-pulse@delfour.co
bash scripts/install.sh
```

### Testing changes

After editing `extension.js`:

- **Wayland**: Log out → Log in
- **X11**: `Alt+F2` → type `r` → Enter

Use the test script to generate events:

```bash
bash scripts/test.sh
```

### Viewing logs

```bash
# All GNOME Shell JS errors
journalctl /usr/bin/gnome-shell -b -f | grep -E "JS ERROR|ClaudePulse"

# Claude Pulse specific logs
journalctl /usr/bin/gnome-shell -b | grep ClaudePulse
```

## Key concepts

### GNOME Shell Extension API (GNOME 45+)

Extensions use **ESM imports** (not the old `imports.gi` style):

```javascript
import St from 'gi://St';
import Gio from 'gi://Gio';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
```

### Extension lifecycle

```javascript
export default class MyExtension extends Extension {
    enable() {
        // Create UI, connect signals, start timers
    }

    disable() {
        // MUST clean up everything: destroy actors, remove timers,
        // disconnect signals, cancel file monitors
    }
}
```

`disable()` is called on lock screen, extension disable, and GNOME Shell shutdown. **Every resource created in `enable()` must be cleaned up in `disable()`**.

### File monitoring

We use `Gio.FileMonitor` which maps to Linux `inotify`:

```javascript
const monitor = file.monitor_file(Gio.FileMonitorFlags.NONE, null);
monitor.connect('changed', (monitor, file, other, eventType) => {
    if (eventType === Gio.FileMonitorEvent.CHANGES_DONE_HINT)
        this._reloadFile();
});
```

### Cairo drawing

The activity graph uses `St.DrawingArea` with Cairo:

```javascript
const graph = new St.DrawingArea({width: 280, height: 60});
// Override vfunc_repaint() to draw with Cairo context
```

## Linting

```bash
# Shell scripts
shellcheck scripts/*.sh hooks/*.sh

# JavaScript syntax check
node --check extension/extension.js
```

## CI Pipeline

The CI runs on every push/PR to `main`:

1. **ShellCheck** — Lint all shell scripts
2. **JS syntax** — Validate JavaScript with Node.js
3. **Metadata** — Verify `metadata.json` structure
4. **Hook test** — Run the hook script with mock input and validate output
