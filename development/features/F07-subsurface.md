# F07 — Under the Surface (TAO buoys, heat content)

| | |
|---|---|
| **Phase** | 2 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f07-subsurface` |
| **Depends on** | F02 (TAO, GODAS, heat content), F03 |

## Goal

Show the "slow memory" of El Niño, **the heat stored below the surface**: is more warm water coming (Kelvin waves), or is the "tank" emptying (recharge–discharge)?

## Content

- **Equatorial cross-section** (longitude × depth, 0–300 m) coloured by temperature anomaly. Kelvin waves appear as a moving warm bulge.
- **20 °C isotherm depth** along the equator (a proxy for the thermocline, the "water table" of the ocean).
- **Heat content index** time series (CPC equatorial upper-ocean heat content, 180°–100°W).
- **Hovmöller diagram** (longitude × time) of subsurface anomaly or 20 °C depth, to watch waves travel.
- Buoy map: which TAO/TRITON buoys reported today (data gaps are normal and shown).
- Teaching note: the recharge–discharge idea, with an animation link to Learn (F11).

## Data

TAO/TRITON daily (ERDDAP `pmelTaoDyT`, `pmelTaoDySst`, other `pmelTaoDy*` variables), GODAS (gridded fallback), CPC heat content index. See `../reference/data-sources.md`.

## Tasks

- [ ] ETL: daily TAO profiles → gridded equatorial section (interpolate gaps; flag them)
- [ ] ETL: GODAS pentad/monthly section as a smooth fallback
- [ ] ETL: heat content index time series
- [ ] Cross-section chart (heatmap with depth axis reversed)
- [ ] Hovmöller chart
- [ ] Buoy status map
- [ ] Explanatory notes (EN + PT‑BR)

## Acceptance criteria

- The cross-section updates daily and clearly marks interpolated areas.
- The heat content tile feeds the F05 KPI row.
