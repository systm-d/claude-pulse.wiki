# Configuration

## Preferences Dialog

Claude Pulse has a built-in preferences dialog accessible from the **GNOME Extensions** app. Click the settings gear icon next to Claude Pulse.

### Available settings

| Setting | Default | Description |
|---|---|---|
| **Enable notifications** | On | Show desktop notifications when agents finish |
| **Stale agent timeout** | 30 min | Auto-remove agents running longer than this. 0 = disabled |
| **Max events file size** | 100 KB | Truncate events file when idle and exceeding this size. 0 = disabled |

Settings are stored via GSettings and persist across sessions.

### Command-line access

You can also read/write settings via `gsettings`:

```bash
# View all settings
gsettings list-keys org.gnome.shell.extensions.claude-pulse

# Get a value
gsettings get org.gnome.shell.extensions.claude-pulse stale-agent-timeout

# Set a value (in seconds)
gsettings set org.gnome.shell.extensions.claude-pulse stale-agent-timeout 3600
```

## Multi-Profile Support

Claude Pulse automatically detects all Claude Code configuration directories:

| Directory | Auto-assigned profile |
|---|---|
| `~/.claude` | `pro` |
| `~/.claude-perso` | `perso` |
| `~/.claude-work` | `work` |
| `~/.claude-<name>` | `<name>` |

Each profile gets its own `CLAUDE_PROFILE` environment variable in the hook command. Events are tagged with the profile name and displayed in the dropdown menu.

### How it works

The install script configures each Claude Code settings file with a hook command like:

```json
{
    "hooks": {
        "SubagentStart": [{
            "hooks": [{
                "type": "command",
                "command": "CLAUDE_PROFILE=perso /home/user/.local/bin/claude-pulse-hook.sh"
            }]
        }]
    }
}
```

### Adding a new profile

If you create a new Claude Code configuration (e.g. `~/.claude-client`), re-run the install script:

```bash
bash scripts/install.sh
```

## Events File

Events are stored at:

```
~/.local/share/claude-pulse/events.jsonl
```

### File format

Each line is a JSON object:

```json
{"event":"SubagentStart","agent_id":"...","agent_type":"Explore","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
{"event":"SubagentStop","agent_id":"...","agent_type":"Explore","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
{"event":"SessionStart","session_id":"...","cwd":"...","timestamp":"...","model":"claude-sonnet-4-6","profile":"pro"}
{"event":"SessionEnd","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
```

### Auto-rotation

When no agents or sessions are active and the file exceeds the configured max size (default 100 KB), the extension automatically truncates it. This prevents unbounded growth.

### Manual reset

```bash
rm ~/.local/share/claude-pulse/events.jsonl
```

The extension will recreate it automatically.
