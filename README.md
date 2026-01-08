Alloy Property Prediction using Machine Learning

This project focuses on predicting alloy properties using machine learning models trained on a synthetic dataset generated with JMatPro.
The motivation is to overcome the lack of large, reliable experimental datasets in materials science and demonstrate how simulation-driven data can be used for accurate and interpretable predictions.

Project Summary

Dataset generated using JMatPro to ensure metallurgical consistency

Inputs: alloy composition + processing temperature

Output: predicted material properties

Framed as a supervised regression problem

Methodology

Generated ~1000 alloy samples using JMatPro

Cleaned and structured the dataset for ML modeling

Trained and compared multiple regression models:

Support Vector Regression (SVR)

Kernel Ridge Regression (KRR)

Gaussian Process Regression (GPR)

XGBoost

Optimized models using Optuna

Evaluated performance using R², RMSE, residual plots, and learning curves

Best models achieved R² > 0.97, indicating strong predictive performance.

Interpretability

To avoid black-box predictions:

Used SHAP to identify influential alloying elements

Used Partial Dependence Plots (PDPs) to study non-linear effects

Verified that model behavior aligns with metallurgical understanding

Why this project matters

Uses physics-consistent simulated data, not random or scraped datasets

Bridges materials engineering and data science

Demonstrates how ML can reduce experimental cost in alloy development

Tools & Libraries

Python, scikit-learn, XGBoost, Optuna, SHAP, Matplotlib, JMatPro
