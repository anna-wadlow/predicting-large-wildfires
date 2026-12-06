# Predicting Large California Wildfires at Discovery

Anna Wadlow, December 2026
MATH 251, San José State University

This project asks whether the conditions known when a California wildfire is discovered can predict whether it will reach 100 or more acres. A fire counts as **large** if its final size is 100+ acres, which is about 2% of fires in our chosen dataset. The data are 215,243 California fire records from 2000 to 2024, joined to the previous day's weather and to terrain at the fire's location.

This README explains how to rebuild the dataset from the original public sources and re-run the analysis. It also lists the license and required citation for each data source.

---

## 1. Data sources, licenses and citations

Three public datasets are used. None of the raw data are stored in this repository, so you download them yourself (Section 3). Files derived from them (the CSVs written by the notebooks) contain information from all three sources, so please cite all three if you reuse them.

| Source | What it provides | License / terms | Access date |
| --- | --- | --- | --- |
| Fire Program Analysis Fire-Occurrence Database (FPA FOD), 7th edition | Fire location, discovery date and time, final size, reporting agency, owner | Forest Service Research Data Archive: released under a CC-BY license structure. The catalog page also says the data can be used without additional permissions or fees. | Nov. 3, 2026 |
| gridMET (Abatzoglou, University of California Merced) | Daily weather and fire-danger index on a ~4 km grid | CC0 1.0 public domain dedication. The gridMET page says it is "free of known copyright restrictions." | Nov. 3, 2026 |
| USGS 3D Elevation Program (3DEP), 1 arc-second DEM | ~30 m elevation, used to derive slope and aspect | Public domain (USGS). The catalog entry links to the USA.gov public domain label. | Nov. 3, 2026 |

### Citations

**Fire records**

> Short, Karen C. 2026. *Spatial wildfire occurrence data for the United States, 1992-2024 [FPA_FOD_20260615]*. 7th Edition. Fort Collins, CO: Forest Service Research Data Archive. https://doi.org/10.2737/RDS-2013-0009.7
>
> Catalog page: https://www.fs.usda.gov/rds/archive/catalog/RDS-2013-0009.7

**Weather**

> Abatzoglou, J. T. gridMET. Climatology Lab, University of California Merced. https://www.climatologylab.org/gridmet.html
>
> Abatzoglou, J. T. 2013. Development of gridded surface meteorological data for ecological applications and modelling. *International Journal of Climatology* 33: 121-131. https://doi.org/10.1002/joc.3413

**Terrain**

> U.S. Geological Survey. 2024. *1 Arc-second Digital Elevation Models (DEMs) - USGS National Map 3DEP Downloadable Data Collection*. U.S. Geological Survey. https://data.usgs.gov/datacatalog/data/USGS%3A35f9c4d4-b113-4c8d-8691-47c428c29a5b
>
> Related program page: https://www.usgs.gov/3d-elevation-program

---

## 2. Use of AI

AI assistance was used to help write and debug the code that downloads and extracts data from the four sources above: the Forest Service SQLite database, gridMET, the USGS DEM tiles, and their catalog pages. AI assistance was also used to write this README.md.

---

## 3. Recreating the workflow

### 3.1 Step by step

