# Olympic Medal Prediction using Machine Learning

## Overview
This project builds a machine learning model to predict the number of Olympic medals a country will win based on historical data.

The model uses team-level features such as number of athletes and previous medal counts to estimate future performance.

---

## Objective
To develop a regression model that predicts Olympic medal counts and evaluate its accuracy using appropriate metrics.

---

## Dataset
The dataset contains the following columns:

- team: Country/team name  
- country: Country code  
- year: Olympic year  
- athletes: Number of athletes sent  
- age: Average age of athletes  
- prev_medals: Medals won in the previous Olympics  
- medals: Total medals won (target variable)

---

## Methodology

### 1. Data Preparation
- Selected relevant columns
- Checked for missing values
- Removed rows with missing data using `dropna()`

### 2. Exploratory Data Analysis (EDA)
- Correlation analysis
- Scatter plots (athletes vs medals, age vs medals)
- Distribution of medals using histograms

### 3. Train-Test Split
- Training data: Years before 2012  
- Testing data: 2012 and after  
- This prevents data leakage by ensuring future data is not used in training

### 4. Model
- Algorithm: Linear Regression
- Features used:
  - athletes
  - prev_medals

### 5. Prediction
- Generated predictions on test dataset
- Adjusted predictions:
  - Set negative predictions to 0
  - Rounded predictions to nearest whole number

### 6. Evaluation
- Metric used: Mean Absolute Error (MAE)

---

## Results

The model was evaluated using Mean Absolute Error (MAE), which measures the average difference between predicted and actual medal counts.

> MAE represents how many medals the model is off by on average.

(Add your actual MAE value here)

---

## Error Analysis
- Calculated absolute error per prediction
- Analyzed average error by team
- Computed error ratio relative to actual medals
- Identified variability in prediction accuracy across countries

---

## Limitations
- Limited number of features
- No external data (e.g., GDP, funding, home advantage)
- Linear model may not capture complex relationships
- Dropping missing values may reduce dataset size

---

## Future Improvements
- Add more features (economic indicators, host country, etc.)
- Try advanced models (Random Forest, Gradient Boosting)
- Perform cross-validation
- Improve feature engineering

---

## Tools & Libraries
- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn

---

## 📁 Project Structure
