# Claude Pulse

Real-time observability for Claude Code agents, right in your GNOME desktop.

## Quick Links

- [Installation](Installation)
- [How It Works](How-It-Works)
- [Configuration](Configuration)
- [Themes](Themes)
- [Activity Graph](Activity-Graph)
- [Metrics & Observability](Metrics)
- [Troubleshooting](Troubleshooting)
- [Development Guide](Development-Guide)
- [Roadmap](Roadmap)

## Overview

Claude Pulse hooks into Claude Code's lifecycle events (13 event types) and displays a live dashboard in your GNOME top panel.

**At a glance:**
- Live agent count with custom SVG pulse icon
- Activity graph with smooth Catmull-Rom curves, gradient fills, glow effects
- 4 visual themes (Default, Compact, Cyberpunk, Tron) — all fully themed
- Custom SVG icons: agent (robot), session (console), GitHub, settings (cog)
- Profile badges (colored pills) on agents and sessions
- Tool usage stats, error tracking, context compaction alerts
- Per-session metrics: tools, errors, compactions, tasks, prompts, agents
- 6 configurable notification types
- Multi-profile support (auto-detects all `~/.claude*` directories)
- Click agents to open project directory
- Events purge on startup, stale cleanup, file rotation

**Stack:** GJS, Cairo, GSettings, inotify, Bash+jq hooks

**Supports:** GNOME Shell 45–49
