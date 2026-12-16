# Cost-Effective Early Detection of Chronic Kidney Disease Using Explainable AI (XAI)

## Overview
This project presents a mathematically validated, cost-effective, and interpretable machine learning framework for early Chronic Kidney Disease (CKD) detection using the UCI clinical dataset (400 patients, 24 features). It addresses extensive missing data (>30% in key variables) and reduces laboratory testing requirements by **70.8%**.

## Methodology
- **Missing Data Imputation:** Multivariate Imputation by Chained Equations (MICE)
- **Cost-Effective Feature Selection:** Recursive Feature Elimination (RFE) reducing 24 tests to 7 essential biomarkers (`sg`, `al`, `bgr`, `sc`, `hemo`, `pcv`, `rbcc`)
- **Statistical Validation:** Non-parametric Mann-Whitney U hypothesis testing (all p < 10⁻¹⁴)
- **Explainability:** SHapley Additive exPlanations (SHAP)

## Key Results (7-Biomarker Random Forest Model)
- **Accuracy:** 98.75%
- **Clinical Sensitivity (Recall):** 98.00% (49/50 CKD cases detected)
- **Specificity:** 100.00% (30/30 healthy controls identified)
- **ROC-AUC Score:** 1.0000

## Visualizations
![ROC Curve and Confusion Matrix](ckd_roc_cm.png)
![SHAP Summary Plot](ckd_shap_summary.png)
