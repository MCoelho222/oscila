# F08 — Atmosphere (SOI, winds, OLR)

| | |
|---|---|
| **Phase** | 2 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f08-atmosphere` |
| **Depends on** | F02 (SOI, wind indices, TAO winds, OLR), F03 |

## Goal

Show whether the **atmosphere is responding**, the "fast messenger" of ENSO, so users see when ocean and atmosphere are **coupled**.

## Content

- **SOI** (Tahiti − Darwin): monthly bars plus a 3-month smoothed line. Negative means El Niño-like. Note: the SOI jumps around much more than ocean indices.
- **Equatorial SOI** and the **850 mb trade-wind indices** (west, central and east Pacific).
- **Westerly wind bursts:** daily TAO winds along the equator (Hovmöller), since they often trigger Kelvin waves.
- **OLR anomaly map** (CPC Blended OLR, daily): low OLR = deep clouds and rain. During El Niño, more rain near the Date Line and less over Indonesia.
- **Coupling panel** (shared logic with F05): the ocean signal vs the atmosphere signal, side by side.

## Data

CPC text files (`soi`, `darwin`, wind indices, `olr`), TAO winds (ERDDAP), CPC Blended OLR (PSL THREDDS). See `../reference/data-sources.md`.

## Tasks

- [ ] SOI chart with smoothing
- [ ] Trade-wind index charts
- [ ] TAO wind Hovmöller
- [ ] OLR anomaly map + Date Line / Indonesia box time series
- [ ] Coupling panel
- [ ] Notes (EN + PT‑BR): Walker circulation diagram link to Learn

## Acceptance criteria

- The SOI and OLR tiles feed the F05 KPI row.
- The coupling logic is documented and identical in F05 and F08.
