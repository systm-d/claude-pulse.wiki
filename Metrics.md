# Metrics & Observability

Claude Pulse captures 13 types of events from Claude Code hooks, providing deep observability into your AI agent workflows.

## Captured Events

| Event | Source Hook | What it tracks |
|---|---|---|
| `SessionStart` | SessionStart | Session lifecycle, model name |
| `SessionEnd` | SessionEnd | Session completion, reason |
| `SubagentStart` | SubagentStart | Agent spawning |
| `SubagentStop` | SubagentStop | Agent completion, result summary |
| `ToolUse` | PreToolUse | Tool call counts (Bash, Read, Edit, etc.) |
| `ToolError` | PostToolUseFailure | Tool failures with error messages |
| `Compact` | PreCompact | Context window compaction events |
| `TaskDone` | TaskCompleted | Task completion tracking |
| `WorktreeCreate` | WorktreeCreate | Isolated worktree creation |
| `WorktreeRemove` | WorktreeRemove | Worktree cleanup |
| `Prompt` | UserPromptSubmit | User interaction count (no content stored) |
| `Notification` | Notification | Claude Code's own notifications |
| `Stop` | Stop | Claude finished responding |

## Metrics Dashboard (GNOME)

The GNOME extension shows aggregated metrics in the dropdown menu:

### Per-session metrics
Below each active session entry:
```
▸ my-project · sonnet-4-6 (15m) [perso]
    42 tools · 2 err · 1 compact · 3 tasks · 8 prompts · 5 agents
```

### Tool usage bar chart
Ranked by frequency across all active sessions:
```
  Bash     ████████████ 18
  Read     ██████       12
  Edit     ████          8
  Write    ██            4
  Grep     █             2
```

### Status indicators
```
  ⚠ 2 errors
  ↕ 1 context compaction
  ✓ 3 tasks completed
  ⑂ 1 worktree active
```

### Session history with metrics
Completed sessions show aggregated stats:
```
○ other-project · opus-4-6 (45m12s) [pro] [128t·2e·12a]
```
Where `128t` = tool calls, `2e` = errors, `12a` = agents spawned.

## Desktop Notifications

| Trigger | Notification |
|---|---|
| Agent finishes | "Claude Pulse: Explore — project [profile]\nSummary of result..." |
| Agent starts (opt-in) | "Claude Pulse: Explore started — project [profile]" |
| Context compaction | "Claude Pulse: Context compacted — context_window_full" |
| Claude Code notification | Relayed as-is with original title |

## Privacy

- **User prompts**: Only timestamps are stored, never the prompt content
- **Tool inputs**: Not stored (only tool name and ID)
- **Tool responses**: Not stored
- **Agent summaries**: First 120 characters of `last_assistant_message` only

## Events File

All events are stored in `~/.local/share/claude-pulse/events.jsonl` as one JSON object per line. The file is automatically truncated when idle and exceeding the configured max size (default 100KB).
