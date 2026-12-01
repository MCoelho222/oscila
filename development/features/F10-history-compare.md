# F10 — History & Compare

| | |
|---|---|
| **Phase** | 2 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f10-history-compare` |
| **Depends on** | F02 (RONI/ONI history, ERSSTv5), F03 |

## Goal

Put the current event in context: **how does it compare with past El Niños and La Niñas?**

## Content

- **RONI and ONI history since 1950**: warm and cold episodes shaded, with the official classification.
- **ONI − RONI gap chart**: a simple way to *show* global warming in the index (the whole tropics are warming).
- **Event comparison**: the current event overlaid on chosen past events (default: 1982/83, 1997/98, 2015/16), aligned by month of onset or of peak.
- **Event table**: start, end, peak value, peak month, duration, strength class. Sortable, downloadable.
- **Typical impacts** of strong events: a link to global composite maps (from F02) and to the Learn page.

## Tasks

- [ ] History chart with episode shading
- [ ] ONI − RONI gap chart
- [ ] Event comparison chart (choose events; align by onset/peak)
- [ ] Event table + CSV download
- [ ] Notes (EN + PT‑BR)

## Acceptance criteria

- The event table matches CPC's official RONI classification.
- Users can compare up to 5 past events with the current one.
