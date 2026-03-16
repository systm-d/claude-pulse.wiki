# Claude Pulse

Real-time observability for Claude Code agents, right in your GNOME desktop.

## Quick Links

- [Installation](Installation)
- [How It Works](How-It-Works)
- [Configuration](Configuration)
- [Cost Tracking](Cost-Tracking)
- [Themes](Themes)
- [Activity Graph](Activity-Graph)
- [Metrics & Observability](Metrics)
- [Troubleshooting](Troubleshooting)
- [Development Guide](Development-Guide)
- [Roadmap](Roadmap)

## Overview

Claude Pulse hooks into Claude Code's lifecycle events and displays a live dashboard in your GNOME top panel.

**v3.0 highlights:**
- **Exact cost tracking** — real token counts from transcripts, per-session cost display
- **Context health** — context window usage % at compaction time
- **Git branch** — branch name on agents and sessions
- **Auto-DND** — toggle GNOME Do Not Disturb while agents run
- **Sound alerts** — system sound on agent finish
- **Super+P** — keyboard shortcut to toggle dropdown

**Core features:**
- Live agent count with custom SVG pulse icon
- Activity graph with Catmull-Rom curves, gradient fills, glow effects
- 4 visual themes (Default, Compact, Cyberpunk, Tron)
- Custom SVG icons, profile badge pills
- Tool usage stats, error tracking, compaction alerts
- Per-session metrics with cost, tools, context health
- 6 configurable notification types
- Multi-profile support (auto-detects `~/.claude*`)
- Click agents to open project directory

**Stack:** GJS, Cairo, GSettings, inotify, Bash+jq hooks

**Supports:** GNOME Shell 45–49
