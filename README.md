
# Loan Risk Assessment System

A machine learning-based application that predicts loan approval by analyzing applicants' financial details, credit history, and risk factors.

## Features
- Loan Risk Assessment and Prediction
- Interactive Dashboard
- Machine Learning Model Analysis
- Model Performance Visualization
- SHAP-based Feature Importance Analysis

## Technologies Used
- Python
- Streamlit
- Pandas & NumPy
- Scikit-learn
- XGBoost
- Matplotlib & Seaborn
- SHAP

## Machine Learning Models
- Logistic Regression
- Random Forest
- XGBoost

## Project Structure
```text
Loan-Risk-Assessment-System/
├── app.py              # Streamlit entry point
├── views/              # Page modules (Home, Dashboard, Risk Assessment, ...)
├── assets/  data/  docs/  models/  results/  scripts/  utils/
├── requirements.txt
└── README.md
```

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy (Streamlit Community Cloud)

1. Push this folder to a GitHub repository (the folder contents should be the repo root).
2. Go to https://share.streamlit.io and click **Create app**.
3. Select the repo and branch, and set **Main file path** to `app.py`.
4. In **Advanced settings** choose Python **3.13**, then click **Deploy**.

> The models were trained with scikit-learn 1.9.1, which is pinned in `requirements.txt`. Do not change it unless you retrain the models with `scripts/train_models.py`.

## Project Objective

The main objective of this project is to simplify loan risk evaluation using machine learning techniques and provide better insights for loan assessment.

## Author

**Hasini Kesapragada**

GitHub: https://github.com/Hasini2k07



## Deploy on Render

1. Push this folder to GitHub (contents at the repo root).
2. In Render choose **New > Blueprint** (uses `render.yaml`), or **New > Web Service** with:
   - Build command: `pip install -r requirements.txt`
   - Start command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0 --server.headless true`
   - Environment variable: `PYTHON_VERSION=3.13.5`
3. Deploy. The free plan has 512 MB RAM; use the Starter plan if the app runs out of memory.

> Vercel cannot host Streamlit apps (it only runs short-lived serverless functions, not a persistent websocket server). Use Render, Streamlit Community Cloud, or Hugging Face Spaces for the app itself.
