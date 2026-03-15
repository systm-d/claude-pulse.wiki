# Installation

## Requirements

- **GNOME Shell 45+** (tested up to 49)
- **jq** — command-line JSON processor
- **Claude Code** CLI installed and configured

## Install from source

```bash
git clone https://github.com/delfour-co/claude-pulse.git
cd claude-pulse
bash scripts/install.sh
```

The installer will:

1. **Copy the extension** to `~/.local/share/gnome-shell/extensions/claude-pulse@delfour.co/`
2. **Install the hook script** to `~/.local/bin/claude-pulse-hook.sh`
3. **Auto-configure hooks** in all detected `~/.claude*` config directories
4. **Enable the extension** (may require logout/login on Wayland)

## Post-install

### Wayland (default on most distros)

You must **log out and log back in** for the extension to load. This is a GNOME Shell limitation on Wayland — extensions cannot be loaded at runtime.

### X11

Press `Alt+F2`, type `r`, press Enter to reload GNOME Shell.

## Verify installation

After reloading:

1. You should see a terminal icon with "idle" in your top panel
2. Run `bash scripts/test.sh` to simulate agent events
3. Click the panel indicator to see the dropdown menu

## Uninstall

```bash
bash scripts/uninstall.sh
```

To also remove the events data directory:

```bash
bash scripts/uninstall.sh --purge
```

## Manual hook cleanup

The uninstall script does not modify your Claude Code `settings.json` files. To remove hooks manually, edit the `hooks` section in:

- `~/.claude/settings.json`
- `~/.claude-perso/settings.json` (or any `~/.claude-*/settings.json`)

Remove the entries containing `claude-pulse-hook.sh`.
