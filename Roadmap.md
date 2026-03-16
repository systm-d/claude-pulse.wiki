# Roadmap

## Completed

| Milestone | Highlights |
|---|---|
| v1.0.0 | Panel indicator, dropdown menu, notifications, multi-profile |
| v1.1.0 | Activity graph, custom icon, preferences, stale cleanup, file rotation |
| v1.2.0 | Agent summaries, session history, model name, click-to-open |
| v2.1.0 | 13 event types, tool stats, error tracking, compaction alerts, tasks |
| v2.2.0 | 4 themes, per-event notifications, compact UI |
| v2.3.x | Redesigned dropdown, SVG icons, profile badges, session visibility fix, styled metrics |

## Planned — v3.0

| Feature | Description | Effort |
|---|---|---|
| **Exact cost tracking** | Parse transcript JSONL for token usage, apply pricing table | Medium |
| **Context health** | Gauge based on compaction frequency + transcript token counts | Medium |
| **Git branch display** | Show branch name from cwd in hook (`git rev-parse`) | Low |
| **Agent tree hierarchy** | Infer parent from `transcript_path` in SubagentStart | Low |
| **Auto-DND** | Toggle GNOME Do Not Disturb when agents are active | Very low |
| **Sound alerts** | Play system sound on agent finish (GSound/canberra) | Low |
| **Keyboard shortcut** | Super+P to toggle dropdown (`Main.wm.addKeybinding`) | Medium |

## Planned — v3.1+

| Feature | Description |
|---|---|
| Daily digest | systemd timer + bash/jq → notification + Markdown summary |
| Slack/Discord webhook | curl in hook on SessionEnd |
| Project heatmap | Aggregate tool usage per project, persist in stats.json |
| Export CSV/Markdown | Script to export session history |

## Future — v4.0

| Feature | Description |
|---|---|
| Web dashboard | Local server (Chart.js + SSE), `claude-pulse dashboard` |
| Session timeline | Interactive replay of events |
| Prometheus exporter | /metrics endpoint for Grafana |

## Open — Community

| # | Title |
|---|---|
| [#4](https://github.com/delfour-co/claude-pulse/issues/4) | Publish to extensions.gnome.org |
| [#11](https://github.com/delfour-co/claude-pulse/issues/11) | KDE Plasma widget |
| [#12](https://github.com/delfour-co/claude-pulse/issues/12) | Hyprland/Sway Waybar module |
| [#13](https://github.com/delfour-co/claude-pulse/issues/13) | Quickshell widget |

Contribute: [CONTRIBUTING.md](https://github.com/delfour-co/claude-pulse/blob/main/CONTRIBUTING.md)
