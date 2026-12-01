# F16 — Other climate drivers

| | |
|---|---|
| **Phase** | 6 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f16-other-drivers` |
| **Depends on** | F02, F05 (status patterns), F13 (composites) |

## Goal

ENSO is the biggest player but not the only one. Show the other main "climate drivers" and how they combine with ENSO.

## Drivers to add

| Driver | Index | Why it matters | Source (free) |
|---|---|---|---|
| **Indian Ocean Dipole (IOD)** | DMI | Rain in East Africa, Australia, India, Indonesia | NOAA PSL time series |
| **Tropical Atlantic** | TNA / TSA SST indices, Atlantic meridional gradient | **Very important for northern and northeastern Brazil** and West Africa rain | NOAA PSL / CPC |
| **Madden–Julian Oscillation (MJO)** | RMM index (phase and amplitude) | 30–60-day rain pulses in the tropics; can trigger westerly wind bursts | Australian BoM |
| **Pacific Decadal Oscillation (PDO)** | PDO index | Slow background that can strengthen or weaken ENSO impacts | NOAA NCEI |
| **Southern Annular Mode (SAM/AAO)** | AAO index | Storm tracks and rain in southern South America, Australia | NOAA CPC |

## Content

- A "Climate drivers" page: one card per driver (status, short sparkline, "what it means").
- **Multi-driver composites** in My Region: e.g., "El Niño + warm tropical Atlantic" vs "El Niño + cool Atlantic".
- MJO phase diagram (the classic RMM circle).
- Learn articles for each driver (F11).

## Tasks

- [ ] ETL for each index
- [ ] Driver cards + page
- [ ] MJO phase diagram
- [ ] Multi-driver composites in F13
- [ ] Learn articles (EN + PT‑BR)

## Acceptance criteria

- Every driver card shows its source and update time.
- At least the Atlantic combination is available in My Region for South America.
