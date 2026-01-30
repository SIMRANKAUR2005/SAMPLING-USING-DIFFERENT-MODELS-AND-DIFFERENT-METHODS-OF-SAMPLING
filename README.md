# SAMPLING-USING-DIFFERENT-MODELS-AND-DIFFERENT-METHODS-OF-SAMPLING
---

## 1. Introduction

Credit card fraud detection is a challenging classification problem due to the **severely imbalanced nature of the dataset**, where fraudulent transactions form only a very small fraction of the total data. Standard machine learning models trained on such imbalanced data tend to be biased toward the majority class, resulting in misleading accuracy.

This project studies the **effect of different sampling techniques on multiple machine learning models** to analyze how balancing strategies influence classification performance.

---

## 2. Dataset Description

* **Dataset**: Credit Card Transactions Dataset
* **Source**:
  [https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv](https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv)
* **Total Features**:

  * `Time`
  * `V1` to `V28` (PCA-transformed features)
  * `Amount`
* **Target Variable**:

  * `Class`

    * `0` → Non-Fraud
    * `1` → Fraud

The dataset is highly imbalanced, with fraudulent transactions being significantly fewer than non-fraudulent ones.

---

## 3. Objective

The objectives of this assignment are:

1. Convert the imbalanced dataset into balanced datasets using different sampling techniques.
2. Apply five different sampling techniques.
3. Train five different machine learning models on each sampled dataset.
4. Compare classification accuracy across all combinations.
5. Identify the sampling technique that gives the highest accuracy for each model.

---

## 4. Sampling Techniques Used

The following five sampling techniques were applied:

| Sampling ID | Technique Description                              |
| ----------- | -------------------------------------------------- |
| Sampling1   | Random Over Sampling                               |
| Sampling2   | Random Under Sampling                              |
| Sampling3   | SMOTE (Synthetic Minority Over-sampling Technique) |
| Sampling4   | SMOTE + ENN (Hybrid sampling)                      |
| Sampling5   | No Sampling (Original Dataset)                     |

---

## 5. Machine Learning Models Used

Five machine learning models were trained and evaluated:

| Model ID | Algorithm                 |
| -------- | ------------------------- |
| M1       | Logistic Regression       |
| M2       | Decision Tree Classifier  |
| M3       | Random Forest Classifier  |
| M4       | Naive Bayes               |
| M5       | K-Nearest Neighbors (KNN) |

---

## 6. Experimental Setup

* Dataset split into **80% training** and **20% testing** using stratified sampling.
* Feature scaling applied using **StandardScaler**.
* Sampling techniques applied **only on training data** to prevent data leakage.
* Model performance evaluated using **Accuracy Score** on the test dataset.

---

## 7. Results

### Accuracy (%) for Sampling Techniques vs Models

| Model | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
| ----- | --------- | --------- | --------- | --------- | --------- |
| M1    | 90.97     | 60.00     | 92.26     | 90.32     | 98.71     |
| M2    | 99.35     | 50.97     | 98.71     | 98.71     | 96.77     |
| M3    | 99.35     | 56.77     | 98.71     | 98.71     | 98.71     |
| M4    | 95.48     | 49.03     | 80.65     | 80.65     | 98.06     |
| M5    | 96.77     | 69.03     | 92.26     | 91.61     | 98.71     |

---

## 8. Analysis and Observations

* **Random Under Sampling (Sampling2)** consistently produced lower accuracy due to loss of majority class information.
* **SMOTE (Sampling3)** and **SMOTEENN (Sampling4)** improved performance for most models by creating a balanced class distribution.
* **Tree-based models (Decision Tree and Random Forest)** performed strongly across most sampling strategies.
* **Random Forest (M3)** showed high robustness to sampling variations.
* **No Sampling (Sampling5)** resulted in very high accuracy for some models, which may be misleading due to class imbalance favoring the majority class.

---

## 9. Best Sampling Technique per Model

* **M1 (Logistic Regression)** → Sampling5
* **M2 (Decision Tree)** → Sampling1
* **M3 (Random Forest)** → Sampling1
* **M4 (Naive Bayes)** → Sampling5
* **M5 (KNN)** → Sampling5

---

## 10. Conclusion

This study demonstrates that **sampling techniques significantly affect model performance** in imbalanced classification problems.

Key conclusions:

* **Random Over Sampling and SMOTE-based techniques** generally provide better balance between classes.
* **Random Under Sampling** leads to information loss and degraded performance.
* **Random Forest combined with balanced sampling** achieves consistently high accuracy.
* Accuracy alone may not fully reflect fraud detection performance; however, it serves as a baseline metric for this study.

Overall, **Sampling1 (Random Over Sampling) with Model M3 (Random Forest)** provided the most stable and high-performing results among balanced approaches.

---

## 11. Repository Contents

```
├── creditcard_sampling.ipynb
├── README.md
└── Creditcard_data.csv
```

---

## 12. Future Work

* Evaluate models using **Precision, Recall, F1-score, and ROC-AUC**.
* Apply **cost-sensitive learning** techniques.
* Explore advanced ensemble methods such as **XGBoost and LightGBM**.


