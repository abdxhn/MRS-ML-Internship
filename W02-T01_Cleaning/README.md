# Titanic data cleaning
MRS Machine Learning Internship · Week 2 · Task 03

All 891 passengers remain in the training export. The nine numeric columns consist of eight predictors and the survival label.

## Before and after

| Metric | Train before | Train after | Test before | Test after |
|---|---:|---:|---:|---:|
| Rows | 891 | 891 | 418 | 418 |
| Columns | 12 | 9 | 11 | 8 |
| Missing cells | 866 | 0 | 414 | 0 |
| Missing ages | 177 | 0 | 86 | 0 |
| Missing fares | 0 | 0 | 1 | 0 |
| Missing ports | 2 | 0 | 0 | 0 |
| Missing cabins | 687 | Dropped | 327 | Dropped |

## Cleaning decisions

- Neither input contained exact duplicate rows. Check before dropping identifiers because different passengers can share all retained features.
- Use training medians for age (28) and fare (14.4542), and the most frequent training port (S) for missing ports. Cabin is too sparse for this baseline.
- The training box plots flag 11 ages and 116 fares before imputation. Keep these plausible observations. The two groups can overlap.
- Exclude passenger ID, name and ticket from the predictors. Encode female as 0 and male as 1. Port Q and S have separate indicators, with C represented by two zeros.
- Separate Survived from the predictors before fitting a model. For validation, recalculate imputation statistics inside each training fold.

## Reproduce

Open W02-T01_Cleaning.ipynb in Google Colab and choose Runtime → Run all. The notebook uses public mirrors of the [training data](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv) and [test data](https://raw.githubusercontent.com/agconti/kaggle-titanic/master/data/test.csv) unless local Kaggle train.csv and test.csv are present.

The final cell checks that both feature sets match, tests duplicate removal on a temporary copy, and reads titanic_clean.csv back to verify the training export. The test split is used only for the optional function check.
