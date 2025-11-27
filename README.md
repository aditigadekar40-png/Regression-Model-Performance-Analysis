# Regression Model Performance Analysis

## 📌 Overview
This repository contains an experiment performed in Python (Google Colab) to **analyze and compare the performance of different regression models** using various **evaluation metrics**.  
The experiment helps understand how different models perform on a given dataset and how evaluation metrics affect model selection.

---

## 📘 Aim
To analyze and compare the performance of different regression models using evaluation metrics such as **MSE, RMSE, MAE, and R² score**.

---

## 📚 Theory

### 🔹 Regression in Machine Learning
Regression is a supervised learning technique used to predict continuous numerical values.  
Common regression algorithms include:
- **Linear Regression**
- **Polynomial Regression**
- **Decision Tree Regression**
- **Random Forest Regression**

### 🔹 Why Do We Evaluate Regression Models?
Every regression model performs differently.  
Evaluation metrics are used to measure:
- Accuracy  
- Error  
- Goodness of fit  
- Predictive performance  

### 🔹 Evaluation Metrics Used

#### **1. Mean Absolute Error (MAE)**
- Measures average absolute difference between predicted and actual values.  
- Lower MAE = Better model.

#### **2. Mean Squared Error (MSE)**
- Square of errors → gives more weight to large errors.  
- Lower MSE = Better model.

#### **3. Root Mean Squared Error (RMSE)**
- Square root of MSE → interpretable in original units.  
- Lower RMSE = Better performance.

#### **4. R² Score (Coefficient of Determination)**
- Measures how well data fits the regression line.  
- Value between 0 and 1 → **closer to 1 is better**.

## 🔧 Tools & Libraries Used
- Python  
- NumPy  
- Pandas  
- Scikit-learn  
- Matplotlib / Seaborn (optional)

## 📊 Output
The experiment prints:
- Metric values for each regression model  
- Comparison table  
- Graphs (if plotted)

Example output:

## ▶️ How to Run
1. Download or open the notebook in Google Colab.  
2. Install libraries (if required).  
3. Run all cells to see evaluation metric results.

---
