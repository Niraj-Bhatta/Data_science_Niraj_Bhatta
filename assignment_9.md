
# Linear Regression

## 1. Definition

Linear Regression is a supervised machine learning and statistical technique used to predict a continuous numerical value based on one or more independent variables.

It establishes a linear relationship between input variables (X) and the output variable (Y).

**Example:**
Predicting a student's exam score based on the number of hours studied.

## 2. Objectives of Linear Regression

- Predict continuous numerical values.
- Identify relationships between variables.
- Understand how independent variables affect dependent variables.
- Analyze trends in datasets.
- Support data-driven decision-making.

## 3. Types of Linear Regression

### A. Simple Linear Regression

Uses one independent variable to predict one dependent variable.

**Example:** Predicting salary based on years of experience.

### B. Multiple Linear Regression

Uses two or more independent variables to predict one dependent variable.

**Example:** Predicting house prices based on area, location, number of rooms, and age of the house.

## 4. Linear Regression Equation

The general equation of simple linear regression is:

y = b₀ + b₁x

Where:

- y = Predicted dependent variable.
- x = Independent variable.
- b₀ = Intercept (value of y when x = 0).
- b₁ = Slope (change in y for a one-unit increase in x).

For multiple linear regression:

y = b₀ + b₁x₁ + b₂x₂ + ... + bₙxₙ

## 5. Working Principle

Linear Regression works by finding the best-fit straight line through the observed data points.

It uses the **Ordinary Least Squares (OLS)** method to minimize the sum of squared differences between actual and predicted values.

These differences are called residuals.

### Important Terms

- **Actual Value:** The real observed value.
- **Predicted Value:** The value estimated by the model.
- **Residual:** Difference between actual and predicted values.
- **Best-Fit Line:** The line that minimizes the sum of squared residuals.

## 6. Visualization

The scatter plot represents actual observations, while the regression line represents predicted values.

<LearningViz type_id="LEAST_SQUARE_REGRESSION"/>

## 7. Assumptions of Linear Regression

1. **Linearity:** There should be a linear relationship between independent and dependent variables.
2. **Independence:** Observations should be independent.
3. **Homoscedasticity:** Residuals should have constant variance.
4. **Normality:** Residuals should be approximately normally distributed for standard statistical inference.
5. **No Multicollinearity:** Independent variables should not have strong linear relationships with each other in multiple regression.

## 8. Evaluation Metrics

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error; measures average absolute prediction error. |
| MSE | Mean Squared Error; measures average squared prediction error. |
| RMSE | Root Mean Squared Error; square root of MSE. |
| R² Score | Measures the proportion of variance in the dependent variable explained by the model. |

### R² Score Interpretation

- R² = 1: Perfect fit.
- R² = 0: Model explains no variation beyond the mean baseline.
- Higher R² generally indicates better explanatory fit.

## 9. Applications in Data Science

- Predicting house prices.
- Predicting student performance.
- Salary prediction.
- Sales forecasting.
- Predicting business revenue.
- Analyzing economic trends.
- Estimating customer spending.

## 10. Advantages

- Simple to understand and implement.
- Computationally efficient.
- Easy to interpret.
- Useful for identifying relationships between variables.
- Provides a good baseline model for regression problems.

## 11. Limitations

- Cannot effectively model complex nonlinear relationships without transformations or extensions.
- Sensitive to outliers.
- Performance depends on the quality of input data.
- Multicollinearity can make coefficient estimates unstable.
- Extrapolation beyond the observed data range can produce unreliable predictions.

## 12. Python Implementation

```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Sample dataset
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([20, 30, 40, 50, 60])

# Create and train model
model = LinearRegression()
model.fit(X, y)

# Make prediction
prediction = model.predict([[6]])

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)
print("Predicted value:", prediction[0])

# Evaluate model on training data
y_pred = model.predict(X)

print("MSE:", mean_squared_error(y, y_pred))
print("R2 Score:", r2_score(y, y_pred))
```

## 13. Important Exam Points

- **Type:** Supervised Machine Learning.
- **Purpose:** Predict continuous numerical values.
- **Input Variable:** Independent variable (X).
- **Output Variable:** Dependent variable (Y).
- **Algorithm:** Ordinary Least Squares (OLS).
- **Equation:** y = b₀ + b₁x.
- **Evaluation Metrics:** MAE, MSE, RMSE, and R².
- **Types:** Simple and Multiple Linear Regression.

**Remember:** Linear Regression finds the best-fit line that minimizes the sum of squared prediction errors and uses it to predict continuous numerical values.
