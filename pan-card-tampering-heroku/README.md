# PAN Card Tampering Detection

Flask web application for detecting tampering/differences between ID card images using **OpenCV** and **scikit-image**, configured for deployment on **Heroku**.

![Flask](https://img.shields.io/badge/Flask-Web_App-000000?style=flat-square&logo=flask&logoColor=fff)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=fff)
![Heroku](https://img.shields.io/badge/Heroku-Procfile-430098?style=flat-square&logo=heroku&logoColor=fff)
![Python](https://img.shields.io/badge/Python-3.12.1-3776AB?style=flat-square&logo=python&logoColor=fff)

---

## Overview

This project includes an exploratory notebook (`cin-card-tampering-detection.ipynb`) and a Flask application factory (`app/__init__.py`, `app/routes.py`, `run.py`) that compares uploaded card images against a reference using image processing libraries (`opencv-python`, `imutils`, `Pillow`, `scikit-image`). Deployment files (`Procfile`, `runtime.txt`, `Aptfile`) are included for Heroku.

## Previews

![](.readmeimages/1.png)
![](.readmeimages/2.png)

## Key Contents

| Path | Description |
| :--- | :--- |
| `app/__init__.py` / `app/routes.py` | Flask application factory and HTTP routes |
| `run.py` | WSGI/local server entrypoint (`0.0.0.0:5000`) |
| `config.py` | Application configuration classes |
| `cin-card-tampering-detection.ipynb` | Exploratory computer vision notebook |
| `Procfile` | `web: gunicorn run:app --timeout 60` |
| `Aptfile` / `runtime.txt` | System OpenCV libraries (`libgl1-mesa-glx`, `libglib2.0-0`) and `python-3.12.1` |
| `requirements.txt` | Python dependencies (`Flask`, `imutils`, `opencv-python`, `Pillow`, `scikit-image`, `gunicorn`) |
| `.readmeimages/` | App preview images (`1.png`, `2.png`) |

## How to Run

```bash
pip install -r requirements.txt
python run.py
# Or production WSGI:
gunicorn run:app --timeout 60
```

---

[← Back to End-to-End ML Projects](../README.md)
