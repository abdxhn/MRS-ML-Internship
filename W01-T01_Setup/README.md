# W01-T01: Setup Your ML Workspace

## What I did
- Created accounts on Google Colab, Kaggle and GitHub (VS Code installed with the Python and Jupyter extensions).
- Created the public repository `MRS-ML-Internship` with a main README.md and this task folder.
- Loaded the Titanic dataset with seaborn and explored it using `shape`, `head()`, `info()` and `describe()`.
- Wrote a short Markdown explanation under each output and answered the task questions.

## Key results
- Passengers: 891 rows and 15 columns
- Missing values: `age` (177), `deck` (688), `embarked` (2), `embark_town` (2)
- Average age: about 29.70 years
- Average fare: about 32.20

## 3 things I learned
1. How to set up a free ML workspace with Colab, Kaggle, VS Code and GitHub.
2. `shape`, `head()`, `info()` and `describe()` give a quick overview of any dataset.
3. Real data has missing values, so checking `isnull().sum()` is an important first step.

## Files
- `W01-T01_Setup.ipynb`: notebook with outputs visible

## Pro Challenge: Kaggle vs seaborn
I repeated the exploration with the Kaggle Titanic `train.csv` (loaded from a public mirror of the same file) and compared it with the seaborn version.
- Same passengers and same statistics: 891 rows, mean age 29.70, mean fare 32.20.
- Kaggle has 12 columns, seaborn has 15.
- Kaggle only: `PassengerId`, `Name`, `Ticket`, `Cabin`. Seaborn only: `who`, `adult_male`, `deck`, `embark_town`, `alive`, `alone`, `class`.
- Column names are Capitalized on Kaggle and lowercase in seaborn.
- Missing values: Kaggle has `Cabin` (687) while seaborn has `deck` (688) and `embark_town` (2).
- Kaggle also gives `test.csv` and `gender_submission.csv` for competition submissions.
