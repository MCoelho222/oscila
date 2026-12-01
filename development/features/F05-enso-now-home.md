# F05 — ENSO Now (home page) + Quick Answer

| | |
|---|---|
| **Phase** | 1 (MVP) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f05-enso-now` |
| **Depends on** | F02 (`status.json`, composites), F03, F04 |
| **Used by** | F12 (assistant reads the same status), F14 (alerts on status change) |

## Goal

In 10 seconds, anyone knows **whether El Niño or La Niña is happening, how strong it is, where it is heading**, and **what it usually means for their place**.

## Layout (dark-first, see design references)

1. **Search box:** "What does El Niño mean for my place?" (city, map click, or device location with permission).
2. **Status card:** El Niño / La Niña / Neutral, the official NOAA alert (Watch / Advisory / none), and the strength class (weak / moderate / strong / very strong).
3. **ENSO gauge:** latest weekly Niño‑3.4 and monthly RONI on a La Niña ← neutral → El Niño arc.
4. **KPI row, "the four vital signs"**, each with a big number, a 12-month sparkline and a change chip:
   1. Surface heat: Niño‑3.4 anomaly
   2. Heat below the surface: equatorial heat content anomaly (from Phase 2; placeholder before)
   3. Winds: trade-wind anomaly
   4. Pressure and clouds: SOI (and OLR near the Date Line from Phase 2)
5. **Coupling check:** a traffic light that turns green when the ocean says El Niño and the atmosphere agrees (negative SOI, weak trades, more clouds over the central Pacific).
6. **SST anomaly map** (from F06) as the hero visual, with glowing hotspots.
7. **Comparison chart:** the current event over 1982/83, 1997/98 and 2015/16 (from F10, simple version here).
8. **"What the agencies say" strip:** NOAA, BoM and WMO status side by side (they use different indices and thresholds; disagreement is shown, not hidden).
9. **What's new feed:** latest official updates, data refreshes.

## Quick Answer card (for a place)

- Headline from a template (F04), e.g. *"Strong El Niño, likely to last until March. In past El Niño years, Dec–Feb here was usually drier than normal (−25%)."*
- Traffic light (🟢 / 🟡 / 🔴) based on the size of the composite anomaly and agreement with the seasonal outlook (F09, once available).
- A fixed line: "Based on past El Niño years. This is a tendency, not a forecast." plus a link to the official seasonal outlook.
- "See details" → F13 for that place.

## Indices shown

- **RONI** (official since Feb 2026) as the main number; **ONI** next to it, with a tooltip that explains the difference (the gap between them shows global warming).
- Thresholds: ±0.5 °C for 5 overlapping seasons; strength classes weak 0.5–0.9, moderate 1.0–1.4, strong 1.5–1.9, very strong ≥ 2.0.

## Tasks

- [ ] Page layout and responsive grid (phone first)
- [ ] Status card + strength class logic (from `status.json`)
- [ ] ENSO gauge component
- [ ] KPI tiles with sparklines and change chips
- [ ] Coupling check rules (documented thresholds)
- [ ] Place search → Quick Answer (reads pre-computed composites)
- [ ] Agencies strip (NOAA/BoM/WMO status: parsed or entered monthly)
- [ ] Freshness badges ("updated 3 h ago"; yellow/red when late)
- [ ] "What am I looking at?" notes (EN + PT‑BR)
- [ ] SEO + social preview image (status of the day)

## Acceptance criteria

- The home page loads in under 2 s on a mid-range phone (cached data).
- Every number shows its source and update time.
- The Quick Answer works for any land point on Earth.
