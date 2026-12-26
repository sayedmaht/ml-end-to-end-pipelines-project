<div align="center">

# Global COVID-19 Analysis & Forecasting

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/03-covid19-forecasting/covid19_forecasting_project.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/03-covid19-forecasting/covid19_forecasting_project.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Prophet](https://img.shields.io/badge/Meta%20Prophet-Time%20Series-0467DF)](https://facebook.github.io/prophet/)
[![Plotly](https://img.shields.io/badge/Plotly-Choropleth-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)

[Pipeline](#pipeline) • [Benchmarks](#benchmarks) • [Visuals](#visuals) • [Technical Notes](#technical-notes)

</div>

---

## Pipeline

```mermaid
flowchart LR
    A["COVID-19 Clean CSV (49,068 rows)"] --> B["Parse Dates & Country Aggregation"]
    B --> C["Global Daily Grouping (Confirmed, Deaths, Recovered)"]
    C --> D["Chronological Split (174d Train / 14d Validation)"]
    D --> E["Prophet Validation Fit & MAE / RMSE / MAPE"]
    E --> F["Full-Series Fit (188d) + 15-Day Forecast"]
    B --> G["Interactive Plotly World Choropleth"]
```

---

## Benchmarks

> **Execution Note:** `Covid_19_Clean_Complete.csv` was not present locally during packaging, so the newly added 14-day chronological holdout evaluation (`2020-07-14` to `2020-07-27`) has not been executed locally yet. Verified dataset facts and EDA/Confirmed forecast outputs come from the recorded Colab run; validation metrics are left as *Pending local execution* rather than estimated.

| Series / Metric | Dataset Span | Holdout Validation (Last 14 Days) | 15-Day Forward Forecast |
| :--- | :--- | :--- | :--- |
| **Global Confirmed** | `2020-01-22` to `2020-07-27` (`188` days) | *Pending local execution with CSV* | Executed in Colab (see plot below) |
| **Global Deaths** | `2020-01-22` to `2020-07-27` (`188` days) | *Pending local execution with CSV* | Pipeline fixed & ready in notebook |
| **Global Recovered** | `2020-01-22` to `2020-07-27` (`188` days) | *Pending local execution with CSV* | Pipeline fixed & ready in notebook |

---

## Visuals

| Top 10 Countries by Cumulative Deaths (Colab Output) | Global Confirmed Cases — 15-Day Prophet Forecast (Colab Output) |
| :---: | :---: |
| ![Top 10 Countries by Deaths](./assets/top10_countries_deaths.png) | ![Confirmed Cases Prophet Forecast](./assets/confirmed_cases_forecast.png) |

- **Interactive Geospatial Map:** [assets/global_active_cases_map.html](./assets/global_active_cases_map.html) (extracted Plotly Choropleth HTML; opens interactively in a browser).

---

## Technical Notes

<details>
<summary><strong>1. Notebook Cleanup & Bug Fixes</strong></summary>

- Renamed `Covid-19_Forcasting_Project.ipynb` -> `covid19_forecasting_project.ipynb`.
- Unwrapped 11 Markdown cells that were accidentally fenced inside ```` ```markdown ... ``` ```` code blocks, and removed empty/debug cells (e.g., `list1 = [1, 45, 67, 25, 56]`, duplicate `pd.to_datetime`, duplicate `df1 = pd.read_csv(...)`).
- Fixed the overcrowded `sns.pointplot(x=index)` comparison plot by switching to date-indexed Matplotlib curves with a proper legend.
- Replaced the categorical line chart for Top-10 Confirmed countries with clean horizontal bar charts.

</details>

<details>
<summary><strong>2. Time-Series Validation & Modeling Assumptions</strong></summary>

- **Chronological Split:** The original notebook trained Prophet on all 188 days with zero out-of-sample evaluation. The updated notebook adds a strict `174`-day train / `14`-day validation split computing `MAE`, `RMSE`, and `MAPE (%)` prior to refitting on all 188 days.
- **Cumulative Counts Caveat:** Prophet is fit to cumulative global totals (`Confirmed`, `Deaths`, `Recovered`), which are monotonically non-decreasing; short-term extrapolation tracks piecewise-linear growth trends well, whereas inflection points (lockdowns, testing surges) require daily-incidence modeling or changepoint tuning.
- **Country-Sum Semantics:** Summing daily cumulative snapshots across all 188 days yields cumulative person-days rather than final-day headcount, which is useful for total pandemic burden comparison across countries.

</details>

<details>
<summary><strong>3. Recorded EDA Summary (Colab Output)</strong></summary>

```text
Shape: (49068, 10)
Date Range: 2020-01-22 to 2020-07-27 (188 days, 261 records/day)
Top 5 Countries by Cumulative Deaths (Sum across 188 snapshots):
- US:             11,011,411
- United Kingdom:  3,997,775
- Brazil:          3,938,034
- Italy:           3,707,717
- France:          3,048,524
```

</details>
