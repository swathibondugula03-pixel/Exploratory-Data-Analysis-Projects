Task 4 – Correlation Heatmap (Boston Housing Dataset)
Objective
The objective of this task is to analyze the relationships between numerical variables in the Boston Housing dataset using a correlation matrix and visualize those relationships through a heatmap.
This helps in identifying:
Strong positive correlations
Strong negative correlations
Weak or no relationships
Potential multicollinearity issues

About the Dataset
The Boston Housing dataset contains information about housing characteristics in Boston suburbs.
Key variables include:
CRIM – Crime rate per capita
RM – Average number of rooms per dwelling
TAX – Property tax rate
NOX – Nitric oxide concentration
LSTAT – % lower status population
MEDV – Median value of owner-occupied homes
All variables are numerical, making the dataset ideal for correlation analysis.

Why Use a Heatmap?
A heatmap provides a color-coded representation of correlation values:
🔴 Red → Strong positive relationship
🔵 Blue → Strong negative relationship
⚪ Light colors → Weak relationship
This makes it easy to visually detect patterns across many variables at once.

Key Observations from the Heatmap
RAD and TAX show a very strong positive correlation.
NOX and DIS show strong negative correlation.
RM and MEDV show positive correlation (houses with more rooms tend to have higher value).
Some features show multicollinearity, which is important in regression modeling.

Tools & Libraries Used
Python
Pandas
Seaborn
Matplotlib
