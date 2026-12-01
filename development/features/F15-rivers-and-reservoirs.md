# F15 — Rivers & Reservoirs

| | |
|---|---|
| **Phase** | 4 (core) → 7 (bias correction, national add-ons) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f15-rivers-reservoirs` |
| **Depends on** | F02, F04 (basins), F13 (region selection, statistics) |
| **Used by** | F14 (alerts), F12 (`get_river_reservoir`) |

## Goal

For water managers, rainfall is only the input. What counts is how it turns into **river flow, soil water and reservoir storage**, with delays of weeks to months. ENSO often gives several months of warning, which is valuable lead time.

## Questions answered

- Is my river above or below normal now, and what happened in past El Niño years?
- How are the large reservoirs and lakes in my region doing (level vs normal)?
- Is the soil wetter or drier than normal (how much of the next rain will become runoff)?
- How long after an El Niño peak does my basin feel the effect (lag)?

## Data (details in `../reference/data-sources.md`)

| Data | What | Key |
|---|---|---|
| **GEOGloWS ECMWF Streamflow** | Modelled flow, ~7 million reaches; ~80-year daily history + 15-day ensemble forecast; REST API + `geoglows` Python package; bulk on AWS | No |
| **G-REALM** (USDA/NASA) | Satellite altimetry levels of large lakes/reservoirs, near real time | No |
| **Hydroweb.next** (CNES/Theia) | Levels of lakes, reservoirs, river virtual stations (STAC API) | Free account + key |
| **DAHITI** | Level, area and **volume** of lakes/reservoirs | Free registration |
| **CPC Soil Moisture** | Monthly soil-moisture anomaly, 0.5°, 1948– | No |
| **GRACE / GRACE-FO** | Total water storage change, monthly, coarse | Free Earthdata login |
| **GloFAS** | Discharge reanalysis + forecasts, incl. seasonal | Free account + key |
| **GRDC** | Observed discharge, ~10,000 gauges | Free registration |
| **GRanD / GeoDAR** | Dam and reservoir locations and characteristics | No |
| Optional national: ANA HidroWeb + SAR (Brazil), USGS (USA)… | Observed flows and reservoir data | Varies |

## Analyses

- **Flow and level anomalies** with percentiles ("8th lowest October in 45 years").
- **ENSO-conditioned statistics:** flow-duration curves and seasonal distributions in El Niño vs La Niña vs neutral years.
- **Lag analysis:** RONI vs flow, lags 0–12 months.
- **Drought indices:** SPI (rain), SSI (streamflow), soil-moisture percentiles.
- **Reservoir view:** level with normal band (10th–90th percentile), current status, the same months in past El Niño years.
- **Water-balance timeline:** rain → soil moisture → flow → reservoir level, for one basin.

## Quick Answer example

> 🟡 "River X at your point is at the 22nd percentile for November. In past strong El Niño years, Dec–Mar flows here were on average 30% below normal. Soil is drier than normal, so expect lower runoff from the next rains."

## Cautions shown in the app

- GEOGloWS flows are **model results**, not measurements; they can be biased. Show local gauges next to them where available (bias correction in Phase 7).
- Altimetry covers only water bodies crossed by satellite tracks, and measures **level**, not volume (unless DAHITI provides volume).
- Reservoir levels also reflect **human operation** (releases, hydropower).

## Tasks

- [ ] ETL: GEOGloWS historical simulation → per-reach monthly statistics (on demand + cache)
- [ ] ETL: G-REALM levels (all products) → time series + percentiles
- [ ] ETL: CPC soil moisture monthly anomalies
- [ ] River reach picker (map click → nearest reach; basin outlet)
- [ ] Reservoir picker (map of G-REALM/DAHITI bodies + GRanD info)
- [ ] Charts: flow anomaly, flow-duration curves by ENSO phase, lag correlation, SSI, reservoir band
- [ ] Water-balance timeline
- [ ] Quick Answer templates (EN + PT‑BR)
- [ ] Alert conditions for F14
- [ ] Phase 7: gauge comparison + simple bias correction; national add-ons

## Acceptance criteria

- Any river reach on Earth returns flow statistics by ENSO phase.
- At least 100 large reservoirs show current level vs normal.
- Model vs gauge cautions are visible on every flow chart.
