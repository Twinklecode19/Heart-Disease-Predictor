# Heart Disease Prediction System

A Machine Learning-based application that predicts the likelihood of heart disease using patient health parameters.

## Project Overview
Developed an end-to-end Machine Learning project using Python to analyze patient health data, train classification models, and provide predictions through an interactive Streamlit application.

## Key Features
- Exploratory Data Analysis and data visualization.
- Data cleaning and preprocessing.
- Categorical encoding and feature scaling.
- Training and comparison of classification algorithms.
- Model evaluation using accuracy and confusion matrices.
- Interactive prediction interface using Streamlit.

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Streamlit
- Jupyter Notebook

## Machine Learning Models

| Model | Accuracy |
|---|---:|
| Logistic Regression | 85.87% |
| Decision Tree | 79.89% |
| Random Forest | 86.41% |

**Best recorded model:** Random Forest Classifier (86.41%).

## Project Structure
```text
Heart-Disease-Predictor/
├── ML_proj2.ipynb
├── app.py
├── heart.csv
├── heart_model.pkl
├── columns.pkl
├── requirements.txt
└── README.md
```

## Run Locally

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn streamlit
```

Run the application:

```bash
streamlit run app.py
```

## Disclaimer
This project is developed for educational purposes only. Its predictions are not a substitute for professional medical advice or diagnosis.

## Author
**Twinkle Patel**  
M.Sc. Data Science
