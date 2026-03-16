# Configuration

## Preferences Dialog

Open from the **cog icon** in the dropdown footer, or from the GNOME Extensions app.

### Appearance

| Setting | Default | Description |
|---|---|---|
| **Theme** | Default | Visual theme: Default, Compact, Cyberpunk, Tron. See [Themes](Themes). |

### Notifications

6 toggles to control which events trigger desktop notifications:

| Setting | Default | Description |
|---|---|---|
| **Agent finished** | On | When a subagent completes (includes result summary) |
| **Agent started** | Off | When a new subagent is spawned |
| **Context compaction** | Off | When Claude Code compacts its context window |
| **Tool error** | Off | When a tool call fails |
| **Task completed** | Off | When a task is marked done |
| **Claude Code alerts** | Off | Relay Claude Code's own notifications |

### Cleanup

| Setting | Default | Description |
|---|---|---|
| **Stale agent timeout** | 30 min | Auto-remove agents older than this. 0 = disabled |
| **Max events file size** | 100 KB | Truncate events file when idle. 0 = disabled |

Settings are stored via GSettings and persist across sessions.

### Command-line access

```bash
# List all settings
gsettings list-keys org.gnome.shell.extensions.claude-pulse

# Examples
gsettings set org.gnome.shell.extensions.claude-pulse theme 'cyberpunk'
gsettings set org.gnome.shell.extensions.claude-pulse notify-agent-stop false
gsettings set org.gnome.shell.extensions.claude-pulse stale-agent-timeout 3600
```

## Multi-Profile Support

Claude Pulse auto-detects all Claude Code configuration directories:

| Directory | Profile tag |
|---|---|
| `~/.claude` | `[pro]` |
| `~/.claude-perso` | `[perso]` |
| `~/.claude-<name>` | `[<name>]` |

Re-run `bash scripts/install.sh` after adding a new Claude Code profile.

## Events File

Location: `~/.local/share/claude-pulse/events.jsonl`

- Purged on each extension startup (clean slate)
- Auto-truncated when idle and exceeding max size
- One JSON object per line, 13 event types

See [Metrics](Metrics) for the full event format.
