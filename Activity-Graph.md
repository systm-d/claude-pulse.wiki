# Activity Graph

Claude Pulse includes a real-time activity graph in the dropdown menu that shows the number of active agents over time, rendered with smooth curves and gradient effects.

## Visual elements

- **Smooth curve** — Catmull-Rom spline interpolation for fluid, organic lines (no jagged edges)
- **Gradient fill** — Blue-to-transparent vertical gradient under the curve
- **Gradient line** — Faded on the left (old data), bright on the right (recent)
- **Glowing dot** — Radial gradient halo on the current value
- **Dashed grid** — Subtle horizontal reference lines
- **Y-axis labels** — Max value and 0
- **X-axis labels** — `-10m` (oldest) to `now` (newest)
- **Current count** — `N active` displayed in the top-right corner
- **Rounded background** — Dark semi-transparent panel with subtle inner border

## Parameters

| Parameter | Value | Description |
|---|---|---|
| Window | 10 minutes | Total time span displayed |
| Sample rate | 10 seconds | How often the agent count is recorded |
| Data points | 60 | Number of samples in the graph |
| Graph size | 300 x 80 px | Dimensions of the Cairo drawing area |

## Technical details

### Rendering

The graph is rendered using **Cairo** via `St.DrawingArea`:

- **Catmull-Rom spline** interpolation converts the 60 discrete data points into a smooth curve (~600 interpolated points with tension factor 0.3)
- **Cairo.LinearGradient** for the fill area and line color
- **Cairo.RadialGradient** for the glowing dot effect
- Rounded rectangle clipping for the background

### Repaint schedule

- Every **2 seconds** while the dropdown menu is open
- Immediately when the dropdown is first opened
- Data sampling runs **independently** of menu state — the history buffer fills up in the background

### Performance

The graph computation is lightweight:
- Spline interpolation: ~600 points computed per repaint
- Cairo drawing: hardware-accelerated on most systems
- No allocation between repaints (history array is reused)

## Future improvements

See [Issue #7 — Session history view](https://github.com/delfour-co/claude-pulse/issues/7) for plans to add persistent historical session data to the graph.
