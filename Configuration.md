# Configuration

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

It will detect the new directory and configure hooks for it.

## Events File Location

Events are stored at:

```
~/.local/share/claude-pulse/events.jsonl
```

Or if `XDG_DATA_HOME` is set:

```
$XDG_DATA_HOME/claude-pulse/events.jsonl
```

### File format

Each line is a JSON object with one of these event types:

```json
{"event":"SubagentStart","agent_id":"...","agent_type":"Explore","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
{"event":"SubagentStop","agent_id":"...","agent_type":"Explore","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
{"event":"SessionStart","session_id":"...","cwd":"...","timestamp":"...","model":"claude-sonnet-4-6","profile":"pro"}
{"event":"SessionEnd","session_id":"...","cwd":"...","timestamp":"...","profile":"pro"}
```

### Clearing events

To reset the events file:

```bash
rm ~/.local/share/claude-pulse/events.jsonl
```

The extension will recreate it automatically.

## Hook Script

The hook script is installed at:

```
~/.local/bin/claude-pulse-hook.sh
```

It requires `jq` to parse and reshape the JSON input from Claude Code.
