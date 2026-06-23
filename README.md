# 📊 AI-Powered Customer Churn Prediction & Retention Strategy

## Overview

This project focuses on analyzing telecom customer behavior, predicting customer churn using Machine Learning, and proposing data-driven business strategies to improve customer retention and revenue.

The project combines:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Modeling
- Business Impact Analysis
- Strategic Recommendations

---

## Business Problem

Customer churn is one of the biggest challenges in the telecom industry.

When customers leave:

- Revenue decreases
- Customer acquisition costs increase
- Market share declines

The goal of this project is to identify customers who are likely to churn and recommend proactive retention strategies.

---

## Dataset

The dataset consists of approximately:

- 100,000 customers
- ~100 features

### Client Dataset

Contains customer profile information:

- Income
- Marital Status
- Household Information
- Device Information
- Demographic Data

### Record Dataset

Contains customer activity information:

- Revenue
- Call Usage
- Customer Service Interactions
- Roaming Activity
- Service Usage Metrics

### Target Variable

```text
churn
```

- 0 = Customer stays
- 1 = Customer leaves

---

## Project Workflow

### 1. Data Cleaning

Performed:

- Missing Value Handling
- Data Type Validation
- Dataset Merging
- Categorical Encoding

Techniques Used:

- Median Imputation
- Label Encoding

---

### 2. Exploratory Data Analysis (EDA)

Key analyses:

- Churn Distribution
- Device Age Analysis
- Revenue Analysis
- Customer Care Analysis
- Correlation Analysis

### Key Findings

- Older devices increase churn risk.
- Usage decline acts as an early warning signal.
- Revenue decline often precedes churn.
- Customer tenure significantly impacts retention.

---

### 3. Feature Engineering

Created custom features:

#### Revenue_per_Minute

Measures spending efficiency.

#### Usage_Trend

Captures changes in customer activity.

#### Revenue_Trend

Captures spending behavior over time.

#### Service_Intensity

Measures customer support engagement.

---

### 4. Machine Learning Models

Three classification models were evaluated:

#### Logistic Regression

ROC-AUC: **0.609**

#### Random Forest

ROC-AUC: **0.678**

#### XGBoost

ROC-AUC: **0.693**

XGBoost achieved the best performance and was selected as the final model.

---

## Model Performance

| Model | ROC-AUC |
|---------|---------|
| Logistic Regression | 0.609 |
| Random Forest | 0.678 |
| XGBoost | **0.693** |

---

## Important Features

Top churn predictors identified by the model:

1. eqpdays (Device Age)
2. months (Customer Tenure)
3. change_mou (Usage Change)
4. Usage_Trend
5. mou_Mean
6. totrev
7. avgrev
8. adjrev
9. avgqty
10. Revenue_per_Minute

---

## Business Insights

### Device Age

Customers with older devices are significantly more likely to churn.

### Usage Decline

Decreasing service usage strongly correlates with churn behavior.

### Revenue Decline

Customers often reduce spending before leaving.

### Customer Tenure

Customer retention patterns vary across lifecycle stages.

---

## Business Proposal

### 1. Device Upgrade Program

**Target:** Customers with aging devices

**Benefits:**

- Improved customer satisfaction
- Reduced churn probability

---

### 2. Early Warning Retention System

```text
Customer Data
      ↓
  XGBoost Model
      ↓
 Churn Probability
      ↓
Retention Campaign
```

**Benefits:**

- Early intervention
- Improved customer retention

---

### 3. Revenue Recovery Campaign

Target customers showing:

- Revenue decline
- Usage decline

Actions:

- Personalized plans
- Loyalty incentives
- Promotional offers

---

## Estimated Business Impact

### Assumptions

- 100,000 customers
- 49,562 churners
- 5% churn reduction

### Potential Impact

- ~2,478 customers retained
- ~$1.5 million annual revenue retained

---

## Technologies Used

### Programming Language

- Python

### Data Analysis

- Pandas
- NumPy

### Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-Learn
- XGBoost

### Environment

- Google Colab

---

## Project Structure

```text
├── Client.csv
├── Record.csv
├── Telecom_Churn_Analysis.ipynb
├── Presentation.pdf
├── README.md
```

---

## Future Improvements

- Hyperparameter Optimization
- SHAP Explainability
- Customer Segmentation
- Real-Time Churn Monitoring
- Deployment using Streamlit or Flask

---

## Author

**Aayush Kumar**
