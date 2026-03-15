# Troubleshooting

## Extension doesn't appear in the panel

### Wayland (most common)

GNOME Shell on Wayland **cannot load extensions at runtime**. You must:

1. Log out completely
2. Log back in

The extension will load on the next session start.

### Extension not enabled

```bash
gnome-extensions enable claude-pulse@delfour.co
```

### Check extension status

```bash
gnome-extensions show claude-pulse@delfour.co
```

Expected output should show `State: ACTIVE`.

## Panel shows "idle" but agents are running

### Check if hooks are configured

```bash
cat ~/.claude/settings.json | jq '.hooks'
# or for perso profile:
cat ~/.claude-perso/settings.json | jq '.hooks'
```

You should see entries containing `claude-pulse-hook.sh`.

### Check if events are being written

```bash
cat ~/.local/share/claude-pulse/events.jsonl
```

If the file is empty, the hooks aren't firing. Try adding debug logging:

```bash
# Test the hook manually
echo '{"hook_event_name":"SubagentStart","agent_id":"test","agent_type":"test","session_id":"test","cwd":"/tmp"}' | \
  CLAUDE_PROFILE=test ~/.local/bin/claude-pulse-hook.sh

# Check the result
cat ~/.local/share/claude-pulse/events.jsonl
```

### Check if jq is installed

```bash
which jq
```

If not found: `sudo dnf install jq` (Fedora) or `sudo apt install jq` (Ubuntu/Debian).

## Extension crashes or shows errors

Check GNOME Shell logs:

```bash
journalctl /usr/bin/gnome-shell -b | grep -i "ClaudePulse"
```

Or for all JS errors:

```bash
journalctl /usr/bin/gnome-shell -b | grep "JS ERROR"
```

## Agents appear briefly then disappear

This is normal — if an agent starts and stops quickly (< 2 seconds), you may not see it in the panel. The test script (`bash scripts/test.sh`) uses `sleep` delays to make events visible.

## Events file grows indefinitely

Currently, the events file is not automatically rotated. To clear it:

```bash
rm ~/.local/share/claude-pulse/events.jsonl
```

Automatic rotation is planned in [Issue #3](https://github.com/delfour-co/claude-pulse/issues/3).

## How to get help

- [Open an issue](https://github.com/delfour-co/claude-pulse/issues/new?template=bug_report.yml) with the bug report template
- Check [GitHub Discussions](https://github.com/delfour-co/claude-pulse/discussions) for community support
