# 📊 Customer Churn Prediction – SyriaTel

## 📝 Project Overview
This project predicts **customer churn** (whether a customer will soon stop using SyriaTel services).  
The goal is to help the telecom business **reduce revenue loss** by identifying at-risk customers early and taking proactive retention actions.

We used **machine learning** to analyze customer data and build classification models that predict churn.

---

## 🚀 Workflow

1. **Data Understanding (EDA)**  
   - Explored distributions, correlations, and churn patterns.  
   - Identified categorical and numerical features.  

2. **Data Preparation**  
   - Handled missing values (median for numeric, most frequent for categorical).  
   - Encoded categorical variables (OneHotEncoder).  
   - Scaled numerical features (StandardScaler).  
   - Addressed class imbalance using `class_weight='balanced'`.  

3. **Modeling**  
   - Baseline Logistic Regression  
   - Tuned Logistic Regression (GridSearchCV)  
   - Decision Tree Classifier  
   - Random Forest Classifier  
   - Evaluated using Accuracy, Precision, Recall, F1, and ROC-AUC.  

4. **Model Selection**  
   - Best model: **Decision Tree (max depth = 5)**  
   - Validation **F1 score ~0.90** (detected ~90% of churners).  

5. **Model Saving**  
   - Preprocessing pipeline saved as `preprocessor_churn.pkl`.  
   - Best model saved as `churn_decision_tree.joblib`.  

---

## 📈 Results

- **Model detects ~9 out of 10 churners before they leave**.  
- Useful for **targeted retention campaigns**.  
- Trade-off: Some loyal customers may be flagged (false positives).  

---

## ⚠️ Limitations

- **Class imbalance**: fewer churners than non-churners.  
- **Limited features**: no external data (competitor offers, income, region).  
- **False positives**: some unnecessary retention costs possible.  

---

## 💡 Recommendations

- Prioritize customers with **>80% predicted churn probability** for retention offers.  
- Use retention strategies: discounts, loyalty programs, personalized plans.  
- Continuously monitor customer experience (service calls, complaints).  
- Expand data sources and test advanced models (Random Forest, XGBoost).  

---

## 🛠️ Tech Stack

- **Python 3.9+**
- Libraries:
  - `pandas`, `numpy`
  - `matplotlib`, `seaborn`
  - `scikit-learn`
  - `joblib` (for saving models)

---

## 📂 Files in this Repository

- `notebook.ipynb` → Full code (EDA, preprocessing, modeling, evaluation).  
- `README.md` → Project documentation (this file).  
- `preprocessor_churn.pkl` → Saved preprocessing pipeline.  
- `churn_decision_tree.joblib` → Best churn prediction model.  
- `data.csv` → Original dataset (if shareable).  

---

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/syriatel-churn-prediction.git
   cd syriatel-churn-prediction
