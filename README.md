# Customer_Churn_Prediction
# Customer Churn Prediction Using Machine Learning

## 1. Project Overview

Customer Churn Prediction is a Machine Learning project that analyzes customer information and predicts whether a customer is likely to leave a company or continue using its services.

Customer churn is an important business problem in the telecommunications industry. Understanding customer behavior helps companies improve customer satisfaction and develop customer retention strategies.

## 2. Project Objective

The main objectives of this project are:

- Analyze customer information and behavior.
- Identify important factors responsible for customer churn.
- Perform data cleaning and preprocessing.
- Build a Machine Learning classification model.
- Predict whether customers will leave the company.
- Evaluate the model performance.

## 3. Dataset Details

**Dataset Name:** Telco Customer Churn Dataset

**Source:** Kaggle

**Dataset File:** `WA_Fn-UseC_-Telco-Customer-Churn.cs

The dataset contains customer information such as:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract
- Monthly Charges
- Total Charges
- Churn

**Target Variable:** Churn

- Yes – Customer left the company.
- No – Customer continued using the service.

## 4. Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 5. Project Workflow

### Step 1: Data Collection
Collected the Telco Customer Churn dataset from Kaggle.

### Step 2: Data Loading
Loaded the dataset using Pandas.

### Step 3: Data Cleaning
- Checked missing values.
- Converted TotalCharges into numeric format.
- Handled blank and missing TotalCharges values.
- Checked and removed duplicate records.

### Step 4: Exploratory Data Analysis (EDA)
Analyzed customer information using statistics and visualizations.

Created visualizations for:
- Customer Churn Distribution
- Gender Distribution
- Contract Type Distribution
- Monthly Charges
- Customer Tenure

### Step 5: Data Preprocessing
- Separated input features and target variable.
- Removed customerID from model inputs.
- Applied numerical scaling.
- Applied categorical encoding.
- Handled missing values using imputation.

### Step 6: Train-Test Splitting
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

Used stratified splitting to preserve the target class distribution.

### Step 7: Model Building
Implemented Logistic Regression using Scikit-learn.

### Step 8: Model Evaluation
Evaluated the model using:
- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC-AUC Score

### Step 9: Feature Importance
Used permutation importance to understand the contribution of different features to model performance.

## 6. Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning classification algorithm used to predict whether a customer will leave or stay.

## 7. Project Output

The project generates:

- Cleaned customer dataset
- Customer churn visualizations
- Trained Machine Learning model
- Model evaluation results
- Feature importance analysis

## 8. Files Included

- `Customer_Churn_Prediction.ipynb` – Project notebook
- `cleaned_customer_churn.csv` – Cleaned dataset
- `customer_churn_model.pkl` – Saved model, if included
- `README.md` – Project documentation

## 9. Conclusion

This project demonstrates how Machine Learning can be used to analyze customer behavior and predict customer churn.

The analysis helps identify customer patterns and provides insights that businesses can use to improve customer retention.

## 10. Future Enhancements

- Implement Random Forest and Decision Tree models.
- Improve model performance.
- Develop an interactive dashboard.
- Deploy the prediction model as a web application.

---

**Project Category:** Machine Learning / Data Analytics

**Developed Using:** Python and Scikit-learn
