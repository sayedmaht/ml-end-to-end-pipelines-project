<div align="center">

# End-to-End Machine Learning Pipelines

**Production-cleaned recommendation, tabular classification, and time-series forecasting workflows packaged for reproducibility.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Classification-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![scikit-surprise](https://img.shields.io/badge/scikit--surprise-SVD%20Recommender-E50914)](https://surpriselib.com/)
[![Prophet](https://img.shields.io/badge/Meta%20Prophet-Forecasting-0467DF)](https://facebook.github.io/prophet/)
[![Plotly](https://img.shields.io/badge/Plotly-Geospatial%20Maps-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Pipelines-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

</div>

---

## Portfolio Overview

| # | Project | Problem Type | Dataset Scale | Core Model(s) | Verified Key Result | Launch |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [**Netflix SVD Recommender**](./01-netflix-svd-recommender/) | Collaborative Filtering | 24.05M ratings (4,499 movies, 470,758 users) | Surprise `SVD` Matrix Factorization | `RMSE = 0.8584` · `MAE = 0.6653` *(Colab run)* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/01-netflix-svd-recommender/netflix_svd_recommender.ipynb) [![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/01-netflix-svd-recommender/netflix_svd_recommender.ipynb) |
| **02** | [**CS:GO Round Winner**](./02-csgo-round-winner/) | Binary Classification | 122,410 snapshots (117,448 deduplicated, 96 features) | Random Forest, Decision Tree, Scaled Logistic Regression, LDA | `Accuracy = 87.61%` · `F1 = 0.8761` *(Live run)* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/02-csgo-round-winner/csgo_round_winner.ipynb) [![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/02-csgo-round-winner/csgo_round_winner.ipynb) |
| **03** | [**Global COVID-19 Forecasting**](./03-covid19-forecasting/) | Time-Series Forecasting & EDA | 49,068 records (188 days, Jan–Jul 2020) | Meta `Prophet` + Plotly Choropleth | 15-day global forecasts & interactive map *(EDA/Confirmed Colab run)* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/03-covid19-forecasting/covid19_forecasting_project.ipynb) [![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/03-covid19-forecasting/covid19_forecasting_project.ipynb) |

---

## Repository Structure

```text
ml-end-to-end-pipelines/
├── README.md
├── .gitignore
├── 01-netflix-svd-recommender/
│   ├── README.md
│   ├── netflix_svd_recommender.ipynb
│   ├── requirements.txt
│   ├── data/README.md
│   └── assets/
├── 02-csgo-round-winner/
│   ├── README.md
│   ├── csgo_round_winner.ipynb
│   ├── requirements.txt
│   ├── data/README.md
│   └── assets/
└── 03-covid19-forecasting/
    ├── README.md
    ├── covid19_forecasting_project.ipynb
    ├── requirements.txt
    ├── data/README.md
    └── assets/
```

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/sayedmaht/ml-end-to-end-pipelines.git
   cd ml-end-to-end-pipelines
   ```

2. **Install dependencies for the project you want to run**
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # macOS/Linux:        source .venv/bin/activate
   pip install -r 02-csgo-round-winner/requirements.txt
   ```

3. **Download the dataset**
   Large raw files (`*.csv`, `data/*.txt`) are excluded by `.gitignore`. Follow the `data/README.md` inside each project folder to place the dataset under `data/`.

4. **Launch Jupyter**
   ```bash
   cd 02-csgo-round-winner
   jupyter notebook csgo_round_winner.ipynb
   ```
