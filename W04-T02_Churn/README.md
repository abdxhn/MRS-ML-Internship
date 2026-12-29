# Customer churn predictor
Abdullah Hussain · MRS Machine Learning Internship · Week 4 · Project 2

[View the notebook with charts and outputs](W04-T02_Churn.ipynb) · [Explore two related datasets](datasets.md)

## Problem
Which telecom customers are likely to leave, and how much extra outreach would it take to reach more of them?

## Data
The [Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) has 7,043 accounts. After converting TotalCharges to numbers and excluding 11 incomplete records, 1,869 of 7,032 customers had left (26.58%). Four charts show overall churn and rates by contract, tenure and monthly charges.

## Method
I removed customerID, coded churn as 1 and made a stratified 80/20 split with seed 42. Each pipeline learns numeric scaling and one-hot encoding from training data. The same 1,407 test accounts are used for all models. The notebook includes a shared ROC plot.

## Results
Precision, recall and F1 refer to customers who left. False alarms are customers who stayed but were flagged.

| Model | Precision | Recall | F1 | ROC-AUC | Found | False alarms | Missed |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic regression | 0.6485 | 0.5722 | 0.6080 | 0.8359 | 214 | 116 | 160 |
| Balanced logistic | 0.4901 | 0.7968 | 0.6069 | 0.8351 | 298 | 310 | 76 |
| KNN (k=11) | 0.5628 | 0.5749 | 0.5688 | 0.8078 | 215 | 167 | 159 |

Balanced logistic regression found 298 of 374 churners, compared with 214 for standard logistic regression. That gain of 84 came with 194 additional false alarms. The total contact list grew from 330 to 608 people.

I would use the balanced model for low-cost outreach when reach is the priority. If calls are expensive, the standard model has better precision and slightly higher F1. The two ROC-AUC values are almost identical, so weighting mainly changed which accounts were flagged. These associations cannot establish who would stay because of an offer.

## Business recommendations
1. About 27 of every 100 customers in the cleaned sample left.
2. Churn reached 42.7% on monthly contracts versus 2.8% on two-year contracts. Test a longer-term offer with monthly customers.
3. First-year customers had 47.7% churn. Try an onboarding call before the first renewal.
4. Churn peaked at 38.0% for monthly bills from $70 to under $90. Offer a plan review to this group.
5. The balanced model finds about 80 of every 100 leavers. Pilot low-cost outreach and compare retention against a random control group.

## Run the notebook
Open the notebook in Colab or Jupyter and run all cells with Python, NumPy, pandas, Matplotlib and scikit-learn (tested with 1.8.0). It can download the public Kaggle archive. If access is restricted, extract the CSV from the dataset link above and put WA_Fn-UseC_-Telco-Customer-Churn.csv beside the notebook. The saved results can be viewed without running code.
