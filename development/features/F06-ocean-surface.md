# F06 — Ocean Surface (SST maps)

| | |
|---|---|
| **Phase** | 1 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f06-ocean-surface` |
| **Depends on** | F02 (OISST, ERSSTv5), F03 (map style, colour ramps) |

## Goal

Show **where the ocean is warmer or colder than normal today**, focused on the tropical Pacific, with a global view.

## Content

- **Daily SST anomaly map** (OISST v2.1, 0.25°), Pacific-centred, with the Niño boxes (1+2, 3, 3.4, 4) drawn on it.
- Toggle: anomaly / actual temperature; Pacific / global.
- **Time slider and animation** of the last 90 days ("watch warm water spread east").
- Click a point → small time series of SST and anomaly at that point.
- Niño box time series (computed from OISST daily, checked against CPC weekly).
- Note on **preliminary vs final** OISST (final about 2 weeks later).

## Data

OISST v2.1 (ERDDAP `ncdcOisst21NrtAgg` for near real time, `ncdcOisst21Agg` for final); ERSSTv5 for long-term context. See `../reference/data-sources.md`.

## Tasks

- [ ] ETL: daily anomaly tiles (PNG/WebP or Cloud-Optimized GeoTIFF) for Pacific and global views
- [ ] ETL: daily Niño box averages
- [ ] MapLibre layer + legend (diverging blue–orange ramp)
- [ ] Time slider + play/pause animation (respect reduced motion)
- [ ] Point click → time series (from pre-computed coarse grid or analysis API)
- [ ] Info notes (EN + PT‑BR): what an anomaly is, base period 1991–2020

## Acceptance criteria

- Today's map is available by mid-day UTC, or marked "delayed".
- The animation runs smoothly on a phone (tiles ≤ 300 KB each).
