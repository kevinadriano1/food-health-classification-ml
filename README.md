# Food Health Classification Using Machine Learning

Can a model reproduce a rule-based definition of food healthiness from nutrient profiles? This project compares logistic regression, k-nearest neighbours, and random forests using the Australian Food Composition Database (AFCD) Release 3.

The **tuned random forest** came closest to reproducing the rule on held-out foods, with **0.861 F1**, **94.0% accuracy**, and **0.988 ROC-AUC**. The labels come from a nutrient score, so the results measure agreement with that score.

## Data and labelling

The raw AFCD dataset from Food Standards Australia New Zealand (FSANZ) contains 1,588 foods and 272 columns. After excluding metadata, identifiers, and nutrient columns with missing values or very low variation, the models used 60 numeric features. The notebook split the foods into 1,270 training samples and 318 test samples, stratified by energy bins because the target had yet to be defined.

The label adds one point each for high energy, total fat, total sugars, and sodium, and one point for any alcohol. High dietary fibre subtracts one point. A score of 2 or more gives the label `unhealthy (1)`, and lower scores give `healthy (0)`. For each nutrient with a “high” threshold, the notebook calculated the 75th percentile using the training set and applied the same threshold to both splits.

About 23% of test foods were labelled unhealthy, so model selection used F1 for that class in five-fold stratified cross-validation on the training set.

## Results

| Model | Test accuracy | Test F1 (unhealthy) | Test ROC-AUC |
| --- | ---: | ---: | ---: |
| L1 logistic regression | 0.8868 | 0.7273 | 0.9121 |
| L2 logistic regression | 0.9057 | 0.7794 | 0.9414 |
| Unscaled PCA k-NN (99% variance, k=5) | 0.896 | 0.744 | 0.947 |
| Scaled PCA k-NN (80% variance, k=3) | 0.934 | 0.847 | 0.949 |
| Baseline random forest | 0.9340 | 0.8421 | **0.9895** |
| Tuned random forest | **0.9403** | **0.8613** | 0.9884 |

- **Logistic regression.** L2 regularisation gave better test F1 and recall than L1. The L1 model set some coefficients to zero, while L2 kept more of the correlated nutrient predictors in the model.
- **k-nearest neighbours.** The unscaled PCA configuration scored slightly higher in cross-validation, but the scaled configuration performed better on the test set. It retained 16 principal components and used three neighbours.
- **Random forest.** The notebook first varied individual tree settings, then ran a randomised search. Tuning raised recall for the unhealthy class from 77.8% to 81.9%, giving the best test F1. The baseline retained a slightly higher ROC-AUC.

![Tuned random forest confusion matrix on the held-out test set](figures/tuned_random_forest_confusion_matrix.png)

## What the models learned

Energy, fat, sodium, and sugar-related features ranked among the random forest's most important inputs. That is consistent with the labelling rule, which uses several of the same nutrients. Changing the percentile thresholds or score cutoff could change the class balance and model rankings. The dataset contains nutrient measurements, so this analysis cannot assess health outcomes or account for serving size and overall diet.

See the [full report](report.pdf) for the exploratory analysis, tuning curves, and detailed evaluation, or open the [notebook](final_project.ipynb) to see the code and saved outputs.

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

## Repository contents

- [`final_project.ipynb`](final_project.ipynb) contains the full analysis and saved outputs.
- [`report.pdf`](report.pdf) contains the project write-up.
- [`data/`](data/) contains the CSV used by the notebook and the AFCD Release 3 nutrient profiles workbook for reference.
- [`figures/`](figures/) contains the saved charts, including the [random forest ROC curves](figures/random_forest_roc_curves_on_test_set.png) and [feature importances](figures/random_forest_top15_feature_importances.png).
- [`requirements.txt`](requirements.txt) lists the Python dependencies.
