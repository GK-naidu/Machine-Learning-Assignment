# Diabetes prediction: Random Forest vs XGBoost (MLNN Individual Assignment 2026A)

This repository contains two Jupyter notebooks that solve the same task: clean a messy
copy of the Pima Indians Diabetes dataset, explore it, and compare a Random Forest with
XGBoost. One notebook was created by **Me** and the other generated with **ChatGPT**, so the
Human and AI tools can be compared. The comparison is discussed in the report.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── MLNN_Report.pdf
├── Me/
│   ├── diabetes_rf_vs_xgboost.ipynb      # notebook created by Me
│   └── MLNN_assignment_data_2026A.xlsx   # dataset (copy)
└── Chatgpt/
    ├── chatgpt_diabetes_rf_vs_xgboost.ipynb     # notebook created with ChatGPT
    └── MLNN_assignment_data_2026A.xlsx   # dataset (copy)
```

Each notebook reads the dataset from its own folder with a relative path, and writes
its plots to its own `figures/` subfolder, so the two never overwrite each other.

## How to run

### Option 1: Google Colab
1. Open the notebook in Colab (File > Upload notebook).
2. Upload `MLNN_assignment_data_2026A.xlsx` with the Files panel on the left, so it sits
   next to the notebook in `/content`.
3. Runtime > Run all. Colab already has every library except possibly `xgboost`; if the
   import fails, run `!pip install xgboost` in a new cell first.

### Option 2: Locally
```bash
git clone <this-repo-url>
cd <repo-folder>
pip install -r requirements.txt
cd claude                      # or: cd chatgpt
jupyter notebook diabetes_rf_vs_xgboost.ipynb
```
Then run all cells from top to bottom. The notebook must be started from inside its own
folder so the relative path to the `.xlsx` file works.

## Claude notebook (`claude/diabetes_rf_vs_xgboost.ipynb`)

Runs top to bottom in about 1–2 minutes on a normal laptop CPU. All randomness is fixed
with `random_state = 42`.

| Section | What it does |
|---|---|
| 1. Data cleaning | Repairs units (`mg/dL`, `mmHg`, `kg/m2`), decimal commas, quoted numbers, the word `zero`, placeholders (`?`, `missing`), the `-999` blood-pressure code, two age typos and ten spellings of the target. Impossible zeros become missing values. Only the 8 exact duplicates are removed (776 to 768 rows). Prints a before/after summary. |
| 2. EDA | Class balance, missing values, feature distributions, correlation heatmap, boxplots and a Glucose vs BMI scatter plot. |
| 3. Training | Stratified 80/20 and 70/30 splits; median imputation fitted on the training set only; class-weighted baseline models. |
| 4. Tuning | `RandomizedSearchCV` (30 candidates, 5-fold stratified CV, F1 score) for both models; comparison table of train and test scores before and after tuning. |
| 5. Convergence | XGBoost log-loss per boosting round with early stopping; Random Forest log-loss and OOB error per number of trees; learning curves. |
| 6. Evaluation | Confusion matrices, ROC and precision-recall curves, built-in and permutation feature importance, error analysis. |

Main result (tuned models, test set):

| Split | Model | F1 | Recall | ROC-AUC |
|---|---|---|---|---|
| 80/20 | Random Forest | 0.667 | 0.778 | 0.808 |
| 80/20 | XGBoost | 0.640 | 0.741 | 0.806 |
| 70/30 | Random Forest | 0.682 | 0.728 | 0.828 |
| 70/30 | XGBoost | 0.647 | 0.691 | 0.822 |

All plots used in the report are saved to `claude/figures/` when the notebook runs.

## ChatGPT notebook (`chatgpt/<chatgpt_notebook_name>.ipynb`)

<!-- Fill in: a short description of what the ChatGPT notebook does, how long it takes to
run, and its main results, in the same format as the Claude section above. -->

## Dataset

`MLNN_assignment_data_2026A.xlsx` was provided with the assignment. It is a deliberately
corrupted version of the Pima Indians Diabetes dataset (Smith et al., 1988): eight clinical
measurements per patient and a binary target (1 = diabetic).

## Report

The report (max 6 pages) and the PDF of the ChatGPT and Claude conversations are
submitted separately on Canvas.
