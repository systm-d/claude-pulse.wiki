# How It Works

Claude Pulse uses a simple pipeline: **hooks → JSONL → frontend**.

The hook script captures 13 event types from Claude Code and writes them to a single JSONL file. Platform-specific frontends (GNOME, Waybar, Quickshell, KDE) watch this file and display the data.

## Architecture

```
Claude Code                         Claude Pulse
────────────                        ─────────────────────

 SubagentStart ──hook──▶            ┌────────────────────┐
 SubagentStop  ──hook──▶  events    │ 🖥  3 agents       │
 SessionStart  ──hook──▶  .jsonl    ├────────────────────┤
 SessionEnd    ──hook──▶    ↓       │ ▄██▄▁ (graph)      │
                         inotify    ├────────────────────┤
                            ↓       │ ● Explore — proj   │
                         extension  │ ● Plan — proj      │
                            ↓       └────────────────────┘
                         panel UI
```

## Step 1: Claude Code Hooks

Claude Code supports [lifecycle hooks](https://code.claude.com/docs/en/hooks) — shell commands that run when specific events occur. Claude Pulse installs hooks for four events:

| Hook Event | When it fires |
|---|---|
| `SubagentStart` | A subagent (Explore, Plan, general-purpose, etc.) begins |
| `SubagentStop` | A subagent finishes |
| `SessionStart` | A Claude Code session starts |
| `SessionEnd` | A Claude Code session ends |

Each hook calls `~/.local/bin/claude-pulse-hook.sh` which receives JSON on stdin with event details.

## Step 2: JSONL Events File

The hook script extracts relevant fields, adds a timestamp and profile tag, and appends a JSON line to:

```
~/.local/share/claude-pulse/events.jsonl
```

Example events:

```json
{"event":"SubagentStart","agent_id":"abc123","agent_type":"Explore","session_id":"sess-001","cwd":"/home/user/project","timestamp":"2026-03-15T10:00:00Z","profile":"pro"}
{"event":"SubagentStop","agent_id":"abc123","agent_type":"Explore","session_id":"sess-001","cwd":"/home/user/project","timestamp":"2026-03-15T10:02:30Z","profile":"pro"}
```

## Step 3: GNOME Shell Extension

The extension uses `Gio.FileMonitor` (inotify on Linux) to watch the events file. When it changes:

1. Reads and parses all lines
2. Replays events to build current state (active agents + sessions)
3. Updates the panel label and dropdown menu
4. Sends desktop notifications for `SubagentStop` events

The activity graph samples the agent count every 10 seconds and displays a 10-minute rolling window using Cairo drawing.

## Data Flow

```
Hook stdin JSON fields → Hook script extracts → JSONL file → Extension reads → UI
─────────────────────   ─────────────────────   ──────────   ────────────────   ──
hook_event_name         event                   events.jsonl  _activeAgents     panel label
agent_id                agent_id                              _activeSessions   dropdown menu
agent_type              agent_type                            _history[]        activity graph
session_id              session_id                                              notifications
cwd                     cwd
                        timestamp (added)
                        profile (from env)
```
