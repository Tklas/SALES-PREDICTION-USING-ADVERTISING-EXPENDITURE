# Sales Prediction Using Advertising Expenditure

# A Machine Learning Project Using Simple and Multiple Linear Regression

## Presented to: Vephla University
## Date: 11th November, 2026

# Project Overview

Sales prediction is an important aspect of business decision-making. Understanding how advertising investments influence sales can help businesses make informed decisions about marketing budgets, resource allocation and overall business strategy.

This project applies machine learning techniques to predict product sales based on advertising expenditure across three marketing channels: TV, Radio and Newspaper.

Two regression models were developed and evaluated:

Simple Linear Regression

Multiple Linear Regression

The project compares the predictive performance of both models to determine which approach provides more accurate sales predictions using the available dataset.

# Business Problem

Businesses invest in different advertising channels but may not always understand how those investments relate to their sales performance.

## This project addresses the following business question:

Can advertising expenditure be used to predict product sales, and which advertising channels provide the most useful predictive information?

# Project Objectives

The main objectives of this project were to:

Explore and understand the advertising dataset.

Examine relationships between advertising expenditure and sales.

Develop a Simple Linear Regression model using TV advertising expenditure.

Develop a Multiple Linear Regression model using TV, Radio and Newspaper advertising expenditure.

Evaluate both models using appropriate regression metrics.

Compare model performance and identify the better-performing model.

# Dataset Description

The dataset was obtained from Kaggle's Advertising Dataset.

It contains 200 observations and four numerical variables.

Variable

Description

TV

Advertising expenditure on television

Radio

Advertising expenditure on radio

Newspaper

Advertising expenditure on newspaper

Sales

Product sales (target variable)

The advertising expenditure values are measured in thousands of dollars, while Sales represents thousands of units.

# Tools and Technologies

The following tools and Python libraries were used:

Python – Programming language.

Jupyter Notebook – Development environment.

Pandas – Data manipulation and analysis.

NumPy – Numerical computations.

Matplotlib – Data visualisation.

Seaborn – Statistical visualisation.

Scikit-learn – Machine learning model development and evaluation.

# Data Cleaning and Exploratory Data Analysis (EDA)

Exploratory Data Analysis was conducted to understand the dataset and identify relevant patterns before model development.

The activities performed included:

Inspecting the dataset using head(), info() and describe().

Checking for missing values.

Checking for duplicate records.

Examining variable distributions through visualisations.

Using scatterplots to examine relationships between advertising expenditure and Sales.

Using boxplots to identify potential outliers.

Creating a correlation heatmap to examine relationships among numerical variables.

# Key EDA Findings

The correlation analysis produced the following results:

Variable

Correlation with Sales

TV

0.782

Radio

0.576

Newspaper

0.228

# Key observations:

TV advertising had the strongest positive correlation with Sales.

Radio advertising also showed a positive relationship with Sales.

Newspaper advertising had a weaker positive relationship with Sales.

Potential outliers were observed in the Newspaper distribution.

These findings helped guide feature selection for the regression models.

# Model Development

Two regression models were developed using Scikit-learn's LinearRegression algorithm.

# 1. Simple Linear Regression

Simple Linear Regression uses one independent variable to predict a dependent variable.

For this project:

Independent variable (X): TV

Dependent variable (y): Sales

The dataset was divided into training and testing sets using an 80/20 split:

Training observations: 160

Testing observations: 40

Regression Equation

The trained model produced the following equation:

Sales = 7.119638 + 0.046530(TV)

Interpretation:

Intercept: 7.119638.

TV coefficient: 0.046530.

The TV coefficient indicates that for every additional unit of TV advertising expenditure, predicted Sales increases by approximately 0.04653 units, assuming the learned linear relationship continues to hold.

# Model Evaluation

The model was evaluated using four regression metrics:

Evaluation Metric

Result

MAE

2.4444

MSE

10.207

RMSE

3.1945

R² Score

0.6767

# Interpretation:

MAE: The average absolute prediction error was approximately 2.44 Sales units.

MSE: The mean squared prediction error was approximately 10.20.

RMSE: The root mean squared prediction error was approximately 3.19 Sales units.

R² Score: The model explained approximately 67.67% of the variation in Sales on the test dataset.

The results showed that TV advertising expenditure alone provided useful predictive information, although there was room for improvement.

# 2. Multiple Linear Regression

Multiple Linear Regression uses two or more independent variables to predict a dependent variable.

For this model, all three advertising channels were included:

