# Telecom Churn Prediction Project 📡

## 1. What is this project?
This project uses **Artificial Intelligence** to predict which customers are likely to leave a Telecom company. This helps the company give special offers to those customers to keep them.

## 2. How to use it
1. Open the `notebooks/` folder.
2. Run the `Telecom_Churn_Project1.ipynb` file in Jupyter.
3. The AI model will be saved in the `models/` folder.

## 3. What I did (The Steps)
* **Data Cleaning**: Fixed the `TotalCharges` column and removed the `customerID`.
* **EDA**: Found that people with **Month-to-Month contracts** leave the most.
* **Preprocessing**: Turned text into numbers using **Label Encoding**.
* **AI Training**: Used **Random Forest** and **SMOTE** to handle the data imbalance.

## 4. My Results
The final model is able to identify high-risk customers with **high accuracy**, making it a valuable tool for business retention.