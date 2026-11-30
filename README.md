# Machine Learning Model — Predicting Human Life Expectancy

**Internship Task 2 | SWYNEX Technologies**

### Overview
Building on Task 1, this project trains and evaluates two regression models—**Linear Regression** and **Random Forest Regressor**—to predict human `Life_Expectancy` using the `healthexp` public health dataset (1970–2020).

### Model Evaluation Results

| Model | Mean Absolute Error (MAE) | R² Score |
| :--- | :--- | :--- |
| **Linear Regression** | approx. 0.77 years | approx. 0.92 |
| **Random Forest Regressor** | approx. 0.25 years | approx. 0.99 |

### Why Random Forest Performed Better
- **Captures Non-Linear Health Curves:** Healthcare spending (`Spending_USD`) and `Life_Expectancy` follow a curved, diminishing-returns pattern rather than a straight line. Linear Regression forces a flat linear fit, whereas Random Forest's ensemble of 100 decision trees adapts to non-linear curves.
- **Models Country-Specific Interactions:** Random Forest captures complex interactions between `Country`, `Year`, and `Spending_USD` (such as Japan achieving higher longevity at lower per-capita spending than the USA).
# SWYNEX-Machine-Learning-Model
![Actual vs Predicted Life Expectancy](model_comparison.png)
# SWYNEX-Machine-Learning-Model
