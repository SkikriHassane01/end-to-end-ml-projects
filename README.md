# End-to-End Machine Learning Projects

![Projects](https://img.shields.io/badge/Projects-7-2563EB?style=flat-square)
![Python](https://img.shields.io/badge/Python-ML_&_DL-3776AB?style=flat-square&logo=python&logoColor=fff)
![Flask](https://img.shields.io/badge/Flask-Web_APIs-000000?style=flat-square&logo=flask&logoColor=fff)
![Streamlit](https://img.shields.io/badge/Streamlit-Apps-FF4B4B?style=flat-square&logo=streamlit&logoColor=fff)
![Cloud](https://img.shields.io/badge/Deploy-AWS_&_Heroku-232F3E?style=flat-square)

A curated collection of **7 end-to-end machine learning and deep learning projects** spanning structured data pipelines, AutoML, CNN image classification, computer vision, Flask/Streamlit web apps, and cloud deployment configs (AWS Elastic Beanstalk, Serverless, Heroku).

[![GitHub](https://img.shields.io/badge/GitHub-SkikriHassane01-181717?style=flat-square&logo=github)](https://github.com/SkikriHassane01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hassane_Skikri-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/hassane-skikri/)

---

## Projects Index

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [Diabetes Detection Pipeline](diabetes-detection-e2e/) | Modular binary classification pipeline with ingestion, validation, versioning, imbalance handling, and tuning. | `Scikit-learn` `XGBoost` `LightGBM` `CatBoost` `MLflow` |
| [Drinking Water Potability (H2O AutoML)](drinking-water-h2o-automl/) | Notebook-based water potability prediction using H2O AutoML. | `H2O AutoML` `Python` `Jupyter` |
| [Handwritten Digit Classifier (CNN + Streamlit)](handwritten-digit-aws/) | Keras CNN trained on 28×28 digit images served via a Streamlit upload app. | `TensorFlow/Keras` `Streamlit` `PIL` |
| [House Price Prediction (Research → Production)](house-price-production-e2e/) | Separates research notebooks from an installable, tested `regression_model` Python package. | `Scikit-learn` `feature-engine` `Pydantic` `Pytest` `Tox` |
| [PAN Card Tampering Detection](pan-card-tampering-heroku/) | Flask image-comparison web app using OpenCV & scikit-image, configured for Heroku. | `Flask` `OpenCV` `scikit-image` `Gunicorn` `Heroku` |
| [Salary Prediction API](salary-prediction-elastic-beanstalk/) | Flask web app and Linear Regression model with AWS Elastic Beanstalk & Serverless configs. | `Flask` `Scikit-learn` `AWS EB` `Serverless` |
| [Student Exam Performance Predictor](student-exam-predictor-e2e/) | End-to-end regression pipeline (`src/`) with trained artifacts and a Flask UI for Heroku. | `Flask` `Scikit-learn` `dill` `Gunicorn` `Heroku` |

---

## Quick Start

```bash
git clone https://github.com/SkikriHassane01/end-to-end-ml-projects.git
cd end-to-end-ml-projects
cd <project-folder>
pip install -r requirements.txt
```

Refer to each project folder's `README.md` for its exact entrypoint (`app.py`, `application.py`, `run.py`, notebooks, or `tox`).

---

## Directory Structure

```text
end-to-end-ml-projects/
├── diabetes-detection-e2e/
├── drinking-water-h2o-automl/
├── handwritten-digit-aws/
├── house-price-production-e2e/
├── pan-card-tampering-heroku/
├── salary-prediction-elastic-beanstalk/
└── student-exam-predictor-e2e/
```

---

<p align="center">
  Maintained by <a href="https://github.com/SkikriHassane01">Hassane Skikri</a> ·
  <a href="https://www.linkedin.com/in/hassane-skikri/">LinkedIn</a>
</p>