**Step 1. Get the fire database (manual download).**
Open the [catalog page](https://www.fs.usda.gov/rds/archive/catalog/RDS-2013-0009.7). Download **Format 4: SQLITE** (`RDS-2013-0009.7_Data_Format4_SQLITE.zip`, about 220 MB). Unzip it and place `FPA_FOD_20260615.sqlite` in the project folder. The database has a `Fires` table with about 2.66 million records for the whole country from 1992 to 2024. The same page has a variable description file (`_variable_descriptions.csv`) and metadata.

**Step 2. Extract California fires, 2000-2024.**
The first section of `data-load-cleaning-eda.ipynb` queries the `Fires` table for `STATE = 'CA' AND FIRE_YEAR >= 2000`, in two pieces:
- Size, location, dates and IDs. This is converted from Julian dates, and `size_group` is set to 1 if `FIRE_SIZE >= 100`. The weather date is set to the day before discovery, and duplicate `FOD_ID` rows are dropped. Result: `fires_ca_extracted_0024.csv`.
- Reporting agency, reporting unit, owner, discovery time and FIPS code, kept for a merge later.

**Step 3. Join gridMET weather (downloads automatically).**
The notebook downloads one national NetCDF file per variable and year from `http://www.northwestknowledge.net/metdata/data/` (for example `tmmx_2005.nc`). It reads the value at the nearest 4 km grid cell to each fire on the weather date.

| gridMET name | Column | Meaning |
| --- | --- | --- |
| `tmmx` | `max_temp_c` | maximum temperature (downloaded in kelvin, converted to °C) |
| `rmin` | `min_rh` | minimum relative humidity (%) |
| `vs` | `wind_speed` | wind speed (m/s) |
| `erc` | `erc` | Energy Release Component, a fire-danger index |

Files are saved to `data_raw/gridmet/` for years 1999 to 2024. 1999 is needed because a fire discovered on January 1, 2000 uses weather from December 31, 1999. Fires with missing weather are dropped. Result: `fires_ca_weather_0024.csv`.

**Step 4. Join USGS terrain (downloads automatically).**
The notebook finds which 1-degree DEM tiles contain fires (named by the northwest corner, for example `n38w121`), asks the server for each file's size, and prints the total download before starting. It then downloads the tiles from the USGS staged-products bucket (`.../Elevation/1/TIFF/current/{tile}/USGS_1_{tile}.tif`) into `dem_tiles/`. Tiles over open ocean may not exist, which is expected. Downloads can be re-run safely, and half-finished files are never kept.

For each fire the notebook computes elevation, slope, northness and eastness. Elevation is smoothed over a 51 × 51 cell window (about 1.5 km), because fire coordinates are only good to about 1 mile. Fires within about 0.8 km of a tile edge are flagged as `near_tile_edge`. Results: `terrain_ca_0024.csv` (terrain only), `fires_ca_weather_terrain_0024.csv` and `terrain_row_log.csv`. Sanity checks print the elevation range, the NaN pattern by year, and a spot check against known places (Mount Whitney, Badwater Basin, Mount Shasta, Lake Tahoe).

**Step 5. Merge, three-level size group and cleaning.**
The notebook merges the categorical columns from Step 2 back in. The rest of that section is cleaning:
- keep `FOD_ID` unique and confirm the weather date is one day before discovery
- drop fires more than 0.1 degree outside California (the border function is in the notebook)
- add `month`, cyclical day of year (`doy_sin`, `doy_cos`), discovery `hour`, `time_bucket` and `time_missing`
- assign a time-based split: **train** 2000-2017, **val** 2018-2020, **test** 2021-2024
- clean owner labels, and pool any agency or owner with under 100 training fires into `OTHER`

Results: `fires_ca_weather_terrain_joint_0024.csv`, `fires_ca_clean_0024.csv`, `cleaning_row_log.csv` and `variable_summary.csv`. The clean file keeps only predictors known at discovery. Final fire size is deliberately left out.

**Step 6. Exploratory analysis (training years only).**
The last section reloads the clean file and **drops the test rows immediately**. It then produces class balance tables, a training summary table (`descriptive_table_train.csv`) and figures in `figures/` (class balance, month and agency, conditions by class, a map of fire locations, predictor correlations).

**Step 7. Models and evaluation.**
`model-fitting.ipynb` fits and compares the five models and writes the test results.
- Imputation and scaling are fit on training data only.
- Hyperparameters are tuned with four time-ordered cross-validation folds inside 2000-2017, scored by PR-AUC.
- The model and the cutoff are chosen on the validation years.
- The test years are used for the final check.
- Large fires are weighted by about 49 times (`class_weight="balanced"`; XGBoost `scale_pos_weight`; neural network sample weights).

Models: always predict small, month and landowner baseline, logistic regression, random forest, XGBoost, and a small neural network. XGBoost with a cutoff of about 0.75 was selected. See the notebook and slides for results and limitations.

### 3.2 Files created by the workflow

| File | Created in | Contents |
| --- | --- | --- |
| `fires_ca_extracted_0024.csv` | Step 2 | California fires 2000-2024 with size group |
| `fires_ca_weather_0024.csv` | Step 3 | plus gridMET weather |
| `terrain_ca_0024.csv`, `fires_ca_weather_terrain_0024.csv`, `terrain_row_log.csv` | Step 4 | terrain columns, merged table, row-count log |
| `fires_ca_weather_terrain_joint_0024.csv` | Step 5 | plus agency, owner, time, three-level size group |
| `fires_ca_clean_0024.csv`, `cleaning_row_log.csv`, `variable_summary.csv` | Step 5 | modeling table, row counts, variable summary |
| `descriptive_table_train.csv`, `figures/*.png` | Step 6 | exploratory outputs |

---

## 4. Known caveats about the data

- **Fire records** come from federal, state and local reporting systems. The Forest Service notes that checking and duplicate removal were done "to the degree possible," so some errors may remain. Each record has a point location only as precise as a PLSS section (about 1 square mile).
- **Reporting patterns** (agency, missing discovery time) carry signal in the model but describe how fires are reported, not how they burn.
- **Weather** is a 4 km grid value from the day before discovery. It is not measured at the fire.
- **Terrain** is bare-earth elevation smoothed over about 1.5 km. Tile edges and coastlines produce some missing slope values, and these are logged.
- gridMET data for the most recent 60 days are preliminary. This does not affect 2000-2024 data.

---

## 5. Reuse

Please cite all three data sources (Section 1) when reusing the derived files.
