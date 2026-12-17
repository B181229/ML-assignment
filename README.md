# Diabetes Classification with Random Forest and XGBoost

Two Jupyter notebooks, one developed with ChatGPT and one with Claude, that train, tune and compare Random Forest and XGBoost classifiers for flagging diabetic patients for dietician referral, using 776 patient records with 8 clinical features and a binary outcome.

## What's in the repo

| File | Description |
|---|---|
| `25036788_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25036788_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel sheet `Data` (header on the second row) and renames the columns to short names.
2. **Cleans** the data by repairing unit tags (mg/dL, kg/m2), comma decimals, quoted numbers and a sign error, setting sentinel codes (-999, "zero", "?", "missing") and impossible zeros to missing, mapping every outcome-label spelling to 0 or 1, and removing 8 duplicate records, leaving 768 patients.
3. **Explores** the data with plots of class balance, feature distributions and the correlation matrix, plus one extra diagnostic plot per notebook.
4. **Trains** Random Forest and XGBoost inside a `sklearn.Pipeline` (IterativeImputer, then model), so imputation is fitted on training folds only and no test data leaks into training.
5. **Tunes** both models with HalvingGridSearchCV, scored on recall, using 5-fold stratified cross-validation at two train/test split fractions (85/15 and 70/30).
6. **Evaluates** with confusion matrices, ROC and precision-recall curves, learning curves, scores per tree and boosting round, repeated splits for split sensitivity, permutation importance and bootstrap 95% confidence intervals.

## How to run

### Google Colab

Open a notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session, then choose Runtime > Run all. The ChatGPT notebook takes about 2 to 5 minutes end to end and the Claude notebook about 9 to 12 minutes, because its tuning grid is larger.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Place the xlsx file next to the notebooks and run each notebook from top to bottom.

## Reproducibility

Random seeds are fixed in both notebooks (random_state 103), and every split is stratified on the outcome label. scikit-learn is pinned to version 1.6.1, because Random Forest sampling changed in later releases. Running either notebook from top to bottom therefore produces the same numbers reported in the accompanying write up. Every figure is also saved to the `figures` folder.
