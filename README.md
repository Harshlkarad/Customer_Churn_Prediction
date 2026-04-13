# 📊 Customer Churn Prediction Project

## 🚀 Project Overview

This project focuses on predicting customer churn using machine learning techniques. The goal is to identify customers who are likely to leave the service and help businesses take proactive actions to retain them.

## 🎯 Objectives
* Analyze customer behavior and churn patterns
* Perform data preprocessing and feature engineering
* Build a machine learning model to predict churn
* Create a complete preprocessing pipeline
* Provide insights and recommendations for business

## 📁 Dataset
* File: `churn_data.csv`
* Contains customer details such as:

  * Tenure
  * Monthly Charges
  * Total Charges
  * Contract Type
  * Payment Method
  * Billing Preferences
  * Churn Status

## 🛠️ Technologies Used
* Python
* Pandas & NumPy
* Scikit-learn
* Matplotlib & Seaborn

## 🔄 Project Workflow

### 1. Data Exploration
* Checked data types and missing values
* Analyzed churn distribution

### 2. Data Preprocessing
* Handled missing values
* Encoded categorical variables

### 3. Encoding Techniques
* Label Encoding
* One-Hot Encoding
* Binary Encoding

### 4. Feature Scaling
* StandardScaler
* MinMaxScaler

### 5. Outlier Handling
* IQR Method
* Z-score Method

### 6. Feature Engineering
Created new features:

* AvgCharges
* TenureGroup
* ChargeRatio
* SeniorFlag
* LongTermCustomer

### 7. Feature Selection
* Correlation analysis
* Important feature identification

### 8. Model Building
* Random Forest Classifier used
* Train-test split applied

## 📊 Model Performance
* Accuracy: ~85% (depends on dataset)
* Good balance between precision and recall

## 📈 Key Insights
* Customers with month-to-month contracts are more likely to churn
* Higher monthly charges increase churn probability
* Long-term customers are less likely to churn
* Payment method impacts churn behavior

## 💡 Business Recommendations
* Offer discounts for long-term contracts
* Improve service for high-paying customers
* Target high-risk customers with retention campaigns
* Encourage automatic payment methods

## 📁 Project Structure
Customer-Churn-Prediction/
│
├── churn_prediction_pipeline.ipynb
├── churn_data.csv
├── preprocessing_report.md
├── feature_engineering_documentation.md
├── requirements.txt

## ⚙️ Installation & Setup
bash
pip install -r requirements.txt

Run the notebook:

bash
jupyter notebook churn_prediction_pipeline.ipynb

## 🔮 Future Improvements

* Add advanced models (XGBoost, Logistic Regression)
* Deploy model using Streamlit
* Use real-time data for prediction
* Improve feature engineering

## 👨‍💻 Author
Harshal Karade

## ⭐ Conclusion

This project demonstrates an end-to-end machine learning pipeline for predicting customer churn and generating actionable business insights.
