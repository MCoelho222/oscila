# Data sources: what, where, how, and whether a key is needed

*Shared reference for F02, F05–F10, F13, F15. Extracted from the plan v0.3. Free-tier limits and endpoints change: re-check before relying on them.*

## 1. Core data sources and how to get them

Summary: **none of the core sources need an API key.** They are all free NOAA services.

### 1.1 How NOAA data is usually served (quick primer)

| Access type | What it is (plain language) | Good tool |
|---|---|---|
| **Plain text files (ASCII)** | Tables you can read like a CSV | `pandas.read_fwf` / `read_csv` |
| **ERDDAP** | A web service where you build a URL that says "give me this variable, for this area and time, as CSV/JSON/NetCDF". Behaves like a REST API. | `erddapy` (Python), or plain HTTP |
| **THREDDS / OPeNDAP** | A server that lets you open a remote NetCDF file and download only the slice you need, without the whole file | `xarray.open_dataset(url)` |
| **NetCDF files** | The standard "3D spreadsheet" format for gridded climate data (time × lat × lon) | `xarray`, `netCDF4` |

### 1.2 Daily Sea Surface Temperature — NOAA OISST v2.1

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

### 1.3 Long-term monthly SST — NOAA ERSSTv5 (for history and RONI)

- **What:** monthly global SST on a 2° grid from 1854. This is the dataset behind the official ONI/RONI.
- **API key:** No.
- **Access:** ERDDAP `nceiErsstv5`: https://coastwatch.pfeg.noaa.gov/erddap/griddap/nceiErsstv5.html
- **Note:** ERSST version 6 now exists, and CPC already shows a RONI computed with v6. Keep an eye on which version becomes the official one.

### 1.4 Niño indices (weekly and monthly), ONI and RONI — NOAA CPC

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

### 1.5 TAO/TRITON buoys — subsurface temperature and winds (NOAA PMEL)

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

### 1.6 Southern Oscillation Index (SOI) and wind indices — NOAA CPC

- **What:** standardized Tahiti minus Darwin sea-level pressure. A strongly **negative** SOI means the atmosphere is in El Niño mode.
- **API key:** No (text files).
- **Files:**
  - SOI: https://www.cpc.ncep.noaa.gov/data/indices/soi
  - Darwin SLP: https://www.cpc.ncep.noaa.gov/data/indices/darwin
  - Equatorial SOI, 850 mb trade-wind indices (West, Central, East Pacific), 200 mb winds: listed at https://www.cpc.ncep.noaa.gov/data/indices/
  - Readme/FAQ (formula, base periods): https://www.cpc.ncep.noaa.gov/data/indices/Readme.index.shtml
- **Frequency:** monthly.
- **Note:** the SOI "jumps around" from month to month much more than ocean indices do. Show a 3-month smoothed line on top of the monthly bars.

### 1.7 Outgoing Longwave Radiation (OLR) — clouds and tropical rain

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

### 1.8 Forecast data (for the Forecasts page)

| Source | Access | Key? |
|---|---|---|
| IRI ENSO plume (model values) | Web page / IRI Data Library | No |
| NOAA NMME (North American Multi-Model Ensemble) | CPC NMME pages and IRI Data Library | No |
| Copernicus C3S seasonal | CDS API | **Free account + key** (optional) |
| BoM model outlooks | Web page images/links | No |

Start by **linking or embedding** the official forecast images. Pull raw forecast data in later versions.

### 1.9 Data catalogue summary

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


## 2. Regional climate data (My Region, F13)


| Data | What | Coverage | Access | Key |
|---|---|---|---|---|
| **NOAA GHCN-Daily** | Station daily rain, Tmax, Tmin (100,000+ stations, 180 countries) | Varies by station, some from the 1800s | **NCEI Access Data Service API** `https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=...&dataTypes=PRCP,TMAX,TMIN&startDate=...&endDate=...&format=json` | **No** |
| **NOAA CPC Global Unified Precipitation** | Gridded daily rain over land, 0.5° | 1979–present, ~1-day delay | NOAA PSL THREDDS/OPeNDAP (`cpc_global_precip`) | No |
| **NOAA CPC Global Daily Temperature** | Gridded daily Tmax/Tmin, 0.5° | 1979–present | NOAA PSL THREDDS (`cpc_global_temp`) | No |
| **GPCP (NOAA/NASA)** | Monthly rain over land and ocean, 2.5° | 1979–present | NOAA PSL THREDDS | No |
| **NOAA OISST** | SST near the coast | 1981–present | as in §1.2 | No |
| *Optional:* **CHIRPS** (UCSB/USGS) | Satellite + gauge rain, 0.05°, very good for the tropics and Brazil | 1981–present | HTTP files from UCSB | No |
| *Optional:* **NASA POWER** | Point time series of rain, temperature, radiation | 1981–present | REST API `https://power.larc.nasa.gov/api/...` | No |
| *Optional:* **ERA5** (Copernicus) | Global reanalysis, many variables | 1940–present | CDS API | Free account + key |
| *Optional, Brazil:* **INMET** stations, **ANA HidroWeb** (river flow and rain gauges) | Local stations and streamflow | Varies | Web/API | No (check current terms) |

> NOAA's older Climate Data Online (CDO) API v2 needs a free token. The newer **Access Data Service** above does **not**, so use that.


## 3. Seasonal outlooks (F09)


| Data | What | Access | Key |
|---|---|---|---|
| **IRI seasonal forecasts** | Global probabilistic forecasts of rain and temperature (chance of above / near / below normal) for the next seasons | IRI Data Library (free, OPeNDAP/HTTP) | No |
| **NOAA NMME** | Multi-model seasonal forecasts | CPC / IRI Data Library | No |
| *Optional:* **Copernicus C3S** | European multi-model seasonal forecasts | CDS API | Free account + key |

These go **next to** the ENSO-based tendencies, so the user sees both "what usually happens in El Niño years" and "what the models predict this year".


## 4. Rivers, reservoirs and soil water (F15)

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

