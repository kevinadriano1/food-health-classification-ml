# Food Health Classification Using Machine Learning

This project compares three machine learning approaches for classifying foods using nutrient data. The notebook defines `healthy (0)` and `unhealthy (1)` with a scoring rule based on energy, fat, sugars, sodium, alcohol, and fibre. The models learn to approximate that rule. The dataset has no observed health outcomes.

## Run the notebook

Use Python 3.13. From the repository root, create and activate a virtual environment.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
Copy-Item data/raw_solids_and_liquids.csv .
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
cp data/raw_solids_and_liquids.csv .
```

Install the dependencies and launch Jupyter from the same directory.

```sh
python -m pip install -r requirements.txt
python -m notebook final_project.ipynb
```

Select the Python 3 kernel and run all cells in order. The notebook reads the CSV from its working directory, so the copy step places the input beside the notebook. Rerunning the analysis writes plots to `figures/` and can replace the checked-in plots.

## Method and results

The notebook cleans and explores the nutrient data, then splits it into training and test sets. It fits the percentile thresholds on training data and applies the same thresholds to both sets. It compares L1- and L2-regularized logistic regression, k-nearest neighbors with scaled and unscaled PCA configurations, and baseline and tuned random forests.

The tuned random forest had the highest held-out F1 score for the unhealthy class in the saved experiment. It achieved approximately **0.861 F1**, **0.940 accuracy**, and **0.988 ROC-AUC**. These metrics measure agreement with the notebook's labeling rule.

## Repository contents

- [`final_project.ipynb`](final_project.ipynb) contains the analysis, model comparisons, and saved outputs.
- [`data/`](data/) contains the CSV used by the notebook and the AFCD Release 3 nutrient profiles workbook for reference.
- [`figures/`](figures/) contains the saved charts, including [random forest ROC curves](figures/random_forest_roc_curves_on_test_set.png) and the [tuned model's confusion matrix](figures/tuned_random_forest_confusion_matrix.png).
- [`report.pdf`](report.pdf) contains the project write-up.
