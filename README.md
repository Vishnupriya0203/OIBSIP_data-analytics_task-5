# OIBSIP_data-analytics_task-5
House Price Prediction using Linear Regression
---

# House Price Prediction using Linear Regression

## Project Overview

This project focuses on **predicting house prices using machine learning**. The dataset contains information about housing characteristics such as **area, number of bedrooms, bathrooms, stories, and other features**.

The goal of the project is to build a **Linear Regression model** that can estimate the price of a house based on its features. The project also includes **data preprocessing, feature encoding, correlation analysis, and model evaluation**.

---

# Objectives

* To analyze the housing dataset using **Exploratory Data Analysis (EDA)**
* To preprocess and clean the data
* To convert categorical variables into numerical format
* To build a **Linear Regression model** for predicting house prices
* To evaluate model performance using **Mean Squared Error (MSE)** and **R² score**

---

# Technologies Used

* **Python**
* **Jupyter Notebook**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Machine learning model building

---

# Dataset

The dataset used is **Housing.csv**, which contains several attributes related to houses, including:

* Area
* Bedrooms
* Bathrooms
* Stories
* Main road access
* Guest room availability
* Basement availability
* Air conditioning
* Preferred area
* Furnishing status
* Price

These features help determine the **overall value of a house**.

---

# Project Workflow

## 1. Importing Libraries

Required libraries were imported for **data processing, visualization, and machine learning**.

Libraries used include:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# 2. Loading the Dataset

The dataset was loaded using Pandas.

```python
df = pd.read_csv("Housing.csv")
```

Initial dataset inspection was done using:

* `df.head()`
* `df.info()`
* `df.describe()`
* `df.isnull().sum()`

---

# 3. Data Cleaning

Missing values were checked and removed.

```python
df = df.dropna()
```

This ensures the dataset is clean before applying machine learning models.

---

# 4. Feature Selection

Important numerical features were selected for initial modeling:

* Area
* Bedrooms
* Bathrooms
* Stories

These features were used to predict the **house price**.

---

# 5. Train-Test Split

The dataset was divided into training and testing sets.

* **80% training data**
* **20% testing data**

This helps evaluate how well the model performs on unseen data.

---

# 6. Linear Regression Model

A **Linear Regression model** was trained using the training dataset.

The model learns the relationship between **house features and price**.

---

# 7. Model Evaluation

The model performance was evaluated using:

### Mean Squared Error (MSE)

Measures the average squared difference between predicted and actual prices.

### R² Score

Shows how well the model explains the variance in house prices.

---

# 8. Data Visualization

## Actual vs Predicted Prices

A scatter plot was created to compare **actual house prices with predicted prices**.

This helps visualize how accurately the model predicts housing prices.

---

## Correlation Heatmap

A **correlation heatmap** was generated to analyze relationships between numerical variables in the dataset.

This helps identify features that strongly influence house prices.

---

# 9. Data Encoding

Some features were categorical (yes/no values). These were converted into numerical values.

Example:

* yes → 1
* no → 0

This step allows machine learning algorithms to process categorical variables.

---

# 10. One-Hot Encoding

The **furnishing status** column was converted into dummy variables using **One-Hot Encoding**.

This helps the model understand categorical categories such as:

* Furnished
* Semi-furnished
* Unfurnished

---

# 11. Feature Importance

The coefficients of the Linear Regression model were analyzed to understand **which features influence house prices the most**.

This helps interpret how each variable impacts the final prediction.

---

# Key Insights

* House **area** has a strong influence on price.
* Additional features like **air conditioning, preferred area, and furnishing status** also affect price.
* Data preprocessing significantly improves model accuracy.
* Linear Regression provides a simple and interpretable model for price prediction.

---

# Conclusion

This project demonstrates how **machine learning can be used to predict housing prices** based on various property features. Proper **data cleaning, feature engineering, and model evaluation** help build an effective predictive model.

---

# Author

**Kaviya N**
Data Analytics Intern – Oasis Infobyte

---
