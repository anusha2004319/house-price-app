# 🏠 House Price Prediction App

A machine learning web application that predicts residential property prices based on key housing features using the King County House Sales dataset.

🔗 **Live Demo:** [House Price Prediction App](https://anusha2004319-house-price-app-app-2yzolh.streamlit.app/)

## 📌 Overview
This project uses regression modeling to estimate house prices from 16 property attributes—including living area, lot size, bedrooms, bathrooms, waterfront status, build grade, location coordinates, and house age—and serves real-time predictions through an interactive Streamlit interface.

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-learn, XGBoost, NumPy, Pandas
* **Web Framework:** Streamlit
* **Deployment:** Streamlit Community Cloud

## 📂 Repository Structure
```text
├── app.py                        # Streamlit web application
├── house_price_model.pkl         # Trained regression model
├── kc_house_data.csv             # King County House Sales dataset
├── scikit-learn-project.ipynb    # Data preprocessing, EDA, and model training
├── requirements.txt              # Project dependencies
└── README.md
