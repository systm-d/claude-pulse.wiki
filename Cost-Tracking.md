# Cost Tracking

Claude Pulse v3.0 computes **exact session costs** from real token counts — no estimation.

## How It Works

1. On each `Stop` hook event, Claude Code provides `transcript_path`
2. The `compute-cost.sh` script parses the transcript JSONL
3. It sums all `usage` blocks from assistant messages: `input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`
4. It applies the pricing table by model name
5. A `Cost` event is written to `events.jsonl` with the exact cost

## Pricing Table (per MTok)

| Model | Input | Output | Cache Read | Cache Write |
|---|---|---|---|---|
| Opus 4.6 | $5.00 | $25.00 | $0.50 | $6.25 |
| Sonnet 4.6 | $3.00 | $15.00 | $0.30 | $3.75 |
| Haiku 4.5 | $1.00 | $5.00 | $0.10 | $1.25 |

## Display

- **Per session**: `$1.23` shown inline in session metrics
- **Metrics bar**: Total cost in green under the activity graph (`$ 2.92`)
- **Cost color**: Green `#50fa7b` for visibility

## Context Health

At each compaction (`PreCompact`), the hook captures `context_tokens` from the latest transcript usage. The extension displays `ctx XX%` based on `context_tokens / model_context_window`.

Health states:
- **< 50%**: Healthy
- **50-80%**: Normal
- **> 80%**: Near compaction threshold
- **Post-compaction**: Just compacted, context was full
