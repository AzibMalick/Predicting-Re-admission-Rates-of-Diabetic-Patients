#  Diabetic Patient Readmission Prediction using Machine Learning

This project predicts whether a diabetic patient is likely to be readmitted to the hospital within 30 days, based on historical hospital admission records.  
The goal is to help healthcare providers **reduce costly readmissions** and improve patient care outcomes.

Two models were developed and compared:  
- 🔹 **Logistic Regression** (Baseline)  
- 🔸 **XGBoost Classifier** (Tuned, Final Model) ✅  

---

##  Features of the Project
-  Cleaned and processed **100,000+ patient hospital records**
-  **Exploratory Data Analysis (EDA)** to uncover key trends and patterns
-  Machine Learning model training & evaluation with multiple metrics
-  ROC AUC, Precision-Recall curves, and feature importance analysis
-  Visualization of readmission patterns by demographics and medical factors
-  Final conclusion & business recommendations

---

##  Dataset Overview
- **Source:** UCI Diabetic Data Set (130 US hospitals, 10 years of data)  
- **Target column:** `readmitted` (1 = within 30 days, 0 = no/after 30 days)  
- **Observations:** ~100,000 hospital admission records  
- **Features include:**  
  - Demographics (age, gender, race)  
  - Hospitalization details (time in hospital, number of visits)  
  - Diagnoses (ICD-9 codes)  
  - Medications and changes  
  - Lab results and procedures  

---

##  Model Performance

| Model                | ROC AUC  | Precision-Recall AUC |
|----------------------|----------|----------------------|
| Logistic Regression  | 0.721    | 0.402                |
| XGBoost (Tuned) ✅    | 0.823    | 0.557                |

> **XGBoost outperformed Logistic Regression**, achieving higher ROC AUC and PR AUC scores, and providing better recall for high-risk patients.

---

##  Business Insights

From model training and feature analysis, we found that:
- **Number of prior inpatient visits** and **time in hospital** are top predictors.
- **Diabetes-related diagnoses** and **medication changes** signal higher readmission risk.
- Targeted care for the top 20–30% highest-risk patients can significantly reduce costs.
- Integration of this model into EHR systems enables **real-time risk scoring**.

---

##  Files in the Repo
- `diabetic-readmission-prediction.ipynb` – Source Jupyter Notebook
- `diabetic_data.csv` – Dataset used in the project
- `requirements.txt` – Required Python libraries
- `README.md` – Project overview (this file)

---

##  Future Work
-  Incorporate **SMOTE** to handle class imbalance
-  Explore deep learning approaches (TabNet, NN)
-  Deploy with Streamlit for real-time hospital use
-  Integrate with live hospital EHR systems

---

##  Author
Developed by **Azib Malick**  
 Email: azibmalick25@gmail.com  
© 2025 Azib Malick. All rights reserved.  

---

⭐ **If you found this project insightful, consider giving the repo a star!**
