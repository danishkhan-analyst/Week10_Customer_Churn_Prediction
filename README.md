# Customer Churn Prediction - Data Preprocessing & Feature Engineering

## Project Overview

This project focuses on preparing customer churn data for machine learning by performing complete data preprocessing and feature engineering.

The objective is to clean the dataset, convert categorical variables into numerical values, scale numerical features, detect outliers, create meaningful new features, and generate a final processed dataset ready for predictive modeling.

---

## Dataset Information

Dataset Name:
customer_churn.csv

Number of Rows:
500

Original Columns:
7

Final Columns After Encoding & Feature Engineering:
16

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy

---

## Project Workflow

### Step 1 - Import Libraries

Imported required Python libraries including:

- Pandas
- NumPy
- Matplotlib
- LabelEncoder
- OneHotEncoder
- MinMaxScaler
- StandardScaler
- SciPy (Z-Score)

---

### Step 2 - Load Dataset

Loaded the customer churn dataset using Pandas.

```python
pd.read_csv("customer_churn.csv")
```

---

### Step 3 - Data Exploration

Performed basic dataset analysis.

- Dataset Shape
- Head()
- Info()
- Data Types
- Missing Values

---

### Step 4 - Missing Value Check

Checked for missing values.

Result:

No missing values found.

---

### Step 5 - Label Encoding

Applied Label Encoding on the target column.

Encoded:

- Churn

---

### Step 6 - One-Hot Encoding

Converted categorical columns into numerical columns.

Encoded Columns

- Contract
- PaymentMethod

---

### Step 7 - Feature Scaling

Applied two scaling techniques.

### Min-Max Scaling

Scaled columns

- Tenure
- MonthlyCharges
- TotalCharges

### Standard Scaling

Scaled columns

- Tenure
- MonthlyCharges
- TotalCharges

---

### Step 8 - Outlier Detection

Used two methods.

### IQR Method

Calculated

- Q1
- Q3
- IQR
- Lower Bound
- Upper Bound

Result

No significant outliers detected.

---

### Z-Score Method

Applied Z-score on MonthlyCharges.

Result

No significant outliers detected.

---

### Step 9 - Feature Engineering

Created five new features.

1. AvgMonthlySpend

Average spending per month.

2. LongTermCustomer

Customer tenure greater than 24 months.

3. HighMonthlyCharge

Customer paying above average monthly charges.

4. ChargePerTenure

Average charge based on tenure.

5. SeniorLongTerm

Senior customer having tenure greater than 24 months.

---

### Step 10 - Save Processed Dataset

Saved final dataset as

customer_churn_processed.csv

---

## Files Included

```
Week10_Customer_Churn_Prediction
│
├── churn_prediction_pipeline.ipynb
├── customer_churn.csv
├── customer_churn_processed.csv
├── preprocessing_report.md
├── feature_engineering_documentation.md
├── requirements.txt
└── README.md
```

---

## Output

Generated

- Processed Customer Churn Dataset
- Feature Engineered Dataset
- Documentation Files

---

## Learning Outcomes

Through this project, I learned

- Data Cleaning
- Missing Value Analysis
- Label Encoding
- One-Hot Encoding
- Min-Max Scaling
- Standard Scaling
- Outlier Detection using IQR
- Outlier Detection using Z-Score
- Feature Engineering
- Data Preprocessing Pipeline
- Dataset Preparation for Machine Learning

---

## Conclusion

The dataset was successfully preprocessed using industry-standard preprocessing techniques.

Categorical variables were encoded, numerical values were scaled, outliers were analyzed, and meaningful engineered features were created.

The final processed dataset is now completely ready for machine learning model development.

---

## Author

Danish Khan

Week 10 Project

The Developers Arena Internship