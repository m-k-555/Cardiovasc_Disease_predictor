# Cardiovasc_Disease_predictor

## 📌 Project Overview
This project utilizes a dataset of 70,000 patient records to predict the presence of cardiovascular disease. The model identifies key biometric risk factors such as hypertension and age.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas (Data Cleaning), Scikit-Learn (ML Modeling), Matplotlib (Visualization)
- **Model:** Random Forest Classifier (~73% Accuracy)

## 📊 Key Insights
- **Primary Predictors:** Systolic Blood Pressure (`ap_hi`) and Age were identified as the most significant features.
- **Data Cleaning:** Handled physiological outliers (BP filtered to 80-200 range) and converted raw age from days to years.

## 🚀 Interactive Feature
The project includes an inference script where users can input their own biometric data (BP, weight, cholesterol, etc.) to receive a real-time risk percentage.
