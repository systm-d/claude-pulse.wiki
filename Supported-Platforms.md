# Supported Platforms

Claude Pulse uses a shared backend (hook script + JSONL events file) with platform-specific frontends.

## Architecture

```
Shared:  hooks/claude-pulse-hook.sh → ~/.local/share/claude-pulse/events.jsonl
                                              ↓
Frontends:  extension/  (GNOME Shell)
            waybar/     (Hyprland/Sway)
            quickshell/ (wlroots compositors)
            kde/        (KDE Plasma 6)
```

## GNOME Shell (Stable)

Full-featured extension with:
- Panel indicator with agent count
- Cairo activity graph with smooth curves
- Dropdown menu with agents, sessions, metrics
- Preferences dialog (GSettings)
- Click-to-open project directory
- Desktop notifications with summaries

**Requires:** GNOME Shell 45-49

**Install:**
```bash
bash scripts/install.sh
```

## Waybar — Hyprland/Sway (Stable)

Custom Waybar module with:
- Agent count with idle/active styling
- Tooltip with agent details
- 2-second polling

**Requires:** Waybar, jq

**Install:**
```bash
bash scripts/install.sh
cp waybar/claude-pulse.sh ~/.local/bin/claude-pulse-waybar.sh
chmod +x ~/.local/bin/claude-pulse-waybar.sh
```

See [waybar/README.md](https://github.com/delfour-co/claude-pulse/blob/main/waybar/README.md).

## Quickshell — wlroots compositors (Beta)

Layer-shell panel widget with popup dropdown.

**Requires:** Quickshell, a compositor with layer-shell support (Hyprland, Sway)

**Note:** Does NOT work on GNOME (no layer-shell support).

See [quickshell/README.md](https://github.com/delfour-co/claude-pulse/blob/main/quickshell/README.md).

## KDE Plasma 6 (Beta)

Plasmoid with compact panel view and expandable popup.

**Requires:** KDE Plasma 6

See [kde/README.md](https://github.com/delfour-co/claude-pulse/blob/main/kde/README.md).
