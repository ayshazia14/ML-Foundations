

This projects contains the report (PDF) and the code used to produce every result in it.

## Files

| File | Purpose |
|---|---|
| `assignment.ipynb` | Jupyter notebook with all code and saved outputs |
| `README.md` | This file |
| Report PDF | 201943150.pdf |

The supplied datasets (concrete.csv, split_manifest.csv) are not included.
## How to run

1. Create a folder called `Data` next to the notebook and put the two supplied files in it:
   ```
   assignment.ipynb
   Data/concrete.csv
   Data/split_manifest.csv
   ```
2. Install the requirements:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
   ```
3. Open the notebook and choose **Kernel → Restart & Run All**. It runs in a few minutes (the random forest search is the slowest part) and needs no other files.

Tested with: Python 3.12.5, pandas 3.0.3, scikit-learn 1.9.0, seaborn 0.13.2. 

## Reproducibility

- The supplied folds and groups are used unchanged. The manifest's folds are labelled 0 to 4; the notebook adds 1 once (in `dev_manifest["fold_number"]`) so they appear as folds 1 to 5. The test set is not used until the "Final Test Evaluation" section.
- The only randomness is in the decision tree (tie-breaking) and the random forest (random resampling of rows and features). Both use `random_state=0`, so results repeat exactly on the same library versions. Different scikit-learn versions can change the decision tree and random forest results in the second decimal place; the conclusions do not change.
- Every model is refitted from scratch in each fold, and the baseline mean is calculated from the training folds only.

## Where to find each result in the report

| Report item | Notebook section |
|---|---|
| Data findings (age, repeated mixtures, unusual values) | 2. Exploratory Data Analysis, including the "Repeated Mixtures" and "Outliers" sections |
| Figure 1 (observations at each age; strength against age) | “Age of the Concrete” section |
| Methods: baseline, folds, measures | 3. Model Development (`cross_validate` function, "Main evaluation measure") |
| Methods: tree and random forest search grids | "Decision Tree" and "Random Forest Regression" sections (`tree_grid`, `rf_grid`) |
| Table 1 (development results, spread across folds) | "Development Comparison" (`comparison` and `fold_table`) |
| Effect of tuning | Tuning tables in the Decision Tree and Random Forest sections, and default vs tuned rows in the comparison table |
| Model selection | "Model Selection" |
| Table 2 (test results: MAE, RMSE, R², mean signed error) | "Final Test Evaluation" (`test_table`) |
| Figure 2 (predicted vs measured) | "Final Test Evaluation" (scatter plot) |
| Table 3 (errors by age and strength group) | "Error Analysis" (`breakdown` tables) |
| Extra test statistics in the report (median error, share of predictions within 5 and 10 MPa, number more than 10 MPa out, largest error, errors above 60 MPa) | "Error Analysis", final code cell (`abs_err` statistics) |

## Settings used

- Main evaluation measure: mean absolute error (MAE), in MPa.
- Baseline: mean strength of the training folds (final test: mean of all 842 development observations).
- Linear regression: no tuning.
- Decision tree grid: `max_depth` in {3, 5, 8, 12, None}, `min_samples_leaf` in {1, 5, 10, 20}.
- Random forest grid: `n_estimators` in {100, 300}, `min_samples_leaf` in {1, 3, 5}, `max_features` in {1.0, 0.5, "sqrt"} (18 combinations).
- Selected model: the tuned method with the lowest mean development MAE. The notebook selects it automatically, and the chosen settings are printed under "Best random forest settings" in the Random Forest section.