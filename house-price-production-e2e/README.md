# House Price Prediction: Research to Production

End-to-end regression project demonstrating the separation between an exploratory **Research Environment** and a packaged, tested **Production Environment** using the [Kaggle House Prices dataset](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data).

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.1.3-F7931E?style=flat-square&logo=scikitlearn&logoColor=fff)
![Pydantic](https://img.shields.io/badge/Pydantic-Config_Validation-E92063?style=flat-square)
![Pytest](https://img.shields.io/badge/Pytest-Tests-0A9EDC?style=flat-square&logo=pytest&logoColor=fff)

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*3Psu7nDr2LvhWH4R6-Tqeg.jpeg)

---

## Overview

The repository is split into two environments:
1. **`Research_Environment/`** — Five sequential notebooks covering data analysis, feature selection, model training, feature engineering pipeline, and final pipeline assembly.
2. **`Production_Environment/`** — An installable `regression_model` Python package with YAML/Pydantic config validation, `feature-engine` preprocessing, saved model artifact, unit tests, `mypy.ini`, and `tox.ini`.

### Architecture Diagrams
![Research to Production Workflow](Diagram/research_to_production.jpeg)
![Data Analysis Step](Diagram/DataAnalysisStep.png)

## Key Contents

| Path | Description |
| :--- | :--- |
| `Research_Environment/01. Data Analysis.ipynb` – `05. finalPipeline.ipynb` | Sequential EDA, feature selection, training, and pipeline notebooks |
| `Research_Environment/reseach_requirements.txt` | Research notebook dependencies |
| `Production_Environment/regression_model/` | Packaged pipeline (`pipeline.py`, `train_pipeline.py`, `predict.py`, `config.yml`, `processing/`, `trained_models/`) |
| `Production_Environment/tests/` | `conftest.py`, `test_features.py`, `test_prediction.py` |
| `Production_Environment/requirements/` | `requirements.txt`, `test_requirements.txt`, `typing_requirements.txt` |
| `Production_Environment/pyproject.toml`, `setup.py`, `tox.ini`, `mypy.ini` | Packaging, typing, and test automation configs |
| `Diagram/` | Workflow diagrams (`DataAnalysisStep.png`, `research_to_production.jpeg`) |

## How to Run

### Research Notebooks
```bash
cd Research_Environment
pip install -r reseach_requirements.txt
jupyter notebook
```

### Production Package & Tests
```bash
cd Production_Environment
pip install -r requirements/requirements.txt -r requirements/test_requirements.txt
pytest tests/
# Or run via tox
tox
```

---

[← Back to End-to-End ML Projects](../README.md)
