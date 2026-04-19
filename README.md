# Heart Disease Prediction & Feature Analysis

This project analyses indicators of heart disease using large-scale public health survey data.  
The focus is on **data cleaning**, **classification modelling**, and **feature selection**, with particular attention to **class imbalance** and evaluation beyond simple accuracy.

The project was originally developed as an academic assignment and later **refined for portfolio presentation**, improving structure, reproducibility, and robustness while preserving the original analytical direction and conclusions.

---

## Dataset

- **Source:** CDC – *Indicators of Heart Disease*
- **Year:** 2022
- **Initial size:** ~445,000 records
- **Final cleaned size:** ~245,000 records
- **Target variable:** `HadHeartAttack` (binary classification)

The dataset contains demographic, behavioural, and health-related variables, including age group, sex, BMI, smoking status, diabetes history, general health indicators, and lifestyle factors.

---

## Part 1 — Data Cleaning & Preparation

**Notebook:**  
`notebooks/01_data_cleaning.ipynb`

This stage prepares the dataset for modelling and ensures consistency and reliability.

### Main steps
- Removal of missing values and duplicate records
- Conversion of categorical variables to numeric representations
- Identification and removal of implausible values (e.g. extreme sleep durations)
- Exploratory analysis of distributions and outliers
- Validation of the final dataset structure

### Key decisions
- Extreme sleep values (0–1 and 23–24 hours) were treated as noise and removed
- All transformations are explicit and reproducible
- The final dataset contains only numeric features suitable for machine learning

**Output:**  
`data/processed/cleaned_data.csv`

---

## Part 2 — Classification Models (Python)

**Notebook:**  
`notebooks/02_classification_models_python.ipynb`

This stage evaluates classification performance using K-Nearest Neighbours (KNN) under different optimisation strategies.

### Methods
- Train/test split with stratification
- Feature scaling
- KNN with:
  - Accuracy-based optimisation
  - F1-weighted optimisation
- Handling class imbalance
- Model evaluation using:
  - Precision
  - Recall
  - F1-score
  - Confusion matrices
  - ROC curves and AUC

### Key insight
Due to strong class imbalance, accuracy alone is misleading.  
Optimising for **F1-score** provides more meaningful performance for identifying heart disease cases.

---

## Part 3 — Feature Selection with Random Forest

**Notebook:**  
`notebooks/03_random_forest_feature_selection.ipynb`

This stage focuses on identifying the most relevant predictors of heart disease.

### Approach
- Random Forest used to estimate feature importance
- Selection of top-ranked features
- Re-training KNN using the reduced feature set
- Comparison with full-feature models

### Outcome
- Improved interpretability
- Comparable or improved F1 performance with fewer variables
- Confirms the relevance of health and lifestyle indicators

---

## Part 4 — Classification Comparison in R

**Notebook:**  
`notebooks/04_classification_R_comparison.ipynb`

This notebook contains an additional classification workflow in R, included as a supplementary comparison to the main Python-based analysis.

---

## Data Availability

The raw dataset is not tracked in this repository.

To reproduce the project:
- place the original dataset in `data/raw/`
- expected file name: `heart_2022_with_nans.csv`

The cleaned dataset is generated locally by running:

`notebooks/01_data_cleaning.ipynb`

---

## Project Structure

```text
heart-disease-project/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│       └── README.md
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_classification_models_python.ipynb
│   ├── 03_random_forest_feature_selection.ipynb
│   └── 04_classification_R_comparison.ipynb
│
├── README.md
├── pyproject.toml
├── uv.lock
└── .gitignore
```

---

## Environment & Reproducibility

- **Python version:** 3.12  
- **Environment manager:** `uv`

### Main libraries
- pandas  
- numpy  
- scikit-learn  
- matplotlib  
- seaborn  
- imbalanced-learn  

To set up the environment locally:

```bash
uv sync
```

Then open the notebooks in VS Code using the created environment.

Run the notebooks in this order:

1. `notebooks/01_data_cleaning.ipynb`
2. `notebooks/02_classification_models_python.ipynb`
3. `notebooks/03_random_forest_feature_selection.ipynb`
4. `notebooks/04_classification_R_comparison.ipynb` *(supplementary)*

---

## Notes

- This repository reflects a **refined version** of an academic project.
- Minor differences may exist compared to the original report due to improvements in data-cleaning logic and project structure.
- These refinements do **not materially affect** the conclusions or overall model performance.

---

## Author

**Davi Figueiredo Poncio**  
Master of Information Technology (Data Analytics)  
Gold Coast, Australia