# Andmeteaduse-grupiprojekt

# Predicting Estonian Civil Court Case Duration

**Authors:** Hannela Haavel, Eduard Pavlov, Loreen Pulk
**Course:** Introduction to Data Science

## 1. Project Overview

This project analyzes publicly available Estonian civil court decisions and investigates whether the duration of court proceedings can be predicted using machine learning.

The main research question is:

**Can we predict how long it takes from the registration of a civil court case until its initial substantive decision, based on characteristics such as the court, legal category, registration date, and document author?**

The motivation is to better understand the factors associated with court case duration and explore whether historical court data can provide useful estimates for future proceedings.

## 2. Dataset

The dataset originates from the Estonian Centre of Registers and Information Systems (RIK) open data portal:

**Source:** https://avaandmed.rik.ee/

The original dataset (tsiviilasi.xml) contains publicly available civil court decisions, including information about case registration, courts, document dates, legal classifications, and outcomes.

Dataset is available here: https://avaandmed.rik.ee/andmed/KIS/Lahendid/

The original data contained 103015 documents. After removing duplicates, processing the XML structure, and selecting one relevant document per case, the final modelling dataset contained:

- **86661 civil court cases**
- **152 columns**, including 139 encoded legal classification features
- Case registration dates, courts, legal categories, and document authors
- A calculated target variable - DurationDays

For cases with multiple documents, we selected the earliest available document containing a relevant substantive outcome, with separate rules for bankruptcy proceedings. Consequently, the target represents the time until a selected substantive decision, rather than necessarily the complete duration of court proceedings.

## 3. Repository Structure

The project contains Jupyter notebooks for data preparation, exploratory analysis, modelling, and evaluation.

The main files include:

| File | Description |
|---|---|
| `tsiviilasi.zip` | Original civil court dataset obtained from RIK in .zip format |
| `prepared_data.zip` | Processed datasets used in the analysis |
| `df_selected.pkl` | Selected court documents, retaining substantive classifications |
| `df_analysis.pkl` | Case-level dataset with legal classification lists |
| `df_encoded.pkl` | Encoded dataset prepared for machine learning |
| Jupyter notebooks (`.ipynb`) | Data preparation, visualizations, model training, and evaluation |

The three `.pkl` datasets are stored inside `prepared_data.zip` and do not need to be extracted manually.

## 4. Data Preparation

The original XML data required several preprocessing steps:

1. Parsing nested XML structures and removing duplicate documents.
2. Identifying cases containing multiple court documents.
3. Selecting one relevant substantive decision per case.
4. Calculating case duration using the earliest observed registration date and selected decision date.
5. Converting legal classifications into binary features using multi-hot encoding.
6. Preparing a dataset containing one observation per court case.

The resulting dataset contains 86661 cases.

## 5. Exploratory Data Analysis

The exploratory analysis examined the distribution of court case durations and differences between courts and legal categories.

The analysis showed that case durations are strongly right-skewed, with some proceedings lasting several years.

We also examined median case durations by court and legal category to identify potential relationships between case characteristics and duration.

## 6. Machine Learning Methods

The project uses **supervised regression**, since the target variable is a numerical value representing case duration in days.

Six regression algorithms were compared:

- Random Forest
- CatBoost
- Extra Trees
- LightGBM
- HistGradientBoosting
- Ridge Regression

Different hyperparameters, training objectives, and feature combinations were tested.

Two feature sets were evaluated: one including document author and another excluding it.

Model performance was measured using **Mean Absolute Error (MAE)** and **Root Mean Squared Error (RMSE)**.

The data was divided chronologically:

| Dataset | Registration period | Cases |
|---|---|---:|
| Training | Before 2023 | 46896 |
| Validation | 2023 | 13484 |
| Test | 2024 onwards | 26281 |

After model selection, the selected models were retrained using all 60380 cases registered before 2024.

## 7. Results

The best-performing model was **LightGBM V2 with a logarithmically transformed target variable**.

The logarithmic transformation reduced the influence of exceptionally long cases during training.

Final results on the test dataset:

| Model | MAE (days) | RMSE (days) |
|---|---:|---:|
| Mean Baseline | 163.36 | 184.89 |
| LightGBM V2 (without author) | 113.81 | 156.57 |
| **LightGBM V2 (with author)** | **107.69** | **149.00** |

The best model reduced MAE by approximately **34.1%** compared with the baseline.

These results indicate that historical court case characteristics contain useful predictive information. However, an average error of approximately 108 days remains substantial.

## 8. Limitations

The main limitations are:

**Selection bias:** The dataset contains published court decisions rather than all registered cases. Longer cases that are still ongoing are underrepresented, especially in the recent test period.

**Potential data leakage:** Certain features, particularly document author and some legal classifications, might not be available when a case is first registered.

**Incomplete procedural history:** The available data may not contain every document issued during proceedings. Therefore, the calculated duration is an approximation based on the earliest observed registration date and the selected substantive decision.

Consequently, the model is more appropriate for exploring historical patterns and providing approximate duration estimates than for making precise predictions about individual cases.

## 9. Reproducing the Analysis

To reproduce the analysis:

1. Clone or download this repository.
2. Install Python and JupyterLab, preferably using Anaconda.
3. Install the required Python packages:
- pip install pandas numpy matplotlib scipy scikit-learn catboost lightgbm
4. Download the original civil court XML dataset from the RIK open data portal if you wish to repeat data preparation.
5. Open the data preparation notebook and execute the cells in order to reproduce the processed datasets.
6. Alternatively, use the provided `prepared_data.zip` to load the prepared datasets directly.
7. Open the modelling notebook and execute the cells to reproduce the validation comparisons and final test evaluation.

The models use fixed random seeds where applicable to support reproducibility.

## 10. Conclusion

The project demonstrates that machine learning can provide more informative estimates of civil court case duration than simply predicting the historical average.

LightGBM with a logarithmically transformed target achieved the best overall results, although the remaining prediction error and limitations of the underlying data mean that estimates should be interpreted cautiously.
