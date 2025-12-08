# Final Artificial Intelligence Project

This repository contains my Artificial Intelligence final project.


📝 Taxi Trip Duration Prediction

This project builds a complete machine learning workflow to predict taxi trip duration using real trip data.
The notebook includes data cleaning, preprocessing, feature engineering, model training, evaluation, and saving the pipeline for future use.

📌 Project Overview

Performed data cleaning to remove missing values and incorrect entries

Engineered important features such as:

Pickup hour

Day of week

Trip distance

Applied preprocessing steps using:

StandardScaler for numerical features

One-Hot Encoding for categorical features

Trained machine learning models to predict trip duration

Evaluated models using RMSE, MAE, and R²

Saved the fitted preprocessing pipeline using joblib

📂 Repository Structure
├── notebooks/
│   └── final_notebook.ipynb
├── models/
│   └── preprocessor.pkl
│   └── model.pkl
├── data/ (not included in repo)
├── requirements.txt
└── README.md

🛠️ Technologies Used

Python

Pandas

NumPy

Scikit-learn

XGBoost (optional)

Matplotlib / Seaborn

Joblib

Jupyter Notebook

▶️ How to Run the Notebook

Install dependencies:

pip install -r requirements.txt


Open the notebook:

jupyter notebook notebooks/final_notebook.ipynb


Run all cells to reproduce the full workflow.

📊 Results Summary

Update this section with your values:

RMSE: ______

MAE: ______

R² Score: ______

Preprocessor and model are saved in the models/ folder.

🚀 Future Improvements

Hyperparameter tuning

Add additional features (weather, traffic, Holidays)

Build a prediction web app (Streamlit/Flask)

Automate the entire pipeline