# Employee Attrition Prediction

Machine learning project for predicting employee attrition using the IBM HR Analytics Employee Attrition & Performance dataset.

## About

Employee attrition is an important HR problem because losing employees can increase hiring and training costs. This project uses machine learning to predict whether an employee is likely to leave the organization.

Five models were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

After hyperparameter tuning, SVM was selected as the final model.

## Results

The final SVM model achieved:

- Accuracy: **86.7%**
- Precision: **66.7%**
- Recall: **34.0%**
- F1-score: **45.1%**
- ROC-AUC: **0.811**

## Dataset

The project uses the IBM HR Analytics Employee Attrition & Performance dataset.

- 1,470 employees
- 35 original features
- 80% training data
- 20% testing data

## Explainability

SHAP was used to understand which features have an important effect on the model's predictions.

Some important factors were:

- Monthly Income
- Age
- Total Working Years
- OverTime
- Years at Company

## Streamlit App

The trained model has been deployed using Streamlit.

**Live Demo:**  
https://attrition-predictor-app-dpma5n9ugjudzbh9jkgvyb.streamlit.app/

## Technologies

- Python
- Pandas
- Scikit-learn
- Joblib
- SHAP
- Streamlit

## Project Files

```text
app.py
employee_attrition_model.pkl
scaler.pkl
expected_columns.pkl
requirements.txt

 
