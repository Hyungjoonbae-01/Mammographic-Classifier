# Mammographic Mass Classification

## Overview

This project explores multiple machine learning and deep learning approaches to classify **mammographic mass lesions** as **benign** or **malignant** using the **Mammographic Mass dataset** from the UCI Machine Learning Repository.

The goal is to evaluate how different models perform on this medical classification task and to understand the limitations of the dataset and modeling choices.

**Dataset source:**  
https://archive.ics.uci.edu/dataset/161/mammographic+mass

---

## Dataset Description

The Mammographic Mass dataset contains clinical and imaging attributes extracted from mammograms, along with a ground-truth diagnosis.

- **Number of instances:** 961
- **Number of features:** 5 (excluding label)
- **Task:** Binary classification
- **Target variable:** `Severity`
  - `0` → Benign
  - `1` → Malignant

### Features

| Feature  | Description                                  |
| -------- | -------------------------------------------- |
| BI-RADS  | Assessment score (1–5, ordinal)              |
| Age      | Patient’s age (integer)                      |
| Shape    | Mass shape (round, oval, lobular, irregular) |
| Margin   | Mass margin characteristics                  |
| Density  | Mass density                                 |
| Severity | **Target label** (benign or malignant)       |

The dataset contains **missing values**, which were by dropping during preprocessing.

---

## Models Implemented

The following models were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Naive Bayes
- Support Vector Machine (SVM)
- XGBoost
- Neural Network (Deep Learning)

Each model was trained using consistent train/test splits for fair comparison.

---

## Preprocessing

- Removed rows containing unresolved missing data
- Separated features and target label (`Severity`)
- Split data into training and testing sets
- Applied scaling or encoding when required by the model

---

## Evaluation

Models were evaluated using:

- **Accuracy**
- **Cross-validation**
- **Recall/F1 Score/Precision**

---

## Results Summary

- Most models achieved accuracy between **~75% and high 80%**
- No single model consistently outperformed all others
- **Logistic Regression** and **Neural Networks** frequently produced strong and stable results
- Tree-based and instance-based models were more sensitive to data splits

---

## Observations & Limitations

- It was difficult to identify a single “best” model
- Performance is likely limited by:
  - Small dataset size
  - Missing values
  - Limited feature representation
- More data or richer imaging features could improve results
- Class distribution is moderately imbalanced

---

## Conclusion

This project demonstrates that both classical machine learning models and deep learning approaches can reasonably classify mammographic masses. However, performance is constrained by the dataset itself. Logistic Regression and Neural Networks showed promising results, but further improvements would require more data, feature engineering, or domain-specific modeling.
