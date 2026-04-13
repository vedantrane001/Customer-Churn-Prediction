# Customer Churn Prediction & Retention Strategy

This project focuses on predicting customer churn in a telecom company and using those predictions to design practical retention strategies.

The idea was not just to build a machine learning model, but to understand *why* customers leave and what a business can do about it.

---

## Problem Statement

Customer churn is a major issue for subscription-based businesses. Losing customers directly impacts revenue, and acquiring new customers is often more expensive than retaining existing ones.

In this project, I aimed to:
- Predict whether a customer will churn
- Identify key factors influencing churn
- Segment customers based on risk
- Suggest data-driven retention strategies

---

## Dataset

- Dataset used: Telco Customer Churn Dataset
- ~7000 customer records
- Features include:
  - Customer demographics
  - Services used
  - Billing information
  - Account details

---

## Approach

### 1. Data Preprocessing
- Handled missing values
- Converted data types (e.g., TotalCharges)
- Applied one-hot encoding for categorical features

### 2. Exploratory Data Analysis (EDA)
- Identified key churn drivers:
  - Contract type
  - Tenure
  - Monthly charges
- Observed that:
  - Short-term customers churn more
  - Higher monthly charges increase churn probability

### 3. Model Building
Tested multiple models:
- Logistic Regression
- Decision Tree
- Random Forest (final model)

Evaluation metrics used:
- Accuracy
- Precision & Recall
- ROC-AUC

Final model:
- Random Forest
- Achieved ~82% accuracy

---

## Key Insights

- Customers on month-to-month contracts are more likely to churn
- Low tenure customers have higher churn risk
- High monthly charges correlate with churn
- Certain service combinations impact customer retention

---

## Customer Segmentation

Customers were grouped into:
- **High Risk** (Probability > 0.7)
- **Medium Risk** (0.4 – 0.7)
- **Low Risk** (< 0.4)

This allows businesses to focus on high-risk customers first.

---

## Retention Strategy

Based on the analysis:

**High Risk Customers**
- Offer discounts or contract upgrades
- Personalized communication

**Medium Risk Customers**
- Engagement campaigns
- Service improvements

**Low Risk Customers**
- Loyalty programs
- Referral incentives

---

## Streamlit Application

I built a simple Streamlit app to:
- Take customer input
- Predict churn probability
- Show risk level
- Suggest retention action

This makes the model usable from a business perspective.

---

## Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Streamlit

---

## Project Structure

Customer-Churn-Prediction/
│
├── data/
├── notebooks/
├── models/
├── app.py
├── README.md



---

## What I Learned

- How to connect ML with business decisions
- Importance of feature engineering
- Why accuracy alone is not enough (recall matters more here)
- How to turn predictions into actionable strategies

---

## Future Improvements

- Add more advanced models (XGBoost)
- Deploy app online
- Improve UI of Streamlit app
- Use real-time data integration

---

## Author

Vedant Rane  
