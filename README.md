# 🏠 Home Insurance Policy Status Prediction
### Multi-Class Classification using Machine Learning

This repository contains an end-to-end **machine learning project** focused on predicting the **status of home insurance policies** — *Live, Lapsed, or Cancelled* — using historical customer, policy, and risk-related data.

The project demonstrates **EDA, feature analysis, model building, evaluation, and business interpretation** in a structured and professional manner.

---

## 📂 Repository Contents

| File Name | Description |
|---------|------------|
| `Eda code.ipynb` | Exploratory Data Analysis (EDA) covering data understanding, cleaning, and visualization |
| `Home_Insurance_Policy_Status_Prediction.ipynb` | Complete ML pipeline including preprocessing, model training, tuning, and evaluation |
| `1 vs all.pdf` | Explanation and implementation concept of One-vs-All strategy for multi-class classification |
| `calculation metrics.pdf` | Detailed explanation of evaluation metrics such as Accuracy, Precision, Recall, and F1-score |
| `Overview.pdf` | High-level overview of the problem statement, solution approach, and workflow |
| `Nishanth_Policy Status PPT.pdf` | Final project presentation covering business problem, model performance, feature importance, SHAP insights, and impact |

---

## 🎯 Business Problem

Insurance companies typically rely on **reactive workflows**, meaning they identify policy lapses or cancellations only after they occur.

### Challenges:
- No early warning system for policy lapse or cancellation
- Missed customer retention opportunities
- Revenue leakage
- High manual review effort

---

## 💡 Solution Overview

This project builds a **proactive machine learning solution** that:
- Predicts policy status in advance
- Identifies high-risk customers early
- Enables targeted retention strategies
- Supports data-driven decision-making

---

## 📊 Dataset Overview

The dataset includes features related to:

- **Payment & Premium Behavior**
- **Add-on Covers**
- **Customer Demographics**
- **Property Details**
- **Coverage Amounts**
- **Risk Indicators**
- **Policy & Security Attributes**

🎯 **Target Variable**:  
`Policy Status` → **Live / Lapsed / Cancelled**

---

## 🔍 Exploratory Data Analysis (EDA)

Performed in `Eda code.ipynb`, covering:
- Data quality checks and missing values
- Feature distributions
- Correlation analysis
- Class imbalance analysis
- Business-driven insights from data

---

## 🤖 Machine Learning Approach

- Framed as a **Multi-Class Classification problem**
- Implemented **One-vs-All strategy**
- Models evaluated:
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - LightGBM
  - XGBoost
- Performed **hyperparameter tuning** and **threshold optimization**

---

## 📈 Model Performance (Final – XGBoost)

| Metric | Train | Test |
|------|-------|------|
| Accuracy | ~0.87 | ~0.85 |
| Precision | ~0.70 | ~0.67 |
| Recall | ~0.84 | ~0.73 |
| F1 Score | ~0.75 | ~0.69 |

📌 Metrics calculation logic is documented in **`calculation metrics.pdf`**

---

## 🔎 Explainability & Insights

- **Feature Importance** used to identify key drivers
- **SHAP Analysis** applied for explainable AI
- Key influential features:
  - Payment Method
  - Legal Add-ons
  - Maximum Days Unoccupied
  - Premium Amount
  - Coverage Details

These insights help bridge the gap between **model predictions and business decisions**.

---

## 📌 Business Impact

### ✅ Customer Retention
- Early identification of at-risk policies
- Personalized intervention strategies

### 💰 Revenue Optimization
- Reduced cancellation and lapse rates
- Improved upsell and cross-sell targeting

### ⚙️ Operational Efficiency
- Automated risk scoring
- Reduced manual policy reviews
- Better prioritization of resources

---

## 🚀 Future Enhancements

- Real-time prediction pipeline
- CRM system integration
- Advanced ensemble and deep learning models
- Model monitoring and drift detection
- Executive dashboards

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas, NumPy**
- **Scikit-learn**
- **XGBoost, LightGBM**
- **Matplotlib, Seaborn**
- **SHAP**

---

## 👤 Author

**Kandukuri Venkat Nishanth Reddy**  
Data Analyst | Machine Learning Enthusiast  
