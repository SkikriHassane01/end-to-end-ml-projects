# End-to-End Diabetes Detection Pipeline

Modular binary classification project covering data ingestion, validation, versioning, EDA, feature engineering, imbalance handling, multi-model training, and hyperparameter tuning.

![Python](https://img.shields.io/badge/Python-3.11.7-3776AB?style=flat-square&logo=python&logoColor=fff)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-0194E2?style=flat-square&logo=mlflow&logoColor=fff)
![Boosting](https://img.shields.io/badge/Models-XGB_%7C_LGBM_%7C_CatBoost-16A34A?style=flat-square)

![Diabetes](https://activo.co.za/wp-content/uploads/1-1-1400x788.png)

---

## Overview

This repository organizes a diabetes classification workflow into reusable Python modules under `src/` and exploratory scripts under `analysis/`, backed by three sequential notebooks. It supports multiple classifiers (Logistic Regression, Random Forest, XGBoost, LightGBM, and CatBoost) via a model factory pattern alongside class-imbalance handling and MLflow tracking.

## Key Contents

| Path | Description |
| :--- | :--- |
| `src/data/` | `data_ingestion.py`, `data_processing.py`, `data_validation.py`, `data_versioning.py` |
| `src/features/feature_engineering.py` | Reusable feature engineering utilities |
| `src/models/` | `base_model.py`, `model_factory.py`, Logistic Regression, Random Forest, XGBoost, LightGBM, CatBoost |
| `src/training/` | `Training.py` and `imbalance_handler.py` |
| `src/Optimization/hyperparameter_tuner.py` | Hyperparameter tuning module |
| `src/evaluation/` | `performance_metrics.py` and `performance_visualization.py` |
| `src/utils/logging_config.py` | Logging configuration |
| `analysis/` | Scripts for class imbalance, correlations, distributions, and feature importance |
| `notebooks/` | `1- exploratory-data-analysis.ipynb`, `2- process_data_feature_engineering.ipynb`, `3- baseline-models.ipynb` |
| `data/raw/diabetes_prediction_dataset.zip` | Compressed raw dataset (`data/versions/versions_metadata.json` tracks versions) |
| `requirements.txt` / `runtime.txt` | Python dependencies and target runtime (`python-3.11.7`) |

## How to Run

```bash
pip install -r requirements.txt
# Run exploratory notebooks
jupyter notebook notebooks/
# Or run the training module directly
python -m src.training.Training
```

---

[← Back to End-to-End ML Projects](../README.md)
