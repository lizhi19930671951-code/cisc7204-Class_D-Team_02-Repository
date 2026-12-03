# Weather and Citi Bike Starts in New York

CISC7204 Data Visualization · Class D – Team 02 · 2026/2027 Semester 1

## Research question

How are temperature and precipitation associated with daily Citi Bike starts in the supplied 2023 New York release after accounting for month and day of week?

We inventoried 40 trip CSVs across 12 months and assigned each ride to the date shown in its departure timestamp. Of 35,106,986 input rows, 35,106,386 starts were retained. Date aggregation and a one-to-one match with NOAA Central Park station USW00094728 yielded 365 daily observations. We compared raw patterns with a regression using a centered Fahrenheit temperature midpoint and its square, precipitation categories, month, and weekday. Pointwise 95% intervals use HAC standard errors with seven calendar-day lags.

## Findings

![Scatterplot of daily starts and daily high–low midpoint in Fahrenheit](results/figures/scatter.png)

Each dot represents one date. The raw Pearson correlation was **0.730**.

![Adjusted differences in daily starts with pointwise 95% HAC intervals](results/figures/contrasts.png)

Holding other model terms fixed, the 60°F versus 50°F comparison was associated with **12,900 more starts** (95% interval 10,437 to 15,362). Measurable precipitation versus recorded zero was associated with **21,725 fewer starts** (95% interval 16,935 to 26,515 fewer). The trace interval overlaps zero. Both main directions persisted with LaGuardia weather and after excluding the recorded snowfall days.

## Data sources and use conditions

- [Citi Bike System Data](https://citibikenyc.com/system-data) provides the monthly trip archives. Use the provider's downloads under the [Citi Bike Data Use Policy](https://citibikenyc.com/data-sharing-policy). The public GitHub repository shares code, inventory, and day-level aggregates.
- [NOAA NCEI Daily Summaries](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND) provides weather observations. The supplied weather export and its documentation are under `data/raw/`. Retain the NOAA NCEI attribution when reusing the weather data and consult the [NOAA data citation guidance](https://www.ncei.noaa.gov/citing-data) for citation details.
- [data_sources.md](data_sources.md) explains file paths and source verification, and [CODEBOOK.md](CODEBOOK.md) defines fields and units.

## Reproduce the analysis

Open a terminal at the repository root. Use Python 3.12 and install the dependencies with `python -m pip install -r requirements.txt` in your environment.

**Quick run from the daily table.** Open [Notebook 02](02_Weather_Association.ipynb) in JupyterLab or VS Code with that interpreter. Run all cells from the repository root. The included `results/daily_2023.csv` and NOAA export support the primary model and station sensitivity. Alternatively, run:

```text
python model_analysis.py
python make_figures.py
```

Check [model_summary.json](results/model_summary.json) and [sensitivity.csv](results/sensitivity.csv) for the contrasts. Open [the local browser demo](results/demo.html) after downloading the repository.

**Full run from monthly trip files.** Obtain and place the monthly archives as described in [data_sources.md](data_sources.md) or use your authorized copy of the exact annual course archive. Run `python verify_inputs.py` to compare the inputs with the study's hashes. Run [Notebook 01](01_Prepare_Daily_Data.ipynb), followed by Notebook 02. The equivalent CLI sequence is:

```text
python verify_inputs.py
python prepare_data.py
python model_analysis.py
python make_figures.py
```

The full data preparation uses several gigabytes of disk space. A revised source download can produce different counts. The original audit and hash manifest record the release used in this project.

## Scope and status

The analysis measures recorded starts from the supplied files in one year. Station-level weather cannot capture conditions across the whole service area, and other factors such as service changes can affect counts. The results describe associations. Study completed. See [the notebook outputs](02_Weather_Association.ipynb), [audit](results/audit.json), and [team video walkthrough](https://drive.google.com/file/d/1VMvXGb3wcM3C_zECTOYDVw5QkWe43DQf/view?usp=drive_link).
