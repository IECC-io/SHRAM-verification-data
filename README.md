# SHRAM Verification Data

Historical reference data archive for the
[SHRAM-verification dashboard](https://github.com/IECC-io/SHRAM-verification).

This repo holds rolling per-station, per-district, and per-source CSV/parquet snapshots
from external weather services and SHRAM's own outputs. The dashboard reads small
"latest" files committed in its own repo; longer history lives here so the dashboard
repo stays small.

## Layout

```
reference_history/
  open_meteo/                    Open-Meteo best_match (default)
  open_meteo_ecmwf/              Open-Meteo ECMWF only
  open_meteo_ecmwf_hres/         Open-Meteo ECMWF HRES variant
  open_meteo_gfs/                Open-Meteo NOAA GFS only
  open_meteo_gfs_graphcast/      Open-Meteo NOAA + DeepMind GraphCast
  open_meteo_dwd_icon/           Open-Meteo DWD ICON global
  open_meteo_ukmo/               Open-Meteo UK Met Office global
  nasa_power/                    NASA POWER hourly reanalysis
  imd_heatwave/                  Daily archives of IMD heatwave declarations
  by_district/                   Per-district rollups across all sources

shram_map_history/               SHRAM grid output (by district)
shram_stations_history/          SHRAM station-level alerts (by station)
forecast_history/                7-day SHRAM forecasts (by city)
forecast_error_history/          Forecast vs ERA5 error tracking

grid_cells.parquet               0.25° grid cell index used for joining
open_meteo*/2026.parquet         Per-source historical parquets
```

Each per-station / per-district CSV typically has hourly Ta and RH columns plus
source-coordinate provenance.

## Schema (typical CSV)

| Column | Meaning |
|---|---|
| `logged_at_ist` | Timestamp of observation in IST |
| `Ta_C` | Air temperature (2 m), °C |
| `RH_pct` | Relative humidity, percent |
| `source_lat`, `source_lon` | Coordinates the source returned data for |
| `model` | Specific model variant when applicable |

For SHRAM station files, additional columns include `state`, `district`, `station`,
`zone_light`, `zone_hard` (EHI-N* zone classifications by workload).

## Attribution

- **Open-Meteo**: <https://open-meteo.com>. Data licensed CC-BY-4.0.
- **NASA POWER**: NASA Langley Research Center.
- **ERA5**: Hersbach et al., ECMWF.
- **IMD heatwave forecast feed**: India Meteorological Department, Ministry of Earth
  Sciences. Source: <https://dss.imd.gov.in/dwr_img/GIS/heatwave.html>.
- **IMD AWS observations**: India Meteorological Department.

## Updating

The fetchers in
[SHRAM-verification/scripts](https://github.com/IECC-io/SHRAM-verification/tree/main/scripts)
write into this tree. Push updates from there.

## Size note

This repo is ~1.3 GB and grows slowly with daily snapshots. If individual files start
exceeding 50 MB, or the repo crosses ~3–4 GB, consider migrating large binary files to
Git LFS or a dedicated archive bucket (S3, Zenodo).
