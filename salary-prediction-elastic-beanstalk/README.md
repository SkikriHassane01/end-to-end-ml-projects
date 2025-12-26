# Salary Prediction Flask API (AWS Elastic Beanstalk)

Flask web application serving a pickled **Scikit-learn** salary prediction model trained on `hiring.csv`, packaged with **AWS Elastic Beanstalk** (`.ebextensions/`) and **Serverless Framework** (`serverless.yml`) configurations.

![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?style=flat-square&logo=flask&logoColor=fff)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.5.2-F7931E?style=flat-square&logo=scikitlearn&logoColor=fff)
![AWS](https://img.shields.io/badge/AWS-Elastic_Beanstalk-232F3E?style=flat-square&logo=amazonaws&logoColor=fff)

![Homepage](http://www.thepythonblog.com/wp-content/uploads/2019/02/Homepage.png)
![Result](http://www.thepythonblog.com/wp-content/uploads/2019/02/Result.png)

---

## Overview

A compact production-deployment demo showing how to train a regression model on `hiring.csv`, serialize it to `model.pkl`, and expose predictions through a Flask HTML interface (`application.py` + `templates/index.html`) as well as a client request script (`request.py`).

## Key Contents

| Path | Description |
| :--- | :--- |
| `hiring.csv` | Small training dataset (experience, test score, interview score, salary) |
| `model.py` | Data prep, model training, and `model.pkl` serialization |
| `model.pkl` | Saved trained regression model |
| `application.py` | Flask application (`/` form UI and `/predict` POST endpoint) |
| `request.py` | Sample client POST request script |
| `templates/index.html` | HTML form template |
| `.ebextensions/my-config.config` | AWS Elastic Beanstalk configuration |
| `serverless.yml` / `package.json` | Serverless Framework WSGI deployment config (`python3.11`) |
| `requirements.txt` | Pinned Python dependencies |

## How to Run

```bash
pip install -r requirements.txt
# Optional: retrain and regenerate model.pkl
python model.py
# Start Flask server
python application.py
```

---

[← Back to End-to-End ML Projects](../README.md)
