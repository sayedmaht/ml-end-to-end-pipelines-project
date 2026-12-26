<div align="center">

# CS:GO Round Winner Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sayedmaht/ml-end-to-end-pipelines/blob/main/02-csgo-round-winner/csgo_round_winner.ipynb)
[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/sayedmaht/ml-end-to-end-pipelines/blob/main/02-csgo-round-winner/csgo_round_winner.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Tabular%20ML-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

[Pipeline](#pipeline) • [Benchmarks](#benchmarks) • [Visuals](#visuals) • [Technical Notes](#technical-notes)

</div>

---

## Pipeline

```mermaid
flowchart LR
    A["Raw Snapshots (122,410 x 97)"] --> B["Drop 4,962 Duplicates (117,448 rows)"]
    B --> C["Encode Target (CT=0, T=1) & Bool bomb_planted"]
    C --> D["Stratified 80/20 Split (93,958 / 23,490)"]
    D --> E["Train-Only OrdinalEncoder (map) & StandardScaler"]
    E --> F["Train LR, DT, RF Baseline, RF Tuned, RF Top-72 LDA"]
    F --> G["Accuracy, Precision, Recall, F1, Confusion Matrix & Gini Importance"]
```

---

## Benchmarks

All models were executed live against `./data/csgo.csv` (`23,490` stratified test snapshots: `11,502` `CT`, `11,988` `T`).

| Model | Features | Accuracy | Precision (Weighted) | Recall (Weighted) | F1-Score (Weighted) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest (Baseline)** | `96` | **`0.8761`** | **`0.8764`** | **`0.8761`** | **`0.8761`** |
| **Random Forest (Tuned, `max_depth=20`)** | `72` (LDA-ranked) | `0.8536` | `0.8543` | `0.8536` | `0.8536` |
| **Random Forest (Tuned, `max_depth=20`)** | `96` | `0.8483` | `0.8492` | `0.8483` | `0.8483` |
| **Decision Tree** | `96` | `0.8201` | `0.8201` | `0.8201` | `0.8201` |
| **Logistic Regression (Scaled)** | `96` | `0.7559` | `0.7563` | `0.7559` | `0.7560` |

---

## Visuals

| Model Comparison & Best Confusion Matrix | Top 15 Feature Importances (Winning RF) |
| :---: | :---: |
| ![Model Comparison and Confusion Matrix](./assets/model_comparison_confusion_matrix.png) | ![Top 15 Feature Importances](./assets/top_feature_importances.png) |

---

## Technical Notes

<details>
<summary><strong>1. Cleanup, Bug Fixes & Leakage Prevention</strong></summary>

- Removed dead triple-quoted blocks (`SVC`, invalid `GridSearchCV`, unexecuted `RFE`, and inconsistent comment summaries) and fixed invalid hyperparameters (`n_estimator` -> `n_estimators`, `max_dept` -> `max_depth`).
- Wrapped `LogisticRegression(max_iter=1000)` in a `StandardScaler` `Pipeline`, eliminating the original `ConvergenceWarning` and lifting LR accuracy from `74.57%` to `75.59%`.
- Moved `OrdinalEncoder` (`map`), `StandardScaler`, and `LinearDiscriminantAnalysis` inside the training split (`X_train`) so test statistics never leak into feature transformations or LDA rankings.

</details>

<details>
<summary><strong>2. Data Leakage & Modeling Assumptions</strong></summary>

- **Snapshot-Level Split Risk:** Each match round produces multiple time-ordered snapshots (`time_left`). A stratified random 80/20 row split can place snapshots from the same round into both train and test partitions, which makes accuracy (`87.61%`) optimistic compared to a round/match-grouped split.
- **Depth vs. Feature Selection:** At `max_depth=20`, the Top-72 LDA feature subset (`85.36%`) slightly outperformed all 96 features (`84.83%`), whereas unconstrained tree depth (`Random Forest (Baseline)`, `max_depth=None`) achieved the best overall generalization (`87.61%`).

</details>

<details>
<summary><strong>3. Best Model Classification Report & Confusion Matrix</strong></summary>

```text
Best Model: Random Forest (Baseline)

              precision    recall  f1-score   support

          CT     0.8646    0.8857    0.8750     11502
           T     0.8877    0.8670    0.8772     11988

    accuracy                         0.8761     23490
   macro avg     0.8762    0.8763    0.8761     23490
weighted avg     0.8764    0.8761    0.8761     23490

Confusion Matrix (rows=Actual [CT, T], cols=Predicted [CT, T]):
[[10187  1315]
 [ 1595 10393]]
```

</details>
