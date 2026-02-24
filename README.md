# 📊 Predictive Modeling Pipeline in R

## Overview
This project presents a complete end-to-end machine learning pipeline built using R, developed as part of my academic coursework. The objective was to explore a high-dimensional dataset, apply appropriate preprocessing techniques, and build a predictive model capable of generalizing well to unseen data.

The project demonstrates strong understanding of data analysis, feature engineering, and model evaluation techniques.

---

## Dataset Description
- Total observations: 7,403 :contentReference[oaicite:0]{index=0}  
- Total features: 390 (including 385 feature variables) :contentReference[oaicite:1]{index=1}  
- Target variable: `Class`  
- Additional grouped structure: `Info_group` used for splitting  

The dataset presented challenges such as:
- High dimensionality  
- Class imbalance  
- Grouped observations  
- Feature scale variation  

---

## Exploratory Data Analysis (EDA)
Key insights from EDA:
- Large variation in feature scales → required standardization :contentReference[oaicite:2]{index=2}  
- Presence of missing values → handled using imputation  
- Outliers (~3%) → treated using winsorization :contentReference[oaicite:3]{index=3}  
- Moderate class imbalance → addressed using SMOTE :contentReference[oaicite:4]{index=4}  
- Grouped data structure → required group-aware splitting  

---

## Data Preprocessing
The following preprocessing steps were applied:
- Group-aware train-test split (to prevent data leakage) :contentReference[oaicite:5]{index=5}  
- Missing value imputation (median-based)  
- Feature scaling (standardization)  
- Dimensionality reduction using PCA  
- Class imbalance handling using SMOTE  

---

## Model Development
A full machine learning pipeline was built using:
- `tidymodels`
- `recipes`
- `parsnip`

The pipeline includes:
- Data preprocessing
- Feature transformation
- Model training
- Cross-validation

---

## Model Performance
Test set results:
- **F1 Score:** 0.7606 :contentReference[oaicite:6]{index=6}  
- **Accuracy:** 0.6834 :contentReference[oaicite:7]{index=7}  

Additional evaluation:
- ROC Curve analysis showed good discriminative ability :contentReference[oaicite:8]{index=8}  
- Model generalised well with minimal overfitting :contentReference[oaicite:9]{index=9}  

---

## Model Deployment
- Generated predictions on unseen holdout dataset (3177 observations) :contentReference[oaicite:10]{index=10}  
- Created output file (`mypreds.rds`) for submission  
- Pipeline successfully handled new data without errors  

---

## Technologies Used
- R
- tidyverse
- tidymodels
- recipes
- ranger / xgboost / kknn

---

## Key Learnings
- Handling high-dimensional datasets effectively  
- Building robust ML pipelines  
- Preventing data leakage using group-based splitting  
- Managing class imbalance  
- Evaluating models using multiple metrics  

---

## Conclusion
This project demonstrates my ability to design and implement a complete machine learning workflow, from data exploration to deployment, while addressing real-world challenges such as imbalance, high dimensionality, and grouped data structures.

---

## Author
**Yash Ghorpade**
