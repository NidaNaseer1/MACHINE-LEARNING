# Email Spam Detection using Machine Learning

## Project Overview
This project uses Machine Learning to classify emails as Spam or Not Spam based on their text content.

The main objective is to identify unwanted spam emails using text classification techniques.

## Dataset Information
- Total Records: 3,000
- Total Columns: 2
- Email: Contains email text
- Label: Target variable
  - 0 – Not Spam
  - 1 – Spam

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding
- Displayed the first and last records.
- Checked dataset shape and column names.
- Checked data types and statistical information.

### 2. Data Cleaning
- Checked missing values.
- Removed rows with missing email values.
- Checked and removed duplicate records.
- Verified the cleaned dataset.

### 3. Exploratory Data Analysis (EDA)
Performed EDA using Matplotlib:
- Spam vs Not Spam distribution.
- Email length distribution.
- Word count distribution.
- Average email length by category.

### 4. Machine Learning

**Algorithm:** Logistic Regression

Steps:
- Separated input and target variables.
- Split the dataset into training and testing sets (80:20).
- Converted email text into numerical features using CountVectorizer.
- Trained the Logistic Regression model.
- Predicted spam and not spam emails.

### 5. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training and Testing Score

## Project Structure

```text
Email-Spam-Detection/
│
├── spam_or_not_spam.csv
├── Email_Spam_Detection.ipynb
└── README.md
```

## Conclusion
This project demonstrates how Machine Learning can be used to classify emails into Spam and Not Spam categories using text preprocessing, CountVectorizer and Logistic Regression.

## Author
Nida Nasir

Aspiring Data Analyst
