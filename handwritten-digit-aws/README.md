# Handwritten Digit Classification (CNN + Streamlit)

Convolutional Neural Network (CNN) trained for handwritten digit recognition and served through an interactive **Streamlit** image-upload app.

![TensorFlow](https://img.shields.io/badge/Keras-3.5.0-D00000?style=flat-square&logo=keras&logoColor=fff)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=flat-square&logo=streamlit&logoColor=fff)
![Dataset](https://img.shields.io/badge/Kaggle-Digit_Recognizer-20BEFF?style=flat-square&logo=kaggle&logoColor=fff)

![Digit classification preview](image.png)

---

## Overview

Trained on the [Kaggle Digit Recognizer](https://www.kaggle.com/competitions/digit-recognizer) dataset of 28×28 grayscale handwritten digits (`0–9`), this project ships both the training notebook and the saved Keras model (`best_model.keras`). The Streamlit app (`app.py`) converts uploaded images to inverted 28×28 normalized grayscale tensors and runs live inference.

## Key Contents

| Path | Description |
| :--- | :--- |
| `image-digit-classification-using-cnn-0-993-score.ipynb` | CNN training and evaluation notebook |
| `best_model.keras` | Saved Keras CNN model weights and architecture |
| `app.py` | Streamlit web application for digit image upload and prediction |
| `image.png` | Project visual preview |
| `requirements.txt` | Pinned Python dependencies |

## How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

[← Back to End-to-End ML Projects](../README.md)
