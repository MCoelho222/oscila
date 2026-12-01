# Roadmap

Phases group features into releases. A phase is "done" when its result is live and usable.

| Phase | Features | Result |
|---|---|---|
| **0 — Setup** | F01 project setup · F02 pipeline skeleton · F03 brand tokens · F04 i18n shell · F17 license & repo basics | Data arriving automatically every day; bilingual site shell online |
| **1 — MVP** | F05 ENSO Now (Quick Answer, KPI row, RONI/ONI, weekly Niño, SOI) · F06 Ocean Surface map · F02 pre-computed global ENSO composites · F04 global place search | A public status page that answers "what does El Niño mean for my place?" anywhere on Earth |
| **2 — Physics, Learn & assistant v1** | F07 subsurface · F08 atmosphere · F10 history · F11 Learn · F12 assistant v1 (help + explanations) + feedback button · F09 forecast links | Shows *why* El Niño happens; users can ask questions |
| **3 — My Region v1 + accounts** | F13 My Region v1 (selection, EDA, trends, ENSO composites, outlook) · F14 sign-up + saved places · F12 data tools | The analysis lab, personal |
| **4 — Rivers & Reservoirs** | F15 (GEOGloWS, G-REALM, soil moisture, flow statistics, lag analysis, SSI) | Water tools for managers |
| **5 — Extremes, reports & alerts** | F13 v2 (extremes, SPI, return periods, reports, shapefile upload) · F14 alerts · F12 feedback summaries · F09 forecast data | A full regional decision-support tool |
| **6 — Other climate drivers** | F16 (IOD, tropical Atlantic, MJO, PDO, SAM) | A picture beyond ENSO |
| **7 — Refinements** | F15 bias correction · national add-ons (ANA, INMET, USGS…) · more languages (Spanish) · PWA | Polished and locally accurate |
| **8 — Specific audiences (future)** | New features (farmers, health, energy…) | Wider reach |

## Dependency sketch

```
F01 ─┬─> F02 ─┬─> F05 ─> F06 ─> F07 ─> F08 ─> F10
     │        ├─> F13 ─> F15
     │        └─> F09
     ├─> F03 ─> (all UI features)
     ├─> F04 ─> (all UI features)
     ├─> F14 (needs F01 auth) ─> alerts use F02 + F13 + F15
     ├─> F11 ─> F12 (assistant uses Learn content, then data tools from F02/F13/F15)
     └─> F17 (from day 1, ongoing)
F16 builds on F02 + F05 + F13
```

## Suggested first sprint (Phase 0)

1. F01: create the monorepo, Next.js app, Python packages, CI, MIT license.
2. F04: i18n setup with `en` and `pt-BR` message files and a language switch.
3. F03: colour and type tokens (dark + light) in Tailwind/CSS variables; logo SVGs in `apps/web/public/brand/`.
4. F02: first ETL job (CPC text indices → Parquet in R2) running daily on GitHub Actions.
5. Deploy the shell to the free host; show "last data update" on a placeholder home page.
