# Energy Demand Prediction

An energy-demand data analysis and prediction assignment that uses energy production/consumption records and historical weather observations. The work is contained in `assignment.ipynb`; `assignment.html` is an exported HTML view of the notebook.

## Dataset availability

**The GitHub version of this repository does not contain the `data/` files.** The CSV files are available only in the local copy of the project and must be placed in the `data/` directory before running the notebook.

Do not assume that `git clone` or downloading this GitHub repository will download the datasets. The local data setup used by this notebook is:

```text
data/
├── energy.csv
├── weather.csv
└── weather_test.csv
```

## Local data files

### `data/energy.csv`

- Purpose: energy consumption and production observations used for training and exploratory analysis.
- Rows: 8,339,792 observations.
- Columns: 5.
- Approximate on-disk size: 324 MB.
- Time range: Unix epoch `1483228802` to `1667863785`.

| Column | Description |
| --- | --- |
| `time` | Observation timestamp in Unix epoch seconds. |
| `total_consumption` | Total energy consumption. |
| `total_production` | Total energy production. |
| `solar_production` | Solar energy production for a contributing value. |
| `total_solar_production` | Total measured solar energy production. |

The file has no missing values in `time`, `total_consumption`, or `total_production`. There are 57,903 missing values in `solar_production` and 53,265 missing values in `total_solar_production`.

### `data/weather.csv`

- Purpose: historical weather features matched to the energy data for model training and feature analysis.
- Rows: 282,078 observations.
- Columns: 8.
- Approximate on-disk size: 12 MB.
- Time range: Unix epoch `1483228800` to `1667928000`.

| Column | Description |
| --- | --- |
| `time` | Observation timestamp in Unix epoch seconds. |
| `clouds` | Cloud-related observation. |
| `temperature` | Temperature value. |
| `humidity` | Relative humidity value. |
| `wind direction` | Wind direction category or observation. |
| `wind speed` | Wind speed value. |
| `visibility` | Visibility value. |
| `air pressure` | Atmospheric pressure value. |

This file contains missing values in several weather columns, including 56,554 missing `clouds` values and smaller numbers in the remaining weather measurements.

### `data/weather_test.csv`

- Purpose: unseen weather observations used to create the final demand predictions in the notebook.
- Rows: 22,224 observations.
- Columns: 8.
- Approximate on-disk size: 988 KB.
- Time range: Unix epoch `1611532800` to `1640994600`.
- Uses the same eight columns as `data/weather.csv`.

This file has 5,927 missing `clouds` values and small numbers of missing values in some of the numeric weather fields.

## Notebook workflow

The notebook covers:

- Loading and inspecting energy and weather data.
- Cleaning and transforming timestamps and energy columns.
- Calculating hourly or daily demand features.
- Exploring demand distributions and feature relationships.
- Training baseline and feature-based regression models.
- Evaluating predictions and generating results for the weather test period.

The assignment uses Python and the following libraries:

- `pandas`
- `NumPy`
- `scikit-learn`
- `matplotlib`
- `Jupyter`

## Running locally

1. Obtain the three local CSV files and place them in `data/`.
2. Create and activate a Python environment.
3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

4. Start Jupyter:

```bash
jupyter notebook assignment.ipynb
```

Run the notebook from the repository root. It loads the datasets using paths such as `data/energy.csv`, `data/weather.csv`, and `data/weather_test.csv`.

## Files

- `assignment.ipynb`: main analysis and model-development notebook.
- `assignment.html`: HTML export of the notebook.
- `data/`: local CSV directory; not included in the GitHub repository.
