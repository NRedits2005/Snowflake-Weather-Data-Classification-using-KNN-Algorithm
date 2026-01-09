
# 🌦️ Weather Dataset Classification using KNN (Snowflake Integration)

## 📌 Project Overview
This project focuses on classifying weather conditions using the K-Nearest Neighbors (KNN) machine learning algorithm. Weather data is collected directly from a Snowflake cloud data warehouse, preprocessed, and used to train a classification model. The project demonstrates an end-to-end cloud-to-ML pipeline.

## 🧠 Objectives
- Collect weather data from Snowflake DB
- Preprocess and clean the dataset
- Train a KNN classification model
- Evaluate model performance using accuracy metrics

## 📂 Dataset Description
The dataset contains historical weather records with the following features:
- Temperature
- Humidity
- Wind Speed
- Atmospheric Pressure
- Rainfall
- Weather Condition (Target Label)

## 🔌 Data Collection
Data is fetched from Snowflake using SQL queries and loaded into Pandas DataFrames via the Snowflake Python Connector.

## ⚙️ Data Preprocessing
- Handling missing values
- Label encoding
- Feature scaling
- Train-test split

## 🤖 Machine Learning Model
- Algorithm: K-Nearest Neighbors (KNN)
- Distance Metric: Euclidean
- Library: scikit-learn

## 📊 Model Evaluation
- Accuracy Score
- Confusion Matrix
- Classification Report

## 🛠️ Tech Stack
- Snowflake
- Python
- Pandas, NumPy
- scikit-learn
- Matplotlib

## 🚀 How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Fetch data from Snowflake
3. Train and evaluate the KNN model

## 📈 Results
The model achieves high accuracy in classifying weather conditions and demonstrates seamless integration between cloud data storage and machine learning workflows.

## 🔮 Future Scope
- Real-time data ingestion
- Model comparison with other classifiers
- Web app deployment using Streamlit

## 👨‍💻 Author
Naveen Raj
