# SHRAM Verification Data

Historical reference data archive for the
[SHRAM-verification dashboard](https://github.com/IECC-io/SHRAM-verification).

This repo holds rolling per-station and per-district CSV snapshots from external weather
sources, indexed by city/district. The dashboard reads small "latest" files committed in
its own repo; longer history lives here so the dashboard repo stays small.

## Layout

```
open_meteo/                 # Open-Meteo best_match (default)
open_meteo_ecmwf/           # Open-Meteo ECMWF only
open_meteo_ecmwf_hres/      # Open-Meteo ECMWF HRES variant
open_meteo_gfs/             # Open-Meteo NOAA GFS only
open_meteo_gfs_graphcast/   # Open-Meteo NOAA + DeepMind GraphCast (neural global model)
open_meteo_dwd_icon/        # Open-Meteo DWD ICON global
open_meteo_ukmo/            # Open-Meteo UK Met Office global
grid_cells.parquet          # 0.25° grid cell index used for joining
```

Each source folder contains per-city / per-district CSV files with hourly Ta and RH
columns plus source-coordinate provenance.

## Schema (CSV)

| Column | Meaning |
|---|---|
| `logged_at_ist` | Timestamp of observation in IST |
| `Ta_C` | Air temperature (2 m), °C |
| `RH_pct` | Relative humidity, percent |
| `source_lat`, `source_lon` | Coordinates the source returned data for |
| `model` | Specific model variant when applicable |

## Attribution

- **Open-Meteo**: <https://open-meteo.com>. Data licensed CC-BY-4.0.
- **NASA POWER**: NASA Langley Research Center.
- **ERA5**: Hersbach et al., ECMWF.

## Updating

The fetchers in
[SHRAM-verification/scripts](https://github.com/IECC-io/SHRAM-verification/tree/main/scripts)
write into this tree. Push updates from there.
