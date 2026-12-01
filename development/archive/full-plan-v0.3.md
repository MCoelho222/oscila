# Oscila — El Niño & climate dashboard plan

*Version 0.3 — 1 December 2026 — living document, to be extended with new ideas*

> **What changed in v0.3:** proposed name **Oscila** and logo; **Next.js** chosen; **user accounts** (saved places + alerts); audience refocused on the **general public and water managers** (no separate farmer view for now); new **AI assistant (Claude)** section; partnerships; **MIT** license.
>
> **v0.2:** audiences, bilingual EN + PT‑BR, global from day 1, free-tier hosting, Rivers & Reservoirs module, other climate drivers on the roadmap.

## Name and identity (proposed)

- **Name: Oscila.** From the *Southern Oscillation*, the "SO" in ENSO. In Portuguese and Spanish *oscila* means "it oscillates", and it is easy to say in English. One short word that means the back-and-forth between El Niño and La Niña.
- **Taglines:** EN "El Niño & La Niña, made clear." · PT‑BR "El Niño e La Niña, de forma clara."
- **Logo (preferred, Concept A "Thermocline"):** a circle (the ocean / the globe) split by one wave. Coral warm water sits above and ocean-blue cold water below. The warm part thickens toward the east (right), as it does in El Niño. It works as an app icon and favicon down to 16 px. *(An "organic" variant was tried and set aside.)*
- **Colours:** El Niño coral `#E8613C`, La Niña ocean `#0E5A85`, deep ink `#0F1E2B`, sea mist `#F4F6F8`. **Type:** Sora (wordmark/headings), Inter (interface).
- **Interface style direction:** dark-first, data-dense dashboard with warm glowing accents. See `claude/design-references.md`.
- Design canvas with the logo and the alternatives: https://claude.ai/artifact/N94rF2BQWj4ssaufE6LjAm
- Alternative names considered: *Pulso* / *Pacific Pulse*, *Niño Lens*.
- **Before committing:** check domain availability (e.g., oscila.org / oscila.earth / oscila.app) and trademarks (INPI in Brazil, USPTO/EUIPO), since "oscila" is a common word.

---

## 0. Why now, and what this dashboard is for

A strong El Niño is under way in late 2026. In mid-November, NOAA's Niño‑3.4 index was about **+2.5 °C**, and the event is expected to peak around December 2026 and last through early 2027. This makes it a good time to build and test the dashboard on a real, major event.

**Goal:** one place where anyone can:

1. **See the state of El Niño today.** Is it happening, how strong is it, and is it growing or fading?
2. **See *why*.** Show the physical drivers: ocean surface heat, heat stored below the surface, winds, air pressure, and clouds and rain.
3. **See what may come next.** Show the official forecasts and how much the models agree.
4. **Explore their own region.** Run exploratory, trend and ENSO-impact analysis on the climate data, **river flows and reservoirs** for any place on Earth they choose.

**Guiding rules**

- Only **free** data. Prefer **global** sources, NOAA first.
- Every number on screen shows **where it came from** and **when it was last updated**.
- Use plain language. Each panel has a short "What am I looking at?" note.

### 0.1 Decisions (v0.2)

| Topic | Decision |
|---|---|
| **Main audience** | The **general public** (including students) and **water managers** (reservoirs, water supply, hydropower, river basin committees) |
| **Future audiences** | More specific groups (e.g., farmers, health, energy) may get dedicated views later. Not in the first releases |
| **Purpose** | Both a place to **learn** and a place to **get a quick answer fast** |
| **Languages** | **English and Brazilian Portuguese (PT‑BR)** from the first release |
| **Coverage** | **Truly global from day 1.** Any point or basin on Earth, with no Brazil-only features in the core |
| **Hosting** | **Free tier only** (see §4.1) |
| **Hydrology** | **Yes:** connect ENSO to **rivers and reservoirs** (see §5.6) |
| **Other climate drivers** | **Yes, later:** Indian Ocean Dipole, tropical Atlantic, MJO, PDO, SAM (see §7, Phase 6) |
| **Frontend** | **Next.js** (React, App Router) with TypeScript |
| **Accounts** | **Yes:** users can sign up to **save places** and **receive alerts** (see §4.4) |
| **AI assistant** | **Yes:** a Claude-based assistant for help, interpretation and feedback (see §5.7) |
| **Partnerships** | Welcome (see §8.1) |
| **License** | **MIT** for the code; each data source keeps its own terms (see §8.2) |

### 0.2 Who uses it, and what they need

| Persona | Typical question | What they need from us |
|---|---|---|
| 👤 **General public** | "Is El Niño happening? Does it affect where I live? Will this summer be wetter or drier?" | A clear status, a simple answer for *their place*, and a map of typical impacts, in their own language |
| 💧 **Water manager** | "How will El Niño affect inflow to my reservoir and river flows this season?" | River-flow and reservoir-level anomalies, ENSO-conditioned flow statistics, drought indices, downloadable data, alerts |
| 🎓 **Student** (part of the general public) | "How does El Niño actually work?" | Visual explanations, live data to explore, links to key papers, an assistant to ask questions |

*Later, possible dedicated views for specific groups (e.g., farmers: crop calendars and planting advice).*

### 0.3 Two speeds: "Quick Answer" and "Deep Dive"

The same dashboard serves people in a hurry and people who want to learn. Every page has two layers:

1. **Quick Answer (top of page, 10 seconds):**
   - One headline sentence, e.g. *"Strong El Niño, likely to last until March. In your area, El Niño summers are usually drier than normal."*
   - A traffic-light icon (🟢 normal / 🟡 watch / 🔴 high risk).
   - Big numbers only. No jargon.
2. **Deep Dive (expand / scroll, for those who want it):**
   - The charts, maps and data behind the headline.
   - A short "Why?" explanation linking to the Learn page.
   - Download buttons (CSV, PNG, PDF report).

On the **home page**, a single search box answers *"What does El Niño mean for my place?"*. The user types a city, clicks the map, or uses their device location (only with their permission), and gets a Quick Answer card in about a second.

> ⚠️ Honesty rule: Quick Answers based on **past El Niño years** are *tendencies*, not forecasts. Each card says so in one line ("In past El Niño years, …") and links to the official seasonal forecast for the same place.

---

## 1. Dashboard structure (pages)

| # | Page | What it answers | Main data |
|---|------|-----------------|-----------|
| 1 | **ENSO Now** (home) | Is El Niño on? How strong? | RONI/ONI, weekly Niño indices, official alert status |
| 2 | **Ocean Surface** | Where is the Pacific warm or cold today? | Daily OISST maps and anomalies |
| 3 | **Under the Surface** | Is more warm water coming, or is the "tank" emptying? | TAO buoys (subsurface temperature, 20 °C isotherm depth), heat content index |
| 4 | **Atmosphere** | Is the atmosphere responding, so the system is coupled? | SOI, TAO winds / trade-wind indices, OLR |
| 5 | **Forecasts** | What happens next? | Links/embeds of the CPC, IRI, BoM and C3S forecasts; model plume |
| 6 | **History & Compare** | How does this event compare with 1982/83, 1997/98 and 2015/16? | RONI/ONI history, ERSSTv5 |
| 7 | **My Region** (analysis lab) | What does ENSO do to rain and temperature where I live? | Station and gridded rain/temperature data (see §5) |
| 8 | **Rivers & Reservoirs** | How will river flows and reservoir levels respond? | Global modelled streamflow, satellite reservoir levels, soil moisture, drought indices (see §5.6) |
| 9 | **Learn** | What is El Niño? | Diagrams, animations, glossary, papers, dashboards, all in EN and PT‑BR |
| 10 | **My Oscila** (signed-in users) | My saved places, my alerts | Saved places, alert settings, language, recent Quick Answers |

