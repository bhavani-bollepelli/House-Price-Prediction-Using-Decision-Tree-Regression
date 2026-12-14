# House Price Prediction Using Decision Tree Regression

## Project Overview

This project focuses on predicting house prices using a Machine Learning algorithm called Decision Tree Regressor.

House prices depend on several factors, including the size of the house, number of bedrooms, number of bathrooms, neighborhood, and year of construction.

The objective of this project is to build a Decision Tree Regression model that learns patterns from housing data and predicts the price of a house based on its features.

## Problem Statement

Predicting house prices accurately can be challenging because multiple factors influence property values.

This project uses historical housing data to develop a Machine Learning regression model that estimates house prices based on different property characteristics.

## Project Objectives

- Understand and analyze the housing dataset.
- Perform data cleaning and Exploratory Data Analysis (EDA).
- Handle invalid price records.
- Convert categorical features into numerical values using OneHotEncoder.
- Build a Decision Tree Regression model.
- Optimize model performance using GridSearchCV.
- Evaluate model performance using regression metrics.
- Identify important features influencing house prices.
- Predict prices for new houses.

## Dataset Information

The dataset contains 50,000 records and 6 columns.

| Feature | Description |
|---|---|
| SquareFeet | Total area of the house |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Neighborhood | Location category of the house |
| YearBuilt | Year in which the house was constructed |
| Price | Target variable (House Price) |

Input Features (X):
- SquareFeet
- Bedrooms
- Bathrooms
- Neighborhood
- YearBuilt

Target Variable (y):
- Price

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Collection

Loaded the housing dataset using Pandas and examined its structure.

### 2. Exploratory Data Analysis (EDA)

Performed data analysis using:
- Data distribution visualization.
- Scatter plots.
- Box plots.
- Correlation heatmap.
- Statistical summaries.

### 3. Data Cleaning

- Checked for duplicate records.
- Identified invalid house prices.
- Removed 22 records with non-positive prices.

### 4. Feature Engineering and Preprocessing

Used OneHotEncoder to convert the categorical Neighborhood feature into numerical values.

Used ColumnTransformer to handle categorical and numerical features separately.

### 5. Train-Test Split

Split the dataset into:
- 80% Training Data
- 20% Testing Data

Used random_state=42 for reproducibility.

### 6. Model Building

Implemented the Decision Tree Regressor using Scikit-learn.

Created a Machine Learning Pipeline combining:
- ColumnTransformer
- OneHotEncoder
- DecisionTreeRegressor

### 7. Hyperparameter Tuning

Used GridSearchCV with 5-fold cross-validation to identify the best hyperparameters.

Parameters tuned:
- Criterion
- Max Depth
- Minimum Samples Split
- Minimum Samples Leaf
- Cost Complexity Pruning (ccp_alpha)

### 8. Model Evaluation

Evaluated the model using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### 9. Feature Importance

Analyzed feature importance to understand which housing characteristics contributed most to the model's predictions.

### 10. Prediction

Used the trained model to predict the price of a new house using its property details.

## Model Performance

### Baseline Decision Tree

| Metric | Score |
|---|---:|
| R² Score | 0.1025 |
| MAE | 57,665.80 |
| RMSE | 72,100.40 |

### Optimized Decision Tree

After hyperparameter tuning using GridSearchCV:

| Metric | Score |
|---|---:|
| R² Score | 0.5740 |
| MAE | 39,668.85 |
| RMSE | 49,673.74 |

Best Hyperparameter:

max_depth = 5

The optimized model achieved better performance than the baseline model.

## Feature Importance

| Feature | Importance |
|---|---:|
| SquareFeet | 0.991638 |
| Bedrooms | 0.007980 |
| Bathrooms | 0.000381 |
| Neighborhood | 0.000000 |
| YearBuilt | 0.000000 |

SquareFeet was the most influential feature in the fitted Decision Tree model.

## Key Learnings

Through this project, I gained practical experience in:

- Data preprocessing and cleaning.
- Exploratory Data Analysis.
- Categorical feature encoding.
- Machine Learning pipelines.
- Decision Tree Regression.
- Hyperparameter optimization using GridSearchCV.
- Cross-validation.
- Regression model evaluation.
- Feature importance analysis.

