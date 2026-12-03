# Data access and source verification

## Quick reproduction

The repository includes `results/daily_2023.csv` and `data/raw/nyc_weather_2023.csv`. Use the daily table and the weather export to run Notebook 02. The export contains weather for the primary Central Park station USW00094728 and the alternate station used in sensitivity analysis.

## Obtain the trip files for a full reproduction

1. Open [Citi Bike System Data](https://citibikenyc.com/system-data) and follow its [download index](https://s3.amazonaws.com/tripdata/index.html).
2. Download the non-JC monthly archives for January through December 2023. The file pattern is `2023MM-citibike-tripdata.zip`. Put all twelve monthly ZIPs in `data/raw/2023-citibike-tripdata_zips/`. The pipeline also accepts the exact course annual archive at `data/raw/2023-citibike-tripdata.zip`, or the unpacked matching CSV shards under `data/raw/2023-citibike-tripdata/`. Pick one layout.
3. If you are using the lean course submission ZIP, see its `data/raw/2023-citibike-tripdata.txt` for the acquisition instructions supplied with the submission. Use the Citi Bike [Data Use Policy](https://citibikenyc.com/data-sharing-policy) for source-use terms.
4. Run `python verify_inputs.py` from the research root. It checks file names and SHA-256 values against `raw_manifest.json`. If a download differs, record the discrepancy and use the exact authorized course snapshot to reproduce the reported counts. Run Notebook 01 and then Notebook 02.

Weather source: [NOAA NCEI GHCN-Daily](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND) · [Central Park station record](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND:USW00094728/detail). The shipped `GHCND_documentation.pdf` describes the variable and weather-flag formats. Retain NOAA NCEI attribution when reusing the observations.
