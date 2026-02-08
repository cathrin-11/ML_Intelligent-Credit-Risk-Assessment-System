# 🧠 Intelligent Credit Risk Assessment System

A machine learning project that predicts credit risk (loan approval risk) using applicant demographic, financial, and credit history information. The system automates risk evaluation using supervised ML and ensemble models.

---

## 📌 1. Project Overview

Financial institutions traditionally evaluate credit risk manually, which is:

- Slow and subjective  
- Error-prone  
- Unable to detect complex financial patterns  

This project builds an automated ML-based credit risk prediction system using:

- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  
- Full preprocessing + training pipeline  

---

## 🎯 2. Objectives

- Perform Exploratory Data Analysis  
- Preprocess numeric & categorical features  
- Handle missing values using interpolation  
- Train multiple ML models  
- Compare models via Accuracy & Cross-Validation  
- Perform Feature Importance Analysis  
- Build and save a final prediction pipeline  

---

## 📂 3. Dataset Description

The dataset includes the following columns:

| Column | Description |
|--------|-------------|
| person_age | Age of applicant |
| person_income | Total annual income |
| person_home_ownership | Home ownership type |
| person_emp_length | Employment length in years |
| loan_intent | Purpose of loan |
| loan_grade | Loan grade assigned by lender |
| loan_amnt | Loan amount requested |
| loan_int_rate | Loan interest rate |
| loan_status | Target variable (risk class) |
| loan_percent_income | Loan amount / income |
| cb_person_default_on_file | Prior default? |
| cb_person_cred_hist_length | Length of credit history |

Target variable: **loan_status**

---

## 🛠️ 4. Technologies Used

- Python  
- Jupyter Notebook  
- NumPy, Pandas  
- Matplotlib, Seaborn  
- Scikit-Learn  
- XGBoost  
- Joblib  

---

## 🔧 5. Project Workflow

### ✔ Step 1: Data Loading  
User inputs CSV file


### ✔ Step 2: Exploratory Data Analysis  
- Data info and statistics  
- Correlation heatmap  

### ✔ Step 3: Preprocessing  
- Missing value imputation  
- Scaling numeric features  
- One-hot encoding for categorical variables  
- Target label encoding  
- Train-test split  

### ✔ Step 4: Model Training  
The following models are trained:

- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  

Each model is wrapped in a Scikit-Learn Pipeline.

### ✔ Step 5: Evaluation  
- Accuracy Score  
- Classification Report  
- 5-fold Cross-Validation  

### ✔ Step 6: Feature Importance  
Random Forest or XGBoost is used to extract & visualize important features.

### ✔ Step 7: Save Final Pipeline  
The final trained model and label encoder are saved:


---

## 🚀 7. How to Run

1. Open Jupyter Notebook  
2. Upload CSV dataset  
3. Run all cells in order  
4. When prompted, enter dataset filename  
5. View results for EDA, training, evaluation, and importance  
6. Use saved pipeline for future predictions  

---



## 🏁 8. Summary

This project provides:

- **Automated credit risk classification**
- **Improved accuracy using ensemble models**
- **Explainability via feature importance**
- **A production-ready machine learning pipeline**




