# Oscila — design references and style direction

*Created 1 December 2026. Based on 10 reference screenshots shared by the project owner as ideas for style and colour. The images themselves are not stored in this doc; attach them to the project in claude.ai to keep them alongside it.*

---

## 1. The references

| # | File | What it shows | What to take from it |
|---|---|---|---|
| 1 | `Screenshot_2026-12-01_182330.png` | Cyber-security dashboard "CY·FOCUS": near-black UI, orange-red glow, KPI tiles on top, **world map with glowing hotspots**, ranked bars, activity feed | **Main reference.** Top KPI row with small sparkline + change chip; map as the hero; glowing circles for "hot" places; thin orange progress bars; left sidebar navigation |
| 2 | `Screenshot_2026-12-01_182543.png` | "GeoSales" map platform: very dark map, thin curved connection lines, glass side panel, compact stat card | Calm dark basemap; floating translucent panels over the map; curved lines (useful for teleconnections); a small "selected place" stats card |
| 3 | `Screenshot_2026-12-01_182621.png` | CY·FOCUS incident detail: warm brown-black gradient, radar chart, polar chart, data table, tabs | Detail page layout (header + tabs + cards); radial/polar charts; warm gradient background used sparingly |
| 4 | `Screenshot_2026-12-01_182700.png` | Logistics dashboard: dark grey cards, area chart, **gauges**, wave-shaped "fuel level" circle, 3D truck | Gauges for single values (e.g., Niño‑3.4); the **liquid-filled circle** (an idea for reservoir level); rounded cards with subtle borders |
| 5 | `Screenshot_2026-12-01_183124.png` | Sign-in page: dark charcoal with a **deep green gradient glow**, simple centred card, three feature icons | Sign-in / onboarding page style; a second accent glow (green-teal) for calm areas |
| 6 | `Screenshot_2026-12-01_183306.png` | "Customer health" page: very dark brown-black, **serif title + monospace numbers**, beeswarm bubble chart from terracotta to sand, clean table with sparklines | Editorial elegance; muted earthy data palette; monospace numbers for figures; beeswarm idea (e.g., places ranked by anomaly); light/dark toggle |
| 7 | `Screenshot_2026-12-01_183905.png` | Payroll dashboard: dark navy, **gold and dusty teal**, donut, stacked bars, landscape illustration | Gold + teal pairing on navy; a soft landscape illustration in a footer card (an idea: ocean horizon) |
| 8 | `Screenshot_2026-12-01_184130.png` | AI-generated: vivid parrot and plants over charts | Nature-inspired colour energy (teal, orange, purple). Use as **mood only**: too busy for a real interface |
| 9 | `Screenshot_2026-12-01_184351.png` | AI-generated: 3D mountain terrain glowing **red on one side, teal on the other**, control panels below | The warm-vs-cool split on a landform is exactly the El Niño / La Niña idea. Inspiration for a 3D ocean-temperature or terrain hero. Mood only |
| 10 | `Screenshot_2026-12-01_184410.png` | AI-generated: semicircle arc in sunset gradient, mountains, gauges, bars | Arc/gauge as a "status thermometer" for ENSO; sunset gradient. Mood only |

---

## 2. Style direction for Oscila

**In one line:** a *dark, calm ocean-night interface* where **warm coral/orange glows mark El Niño heat** and **cool teal-blue marks La Niña cold**, with clean cards, big numbers and a map as the hero.

### 2.1 Theme

- **Dark mode is the default**, with a light mode toggle (as in reference 6) for printing, daytime use and accessibility.
- Background: near-black with a very slight blue-ink tint (not pure black). It keeps the ocean feel.
- Use **one soft glow** per screen at most (a warm corner glow on the home page, or a teal glow on sign-in), never full-page gradient washes.

### 2.2 Colour tokens (first proposal, aligned with the logo)

| Token | Dark mode | Use |
|---|---|---|
| `bg` | `#0B1118` | Page background |
| `surface` | `#121A23` | Cards |
| `surface-2` | `#182330` | Raised elements, hover |
| `border` | `#243242` | Thin card borders |
| `text` | `#E8EEF3` | Main text |
| `text-muted` | `#8FA1B2` | Labels, captions |
| `warm` (El Niño) | `#E8613C` | Brand accent, warm anomalies, primary buttons |
| `warm-glow` | `#F08A4B` | Hotspot glows, highlights |
| `cool` (La Niña) | `#2E8BC0` | Cool anomalies (a lighter version of the logo blue so it reads on dark) |
| `teal` | `#3FA7A0` | Water / rivers / reservoirs, positive "normal" states |
| `gold` | `#E3B35C` | Watch / caution states (reference 7) |
| `danger` | `#E5484D` | Only for real warnings (alerts), not for "warm" |

**Data colour scales**

- **Anomalies (SST, rain, temperature):** a *diverging* scale from cool blue → neutral grey-ink → warm orange-red. This is colour-blind friendly (blue/orange, not red/green) and matches the brand.
- **Rain anomalies:** brown (dry) → neutral → teal-blue (wet). Use the **same direction everywhere** (warm/dry = left, cool/wet = right) so people learn it once.
- **Categories:** at most 5 muted, earthy colours (reference 6), checked for contrast on dark.

### 2.3 Typography

- **Sora** for headings and the wordmark (matches the logo).
- **Inter** for interface text.
- **Tabular or monospace numerals** (e.g., Inter with `font-variant-numeric: tabular-nums`, or JetBrains Mono / IBM Plex Mono) for big figures and tables, as in reference 6, so numbers line up and look precise.

### 2.4 Layout patterns to reuse

1. **Left sidebar** (icons + labels) with the logo on top and the account and language switch at the bottom (references 1 and 3).
2. **KPI row** across the top of "ENSO Now": RONI · Niño‑3.4 weekly · SOI · Subsurface heat. Each tile has a big number, a small sparkline, and a change chip (▲ +0.2 vs last week) (reference 1).
3. **Map as the hero:** a dark basemap with SST anomaly colours. **Glowing circles** mark the strongest anomalies or the user's saved places (reference 1). Floating glass panels sit over the map (reference 2).
4. **Activity feed** → "What's new": latest official updates, data refreshes, alerts for my places (reference 1, right column).
5. **Gauge / arc** for the single most important number, the ENSO state, from La Niña through neutral to El Niño (references 4 and 10).
6. **Liquid-fill circle** for reservoir level percentage (reference 4).
7. **Detail page** with tabs (Overview · Data · Analysis · Learn) for a place or basin (reference 3).
8. **Teleconnection arcs:** curved lines from the Pacific to the affected regions on the Learn page (reference 2).

### 2.5 Shape and motion

- Card corner radius 16–20 px, thin 1 px borders, very soft shadows.
- Subtle motion only: a slow pulse on hotspot glows and smooth number transitions. Respect "reduced motion" settings.

### 2.6 What to avoid

- Neon overload and decoration that hides data (references 8–10 are mood, not layout).
- Red/green as the only way to tell good from bad.
- Low-contrast grey text on dark backgrounds: keep body text at 4.5:1 contrast or more.
- Too many glows or gradients on one screen.

---

## 3. Next steps

- Turn these tokens into a small **design system** (colours for dark/light, type scale, spacing, card and chart styles).
- Mock up the **ENSO Now** home page in this style (dark, KPI row, SST map hero, ENSO gauge, "Ask Oscila" button).
- Check the logo on the dark background (`#0B1118`), and maybe lighten the blue half slightly for dark mode.
