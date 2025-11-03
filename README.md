#  Employee Attrition Prediction (HR Analytics)

###  Objective
Predict which employees are most likely to leave a company based on HR data — helping organizations take proactive retention measures.

---

###  Dataset
**Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)  
**Size:** 1470 rows, 35 features  
**Target:** Attrition (Yes/No)

---

###  Workflow
1. **Data Preprocessing:** Cleaned irrelevant columns, handled categorical variables, and split data (80/20).  
2. **Feature Engineering:** Encoded categorical features and applied scaling.  
3. **Modeling:** Trained both Random Forest and Logistic Regression (balanced class weights).  
4. **Evaluation:** Used confusion matrix, classification report, and feature interpretation.

---

###  Model Performance
| Metric | Value |
|:--------|:------|
| Accuracy | 0.74 |
| Recall (Attrition) | 0.62 |
| Precision (Attrition) | 0.33 |
| F1 Score (Attrition) | 0.43 |

The model identifies **6 out of 10 employees who actually leave**, with balanced performance between precision and recall.

---

###  Key Insights
- **OverTime**, **low JobSatisfaction**, and **high DistanceFromHome** increase attrition risk.  
- **Higher MonthlyIncome** and **better WorkLifeBalance** reduce the chance of leaving.  
- The model provides actionable insights for HR teams to design data-driven retention policies.

---

###  Visuals
| Feature Importance |
|--------------------|
|![Feature Importance](images/feature_importance.png) |

---

###  Tools Used
- **Python**, **Pandas**, **NumPy**  
- **scikit-learn** (Logistic Regression, Random Forest)  
- **Matplotlib**, **Seaborn** for visualization

---

###  Future Improvements
- Hyperparameter tuning (GridSearchCV)  
- ROC-AUC Curve visualization  
- Streamlit web app deployment for HR prediction dashboard

---

 **Developed by Sanjana Kailasanathan**  
 Inspired by Kaggle’s *IBM HR Analytics Employee Attrition & Performance* dataset.
