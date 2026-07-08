# Customer Churn Preprocessing Report

## Project Overview
This project performs preprocessing on customer churn data to prepare it for machine learning.

## Dataset Information
- Rows: 500
- Original Columns: 7
- Final Columns: 11

## Preprocessing Steps

### 1. Data Loading
Loaded customer_churn.csv using pandas.

### 2. Data Inspection
Checked dataset shape, data types, and basic information using info() and head().

### 3. Missing Values
Checked missing values using isnull().sum().
Result: No missing values found.

### 4. Label Encoding
Converted Churn column into numerical format.

### 5. One-Hot Encoding
Applied One-Hot Encoding on:
- Contract
- PaymentMethod

### 6. Feature Scaling
Applied:
- Min-Max Scaling
- Standard Scaling

on:
- Tenure
- MonthlyCharges
- TotalCharges

### 7. Outlier Detection
Used:
- IQR Method
- Z-Score Method

Result:
No significant outliers detected.

## Final Output
Processed dataset saved as:

customer_churn_processed.csv

## Conclusion
The dataset was successfully cleaned, transformed, encoded, scaled, and prepared for machine learning.