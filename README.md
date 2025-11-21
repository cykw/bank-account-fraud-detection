# Fraud Detection Study using the NeurIPS 2022 Bank Account Fraud Dataset

This repository contains the full set of notebooks used in a comprehensive study on fraud detection performance, interpretability and fairness. The work examines unsupervised anomaly detection methods, supervised learning with traditional machine learning models and neural networks, as well as variant-specific analyses related to demographic imbalance and temporal drift.

The notebooks provide a complete workflow that includes data processing, model training, evaluation and fairness auditing. This repository is intended to support transparent, reproducible and academically rigorous experimentation.

---

## Repository Structure

| Notebook | Description |
|---------|-------------|
| **unsupervised.ipynb** | Experiments with unsupervised anomaly detection methods including Isolation Forest, PCA reconstruction error, Autoencoders, HBOS and kNN outlier detection. |
| **supervised_traditional_ml.ipynb** | Supervised learning using traditional machine learning models such as logistic regression, random forests, gradient boosting and CatBoost. Includes class imbalance handling and calibration. |
| **supervised_neural_networks.ipynb** | Neural network-based supervised models, including feedforward architectures and model tuning. Includes calibration and performance comparison. |
| **analysis_base.ipynb** | Core evaluation pipeline for discrimination metrics, calibration metrics and fairness analysis. Supports consistent and reproducible assessment across models. |
| **variants.ipynb** | Analysis of Variant I (demographic imbalance) and Variant IV (temporal drift). Includes group-level performance, fairness metrics and temporal generalization tests. |

---

## Key Objectives

- Evaluate unsupervised and supervised fraud detection methods.  
- Measure group-level fairness across demographic, income and employment groups.  
- Study temporal drift and generalization using Variant IV.  
- Interpret model behavior using feature importance and SHAP analyses.  
- Assess calibration reliability and operational readiness.  
- Provide a transparent and reproducible workflow for fraud analytics research.

---

## Dataset

This study uses the **Bank Account Fraud (BAF)** dataset from the **NeurIPS 2022** competition.  
The dataset is publicly available through the competition platform.  
Raw data are **not included** in this repository and must be obtained from the original source.