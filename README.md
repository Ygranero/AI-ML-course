# Credit Card Customer Churn Prediction
This porject develops a machine learnng and deep learning-based predictive system to identify credit card customers at risk of churn.

## Project Overview
Customer churn prediction is an important business problem in banking and financial services. By identifying customers who are likely to leave, companies can design retention strategies and reduce revenue loss.

The objective of this project is to predict whether a credit card customer is likely to churn based on demographic, behavioral, and account-level variables.

## Dataset
The dataset includes customer information such as:
  - Age, gender, educational level, and income category.
  - Credit limit and revolving balance.
  - Transaction amount and transaction count.
  - Months inactive and number of contacts in the last 12 months.
  - Customer attrition status.

The target variable is:
  - 'Attrition Flag'

## Methodology
The project follows a standard Machine Learning workflow:
  1. Data loading and exploration.
  2. Data cleaning and preprocessing.
  3. Feature encoding and scaling.
  4. Model training.
  5. Model evaluation.
  6. Comparison between Machine Learning and Deep Learning models.

## Models Used
  - Logistig Regression
  - Neural Network using TensorFlow/Keras

## Evaluation Metrics
The models were evaluated using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion matrix

Special attention was given to recall for churned customers, since identifying customers at risk is more important than simply maximizing overall accuracy.

## Key Result
The predictive system was able to identify approcimately 90% of customers at risk of churn, supporting its potential use for customer retention strategies.

## Technologies Used
  - Python
  - pandas
  - NumPy
  - scikit-learn
  - TensorFlow / Keras
  - Matplotlib
  - Seaborn
  - Jupyter Notebook

## Business Value
This project demonstrates how Machine Learning can support customer retention in financial services by helping identify clients who may require proactive engagement.

## Author
Yared Granero
Data Scientist | Applied Data Science for Banking and Finance
