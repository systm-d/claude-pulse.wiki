# Activity Graph

Claude Pulse includes a real-time activity graph in the dropdown menu that shows the number of active agents over time.

## How it looks

```
  Agent activity
 3│         ████
  │    ▄████    ██▄
  │▄███            ███▄
 0│▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
  -10m                now
```

## Parameters

| Parameter | Value | Description |
|---|---|---|
| Window | 10 minutes | Total time span displayed |
| Sample rate | 10 seconds | How often the agent count is recorded |
| Data points | 60 | Number of samples in the graph |
| Graph size | 280 x 60 px | Dimensions of the Cairo drawing area |

## Visual elements

- **Filled area** — Semi-transparent blue fill under the curve
- **Line** — Solid blue line showing agent count
- **Current value dot** — Bright dot on the rightmost point
- **Grid lines** — Horizontal lines at each integer value
- **Y-axis labels** — Max value and 0
- **X-axis labels** — Time window start (-10m) and end (now)

## Technical details

The graph is rendered using **Cairo** via `St.DrawingArea`. It repaints:

- Every 2 seconds while the dropdown menu is open
- When the dropdown is first opened

Data is sampled independently of menu state — the history buffer fills up whether the menu is open or not.

## Future improvements

See [Issue #7 — Session history view](https://github.com/delfour-co/claude-pulse/issues/7) for plans to add historical session data to the graph.
