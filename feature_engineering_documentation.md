# Feature Engineering Documentation

## Objective

Created new meaningful features to improve machine learning performance.

## Engineered Features

### 1. AvgMonthlySpend
Formula:
TotalCharges / (Tenure + 1)

Purpose:
Represents average spending per month.

---

### 2. LongTermCustomer

Condition:
Tenure > 24

Purpose:
Identifies long-term customers.

---

### 3. HighMonthlyCharge

Condition:
MonthlyCharges greater than average MonthlyCharges.

Purpose:
Detects customers paying higher monthly bills.

---

### 4. ChargePerTenure

Formula:
TotalCharges / (Tenure + 1)

Purpose:
Measures customer spending relative to tenure.

---

### 5. SeniorLongTerm

Condition:
SeniorCitizen == 1 AND Tenure > 24

Purpose:
Identifies senior customers with long-term subscriptions.

## Benefits

These engineered features improve customer behavior analysis and can increase machine learning model performance.