# Financial Risk & Loan Default Analysis

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) and Machine Learning to analyze loan applicant data and predict loan repayment status.

The main objective is to identify patterns related to loan defaults and build a classification model using Logistic Regression.

## Dataset Description
- Dataset: `loan_train.csv`
- Total Records: 27,003
- Original Features: 47
- Target Column: `loan_status`

**Target Variable:**
- 0 – Fully Paid
- 1 – Charged Off (Default)

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Cleaning
- Checked missing values.
- Handled missing values.
- Checked duplicate records.
- Converted columns into appropriate data types.
- Removed columns with excessive missing values.

### 2. Exploratory Data Analysis (EDA)
- Loan Status Analysis
- Loan Amount Analysis
- Annual Income Analysis
- Interest Rate Analysis
- Loan Grade Analysis
- Loan Purpose Analysis
- Data Visualization

### 3. Machine Learning

**Algorithm:** Logistic Regression

Steps:
1. Feature Selection
2. Train-Test Split (80:20)
3. Numerical Feature Standardization
4. Categorical Feature Encoding
5. Model Training
6. Prediction
7. Model Evaluation

### 4. Model Evaluation

| Metric | Result |
|---|---:|
| Accuracy | 65.30% |
| Precision (Default) | 23.8% |
| Recall (Default) | 61.6% |
| F1-Score (Default) | 34.3% |

### 5. Key Findings
- The dataset contains more Fully Paid loans than Charged Off loans.
- The target classes are imbalanced.
- Logistic Regression identified 490 out of 795 actual default cases.
- The model requires further improvement in precision and overall performance.

## Conclusion
This project helped me understand the complete Data Analytics and beginner-level Machine Learning workflow, from data cleaning and exploratory analysis to model building and evaluation.

**Note:** This project is for educational and analytical purposes only. It is not intended for real-world loan approval decisions.

## Author
Data Analytics Project – Financial Risk & Loan Default Analysis
