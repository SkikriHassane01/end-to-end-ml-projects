# Student Exam Performance Predictor

End-to-end regression project predicting students' mathematics scores from demographic factors and other exam scores, structured with modular `src/` pipelines, saved artifacts, and a **Flask** web app ready for **Heroku**.

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=flat-square)](https://studentexamperfermance-f13e691190e1.herokuapp.com/)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?style=flat-square&logo=flask&logoColor=fff)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Pipeline-F7931E?style=flat-square&logo=scikitlearn&logoColor=fff)
![Heroku](https://img.shields.io/badge/Heroku-Procfile-430098?style=flat-square&logo=heroku&logoColor=fff)

![Application Screenshot](https://github.com/user-attachments/assets/c48c1704-be77-4d58-9658-1cabc9a114f3)

---

## Overview

Built around `data/stud.csv`, this project separates experimentation notebooks (`notebook/`) from production ingestion, transformation, training, and prediction modules (`src/`). The trained preprocessor and model are stored in `artifacts/` and served via `app.py` with a custom HTML/CSS form (`templates/home.html`, `static/style.css`).

## Key Contents

| Path | Description |
| :--- | :--- |
| `app.py` / `config.py` | Flask application and environment configs |
| `src/components/` | `data_ingestion.py`, `data_transformation.py`, `model_trainer.py` |
| `src/pipeline/` | `train_pipeline.py` and `predict_pipeline.py` |
| `src/exception.py`, `logger.py`, `utils.py` | Shared error handling, logging, and serialization helpers |
| `artifacts/` | Saved `model.pkl` and `proprocessor.pkl` artifacts |
| `notebook/` | `1 . EDA STUDENT PERFORMANCE .ipynb`, `2. MODEL TRAINING.ipynb` |
| `data/stud.csv` | Student performance dataset |
| `templates/home.html` / `static/style.css` | Web UI template and stylesheet |
| `Procfile`, `.slugignore`, `setup.py`, `requirements.txt` | Packaging and Heroku deployment files (`web: gunicorn app:app`) |
| `Note.md` | Project implementation notes |

## How to Run

```bash
pip install -r requirements.txt
python app.py
# Or production WSGI:
gunicorn app:app
```

---

[← Back to End-to-End ML Projects](../README.md)
