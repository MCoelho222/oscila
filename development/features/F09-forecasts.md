# F09 — Forecasts

| | |
|---|---|
| **Phase** | 2 (links/embeds) → 3 (IRI place outlooks) → 5 (raw forecast data) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f09-forecasts` |
| **Depends on** | F02, F03 |
| **Used by** | F05 (Quick Answer traffic light), F13 (outlook for a place), F12 |

## Goal

Show **what may happen next**, for ENSO itself and for rain and temperature at the user's place, using official forecasts and showing **how much the models agree**.

## Content

- **ENSO probabilities:** official CPC probabilities (El Niño / neutral / La Niña by season).
- **Model plume:** the IRI multi-model plume of Niño‑3.4 (embedded or linked at first; plotted from data later).
- **Agencies view:** NOAA CPC, IRI, BoM, Copernicus C3S, WMO.
- **Seasonal outlook for a place** (Phase 3): IRI probabilistic forecast, the chance of above / near / below normal rain and temperature for the next seasons. NMME as an alternative.
- Always shown **next to** the ENSO-based tendencies (F05/F13), with a clear explanation of the difference.

## Data

| Source | Access | Key |
|---|---|---|
| CPC ENSO probabilities | Monthly discussion page | No |
| IRI ENSO plume + seasonal forecasts | IRI Data Library (OPeNDAP/HTTP) | No |
| NOAA NMME | CPC / IRI Data Library | No |
| Copernicus C3S (optional) | CDS API | Free account + key |

## Tasks

- [ ] Phase 2: forecast page with official images/links and short explanations
- [ ] Phase 3: ETL for IRI seasonal probabilistic forecasts (global grid) → place lookup
- [ ] Phase 3: outlook badge in Quick Answer and My Region
- [ ] Phase 5: plume chart from model data; model spread indicator
- [ ] Notes (EN + PT‑BR): "what a probabilistic forecast means"

## Acceptance criteria

- The forecast page states the issue date of each forecast.
- A place outlook is available for any land point (Phase 3).