**On every page:** an **"Ask Oscila"** assistant button (§5.7) and a small **feedback** button.

### 1.1 "ENSO Now" home page: suggested layout

- **Status card:** El Niño / La Niña / Neutral, with the official NOAA alert (Watch / Advisory / none) and a strength label (weak / moderate / strong / very strong).
- **Gauge or thermometer:** latest weekly Niño‑3.4 and latest monthly RONI.
- **Four mini-panels ("the four vital signs")**, each with a sparkline of the last 12 months:
  1. Surface heat: Niño‑3.4 anomaly
  2. Heat below the surface: equatorial heat content anomaly
  3. Winds: trade-wind anomaly (are the trades weak or strong?)
  4. Air pressure and clouds: SOI and OLR anomaly near the Date Line
- **"Coupling check":** a simple traffic light. When the ocean says El Niño **and** the atmosphere agrees (negative SOI, weak trades, more clouds over the central Pacific), the event is "coupled" and more likely to last.
- **Comparison chart:** the current event plotted on top of the past strong El Niños.

> Teaching note: the ocean is the *slow memory* of the system and the atmosphere is the *fast messenger*. Showing both side by side is what makes this dashboard more than a single number.

---

## 2. Public dashboards to link or embed (all free)

| Source | What you get | Link |
|---|---|---|
| NOAA CPC — ENSO Diagnostic Discussion | Official monthly status, alert, probabilities | https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso_advisory/ensodisc.shtml |
| NOAA CPC — Weekly ENSO update (slides) | Weekly expert summary of all indicators | https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/lanina/enso_evolution-status-fcsts-web.pdf |
| NOAA CPC — RONI page (new official index) | Historical warm/cold episodes using RONI | https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/ |
| NOAA CPC — RONI announcement | Why NOAA changed index in Feb 2026 | https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/announcement.php |
| NOAA Climate.gov — ENSO Blog | Plain-language monthly explanations | https://www.climate.gov/news-features/blogs/enso |
| IRI / Columbia University — ENSO Forecast | Multi-model plume and probabilities | https://iri.columbia.edu/our-expertise/climate/forecasts/enso/current/ |
| Australian Bureau of Meteorology — Climate Driver Update | ENSO + Indian Ocean Dipole, a second opinion (uses a ±0.8 °C threshold) | https://www.bom.gov.au/climate/enso/ |
| NOAA PMEL — TAO/TRITON array | Real-time buoy plots | https://www.pmel.noaa.gov/gtmba/ |
| NOAA PSL — Multivariate ENSO Index (MEI.v2) | Combined ocean + atmosphere index | https://psl.noaa.gov/enso/mei/ |
| NOAA Coral Reef Watch — ENSO conditions | Status and SST anomaly maps | https://www.coralreefwatch.noaa.gov/satellite/analyses_guidance/enso_current_conditions.php |
| Climate Reanalyzer (Univ. of Maine) | Daily global SST charts | https://climatereanalyzer.org/clim/sst_daily/ |
| WMO — El Niño/La Niña updates | International consensus | https://wmo.int/topics/el-nino-la-nina-phenomena |
| Copernicus C3S — Seasonal forecasts | European multi-model seasonal outlooks | https://climate.copernicus.eu/seasonal-forecasts |
| CPTEC/INPE (Brazil) | ENSO status and impacts for Brazil | https://enos.cptec.inpe.br/ |
| earth.nullschool.net | Animated global winds and SST (great visuals) | https://earth.nullschool.net/ |

**Design idea:** a "What do the agencies say?" strip that shows NOAA, BoM and WMO side by side. They do not always agree, because they use different indices and thresholds, and that disagreement is itself useful to see.

---

## 3. Core data sources and how to get them

Summary: **none of the core sources need an API key.** They are all free NOAA services.

### 3.1 How NOAA data is usually served (quick primer)

| Access type | What it is (plain language) | Good tool |
|---|---|---|
| **Plain text files (ASCII)** | Tables you can read like a CSV | `pandas.read_fwf` / `read_csv` |
| **ERDDAP** | A web service where you build a URL that says "give me this variable, for this area and time, as CSV/JSON/NetCDF". Behaves like a REST API. | `erddapy` (Python), or plain HTTP |
| **THREDDS / OPeNDAP** | A server that lets you open a remote NetCDF file and download only the slice you need, without the whole file | `xarray.open_dataset(url)` |
| **NetCDF files** | The standard "3D spreadsheet" format for gridded climate data (time × lat × lon) | `xarray`, `netCDF4` |

### 3.2 Daily Sea Surface Temperature — NOAA OISST v2.1

- **What:** daily global SST and SST anomaly on a 0.25° grid, built from satellites, ships, buoys and Argo floats.
- **Coverage:** 1 Sep 1981 to present, **updated every day**.
- **Two versions:** *Preliminary* (near real time, ~1–2 day delay) and *Final* (released about 2 weeks later). Use preliminary for "today" and final for history.
- **API key:** No.
- **Access:**
  - ERDDAP, Final: https://coastwatch.pfeg.noaa.gov/erddap/griddap/ncdcOisst21Agg.html (dataset ID `ncdcOisst21Agg`; a version with −180/180 longitudes is `ncdcOisst21Agg_LonPM180`)
  - ERDDAP, Preliminary/NRT: `ncdcOisst21NrtAgg` (and `ncdcOisst21NrtAgg_LonPM180`) on the same server
  - NCEI direct files: https://www.ncei.noaa.gov/data/sea-surface-temperature-optimum-interpolation/v2.1/access/avhrr/
  - Product page: https://www.ncei.noaa.gov/products/optimum-interpolation-sst
- **Example ERDDAP request** (anomaly for the Niño‑3.4 box on one day, as CSV):
  ```
  https://coastwatch.pfeg.noaa.gov/erddap/griddap/ncdcOisst21Agg_LonPM180.csv?anom[(2026-11-20T12:00:00Z)][(0.0)][(-5):(5)][(-170):(-120)]
  ```
  (The `[(0.0)]` is the depth dimension, which is always the surface.)
- **Use on the dashboard:** Pacific anomaly map, daily Niño box averages that we compute ourselves, and an animated "warm water spreading" loop.

### 3.3 Long-term monthly SST — NOAA ERSSTv5 (for history and RONI)

- **What:** monthly global SST on a 2° grid from 1854. This is the dataset behind the official ONI/RONI.
- **API key:** No.
- **Access:** ERDDAP `nceiErsstv5`: https://coastwatch.pfeg.noaa.gov/erddap/griddap/nceiErsstv5.html
- **Note:** ERSST version 6 now exists, and CPC already shows a RONI computed with v6. Keep an eye on which version becomes the official one.

### 3.4 Niño indices (weekly and monthly), ONI and RONI — NOAA CPC

