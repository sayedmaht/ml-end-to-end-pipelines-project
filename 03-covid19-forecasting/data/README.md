# Dataset Setup — Global COVID-19 Forecasting

Raw CSV files are excluded from Git via `.gitignore`.

## Source
- **Dataset:** COVID-19 Clean Complete Dataset (`Covid_19_Clean_Complete.csv`, 49,068 rows across 188 days from `2020-01-22` to `2020-07-27`)
- **Download Link:** [Kaggle — COVID-19 Clean Complete](https://www.kaggle.com/datasets/krishnaiitm/covid-19-clean-completecsv)

## Local Setup
1. Download `Covid_19_Clean_Complete.csv` from Kaggle.
2. Place it inside this folder at:
   ```text
   03-covid19-forecasting/data/Covid_19_Clean_Complete.csv
   ```
3. Run `covid19_forecasting_project.ipynb` from `03-covid19-forecasting/`.

## Columns
- `Province/State`, `Country/Region`, `Lat`, `Long`, `Date`, `Confirmed`, `Deaths`, `Recovered`, `Active`, `WHO Region`