TV

Radio

Newspaper

The target variable remained Sales.

The same 80/20 training and testing split was maintained, with a random state of 42 to ensure reproducibility.

# Regression Equation

The trained model produced the following equation:

Sales = 2.979067 + 0.044730(TV) + 0.189195(Radio) + 0.002761(Newspaper)

# Interpretation of coefficients:

Intercept (2.979067): The predicted Sales value when all three advertising expenditures are zero.

TV (0.044730): Predicted Sales increase by approximately 0.04473 units for every additional unit of TV expenditure, holding the other variables constant.

Radio (0.189195): Predicted Sales increase by approximately 0.18920 units for every additional unit of Radio expenditure, holding the other variables constant.

Newspaper (0.002761): Predicted Sales increase by approximately 0.00276 units for every additional unit of Newspaper expenditure, holding the other variables constant.

Radio had the largest coefficient in this fitted model. However, coefficient size alone does not establish profitability or overall business importance.

Model Evaluation

Evaluation Metric

Result

MAE

1.4608

MSE

3.1741

RMSE

1.7816

R² Score

0.8994

# Interpretation:

MAE: The average absolute prediction error was approximately 1.46 Sales units.

MSE: The mean squared prediction error was approximately 3.17.

RMSE: The root mean squared prediction error was approximately 1.78 Sales units.

R² Score: The model explained approximately 89.94% of the variation in Sales on the test dataset.

The results indicated that Multiple Linear Regression provided better predictive performance than Simple Linear Regression on the same test dataset.

# Model Performance Comparison

Both models were evaluated using the same test dataset, making their results directly comparable.

Evaluation Metric

Simple Linear Regression

Multiple Linear Regression

MAE

2.4444

1.4608

MSE

10.2047

3.1741

RMSE

3.1945

1.7816

R² Score

0.6767

0.8994

# Comparison Findings

Multiple Linear Regression performed better across all four evaluation metrics.

Specifically:

MAE decreased from approximately 2.44 to 1.46.

MSE decreased from approximately 10.20 to 3.17.

RMSE decreased from approximately 3.19 to 1.78.

R² increased from approximately 67.67% to 89.94%.

This improvement suggests that Radio and Newspaper advertising expenditure provided additional predictive information beyond TV advertising alone.

However, adding more independent variables does not automatically improve a model. Features should be relevant, and model performance should always be evaluated using unseen data.

# Key Project Findings

The major findings from the project include:

TV advertising had the strongest individual correlation with Sales in the dataset.

Radio advertising also provided useful predictive information.

Newspaper advertising had a weaker individual correlation with Sales.

Simple Linear Regression provided a useful baseline for predicting Sales using TV advertising alone.

Multiple Linear Regression performed better by incorporating all three advertising channels.

The Multiple Linear Regression model achieved an R² score of approximately 89.94% on the test dataset.

# Limitations and Recommendations

Although the Multiple Linear Regression model performed better, some limitations should be considered:

The dataset contains only 200 observations.

The analysis considers only three advertising channels.

Other factors that influence Sales, such as product pricing, competition, customer preferences and economic conditions, were not included.

The observed relationships do not establish that advertising expenditure directly causes changes in Sales.

The model should be tested on additional data before being relied upon for real business decisions.

# Recommendations

For improved predictive performance and practical application:

Collect more observations over time.

Explore additional variables that may influence Sales.

Investigate potential outliers and their effects on model performance.

Validate the model using additional data.

Consider deploying the trained model through a simple application to make predictions accessible to business users.

# Conclusion

This project demonstrated the application of Simple and Multiple Linear Regression to Sales prediction using advertising expenditure.

The Simple Linear Regression model established a baseline by using TV advertising expenditure alone, achieving an R² score of approximately 67.67%.

The Multiple Linear Regression model incorporated TV, Radio and Newspaper advertising expenditure and achieved an improved R² score of approximately 89.94%.

Based on the evaluation results, Multiple Linear Regression was the better-performing model for this dataset.

The project provided practical experience in data cleaning, exploratory data analysis, feature selection, model development, prediction, evaluation and model comparison.

Overall, the project demonstrated how machine learning can support data-driven business decisions by using historical advertising information to estimate product sales.

# Video Presentation Link: https://drive.google.com/file/d/10n6K0Rg1PhXe7wwcQtpmM2oYg_SFl-Il/view?usp=drive_link
# Project Focus: Machine Learning | Regression Analysis | Sales Prediction | Business Analytics | Data Analysis