All of these are **plain text files, no key, no limit**. Download them with a simple HTTP GET.

| Index | Frequency | File |
|---|---|---|
| Weekly Niño 1+2, 3, 3.4, 4 (OISST, 1991–2020 base) | Weekly (Mondays) | https://www.cpc.ncep.noaa.gov/data/indices/wksst9120.for |
| Monthly Niño indices | Monthly | https://www.cpc.ncep.noaa.gov/data/indices/sstoi.indices |
| **RONI** (official since 1 Feb 2026) | Monthly (3-month running mean) | https://www.cpc.ncep.noaa.gov/data/indices/RONI.ascii.txt |
| ONI (legacy, still published) | Monthly (3-month running mean) | https://www.cpc.ncep.noaa.gov/data/indices/oni.ascii.txt |
| Weekly **relative** Niño indices and other files | Weekly | listed at https://www.cpc.ncep.noaa.gov/data/indices/ |

- **What RONI is:** the Niño‑3.4 anomaly **minus** the average anomaly of the whole tropical ocean (20°S–20°N), rescaled. Global warming makes all tropical oceans warmer, so this removes that background warming and measures only the *contrast*, which is what actually drives the weather.
- **Thresholds:** El Niño when RONI ≥ +0.5 °C (La Niña when ≤ −0.5 °C) for five overlapping 3-month seasons. Strength classes are commonly weak (0.5–0.9), moderate (1.0–1.4), strong (1.5–1.9) and very strong (≥ 2.0).
- **Dashboard tip:** show ONI and RONI together. The gap between them is a nice way to *show* global warming.

### 3.5 TAO/TRITON buoys — subsurface temperature and winds (NOAA PMEL)

- **What:** about 55 moored buoys along the equatorial Pacific. They measure air and sea temperature from the surface down to 500 m, plus winds, humidity and currents. They give the "under the surface" view that satellites cannot.
- **Coverage:** 1977 to present. Daily averages are refreshed every day; recent days can still be revised for up to about 25 days.
- **API key:** No.
- **Access (ERDDAP, tabledap):**
  - Daily temperature at depth: dataset `pmelTaoDyT`
    - https://data.pmel.noaa.gov/pmel/erddap/tabledap/pmelTaoDyT.html
    - Mirror: https://coastwatch.pfeg.noaa.gov/erddap/tabledap/pmelTaoDyT.html
  - Daily SST: `pmelTaoDySst`
  - Other daily variables (winds, 20 °C isotherm depth, heat content, etc.) follow the same `pmelTaoDy*` naming. Search "pmelTaoDy" on the ERDDAP server to list them, e.g. https://data.pmel.noaa.gov/pmel/erddap/search/index.html?searchFor=pmelTaoDy
  - Python: `erddapy` handles these requests.
- **Example request** (temperature profiles at one buoy, CSV):
  ```
  https://data.pmel.noaa.gov/pmel/erddap/tabledap/pmelTaoDyT.csv?time,depth,T_20,station&station="0n140w"&time>=2026-10-01
  ```
- **Gridded alternative for the subsurface:** NCEP **GODAS** ocean reanalysis (monthly/pentad, free) on NOAA PSL THREDDS, and CPC's **equatorial upper-ocean heat content index** (on CPC's ocean monitoring pages). These are useful for smooth cross-section plots when buoys have gaps.
- **Dashboard ideas:**
  - **Equatorial cross-section** (longitude × depth), coloured by temperature anomaly. This shows Kelvin waves travelling east like a moving "warm bulge".
  - **Hovmöller diagram** (longitude × time): the classic way to watch wind bursts and Kelvin waves travel.

### 3.6 Southern Oscillation Index (SOI) and wind indices — NOAA CPC

- **What:** standardized Tahiti minus Darwin sea-level pressure. A strongly **negative** SOI means the atmosphere is in El Niño mode.
- **API key:** No (text files).
- **Files:**
  - SOI: https://www.cpc.ncep.noaa.gov/data/indices/soi
  - Darwin SLP: https://www.cpc.ncep.noaa.gov/data/indices/darwin
  - Equatorial SOI, 850 mb trade-wind indices (West, Central, East Pacific), 200 mb winds: listed at https://www.cpc.ncep.noaa.gov/data/indices/
  - Readme/FAQ (formula, base periods): https://www.cpc.ncep.noaa.gov/data/indices/Readme.index.shtml
- **Frequency:** monthly.
- **Note:** the SOI "jumps around" from month to month much more than ocean indices do. Show a 3-month smoothed line on top of the monthly bars.

### 3.7 Outgoing Longwave Radiation (OLR) — clouds and tropical rain

