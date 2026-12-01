# F02 — Data pipeline (ETL, storage, scheduling)

| | |
|---|---|
| **Phase** | 0 (skeleton) → 1 (core data) → later phases add sources |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f02-data-pipeline` (then `feature/f02-<source>` per data source) |
| **Depends on** | F01 |
| **Used by** | F05–F10, F13, F15, F16, F12 (assistant tools), F14 (alerts) |

## Goal

Download, check, compute and publish all the data Oscila needs **automatically**, so the website mostly reads small, ready-made files. Heavy work happens in scheduled jobs, not when users visit. This is the key to staying on free tiers.

## Architecture

```
NOAA & other sources ──(GitHub Actions cron)──> services/etl (Python)
   download → validate → compute (anomalies, indices, composites) → write Parquet/Zarr/JSON/tiles
                                                         │
                                                         ▼
                                                 Cloudflare R2 (public read)
                                                         │
                              ┌──────────────────────────┴──────────────┐
                        apps/web (Next.js) reads files        analysis-api (on-demand slices)
```

## Sources handled here (details in `../reference/data-sources.md`)

| Source | Frequency | Phase |
|---|---|---|
| CPC text indices: weekly Niño, monthly Niño, **RONI**, ONI, SOI, trade-wind indices, OLR index | weekly / monthly | 0–1 |
| OISST v2.1 daily SST + anomaly (ERDDAP / NCEI) | daily | 1 |
| ERSSTv5 monthly (history, RONI checks) | monthly | 1 |
| CPC Global Unified Precipitation + Temperature (for composites) | daily → monthly aggregates | 1 |
| TAO/TRITON buoys (ERDDAP) | daily | 2 |
| GODAS / CPC heat content | pentad / monthly | 2 |
| CPC Blended OLR | daily | 2 |
| IRI seasonal forecasts | monthly | 3 |
| GEOGloWS, G-REALM, CPC soil moisture | daily / ~10-day / monthly | 4 |
| Other driver indices (DMI, TNA/TSA, RMM, PDO, AAO) | monthly / daily | 6 |

## Schedule

| Job | When |
|---|---|
| `daily` | OISST, OLR, TAO (and later GEOGloWS, alerts trigger) |
| `weekly` | Weekly Niño indices (Mon/Tue) |
| `monthly` | RONI/ONI, SOI, ERSST, CPC status text (after the 5th, and after the CPC discussion on the 2nd Thursday) |

## Pre-computed products (the "global cheap" trick)

For **every 0.5° land grid cell**, pre-compute once and refresh when inputs change:

- monthly climatology (1991–2020) of rain and temperature
- **ENSO composites**: mean anomaly in El Niño / La Niña / neutral years, by season (years classified with RONI)
- lag correlations of local rain/temperature with RONI (0–6 months)

Store as compact Zarr/Parquet so a Quick Answer for any place on Earth is just a file lookup.

## Good practices

- Cache everything; never hit NOAA on each page view.
- **Freshness metadata** in every output: `source`, `retrieved_at`, `valid_time`, `base_period`.
- **Fallback mirrors** (e.g., TAO from PMEL or CoastWatch ERDDAP).
- **Validation:** Niño‑3.4 computed from OISST must match CPC's weekly value within ~0.1 °C. Fail the job loudly otherwise.
- Retries with back-off; alert the maintainer (GitHub issue or email) when a job fails twice.
- Respect provider usage policies (rate limits, attribution).

## Tasks

- [ ] ETL package structure: `sources/`, `compute/`, `publish/`, `cli.py`
- [ ] R2 client + output conventions (paths, file naming, metadata JSON)
- [ ] Source: CPC text indices (weekly, monthly, RONI, ONI, SOI, winds, OLR index)
- [ ] Source: OISST daily (Niño boxes + Pacific anomaly map tiles)
- [ ] Source: ERSSTv5 monthly
- [ ] Source: CPC precip + temperature → monthly aggregates
- [ ] Compute: global ENSO composites + climatology + lag correlations (0.5°)
- [ ] Source: TAO/TRITON (temperature at depth, winds, SST)
- [ ] Source: CPC Blended OLR
- [ ] Source: GODAS / heat content index
- [ ] `status.json`: one small file with the latest values of all key indicators (feeds F05 and the assistant)
- [ ] GitHub Actions workflows: daily / weekly / monthly, with caching
- [ ] Validation checks + failure notifications
- [ ] Unit tests for parsers (fixed sample files in `tests/fixtures/`)

## Acceptance criteria

- `status.json` updates automatically and shows source + time for each value.
- The OISST-derived Niño‑3.4 matches CPC within tolerance for at least 4 consecutive weeks.
- A broken source does not break the site: the last good data stays, marked "delayed".
