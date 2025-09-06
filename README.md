# Titanic Survival Prediction - Machine Learning Project

![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Table of Contents
1. [Summary](#summary)
2. [Files](#files)
3. [Dataset](#dataset)
4. [Approach](#approach)
5. [Results](#results)
6. [How to Run](#how-to-run)
7. [Author](#author)

---

## Summary
This project explores the Titanic dataset from Kaggle to predict passenger survival.  
It covers data preprocessing, feature engineering, exploratory data analysis (EDA), model training, and evaluation using multiple machine learning algorithms including Logistic Regression, Decision Tree, Random Forest, and XGBoost.

---

## Files
- `titanic-ml-model.ipynb` — cleaned notebook with EDA, preprocessing, model training, and evaluation  
- `requirements.txt` — Python dependencies  
- `README.md` — this file  

---

## Dataset
Original dataset: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)  

---

## Approach

### 1. Data Loading & Inspection
- Load CSV files  
- Explore dataset structure, types, and missing values  

### 2. Data Preprocessing
- Handle missing values (e.g., fill `Age` with median)  
- Encode categorical variables (`Sex`, `Embarked`)  
- Feature scaling where needed  

### 3. Exploratory Data Analysis (EDA)
- Analyze distributions of features  
- Check correlations  
- Visualize survival rate by Sex, Pclass, Age, etc.  

### 4. Feature Engineering
- Create new features (e.g., `FamilySize`, `Title`)  
- Drop irrelevant columns  

### 5. Model Training
- Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  

### 6. Evaluation
- Accuracy, precision, recall  
- Confusion matrix visualization  
- Feature importance analysis  

### 7. Notes & Future Work
- Hyperparameter tuning to improve performance  
- Try additional algorithms (e.g., ensemble methods or neural networks)  
- Explore automated feature engineering

---

## Results
- Decision Tree accuracy: **79.88%**  
- Random Forest accuracy: **79.88%**  

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/ML-Titanic-Survival-Prediction.git