- **What:** heat radiated to space measured by satellites. **Low OLR = cold, high cloud tops = deep storms and rain.** During El Niño, OLR drops (more rain) near the Date Line and rises (drier) over Indonesia.
- **API key:** No.
- **Options:**
  - **CPC Blended OLR, daily, 1° or 2.5°** on NOAA PSL THREDDS (OPeNDAP / NetCDF Subset Service):
    https://psl.noaa.gov/thredds/catalog/Datasets/cpc_blended_olr-1deg/catalog.html
  - **NOAA Interpolated OLR** (long record from 1974, daily/monthly; good for history, check how recent it is):
    https://psl.noaa.gov/thredds/catalog/Datasets/interp_OLR/catalog.html
    (also on ERDDAP: `noaa_psl_5e6d_fab5_053d` at https://upwell.pfeg.noaa.gov/erddap/)
  - **CPC monthly OLR index** (equator, 160°E–160°W), text: https://www.cpc.ncep.noaa.gov/data/indices/olr
- **Example (Python):**
  ```python
  import xarray as xr
  url = "https://psl.noaa.gov/thredds/dodsC/Datasets/cpc_blended_olr-1deg/olr.day.mean.nc"
  ds = xr.open_dataset(url)
  olr = ds.olr.sel(lat=slice(-5, 5), lon=slice(160, 200)).mean(["lat", "lon"])
  ```
  (Check the latitude order in the file; some PSL files run north to south, so the slice may need to be reversed.)

### 3.8 Forecast data (for the Forecasts page)

| Source | Access | Key? |
|---|---|---|
| IRI ENSO plume (model values) | Web page / IRI Data Library | No |
| NOAA NMME (North American Multi-Model Ensemble) | CPC NMME pages and IRI Data Library | No |
| Copernicus C3S seasonal | CDS API | **Free account + key** (optional) |
| BoM model outlooks | Web page images/links | No |

Start by **linking or embedding** the official forecast images. Pull raw forecast data in later versions.

### 3.9 Data catalogue summary

| Data | Provider | Frequency | Latency | Format | Key |
|---|---|---|---|---|---|
| OISST v2.1 | NOAA NCEI | Daily | ~1–2 days (prelim) | NetCDF / ERDDAP | No |
| ERSSTv5 | NOAA NCEI | Monthly | Early in the month | NetCDF / ERDDAP | No |
| Niño indices weekly | NOAA CPC | Weekly | Mondays | Text | No |
| RONI / ONI | NOAA CPC | Monthly | Updated by the 5th | Text | No |
| TAO/TRITON | NOAA PMEL | Daily | ~1 day | ERDDAP (CSV/JSON/NetCDF) | No |
| SOI & wind indices | NOAA CPC | Monthly | Early in the month | Text | No |
| OLR (CPC blended) | NOAA CPC/PSL | Daily | Short delay | NetCDF / OPeNDAP | No |
| GODAS | NOAA NCEP/PSL | Pentad/monthly | Days | NetCDF / OPeNDAP | No |

---

## 4. Technical architecture (suggested)

Simple, cheap and robust. You can start small and grow.

```
 ┌────────────────┐   scheduled jobs    ┌──────────────────┐     ┌──────────────┐
 │ NOAA sources   │ ──────────────────▶ │ ETL (Python)     │ ──▶ │ Storage      │
 │ CPC, NCEI,     │  (cron / GitHub     │ download, check, │     │ Parquet +    │
 │ PMEL, PSL      │   Actions / Celery) │ compute indices  │     │ DuckDB, or   │
 └────────────────┘                     └──────────────────┘     │ Postgres +   │
                                                                 │ TimescaleDB  │
                                                                 └──────┬───────┘
                                                                        │
                                           ┌────────────────────────────▼───┐
                                           │ Python analysis API (FastAPI)   │
                                           │ /enso/now  /indices  /maps      │
                                           │ /region/analyze                 │
                                           └────────────────┬────────────────┘
                                                            │
                                           ┌────────────────▼───────────────┐
                                           │ Frontend: Next.js (TypeScript)  │
                                           │ charts: Plotly or ECharts       │
                                           │ maps: MapLibre GL               │
                                           │ + auth, saved places, alerts    │
                                           │ + "Ask Oscila" (Claude API)     │
                                           └─────────────────────────────────┘

Split of work: **Python** does the science (ETL, xarray, statistics, the analysis API). **Next.js** does the website, accounts, alerts settings and the AI assistant (through its server-side route handlers, so API keys never reach the browser).
```

### 4.1 Free-tier version of the architecture

Main idea: **do the heavy work in scheduled jobs, and serve mostly pre-computed files.** Free servers are small and "fall asleep", so the website should rarely need a live server.

| Part | Free option (check limits before launch) | Notes |
|---|---|---|
| Code + scheduled ETL jobs | **GitHub** repo + **GitHub Actions** (free for public repos) | Runs the daily/weekly/monthly downloads and computations |
| Pre-computed data files (Parquet, JSON, Zarr, map tiles) | **Cloudflare R2** (free tier ~10 GB, no download fees) or GitHub Releases/Pages for small files | The website reads these directly |
| Frontend (Next.js) | **Vercel** Hobby (the native home of Next.js), or **Cloudflare Workers** (via the OpenNext adapter), or **Netlify** | Pages are mostly pre-rendered, so they stay fast and always on. Check each plan's terms: some free tiers are for non-commercial use only |
| Small API for on-demand analysis ("My Region") | **Render** free web service, or **Hugging Face Spaces** | Render's free service sleeps after ~15 idle minutes and takes about a minute to wake. Show a friendly "waking up…" message |
| Climate data store | **DuckDB over Parquet/Zarr** files in R2 (no server needed) | Simplest and cheapest for read-only science data |
| User database + login | **Supabase** free (Postgres + Auth + Row Level Security), or **Neon** Postgres + **Auth.js** | Holds only users, saved places, alert settings, feedback and assistant usage counters (see §4.4). Note: free Supabase projects pause after a period of inactivity |
| Emails for alerts | **Resend** free tier (~100 emails/day) or similar | Enough for the start; add web push and a Telegram bot (both free) to save email quota |
| Bot protection | **Cloudflare Turnstile** (free) | On sign-up and on the AI assistant |

**Keeping a global analysis cheap**

- **Pre-compute once, use many times:** for every 0.5° land grid cell on Earth, pre-compute monthly climatology, ENSO composites (El Niño / La Niña / neutral) and lag correlations. Store them as a compact Zarr/Parquet file. The Quick Answer for any place on Earth is then just a file lookup, with no live computation.
- **On demand only for custom requests:** custom polygons, uploaded basins and station analysis call the small API, which fetches only the needed slice from NOAA (OPeNDAP/ERDDAP/NCEI API) and caches the result.
- **Map tiles:** pre-render the daily SST/OLR anomaly maps as image tiles or Cloud-Optimized GeoTIFFs in the ETL job.
- Free-tier limits change often, so re-check them before launch and keep the setup portable (Docker + plain files) so moving providers is easy.

### 4.2 Bilingual (EN + PT‑BR) from day 1

- Use an internationalization library (e.g., `next-intl` or `i18next` for React, `gettext`/`babel` for Python-generated text).
- **No hard-coded text**: every label, tooltip, headline template and Learn article lives in translation files (`en.json`, `pt-BR.json`).
- Quick Answer sentences are built from **templates** with variables, so they read naturally in both languages (e.g. "In past El Niño years, {season} rainfall here was {pct}% {above/below} normal").
- Bilingual **glossary** (e.g. *anomaly = anomalia*, *thermocline = termoclina*, *streamflow = vazão*, *reservoir = reservatório*).
- Number and date formats follow the language (1,234.5 vs 1.234,5; Dec vs dez).
- Language switch in the header, with the browser language as the default.
- The structure allows more languages later (e.g. Spanish, which is very relevant for Peru, Ecuador and Colombia).

### 4.3 Global from day 1: what that means in practice

- Use only **global datasets** in the core (NOAA OISST, CPC precipitation/temperature, GHCN-Daily, GEOGloWS, satellite reservoir levels).
- Place search works worldwide (free geocoding, e.g. OpenStreetMap Nominatim, within its usage policy, or a self-hosted gazetteer such as GeoNames).
- Basin selection uses global basin outlines (**HydroBASINS**, free) so a user anywhere can pick their river basin.
- **Season names depend on the hemisphere**: never write "winter" alone. Write "Dec–Feb (summer in the south / winter in the north)", or use month abbreviations.
- Optional **national add-ons** (e.g., Brazil's ANA and INMET) are plugged in as extra layers, never required.

### 4.4 User accounts, saved places and alerts

**Without an account** everything is open: status, maps, Quick Answers, analysis, Learn, and a few assistant questions per day.
**With a free account** users can also:

- **Save places**: points, cities, or basins (drawn or uploaded), with a nickname ("My farm", "Cantareira reservoir", "Home").
- **Receive alerts**, chosen per place, for example:
  - ENSO status changes (Watch → El Niño → ends; strength class changes)
  - A monthly "your place this season" summary
  - River flow or reservoir level drops below a chosen percentile (e.g., below the 20th)
  - Drought index (SPI/SSI) crosses a threshold
  - The official seasonal outlook for the place turns strongly wet or dry
- Choose channels: **email**, **web push**, **Telegram** (later, maybe WhatsApp).
- Choose language (EN / PT‑BR) and units.
- Use more AI assistant questions per day.

**How alerts work (simple and cheap):** after each data update, a scheduled job (GitHub Actions) computes the status for every saved place, compares it with each user's rules, and sends only the messages that changed (no duplicates; at most one digest per day per user).

**Data model (first version)**

| Table | Main fields |
|---|---|
| `users` | id, email, language, created_at (managed by the auth provider) |
| `places` | id, user_id, name, type (point/basin/polygon), geometry (GeoJSON), created_at |
| `alert_rules` | id, place_id, kind (enso_status, flow_percentile, spi, outlook…), threshold, channel, active |
| `alert_log` | id, rule_id, sent_at, message (to avoid repeats) |
| `feedback` | id, user_id (optional), page, rating, text, created_at |
| `assistant_usage` | user_id or anonymous id, date, message_count (for daily limits) |

**Privacy (LGPD in Brazil / GDPR in Europe):** collect the minimum (email plus places). Make clear what is stored. Give a one-click "delete my account and data" and easy unsubscribe from every alert. Never sell or share data. Get explicit consent for emails. Host the privacy policy in both languages.

**Key libraries (Python):** `xarray`, `netCDF4`, `pandas`, `erddapy`, `requests`, `numpy`, `scipy`, `statsmodels`, `pymannkendall`, `geopandas`, `regionmask`, `rioxarray`, `plotly`.

**Update schedule:**

| Job | When |
|---|---|
| OISST, OLR, TAO | Daily |
| Weekly Niño indices | Weekly (Monday/Tuesday) |
| RONI, ONI, SOI, ERSST, official status text | Monthly (after the 5th, and after the CPC discussion on the 2nd Thursday) |

**Good practices**

- **Cache** everything locally. Never hit NOAA on every page view.
- **Data-freshness badges:** each panel shows "updated X hours ago" and turns yellow or red if a feed is late.
- **Fallback mirrors:** for example, TAO from either the PMEL or CoastWatch ERDDAP.
- **Store the base period** (1991–2020) with every anomaly so numbers can always be traced.
- **Validation:** compare the Niño‑3.4 we compute from OISST with CPC's weekly file. They should match within about 0.1 °C.

---

## 5. "My Region" — exploratory and trend analysis lab

This is the part that turns the dashboard from a *monitor* into a *tool*. A user chooses a place and gets an automatic analysis of its climate and how ENSO affects it.

### 5.1 How the user selects a region

- Click a **point** on the map (nearest grid cell and nearest stations).
- Draw a **polygon**, or **upload a shapefile/GeoJSON** (for example a river basin, which is natural for a hydrologist).
- Search any place name worldwide, or pick from a list: country → state/province (global boundaries, e.g. GADM or Natural Earth) or a river basin (**HydroBASINS**, global). National boundary sets (e.g., IBGE for Brazil) can be added as optional extras.

### 5.2 Data sources for regional analysis (all free)

| Data | What | Coverage | Access | Key |
|---|---|---|---|---|
| **NOAA GHCN-Daily** | Station daily rain, Tmax, Tmin (100,000+ stations, 180 countries) | Varies by station, some from the 1800s | **NCEI Access Data Service API** `https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=...&dataTypes=PRCP,TMAX,TMIN&startDate=...&endDate=...&format=json` | **No** |
| **NOAA CPC Global Unified Precipitation** | Gridded daily rain over land, 0.5° | 1979–present, ~1-day delay | NOAA PSL THREDDS/OPeNDAP (`cpc_global_precip`) | No |
| **NOAA CPC Global Daily Temperature** | Gridded daily Tmax/Tmin, 0.5° | 1979–present | NOAA PSL THREDDS (`cpc_global_temp`) | No |
| **GPCP (NOAA/NASA)** | Monthly rain over land and ocean, 2.5° | 1979–present | NOAA PSL THREDDS | No |
| **NOAA OISST** | SST near the coast | 1981–present | as in §3.2 | No |
| *Optional:* **CHIRPS** (UCSB/USGS) | Satellite + gauge rain, 0.05°, very good for the tropics and Brazil | 1981–present | HTTP files from UCSB | No |
| *Optional:* **NASA POWER** | Point time series of rain, temperature, radiation | 1981–present | REST API `https://power.larc.nasa.gov/api/...` | No |
| *Optional:* **ERA5** (Copernicus) | Global reanalysis, many variables | 1940–present | CDS API | Free account + key |
| *Optional, Brazil:* **INMET** stations, **ANA HidroWeb** (river flow and rain gauges) | Local stations and streamflow | Varies | Web/API | No (check current terms) |

> NOAA's older Climate Data Online (CDO) API v2 needs a free token. The newer **Access Data Service** above does **not**, so use that.

### 5.3 Analyses offered (menu)

**A. Exploratory analysis (EDA)**
- Time-series plot (daily → monthly → annual), with missing-data report and station metadata.
- **Climatology:** average rain and temperature for each month (the "typical year"), with boxplots by month.
- **Anomalies:** how far each month or year is above or below normal (1991–2020).
- Distributions: histograms, wet-day frequency, percentiles.
- Data-quality check: gaps, suspicious values, station changes.

**B. Trend analysis**
- **Mann–Kendall test + Sen's slope.** These are the same tools hydrologists use for streamflow: "Is there a trend, and how big is it per decade?"
- Seasonal Mann–Kendall (trend per season).
- **Change-point detection** (Pettitt test): "Did something shift in a certain year?"
- Moving averages (e.g., 10-year) for a visual of long-term change.

**C. Extremes**
- **ETCCDI climate indices:** Rx1day (wettest day), Rx5day, R95p (very wet days), CDD (longest dry spell), TX90p (hot days), and others.
- **Return periods** (GEV / Gumbel), e.g. "a 50-year daily rainfall here is X mm".
- **Drought:** SPI-1/3/6/12 (Standardized Precipitation Index), with an optional SPEI if evapotranspiration data is available.

**D. ENSO link (the special part)**
- **Composites:** average rain and temperature anomaly in **El Niño years vs La Niña years vs neutral years**, by season, using RONI to classify the years.
- **Correlation with lag:** correlation between Niño‑3.4/RONI and local rain at lags of 0–6 months. This shows "how early ENSO gives a warning for my region".
- **Risk shift:** probability of a very wet or very dry season under El Niño compared with normal years (e.g., "a wet spring in Porto Alegre is 2.3× more likely during strong El Niño").
- **"This event so far":** the current season's anomalies set against past strong El Niños.

**E. Output**
- Downloadable **CSV** of the processed data.
- A one-click **PDF/HTML report** of the region analysis.
- **Shareable link** with the region and settings saved.

### 5.4 Plain-language results

Every analysis ends with a sentence a non-specialist can read, for example:

> "Rainfall in this basin in October–December has increased by about 12 mm per decade since 1980 (statistically significant). During El Niño years this season is, on average, 35% wetter than normal."

The same sentence is shown in PT‑BR when that language is selected.

### 5.5 Seasonal outlook for any place (for the Quick Answer)

| Data | What | Access | Key |
|---|---|---|---|
| **IRI seasonal forecasts** | Global probabilistic forecasts of rain and temperature (chance of above / near / below normal) for the next seasons | IRI Data Library (free, OPeNDAP/HTTP) | No |
| **NOAA NMME** | Multi-model seasonal forecasts | CPC / IRI Data Library | No |
| *Optional:* **Copernicus C3S** | European multi-model seasonal forecasts | CDS API | Free account + key |

These go **next to** the ENSO-based tendencies, so the user sees both "what usually happens in El Niño years" and "what the models predict this year".

### 5.6 Rivers & Reservoirs module (new in v0.2)

**Why it matters:** for a water manager, rainfall is only the input. What counts is how it turns into **river flow, soil water and reservoir storage**, with delays of weeks to months. ENSO often gives several months of warning, which is valuable lead time for reservoir operation and drought plans.

**Questions this module answers**

- Is my river flowing above or below normal right now, and what happened to it in past El Niño years?
- How are the large reservoirs and lakes in my region doing (water level compared with normal)?
- Is the soil wetter or drier than normal? This tells us how much of the next rain will become runoff.
- How long after an El Niño peak does my basin usually feel the effect (lag analysis)?

**Global data sources (free)**

| Data | What | Coverage | Access | Key |
|---|---|---|---|---|
| **GEOGloWS ECMWF Streamflow** | Modelled river flow for ~7 million river reaches worldwide: daily **historical simulation (~80 years)** + **15-day ensemble forecast** | Global | REST API https://geoglows.ecmwf.int/ ; Python package `geoglows`; bulk data free on AWS (no registration) | **No** |
| **G-REALM** (USDA/NASA) | Satellite altimetry **water levels** of major lakes and reservoirs, near real time (~10-day) | Global (large water bodies) | https://ipad.fas.usda.gov/cropexplorer/global_reservoir/ (text time series downloads) | No |
| **Hydroweb.next** (CNES/Theia) | Satellite water levels for lakes, reservoirs and river "virtual stations" (including SWOT-era products) | Global | STAC API https://hydroweb.next.theia-land.fr/ | **Free account + API key** |
| **DAHITI** (TU Munich) | Water level, surface area **and volume** time series of lakes/reservoirs | Global | https://dahiti.dgfi.tum.de/ | Free registration |
| **NOAA CPC Soil Moisture** | Monthly soil-moisture anomaly from a simple "bucket" model, 0.5° | Global land, 1948–present | NOAA PSL THREDDS | No |
| **GRACE / GRACE-FO** (NASA) | Total water storage change (soil + groundwater + surface water) from gravity satellites; monthly, coarse | Global | NASA Earthdata / PO.DAAC | Free Earthdata login |
| **GloFAS** (Copernicus) | River discharge reanalysis and forecasts, including seasonal | Global | Copernicus EWDS API | Free account + key |
| **GRDC** | Observed river discharge from ~10,000 gauges | Global (varies) | Request portal | Free registration |
| **GRanD / GeoDAR** | Location and characteristics (capacity, use) of large dams and reservoirs | Global (static) | File download | No |
| *Optional national:* **ANA HidroWeb** and **ANA SAR** (Brazil reservoir monitoring), **USGS Water Data** (USA), etc. | Observed river flow and reservoir data | National | Each agency's API (USGS works without a key, with optional free key for higher limits) | Varies |

**Analyses offered**

- **Flow and level anomalies:** current value compared with the same calendar period in past years (percentiles; "this is the 8th lowest October in 45 years").
- **ENSO-conditioned flow statistics:** flow-duration curves and seasonal flow distributions in **El Niño vs La Niña vs neutral** years, which is a very familiar tool for hydrologists.
- **Lag analysis:** correlation of RONI with flow at lags of 0–12 months, to find the delay for each basin.
- **Drought indices:** SPI (rain), SSI (standardized streamflow index), and soil-moisture percentiles.
- **Reservoir view:** level time series with normal band (10th–90th percentile), current status, and the same months in past El Niño years.
- **Water-balance view (simple):** rain → soil moisture → river flow → reservoir level, shown together on one timeline for a basin.

**Quick Answer example (water manager)**

> 🟡 "River X at your point is at the 22nd percentile for November. In past strong El Niño years, Dec–Mar flows here were on average 30% below normal. Soil is drier than normal, so expect lower runoff from the next rains."

**Notes of caution (shown in the app)**

- GEOGloWS flows are **model results**, not measurements, and can be biased in some basins. Where local gauges exist, show them next to the model and, in a later phase, offer a simple bias correction.
- Satellite altimetry covers only water bodies that a satellite track crosses, and measures **level**, not volume, unless a source like DAHITI provides volume.
- Reservoir levels also reflect **human operation** (releases, hydropower), not only climate.

### 5.7 "Ask Oscila": the AI assistant (Claude)

**What it does**

1. **Helps people use the dashboard:** "How do I save my basin?", "What does this chart show?", "Where do I download the data?"
2. **Explains and interprets:** "What does RONI +2.4 mean?", "Why is the SOI negative?", "Is this reservoir level unusual?". It answers in plain language, in the user's language (EN or PT‑BR), using the **data on the user's current page**.
3. **Collects feedback:** users can say what is confusing or missing. The assistant can also ask one short question at the end ("Was this helpful?") and store the answer in the `feedback` table.

**How it is built**

- **Model:** Claude through the **Claude API**, called only from Next.js server-side route handlers with the official TypeScript SDK and streamed responses. The API key lives only on the server.
- **Default model: Claude Haiku 5.5**, which is fast and very cheap and is enough for help and explanation. Optionally hand harder interpretation questions to **Claude Sonnet 5.5**.
- **Tools (function calling)** give the assistant real numbers instead of guesses. Each tool is a small call to our own API:

| Tool | Returns |
|---|---|
| `get_enso_status()` | Latest RONI/ONI, weekly Niño indices, official alert, last update time |
| `get_place_summary(lat, lon)` | Quick Answer data for a place: ENSO composites, outlook, current anomalies |
| `get_river_reservoir(id)` | Flow / level, percentile, ENSO-conditioned statistics |
| `get_page_context()` | What the user is looking at (page, chart, selected place, date) |
| `search_learn(query)` | Passages from our Learn articles, glossary and plan docs (bilingual) |
| `save_feedback(text, rating)` | Stores the user's feedback |

- **Grounding rules (system prompt):** answer only from tool results and Learn content. Always name the data source and its date. Say clearly when something is uncertain or outside what Oscila covers. Never present ENSO tendencies as guarantees. For decisions with real consequences (reservoir operation, emergencies), point to the official agencies.
- **Prompt caching:** the long, fixed part (system prompt, tool definitions, glossary) is cached, so each question pays full price only for the new text.

**Cost: the one part that is not free**

The Claude API has no free tier, and new accounts don't include free credits. You buy prepaid credits (minimum $5). It is still cheap at this scale:

- Claude Haiku 5.5 costs **$0.10 per million input tokens and $0.50 per million output tokens** (for prompts up to 100,000 tokens). Cache hits cost $0.01 per million.
- A typical question (about 6,000 input tokens, mostly cached, plus about 500 output tokens) costs roughly **US$0.0005–0.001**. So **10,000 questions ≈ US$5–10**. This is an estimate to check with real usage.
- Weekly **feedback summaries** (Claude reads all feedback and lists the top issues) can use the Batch API at a 50% discount.
- Anthropic may offer academic and research discounts on request, which is worth asking about if the project is linked to a university.

**Cost and abuse guardrails**

- A **monthly spend limit** set in the Claude Console, and the assistant turns off gracefully when it is reached ("The assistant is resting until next month; the dashboard works as usual").
- **Daily limits:** e.g., 5 questions/day anonymous, 30/day for signed-in users.
- **Turnstile** bot check, plus a maximum message length and conversation length.
- No personal data sent to the model beyond the question and the page context. Conversations are not stored by default (opt-in only, for improving answers).

**Roadmap for the assistant:** Phase 2 = help and explanation from Learn content only. Phase 3 = data tools. Phase 5 = feedback summaries and "explain this alert" in alert emails.

---

## 6. "Learn" page — key scientific papers (with links)

### Foundations
- Bjerknes, J. (1969). Atmospheric teleconnections from the equatorial Pacific. *Monthly Weather Review*, 97, 163–172. https://doi.org/10.1175/1520-0493(1969)097%3C0163:ATFTEP%3E2.3.CO;2
- Wyrtki, K. (1975). El Niño — the dynamic response of the equatorial Pacific Ocean to atmospheric forcing. *J. Physical Oceanography*, 5, 572–584. https://doi.org/10.1175/1520-0485(1975)005%3C0572:ENTDRO%3E2.0.CO;2
- Rasmusson, E. M., & Carpenter, T. H. (1982). Variations in tropical sea surface temperature and surface wind fields associated with the Southern Oscillation/El Niño. *Monthly Weather Review*, 110, 354–384. https://doi.org/10.1175/1520-0493(1982)110%3C0354:VITSST%3E2.0.CO;2
- Ropelewski, C. F., & Halpert, M. S. (1987). Global and regional scale precipitation patterns associated with the El Niño/Southern Oscillation. *Monthly Weather Review*, 115, 1606–1626. https://doi.org/10.1175/1520-0493(1987)115%3C1606:GARSPP%3E2.0.CO;2

### Theory and prediction
- Zebiak, S. E., & Cane, M. A. (1987). A model El Niño–Southern Oscillation. *Monthly Weather Review*, 115, 2262–2278. https://doi.org/10.1175/1520-0493(1987)115%3C2262:AMENO%3E2.0.CO;2
- Jin, F.-F. (1997). An equatorial ocean recharge paradigm for ENSO. Part I: Conceptual model. *J. Atmospheric Sciences*, 54, 811–829. https://doi.org/10.1175/1520-0469(1997)054%3C0811:AEORPF%3E2.0.CO;2
- McPhaden, M. J., Zebiak, S. E., & Glantz, M. H. (2006). ENSO as an integrating concept in Earth science. *Science*, 314, 1740–1745. https://doi.org/10.1126/science.1132588

### Modern views and climate change
- Ashok, K., et al. (2007). El Niño Modoki and its possible teleconnection. *J. Geophysical Research*, 112, C11007. https://doi.org/10.1029/2006JC003798
- Cai, W., et al. (2014). Increasing frequency of extreme El Niño events due to greenhouse warming. *Nature Climate Change*, 4, 111–116. https://doi.org/10.1038/nclimate2100
- Timmermann, A., et al. (2018). El Niño–Southern Oscillation complexity. *Nature*, 559, 535–545. https://doi.org/10.1038/s41586-018-0252-6
- McPhaden, M. J., Santoso, A., & Cai, W. (Eds.) (2020). *El Niño Southern Oscillation in a Changing Climate*. AGU/Wiley. https://doi.org/10.1002/9781119548164
- L'Heureux, M. L., et al. (2024). A relative sea surface temperature index for classifying ENSO events in a changing climate. *Journal of Climate*. https://doi.org/10.1175/JCLI-D-23-0406.1 (free copy: https://repository.library.noaa.gov/view/noaa/67067). *This is the basis of RONI.*

### South America / Brazil
- Grimm, A. M. (2003). The El Niño impact on the summer monsoon in Brazil: regional processes versus remote influences. *J. Climate*, 16, 263–280. https://doi.org/10.1175/1520-0442(2003)016%3C0263:TENIIO%3E2.0.CO;2
- Grimm, A. M. (2004). How do La Niña events disturb the summer monsoon system in Brazil? *Climate Dynamics*, 22, 123–138. https://doi.org/10.1007/s00382-003-0368-7
- Grimm, A. M., & Tedeschi, R. G. (2009). ENSO and extreme rainfall events in South America. *J. Climate*, 22, 1589–1609. https://doi.org/10.1175/2008JCLI2429.1

### ENSO, rivers, floods and crops (for water managers and future audiences)
- Chiew, F. H. S., & McMahon, T. A. (2002). Global ENSO–streamflow teleconnection, streamflow forecasting and interannual variability. *Hydrological Sciences Journal*, 47(3), 505–522. https://doi.org/10.1080/02626660209492950
- Ward, P. J., et al. (2014). Strong influence of El Niño Southern Oscillation on flood risk around the world. *PNAS*, 111(44), 15659–15664. https://doi.org/10.1073/pnas.1409822111
- Iizumi, T., et al. (2014). Impacts of El Niño Southern Oscillation on the global yields of major crops. *Nature Communications*, 5, 3712. https://doi.org/10.1038/ncomms4712
- GEOGloWS team (2022). Advancing global hydrologic modeling with the GEOGloWS ECMWF streamflow service. *Journal of Flood Risk Management*. Free copy: https://repository.library.noaa.gov/view/noaa/53328
- Birkett, C. M., Ricko, M., & Yang, X. (2019). Pre-SWOT Hydrology Global Lake/Reservoir Surface Inland Water Height, G-REALM v2 (dataset). https://doi.org/10.5067/UCLRS-GREV2

### Data papers (cite these on the dashboard)
- Huang, B., et al. (2021). Improvements of the Daily Optimum Interpolation SST (DOISST) Version 2.1. *J. Climate*, 34, 2923–2939. https://doi.org/10.1175/JCLI-D-20-0166.1
- Reynolds, R. W., et al. (2007). Daily high-resolution-blended analyses for sea surface temperature. *J. Climate*, 20, 5473–5496. https://doi.org/10.1175/2007JCLI1824.1
- Huang, B., et al. (2017). Extended Reconstructed Sea Surface Temperature, Version 5 (ERSSTv5). *J. Climate*, 30, 8179–8205. https://doi.org/10.1175/JCLI-D-16-0836.1
- McPhaden, M. J., et al. (1998). The Tropical Ocean–Global Atmosphere observing system: a decade of progress. *J. Geophysical Research*, 103(C7), 14169–14240. https://doi.org/10.1029/97JC02906
- Liebmann, B., & Smith, C. A. (1996). Description of a complete (interpolated) outgoing longwave radiation dataset. *Bulletin of the AMS*, 77, 1275–1277.
- Ropelewski, C. F., & Jones, P. D. (1987). An extension of the Tahiti–Darwin Southern Oscillation Index. *Monthly Weather Review*, 115, 2161–2165.
- Wolter, K., & Timlin, M. S. (2011). El Niño/Southern Oscillation behaviour since 1871 as diagnosed in an extended multivariate ENSO index (MEI.ext). *Int. J. Climatology*, 31, 1074–1087. https://doi.org/10.1002/joc.2336
- Chen, M., et al. (2008). Assessing objective techniques for gauge-based analyses of global daily precipitation. *J. Geophysical Research*, 113, D04110. https://doi.org/10.1029/2007JD009132
- Funk, C., et al. (2015). The climate hazards infrared precipitation with stations (CHIRPS). *Scientific Data*, 2, 150066. https://doi.org/10.1038/sdata.2015.66

### Methods (for the "My Region" lab)
- Sen, P. K. (1968). Estimates of the regression coefficient based on Kendall's tau. *J. American Statistical Association*, 63, 1379–1389. https://doi.org/10.1080/01621459.1968.10480934
- McKee, T. B., Doesken, N. J., & Kleist, J. (1993). The relationship of drought frequency and duration to time scales (SPI). *8th Conference on Applied Climatology*, AMS.
- Pettitt, A. N. (1979). A non-parametric approach to the change-point problem. *Applied Statistics*, 28, 126–135.

---

## 7. Roadmap (phases)

| Phase | Scope | Result |
|---|---|---|
| **0 — Setup** | Repo (MIT), GitHub Actions ETL skeleton, R2/Parquet storage, **Next.js** app with **i18n (EN + PT‑BR)**, Oscila brand applied, free-tier deployment | Data arriving automatically every day; bilingual site shell online |
| **1 — MVP** | ENSO Now page with Quick Answer card; RONI/ONI, weekly Niño indices, OISST map, SOI; global place search; **pre-computed global ENSO composites** for rain and temperature; links to official dashboards | A public status page that answers "what does El Niño mean for my place?" anywhere on Earth |
| **2 — Physics, Learn & assistant v1** | TAO subsurface cross-section, Hovmöller, winds, OLR, coupling check; first Learn articles (bilingual); **"Ask Oscila" v1** (help and explanations from Learn content); feedback button | Shows *why* El Niño is happening; users can ask questions |
| **3 — My Region v1 + accounts** | Point/polygon/basin selection; GHCN-Daily + CPC gridded rain/temperature; EDA, Mann–Kendall/Sen, ENSO composites; seasonal outlook (IRI); **sign-up, saved places**; assistant gets data tools | The analysis lab, personal |
| **4 — Rivers & Reservoirs** | GEOGloWS flows, G-REALM reservoir levels, CPC soil moisture; flow anomalies, ENSO-conditioned flow statistics, lag analysis, SSI | The water tools for managers |
| **5 — Extremes, reports & alerts** | ETCCDI extremes, SPI, return periods, PDF reports, shapefile upload; **alerts** (email, web push, Telegram) for saved places; assistant feedback summaries | A full regional decision-support tool |
| **6 — Other climate drivers** | Add the **Indian Ocean Dipole** (DMI), **tropical Atlantic** (TNA/TSA indices, very important for northern and northeastern Brazil and West Africa), **MJO** (RMM index), **PDO** and **SAM/AAO**; multi-driver composites ("El Niño + warm Atlantic") | A complete picture beyond ENSO |
| **7 — Refinements** | Bias correction of GEOGloWS with local gauges, national add-ons (ANA, INMET, USGS…), more languages (e.g., Spanish), mobile-friendly PWA | Polished and locally accurate |
| **8 — Specific audiences (future)** | Dedicated views for groups such as farmers (crop calendars), health, energy | Wider reach |

---

## 8. Open questions and ideas parking lot

*(to be filled with the next ideas)*

**Decided**
- [x] Audience: general public (incl. students) and water managers; specific groups later (v0.3)
- [x] Languages: EN + PT‑BR from day 1
- [x] Coverage: global from day 1
- [x] Hosting: free tier only (the AI assistant is the one small paid item, §5.7)
- [x] Rivers and reservoirs: included (§5.6)
- [x] Other climate drivers: later (Phase 6)
- [x] Frontend: Next.js (v0.3)
- [x] Accounts: saved places + alerts (v0.3)
- [x] AI assistant: Claude-based "Ask Oscila" (v0.3)
- [x] License: MIT (v0.3)
- [~] Name and logo: **Oscila**, Concept A proposed. Waiting for final choice and domain/trademark check

**Still open**
- [ ] Final logo choice (A, B or C) and colour tweaks
- [ ] Domain name
- [ ] Monthly budget cap for the AI assistant (e.g., US$10/month to start?)
- [ ] Auth provider: Supabase Auth or Auth.js + Neon
- [ ] First partners to approach (see §8.1)
- [ ] …

### 8.1 Partnerships (welcome)

Partners can bring credibility, local data, feedback from real users, and sometimes funding or credits.

| Type | Examples | What they could bring |
|---|---|---|
| Climate and ocean science | NOAA CPC / Climate.gov ENSO team, IRI (Columbia), CIIFEN (international ENSO research centre, Ecuador), WMO regional climate centres | Scientific review, visibility, data guidance |
| Brazilian institutions | INPE/CPTEC, CEMADEN, INMET, ANA, universities | Local data, validation, outreach in Brazil |
| Water management | River basin committees, water utilities, hydropower operators, national water agencies elsewhere | Real user feedback, reservoir data, case studies |
| Hydrology community | GEOGloWS, Hydroweb/Theia, GRDC | Data access, bias correction with gauges |
| Education | Universities, schools, science museums, climate communicators | Learn content, translations, classroom use |
| Tech and funding | Cloud and AI providers' nonprofit or research credit programs, open-source foundations, research grants (e.g., FAPESP, CNPq, CAPES in Brazil) | Credits and funding to keep the service free |

**First step:** a one-page bilingual project summary and a live demo link to share with potential partners.

### 8.2 License and open-source practice

- **Code:** MIT License (simple, permissive, allows reuse by anyone, including companies and governments).
- **Data:** stays under each provider's terms. NOAA data is public domain in the US, and others (e.g., GEOGloWS, G-REALM, CHIRPS) ask for citation. A **"Data sources & credits"** page lists every dataset with its citation and link.
- **Repository basics:** README (EN + PT‑BR), CONTRIBUTING guide, code of conduct, issue templates (bug / data problem / translation / idea), and a public roadmap.
- **Disclaimer page:** Oscila is an information and education tool, not an official warning service. For warnings, follow national meteorological and water agencies.

---

## 9. Glossary (short)

- **ENSO:** El Niño–Southern Oscillation, the full ocean + atmosphere cycle (El Niño, neutral, La Niña).
- **Anomaly:** difference from the long-term normal (here 1991–2020).
- **Niño‑3.4:** the key box in the central-east equatorial Pacific (5°N–5°S, 170°W–120°W).
- **ONI / RONI:** 3-month average of Niño‑3.4 anomaly; RONI removes the background warming of the whole tropics.
- **Thermocline:** the boundary between warm surface water and cold deep water, like a "water table" in the ocean.
- **Kelvin wave:** a slow, large bulge of warm water travelling east along the equator below the surface.
- **SOI:** pressure difference between Tahiti and Darwin; negative means El Niño-like.
- **OLR:** heat leaving Earth to space; low OLR in the tropics means deep clouds and rain.
- **Teleconnection:** a remote effect, e.g. Pacific warming changing rain in southern Brazil.
- **Hovmöller diagram:** a chart with distance on one axis and time on the other, used to watch things move.
- **Composite:** the average of many past events of the same type (e.g., all El Niño summers), used to show the "typical" effect.
- **Percentile:** where today's value ranks among past values (the 10th percentile means only 10% of past values were lower).
- **SPI / SSI:** standardized indices of rainfall / streamflow; negative values mean drier than normal.
- **Satellite altimetry:** satellites that measure the height of water surfaces with radar, used for reservoir and lake levels.
- **Seasonal forecast:** a forecast of whether the next 1–6 months will be wetter/drier or warmer/colder than normal, given as probabilities.
