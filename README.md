# Library Demand Analytics and Borrowing Prediction

## 1. Project Overview

This project focuses on analysing library borrowing patterns and predicting monthly book borrowing demand using Machine Learning regression algorithms.

The objective is to understand borrowing trends, identify patterns in book demand and develop predictive models that can help libraries make better inventory and resource-planning decisions.

## 2. Problem Statement

Libraries handle multiple books and borrowing transactions every month. Understanding which books are frequently borrowed and predicting future demand can help libraries improve book availability and resource management.

This project uses historical borrowing data to analyse monthly demand and predict borrowing counts for individual books.

## 3. Project Objectives

- Analyse historical library borrowing transactions.
- Identify monthly borrowing patterns.
- Perform data cleaning and preprocessing.
- Handle missing values and prepare the dataset for analysis.
- Perform Exploratory Data Analysis (EDA).
- Aggregate individual transactions into monthly book-level borrowing counts.
- Build and compare multiple regression models.
- Evaluate model performance using regression metrics.
- Apply hyperparameter tuning to improve model performance.

## 4. Dataset Description

The dataset contains 2,000 records and 11 columns representing library borrowing transactions.

It includes information related to:
- Book ID
- Member information
- Borrowing date
- Return date
- Borrowing duration
- Other transaction-related attributes

The dataset is transformed into monthly borrowing records for individual books during preprocessing.

## 5. Technologies and Libraries Used

**Programming Language**
- Python

**Environment**
- Jupyter Notebook

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## 6. Data Cleaning and Preprocessing

The following steps were performed:

- Inspected dataset structure and data types.
- Identified missing values.
- Analysed missing values using available features.
- Handled missing member information.
- Calculated missing borrowing durations using date differences wherever possible.
- Converted date columns into appropriate datetime formats.
- Aggregated borrowing transactions by book and month.
- Created missing book-month combinations with zero borrowing counts.
- Sorted records chronologically.
- Applied One-Hot Encoding to Book IDs.
- Converted date information into numerical format.
- Separated input features and target variable.
- Performed chronological train-test splitting to preserve the time sequence.

## 7. Exploratory Data Analysis (EDA)

EDA was performed to understand borrowing behaviour and identify patterns in the dataset.

The analysis includes visualisations and observations related to library borrowing trends and book demand.

## 8. Machine Learning Models

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Lasso Regression
3. Ridge Regression
4. ElasticNet Regression

### Hyperparameter Tuning

Hyperparameter tuning was performed for Lasso Regression using:

- GridSearchCV
- RandomizedSearchCV
- TimeSeriesSplit for chronological cross-validation

## 9. Model Evaluation

The models were evaluated using the following regression metrics:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Additional visualisations were created:

- Actual vs Predicted Plot
- Residual Plot
- Residual Error Distribution
- Model Error Comparison

## 10. Model Performance Results

| Model | R² Score | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 43.84% | 0.7597 | 1.0209 |
| Lasso | -1.96% | 0.9796 | 1.3755 |
| Ridge | 43.26% | 0.7666 | 1.0261 |
| ElasticNet | -1.96% | 0.9796 | 1.3755 |

### Key Observation

Linear Regression achieved the lowest MAE and RMSE and the highest R² score among the four default models evaluated.

Ridge Regression showed comparable performance, while Lasso and ElasticNet produced higher prediction errors.

## 11. Conclusion

This project demonstrates how historical library borrowing data can be cleaned, analysed and transformed into a suitable format for Machine Learning.

Among the four default regression models, Linear Regression performed best on the test dataset.

The project provided practical experience in data preprocessing, exploratory data analysis, regression modelling, hyperparameter tuning and model evaluation.

## 12. Future Scope

- Experiment with additional regression algorithms.
- Evaluate tuned models on unseen test data.
- Explore more advanced time-series forecasting techniques.
- Improve prediction performance through feature engineering.
- Develop an interactive dashboard for library demand analysis.

---

**Project Type:** Machine Learning | Regression | Exploratory Data Analysis