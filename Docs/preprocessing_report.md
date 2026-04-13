# Preprocessing Report

## 📊 Dataset Overview
- Rows: 500+
- Features: Customer demographics, billing, contract details

## 🔧 Data Cleaning
- Removed missing values
- Converted categorical variables

## 🔤 Encoding Techniques Used
1. Label Encoding (Contract, PaymentMethod)
2. One-Hot Encoding (Contract categories)
3. Binary Encoding (PaperlessBilling)

## ⚖️ Scaling Techniques
- StandardScaler applied to MonthlyCharges
- MinMaxScaler applied for normalization

## 🚨 Outlier Handling
- IQR method used
- Removed extreme MonthlyCharges values

## 📈 Result
Clean and transformed dataset ready for modeling