# F13 — My Region (analysis lab)

| | |
|---|---|
| **Phase** | 3 (v1) → 5 (v2: extremes, reports, uploads) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f13-my-region` (split: `-selection`, `-eda`, `-trends`, `-enso`, `-extremes`, `-reports`) |
| **Depends on** | F02, F04 (search, basins), analysis API (F01); F09 for outlooks |
| **Used by** | F14 (saved places, alerts), F15, F12 |

## Goal

Turn Oscila from a monitor into a tool. A user picks **any place or basin on Earth** and gets an automatic analysis of its climate and of how ENSO affects it.

## 1. Choosing a region

- Click a **point** (nearest grid cell + nearest stations).
- Draw a **polygon**, or **upload a shapefile/GeoJSON** (e.g., a river basin) (v2).
- Search a place, or pick country → state/province (GADM / Natural Earth) or a river basin (HydroBASINS).

## 2. Data (details in `../reference/data-sources.md`)

| Data | Key |
|---|---|
| NOAA GHCN-Daily stations via the **NCEI Access Data Service** (no token) | No |
| NOAA CPC Global Unified Precipitation and Temperature (0.5°, daily) | No |
| GPCP monthly | No |
| OISST (coastal SST) | No |
| Optional: CHIRPS, NASA POWER (no key); ERA5 (free key); national add-ons | varies |

## 3. Analyses

**A. Exploratory (v1)**
- Time series (daily → monthly → annual), missing-data report, station metadata
- Climatology (the "typical year") with monthly boxplots
- Anomalies vs 1991–2020
- Distributions: histograms, wet-day frequency, percentiles
- Data quality: gaps, suspicious values, station changes

**B. Trends (v1)**
- Mann–Kendall + Sen's slope (per year and per season)
- Pettitt change-point test
- Moving averages (e.g., 10-year)

**C. Extremes (v2)**
- ETCCDI indices: Rx1day, Rx5day, R95p, CDD, TX90p…
- Return periods (GEV / Gumbel)
- Drought: SPI‑1/3/6/12 (SPEI optional)

**D. ENSO link (v1, the special part)**
- **Composites:** rain/temperature anomaly in El Niño vs La Niña vs neutral years, by season (RONI classification)
- **Lag correlation** with Niño‑3.4/RONI, 0–6 months
- **Risk shift:** how much more likely a very wet or very dry season is under El Niño
- **This event so far** vs past strong El Niños
- **Seasonal outlook** for the place (F09)

**E. Output**
- CSV download of processed data
- One-click PDF/HTML report (v2), bilingual
- Shareable link with region and settings
- "Save this place" (F14)

## 4. Plain-language results

Each analysis ends with a sentence anyone can read (template, EN + PT‑BR), for example:

> "Rainfall in this basin in Oct–Dec has increased by about 12 mm per decade since 1980 (statistically significant). During El Niño years this season is, on average, 35% wetter than normal."

## 5. How it runs (free-tier friendly)

- Point Quick Answers come from **pre-computed global grids** (F02).
- Custom polygons, stations and uploads call the **analysis API** (FastAPI), which fetches only the needed slice (OPeNDAP / ERDDAP / NCEI API) and caches the results.
- Show a friendly "waking up the analysis server…" message when the free API is asleep.

## Tasks

- [ ] Region selection UI (point, search, admin unit, basin)
- [ ] Analysis API: region → data slice (gridded + stations), caching
- [ ] EDA module + charts
- [ ] Trend module (`pymannkendall`, Pettitt)
- [ ] ENSO module (composites, lag correlations, risk shift)
- [ ] Outlook badge (F09)
- [ ] Result sentences (templates, both languages)
- [ ] CSV export, share link
- [ ] v2: polygon drawing, shapefile/GeoJSON upload, extremes, SPI, return periods, PDF report

## Acceptance criteria

- A point analysis returns in under 5 s when the API is awake (under 60 s from cold start).
- Results for a test basin match a reference calculation in a notebook.
- Every chart has a plain-language sentence in both languages.
