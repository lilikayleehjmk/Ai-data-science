# Data Documentation

## Source
UCI Machine Learning Repository, **Wine Quality** dataset (red wine file, `winequality-red.csv`).

Citation: Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56S3T

The data describes red Vinho Verde wines from the north of Portugal. The dataset is shared under a Creative Commons Attribution 4.0 (CC BY 4.0) license. The original file uses semicolons to separate values; `data.csv` is the same data converted to a standard comma-separated file, with the values unchanged.

## Size
- **Rows:** 1,599 (1,359 after removing duplicate rows)
- **Columns:** 12 (11 chemical measurements + 1 quality score)

## Features
| Column | What it represents |
|---|---|
| fixed acidity | Amount of the main non-evaporating acids in the wine (such as tartaric acid) |
| volatile acidity | Amount of acetic acid; too much gives the wine a vinegar taste |
| citric acid | Amount of citric acid, which can add freshness and flavor |
| residual sugar | Sugar left in the wine after fermentation stopped |
| chlorides | Amount of salt in the wine |
| free sulfur dioxide | Sulfur dioxide that is free (not bound to other molecules); it helps prevent spoilage |
| total sulfur dioxide | Free plus bound sulfur dioxide |
| density | How dense the wine is, which depends mostly on alcohol and sugar |
| pH | How acidic the wine is (lower pH means more acidic) |
| sulphates | Sulphate additive that acts as a preservative |
| alcohol | Alcohol content of the wine (percent) |
| quality | **Target.** Score from 0 to 10 given by expert taste testers (the median of at least 3 ratings). In this data, scores range from 3 to 8. |

In the notebook, a new column called `good` is created from `quality` (1 if quality is 6 or higher, 0 if 5 or lower). It is not part of the original data.

## Potential Issues
- **Missing values:** None. The documentation states there are no missing values, and the notebook confirms this.
- **Duplicates:** 240 rows are exact copies of other rows. They are removed during cleaning so the same wine cannot appear in both the training and test sets.
- **Outliers:** Some columns (such as chlorides, sulphates, and total sulfur dioxide) have unusually high values. They are realistic measurements, so they are kept.
- **Subjective labels:** Quality scores come from human taste testers, who may disagree, so the target is not perfectly objective.
- **Uneven quality scores:** Most wines score 5 or 6, and very few score 3 or 8, so extreme quality levels have little data.
- **Limited scope (bias):** The data covers only red wine from one region of Portugal, so results may not apply to other wines. It also has no information on grape type, brand, age, or price.