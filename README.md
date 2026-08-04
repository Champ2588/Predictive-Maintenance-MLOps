<p align="center">
  <img src="assets/PREDMAINT.png" alt="Predictive Maintenance MLOps Banner" width="100%">
</p>

# End-to-End MLOps Pipeline for Predictive Maintenance


# 🚀 Predictive Maintenance using MLOps

An end-to-end **MLOps pipeline** for **multi-class predictive maintenance classification** built using Python, MLflow, Optuna, Evidently AI, SHAP, and XGBoost.

This project demonstrates the complete machine learning lifecycle—from data validation and exploratory data analysis (EDA) to model training, hyperparameter tuning, drift monitoring, explainability, and production-ready model packaging.

---

## 📌 Project Overview

Heavy industrial machines continuously generate sensor data. Unexpected machine failures lead to production downtime and increased maintenance costs.

The objective of this project is to predict the **type of machine failure** before it occurs using sensor readings.

Failure classes include:

- ✅ Heat Dissipation Failure (HDF)
- ✅ Overstrain Failure (OSF)
- ✅ Power Failure (PWF)
- ✅ Tool Wear Failure (TWF)
- ✅ No Failure (Normal)

---

# 🏗 Project Architecture

```
Raw Data
   │
   ▼
Data Validation (Pandera)
   │
   ▼
EDA & Feature Engineering
   │
   ▼
Train / Validation Split
   │
   ▼
SMOTE
   │
   ▼
Model Training
(Logistic Regression
Random Forest
XGBoost
LightGBM)
   │
   ▼
MLflow Experiment Tracking
   │
   ▼
Optuna Hyperparameter Tuning
   │
   ▼
Best Model Selection
   │
   ▼
SHAP Explainability
   │
   ▼
Evidently Drift Monitoring
   │
   ▼
Production Artifacts
```

---

# 📂 Repository Structure

```
├── data/
│   ├── train.csv
│   ├── current.csv
│   └── stress.csv
│
├── explanation/
│
├── mlruns/
│
├── best_model.pkl
├── label_encoder.pkl
├── PredMaint_XGBoost.pkl
├── drift_current.html
├── drift_stress.html
├── eda_distributions.png
├── shap_per_class.png
├── requirements.txt
├── README.md
└── Predictive_Maintenance_MLOps.ipynb
```

---

# ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- LightGBM
- Optuna
- MLflow
- Evidently AI
- SHAP
- Pandera
- Matplotlib
- Joblib

---

# 📊 Exploratory Data Analysis

Performed:

- Data validation using Pandera
- Class distribution analysis
- Feature distribution visualization
- Feature engineering
  - Power_W
  - Temp_diff
- Statistical summary

Output:

- eda_distributions.png

---

# 🤖 Models Trained

The following models were compared:

| Model | Accuracy | Macro F1 |
|--------|----------|-----------|
| Logistic Regression | 0.9042 | 0.5312 |
| Random Forest | 0.9850 | 0.7355 |
| **XGBoost** ⭐ | **0.9843** | **0.7481** |
| LightGBM | 0.9843 | 0.7296 |

## 🏆 Best Model

**XGBoost**

Reason:

- Highest Macro F1 Score
- Better multiclass performance
- Suitable for imbalanced datasets

---

# 📈 Experiment Tracking

MLflow was used to:

- Track experiments
- Log parameters
- Store evaluation metrics
- Register the production model

Artifacts generated:

- Best model
- Metrics
- Parameters

---

# 🎯 Hyperparameter Optimization

Optuna was used to optimize:

- max_depth
- learning_rate
- n_estimators
- subsample
- colsample_bytree

Result:

Improved Macro F1 score while maintaining high overall accuracy.

---

# 🔍 Explainability

SHAP was used to explain predictions.

Generated:

- Class-wise SHAP analysis
- Feature importance visualization

Output:

```
shap_per_class.png
```

Important features included:

- Rotational Speed
- Torque
- Tool Wear
- Power_W
- Temp_diff

---

# 📉 Data Drift Monitoring

Evidently AI monitored:

- Current production data
- Stress-test dataset

Generated reports:

- drift_current.html
- drift_stress.html

Detected drift in:

- Rotational Speed
- Torque
- Tool Wear

Recommendation:

Retrain the model whenever sustained feature drift is observed.

---

# 📌 Key Findings

- XGBoost achieved the highest Macro F1 score (0.7481).
- Accuracy alone is misleading because approximately 97% of records belong to the Normal class.
- Tool Wear Failure remained difficult to predict due to only 30 real training samples.
- Drift was detected in the stress dataset, indicating changing operating conditions.
- SHAP identified Tool Wear, Torque, and Power_W as key predictive features.

---

# 💡 Engineering Recommendation

**Condition**

Increase in Tool Wear, Torque, or Power_W with observed feature drift.

**Risked Failure Classes**

- HDF
- PWF
- OSF
- TWF

**Recommended Action**

- Trigger preventive maintenance inspection
- Increase monitoring frequency
- Retrain the model with recent production data

---

# 📦 Generated Artifacts

- ✅ best_model.pkl
- ✅ label_encoder.pkl
- ✅ shap_per_class.png
- ✅ drift_current.html
- ✅ drift_stress.html
- ✅ eda_distributions.png

---

# 🚀 Future Improvements

- Deploy using FastAPI
- Dockerize the application
- CI/CD using GitHub Actions
- DVC for dataset versioning
- Kubernetes deployment
- Real-time Kafka inference pipeline
- Airflow retraining pipeline

---

# 👨‍💻 Author

**Pratik Joshi**

AI | Machine Learning | MLOps | Telecom Network Professional

GitHub:

https://github.com/Champ2588

---

## ⭐ If you found this project useful, consider giving it a Star.
