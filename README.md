# Final Artificial Intelligence Project

# 🚖 Optimizing Taxi Services with Predictive Analysis

This project builds an end-to-end machine learning workflow to predict **taxi trip duration** using real trip data.  
It includes data cleaning, preprocessing, feature engineering, model training, evaluation, and saving the pipeline.

---

## 📌 Project Overview

The main steps performed in this project are:

- Performed data cleaning and handled missing values  
- Engineered key features:
  - Pickup hour  
  - Day of week  
  - Trip distance  
- Applied preprocessing using:
  - **StandardScaler** for numerical features  
  - **One-Hot Encoding** for categorical features  
- Trained multiple machine learning models to predict trip duration  
- Evaluated models using **RMSE**, **MAE**, and **R²**  
- Saved the preprocessing pipeline using **joblib**

---

## 📂 Repository Structure

Optimizing-Taxi-Services-with-Predictive-Analysis/
│
├── notebooks/
│ └── final_notebook.ipynb
│
├── models/
│ └── preprocessor.pkl
│
├── reports/
│ ├── Final-Project-Technical-Report.docx
│ ├── Optimizing Taxi Services with Predictive Analysis.pdf
│ └── final_project_presentation.pptx
│
├── requirements.txt
├── README.md
└── .gitignore


> **Note:** `data/` folder is excluded from the repo due to large files.

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Joblib  
- Jupyter Notebook  

---

## ▶️ How to Run the Project

1. Install dependencies:
   ```bash
   pip install -r requirements.txt



📊 Results Summary

Trained model performance metrics (update once finalized):

RMSE: value

MAE: value

R² Score: value

The preprocessing pipeline is saved in the models/ folder.

🚀 Future Improvements

Add hyperparameter tuning

Integrate weather/traffic datasets

Deploy using Streamlit or Flask

Automate pipeline for continuous updates