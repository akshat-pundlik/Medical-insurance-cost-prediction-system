🏥 Medical Insurance Cost Prediction – Machine Learning Project
📌 Overview
This project predicts medical insurance costs based on personal and lifestyle factors such as age, gender, BMI, smoking status, number of children, and region.
We compare multiple regression models and identify the Random Forest Regression model as the most accurate for this dataset.

🎯 Objective
To create a machine learning model that can accurately estimate medical insurance charges for individuals, assisting insurance providers and individuals in financial planning.

📊 Dataset
The dataset includes:

age – Age of the insured person

sex – Gender (0 = female, 1 = male)

bmi – Body Mass Index

children – Number of children/dependents covered

smoker – Smoking status (0 = non-smoker, 1 = smoker)

region – Region code

charges – Annual medical insurance cost (Target variable)

🚀 Models Tested
Linear Regression

Ridge Regression

Lasso Regression

ElasticNet Regression

Decision Tree Regression

Random Forest Regression ✅ (Best performer)

Gradient Boosting Regression

Support Vector Regression (SVR)

K-Nearest Neighbors Regression (KNN)

📈 Evaluation Results
Model	MSE ↓	MAE ↓	R² ↑
Random Forest Regression	9,640,817.80	1,394.50	0.9387
Decision Tree Regression	13,175,208.52	794.83	0.9163
Gradient Boosting Regression	21,806,623.21	2,405.93	0.8614
Linear Regression	42,928,644.97	4,334.60	0.7272
Ridge Regression	42,964,363.36	4,341.02	0.7270
Lasso Regression	42,931,168.61	4,335.06	0.7272
ElasticNet Regression	102,220,483.20	7,759.24	0.3505
K-Nearest Neighbors Regression	102,500,872.56	6,433.69	0.3487
Support Vector Regression (SVR)	175,673,364.50	8,666.23	-0.1162

🏆 Best Model – Random Forest Regression
Lowest MSE → 9,640,817.80

Highest R² Score → 0.9387

Low MAE → 1,394.50