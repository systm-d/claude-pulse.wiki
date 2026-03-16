# Themes

Claude Pulse includes 4 visual themes that change the activity graph appearance. Switch themes instantly in the preferences dialog — no restart needed.

## Available Themes

### Default
- **Graph height:** 70px
- **Style:** Blue/cyan gradients on dark background
- **Feel:** Clean, professional, balanced contrast
- Background: `#0F0F1A` near-black
- Curve: blue pale → blue vivid → cyan gradient
- Glow: 6px blue at 25% opacity
- Dot: cyan `#80D9FF` with 10px halo

### Compact
- **Graph height:** 44px
- **Style:** Same blue palette, muted 20%
- **Feel:** Minimal footprint, for small screens or information-dense setups
- Thinner line (2px), smaller glow (4px), smaller halo (6px)
- All colors slightly reduced in saturation and opacity

### Cyberpunk
- **Graph height:** 70px
- **Style:** Neon pink/cyan/yellow on deep purple-black
- **Feel:** High energy, high contrast, sci-fi aesthetic
- Background: `#0A0314` deep purple-black
- Border: neon pink `rgba(255, 0, 150, 0.35)`
- Curve gradient: cyan → hot pink → yellow
- Glow: **8px** pink at 30% opacity (widest)
- Dot: **yellow `#FFFF00`** with 14px halo (largest)
- Labels: cyan

### Tron
- **Graph height:** 70px
- **Style:** Orange/blue on pure black
- **Feel:** Cinematic, deep shadows, digital frontier
- Background: `#030510` near-pure black
- Border: Tron blue `rgba(0, 140, 220, 0.30)`
- Curve gradient: cold blue → vivid orange → bright orange
- Glow: **7px** orange at 28% opacity
- Dot: **orange `#FFA61A`** with 12px halo
- Labels: Tron blue

## How to Change

1. Click the Claude Pulse dropdown in the panel
2. Click the cog icon (bottom-right)
3. Under **Appearance**, select a theme from the dropdown
4. The graph updates instantly

Or via command line:
```bash
gsettings set org.gnome.shell.extensions.claude-pulse theme 'cyberpunk'
```

## Technical Details

Each theme defines 17 color channels plus 4 geometry parameters:

| Parameter | Description |
|---|---|
| `graphHeight` | Graph area height in pixels |
| `lineWidth` | Main curve stroke width |
| `glowWidth` | Outer glow stroke width |
| `glowRadius` | Dot halo radius |
| `bg`, `border`, `grid`, `axis` | Background and structure colors |
| `fillTop`, `fillMid`, `fillBot` | Vertical gradient fill (3 stops) |
| `glow` | Outer glow line color |
| `lineL`, `lineM`, `lineR` | Horizontal gradient line (3 stops) |
| `dot`, `dotCore` | Endpoint dot and inner core |
| `label`, `accent`, `metrics`, `text` | Typography colors |

All colors are RGBA arrays `[r, g, b, a]` with values 0–1.
