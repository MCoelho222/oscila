# 00 — Vision and decisions

## Vision

**Oscila** is a free, bilingual (EN + PT‑BR), global website that shows the state of El Niño and La Niña (ENSO), explains *why* it is happening, shows what may come next, and lets anyone explore what ENSO means for **their own place**, including its **rain, temperature, rivers and reservoirs**.

It must be both:

- **a place to learn** (students, the curious public), and
- **a place to get a quick, trustworthy answer** (general public, water managers).

### Context at the start of the project (Dec 2026)

A strong El Niño is under way. NOAA's Niño‑3.4 index was about +2.5 °C in mid-November 2026, with a peak expected around December 2026 and the event lasting into early 2027. The first releases can be tested on a real, major event.

## Goals

1. **ENSO today:** is it happening, how strong, growing or fading?
2. **Why:** the physical drivers (surface heat, subsurface heat, winds, pressure, clouds/rain).
3. **What next:** official forecasts and how much the models agree.
4. **My place:** exploratory, trend and ENSO-impact analysis of climate, river and reservoir data, anywhere on Earth.

## Guiding rules

- Only **free** data; prefer **global** sources, NOAA first.
- Every number shows **its source** and **when it was last updated**.
- **Plain language** everywhere; each panel has a short "What am I looking at?" note.
- **Honesty:** ENSO-based tendencies are labelled as tendencies, not forecasts, and always sit next to the official seasonal forecast.
- Oscila is an **information and education tool, not an official warning service**.

## Audiences

| Persona | Typical question | Needs |
|---|---|---|
| 👤 General public (incl. students) | "Is El Niño happening? Does it affect where I live?" | Clear status, a simple answer for their place, a map of typical impacts, in their language |
| 💧 Water manager | "How will El Niño affect inflow to my reservoir this season?" | Flow and reservoir anomalies, ENSO-conditioned statistics, drought indices, downloads, alerts |
| 🎓 Student | "How does El Niño work?" | Visual explanations, live data, papers, an assistant to ask questions |

Future, specific audiences (farmers, health, energy…) may get dedicated views later (roadmap Phase 8).

## Two speeds on every page

1. **Quick Answer** (top, about 10 seconds): one headline sentence, a traffic light (🟢 / 🟡 / 🔴), big numbers, no jargon.
2. **Deep Dive** (expand/scroll): charts, maps, data, a "Why?" link to Learn, and downloads (CSV, PNG, PDF).

The home page has one search box: **"What does El Niño mean for my place?"**

## Brand (summary; see F03)

- **Name:** Oscila, from the *Southern Oscillation*. In Portuguese and Spanish it means "it oscillates".
- **Logo:** Concept A "Thermocline": a circle split by a wave, warm coral above and ocean blue below, with the warm part thickening to the east (El Niño).
- **Colours:** El Niño coral `#E8613C`, La Niña ocean `#0E5A85`, deep ink `#0F1E2B`, sea mist `#F4F6F8`.
- **Type:** Sora (headings/wordmark), Inter (interface).
- **Interface direction:** dark-first, data-dense, warm glows for heat, cool blues for cold (`reference/design-references.md`).
- Logo canvas: https://claude.ai/artifact/N94rF2BQWj4ssaufE6LjAm

## Decision log

| Date | Version | Decision |
|---|---|---|
| 2026-12-01 | v0.1 | Plan the dashboard around ENSO status, drivers, forecasts, and a regional analysis lab |
| 2026-12-01 | v0.1 | Core data: OISST, ERSSTv5, CPC Niño indices + RONI/ONI, TAO/TRITON, SOI, OLR; all free, no API keys |
| 2026-12-01 | v0.1 | Use **RONI** (NOAA's official ENSO index since 1 Feb 2026) as the main index; show ONI next to it |
| 2026-12-01 | v0.2 | Bilingual **EN + PT‑BR** from day 1 |
| 2026-12-01 | v0.2 | **Global from day 1**; national data only as optional add-ons |
| 2026-12-01 | v0.2 | **Free-tier hosting** only (except the small AI assistant cost) |
| 2026-12-01 | v0.2 | Include **rivers and reservoirs** |
| 2026-12-01 | v0.2 | **Other climate drivers** later (Phase 6) |
| 2026-12-01 | v0.3 | Audience: **general public + water managers**; no farmer-specific view for now |
| 2026-12-01 | v0.3 | Frontend: **Next.js** (TypeScript, App Router) |
| 2026-12-01 | v0.3 | **User accounts**: saved places + alerts |
| 2026-12-01 | v0.3 | **AI assistant** built on Claude ("Ask Oscila") for help, interpretation and feedback |
| 2026-12-01 | v0.3 | **MIT** license for code; partnerships welcome |
| 2026-12-01 | v0.3 | Name **Oscila**; logo Concept A "Thermocline" (an "organic" variant was tried and rejected) |
| 2026-12-01 | v0.3 | Interface style: dark-first, warm glow accents (from 10 reference images) |
| 2026-12-01 | v0.4 | Plan split into per-feature files in `development/` |

## Open questions

- [ ] Final logo choice (A, B or C) and colour tweaks for dark mode
- [ ] Domain name and trademark check (INPI, USPTO/EUIPO)
- [ ] Monthly budget cap for the AI assistant (e.g., US$10/month to start?)
- [ ] Auth provider: Supabase Auth or Auth.js + Neon
- [ ] First partners to approach
