# Feature Engineering Documentation

## 🎯 Objective
Enhance predictive power of churn model

## 🆕 New Features Created

### 1. AvgCharges
- Formula: TotalCharges / Tenure
- Insight: Customer spending behavior

### 2. TenureGroup
- Groups customers into lifecycle stages

### 3. ChargeRatio
- MonthlyCharges / TotalCharges
- Identifies high spenders

### 4. SeniorFlag
- Binary indicator for senior citizens

### 5. LongTermCustomer
- 1 if tenure > 24 months

## 📊 Impact
- Improved model accuracy
- Better customer segmentation

## 🚀 Recommendation
Add behavioral features like:
- Customer complaints
- Service usage frequency