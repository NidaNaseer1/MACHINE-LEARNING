# 🏠 Real Estate Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on analyzing real estate data and predicting house prices using Machine Learning techniques.

The project involves data cleaning, Exploratory Data Analysis (EDA), data visualization, and building a Linear Regression model using Python.

## 🎯 Project Objectives

- Understand and analyze real estate data.
- Perform data cleaning and preprocessing.
- Explore data patterns using Matplotlib.
- Identify relationships between different features and house prices.
- Build a Machine Learning model for house price prediction.
- Evaluate model performance using regression metrics.

## 📂 Dataset Information

- **Dataset:** Real Estate Valuation Data Set
- **Total Records:** 414
- **Original Columns:** 8
- **Columns after removing unnecessary column:** 7

### Dataset Features

| Column | Description |
|---|---|
| X1 transaction date | Transaction date |
| X2 house age | Age of the house |
| X3 distance to the nearest MRT station | Distance to nearest MRT station |
| X4 number of convenience stores | Number of nearby convenience stores |
| X5 latitude | Geographical latitude |
| X6 longitude | Geographical longitude |
| Y house price of unit area | Target variable |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 🧹 Data Cleaning and Preprocessing

The following data cleaning steps were performed:

1. Checked dataset structure and information.
2. Checked missing values.
3. Checked duplicate records.
4. Removed the unnecessary serial number column (`No`).
5. Verified data types.
6. Reviewed statistical summaries.

**Data Quality:** No missing values or duplicate records were found in the dataset.

## 📊 Exploratory Data Analysis (EDA)

Matplotlib was used to visualize and understand the dataset.

Visualizations include:

- Histogram – House Price Distribution
- Scatter Plot – House Age vs House Price
- Scatter Plot – Distance to MRT vs House Price
- Scatter Plot – Convenience Stores vs House Price
- Correlation Heatmap – Relationship between numerical features

## 🤖 Machine Learning

**Algorithm:** Linear Regression

### Model Development Steps

1. Selected independent and dependent variables.
2. Split the dataset into training and testing sets (80:20).
3. Applied StandardScaler for feature scaling.
4. Trained the Linear Regression model.
5. Predicted house prices using testing data.

### Feature Scaling

StandardScaler was used to standardize the features.

- `fit_transform()` was applied to training data.
- `transform()` was applied to testing data.

This approach helps prevent data leakage.

## 📈 Model Evaluation

The model performance is evaluated using the following metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

Training and testing scores are also compared to understand model performance.

## 📁 Project Structure

```text
Real-Estate-Price-Prediction/
│
├── Real estate.ipynb
├── Real estate.csv
└── README.md
```

## 💡 Key Learnings

- Data cleaning and preprocessing using Pandas.
- Exploratory Data Analysis using Matplotlib.
- Understanding correlations and feature relationships.
- Feature scaling using StandardScaler.
- Building a Linear Regression model.
- Evaluating Machine Learning model performance.

## 👩‍💻 Author

**Nida Naseer**

Aspiring Data Analyst

Skills: Python | SQL | Excel | Power BI | Tableau | Machine Learning
