# Employee Attrition Analysis and Prediction

## Project Overview
This project analyses employee attrition data and builds machine learning models to predict whether an employee may leave the company.

## Dataset
- Dataset: IBM HR Analytics Employee Attrition dataset
- Original file: `WA_Fn-UseC_-HR-Employee-Attrition.csv`
- Records: 1,470 employees
- Original columns: 35
- Target column: `Attrition` (Yes/No)

## Work Completed

### 1. Data Loading and Understanding
- Loaded the employee attrition dataset using Pandas.
- Checked the first and last records, dataset shape, column names and data types.
- Reviewed descriptive statistics.
- Checked missing values and duplicate records.
- Examined the distribution of the Attrition target column.

### 2. Data Cleaning and Preprocessing
- Removed the unnecessary columns `EmployeeCount`, `Over18`, `StandardHours` and `EmployeeNumber`.
- Checked data types and the cleaned dataset.
- Prepared categorical data for machine learning using one-hot encoding.
- Scaled the features using `StandardScaler`.

### 3. SQL Analysis
- Created an SQLite database and loaded the employee dataset into an `employees` table.
- Wrote and executed SQL queries to find:
  - Total number of employees.
  - Employee count by department.
  - Average monthly income by department.
  - Second-highest distinct monthly income.
  - Top five employees by monthly income.
  - Department-wise attrition percentage.
  - Number of employees working overtime.
  - Average working experience by job role.
  - Department with the highest attrition rate.
  - Employees whose last promotion was three or more years ago.

### 4. Exploratory Data Analysis (EDA)
Created visualisations to examine:
- Attrition distribution.
- Department-wise attrition.
- Salary distribution.
- Correlation between numerical features.
- Age-wise attrition.
- Salary versus attrition.
- Overtime versus attrition.
- Job satisfaction versus attrition.
- Work-life balance versus attrition.
- Working experience versus attrition.

### 5. Statistical Analysis and Feature Engineering
- Calculated mean, median, mode, standard deviation and variance.
- Calculated quartiles and interquartile range (IQR) for monthly income.
- Examined correlations with attrition.
- Created these additional features:
  - `SalaryBand`
  - `ExperienceCategory`
  - `PromotionGap`

### 6. Machine Learning
- Separated the data into input features (`X`) and target (`y`).
- Split the data into training and testing sets using an 80:20 split and stratification.
- Trained two classification models:
  - Logistic Regression
  - Decision Tree Classifier

### 7. Model Evaluation
Evaluated both models using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC-AUC score
- ROC curve

### 8. Employee Attrition Prediction
- Used the trained Logistic Regression model to predict attrition for a new employee.
- Displayed the predicted outcome and attrition probability.
- Added business recommendations related to salary growth, overtime, job satisfaction, work-life balance, promotions and employee feedback.
- Added a note about possible bias and the need to use predictions as decision-support information.

## Files in This Project
- `Employee_Attrition_Analysis.ipynb` — notebook containing the Python analysis, SQL queries, visualisations and machine learning work.
- `WA_Fn-UseC_-HR-Employee-Attrition.csv` — original dataset.
- `cleaned_employee_attrition.csv` — cleaned dataset.
- `employee_attrition_dataBase` — SQLite database created for SQL analysis.
- `employee_attrition_model.pkl` — saved Logistic Regression model.
- `employee_attrition_scaler.pkl` — saved feature scaler.
- `README.md` — project documentation.

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite / sqlite3
- Scikit-learn
- Joblib

## Note
The notebook contains the project workflow and results. The charts are displayed in the notebook; separate PNG chart files are not included in this folder.

Employee attrition predictions are estimates based on historical data. They should support further review and should not be used as the only basis for employment decisions.
