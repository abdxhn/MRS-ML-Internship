# Breast cancer classification
Abdullah Hussain · MRS Machine Learning Internship · Week 4, Task 07

[Open the executed notebook](W04-T01_Classification.ipynb)

Logistic regression found 39 of 42 malignant samples at the usual 0.50 cutoff. Lowering it to 0.05 found all 42, with 11 false alarms instead of one.

## Data and method
The scikit-learn Wisconsin Diagnostic Breast Cancer dataset contains 569 samples with 30 features. There are 357 benign and 212 malignant samples. Malignant is the positive class here.

The stratified split uses 455 training and 114 test samples (seed 42). Each pipeline fits its own StandardScaler. Five-fold training predictions guide model and threshold selection. Logistic regression has the highest validation recall at 95.29%. A stricter validation goal of 99% gives a margin over the requested 98% recall.

## Test scores

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic regression | 96.49% | 97.50% | 92.86% | 95.12% |
| KNN k=3 | 93.86% | 97.30% | 85.71% | 91.14% |
| KNN k=5 | 95.61% | 97.44% | 90.48% | 93.83% |
| KNN k=11 | 94.74% | 97.37% | 88.10% | 92.50% |
| Logistic regression (0.05) | 90.35% | 79.25% | 100.00% | 88.42% |

## Confusion matrices

Each pair of rows forms one matrix. The first row contains true negatives and false positives. The second contains false negatives and true positives.

| Model | Actual | Predicted benign | Predicted malignant |
|---|---|---:|---:|
| **Logistic regression** | Benign | 71 | 1 |
| | Malignant | 3 | 39 |
| **KNN k=3** | Benign | 71 | 1 |
| | Malignant | 6 | 36 |
| **KNN k=5** | Benign | 71 | 1 |
| | Malignant | 4 | 38 |
| **KNN k=11** | Benign | 71 | 1 |
| | Malignant | 5 | 37 |
| **Logistic regression (0.05)** | Benign | 61 | 11 |
| | Malignant | 0 | 42 |

## Decision
A missed malignant case could delay care. A false alarm can lead to unnecessary follow-up. For this exercise I prioritize recall and choose logistic regression at 0.05. Its 100% test recall applies to just 42 malignant samples. It is not a guarantee for future cases.

## Reproduce
Open the notebook in Jupyter, Colab or VS Code and run all cells in order. It uses Python, NumPy, pandas, Matplotlib and scikit-learn (tested with 1.8.0). The dataset is bundled with scikit-learn. All reports and figures are embedded.
