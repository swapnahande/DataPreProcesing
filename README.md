# 🧠 Data Preprocessing on Iris & Breast Cancer Datasets

This project demonstrates core **data preprocessing techniques** using Python on two popular datasets — **Iris** and **Breast Cancer**.  
The notebook focuses on handling **missing values** and resolving **class imbalance**, which are essential steps before model training.

---

## 📘 1. Iris Dataset Preprocessing
**Objective:** To handle missing values using various methods.

### 🔹 Steps Performed
- Loaded the Iris dataset from `sklearn.datasets`
- Introduced random missing values for experimentation
- Applied different preprocessing techniques:
  - Dropping rows with null values
  - Dropping columns with null values
  - Filling missing values using:
    - Mean
    - Median
    - Minimum
    - Maximum

✅ **Outcome:** A clean and complete dataset ready for model building.

---

## 📗 2. Breast Cancer Dataset – Handling Class Imbalance
**Objective:** To balance the target classes for better model performance.

### 🔹 Steps Performed
- Loaded the Breast Cancer dataset from `sklearn.datasets`
- Checked class distribution
- Applied three resampling techniques:
  - **Random Oversampling**
  - **Random Undersampling**
  - **SMOTE (Synthetic Minority Oversampling Technique)**

✅ **Outcome:** A balanced dataset that avoids model bias towards majority classes.

---

## 🧰 Libraries Used
- `pandas`
- `numpy`
- `scikit-learn`
- `imblearn` *(for SMOTE)*
