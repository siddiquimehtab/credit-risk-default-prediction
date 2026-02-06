# Credit Risk Default Prediction (LightGBM)

## 📌 Project Overview
This project builds an end-to-end **credit risk default prediction model** using historical loan-level data.
The objective is to estimate the probability of borrower default and demonstrate a **bank-style risk modeling workflow**.

The project focuses on:
- Interpretable, risk-driven feature engineering
- Handling severe class imbalance
- Model evaluation using ROC-AUC and confusion matrices

---

## 📊 Dataset
- Source: Lending Club (2007–2018) - https://www.kaggle.com/datasets/shyngysbaizhan/accepted-2007-to-2018q4-csv
- Records: ~2.2M loans
- Target Variable: Loan default (Charged Off / Default = 1, Fully Paid / Current = 0)

---

## 🛠 Feature Engineering
Risk-based features were engineered to mirror real-world credit decisioning:

- **Term Risk** (36 vs 60 months)
- **Employment Length Risk**
- **Home Ownership Risk**
- **Verification Status Risk**
- **Revolving Utilization Buckets**
- **FICO Score Risk**
- **Recent Credit Inquiries Risk**

All categorical variables were transformed into **default probability–based risk scores**.

---

## 🤖 Model
- Algorithm: **LightGBM (Gradient Boosting)**
- Class Imbalance Handling: `class_weight='balanced'`
- Train/Test Split: Stratified 80/20

---

## 📈 Model Performance
- **Train ROC-AUC:** ~0.67  
- **Test ROC-AUC:** ~0.67  

The model demonstrates strong **ranking power**, which is critical for credit risk use cases such as:
- Risk-based pricing
- Credit approvals
- Portfolio monitoring

---

## 📉 Confusion Matrix Insights
- High recall on defaulters (minority class)
- Acceptable trade-off between precision and recall
- Model optimized for **risk detection**, not accuracy alone

---

## 🧠 Key Takeaways
- Accuracy is not the primary metric in credit risk problems
- ROC-AUC and recall on defaulters are more meaningful
- Simple, explainable features can perform competitively at scale

---

## 🔧 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- LightGBM
- Matplotlib, Seaborn

---

## 📌 Next Steps
- Probability calibration
- Threshold optimization
- Power BI / Tableau dashboard for risk monitoring

---

## 👤 Author
Mehtab Siddiqui  
Data Analyst | Credit Risk | Machine Learning
