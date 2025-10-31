# DA5401 Assignment 7: Multi-Class Model Selection

**Submitted by: Siddharth Nair, CE22B106**

---

## Project Objective

This project applies and interprets Receiver Operating Characteristic (ROC) curves and Precision-Recall Curves (PRC) for model selection in a multi-class classification environment. The goal is to classify land cover types using the UCI Landsat Satellite dataset and compare a diverse set of classifiers to determine the best-performing model.

---

## Files in this Submission

* **`A7.ipynb`**: The main Jupyter Notebook containing all Python code for data preparation, model training, evaluation, visualizations, and detailed analysis.
* **`DA5401 A7 Model Selection (1).pdf`**: The original PDF assignment description and problem statement.

---

## Methodology

### 1. Data Preparation
* Loaded the UCI Landsat Satellite dataset.
* Standardized features using `StandardScaler`.
* Encoded target labels.
* Split the data into training (70%) and testing (30%) sets.

### 2. Models Evaluated
A total of nine classifiers were trained and compared:
* XGBoost
* Random Forest
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)
* Logistic Regression
* Gaussian Naive Bayes
* Decision Tree
* Dummy Classifier (Baseline)
* Inverted Logistic (Custom-built poor model)

### 3. Evaluation Metrics
Models were compared using a comprehensive set of metrics:
* **Accuracy**
* **Weighted F1-Score**
* **Macro-Averaged ROC-AUC**: To assess overall discrimination ability.
* **Macro-Averaged Precision-Recall (PR-AP)**: To evaluate performance, especially on imbalanced classes.

---

## Summary of Findings

### Key Insights
* **XGBoost** and **Random Forest** consistently ranked as the top two performers across all four metrics (Accuracy, F1, ROC-AUC, and PR-AP), demonstrating both high accuracy and robust discrimination.
* **SVM** and **KNN** also proved to be strong models, following closely behind the top two.
* **Logistic Regression** and **Naive Bayes** performed reasonably well on AUC scores but had lower accuracy, suggesting good class separation but less optimal default thresholds.
* The **Decision Tree** showed instability and lower performance, as expected.

### Final Recommendation

Based on the comprehensive analysis, **XGBoost** and **Random Forest** are recommended as the best models for this classification task. It achieved the highest scores across all major metrics, indicating it provides the best balance of accuracy, precision, recall, and discrimination for this dataset.
