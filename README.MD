# Medical Insurance Cost Prediction

## Project Overview
This project focuses on predicting individual medical insurance charges using Machine Learning regression techniques. The model uses demographic and lifestyle-related information to estimate insurance costs.

## Problem Statement
The objective is to build a predictive model that estimates medical insurance charges based on features such as age, sex, BMI, number of children, smoking status, and region.

## Dataset
The dataset contains information about medical insurance beneficiaries, including:
- Age
- Sex
- BMI (Body Mass Index)
- Number of Children
- Smoking Status
- Region
- Insurance Charges (Target Variable)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Model Building
6. Model Comparison
7. Hyperparameter Tuning using GridSearchCV
8. Model Evaluation
9. Residual Analysis
10. Feature Importance Analysis

## Machine Learning Models
Multiple regression algorithms were evaluated. Gradient Boosting was selected as the final model based on its performance.

## Final Model Performance

| Evaluation Metric | Value |
|---|---:|
| Test MAE | 2451.51 |
| Test RMSE | 4349.46 |
| Test R² Score | 0.8781 |
| Cross-Validation RMSE | 4588.23 |

The final model achieved an R² score of 0.8781, indicating that it explains approximately 87.81% of the variation in insurance charges on the test dataset.

## Key Findings
- Smoking status is the most influential feature in predicting insurance charges.
- BMI and age are also important predictors.
- Gradient Boosting provided strong predictive performance.
- Residual analysis was performed to examine prediction errors.

## How to Run the Project
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

## Conclusion
This project demonstrates the use of Machine Learning regression techniques to predict medical insurance charges. Gradient Boosting was selected as the final model after model comparison and hyperparameter tuning.

## Future Scope
- Evaluate additional regression algorithms.
- Incorporate more medical and lifestyle-related features.
- Validate the model using a larger dataset.
- Develop a user-friendly web application for predictions.
