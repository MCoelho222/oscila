# F03 — Design system & brand

| | |
|---|---|
| **Phase** | 0 (tokens, logo) → 1 (components) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f03-design-system` |
| **Depends on** | F01 |
| **Used by** | all UI features |

## Goal

One consistent look across Oscila, dark-first with a light mode, built from the brand and the reference images (`../reference/design-references.md`).

## Brand

- **Name:** Oscila. **Taglines:** "El Niño & La Niña, made clear." / "El Niño e La Niña, de forma clara."
- **Logo:** Concept A "Thermocline" (circle split by a wave, warm above, cool below, warm side thicker to the east). Options B (the mark as the "o" in the wordmark) and C (pulse) are kept as alternatives.
- Canvas: https://claude.ai/artifact/N94rF2BQWj4ssaufE6LjAm
- **Brand colours:** El Niño coral `#E8613C`, La Niña ocean `#0E5A85`, deep ink `#0F1E2B`, sea mist `#F4F6F8`.
- **Type:** Sora (headings, wordmark), Inter (UI), tabular/monospace numerals for figures.

## Interface tokens (first proposal, dark mode)

| Token | Value | Use |
|---|---|---|
| `bg` | `#0B1118` | Page |
| `surface` | `#121A23` | Cards |
| `surface-2` | `#182330` | Raised / hover |
| `border` | `#243242` | Card borders |
| `text` | `#E8EEF3` | Main text |
| `text-muted` | `#8FA1B2` | Labels |
| `warm` | `#E8613C` | Brand accent, warm anomalies |
| `warm-glow` | `#F08A4B` | Hotspots |
| `cool` | `#2E8BC0` | Cool anomalies (a lighter logo blue for dark backgrounds) |
| `teal` | `#3FA7A0` | Water, rivers, reservoirs |
| `gold` | `#E3B35C` | Watch / caution |
| `danger` | `#E5484D` | Real warnings only |

Light-mode equivalents are defined in the same token file.

**Data scales:** diverging cool blue → neutral → warm orange-red for anomalies; brown (dry) → teal-blue (wet) for rain. Colour-blind safe (blue/orange). The same direction is used everywhere.

## Components (build in Storybook or a `/design` page)

- App shell: left sidebar (logo, nav, language switch, account), top bar
- KPI tile (big number, sparkline, change chip, source + time)
- ENSO gauge / arc (La Niña ← neutral → El Niño)
- Quick Answer card (headline, traffic light, "tendency, not forecast" note)
- Map container (MapLibre) + legend + floating glass panel
- Chart card (title, "What am I looking at?" tooltip, download menu)
- Liquid-fill circle (reservoir %)
- Activity / "What's new" feed item
- Tabs, buttons, inputs, toasts, empty and loading states, "data delayed" badge
- "Ask Oscila" floating button + chat panel (F12)

## Tasks

- [ ] Export logo SVGs (mark, wordmark, lockups A/B, dark/light, favicon set, app icons)
- [ ] Check the logo on `bg #0B1118`; adjust the blue half for dark mode if needed
- [ ] Tokens as CSS variables + Tailwind theme (dark + light)
- [ ] Fonts via `next/font` (Sora, Inter, a mono)
- [ ] Core components listed above
- [ ] Chart theme (ECharts/Plotly) using the tokens
- [ ] Map style (dark basemap) + anomaly colour ramps
- [ ] Accessibility checks: contrast ≥ 4.5:1 for body text, focus rings, reduced motion
- [ ] Mock-up of the ENSO Now home page (design canvas) before coding F05

## Acceptance criteria

- All pages use tokens only (no hard-coded colours).
- Light/dark toggle works and is remembered.
- Lighthouse accessibility score ≥ 95 on the home page.
