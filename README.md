# 🏦 Loan Eligibility Prediction using Machine Learning

This project predicts whether a loan application will be approved or rejected based on applicant details using a machine learning classification model.

---

## 📌 Project Overview

Loan approval is a crucial process in the banking sector. This project aims to automate loan eligibility prediction using historical applicant data and machine learning techniques.

A **Logistic Regression** model is used to classify loan status as approved or not approved.

---

## 📊 Dataset

The dataset includes the following features:

- Gender
- Marital Status
- Dependents
- Education
- Self Employed
- Applicant Income
- Coapplicant Income
- Loan Amount
- Loan Amount Term
- Credit History
- Property Area

Target Variable:
- **Loan_Status** (Approved / Not Approved)

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## 🔄 Workflow

1. Data Loading
2. Handling Missing Values
3. Label Encoding for Categorical Features
4. Feature Scaling using StandardScaler
5. Train-Test Split
6. Model Training using Logistic Regression
7. Model Evaluation

---

## 📈 Model Performance

- Algorithm: Logistic Regression
- Accuracy: **~84.5%**
- Evaluation Metrics:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report

---

## 📁 Output

- Generated a CSV file (`loan_predictions.csv`) containing loan approval predictions for the test dataset.

---
