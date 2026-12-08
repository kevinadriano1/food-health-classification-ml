# Food Health Classification Using Machine Learning

Can a model reproduce a rule-based definition of food healthiness from nutrient profiles? This project compares logistic regression, k-nearest neighbours, and random forests using the Australian Food Composition Database (AFCD) Release 3.

The **tuned random forest** came closest to reproducing the rule on held-out foods, with **0.861 F1**, **94.0% accuracy**, and **0.988 ROC-AUC**. The labels come from a nutrient score, so the results measure agreement with that score.

## Data and labelling

The raw AFCD dataset from Food Standards Australia New Zealand (FSANZ) contains 1,588 foods and 272 columns. After excluding metadata, identifiers, and nutrient columns with missing values or very low variation, the models used 60 numeric features. The notebook split the foods into 1,270 training samples and 318 test samples, stratified by energy bins because the target had yet to be defined.

The label adds one point each for high energy, total fat, total sugars, and sodium, and one point for any alcohol. High dietary fibre subtracts one point. A score of 2 or more gives the label `unhealthy (1)`, and lower scores give `healthy (0)`. For each nutrient with a “high” threshold, the notebook calculated the 75th percentile using the training set and applied the same threshold to both splits.

About 22% of training foods and 23% of test foods were labelled unhealthy. A model that always predicted the majority class would score about 77% accuracy on the test set while missing every food labelled unhealthy. To account for that imbalance, model selection used F1 for the unhealthy class in five-fold stratified cross-validation on the training set.

![Percentage of foods in each label class across the training and test sets](figures/target_variable_distribution_by_split.png)

*The two splits have similar class proportions, with roughly one in five foods labelled unhealthy.*

## How the models were compared

- **Logistic regression** used standardised nutrient features and a grid search over six regularisation strengths for both L1 and L2. This provided a linear comparison and made it possible to examine how each penalty changed the coefficients.
- **k-nearest neighbours (k-NN)** tested 1–25 neighbours with and without standardisation. Each version was evaluated without PCA and with PCA retaining 80%, 90%, 95%, or 99% of variance. Scaling and PCA were fitted within the cross-validation folds.
- **Random forest** used the nutrient features directly with balanced class weights. After checking the effects of individual tree settings, the notebook evaluated 40 configurations in a randomised search.

## Results

| Model | Test accuracy | Test F1 (unhealthy) | Test ROC-AUC |
| --- | ---: | ---: | ---: |
| L1 logistic regression | 0.8868 | 0.7273 | 0.9121 |
| L2 logistic regression | 0.9057 | 0.7794 | 0.9414 |
| Unscaled PCA k-NN (99% variance, k=5) | 0.896 | 0.744 | 0.947 |
| Scaled PCA k-NN (80% variance, k=3) | 0.934 | 0.847 | 0.949 |
| Baseline random forest | 0.9340 | 0.8421 | **0.9895** |
| Tuned random forest | **0.9403** | **0.8613** | 0.9884 |

### Logistic regression

L2 regularisation gave better test F1 and recall than L1. The L1 model set some coefficients to zero, while L2 kept more of the correlated nutrient predictors in the model. L2 also achieved a higher test ROC-AUC, meaning it was better at ranking foods labelled unhealthy across decision thresholds.

![Test ROC curves for L1 and L2 logistic regression](figures/logistic_regression_roc_curves_on_test_set.png)

### k-nearest neighbours

The unscaled PCA configuration scored slightly higher in cross-validation. On the held-out test set, the scaled configuration performed better, reaching 0.847 F1 with 16 principal components and three neighbours. The tuning curves show how the number of neighbours and the amount of variance retained by PCA affected validation F1.

![Cross-validation F1 by neighbour count and retained PCA variance for scaled k-NN](figures/scaled_knn_pca_k_vs_cv_f1.png)

### Random forest

Tuning raised recall for the unhealthy class from 77.8% to 81.9%. The tuned model missed 13 of the 72 test foods labelled unhealthy, compared with 16 for the baseline. The baseline achieved the highest ROC-AUC, while the tuned model achieved the best F1 at the classification threshold used in the experiment.

![Tuned random forest confusion matrix on the held-out test set](figures/tuned_random_forest_confusion_matrix.png)

## What the models learned

Energy, fat, sodium, and sugar-related features ranked among the random forest's most important inputs. That is consistent with the labelling rule, which uses several of the same nutrients.

![The 15 highest-ranked nutrient features in the tuned random forest](figures/random_forest_top15_feature_importances.png)

These rankings show which features the forest used to split the data. They do not show the direction of a feature's effect, and correlated nutrients can share importance. Changing the percentile thresholds or score cutoff could change the class balance and model rankings. The dataset contains nutrient measurements, so this analysis cannot assess health outcomes or account for serving size and overall diet.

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

## References

- Awan, A. A. (2023, September 13). [The curse of dimensionality in machine learning: Challenges, impacts, and solutions](https://www.datacamp.com/blog/curse-of-dimensionality-machine-learning). DataCamp.
- GeeksforGeeks. (2026, May 2). [Random forest algorithm in machine learning](https://www.geeksforgeeks.org/machine-learning/random-forest-algorithm-in-machine-learning/).
- Healthdirect Australia. (2025, March). [Junk food and your health](https://www.healthdirect.gov.au/junk-food-and-your-health).
- Lindholm et al. (2022). *Machine learning: A first course for engineers and scientists*. Cambridge University Press.
- Murel, J., & Kavlakoglu, E. (n.d.). [What is regularization?](https://www.ibm.com/think/topics/regularization) IBM.
- Smolic, H. (2024, January 9). [F1 score](https://graphite-note.com/understanding-the-importance-of-f1-score-in-machine-learning-3/). Graphite Note.
- World Health Organization. (2026, January 26). [Healthy diet](https://www.who.int/news-room/fact-sheets/detail/healthy-diet).
