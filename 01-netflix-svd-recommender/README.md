<div align="center">

# Netflix SVD Movie Recommender

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/01-netflix-svd-recommender/netflix_svd_recommender.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/01-netflix-svd-recommender/netflix_svd_recommender.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-surprise](https://img.shields.io/badge/scikit--surprise-SVD-E50914)](https://surpriselib.com/)
[![Pandas](https://img.shields.io/badge/Pandas-Vectorized%20ETL-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

[Pipeline](#pipeline) • [Benchmarks](#benchmarks) • [Visuals](#visuals) • [Technical Notes](#technical-notes)

</div>

---

## Pipeline

```mermaid
flowchart LR
    A["Raw Text Log (combined_data_1.txt)"] --> B["Extract Movie_id from Header Rows"]
    B --> C["Drop Movie Header NaNs & Cast Types"]
    C --> D["60th-Pct Popularity & Activity Filter"]
    D --> E["80/20 Train-Test Split (Surprise Dataset)"]
    E --> F["SVD Matrix Factorization"]
    F --> G["Evaluate RMSE / MAE & Top-10 Unwatched Recs"]
```

---

## Benchmarks

> **Execution Note:** `combined_data_1.txt` was not present locally during packaging. Metrics below are the **verified recorded outputs** from the original Google Colab run (`24,058,263` raw rows, `4,499` movies, `470,758` customers). Place `combined_data_1.txt` in `./data/` (see [data/README.md](./data/README.md)) and re-run to regenerate live outputs.

| Metric / Statistic | Verified Colab Value | Scope |
| :--- | :---: | :--- |
| **Raw Interaction Rows** | `24,058,263` | `combined_data_1.txt` |
| **Unique Movies / Customers** | `4,499` / `470,758` | Pre-filtering |
| **Movie Rating Threshold (60th pct)** | `907.8` ratings | Popularity benchmark |
| **Holdout RMSE (20% Test Split)** | `0.8584` | `SVD()` on 1–5 star scale |
| **Holdout MAE (20% Test Split)** | `0.6653` | `SVD()` on 1–5 star scale |

---

## Visuals

| Star Rating Distribution (24.05M Ratings) | Top-10 Predictions (Sample Customer `822109`) |
| :---: | :---: |
| ![Netflix Rating Distribution](./assets/rating_distribution.png) | ![Sample Top-10 Recommendations](./assets/sample_top10_recommendations.png) |

---

## Technical Notes

<details>
<summary><strong>1. Preprocessing & Code Cleanup Improvements</strong></summary>

- Preserved the clean `Movie_id` parsing loop and `pd.read_csv('data/combined_data_1.txt', ...)` loading without unnecessary `os` or helper-function boilerplate.
- Replaced `.map(lambda ...)` + `dropna()` filtering with clean index-based `.isin(keep_movies)` and `.isin(keep_customers)` masks.
- Removed duplicate rating-count (`stars1`), duplicate quantile (`a`), and mid-notebook `!pip install` cells.

</details>

<details>
<summary><strong>2. Modeling Assumptions & Cold-Start Limitations</strong></summary>

- **Popularity & Activity Filtering:** Dropping the bottom 60% of movies and users reduces matrix sparsity and memory pressure, but means cold-start users or niche long-tail titles are excluded from SVD latent factors.
- **Explicit Feedback Only:** Ratings are modeled on a 1–5 explicit scale; implicit watch signals (skip/abandonment) are not present in `combined_data_1.txt`.
- **Non-blocking Inference:** Replaced `input("Enter Customer ID: ")` with `recommend_top_n(svd_model, filtered_df, user_id=822109, top_n=10)` so the notebook executes cleanly end-to-end.

</details>

<details>
<summary><strong>3. Recorded Sample Output (Customer ID: 822109)</strong></summary>

```text
Top 10 Movie Recommendations (Recorded Colab Output):
      Movie_Id  Predicted_Rating
1716      4383          5.000000
1092      2803          5.000000
1349      3456          5.000000
1596      4098          5.000000
762       1947          5.000000
800       2057          4.965039
1008      2548          4.964395
1650      4238          4.964224
1737      4427          4.938236
343        839          4.908124
```

</details>
