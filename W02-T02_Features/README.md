# Titanic survival prediction
MRS Machine Learning Internship · Week 2 · Task 04

The three features reduced accuracy on this split. The model went from 145 to 142 correct predictions out of 179 (-1.68 percentage points). A different split could give a different result.

| Logistic regression | Predictors | Correct / 179 | Test accuracy |
|---|---:|---:|---:|
| Original inputs | 8 | 145 | 81.01% |
| Original + engineered inputs | 11 | 142 | 79.33% |

## What changed?

- FamilySize counts the passenger and recorded relatives aboard.
- IsAlone flags a family size of one.
- FarePerPerson approximates individual cost by dividing fare by family size. Family size may differ from ticket group size.

## How to reproduce

Open [the executed notebook](W02-T02_Features.ipynb) and run all cells with Python, pandas, matplotlib, IPython and scikit-learn. It reads [the previous task's CSV](../W02-T01_Cleaning/titanic_clean.csv). A local copy beside the notebook also works.

Both runs use the same 80/20 split with random_state=42. StandardScaler is fitted separately on 712 training rows in each pipeline. Both models predict Survived for the remaining 179 rows. The earlier cleaning task imputed missing values across the full file. A future end-to-end evaluation should fit imputation within the training split as well.
