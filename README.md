# Work on Access to Primary Education

## Value proposition

This project explores how access to basic education changes over time and builds a reproducible baseline model for estimating the share of a population with no education. It combines a compact education dataset, exploratory analysis, visualization, and a scikit-learn regression workflow in one Jupyter notebook.

## Overview

The repository contains an exploratory data-analysis and machine-learning study of education access. `Education-data.csv` records entity, code, year, the share of the population with no education, and the share with at least some basic education. `Main.ipynb` loads the CSV, inspects data quality and shape, visualizes the relationship between the two education measures, and trains a linear regression model to predict the share of the population with no education.

No separate application, package manifest, deployment configuration, or external data citation is present. The data source is therefore described only by the fields and records included in the repository.

## Features

- Loads the education data from a local CSV.
- Performs head/tail previews, descriptive statistics, schema and shape checks, null checks, and duplicate checks.
- Plots basic education share against no-education share.
- One-hot encodes feature values with `pandas.get_dummies(..., drop_first=True)`.
- Uses an 80/20 train/test split with `random_state=42`.
- Fits scikit-learn `LinearRegression`, predicts the test set, and reports MSE and R².

## Dataset

`Education-data.csv` contains **815 data rows and 5 columns**:

| Column | Notebook role |
| --- | --- |
| `Entity` | Entity/country label; included as a categorical feature |
| `Code` | Entity code; included as a categorical feature |
| `Year` | Time feature |
| `Share of population with no education` | Regression target (`y`) |
| `Share of population with at least some basic education` | Numeric feature and scatter-plot x-axis |

No external source URL or provenance metadata is included, so no source attribution is inferred here.

## Analysis and modeling workflow

```mermaid
flowchart LR
    A[Education-data.csv] --> B[Load with pandas]
    B --> C[Inspect schema, shape, nulls, duplicates, and statistics]
    B --> D[Scatter plot of education measures]
    B --> E[Set target y and features X]
    E --> F[One-hot encode categorical features]
    F --> G[80/20 split, random_state=42]
    G --> H[Fit LinearRegression]
    H --> I[Predict test set]
    I --> J[Evaluate with MSE and R²]
```

The target is `Share of population with no education`; the remaining columns are used as features. The notebook does not include cross-validation, hyperparameter search, scaling, feature selection, or a persisted model artifact.

## Results and current status

The stored notebook output reports these held-out test metrics:

| Metric | Reported value |
| --- | ---: |
| Mean squared error | `9.639888761282474e-12` |
| R² score | `0.9999999999999576` |

These exceptionally strong values should be interpreted cautiously. The target is the share with no education, while the dataset also contains the complementary share with at least some basic education. That feature can make the task nearly deterministic, so the score is not evidence of causal impact or production readiness. The repository is an exploratory notebook and baseline experiment, not a deployed education-access product.

## Repository structure

```text
.
├── Education-data.csv   # Education observations used by the notebook
├── Main.ipynb           # EDA, visualization, regression, predictions, and metrics
└── README.md            # Project documentation
```

## Tech stack

- **Python** with a Jupyter Notebook workflow
- **pandas** for CSV loading and tabular inspection
- **NumPy** for numerical computing imports
- **Matplotlib** and **Seaborn** for visualization imports
- **scikit-learn** for train/test splitting, linear regression, one-hot encoding, and metrics

The notebook metadata identifies a Python 3 kernel. There is no pinned dependency manifest.

## Setup and usage

1. Install Python 3 and Jupyter, then install the libraries imported by the notebook:

   ```bash
   python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
   ```

2. Clone and enter the repository:

   ```bash
   git clone https://github.com/Anas-S-Muhammed/Work-on-access-to-primary-education.git
   cd Work-on-access-to-primary-education
   ```

3. Start Jupyter and open `Main.ipynb`:

   ```bash
   jupyter notebook
   ```

Run the cells from top to bottom. Keep `Education-data.csv` beside the notebook because it is loaded with the relative path `Education-data.csv`.

The notebook imports K-nearest-neighbors and classification metrics, but the executed workflow uses linear regression and does not use those classification imports.

## Future improvements

- Add dataset provenance, a data dictionary, and licensing information.
- Add a tested `requirements.txt` or `pyproject.toml`.
- Remove complementary or leakage-prone predictors when the goal is meaningful generalization.
- Add baseline comparisons, cross-validation, residual analysis, and evaluation visualizations.
- Separate reusable preparation/modeling code from the exploratory notebook and add schema tests.
- Add model persistence and a reproducible execution path if the analysis is intended for reuse.
- Consider time-aware or entity-grouped evaluation for forecasting across years or entities.

## Scope and status

This is an analysis/coursework-style repository centered on one dataset and notebook. It does not provide a web interface, API, scheduled pipeline, or deployment target. **Current status: exploratory analysis / baseline model.** No license file is present.
